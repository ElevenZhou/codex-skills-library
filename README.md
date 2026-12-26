# Codex Skills Library

集中管理、版本化和共享个人/团队 AI 技能（skills）。同一套技能在本机的 Claude Code、Codex、WorkBuddy、Trae CN、OpenCode 中通用，适合多设备同步，也适合同事之间复用成熟工作流。

## 30 秒上手

直接对 AI 说中文别名或任务，不用记技能名：

| 你说 | 谁来做 |
| --- | --- |
| "老大，帮我做个产品介绍 PPT" | 老大 `auto-loop`：总调度，按技能表派给 PPT 技能并验收 |
| "小二，看看这个项目值不值得做" | 小二 `project-inception-analysis-cockpit`：立项调研 |
| "三哥，继续推进项目" | 老三 `project-employee-agents`：项目团队推进 |
| "小五看下这份合同" | 小五 `xiaowu-contract-review`：合同审阅 |
| "画一张网站首图" | `local-image-generator`：gpt-image-2.5 高画质出图 |
| "这个用 Gemini / GPT-6 / seedance 跑一下" | `llm-model-registry`：从本地大模型注册表选模型和渠道 |

完整别名见下文「别名与总调度」；更多写法见 [`docs/usage-examples.md`](docs/usage-examples.md)。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [`docs/usage-examples.md`](docs/usage-examples.md) | 调用案例：一句话、带上下文、组合调用、会停下来问你的情况 |
| [`docs/install-prompt.md`](docs/install-prompt.md) | 给本机各 AI 的安装提示词和技能目录路径 |
| [`skills/auto-loop/references/skill-registry.md`](skills/auto-loop/references/skill-registry.md) | 老大的技能表：能调用哪些技能、别名、组合 |
| [`third-party-skills/INDEX.md`](third-party-skills/INDEX.md) | 第三方技能镜像清单（88 个，本机备份，无 LICENSE，不随技能目录安装） |
| [`skills/rebuild-workflow/docs/`](skills/rebuild-workflow/docs/) | 逆向重建 SOP、架构图和项目案例 |

仓库地址：

```text
https://github.com/ElevenZhou/codex-skills-library
```

## 适合怎么用

- **个人多设备同步**：一台机器沉淀技能，其他设备 clone 后一键安装。
- **团队共享能力**：把稳定的工作流、工具说明、QA 标准沉淀成 skill，同事按需安装。
- **版本管理**：每次升级技能都有 Git 记录，可以回退、对比、协作。
- **标准化交付**：让 PPT、调研、开发、自动化等重复工作有统一执行规范。

建议保持仓库为 **Private**，避免误传内部方法、客户资料或敏感提示词。

## 快速安装

克隆仓库：

```bash
git clone https://github.com/ElevenZhou/codex-skills-library.git
cd codex-skills-library
```

安装全部技能：

```bash
./scripts/install-skills.sh
```

只安装指定技能：

```bash
./scripts/install-skills.sh auto-loop deck-studio-loop
```

默认安装到：

```text
${CODEX_HOME:-$HOME/.codex}/skills
```

安装后重新打开 Codex / 新开线程，让技能列表刷新。

> `install-skills.sh` 和 `pull-from-local-codex.sh` 依赖 `rsync`。本机 Windows 的 Git Bash 没有 `rsync`，在 Windows 上请按「在本机各 AI 中安装」一节复制目录，或把提示词发给对应 AI 让它自己装。

## 版本对齐

每个技能的 `SKILL.md` 标题下都有 `Skill version` 标记，README 的技能目录也同步记录同一版本号。不同设备安装或同步后，可以直接对比这两个位置确认技能版本是否一致。

当前技能库基线版本：`v1.0`（2026.10.17，十席位技能）；其余技能各自保留自己的版本号。2026-11-12 起新增：逆向重建 `rebuild-*`（`rebuild-workflow` v1.5.0）、游戏开发四件套、`frontend-design-review`，版本均写在技能目录表中。

## 技能目录

共 61 个技能（另有 1 个量化技能合集目录 `ai量化技能库`），按用途分 12 类。★ 表示该类首选；同类技能有重叠时，表下的「怎么选」说明分工。

