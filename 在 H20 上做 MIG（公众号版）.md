# 如何把一张 GPU 切成多张小卡？以 H20 为例讲 MIG

先说结论：MIG 的操作流程是通用的。只要这张卡支持 MIG，都是同一套命令——先看状态，再打开或关闭 MIG 模式，用 `-lgip` / `-lgipp` 查看 profile，按 profile ID 创建 GPU Instance 和 Compute Instance，删除时先删除 CI、再删除 GI。会跟着型号变化的，是 profile 名称、ID、最多能切几份、每份有多少显存和 SM，以及切换模式后要不要做 GPU reset。Ampere（如 A100、A30）常常要复位或重启才生效；Hopper 及之后通常立即生效。

本文以一块 NVIDIA H20（96GB 这一档）为例。下面先说为啥要把一张卡切成多份，再讲清 MIG 是什么，然后按这张卡上的实际操作，把查看状态、启用 MIG、查看 profile、创建实例、按份删除、混合切分和恢复整卡走一遍。截图和数字都来自这张卡，不另外编造终端结果。换 A100、H100、H200 或其他规格时，不要套文中这张 profile 表，以自己那张卡上 `nvidia-smi mig -lgip` 的输出为准。

## 01 为啥要把一张卡切成多份

维护 AI 集群，或者自己租过 GPU 服务器，大概都见过这种浪费：一张 96GB 的 H20，监控上看却只用了很小一块。比如三个很常见的业务：

- 轻量 Embedding 服务，大约 4GB 显存、一成算力
- 算法同学的 Jupyter，写代码时利用率接近 0，偶尔跑一下占 8GB
- 中小模型在线推理，峰值大约 15GB 显存

但在常见的用法里，尤其是直接把卡交给容器或 Kubernetes 时，GPU 的最小分配单位往往就是「一整张卡」。第一个业务只要 4GB，却独占一张 96GB 的 H20，剩下的显存和算力只能空转。

有人会问：CPU 不是一直都能多进程共享吗，为什么不把这几个任务直接塞到同一张 GPU 上？

可以硬塞，但很快会碰到三个问题。

**显存会互相踩踏。** GPU 显存不像系统内存那样，能方便地 swap 到磁盘。一个任务突然多要一点显存，自己可能 OOM，还可能把同卡上正在提供服务的任务一起拖垮。

**延迟会被隔壁任务带飞。** 多个任务同时抢 SM 和显存带宽，也就是常说的噪声邻居。平时 P99 只有 20ms 的在线推理，可能因为隔壁跑了一个测试脚本，瞬间抖到 200ms。

**故障也隔离不开。** 某个进程如果触发了严重的 GPU 硬件或驱动错误，比如常见的 Xid，同卡上其他进程往往一起遭殃。

所以要解决的不是「把任务粗暴地挤在一起」，而是把一张大卡合理地切成几张互相隔离的小卡。切分通常有硬件和软件两条路。本文先讲 NVIDIA 官方的硬件切分方案：MIG。后面的命令和截图，都以这块 H20 为例。

## 02 什么是 MIG

MIG 的全称是 Multi-Instance GPU，也就是多实例 GPU。它从 NVIDIA Ampere 架构的数据中心 GPU（如 A100、A30）开始提供，之后的 Hopper（包括本文用到的 H20）以及更新的产品也支持。这是直接做在 GPU 芯片内部的硬件级切分：把一块支持 MIG 的物理 GPU，划分成多个相互隔离的 GPU 实例。

要注意「硬件级」这三个字。MIG 切的不只是显存容量，而是把整张 GPU 的核心硬件资源，在物理电路层面分开：

- **计算单元（SM，Streaming Multiprocessor）**：每个实例有自己的计算核心，互不抢占。
- **显存与显存控制器**：专属显存空间，也有专属的显存带宽通道。
- **二级缓存（L2 Cache）**：各自独立，不会出现你把我的缓存刷掉的情况。
- **独立故障域**：单个实例的计算或显存异常，通常会被限制在自身故障域内，一般不会波及同卡其他实例。底层物理卡级的致命硬件故障除外。

