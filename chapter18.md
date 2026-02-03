# [Chapter 18] 端到端案例：指令 → 流水线 → 报告（可复制）

**文件**：`chapter18-case-studies.md`

## 18.1 开篇：从“对话”到“工程交付”

### 本章目标
在前面的章节中，我们已经掌握了孤立的技能点：如何写清晰的 Prompt，如何用 Makefile 封装命令，如何管理上下文。本章将这些积木搭建成房子。

我们将通过四个典型的工程场景，展示如何设计**端到端的工作流（End-to-End Workflow）**。

### 核心理念：交付三角 (The Delivery Triangle)
当你向 AI 代理委派任务时，要求它交付的不仅仅是代码，而是一个完整的三角形：

1.  **代码 (Implementation)**：实现功能的源码。
2.  **证据 (Evidence)**：证明代码有效的自动化测试、日志或截图。
3.  **报告 (Report)**：人类可读的总结，包含决策所需的上下文（性能对比、数据清单等）。

> **Rule of Thumb**：如果 AI 无法提供“验证它自己工作的命令”，那么它的工作就是未完成的。

---

## 18.2 案例 A：修 Bug（基于 TDD 的修复闭环）

**场景**：生产环境日志显示 `data_parser.py` 在处理特定编码的 JSON 数据时抛出 `UnicodeDecodeError`。直接把报错扔给 AI 通常能修好，但容易引入回归错误（Regression）。

### 1. 结构化指令 (The Instruction)

这是你需要粘贴给 Agent 的“规格说明书”：

```markdown
# Role
资深 Python 后端工程师，擅长测试驱动开发 (TDD)。

# Context
文件 `src/data_parser.py` 在生产环境遇到 Unicode 报错。
报错堆栈片段：`UnicodeDecodeError: 'utf-8' codec can't decode byte 0x80...`

# Goal
修复该 Bug，并确保不再复发。

# Workflow (必须严格遵守顺序)
1. **阶段一：复现 (Reproduction)**
   - 在 `tests/repro/` 目录下创建一个最小复现脚本 `issue_repro.py`。
   - 该脚本必须构造导致报错的二进制数据。
   - 运行该脚本必须 **失败** (Exit Code != 0)，并打印堆栈。

2. **阶段二：修复 (Fix)**
   - 修改 `src/data_parser.py`。
   - 再次运行 `issue_repro.py`，必须 **成功** (Exit Code == 0)。

3. **阶段三：回归 (Regression)**
   - 运行项目中现有的 `make test`，确保没有破坏其他功能。

# Deliverables (交付物)
1. 复现脚本 `tests/repro/issue_repro.py`。
2. 修复代码的 `git diff`。
3. 一段 Markdown 总结，包含修复前后的运行结果截图或日志片段。
```

### 2. 代理的执行路径 (The Pipeline)

一个优秀的 Agent 会在终端中执行如下操作序列：

```bash
# Agent 思考：先建目录
mkdir -p tests/repro

# Agent 动作：编写复现脚本
cat <<EOF > tests/repro/issue_repro.py
... (模拟脏数据的代码) ...
EOF

# Agent 验证：确认现在是坏的
python tests/repro/issue_repro.py
# >> Output: UnicodeDecodeError (符合预期)

# Agent 动作：修复源码
# (读取 src/data_parser.py -> 应用 Patch)

# Agent 验证：确认修好了
python tests/repro/issue_repro.py
# >> Output: Success

# Agent 验证：回归测试
make test
# >> Output: All tests passed
```

### 3. 结果验收
你不需要细看代码，只需看 Agent 生成的报告：
*   ✅ **复现脚本**：已归档，未来可加入 CI。
*   ✅ **修复逻辑**：将 `json.loads(data)` 改为 `json.loads(data.decode('utf-8', errors='replace'))`。
*   ✅ **副作用**：无。

---

## 18.3 案例 B：性能优化（基准驱动与可视化）

**场景**：核心函数 `compute_similarity` 运行太慢，需要优化。
**陷阱**：AI 可能会写出一段“看起来很快”的代码，但其实结果是错的（比如悄悄降低了精度），或者只在特定条件下快。

### 1. 结构化指令 (The Instruction)

```markdown
# Goal
将 `src/math_ops.py` 中的 `compute_similarity` 函数吞吐量提升至少 2 倍。

# Constraints
1. **正确性优先**：优化后的函数输出必须与原函数完全一致（允许 1e-6 的浮点误差）。
2. **基准测试**：创建一个 `benchmarks/perf_compare.py` 脚本。
   - 使用 `timeit` 运行原函数 (Baseline) 和新函数 (Candidate) 各 100 次。
   - 必须涵盖不同规模的输入 (N=100, N=10000, N=1M)。
3. **可视化**：脚本运行结束后，生成一张对比图 `reports/perf_v1.png`。

