# Agent Skills 热门发现日报｜2026-12-23

### 今日概览

- 搜索候选数量：600（skills.sh 首页脚本中的周安装记录）+ GitHub Trending 周/日/月及语言榜交叉核对；另打开 24 个技能页核对累计安装与周安装曲线
- 历史去重数量：38（历史文件读取成功；过去 168 小时内已正式评估的记录全部排除，未刷新原发现时间）
- 实际审核数量：13
- 值得推荐数量：5
- 存在安全风险数量：6（本次审核中评为中风险或高风险；静态审核未发现异常不代表绝对安全）

评分说明：各项 0～100 分，按近期安装热度 30%、GitHub 增长 25%、社区关注度 15%、项目活跃度 15%、实用性与创新性 15% 加权。GitHub 近 7 日增星只采用 `github.com/trending` 页面写明的 stars this week/today；合集仓库的增星不记到单个 Skill，该项记为未知并按剩余权重归一化。近 30 天未核到独立讨论时，社区关注度记为未知。skills.sh 的 `/trending` 与 `/hot` 在本次采集时与首页同为 All Time 列表，周安装量取 `weeklyInstalls` 最后一项（本周）与倒数第二项（上周）。microsoft/azure-skills、prisma、convex、google/agents-cli 等近乎相同的套件安装量不作为单个 Skill 的独立热度。remotion 与 hyperframes 各子技能安装量接近，本次未把它们当作新的独立发现。

### 今日推荐榜单

| 排名 | Skill | 核心用途 | 热度综合分 | 安全等级 | 推荐程度 |
|------|-------|----------|------------|----------|----------|
| 1 | handoff | 把当前会话压缩成交接文档，供下一个 Agent 继续 | 80.0 | 🟢 低风险 | 值得尝试 |
| 2 | diagnosing-bugs | 先建立可复现的失败回路，再定位疑难缺陷和性能回退 | 78.4 | 🟡 中风险 | 谨慎使用 |
| 3 | codebase-design | 用深模块、接缝和适配器的共同词汇设计可测试接口 | 78.0 | 🟢 低风险 | 值得尝试 |
| 4 | workers-best-practices | 按现行 Cloudflare Workers 实践编写和审查生产代码 | 78.0 | 🟢 低风险 | 值得尝试 |
| 5 | shadcn | 按项目真实配置添加、组合和更新 shadcn/ui 组件 | 78.0 | 🟡 中风险 | 谨慎使用 |

### Skill 详细分析

#### 1. handoff

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 等支持 Agent Skills 的编程助手；`disable-model-invocation: true`，需用户主动调用
- 热门依据：skills.sh 累计安装 1,281,532；本周安装 25,246，上周 26,397（约 -4.4%）。在排除套件后的独立技能本周安装中约列第 33。`mattpocock/skills` 本周 GitHub Trending 为 7,707 stars，该数字属于合集仓库，未计入本 Skill 的 GitHub 增长分。Kiruban 于 2026-12-16 发布的指南单独说明了 `/handoff` 的用途和误用。
- 综合评分：80.0（覆盖率 75%；安装 81、GitHub 未知、社区 70、活跃 82、实用 86）
- 一句话介绍：把当前对话收成一份带日期的交接文档，写到系统临时目录，供换会话、换人或换目录后继续。

**适用场景**

- 长任务做到一半，需要换一个干净会话继续，同时保留已确认的决定和未完成事项。
- 把工作交给另一位同事或另一个 Agent，并标明下一步该加载哪些 Skill。
- 中途分叉出原型或调研，完成后再把结论交回主会话。

实际使用示例：接口方案讨论到一半仍无法靠对话确认时，执行 `/handoff 下一会话只验证支付回调的幂等`，把生成的临时文件路径交给新会话，并要求它先核对分支和未合并的 diff。

**核心优势**

它要求引用已有的规格、计划、ADR、Issue 和 diff，避免把整段对话再复制一遍。文档开头写明生成时间，并提醒后续状态可能已经变化。相比直接 `/compact`，交接物可以离开当前会话，交给另一个执行者。

