# [Chapter 01] 终端与 Unix 工作习惯：让“人类指令”天然更清晰

## 1. 开篇段落：你和 AI 共享的“物理世界”

在开始学习如何写复杂的 Prompt 之前，我们必须先审视 AI Agent（智能体）工作的“物理环境”——终端（Terminal）。

许多工程师误以为使用 OpenAI Codex、Claude Code 或 Gemini CLI 只是单纯的“自然语言对话”。这是一个巨大的误区。**Agent 的执行力上限，取决于你为其提供的命令行环境的清晰度（Clarity）与可观测性（Observability）。**

如果你的工作流习惯是乱丢文件、依赖鼠标点击、忽略 Exit Code、日志满天飞且没有时间戳，那么 Agent 也会在这个混乱的数字环境中迷失，产生“幻觉”或执行灾难性的 `rm -rf`。

**本章目标**：
我们将重构你的 Unix 命令行习惯，建立一套**高信噪比、文本驱动、可组合、可审计**的工作流。这不仅是为了让你成为更快的工程师，更是为了**把你的终端变成一个 AI 能够理解、操作并验证的标准化接口**。

---

## 2. Unix 哲学：Agent 的思维链（Chain of Thought）原型

Unix 哲学诞生于 50 年前，但它似乎是为今天的 LLM（大语言模型）量身定制的。核心理念：“做一件事，把它做好”以及“文本流即通用接口”。

### 2.1 管道（Pipes）：从“意识流”到“数据流”

当你要求 Agent 完成复杂任务时，实际上是在要求它构建一条**管道（Pipeline）**。人类习惯跳跃式思维，但机器执行需要线性逻辑。

*   **人类模糊指令**：“帮我看看日志里有啥错，统计一下。”
*   **Unix/Agent 拆解逻辑**：`Cat` (读源) -> `Grep` (过滤) -> `Awk` (提取字段) -> `Sort` (排序) -> `Uniq` (计数)。

```text
+-----------------------+       +-------------------------+       +------------------------+
|   Input Source        |       |   Transformation Layer  |       |   Output / Verification|
| (Log files, API JSON) |  ==>  | (grep, sed, jq, awk)    |  ==>  | (Count, File, Alert)   |
+-----------------------+       |    The Agent's Toolbelt |       +------------------------+
      (STDIN)                            (PIPES | )                       (STDOUT)
```

**关键习惯**：
*   **优先使用标准流**：尽量让你的脚本从 `stdin` 读，向 `stdout` 写。这样 Agent 可以轻松地把你的脚本串联在它生成的命令中。
*   **避免交互式确认**：Agent 最怕遇到 `Are you sure? [y/N]` 这种阻塞式交互。养成使用 `-y` 或 `--no-interactive` 参数的习惯。

### 2.2 文本即接口 (Text is the Interface)

Agent 即使有视觉能力（Multimodal），处理纯文本的准确率和速度也远高于图像。你的工具链输出必须对机器友好。

*   **反模式**：
    *   动态进度条（`\r` 刷新导致日志文件全是乱码）。
    *   过多的 ASCII Art 装饰。
    *   依赖颜色的输出（ANSI Color Code 会干扰某些 Tokenizer）。
*   **最佳实践**：
    *   **结构化文本**：TSV, CSV, JSONL (JSON Lines)。
    *   **Headless 模式**：所有 GUI 工具（如 Chrome, Blender）都应寻找其 Headless/CLI 替代品（如 Puppeteer, Blender Python API）。

**Rule of Thumb**:
> 如果一个命令的输出无法直接被 `jq` (解析 JSON) 或 `awk` (解析列) 处理，它就是一个“不透明”的命令，Agent 很难基于其结果进行自我修正。

---

## 3. Shell 交互效率：上下文的高效注入

Shell (Bash/Zsh/Fish) 不仅仅是启动器，它是你和 Agent 共享的**上下文窗口（Context Window）**。

### 3.1 Prompt (提示符) 的信息密度

