# Chapter 11: MCP 与能力封装——把工具接进代理，把代理接进系统

**文件**: `chapter11-mcp-and-tools.md`

## 11.1 开篇：给代理装上“手”和“眼”

在本书的前半部分，我们讨论了如何通过 Prompt（人类指令）来引导 AI。然而，无论 Prompt 写得多么完美，AI 如果无法与外部世界交互，它始终只是一个被困在对话框里的“大脑”。

**Model Context Protocol (MCP)** 以及类似的工具调用标准（如 OpenAI Function Calling），代表了 AI 工程化的一个转折点：**从“让 AI 生成代码给你贴”转变为“让 AI 直接调用接口去执行”**。

这不仅仅是技术细节的变更，更是**控制权**的转移。当我们将查询数据库、读取日志、发送消息的能力封装成标准化的工具（Tools）时，我们实际上是在构建一个**操作系统**，而 AI 是这个系统的**调度器（Dispatcher）**。

**本章学习目标**：
1.  **架构认知**：理解 MCP 如何作为通用协议，解耦“模型端”与“资源端”，打破工具孤岛。
2.  **接口设计工程**：掌握“Schema 即 Prompt”的心法，学习设计原子化、鲁棒性强的工具接口。
3.  **安全防御体系**：建立分级权限、沙盒隔离与审批机制，防止 AI 成为“提权攻击”的跳板。
4.  **可观测性与治理**：如何记录工具调用的“黑匣子”数据，以及如何维护工具的版本与生命周期。

---

## 11.2 MCP 架构全景：通用语言的诞生

在 MCP 出现之前，每个 AI 客户端（Claude Desktop, Cursor, Custom Scripts）都有自己的插件标准。这导致开发者需要为不同的平台写重复的集成代码。MCP 的核心价值在于**标准化**。

### 11.2.1 组件拓扑图

MCP 定义了一种类似于 client-server 的架构，但这里的“Client”通常是 AI 所在的宿主环境。

```ascii
[ 真实世界资源 ]       [ 工具封装层 ]          [ 宿主环境 ]             [ 大模型 ]
(Resources)          (MCP Server)           (MCP Client)             (Host/LLM)

+-------------+      +------------+        +--------------+        +-------------+
| PostgreSQL  | <--> |  DB Server | <----> |              |        |             |
+-------------+      +------------+        |              |        |  Claude 3.5 |
                                           | Claude App / | <----> |  Gemini 1.5 |
+-------------+      +------------+        | Terminal CLI |        |  GPT-4o     |
| Local Logs  | <--> | Log Server | <----> |              |        |             |
+-------------+      +------------+        +--------------+        +-------------+
       ^                   ^                      ^                       ^
       |                   |                      |                       |
  原始数据层           适配器层               协调与路由层            决策与推理层
(Raw & Messy)     (Clean JSON-RPC)      (Context/Auth)          (Intent/Plan)
```

### 11.2.2 核心概念解析

1.  **Resources (资源)**：被动的数据源。类似于文件系统的 `read` 操作。MCP Server 将复杂的内部数据（如数据库行）暴露为类似文件的 URI 供 AI 读取。
    *   *例子*：`postgres://users/schema` (数据库表结构)
2.  **Prompts (提示模板)**：Server 端预置的“技能”。让 Client 可以直接拉取经过优化的 Prompt，而不是让用户每次手写。
    *   *例子*：`analyze-incident` (包含特定的调试步骤和日志查询要求的模板)
3.  **Tools (工具)**：主动的可执行函数。这是 AI 产生副作用（Side Effects）的唯一途径。
    *   *例子*：`execute_query`, `restart_pod`, `send_slack_message`

### 11.2.3 为什么是“协议”而不是“SDK”？

MCP 使用 JSON-RPC over Stdio (或 HTTP/SSE)。这意味着：
*   **语言无关**：你的 MCP Server 可以用 Rust 写（高性能日志分析），Client 可以是 Electron 应用，模型可以是云端的 Python 服务。
*   **本地优先**：Server 可以运行在本地（localhost），直接访问你的文件系统，数据无需上传到云端第三方服务器，仅在 Client 和 LLM 交互时传递必要的摘要。