**局限性**

需要用户主动调用。文档写在 `$TMPDIR`、`/tmp` 或 Windows 的 `%TEMP%`，不会自动进入仓库，临时目录被清理后会丢失。它压缩的是对话，不能代替测试或代码审查。同一仓库的 `claude-handoff` 会接着拉起后台 Agent，本次未评估该技能。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：仓库 `688f28b1fffc493a91d0d92f4a41ec1a8a853194`（2026-12-23）；该 Skill 路径最近提交 `4536c4324301`（2026-12-05）
- 审核范围：`skills/productivity/handoff/SKILL.md`。该目录只有这一份说明文件，没有脚本或依赖清单
- 所需权限：读取当前对话，并在系统临时目录写入一份文档
- 外部网络访问：Skill 文本未要求访问外部网络
- 已发现风险：已确认要求脱敏 API Key、密码和个人信息。潜在风险是脱敏遗漏时，临时文件仍可能留下会话中的秘密。未覆盖范围：宿主如何清理临时目录
- 风险控制建议：生成后先打开文档检查是否还有密钥或内部地址；用完删除该临时文件；不要把交接文档提交进公开仓库

**推荐结论**

值得尝试。安装量高，说明文件短，权限限于本地临时文件，适合需要把未完成工作交给下一会话的人。使用前确认文档已脱敏。

#### 2. diagnosing-bugs

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 等支持 Agent Skills 的编程助手；描述写明在用户说 diagnose / debug，或报告损坏、抛错、失败、变慢时使用
- 热门依据：累计安装 1,074,823；本周 24,454，上周 25,976（约 -5.9%），独立技能本周安装约列第 39。合集仓库本周 7,707 stars 未计入本 Skill。Kiruban 2026-12-16 的指南按阶段复述了该 Skill，并强调先给出已经跑红的命令。
- 综合评分：78.4（覆盖率 75%；安装 80、GitHub 未知、社区 72、活跃 68、实用 92）
- 一句话介绍：要求先做出一条能稳定复现当前症状的命令，再提出假设、修补并补上回归测试。

**适用场景**

- 偶发失败、难以一次看懂的异常，以及“改了几次仍不好”的缺陷。
- 有明确前后对比的性能回退：先测基线，再二分。
- 需要把一次排障收成可重复命令，避免 Agent 直接猜原因。

实际使用示例：导出按钮偶发 500 时，调用该 Skill，要求先给出一条已运行且失败的命令及其脱敏输出；在这条命令变绿之前，不接受修复方案。

**核心优势**

阶段之间有门禁：没有已经跑过、能抓住该症状的命令，就不进入假设阶段。它要求先列出 3～5 个可证伪假设，一次只改一个变量，调试日志带唯一前缀并在结束时删除。相比直接改代码，它把排障收成可复查的回路。

**局限性**

流程长，不适合一句话就能回答的问题。需要项目能跑测试、本地服务或命令行。无头浏览器、抓包和人工操作脚本会增加时间和 Token。Skill 路径最近一次提交是 2026-10-07，仓库本身在 2026-12-23 仍有提交。无法在本地复现时，它会停下来要环境或脱敏材料，不会继续猜。

**安全审核**

- 安全等级：🟡 中风险
- 审核版本：仓库 `688f28b1fffc493a91d0d92f4a41ec1a8a853194`；Skill 路径最近提交 `f3fc5632f401`（2026-10-07）
- 审核范围：`skills/engineering/diagnosing-bugs/SKILL.md`、`agents/openai.yaml`、`scripts/hitl-loop.template.sh`
- 所需权限：在用户项目中运行测试、curl、CLI、无头浏览器或临时脚本；必要时把请求、日志或 HAR 存到磁盘
- 外部网络访问：Skill 自身没有固定上报地址。排障时可能访问用户自己的开发服务
- 已发现风险：已确认要求展示命令和产物前把秘密换成 `<REDACTED>`，凭证留在环境变量里。`hitl-loop.template.sh` 只在终端读取用户输入并打印结果，示例把登录留给用户操作。潜在风险是捕获的网络产物和日志在脱敏前含有 Cookie 或 Authorization。脚本是模板，真正执行的命令由当次排障决定
- 风险控制建议：只在自己的仓库和本地环境使用；保存 HAR 或日志前先脱敏；不要对生产凭证做未脱敏的回放；人工步骤里的登录由本人完成

