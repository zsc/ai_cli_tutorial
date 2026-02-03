# [Chapter 15] 团队协作与知识沉淀：把个人技巧变成团队能力

> **本章核心论点**：
> 在 AI 辅助编程时代，团队最大的风险不是“AI 甚至能写错代码”，而是**“每个人都在用不同的魔法构建私有的黑盒”**。
>
> **学习目标**：
> 1.  **资产化**：将 Prompt 从聊天框里的“一次性消耗品”变为 Git 仓库里的“持久化资产”。
> 2.  **宪法化**：制定 `AGENTS.md`，强制 AI 遵守团队的代码、架构与安全红线。
> 3.  **证据化**：在 Code Review 中，用“可验证的证据包”取代“口头承诺”。
> 4.  **知识流**：利用 AI 将隐性知识（代码逻辑）自动转化为显性知识（ADR/文档）。

---

## 15.1 团队协作的“熵增”危机

在引入 Codex/Claude/Gemini 后，如果不加干预，团队协作通常会出现以下**熵增（Chaos）**现象：

1.  **风格分裂**：A 用 AI 生成的代码喜欢用 `List Comprehension`，B 的 AI 喜欢写 `for loop`，代码库一致性崩塌。
2.  **上下文孤岛**：Bug 是修好了，但只有 A 和他的 AI 知道那个复杂的 Regex 是怎么推导出来的。
3.  **幻觉蔓延**：新员工直接用 AI 生成代码，没有经过资深员工设定的“护栏”检查，引入了次优或不安全的依赖。

为了对抗熵增，我们需要建立**AI 协作的三大支柱**：**共享上下文**、**标准化指令**、**证据链交付**。

---

## 15.2 第一支柱：共享上下文（The Shared Context）

不要指望每个成员每次都手动复制粘贴团队规范给 AI。规范必须存在于仓库根目录，成为 AI 的“入职手册”。

### 15.2.1 项目宪法：`AGENTS.md`

在项目根目录创建 `AGENTS.md`（或 `.github/copilot-instructions.md`, `CLAUDE.md`，视工具支持而定）。这不仅是给人看的，更是给 AI 读的 **System Prompt 扩展**。

#### `AGENTS.md` 黄金模板（可以直接抄）

```markdown
# AI Agent Instructions for Project [Name]

## 1. 角色设定 (Role)
你是一名资深 [Python/Go/Rust] 后端工程师，专注于高并发与可维护性。
你的工作准则：
- 宁可报错，不要静默失败。
- 优先使用标准库，引入新依赖需明确理由。
- 代码必须包含类型注解 (Type Hints)。

## 2. 核心约束 (Critical Constraints)
- [禁止] 修改 `migrations/` 目录下的历史文件，只允许新增。
- [禁止] 在代码中硬编码任何 Secret/Token，必须通过 `os.getenv` 获取。
- [强制] 所有的日期时间处理必须使用 UTC。
- [强制] 任何 API 变更必须同步更新 `docs/openapi.yaml`。

## 3. 技术栈偏好 (Tech Stack)
- Testing: 使用 `pytest`，不要用 `unittest`。
- Linting: 符合 `ruff` 默认规则。
- ORM: 使用 SQLAlchemy 2.0 风格 (select syntax)，禁止 1.4 风格。

## 4. 交付物标准 (Deliverables)
当你完成任务时，必须提供：
1. 修改后的代码。
2. 用于验证修改的 CLI 命令或测试脚本。
3. 如果修改了逻辑，简述原因。
```

### 15.2.2 上下文分层策略

不要把所有东西都塞进一个文件。建立分层的上下文管理：

| 层级 | 文件位置 | 内容示例 | 变更频率 |
| :--- | :--- | :--- | :--- |
| **L1 宪法** | `ROOT/AGENTS.md` | 全局红线、技术栈、交付标准 | 低 (月度) |
| **L2 模块** | `src/module/README.md` | 该模块的架构图、关键类说明 | 中 (迭代期) |
| **L3 任务** | `prompts/current_task_context.md` | 本次任务的特定需求、报错日志 | 高 (每次) |

**协作流**：团队成员在写指令时，习惯性附带：
> "Read `AGENTS.md` and `src/auth/README.md` first, then help me implement..."

---

## 15.3 第二支柱：标准化指令（Prompt as Code）

个人的 Prompt 技巧是不可扩展的。团队需要将高频任务的 Prompt **代码化、版本化、模板化**。

