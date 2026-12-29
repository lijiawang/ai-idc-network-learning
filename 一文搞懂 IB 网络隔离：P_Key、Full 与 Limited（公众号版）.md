# 一文搞懂 IB 网络隔离：P_Key、Full 与 Limited

机房里接好 **8 台 8 卡 400G InfiniBand（IB）服务器**，网线一插，默认全网两两随便通。

现在业务提了个很常见的需求：

> **把机 1–4 分给客户 A 跑训练，机 5–8 分给客户 B，两组绝对不能互通；如果还要共用一套 IB 共享存储，也不能让两家客户借道存储网互访。**

在以太网里，大家第一反应是划 VLAN。在 IB 网络里，对应的底层机制叫 **P_Key（Partition Key，分区键）**，核心就三个概念：**P_Key、Full、Limited**。

这篇文章结合 **4 张图 + 真实 8 卡机器配置**，从“为什么同一个房间会有两个编号”一直讲到“多租户共享存储的实战避坑”，帮你彻底吃透 IB 网络隔离。

---

## 一、P_Key、Full 与 Limited：先搞懂“房卡”逻辑

### 1. 用“大客厅 + 小房间”理解 IB 默认互通与隔离

刚搭好 IB 网络时，Subnet Manager（SM，如 OpenSM 或 NVIDIA UFM）默认会建一个**“大客厅”（默认分区 `0x7fff`）**。

你的 8 台机器（64 张 IB 网卡）全都挤在这个大客厅里，且默认都是 **`Full`**（随便串门），所以谁都能连谁。

想要做隔离，核心只有两步：

1. **把大客厅（`0x7fff`）禁言**：把所有计算节点改成 **`Limited`**，只保留 SM 管理节点是 `Full`。
   - *为什么不能直接删掉 `0x7fff`？* 因为所有节点都要靠默认分区 `0x7fff` 访问 SM/SA（查路由、加入组播），删掉会导致建链异常。改成 `Limited` 后，每台机器仍能找 SM 领路由，但彼此之间说不上话。
2. **建独立小房间（自定义 P_Key，如 `0x0001`、`0x0002`）**：把需要互通的服务器拉进同一个房间，赋予 **`Full`** 权限。

---

### 2. 为什么同一个 `0001` 房间，网卡里一个显示 `0x8001`、一个显示 `0x0001`？

很多新手第一次查网卡 P_Key 表时都会懵：不是说都在 `0001` 房间吗，怎么冒出来个 `8`？

其实 **`0x8001` 和 `0x0001` 不是两个不同的房间，而是同一个 `0001` 房间的两种身份房卡**。

IB 的 P_Key 是 **16 位二进制（4 位十六进制）**，硬件把“身份”和“房间号”直接拼进了同一个数字：

- **低 15 位**：代表**房间号**（分区 ID，自定义范围 `0x0001`–`0x7ffe`，默认分区 `0x7fff`）；
- **最高 1 位（`0x8000`）**：代表**成员权限**——`1` 是 **Full**，`0` 是 **Limited**。

把 4 位十六进制展开成 16 位二进制（每 4 位二进制 = 1 位十六进制），一眼就懂为什么多了个 `8`：

```text
0001 房间 · Limited： 0000 0000 0000 0001  →  0x0001  （最高位=0，前四位 0000 = 0）
0001 房间 · Full   ： 1000 0000 0000 0001  →  0x8001  （最高位=1，前四位 1000 = 8）

默认 7fff · Limited： 0111 1111 1111 1111  →  0x7fff  （最高位=0，前四位 0111 = 7）
默认 7fff · Full   ： 1111 1111 1111 1111  →  0xffff  （最高位=1，前四位 1111 = f）
```

> **一秒心算口诀**：同一个房间里，**转成 Full = 十六进制第一位直接 `+ 8`**（`0+8=8`，`7+8=15` 即 `f`）。

