# InfiniBand 网络隔离实战指南：P_Key、Full 与 Limited 分区架构详解

> 本文系统介绍 InfiniBand（IB）网络中如何对指定服务器做网络隔离：从 P_Key 底层位结构与 Full/Limited 成员机制讲起，结合 8 卡 400G NDR GPU 服务器的真实 `ibstat` 输出，完整覆盖“独立子集群拆分（4+4 / 4+4 孤立）”、“多租户共享 IB 存储（Lustre / GPFS / Weka）”与“故障机零影响临时断网”三类场景，并重点拆解 Linux 内核 IPoIB 驱动与 NCCL 实操中的高频踩坑点。

在多租户 AI 算力集群或大型 GPU 训练集群中，所有服务器往往接入同一套 InfiniBand（IB）Leaf-Spine 交换网络。默认状态下，IB 平面是**全网扁平互通**的：任意两台计算节点都可以直接通过 RDMA 互相访问。

但在实际生产运维里，经常会遇到以下隔离诉求：

- **业务拆分**：同一个 IB Fabric 里有 8 台 8 卡 400G GPU 服务器，需要拆成 4+4 两组独立训练，两组之间不能互通；
- **多租户共享存储**：客户 A（机 1–4）和客户 B（机 5–8）需要同时挂载同一套昂贵的 IB 共享存储（Lustre / GPFS / Weka），但客户之间不能借道存储网互访；
- **故障机临时踢出**：某台服务器出现异常或待下线排查，需要零影响地将其从 IB 平面中隔离出去。

本文将围绕这些高频工程场景，讲透 IB 网络隔离的原理、配置与避坑指南。

---

## 一、IB 网络隔离方案选型总览

在动手配置之前，先根据你的隔离目标（逻辑安全隔离、临时断连，还是同时隔离带宽抖动）选对方案：

| 隔离诉求 | 推荐方案 | 隔离级别 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **逻辑隔离（标准首选）** | **P_Key 分区隔离**（OpenSM / NVIDIA UFM 下发） | 链路与网络层互不可达（类似 VLAN） | 拆分独立训练子集群、多租户隔离、共享存储接入控制 |
| **临时踢出 / 故障隔离** | **交换机端口 Disable**（`ibportstate` / Switch CLI） | 物理端口断连 | 故障机下线排查、零影响临时禁止某节点接入 IB 平面 |
| **安全 + 性能双隔离** | **P_Key + SL/VL（QoS）** 或 **独立 Leaf 物理隔离** | 连通性 + 带宽/拥塞隔离 | 防止大流量集合通信（AllReduce）引起共享 Spine 拥塞反压 |
| **容器 / 虚机多租户** | **SR-IOV VF + 硬件 P_Key 绑定** | VF 级隔离（租户应用无感知） | K8s（NVIDIA Network Operator + UFM）或云化直通集群 |

---

## 二、核心概念：P_Key、Full 与 Limited 到底是什么？

### 1. 用“大客厅 + 小房间”理解 IB 默认互通与隔离

刚搭建好 IB 交换网络时，Subnet Manager（SM，如 OpenSM 或 NVIDIA UFM）会自动维护一个**默认分区 `0x7fff`**——可以把它想象成一个**“大客厅”**：

```text
【默认状态】
大客厅 (0x7fff) : 机1(full) 机2(full) 机3(full) 机4(full) 机5(full) 机6(full) 机7(full) 机8(full)
结果：8 台机器全在同一个大客厅里且都是 full，两两随便互通！
```

要想把机器隔离开，本质只需要做两件事：

1. **把“大客厅 (`0x7fff`)”禁言**：保留大客厅（因为所有节点必须通过 `0x7fff` 联系 SM/SA 领取路由表和组播信息，不能彻底删掉），但把所有普通计算节点改成 **`limited`**（只允许和 SM 对话，禁止彼此搭话）。
2. **建独立的“小房间”（自定义 P_Key，如 `0x0001`、`0x0002`）**：把需要互通的服务器拉进同一个小房间，并赋予 **`full`** 权限。

---

### 2. Full 与 Limited 的底层位结构

IB 的 P_Key 是一个 **16-bit 十六进制数**（4 位十六进制），由两部分组成：

- **低 15 位（bit 0 – 14）**：代表**分区号**（相当于“房间号 / VLAN ID”，可用自定义范围 `0x0001` – `0x7ffe`，默认分区为 `0x7fff`）。
- **最高 1 位（bit 15，即 `0x8000` 这一位）**：代表**成员权限类型**！
  - 最高位 = **`1`** → **`Full`（完全成员）**
  - 最高位 = **`0`** → **`Limited`（受限成员）**

