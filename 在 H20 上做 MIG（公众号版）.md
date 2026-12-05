# 如何把一张 GPU 切成多张小卡？以 H20 为例讲 MIG

运维 AI 集群或者自己租 GPU 服务器，大概都见过这种浪费：一张 96GB 的 NVIDIA H20，上面只跑着一个占 4GB 显存的 Embedding 服务，剩下 90 多 GB 显存和绝大部分算力都在空转。

要把一张大卡安全地切成多张互不干扰的小卡，NVIDIA 官方给出的硬件级方案叫 **MIG（Multi-Instance GPU）**。

先给结论：**MIG 的操作流程是跨型号通用的**。只要这张卡支持 MIG，都是同一套命令——查状态 → 开 MIG → 看 profile → 建实例（GI / CI）→ 先删 CI 再删 GI → 关 MIG 恢复整卡。真正会跟着卡型变化的，只有每份切片的规格和数量，以及切换模式后要不要做 GPU reset（Ampere 如 A100/A30 往往要复位或重启才生效，Hopper 及之后通常立即生效）。

本文以一块实测的 **NVIDIA H20（96GB）** 为例，从硬件隔离原理、8 格位置轴讲起，带你走完均匀切分、分步删除、混合切分与清场全流程，最后补上 **MIG 与 Time-Slicing / MPS / 软件切分的选型对比**，以及 **重启持久化与 Kubernetes 接入配置**，帮你一次把单机实操和生产落地思路拉通。

## 01 为什么不直接把几个任务硬塞到同一张卡？

假设手头有三个很常见的轻量业务：

- 轻量 Embedding 服务：约 4GB 显存、一成算力
- 算法同学的 Jupyter：写代码时利用率接近 0，偶尔跑一下占 8GB
- 中小模型在线推理：峰值约 15GB 显存

但在直接把卡交给容器或 Kubernetes 时，GPU 的最小分配单位往往就是「一整张卡」。第一个业务只要 4GB，却独占一张 96GB 的 H20，其余资源只能干瞪眼。

有人会问：CPU 一直都能多进程共享，为什么不把这三个任务直接塞到同一张 GPU 上？

硬塞可以跑，但很快会遇到三个现实问题：

- **显存互相踩踏**：GPU 显存不像系统内存那样方便 swap 到磁盘。一个任务突然多申请一点显存，不仅自己 OOM，还可能把同卡上正在提供服务的业务一起拖垮。
- **延迟被隔壁带飞（噪声邻居）**：多个任务同时抢同一套 SM 和显存带宽。平时 P99 只有 20ms 的在线推理，隔壁跑个测试脚本，延迟可能瞬间抖到 200ms。
- **故障隔离不开**：某个进程如果触发严重的 GPU 硬件或驱动错误（比如常见 Xid），同卡上的其他进程往往一起遭殃。

所以，真正要解决的不是「把任务挤在一起」，而是把一张大卡切成几张**互相隔离的小卡**。切分通常有软件和硬件两条路，下面先拆透 NVIDIA 官方的硬件级方案：MIG。

## 02 什么是 MIG？硬件隔离到底隔了什么

MIG 全称 Multi-Instance GPU（多实例 GPU），从 NVIDIA Ampere 架构的数据中心 GPU（如 A100、A30）开始提供，之后的 Hopper（包括本文的 H20）以及更新架构都支持。

它做在 GPU 芯片内部，不是软件层面的限流，而是**在物理电路层面把整张卡拆成多个独立的 GPU 实例**：

- **计算单元（SM）**：每个实例拥有专属计算核心，互不抢占。
- **显存与显存控制器**：不仅显存容量独立，显存带宽通路（片上 crossbar、内存控制器、DRAM 地址总线）也单独划分。
- **二级缓存（L2 Cache）**：各自拥有独立的 L2 cache bank，不会互相刷掉缓存。
- **独立故障域**：单个实例的计算或显存异常通常被限制在自身故障域内，不会波及同卡其他实例（底层物理卡级的致命硬件故障除外）。

![图 1：多进程软隔离与 NVIDIA MIG 硬件级隔离对比](assets/h20-mig/mig-soft-vs-hard-isolation.png)

*图 1：多进程共享共用同一套 SM、L2 缓存与显存带宽，容易互相影响；MIG 在芯片内部把这些核心资源按物理边界切开，每个实例对上层而言都是一张独立小卡。*

