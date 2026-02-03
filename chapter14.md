# Chapter 14: 与 GUI 程序互动：Puppeteer / Selenium / browser-use

> **本章目标**：
> 将最脆弱、最容易“并不稳（Flaky）”的 GUI 自动化脚本，转化为**可监控、可审计、具有容错能力**的工程资产。
>
> **核心理念**：
> 1.  **脚本即黑盒**：如果脚本跑挂了但没留下截图或 Trace，等于没跑。
> 2.  **指令即约束**：AI 默认会写出“快乐路径（Happy Path）”的代码，你必须强制它写“防御性”代码。
> 3.  **环境即变量**：GUI 渲染依赖操作系统、字体和显卡，必须容器化。

---

## 14.1 决策漏斗：什么时候（不）该用 GUI 自动化

GUI 自动化是自动化的“重武器”：威力大（能模拟一切人眼所见），但后坐力也大（慢、脆、维护成本高）。

在向 AI 下达指令前，请先通过以下“决策漏斗”：

1.  **第一层：是否有公开 API？**
    *   让 AI 搜索官方 SDK 或 API 文档。
2.  **第二层：是否有隐蔽 API？**
    *   **指令技巧**：让 AI 扮演“逆向工程师”。
    *   *Prompt 示例*：“请分析目标网站在点击‘加载更多’时的 Network 请求。如果是 JSON 格式，请不要写 Puppeteer 脚本，直接写 Python `requests` 脚本来模拟该 API 请求。”
3.  **第三层：必须用 GUI？**
    *   场景：Canvas 绘图验证、极度复杂的 JS 加密参数（补环境成本太高）、验证视觉布局、模拟真实用户点击流（SEO/测试）。
    *   **结论**：只有到了这一层，才启动本章的工具链。

---

## 14.2 传统自动化工程化：Puppeteer / Playwright / Selenium

当确定要写 GUI 脚本时，最大的痛点是 AI 写出来的代码往往是“演示级”的——在你机器上跑通一次，放到服务器上就挂。

我们需要建立一套**针对 AI 的“GUI 脚本编写规范（Spec）”**。

### 14.2.1 核心指令规范：拒绝 `sleep`，拥抱 `wait`

AI 很喜欢用 `time.sleep(5)` 来解决页面加载慢的问题。这是工程毒药。

**给 AI 的强制指令（Prompt Constraint）**：
> “在生成的代码中，**严禁**使用硬编码的睡眠（如 `sleep(5000)`）。
> 必须使用**显式等待（Explicit Waits）**，等待具体的 DOM 状态或网络状态。
> 例如：等待元素出现 (`waitForSelector`)、等待元素可点击、等待网络空闲 (`networkidle`)。”

### 14.2.2 架构图：健壮的 GUI 自动化分层

```ascii
[ User Instruction ]
       |
       v
[ AI Generated Script (The Controller) ]
+---------------------------------------------------------------+
| 1. Environment Setup (Docker/Headless/UserAgent/Viewport)     |
+---------------------------------------------------------------+
| 2. Resilience Layer (Retry Decorators / Error Handling)       | <--- 关键层
+---------------------------------------------------------------+
| 3. Action Sequence (Page Object Model preferred)              |
|    Start -> Wait -> Check -> Act -> Verify                    |
+---------------------------------------------------------------+
| 4. Artifact Generation (The "Black Box" Recorder)             |
|    Success: JSON Data, Final Screenshot                       |
|    Failure: Error Screenshot, HTML Dump, HAR Logs, Trace.zip  |
+---------------------------------------------------------------+
       |
       v
[ Browser Engine (Chromium/Firefox/WebKit) ]
```

### 14.2.3 异常处理与“死因记录”

GUI 脚本不仅要能跑，还要能“优雅地挂掉”。

