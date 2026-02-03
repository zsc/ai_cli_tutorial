# Chapter 07: 脚本化：把“对话”固化成可靠命令

> **本章目标**：学会如何指挥 AI 代理将临时的终端交互转化为健壮的 Shell 脚本（Bash/Zsh）。
> **核心理念**：聊天记录会消失，但脚本是资产。永远不要相信 AI 给出的一行长命令，除非它被封装在有错误处理（Error Handling）和幂等性（Idempotency）保障的脚本文件中。

## 7.1 为什么脚本化是 AI 代理的“护栏”

在使用 Codex 或 Claude Code 时，最诱人也最危险的习惯是直接运行它给出的长串命令（One-liners）。这些命令通常缺乏上下文检查，一旦出错很难排查。

将 AI 的建议“脚本化”有三个核心价值：

1.  **审计与版本控制**：聊天记录难以 Code Review，但 `.sh` 文件可以提交到 Git。
2.  **护栏（Guardrails）**：脚本可以强制开启严格模式（Strict Mode），防止变量为空时的灾难性操作。
3.  **复用与参数化**：将硬编码的路径变成变量，让一次性操作变成团队工具。

**Rule of Thumb**：如果 AI 建议的命令包含 **2 个以上的管道符 (`|`)** 或 **3 个以上的参数**，请立即指示它：“*把这个逻辑封装成一个健壮的脚本文件，不要直接运行。*”

#### 概念图：从聊天流到脚本流

```text
[不安全的模式]
User: "删除所有名为 temp 的文件"
AI:   find . -name "temp" | xargs rm  <-- 危险！文件名带空格怎么办？权限不够怎么办？

[脚本化模式]
User: "写一个清理脚本，要处理空格、要先 dry-run，要打印删除了什么"
AI:   生成 cleanup.sh
      +-------------------------------------------+
      | #!/bin/bash                               |
      | set -euo pipefail  <-- 护栏               |
      | DRY_RUN=${1:-true}                        |
      | find . -print0 | xargs -0 ... <-- 安全处理 |
      +-------------------------------------------+
User: 审查代码 -> ./cleanup.sh --dry-run -> ./cleanup.sh
```

---

## 7.2 Shell 脚本工程化标准（The "Strict" Standard）

当你要求 AI 写脚本时，不要只说“写个脚本”。你需要提供一套**工程化标准**。将以下要求作为你的 Prompt 模板的一部分：

### 1. 严格模式头部 (The Safety Header)
要求 AI 必须在脚本开头包含：
```bash
set -euo pipefail
```
*   `-e`: 遇到任何错误立即退出（避免“删库跑路”式的级联错误）。
*   `-u`: 使用未定义变量时报错（防止 `rm -rf /$UNDEFINED` 变成 `rm -rf /`）。
*   `-o pipefail`: 只要管道中有一个命令失败，整个管道视为失败。

### 2. 临时文件清理 (Trap Cleanups)
如果是处理数据的脚本，要求 AI 使用 `trap` 确保即使脚本中途被 `Ctrl+C` 杀掉，临时文件也能被清理。

### 3. 日志与输出分流
指导 AI 遵循 Unix 哲学：
*   **stdout (标准输出)**：只打印最终结果（用于管道传递）。
*   **stderr (标准错误)**：打印日志、进度条、调试信息。

**Prompt 示例**：
> “Claude，写一个 shell 脚本处理数据。要求：
> 1. 使用 `set -euo pipefail`。
> 2. 所有日志输出到 stderr，结果输出到 stdout。
> 3. 使用 `mktemp` 创建临时目录，并用 `trap` 确保退出时删除。”

---

## 7.3 幂等性、可重试与断点续跑

AI 生成的脚本往往假设环境是完美的，且从零开始。但现实环境是混乱的。你需要教会 AI 编写**幂等（Idempotent）**的脚本。

**幂等性定义**：无论脚本运行一次还是十次，最终系统的状态是一样的。

