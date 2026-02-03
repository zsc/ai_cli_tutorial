# Chapter 04: 上下文工程：让代理理解你的仓库，而不是猜

> **本章目标**：掌握构建**高信噪比上下文包（Context Package）**的工程方法。
> **核心理念**：AI 代理（Agent）是**无状态的（Stateless）**。它不拥有你的项目，它只拥有你**此时此刻**喂给它的片段。
> **关键转变**：从“依赖对话记忆”转向“依赖文件定义”；从“把代码全贴进去”转向“构建项目骨架”。

## 04.1 开篇：上下文即智商

在使用 OpenAI Codex、Claude Code 或 Gemini CLI 时，你是否遇到过以下情况？

1.  **幻觉引用**：AI 调用了一个你项目中根本不存在的函数 `utils.process_data()`。
2.  **风格冲突**：你用 TypeScript，它非要用 `require()` 而不是 `import`，或者即使你用了 ESLint，它还是写出了违反规则的代码。
3.  **遗忘**：在对话第 10 轮，它忘记了第 1 轮你说的“不要修改数据库 Schema”。
4.  **迷失**：当你把 50 个文件全部喂进去后，它连最简单的逻辑都改不对了。

这些不是 AI “变笨了”，而是**信噪比（Signal-to-Noise Ratio）**太低。

**上下文工程（Context Engineering）** 是一门关于**“剪裁”**的艺术。你的目标是将 Gigabytes 级别的项目知识，压缩进几千或几万 Token 的“注意力窗口”中，同时保持逻辑的连贯性和事实的准确性。

**Rule of Thumb**：
> **如果一个新入职的人类同事不看文档就不知道这件事，那么 AI 代理也绝对猜不到。**

---

## 04.2 上下文的三层金字塔模型

为了系统化地构建 Prompt，我们将上下文分为三个频次层级。每一次高效的交互，实际上都是这三层信息的**交集**。

```text
       ^ 变化频率：高 (每条指令都变)
       |
       |   +---------------------------+
       |   |  L3. 任务 (Task & Goal)   |  --> 矛头：当前要干什么
       |   +---------------------------+
       |   |  L2. 约定 (Conventions)   |  --> 护栏：怎么干才符合规范
       |   +---------------------------+
       |   |  L1. 事实 (Project Facts) |  --> 地图：有什么资源可用
       |   +---------------------------+
       |
       v 变化频率：低 (数周/数月变一次)
```

### L1. 事实层 (Facts) - "The Map"
这是客观存在的硬约束。
*   **内容**：目录结构、依赖库版本（Python 3.9 vs 3.12）、核心类/接口定义、数据库 Schema。
*   **特性**：它是**只读**的（除非任务是重构）。如果 AI 搞错了这一层，代码根本跑不起来。
*   **工程化手段**：`tree` 命令、接口提取脚本、`requirements.txt` / `package.json`。

### L2. 约定层 (Conventions) - "The Rules"
这是团队的主观偏好。AI 模型训练自海量开源代码，它见过 100 种写 Python 的方式，你需要告诉它**你**选了哪一种。
*   **内容**：命名规范（Snake vs Camel）、错误处理策略（Log vs Throw）、测试框架选择、UI 库的最佳实践。
*   **特性**：如果不明确指定，AI 会回退到“训练数据的平均值”，导致代码风格割裂。
*   **工程化手段**：项目级指令文件（如 `AGENTS.md`）、Lint 配置文件。

### L3. 任务层 (Task) - "The Action"
这是你当前意图的直接表达。
*   **内容**：Bug 的报错日志、新需求的 User Story、需要修改的具体文件路径。
*   **特性**：必须极其具体。
*   **工程化手段**：清晰的动词、具体的 Diff 要求、验收标准。

---

## 04.3 仓库“宪法”：`AGENTS.md` 设计规范

为了解决 **L2 约定层** 的问题，我们需要一个专门写给 AI 看的 README。不管你用什么工具，都可以通过 `cat AGENTS.md` 将其注入上下文。

