# [Chapter 06] 计算天梯与存储：从 CPU 到多机多卡的工程现实

## 1. 开篇：别让你的代码“撞墙”

当你让 OpenAI Codex 或 Claude 写一段训练代码时，它通常会给出一个标准的 PyTorch/TensorFlow 模版。但在工程现实中，"跑得通"和"跑得好"之间隔着硬件的鸿沟。

本章的目标是让你掌握如何向 AI 代理描述你的**计算环境（Compute Environment）**和**存储层级（Storage Hierarchy）**。你将学习如何编写指令，让代理生成的代码能够：
1.  **适配硬件**：从 MacBook 的 MPS 加速到服务器的 CUDA 核心。
2.  **扩展规模**：从单机单卡平滑过渡到多机多卡分布式训练。
3.  **喂饱算力**：利用各级存储（RAM/SSD/NAS）解决 IO 瓶颈，避免 GPU 空转。

你的指令应当包含“资源规格说明书”，而不仅仅是算法逻辑。

---

## 2. 计算天梯 (The Compute Ladder)

计算资源不是平铺的，而是一个陡峭的天梯。每一级的代码模式、通信开销和优化策略都完全不同。在向代理下达任务时，首先要明确你站在天梯的哪一级。

### 2.1 天梯层级图

```ascii
      [ Level 4: Multi-Node Cluster ]
      -------------------------------
      复杂度: 极高 | 瓶颈: 网络带宽/容错
      关键词: Slurm, K8s, RDMA, Checkpoint
            /                \
           /                  \
   [ Level 3: Single Node Multi-GPU ]
   ----------------------------------
   复杂度: 高 | 瓶颈: PCIe/NVLink/CPU
   关键词: DDP, Gradient Accumulation, SyncBN
         /                      \
        /                        \
 [ Level 2: Single GPU (CUDA/MPS) ]
 ----------------------------------
 复杂度: 中 | 瓶颈: 显存(VRAM)/算子
 关键词: Batch Size, Precision (fp16/bf16), Kernel
      /                          \
     /                            \
[ Level 1: CPU (NumPy/Pandas/C++) ]
-----------------------------------
复杂度: 低 | 瓶颈: 单核主频/内存带宽
关键词: Vectorization, OpenMP, Multiprocessing
```

### 2.2 如何向代理描述计算约束

不要只说“写个训练脚本”，要根据层级附加约束条件：

*   **针对 Level 1 (CPU/Data Processing)**：
    *   **指令关键词**：`vectorization` (向量化), `parallelism` (多进程), `NUMA aware`。
    *   **典型Prompt**：“请使用 Python `multiprocessing` 优化这段数据预处理代码，确保利用满我机器上的 64 个 CPU 核心，避免 GIL 锁限制。”

*   **针对 Level 2 (Single GPU/MPS)**：
    *   **指令关键词**：`MPS` (Apple Silicon), `CUDA`, `Mixed Precision` (混合精度), `Gradient Checkpointing` (梯度检查点)。
    *   **典型Prompt**：“针对 24GB 显存的 NVIDIA 4090 优化此模型。请使用 `torch.compile` 和 `bf16` 混合精度，如果显存不足，自动启用梯度累积（Gradient Accumulation）而不是减小 Batch Size。”

*   **针对 Level 3 (Multi-GPU)**：
    *   **指令关键词**：`DDP` (DistributedDataParallel), `NCCL`, `Device Affinity`。
    *   **典型Prompt**：“将此脚本升级为支持单机 8 卡训练。请使用 `torch.distributed.run` 启动方式，确保 DataLoader 的 `num_workers` 和 `pin_memory` 设置正确以避免 CPU 瓶颈。”

*   **针对 Level 4 (Multi-Node)**：
    *   **指令关键词**：`rank`, `world_size`, `master_addr`, `fault tolerance`。
    *   **典型Prompt**：“修改代码以支持多节点运行。增加断点续训（resume from checkpoint）逻辑，确保任何节点失败重启后不丢失进度。日志只在 Rank 0 输出。”