### 1. 自动驾驶与项目管理

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `auto-loop`（老大） | `v1.0` | 自动驾驶舱 / 总调度，按内置技能表调用其他技能（见 `references/skill-registry.md`）。复杂目标的全自动规划、执行、验证、优化，覆盖 PPT、PDF/文档、调研、网站/App、代码工程、量化交易等。**全员推荐。** | `老大`、`大哥`、`Use $auto-loop 自动驾驶舱模式...`、`全自动`、`强制执行`、`循环优化` |
| `project-inception-analysis-cockpit`（老二） | `v1.0` | 立项分析驾驶舱：动态裁剪市场、竞品、开源、用户、技术、财务等研究模块，十角色评审加权评分，给出立项/有条件立项/先验证/暂缓/否决结论和四阶段推行计划。 | `小二`、`老二`、`二哥`、`Use $project-inception-analysis-cockpit 分析这个项目值不值得做...` |
| `project-employee-agents`（老三） | `v1.0` | 虚拟项目团队：自动调度 CEO、COO、产品、市场、设计、技术、测试、客户、投放、财务等 15 个岗位，按 12 个生命周期阶段产出可验收管理成果。 | `小三`、`老三`、`三哥`、`三神`、`启动项目员工团队...`、`项目员工开工...`、`继续推进项目...` |
| `project-ops-standards` | `2026.07.24` | 创建、审计或改进软件项目的项目管理与运营文档。 | `Use $project-ops-standards 检查项目文档...` |
| `project-governance` | `2026.10.28` | 统一项目骨架、里程碑文档和可追溯 Git checkpoint。 | `Use $project-governance 规范这个项目...` |

怎么选：老大总调度；**该不该做**找老二（一次性立项报告）；**决定做了之后持续推进**找老三（立项前需要深度分析时，老三会转交老二）；只需要补齐项目文档用 `project-ops-standards`；不属于以上的复杂交付用 `auto-loop`。

### 2. Agent 与工具开发

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `production-agent-architecture` | `2026.07.25` | 设计生产级 AI agent 架构，覆盖 loop、工具、上下文、记忆、权限、观测、评估和发布。 | `Use $production-agent-architecture 设计一个 agent...` |
| `agent-scaffolder` | `2026.07.25` | 从 Agent Build Spec 生成可运行 Python agent 项目，包含 controller loop、工具桩、状态、权限和观测。 | `Use $agent-scaffolder 基于这份 spec 生成 agent 项目...` |
| ★ `cli-creator` | `2026.07.25` | 从 API 文档、OpenAPI、curl、SDK、本地脚本创建可复用 CLI，并配套 skill。 | `Use $cli-creator 基于这个 API 创建 CLI...` |

怎么选：先用 `production-agent-architecture` 出设计，再用 `agent-scaffolder` 生成代码。

### 3. 前端设计与浏览器

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `advanced-frontend-design` | `2026.11.12` | 生产级前端设计与实现，落地高辨识度界面、复杂状态和浏览器验证；自带 UI 词汇表、动效、状态/无障碍、中文产品界面参考和 `verify_frontend.py` 检查脚本。 | `Use $advanced-frontend-design 做一个前端页面...` |
| `frontend-design-lab` | `2026.11.12` | 多方案设计实验室：固定产品约束下产出并对比多个视觉方向，再选定精修。 | `Use $frontend-design-lab 做几个前端风格方案...` |
| ★ `design-pitch` | `2026.11.13` | 设计比稿：用真实数据和同一套交互，并行做 3 个互斥的高水准视觉方向（默认多色彩、高饱和、梦幻、科技动感、带动效），真实浏览器验收 + 每版改一轮 + 并排对照台 + 按使用场景推荐；附风格提示词、方向库、验收脚本和模板。 | `比稿：给 XX 出 3 个方向`、`设计比稿`、`出三版` |
| `frontend-design-review` | `2026.11.12` | 前端设计二审：对现成页面/截图/代码做分级评审（P0/P1/P2）、0–5 评分和修复建议，默认不改代码。 | `Use $frontend-design-review 审一下这个页面...`、`看着像 AI 做的` |
| `taste-skill` | `2026.07.25` | 面向 landing page、作品集和 redesign 的反模板化审美工作流，触发名为 `design-taste-frontend`。 | `Use $design-taste-frontend 重设计这个页面...` |
| ★ `playwright` | `2026.07.25` | 命令行驱动真实浏览器：网页操作、截图、表单、UI 流程验证。 | `Use $playwright 自动测试这个页面...` |
| `playwright-interactive` | `2026.07.25` | 持久浏览器/Electron 调试，适合连续 UI QA 和本地 Web/App 调试。 | `Use $playwright-interactive 调试这个本地应用...` |
| `screenshot` | `2026.07.25` | 桌面/系统截图，适合浏览器工具拿不到的窗口、全屏、区域截图。 | `Use $screenshot 截取这个窗口...` |