*为什么要拼成一个数字？* 因为 400G IB 网卡和交换机追求纳秒级超低延迟，每个数据包头部都会直接带上这 16 位 P_Key。芯片收到包不用查额外权限表，1 个硬件周期就能做完两步判断：**先砍掉最高位比房间号，再看双方最高位有没有 `1`**。

---

### 3. `Full` 与 `Limited` 的 3 条通信铁律

大白话区分两种身份：

- **`Full`（完全成员）**：**“谁都能连”**——同房间里，既能连 Full，也能连 Limited。
- **`Limited`（受限成员）**：**“只能连 Full，不能互相连”**——就像酒店住客，都能找前台（Full），但住客之间不能互相串门。

![一图看懂 InfiniBand P_Key：Full 与 Limited 规则](assets/ib-isolation/01-pkey-full-limited-rules.png)

> **铁律口诀**：先看**低 15 位房间号**——房间不同绝对不通；房间相同，至少有一方是 **Full** 才通，两边都是 **Limited** 就不通。

---

## 二、实战：8 台 8 卡 400G IB 服务器怎么拆成 4+4 隔离？

### 1. 第一条铁律：一台 8 卡机 = 8 个 Port GUID，必须打包配置

IB 分区按 **Port GUID（网卡端口维度）** 生效。一台 8 卡 400G NDR 服务器执行 `ibstat | grep -E "CA '|Port GUID"`，会看到 8 个独立端口：

```text
CA 'ib400gp1'   Port GUID: 0x8c913a03002bf480
CA 'ib400gp2'   Port GUID: 0xf0bc500300a7bbe0
CA 'ib400gp3'   Port GUID: 0xc470bd0300345416
CA 'ib400gp4'   Port GUID: 0x8c913a03002bf460
CA 'ib400gp5'   Port GUID: 0x2c9d9003004e3c2a
CA 'ib400gp6'   Port GUID: 0xc470bd030034aebe
CA 'ib400gp7'   Port GUID: 0x8c913a03002bf4f8
CA 'ib400gp8'   Port GUID: 0xc470bd030031352a
```

划分区时，**这 8 个 Port GUID 必须全部配进目标分区**——漏掉任意一张卡，要么留下跨区“逃生通道”，要么导致 8 轨 NCCL 训练缺轨卡死。

把机 1–4 和机 5–8 拆成 4+4 隔离后的整体结构如下：

![8 台 8 卡 IB 服务器拆成 4+4 隔离架构图](assets/ib-isolation/02-8nodes-split-4plus4.png)

### 2. OpenSM 配置怎么写？（`/etc/opensm/partitions.conf`）

OpenSM 支持**同一个分区拆成多行书写**（一行一台机器，清晰不易错，每行末尾必须带分号 `;`）：

```text
# 1. 大客厅禁言：仅 SM 自身(SELF)为 full，所有计算节点为 limited
Default=0x7fff, ipoib : SELF=full, ALL=limited;

# 2. 小房间 A（0x0001）：机 1–4 共 32 张卡，全部设为 full
# 机 1（真实 8 个 GUID 示例）
TenantA=0x0001, ipoib, mtu=5 : 0x8c913a03002bf480=full, 0xf0bc500300a7bbe0=full, 0xc470bd0300345416=full, 0x8c913a03002bf460=full, 0x2c9d9003004e3c2a=full, 0xc470bd030034aebe=full, 0x8c913a03002bf4f8=full, 0xc470bd030031352a=full;
# 机 2–4 按同样格式各写一行（OpenSM 会自动合并到 0x0001）
TenantA=0x0001 : <机2的8个GUID>=full;

# 3. 小房间 B（0x0002）：机 5–8 共 32 张卡，全部设为 full
# （如果只想让机 1–4 互通、机 5–8 彻底孤立，直接删掉这几行即可）
TenantB=0x0002, ipoib, mtu=5 : <机5的8个GUID>=full;
TenantB=0x0002 : <机6–8按同样格式各写一行>;
```

顺手拆解配置里最容易让人犯迷糊的 3 个词：