正因为整条存储路径和计算核心都做了硬隔离，哪怕某个实例把自己的显存带宽和缓存打满，也不会拖垮同卡上另一个实例的吞吐和时延。切分完成后，在操作系统、Docker 容器以及 PyTorch / TensorFlow 眼里，每个 MIG 实例就是一张独立小卡，业务代码无需改动。

实操 MIG 时，有两个必须分清的对象：

- **GPU Instance（GI）**：按选定 profile 切出来的硬件分区，决定这份实例拥有多少显存、SM 和媒体引擎。
- **Compute Instance（CI）**：创建在 GI 内部的计算实例。要跑 CUDA，必须**既有 GI 又有 CI**；只打开 MIG 模式不建实例，或者只有 GI 没有 CI，都无法运行计算任务。

平时用 `nvidia-smi` 创建实例时常加 `-C` 参数，意思就是创建 GI 的同时按默认配置一并建好 CI。

从适用场景看，MIG 最适合单任务吃不满整卡的在线推理、开发调试和多租户隔离；如果是本身就要打满整卡算力和显存的大模型训练，通常不必切 MIG。

## 03 以这块 H20（96GB）为例：它能切成多大？

本次实操环境为一块 **NVIDIA H20（96GB 档，总显存 97871MiB，Hopper 架构）**，驱动版本 `570.195.03`，CUDA `12.8`，Persistence Mode 已开启。按 NVIDIA 官方手册，H20 启用 MIG 的最低要求是 CUDA 12 与 R535（不低于 `535.161.07`），当前环境完全满足。

既然是硬件级切分，就不能按任意大小随便切，必须沿着芯片预设的物理边界来划——这些预设规格叫做 **profile（配置模板）**。

在 NVIDIA 的 MIG 架构里，显存侧大约分成 8 份切片，计算侧最多 7 份，一张卡最多切出 7 个实例。这块 H20 96GB 恰好对得上这个结构（约 8 份 12GB 显存、最多 7 份计算），空闲时查询到的 7 种 profile 如下：

| Profile | ID | 最大实例数 | 显存（GiB） | SM | 引擎与用途说明 |
|---|---:|---:|---:|---:|---|
| `MIG 1g.12gb` | 19 | 7 | 11.75 | 8 | 常用最小切片，含 DEC/JPEG |
| `MIG 1g.12gb+me` | 20 | 1 | 11.75 | 8 | 比上者多 1 个 OFA（光流加速器） |
| `MIG 1g.24gb` | 15 | 4 | 23.62 | 12 | 1 份计算 + 2 份显存 |
| `MIG 2g.24gb` | 14 | 3 | 23.62 | 16 | 2 份计算 + 2 份显存 |
| `MIG 3g.48gb` | 9 | 2 | 47.38 | 32 | 3 份计算 + 4 份显存 |
| `MIG 4g.48gb` | 5 | 1 | 47.38 | 34 | 4 份计算 + 4 份显存 |
| `MIG 7g.96gb` | 0 | 1 | 95.12 | 78 | 整卡规格，含 1 个 OFA |

> 注：表中其余硬件引擎随切片规模大致等比增加（CE 为 1～8，DEC / JPEG 为 1～7），所有 profile 的硬件编码器 ENC 在这块 H20 上均为 0，P2P 列输出为 No。**不同型号甚至同一型号不同显存档位（如 A100 40G/80G、H200、H20 141GB）的 profile 名称与 ID 都会变化，千万不要互套这张表，一律以目标卡上 `nvidia-smi mig -lgip` 的实际输出为准。**

把 H20 这张卡想象成一条**长度为 8 的位置轴**（每格约 12GB 显存、计算侧最多 7 份），很多容易困惑的数字一下就通了：

![图 2：NVIDIA H20（96GB）MIG 位置轴与切分示意](assets/h20-mig/h20-mig-placement-axis.png)

*图 2：H20（96GB）的 placement 位置轴长度为 8，每格约 12GB 显存。切满 7 份 `1g.12gb` 会空出第 7 格；合理混切（如 `2g.24gb + 1g.12gb × 2 + 3g.48gb`）则可占满全部 8 格。*

对着这张表和位置轴，有 4 个新手最容易想当然的地方：

