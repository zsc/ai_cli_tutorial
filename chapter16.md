# [Chapter 16] 运行结果可视化与报告生成：将“运行结果”转化为“人类洞察”

> **本章目标**：掌握一套工程化方法，指挥 AI 代理将晦涩的终端输出转化为**交互式 HTML**、**对比图表**或**证据视频**。
> **核心理念**：在工程上下文中，**未被可视化的数据等于不存在**。你的 AI 代理不应止步于 `exit code 0`，而应止步于一份能直接转发给 CTO 或客户的 `report.html`。
> **前置知识**：建议已阅读 Chapter 05 (可复现性) 和 Chapter 12 (评测与调试)。

---

## 16.1 痛点：告别“终端考古学”

在传统的命令行工作中，我们习惯于在 `screen` 或 `tmux` 里翻阅几千行日志来寻找“为什么刚才那个测试挂了”。当你引入 AI 代理（Codex/Claude/Gemini）协助工作后，这种习惯必须改变，原因如下：

1.  **上下文丢失**：AI 代理执行的任务通常包含大量中间步骤。三天后，你甚至不记得当时让它跑的是 v1.0 还是 v1.1 的模型。
2.  **协作阻碍**：你不能把终端截图发给产品经理看。你需要一种通用的“货币”来交换信息。
3.  **决策依据**：优化任务（如“让构建速度快 10%”）需要的是**趋势对比**，而不是单次运行的耗时数字。

**本章主张**：将“报告生成”视为任务的一等公民。在你的 Prompt 或 Makefile 中，`generate-report` 应是流水线的必经之路。

---

## 16.2 架构设计：产物分层与数据流

不要让 AI 随意在根目录下生成文件。你需要建立一套严格的**产物分层协议（Artifact Tiering Protocol）**。

### 16.2.1 目录结构标准

向 AI 描述以下结构，并要求它在编写脚本时严格遵守：

```text
+---------------------------------------------------------------+
|  ./runs/ (所有运行的归档目录)                                   |
|  |                                                            |
|  +-- 2024-05-20_14-30-00_fix-bug-abc/ (本次运行 ID)             |
|      |                                                        |
|      +-- metadata.json       <-- [元数据] 谁跑的? 哪个Commit?    |
|      |                           什么参数? 环境变量快照?          |
|      |                                                        |
|      +-- logs/               <-- [原始层] 机器读/调试用            |
|      |   +-- stdout.log                                       |
|      |   +-- stderr.log                                       |
|      |   +-- network_trace.har                                |
|      |                                                        |
|      +-- data/               <-- [中间层] 结构化数据 (清洗后)       |
|      |   +-- test_results.xml (JUnit格式)                      |
|      |   +-- metrics.csv                                      |
|      |   +-- memory_profile.json                              |
|      |                                                        |
|      +-- visuals/            <-- [素材层] 原始图/视频              |
|      |   +-- chart_latency.png                                |
|      |   +-- error_screenshot_01.jpg                          |
|      |                                                        |
|      +-- report.html         <-- [交付层] 单文件，人类入口          |
+---------------------------------------------------------------+
```

### 16.2.2 指令模式：Pipeline 风格

在写给 AI 的复杂任务指令中，显式划分阶段：

> **[Instruction Pattern]**
> 1.  **Execution Phase**: 运行主要逻辑，将所有原始日志流式传输到 `logs/`，不要打印在屏幕上干扰我。
> 2.  **Extraction Phase**: 运行结束后，解析 `logs/`，提取关键指标（如准确率、耗时、错误码），存为 `data/metrics.json`。
> 3.  **Visualization Phase**: 读取 `data/`，绘制图表存入 `visuals/`。
> 4.  **Reporting Phase**: 汇总上述所有内容，渲染出 `report.html`。

---

## 16.3 静态图表：让 AI 成为你的数据分析师

不要只让 AI “画个图”。要让它像数据科学家一样思考。

### 16.3.1 对比的艺术