推荐在项目根目录维护 `AGENTS.md`（或 `.clauderc` / `.cursorrules`，视工具而定，但 Markdown 是通用的）。

### 标准模板（请复制并在项目中使用）

```markdown
# AI Agent Operational Protocol (AGENTS.md)

> This document defines the rules, conventions, and facts for AI agents working on this repository.
> **All generated code must adhere to these rules.**

## 1. Environment & Stack (事实)
- **Runtime**: Node.js 20.x LTS
- **Package Manager**: pnpm (do not use npm/yarn)
- **Framework**: NestJS 10 (Express adapter)
- **Database**: PostgreSQL 15 (via TypeORM)
- **Test**: Jest for units, Supertest for e2e

## 2. Coding Standards (约定 - 代码风格)
- **Strict Typing**: No `any`. Use `unknown` if necessary, but prefer strict interfaces.
- **Async/Await**: Always use async/await. No `.then()` chains.
- **Exports**: Use named exports (`export const foo`), not default exports.
- **Comments**: JSDoc for public methods only. No inline comments explaining "what" code does, only "why".

## 3. Architecture Patterns (约定 - 架构)
- **Hexagonal**: Domain logic goes in `src/domain`. Infrastructure goes in `src/infra`.
- **Error Handling**: Use `AppError` class. Do not throw generic `Error`.
- **Config**: All env vars must be validated in `src/config/env.schema.ts`.

## 4. Workflow Rules (约定 - 行为)
- **No Blind Dep Upgrades**: Do not upgrade dependencies unless explicitly asked.
- **Test First**: When fixing bugs, create a failing reproduction test case first.
- **Verify**: Output the command to run tests after generating code.

## 5. Critical Paths (事实 - 地图)
- Auth Logic: `src/modules/auth`
- Database Models: `src/infra/database/entities`
```

**使用技巧**：
在你的 Shell 配置（`.zshrc` / `.bashrc`）中添加别名，每次向 CLI 提问时自动带上“宪法”：

```bash
# Example alias
alias ask='cat AGENTS.md | llm-cli'
```
或者在长对话开始时，先发送：`Read AGENTS.md and confirm you understand the project constraints.`

---

## 04.4 上下文瘦身：从 Raw Code 到 Skeleton

**L1 事实层**最大的挑战是 token 消耗。直接把 50 个源文件丢进去既浪费钱又干扰 AI。你需要学会**“提取骨架”**。

### 1. 智能的文件树 (Tree Engineering)
不要直接用 `tree`。你需要过滤掉无关信息。

```bash
# ❌ Bad: 包含所有噪音
tree

# ✅ Good: 排除构建产物、依赖、git目录，限制深度
tree -I 'node_modules|dist|build|coverage|__pycache__|.git' -L 3 --dirsfirst
```
**Rule of Thumb**: 文件树主要用于让 AI 知道**“去哪里找代码”**以及**“不要重复造轮子”**（比如看到 `utils/date.ts` 就不自己写日期格式化了）。

### 2. 代码骨架化 (Skeletonization)
AI 理解现有代码通常只需要知道**接口（Signature）**，而不需要知道**实现（Implementation）**。

假设你有 500 行的 Python 代码，你只需要保留类名、方法名和 Docstring。

**示例：如何手动制作骨架**

*原始代码 (Heavy):*
```python
class PaymentProcessor:
    def charge(self, user_id, amount):
        # ... 50 lines of Stripe API integration ...
        # ... complex error handling ...
        # ... logging ...
        return result
```

*骨架上下文 (Light):*
```python
class PaymentProcessor:
    def charge(self, user_id: str, amount: Decimal) -> TransactionResult:
        """Charges the user via Stripe. Raises PaymentError on failure."""
        ...
```

**工程化工具**：
*   **TypeScript**: 使用 `tsc --declaration --emitDeclarationOnly` 生成 `.d.ts` 文件喂给 AI。
*   **Python**: 使用 `pycln` 或简单的 `grep` 正则提取 `def`/`class` 行。
*   **Rust**: 发送 `cargo doc` 生成的文档结构或仅发送 `pub fn` 定义。