因此，在配置文件中写 `=full` 时，SM 下发到网卡 `pkeys/*` 表中的数值会自动加上 `0x8000`：

| `partitions.conf` 里的配置 | 网卡 `pkeys/*` 实际看到的值 | 含义 |
| :--- | :--- | :--- |
| 分区 `0x0001` 配 `=full` | **`0x8001`** (`0x0001 \| 0x8000`) | `0x0001` 房间的 **Full** 成员 |
| 分区 `0x0001` 配 `=limited` | **`0x0001`** | `0x0001` 房间的 **Limited** 成员 |
| 默认分区 `0x7fff` 配 `=full` | **`0xffff`** (`0x7fff \| 0x8000`) | 默认 `0x7fff` 房间的 **Full** 成员 |
| 默认分区 `0x7fff` 配 `=limited` | **`0x7fff`** | 默认 `0x7fff` 房间的 **Limited** 成员 |

---

### 3. 硬件校验的 3 条铁律

当两台机器通过 IB 通信时，网卡和交换机硬件只做两步极快的检查：

1. **先看房间号（低 15 位）是否相同**：只要低 15 位不同（例如 `0x0001` vs `0x7fff`），**绝对不通**，直接丢包。
2. **房间号相同时，再看权限位（最高位）**：双方最高位做按位或必须为 `1`（即**至少有一方是 Full**）。

| 端口 A 成员类型（同 P_Key） | 端口 B 成员类型（同 P_Key） | 能否互通？ | 典型用途 |
| :--- | :--- | :---: | :--- |
| **Full** (`0x8001`) | **Full** (`0x8001`) | **✅ 互通** | 同一个训练/业务子集群内部任意两两互访 |
| **Full** (`0x8001`) | **Limited** (`0x0001`) | **✅ 互通** | 中心公共服务（SM、共享存储、网关设为 Full）↔ 各租户节点（Limited） |
| **Limited** (`0x0001`) | **Limited** (`0x0001`) | **❌ 不通** | 禁止节点间横向互访（如收敛默认分区 `0x7fff` 为 `ALL=limited`） |

一句话通俗记忆：
- **`Full`**：在当前房间里**“谁都能连”**（能连 Full，也能连 Limited）。
- **`Limited`**：在当前房间里**“只能连 Full，彼此之间不能互连”**（类似以太网的 Private VLAN 隔离端口）。

---

### 4. 初学者最容易混淆的两个关键点

#### 误区一：以为 `Full` 和 `Limited` 是机器的唯一全局标签
**纠正**：`Full` 和 `Limited` 是**机器在“某一个具体分区（房间）”里的身份**。同一台机器可以同时在默认分区 `0x7fff` 里是 `limited`，在自己的业务分区 `0x0001` 里是 `full`。

例如：假设我们只让 **机 1–4** 互通，**机 5–8** 彻底孤立：
- **机 4 手里的钥匙**：`0x7fff`（`7fff` 房间的 **limited**）、`0x8001`（`0001` 房间的 **full**）
- **机 5 手里的钥匙**：`0x7fff`（`7fff` 房间的 **limited**）

此时 **机 4 能不能访问机 5？绝对不能！** 逐把钥匙比对如下：

```text
1. 拿机 4 的 Full 去碰机 5 的 Limited：
   机 4：0001 号房间的 Full    (0x8001)
                  ╳   房间号不同 (0001 ≠ 7fff)，跨房间绝对不通！
   机 5：7fff 号房间的 Limited (0x7fff)

2. 拿两者唯一共有的 7fff 房间去碰：
   机 4：7fff 号房间的 Limited (0x7fff)
                  ╳   同房间 Limited ↔ Limited = 绝对不通！
   机 5：7fff 号房间的 Limited (0x7fff)
```

#### 误区二：为了省事，让老集群继续留在 `0x7fff=full`，只把隔离节点设为 `0x7fff=limited`
**绝对不行！** 因为在同一个 `0x7fff` 房间里，**`Full ↔ Limited` 是互通的**。如果老集群在 `0x7fff` 是 `full`、隔离节点在 `0x7fff` 是 `limited`，它们依然能够通过默认分区互通，隔离形同虚设。