1. **7 份 `1g.12gb` 加起来不够 96GB**：本机每份 `1g.12gb` 为 11.75GiB，建满 7 份共 82.25GiB，对比整卡 `7g.96gb` 的 95.12GiB，大约会空出 1 份 12GB 显存分不出去。这是因为位置轴有 8 格，但计算切片上限是 7（`1g.12gb` 只能放在 0～6 号位）。
2. **同是 24GB 或 48GB，算力并不一样**：名称 `Xg.Ygb` 里，`Xg` 是计算切片份数，`Ygb` 是显存规模。在这块 H20 上，`1g.24gb` 是 12 个 SM、`2g.24gb` 是 16 个 SM；`3g.48gb` 是 32 个 SM、`4g.48gb` 是 34 个 SM。选规格不能只盯显存，更不能按 A100 的比例去心算。
3. **切得越碎，可用 SM 总数越低**：7 份 `1g.12gb` 合计 56 个 SM，少于整卡的 78 个 SM。这是 MIG 硬件物理边界带来的正常损耗。
4. **`1g.12gb+me` 多出来的是 OFA，不是普通解码器**：普通 `1g.12gb` 已经自带 DEC 和 JPEG，`+me`（media extension）在这块 H20 上多出的是 1 个 OFA（Optical Flow Accelerator，光流加速器）。整卡 `7g.96gb` 也只有 1 个 OFA，所以 `+me` 全卡只有 1 个名额。普通推理和开发直接选 `1g.12gb` 即可。

## 04 实战一：开启 MIG、均匀切分与分步删除

下面在这块 H20 上走完第一轮实操：确认空闲 → 开启 MIG → 查看 profile 与 placement → 切三份 `1g.12gb` → 演示分步删除中间态 → 关闭 MIG 恢复整卡。

### 1. 确认初始状态并开启 MIG

先用 `nvidia-smi` 确认卡上无运行进程、MIG 当前为 `Disabled`（也可以配合 `nvidia-smi -i 0 -q | grep -C5 MIG` 确认 `Current` 与 `Pending` 均为 `Disabled`）：

```bash
nvidia-smi
```

![图 3：启用 MIG 前的 nvidia-smi 状态](assets/h20-mig/01-nvidia-smi-mig-disabled.png)

*图 3：H20 显存 0MiB / 97871MiB，GPU-Util 为 0%，MIG M. 为 Disabled，无运行进程。*

接着打开 GPU 0 的 MIG 模式，并立刻核对 `Current` 和 `Pending` 状态：

```bash
nvidia-smi -i 0 -mig 1
nvidia-smi -i 0 --query-gpu=mig.mode.current,mig.mode.pending --format=csv
nvidia-smi -i 0 -q | grep -C5 MIG
```

![图 4：启用 MIG 后，Current 和 Pending 立即变为 Enabled](assets/h20-mig/03-enable-mig-mode.png)

*图 4：执行 `-mig 1` 后，Current 和 Pending 立刻变为 Enabled，全程无需复位或重启。*

这里要重点记住：**从 Hopper 架构开始，开关 MIG 不再需要复位 GPU**。驱动直接在后台生效，不要再照搬 Ampere（A100 / A30）时代“切完模式还得跑 `--gpu-reset` 或重启机器”的老步骤；反过来，在 A100/A30 上操作时，也不能假设它一定立即生效。另外，切换模式会改变 GPU 工作状态，生产环境若卡上已有任务，不要直接执行。

### 2. 查看可用 profile 与 placement

```bash
nvidia-smi mig -i 0 -lgip
nvidia-smi mig -i 0 -lgipp
```

![图 5：H20 上的 GPU instance profile 与 placement 输出](assets/h20-mig/04-list-gpu-instance-profiles.png)

*图 5：`-lgip` 列出 7 种 profile 的 ID、可用数量与资源规格；`-lgipp` 给出每种 profile 在 8 格位置轴上的允许落位。*

`-lgipp` 输出里的 `{起始位置}:宽度` 很直观：例如 `1g.12gb`（ID 19）是 `{0,1,2,3,4,5,6}:1`，宽度为 1、可从 0～6 号位起放；`1g.24gb`（ID 15）是 `{0,2,4,6}:2`；`3g.48gb`（ID 9）是 `{0,4}:4`；整卡 `7g.96gb`（ID 0）是 `{0}:8`。平时混合切分时只要位置和宽度不重叠即可，驱动会自动选位，一般无需手工指定。

### 3. 切出三份 `1g.12gb`

用 profile ID `19` 连续创建三个 `1g.12gb`，并加上 `-C` 自动补齐默认 CI，随后查看切分结果：

```bash
nvidia-smi mig -i 0 -cgi 19,19,19 -C
nvidia-smi -i 0
```