# Deliverables
1. 优化后的代码（建议使用 numpy 向量化或 lru_cache，视情况而定）。
2. 基准测试脚本。
3. 性能对比报告（Markdown 表格 + PNG 图片路径）。
```

### 2. 产物结构 (Artifacts)

Agent 完成任务后，你的文件系统应新增如下结构：

```ascii
project_root/
├── src/
│   └── math_ops.py       <-- 被修改
├── benchmarks/
│   └── perf_compare.py   <-- 新增：包含断言 assert np.allclose(...)
└── reports/
    ├── perf_v1.png       <-- 新增：柱状图
    └── summary.md        <-- 新增：包含具体数字
```

### 3. 最终报告示例

> **Performance Summary**
>
> *   **Method**: Replaced Python loop with `numpy.dot`.
> *   **Correctness**: Verified (Max diff: 4.2e-16).
> *   **Speedup**:
>     *   N=100: 1.2x (Overhead dominates)
>     *   N=10k: **45x**
>     *   N=1M: **120x**
>
> ![Chart](reports/perf_v1.png)

---

## 18.4 案例 C：批量数据处理（幂等性与可复现环境）

**场景**：从 Web 下载 10 万张图片并调整大小。
**痛点**：网络会断、脚本会崩、文件名会乱。不能让 AI 写那种“一次性脚本”。

### 1. 结构化指令 (The Instruction)

```markdown
# Goal
构建一个健壮的数据处理流水线：下载 -> 清洗 -> Resize。

# Requirements (工程要求)
1. **断点续跑 (Idempotency)**：
   - 脚本再次运行时，应自动跳过已存在且 Hash 校验通过的文件。
   - 不要重复下载。
2. **环境隔离**：
   - 提供 `environment.yml` (Conda) 或 `uv.lock`。
3. **可观测性**：
   - 使用 `tqdm` 显示进度条。
   - 所有 Warning/Error 必须记录到 `logs/error.log`，不要淹没在终端输出里。
4. **资产清单 (Manifest)**：
   - 处理结束后，生成 `artifacts/data_manifest.jsonl`，每行记录：`{orig_name, local_path, size, md5, status}`。

# Entry Point
- 编写一个 `Makefile`，包含 `make setup`, `make run`, `make clean`。
```

### 2. 关键代码模式 (Pattern)

Agent 生成的代码必须包含类似的“跳过逻辑”：

```python
# Agent 生成的代码片段示例
def process_file(url, target_path):
    if os.path.exists(target_path):
        # 检查完整性
        if check_hash(target_path):
            logger.info(f"Skipping {target_path}, already exists.")
            return
    
    try:
        download_and_resize(url, target_path)
    except Exception as e:
        logger.error(f"Failed {url}: {e}")
```

### 3. Makefile 编排

```makefile
# Makefile
.PHONY: all setup run verify

setup:
	uv pip install -r requirements.txt

run:
	mkdir -p data/raw data/processed logs artifacts
	python scripts/pipeline.py

verify:
	# 简单的冒烟测试：检查是否生成了 Manifest 且行数正确
	test -f artifacts/data_manifest.jsonl
	wc -l artifacts/data_manifest.jsonl
```

---

## 18.5 案例 D：网页自动化与审计（证据链）

**场景**：验证后台系统的“用户封禁”功能。
**难点**：这是 GUI 操作，没有 API 返回值。如何证明 AI 真的点了那个按钮？

### 1. 结构化指令 (The Instruction)

```markdown
# Goal
使用 Playwright (Python) 验证 Admin 后台的“Ban User”功能。

# Steps
1. 登录 (User: admin / Pass: provided_in_env)。
2. 导航至用户列表，搜索 "test_user_001"。
3. 点击 "Ban" 按钮，确认弹窗。
4. 验证状态标签变为 "Banned" (红色)。

# Evidence Requirements (证据链)
脚本必须在以下时刻自动截图，保存至 `reports/screenshots/`：
- `01_login_success.png`: 登录后 dashboard 加载完成。
- `02_user_found.png`: 搜索结果出现。
- `03_ban_dialog.png`: 弹窗确认前。
- `04_success_state.png`: 最终状态验证。

如果中途失败，必须捕获当前屏幕为 `failure_snapshot.png` 并保存 HTML DOM。

# Output
生成一个 `reports/audit_report.html`，将上述图片嵌入，形成一个可展示的测试报告。
```

### 2. 报告生成逻辑

Agent 需要编写一段简单的 HTML 生成代码，将截图串联起来。

**生成的 `audit_report.html` 概览**：

```html
<!-- Agent 生成的简单报告结构 -->
<h1>Automated Audit: Ban User Function</h1>
<div class="step">
  <h3>Step 1: Login</h3>
  <img src="screenshots/01_login_success.png" width="600">
  <p>Status: <span style="color:green">OK</span></p>