当 Agent 读取你的终端快照或 Session 记录时，Prompt 是它定位状态的“灯塔”。推荐使用 `Starship.rs` 或高度定制的 Zsh Theme。

一个优秀的 Prompt 应包含：
1.  **路径**：`~/proj/backend/src` (我在哪？)
2.  **Git 状态**：`main*` (分支是什么？代码脏了吗？如果脏了，Agent 可能会拒绝覆盖文件)
3.  **上一条命令的耗时**：` took 42s` (性能是否异常？)
4.  **上一条 Exit Code**：`✖ 127` (红色的叉或错误码。这是 Agent 判断是否需要“重试”的唯一依据)

### 3.2 History (历史记录)：外挂记忆体

不要让经验只存在于脑子里。配置无限的 Shell History，并配合 `fzf` (Fuzzy Finder)。

*   **配置策略**：
    *   `HISTSIZE=10000000` (几乎无限)
    *   `HISTCONTROL=ignoredups` (去重)
    *   **关键**：启用时间戳记录。

*   **对 Agent 的价值**：
    *   你可以对 Agent 说：“搜索我历史记录里上个月关于 `ffmpeg` 压缩视频的命令，复用它。”
    *   你可以用 `history | grep "docker run" > context.txt` 快速生成一份“以前是怎么跑通的”参考文档喂给 Agent。

### 3.3 Alias vs Script：何时固化？

*   **Alias (别名)**：适合人类偷懒，如 `gco` = `git checkout`。**不要给 Agent 用 Alias**，Agent 可能不懂你的缩写，导致幻觉。
*   **Function/Script**：当你发现自己在对 Agent 重复说同一段逻辑时（例如“先编译，再跑测试，再把错误日志过滤出来”），请把它写成脚本 `scripts/test_cycle.sh`。
    *   **原则**：将复杂的上下文固化为简单的命令，降低 Agent 的推理成本。

---

## 4. 终端复用 (Tmux)：保持“工作台”的整洁

在使用 Agent 时，单窗口是绝对不够的。你需要同时扮演“产品经理”（下指令）、“QA”（看日志）、“架构师”（看代码）。Tmux 是必不可少的工具。

### 4.1 推荐的“AI 协作三分布局”

```text
+---------------------------------------------------------------+
|  Session: project-alpha  (Window 1: Debugging)                |
+---------------------------------------+-----------------------+
|                                       |                       |
|   Pane 1: Editor (Vim / Helix)        |   Pane 2: Agent CLI   |
|   (你的主要操作区，展示代码全貌)      |   (Claude/Gemini)     |
|                                       |   "Refactor func A"   |
|                                       |                       |
+---------------------------------------+-----------------------+
|                                       |                       |
|   Pane 3: Observability               |   Pane 4: Scratchpad  |
|   (tail -f error.log | jq)            |   (临时笔记/草稿)     |
|                                       |                       |
+---------------------------------------+-----------------------+
```

*   **Pane 2 (Agent)**：是唯一允许 LLM 输入输出的地方。
*   **Pane 3 (Logs)**：用于实时验证 Agent 的行为。**Agent 往往看不见实时滚动的日志**，你需要盯着这里，一旦发现报错，立刻 Copy 进 Pane 2 反馈给它。

### 4.2 会话持久化 (Resurrect)

AI 任务（如跑大规模重构、训练模型）往往耗时较长。
*   **问题**：SSH 断线，所有上下文丢失，Agent 的“思考过程”被打断。
*   **解法**：使用 `tmux` + `tmux-resurrect` 插件。
*   **Agent 友好性**：你可以放心地让 Agent 跑一个长脚本，detach 离开，过两小时回来 attach，现场依旧。

---

## 5. 编辑器与文本处理 (Vim/Neovim)：结构化编辑

掌握 Vim 不仅仅是为了装酷，而是因为 **Vim 语言是描述文本操作的最精确语言**。`sed` 和 `awk` 本质上就是命令行版的 Vim。

### 5.1 用 Vim 语言指挥 Agent

