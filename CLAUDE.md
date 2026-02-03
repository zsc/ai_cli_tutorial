（交流可以用英文，所有文档中文）

## 项目背景
以如何高效使用 openai codex/gemini-cli/claude-code 为主题（特别是如何写人类的指令），写中文 markdown。 包含以下内容（再想一些） 1) 背景：高效的命令行（linux/macos）工作习惯。unix 命令行哲学，各种 terminal，tmux, 剪贴板, vim, zsh 等, 再想一些 2) openai codex/gemini-cli/claude-code 异同 3) 提高可复现性：conda/docker/pip/uv 等, 再想一些 4) 计算天梯：cpu -> cuda/mps -> 单机多卡 -> 多机多卡，存储（tmpfs, local ssd, nas, cpfs） 5) 脚本化与 Makefile 6) 提示词管理，claude skills 等 7) mcp 与能力封装 8) 与 GUI 程序互动: puppeteer, selenium, browser-use 9) 如何将运行结果存为人类易读的报告（声音/图/动图/视频，html（standalone and not）, pdf 等） 10) 再想一些

文件组织是 index.md + chapter1.md + ...
不写代码。
提供 rule-of-thumb。

## 章节结构要求
每个章节应包含：
1. **开篇段落**：简要介绍本章内容和学习目标
2. **文字论述**：以文字论述为主，适当配上ASCII 图说明。
3. **本章小结**：总结关键概念和公式
4. **练习题**：
   - 每章包含6-8道练习题
   - 50%基础题（帮助熟悉材料）
   - 50%挑战题（包括开放性思考题）
   - 每题提供提示（Hint）
   - 答案默认折叠，不包含代码
5. **常见陷阱与错误** (Gotchas)：每章包含该主题的常见错误和调试技巧