**Prompt 模板**：
> “将所有主要操作包裹在 `try-catch` (JS) 或 `try-except` (Python) 块中。
> 在 `catch/except` 块中，必须执行以下‘验尸’操作：
> 1. 截取当前屏幕，保存为 `artifacts/error_{timestamp}.png`。
> 2. 将当前页面的 HTML 源代码保存为 `artifacts/error_{timestamp}.html`。
> 3. 打印当前 URL 和最后的错误堆栈。”

---

## 14.3 新一代代理：Browser-use 与 LLM 驱动的浏览器

传统的脚本需要人定义选择器（Selector，如 `#btn-submit`）。如果网站改版，脚本就挂。
新一代工具（如 `browser-use` 或基于 Claude Computer Use 的实现）让 LLM 直接看屏幕截图，通过坐标或视觉特征操作。

### 14.3.1 视觉代理的指令哲学

对这类代理，你不再告诉它“点击 ID 为 X 的按钮”，而是告诉它“业务意图”和“边界”。

**Good Prompt Pattern**:
*   **Goal**: "登录亚马逊，找到过去一年购买的所有图书订单。"
*   **Visual Cue (视觉线索)**: "注意，订单列表可能在‘我的订单’或‘历史记录’里，如果看到‘验证码’，请暂停并通知我（或尝试请求音频验证码）。"
*   **Safety (安全边界)**: "你拥有只读权限。**绝对禁止**点击‘购买’、‘取消订单’或‘修改密码’。如果进入了无法确定的页面，立即停止。"

### 14.3.2 成本控制

视觉代理每一步都涉及截图上传和多模态大模型推理，成本极高且速度慢。

**混合策略**：
*   **Prompt 建议**：“使用 `Playwright` 快速处理登录和页面跳转（传统脚本），只在遇到复杂的、非结构化的数据提取区域时，截图并调用 Vision Model 进行分析。”

---

## 14.4 证据链：如果没截图，就是没发生

在非 GUI 任务中，Log 文本通常就够了。但在 GUI 任务中，**“有图有真相”是唯一的验收标准**。

**要求 AI 生成的脚本必须产出以下工件（Deliverables）**：

1.  **关键帧截图 (Keyframe Screenshots)**：
    *   每个关键步骤（登录后、搜索后、填表前）都要截图。
    *   指令：`await page.screenshot({ path: 'step_01_login_success.png' })`
2.  **全尺寸长图 (Full Page Screenshot)**：
    *   用于验证整体渲染效果。
    *   指令：`fullPage: true`
3.  **Trace 文件 (Playwright 特有)**：
    *   这是 GUI 调试的神器，它记录了脚本运行过程中的每一帧快照、网络请求和控制台日志。你可以像看电影一样回放脚本执行过程。
    *   **Prompt**：“配置 context，开启 `tracing: { screenshots: true, snapshots: true }`，并在脚本结束时保存 `trace.zip`。”
4.  **HAR 文件 (HTTP Archive)**：
    *   记录所有网络请求。用于证明“是后端 API 500 了，不是我前端脚本写错了”。

---

## 14.5 环境隔离与 Docker：消灭“由于分辨率不同导致的 Bug”

GUI 脚本对环境极度敏感。Mac 上的字体渲染和 Linux 不同，可能导致换行，进而导致 OCR 失败或点击错位。

**工程化铁律**：永远在 Docker 中运行 GUI 脚本。

**给 AI 的 Dockerfile 指令**：
> “请为这个 Puppeteer/Playwright 项目生成一个 `Dockerfile`。
> 要求：
> 1. 基于官方推荐镜像（如 `mcr.microsoft.com/playwright:v1.x-focal`）。
> 2. 安装中文字体（如 `fonts-noto-cjk`），防止中文显示为乱码方块。
> 3. 设置时区为 `Asia/Shanghai`。
> 4. 默认使用无头模式 (`headless`) 运行。”

---

## 14.6 常用工具与库推荐

