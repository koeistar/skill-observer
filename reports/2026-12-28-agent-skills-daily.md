# Agent Skills 热门发现日报｜2026-12-28

### 今日概览

- 搜索候选数量：2400（skills.sh 公开接口 `all-time` 第 0–11 页；另核对 GitHub Trending 周榜与日榜、官方 Skills 仓库与技术社区）
- 历史去重数量：110（历史文件读取成功；123 条记录中有 110 条落在过去 168 小时内。skills.sh 周安装前 600 条中，有 95 条与这 110 条历史记录对应）
- 实际审核数量：18
- 值得推荐数量：5
- 存在安全风险数量：10（本次正式审核中评为中风险 8 个、高风险 2 个；严重风险与无法确认为 0）

历史去重已完成。`appsdesigners/skills` 下的 `design-mobile-apps` 本周安装 2238，仍按 2026-12-21 已评估的 `quicktodesign/skills` 镜像处理，不重新记入，也不刷新原发现时间。

评分说明：合集仓库的 GitHub Star 不记到单个 Skill。7 日增星只采用 GitHub Trending 页面写明的 “stars this week”。本次入选候选所在合集均未出现在已核对的周榜增星条目中，因此 GitHub 增长记为未知。`stablyai/orca` 在 TypeScript 周榜显示 18,778 stars this week，但这是产品仓库，不记到 `orca-cli`。近 30 天未核到独立讨论时，社区关注度记为未知。缺失项按剩余权重归一化。本次数据覆盖率为 60% 或 75%。

本周 skills.sh 安装量整体回落。`find-skills` 本周安装 42057，上周 87889，周环比约 -52.1%。`mattpocock/skills` 下多数 Skill 同步下降约 20%–28%，因此单个 Skill 的下降不单独视为热度崩塌。`lusor-ai/lusor` 与 `lusor-ai/plugins` 下多个 Skill 本周安装几乎都在 20410–20583，上周约 8224–8273，这种同步跳变不作为单个 Skill 的独立热度。Higgsfield、Lark、游戏开发合集同样按套件处理。

### 今日推荐榜单

| 排名 | Skill | 核心用途 | 热度综合分 | 安全等级 | 推荐程度 |
|------|-------|----------|------------|----------|----------|
| 1 | perfect-docs | 按可检查目标整理库文档 | 77.5 | 🟢 低风险 | 值得尝试 |
| 2 | setup-ts-deep-modules | 用依赖规则把 TypeScript 包收成深模块 | 77.5 | 🟡 中风险 | 谨慎使用 |
| 3 | writing-shape | 把素材写成逐段推进的文章 | 76.5 | 🟢 低风险 | 值得尝试 |
| 4 | software-factory | 用统一术语设计 Agent 软件工厂 | 76.0 | 🟢 低风险 | 值得尝试 |
| 5 | writing-fragments | 先收集可复用的写作片段 | 75.0 | 🟢 低风险 | 值得尝试 |

推荐顺序优先考虑日常工程效率与安全等级。`setup-ts-deep-modules` 与 `perfect-docs` 综合分相同，但前者会安装依赖并改仓库配置，因此排在只读文档规范之后。

### Skill 详细分析

#### 1. perfect-docs

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/perfect-docs
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 及其他可加载 `SKILL.md` 的编程助手
- 热门依据：skills.sh 本周安装 10540，上周 13477，周环比约 -21.8%；在本次采集的 2400 条记录中，本周安装量排第 155。累计安装 53170。仓库近 7 天有 8 次提交，HEAD 为 2026-12-28；该 Skill 目录在此期间没有路径级提交。合集 Star 不记到本 Skill。
- 综合评分：77.5（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：把库文档收成 Quick start、Learn、Guides、Reference 四类页面，并要求示例、导出覆盖、交叉链接和重定向都能在 CI 里失败。

**适用场景**

- 开源库文档越写越散，同一事实出现在多处，改一处漏一处。
- 准备重做文档站，需要先定页面分工，再决定哪些检查进 CI。
- 发版前核对：每个公开导出是否有 Reference 条目，示例是否还能通过类型检查。

实际使用示例：对当前文档站说“按 perfect-docs 做一次审计，只报告缺口，先不要改页面”。应得到缺少 Quick start、Learn 中尚未落地的概念、没有 Reference 条目的导出，以及失效锚点。确认范围后再改页面，并把示例检查接到现有的 typecheck。

