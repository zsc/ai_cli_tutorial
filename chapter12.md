# Chapter 12: 评测与调试：把“感觉更好”变成“指标更好”

**开篇段落**

在与 AI 代理（Agent）协作时，工程师最容易犯的错误就是**过早信任**。当 Claude 或 Codex 秒速生成了重构代码，或者声称“修复了竞态条件”时，它是真的修好了，还是仅仅掩盖了症状？在传统的软件工程中，Code Review 是防线；但在 AI 辅助编程时代，代码生成的量级和速度远超人类肉眼 Review 的极限。因此，我们需要将**“验收”**这一环节自动化、脚本化、指标化。

本章将教你如何编写“人类指令”，要求 AI 不仅交付业务代码，还要交付**证明代码正确性和性能的证据**。我们将建立从“最小可用评测（MVE）”到“自动化调试协议”的完整闭环。记住我们的核心信条：**没有复现脚本的 Bug 不存在，没有对比数据的优化是伪科学。**

---

## 12.1 最小可用评测 (Minimum Viable Evaluation, MVE)

MVE 是指以最小的成本建立一个**“基线（Baseline） vs 新方案（Candidate）”**的对比环境。不要让 AI “直接优化代码”，要让它“在测试台（Test Rig）上优化代码”。

### 12.1.1 定义“测试台”
一个合格的 MVE 测试台必须包含三个组件，你应当要求 AI 在开始任务前先构建它们：

1.  **Runner (执行器)**：一个能同时运行旧代码和新代码的脚本。
2.  **Dataset (固定数据集)**：一组**静态的**、**确定性的**输入数据（JSON/CSV/二进制文件）。绝对不要在测试中使用 `random.random()` 生成实时数据，除非你锁定了 Seed。
3.  **Comparator (比较器)**：负责比对两者输出的正确性（Hash/Diff）和性能差异。

### 12.1.2 指令示例：构建 MVE
不要自己写测试台，让 AI 写。

> **Human Instruction Example:**
> "在重构 `parser.py` 之前，请先创建一个评测脚本 `scripts/eval_parser.py`。
> 要求：
> 1. 生成 1000 条典型的 JSON 日志数据保存为 `tests/data/bench_data.json`。
> 2. 脚本需加载该数据，分别调用 `parser_old.parse` (基线) 和 `parser_new.parse` (你的修改)。
> 3. **验收标准**：断言两者的输出对象完全一致 (Deep Equal)。
> 4. **性能输出**：打印两者处理这 1000 条数据的耗时对比。
> 5. 这是一个只读操作，不要修改现有逻辑，只创建评测工具。"

### 12.1.3 MVE 架构图

```text
       [ 静态输入数据 (bench_data.json) ] <---- 锁定！
                  |
        +---------+---------+
        |                   |
   [ Baseline (HEAD) ]  [ Candidate (WIP) ]
   (Git stash / Old)    (Current Change)
        |                   |
    [ 产物 A ]          [ 产物 B ]
        |                   |
        +---------+---------+
                  |
           [ 比较器 (Comparator) ]
                  |
        +---------+---------+------------------+
        |                   |                  |
 [ 正确性 (Correctness) ] [ 性能 (Latency/Mem) ] [ 资源 (CPU/IO) ]
   SHA256(A) == SHA256(B)?   Time(B) < Time(A)?      Peak Mem usage
```

---

## 12.2 基准测试与性能回退 (Benchmarking & Regression)

AI 非常擅长做局部优化（比如把 Python 的 for 循环改成 list comprehension），但往往缺乏全局视野，容易引入隐蔽的性能回退（比如增加了不必要的内存拷贝）。

### 12.2.1 工具选择：让专业工具做专业事
让 AI 生成调用专业工具的脚本，而不是自己手写计时器。

*   **CLI 端到端**：使用 `hyperfine`。它是 Rust 编写的命令行基准测试工具，支持预热、统计分析和参数化。
*   **Python 微基准**：使用 `pytest-benchmark` 或 `timeit`。
*   **Go 微基准**：标准库 `go test -bench`。

### 12.2.2 统计学显著性 (Statistical Significance)
AI 可能会说：“看，快了 0.01秒！”。这可能是噪音。
**Rule of Thumb**：
*   **Runs (运行次数)**：至少 30 次。
*   **Warmup (预热)**：至少 5 次（让 JIT 介入或文件系统缓存生效）。
*   **Metric (指标)**：关注 **P95 / P99** 延迟，而非平均值。

### 12.2.3 性能门禁 (Regression Gate)
在 `Makefile` 或 CI 中设立门禁。

> **Human Instruction Example:**
> "运行基准测试。如果新代码的 P99 延迟比基线慢了超过 5%，请自动视为**失败** (Exit Code 1)，并生成一份性能回退分析报告 `perf_regression.md`。"

---

## 12.3 Debug 工作流：协议化排障

