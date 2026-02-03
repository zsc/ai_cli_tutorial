# Chapter 07: 脚本化：把“对话”固化成可靠命令

> **本章目标**：掌握一套标准化的 Prompt 策略，指示 AI 代理（Codex/Claude/Gemini）编写出符合工业标准、健壮、可维护且安全的 Shell 脚本。
> **核心理念**：对话流是易碎的，脚本文件是反脆弱的。不要做“命令行的搬运工”，要做“脚本的架构师”。

## 7.1 为什么脚本化是 AI 代理的“护栏”

在使用 LLM 进行终端操作时，我们很容易陷入一种“贪婪模式”：让 AI 生成一条命令，复制粘贴，运行，报错，再把报错贴回去，再运行下一条……

这种**“交互式试错”**有三个致命弱点：
1.  **上下文遗忘（Context Decay）**：当对话轮数过多，AI 可能会忘记最初的路径约定，导致后续生成的命令使用了错误的相对路径。
2.  **原子性丧失**：如果任务包含 5 个步骤，在第 3 步断网或报错，你的系统将处于“半死不活”的脏状态。你很难告诉 AI “从第 3 步重试，但要先清理第 3 步产生的垃圾”。
3.  **不可审计**：你的老板或同事无法 Review 你和 ChatGPT 的聊天记录，但他们可以 Review 一个 `.sh` 文件。

**Rule of Thumb**：
*   如果命令超过 **1 行**（含管道符），**脚本化**。
*   如果涉及 **`rm` / `mv` / `dd`** 等破坏性操作，**脚本化**。
*   如果这个任务下周可能还会做一次，**脚本化**。

---

## 7.2 Shell 脚本工程化标准（The "Strict" Standard）

当你要求 AI 写脚本时，它默认会写出“能跑就行”的玩具代码（比如忽略错误、不加引号）。你必须通过 Prompt 强制执行一套**工程化标准**。

建议将以下要求存为你的 Prompt 模板（Snippet）：

### 1. 防御性头部（The Safety Preamble）
要求 AI 必须以严格模式（Strict Mode）开局。

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'
```
*   **`set -e` (Exit immediately)**：这是脚本的“刹车系统”。一旦某一行命令报错（返回非零），脚本立即停止。
    *   *场景*：`cd /wrong/path && rm -rf *`。如果没有 `-e`，`cd` 失败后，脚本会继续执行 `rm -rf *`，删光你当前目录（可能是根目录）的文件。
*   **`set -u` (Unset variables)**：这是“拼写检查”。使用未定义的变量时报错。
    *   *场景*：`rm -rf /${TEMP_DIR}`。如果 `TEMP_DIR` 拼写错误或未赋值，这就变成了 `rm -rf /`。
*   **`set -o pipefail`**：防止管道掩盖错误。
    *   *场景*：`mysqldump | gzip > backup.gz`。如果数据库导出失败了，但 gzip 成功了，默认情况下 shell 会认为整条命令成功了。你会得到一个合法的、空的、无用的备份文件。

### 2. 优雅的清理（Trap Cleanup）
要求 AI 使用 `trap` 机制。这相当于编程语言中的 `try...finally` 块。
无论脚本是正常结束、出错退出，还是被用户按 `Ctrl+C` 强杀，`trap` 里的代码都会执行。

**Prompt 示例**：
> “写一个数据处理脚本。要求：
> 1. 创建一个唯一的临时目录 `mktemp -d`。
> 2. 使用 `trap` 注册清理函数，确保脚本退出时删除该临时目录。
> 3. 即使我按 Ctrl+C 中途停止，也不要在系统里留下垃圾文件。”

### 3. 可视化日志（Observability）
不要用普通的 `echo`。要求 AI 封装日志函数，区分信息层级，并输出到标准错误（stderr），保持标准输出（stdout）的纯净，以便后续管道处理。

**期望的 AI 输出风格**：
```bash
log_info() { echo -e "[INFO] $(date +'%T') $1" >&2; }
log_error() { echo -e "[ERROR] $(date +'%T') $1" >&2; }