**核心优势**

它把“文档要完整”落成可核对的目标：一个事实只有一个家，示例必须对上当前源码，搬走的 URL 必须留下重定向。相比只要求“把 README 写清楚”，它规定了页面类型、阅读顺序和失败条件。目录仍标记为 in-progress，但正文和专题文件已经能直接用于审计。

**局限性**

本周安装量随仓库整体回落。它面向库文档，不适合产品营销页或一次性说明。自动检查需要项目自己选定编译器或文档工具，Skill 本身不附带检查脚本。风格评审仍由模型完成，同一页两次结论可能不同。交互和通读文档会消耗较多 Token。近 30 天没有核到独立评测。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`558baad362af1352fb24c7998d758ba15ed8d581`
- 审核范围：`skills/in-progress/perfect-docs/SKILL.md`、`learn.md`、`guides.md`、`reference.md`、`examples.md`、`links.md`、`style.md`、`agents/openai.yaml`
- 所需权限：读取文档与源码；在用户要求落地时修改文档
- 外部网络访问：审核范围内未见安装命令、脚本或数据上传
- 已发现风险：未发现提示词注入、凭证读取或危险命令。潜在风险是模型可能漏报文档缺口
- 风险控制建议：先做只读审计；把 CI 检查留在项目自己的工具链里

**推荐结论**

值得尝试。检查项具体，目录内只有 Markdown，适合维护库文档的人在改版或发版前使用。它提高的是文档完整性，不能替代人工判断阅读顺序和文风。

#### 2. setup-ts-deep-modules

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/setup-ts-deep-modules
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 10835，上周 14635，周环比约 -26.0%；本周安装量排第 153。累计安装 518400。该 Skill 目录近 7 天没有路径级提交。
- 综合评分：77.5（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：在 TypeScript 仓库里接入 dependency-cruiser，让每个包只能通过根目录入口被引用，并用一次故意失败的深引用证明规则生效。

**适用场景**

- 单体仓库里包与包互相引用 `lib/` 内部文件，重构时牵一发动全身。
- 准备把业务代码收进 `src/packages/<name>/`，需要先把边界规则写进 lint。
- 已有 dependency-cruiser 配置，需要合并入口规则，而不是覆盖现有文件。

实际使用示例：在仓库根目录明确调用该 Skill。它应先确认包管理器和包根目录，再安装 `dependency-cruiser`，写入 `.dependency-cruiser.cjs`，加上 `lint:boundaries`，并临时加入一条深引用，确认检查失败后再撤回。

**核心优势**

它把“深模块”从口头约定变成会失败的检查：外部只能引用包根文件，测试也必须走入口，并禁止循环依赖。完成标准是先通过、再失败、再通过，而不是只生成一份配置。`disable-model-invocation: true`，需要用户点名才会执行。

**局限性**

本周安装量下降。它假定包是根目录下的一层子目录，不适合已经深度嵌套的包结构。会改 `package.json`、锁文件、CI 脚本和 `CLAUDE.md`/`AGENTS.md`。dependency-cruiser 若解析不了当前 TypeScript 版本，检查可能扫到 0 个模块。已有边界配置时必须人工核对合并结果。

**安全审核**

- 安全等级：🟡 中风险
- 审核版本：`558baad362af1352fb24c7998d758ba15ed8d581`
- 审核范围：`skills/in-progress/setup-ts-deep-modules/SKILL.md`、`dependency-cruiser.config.cjs`、`agents/openai.yaml`
- 所需权限：读取仓库结构；安装开发依赖；写入配置、示例包、README 和 Agent 说明文件
- 外部网络访问：安装 `dependency-cruiser` 时访问包注册表；配置文件本身不下载远程代码
- 已发现风险：未发现凭证读取或提示词注入。已确认风险是会改仓库并安装第三方包。配置里的循环依赖规则默认作用于整个仓库，不只包目录
- 风险控制建议：只在准备调整包边界的分支上运行；安装前确认包名；合并已有 `.dependency-cruiser.*` 时人工看 diff；不要在未提交的工作区直接跑

**推荐结论**

谨慎使用。它对 TypeScript 多包仓库的收益明确，但会安装依赖并改检查链路。先在干净分支上跑完“通过—失败—通过”，再决定是否合入。