![图 6：三个 1g.12gb 实例出现在 MIG devices 列表中](assets/h20-mig/06-nvidia-smi-three-1g-12gb.png)

*图 6：父 GPU 的 MIG M. 为 Enabled，GPU-Util 显示为 N/A；下方 MIG devices 列出三个独立实例（GI 7 / 8 / 9，CI 均为 0），每个分配 12032MiB（11.75GiB）显存与 8 个 SM。*

这里有两个正常现象值得留意：一是 `12032 ÷ 1024 = 11.75GiB`，正好对应 profile 表里的显存；二是**开启 MIG 模式后，父 GPU 的 GPU-Util 会显示为 `N/A`**，并不是驱动异常。

### 4. 按份删除：为什么一定要先删 CI、再删 GI？

删除单个实例时，顺序必须是先 `-dci`、再 `-dgi`。比如先用一行组合命令删除 GI 9：

```bash
nvidia-smi mig -i 0 -gi 9 -ci 0 -dci && nvidia-smi mig -i 0 -gi 9 -dgi
```

如果把删 CI 和删 GI 拆成两步，就能看到一个运维中很容易踩坑的中间状态——下面先只删 GI 8 的 CI 0，再删 GI 8 本身：

```bash
# 第一步：只删 CI
nvidia-smi mig -i 0 -gi 8 -ci 0 -dci
nvidia-smi -i 0

# 第二步：再删 GI
nvidia-smi mig -i 0 -gi 8 -dgi
nvidia-smi -i 0
```

![图 7：先删除 GI 8 的 CI，再删除 GI 本身](assets/h20-mig/08-destroy-gi-8-ci-then-gi.png)

*图 7：只删掉 CI 0 后，MIG devices 列表里已经看不到 GI 8，但父 GPU 显存占用仍为 13MiB（说明 GI 还没释放）；继续执行 `-dgi` 后，父 GPU 显存占用才降到 9MiB。*

也就是说，**没有 CI 的 GI 不会出现在可用设备列表里，但它依然占着硬件分区**，必须补上 `-dgi` 才能彻底释放。

最后把卡上剩余实例一次性清掉——不指定 `-gi` / `-ci` 时，`-dci` 和 `-dgi` 会清理全部剩余实例：

```bash
nvidia-smi mig -i 0 -dci && nvidia-smi mig -i 0 -dgi
nvidia-smi -i 0
```

![图 8：实例全部删除后，MIG 模式仍然是 Enabled](assets/h20-mig/09-destroy-remaining-instances.png)

*图 8：MIG devices 已显示 No MIG devices found，父 GPU 显存回到 0MiB，但 MIG M. 仍为 Enabled，GPU-Util 仍为 N/A。*

**把实例删光，不等于退出 MIG 模式。** 此时卡上既没有可用的 MIG 小卡，也不是一张普通整卡，必须再补一句 `nvidia-smi -i 0 -mig 0` 才能恢复为普通整卡（同样无需复位）。

## 05 实战二：混合切分、绑定 UUID 与彻底清场

MIG 允许在同一张卡上混切不同大小的规格。下面演示切出**两份 `1g.12gb`（ID 19）+ 一份 `1g.24gb`（ID 15）**。

如果刚才已经关闭了 MIG，记得先重新打开 MIG 模式，再创建混合实例并用 `nvidia-smi -L` 列出设备 UUID：

```bash
nvidia-smi -i 0 -mig 1
nvidia-smi mig -i 0 -cgi 19,15,19 -C
nvidia-smi
nvidia-smi -L
```

![图 9：混合创建 1g.12gb + 1g.24gb + 1g.12gb，并用 nvidia-smi -L 列出 UUID](assets/h20-mig/11-create-mixed-19-15-19.png)

*图 9：成功切出 1 份 `1g.24gb`（GI 3，12 SM，24192MiB / 23.62GiB）和 2 份 `1g.12gb`（GI 9、11，各 8 SM，12032MiB）；`nvidia-smi -L` 为每个实例列出了独立的 `MIG-...` UUID。*

这份混合布局共占 47.12GiB 显存，placement 宽度是 `1 + 2 + 1 = 4`，相当于只用了 8 格位置轴的一半，剩下的 4 格依然空闲可继续分配。

把实例交给业务或容器时，**不要依赖 `MIG Dev` 的序号 `0 / 1 / 2`**——随着实例创建和删除，序号可能会变。稳定的做法是用 `nvidia-smi -L` 输出的 `MIG-...` UUID 绑定进程或容器，在你的业务机上可以这样快速验证隔离效果（以下命令供上机实测参考，本文未附业务进程截图）：