要实现真正的 P_Key 隔离，**所有计算节点（无论隔离组还是老集群）在 `0x7fff` 里都必须是 `limited`**，仅保留 SM 节点为 `full`，再为每个需要互通的业务组分配独立 P_Key（如 `0x0001`、`0x0002`）。

---

## 三、`partitions.conf` 语法逐项拆解

OpenSM 的分区配置文件通常位于 `/etc/opensm/partitions.conf`。下面拆解一行典型配置中的每个字段：

```text
IsolatedGroup=0x0001, ipoib, mtu=5 : 0x8c913a03002bf480=full, 0xf0bc500300a7bbe0=full;
```

### 1. 分区名称（`IsolatedGroup` / `GroupA` / `TenantA`）
仅仅是自定义的可读备注标签，不含空格即可。`IsolatedGroup=0x0001`、`GroupA=0x0001`、`TenantA=0x0001` 在交换机和网卡底层的效果 **100% 一模一样**。唯一固定约定的是第一行 **`Default=0x7fff`**（对应默认分区）。

### 2. P_Key 编号（`=0x0001`）
指定分区的低 15 位编号，可用范围 `0x0001` – `0x7ffe`。成员设为 `=full` 时，网卡中会自动显示为 `0x8001`（置位 `0x8000`）。

### 3. `ipoib` 标志
告诉 OpenSM **自动为该分区创建 IPoIB 所需的广播/组播组**。
- 如果该分区要配置 IPoIB 子接口（如 `ib0.8001` 跑 `ping`、TCP/IP、Lustre `o2ib`），**必须加上 `ipoib`**。
- 如果该分区**纯跑原生 RDMA（如 NCCL、UCX）**、完全不用 IPoIB，可以省略 `ipoib` 和 `mtu=5`（加上也无副作用，方便后续排障）。

### 4. `mtu=5` 是什么意思？
`5` 不是 5 字节，而是 InfiniBand 协议对 MTU 大小的**枚举编码**，专门用于指定该分区 `ipoib` 组播组的 MTU：

| `mtu` 编号 | 实际 MTU 字节数 | 说明 |
| :---: | :---: | :--- |
| `1` | 256 B | |
| `2` | 512 B | |
| `3` | 1024 B | |
| `4` | 2048 B | OpenSM 创建 IPoIB 组播组的常见默认值 |
| **`5`** | **4096 B（4K）** | **400G NDR / 200G HDR 网卡支持的最大 MTU** |

在服务器上执行 `ibv_devinfo -d ib400gp1 | grep mtu` 看到的 `active_mtu: 4096 (5)`，括号中的 `5` 就是同一个编码。纯 RDMA/NCCL 默认会按物理端口协商的 4096B 跑；`mtu=5` 的作用是让 IPoIB 组播组也跑到 4096B。

### 5. 其他常用参数与书写规范
- **`defmember=limited`**：为该分区设置默认成员类型；未显式写 `=full` 或 `=limited` 的 GUID 将默认成为 `limited`（实操建议仍显式写全，便于维护审计）。
- **`index0`**：将自定义 P_Key 放到网卡 P_Key 表的 `0` 号位（`pkeys/0`），并将 `0x7fff` 后移到 `pkeys/1`，可让默认走 `pkey_index=0` 的 RDMA 应用无需改参数（需较新 MLNX_OFED / DOCA-OFED 支持，上线前应先实测验证）。
- **多行拆分规则**：同一个分区可以直接分多行书写（每行重复 `TenantA=0x0001 : ...;`），OpenSM 会自动合并，比全挤在一行清晰得多。**每行末尾必须带英文分号 `;`**，分号前不要多加逗号。

---

## 四、实战案例一：8 台 8 卡 400G NDR 服务器拆分隔离

假设你有一套 8 台 8 卡 400G NDR GPU 服务器（机 1 – 机 8）。每台服务器执行 `ibstat | grep -E "CA '|Port GUID"` 会看到 **8 个 Port GUID**（单口卡 8 轨互联），例如机 1 的真实输出如下：

```text
CA 'ib400gp1'
		Port GUID: 0x8c913a03002bf480
CA 'ib400gp2'
		Port GUID: 0xf0bc500300a7bbe0
CA 'ib400gp3'
		Port GUID: 0xc470bd0300345416
CA 'ib400gp4'
		Port GUID: 0x8c913a03002bf460
CA 'ib400gp5'
		Port GUID: 0x2c9d9003004e3c2a
CA 'ib400gp6'
		Port GUID: 0xc470bd030034aebe
CA 'ib400gp7'
		Port GUID: 0x8c913a03002bf4f8
CA 'ib400gp8'
		Port GUID: 0xc470bd030031352a
```