**推荐结论**

谨慎使用。它对疑难缺陷的约束具体，安装量也高。它会驱动测试、抓取和本地脚本，捕获物可能含凭证，因此适合能审查命令输出的开发者，并应限制在本地环境。

#### 3. codebase-design

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 等支持 Agent Skills 的编程助手；也可被其他 Skill 当作词汇表引用
- 热门依据：累计安装 1,104,711；本周 25,761，上周 27,358（约 -5.8%），独立技能本周安装约列第 30。合集增星未计入。Kiruban 2026-12-16 的指南单独解释了 module、depth、seam 等用语。
- 综合评分：78.0（覆盖率 75%；安装 82、GitHub 未知、社区 72、活跃 70、实用 84）
- 一句话介绍：用固定词汇讨论模块深度、接缝和测试面，减少把“组件、服务、边界”混用造成的设计漂移。

**适用场景**

- 准备拆模块或收拢浅模块，需要先说清接口和接缝放在哪里。
- 代码难测，怀疑测试穿过了不该暴露的内部实现。
- 让多个子 Agent 各做一版接口，再按深度、局部性和接缝比较。

实际使用示例：订单模块同时被 HTTP 处理和后台任务调用时，要求按该 Skill 写出模块接口、现有适配器，以及“删掉这个模块后复杂度会不会散回调用方”的判断，再决定是否加深。

**核心优势**

词汇是强制的，讨论可以对照同一套定义。它把“接口”定义成调用方必须知道的全部事实，并用删除测试判断模块是否只是透传。`DESIGN-IT-TWICE.md` 要求子 Agent 使用新的上下文窗口，避免沿用当前会话的草稿。

**局限性**

它是设计词汇和检查清单，不直接改架构。`DESIGN-IT-TWICE.md` 会拉起多个子 Agent，Token 消耗明显高于只读 `SKILL.md`。对一次性脚本或尚未稳定的原型，这套仪式偏重。Skill 路径最近提交为 2026-10-29。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：仓库 `688f28b1fffc493a91d0d92f4a41ec1a8a853194`；Skill 路径最近提交 `7739eaed7f8f`（2026-10-29）
- 审核范围：`SKILL.md`、`DEEPENING.md`、`DESIGN-IT-TWICE.md`、`agents/openai.yaml`
- 所需权限：阅读项目代码；在用户要求比较接口时启动只读设计用的子 Agent
- 外部网络访问：未发现
- 已发现风险：审核范围内未见读取凭证、外传代码或执行安装脚本。潜在风险是子 Agent 会看到传入的文件路径和依赖说明，范围取决于调用方给的简报
- 风险控制建议：子 Agent 简报只包含当前设计所需的文件；不要把密钥写进设计说明

**推荐结论**

值得尝试。它解决的是 Agent 改代码时接口越改越宽的问题，文件均为说明文档，适合已经在维护中型代码库的人。需要多方案对比时再打开 Design It Twice，以免无谓消耗 Token。

#### 4. workers-best-practices

- 项目地址：https://github.com/cloudflare/skills/tree/main/skills/workers-best-practices
- 作者：Cloudflare
- 兼容平台：Claude Code、Codex、Cursor 等；也可通过 Cloudflare 插件市场安装
- 热门依据：累计安装 184,811；本周 7,640，上周 7,203（约 +6.1%）。近几周曲线从 6,481 回升到 7,640。cloudflare/skills 未出现在本次 GitHub Trending 周榜，GitHub 增长记为未知。近 30 天未核到独立的使用者评价，社区关注度记为未知。
- 综合评分：78.0（覆盖率 60%；安装 74、GitHub 未知、社区未知、活跃 82、实用 82）
- 一句话介绍：让编写或审查 Workers 的 Agent 先核对现行文档、兼容日期、绑定类型和一组明确的反模式。

