# Chapter 17: 代理工作流设计：从交互式到全自动的升级路径

> **本章摘要**：
> 只有当我们将 AI 从“聊天伴侣”升级为“系统组件”时，它的工程价值才能最大化。本章不讨论单一的 Prompt 技巧，而是讨论**架构设计**——如何用 Shell 脚本、Makefile 和 Git 钩子将多次 LLM 调用编排成一个有向无环图（DAG）。
>
> 我们将详细拆解三种核心工作流模式，重点解决**状态如何在不同代理间传递**、**如何防止自动化导致的代码库腐化**、以及**如何设计“人机交互接口”**。
>
> **核心主张**：
> 1.  **上下文即状态**：用文件（Files）而不是聊天记录（Chat History）来传递状态。
> 2.  **流程即代码**：工作流本身应该被脚本化（Scripted），而不是每次靠脑子记。
> 3.  **信任但验证**：自动化程度越高，验收测试（Acceptance Test）必须越严格。

---

## 17.1 演进的三个阶段：工作流分级模型

在工程实践中，我们不应一刀切，而应根据任务的**不确定性（Entropy）**和**破坏性（Risk）**来选择模式。

### 1. 交互式模式 (L1: The Interactive Co-pilot)
> **适用场景**：需求模糊的探索、复杂的架构决策、涉及多文件耦合的重构。

这是最基础的模式，也是大多数人的起点。但在工程化视角下，我们需要优化的是**“上下文的各种切面”**。

*   **工作流拓扑**：螺旋式上升。
    `Human (Intent) -> Agent (Query) -> Agent (Code) -> Human (Review & Tweak) -> Human (New Intent)`
*   **关键优化点**：
    *   **Session Reset**：不要在一个 Session 里聊超过 3 个话题。一旦达成某个小目标（如“解析器写好了”），立刻 `git commit`，然后开启新的 CLI Session，只把必要的新上下文喂进去。
    *   **Read-Eval-Print Loop (REPL)**：在终端中，利用 `tmux` 分屏，左边跑 Agent，右边跑代码验证。**不要让 Agent 猜结果，把右边的报错复制给它。**

### 2. 半自动/人机协同模式 (L2: Human-in-the-Loop)
> **适用场景**：明确的原子任务（Feature 开发、Bug 修复、单元测试）。

这是**效能最高的甜蜜点**。AI 负责执行，人负责验收。关键在于定义清晰的**交接协议（Handover Protocol）**。

*   **工作流拓扑**：
    1.  **Human**: 定义 Spec（如在代码里写好空的函数签名和 Docstring，或者写好一个失败的 Test Case）。
    2.  **Agent**: 读取 Spec，生成实现代码，尝试运行测试。
    3.  **Gatekeeper**: 自动化检查（Lint/Test）。
    4.  **Human**: `git diff` 审查。
    5.  **Action**: Merge 或 Reject。

*   **工程实现**：
    利用 Makefile 串联：
    ```bash
    # 伪指令流程
    make spec-check  # 确认人写的 Spec 没问题
    make ai-impl     # 调用 Agent 填充代码
    make test        # 自动验证
    make review      # 弹出 diff 工具供人验收
    ```

### 3. 全自动模式 (L3: Fully Autonomous Pipeline)
> **适用场景**：低熵值、高重复性任务（文档生成、i18n 翻译、遗留代码加注释、日志清洗）。

这是最危险也是最诱人的模式。它的核心不在于让 AI 做什么，而在于**限制 AI 不能做什么**。

*   **工作流拓扑**：触发器驱动。
    `Event (Git Push/Cron) -> Agent Script -> Sandbox Execution -> Automated Verification -> PR/Report`
*   **安全网（Safety Net）**：
    *   **沙盒隔离**：Docker 容器运行，限制网络访问。
    *   **静态分析门禁**：AST 解析检查（例如：禁止修改 `import` 路径，禁止删除现有函数）。
    *   **预算熔断**：设置 Token 和时间的硬性上限。

---

## 17.2 护栏设计：设计“请示机制”与“阻断器”