**错误指令**：“画一个响应时间的图。”
**正确指令**：“画一个**对比图**。X 轴是时间，Y 轴是 P99 延迟。图中需要包含两条线：一条是 `main` 分支的基准数据（灰色虚线），一条是本次 PR 的实验数据（蓝色实线）。请在图中标注出性能变化最大的时间点。”

### 16.3.2 误差与统计

如果你的任务涉及随机性（如 ML 训练、网络请求），必须要求 AI 处理统计不确定性。

*   **Prompt 技巧**：“读取 `data/` 下所有 5 次运行的 csv 结果。使用 Python `pandas` 和 `seaborn` 绘图。不要只画均值，请画出 **95% 置信区间 (Confidence Interval)** 的阴影区域，或者使用 **箱线图 (Boxplot)** 展示分布情况。”

### 16.3.3 终端内的可视化 (`plotext`)

有时候你不想打开浏览器，只想在终端里快速看一眼趋势。

*   **工具推荐**：`plotext` (Python) 或 `gnuplot`。
*   **Prompt 示例**：“请写一个 Python 脚本，读取结果 CSV，使用 `plotext` 库直接在终端里打印一个 ASCII 格式的柱状图，展示各模块的耗时分布。”

```text
[Terminal Output Example]
Module A |████████████ 120ms
Module B |████ 40ms
Module C |████████ 80ms
```

---

## 16.4 动态证据：视频、GIF 与 DOM 快照

对于 GUI 自动化（Chapter 14）、端到端测试或长时间运行的脚本，“过程”即“证据”。

### 16.4.1 智能视频处理 (FFmpeg Wrapper)

原始录屏通常体积巨大且冗长。利用 AI 强大的 FFmpeg 脚本编写能力来处理它们。

**Prompt 示例**：
> “GUI 测试产生的录屏文件 `raw.mp4` 有 10 分钟长。请写一个 ffmpeg 脚本处理它：
> 1.  **加速**：将无操作的静止画面加速 10 倍，有操作的片段保持原速（利用 `mpdecimate` 过滤器思路，或者简单地全局 4 倍速）。
> 2.  **压缩**：将其转换为 H.264 编码，CRF 设置为 28，确保文件大小在 5MB 以内。
> 3.  **兼容性**：输出为 `preview.mp4`，确保能在 Chrome 和 Safari 播放。”

### 16.4.2 关键帧故事板 (Storyboard)

有时视频太重，截图太少。

**Prompt 示例**：
> “使用 ffmpeg 每隔 5 秒截取一帧，或者识别画面变化剧烈的时刻截帧。将这些图片拼接成一张大的长图（Montage），按时间顺序排列，并标注时间戳。保存为 `storyboard.jpg`。”

---

## 16.5 HTML 报告：终极交付物

HTML 是工程报告的黄金标准。本节重点在于**Standalone（自包含）**与**Interactivity（交互性）**。

### 16.5.1 "Standalone" 的魔法

**核心痛点**：你把 `report.html` 发给老板，老板问“为什么图全是裂的？”（因为图在你的本地文件夹里）。

**解决方案**：强制 AI 生成**单文件报告**。

**Prompt 模板**：
> “请生成一份 HTML 报告。
> **关键约束**：
> 1.  **Zero External Dependencies**：不要引用 CDN 上的 CSS/JS，将 Bootstrap/Tailwind 的核心样式（或你手写的简易样式）内联在 `<style>` 标签中。
> 2.  **Base64 Images**：读取 `visuals/` 目录下的 PNG/JPG，将其转换为 Base64 字符串嵌入 `<img>` 标签。
> 3.  **Embed Logs**：读取 `logs/stderr.log` 的最后 200 行，嵌入到 HTML 底部，默认折叠。”

### 16.5.2 交互式元素 (无需后端)

让 AI 写一点简单的原生 JavaScript，能让报告体验提升一个档次。