---

## 11.3 能力封装三原则：设计 AI 友好的接口

把 Python 函数包装成 MCP Tool 很简单，但设计一个**好用**的 Tool 很难。AI 不具备人类的直觉，它完全依赖你提供的 **Schema（规格说明书）** 和 **Return Value（反馈）**。

### 原则一：Schema 即 Prompt（描述不仅仅是注释）

在传统的编程中，函数的 docstring 是给开发者看的；在 MCP 中，Schema 的 `description` 是直接喂给 LLM 的 Context。

*   **反模式（Lazy Schema）**:
    ```json
    {
      "name": "search_log",
      "description": "Searches logs",
      "inputSchema": {
        "type": "object",
        "properties": {
          "query": { "type": "string" }
        }
      }
    }
    ```
    *后果：AI 会不知道 `query` 支持正则吗？是全文匹配吗？时间范围是多少？*

*   **最佳实践（Context-Aware Schema）**:
    ```json
    {
      "name": "search_app_logs",
      "description": "Search application error logs using ripgrep syntax. Use this when debugging backend 5xx errors. Queries are case-insensitive by default.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "pattern": {
            "type": "string",
            "description": "Regex pattern to search. E.g., 'Error.*timeout'"
          },
          "limit": {
            "type": "integer",
            "description": "Max lines to return. Default 50. Keep it low to save context window.",
            "maximum": 200
          }
        },
        "required": ["pattern"]
      }
    }
    ```
    *优势：明确了用途（debug 5xx）、语法（ripgrep）、限制（limit）和副作用。*

### 原则二：失败要有“语义”（Error as Guidance）

工具报错是常态。对于人类，报错可能意味着“去查文档”；对于 AI，报错必须包含“下一步该怎么做”的暗示。

*   **场景**：AI 试图读取 `config.yaml` 但文件不存在。
*   **低效返回**：`FileNotFoundError: [Errno 2] No such file or directory: 'config.yaml'`
    *   *AI 反应*：可能会尝试 `config.yml`，或者开始幻觉。
*   **高效返回（捕获并增强）**:
    ```json
    {
      "status": "error",
      "error_code": "FILE_NOT_FOUND",
      "message": "File 'config.yaml' does not exist in root.",
      "context": {
        "available_files": ["config.production.json", "config.staging.json", "README.md"],
        "hint": "Configuration files in this repo seem to use JSON format, not YAML."
      }
    }
    ```
    *优势：工具主动提供了纠错线索（Hint），大大增加了 AI 自我修复的成功率。*

### 原则三：输出适度（Summarization over Dumping）

AI 的上下文窗口（Context Window）是昂贵的，且输入越多，注意力越分散。

*   **Don't**: 返回 1000 行 SQL 查询结果。
*   **Do**: 返回前 5 行样例数据 + 统计信息（总行数、列名）。
*   **策略**:
    *   **截断（Truncation）**: 超过 2KB 自动截断，并提示 `... (150kb remaining, use pagination)`.
    *   **摘要（Digest）**: 对于长文本，先在工具内部做一次提取（例如只返回包含 "Error" 的行），再传给 LLM。

---

## 11.4 权限、安全与防御体系

赋予 AI 调用工具的能力，本质上是在通过 API 暴露系统控制权。**永远不要信任 LLM 的输出**。

### 11.4.1 权限分级与“人机回环”（Human-in-the-Loop）

不要给所有工具即时执行权。建立分级制度：

| 级别 | 定义 | 典型工具 | 执行策略 |
| :--- | :--- | :--- | :--- |
| **L0** | **只读/无副作用** | `read_file`, `grep`, `list_tables` | **Auto-Approve** (静默执行) |
| **L1** | **低风险/可逆** | `lint_code`, `create_temp_branch` | **Notify** (执行后通知) |
| **L2** | **高风险/破坏性** | `delete_file`, `drop_table`, `deploy` | **Ask User** (必须人工点击确认) |

**工程实现**：在 Client 端或 MCP 中间件层拦截 L2 级工具调用，展示具体的参数（如 `rm -rf /`），只有用户输入 `y` 后才放行。