---

## 3. 存储层级与数据管线 (Feeding the Beast)

GPU 计算速度极快，如果数据供给（IO）跟不上，GPU 就会处于“饥饿”状态（利用率波动）。你必须指导代理如何管理数据存放和读取。

### 3.1 存储金字塔与访问代价

```ascii
     [ L1: Tmpfs / RAM Disk ]
     ------------------------
     速度: ~内存速度 | 容量: 小 | 易失性: 高
     用途: 极高频访问的小文件、IPC通信、Cache
            ^
            |
     [ L2: Local NVMe SSD ]
     -----------------------
     速度: ~GB/s | 容量: 中 | 易失性: 中
     用途: 训练数据集(Scratch)、Checkpoint
            ^
            |
     [ L3: Parallel FS (CPFS/Lustre) ]
     ----------------------------------
     速度: 高吞吐/高延迟 | 容量: 极大
     用途: 集群共享数据、大规模预训练
            ^
            |
     [ L4: NAS / NFS / Object Store ]
     --------------------------------
     速度: 慢 | 容量: 无限
     用途: 代码库、原始数据归档、最终模型保存
```

### 3.2 存储策略的“人类指令”

代理通常不知道你的磁盘路径挂载在什么介质上。你需要显式告知：

1.  **临时数据（Tmpfs/Scratch）原则**：
    *   **指令**：“请在脚本开头添加数据搬运逻辑：在训练开始前，将数据集从 `/mnt/nas/data.zip` 解压到本地 SSD `/scratch/job_id/` 或内存盘 `/dev/shm` 中，训练直接读取本地路径。”

2.  **持久化（Persistence）原则**：
    *   **指令**：“Checkpoints 不要写在本地临时目录，必须每 1000 step 同步写入到共享存储 `/mnt/nas/experiments/`。请使用异步写入或单独的线程，以免阻塞训练主循环。”

3.  **小文件噩梦（Small Files Problem）**：
    *   **指令**：“我的数据集包含 100 万张小图片。请不要直接读取零散文件。请写一个预处理脚本将它们打包成 WebDataset 或 TFRecord 格式，并修改 DataLoader 以流式读取。”

---

## 4. 性能排查：让代理写“听诊器”

当程序跑得慢时，不要直接问“为什么慢”，因为代理看不见你的机器。要让代理写出能够**探测**环境的工具。

**Rule of Thumb:** 先测 IO，再测 CPU，最后看 GPU。

*   **指令示例**：
    *   “写一个最小化的 `benchmark_dataloader.py`，只跑 DataLoader 不跑模型计算，统计每秒能吐出多少个 batch。如果吞吐量低于 50 batches/s，不仅要报错，还要打印出 CPU 使用率。”
    *   “在训练循环中插入 `torch.profiler`，分析前 10 个 step。输出 Chrome Trace JSON 文件，并告诉你这一步主要是卡在 Kernel 计算（GPU Bound）还是数据拷贝（IO Bound）。”

---

## 5. 本章小结

1.  **指令即配置**：在 Prompt 中明确你的硬件规格（CPU 核数、GPU 型号/数量、互联方式）。
2.  **计算分级**：根据任务规模（单卡 vs 多机）要求代理使用不同的并行策略（DDP, FSDP 等）。
3.  **IO 敏感**：指导代理将热数据放入快存储（SSD/Tmpfs），冷数据放入慢存储（NAS），并处理好数据搬运。
4.  **可观测性**：要求代理产出的代码包含性能打点（Profiling），让硬件瓶颈显性化。

---

## 6. 练习题 (Exercises)

### 基础题
1.  **环境探测**：让代理写一个 Python 脚本，自动输出当前机器的以下信息：CUDA 版本、GPU 数量及名称、可用显存大小、CPU 核心数、当前目录所在的文件系统类型。
2.  **数据搬运工**：编写一条指令，要求代理生成一个 Makefile 目标 `make setup-data`。功能是：检查 `/dev/shm/data` 是否存在，不存在则从 `./data.tar.gz` 解压过去，并校验文件数量。
3.  **MPS 适配**：你有一段只写了 `.cuda()` 的 PyTorch 代码。请写一条指令，让代理将其重构为兼容 Mac M1/M2 (MPS) 和 Linux (CUDA) 以及 CPU 的通用代码。