这和「一张卡上同时跑多个进程」不是一回事。上面说的硬塞，就是这种软隔离：多个 CUDA 进程共用整张卡，抢的是同一套 SM、同一条显存带宽和同一块缓存。一个任务把带宽打满，另一个任务就会抖。

MIG 是硬隔离。官方的说法是：每个实例的处理器在整条存储路径上都有单独划分的通路，包括片上 crossbar、L2 cache bank、内存控制器和 DRAM 地址总线。因此，一个实例上的任务即使把自己的缓存打爆、把显存带宽打满，也不应该把另一个实例的吞吐和时延一起带走。它还提供故障隔离，适合把同一张卡分给不同的进程、容器或租户。[NVIDIA MIG User Guide：Introduction](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/introduction.html)

同一张卡上也可以混切不同大小的实例。以这块 H20 96GB 为例，下面这种组合在 placement 上是放得下的，只是示意，不是这次实操切出来的结果：

- `3g.48gb`：约 48GB 显存、独立 SM 和 L2，适合较大的推理服务
- `2g.24gb`：约 24GB 显存，适合中等规模推理
- `1g.12gb`：约 12GB 显存，适合 Embedding 这类轻量服务
- 再一份 `1g.12gb`：约 12GB 显存，适合开发调试

这四份的宽度是 4 + 2 + 1 + 1＝8，可以占满这张卡的位置轴。后面的实操会先切三份 `1g.12gb`，再做一个两份 `1g.12gb` 加一份 `1g.24gb` 的混合切分，并附上这张卡上的命令和截图。

切分完成后，在操作系统、Docker 容器以及 PyTorch / TensorFlow 眼里，每一个 MIG 实例就是一张独立的小卡。业务代码不用改，该怎么调 CUDA 还是怎么调 CUDA。每个实例还有自己的拷贝引擎、解码器等单元。

使用 MIG 时，有两个容易混在一起的对象：

- **GPU Instance（GI）**：按选定的 profile 切出来的硬件分区，决定这份实例有多少显存、多少 SM、哪些引擎。
- **Compute Instance（CI）**：创建在某个 GI 里面的计算实例。要跑 CUDA，必须既有 GI 又有 CI。只打开 MIG 模式、不创建实例，是不够的。

`nvidia-smi` 里常用 `-C`，含义是创建 GI 的同时，按默认配置一并创建 CI。后面的实操都用了这种方式。

MIG 更适合单任务吃不饱和整卡、希望在同一张卡上并行跑多个推理或开发任务、或者需要把资源划开给不同用户的场景。大模型训练如果本来就要打满整卡，通常不必切 MIG。

## 03 以这块 H20 为例：它能切成多大

这次使用的卡，`nvidia-smi` 报名为 NVIDIA H20，总线地址 `00000000:02:00.0`，UUID 为 `GPU-0f0106ee-d921-1812-1176-62c83e804e3c`。驱动和工具版本是 NVIDIA-SMI 570.195.03、Driver Version 570.195.03、CUDA Version 12.8。总显存为 97871MiB，功耗上限 500W，查询时卡温约 29～30°C，空闲功耗约 70W，Persistence Mode 为 Enabled。产品架构查询结果为 Hopper。

官方 MIG 手册把 H20 列为 Hopper / GH100、96GB、最多 7 个实例；H20 启用 MIG 的最低要求是 CUDA 12、驱动 R535（不低于 535.161.07）。这台机器的 570.195.03 / CUDA 12.8 满足该要求。[Supported GPUs](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-gpus.html)　[Getting Started with MIG](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/getting-started-with-mig.html)

既然是硬件级切分，就不能按任意大小随便切，必须按照芯片里预设好的物理边界来划。这些预设规格，在 NVIDIA 文档里叫做 profile，也就是配置模板。

官方的 MIG 概念里，显存切片大约是整卡显存的 1/8，计算切片大约是 1/7，一张卡最多切出 7 个实例。[NVIDIA MIG User Guide：Concepts](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/concepts.html) 这块 H20 96GB 对得上这个结构：大约 8 份 12GB 的显存，计算侧最多 7 份。本机后面看到的 placement 位置轴长度是 8，`1g.12gb` 最多可建 7 个，也和这个结构一致。

