# [Chapter 06] 计算天梯与存储：从 CPU 到多机多卡的工程现实

## 1. 开篇：AI 代码的“真空球形鸡”陷阱

物理学笑话里，物理学家总是假设“真空中的球形鸡”来简化计算。同样的，OpenAI Codex 或 Claude 默认生成的代码，往往运行在一个**“资源无限、没有延迟、永不崩溃”的理想计算环境**中。

但在工程现实中，你的代码要面对的是：
*   显存只有 24GB，而模型权重有 22GB。
*   数据存放在龟速的机械硬盘 NAS 上，导致 GPU 利用率只有 30%。
*   多卡训练时，卡 0 和卡 7 之间的通信带宽可能是瓶颈。
*   节点随时可能因为竞价实例回收而宕机。

本章的目标是教你**如何向代理“注入”硬件感知**。你不需要成为硬件专家，但你需要学会用“硬件方言”向代理下达指令，让它生成的代码能够适应从 MacBook Air 到 H800 集群的真实环境。

---

## 2. 计算天梯 (The Compute Ladder)

计算资源不是线性的，是分级的。每一级的跨越（Scaling）都需要代码架构发生质变。

### 2.1 天梯详解：四个层级的指令策略

```ascii
LEVEL 4: 多机多卡 (Cluster/Multi-Node)
----------------------------------------
[ 关键挑战 ] 网络延迟、容错、调度系统集成
[ 核心技术 ] RDMA/InfiniBand, Slurm/K8s, Elastic Training
[ Prompt词 ] "Fault Tolerance", "NCCL Topology", "Checkpoint Resume"

      ^  (跨节点通信瓶颈)
      |
LEVEL 3: 单机多卡 (Single Node Multi-GPU)
----------------------------------------
[ 关键挑战 ] PCIe/NVLink 带宽、负载均衡
[ 核心技术 ] DDP (DistributedDataParallel), FSDP, SyncBN
[ Prompt词 ] "Rank/World_size", "Gradient Accumulation", "Pin Memory"

      ^  (Python GIL & 进程间通信瓶颈)
      |
LEVEL 2: 单机单卡 (Single GPU - CUDA/MPS)
----------------------------------------
[ 关键挑战 ] 显存(VRAM)墙、算子效率
[ 核心技术 ] Mixed Precision (BF16/FP16), Tensor Cores, Fused Kernels
[ Prompt词 ] "VRAM Budget", "torch.compile", "Activation Checkpointing"

      ^  (数据传输瓶颈)
      |
LEVEL 1: CPU (Local Laptop/Server CPU)
----------------------------------------
[ 关键挑战 ] 向量化、多核利用、内存带宽
[ 核心技术 ] AVX-512/AMX, NUMA Binding, Vectorization
[ Prompt词 ] "NumPy Broadcasting", "Multiprocessing", "MKL/BLAS"
```

### 2.2 Level 1 & 2: 单体性能压榨

在单机环境下，主要的敌人是**显存溢出（OOM）**和**低效算子**。

*   **混合精度的正确指令**：
    *   *❌ 弱指令*：“让代码跑快点。”（代理可能会胡乱改模型结构）
    *   *✅ 强指令*：“修改训练循环以支持 **Mixed Precision (AMP)**。如果检测到硬件支持 `BF16`（如 Ampere 架构以上），优先使用 `bfloat16` 以避免数值溢出；否则回退到 `float16` 并配合 `GradScaler` 使用。”

*   **显存优化的极限操作**：
    *   *✅ 强指令*：“我的 GPU 只有 16GB 显存，但我想跑 Llama-7B 的微调。请修改代码：1. 使用 `bitsandbytes` 进行 4-bit 量化加载。2. 开启 **Gradient Checkpointing**（牺牲计算换显存）。3. 使用 LoRA 仅训练适配器层。”