- **分区名（`TenantA` / `GroupA` / `IsolatedGroup`）**：纯粹是自定义备注名，底层完全没区别，真正生效的是后面的 `0x0001`（只有第一行 `Default=0x7fff` 固定对应默认分区）。
- **`ipoib`**：告诉 OpenSM 为该分区创建 IPoIB 广播组。如果纯跑原生 RDMA（NCCL 等）不配 IPoIB，可以省略。
- **`mtu=5`**：不是 5 字节，而是 IB 对 MTU 的枚举编码（`1`=256B，`2`=512B，`3`=1024B，`4`=2048B，**`5`=4096B**），用来让 IPoIB 组播组也跑到 4K MTU，对应 `ibv_devinfo` 里看到的 `active_mtu: 4096 (5)`。

*(如果集群由 **NVIDIA UFM** 管理，不要手改 OpenSM 文件，改 `/opt/ufm/files/conf/partitions.conf.user_ext` 并执行 `/opt/ufm/scripts/sync_partitions_conf.sh`，或直接在 UFM Web UI 配置。)*

### 3. 热重载、核查与业务适配

在 SM 节点热重载配置（主备 HA 架构务必两边同步）：

```bash
kill -HUP $(pidof opensm)
```

在机 1 上确认 8 张卡全部收到新房卡：

```bash
grep -v '^0x0000$' /sys/class/infiniband/ib400gp*/ports/1/pkeys/*
# 预期每张卡都能看到：pkeys/0 为 0x7fff (limited)，pkeys/1 为 0x8001 (full)
```

验证连通性与跑多机训练：

```bash
# 1. perftest 双向验证（同组机 1–4 应跑满 400G，跨组连机 5 应超时失败）
ib_write_bw -d ib400gp1 --pkey_index=1

# 2. 机 1–4 跑 NCCL 训练时显式指定小房间
export NCCL_IB_PKEY=0x0001   # ⚠️ 必须传低 15 位 0x0001，不要写 0x8001！
```

---

## 三、90% 的人都会绕晕的 2 个关键坑

### 坑 1：“机 4 有 Full、机 5 有 Limited，为什么他俩还是不通？”

假设只建了小房间 A（机 1–4），没建小房间 B（让机 5–8 彻底孤立）。很多人对照第一张表会疑惑：“刚才不是说 `Full ↔ Limited` 能通吗？”

**答案：绝对不通！** 因为 **`Full` 和 `Limited` 是机器在“某一个房间里”的身份，不是整台机器的全局标签**。

![机 4 有 Full、机 5 有 Limited，为什么还是不通](assets/ib-isolation/03-why-node4-cant-reach-node5.png)

- 机 4 的 `Full` 是 **`0001` 房间**的，机 5 的 `Limited` 是 **`7fff` 房间**的 → **房间号不同，硬件直接拦掉**；
- 两台机唯一共有的房间是 **`7fff`**，但在这个房间里双方都是 **`Limited`** → **`Limited ↔ Limited`，照样拦掉**！

### 坑 2：两种“看似省事、实则漏风”的错误做法

1. **想偷懒，让老集群继续留在 `0x7fff=full`，只把隔离节点在 `0x7fff` 改成 `limited`**：**绝对不行！** 因为都在 `0x7fff` 同一个房间里，`Full ↔ Limited` 依然互通，隔离形同虚设。
2. **把 OpenSM 直接装在机 1–4 某台业务机上**：`SELF=full` 会赋予这台业务机默认分区的 `full` 身份，导致它能绕过隔离直连机 5–8。SM 应独立部署在管理节点、UFM 或交换机内置 SM 上。

---

## 四、进阶实战：`Limited` 最值钱的用法与共享 IB 存储

既然多机训练分组全用 `Full`，IB 专门发明 `Limited` 到底最适合什么场景？

核心就一句话：**让多组互不信任的机器，共享同一个中心公共资源，但彼此绝不串通。**