### 15.3.1 建立 `prompts/` 目录

像管理脚本一样管理 Prompt。

```text
.
├── prompts/
│   ├── refactor.md      # 重构任务模板
│   ├── unit_test.md     # 单元测试生成模板
│   ├── bug_report.md    # 错误分析模板
│   └── doc_gen.md       # 文档生成模板
```

### 15.3.2 结构化 Prompt 设计（技能块）

一个优秀的团队共享 Prompt 应该像一个**函数**：有参数、有步骤、有确定性输出。

#### 示例：`prompts/refactor.md`

```markdown
# 任务：代码重构
# 用法：将待重构代码粘贴在 ---CODE--- 下方

## 目标
重构提供的代码，以提高可读性和性能，但保持 **外部行为不变 (Behavior Preservation)**。

## 步骤
1. **分析**：先列出当前代码的 Code Smell（代码异味）。
2. **计划**：列出重构计划，每一步做一个小改动。
3. **安全网**：在修改前，先写一个测试用例覆盖当前逻辑（如果尚未提供）。
4. **执行**：输出重构后的代码。
5. **验证**：提供运行测试的命令。

## 输出格式
请严格按照以下 Markdown 格式输出：
### 1. Analysis
...
### 2. Refactored Code
```python
...
```
### 3. Verification
```bash
...
```

---CODE---
(在此处粘贴代码)
```

**团队收益**：无论谁来执行重构，输出的格式都是统一的，Code Reviewer 可以直接跳到 "Verification" 部分检查。

---

## 15.4 第三支柱：决策留痕与 ADR

AI 写代码很快，但很容易丢失“为什么选择 A 方案而不是 B 方案”的思考过程。这是团队协作的噩梦。

### 15.4.1 引入“苏格拉底式 ADR 生成流”

不要只让 AI 写代码，要让 AI **在这个过程中生成决策记录 (ADR)**。

**Workflow：**

1.  **提出问题**：用户向 Agent 提出需求（例如：引入 Redis 做缓存）。
2.  **强制辩论（指令）**：
    > "在写代码之前，请作为架构师，列出引入 Redis 的三个方案（例如：直接用 Redis、用 Cache 库封装、用内存缓存），并分析各自的优缺点。"
3.  **决策快照**：用户选择方案后，运行指令：
    > "根据刚才的讨论，生成一份 ADR 文档，保存为 `docs/adr/001-redis-cache.md`。"

### 15.4.2 提交 PR 时的强制要求

在 Pull Request Template 中增加一项：
*   [ ] **AI 决策记录**：如果是 AI 协助设计的架构变更，是否已附带了简短的 ADR 或对话摘要？

---

## 15.5 Code Review 2.0：人机协同审查

在 AI 时代，Review 的重点从“找语法错误”变为“找逻辑漏洞和幻觉”。

### 15.5.1 证据包（The Evidence Packet）

团队应达成共识：**PR 不只是代码的集合，而是证据的集合。**

AI 生成的代码，必须由 AI（或人）生成对应的**验证证据**。一个合格的 PR Description 应该包含：

*   **Summary**: AI 自动生成。
*   **Test Evidence**:
    *   ✅ 单元测试通过截图/日志。
    *   ✅ 关键路径的 Curl 响应结果。
*   **Visual Evidence** (前端必选): 改动前后的截图对比。

### 15.5.2 双重审查机制

建立两条防线：

1.  **AI Pre-review (自动化)**：
    *   配置 CI 或本地脚本，让 Agent 读取 `git diff`。
    *   指令：*"你是严格的代码审计员。检查这份 Diff 是否包含硬编码密码？是否缺少注释？是否有明显的逻辑错误？"*
    *   如果 AI 发现严重问题，直接自行打回，无需浪费人类时间。

2.  **Human Review (意图层)**：
    *   人类 Reviewer 不再逐行看语法（假设 Linter 和 Test 已过）。
    *   核心问题：*"这段代码真的实现了业务意图吗？"* *"这个 Prompt 的思路对吗？"*

---

## 15.6 知识沉淀：从“私有对话”到“公有资产”

### 15.6.1 Prompt 的生命周期管理

当某个成员发现了一个绝妙的 Prompt（例如：能完美解决某个棘手的并发 Bug）：