当代码崩溃时，随意的对话（“它报错了，你看看”）通常效率低下。你需要强制执行一套 **“复现 -> 定位 -> 修复 -> 验证”** 的协议。

### 12.3.1 调试四步法 (The Protocol)
在 Prompt 中明确要求 AI 必须按步骤执行，**严禁跳步**。

#### Step 1: 最小复现 (Minimal Reproduction)
*   **指令**：“不要看代码，先写一个脚本 `repro.py`。这个脚本运行时必须**稳定复现**上述错误。如果不能复现，就不要尝试修复。”
*   **产物**：一个独立的、极简的脚本，包含导致崩溃的数据。

#### Step 2: 定位与插桩 (Isolation & Instrumentation)
*   **指令**：“使用二分法或在关键路径插入日志。找出具体是哪个变量的状态不符合预期。输出你的分析过程。”
*   **产物**：带有调试日志的代码 diff，或具体的堆栈分析。

#### Step 3: 假设与修复 (Hypothesis & Fix)
*   **指令**：“基于 Step 2 的证据，提出你的修复假设，然后生成 Patch。”
*   **产物**：修复代码。

#### Step 4: 验证 (Verification)
*   **指令**：“再次运行 `repro.py`。证明错误已消失。同时运行现有的单元测试，确保没有破坏其他功能。”

### 12.3.2 调试漏斗图

```text
[ 原始错误现象 (Log/User Report) ]
          |
          V
+-------------------------------+
|  阶段 1: 捕获 (Capture)        | <--- AI 必须在此停留，直到脚本就绪
|  产出: repro_script.py        |
+-------------------------------+
          | (运行脚本复现成功)
          V
+-------------------------------+
|  阶段 2: 剖析 (Analyze)        | <--- 禁止盲猜，必须看变量值
|  动作: Add Logs / Bisect      |
+-------------------------------+
          | (定位到具体行号)
          V
+-------------------------------+
|  阶段 3: 手术 (Surgery)        | <--- 最小化修改
|  动作: Apply Fix              |
+-------------------------------+
          |
          V
+-------------------------------+
|  阶段 4: 活检 (Biopsy)         |
|  验证: Run Repro + Run Tests  |
+-------------------------------+
```

---

## 12.4 失败工件管理 (Failure Artifacts)

调试不是一次性的，它是资产积累的过程。你需要教 AI 如何“打扫战场”，将失败的信息结构化保存，以便人类或其他 Agent 分析。

### 12.4.1 工件目录结构
建议在项目根目录建立标准的 `artifacts/` 目录。

```text
artifacts/
├── crash-20231027-1400/
│   ├── metadata.json       # commit_id, os, python_version, args
│   ├── stdout.log          # 标准输出
│   ├── stderr.log          # 错误堆栈
│   ├── input_payload.json  # 导致崩溃的输入数据
│   ├── env.lock            # 当时的依赖锁文件
│   └── screenshot.png      # (如果是 GUI 测试)
```

### 12.4.2 自动收集脚本
编写一个 wrapper 脚本（或让 AI 写），当命令失败时自动收集上述信息。

> **Script Tip:** 使用 `trap` 命令在 shell 脚本中捕获退出信号。
> `trap 'collect_artifacts' ERR`

---

## 12.5 高级技巧：利用 AI 生成“反向测试” (Fuzzing)

除了一般的单元测试，AI 非常擅长编写 **Property-Based Tests（基于属性的测试）** 或 Fuzzing（模糊测试）脚本。它能生成人类意想不到的边缘情况（空字符、超长字符串、非法 Unicode）。

**Rule of Thumb**:
不要问 AI “这段代码对吗？”，要问它 **“请生成 50 个可能导致这段代码崩溃的恶意输入，并写一个脚本来攻击它。”**

*   **Python**: 结合 `hypothesis` 库。
*   **Go**: 结合 `gofuzz` 或标准库 Fuzzing。
*   **Rust**: 结合 `proptest`。

---

## 本章小结

1.  **MVE 是契约**：在修改代码前，必须先有一个能一键运行、可量化的对比测试台。
2.  **指标优于直觉**：只接受 P95/P99 延迟、吞吐量、内存峰值等硬指标，拒绝“优化了一下”的模糊描述。
3.  **调试协议化**：强制 AI 遵守 `Repro -> Isolate -> Fix -> Verify` 的四步流程，没有复现脚本就不许改代码。
4.  **失败即资产**：结构化存储每一次失败的现场（Logs, Inputs, Env），它们是防止回归的最佳测试用例。

---

## 练习题