所以会看到一个容易算错的地方：7 个 `1g.12gb` 加起来不是 96GB。本机每个是 11.75GiB，7 份一共 82.25GiB，而整卡规格 `7g.96gb` 是 95.12GiB，大约还剩一份 12GB 显存分配不出去。这不是表抄错了。其他型号的份量和名称都不同，比如常见的 A100 80GB 是大约 8 份 10GB 显存、profile 叫 `1g.10gb`，不要把那张表套到这块 H20 上。

后面这张 profile 表只属于这张 H20 96GB，本机总显存是 97871MiB。换其他型号，或者同一型号的不同显存规格，名称都会变：例如 A100 常见 `1g.5gb` 或 `1g.10gb`，H200 常见 `1g.18gb`；H20 自己还有 141GB 规格，profile 也不一样。具体能切成哪些大小，一律以目标卡上 `nvidia-smi mig -lgip` 的输出为准，不要互相套表。下面列出的名称，和 NVIDIA AI Enterprise 文档里 H20 96GB 的 MIG profile 一致：`1g.12gb`、`1g.12gb+me`、`1g.24gb`、`2g.24gb`、`3g.48gb`、`4g.48gb`、`7g.96gb`。[Hopper H20 vGPU Types](https://docs.nvidia.com/ai-enterprise/release-9/latest/infra-software/vgpu/reference/hopper-h20.html)

本机空闲时列出的 GPU instance profile 如下。Memory 是 profile 给出的 GiB 数，会略小于名称里的 12 / 24 / 48 / 96；P2P 列在本机上全部为 No。

| Name | ID | 最大实例数 | Memory（GiB） | SM | CE | DEC | JPEG | ENC | OFA |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| MIG 1g.12gb | 19 | 7 | 11.75 | 8 | 1 | 1 | 1 | 0 | 0 |
| MIG 1g.12gb+me | 20 | 1 | 11.75 | 8 | 1 | 1 | 1 | 0 | 1 |
| MIG 1g.24gb | 15 | 4 | 23.62 | 12 | 1 | 1 | 1 | 0 | 0 |
| MIG 2g.24gb | 14 | 3 | 23.62 | 16 | 2 | 2 | 2 | 0 | 0 |
| MIG 3g.48gb | 9 | 2 | 47.38 | 32 | 3 | 3 | 3 | 0 | 0 |
| MIG 4g.48gb | 5 | 1 | 47.38 | 34 | 4 | 4 | 4 | 0 | 0 |
| MIG 7g.96gb | 0 | 1 | 95.12 | 78 | 8 | 7 | 7 | 0 | 1 |

有几处需要对着这张表看，不要想当然：

**同是「24GB」或「48GB」，算力并不相同。** 名称 `Xg.Ygb` 里，`Xg` 表示计算切片的份数，`Ygb` 是大约的显存。但在这块 H20 上，计算切片和显存切片不是一对一的：`1g.24gb` 是 1 份计算、大约 24GB 显存（2 份显存切片），`3g.48gb` 是 3 份计算、大约 48GB 显存（4 份显存切片）。所以 `1g.24gb` 是 12 个 SM，`2g.24gb` 是 16 个 SM；`3g.48gb` 是 32 个 SM，`4g.48gb` 是 34 个 SM。选 profile 时，不能只看显存数字，更不能按 A100 那种「1g 就是 1/7 算力、10GB 显存」去换算这块卡。

**小切片的 SM 加起来，到不了整卡的 78。** 例如 `1g.12gb` 最多可建 7 个，每个 8 个 SM，7 份一共 56 个 SM，少于 `7g.96gb` 的 78 个 SM。切得越碎，能用上的计算单元比例越低，这是 MIG 的常见现象，不是这张表抄错了。

**`1g.12gb` 和 `1g.12gb+me` 算力和显存一样，差别在媒体扩展。** 名称里的 `1g` 是最小的一份计算切片，`12gb` 是大约 12GB 显存。对着本机这张表看：两者都是 8 个 SM、11.75GiB 显存，CE、DEC、JPEG 都是 1，ENC 都是 0，placement 宽度都是 1。`1g.12gb`（ID 19）最多可建 7 个，是把一张卡切成多份、做互相隔离的计算时最常用的小切片，它的 OFA 为 0。`+me` 是 media extension，也就是媒体扩展。官方说明是，带 `+me` 的 profile 会带上至少一种媒体引擎（NVDEC、NVENC、NVJPG 或 OFA）。在这块 H20 上，普通 `1g.12gb` 已经有 DEC 和 JPEG，`1g.12gb+me`（ID 20）多出来的是 OFA（Optical Flow Accelerator，光流加速器）为 1。整卡 `7g.96gb` 的 OFA 也是 1，说明这张卡上 OFA 只有一份，所以 `+me` 只有 1 个名额。普通训练、推理一般用不到 OFA，选 `1g.12gb` 就行。只有视频或视觉流水线真的要用到光流硬件时，才需要 `1g.12gb+me`。这次实操没有创建 `+me` 实例。[Supported MIG Profiles](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html)

所有 profile 的 ENC 在本机输出里都是 0，包括整卡规格 `7g.96gb`。

## 04 先看当前状态

操作前先确认卡是空闲的，并且 MIG 尚未打开。

```bash
nvidia-smi
```

![图 1：启用 MIG 前的 nvidia-smi](assets/h20-mig/01-nvidia-smi-mig-disabled.png)

*图 1：NVIDIA H20，显存 0MiB / 97871MiB，GPU-Util 0%，MIG M. 为 Disabled，没有正在运行的进程。*

再确认这张卡的 MIG 当前值和待生效值：

```bash
nvidia-smi -i 0 -q | grep -C5 MIG
```

![图 2：查询 MIG Mode，Current 和 Pending 均为 Disabled](assets/h20-mig/02-query-mig-mode-disabled.png)

*图 2：产品架构为 Hopper，Persistence Mode 为 Enabled，MIG Mode 的 Current 和 Pending 都是 Disabled。*

这里要看两行：`Current` 是当前是否已经进入 MIG 模式，`Pending` 是下一次生效后会变成什么。两者都是 Disabled，说明现在整卡按普通 GPU 使用。

## 05 启用 MIG

打开 GPU 0 的 MIG 模式：

```bash
nvidia-smi -i 0 -mig 1
```

随后再查一次当前值和待生效值。

```bash
nvidia-smi -i 0 --query-gpu=mig.mode.current,mig.mode.pending --format=csv
nvidia-smi -i 0 -q | grep -C5 MIG
```

![图 3：启用 MIG 后，Current 和 Pending 立即变为 Enabled](assets/h20-mig/03-enable-mig-mode.png)

*图 3：命令返回 `Enabled MIG Mode for GPU 00000000:02:00.0`。紧接着的查询结果是 `Enabled, Enabled`，详细查询里 Current 和 Pending 也都是 Enabled。*

**从 Hopper 开始，启用 MIG 不再需要复位 GPU。** 官方写明：Hopper 及之后的产品，驱动不会在后台尝试复位 GPU，模式可以直接生效。这次在 H20 上的实操与之一致：执行 `-mig 1` 后，Current 和 Pending 立刻都变成 Enabled，中间没有重启，也没有执行 `--gpu-reset`。Ampere 一代（A100 / A30）不是这样，常常见到 Pending 已改、Current 还没改，需要复位或重启后才真正生效。换到 Hopper 及之后的卡上，不要再套 Ampere 的复位步骤；反过来，在 A100 / A30 上也不能把 Hopper 这套「立即生效」直接搬过去。

这次操作时卡上没有业务进程。启用或关闭 MIG 会改变 GPU 的工作模式，如果卡上已经有任务，不要在生产环境里直接执行。

## 06 查看 profile 和 placement

模式打开后，先看这张卡允许创建哪些 GI，以及它们能放在哪些位置：

```bash
nvidia-smi mig -i 0 -lgip
nvidia-smi mig -i 0 -lgipp
```

![图 4：H20 上的 GPU instance profile 与 placement](assets/h20-mig/04-list-gpu-instance-profiles.png)

*图 4：`-lgip` 列出 7 种 profile 及 ID、可用实例数、显存和各类引擎数量；`-lgipp` 给出每种 profile 的 placement。此时尚未创建实例，所以 Free/Total 都是满的，例如 `1g.12gb` 为 7/7。*

`-lgipp` 的结果需要解释一下。以 `Profile ID 19 Placements: {0,1,2,3,4,5,6}:1` 为例，大括号里是起始位置，冒号后面的 `1` 是这份 profile 占用的宽度。`1g.12gb` 和 `1g.12gb+me` 宽度为 1，可从位置 0 到 6 起放；`1g.24gb` 是 `{0,2,4,6}:2`，宽度为 2；`2g.24gb` 是 `{0,2,4}:2`；`3g.48gb` 是 `{0,4}:4`；`4g.48gb` 是 `{0}:4`；整卡 `7g.96gb` 是 `{0}:8`。

可以把它理解成一条长度为 8 的位置轴。混合创建时，只要各份实例的位置和宽度不重叠，就可以同时存在。驱动会在允许的 placement 里自动选择位置，一般不必手工指定。

## 07 先切三份 1g.12gb

先做一个均匀切分：连续创建三个 `1g.12gb`。profile ID 19 就是它。`-C` 表示每个 GI 创建后，立刻补上默认的 CI。

```bash
nvidia-smi mig -i 0 -cgi 19,19,19 -C
```

![图 5：创建三个 MIG 1g.12gb 实例](assets/h20-mig/05-create-three-1g-12gb.png)

*图 5：先再次列出 profile，然后执行 `-cgi 19,19,19 -C`。三个 GI 的 ID 分别是 9、7、8，每个 GI 上都创建了 CI 0，profile 均为 MIG 1g.12gb（ID 19）。*

创建成功后，用 `nvidia-smi -i 0` 查看切分结果。

![图 6：三个 1g.12gb 实例出现在 MIG devices 列表中](assets/h20-mig/06-nvidia-smi-three-1g-12gb.png)

*图 6：父 GPU 仍显示为 NVIDIA H20，显存占用 26MiB / 97871MiB，MIG M. 为 On / Enabled，GPU-Util 为 N/A。MIG devices 中有三个设备：GI 7 / 8 / 9，CI 均为 0，MIG Dev 为 0 / 1 / 2，每个实例显存 9MiB / 12032MiB，SM 为 8，共享引擎为 CE 1、ENC 0、DEC 1、OFA 0、JPG 1。*

12032MiB 正好等于 profile 里的 11.75GiB（12032 ÷ 1024＝11.75）。父 GPU 那一行的 97871MiB 还在，但真正给 CUDA 用的已经是下面这些 MIG 设备。MIG 打开且已有实例时，GPU-Util 显示为 N/A，这是正常现象。

这次只建了 3 个 `1g.12gb`，没有建满最多 7 个。剩下的位置还空着，后面的混合切分会用到另一种组合。

## 08 按实例删除

删除的顺序是先 CI、后 GI。先删除 GI 9 上的 CI 0，再删除这个 GI：

```bash
nvidia-smi mig -i 0 -gi 9 -ci 0 -dci && nvidia-smi mig -i 0 -gi 9 -dgi
nvidia-smi -i 0
```

![图 7：删除 GI 9 后，还剩两个 1g.12gb 实例](assets/h20-mig/07-destroy-gi-9.png)

*图 7：GI 9 已删除，MIG devices 中剩下 GI 7 和 GI 8，每个仍是 9MiB / 12032MiB、8 个 SM。父 GPU 显存占用变为 17MiB / 97871MiB，MIG 模式仍为 Enabled。*

也可以把「删除 CI」和「删除 GI」分成两步，看看中间状态。下面先只删除 GI 8 的 CI 0：

```bash
nvidia-smi mig -i 0 -gi 8 -ci 0 -dci
nvidia-smi -i 0
```

然后再删除这个 GI：

```bash
nvidia-smi mig -i 0 -gi 8 -dgi
nvidia-smi -i 0
```

![图 8：先删除 GI 8 的 CI，再删除 GI 本身](assets/h20-mig/08-destroy-gi-8-ci-then-gi.png)

*图 8：只删除了 GI 8 的 CI 0 后，`nvidia-smi` 的 MIG devices 里只剩下 GI 7，父 GPU 显存占用为 13MiB / 97871MiB。也就是说，没有 CI 的 GI 不会作为可用 MIG 设备列出来，但它还在，需要再执行 `-dgi` 才能真正释放。再删除 GI 8 后，只剩 GI 7，父 GPU 显存占用变为 9MiB / 97871MiB。*

最后把剩下的实例一次性删除。不指定 `-gi` / `-ci` 时，`-dci` 和 `-dgi` 会处理这张卡上剩余的 CI 和 GI：

```bash
nvidia-smi mig -i 0 -dci && nvidia-smi mig -i 0 -dgi
nvidia-smi -i 0
```

![图 9：实例全部删除后，MIG 模式仍然是 Enabled](assets/h20-mig/09-destroy-remaining-instances.png)

*图 9：GI 7 的 CI 和 GI 均已删除。MIG devices 显示 No MIG devices found，父 GPU 显存占用回到 0MiB / 97871MiB，但 MIG M. 仍为 On / Enabled，GPU-Util 仍为 N/A。*

**把实例全部删除，不等于退出 MIG 模式。** 此时卡已经没有可运行的 MIG 设备，也还不是一张普通的整卡 GPU。要恢复整卡，还需要关闭 MIG 模式。

## 09 关闭 MIG，恢复整卡

```bash
nvidia-smi
nvidia-smi -i 0 -mig 0
nvidia-smi
```

![图 10：关闭 MIG 模式后，H20 恢复为普通整卡](assets/h20-mig/10-disable-mig-mode.png)

*图 10：关闭前仍是 MIG Enabled、No MIG devices found。执行 `nvidia-smi -i 0 -mig 0` 后，返回 `Disabled MIG Mode for GPU 00000000:02:00.0`。再次查看，MIG M. 为 0 / Disabled，GPU-Util 恢复为 0%，显存仍是 0MiB / 97871MiB，没有进程。关闭过程同样没有复位或重启。*

到这里，第一次均匀切分的往返已经走完：打开、切三份、逐个删除、关闭，卡回到普通 H20。

## 10 再做一次混合切分：两份 12GB 加一份 24GB

MIG 允许在同一张卡上混合不同大小的 profile，只要 placement 放得下。下面用 profile ID 19、15、19，也就是两份 `1g.12gb` 加一份 `1g.24gb`：

```bash
nvidia-smi mig -i 0 -cgi 19,15,19 -C
nvidia-smi
nvidia-smi -L
```

![图 11：混合创建 1g.12gb + 1g.24gb + 1g.12gb，并用 nvidia-smi -L 列出 UUID](assets/h20-mig/11-create-mixed-19-15-19.png)

*图 11：创建结果为 GI 9 = MIG 1g.12gb，GI 3 = MIG 1g.24gb，GI 11 = MIG 1g.12gb，每个 GI 上都有 CI 0。`nvidia-smi` 中三个 MIG 设备分别是：GI 3，9MiB / 24192MiB，SM 12，BAR1 0MiB / 32767MiB；GI 9 和 GI 11 均为 9MiB / 12032MiB，SM 8，BAR1 0MiB / 16383MiB。`nvidia-smi -L` 给出的标识为：物理 GPU `GPU-0f0106ee-d921-1812-1176-62c83e804e3c`；Device 0 为 MIG 1g.24gb，UUID `MIG-03ed8acc-a47e-511d-8492-ada2cce902b8`；Device 1 为 MIG 1g.12gb，UUID `MIG-38e335fe-cbbf-5833-8843-a9554edd484e`；Device 2 为 MIG 1g.12gb，UUID `MIG-d8ef2b25-04ea-502d-85f9-0d2bf63bf354`。*

24192MiB 对应 profile 中的 23.62GiB（24192 ÷ 1024＝23.625）。这份混合布局的显存大约是 11.75 + 23.62 + 11.75＝47.12GiB，placement 宽度是 1 + 2 + 1＝4，相当于把大约一半的卡切了出来，并没有占满整卡的 8 个位置宽度。

指定实例时，不要依赖 MIG Dev 的序号 0、1、2，这些编号在创建、删除后可能会变。稳定的做法是使用 `nvidia-smi -L` 给出的 MIG UUID。官方文档中，CUDA 程序或容器通常通过环境变量绑定，例如：

```bash
CUDA_VISIBLE_DEVICES=MIG-03ed8acc-a47e-511d-8492-ada2cce902b8
```

这次实操只演示到列出 UUID，没有在这些实例上启动 CUDA 任务。

## 11 一次性删除混合实例并关闭 MIG

混合切分用完后，先删除全部 CI 和 GI，再关闭 MIG 模式：

```bash
nvidia-smi mig -i 0 -dci && nvidia-smi mig -i 0 -dgi
nvidia-smi -i 0 -mig 0
nvidia-smi
```

![图 12：删除全部混合实例并关闭 MIG，恢复整卡](assets/h20-mig/12-destroy-mixed-and-disable-mig.png)

*图 12：先用 `nvidia-smi -L` 确认仍是刚才那三个 MIG 设备，然后 `-dci` 删除 GI 9、11、3 上的 CI 0，`-dgi` 再删除这三个 GI。此时 `nvidia-smi -L` 只剩下物理 GPU。接着 `nvidia-smi -i 0 -mig 0` 关闭 MIG。关闭后，MIG M. 为 0 / Disabled，显存 0MiB / 97871MiB，GPU-Util 0%，卡恢复为普通 H20。*

## 12 这轮实操里需要记住的几点

1. **换型号时，先看架构再决定要不要复位。** Hopper 及之后通常不必复位 GPU，这次在 H20 上 `-mig 1` 和 `-mig 0` 都是立即生效。Ampere 上往往还要 reset 或 reboot，不能把两种步骤互相套用。不过模式切换仍然会改变这张卡的工作方式，截图里全程是 `No running processes found`；卡上已有任务时，不要直接改。

2. **只打开 MIG 模式还不能跑计算。** 必须创建 GI，并在上面创建 CI。把实例全部删除之后，MIG 模式仍可能保持 Enabled，需要再执行 `-mig 0` 才回到普通整卡。

3. **删除顺序是先 CI、后 GI。** 只删除 CI 时，`nvidia-smi` 可能已经不再列出这个 MIG 设备，但 GI 还在，要用 `-dgi` 才能释放。

4. **实例不会在重启后自动保留。** 这是官方说明，这次没有做重启验证。如果希望开机后自动恢复某种切分，需要另外用 `mig-parted` 或启动脚本重新创建，本文没有演示这一步。

5. **认设备用 MIG UUID，不要只记序号。** `nvidia-smi -L` 给出的 `MIG-...` 才是绑定任务时应该使用的标识。

6. **换其他型号时，步骤照做，profile 以目标卡上的输出为准。** 命令是通用的。不要拿本文 H20 的 `1g.12gb` 去规划 A100 或 H200，也不要拿 A100 的 `1g.5gb`、H200 的 `1g.18gb` 来规划 H20。同一型号不同显存规格也不一样。先在目标卡上跑 `-lgip` / `-lgipp`，再用列出来的 ID 去创建。

7. **这次没有覆盖的部分。** 没有在实例上跑 CUDA 或容器，没有把 `1g.12gb` 建满 7 份，没有使用 `1g.12gb+me`，也没有验证实例之间的 P2P。文中的 P2P 列来自 `nvidia-smi` 输出，全部为 No；官方另有说明，驱动 R570 及之后可能支持同一张卡上 MIG 实例之间的 P2P，本文未实测，不把这一列当成结论。

8. **MIG 只能按预设 profile 切，切不了任意大小。** 第 03 节说过，这块卡不能随便切。实践上记这一条就够：这块 H20 96GB 最小常用的是 `1g.12gb`，一张卡最多 7 个实例。业务就算只需要 2GB 显存，也得占走一份 `1g.12gb`。不能按「我要 13GB 显存、随便百分之十几的算力」去申请。这是硬件边界。

9. **在 Kubernetes 里如果提前把卡静态切好，容易出现规格对不上的碎片。** 假如节点上已经切成 7 个空闲的 `1g.12gb`，来了一个要 `3g.48gb` 的 Pod，整张 96GB 的卡明明都空着，也可能调度不上去。传统做法只能先删除现有实例，再按新规格重切。本文只做了单机实操，没有演示集群里的动态重切。