> **核心原则**：IB 分区按 **Port GUID（端口维度）** 生效。一台 8 卡服务器的全部 8 个 Port GUID 必须打包配置，漏掉任意一张卡都会留下跨区通道或导致多轨 NCCL 训练挂死。

---

### 步骤 1：确认 Subnet Manager 形态

在任意计算节点执行：

```bash
sminfo
```

确认主 SM 运行在独立 OpenSM 服务器、NVIDIA UFM，还是交换机内置 SM 上。

> **⚠️ 维护窗口提醒**：如果集群中当前有作业正在默认分区 `0x7fff` 上运行，修改 `Default=0x7fff` 为 `limited` 会中断在途 QP 连接，**务必在维护窗口操作**。

---

### 步骤 2：规划分区权限矩阵

#### 情况 A：8 台拆成 4+4（机 1–4 互通、机 5–8 互通，两组彻底隔离）

| 机器 | 默认分区 `0x7fff`（大客厅） | `TenantA` (`0x0001`) | `TenantB` (`0x0002`) |
| :--- | :---: | :---: | :---: |
| **SM 管理节点** | **`full`** (`0xffff`) | — | — |
| **机 1 – 机 4**（32 张卡） | **`limited`** (`0x7fff`) | **`full`** (`0x8001`) | ❌ 不在里面 |
| **机 5 – 机 8**（32 张卡） | **`limited`** (`0x7fff`) | ❌ 不在里面 | **`full`** (`0x8002`) |

```text
大客厅 0x7fff : SM(full) ← 8 台机器全部 limited（彼此不通，只能向 SM 查路由）
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
  TenantA (0x0001)        TenantB (0x0002)
  机1–机4 (32张卡, full)   机5–机8 (32张卡, full)
  ✅ 机1–4 内部互通        ✅ 机5–8 内部互通
        └────── ❌ 两组绝对不通 ──────┘
```

#### 情况 B：只让机 1–4 互通，机 5–8 彻底孤立（连 5–8 彼此也不通）

直接不建 `TenantB` (`0x0002`) 即可：机 5–8 只留在 `0x7fff`（`limited`）里，既连不上机 1–4，彼此之间也完全不通。

---

### 步骤 3：一键生成配置行并写入 OpenSM / UFM

为了避免手动抄写 64 个 GUID 出错，可直接在目标服务器上用一行命令自动生成配置行：

```bash
# 在机 1–4 上执行，生成 TenantA 的 =full 行
ibstat | awk '/Port GUID:/ {printf "%s=full, ", $3}' | sed 's/^/TenantA=0x0001 : /; s/, $/;\n/'

# 在机 5–8 上执行，生成 TenantB 的 =full 行
ibstat | awk '/Port GUID:/ {printf "%s=full, ", $3}' | sed 's/^/TenantB=0x0002 : /; s/, $/;\n/'
```

#### 方式 1：原生 OpenSM（编辑 `/etc/opensm/partitions.conf`）

```text
# 1. 收敛默认分区：仅 SM 自身为 full，所有计算节点为 limited
Default=0x7fff, ipoib : SELF=full, ALL=limited;

# 2. TenantA（0x0001）：机 1–4 的全部 32 个 Port GUID（首行带 ipoib, mtu=5）
# 机 1（真实 8 个 GUID 示例）
TenantA=0x0001, ipoib, mtu=5 : 0x8c913a03002bf480=full, 0xf0bc500300a7bbe0=full, 0xc470bd0300345416=full, 0x8c913a03002bf460=full, 0x2c9d9003004e3c2a=full, 0xc470bd030034aebe=full, 0x8c913a03002bf4f8=full, 0xc470bd030031352a=full;
# 机 2 – 机 4（每台一行，替换为实际 GUID）
TenantA=0x0001 : 0x1111111111110001=full, 0x1111111111110002=full, 0x1111111111110003=full, 0x1111111111110004=full, 0x1111111111110005=full, 0x1111111111110006=full, 0x1111111111110007=full, 0x1111111111110008=full;
TenantA=0x0001 : 0x2222222222220001=full, 0x2222222222220002=full, 0x2222222222220003=full, 0x2222222222220004=full, 0x2222222222220005=full, 0x2222222222220006=full, 0x2222222222220007=full, 0x2222222222220008=full;
TenantA=0x0001 : 0x3333333333330001=full, 0x3333333333330002=full, 0x3333333333330003=full, 0x3333333333330004=full, 0x3333333333330005=full, 0x3333333333330006=full, 0x3333333333330007=full, 0x3333333333330008=full;

# 3. TenantB（0x0002）：机 5–8 的全部 32 个 Port GUID（如果只需机 5–8 孤立，删掉此段）
TenantB=0x0002, ipoib, mtu=5 : 0x4444444444440001=full, 0x4444444444440002=full, 0x4444444444440003=full, 0x4444444444440004=full, 0x4444444444440005=full, 0x4444444444440006=full, 0x4444444444440007=full, 0x4444444444440008=full;
# 机 6 – 机 8 按同样格式各写一行...
```