### 关键模式：

1.  **检查而非假设 (Check-then-Act)**
    *   不要直接 `mkdir dir`，而是 `mkdir -p dir`。
    *   不要直接 `git clone repo`，而是 `if [ -d repo ]; then git pull; else git clone...; fi`。

2.  **锁文件与原子操作**
    *   对于耗时任务，要求 AI 检查“标记文件”或“锁文件”，避免并发运行或重复处理已完成的工作。

3.  **断点续跑 (Resume Support)**
    *   在处理大量文件时，指示 AI：“*请检查输出目录，如果目标文件已存在且非空，则跳过处理，打印‘Skipping’日志。*”

#### ASCII 图：幂等脚本的决策流

```text
Start Script
   |
   v
[Check Prerequisites] --> (Fail) --> Exit with Error
   | (Pass)
   v
[Check if Output Exists?] --(Yes)--> [Verify Integrity] --(Valid)--> Log "Done" & Exit
   | (No)                                   | (Invalid)
   v                                        v
[Create Temp Output] <----------------- [Cleanup Bad Output]
   |
   v
[Heavy Processing...]
   |
   v
[Atomic Move: mv temp final] <-- 关键点：只有成功才覆盖
   |
   v
End
```

---

## 7.4 让代理写脚本但不写事故 (Safety Patterns)

当你让 AI 操作文件系统（尤其是删除或重写）时，必须引入**Dry-Run（空跑）**机制。

### Dry-Run 模式
要求所有涉及修改的脚本都支持一个 `--dry-run` 或 `-n` 参数。
在此模式下，脚本**只打印将要执行的命令**，而不实际执行。

**Prompt 技巧**：
> “写一个批量重命名脚本。默认开启 dry-run 模式，只打印 `Would rename A to B`。只有当用户明确传入 `--force` 或 `--execute` 参数时才实际执行。”

### 禁止破坏性通配符
明确禁止 AI 使用裸露的通配符，如 `rm -rf *`。要求它使用显式的路径列表或 `find` 命令配合检查。

---

## 7.5 脚手架模式 (The Scaffolding)

不要只让 AI 写核心逻辑。让它把脚本包装成一个完整的 CLI 工具。
一个好的 AI 辅助脚本应包含：

1.  **Usage 函数**：运行脚本不带参数时，打印帮助文档。
2.  **依赖检查**：脚本开头检查 `jq`, `curl`, `docker` 等命令是否存在。
3.  **默认值**：允许通过环境变量或参数覆盖配置。

**Prompt 示例**：
> “把刚才的逻辑封装成脚本。
> 1. 包含一个 `usage()` 函数。
> 2. 在脚本开头检查所有依赖工具是否已安装。
> 3. 允许用户通过参数覆盖输入/输出目录。”

---

## 本章小结

1.  **脚本 > 对话**：把 AI 的智慧固化在 `.sh` 文件中，而不是留在终端历史里。
2.  **安全基线**：`set -euo pipefail` 是不可协商的起手式。
3.  **幂等性**：让脚本可重试、可中断、可重复运行而不产生副作用。
4.  **Dry-Run**：任何破坏性操作，默认只能“看”，必须显式授权才能“动”。
5.  **分层输出**：数据走 stdout，日志走 stderr，确保管道可组合。

---

## 练习题

### 基础题

1.  **解释 Strict Mode**：在 Bash 脚本中，`set -e` 和 `set -u` 分别起什么作用？如果不加 `set -u`，执行 `rm -rf /$MY_VAR/` 可能会发生什么？
2.  **Trap 的用法**：如何让 AI 写一个脚本，保证无论脚本是正常结束还是因错误崩溃，都能删除 `/tmp/myscript_1234` 这个临时目录？
3.  **标准流分离**：你让 AI 写了一个数据处理脚本 `process.sh`。你希望把处理后的数据存入 `data.csv`，但把处理过程中的进度日志存入 `log.txt`。你应该怎么在该脚本外部调用命令？