```bash
# 1. 在业务进程侧验证：PyTorch 眼里只看到一张独立小卡（11.75 GiB / 8 SM）
CUDA_VISIBLE_DEVICES=MIG-38e335fe-cbbf-5833-8843-a9554edd484e \
  python3 -c "import torch; p = torch.cuda.get_device_properties(0); print(p.name, round(p.total_memory/1024**3, 2), 'GiB,', p.multi_processor_count, 'SM')"

# 2. 在 Docker 容器侧挂载单个 MIG 实例
docker run --rm --gpus '"device=MIG-03ed8acc-a47e-511d-8492-ada2cce902b8"' \
  nvidia/cuda:12.8.0-base-ubuntu22.04 nvidia-smi
```

如果想亲眼验证「硬隔离」，可以在同一张卡上同时拉起两个绑定不同 `MIG-...` UUID 的终端，让 A 实例故意把自己的 11.75GiB 显存撑爆触发 OOM，同时观察 B 实例——你会发现 B 实例的显存和推理延迟完全不受影响。

用完混合切分后，按同样的顺序一键清场并关闭 MIG，恢复为普通整卡：

```bash
nvidia-smi mig -i 0 -dci && nvidia-smi mig -i 0 -dgi
nvidia-smi -i 0 -mig 0
nvidia-smi
```

![图 10：删除全部混合实例并关闭 MIG，恢复整卡](assets/h20-mig/12-destroy-mixed-and-disable-mig.png)

*图 10：依次删除全部 CI 和 GI 后，`nvidia-smi -L` 仅剩物理 GPU；执行 `-mig 0` 后 MIG M. 恢复为 Disabled，GPU-Util 回到 0%，整卡恢复完毕。*

## 06 选型对比与生产落地：什么时候用 MIG，怎么接进集群？

会切卡只是第一步。真要上生产，大家往往会立刻遇到三个问题：**和别的切卡方案比怎么选？重启后配置丢了怎么办？Kubernetes 里 Pod 怎么申领？**

### 1. 主流 GPU 切分/共享方案怎么选？

| 方案 | 隔离级别 | 切分粒度与卡型门槛 | 最适合的场景 |
|---|---|---|---|
| **MIG（本文方案）** | **硬件级硬隔离**（SM / L2 / 显存 / 故障域） | 仅支持预设 profile；需 Ampere 及以上数据中心卡（A100/A30/H20/H100/H200 等） | 生产在线推理、多租户隔离、对 P99 延迟和故障隔离有强 SLA 要求 |
| **MPS（Multi-Process Service）** | 软隔离（多进程共享 SM 与显存带宽，可配算力占比） | 粒度较细；绝大多数 NVIDIA GPU 支持 | 同信任域内的小模型高并发吞吐压榨，容忍一定尾延迟波动 |
| **Time-Slicing（时间片共享）** | 无算力/显存隔离（轮转抢占） | 任意副本数；几乎所有 NVIDIA GPU 支持 | 开发调试、Jupyter 教学环境、低峰期低成本超分 |
| **软件切分（如 HAMi / vGPU）** | 驱动/劫持层软隔离（可限制显存上限与算力配额） | 支持任意显存/算力切分；适配卡型广 | 卡型不支持 MIG，或业务显存需求太碎（如大量 2GB/5GB 任务）无法迁就 MIG 预设档位 |

选型口诀记三句就够：

- **有严格 P99 延迟 / 多租户 SLA，且卡支持 MIG**：优先 **MIG**；
- **卡不支持 MIG，或碎片显存太多迁就不了 12GB 档位**：选 **软件切分（HAMi 等）**；
- **只是内部开发机/Jupyter 提高利用率**：**Time-Slicing** 成本最低、最省事。

### 2. 解决「重启丢失」：用 `nvidia-mig-parted` 做持久化

前面提到，手工敲 `nvidia-smi mig` 切出来的实例，机器一重启就会清空。生产单机通常使用 NVIDIA 官方工具 `nvidia-mig-parted`，把目标切分方案写成 YAML 配置并配合 systemd 开机自动应用（以下为参考配置模板）：

```yaml
# /etc/nvidia-mig-manager/config.yaml 示例（H20 96GB）
version: v1
mig-configs:
  h20-mixed-demo:
    - devices: [0]
      mig-enabled: true
      mig-devices:
        "1g.12gb": 2
        "1g.24gb": 1
```