---

## 04.5 “上下文漏斗”：Prompt 的组装流程

当你要执行一个复杂任务（如“重构整个模块”）时，遵循**上下文漏斗（Context Funnel）**流程：

1.  **Level 1: 广度扫描 (The Scan)**
    *   **输入**：`AGENTS.md` + 过滤后的 `tree`。
    *   **指令**：“我需要修改支付逻辑。基于目录结构，请指出我可能需要查看哪些文件？”
    *   **AI 输出**：推荐 `src/payment/*` 和 `src/models/user.ts`。

2.  **Level 2: 精度锁定 (The Fetch)**
    *   **输入**：AI 推荐的那 3-5 个文件的**骨架**或**全文**（视文件大小而定）。
    *   **指令**：“这是相关文件的代码。我想在 `charge` 函数中增加货币检查。”

3.  **Level 3: 任务执行 (The Action)**
    *   **输入**：聚焦后的 1 个核心文件 + 明确的 Diff 要求。
    *   **指令**：“重写 `charge` 方法，添加以下逻辑... 输出 Diff。”

**为什么这样做？**
*   避免了一次性塞入无关代码导致的“迷失”。
*   让 AI 参与“寻址”过程，增加了它对项目结构的理解。

---

## 04.6 记忆替代：将对话状态持久化

AI 聊久了会“失忆”。对话历史越长，早期的指令权重越低。

**反模式**：
> "User: 不对，记得我刚才说的吗？要用 UUID。"
> "AI: 对不起，我修正一下..."
> (三轮对话后)
> "AI: ID: 123 (Integer)"

**正确模式：决策落盘 (Decision Logging)**
不要试图纠正 AI 的记忆，要纠正**文档**。

1.  如果 AI 犯错（比如用了错误的 ID 类型），不要只是骂它。
2.  更新 `AGENTS.md` 或创建一个临时的 `rules.txt`。
3.  **重启会话（Reset Session）**。
4.  在新的会话中注入更新后的规则。

**Rule of Thumb**:
> **任何超过 3 轮对话才达成的共识，都必须写入文件，然后清空上下文。**

---

## 04.7 动态上下文：运行时信息

除了静态代码，动态的运行时信息也是上下文的关键部分。

*   **错误日志**：不要只发 `Error: 500`。
    *   ✅ **Good Context**: 完整的 Traceback + 出错前的输入参数 + 相关的环境变量（脱敏后）。
*   **数据库状态**：
    *   不要发整个 SQL Dump。
    *   ✅ **Good Context**: `\d users` (表结构) + `SELECT * FROM users LIMIT 1` (数据样例)。
*   **Git Diff**:
    *   在让 AI 写 Commit Message 或 Code Review 时，`git diff --staged` 是唯一的真理。

---

## 04.8 本章小结

1.  **上下文工程是减法艺术**：更多的信息 $\neq$ 更好的结果。高信噪比才是关键。
2.  **AGENTS.md 是锚点**：它把 L2 约定层固化下来，让不同的 AI 代理（或人类）都能遵守同一套规则。
3.  **分步喂食**：先给地图（Tree），再给骨架（Skeleton），最后给血肉（Code）。
4.  **文件即记忆**：不要依赖 Chat History，把所有决策（Decisions）变成文件（Files）。

---

## 04.9 练习题

### 基础题（熟悉材料）

1.  **Q1 (文件过滤)**: 你的项目里有 `node_modules` (500MB) 和 `logs` (2GB)。写出一个 `tree` 命令，只展示 `src` 和 `config` 目录，且不显示任何隐藏文件。
2.  **Q2 (宪法起草)**: 你的团队规定：所有数据库时间字段必须存为 UTC，且变量名以 `_at` 结尾。请将此规则写成 Markdown 格式，放入 `AGENTS.md` 的合适章节。
3.  **Q3 (信噪比分析)**: 为什么在让 AI 修复一个 React 组件的样式 Bug 时，发送后端的 `Dockerfile` 是有害的？

