以如何高效使用 openai codex/gemini-cli/claude-code 为主题（特别是如何写人类的指令），写中文 markdown。
包含以下内容（再想一些）
1) 背景：高效的命令行（linux/macos）工作习惯。unix 命令行哲学，各种 terminal，tmux, 剪贴板, vim, zsh 等, 再想一些
2) openai codex/gemini-cli/claude-code 异同
3) 提高可复现性：conda/docker/pip/uv 等, 再想一些
4) 计算天梯：cpu -> cuda/mps -> 单机多卡 -> 多机多卡，存储（tmpfs, local ssd, nas, cpfs）
5) 脚本化与 Makefile
6) 提示词管理，claude skills 等
7) mcp 与能力封装
8) 与 GUI 程序互动: puppeteer, selenium, browser-use
9) 如何将运行结果存为人类易读的报告（声音/图/动图/视频，html（standalone and not）, pdf 等）
10) 再想一些

文件组织是 index.md + chapter1.md + ...
--
```markdown
# 高效使用 OpenAI Codex / Gemini CLI / Claude Code：从“人类指令”到可复现工程

> 目标读者：日常在 Linux/macOS 终端里写代码、跑实验、做数据/ML/系统的工程师。  
> 目标：把 AI 终端代理变成“可控、可复现、可协作”的生产力工具——尤其掌握**如何写人类的指令**（可执行、可验证、可回滚）。

---

## 目录与文件组织

本书采用多文件结构：

- `index.md`（本文件）：全书导航、章节结构、阅读路径
- `chapter01.md` … `chapter15.md`：正文
- `appendix-*.md`：附录（cheatsheet、模板、示例库）

**建议命名规范**

- 章节文件：`chapter01-cli-habits.md` 这种“编号 + 主题”的方式
- 代码与模板：`snippets/`、`templates/`
- 示例项目：`examples/`（每个示例含可跑脚本、README、锁文件、输出报告）

---

## 建议阅读路径（按需求）

- **立刻上手写好指令**：第 3 章 → 第 6/7 章 → 第 10 章  
- **做实验/训练/评测并保证可复现**：第 4 章 → 第 5 章 → 第 12 章 → 第 10 章  
- **把 AI 接入工具链（MCP/封装能力）**：第 8 章 → 第 11 章  
- **需要自动化 GUI/网页操作**：第 9 章 → 第 10 章（报告沉淀）

---

## Chapter 列表（含详细 Section 结构）

### [Chapter 01] 终端与 Unix 工作习惯：让“人类指令”天然更清晰
> 终端不是黑框，是你的操作系统 API；AI 代理最吃“结构化输入”。本章把终端习惯升级为“可被 AI 放大”的习惯。

**01.1 Unix 哲学与可组合性**
- 小工具做好一件事：`stdin/stdout/stderr`、exit code、可管道化
- `xargs`/`parallel`/`tee`：并行与日志留痕
- 文本即接口：TSV/CSV/JSON/YAML 的取舍与边界

**01.2 Shell 与交互效率（zsh/bash/fish）**
- prompt 设计（git 状态、耗时、错误码）
- history 策略：可搜索、可复用、可审计
- alias/function 什么时候该用，什么时候该写脚本

**01.3 终端复用：tmux / iTerm2 / WezTerm / Kitty**
- session/workspace 的组织方式
- pane/window 的信息密度管理
- “一个命令跑一周”的断线与恢复

**01.4 编辑器与文本处理（vim/neovim）**
- 宏、寄存器、批量编辑：把“人类意图”翻译为“可重复操作”
- ripgrep + quickfix：把探索变成可追踪的路径

**01.5 剪贴板、截图、录屏：把上下文喂给模型**
- 剪贴板工具（pbcopy/pbpaste、wl-copy、xclip）最佳实践
- 截图与标注：用最少噪声提供最高信号
- 终端录屏与可复现演示

**01.6 日志与可观测性习惯**
- 统一日志格式、时间戳、trace id
- 结构化日志 vs 人类可读日志的分层

---

### [Chapter 02] OpenAI Codex / Gemini CLI / Claude Code：能力边界与使用场景对照
> 三者都是“终端代理”，但交互范式、扩展方式、与工程化落点不同。本章给你一个可操作的对照框架。

**02.1 三者的共同点：终端内的 Agent Loop**
- 读文件 / 写文件 / 跑命令 / 调用工具
- 任务分解：plan → act → observe → iterate

**02.2 OpenAI Codex（CLI）特点**
- 交互式 TUI、支持脚本化 `exec`、可切换模型/推理控制等（以官方 CLI 文档为准）:contentReference[oaicite:0]{index=0}
- “审批/授权模式”与风险控制（何时允许写文件/跑命令）:contentReference[oaicite:1]{index=1}
- 适合：代码库内重构、可脚本化流水线、与 MCP 工具生态结合:contentReference[oaicite:2]{index=2}

**02.3 Gemini CLI 特点**
- 开源、终端优先、可执行命令/编辑文件/网页搜索，强调本地环境集成:contentReference[oaicite:3]{index=3}
- ReAct 循环 + 内置工具 + 可接本地/远端 MCP Server 的定位:contentReference[oaicite:4]{index=4}
- 适合：偏运维/SRE/云端操作、需要快速“读-改-跑-搜”闭环:contentReference[oaicite:5]{index=5}

**02.4 Claude Code 特点**
- 终端里的 agentic coding，强调 Unix 可组合与脚本化管道（官方实践文章/文档）:contentReference[oaicite:6]{index=6}
- CLAUDE.md / 项目级指令风格与长期记忆替代（以官方最佳实践为准）:contentReference[oaicite:7]{index=7}
- 适合：用“约定+模板”把团队的工程风格固化进代理行为

**02.5 选择策略：按任务类型选工具（不是按“谁更强”）**
- 快速探索 / 复杂改造 / 批量自动化 / 需要审计合规
- “单次任务”与“长期维护任务”的不同指令结构

**02.6 互操作与抽象：把差异藏在脚本/约定里**
- 统一入口：`make ai-*` / `./tools/agent.sh`
- 统一输出：diff、patch、报告、日志、产物目录结构

---

### [Chapter 03] 如何写“人类指令”：把自然语言变成可执行规格
> 核心章：你写的不是“聊天”，而是**可验证的任务说明书**。

**03.1 指令的四要素：目标 / 约束 / 证据 / 交付物**
- 目标：一句话定义“完成态”
- 约束：不允许做什么、必须遵守什么（风格、性能、依赖、兼容性）
- 证据：如何验收（命令、测试、指标、截图、日志）
- 交付物：diff、文件路径、报告、命令清单

**03.2 任务拆解模板（可复制）**
- 先扫描 → 再提计划 → 小步执行 → 每步可回滚
- “停下来问我”与“默认继续”的边界

**03.3 让模型少走弯路的输入结构**
- 背景最小化：只给必要上下文
- 例子优先：给一个“理想输出”的样例
- 明确范围：哪些目录可改、哪些不可碰

**03.4 典型指令模式库**
- 代码重构（带回归测试）
- 性能优化（带基准与对比）
- 故障排查（带日志采集与假设检验）
- 文档生成（带信息来源与目录结构）

**03.5 反模式：最常见的 20 个坑**
- 目标模糊、约束缺失、验收不可执行
- 把“希望”当“需求”，把“结果”当“过程”

---

### [Chapter 04] 提高可复现性：环境、依赖、数据与随机性
> AI 帮你生成的东西，要能在 CI、他人机器、未来的你那里复现。

**04.1 环境分层：OS → Runtime → Python/Node → 系统依赖**
- 什么时候用 conda，什么时候用 venv/pip/uv
- 锁文件：`requirements.txt` vs `poetry.lock` vs `uv.lock`

**04.2 容器化：Docker/Devcontainer/Compose**
- GPU 场景：CUDA base image 的选择与驱动兼容
- 数据卷、缓存卷、权限与 UID/GID

**04.3 数据与实验可复现**
- 数据版本化：manifest、hash、元数据
- 随机性：seed、determinism、算子差异

**04.4 可复现的“运行说明书”**
- 一键：`make setup && make test && make report`
- 最小可运行示例（MRE）与回归用例

---

### [Chapter 05] 计算天梯与存储：从 CPU 到多机多卡的工程现实
**05.1 计算层级地图**
- CPU（向量化、并行、NUMA）
- CUDA / MPS（显存、kernel、混合精度）
- 单机多卡（DDP、通信、拓扑）
- 多机多卡（网络、调度、容错）

**05.2 存储层级与代价模型**
- tmpfs / RAM disk：极致速度与易失性
- 本地 SSD：缓存、scratch、IO pattern
- NAS：共享与并发瓶颈
- 并行文件系统（如 CPFS 一类）：吞吐、元数据、作业隔离

**05.3 把这些信息写进指令**
- 资源约束：GPU 型号/数量、显存预算、磁盘预算
- 产物目录：scratch vs persistent 的约定

---

### [Chapter 06] 脚本化与 Makefile：把“对话”固化成流水线
**06.1 为什么要 Makefile（或 just/taskfile）**
- 依赖图、增量构建、默认目标
- 可读性 vs 灵活性

**06.2 常见目标设计**
- `make fmt/lint/test/bench/report`
- `make data-download/data-validate`
- `make docker-build/docker-run`

**06.3 让 AI 生成脚本但不生成事故**
- 每个脚本先 dry-run
- 统一日志、错误处理、set -euo pipefail

**06.4 与 CI/CD 集成**
- PR 触发：自动报告、自动基准、自动生成变更摘要

---

### [Chapter 07] 提示词与项目指令管理：CLAUDE.md、skills、模板库
> 把“好指令”变成资产，而不是一次性消耗品。

**07.1 项目级指令文件：让代理理解你的仓库习惯**
- 约定：目录结构、命名、测试、提交规范
- 参考：Claude Code 对项目指令文件的最佳实践思路:contentReference[oaicite:8]{index=8}

**07.2 提示词版本化**
- prompts/ 目录：按任务类型分类
- 变更记录：为什么改、改了什么、效果如何

**07.3 skills 的组织方式（“可组合能力块”）**
- 输入：上下文最小化
- 输出：稳定格式（JSON/Markdown/patch）

**07.4 Prompt lint：如何审查一条指令**
- 可执行性、可验证性、安全性、可迁移性

---

### [Chapter 08] MCP 与能力封装：把工具接进代理，把代理接进系统
**08.1 MCP 是什么：为何它像“AI 的 USB-C”**
- MCP 作为连接模型与外部数据源/工具的开放协议:contentReference[oaicite:9]{index=9}

**08.2 MCP 架构与通信**
- client/server、stdio/http(sse) 等模式（以规范为准）:contentReference[oaicite:10]{index=10}
- 工具发现、权限、鉴权、审计

**08.3 能力封装原则**
- 稳定接口：输入/输出 schema
- 可观测：日志、指标、trace
- 失败语义：可重试 vs 不可重试

**08.4 安全与提示注入防护（MCP 场景）**
- 最小权限、allowlist、读写隔离
- 数据源不可信时的“指令降权”

---

### [Chapter 09] 与 GUI 程序互动：Puppeteer / Selenium / browser-use
**09.1 什么时候需要 GUI 自动化**
- 网页后台、无 API 系统、下载/上传/点击流

**09.2 Puppeteer（Node）**
- 录制/回放、无头模式、网络拦截、截图与 HAR

**09.3 Selenium（多语言）**
- WebDriver、稳定性、等待策略、容器化运行

**09.4 browser-use 一类的“高层浏览器代理”**
- 适合探索性任务，但要把“验收证据”写清楚（截图/DOM/日志）

**09.5 把 GUI 自动化纳入可复现**
- 固定 viewport、固定时区、固定账号态（或 mock）
- 输出工件：截图、录屏、步骤日志

---

### [Chapter 10] 把运行结果变成“人类易读的报告”：HTML / PDF / 图 / 动图 / 视频
**10.1 产物分层：原始日志 vs 可读总结**
- logs/、artifacts/、reports/ 目录约定
- 元信息：环境、commit、参数、数据版本

**10.2 图与表**
- matplotlib/plotly
- 指标卡片、对比表、置信区间

**10.3 动图/视频/声音**
- demo 录制：帧率、分辨率、压缩与可分享性
- 语音摘要：适合长跑实验的“播报式”汇总

**10.4 HTML 报告**
- standalone（单文件）vs non-standalone（带资源目录）
- 可折叠、可检索、可嵌入图表

**10.5 PDF 报告**
- 从 Markdown/HTML 生成
- 字体、分页、目录、可复制性

---

### [Chapter 11] 安全、权限与成本控制：让代理可用在真实工程里
**11.1 权限模型：读/写/执行/网络**
- 审批模式与默认拒绝策略
- secrets 管理：dotenv、keychain、vault

**11.2 提示注入与供应链风险**
- 外部文本/网页/日志作为输入时的隔离策略
- 依赖与脚本的安全审查

**11.3 成本与限额**
- 预算：token、运行时间、GPU 小时
- 缓存：本地 cache、远端 cache、内容寻址

---

### [Chapter 12] 评测与调试：把“感觉更好”变成“指标更好”
**12.1 最小可用评测（MVE）**
- 一条命令跑完：baseline vs new
- 固定数据切片与随机种子

**12.2 Debug 工作流**
- 复现脚本 → 定位 → 最小修复 → 回归
- 让 AI 输出“假设-证据-结论”三段式

**12.3 质量门禁**
- lint/test/bench 的阈值
- 性能回退检测与自动回滚

---

### [Chapter 13] 团队协作：规范化输出、PR 机器人化、知识沉淀
**13.1 PR 协作范式**
- 让代理生成：PR 描述、变更摘要、风险点、测试证据
- Code review checklist

**13.2 文档与决策记录（ADR）**
- 为什么这么做（动机）、替代方案、风险
- 与报告系统联动

**13.3 教会团队写同一种“人类指令”**
- 模板统一、示例库、内部训练题

---

### [Chapter 14] 端到端案例：从需求到交付的完整“指令→流水线→报告”
- 案例 A：修 bug（含回归测试与报告）
- 案例 B：性能优化（含基准、对比图、结论）
- 案例 C：批量数据处理（含可复现环境与产物归档）
- 案例 D：网页自动化抓取与审计（含截图/录屏与失败重试）

---

### [Chapter 15] Cheatsheet 与模板（可直接复制）
- 指令模板：重构/排查/评测/写文档/做报告
- Makefile 模板：Python/Node/混合项目
- 目录结构模板：实验项目/服务项目/数据项目
- MCP server/client 最小示例与安全清单

---

## 术语表与约定（全书通用）

- **指令（Instruction）**：你写给代理的任务规格（不是聊天）
- **证据（Evidence）**：可执行的验收方式（命令/测试/指标/截图/日志）
- **交付物（Deliverable）**：文件、diff、报告、脚本、PR 等可交接产物
- **可复现（Reproducible）**：换机器/换人/隔一段时间仍能得到同等结果

---

--------------
现在改写提升以上 index.md。要有详细的 chapter 列表，和每 chapter 的详细 section 列表。