在自动化流中，Agent 容易产生“幻觉自信”。我们需要构建一套机制，强制 Agent 在关键时刻“停下来”。

### A. 风险触发器 (Risk Triggers)
在 Prompt 的 System Message 中，必须包含一份**“停火协议”**。当检测到以下意图时，Agent 输出必须转为 `REQUEST_APPROVAL` 状态：

1.  **文件系统高危操作**：
    *   使用通配符删除：`rm -rf *.js`
    *   覆盖非空的关键配置文件：`.env`, `nginx.conf`
    *   修改项目根目录结构。
2.  **外部副作用**：
    *   任何非 `localhost` 的网络请求（除非在白名单内）。
    *   安装新的系统级包（apt/brew）。
3.  **依赖蔓延**：
    *   引入新的 Python/Node 库（体积/许可证风险）。
4.  **破坏性重构**：
    *   修改了超过 5 个文件，且涉及公共接口签名。

### B. "Dry-Run" 强制协议
**Rule of Thumb**：对于所有写操作，先输出“计划”，人确认后再“执行”。

在脚本化实现中，可以这样设计交互：

```text
[Agent Output]: 
PLAN: 
  1. Modify `src/utils.py` (Add robust retry logic)
  2. Create `tests/test_retry.py`
RISK: Low.
COMMANDS: [Waiting for approval]

[System Prompt]: 
用户按 'y' 批准执行，按 'n' 拒绝，输入文本则作为修改建议。
```

### C. 阻断器实现 (The Circuit Breaker)
如果在自动化循环中（例如自动修复 Bug），出现以下情况，脚本必须立即 `kill` 任务并报错：
*   **震荡（Oscillation）**：连续 3 次修改同一个文件的同一行代码。
*   **恶化（Regression）**：修复一个测试的同时，导致另外 3 个原本通过的测试失败。
*   **退化（Degeneration）**：代码行数爆炸性增长（可能是复读机 bug）。

---

## 17.3 提效设计：自动化放行标准

我们不能事事都审核，否则就变成了“更慢的打字员”。以下情况应授权 Agent **“先斩后奏”**。

### 自动放行白名单 (Auto-Approve Allowlist)
1.  **纯增量（Add-Only）**：
    *   新增 `*.test.py` 文件（不影响主逻辑）。
    *   新增 `docs/*.md` 文件。
2.  **纯修饰（Cosmetic）**：
    *   符合 Linter 规则的代码格式化。
    *   为现有函数添加 Type Hints（类型标注）。
    *   添加 Docstrings/注释。
3.  **幂等操作**：
    *   创建目录。
    *   下载标准数据集。

### 验证闭环：以测试为核心
在“默认继续”的流程中，**测试结果即最高指令**。
*   **Pass** -> 自动 `git commit -am "chore: auto-fix by agent"`
*   **Fail** -> 回滚（`git checkout .`） -> 记录失败日志 -> 通知人类介入。

---

## 17.4 多代理架构模式 (Multi-Agent Patterns)

单一 LLM 的上下文窗口是有限的，且容易顾此失彼。通过架构设计，将大任务拆解为小任务，是提升复杂工程成功率的关键。

### 模式 A：流水线模式 (The Assembly Line)
适用于：标准化的生产任务（如写一个完整的 CRUD 模块）。

1.  **Spec Agent (Architect)**
    *   **Input**: 模糊的一句话需求。
    *   **Output**: `spec.md` (包含 API 定义、数据结构、验收标准)。
2.  **Code Agent (Developer)**
    *   **Input**: `spec.md` + 现有代码库结构。
    *   **Output**: 源代码文件。
3.  **Test Agent (QA)**
    *   **Input**: `spec.md` + 源代码。
    *   **Output**: 测试脚本。

**关键点**：每个 Agent 只能看到它的上游产物。**不要把所有 Agent 拉到一个群聊里**，信息噪声会毁了一切。

### 模式 B：分治模式 (Map-Reduce)
适用于：全库级别的大规模迁移（如 Python 2 -> 3, jQuery -> React）。

1.  **Controller (Master)**
    *   扫描代码库，生成文件列表。
    *   为每个文件启动一个独立的 Agent 实例（并行或串行）。