### 11.4.2 隔离与沙盒（Sandboxing）

*   **文件系统隔离**：MCP Server 只能访问特定的 `ALLOWED_ROOT` 目录。任何试图访问 `../` 或 `/etc/` 的路径参数应在校验层直接拒绝。
*   **网络隔离**：如果工具需要 `curl`，请使用白名单（Allowlist）限制只能访问内部测试域名，禁止访问公网任意 IP。
*   **容器化**：最佳实践是将 MCP Server 运行在 Docker 容器中。即使 AI 发疯执行了恶意代码，也只炸掉一个容器，不影响宿主机。

### 11.4.3 防注入（Injection Defense）

AI 可能会被恶意的 Prompt 注入（Prompt Injection），导致它以此身份去攻击你的系统。

*   **严禁 Shell 拼接**：
    *   *Bad*: `os.system(f"grep {pattern} {file}")` -> 如果 pattern 是 `foo; rm -rf /` 就完了。
    *   *Good*: `subprocess.run(["grep", pattern, file], shell=False)` -> 使用参数列表，让操作系统处理转义。

---

## 11.5 可观测性：黑盒里的记录仪

当 AI 代理在后台跑了一晚上任务，第二天告诉你“失败了”，你需要知道发生了什么。

### 11.5.1 结构化审计日志（Audit Logs）

每条工具调用都应记录以下字段：
1.  **Trace ID**: 关联整个任务链。
2.  **Tool Name**: 调用的工具。
3.  **Arguments**: AI 传入的参数（这是分析 AI 意图的关键）。
4.  **Output Snapshot**: 工具返回结果的摘要（前 100 字符）。
5.  **Latency**: 耗时。
6.  **Error**: 是否抛出异常。

### 11.5.2 调试指标

*   **幻觉率（Hallucination Rate）**：`InvalidToolCall / TotalCalls`。如果 AI 频繁调用不存在的工具或参数错误，说明 Schema 描述不清或 Prompt 干扰太大。
*   **工具死循环**：监控是否有相同的工具以相同的参数在短时间内被连续调用（例如反复 read 同一个文件 10 次）。

---

## 11.6 工具的生命周期管理

MCP 工具是代码资产，不是一次性脚本。

1.  **版本化**：工具的 Schema 变更应遵循语义化版本。如果修改了必填参数，这是一个 Breaking Change，需要更新项目指令文件。
2.  **单元测试**：是的，**工具也要写测试**。
    *   测试 Schema 是否符合 JSON 标准。
    *   测试工具在边界条件（空文件、大文件、网络超时）下的返回值是否符合“语义化报错”原则。
3.  **文档生成**：可以编写脚本，自动从 MCP Server 的代码中提取 Schema，生成 `AVAILABLE_TOOLS.md`，供人类查阅。

---

## 11.7 本章小结

*   **MCP 是连接器**：它标准化了 AI 与世界的交互方式，让工具可以跨模型、跨终端复用。
*   **Schema 是核心**：精心编写的 Schema 描述能大幅降低 AI 的幻觉，提高调用成功率。
*   **防御性编程**：假设 AI 会犯错，假设输入包含攻击代码。通过沙盒、权限分级和参数校验来构建护栏。
*   **反馈即控制**：工具的返回值决定了 AI 的下一步。提供清晰、有上下文的返回值和错误信息，就是在隐式地引导 AI。

---

## 11.8 练习题

### 基础题 (熟悉机制)

1.  **架构理解**：在 MCP 架构中，如果我想让 Claude 访问我本地的 SQLite 数据库，是 Claude 的服务器直接连我的数据库，还是通过某种中转？请描述数据流向。
2.  **Schema 优化**：针对一个名为 `get_weather` 的工具，原始描述只有 "Get weather info"。请根据本章原则，重写其 JSON Schema，增加位置参数、单位参数（C/F），并在描述中加入副作用警告（如“此 API 每次调用收费”）。
3.  **安全判断**：以下哪个工具应该被设为 L2（高风险）？
    *   A. `count_lines_in_file`
    *   B. `restart_production_server`
    *   C. `check_website_status`
    *   D. `format_json_string`