*   **Apple Silicon (Mac) 特供**：
    *   *✅ 强指令*：“确保代码能在 Mac M1/M2 上运行。检查 `torch.backends.mps.is_available()`，将 device 设置为 `mps`。注意：MPS 目前不支持某些 `float64` 操作，请在代码中加入自动降级到 CPU 的异常处理，或者显式转换为 `float32`。”

### 2.3 Level 3 & 4: 分布式的护栏

从单卡到多卡，最常见的坑是使用过时的 `DataParallel` (DP) 而不是 `DistributedDataParallel` (DDP)。

*   **强制 DDP 标准化**：
    *   *✅ 强指令*：“重构此脚本以支持 **DDP (DistributedDataParallel)**。不要使用 `nn.DataParallel`。代码必须从环境变量 `RANK`, `LOCAL_RANK`, `WORLD_SIZE` 读取配置。确保 `DataLoader` 使用 `DistributedSampler`，并且在每个 epoch 开始时调用 `sampler.set_epoch(epoch)` 以保证 shuffle 的随机性。”

*   **多机环境的“不信任”原则**：
    *   在多机环境中，假设节点会挂。
    *   *✅ 强指令*：“编写一个 `save_checkpoint` 函数，**只在 `rank == 0` 时执行保存操作**。文件名必须包含 `step` 和 `loss`。加载 checkpoint 时，确保 `map_location` 参数指向当前设备的 `local_rank`，防止所有进程都试图加载到 GPU 0 导致 OOM。”

---

## 3. 存储层级：喂饱 GPU 的艺术

AI 训练本质上是一个**数据吞吐流水线**。如果你的存储跟不上，几万块的 GPU 就会在那里空转（Idle）。你必须教会代理如何管理数据的位置。

### 3.1 存储介质的访问代价模型

| 存储层级 | 类型 | 典型带宽 | 延迟 | 最佳用途 |
| :--- | :--- | :--- | :--- | :--- |
| **L0** | GPU VRAM (HBM) | 2TB/s+ | 极低 | 权重、激活值、优化器状态 |
| **L1** | System RAM | 200GB/s | 低 | 预取的一个 Batch 数据 |
| **L2** | Local NVMe SSD | 3-7GB/s | 中 | **当前 Epoch 的训练数据 (Scratch)** |
| **L3** | Parallel FS (CPFS/Lustre) | 100GB/s+ (聚合) | 中高 | 集群共享数据集、Checkpoint 归档 |
| **L4** | NAS / NFS / S3 | <1GB/s | 高 | 原始数据冷备、代码库 |

### 3.2 关键指令策略：数据搬运与格式

代理看不见你的磁盘挂载情况，你必须**显式调度**。

#### 策略 A：Local Scratch 模式（用空间换时间）
这是最通用的高性能实践。不要直接读 NAS，先拷贝到本地 SSD。

> **Prompt 示例**：
> “修改训练脚本的 `__main__` 部分：在开始 PyTorch 初始化之前，检查本地高速缓存目录 `/scratch/dataset/` 是否存在。
> 如果不存在，调用 `rsync` 或 `tar` 将数据从 `/mnt/nas/raw_data.tar` 解压到 `/scratch/dataset/`。
> 训练时的 `DataLoader` 必须读取 `/scratch/dataset/`。
> 请添加一个 `--clean-up` 参数，允许训练结束后删除本地缓存。”

#### 策略 B：解决“小文件问题”（The Small Files Problem）
如果你有 100 万张 50KB 的图片，机械硬盘的 IOPS 会直接把训练卡死。

> **Prompt 示例**：
> “我的数据集由 100 万个小文本文件组成，直接读取会导致 IO 瓶颈。
> 请编写一个预处理脚本，使用 `WebDataset` 库将这些文件打包成 `.tar` 分片（shards）。
> 然后，重写 `DataLoader` 以流式读取这些 tar 包，而不是随机访问小文件。确保 pipeline 中包含 `shuffle` 和 `decode` 逻辑。”

