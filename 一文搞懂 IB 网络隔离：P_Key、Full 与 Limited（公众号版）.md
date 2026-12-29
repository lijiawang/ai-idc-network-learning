# 一文搞懂 IB 网络隔离：P_Key、Full 与 Limited

机房里有 **8 台 8 卡 400G InfiniBand（IB）服务器**，网线一插，默认全网两两互通。

现在业务提了个需求：

> **把机 1~4 分给客户 A 跑训练，机 5~8 分给客户 B，两组绝对不能互通；如果还要共用一套 IB 共享存储，也不能让两家客户借道存储网互相访问。**

在以太网里，大家第一反应是划 VLAN。

在 IB 网络里，对应的机制叫 **P_Key（Partition Key，分区键）**。

这篇不堆协议术语，用**大白话 + 4 张图**，把 P_Key、`Full` 与 `Limited`、以及 8 卡机器和共享存储的隔离做法一次讲明白。

---

## 一、先记住一个比喻：大客厅 + 小房间

刚搭好 IB 网络时，Subnet Manager（SM，如 OpenSM 或 NVIDIA UFM）默认建了一个**“大客厅”（编号 `0x7fff`）**。

你的 8 台机器（共 64 张 IB 网卡）全都挤在这个大客厅里，而且默认都是 **`Full`**（随便串门），所以谁都能连谁。

想要隔离，核心思路只有两步：

1. **把大客厅（`0x7fff`）禁言**：把所有计算节点改成 **`Limited`**（只能听管理员 SM 发路由，不能互相搭话）；
2. **建独立的小房间（如 `0x0001`、`0x0002`）**：把要互通的机器拉进同一个小房间，设为 **`Full`**。

### `Full` 和 `Limited` 到底是什么？

P_Key 是一个 16 位十六进制数，拆成两半看就行：

- **低 15 位**：代表**房间号**（比如 `0x0001`、`0x7fff`）；
- **最高 1 位（`0x8000`）**：代表**成员权限**——`1` 是 **Full**，`0` 是 **Limited**。

所以你在网卡里看到的数值，一眼就能分清身份：

| 配置写法 | 网卡里实际显示 | 含义 |
| :--- | :--- | :--- |
| 分区 `0x0001` 配 `full` | **`0x8001`** | `0001` 房间的 Full |
| 分区 `0x0001` 配 `limited` | **`0x0001`** | `0001` 房间的 Limited |
| 默认 `0x7fff` 配 `full` | **`0xffff`** | `7fff` 房间的 Full |
| 默认 `0x7fff` 配 `limited` | **`0x7fff`** | `7fff` 房间的 Limited |

在**同一个房间**里，只有 3 条硬件铁律：

![一图看懂 InfiniBand P_Key：Full 与 Limited 规则](assets/ib-isolation/01-pkey-full-limited-rules.png)

一句话记死：

> **先看房间号（低 15 位）相不相同——房间不同绝对不通；房间相同，至少有一方是 Full 才通，双方都是 Limited 就不通。**

---

## 二、实战：8 台 8 卡 IB 机器怎么拆成 4+4？

先看一台真实 8 卡 400G IB 服务器的 `ibstat | grep -E "CA '|Port GUID"` 输出：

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

> **关键提醒**：IB 分区按 **Port GUID（端口维度）** 生效。一台 8 卡服务器有 8 个 Port GUID，**必须打包一起配**，漏掉任意一张卡都会留出“逃生通道”或导致多机训练缺轨挂死。

要把 **机 1~4** 和 **机 5~8** 拆成 4+4 两组隔离，最终结构长这样：

![8 台 8 卡 IB 服务器拆成 4+4 隔离架构图](assets/ib-isolation/02-8nodes-split-4plus4.png)

### 1. 写入 OpenSM 配置（`/etc/opensm/partitions.conf`）

同一分区可以**一行写一台机器**，OpenSM 会自动合并（每行结尾必须带分号 `;`）：

