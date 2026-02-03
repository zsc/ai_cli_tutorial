# Chapter 09: Git 与代码库卫生：让代理产物“可合并、可回滚、可审查”

> **本章目标**：
> 1.  **建立“AI 隔离区”**：掌握分支策略，防止 AI 的实验性代码污染主干。
> 2.  **强制原子化提交**：学会指挥 AI 将复杂任务拆解为单一逻辑的 commit，拒绝“大杂烩”式变更。
> 3.  **以 Patch 为契约**：摒弃“复制粘贴代码块”的低效模式，转向基于 Diff/Patch 的精准交付。
> 4.  **自动化作为护栏**：利用 Pre-commit 和 CI 门禁，将代码风格和基础错误拦截在 Git 历史之外。
> 5.  **生成式 PR**：利用 AI 的总结能力，自动产出包含风险评估与验证证据的高质量 PR 文档。

在 AI 辅助编程中，效率的提升往往伴随着**代码熵（Code Entropy）**的急剧增加。AI 像一个精力过剩但缺乏纪律的实习生：它能在一分钟内写出 500 行代码，但也可能混入错误的缩进、未使用的导入、甚至悄悄删掉你的关键注释。

如果不建立严格的 **Git 卫生（Git Hygiene）** 标准，你的项目将迅速变成一座由“Update code”、“Fix bug”和不可读代码堆砌的垃圾山。本章将教你如何用 Git 的刚性规则来驯服 AI 的发散性创造力。

---

## 9.1 分支策略：AI 的“沙盒”与“隔离区”

永远不要让 AI 直接在 `main` 或 `develop` 分支上工作。AI 的修改具有实验性，经常需要多次尝试才能收敛到正确结果。

### 9.1.1 临时特性分支 (Disposable Feature Branches)

为每个 AI 会话（Session）创建一个独立分支。一旦任务完成并合并（Squash Merge），该分支即被废弃。

*   **命名规范**：`ai/<date>-<topic>` (例如: `ai/20240520-refactor-auth`)
*   **生命周期**：
    1.  `git checkout -b ai/xxx`
    2.  AI 进行多次尝试（允许产生脏提交）
    3.  人类验收
    4.  `git checkout main && git merge --squash ai/xxx`
    5.  `git branch -D ai/xxx`

### 9.1.2 保护主干的 ASCII 工作流

```text
[Main Branch] ---------------------------------------------> (Clean History)
                      \                               /
                       \ (Checkout)                  / (Squash Merge)
                        \                           /
[AI Sandbox Branch]      +--> [Commit: Try fix] --+
(ai/feat-login)          |                        |
                         +--> [Commit: Fix typo] -+
                         |                        |
                         +--> [Commit: Revert..] -+
                                (Messy History)
```

**关键规则**：AI 分支上的 Git 历史是“草稿纸”，主干上的 Git 历史是“出版物”。

---

## 9.2 原子化提交 (Atomic Commits)：不仅是给人看，更是给 AI 设路标

AI 模型（特别是长上下文模型）倾向于在一个回答中解决所有问题：既修了 Bug，又顺手改了格式，还升级了依赖。这种“大爆炸（Big Bang）”式提交是工程噩梦，因为你无法回滚其中某一项而不影响其他。

### 9.2.1 强制拆解指令

你必须充当“项目经理”，强制 AI 分步交付。

*   **错误指令**：“重构数据库连接，并顺便把所有日志改成 JSON 格式，还要修一下 README 的错别字。”
*   **正确指令序列**：
    1.  “**任务 1**：仅修复 README 的错别字。提交。”
    2.  “**任务 2**：仅将日志格式改为 JSON。不要动数据库代码。运行测试，通过后提交。”
    3.  “**任务 3**：现在开始重构数据库连接。提交。”

### 9.2.2 提交信息规范 (Conventional Commits)

AI 默认的 commit message 通常很烂（如 `Updated file`）。强制要求其遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

**通用 Prompt 模板**：
> "每次你生成 git commit 命令时，必须遵循 `type(scope): subject` 格式。
> Type 只能选：`feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`。
> Subject 必须简短、使用祈使语气（例如 'add' 而不是 'added'）。
> 示例：`git commit -m 'fix(auth): handle jwt token expiration'`"

---

## 9.3 交付标准：Diff/Patch 优于自然语言

当 AI 说：“我已经把函数 A 改好了，代码如下……” 并贴出一个代码块时，这通常是灾难的开始。复制粘贴容易搞丢缩进，且难以察觉 AI 是否悄悄修改了上下文中的其他行。

### 9.3.1 为什么 Patch 是 AI 的原生语言

**Patch（补丁）** 包含坐标信息（文件名、行号、上下文）。它是唯一能精确描述“变更”的格式。

*   **人类阅读**：`git diff` 格式直观地显示了删除（红）和新增（绿）。
*   **机器执行**：`git apply` 只有在上下文匹配时才会成功，这天然防止了 AI 在错误的位置修改代码（幻觉防护）。

### 9.3.2 标准化 Patch 工作流