2.  **Worker Agents (Slaves)**
    *   **Context**: 仅包含当前处理的单文件 + 全局的一份 `MIGRATION_GUIDE.md`。
    *   **Action**: 输出 Diff。
3.  **Integrator (Reducer)**
    *   应用所有 Diff。
    *   运行全量测试。
    *   如果测试失败，定位到具体哪个 Worker 的产物有问题，单独重试。

### 模式 C：对抗模式 (Adversarial Critique)
适用于：高安全性/高鲁棒性要求的代码。

1.  **Generator Agent**: 写代码。
2.  **Critic Agent**: **扮演黑客或挑剔的 Reviewer**。
    *   Prompt: "寻找这段代码中的安全漏洞、边界条件 bug 或性能瓶颈。不要写代码，只写攻击向量。"
3.  **Refiner Agent**: 结合 Generator 的代码和 Critic 的意见，输出最终版本。

---

## 17.5 状态管理：文件即状态

在设计工作流时，最常见的错误是把状态留在内存里（LLM 的对话历史）。**正确的做法是将状态持久化到磁盘**。

### 1. 状态文件清单
工作流运行过程中应生成以下文件：
*   `.agent/plan.json`: 当前任务的拆解步骤及完成状态。
*   `.agent/memory.md`: 重要的决策记录（为什么选了 A 库而不是 B 库）。
*   `.agent/errors.log`: 遇到的报错及尝试过的无效修复（防止重蹈覆辙）。

### 2. 上下文传递协议
当 Agent A 呼叫 Agent B 时，不传递对话记录，而是传递**压缩后的摘要**。
*   **Bad**: 转发 50 轮对话历史。
*   **Good**: 传递 `summary.md` + `current_file_content` + `lint_error_log`.

---

## 17.6 案例研究：构建一个 "Bug Hunter" 工作流

让我们把上述概念组合成一个端到端的实战工作流。

**目标**：自动修复 CI 里的 Python 报错。

**Workflow Definition (Pseudo-script)**:

1.  **Capture**: 脚本抓取 CI 的失败日志（`stderr`），提取最后的 Python Traceback。
2.  **Analyze (Agent 1)**:
    *   Input: Traceback + 相关源码片段。
    *   Prompt: "分析原因，并给出一个重现该错误的最小脚本 `reproduce_issue.py`。"
    *   Output: `reproduce_issue.py`。
3.  **Verify (System)**:
    *   运行 `python reproduce_issue.py`。
    *   如果**不报错** -> 任务终止，通知人类“无法复现”。
    *   如果**报错** -> 进入下一步。
4.  **Fix (Agent 2)**:
    *   Input: 源码 + `reproduce_issue.py` + 报错信息。
    *   Constraint: "修改源码，直到 `reproduce_issue.py` 运行通过。不要修改复现脚本。"
    *   Loop: (Max 3 retries) -> Generate Diff -> Apply -> Run Repro Script.
5.  **Regress (System)**:
    *   运行项目原有的 `make test`。
    *   防止修复引入新 Bug。
6.  **Report**:
    *   生成 Markdown 报告：包含报错分析、复现方法、Diff、验证结果。

---

## 17.7 本章小结

1.  **架构思维**：不要只当 Prompt 工程师，要当 AI 工作流架构师。
2.  **分层处理**：L1 探索，L2 落地，L3 杂活。不同层级对应不同的风控策略。
3.  **停火协议**：明确定义 Agent 必须“举手提问”的红线。
4.  **文件即真理**：用文件传递状态，用 Git 管理版本，用测试作为最终裁判。

---

## 17.8 练习题

### 基础题
1.  **模式选择**：你需要将一个 Angular 项目迁移到 React，涉及 50 个组件。你会选择哪种多代理模式？（A: 流水线, B: Map-Reduce, C: 对抗）为什么？
2.  **触发器**：设计 3 个正则表达式，用于在脚本中扫描 Agent 的输出。如果匹配，则强制暂停并等待人工确认。
3.  **状态**：在“流水线模式”中，为什么不直接把 Architect Agent 的对话历史喂给 Coder Agent？请列举两个弊端。