| 场景 | 推荐工具 | AI 指令关键词 |
| :--- | :--- | :--- |
| **通用自动化** | **Playwright** (Python/Node) | "使用 Playwright，因为它比 Puppeteer 更快且自带 trace 功能。" |
| **爬虫/反爬对抗** | **Puppeteer + Stealth Plugin** | "使用 `puppeteer-extra-plugin-stealth` 来隐藏自动化特征。" |
| **老旧系统/Java栈** | **Selenium** | "使用 Selenium 4，显式等待。" |
| **视觉验证/探索** | **Browser-use / MCP Browser** | "使用 Vision Model 驱动，每一步基于截图决策。" |
| **视频录制** | **ffmpeg** | "将截图序列合成为 MP4 视频。" |

---

## 14.7 本章小结

1.  **防御性编程**：不要假设网页会按预期加载。为每一个点击、输入、跳转加上显式等待和重试机制。
2.  **证据至上**：交付物不仅仅是脚本，还包括脚本运行产生的截图、录屏、HAR 包和 Trace 文件。
3.  **容器化**：为了字体、视口和渲染的一致性，请把浏览器关进 Docker 里。
4.  **混合智能**：用传统脚本处理固定的路劲（快、省钱），用 AI 视觉模型处理动态的、未知的 UI（慢、贵、强）。

---

## 14.8 练习题

### 基础题

**练习 1：Playwright 基础截图与 Trace**
请编写一条 Prompt，要求 AI 生成一个 Python Playwright 脚本。
*   **目标**：访问 `example.com`。
*   **要求**：开启 Tracing，截图，保存 Trace 压缩包。
*   *Hint：强调上下文管理器的使用 (`with sync_playwright() as p:`)。*

<details>
<summary>点击查看参考 Prompt</summary>

"请写一个 Python 脚本，使用 `playwright` (sync API)。
任务：
1. 启动 Chromium 浏览器（headless模式）。
2. 创建 context 时，**开启 tracing** (`screenshots=True, snapshots=True`)。
3. 访问 `https://example.com`，等待页面加载完成 (`domcontentloaded`)。
4. 截取当前页面保存为 `artifacts/example.png`。
5. 关闭 context 前，停止 tracing 并保存为 `artifacts/trace.zip`。
6. 代码要简洁，使用 `with` 语句管理资源。"
</details>

**练习 2：处理懒加载 (Infinite Scroll)**
很多网页需要滚动到底部才会加载新内容。请写 Prompt 让 AI 生成处理这种逻辑的 JS 代码。
*   *Hint：需要循环 `window.scrollTo` 并检查高度变化。*

<details>
<summary>点击查看参考 Prompt</summary>

"我需要一个 Puppeteer (Node.js) 函数 `autoScroll(page)`。
逻辑：
1. 每隔 100ms 滚动页面到底部。
2. 记录上一次的 `document.body.scrollHeight`。
3. 如果滚动后高度没有变化，且持续了 2 秒（说明到底了），则停止滚动。
4. 函数返回 `Promise`，在滚动完成后 resolve。
请确保不要无限死循环，设置一个最大重试次数或超时时间。"
</details>

**练习 3：模拟移动端设备**
你需要测试网站在 iPhone 14 上的表现。写指令让 AI 配置浏览器环境。
*   *Hint：涉及 UserAgent, Viewport, PixelRatio。*

<details>
<summary>点击查看参考 Prompt</summary>

"使用 Playwright (Python)，配置 iPhone 13 Pro 的设备仿真环境。
不要手动设置 UserAgent，请直接使用 `playwright.devices['iPhone 13 Pro']` 的预设配置来初始化 browser context。
访问 `whatismyviewport.com` 并截图保存为 `mobile_view.png` 以验证配置生效。"
</details>

### 挑战题

**练习 4：绕过 Cloudflare/反爬检测（理论）**
写一条指令，询问 AI 如何增强 Puppeteer 脚本的隐蔽性。
*   *Hint：不要直接要求破解，而是要求“模拟真实用户行为”和“移除自动化特征”。*