```text
# 1. 大客厅禁言：仅 SM 管理员(SELF)为 full，所有 8 台机为 limited
Default=0x7fff, ipoib : SELF=full, ALL=limited;

# 2. 小房间 A（0x0001）：机 1~4 共 32 张卡，全部 full
TenantA=0x0001, ipoib, mtu=5 : 0x8c913a03002bf480=full, 0xf0bc500300a7bbe0=full, ...;
TenantA=0x0001 : <机2的8个GUID>=full, ...;
TenantA=0x0001 : <机3的8个GUID>=full, ...;
TenantA=0x0001 : <机4的8个GUID>=full, ...;

# 3. 小房间 B（0x0002）：机 5~8 共 32 张卡，全部 full
# （如果只想让机 1~4 互通、机 5~8 彻底孤立，直接删掉这几行即可）
TenantB=0x0002, ipoib, mtu=5 : <机5的8个GUID>=full, ...;
TenantB=0x0002 : <机6~8按同样格式各写一行>;
```

顺手解释两个最常被问到的词：
- **`TenantA` / `GroupA` / `IsolatedGroup` 有区别吗？** 没区别，纯粹是自定义备注名，真正生效的是后面的 `0x0001`。
- **`ipoib, mtu=5` 是啥？** `ipoib` 表示开启 IPoIB 广播组（纯 RDMA 不用 IPoIB 可不写）；`mtu=5` 不是 5 字节，而是 IB 的 MTU 编号（`4`=2048B，**`5`=4096B**）。

**懒人命令**：不想手动敲 64 个 GUID，直接在每台机器上执行下面一行，把输出粘进配置文件即可：

```bash
ibstat | awk '/Port GUID:/ {printf "%s=full, ", $3}' | sed 's/^/TenantA=0x0001 : /; s/, $/;\n/'
```

*(如果集群使用 **NVIDIA UFM**，不要直接改 OpenSM 文件，改 `/opt/ufm/files/conf/partitions.conf.user_ext` 并运行 `/opt/ufm/scripts/sync_partitions_conf.sh`，或直接在 UFM Web UI 里配。)*

### 2. 热重载并验证

在 SM 节点执行重载（主备 HA 记得两边同步）：

```bash
kill -HUP $(pidof opensm)
```

在机 1 上检查 8 张卡是否全部生效：

```bash
grep -v '^0x0000$' /sys/class/infiniband/ib400gp*/ports/1/pkeys/*
```

看到 `pkeys/0` 变成 `0x7fff`（limited）、`pkeys/1` 出现 `0x8001`（full），就说明下发成功了。

### 3. 跑业务时别忘指定小房间

```bash
# 机 1~4 跑 NCCL 训练/压测时加上：
export NCCL_IB_PKEY=0x0001   # 注意：填低 15 位 0x0001，不要填 0x8001！

# 用 perftest 验证同组通、跨组不通（--pkey_index=1 对应上面的 pkeys/1）
ib_write_bw -d ib400gp1 --pkey_index=1
```

---

## 三、最容易绕晕的坑：机 4 有 Full、机 5 有 Limited，为什么还是不通？

很多人看完第一张表都会问一个经典问题：

> “如果只让机 1~4 互通、机 5~8 孤立——机 4 是 Full，机 5 是 Limited，前面不是说 `Full ↔ Limited` 互通吗，那机 4 岂不是能访问机 5？”

**答案：绝对不能！**

原因很简单：**`Full` 和 `Limited` 是机器在“某一个房间里”的身份，不是整台机器的唯一标签。**

把机 4 和机 5 手里的钥匙摆出来对比，一秒就通了：

![机 4 有 Full、机 5 有 Limited，为什么还是不通](assets/ib-isolation/03-why-node4-cant-reach-node5.png)

- 机 4 的 Full 在 **`0001` 房间**，机 5 的 Limited 在 **`7fff` 房间** → 房间号对不上，直接拦截；
- 两者唯一共有的房间是 **`7fff`**，但在这个房间里双方都是 **Limited** → `Limited ↔ Limited`，依然拦截！

*(唯一前提：OpenSM 管理服务不要直接装在机 1~4 业务机上，否则 `SELF=full` 会让那台业务机在 `7fff` 里获得管理员 Full 权限。)*

---