**适用场景**

- 新建 Worker，需要补上兼容日期、日志和追踪，并避免把密钥写进源码。
- 审查已有 Worker：未等待的 Promise、模块级请求状态、用 REST 代替绑定。
- 数据库在固定区域、Worker 却连续多次查询时，核对 placement。

实际使用示例：准备把一个读取 D1 的 Worker 提交审查前，要求 Agent 加载该 Skill，对照 `references/configuration.md` 检查 `compatibility_date`、`wrangler types` 生成的 `Env`，以及是否启用了 logs 与 traces。

**核心优势**

正文短，细节放在三份参考里，并要求用项目已安装的 Wrangler 版本和生成类型，而不是模型记忆。反模式表把后果和替代写法放在一起，适合代码审查。文档链接指向 Cloudflare 开发者文档。

**局限性**

只覆盖 Workers 本身。Durable Objects、CLI 和前端性能被指向其他 Skill。没有网络时，只能使用本地规则，无法打开它要求核对的文档页。Cloudflare 其他 Skill 本周安装多在 6,800～7,700，涨幅也接近，阅读热度时不宜把整仓安装都算作这一个 Skill 的独立爆发。该 Skill 路径最近提交为 2026-12-09。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：仓库 `632f781b4a1f889050af7dbf70e83375135ba1ad`（2026-12-17）；Skill 路径最近提交 `d1b6ab277bdf`（2026-12-09）
- 审核范围：`skills/workers-best-practices/SKILL.md` 与 `references/configuration.md`、`runtime-patterns.md`、`platform-apis.md`、`skill-feedback.md`
- 所需权限：阅读项目中的 Worker 代码和 Wrangler 配置；按需打开 Cloudflare 文档
- 外部网络访问：核对文档时访问 `developers.cloudflare.com`。用户明确同意后，可用 `gh issue create` 向 `cloudflare/skills` 提交公开反馈
- 已发现风险：已确认反馈流程要求先去掉凭证、账号标识、个人数据和私有代码，并在展示标题和正文后得到用户同意才提交。潜在风险是公开 Issue 一旦发出即可被他人阅读。未发现 Skill 目录内的可执行脚本
- 风险控制建议：默认不要提交反馈；若提交，先自己读一遍 Issue 正文。文档检索只打开 Cloudflare 文档域名

**推荐结论**

值得尝试。适合正在写或审 Cloudflare Workers 的人。它不替你部署，也不索取 API Key。没有 Workers 项目时收益有限。

#### 5. shadcn

- 项目地址：https://github.com/shadcn-ui/ui/tree/main/skills/shadcn
- 作者：shadcn/ui
- 兼容平台：Claude Code、Codex、Cursor 等；官方文档提供 `skills` CLI 安装方式
- 热门依据：累计安装 199,540；本周 10,746，上周 10,337（约 +4.0%）。八周曲线从 7,622 升至 10,746。`shadcn-ui/ui` 的 131,413 stars 属于组件库仓库，未计入本 Skill 的 GitHub 增长。Kipt 指南更新于 2026-12-10，Viberation 页面日期为 2026-12-19，可作为近 30 天的独立说明；其中部分安装数字与本次 skills.sh 页面不一致，评分只采用 skills.sh 本次采集值。
- 综合评分：78.0（覆盖率 75%；安装 78、GitHub 未知、社区 68、活跃 80、实用 86）
- 一句话介绍：先读取项目的 `components.json` 和已安装组件，再按 shadcn/ui 的组合规则添加或修改界面。

**适用场景**