# 用法
log_info "开始下载数据..."
echo "raw_data" # 这是给下一个命令用的数据
```

---

## 7.3 参数解析与交互界面

让 AI 写死路径（Hardcoding）是很多初学者的通病。要让脚本成为可复用的工具，你需要指示 AI 使用参数解析。

### 风格选择
你可以根据偏好指示 AI：
*   **简单模式**：使用位置参数（`$1`, `$2`）。适合简单脚本。
*   **标准模式**：使用 `getopts`。适合 Unix 风格工具（`./script.sh -i input -o output -v`）。
*   **高级模式**：手写 `case` 循环。支持长参数（`./script.sh --input=file --dry-run`）。

**Prompt 技巧**：
> “Claude，把刚才的逻辑封装成 `deploy.sh`。
> 要求支持以下参数：
> `--env`: 指定环境（dev/prod），必填。
> `--dry-run`: 仅打印不执行，选填。
> `--help`: 打印用法说明。
> 使用 while 循环 + shift 的方式解析参数，如果缺少必填参数，打印 Usage 并退出。”

---

## 7.4 幂等性、可重试与原子性（高级工程化）

这是区分“脚本”与“软件”的关键。你的环境是不稳定的，网络会断，磁盘会满。

### 1. 幂等性（Idempotency）
**定义**：脚本运行一次和运行 N 次，结果应该是一样的。
**实现策略**：
*   **Check-then-Act**：`grep -q "config" file || echo "config" >> file`（只有没配置时才写入）。
*   **Marker Files**：任务完成后 `touch .step1_done`。下次运行时检查该文件是否存在，存在则跳过。

### 2. 原子性（Atomicity）
**定义**：操作要么全成功，要么全失败，不允许出现“半成功”。
**场景**：生成一个大文件。
**错误做法**：直接写入目标文件 `generate_data > final_output.csv`。如果中途断电，你会得到一个残缺的文件。
**正确做法（让 AI 生成）**：
1.  写入临时文件：`generate_data > final_output.csv.tmp`
2.  移动文件：`mv final_output.csv.tmp final_output.csv`
（在 Unix 系统中，同文件系统的 `mv` 是原子操作）。

### 3. 断点续跑
对于耗时任务（如处理 1000 张图片），要求 AI 实现“跳过已完成项”的逻辑。

**Prompt 示例**：
> “这个循环需要处理 `images/` 下的 1000 个文件。
> 请修改脚本，在处理每个文件前，先检查 `processed/` 目录下是否已经有对应的结果文件。
> 如果有且大小不为 0，打印‘Skipping’并跳过，实现断点续传功能。”

---

## 7.5 让代理写脚本但不写事故（Safety Patterns）

### Dry-Run（空跑）模式
这是最重要的安全机制。
要求所有涉及**修改（Write/Delete/Update）**的脚本，默认开启 Dry-Run。

**实现范式**：
让 AI 定义一个执行器函数：
```bash
# AI 生成的代码片段示例
DRY_RUN=true # 默认为 true，安全第一

run_cmd() {
    if [ "$DRY_RUN" = true ]; then
        echo "[DRY-RUN] Would execute: $*" >&2
    else
        eval "$@"
    fi
}

# 调用
run_cmd rm -rf /dangerous/path
```
这样，用户必须显式传递 `--execute` 或 `--force` 参数将 `DRY_RUN` 设为 `false`，脚本才会真正动手。

### 破坏性操作的二次确认
对于极其危险的操作（如删除数据库、覆盖配置），要求 AI 增加交互式确认：
```bash
read -p "Are you sure you want to delete production database? (yes/NO): " confirm
if [[ "$confirm" != "yes" ]]; then exit 1; fi
```

---

## 7.6 完整的 Prompt 模板

你可以直接使用以下模板来生成高质量脚本：

```markdown
# Role
资深 DevOps 工程师 / Shell 专家

# Task
编写一个 Bash 脚本，用于 [描述任务，例如：备份 /var/www 到 S3]。

# Requirements
1. **Safety**: 头部必须包含 `set -euo pipefail`。
2. **Cleanup**: 使用 `trap` 确保脚本退出时清理临时目录。
3. **Logging**: 定义 `log_info` 和 `log_error` 函数，带时间戳，输出到 stderr。
4. **Dry-Run**: 默认开启 dry-run 模式，只打印命令不执行。提供 `--execute` 参数来实际运行。
5. **Idempotency**: 确保脚本可重复运行。如果备份已存在，不要覆盖（或询问）。
6. **Structure**: 代码逻辑清晰，将主要步骤封装为函数。
7. **Dependencies**: 脚本开头检查依赖工具（如 aws-cli, tar）是否存在，不存在则报错。