### 挑战题（深入思考）

4.  **Q4 (骨架提取脚本)**: 编写一个简单的 Shell 函数或脚本（可以使用 `grep` 或 `sed`），能够读取一个 Python 文件，只打印出 `class` 定义、`def` 函数定义和它们的 Docstring，去除所有具体代码行。
    *   *Hint*: 利用缩进或正则匹配。
5.  **Q5 (上下文恢复)**: 你正在处理一个长达 3 天的复杂重构任务。现在的 Chat Session 已经包含了 50 次对话，AI 开始变得迟钝且容易出错。你需要开启一个新的 Session。你该如何准备“交接文档”，让新的 Session 能无缝衔接？

---

### 练习题提示与参考答案

<details>
<summary><strong>点击展开参考答案</strong></summary>

*   **Q1 Answer**: `tree src config -I 'node_modules|logs' --noreport` (或者利用 `.gitignore` 如果有相应配置)。
*   **Q2 Answer**:
    ```markdown
    ## Database Conventions
    - **Timezone**: All timestamps must be stored in UTC.
    - **Naming**: Timestamp columns/variables must use the `_at` suffix (e.g., `created_at`, `updated_at`), never `_time` or `_date`.
    ```
*   **Q3 Answer**: 1. **消耗 Token**：浪费预算。2. **注意力分散**：AI 可能会尝试去后端配置里找问题，产生幻觉。3. **误导**：如果 Dockerfile 里有一些环境变量设置，可能会让 AI 误判前端的构建环境。
*   **Q4 Answer (Simple approach)**:
    ```bash
    # 这是一个极其简化的 grep 版本，仅作示意
    grep -E "^\s*(class|def)\s+" myfile.py
    # 更完善的做法是使用 python 的 ast 模块进行解析
    ```
*   **Q5 Answer (Strategy)**:
    1.  **Summary**: 让当前的 AI 总结：“我们要解决什么问题？目前改了哪些文件？哪一步卡住了？下一步计划是什么？”
    2.  **Files**: 整理所有已修改文件的列表。
    3.  **Snapshot**: 运行当前的测试，记录报错信息。
    4.  **New Prompt**: 将 `AGENTS.md` + 这里的 Summary + 报错信息 作为新 Session 的第一条 Prompt。

</details>

---

## 04.10 常见陷阱与错误 (Gotchas)

| 陷阱 | 典型表现 | 调试/修正技巧 |
| :--- | :--- | :--- |
| **The "Copy-Paste" Dump** | 选中整个文件夹拖进输入框，然后问“为什么跑不通？” | **Fix**: 永远先用 `tree` 确认你发了什么。如果没有过滤 `node_modules` 或 `build` 产物，AI 看到的 90% 都是垃圾。 |
| **The Implicit Context** | "把那个函数改一下。" (哪个函数？哪个文件？) | **Fix**: 强迫自己写全路径。`src/utils/math.ts` 里的 `calculateTotal`。 |
| **Token Limit Truncation** | CLI 提示 "Input too long"，工具自动截断了上下文的中间部分。 | **Fix**: 截断通常发生在中间或开头，导致定义丢失。**必须**手动分批发送，或者使用骨架化（Skeletonization）技术。 |
| **Sensitive Data Leak** | 在 `AGENTS.md` 里写死了测试用的 AWS Key，然后 push 到了 GitHub。 | **Fix**: `AGENTS.md` 是文档，也是代码。必须经过 Code Review。Secrets 永远通过环境变量传递，只告诉 AI 变量名（`process.env.AWS_KEY`），不告诉值。 |
| **The "Stale" Context** | 你在编辑器里改了代码，但忘记重新把文件内容发给 CLI 中的 AI。 | **Fix**: 使用集成了文件系统监听的工具，或者养成习惯：每次人类手动修改后，运行 `cat changed_file.py` 刷新 AI 的上下文。 |