与其说自然语言，不如用 Vim 术语：
*   **模糊**：“把括号里的内容删掉。”
*   **精确**：“执行 `di(` (delete inside parentheses)。”
*   **模糊**：“把文件里所有的 foo 换成 bar，但别改注释里的。”
*   **精确**：“用 regex 替换，注意 pattern 边界。”

### 5.2 Ripgrep (rg)：代码库的搜索引擎

`grep` 已经老了，`ripgrep` (rg) 才是现代标准。
*   **给 Agent 的指令**：不要让 Agent “读一下所有文件找定义”，那会爆 Token 上限。
*   **正确做法**：让 Agent 构造一个 `rg` 命令，只提取关键行。
    *   `rg -C 5 "def connect_db" src/` (查找定义并显示前后 5 行上下文)。
    *   **上下文工程**：这是节省 Token、提高 Agent 准确率的最重要技巧之一。

### 5.3 批量流式编辑 (Sed/Awk)

Agent 非常擅长写 `sed` 脚本。
*   **场景**：你需要修改 50 个配置文件中的端口号。
*   **人**：一个个打开改？太慢。
*   **Agent**：“写一个 `find` 命令找到所有 .conf 文件，然后用 `xargs` 和 `sed -i` 将端口 8080 替换为 9090。”
*   **前提**：你得懂 `sed` 的基本语法，才能验收 Agent 写出来的命令是否会误伤其他数字。

---

## 6. 剪贴板、截图与录屏：高信噪比上下文

在 CLI 和 GUI（浏览器/Slack/设计稿）之间传输信息时，**信噪比（Signal-to-Noise Ratio）**至关重要。

### 6.1 命令行剪贴板 (pbcopy/wl-copy)

杜绝用鼠标选中终端文本（容易包含行号、多余空格、截断的长行）。

*   **macOS**: `pbcopy` / `pbpaste`
*   **Linux**: `xclip -selection c` 或 `wl-copy`

**常用组合拳**：
1.  **代码投喂**：`cat src/main.py | pbcopy` -> 粘贴给 Agent。
2.  **错误投喂**：`./build.sh 2>&1 | tee build.log | pbcopy` -> “Agent，这是报错信息，修一下。”
3.  **提取方案**：Agent 给出的 JSON 配置 -> `pbpaste > config.json`。

### 6.2 截图与 OCR

有时候错误发生在 GUI 程序里（如网页渲染错位）。
*   **工具**：macOS 的 `screencapture -i`。
*   **Claude/Gemini 视觉能力**：直接把截图喂给它们。
*   **注意**：截图要包含**只有机器能读懂的信息**（如开启 Chrome DevTools 显示 DOM 结构，或者在图中标注红色框）。单纯的情绪化截图（“看，又崩了”）没有价值。

### 6.3 终端录屏 (Asciinema)

当 Agent 编写了一个交互式 TUI 程序，或者 Bug 只有在特定按键序列下复现时：
*   **工具**：`asciinema`。它录制的不是视频，而是文本流的时间序列。
*   **价值**：生成的文件极小，可复制文本。虽然目前的 LLM 很难直接读 asciinema 文件，但你可以将其转为文本日志喂给 Agent，保留了时序信息。

---

## 7. 日志与可观测性：为“事后诸葛亮”留证据

Agent 最大的问题是不可预测性。当 Agent 搞砸了（例如误删了文件），你需要**证据链**来回滚或复盘。

### 7.1 标准流分离 (Stdout vs Stderr)

*   **Stdout (1)**：程序的正常产出（数据、结果）。
*   **Stderr (2)**：日志、调试信息、报错。
*   **习惯**：永远不要把日志打印到 stdout。
    *   `print("Processing...")` -> 错。干扰管道。
    *   `sys.stderr.write("Processing...")` -> 对。

### 7.2 Tee：双路输出