### 挑战题
4.  **工作流脚本**：编写一个伪代码（或 Shell 脚本），实现一个“自动写文档”的工作流。
    *   输入：一个 Python 文件路径。
    *   步骤：检查是否有 Docstring -> 如果没有，调用 Agent 生成 -> 写入文件 -> 运行 `pydoc` 检查格式是否合法。
    *   要求：包含错误重试机制。
5.  **死锁设计**：在全自动修复 Loop 中，如果 Agent 陷入了 A -> B -> A 的修改死循环（反复改回去），你的脚本如何检测并打破这个循环？
6.  **安全架构**：你正在构建一个能执行 Shell 命令的 Agent。除了 Docker，你还可以利用哪些 Linux 原生机制（如用户权限、文件系统挂载）来限制它的破坏半径？

<details>
<summary>点击查看练习题提示</summary>

1.  **模式选择**：**B: Map-Reduce**。组件迁移通常是高度并行的，每个组件相对独立，适合分发给多个 Worker 并行处理，最后汇总。
2.  **触发器**：
    *   `rm\s+-[rRf]` (删除目录)
    *   `pip\s+install` (安装依赖)
    *   `DROP\s+TABLE` (删库)
3.  **状态弊端**：
    *   **上下文污染**：Coder 不需要知道 Architect 的思考过程，只需要结论。历史对话包含大量试错和噪音。
    *   **Token 成本与限制**：多余的历史会挤占 Coder 写代码的上下文窗口。
4.  **自动文档脚本思路**：
    ```bash
    for i in {1..3}; do
       DOC=$(call_agent_to_gen_doc $FILE)
       insert_doc $FILE "$DOC"
       if python -m pydoc $FILE > /dev/null; then break; fi
       revert_changes $FILE
       # 将错误信息喂给下一次循环
    done
    ```
5.  **死锁检测**：计算文件的 Hash。记录最近 5 次修改后的文件 Hash。如果 `Hash(Current) == Hash(T-2)`，说明改回去了。策略：停止修复，请求人工介入。
6.  **安全架构**：
    *   创建一个低权限用户 `agent_user`。
    *   使用 `chroot` 限制文件系统视野。
    *   使用 `read-only` bind mount 挂载关键目录。
    *   使用 `timeout` 命令限制执行时长。

</details>

---

## 17.9 常见陷阱与错误 (Gotchas)

### 1. 串联放大的“电话传音”效应
*   **现象**：Agent A 的输出有一点小偏差，Agent B 基于偏差产生了误解，Agent C 直接造出了不可用的东西。
*   **Gotcha**：不要假设上游 Agent 的输出是完美的。
*   **Fix**：在 Agent A 和 B 之间加入**结构化验证层**（Lint/Schema Check）。如果 A 的产出不合格，直接让 A 重做，不要传递给 B。

### 2. 忽视了“清理战场”
*   **现象**：工作流跑了一半报错退出，留下了 `.tmp_code_v1.py`, `__pycache__`, `analysis.json` 等垃圾文件。
*   **Gotcha**：弄脏了工作目录，甚至误提交到 Git。
*   **Fix**：使用 `trap` 命令（Linux/macOS）在脚本退出时（无论成功失败）执行 `cleanup` 函数。

### 3. 过度设计的“全自动”
*   **现象**：花费 10 小时写一个全自动脚本，为了解决一个只需要 1 小时手动 + AI 辅助就能完成的任务。
*   **Gotcha**：**XKCD 自动化悖论**。
*   **Fix**：先用交互式（L1）跑通一次，如果任务只发生一两次，别写脚本。只有当任务要重复 10 次以上，才考虑升级到 L2/L3。

### 4. 缺乏可观测性 (Black Box Agent)
*   **现象**：Agent 脚本跑了 20 分钟，只有光标在闪，不知道卡在哪一步。
*   **Fix**：让脚本实时输出 `[STEP 1/5] Analyzing...`，并且把 LLM 的原始 Token 流式输出（Streaming）到日志文件中（`tail -f agent.log`），以便人类随时能够看到它是不是在“胡言乱语”。