怎么选：方向已定直接做用 `advanced-frontend-design`；方向未定先比稿用 `design-pitch`（一条龙：并行出三版、浏览器验收、对照台、推荐；方法论来自 `frontend-design-lab`）；落地页/作品集追求审美差异化用 `design-taste-frontend`；做完想挑毛病用 `frontend-design-review`。

### 4. 部署

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `cloudflare-deploy` | `2026.07.24` | 部署应用和基础设施到 Cloudflare Workers、Pages 等平台。 | `Use $cloudflare-deploy 部署...` |
| `vercel-deploy` | `2026.07.24` | 部署应用和网站到 Vercel。 | `Use $vercel-deploy 部署...` |

### 5. 文档、材料与商务

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `deck-studio-loop` | `2026.07.25` | 高质量 PPT、商业计划书、公司/产品介绍、路演材料，强调叙事、视觉差异化、渲染 QA、多角色评审。 | `Use $deck-studio-loop 做一套产品介绍 PPT...` |
| `doc` | `2026.07.24` | 读取、创建、编辑 `.docx`，适合需要格式和版式控制的交付物。 | `Use $doc 编辑这个 Word...` |
| `pdf` | `2026.07.24` | 读取、创建、审阅 PDF，适合需要渲染和版式检查的任务。 | `Use $pdf 看这个 PDF...` |
| `rich-html-docs` | `2026.07.24` | 精美、可分享的单文件 HTML 文档，替代普通 Markdown 说明。 | `Use $rich-html-docs 做一份 HTML 文档...` |
| `xiaowu-contract-review`（老五） | `v1.0` | 合同审阅与修订（Agent 身份"小五"）：业务+法务双视角，七步流程（读审报批改查验），P0/P1/P2 问题对照表 + 对外话术，未经许可不改正文。 | `Use $xiaowu-contract-review 审查这份合同...`、`小五看合同` |
| `domain-brand-finder` | `2026.07.24` | 项目命名、品牌域名策略和域名可用性。 | `Use $domain-brand-finder 给项目起名...` |
| `post-wechat-moments` | `2026.07.24` | 可直接发布的微信朋友圈图文内容。 | `Use $post-wechat-moments 发朋友圈...` |

### 6. 广告投放

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `overseas-ad-autopilot` | `2026.07.24` | 海外广告自动驾驶舱工作区：梳理投放目标、输入、角色分工、QA 和交付检查。 | `Use $overseas-ad-autopilot 规划海外广告自动化...` |
| ★ `meta-ads-analysis` | `2026.07.25` | **只读**分析 Meta/Facebook Ads 账户、campaign、ad set、ad、素材、Pixel 漏斗和异常。 | `Use $meta-ads-analysis 分析 Meta 广告表现...` |
| `meta-ads-control` | `2026.07.25` | 用 meta-ads CLI 检查、导出报表，并在明确授权下暂停或启用投放。 | `Use $meta-ads-control 检查 Meta 广告账户...` |
| `meta-ads-auto-publish` | `2026.07.25` | 通过已有 Chrome 会话发布准备好的 Meta Ads 草稿，并验证提交状态。 | `Use $meta-ads-auto-publish 发布这些广告草稿...` |