### 挑战题
4.  **DDP 改造**：给定一个简单的单卡 PyTorch MNIST 训练脚本（提供文件内容）。请写出一套完整的指令，让代理将其改造为支持 `torch.distributed.run` 的单机多卡版本。
    *   *Hint*: 需要处理 `DistributedSampler`、`rank` 获取、模型包装以及只在 rank 0 打印日志的逻辑。
5.  **内存盘耗尽防御**：如果你使用 `/dev/shm` (通常只有系统内存的一半) 存数据，可能会爆满导致死机。请设计一条指令，让代理写一个监测脚本：如果 `/dev/shm` 使用率超过 90%，则自动清理最旧的文件或发出警报。
6.  **多机多卡模拟**：在没有真实集群的情况下，如何验证多机多卡代码的逻辑正确性？请设计一条指令，让代理利用 Docker Compose 模拟两个节点（容器），并跑通一个极简的分布式打印任务（Hello form Rank X）。
    *   *Hint*: 关键在于设置 `MASTER_ADDR` 和 `MASTER_PORT` 以及容器间的网络互通。

<details>
<summary>点击查看练习题提示与方向</summary>

1.  **提示**：使用 `torch.cuda.get_device_properties`，`os.cpu_count()`，以及 `df -T .` 命令。
2.  **提示**：Makefile 中可以使用 shell 命令。注意幂等性（检查是否存在）。
3.  **提示**：定义一个 `device` 变量，检测 `torch.backends.mps.is_available()`。
4.  **提示**：Prompt 中明确要求“使用标准的 DDP 模式，而非 DataParallel”，“确保随机种子在不同进程中处理正确”。
5.  **提示**：结合 `shutil.disk_usage` 和 `os.stat` (获取 mtime)。
6.  **提示**：这需要代理写 `docker-compose.yml` 和 `Dockerfile`。容器入口脚本需要接收 `RANK` 和 `WORLD_SIZE` 环境变量。

</details>

---

## 7. 常见陷阱与错误 (Gotchas)

### 1. 隐形的数据加载瓶颈
*   **现象**：GPU 利用率忽高忽低（锯齿状），代理一直尝试优化模型结构。
*   **原因**：DataLoader 的 `num_workers=0`（默认值）或者读取小文件太慢。
*   **调试**：**不要**让代理盲目改模型。**要**让代理写一个“空跑”脚本，把模型计算部分注释掉，只测 DataLoader 的速度。

### 2. 显存溢出 (OOM) 的误导
*   **现象**：程序崩溃，报错 CUDA OOM。
*   **错误做法**：直接让代理“把模型改小一点”。
*   **正确做法**：先检查是否有多余的张量未释放（内存泄漏），是否在验证集计算时忘了 `with torch.no_grad():`。让代理检查代码中的显存管理习惯。

### 3. 多卡死锁 (Deadlock)
*   **现象**：DDP 训练卡在某处不动，不报错，GPU 显存占用着但利用率为 0。
*   **原因**：不同 rank 的进程控制流不一致（例如 rank 0 跑去验证了，rank 1 还在等同步）。
*   **调试**：强制设置环境变量 `TORCH_DISTRIBUTED_DEBUG=DETAIL`。要求代理检查所有 `dist.barrier()` 和集合通信操作是否在所有分支都对齐。

### 4. 伪并行 (Pseudo-Parallelism)
*   **现象**：用了多线程/多进程，但速度没变快。
*   **原因**：Python 的 GIL 锁（多线程无效），或者数据拷贝到子进程的开销大于计算开销。
*   **调试**：对于计算密集型，要求代理使用 `multiprocessing` 或 C++ 扩展；对于 IO 密集型，多线程才有效。不要迷信“自动优化”。