*   **可折叠详情**：要求使用 `<details>` 和 `<summary>` 标签包裹冗长的错误堆栈。
*   **搜索与过滤**：
    > “在 HTML 表格上方添加一个 JavaScript 搜索框。当我在框中输入文本时，实时过滤表格行。只使用 Vanilla JS，不要引入 jQuery。”
*   **Tab 切换**：
    > “将报告分为三个 Tab 页：'Summary', 'Charts', 'Raw Logs'。点击 Tab 时切换显示内容。”

### 16.5.3 报告模板化 (Jinja2)

如果你经常生成报告，不要每次都让 AI 从头写 HTML 拼接逻辑。

1.  让 AI 写一个 `templates/report_template.html` (Jinja2 格式)。
2.  以后每次只需运行：`python scripts/render_report.py --data metrics.json`。
3.  这比让 LLM 每次生成 500 行 HTML 代码要稳定得多，也省 Token。

---

## 16.6 自动化与 CI 集成

报告不是让人手动跑的，是让 CI 跑的。

### 16.6.1 Markdown 摘要 (For PR Comments)

在 GitHub/GitLab 的 Pull Request 中，没人想下载 HTML。你需要一个 Markdown 摘要。

**Prompt 示例**：
> “读取 `data/metrics.json`，生成一个 Markdown 片段。
> 包含一个对比表格（列：Metric, Master, Current, Diff）。
> 如果 Diff 恶化超过 5%，在行首加 🔴，否则加 ✅。
> 将输出保存为 `pr_comment.md`。”

### 16.6.2 PDF 归档

**场景**：合规要求或发送给非技术高层。
**技巧**：不要让 AI 用 Python 的 PDF 库（如 ReportLab）去画 PDF，那非常痛苦且丑陋。
**最佳路径**：HTML -> Chrome Headless -> PDF。

**指令**：
> “生成 HTML 报告后，请给出一个命令，使用系统安装的 Chrome/Chromium 以无头模式将该 HTML 打印为 PDF。命令参考：`chrome --headless --disable-gpu --print-to-pdf=report.pdf file://$(pwd)/report.html`。”

---

## 16.7 本章小结

1.  **数据流思维**：Execution -> Logs -> Structured Data -> Visuals -> Report。不要试图一步登天。
2.  **单文件原则**：交付给他人的报告必须是 Standalone HTML，图表 Base64 化，样式内联。
3.  **元数据为王**：没有 Commit Hash 和 Timestamp 的报告是废纸。
4.  **对比产生价值**：单纯的数字没有意义，Baseline vs Current 的 Diff 才是工程洞察的核心。
5.  **视频脚本化**：利用 AI 编写复杂的 FFmpeg 命令，将录屏转化为轻量级证据。

---

## 16.8 练习题

### 基础题

<details>
<summary>1. 基础 HTML 包装器</summary>

**题目**：你有一个文本文件 `output.txt`。编写一条指令，让 AI 生成一个 Python 脚本，将该文本文件包装成一个 HTML，要求：
1. 背景色为浅灰色 (`#f0f0f0`)。
2. 文本内容放在一个白色卡片容器中，字体为等宽字体 (monospace)。
3. 文件头部显示当前生成时间。

**提示**：关键词 `html template`, `css card style`, `datetime`.
</details>

<details>
<summary>2. 提取 JSON 并绘图</summary>

**题目**：给定一组日志行 `[INFO] epoch=1, loss=0.5`, `[INFO] epoch=2, loss=0.3`... 让 AI 写一个脚本：
1. 使用正则提取 epoch 和 loss。
2. 存为 JSON。
3. 使用 `matplotlib` 画出 Loss 曲线并保存为 PNG。

**提示**：正则表达式提取是 AI 的强项，明确 `re.findall` 的模式。
</details>

<details>
<summary>3. 生成 Markdown 徽章 (Badges)</summary>

**题目**：让 AI 生成一段代码，根据测试覆盖率（例如 85%），生成一个类似于 GitHub Badges 的 SVG 或 Markdown 图片链接（使用 shields.io 服务）。如果低于 80% 用红色，高于 90% 用绿色。