#### 3. writing-shape

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-shape
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 10907，上周 14697，周环比约 -25.8%；本周安装量排第 148。累计安装 633894。该 Skill 目录近 7 天没有路径级提交。
- 综合评分：76.5（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：把已经收集好的素材当作只读原料，先选定开头，再逐段写成文章，并要求后一段只能建立在读者已经知道的概念上。

**适用场景**

- 笔记、访谈或会议记录已经够用，需要收成一篇能顺着读下去的文章。
- 草稿开头承诺了一件事，后文却跑到另一件事。
- 需要和助手争论下一段该用段落、列表还是表格，而不是一次生成全文。

实际使用示例：给出 `notes.md`，要求用 writing-shape 写成文章，并保存到 `article.md`。助手应先读完全部素材，给出 2–3 个不同开头，等选定后再逐段追加。素材文件保持不改。

**核心优势**

它把写作拆成“先定读者已知什么，再决定下一段”，并禁止改原始素材。相比一次生成全文，用户能在每一段落地前拦住跑题。需要用户点名调用。

**局限性**

本周安装量下降。它不负责搜集新材料，素材不够时只能标出缺口。交互轮次多，Token 消耗高于一次成稿。和昨天已推荐的 `writing-beats` 同属写作流程，但这一份负责成稿，不负责按节拍推进。目录仍是 in-progress。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`558baad362af1352fb24c7998d758ba15ed8d581`
- 审核范围：`skills/in-progress/writing-shape/SKILL.md`、`agents/openai.yaml`
- 所需权限：读取用户指定的素材文件；写入用户指定的文章文件
- 外部网络访问：审核范围内未见脚本、安装命令或上传
- 已发现风险：未发现凭证读取、远程执行或提示词注入指令
- 风险控制建议：明确素材路径和输出路径；不要把含密钥的笔记交给它改写

**推荐结论**

值得尝试。适合素材已经齐、需要把文章结构谈清楚的写作。它不替代事实核对。

#### 4. software-factory

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/software-factory
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 10504，上周 13444，周环比约 -21.9%；本周安装量排第 156。累计安装 77763。该 Skill 目录近 7 天没有路径级提交。
- 综合评分：76.0（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：用固定术语设计“工单进入、Agent 执行、检查拦住、人工合并”的软件工厂，并要求每个自动触发都配上刹车。

**适用场景**

- 准备把修 bug、审 PR 或补测试交给远程 Agent，但还没分清工单系统、编排器和执行机器。
- 已经接了自动触发，需要补上类型检查、独立审查和人工合并。
- 团队讨论里 job、workflow、sandbox 混用，需要先统一说法再选产品。

实际使用示例：说明“我们用 GitHub Issues 收 bug，希望每天只自动处理一部分”，要求按该 Skill 画出服务槽位和任务。应得到触发条件、读写哪些系统、失败后如何停住，以及人工从哪里重新进入。

**核心优势**

它先问要解决的问题，再填工单系统、Git 托管、编排器、执行机器和可观测性。正文明确反对无刹车的自动触发。配套调查笔记标明 2026-10 的产品现状，并要求使用者自己再核对价格和权限。需要用户点名调用。

**局限性**

本周安装量下降。它只提供设计语言和调查起点，不部署任何服务。产品笔记会过时。不适合还没有工单和合并流程的个人草稿仓库。讨论会拉长，Token 消耗取决于方案复杂度。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`558baad362af1352fb24c7998d758ba15ed8d581`
- 审核范围：`skills/in-progress/software-factory/SKILL.md`、`EXAMPLE-TASKS.md`、`GIT-HOSTS.md`、`RUNNERS.md`、`OBSERVABILITY-PLATFORMS.md`、`TICKET-TRACKERS.md`
- 所需权限：阅读用户描述的流程；按需查阅配套 Markdown
- 外部网络访问：正文要求在选定产品前自行核对现状，可能打开文档链接；目录内没有安装脚本
- 已发现风险：未发现凭证读取、远程执行或提示词注入指令。配套笔记提到令牌和遥测配置，但只作为设计注意事项
- 风险控制建议：把它当作设计讨论，不要让助手按笔记直接创建云资源或写入密钥

**推荐结论**

值得尝试。适合准备把重复工程任务交给 Agent、又需要先把刹车和人工入口说清楚的团队。它不代替权限设计和费用评估。

