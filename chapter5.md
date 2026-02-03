# Chapter 05: 提高可复现性——环境、依赖、数据与随机性

> **本章核心论点**：
> 在 AI 辅助编程时代，代码生成的速度是之前的 10 倍，环境腐烂的速度也是之前的 10 倍。
> **代码（Code）只是冰山一角，环境（Context）才是冰山基座。**
> 如果你不能一键复现运行环境，那么 AI 生成的每一行代码都是不可维护的技术债务。

---

## 05.1 开篇：从“在我机器上能跑”到“在任何地方能跑”

当你对 AI 说“写个脚本分析这组数据”时，你实际上是在假设一个**隐形的巨大上下文**：
*   你假设 Python 已经装好了。
*   你假设 `pandas` 是新版的（或者旧版的）。
*   你假设 CUDA 驱动和 PyTorch 版本是匹配的。
*   你假设系统里有 `wget` 或 `unzip`。

AI 为了取悦你，通常会省略这些“琐事”，直接给出核心逻辑代码。结果就是：
1.  **依赖地狱**：代码里用了 `pandas.DataFrame.map`（新版特性），而你的环境里还是 `applymap`。
2.  **系统差异**：AI 写的路径是 `/tmp/data`（Linux），而你在 Windows 上跑。
3.  **幽灵依赖**：代码跑通了，因为你全局环境装了 `requests`，但当你把代码发给同事，他根本跑不起来，因为 `requirements.txt` 里没有这一行。

**高效使用 AI 的标志，不是它能写多复杂的算法，而是它能否交付一个“自带干粮”的工程包。**

---

## 05.2 可复现性天梯（Reproducibility Ladder）

在下达指令前，先根据任务性质决定你要哪一级的复现能力。等级越高，Prompt 越复杂，但健壮性越强。

```ascii
Level 0: 随缘复现 (Works on My Machine)
   |-- 依赖：全局环境 (Global Env)
   |-- 风险：极高。换台机器必挂，下周再跑必挂。
   |-- 适用：一次性 regex 转换、临时计算。

Level 1: 声明式复现 (Declared Dependencies)
   |-- 依赖：requirements.txt / package.json
   |-- 特点：指明了库名，但可能没锁版本 (pandas vs pandas==2.0)。
   |-- 适用：快速原型验证。

Level 2: 严格锁定 (Strict Locking) <--- [推荐起步标准]
   |-- 依赖：uv.lock / poetry.lock / conda-lock.yml
   |-- 特点：锁定整个依赖树的哈希值。
   |-- 适用：个人项目、长期维护的脚本。

Level 3: 系统隔离 (System Isolation) <--- [工程交付标准]
   |-- 依赖：Dockerfile / DevContainer
   |-- 特点：锁定 OS 库 (apt/yum)、glibc 版本、环境变量。
   |-- 适用：团队协作、CI流水线、生产部署。

Level 4: 比特级一致 (Bit-for-bit)
   |-- 依赖：Nix / Bazel + 固定硬件
   |-- 特点：消除二进制差异。
   |-- 适用：金融核心、科学计算基准。
```

### 🎯 针对不同等级的 Prompt 策略

*   **Target Level 2**:
    > "Don't just give me code. Generate a `pyproject.toml` using `uv` syntax. Pin all dependencies to specific versions."
*   **Target Level 3**:
    > "Wrap this solution in a `Dockerfile`. Ensure it builds on a clean `python:3.11-slim` image. Handle all system-level dependencies (like `libgl1` for opencv)."

---

## 05.3 现代 Python 依赖治理：Pip, Conda, UV

AI 的训练数据包含大量过时的 `pip install` 和 `requirements.txt` 写法。你需要强制它使用现代工具链。

### 1. `uv`：AI 时代的依赖利器
**强烈推荐**。`uv` (by Astral) 是 Rust 编写的 Python 包管理器，速度极快。
*   **为什么适合 AI 协作？**
    *   AI 经常犯错，导致你需要反复重装环境。Conda 需要几分钟解决依赖，`uv` 只需要几毫秒。
    *   **Inline Metadata (PEP 723)**：这是杀手级特性。你可以让 AI 把依赖直接写在 Python 脚本文件的头部注释里。

**指令示例（让 AI 写自带依赖的脚本）**：
> **Instruction**: Write a standalone Python script for web scraping.
> **Constraint**: Use **PEP 723 inline script metadata** to declare dependencies (`requests`, `beautifulsoup4`).
> **Goal**: I want to run it with a single command: `uv run scraper.py`. Do not ask me to create a venv manually.

**AI 输出的脚本头部**：
```python
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "requests==2.31.0",
#     "beautifulsoup4==4.12.2",
# ]
# ///
import requests
...
```