确认 `/etc/opensm/opensm.conf` 中 `no_partition_enforcement` 为 `FALSE`（默认即为 `FALSE`，确保交换机硬件强制拦截非法跨区报文），然后在所有 SM 节点（主备 HA 必须同步）热重载配置：

```bash
kill -HUP $(pidof opensm)
# 或 systemctl reload opensm
```

#### 方式 2：NVIDIA UFM 管理环境
不要直接修改 OpenSM 的 `partitions.conf`（会被 UFM 自动覆盖）。二选一操作：
- **Web UI / REST API**：进入 `Network Management → PKeys`（或调用 `/ufmRest/resources/pkeys`），收敛默认 `0x7fff`，创建 `0x0001` 与 `0x0002` 并绑定对应 Port GUID。
- **扩展配置文件**：编辑 `/opt/ufm/files/conf/partitions.conf.user_ext`，然后执行 `/opt/ufm/scripts/sync_partitions_conf.sh` 推送生效。

---

## 五、实战案例二：多租户共享同一套 IB 高速存储（Lustre / GPFS / Weka）

### 1. `Full + Limited` 混搭模式最适合的 4 类架构场景

同一个 P_Key 里让**中心服务做 `Full`、多个互不信任的客户端做 `Limited`**，本质上解决的是**“共享公共资源，但禁止客户端横向串通”**：

1. **多租户共享同一套高速 IB 存储**（Lustre / GPFS / Weka）：存储节点 `full`，客户 A、客户 B 计算节点 `limited`；
2. **全网共用 SM 管理节点**：`Default=0x7fff : SELF=full, ALL=limited;`；
3. **统一监控 / 运维 / 网关节点接入**：网关/监控节点 `full`，底下业务机 `limited`；
4. **单机推理 / 安全沙箱集群**：机器之间不需要多机通信，仅需访问中心节点，彻底封死东西向横向移动。

---

### 2. 生产避坑警告：Linux 内核 `ib_ipoib` 驱动的硬限制

在给共享存储做隔离前，**必须先确认你的存储客户端是否依赖 Linux 内核 IPoIB 网卡（如 `ib0.xxxx`）**：

> **⚠️ 关键工程限制**：
> 从 IB 协议本身看，单分区 `Storage=0x0010`（存储 `full` + 客户 A/B `limited`）完全合法；**但原生 Linux 内核的 `ib_ipoib` 驱动强制要求 `Full`（必须带 `0x8000` 位）才能创建 IPoIB 子接口并加入 IPoIB 广播组播组做 ARP！**
> - 如果你的存储客户端走 **纯原生 IB RDMA / Verbs / SRP / 不依赖内核 `ib_ipoib` 的用户态驱动** → 用 **方案 A（单分区 Full + Limited）**。
> - 如果你用的是生产最常见的 **Lustre（LNet `o2ib`）/ GPFS / 依赖 Linux IPoIB 的存储** → 用 **方案 B（生产首选：存储节点跨双 P_Key，全 Full）**，既保证客户 A/B 硬件级隔离，又 100% 兼容 Linux IPoIB！

---

### 方案 A：单分区 `Storage=0x0010`（存储 `full` + 客户 A/B `limited`）

适用：**纯原生 RDMA 客户端**（无需在计算节点上拉起 Linux `ib_ipoib` 子接口）。

先在计算节点用一行命令生成 `=limited` 行：

```bash
ibstat | awk '/Port GUID:/ {printf "%s=limited, ", $3}' | sed 's/^/Storage=0x0010 : /; s/, $/;\n/'
```

完整的 `/etc/opensm/partitions.conf` 示例：