配置好后即可一键应用（并可设为开机服务自动恢复）：

```bash
nvidia-mig-parted apply -f /etc/nvidia-mig-manager/config.yaml -c h20-mixed-demo
```

### 3. 接入 Kubernetes：Pod 怎么申领一张 MIG 小卡？

在 Kubernetes 集群里，通常不需要管理员一台台登上去手工敲 `nvidia-smi`，而是通过 **NVIDIA GPU Operator** 统一管理 MIG 策略（主要分两种）：

- **`single` 策略**：整张卡统一切成同一种规格（例如全切 `1g.12gb`），Pod 仍按 `nvidia.com/gpu: 1` 申请，最省心；
- **`mixed` 策略**：允许同卡混切不同规格，节点会把具体 profile 暴露为独立资源名，Pod 按需申领即可（示例）：

```yaml
resources:
  limits:
    nvidia.com/mig-1g.12gb: 1
```

至于 GPU Operator 如何在集群里批量下发切分、自动处理节点标签以及避开规格碎片，我们留到下一篇 Kubernetes GPU Operator 实战里单独拆解。

## 07 实操复盘与避坑清单

把这轮实操浓缩成两组速查清单，方便收藏对照：

### 日常操作 5 条铁律

1. **先看架构再决定要不要复位**：Hopper（如 H20 / H100）及之后通常开关即生效；Ampere（A100 / A30）往往还需 reset 或 reboot。不管哪种架构，卡上有业务进程时都不要直接切模式。
2. **开 MIG ≠ 可用，删实例 ≠ 退回整卡**：必须创建 GI + CI 才能跑计算；删空实例后要再补一句 `-mig 0`，整卡才会恢复。
3. **删除严格按「先 CI、后 GI」**：只删 CI 会留下列表里看不见、但仍占资源的 GI，一定要跟着执行 `-dgi`。
4. **绑定任务认 UUID，别记序号**：始终使用 `nvidia-smi -L` 给出的 `MIG-...` UUID，不要写死 `0 / 1 / 2`。
5. **切分结果重启后会丢失**：生产环境记得用 `nvidia-mig-parted` 或 GPU Operator 做持久化，不要靠手工命令扛重启。

### 跨卡规划与集群落地的 3 个边界

1. **命令通用，但 Profile 绝不通用**：换 A100、H100、H200 或 H20 141GB 时，切分模板和 ID 都会变，动手前先在目标卡上跑一遍 `-lgip` / `-lgipp`。
2. **只能按预设 Profile 切，不能按任意大小切**：H20 96GB 最小常用规格就是 `1g.12gb`，哪怕业务只要 2GB 显存，也得占走一份 12GB 切片，无法申请「13GB 显存 + 15% 算力」。
3. **Kubernetes 静态预切容易产生规格碎片**：如果整张 96GB 卡提前切成了 7 个空闲的 `1g.12gb`，此时来一个申请 `3g.48gb` 的 Pod，明明整张卡都空着也调度不上去，集群落地需配合合理的池化规划或动态重切方案。

---

> **实验环境与边界说明**：本文全部终端截图与实测数据均采集自单张 NVIDIA H20（96GB，Driver `570.195.03`，CUDA `12.8`）。单机实操覆盖了完整的 MIG 启停、均匀切分、分步删除与混合切分流程；第 05 节的 PyTorch/Docker 验证命令与第 06 节的 `mig-parted` / Kubernetes YAML 为标准生产参考配置，未附本机运行截图。此外，本机 `-lgip` 的 P2P 列显示为 No，官方说明 R570 及以上驱动在特定条件下支持同卡 MIG 实例间 P2P，本文未实测，不作跨版本结论。

### 参考文档

- NVIDIA MIG User Guide：Introduction（https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/introduction.html）
- NVIDIA MIG User Guide：Supported GPUs（https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-gpus.html）
- NVIDIA MIG User Guide：Getting Started with MIG（https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/getting-started-with-mig.html）
- NVIDIA MIG User Guide：Concepts（https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/concepts.html）
- NVIDIA MIG User Guide：Supported MIG Profiles（https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html）
- NVIDIA AI Enterprise：Hopper H20 vGPU Types（https://docs.nvidia.com/ai-enterprise/release-9/latest/infra-software/vgpu/reference/hopper-h20.html）
- NVIDIA GPU Operator：MIG Support in Kubernetes（https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html）
- NVIDIA `mig-parted` 项目文档（https://github.com/NVIDIA/mig-parted）