### 2. Conda / Mamba：跨越语言边界
如果你做深度学习、地理信息（GDAL）、生物信息，必须用 Conda。
*   **痛点**：Conda 导出的 `environment.yml` 经常包含 `build string`（如 `py39_cuda11.8_0`），这是平台特定的。直接给同事用通常会报错。
*   **Fix Prompt**：
    > "Create an `environment.yml`. List only **top-level dependencies**. Do **not** include build strings or specific platform hashes. Keep it cross-platform compatible."

### 3. 锁文件的哲学
*   **Rule of Thumb**：如果是 Application（应用/服务），必须锁死版本（`==`）；如果是 Library（库），则放宽范围（`>=`）。
*   让 AI 明白这一点：“Since this is a standalone tool, pin all versions strictly to ensure reproducibility.”

---

## 05.4 容器化工程：把 AI 关进 Docker

当任务涉及 OS 级库（如 `ffmpeg`, `imagemagick`, `cuda`）时，Python 虚拟环境失效。此时必须要求交付 `Dockerfile`。

### AI 写 Dockerfile 的常见坏毛病
AI 经常写出“能跑但有毒”的 Dockerfile：
1.  **Root 裸奔**：默认用 root 运行，文件权限一团糟。
2.  **缓存失效**：把 `COPY . .` 放在 `RUN pip install` 之前，导致改一行代码就要重新下载所有依赖。
3.  **镜像臃肿**：不清理 apt 缓存，不使用 multi-stage build。

### ✅ 标准化 Docker 指令模板
把这段话保存到你的 Prompt 库中：

> **Requirement: Dockerization**
> Create a production-ready `Dockerfile` for this project. Follow these best practices:
> 1.  **Base Image**: Use specific tags (e.g., `python:3.11-slim-bookworm`), never `latest`.
> 2.  **Ordering**: Install dependencies *before* copying source code to leverage layer caching.
> 3.  **User**: Create a non-root user (UID 1000) named `appuser` and switch to it.
> 4.  **No Cache**: Use `pip install --no-cache-dir` and clean up `apt-get` lists.
> 5.  **Env**: Set `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUNBUFFERED=1`.

### DevContainers：究极的复现
如果你使用 VS Code，让 AI 生成 `.devcontainer/devcontainer.json`。
这能确保**你的编辑器环境**与**运行环境**完全一致（包括 Lint 工具、格式化工具的版本）。

---

## 05.5 数据版本与实验管理

代码复现了，环境复现了，为什么结果还是不对？因为数据变了，或者随机种子（Seed）在跳舞。

### 1. 数据清单（Data Manifest）
严禁在 AI 生成的代码中出现硬编码的绝对路径（如 `df = pd.read_csv('/Users/alex/downloads/data.csv')`）。

**指令要求**：
*   所有路径必须通过环境变量或配置文件读取。
*   编写一个 `make data` 目标，负责下载、解压并**校验文件的 SHA256 哈希**。

**ASCII 流程：数据管道的可复现性**
```ascii
[Raw Data Source] --(1. Download Script)--> [raw/]
                                              |
                                     (2. Checksum Validation)
                                              |
                                              v
[Verified Raw Data] --(3. Preprocessing Script)--> [processed/v1/]
                                                        |
                                            (4. Read-Only for Training)
```

### 2. 随机性的诅咒 (Determinism)
在机器学习中，“跑两次结果不一样”是巨大的调试障碍。
简单的 `random.seed(42)` 往往不够，特别是涉及 GPU 时。

**Gotcha**: PyTorch 的 DataLoader 如果开启多进程 (`num_workers > 0`)，每个 worker 的种子必须独立初始化。

**给 AI 的指令**：
> "Implement a `set_seed(seed)` function that fixes randomness for: `random`, `numpy`, `torch`, and `torch.cuda`.
> Also, set `torch.backends.cudnn.deterministic = True` and `benchmark = False`.
> **Warning**: Mention if any specific operations (like `atomicAdd` in CUDA) are inherently non-deterministic."

---

## 05.6 可复现的“运行说明书” (Runbook)

最后，要求 AI 交付的不是代码片段，而是一个**“最小可运行包” (MRE)**。
最简单的检验标准：我能否在一个全新的临时目录里，用 3 行命令跑通？

### 交付物验收标准（Definition of Done）
要求 AI 补全以下 `README.md` 的片段：

```markdown
## Quick Start (Reproduction Steps)

# 1. Environment Setup
make env  # or: uv sync / docker build

# 2. Data Preparation
make data # Downloads and verifies data hash

# 3. Execution
make run  # Runs the main pipeline

# 4. Verification
make test # Verifies the output matches expected artifacts
```