在调试 Agent 脚本时，既想看屏幕，又想存文件。
*   `./agent_script.sh | tee -a run_history.log`
*   **技巧**：养成给每个重要操作都加 `tee` 的习惯。当 Agent 问你“刚才发生了什么”时，你直接把 `run_history.log` 丢给它。

### 7.3 结构化日志 (JSON Logs)

尽量让你的脚本输出 JSON 格式日志。
*   人类：`[INFO] User logged in`
*   机器：`{"level": "INFO", "event": "user_login", "timestamp": 1678900000}`
*   **优势**：Agent 可以用 `jq` 极快地分析几万行 JSON 日志，找出 pattern，而处理纯文本日志则容易被格式干扰。

---

## 8. 本章小结

1.  **文本即真理**：CLI 是 Agent 最自然的生存环境。确保输入输出都是清晰的、无格式干扰的文本流。
2.  **管道思维**：学会用 `|` 串联小工具，这是 Agent 进行复杂任务规划的基础逻辑。
3.  **环境隔离**：用 Tmux 管理上下文，物理上隔离“指令区”、“执行区”和“观测区”。
4.  **历史可追溯**：配置好 Shell History 和日志（tee），每一条指令都应成为可检索的资产。
5.  **Vim 是协议**：用 Vim 的逻辑描述文本操作，比自然语言更精准。
6.  **证据链**：区分 stdout/stderr，使用结构化日志，让错误可被 Agent 自动分析。

---

## 9. 练习题

请在你的终端中尝试以下练习。答案已折叠，建议先尝试。

### 基础题 (熟悉材料)

<details>
<summary><strong>Q1: 管道与剪贴板</strong></summary>
**题目**: 即使没有 GUI，如何快速将当前目录下所有 `*.py` 文件的文件名列表复制到系统剪贴板？
<br>
**Hint**: `ls` 或 `find`，加上本章提到的剪贴板工具。
<br><br>
**Answer**:
macOS: `ls *.py | pbcopy`
Linux: `ls *.py | wl-copy`
这比用鼠标选中复制要精确得多，没有多余的空格。
</details>

<details>
<summary><strong>Q2: 捕捉稍纵即逝的错误码</strong></summary>
**题目**: 运行一个不存在的命令 `foobar`，然后立即查看它的退出码。为什么这对 Agent 很重要？
<br>
**Hint**: 特殊变量 `?`。
<br><br>
**Answer**:
运行 `foobar`，然后运行 `echo $?`。输出应为 `127` (Command not found)。
Agent 无法像人类一样“看到”报错文字，Exit Code 是它判断流程控制（if/else）的唯一硬指标。
</details>

<details>
<summary><strong>Q3: 区分数据与日志</strong></summary>
**题目**: 编写一个简单的 Python 脚本，向 stdout 打印 "Data"，向 stderr 打印 "Log"。然后尝试用管道重定向，只把 "Data" 保存到文件，"Log" 显示在屏幕上。
<br>
**Hint**: `1>` (stdout) 和 `2>` (stderr)。
<br><br>
**Answer**:
Python:
```python
import sys
print("Data")
sys.stderr.write("Log\n")
```
Shell: `python script.py > data.txt`
结果：屏幕显示 "Log"，`data.txt` 内容为 "Data"。这是最健康的 Agent 工具链行为。
</details>

### 挑战题 (开放性思考)

<details>
<summary><strong>Q4: 历史记录语义搜索</strong></summary>
**题目**: 你只记得上周运行了一个很复杂的 `docker run` 命令，涉及端口映射，但不记得具体端口了。除了按 `Up` 键 500 次，如何利用 grep 找到它并把这个命令本身复制到剪贴板？
<br>
**Hint**: `history` 命令也是文本流。
<br><br>
**Answer**:
`history | grep "docker run" | grep " -p " | tail -n 1 | pbcopy`
(注意：具体的 awk/cut 处理可能需要根据你的 history 格式微调，去掉行号)。
</details>