### 基础题 (50%)
1.  **MVE 脚本编写**：假设你要让 AI 优化一个正则表达式。编写一条指令，要求 AI 创建一个 Python 脚本，该脚本需生成 10,000 个随机字符串（包含匹配和不匹配的），并使用 `timeit` 模块对比 `old_regex` 和 `new_regex` 的匹配速度。
2.  **Hyperfine 入门**：写出使用 `hyperfine` 对比两个命令 `sleep 0.5` 和 `sleep 0.51` 的完整命令，要求预热 3 次，运行 10 次。
3.  **调试 Prompt 设计**：你遇到一个 "IndexError: list index out of range"。请写出一段 Prompt，明确禁止 AI 直接给出修复代码，而是要求它先解释原因并给出一个复现用的极简 List 数据。
4.  **工件收集**：设计一个简单的 `run_test.sh` 伪代码，当测试失败时，将当前的 `app.log` 复制到 `artifacts/fail-<timestamp>/` 目录中。

### 挑战题 (50%)
5.  **自动化 Git Bisect**：
    *   *场景*：某个功能在过去 50 个 commit 中坏掉了。
    *   *任务*：设计一个 Prompt，指导 AI 编写一个脚本，该脚本能配合 `git bisect run` 自动判断当前 commit 是好是坏（返回 0 或 1）。AI 需要处理编译失败等“无法判断”的中间状态（返回 125）。
6.  **AI 驱动的模糊测试**：
    *   *场景*：你有一个解析 Markdown 的函数。
    *   *任务*：要求 AI 使用 Python 的 `hypothesis` 库编写测试，策略是生成“包含深层嵌套列表和未闭合标签”的 Markdown 文本，验证解析器是否会抛出异常或陷入死循环。
7.  **竞争条件 (Race Condition) 复现**：
    *   *场景*：由于多线程问题，偶尔（1%概率）会出现计数器错误。
    *   *任务*：普通的复现脚本跑一次是没用的。设计一个指令，要求 AI 编写一个“压力复现器”，并发运行该逻辑 1000 次，并统计错误出现的频率。
8.  **开放题：无头浏览器性能测试**：
    *   *任务*：如何结合 `Puppeteer` 和 AI，构建一个针对前端页面“首屏渲染时间 (FCP)”的自动化回归测试？要求不仅给出时间，还要保留页面加载时的 Trace 文件以便在 Chrome DevTools 中分析。

<details>
<summary><strong>点击查看提示 (Hints)</strong></summary>

*   **练习 1 提示**：重点是数据的分布要真实。如果是处理日志正则，生成的随机字符串应该长得像日志。
*   **练习 2 提示**：`hyperfine --warmup 3 --runs 10 'sleep 0.5' 'sleep 0.51'`
*   **练习 3 提示**：关键词："Stop. Do not fix code yet. Create a reproduction script `repro.py` that triggers this error with minimal data."
*   **练习 4 提示**：Shell 中的 `||` 操作符或 `if [ $? -ne 0 ]; then ... fi` 结构。
*   **练习 5 提示**：脚本必须具备鲁棒性。如果 `make build` 失败，脚本应 `exit 125` (skip)。如果 `make test` 失败，`exit 1` (bad)。成功则 `exit 0` (good)。
*   **练习 6 提示**：告诉 AI 关注 `text` 策略和 `recursive` 策略。目标是 Crash safety，不是 Correctness。
*   **练习 7 提示**：使用 Barrier (屏障) 来同步线程启动，增加冲突概率。脚本应循环运行直到复现。
*   **练习 8 提示**：使用 Puppeteer 的 `page.metrics()` 或 `performance.getEntriesByName('first-contentful-paint')`。Trace 使用 `page.tracing.start()` 和 `stop()`。

</details>

---

## 常见陷阱与错误 (Gotchas)

### 1. 测不准原理 (The Observer Effect)
*   **陷阱**：为了调试，让 AI 加了太多的 `print` 或日志，结果大量的 IO 操作导致竞态条件消失了（Heisenbug），或者性能测试结果完全被日志写入时间主导。
*   **对策**：性能测试时必须关闭 DEBUG 日志。复现竞态条件时，尽量使用内存记录（List append）而非控制台输出，最后统一打印。

### 2. 幻觉修复 (Hallucinated Fixes)
*   **陷阱**：AI 解释得头头是道：“我修复了内存泄漏，因为我把变量置为 None 了”。但实际上 Python 的 GC 机制可能根本不需要这样做，或者泄漏点完全在别处。
*   **对策**：不要看它的解释，看监控。运行 MVE 脚本，观察 `ps` 或 `memory_profiler` 的曲线是否真的平稳了。

### 3. 环境隔离失败
*   **陷阱**：AI 写的测试脚本直接在你的开发机上 `pip install` 包，或者修改了你的全局 `.bashrc`，或者在 `/tmp` 下留了一堆垃圾文件影响下次测试。
*   **对策**：始终要求测试脚本在 `venv` 中运行，或者生成临时的 `Dockerfile` 来跑测试。在 Prompt 中加上约束：“**No side effects outside the directory.**”

### 4. 忽略冷启动
*   **陷阱**：Serverless 或 CLI 工具的性能测试只跑了一次，结果测的是 Python 解释器的启动时间，而不是业务逻辑时间。
*   **对策**：区分 "Cold Start" 和 "Warm Start"。在指令中要求 AI 分别测试这两种场景。
