# GitHub 项目与 Skills 雷达 · 2026-12-25

采集时间：2026-12-25T09:03:08+08:00。已核对说明，未安装或运行。

## 精选仓库累计 Star 排名

| 排名 | 仓库 | Star | 做了什么 |
| --- | --- | ---: | --- |
| 1 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,988 | 带记忆、工具调用和技能机制的通用 Agent。 |
| 2 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | 215,424 | 把不同应用串成流程的可视化自动化平台，支持 AI 步骤和代码。 |
| 3 | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 204,267 | 将 PDF、PPT、Word、Excel 等材料转换为便于检索和分析的 Markdown。 |
| 4 | [langgenius/dify](https://github.com/langgenius/dify) | 163,672 | 搭建 AI 应用、知识库检索和 Agent 工作流的平台。 |
| 5 | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 149,282 | 汇集 AI Agent、技能与检索增强应用的示例代码。 |
| 6 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 138,021 | 手绘风格白板，可画流程图、概念图并导出 PNG、SVG 或可继续编辑的文件。 |
| 7 | [browser-use/browser-use](https://github.com/browser-use/browser-use) | 124,284 | 让 AI 通过代码操作浏览器，完成网页上的多步任务。 |
| 8 | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | 84,050 | 面向初学者的 AI Agent 课程与代码示例。 |
| 9 | [astral-sh/ruff](https://github.com/astral-sh/ruff) | 52,129 | 检查 Python 代码中的常见问题并统一排版，规则可写入 pyproject.toml。 |
| 10 | [streamlit/streamlit](https://github.com/streamlit/streamlit) | 46,959 | 用 Python 脚本制作交互数据网页，可组合图表、输入控件和分析结果。 |
| 11 | [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,754 | 编排带状态的 Agent 流程，支持持久化、失败恢复和人工介入。 |
| 12 | [langfuse/langfuse](https://github.com/langfuse/langfuse) | 39,025 | 记录 Agent 的模型调用与执行轨迹，支持成本观察、数据集实验和评测。 |
| 13 | [louis-e/arnis](https://github.com/louis-e/arnis) | 19,170 | 用 OpenStreetMap 和高程数据生成 Minecraft 世界，重建街道、建筑与地形。 |
| 14 | [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | 15,035 | Python 测试框架，支持用简单断言编写测试，并复用测试准备步骤。 |
| 15 | [Quarto-dev/quarto-cli](https://github.com/Quarto-dev/quarto-cli) | 6,299 | 基于 Pandoc 的技术出版工具，可将 Markdown 与代码、分析结果一起发布成文档、网站或书籍。 |
| 16 | [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | 3,978 | 将 Markdown 课件转为网页、PDF 或 PowerPoint。 |
| 17 | [langchain-ai/openevals](https://github.com/langchain-ai/openevals) | 1,276 | 为 LLM 应用提供可复用的评估器，支持 Python 和 TypeScript。 |

## Skills 推荐顺序

| 推荐顺序 | Skill | 做了什么 | 使用条件 |
| --- | --- | --- | --- |
| 1 | [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) | 先复现、收集证据、找出根因，再修复问题。 | 较强的流程约束，小问题可按任务范围使用。 |
| 2 | [verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) | 要求完成声明附带最新验证证据。 | 可能增加检查步骤；须选择与改动相称的验证。 |
| 3 | [gh-fix-ci](https://github.com/openai/skills/blob/main/skills/.curated/gh-fix-ci/SKILL.md) | 读取 GitHub Actions 失败日志，定位 PR 自动检查失败。 | 需要 gh 登录及仓库访问；技能包含确认修复方案的步骤。 原来源仓库已声明弃用，官方指向 openai/plugins；此条保留历史用途，新版路径和迁移兼容性未核验。 |
| 4 | [gh-address-comments](https://github.com/openai/skills/blob/main/skills/.curated/gh-address-comments/SKILL.md) | 整理 PR 的审阅意见并处理选定评论。 | 需要 gh 登录；技能会询问要处理哪些意见。 原来源仓库已声明弃用，官方指向 openai/plugins；此条保留历史用途，新版路径和迁移兼容性未核验。 |
| 5 | [jupyter-notebook](https://github.com/openai/skills/blob/main/skills/.curated/jupyter-notebook/SKILL.md) | 通过模板生成和整理可复现的实验或教学笔记本。 | 运行需要 Python/Jupyter 依赖；必须区分已执行和仅生成。 原来源仓库已声明弃用，官方指向 openai/plugins；此条保留历史用途，新版路径和迁移兼容性未核验。 |
| 6 | [playwright](https://github.com/openai/skills/blob/main/skills/.curated/playwright/SKILL.md) | 通过浏览器快照、导航和截图执行网页操作。 | 依赖 Node/npm 和浏览器；当前脚本使用 shell wrapper，Windows 适配需验证。 原来源仓库已声明弃用，官方指向 openai/plugins；此条保留历史用途，新版路径和迁移兼容性未核验。 |
| 7 | [mcp-builder](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md) | 指导构建 MCP 服务，让模型以工具方式访问外部系统。 | 需要编程和 SDK 环境；迁移到 Codex 时应核对宿主特有工具。 |
| 8 | [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | 根据项目主题设计网页。先规划配色、字体和布局，再制作并检查画面。 | Apache-2.0。需要能修改网页的编程助手；模型调用可能收费。需实际检查手机适配、键盘操作和最终画面。本轮未安装或验证效果。 |
| 9 | [huashu-design](https://github.com/alchaincyf/huashu-design/blob/master/SKILL.md) | 用 HTML 设计幻灯片、原型和信息图，提供可编辑 PPTX 导出流程。 | 技能强制先给多个设计方向，会增加交互；完整依赖配套素材和脚本，需检查中文字体与 PPTX 导出保真度。MIT；模型调用可能收费。 |
| 10 | [presenton](https://github.com/presenton/skills/blob/main/skills/presenton/SKILL.md) | 通过 Presenton 的在线 API 生成可编辑 PPTX，也可导出 PDF 和 PNG。 | 需要兼容的 Agent、Python 辅助脚本和网络。流程可能上传用户提供的图片，并生成可分享预览链接。仓库为 Apache-2.0，服务额度和费用未核实。 |
| 11 | [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) | 根据随技能附带的网页规范检查界面代码，给出具体文件与行号的修改意见。 | 需可读的页面源码和完整的 references/command.md 规则文件。规则有固定上游版本，需关注更新。仓库许可证元数据未明确，目标文件授权需进一步核实。本轮未安装或实际审阅页面。 |
| 12 | [socratic-tutor](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) | 通过诊断、一题一答、技能进度图与间隔复习组织持续学习。 | MIT。需要支持技能的 Agent 或将说明用于聊天。以持续问答为主，需要学习者投入时间；模型自评的熟练度需用独立练习检验。本轮未安装或验证教学效果。 |
| 13 | [papercraft](https://github.com/xikhar/papercraft/blob/main/skills/papercraft/SKILL.md) | 指导用浏览器代码制作立体纸艺风格的小游戏、互动场景、网页与动画，可导出静帧和视频。 | MIT。模板使用现代浏览器与 three.js CDN；脚本需 Python、numpy 和 Pillow，录制还需 Playwright/Chrome，视频需 ffmpeg。图像生成可选，模型或生图服务可能收费。不生成实体折纸教程或可打印纸模；其他引擎的移植说明未实测。 |
| 14 | [visualize-studio](https://github.com/Aaryan1524/Visualize/blob/main/SKILL.md) | 把机器结构或算法过程做成可交互的讲解网页，支持分步演示与语音。 | MIT。需 Node.js 24+ 与 Chrome/Chromium，首次语音合成需下载约 90 MB 模型。流程要求建模测试及两路独立审阅，耗时和模型费用待测。偏桌面端；不能将动画或自动审阅视为物理正确性证明。与其他同名技能需区分来源。 |
| 15 | [pixelcore](https://github.com/xikhar/pixelcore/blob/main/skills/pixelcore/SKILL.md) | 用代码制作有灯光和分层效果的像素游戏、动画、角色与界面，可打包成单文件网页。 | MIT。浏览器需支持 WebGL2；脚本需 Node.js 22+ 与 Chrome/Chromium，视频和动图导出需 ffmpeg。不依赖生图服务，模型调用可能收费。技能默认规划静帧约 45 分钟、小型游戏或动画约 90 分钟，实际耗时未测；这些是流程预算，不是效果承诺。 |
| 16 | [blender-anything](https://github.com/TiElixir/blender-anything/blob/main/skills/blender-anything/SKILL.md) | 从手机视频重建可编辑的三维场景，匹配拍摄路线和灯光，并标明测量、估计与猜测。 | MIT。需 Blender 5、Python 3.10+、ffmpeg，以及 numpy、scipy、Pillow。建议提供一个已知尺寸。模型会看到所选视频帧，服务费用与隐私条款需另查。作者仅试过 Claude Code；Codex 适配未验证。细致场景可能耗时一小时以上。树木、水面、镜面和未拍到部分有明显限制，作者精度数据不代表本次实测。 |

## 排名说明

所选样本按 GitHub REST API 累计 stargazers_count 降序

按排错、验证、开源协作、实验与展示用途人工推荐；不是客观质量排行

仅统计技能所在仓库的 Star，不视为单个 Skill 的 Star

两期累计关注数快照相隔约 23.8 小时，上期为 2026-12-24T09:17:45+08:00。本轮未采用每日趋势榜数据。

本轮重读 OpenAI 新旧来源说明、Anthropic 技能说明和完成前验证技能。另读 paywall-expert 的元数据、说明和技能文件，暂未收录。其余功能沿用此前核对结果，未安装或运行推荐项。