# Input Context
- 源目录: ...
- 目标: ...
```

---

## 本章小结

1.  **脚本是资产**：把 AI 的智慧固化在 Git 管理的 `.sh` 文件中，而不是留在聊天记录里。
2.  **Strict Mode (`set -euo pipefail`)**：这是脚本的“安全带”，必须时刻系好。
3.  **标准流分离**：数据走 stdout，日志走 stderr，这样你的脚本才能无缝融入 Unix 管道。
4.  **默认只读**：涉及修改的操作，默认 Dry-Run，强制用户显式授权。
5.  **原子性与幂等性**：这是区分“玩具脚本”和“生产脚本”的分水岭，利用临时文件和 `mv` 操作来保证。

---

## 练习题

### 基础题

1.  **解读 Strict Mode**：有一个脚本包含命令 `cp $SOURCE $DEST`。如果我不小心没有定义 `SOURCE` 变量，在开启 `set -u` 和不开启的情况下，分别会发生什么？
2.  **重定向练习**：如何运行一个脚本，使其：
    *   正常结果保存到 `result.txt`
    *   错误日志保存到 `error.log`
    *   在屏幕上看不到任何输出
3.  **Trap 机制**：让 AI 写一个小脚本：创建文件 `locked`，休眠 10 秒，然后删除 `locked`。要求即使我在第 3 秒按下 Ctrl+C，`locked` 文件也必须被自动删除。

<details>
<summary>点击展开基础题提示与答案思路</summary>

**提示：**
1.  未定义变量在 Shell 中默认扩展为空字符串。
2.  标准输出是文件描述符 1，标准错误是 2。
3.  关键词：`trap "rm locked" EXIT`。

**答案思路：**
1.  **不开启**：命令变成 `cp  $DEST`（如果 $DEST 也是空的，可能变成 `cp` 报错参数不足；如果 $DEST 是目录，可能把当前目录递归复制进去）。**开启**：脚本直接报错 `SOURCE: unbound variable` 并退出，保护了系统。
2.  `./script.sh > result.txt 2> error.log`
3.  AI 应生成类似代码：
    ```bash
    touch locked
    trap "rm -f locked" EXIT
    sleep 10
    ```
</details>

### 挑战题

4.  **设计原子化更新器**：场景：你需要通过脚本更新 Nginx 的配置文件 `nginx.conf` 并重载服务。如果新的配置文件语法有误，Nginx 重载会失败甚至挂掉。请写出一段 Prompt，要求 AI 编写一个脚本，利用 `nginx -t` 和回滚机制，确保 `nginx.conf` 永远处于可用状态。
5.  **多进程并发控制**：你有一堆任务想并行跑，但不想把 CPU 跑死。请设计一个 Prompt，让 AI 利用 `xargs -P` 或 `GNU parallel` 来封装你的 Python 脚本，并控制最大并发数为 4。
6.  **调试 AI 的幻觉**：AI 给你写了一个脚本，里面用了一个叫 `install-pkg` 的命令，但你的系统里根本没有这个命令。如何通过修改“上下文工程”或“系统指令”，让 AI 在写脚本前先通过 `type` 或 `which` 检查工具是否存在？

<details>
<summary>点击展开挑战题提示与答案思路</summary>

**提示：**
4.  逻辑链：备份旧配置 -> 写入新配置 -> `nginx -t` 检查 -> (成功) reload / (失败) 恢复旧配置并报错。
5.  `xargs` 的 `-P` 参数非常适合这种场景。
6.  在 Prompt 中显式要求“Dependency Check”阶段。

**答案思路：**
4.  **Prompt**: "写一个更新 Nginx 配置的脚本。1. 备份当前 `nginx.conf`。2. 写入新内容。3. 运行 `nginx -t` 验证。4. 如果验证通过，`nginx -s reload`。5. 如果验证失败，还原备份，打印错误日志，并以非零状态退出。"
5.  **Prompt**: "我有 100 个参数在 `args.txt` 里。请写一个 shell 单行命令，使用 `xargs` 并行调用我的脚本 `./worker.py`，要求最大并发数限制为 4 (using -P 4)。"
6.  **Prompt**: "在生成脚本之前，请添加一个函数 `check_deps`，遍历脚本中用到的所有外部命令（如 git, docker, jq），使用 `command -v cmd >/dev/null` 检查它们是否存在，如果缺少任何一个，打印具体的安装指导并退出。"
</details>

---

## 常见陷阱与错误 (Gotchas)

### 1. 不同 OS 的 Shell 差异（The macOS vs Linux Trap）
*   **陷阱**：macOS (BSD) 的命令行工具参数与 Linux (GNU) 往往不同。
    *   例如：`sed -i` 在 Linux 下可以直接用，在 macOS 下必须加备份扩展名 `sed -i ''`。
    *   例如：`date` 命令处理时间戳的参数完全不同。
*   **调试/预防**：在 Prompt 中明确你的运行环境。
    *   *“我是 macOS 用户，请确保 `sed` 和 `date` 命令兼容 BSD 风格，或者检测 OS 类型做兼容处理。”*

### 2. 变量中的空格地雷
*   **陷阱**：文件名叫 `My Document.txt`。
    *   代码：`cp $FILE target/` -> 等同于 `cp My Document.txt target/` -> cp 试图复制 `My` 和 `Document.txt`。
*   **预防**：**永远加双引号**。`cp "$FILE" target/`。这是 Code Review 时必须死磕的点。

### 3. `set -e` 在管道中的误伤
*   **陷阱**：`grep "error" log.txt | mail -s "Alert" admin`。如果 `grep` 没找到 "error"，它会返回 exit code 1。在 `set -e` 模式下，脚本会直接崩溃退出，而不会发邮件（或者你本意是没找到就没事）。
*   **预防**：允许特定命令失败。
    *   写法：`grep "error" log.txt || true` （强制返回成功）。
    *   或者：`if grep -q "error" log.txt; then ... fi`。

### 4. 这里的 `~` 不是家目录
*   **陷阱**：在脚本中写 `PATH="~/bin:$PATH"` 有时不会被展开，导致找不到命令。或者在引号中 `rm "~/Downloads/*"` 可能导致报错。
*   **预防**：脚本中尽量使用 `$HOME` 变量代替波浪号 `~`，这样更稳健。