### 挑战题 (工程设计)

4.  **设计“代码重构工具”**：你需要给 AI 一个工具来修改代码。
    *   方案 A：提供 `write_file(path, content)`，全量覆盖。
    *   方案 B：提供 `replace_string(path, old, new)`。
    *   方案 C：提供 `apply_patch(path, git_diff_format)`。
    *   **问题**：请分析这三种方案在“Token 消耗”、“准确性”和“安全性”上的优劣，并推荐一种。
5.  **调试循环**：AI 陷入了“读取文件 -> 报错文件不存在 -> 再次读取文件”的死循环。作为 MCP Server 开发者，除了在 Client 端强行终止外，你能在 Server 端做什么逻辑来打破这个循环？（提示：状态记忆或错误计数）。
6.  **MCP 组合拳**：设计一套 MCP 工具链，用于“自动化处理 GitHub Issue”。需要哪些工具？（例如：读取 Issue、读取代码、创建分支...）。请画出工具调用的理想依赖图。

<details>
<summary>点击展开：练习题提示 (Hints)</summary>

1.  **Hint**: 本地优先。Claude 云端 -> 本地 Client (桌面应用) -> 本地 MCP Server -> SQLite。数据不出本地网络，除非 AI 需要。
2.  **Hint**: Description 应包含 "Use this to fetch real-time weather. Note: Costly API, do not call in a loop." 参数应使用 Enum 限制单位。
3.  **Hint**: 显然是 B。涉及到服务状态变更。
4.  **Hint**:
    *   A: 消耗 Token 巨大，容易截断，最不推荐。
    *   B: 容易因为空格/格式问题匹配失败（Brittle）。
    *   C: 标准做法。Token 少，上下文明确，容易验证和回滚。
5.  **Hint**: 在 Server 端实现一个简单的 LRU Cache 或计数器。如果检测到最近 3 次请求参数完全一致且都报错，第四次返回特殊的 System Message："You have failed 3 times. Stop and ask the user for the correct path."
6.  **Hint**: `list_issues` -> `get_issue_comments` -> `search_codebase` -> `read_file` -> `create_branch` -> `commit_changes` -> `create_pr`。注意读写分离。

</details>

---

## 11.9 常见陷阱与错误 (Gotchas)

### 1. 巨大的 Schema (Schema Bloat)
*   **现象**：定义了 50 个工具，每个工具描述都写了 500 字。
*   **后果**：每次对话开始前，Client 都要把这几万字的 Schema 塞进 System Prompt。这不仅贵，而且挤占了真正的对话空间，导致 AI 变笨。
*   **对策**：动态加载工具，或精简描述。将非必要的参数说明移到工具内部，只在报错时提示。

### 2. 上下文丢失 (Context Amnesia)
*   **现象**：工具 A 查出了数据 ID，工具 B 需要用这个 ID。但因为是两次独立的 HTTP 请求（如果是 HTTP 实现），Server 端无法知道这是同一个会话。
*   **Gotcha**：MCP Server 最好设计为无状态。如果必须有状态，Client 必须在每次调用时传递 `session_id` 或 `trace_id`，且 Server 需要自行维护状态存储（Redis/File）。不要假设 AI 会“记得”告诉 Server 上一步发生了什么。

### 3. JSON 格式噩梦
*   **现象**：AI 生成的 JSON 参数常常少个括号，或者把字符串里的引号转义错了。
*   **调试**：
    *   在 Client 端使用容错性强的 JSON Parser (如 `json5`)。
    *   在 Prompt 中强制要求 AI 输出最简单的格式，不要使用复杂的嵌套结构。
    *   如果解析失败，向 AI 返回具体的解析错误位置，通常现代模型能自我修正。

### 4. 忽略了 `cwd` (当前工作目录)
*   **现象**：你让 AI `ls -la`，它列出的是 MCP Server 所在的临时目录，而不是你的项目目录。
*   **对策**：MCP Server 启动时必须显式接收 `ROOT_DIR` 环境变量，并且所有文件操作都基于这个 Root 进行路径解析（Path Resolution），严禁逃逸。