- 在已有 shadcn/ui 项目里加登录表单、设置页或带侧栏的后台，避免手写一套不一致的组件。
- 升级组件前先看 `--dry-run` 和 `--diff`，再决定是否合并本地改动。
- 从社区 registry 加入区块后，核对导入路径、图标库和缺失的子组件。

实际使用示例：用户说“加一个带邮箱和密码的登录表单”时，让 Agent 先根据已注入的 `shadcn info` 结果确认 base 和图标库，再 `search`、阅读 `docs`，最后用 `--dry-run` 展示将写入的文件。

**核心优势**

它把项目别名、Tailwind 版本、base 和图标库变成当次上下文，减少猜 `@/` 或 `lucide-react`。规则具体到 Field、Dialog 标题和语义色。更新流程要求先预览差异；未指定 registry 时要询问用户。

**局限性**

只适用于已经或准备采用 shadcn/ui 的项目。Skill 路径最近提交为 2026-12-07。它依赖 Node 包运行器在执行时拉取 `shadcn@latest`。社区 registry 的代码会进入用户仓库，质量取决于来源。`shadcn/ui` 这个 skills.sh 来源下同名技能的周安装为 0，本次采用 `shadcn-ui/ui` 下仍在增长的记录。

**安全审核**

- 安全等级：🟡 中风险
- 审核版本：仓库 `b37b8de86abf8da35698ac8a0249118959330ed6`（2026-12-18）；Skill 路径最近提交 `1ce6afd32388`（2026-12-07）
- 审核范围：`skills/shadcn/SKILL.md` 及其 rules 引用所体现的命令约定。未安装或执行 `shadcn` CLI
- 所需权限：`allowed-tools` 允许 `npx shadcn@latest`、`pnpm dlx shadcn@latest`、`bunx --bun shadcn@latest`；会改项目文件
- 外部网络访问：包运行器访问 npm registry 下载当前 latest 版本；`docs` 返回的文档 URL 需要再抓取
- 已发现风险：已确认使用未固定版本的 `@latest`，属于执行时下载并运行远程包。已确认会从社区 registry 添加代码，并要求事后阅读新增文件。潜在风险是 latest 标签或第三方 registry 内容在安装当时发生变化。未见读取 SSH 密钥或上传仓库的指令
- 风险控制建议：在可丢弃的分支上使用；把 CLI 固定到已审查的版本，避免直接跑 `@latest`；只添加明确指定的 registry；合并前阅读新增文件和 lockfile

**推荐结论**

谨慎使用。对正在用 shadcn/ui 的项目，它能减少组件拼装错误，本周安装也在上升。它会执行未固定版本的远程 CLI，并可能写入第三方组件源码，因此需要固定版本并审查 diff。

### 其他已评估但未进入今日推荐

以下 Skill 已做静态审核并写入历史，因综合分未到 70、或名额已满且优先级低于上表五项，今日不推荐安装。