<details>
<summary>点击展开基础题提示与答案思路</summary>

**提示：**
1.  思考未定义变量（Empty Variable）在 Shell 路径扩展中的行为。
2.  关键词是 `EXIT` 信号。
3.  利用 Shell 的重定向符号 `>` 和 `2>`。

**答案思路：**
1.  `-e` 遇错退出，`-u` 未定义变量报错。若无 `-u` 且 `$MY_VAR` 为空，命令变成 `rm -rf //`，这在某些系统上极其危险（尽管现代系统有保护，但逻辑上是灾难性的）。
2.  使用 `trap 'rm -rf "$TEMP_DIR"' EXIT`。
3.  `./process.sh > data.csv 2> log.txt`。
</details>

### 挑战题

4.  **设计幂等下载器**：向 AI 描述一个需求，下载一个 10GB 的文件。要求脚本：如果文件已存在且哈希值匹配，则跳过；如果文件存在但哈希不匹配，则重新下载；支持断点续传（`curl -C -`）。请写出你的 Prompt。
5.  **原子化替换**：你需要让 AI 写一个脚本修改配置文件 `config.json`。如何利用“原子操作（Atomic Operation）”原理，确保即使脚本在写入文件时断电，`config.json` 也不会变成半截文件？
6.  **Dry-Run 实现**：不写代码，描述如何让 AI 在脚本中实现一个通用的 `run_cmd` 函数，该函数根据全局变量 `DRY_RUN` 决定是执行命令还是仅打印命令。

<details>
<summary>点击展开挑战题提示与答案思路</summary>

**提示：**
4.  涉及逻辑：检查文件是否存在 -> 计算本地 Hash -> 对比远程 Hash -> 决策。
5.  文件系统无法原子地“修改”文件，但可以原子地“移动/重命名”文件。
6.  利用 Shell 的 `eval` 或者简单的 `if/else` 逻辑封装。

**答案思路：**
4.  Prompt 关键词：`curl -C -` (resuming), `shasum` (verification), `if [ -f file ]` (existence check).
5.  策略：先写入 `config.json.tmp`，写入成功后，执行 `mv config.json.tmp config.json`。`mv` 操作在 POSIX 系统上是原子的。
6.  逻辑：定义函数 `execute() { if [ "$DRY_RUN" = true ]; then echo "[DRY] $*"; else "$@"; fi }`。
</details>

---

## 常见陷阱与错误 (Gotchas)

### 1. `set -e` 的隐形坑
*   **陷阱**：当你使用 `set -e` 时，简单的 `grep` 查找失败（未找到匹配项）会返回非零退出码，直接导致脚本崩溃。
*   **调试/修复**：告诉 AI：“*对于 grep 命令，允许它失败。*” 写法：`grep "pattern" file || true` 或 `if grep -q ...`。

### 2. 引号的缺失
*   **陷阱**：AI 有时会写 `rm $FILE` 而不是 `rm "$FILE"`。如果文件名包含空格（如 `User Data.txt`），脚本会把 `User` 和 `Data.txt` 删掉。
*   **修复**：在指令中明确要求：“*所有变量引用必须加双引号，以处理带空格的文件名。*”

### 3. 环境依赖假设
*   **陷阱**：脚本在 AI 的“脑内环境”能跑，但在你的机器上报错 `command not found`。
*   **修复**：总是要求 AI 在脚本顶部添加 `check_dependencies` 阶段，或者使用 Nix/Docker（参见 Chapter 5）。

### 4. 管道中的错误吞噬
*   **陷阱**：`cmd1 | cmd2`。如果 `cmd1` 失败了但 `cmd2` 成功了，Shell 默认认为整个管道成功。这会让你误以为数据处理完了，实际上输入是空的。
*   **修复**：这就是为什么 `set -o pipefail` 如此重要。