怎么选：规划用 `overseas-ad-autopilot`；看数据用 `meta-ads-analysis`（只读，最安全）；要启停投放才用 `meta-ads-control`；发布新广告用 `meta-ads-auto-publish`。

### 7. 图片与视频生成

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `llm-model-registry` | `2026.10.23` | 大模型选型与注册表维护：从 `E:\Dev-2\本地大模型调用` 选模型和端点（主站 / sg01 / n09 Claude / n10 Gemini / n12 GPT），自带 `registry.py`（查模型、实时列表、零成本视频通道探测、注入 key 运行），并负责新增 key/节点、复测和更新清单。出图、Grok 视频之外的所有模型调用都先走它。 | `Use $llm-model-registry 用 Gemini 跑一下...`、`选个模型`、`加一个 key` |
| ★ `local-image-generator` | `2026.10.23` | 唯一的静态出图技能（已合并原 `image-gen` 和 `local-image-generator-1-0`）：调用本地图片工具，模型和渠道由工具 `.env.local` 统一配置，主力为 GPT Image 2.5（`gpt-image-2.5-flare` 日常 / `gpt-image-2.5-sunburst` 精细），也可点名 `grok-imagine-image-2.0`、`nano-banana-2`、`gemini-3.1-flash-image`。适合网页素材、插画、产品图、社交配图。 | `Use $local-image-generator 生成一张图...`、`作图`、`画图` |
| `local-grok-video-generator-2-0` | `2026.10.23` | 通过 sg01 节点生成 Grok Imagine 视频（`grok-imagine-video` / `grok-imagine-video-1.5`），支持 `--task` 续接已提交任务。 | `Use $local-grok-video-generator-2-0 生成视频...` |
| `video-channel-onboarding` | `2026.07.25` | 新视频生成渠道接入：资料归档、适配、部署、冒烟测试、文档和交接。 | `Use $video-channel-onboarding 接入这个视频渠道...` |
| `video-compute-reconciliation` | `2026.10.12` | 视频双站（Flaios-Video / VideoAi-New）与渠道账单的只读对账：锁定渠道范围和金额口径（原价 vs 折后），用只读 SQL 导出，脚本输出四组汇总、逐日对照、毛利和差异清单；差距低于 1% 时不做逐笔核对，否则按上游任务 ID 逐笔匹配。已有智算谷基线。 | `Use $video-compute-reconciliation 对一下智算谷 9 月账单`、`视频对账` |

### 8. 个人工作台、知识与邮件

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `personal-workbench` | `2026.07.24` | 更新、审查、总结或补充个人 workbench 状态。 | `Use $personal-workbench 更新工作台...` |
| `submit-results-to-workbench` | `2026.07.24` | 将已完成项目成果提交到个人 workbench / FlaiOS 枢纽仓库。 | `Use $submit-results-to-workbench 提交成果...` |
| `flaios-content-submit` | `2026.07.24` | 将网站、工具、项目、Agent、Skill、workflow 或个人记忆提交到 FlaiOS。 | `Use $flaios-content-submit 提交...` |
| `obsidian-memory` | `2026.07.25` | 从对话、日志、项目笔记中提取并维护 Obsidian 长期记忆、项目知识和决策记录。 | `Use $obsidian-memory 整理这段对话到 Obsidian...` |
| `gmail-mail` | `2026.07.24` | 通过 Gmail API 搜索、阅读、草稿、发送、回复、转发邮件。 | `Use $gmail-mail 查一下邮件...` |
| `claude-daily-training` | `2026.07.24` | 通过 Codex 和 Chrome 执行 Claude.ai 每日创作训练。 | `Use $claude-daily-training...`、`Claude 每日训练` |