1.  **提取**：将该 Prompt 剥离具体业务数据，抽象成模板。
2.  **提交**：通过 PR 提交到 `prompts/snippets/`。
3.  **广播**：在周会或 Slack 上分享 *"New Skill Unlocked: Concurrent Debugging Prompt"*。

### 15.6.2 失败库（Failure Library）

AI 也会犯错。建立一个 `docs/ai_gotchas.md` 文件，记录那些**“AI 容易搞砸的地方”**。

*   *示例*：
    *   "GPT-4 在处理我们的旧版 `datetime` 库时，总是忘记处理时区，必须在 Prompt 里显式强调 UTC。"
    *   "Claude 在写 SQL 时，倾向于使用 MySQL 8.0 语法，兼容 5.7 需要额外提示。"

---

## 本章小结

**协作的本质是降低交易成本**。在 AI 时代，团队通过以下方式降低成本：

1.  **统一协议**：`AGENTS.md` 确保所有 AI 都在同一基准线上工作。
2.  **复用资产**：`prompts/` 目录让新手也能拥有资深专家的指令能力。
3.  **信任机制**：通过“证据包”和“ADR”，让生成的代码可审计、可信赖。

---

## 练习题 (Exercises)

### 基础题

1.  **起草宪法**：编写一份适用于你当前项目的 `AGENTS.md`。必须包含：
    *   角色设定。
    *   3 条不可逾越的“负面约束”（Negative Constraints）。
    *   针对测试代码的具体要求。
    *   *Hint*: 想想你最近一次 Code Review 给别人的评论是什么？把它写进去。
2.  **Prompt 模板化**：找出一个你最近重复写了 3 次以上的指令（比如写单元测试、写 Swagger 文档），将其改写为通用的 Markdown 模板，包含“变量占位符”。

### 挑战题

3.  **设计 AI Review 机器人指令**：
    *   编写一个 Prompt，输入是 `git diff`，输出是 JSON 格式的 Review 意见。
    *   要求：如果不包含单元测试，必须拒绝；如果包含 `print()` 调试语句，必须警告；如果是简单的格式变动，自动通过。
4.  **模拟知识传递**：
    *   场景：你要休假了，需要把一段复杂的、由 AI 辅助编写的逻辑交接给同事。
    *   任务：不仅提交代码，还要提交一份由 AI 生成的 `CONTEXT.md`。
    *   操作：把相关的聊天记录丢给 AI，让它总结：“这段代码的核心逻辑是什么？有哪些潜在坑点？如果出问题了怎么回滚？”

<details>
<summary>点击查看练习题答案提示</summary>

*   **题 3 提示**：
    Prompt 结构应包含：
    `Role`: Code Reviewer Bot
    `Input`: Git diff output
    `Rules`:
      1. IF no tests found in diff AND file extension is .py -> REJECT "No tests provided".
      2. IF line contains "print(" -> WARNING "Remove debug prints".
    `Output`: {"status": "PASS/FAIL", "comments": [...]}

*   **题 4 提示**：
    关键在于让 AI 进行“自我反思”。指令：“基于我们的对话历史，为接手我工作的同事写一份交接文档。重点解释为什么我们在第 3 步选择了方案 A 而不是方案 B，以及这个正则表达式的具体含义。”
</details>

---

## 常见陷阱与错误 (Gotchas)

### 1. 宪法过载 (Constitution Overload)
*   **错误**：`AGENTS.md` 写了 5000 字，包含所有细节。
*   **后果**：模型注意力被稀释，忽略了关键约束；Token 消耗巨大。
*   **对策**：保持精简。只写**全局通用**的红线。特定任务的规则放在 `prompts/` 模板里按需加载。

### 2. "僵尸 Prompt"
*   **错误**：团队库里的 Prompt 是一年前针对 GPT-3.5 写的，现在用在 Claude 3.5 上效果反而不好（例如过于罗嗦）。
*   **后果**：效率下降，成员不再信任公共库。
*   **对策**：Prompt 库需要维护。每季度 Review 一次，标记 `Deprecated` 或更新。

### 3. 过度依赖 AI 的“解释”
*   **错误**：Review 代码时，只看 AI 生成的 Summary，不看代码 Diff。
*   **后果**：AI 可能会产生幻觉，说“我修复了安全漏洞”，实际上并没有，或者引入了新的漏洞。
*   **对策**：Summary 只是索引，**Code Diff 才是法律**。Reviewer 必须具备能够阅读 Diff 的能力，不能外包给 AI。