```text
# 1. 收敛默认分区
Default=0x7fff, ipoib : SELF=full, ALL=limited;

# 2. 客户 A 训练网（机 1–4 内部互通）
TenantA=0x0001, ipoib, mtu=5 : 0x8c913a03002bf480=full, 0xf0bc500300a7bbe0=full, 0xc470bd0300345416=full, 0x8c913a03002bf460=full, 0x2c9d9003004e3c2a=full, 0xc470bd030034aebe=full, 0x8c913a03002bf4f8=full, 0xc470bd030031352a=full;
# 机 2 – 机 4 按同格式追加...

# 3. 客户 B 训练网（机 5–8 内部互通）
TenantB=0x0002, ipoib, mtu=5 : 0x4444444444440001=full, 0x4444444444440002=full, 0x4444444444440003=full, 0x4444444444440004=full, 0x4444444444440005=full, 0x4444444444440006=full, 0x4444444444440007=full, 0x4444444444440008=full;
# 机 6 – 机 8 按同格式追加...

# 4. 共享存储分区（0x0010）：存储节点 =full，客户 A 和客户 B =limited
# 存储服务器（假设 2 台，每台 2 张 IB 卡）写 =full
Storage=0x0010, defmember=limited : 0xaaaa000000000001=full, 0xaaaa000000000002=full;
Storage=0x0010 : 0xaaaa000000000003=full, 0xaaaa000000000004=full;

# 客户 A（机 1–4）：若 8 张卡都连存储就写 8 个；若只用第 1 张卡连存储，就只写那 1 个 GUID
Storage=0x0010 : 0x8c913a03002bf480=limited, 0xf0bc500300a7bbe0=limited, 0xc470bd0300345416=limited, 0x8c913a03002bf460=limited, 0x2c9d9003004e3c2a=limited, 0xc470bd030034aebe=limited, 0x8c913a03002bf4f8=limited, 0xc470bd030031352a=limited;
# 机 2 – 机 4 按同样格式写 =limited...

# 客户 B（机 5–8）：同样全部写 =limited
Storage=0x0010 : 0x4444444444440001=limited, 0x4444444444440002=limited, 0x4444444444440003=limited, 0x4444444444440004=limited, 0x4444444444440005=limited, 0x4444444444440006=limited, 0x4444444444440007=limited, 0x4444444444440008=limited;
# 机 6 – 机 8 按同样格式写 =limited...
```

重载后，存储服务器网卡看到 `0x8010`（Full），客户 A 与客户 B 网卡看到 `0x0010`（Limited）。

---

### 方案 B（Lustre / GPFS / Weka 生产首选）：存储服务器跨多 P_Key（全 Full，零 IPoIB 坑）

给客户 A、客户 B 各自单独划一个存储接入分区（`StorageA=0x0011` 与 `StorageB=0x0012`），让**存储服务器同时作为两个分区的 `full` 成员**，并在存储机上**严格关闭 IP 转发**：

```text
                ┌─── StorageA (0x0011, 10.10.11.0/24) ───▶ 客户 A (机1–4, full)
存储服务器 ─────┤                                             (❌ 客户 A/B 硬件级彻底隔离)
(ip_forward=0)  └─── StorageB (0x0012, 10.10.12.0/24) ───▶ 客户 B (机5–8, full)
```

#### 第 1 步：OpenSM `/etc/opensm/partitions.conf`

```text
# 1. 收敛默认分区
Default=0x7fff, ipoib : SELF=full, ALL=limited;

# 2. 客户 A / B 各自的训练分区（NCCL 多机通信）
TenantA=0x0001, ipoib, mtu=5 : <机1–4的全部GUID>=full;
TenantB=0x0002, ipoib, mtu=5 : <机5–8的全部GUID>=full;

# 3. 存储服务器内部互联分区（Lustre MDS↔OSS / GPFS / Weka 后端同步）
StorageCore=0x0010, ipoib, mtu=5 : <全部存储节点GUID>=full;

# 4. 客户 A 专用存储接入分区（全 full，原生支持 Linux IPoIB）
StorageA=0x0011, ipoib, mtu=5 : <全部存储节点GUID>=full, <机1–4连存储的GUID>=full;

# 5. 客户 B 专用存储接入分区（全 full，原生支持 Linux IPoIB）
StorageB=0x0012, ipoib, mtu=5 : <全部存储节点GUID>=full, <机5–8连存储的GUID>=full;
```