如果 AI 不能提供这样的入口，说明任务没完成。

---

## 05.7 本章小结

1.  **环境是资产**：Lockfile 和 Dockerfile 与源代码同等重要，必须入库。
2.  **UV 是首选**：对于纯 Python 任务，`uv` 的内联元数据是目前最快、最干净的复现方案。
3.  **Docker 是底线**：涉及系统库时，不要挣扎，直接上容器。
4.  **数据要验身**：没有哈希校验的数据下载脚本是不合格的。
5.  **拒绝隐式依赖**：所有依赖必须显式声明，不管是 Python 包还是 OS 库。

---

## 05.8 练习题

### 基础题 (Basic)
1.  **Refactoring**: 将一段仅包含 `import pandas` 和 `import sklearn` 的散装 Python 脚本，改写为包含 PEP 723 元数据的脚本，使其可以用 `uv run` 直接执行。
2.  **Debug**: AI 给你生成了一个 `Dockerfile`，构建后体积高达 1.5GB。请写出一段 Prompt，要求 AI 优化镜像体积（提示：Multi-stage, Alpine/Slim, 清理缓存）。
3.  **Locking**: 解释为什么在生产环境中，`pip install -r requirements.txt` (无哈希) 是危险的？

### 挑战题 (Challenge)
4.  **The "Time Travel" Prompt**: 你需要运行一个 4 年前的 Tensorflow 1.x 项目。请编写一段详细的 Prompt，要求 AI 构建一个 Docker 环境，处理 Python 3.6 的生命周期结束（EOL）问题以及 CUDA 10.0 的兼容性问题。
5.  **Hardware Independence**: 编写一个 PyTorch 训练脚本的规范（Spec），要求 AI 处理 `MPS` (Mac), `CUDA` (NVIDIA), 和 `CPU` 的设备自动选择，并确保在三种硬件上都能跑通（即使速度不同）。
6.  **Make it foolproof**: 为一个复杂的 RAG（检索增强生成）系统设计一个 `Makefile` 接口，要求只需输入 `make deploy` 就能自动检查 Docker、API Key 环境变量、以及本地向量数据库是否存在。

<details>
<summary>点击查看提示 (Hints)</summary>

1.  **Hint**: 关注 `/// script` 块的写法。
2.  **Hint**: 关键词：`--no-install-recommends`, `python:slim`, `COPY --from=builder`.
3.  **Hint**: 供应链攻击、依赖包偷偷更新导致 API 不兼容。
4.  **Hint**: 需要寻找旧版基础镜像（如 `nvidia/cuda:10.0-cudnn7-devel-ubuntu18.04`），并可能需要更换 apt 源（因为 archive.ubuntu.com 可能已归档）。
5.  **Hint**: 使用 `torch.device` 逻辑，重点检查 `.to(device)` 的位置，以及某些算子在 MPS 上不支持的回退机制。
6.  **Hint**: 使用 Makefile 的条件判断 `ifndef`, `check_tool` 函数，以及 `docker compose up -d` 的健康检查。

</details>

---

## 05.9 常见陷阱与错误 (Gotchas)

| 陷阱 (Gotcha) | 现象 | 解决方案 |
| :--- | :--- | :--- |
| **UID Mismatch** | Docker 生成的文件在宿主机上是 `root` 权限，删都删不掉。 | 在 Dockerfile 中创建与宿主机 UID 相同的用户，或使用 `docker run -u $(id -u):$(id -g)`。 |
| **APT Update Fail** | Docker 构建时 apt update 报错 404/Hash mismatch。 | 基础镜像太老或网络问题。要求 AI 换源，或使用更新的 tag (如 `bookworm` 而非 `buster`)。 |
| **Implicit CWD** | 脚本里写了 `open('data.txt')`，结果必须在特定目录跑才行。 | 强制要求使用 `Path(__file__).parent / 'data.txt'` 来定位文件，摆脱对当前工作目录（CWD）的依赖。 |
| **Secrets in Docker** | AI 把 `ENV API_KEY=sk-...` 写进了 Dockerfile。 | **绝对禁止**。要求使用 `--mount type=secret` 或运行时传入环境变量。Dockerfile 里只能有默认的空值。 |
| **Matplotlib Headless** | 服务器上跑图表生成报错：`TclError: no display name`。 | 要求 AI 在 import matplotlib 后立即设置 `matplotlib.use('Agg')`。 |

> **调试技巧**：当 AI 说“我修复了环境问题”时，不要信。要求它输出一个验证命令（如 `python -c "import cv2; print(cv2.getBuildInformation())"`），根据这个命令的输出确认它是否真的修好了。