#### 5. writing-fragments

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-fragments
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 10872，上周 14639，周环比约 -25.7%；本周安装量排第 151。累计安装 632693。该 Skill 目录近 7 天没有路径级提交。
- 综合评分：75.0（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：通过追问收集可复用的句子、场景和比喻，只追加到一个 Markdown 文件，先不规定文章结构。

**适用场景**

- 知道要写什么，但还没有足够具体的句子和例子。
- 讨论里反复出现同一个意思，需要逼出一个能统领全文的说法。
- 准备稍后用 writing-shape 成稿，先把原料单独存好。

实际使用示例：指定 `fragments.md`，要求用 writing-fragments 收集一篇技术随笔的素材。助手应从第一句就开始追加片段，片段之间用分隔线隔开，不先写大纲。

**核心优势**

它把“先探索、后成稿”拆开，避免过早定结构。写入前会重读文件，只追加或按用户要求改某一条。需要用户点名调用。

**局限性**

本周安装量下降。单独使用不会产出成稿。追问过程较长，Token 消耗高于直接起草。不适合已经有完整提纲、只差润色的稿件。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`558baad362af1352fb24c7998d758ba15ed8d581`
- 审核范围：`skills/in-progress/writing-fragments/SKILL.md`、`agents/openai.yaml`
- 所需权限：读取并追加用户指定的 Markdown 文件
- 外部网络访问：审核范围内未见脚本、安装命令或上传
- 已发现风险：未发现凭证读取、远程执行或提示词注入指令
- 风险控制建议：指定保存路径；不要把含隐私或密钥的对话直接当作可保存片段

**推荐结论**

值得尝试。适合写作前半段，收集完再交给 writing-shape。它本身不检查事实。

### 风险项目提醒

- `vercel-cli-with-tokens`（vercel-labs/agent-skills）：本周安装 5443，综合分 57.5。`skills/vercel-cli-with-tokens/SKILL.md` 要求执行 `printenv VERCEL_TOKEN`，并用 `grep` 从 `.env` 取出令牌。令牌会进入对话和终端输出。评为高风险，不建议使用。部署应走已有登录态，或由用户在本地自行导出环境变量。
- `orca-cli`（stablyai/orca）：本周安装 846，上周 1078，综合分 65.6。`skills/orca-cli/SKILL.md` 在沙箱拦截时要求“重新运行该命令，以及之后的 Orca 命令，并提升权限”。完整指南由本机 CLI 在运行时输出；仓库内 `src/cli/skills/guides/orca-cli.md` 可以删除工作区、读写终端并驱动内置浏览器。GitHub issue #84259（2026-12-26，仍开放）指出，一次失败会被写成后续命令都提升权限。评为高风险，不建议按当前文本安装。Jimmy Song（2026-12-24）和少数派（2026-12-05）讨论的是 Orca 产品，不能抵消这段权限文字。
- `gmail`（lusor-ai/lusor）：本周安装 20413，与同仓库其他 Skill 几乎相同，不作为独立热度。`skills/gmail/SKILL.md` 会打开手机上的 Gmail 并阅读邮件；任务要求时可以回报登录验证码。`plugins/lusor/skills/phone-setup/SKILL.md` 通过 Lusor MCP 配对手机，并指向 `app.lusor.ai`。评为中风险。邮件和手机屏幕都是敏感数据，不建议为了尝鲜接入个人邮箱。
- `playwright-stealth-verify`（liarjsdev/liarjs-skills）：本周安装 7979，仓库 7 Star，最近推送 2026-08-06。安装量与 Star 差距大。`skills/playwright-stealth-verify/SKILL.md` 使用未写入锁文件的 `npx liarjs@0.3`，默认还会让被测浏览器请求 `https://liarjs.dev/api/net.json`。评为中风险，不建议安装。
- `review-loop`（2dmurali/review-loop-skill）：本周安装 2009，上周 1017，SkillWire 将其列入本周涨幅榜。仓库 9 Star、0 Fork，最近推送 2026-05-08，累计安装 121060。`review-loop/SKILL.md` 本身是评审循环说明，未见脚本或外传；但安装量与仓库热度不匹配，且超过 30 天无更新。综合分 53.0，不推荐。
- `writing-guidelines`（vercel-labs/agent-skills）：每次审查都要拉取 `https://raw.githubusercontent.com/vercel-labs/writing-guidelines/main/command.md`。2026-12-28 读取到的内容是写作规则，但仍属于可变更的远程指令。评为中风险，综合分 60.0。
- `weread-skills`（Tencent/WeChatReading）：使用 `WEREAD_API_KEY`，向 `https://i.weread.qq.com/api/agent/gateway` 发送请求；搜索要带用户问题上下文，导入功能会上传用户指定文件原文。评为中风险，综合分 59.0。
- `sentry-cli`：skills.sh 来源记为 `sentry/dev`，当前源码在 `getsentry/toolkit` 的 `packages/cli/plugins/sentry-cli/skills/sentry-cli/SKILL.md`。正文提供 `curl https://cli.sentry.dev/install -fsS | bash`，并列出 `sentry auth token`。评为中风险，综合分 69.0，未达 70 分。
- LeaderboardCoup：JFrog 于 2026-12-21 披露，2026-12-24 的 Update #4 称当时未见新的恶意 Skill 出现在 skills.sh，但备份域名仍可解析。本次前 600 条周安装记录中未看到 `surge.sh` 或 `-kit` 来源。安装前仍须核对完整仓库地址。