#### 策略 C：内存盘加速（Tmpfs）
> **Prompt 示例**：
> “我的数据集很小（5GB），但我机器内存很大（128GB）。请写一个函数，在训练开始前将整个数据集加载到 Python 的内存列表（RAM）中，或者拷贝到 `/dev/shm/`（Linux 共享内存盘）。从此位置构建 Dataset，彻底消除磁盘 IO 开销。”

---

## 4. 计算与存储的胶水：DataLoader 优化

`DataLoader` 是连接 CPU/存储与 GPU 的桥梁。即使硬件再好，配置错误的 DataLoader 也会导致性能崩塌。

**Rule of Thumb 指令：**

1.  **Workers 设置**：
    *   “请根据 `os.cpu_count()` 自动设置 `num_workers`。通常设为 CPU 核心数的一半，或者是 4-8 之间。不要写死。”
2.  **锁页内存 (Pin Memory)**：
    *   “在 `DataLoader` 中设置 `pin_memory=True`，以便数据能通过 DMA 直接传输到 GPU 显存。”
3.  **预取因子 (Prefetch Factor)**：
    *   “设置 `prefetch_factor=2`，确保 GPU 计算时 CPU 已经准备好了下两批数据。”

---

## 5. 性能排查：让代理制造“听诊器”

当训练速度慢时，代理无法直接调试。你需要让它生成**诊断工具**。

### 5.1 IO 瓶颈测试工具
> **Prompt**: “编写一个独立的 `benchmark_io.py` 脚本。它应该遍历我的 `Dataset` 对象，不做任何模型计算，只进行 `data_loader` 迭代。统计并打印 **Throughput (samples/second)**。如果在迭代过程中 CPU 利用率很低但速度很慢，打印警告‘可能是 IO 瓶颈’。”

### 5.2 GPU 利用率打点
> **Prompt**: “在训练循环中集成 `pynvml` 库。每 100 个 step 记录一次当前的 GPU 显存占用和 GPU 利用率。如果平均 GPU 利用率低于 70%，在日志中标记为 'Underutilized - Check CPU/IO/BatchSize'。”

### 5.3 完整的 Profiling 指令
> **Prompt**: “使用 `torch.profiler` 包装我的训练 step。配置它在 wait=1, warmup=1, active=3 的 schedule 下运行。导出 chrome trace json 文件。重点分析：是 'Kernel execution' 耗时最长，还是 'DataLoader' 或 'Memcpy' 耗时最长？”

---

## 6. 本章小结

1.  **不要假设**：代理默认生成的代码是给“单机单卡”写的。如果你的环境不同，必须显式声明（Level 1-4）。
2.  **显式搬运**：高性能训练的第一步永远是把数据从慢存储（NAS/S3）搬到快存储（NVMe/RAM）。把这个逻辑写进脚本里。
3.  **DDP 是标配**：只要涉及多卡，永远拒绝 `DataParallel`，强制要求 `DistributedDataParallel`。
4.  **混合精度是免费午餐**：现在的硬件环境下，默认就该开启 Mixed Precision。
5.  **IO 优先调试**：GPU 慢通常不是 GPU 的错，是数据喂得太慢。

---

## 7. 练习题 (Exercises)

### 基础题
1.  **VRAM 估算器**：让代理写一个 Python 函数，输入是模型参数量（如 7B）、精度（如 fp16）、Batch Size 和序列长度，估算训练所需的最小显存。
    *   *Hint*: 参数占用 + 梯度占用 + 优化器状态（Adam 是参数的2倍） + 激活值。
2.  **环境指纹**：编写一个脚本，输出当前环境的“指纹”：OS版本、CUDA版本、PyTorch版本、GPU型号、NVLink连接状态（用 `nvidia-smi topo -m`）、CPU 核数及 NUMA 架构。
3.  **MPS 回退**：写一段代码，自动选择最佳设备：首选 CUDA，次选 MPS (Mac)，兜底 CPU。

### 挑战题
4.  **模拟集群崩溃**：在单机多卡（DDP）脚本中，模拟 rank 1 进程在第 10 个 step 随机崩溃。编写指令让代理利用 `torch.distributed.elastic` (torchrun) 实现自动重启并从最近的 checkpoint 恢复训练。
    *   *Hint*: 关键在于 Checkpoint 的保存频率和加载逻辑，以及使用 `torchrun` 启动。