### 9. 服务器与配置运维

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `seoul-node-onboarding` | `2026.07.24` | 配置新上线的 FRP sub2api 国家节点到 Seoul 服务器。 | `Use $seoul-node-onboarding 配置节点...` |
| `seoul-server-status-check` | `2026.07.24` | 只读检查 Seoul 服务器健康状态并发送飞书通知。 | `Use $seoul-server-status-check 检查首尔服务器...` |
| `ccswitch-config-transfer` | `2026.07.25` | 备份并迁移 CCSwitch / CC-Switch 用户配置，尤其适合同步到 Salt 管理的 CRS 节点。 | `Use $ccswitch-config-transfer 同步 ccswitch 配置到 TS08...` |
| `t0-work-session` | `2026.07.24` | T0-SemiAuto 工作会话交接和 Git 同步。 | `Use $t0-work-session 结束工作...` |

### 10. 十席位专项（老四、老六到老十）

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| `product-tech-quality`（老四） | `v1.0` | 复刻微创新：拆解被验证的对标产品，复刻核心、最多 3 个微创新点；产品技术方案评审；质量门禁与发布门禁。 | `老四，复刻一下 XX`、`老四看看能不能上线` |
| `company-management`（老六） | `v1.0` | 公司管理：主体、证照、合同台账、签章用印、资产、权限、到期提醒和归档。不审条款、不代签。 | `老六，整理一下公司证照`、`老六列一下快到期的` |
| `market-business`（老七） | `v1.0` | 市场商务：渠道、客户、合作、投放统筹；先算单位经济和止损线，小预算验证再放量。 | `老七，这个产品怎么拓客`、`老七评估这个合作` |
| `capital-growth`（老八） | `v1.0` | 金融增值：自有资金的投资判断、仓位、止盈止损和复盘。不代下单、不记账、不碰客户资金。 | `老八，这只票该不该买`、`老八复盘一下持仓` |
| `finance-management`（老九） | `v1.0` | 财务管理：记账、三方逐笔对账、现金流、经营报表、财务控制。全程只读，不调账。 | `老九，对一下这个月的账`、`老九看看现金流` |
| `ops-management`（老十） | `v1.0` | 运维管理：只读巡检、故障分层定位、生产变更（盘点→备份→canary→验证→放量）。写操作需授权。 | `老十，巡检一下服务器`、`老十，接口变慢了` |

怎么选：做什么、做不做找老二；怎么做好、能不能上线找老四；排期推进找老三；上线后稳不稳找老十。钱的事：外部增长找老七，自有资金投资找老八，账和现金流找老九。合同：条款找老五，归档签章找老六。

### 11. 逆向重建（APK / 游戏）

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `rebuild-workflow` | `v1.5.0` | 总控：A0 原包获取 → S0–S7 八阶段 → 重建交付；管权属登记、决策门 D1–D9 和 G-PUBLISH 发布门禁；带项目模板、多项目看板、引擎笔记（Godot / Unity / RN / Cocos / Flutter / 原生等）。 | `逆向重建`、`解包这个 APK`、`Use $rebuild-workflow ...` |
| `rebuild-recon` | `v1.4.0` | S1 侦察 + S2 静态分析：哈希基线、引擎/加固识别（`detect_engine.py`）、九篇基线文档。 | `解包`、`引擎识别`、`APK 分析` |
| `rebuild-asset-recovery` | `v1.3.0` | S3 资源回导：贴图/音频/字体/动画/文案，样品先行，原件不动。 | `资源回导`、`提取素材` |
| `rebuild-product-design` | `v1.3.0` | S4 产品定义：R1/R2/R3 路线、D1–D9 决策门、差异化与微创新。 | `重建方案`、`差异化` |
| `rebuild-dev-milestones` | `v1.1.0` | S5 按 M0–M5 里程碑重写，附开发纪律与进展文档。 | `里程碑开发`、`待优化清单` |
| `rebuild-device-evidence` | `v1.2.0` | 真机采证：ADB 截图/日志/录屏/抽帧，用于校准和验收。 | `真机测试`、`ADB 截图` |
| `rebuild-build-release` | `v1.2.0` | S7 打包交付：Android 导出工具链、签名试玩包、交付清单。 | `打包 APK`、`签名`、`交付工程` |

怎么选：整条链路找 `rebuild-workflow`，它按阶段调度其余六个；只做其中一步（只解包、只回导、只打包）可单独点名。权属、分析范围、正式发布永远由人把关，技能不得放宽。