</div>
<!-- ... 更多步骤 ... -->
```

当你打开这个 HTML，你不需要问 AI “你测了吗？”，图片就是证据。

---

## 18.6 本章小结

本章展示了如何将 AI 的能力约束在工程框架内。无论任务大小，我们都遵循以下原则：

1.  **Instruction is Spec**：指令要包含目标、约束、证据、交付物。
2.  **Code is not enough**：代码必须伴随复现脚本或测试。
3.  **Fail loudly**：通过断言、Exit Code 和日志暴露问题，而不是掩盖。
4.  **Artifacts matter**：最终交付的是报告、清单、截图，而不仅仅是终端里的一句话“Done”。

---

## 18.7 练习题

### 基础题
1.  **Refactor with Confidence**：编写一条指令，要求 AI 重构一个 500 行的遗留 Python 函数。要求：重构前先自动生成单元测试覆盖现有逻辑，重构后通过这些测试。
2.  **Dockerized Script**：编写指令，要求 AI 将一个依赖 `imagemagick` 和 `python` 的脚本封装进 `Dockerfile`，并提供 `docker run` 的命令，将本地目录挂载进去处理文件。
3.  **Log Analysis**：给定一个巨大的 `access.log`，编写指令让 AI 分析 Top 10 慢请求 IP，并生成一个 Markdown 表格，要求包含 IP、平均响应时间、P99 响应时间。

### 挑战题
4.  **Auto-Bisect Pipeline**：你的项目在最近 100 个 commit 中变慢了。编写一套完整的指令，让 AI 编写一个 Check 脚本，配合 `git bisect run` 自动定位出是哪个 commit 引入了性能衰退，并输出该 commit 的 diff。
5.  **Flaky Test Hunter**：有一个测试用例偶尔失败。编写指令，让 AI 编写一个脚本并行运行该测试 100 次，收集失败时的日志和随机种子，并尝试分析失败模式。
6.  **Self-Correction Loop**：设计一个 Shell 脚本（作为 wrapper），它运行 AI 生成的代码。如果代码报错，脚本自动抓取 stderr，将其作为新的 Prompt 发回给 AI 要求修复，最多重试 3 次。请写出这个 Wrapper 的伪代码逻辑。

<details>
<summary>点击查看练习题提示 (Hints)</summary>

1.  **Hint**: 关键在于“Approval Testing”或“Snapshot Testing”的概念。先记录旧代码对一组输入的输出，以此作为金标准。
2.  **Hint**: 注意 User ID 的映射 (Use `--user $(id -u):$(id -g)`)，否则生成的文件全是 root 权限，无法删除。
3.  **Hint**: 要求 AI 使用 `pandas` 或 `awk` 处理。必须定义清楚日志格式的正则表达式。
4.  **Hint**: `git bisect` 的核心是 Check 脚本的返回值：0=好，1=坏，125=无法测试。指令要明确这一点。
5.  **Hint**: 使用 `pytest-repeat` 或 `pytest-xdist`。收集日志需要重定向 stderr。
6.  **Hint**: 这是一个简易的 Agent 雏形。
    ```bash
    for i in {1..3}; do
       python script.py 2> error.log
       if [ $? -eq 0 ]; then break; fi
       PROMPT="Run failed with: $(cat error.log). Fix it."
       call_ai "$PROMPT" > script.py
    done
    ```
</details>

---

## 18.8 常见陷阱与错误 (Gotchas)

1.  **Mock 满天飞**
    *   **现象**：AI 为了让测试通过，Mock 掉了所有外部依赖（数据库、API），导致测试通过了但实际代码跑不通。
    *   **调试**：在指令中明确：“如果是集成测试，**禁止 Mock**，请提供 docker-compose 启动真实服务的方案”。

2.  **“一次性”脚本的污染**
    *   **现象**：AI 生成的脚本硬编码了绝对路径（`/Users/ai/Desktop/...`）或产生了无法清理的临时文件。
    *   **调试**：要求使用 `tempfile` 模块，或在 `Makefile` 中定义 `clean` 目标。要求脚本接收参数（argv）而不是硬编码路径。

3.  **无声的失败**
    *   **现象**：脚本在 `try...except: pass` 中吞掉了错误，或者在 Shell 管道中使用了 `grep` 导致 exit code 丢失。
    *   **调试**：Shell 脚本强制要求 `set -euo pipefail`。Python 脚本强制要求捕获异常并打印堆栈，最后 `sys.exit(1)`。

4.  **可视化误导**
    *   **现象**：生成的图表纵坐标不是从 0 开始，或者没有单位，导致微小的差异看起来巨大。
    *   **调试**：在指令中明确：“Y 轴必须从 0 开始”，“图表标题必须包含单位（如 ms, MB）”。