## 四、进阶实战：两家客户共享同一套 IB 存储，怎么隔离？

既然前面专门设计了 `Limited`，它最值钱的场景其实就一句话：

> **让多组互不信任的机器，共享同一个“中心资源”（如 IB 存储、SM、网关），但彼此之间绝不串通。**

比如：客户 A（机 1~4）和客户 B（机 5~8）要同时读写同一套 **Lustre / GPFS / Weka** 高速存储，怎么做？

这里有一个**生产极易踩的硬坑**，先看架构对比图：

![多租户共享 IB 存储的两种隔离架构对比](assets/ib-isolation/04-shared-storage-isolation.png)

### 方案 A：单分区 `Storage=0x0010`（存储 Full + 客户 A/B Limited）

适合**不依赖 Linux 内核 IPoIB 网卡**的纯原生 RDMA 存储客户端，在 `partitions.conf` 里追加：

```text
# 存储节点 =full，客户 A（机1~4）和客户 B（机5~8）全部 =limited
Storage=0x0010, defmember=limited : <存储节点GUID>=full;
Storage=0x0010 : <机1~4连存储的GUID>=limited;
Storage=0x0010 : <机5~8连存储的GUID>=limited;
```

### 方案 B（Lustre / GPFS 生产首选）：存储服务器跨双 P_Key（全 Full）

为什么生产里常选方案 B？因为 **Linux 原生内核的 `ib_ipoib` 驱动强制要求 `Full`（`0x8000` 位）才能创建 IPoIB 子接口**，给客户端配 `Limited` 根本起不来 `ib0.xxxx` 网卡！

成熟的避坑做法是给客户 A、B 各自建一个存储分区（`0x0011` 和 `0x0012`），让存储服务器同时作为两边的 `Full` 成员：

1. **OpenSM 里拆两区**：
   - `StorageA=0x0011`：存储节点 `full` + 客户 A `full`
   - `StorageB=0x0012`：存储节点 `full` + 客户 B `full`
2. **存储服务器关掉 IP 转发**（`sysctl -w net.ipv4.ip_forward=0`），分别起 `ib0.8011`（`10.10.11.0/24`）和 `ib0.8012`（`10.10.12.0/24`）子接口，Lustre LNet 同时监听 `o2ib1` 与 `o2ib2`。
3. **补齐数据层权限**：网络隔离防互访，存储侧还要配合 **Lustre `nodemap` + 子目录挂载**、**GPFS Fileset** 或 **Weka 租户**，防止客户 A 改挂载路径看到客户 B 的数据集。

---

## 五、最后送你 1 个“零影响土办法” + 5 条上线避坑清单

### 临时把故障机踢出 IB 网，别动 `partitions.conf`！
如果线上正在默认 `0x7fff` 上跑大训练任务，你只是想把某台故障 8 卡机立刻踢出 IB 网络，**千万别直接改默认分区**——直接找到它 8 张卡对端的交换机端口关掉就行，对现网零影响：

```bash
# 查这台机器 8 个 GUID 连在哪台交换机的哪个端口
ibnetdiscover -p | grep -iE "8c913a03002bf480|f0bc500300a7bbe0|..."
# 逐个关闭对端交换机端口（恢复把 disable 改 enable）
ibportstate <Switch_LID> <Switch_Port> disable
```

### 上线前 5 条速查清单

1. **选维护窗口**：老集群如果正在默认 `0x7fff` 上跑作业，把 `0x7fff` 改成 `limited` 会中断在途任务。
2. **主备 SM 必须同步**：HA 架构下漏改备节点，一旦主备切换，隔离策略立刻失效。
3. **别漏任何一张卡**：8 卡机 8 个 GUID 全核对，`grep -v '^0x0000$' /sys/class/infiniband/*/ports/1/pkeys/*` 逐台确认。
4. **`NCCL_IB_PKEY` 填低 15 位**：填 `0x0001`，不要写成 `0x8001`。
5. **P_Key 只隔连通性，不隔带宽拥塞**：如果两组大流量训练共用 Spine 交换机、担心互相抖动，还需要配合 **SL/VL（QoS）** 或做 **独立 Leaf 物理隔离**。