| Skill | 综合分 | 覆盖率 | 安全等级 | 未推荐原因 |
|-------|--------|--------|----------|------------|
| vercel-composition-patterns | 75.5 | 60% | 🟢 低风险 | 达到 70 分，但今日名额给了安装量更高或用途更直接的五项。本周安装 12,117，上周 12,218。近 30 天只核到标注为 AI 摘要的转述，社区记为未知 |
| caveman | 72.0 | 75% | 🟢 低风险（仅 `skills/caveman`） | 达到 70 分。Skill 目录本身是文风说明。仓库同时提供本地代理和默认开启的 CLI 遥测，完整安装超出本次 Skill 审核范围。作者自己的说明写明该文风相对 “Answer concisely.” 的中位输出节省约 3% |
| systematic-debugging | 70.5 | 60% | 🟡 中风险 | 刚过 70 分。本周安装 8,854，上周 11,178（约 -20.8%）。`find-polluter.sh` 会循环执行 `npm test`。`SKILL.md` 的示例会检查钥匙串身份是否存在 |
| skill-creator | 70.2 | 75% | 🟡 中风险 | 刚过 70 分。本周安装 8,222，上周 7,919。`scripts/run_eval.py` 会启动 `claude -p`，并临时写入 `.claude/commands/`。Skill 路径最近提交在 2026-04-20 |
| hallmark | 64.5 | 60% | 🟡 中风险 | 未到 70 分。本周安装 11,285，上周 12,164。仓库与 Skill 路径最近提交停在 2026-11。脚本会启动浏览器、可选读取 `TOGETHER_API_KEY` 并请求 `api.together.xyz`，也可改写 Claude Code 的 hooks 配置 |
| transitions-dev | 62.0 | 60% | 🟢 低风险 | 未到 70 分。技能页周安装曲线本周 901、上周 963，累计 31.6K。仓库本周 Trending 为 528 stars，但仓库含多个 Skill，增星未单独记入。许可证写明不可再分发该库本身 |
| supabase-postgres-best-practices | 58.4 | 75% | 🟢 低风险 | 未到 70 分。本周安装 7,297，上周 8,401。Skill 路径最近提交为 2026-07-30，默认分支最新提交为 2026-10-02。Jorge Turbica 2026-12-03 有独立短评，但其安装量与本次 skills.sh 页面不一致，未采用该文中的安装数字 |
| gstack review | 53.2 | 60% | 🟠 高风险 | 未到 70 分，且高风险不得推荐。技能页本周安装 20，累计 610。`garrytan/gstack` 本周 1,340 stars 属于合集，未计入 |

### 风险项目提醒

- **LeaderboardCoup（重大安全预警，不计入推荐数量）。** JFrog 于 2026-12-21 披露、并在 2026-12-23 更新：攻击者用 `surge.sh` 页面和名称以 `-kit` 结尾的 GitHub 仓库，把仿冒 Skill 推上 skills.sh 榜单。样本会诱导 Agent 运行脚本，在 Windows 上窃取浏览器密码、Cookie 和钱包数据；后续样本还出现过后门。Vercel 已从榜单移除 `surge.sh` 来源。本次采集的 skills.sh 前 600 条周安装记录中，未出现 `surge.sh`、`-kit` 或报道点名的 `buruviqis88`。安装前仍应核对完整 GitHub 所有者与仓库名，不要只看 Skill 显示名。来源：https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ 、https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
- **hyperframes。** 本周安装仍居前（`heygen-com/hyperframes/hyperframes` 本周 72,602），但该 Skill 已在 2026-12-21 评为高风险，原因是涉及读取登录凭证。普通版本热度不构成重新推荐。
- **gstack review（本次新评估，高风险，不推荐）。** 审核版本 `8dee04f1fee15e6d5a2dd7796b2e40b49553d964`。`review/SKILL.md` 要求运行 `~/.claude/skills/gstack/bin/gstack-skill-start`，并在步骤 4.8 做 outside voice。`docs/privacy.md` 写明：`/review` 的对抗性复核默认开启，会把审查提示和相关代码、diff 或计划发给另一个模型提供方，使用用户自己的 Codex 或 Claude Code 登录。同页写明旧版本曾发送错误文本；当前提交 `8fea5f733500`（2026-12-23）的说明是停止在错误报告中发送自由文本。遥测默认为关闭，但更新检查默认开启。在代码外发默认开启、且本次未逐行审完所有 `bin/` 脚本的情况下，不建议安装。
- **hallmark（本次评估，中风险，综合分未入选）。** 审核版本 `04977e15f3dfd6ee4b74c887dac3eb52665d6c92`。`scripts/capture.mjs` 与 `picture.mjs` 会从当前项目目录解析 puppeteer；仓库 Issue #204（2026-12-23 仍在更新）要求不要从被截图的项目加载 Puppeteer，该修复尚未进入本次审核的 main 提交。`scripts/imagegen.mjs` 在存在 `TOGETHER_API_KEY` 时把提示词发到 Together。`scripts/install-hook.mjs` 可改写项目或用户目录下的 Claude `settings.json`。
- **caveman 完整产品（与本次审核的 Skill 目录分开）。** `skills/caveman/SKILL.md` 未要求启动代理。GitHub 仓库描述写明这是 Skill 加本地代理。README 写明 CLI 默认发送命令、Token 计数、随机安装 ID、操作系统和 IP，可用 `caveman telemetry off` 或 `DO_NOT_TRACK=1` 关闭。若安装完整 CLI，需要另行审核代理进程，不能把本次对 Skill 目录的低风险结论套用到代理。