### 今日首选

**perfect-docs**。它直接服务库文档改版和发版前核对，目标可以拆成示例、导出覆盖、交叉链接和重定向。审核版本 `558baad362af1352fb24c7998d758ba15ed8d581` 下，目录内只有 Markdown，不安装依赖，也不读取密钥。适合在准备重做文档站，或发现 README、指南和 API 说明互相矛盾时使用。先让它只报告缺口，再决定哪些检查进 CI。

### 数据来源

- skills.sh 全量接口：https://skills.sh/api/skills/all-time/0 至 https://skills.sh/api/skills/all-time/11 。本周安装量取各条记录 `weeklyInstalls` 的最后一项，上一项为上周。复核时间 2026-12-28 22:10 UTC，`find-skills` 本周安装仍为 42057。
- skills.sh 页面：https://www.skills.sh/ 、https://www.skills.sh/trending 、https://www.skills.sh/hot 。可见标题可能是 All Time，周安装量以接口中的 `weeklyInstalls` 为准。
- GitHub Trending 周榜：https://github.com/trending?since=weekly 、https://github.com/trending/typescript?since=weekly 、https://github.com/trending/python?since=weekly 、https://github.com/trending/javascript?since=weekly ；日榜：https://github.com/trending?since=daily 。采集时间约 2026-12-28 22:02 UTC。TypeScript 周榜中 `stablyai/orca` 显示 18,778 stars this week；日榜中 `lusor-ai/lusor` 显示 922 stars today。这些增星属于产品或合集，未记到单个 Skill。
- 审核仓库与提交：
  - https://github.com/mattpocock/skills `558baad362af1352fb24c7998d758ba15ed8d581`
  - https://github.com/vercel-labs/agent-skills `18e8440f8e9eebe072fe1617bf19af957e942a97`
  - https://github.com/anthropics/skills `719bc4d770751e89b8937629f83a2f87bcdef070`
  - https://github.com/apollographql/skills `7bb6475737811c4e20d6cee177d582b091ad44e0`
  - https://github.com/stablyai/orca `70173e7349e33679f67bc8103eb85bace9efdb65`
  - https://github.com/Tencent/WeChatReading `0db7d475d3fa959fa630d47b7df3fbc0c92ee3c9`
  - https://github.com/coreyhaines31/marketingskills `52e78c716af775e50b80f72025413872aa0b09b5`
  - https://github.com/getsentry/toolkit `b39c062bb46949eb3d3122e9d8498ea32fed4d05`
  - https://github.com/lusor-ai/lusor `cdf21481fe346cfa16c651566df212b00b8a57a2`
  - https://github.com/liarjsdev/liarjs-skills `4068c79209753c74f895a4a5a6d117fcde8d94d1`
  - https://github.com/2dmurali/review-loop-skill `0980fb7430997f7c8b26c694c9ff797ce7602378`
- 远程写作规则：https://raw.githubusercontent.com/vercel-labs/writing-guidelines/main/command.md （2026-12-28 读取）
- 社区与安全公告：
  - https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
  - https://jimmysong.io/zh/blog/orca-balanced-recommendation/
  - https://sspai.com/post/120077
  - https://github.com/stablyai/orca/issues/84259
  - https://skillwire.net/hot
- 本次未执行任何目标 Skill 中的脚本，也未安装这些 Skill。静态审核未发现异常，不等于绝对安全。