**提示**：URL 构造，条件逻辑。
</details>

### 挑战题 (工程级)

<details>
<summary>4. 自动化回归测试报告流水线</summary>

**题目**：设计一个完整的 Prompt 序列（分步指令），模拟以下流程：
1. 运行 `pytest` 并生成 JUnit XML。
2. 解析 XML，统计通过率和耗时最长的 3 个用例。
3. 如果有失败用例，提取其 `stdout`。
4. 生成一个 HTML 报告，失败用例标红并在页面顶部高亮显示。

**提示**：需要 Python 的 `xml.etree.ElementTree` 或 `junitparser` 库。重点是“失败优先展示”的 UX 设计。
</details>

<details>
<summary>5. 交互式 Timeline 可视化</summary>

**题目**：你有一份分布式系统的 Trace 日志（包含 `start_time`, `end_time`, `service_name`）。请指示 AI 生成一个 HTML，利用 Google Charts 或简单的 CSS Grid，画出类似 Chrome DevTools 的**甘特图 (Gantt Chart)**，展示请求的调用链路。要求鼠标悬停时显示具体耗时。

**提示**：这需要 AI 生成一些 JavaScript 逻辑。关键词：`Gantt chart visualization`, `waterfall plot`.
</details>

<details>
<summary>6. “会说话”的视频摘要</summary>

**题目**：结合 TTS (Text-to-Speech) API（如 OpenAI API）。设计指令：让 AI 分析测试报告的摘要文本，调用 TTS 生成一段语音 `summary.mp3`，然后利用 ffmpeg 将其与测试结果的截图合成一段 10 秒钟的视频简报。

**提示**：这是多模态输出的高级玩法。涉及 API 调用 + FFmpeg 音画合成。
</details>

---

## 16.9 常见陷阱与错误 (Gotchas)

### 1. 敏感信息泄露 (The Secret Leak)
*   **现象**：你让 AI “把环境变量打印在报告头部以便调试”。
*   **后果**：`AWS_SECRET_KEY` 和数据库密码出现在了 `report.html` 里，然后你把它发到了钉钉/Slack 群。
*   **对策**：在 Prompt 中明确设立**黑名单**。“在收集环境变量时，必须过滤掉包含 KEY, SECRET, PASSWORD, TOKEN 字样的变量，用 `******` 替换。”

### 2. Base64 膨胀 (The Bloat)
*   **现象**：为了追求 Standalone，你把 10 张高清截图转成了 Base64。
*   **后果**：HTML 文件高达 50MB，浏览器打开直接卡死。
*   **对策**：在转 Base64 之前，先让 AI 用 PIL (Python Imaging Library) 对图片进行 **Resize (缩放)** 和 **Compress (压缩)**。通常报告里的截图宽度不需要超过 1000px，质量 (quality) 设为 80 即可。

### 3. 本地绝对路径 (The "It works on my machine")
*   **现象**：生成的脚本里写死了 `/Users/tom/project/logs/`。
*   **后果**：Jenkins/CI 跑的时候直接报错 `Path not found`。
*   **对策**：始终要求 AI 使用**相对路径**，并基于脚本所在位置动态计算根目录（如 `os.path.dirname(__file__)`）。

### 4. 覆盖了历史记录 (History Overwrite)
*   **现象**：每次运行都生成 `report.html`，覆盖了上一次的结果。
*   **后果**：无法进行“昨天 vs 今天”的对比。
*   **对策**：文件名必须包含**时间戳**或 **Git Hash**。例如 `report_20231027_a1b2c3.html`。

### 5. 字符编码地狱 (Encoding Hell)
*   **现象**：日志里有中文，Windows 上生成的报告全是乱码。
*   **对策**：在所有读写文件的 Python 脚本指令中，显式要求 `encoding='utf-8'`。不要依赖系统默认编码。