<details>
<summary><strong>Q5: "Vim 风格"的 Prompt 工程</strong></summary>
**题目**: 你有一份脏数据 `data.txt`，里面所有的 "ERROR" 后面都跟了一个多余的空格（例如 "ERROR : Code"）。请尝试写一句 Prompt，要求 AI 生成一个 `sed` 命令来修复它。要求：Prompt 中必须包含 Regex 描述。
<br>
**Hint**: 不要只说“删除空格”，要描述模式。
<br><br>
**Answer**:
Bad Prompt: "Fix the spaces after ERROR."
Good Prompt: "Generate a sed command to substitute the regex pattern `ERROR\s+:` with `ERROR:` globally in data.txt. Use `-i` for in-place editing."
</details>

<details>
<summary><strong>Q6: 上下文窗口优化</strong></summary>
**题目**: 你有一个 5000 行的代码文件 `BigLogic.java`，你只想让 Agent 优化其中的 `processData` 函数（约 50 行）。如何使用命令行工具只提取这部分上下文喂给 Agent，而不是把整个文件贴进去浪费 Token？
<br>
**Hint**: `sed` 行号范围，或者复杂的 `grep`/`awk`。
<br><br>
**Answer**:
方法 1 (已知行号): `sed -n '100,150p' BigLogic.java | pbcopy`
方法 2 (智能提取): 如果你安装了 `ctags` 或类似工具更好，或者使用 `sed -n '/void processData/,/^  }/p' BigLogic.java | pbcopy` (利用正则匹配函数头尾，虽然脆弱但常用)。
</details>

---

## 10. 常见陷阱与错误 (Gotchas)

### 10.1 这里的 `rm` 没有回收站
*   **错误**：习惯性地让 Agent 运行清理命令，Agent 给出了 `rm -rf $VAR/*`。如果 `$VAR` 为空，这等同于 `rm -rf /*`。
*   **调试/预防**：
    *   **Rule**: "See it before you delete it."
    *   要求 Agent 先生成 `echo rm ...` 或 `ls ...` 让你确认。
    *   使用 `trash-cli` 替代 `rm`，给 Agent 一个“后悔药”。

### 10.2 隐藏的 Buffering（缓冲区）阻塞管道
*   **错误**：你用管道串联工具：`python long_task.py | grep "Error"`。脚本跑了很久屏幕都没反应。
*   **原因**：Unix 管道默认有 4KB 缓冲区。Python 检测到输出不是 TTY 时会缓存输出。
*   **调试**：
    *   告诉 Agent 使用“无缓冲模式”。
    *   Python: `python -u ...`
    *   Grep: `grep --line-buffered ...`

### 10.3 环境变量的“幽灵”
*   **错误**：你在当前的 Shell 里 `export API_KEY=xyz`，然后新开了一个 Tmux pane 跑 Agent，Agent 报错说 Key 找不到。
*   **原因**：Tmux 新 pane 是一个新的进程，不继承父进程之后设置的变量。
*   **调试**：
    *   使用 `.env` 文件（Agent 能读文件）。
    *   或者显式传递：`API_KEY=xyz ./script.sh`。

### 10.4 换行符的诅咒 (CRLF vs LF)
*   **错误**：Agent 生成了一个 Shell 脚本，你保存后运行报错 `command not found` (通常是解释器路径后的 `\r` 导致的)。
*   **原因**：如果你在 Windows 上复制，或者 Agent 输出了 Windows 风格换行符。
*   **调试**：
    *   安装 `dos2unix`。
    *   Vim 中 `:set ff=unix`。
    *   **Gotcha**: 任何时候 Agent 给你的脚本跑不通，先怀疑换行符。

### 10.5 ANSI 颜色代码污染
*   **错误**：你把带有颜色的 `git diff` 输出重定向到文件喂给 Agent，Agent 表示看不懂或产生乱码幻觉。
*   **原因**：文件里充满了 `^[[31m` 这种控制字符。
*   **调试**：
    *   使用 `git diff --no-color`。
    *   大多数 CLI 工具都有 `--no-color` 或检测到非 TTY 时自动关闭颜色。确保这一点。