- **共用 SM 管理节点**：即前面的 `Default=0x7fff : SELF=full, ALL=limited;`；
- **多租户共享同一套 IB 高速存储**（Lustre / GPFS / Weka）：存储是 `Full`，客户 A 和客户 B 都是 `Limited`；
- **统一监控 / 网关 / 单机推理沙箱**：节点只需要连接中心服务，彻底封死东西向横向移动。

但在**多租户共享 IB 存储**落地时，有一个极容易踩的**内核级硬坑**，先看架构对比：

![多租户共享 IB 存储的两种隔离架构对比](assets/ib-isolation/04-shared-storage-isolation.png)

### 方案 A：单分区 `Storage=0x0010`（存储 Full + 客户 A/B Limited）

适合**纯原生 IB RDMA 客户端**（不依赖 Linux 内核 IPoIB 网卡）。配置非常直观：

```text
# 存储服务器写 =full，客户 A（机 1–4）和客户 B（机 5–8）全部写 =limited
Storage=0x0010, defmember=limited : <存储节点GUID>=full;
Storage=0x0010 : <机1–4连存储的GUID>=limited;
Storage=0x0010 : <机5–8连存储的GUID>=limited;
```

### 方案 B（Lustre / GPFS 生产首选）：存储服务器跨双 P_Key（全 Full）

为什么生产里的 Lustre / GPFS 更常用右边方案？因为 **Linux 原生内核的 `ib_ipoib` 驱动强制要求 `Full`（`0x8000` 位）才能创建子网卡和做 ARP 广播**，给客户端配 `Limited` 根本起不来 `ib0.xxxx` 网卡！

成熟的避坑架构是给客户 A、B 各自建一个**全 `Full` 的存储接入分区**，让存储服务器同时加入两边：

1. **OpenSM 拆两个存储区**：
   - `StorageA=0x0011`：存储节点 `full` + 客户 A（机 1–4）`full`
   - `StorageB=0x0012`：存储节点 `full` + 客户 B（机 5–8）`full`
2. **存储服务器关掉 IP 转发**（`sysctl -w net.ipv4.ip_forward=0`，严防存储机变成路由器），分别拉起 `ib0.8011`（`10.10.11.0/24`）和 `ib0.8012`（`10.10.12.0/24`）两个子接口，Lustre LNet 同时监听两个网络（`o2ib1` / `o2ib2`）。
3. **补齐数据层权限隔离**：P_Key 只隔离网络，不隔离文件系统目录。存储侧还需配合 **Lustre `nodemap` + 子目录挂载**、**GPFS Fileset** 或 **Weka 多租户（Organization）**，防止客户 A 改挂载路径看到客户 B 的数据。

---

## 五、附赠“零影响断网法”与上线前 5 条速查清单

### 临时踢出故障机，千万别直接动 `partitions.conf`
如果线上正在默认 `0x7fff` 上跑着大规模训练任务，你只是想把某台故障 8 卡机立刻踢出 IB 网络，直接关掉它 8 张卡对端的交换机端口即可，对现网零影响：

```bash
# 查出 8 张卡对应的交换机 LID 和端口号，逐一 disable（恢复改 enable）
ibnetdiscover -p | grep -iE "8c913a03002bf480|f0bc500300a7bbe0|..."
ibportstate <Switch_LID> <Switch_Port> disable
```

### 上线前 5 条必查清单

1. **选维护窗口**：老集群若正在默认 `0x7fff` 上跑业务，收敛 `0x7fff` 会中断在途任务。
2. **主备 SM 必须同步**：HA 架构下漏改备机，一旦发生主备切换，隔离策略会瞬间失效。
3. **核对每台机的全部网卡**：用 `grep -v '^0x0000$' /sys/class/infiniband/*/ports/1/pkeys/*` 逐卡核对，一张都不能漏。
4. **`NCCL_IB_PKEY` 填低 15 位**：填 `0x0001`，不要写成 `0x8001`。
5. **P_Key 只隔连通性，不隔带宽拥塞**：两组大流量训练如果共用 Spine 交换机、担心互相造成拥塞抖动，还需进一步配合 **SL/VL（QoS）** 或做 **独立 Leaf 物理隔离**。