热重载 OpenSM：`kill -HUP $(pidof opensm)`。

#### 第 2 步：主机侧创建 IPoIB 子接口

- **在存储服务器上**（同时挂 `0x8011` 与 `0x8012`，务必关闭 IP 转发防止变成路由器）：
  ```bash
  # 严禁开启 IP 转发，防止客户 A 经由存储服务器路由到客户 B
  sysctl -w net.ipv4.ip_forward=0

  # 面向客户 A 的子接口（P_Key 0x8011）
  ip link add link ib0 name ib0.8011 type ipoib pkey 0x8011
  ip addr add 10.10.11.100/24 dev ib0.8011
  ip link set ib0.8011 up

  # 面向客户 B 的子接口（P_Key 0x8012）
  ip link add link ib0 name ib0.8012 type ipoib pkey 0x8012
  ip addr add 10.10.12.100/24 dev ib0.8012
  ip link set ib0.8012 up
  ```
- **在客户 A（机 1–4）上**（只起 `ib0.8011`）：
  ```bash
  ip link add link ib0 name ib0.8011 type ipoib pkey 0x8011
  ip addr add 10.10.11.11/24 dev ib0.8011   # 机 1–4 依次配 .11 – .14
  ip link set ib0.8011 up
  ```
- **在客户 B（机 5–8）上**（只起 `ib0.8012`）：
  ```bash
  ip link add link ib0 name ib0.8012 type ipoib pkey 0x8012
  ip addr add 10.10.12.15/24 dev ib0.8012   # 机 5–8 依次配 .15 – .18
  ip link set ib0.8012 up
  ```

#### 第 3 步：存储软件绑定与数据层隔离（以 Lustre 为例）

- **存储服务器** `/etc/modprobe.d/lnet.conf` 同时监听两个 LNet：
  ```text
  options lnet networks="o2ib1(ib0.8011),o2ib2(ib0.8012)"
  ```
- **客户 A（机 1–4）** 仅绑定 `o2ib1` 并挂载专属子目录：
  ```text
  options lnet networks="o2ib1(ib0.8011)"
  ```
  ```bash
  mount -t lustre 10.10.11.100@o2ib1:/lustre/tenantA /mnt/data
  ```
- **客户 B（机 5–8）** 仅绑定 `o2ib2` 并挂载专属子目录：
  ```text
  options lnet networks="o2ib2(ib0.8012)"
  ```
  ```bash
  mount -t lustre 10.10.12.100@o2ib2:/lustre/tenantB /mnt/data
  ```

> **别漏了文件系统层权限控制！**
> IB P_Key 只做网络层隔离；因为两家租户连的是同一套存储后端，必须在存储侧补齐命名空间隔离，防止租户修改挂载路径偷看彼此数据：
> - **Lustre**：配置 **`nodemap`**，把 `10.10.11.0/24@o2ib1` 强制绑定到 `/tenantA` 子目录并开启 `root_squash`，`10.10.12.0/24@o2ib2` 绑定到 `/tenantB`；
> - **GPFS（IBM Storage Scale）**：划分独立 **Fileset** 或独立文件系统，按节点组限制挂载权限；
> - **Weka**：直接创建独立 **Organization（多租户组织）**、独立 Filesystem 与鉴权 Token。

---

## 六、实战案例三：故障机零影响临时断网（交换机端口 Disable）

如果线上集群正在默认 `0x7fff` 上跑着大型训练任务，你只是想**立刻把某台故障机（如上述 8 卡机器）踢出 IB 网络**，不要修改 `partitions.conf`，直接禁用其 8 张卡对端的交换机端口即可，对现网其他作业零影响：

```bash
# 1. 在 SM / 管理节点反查这 8 个 GUID 连在哪些交换机(SW LID)的哪个端口
ibnetdiscover -p | grep -iE "8c913a03002bf480|f0bc500300a7bbe0|c470bd0300345416|8c913a03002bf460|2c9d9003004e3c2a|c470bd030034aebe|8c913a03002bf4f8|c470bd030031352a"

# 2. 按查出的 8 组 <Switch_LID> <Switch_Port> 逐一关闭端口（也可直接进交换机 CLI shutdown）
ibportstate <Switch_LID> <Switch_Port> disable

# 故障修复后恢复接入
ibportstate <Switch_LID> <Switch_Port> enable
```

---

## 七、主机验收、业务参数适配与高频踩坑清单