**上游仓库**：逆向技能的独立发布仓库是 [ElevenZhou/apk-rebuild-skills](https://github.com/ElevenZhou/apk-rebuild-skills)（含 `install/` 安装脚本、`tools/lint_skills.py`、`CHANGELOG.md`、`CONTRIBUTING.md`）。本库 `skills/rebuild-*` 是它的镜像加扩展，快照基线为上游 v1.4.3 工作区（2026-11-12），并额外带 v1.5.0 的引擎笔记和 `detect_engine.py` 扩展。**同步规则**：上游有新版时先合并上游再覆盖本库同名目录；本库新增的内容（`engines/cocos|unity-mono|flutter|native-android.md`、`detect_engine.py` 扩展）要回写到上游，避免两边分叉。

### 12. 游戏开发（原创 / 按 GDD / 重写期）

| 技能 | 版本 | 适合场景 | 推荐触发词 / 用法 |
| --- | --- | --- | --- |
| ★ `game-dev-workflow` | `2026.11.12` | 总控：G0 立项 → G6 上线运营七阶段，每阶段通过/不通过指标；引擎选型矩阵、GDD 一页纸、变现与合规清单。 | `做个小游戏`、`游戏立项`、`软启动` |
| `game-design-economy` | `2026.11.12` | 玩法/数值/经济：核心循环、成长与难度曲线、广告与内购、抽卡概率；带经济模拟、概率计算、难度曲线三个脚本。 | `数值设计`、`抽卡概率`、`经济平衡` |
| `godot-game-dev` | `2026.11.12` | Godot 4 开发实践与竖屏手游启动工程（**启动工程未在编辑器验证**，见其 `validation-status.md`）。 | `Godot`、`GDScript` |
| `game-playtest-qa` | `2026.11.12` | 试玩与质量：冒烟、验收、性能预算、崩溃分诊、埋点规范、软启动指标；带包体预算和埋点校验脚本。 | `试玩`、`埋点`、`包体检查` |

怎么选：从零做游戏用 `game-dev-workflow`，它转交其余三个；逆向分析之后的重做，权属和发布走 `rebuild-workflow`，玩法/数值/测试再叠加这里的技能。

### 第三方技能镜像

`third-party-skills/` 存放本机装的第三方技能（飞书 `lark-*` / `feishu-*`、Remotion、Hyperframes、`ui-ux-pro-max` 等 88 个），以及 2026-12-26 追加的三份谷歌/Chrome 官方资源（`design-md-spec`、`extract-design-md` 为 Apache-2.0，`a11y-debugging` 为 BSD-3-Clause），清单见 [`third-party-skills/INDEX.md`](third-party-skills/INDEX.md)。它们没有随包 LICENSE，**仅作本机备份，不进上面的技能目录，也不受 lint 和安装脚本约束**；使用时按需手动复制到对应 AI 的技能目录。

## 别名与总调度

常用技能可以直接用中文别名点名，说别名和说技能名效果一样：

| 席位 | 别名 | 技能 | 职责 |
| --- | --- | --- | --- |
| 老大 | 小一、大哥、老大哥、大当家、头儿 | `auto-loop` | 总调度：任务分析、协调分工、项目统筹（总控表）、CEO 视角决策、最终验收 |
| 老二 | 小二、二哥、二当家 | `project-inception-analysis-cockpit` | 立项研究：做 / 不做 / 先验证什么 |
| 老三 | 小三、三哥、三神、三当家 | `project-employee-agents` | 项目推进：立项后的计划、执行、上线、运营 |
| 老四 | 小四、四哥、四当家 | `product-tech-quality` | 复刻微创新 + 产品技术方案 + 质量与发布门禁 |
| 老五 | 小五、五哥、五当家 | `xiaowu-contract-review` | 合同法务：审条款、问题对照表、修订 |
| 老六 | 小六、六哥、六当家 | `company-management` | 公司管理：证照、合同台账、签章、资产、到期 |
| 老七 | 小七、七哥、七当家 | `market-business` | 市场商务：渠道、客户、合作、投放 |
| 老八 | 小八、八哥、八当家 | `capital-growth` | 金融增值：自有资金投资判断与复盘 |
| 老九 | 小九、九哥、九当家 | `finance-management` | 财务管理：记账、对账、现金流、报表 |
| 老十 | 小十、十哥、十当家 | `ops-management` | 运维管理：巡检、故障、生产变更 |

调用案例见开头「30 秒上手」；更多写法（带上下文、组合调用、哪些情况会停下来问你）见 [`docs/usage-examples.md`](docs/usage-examples.md)。

### 十席位：全部 v1.0

老大到老十已全部技能化，版本统一为 **v1.0**（2026.10.17）。十个席位共用华强方法：证据先于结论、先只读后变更、最小可逆可验证、边界分清、写下来；每个问题同时用 CEO 视角和专家视角看，冲突并列写出。方法摘要见 [`shared/huaqiang-method.md`](shared/huaqiang-method.md)，每个席位技能的 `references/huaqiang-method.md` 是它的副本。

所有席位只出判断、方案和草稿；花钱、签约、交易、对外发布、改生产等动作一律停在授权点。

完整说明见 [`docs/agent-seat-status.md`](docs/agent-seat-status.md)。

老大调度时会查 `skills/auto-loop/references/skill-registry.md`（技能表）：里面列出了它能调用的技能、别名、调用方式和常见组合。被调用技能自己的门禁（例如小五"未经许可不改合同"、广告技能"启停投放需授权"）优先于老大的"免打扰"原则。

**新增或下线技能时**，要同步更新技能表和本 README；别名必须同时写进该技能 `SKILL.md` 的 `description`，否则在老大之外说别名不会触发。

## 在本机各 AI 中安装

| AI | 技能目录 | 安装方式 |
| --- | --- | --- |
| Claude Code | `C:\Users\AprilWu\.claude\skills` | 下方命令 |
| OpenCode | 不单独安装 | 自动读取 Claude 的技能目录，不要再复制一份 |
| Codex | `E:\AI_Dev\Codex\home\skills` | 发 [`docs/install-prompt.md`](docs/install-prompt.md) 里的提示词 |
| WorkBuddy | `C:\Users\AprilWu\.workbuddy\skills` | 同上 |
| Trae CN | `C:\Users\AprilWu\.trae-cn\skills` | 同上 |

Claude Code 从 `~/.claude/skills/<技能名>/` 读取技能，不需要 `agents/openai.yaml`（Codex 专用）：

```bash
for s in auto-loop project-inception-analysis-cockpit project-employee-agents xiaowu-contract-review local-image-generator; do
  rm -rf ~/.claude/skills/$s && mkdir -p ~/.claude/skills/$s
  cp -r skills/$s/* ~/.claude/skills/$s/ && rm -rf ~/.claude/skills/$s/agents
done
```

安装后新开会话，技能列表会刷新。每个 AI 装完后都应回报 `Skill version`，并用「30 秒上手」里的 5 句话做别名自测。

## 推荐组合

### 自动驾驶舱基础组合

适合所有人：

```bash
./scripts/install-skills.sh auto-loop
```

### 项目立项与推进组合

适合新项目评估、立项后持续推进和合同审阅：

```bash
./scripts/install-skills.sh auto-loop project-inception-analysis-cockpit project-employee-agents project-ops-standards xiaowu-contract-review
```

### 商业材料 / PPT 组合

适合做公司介绍、BP、路演、汇报材料：

```bash
./scripts/install-skills.sh auto-loop deck-studio-loop screenshot
```

### 文档 / 内容组合

适合 Word、PDF、HTML 文档、朋友圈内容、项目资料沉淀：

```bash
./scripts/install-skills.sh auto-loop doc pdf rich-html-docs post-wechat-moments project-ops-standards
```

### Web / App 开发组合

适合网页、管理后台、产品 Demo、UI QA：

```bash
./scripts/install-skills.sh auto-loop advanced-frontend-design frontend-design-lab design-pitch frontend-design-review playwright playwright-interactive screenshot
```

### 工具与自动化组合

适合把内部 API、脚本、后台能力封装成 CLI：

```bash
./scripts/install-skills.sh auto-loop cli-creator playwright
```

### 逆向重建组合

适合对授权 / 待确认权属的 APK 做解包、分析、重建和交付（正式发布由人工把关）：

```bash
./scripts/install-skills.sh auto-loop rebuild-workflow rebuild-recon rebuild-asset-recovery rebuild-product-design rebuild-dev-milestones rebuild-device-evidence rebuild-build-release
```

### 游戏开发组合

适合从零做游戏、按 GDD 开发，或逆向分析后的重做阶段：

```bash
./scripts/install-skills.sh auto-loop game-dev-workflow game-design-economy godot-game-dev game-playtest-qa local-image-generator
```

### 部署组合

适合 Cloudflare / Vercel 发布和上线检查：

```bash
./scripts/install-skills.sh auto-loop cloudflare-deploy vercel-deploy playwright screenshot
```

### 本地生成 / FlaiOS 组合

适合本地图像、视频生成，以及结果提交到个人工作台：

```bash
./scripts/install-skills.sh auto-loop local-image-generator local-grok-video-generator-2-0 flaios-content-submit submit-results-to-workbench personal-workbench
```

### Seoul / T0 运维组合

适合 Seoul 节点、服务器状态检查和 T0 工作会话交接：

```bash
./scripts/install-skills.sh auto-loop seoul-node-onboarding seoul-server-status-check t0-work-session
```

## 查看可用技能

```bash
./scripts/list-skills.sh
```

## 本机技能回写到仓库

当你在本机新增或修改 `$CODEX_HOME/skills`（默认 `~/.codex/skills`）后：

```bash
cd codex-skills-library
./scripts/pull-from-local-codex.sh              # 回写仓库里已有的技能
./scripts/pull-from-local-codex.sh new-skill    # 新技能需要显式点名
./scripts/check-no-secrets.sh
git status
```

两个同步脚本都按单个技能同步：安装不会删除本机独有的技能，回写不会删除仓库独有的技能，也不会把未点名的本地私有技能带进仓库。

```bash
git add .
git commit -m "Update Codex skills"
git push
```

## 更新其他设备

```bash
cd codex-skills-library
git pull
./scripts/install-skills.sh
```

## 新增技能规范

一个可共享 skill 建议至少包含：

```text
skill-name/
├── SKILL.md
├── agents/openai.yaml
├── references/       # 复杂流程、标准、检查清单
└── scripts/          # 可复用脚本，可选
```

要求：

- `SKILL.md` 必须有清晰的 `name` 和 `description`。
- `description` 要写明什么时候触发，不要只写功能名。
- 复杂技能不要只写单文件，尽量拆出 `references/` 和必要脚本。
- 涉及交付质量的技能要有 QA / loop / 自审机制。
- 不要提交 API key、客户资料、`.env`、本地运行日志、缓存目录。
- 提交前跑 `python3 scripts/lint-skills.py [技能名]`：检查 frontmatter、name 与目录名一致、章节（何时用 / 相关 skill / 变更记录）、SKILL.md 超 200 行告警和密钥模式。错误会返回非 0，警告不阻断。

## 安全检查

提交前运行：

```bash
./scripts/check-no-secrets.sh
python3 scripts/lint-skills.py
```

全库 lint 目前有 4 个历史遗留错误（`cloudflare-deploy` 文档中 3 处疑似密钥的示例串、`ai量化技能库` 无 `SKILL.md`），新增技能请单独指定名字检查。`third-party-skills/` 不在 lint 范围内。

`check-no-secrets.sh` 这个脚本只能做明显密钥扫描，不能替代人工检查。提交前仍建议看一遍：

```bash
git diff --cached
```

## 仓库不包含什么

- 不包含 `~/.codex/skills/.system` 系统技能。
- 不包含插件缓存、运行时缓存、API key、客户资料。
- 不包含每台机器自己的 Codex / Claude / WorkBuddy / Trae / OpenCode 配置文件。
- 不包含 `autoglm-browser-agent`（约 160MB，含依赖与构建产物）；`third-party-skills/` 只是本机第三方技能的备份镜像，授权依据不明，公开前需逐个确认。