**指令技巧 (Rule of Thumb)**：
> “不要给我全文件代码。请针对本次修改生成一个标准的 Unified Diff。如果修改涉及多个文件，请合并在一个代码块中。我会使用 `git apply` 来应用它。”

**ASCII 交互图示**：

```text
      [Human/Agent Prompt]
               | "Give me a patch"
               v
      [AI Output: patch.diff]
      |--- a/src/main.py
      |+++ b/src/main.py
      |@@ -10,4 +10,5 @@
      | def hello():
      |-    print("old")
      |+    print("new")
               |
    +----------+----------+
    |                     |
[Sanity Check]       [Dry Run]
(人类肉眼扫视)        git apply --check patch.diff
    |                     |
    |      (No Errors?) --+
    |                     |
    v                     v
[Apply] <------------- git apply patch.diff
    |
git commit
```

---

## 9.4 代码风格与自动化门禁：别和 AI 吵架

不要浪费宝贵的 Context Window（上下文窗口）去教导 AI “请在运算符周围加空格”或“import 排序”。这是 **Linter** 的工作。

### 9.4.1 token 经济学：Linter vs. LLM

*   **Prettier/Black/ESLint**：运行成本几乎为 0，确定性 100%。
*   **GPT-4/Claude**：运行成本高，确定性 < 100%。

**策略**：让 AI 只负责逻辑（Logic），工具负责形式（Form）。

### 9.4.2 配置 Pre-commit Hooks

在 `.pre-commit-config.yaml` 中配置好格式化工具。

**给 AI 的指令**：
> “你不需要关注代码缩进或引号风格。只需输出逻辑正确的代码。在我应用你的补丁后，我会自动运行 linter 修复格式。”

或者，要求 AI 自检：
> “在提交任务前，你必须运行 `make lint`。如果有任何报错，请自行修复，直到命令返回 exit code 0。”

### 9.4.3 `.gitignore` 卫生管理

AI 运行代码时经常产生临时垃圾（`test_debug.log`, `temp_data.json`, `__pycache__`）。

**巡检指令**：
> “运行 `git status`。检查是否有任何 Untracked files。如果是临时文件，请将其加入 `.gitignore`；如果是无用垃圾，请生成删除它们的命令。”

---

## 9.5 PR 协作模板：让代理写“交接文档”

当你准备将 AI 分支合并回主干时，Pull Request (PR) 是最好的审查界面。AI 非常擅长总结自己的工作，利用这一点来生成高质量的文档。

### 9.5.1 AI 专用 PR 生成 Prompt

不要自己写 PR 描述，运行以下指令：

```bash
# 获取当前分支与 main 的所有差异，喂给 AI
git diff main...HEAD | ai "基于这些变更，写一份 PR 描述。
要求包含：
1. 变更摘要 (Summary)
2. 变更类型 (Type: Bugfix/Feature/Refactor)
3. 风险评估 (Risk: Low/Medium/High)
4. 验证计划 (Test Plan: 我该运行什么命令来验证？)
5. 回滚步骤 (Rollback)"
```

### 9.5.2 审查辅助 (Review Buddy)

你甚至可以让另一个 AI 模型来 Review 第一个 AI 的代码：

> “请扮演一名资深架构师。阅读以下 `git diff`。指出其中潜在的性能问题、安全漏洞或逻辑死角。不要关注代码风格。”

---

## 9.6 本章小结

1.  **隔离开发**：始终在 `ai/xxx` 分支工作，最后 Squash Merge 回主干。
2.  **原子提交**：一个 Commit 只做一件事，保持 Git 历史清晰可读。
3.  **Patch 交付**：用 `.patch` 文件作为 AI 与代码库的接口，利用 `git apply --check` 防御幻觉。
4.  **工具前置**：配置 Pre-commit hooks，不浪费 Token 讨论代码格式。
5.  **自动文档**：让 AI 根据 Diff 自动生成 Commit Message 和 PR 描述。

---

## 9.7 练习题

### 基础题 (Basic)

**Q1. 提交拆分 (Atomic Commits)**
你的一条指令让 AI “修复登录 Bug 并重构 User 类”。AI 生成了一个包含这两个修改的巨大 Diff。
请写出一条指令，要求 AI 撤销当前未提交的修改（假设在暂存区），并分两步重新进行。
> *Hint: `git reset` 配合具体的任务拆解指令。*

**Q2. 补丁应用 (Patch Application)**
AI 生成了一段代码修复，但你需要先在不修改文件的情况下验证它是否会产生冲突。
请写出对应的 Git 命令。
> *Hint: `git apply` 的某个参数。*

**Q3. 垃圾清理 (Hygiene)**
项目根目录下多了很多 `output_01.txt`, `output_02.txt`。
请写出一条指令，让 AI 清理这些文件并确保以后不再被 git 追踪。
> *Hint: 需要操作 rm 和 .gitignore。*

### 挑战题 (Challenge)

**Q4. 交互式变基脚本 (Interactive Rebase)**
你在 `ai/feat-x` 分支上有 10 个琐碎的提交（"fix", "try again", "oops"）。
请设计一个 Prompt，让 AI 指导你如何使用 `git rebase -i` 将这 10 个提交合并为 1 个干净的提交，并重写 Commit Message。
> *Hint: AI 需要解释 vim 界面的操作，或者提供非交互式的 rebase 命令（如 `git reset --soft`）。*