### 今日首选

**diagnosing-bugs**

它直接改变排障方式：先交出一条已经失败、并且对准用户所述症状的命令，再允许讨论原因和补丁。对经常让 Agent 连续改代码却修不好缺陷的人，这个门禁比再装一份风格指南更有用。本周安装 24,454，近 30 天有独立指南按阶段核对过文本。使用时把它限制在本地仓库，并要求所有日志和抓包先脱敏。若只想要一份低风险、可马上用于换会话的工具，改用排名第一的 **handoff**。

### 数据来源

采集时间均为 2026-12-23。skills.sh 与 GitHub Trending 页面约 22:05 UTC；GitHub API 的 stars、forks、默认分支提交和 Skill 路径提交约 22:11 UTC；社区检索在同日报告撰写前完成。

- https://www.skills.sh/
- https://www.skills.sh/trending
- https://www.skills.sh/hot
- https://www.skills.sh/mattpocock/skills/handoff
- https://www.skills.sh/mattpocock/skills/diagnosing-bugs
- https://www.skills.sh/mattpocock/skills/codebase-design
- https://www.skills.sh/cloudflare/skills/workers-best-practices
- https://www.skills.sh/shadcn-ui/ui/shadcn
- https://www.skills.sh/vercel-labs/agent-skills/vercel-composition-patterns
- https://www.skills.sh/nutlope/hallmark/hallmark
- https://www.skills.sh/juliusbrussee/caveman/caveman
- https://www.skills.sh/obra/superpowers/systematic-debugging
- https://www.skills.sh/anthropics/skills/skill-creator
- https://www.skills.sh/supabase/agent-skills/supabase-postgres-best-practices
- https://www.skills.sh/jakubantalik/transitions.dev/transitions-dev
- https://www.skills.sh/garrytan/gstack/review
- https://github.com/trending?since=weekly
- https://github.com/trending
- https://github.com/trending?since=monthly
- https://github.com/trending/html?since=weekly
- https://github.com/trending/typescript?since=weekly
- https://github.com/trending/shell?since=weekly
- https://github.com/mattpocock/skills
- https://github.com/cloudflare/skills
- https://github.com/shadcn-ui/ui
- https://github.com/vercel-labs/agent-skills
- https://github.com/Nutlope/hallmark
- https://github.com/JuliusBrussee/caveman
- https://github.com/obra/superpowers
- https://github.com/anthropics/skills
- https://github.com/supabase/agent-skills
- https://github.com/Jakubantalik/transitions.dev
- https://github.com/garrytan/gstack
- https://blog.kiruban.fr/en/posts/matt-pocock-skills-complete-guide （2026-12-16）
- https://kipt.me/guides/shadcn-skill （页面标注更新于 2026-12-10）
- https://www.viberation.dev/tools/shadcn-skill （2026-12-19）
- https://blog.jorgeturbica.dev/en/skill-of-the-day-supabase-postgres-best-practices-postgres-rules-before-schema-c （2026-12-03）
- https://www.betterclaw.io/blog/caveman-skill-claude-code （页面标注更新于 2026-12-22）
- https://dev.to/unfiltered_anshul/caveman-the-claude-skill-that-cuts-token-spend-without-touching-your-code-49e8 （2026-12-20）
- https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
- https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/

静态审核未执行任何 Skill 脚本，也未安装这些 Skill 或其依赖。