### 1. 核查主机侧 8 张卡全部生效

在机 1 上执行：

```bash
grep -v '^0x0000$' /sys/class/infiniband/ib400gp*/ports/1/pkeys/*
```

确认 `ib400gp1` – `ib400gp8` **全部 8 张卡**都看到预期结果：

```text
/sys/class/infiniband/ib400gp1/ports/1/pkeys/0:0x7fff   # 默认分区已降级为 limited
/sys/class/infiniband/ib400gp1/ports/1/pkeys/1:0x8001   # TenantA 分区 full
...
/sys/class/infiniband/ib400gp8/ports/1/pkeys/0:0x7fff
/sys/class/infiniband/ib400gp8/ports/1/pkeys/1:0x8001
```

### 2. 连通性与隔离双向压测验收

用 `perftest` 指定 `--pkey_index=1`（对应上面查到的 `pkeys/1`）：

```bash
# 在同组节点（机 1）启动服务端
ib_write_bw -d ib400gp1 --pkey_index=1

# 在同组节点（机 2）测试：应正常建立连接并跑满 400G 线速
# 在跨组节点（机 5）测试：应建链失败或超时（确认隔离生效）
ib_write_bw -d ib400gp1 --pkey_index=1 <机1管理网IP>
```

### 3. NCCL / UCX 业务参数适配

由于 `pkeys/0` 已降级为 `limited`，业务跑多机训练时需要指定新分区：

```bash
# 客户 A（机 1–4）跑 NCCL 训练/压测
export NCCL_IB_HCA=ib400gp1,ib400gp2,ib400gp3,ib400gp4,ib400gp5,ib400gp6,ib400gp7,ib400gp8
export NCCL_IB_PKEY=0x0001   # ⚠️ 必须传低 15 位值 0x0001，不要写 0x8001！

# 若使用 UCX / OpenMPI
export UCX_IB_PKEY=0x8001    # 按实际 UCX 版本确认写 0x8001 或 0x0001
```

> **特别提醒**：`NCCL_IB_PKEY` 要求填写 **15-bit 分区值（如 `0x0001`）**，不要带最高位 `0x8000`；填成 `0x8001` 在多数 NCCL 版本中会导致匹配失败无法建链。

---

### 4. 生产运维 7 大高频踩坑速查表

| 编号 | 常见踩坑 | 后果 | 正确做法 |
| :---: | :--- | :--- | :--- |
| 1 | 现网正在默认 `0x7fff` 跑训练时直接改 `ALL=limited` | 在途训练任务瞬间断链失败 | 安排维护窗口切换；仅临时踢出故障机时改用交换机端口 `disable` |
| 2 | 只建新 P_Key，忘了收敛 `0x7fff`（或把 `0x7fff` 彻底删除） | 忘收敛则隔离失效；彻底删除则节点无法查 SA 导致建链异常 | 统一写 `Default=0x7fff, ipoib : SELF=full, ALL=limited;` |
| 3 | 把 OpenSM 直接装在某台 GPU 业务机（如机 4）上 | `SELF=full` 会赋予机 4 默认分区 `full` 权限，穿透隔离直连机 5–8 | 将 SM 独立部署在管理节点、UFM 服务器或交换机内置 SM 上 |
| 4 | 主备 HA OpenSM 只改了主节点配置 | 主备切换后隔离策略瞬间回退失效 | 所有 SM 节点同步修改 `partitions.conf` 并全部 reload |
| 5 | 8 卡机器漏写个别 Port GUID | 留下跨区逃生通道，或导致 8 轨 NCCL 通信缺轨卡死 | 使用 `ibstat` 脚本文本提取，变更后全量核查 `ib400gp*/ports/1/pkeys/*` |
| 6 | 给需要跑 Linux IPoIB 的存储客户端配 `limited` | Linux `ib_ipoib` 驱动强制要求 `0x8000` full 位，子接口起不来 | Lustre/GPFS 等依赖 IPoIB 的存储采用“存储跨双 P_Key（全 `full`）+ 关闭 `ip_forward`” |
| 7 | 误以为 P_Key 能隔离带宽抖动，或忽略 SHARP 冲突 | 共享 Spine 上大流量训练仍会互相拥塞；SHARP 聚合树跨区报错 | 需要性能隔离时叠加 SL-to-VL（QoS）或独立 Leaf 物理隔离；SHARP 需与 P_Key 一致（测试初期可先设 `NCCL_SHARP_DISABLE=1`） |