**Q5. 幻觉防御 (Hallucination Defense)**
AI 声称修改了 `utils.py` 的第 50 行，但你的本地文件第 50 行完全是另一回事（AI 的上下文过时了）。`git apply` 报错。
请设计一个**自动修复流程**，让 AI 意识到它的上下文过期，并重新获取最新内容进行修改。
> *Hint: 读取文件 -> 喂给 AI -> 再次请求 Patch。*

**Q6. 自动化 Review 机器人**
编写一个伪代码脚本（或 Makefile 目标），实现：
1. 获取当前暂存区的 Diff。
2. 调用 AI 接口进行 Code Review。
3. 如果 AI 发现 "High Risk" 问题，阻止 `git commit`。
> *Hint: 结合 `git diff --cached` 和简单的 grep/exit code 逻辑。*

<details>
<summary>点击展开答案解析 (不含代码)</summary>

*   **Q1 解析**:
    *   指令: "请执行 `git reset HEAD` 取消暂存。然后，先只把修复登录 Bug 的相关代码文件 `git add` 并提交，信息为 'fix(auth): fix login bug'。接着，再提交 User 类的重构代码。"
*   **Q2 解析**:
    *   命令: `git apply --check patch_file.diff`
*   **Q3 解析**:
    *   指令: "请删除所有 `output_*.txt` 文件。然后将 `output_*.txt` 规则添加到 `.gitignore` 文件的末尾，并提交这个忽略规则的变更。"
*   **Q4 解析**:
    *   Prompt: "我在当前分支有 10 个从 main 分支切出后的提交。请给出命令，利用 `git reset --soft` 将所有变更回退到暂存区，然后让我用一条规范的消息 'feat: complete implementation of X' 进行一次性提交。" (这种方法比指导 vim 操作 rebase 更稳健)。
*   **Q5 解析**:
    *   流程:
        1. 捕获 `git apply` 的错误输出（rejected hunks）。
        2. 运行 `cat -n utils.py | sed -n '40,60p'` 获取真实上下文。
        3. Prompt: "你的 Patch 应用失败了，因为上下文不匹配。这是 `utils.py` 第 40-60 行的真实内容。请基于此重新生成 Patch。"
*   **Q6 解析**:
    *   逻辑:
        1. `DIFF = $(git diff --cached)`
        2. `REVIEW = $(llm "Review this diff for security risks: $DIFF")`
        3. `if echo "$REVIEW" | grep -q "HIGH_RISK"; then exit 1; fi`
</details>

---

## 9.8 常见陷阱与错误 (Gotchas)

### 1. The "Force Push" Trap (强制推送陷阱)
*   **现象**：AI 在尝试解决合并冲突或清理历史时，可能会建议 `git push -f`。
*   **风险**：如果你在多人协作的分支上执行此操作，会覆盖同事的代码。
*   **对策**：**绝对禁止** 在 `main`、`develop` 或任何共享分支上执行 Force Push。将此规则写入你的 `.bashrc` 或 `.zshrc` 做别名拦截。

### 2. Context Poisoning (上下文污染)
*   **现象**：在一个长对话中，AI 记住了你 20 分钟前修改的代码版本，但你已经在终端里用 `git checkout` 切换了分支或回滚了代码。AI 基于旧版本继续生成代码。
*   **对策**：当你在终端进行大幅度的 Git 操作（切换分支、回滚、大量拉取）后，**必须**显式告知 AI，或者开启一个新的会话。
*   **指令**：`"I have switched branches/reset code. Please re-read src/main.py before suggesting changes."`

### 3. The "Look at me, I fixed it!" Illusion (盲目自信)
*   **现象**：AI 声称“修复了冲突”，并直接给出一份它认为正确的文件全量内容。实际上它可能丢掉了 Git 合并标记（`<<<<<<<`），随意选择了一边，或者两边的代码都没留。
*   **对策**：处理冲突时，要求 AI 输出 **Diff** 而不是全文件；或者最好使用 IDE 的冲突解决工具，只让 AI 解释冲突的原因。

### 4. Committing Secrets (密钥泄漏)
*   **现象**：AI 为了测试方便，在代码里硬编码了 `API_KEY="sk-..."` 并提交了。
*   **对策**：
    1.  安装 `git-secrets` 或 `trufflehog`。
    2.  在 `.gitignore` 中屏蔽 `.env`。
    3.  **永远**不要把真实 Key 贴给 AI，哪怕是在 Prompt 里（使用占位符 `<YOUR_KEY>`）。

### 5. Git Lock Confusion
*   **现象**：AI 运行脚本出错，残留了 `index.lock` 文件，导致后续 Git 命令全部失败。AI 会陷入死循环尝试重跑命令。
*   **对策**：教会 AI 识别 `Unable to create '.../.git/index.lock': File exists.` 错误，并知道如何（在确认无进程占用后）清理它。