5.  **CPFS 友好型 Dataloader**：针对并行文件系统（如 CPFS/Lustre），元数据操作（`ls`, `open`）很慢，但吞吐很高。设计一个 Prompt，让代理优化 DataLoader：避免在每个 epoch 重新 `os.listdir` 遍历百万文件，而是将文件列表缓存到内存或生成的 JSON 索引文件中。
6.  **多机 Docker 环境构建**：编写一个 `docker-compose.yml` 生成指令，模拟两个节点（Node A, Node B）。要求配置共享内存（shm_size）以支持 PyTorch DataLoader，并开放正确的端口用于 NCCL 通信。

<details>
<summary>点击查看练习题答案方向</summary>

1.  **VRAM 公式**：$Mem \approx (Parameters + Gradients + Optimizer) + Activations$。对于 AdamW + FP16，静态内存约为参数量的 16-20 倍字节（bytes），激活值取决于架构和 batch size。
2.  **指纹脚本**：不仅要用 python 库，还要调用 shell 命令（如 `lscpu`, `nvidia-smi`）。
3.  **设备选择**：`device = "cuda" if torch.cuda.is_available() else "mps" if torch.backends.mps.is_available() else "cpu"`。
4.  **Elastic Training**：需要代码能够幂等地加载 checkpoint，并且不依赖固定的 `RANK` 环境变量（由 torchrun 动态分配）。
5.  **元数据缓存**：一次性扫描生成 `file_list.json`。Dataloader 初始化时只读这个 JSON。
6.  **Docker NCCL**：关键配置 `shm_size: '8gb'`，环境变量 `NCCL_SOCKET_IFNAME`，以及 `--network host` 或端口映射。

</details>

---

## 8. 常见陷阱与错误 (Gotchas)

### 1. `num_workers` 的内存爆炸
*   **现象**：程序刚跑起来，系统内存（RAM）就飙升直到死机。
*   **原因**：PyTorch DataLoader 的多进程采用 fork 模式。如果你在 Dataset 的 `__init__` 里加载了巨大的数据对象（如一个 10GB 的 Python List），每个 worker 进程都会复制一份内存（Copy-on-Write 失败时）。
*   **调试**：要求代理将大数据的加载移到 `__getitem__` 中，或者使用内存映射（mmap）。

### 2. NCCL 通信超时 (Watchdog Timeout)
*   **现象**：多机训练中，训练卡在某处，然后报错 `NCCL watchdog timeout`。
*   **原因**：通常是某张卡的处理速度慢于其他卡（硬件故障或负载不均），或者网络防火墙阻挡了通信端口。
*   **调试**：设置环境变量 `NCCL_DEBUG=INFO` 甚至 `NCCL_DEBUG=DETAIL`，查看具体卡在哪一步集合通信（AllReduce/Broadcast）。

### 3. "CPU 瓶颈" 伪装成 "GPU 问题"
*   **现象**：GPU 利用率在 0% 和 100% 之间剧烈跳变。
*   **原因**：数据预处理太慢（如在 CPU 上做繁重的图像增强）。
*   **调试**：将预处理逻辑移到 GPU 上（如使用 NVIDIA DALI 或 Kornia），或者增加 CPU 核心分配。

### 4. 忘记 `barrier()`
*   **现象**：只在 rank 0 下载数据，但 rank 1 试图立刻读取，导致“文件未找到”报错。
*   **解决**：在非并行操作（如下载数据、创建目录）前后，必须插入 `dist.barrier()`，确保所有进程同步。

### 5. 僵尸进程
*   **现象**：训练脚本 Crash 后，显存依然被占用。
*   **原因**：Python 主进程死了，但子进程（DataLoader workers）没死透。
*   **解决**：养成习惯使用 `pkill -f python` 或 `killall python` 清理环境，或者用 `torchrun` 管理进程生命周期。