<details>
<summary>点击查看参考 Prompt</summary>

"我的 Puppeteer 脚本在访问某网站时被识别为机器人。请帮我重构初始化部分：
1. 使用 `puppeteer-extra` 和 `puppeteer-extra-plugin-stealth` 插件。
2. 随机化 User-Agent。
3. 增加一个辅助函数 `humanLikeMouseMove(page)`，不要直接瞬移鼠标，而是生成一条带随机抖动和变速的贝塞尔曲线轨迹移动到目标元素。
4. 在点击前加入 500ms-2000ms 的随机延迟。"
</details>

**练习 5：Browser-use 的安全沙箱**
你正在部署一个基于 LLM 的浏览器代理，允许它帮你在 SaaS 后台操作。请写一段 System Prompt，定义它的**行动禁区**。

<details>
<summary>点击查看参考 Prompt</summary>

"你是一个SaaS后台操作助手。你拥有 GUI 操作权限。
**安全协议（最高优先级）**：
1. **只读原则**：除非用户明确指令包含'创建'、'修改'或'删除'，否则严禁点击任何 Save, Delete, Remove, Update 按钮。
2. **PII 保护**：如果你看到包含用户手机号、身份证号的表格，严禁对其截图并输出到日志中，必须进行马赛克处理或跳过。
3. **确认机制**：在执行任何不可逆操作（如删除数据）前，必须先生成一个弹窗截图，并停止执行，等待用户输入'CONFIRM'指令。
4. **范围限制**：严禁点击导航栏中的'Billing'（计费）和'Settings'（设置）模块。"
</details>

**练习 6：CI/CD 中的视频报告集成**
写一个 Makefile 片段，用于在 CI 环境跑完 GUI 测试后，自动收集证据并生成 HTML 报告。
*   *Hint：结合 Playwright 的 reporter 功能。*

<details>
<summary>点击查看参考 Prompt</summary>

"请写一个 `Makefile` 的 `test-ui` 目标。
步骤：
1. 确保 `playwright` 依赖已安装。
2. 运行 `pytest`，参数包括：
   - `--headless`
   - `--video=on` (保留视频)
   - `--screenshot=only-on-failure`
   - `--html=reports/report.html` (生成 HTML 报告)
3. 无论测试成功还是失败（忽略 exit code），都要把 `test-results/` 文件夹和 `reports/` 文件夹打包成 `artifacts.tar.gz`，方便 CI 归档。"
</details>

---

## 14.9 常见陷阱与错误 (Gotchas)

| 现象 | 原因 | 调试/解决方案 |
| :--- | :--- | :--- |
| **Docker 中崩溃 (Crash)** | 默认 `/dev/shm` (共享内存) 太小，Chrome 极其消耗内存。 | 启动 Docker 时必须加 `--shm-size=1gb` 或 `--shm-size=2gb`。 |
| **截图中文变方块** | 容器内缺少中文字体文件。 | Dockerfile 中安装 `fonts-noto-cjk` 或 `ttf-wqy-zenhei`。 |
| **元素不可点击 (Intercepted)** | 元素被 Cookie 弹窗、通知横幅遮挡。 | 指令中增加“先检测并关闭遮挡层”的逻辑；或使用 JS 强制点击 `page.evaluate("el.click()")`。 |
| **SPA 页面空白** | 页面骨架屏已加载，但数据还没回来就截图了。 | 不要只等待 Network Idle，要显式等待**业务元素**（如列表项、特定文本）出现。 |
| **选择器失效** | 网站使用了 Styled Components 或动态类名 (如 `class="css-1a2b3c"`)。 | **不要用 CSS 类名定位**。改用文本定位 (`text="Submit"`) 或 ARIA 角色定位 (`role="button"`), 这样更稳健。 |
| **本地能跑，CI 挂** | CI 机器性能差，超时时间不够。 | 全局增加 Timeout 设置（如从 30s 增加到 60s）；使用 Docker 确保环境一致。 |
