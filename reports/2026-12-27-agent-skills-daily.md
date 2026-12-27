# Agent Skills 热门发现日报｜2026-12-27

### 今日概览

- 搜索候选数量：2400（skills.sh 公开接口 `all-time` 第 0–11 页；另核对 GitHub Trending 周榜、官方 Skills 仓库与技术社区）
- 历史去重数量：106（历史文件读取成功；106 条记录均落在过去 168 小时内。skills.sh 周安装前 600 条中，有 83 条与历史记录对应）
- 实际审核数量：17
- 值得推荐数量：5
- 存在安全风险数量：8（本次正式审核中评为中风险的项目；高风险与严重风险为 0）

历史去重已完成。`appsdesigners/skills` 下的 `design-mobile-apps` 与 2026-12-21 已评估的 `quicktodesign/skills` 为同一提交 `f47b51b1bccec1eb6394709edd0230db0c32863f`，按改名/镜像处理，不重新记入，也不刷新原发现时间。

评分说明：合集仓库的 GitHub Star 不记到单个 Skill。7 日增星只采用 GitHub Trending 页面写明的 “stars this week”。本次入选候选所在合集均未出现在已核对的周榜增星条目中，因此 GitHub 增长记为未知。近 30 天未核到独立讨论时，社区关注度记为未知。缺失项按剩余权重归一化。本次数据覆盖率为 60% 或 75%。

### 今日推荐榜单

| 排名 | Skill | 核心用途 | 热度综合分 | 安全等级 | 推荐程度 |
|------|-------|----------|------------|----------|----------|
| 1 | ci-cd-security | 审查 GitHub Actions 工作流 | 76.4 | 🟢 低风险 | 值得尝试 |
| 2 | improve-animations | 审查并改进已有界面动效 | 83.0 | 🟢 低风险 | 值得尝试 |
| 3 | break-ui | 用最坏合理数据压测界面 | 82.5 | 🟢 低风险 | 值得尝试 |
| 4 | writing-beats | 把素材写成逐段推进的文章 | 80.0 | 🟢 低风险 | 值得尝试 |
| 5 | skill-security | 安装前静态审核其他 Skill | 81.5 | 🟡 中风险 | 谨慎使用 |

推荐顺序优先考虑日常工程效率与安全等级。`improve-animations`、`break-ui`、`skill-security` 的综合分高于 `ci-cd-security`，但后者近期安装增长更快，且审核范围内权限最低。

### Skill 详细分析

#### 1. ci-cd-security

- 项目地址：https://github.com/superagent-ai/skills/tree/main/skills/ci-cd-security
- 作者：superagent-ai
- 兼容平台：Claude Code、Codex 及其他可加载 `SKILL.md` 的编程助手
- 热门依据：skills.sh 本周安装 17935，上周 13864，周环比约 +29.4%；在本次采集的 2400 条记录中，本周安装量排第 86。累计安装 59448。仓库当前 81 Star、16 Fork，合集 Star 不记到本 Skill。
- 综合评分：76.4（覆盖率 75%；GitHub 增长未知）
- 一句话介绍：让编程助手按固定检查顺序阅读 GitHub Actions YAML，标出高权限工作流执行不可信代码的问题，并给出改写。

**适用场景**

- 合并前审查 `.github/workflows/` 中的发布、评论或部署工作流。
- 排查 `pull_request_target`、`workflow_run`、未固定 Action 版本和缓存投毒。
- 把一次口头安全建议落成带严重级别和修改示例的审查意见。

实际使用示例：把 `release.yml` 交给助手，要求按该 Skill 做九轮检查。若 `run:` 中直接插入 `${{ github.head_ref }}`，应得到 P0 结论，并改成先写入环境变量再在 shell 中使用。

**核心优势**

它把 OpenSSF、GitHub Security Lab 和 zizmor 一类检查收成可在编辑器里执行的阅读流程，不要求先安装扫描器。相比只给笼统“注意权限”的提示，它要求指出触发器、权限、固定版本和具体改写。独立博文 Jorge Turbica（2026-12-03）也指出：它适合写工作流时使用，流水线门禁仍应交给可复现的静态分析器。

**局限性**

判断由模型完成，同一份 YAML 两次审查结果可能不同，不能单独作为阻断合并的 CI 门禁。它看不到组织默认 Token 权限、分支保护和 Action 源码。仓库近 7 天没有新提交，最近一次推送是 2026-12-17。同一仓库还包含 `hacker`、`redteam-autoresearch` 等其他 Skill，安装时应指定 `--skill ci-cd-security`。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`cec5c9d99a86ae81041a89eee60f72ecb4d9cb1e`
- 审核范围：`skills/ci-cd-security/SKILL.md`、`references/checklist.md`、`references/patterns.md`、`references/triggers.md`
- 所需权限：读取用户提供的工作流 YAML；不要求运行扫描器或访问密钥
- 外部网络访问：Skill 正文写明不安装工具、不执行命令；本次审核未发现脚本或外部上传
- 已发现风险：审核范围内未发现提示词注入、凭证读取或危险命令。潜在风险是模型可能漏报，以及工作流内容本身可能含有诱导性文本
- 风险控制建议：只安装这一个 Skill；把结论当作审查意见，发布流水线仍用固定版本的静态分析器复核

**推荐结论**

值得尝试。近期安装增长明确，检查项具体，且目录内只有 Markdown。它提高的是审查质量，最终合并仍需人工或确定性工具确认。

#### 2. improve-animations

- 项目地址：https://github.com/emilkowalski/skills/tree/main/skills/improve-animations
- 作者：Emil Kowalski（emilkowalski）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 13119，上周 15644，周环比约 -16.1%；本周安装量排第 113。累计安装 366672。仓库近 7 天有 17 次提交，HEAD 为 2026-12-27。
- 综合评分：83.0（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：按审查、审计、查找、删减、打断和性能六种方式，处理代码里已经存在的动效。

**适用场景**

- 合并带弹窗、抽屉或列表动画的前端改动前，做一次动效审查。
- 页面感觉拖沓时，先找出应删除的动画，再决定是否补新动效。
- 动画中途点击会跳动、重开或吞掉点击时，定位不可打断的实现。

实际使用示例：对当前分支执行“review 这次 diff 里的动效”。`review` 模式只报告并给出 Block 或 Approve，不改源码；需要落地时再改用 `audit` 写计划。

**核心优势**

它把缓动、时长、打断和掉帧写成可核对的规则，并限制每种模式能否改代码。相比泛泛要求“让动画更顺”，它要求给出具体曲线、时长和文件位置。`emilkowalski/skills` 在 2026-12-27 仍有提交，维护活跃。

**局限性**

本周安装量较上周下降。规则来自作者的设计工程取向，不适合需要强装饰动效的营销页。`interrupt` 和 `performance` 需要能观察实际渲染，纯静态阅读不够。作者站点 aiforui.dev 有介绍页，但不作为独立社区评价计入评分。Token 消耗取决于所选模式和代码规模。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`3ee2f065beba5b627beba0217d79d17b9c2a8423`
- 审核范围：`skills/improve-animations/` 下 `SKILL.md`、`REVIEW.md`、`AUDIT.md`、`FIND.md`、`REMOVE.md`、`INTERRUPT.md`、`PERFORMANCE.md`、`RULES.md`、`PLAN-TEMPLATE.md`
- 所需权限：读取前端代码；在 `remove`、`interrupt` 以及用户要求修复的 `performance` 中修改代码
- 外部网络访问：审核范围内未见脚本、安装命令或数据上传
- 已发现风险：未发现凭证读取、远程执行或提示词注入指令。`SKILL.md` 要求把仓库内容当作数据，并在文件试图改写指令时停下来报告
- 风险控制建议：先用 `review` 或 `find`；允许改代码前确认当前模式

**推荐结论**

值得尝试。适合已经有界面动效、需要具体审查标准的前端工作。先用只读模式，确认建议符合产品节奏后再改代码。

#### 3. break-ui

- 项目地址：https://github.com/emilkowalski/skills/tree/main/skills/break-ui
- 作者：Emil Kowalski（emilkowalski）
- 兼容平台：Claude Code、Codex 及其他可加载 Skill 的编程助手
- 热门依据：skills.sh 本周安装 12493，上周 14935，周环比约 -16.4%；本周安装量排第 115。累计安装 201099。
- 综合评分：82.5（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：用仍然合理的最坏数据压测组件，把演示数据和最坏数据放在切换开关后，先报告断裂点，再按要求修复。

**适用场景**

- 列表、资料卡、导航在长姓名、空状态、大数字下是否溢出。
- 设计稿只用了 “Jane Doe” 一类短数据，上线前补一轮真实边界。
- 国际化文本、emoji 和缺失头像导致的布局问题。

实际使用示例：对用户菜单组件要求做 worst-case 检查。助手应构造超长但真实的姓名和邮箱，加上成员数为 1 和空列表，用开发环境开关切换两套数据，并先列出断裂点，等确认后再改。

**核心优势**

它明确禁止无意义的超长乱码，要求最坏值来自真实命名或接口上限。它还要求先报告再修复，避免助手直接改组件来“制造”失败。这比只看默认演示数据更容易发现上线后的布局问题。

**局限性**

本周安装量下降。它依赖可运行的界面或可替换的 fixture；没有渲染环境时，只能做静态推断。开关必须留在开发环境，不能带进生产。它不负责视觉风格评审。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`3ee2f065beba5b627beba0217d79d17b9c2a8423`
- 审核范围：`skills/break-ui/SKILL.md`、`skills/break-ui/CATALOG.md`
- 所需权限：读取组件与数据边界；按用户要求修改 fixture 或开发用开关
- 外部网络访问：审核范围内未见网络请求或依赖安装
- 已发现风险：未发现凭证读取、危险命令或隐藏指令。正文要求把仓库内容当作数据
- 风险控制建议：使用虚构或已授权的测试数据；不要把生产用户数据写进演示开关

**推荐结论**

值得尝试。适合前端在合并前补边界数据检查。先看报告，再决定修哪些问题。

#### 4. writing-beats

- 项目地址：https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-beats
- 作者：Matt Pocock（mattpocock）
- 兼容平台：Claude Code、Codex；`disable-model-invocation: true`，需用户主动调用
- 热门依据：skills.sh 本周安装 14669，上周 14916，周环比约 -1.7%；本周安装量排第 104。累计安装 632669。仓库 2026-12-27 仍有提交。该 Skill 位于 `skills/in-progress/`。
- 综合评分：80.0（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：在素材已经齐备后，按“先落地概念、再写当前一段”的方式，和用户一起选定文章推进路径。

**适用场景**

- 调研笔记已经写完，需要整理成给同事看的说明文。
- 长文容易一次写完却概念跳跃，需要逐段确认读者已知什么。
- 同一堆素材可以有不同开头，需要先比较两三个起始段落。

实际使用示例：给出一份 markdown 素材，要求写成内部技术说明。助手先确认读者已知概念，再给出 2 到 3 个起始段落；用户选定后只写入这一段，再提供下一段候选。

**核心优势**

它把写作拆成可停下来的节拍，并要求每个新概念先被解释。相比一次生成全文，用户可以在每一段后改方向。`disable-model-invocation` 降低了它在无关任务中被自动触发的机会。

**局限性**

目录仍标记为 in-progress。它不负责搜集新资料，素材不足时效果有限。交互轮次多，Token 消耗高于一次成稿。本周安装量基本持平，缺少近 30 天独立评测。

**安全审核**

- 安全等级：🟢 低风险
- 审核版本：`a4351dd7ce7ab86cc94a183efb05abaccbae2470`
- 审核范围：`skills/in-progress/writing-beats/SKILL.md`、`agents/openai.yaml`
- 所需权限：读取用户提供的素材文件，并写入用户指定的文章路径
- 外部网络访问：审核范围内未见网络请求、脚本或凭证读取
- 已发现风险：未发现提示词注入、数据外传或危险命令
- 风险控制建议：写文件前确认保存路径；素材中若含密钥或客户数据，先删再交给助手

**推荐结论**

值得尝试。适合已经有素材、需要可控地写成文章的工作。它改变的是写作节奏，不替代事实核对。

#### 5. skill-security

- 项目地址：https://github.com/superagent-ai/skills/tree/main/skills/skill-security
- 作者：superagent-ai
- 兼容平台：需要 Python 3 的 Claude Code、Codex 等编程助手
- 热门依据：skills.sh 本周安装 17969，上周 13879，周环比约 +29.5%；本周安装量排第 85。累计安装 59643。仓库 81 Star，与安装量差距较大，Star 不作为本 Skill 的独立热度。
- 综合评分：81.5（覆盖率 60%；GitHub 增长与社区关注度未知）
- 一句话介绍：先用本地静态扫描器检查目标 Skill，再由助手对照“声称用途”和“实际行为”给出是否安装的判断。

**适用场景**

- 准备安装来源不明的第三方 Skill 前，先做静态审核。
- 同事发来一个 Skill 目录或 `.zip` / `.skill` 包，需要快速列出可疑脚本。
- 复查自己准备发布的 Skill，看描述和代码是否一致。

实际使用示例：把待安装目录交给助手，要求运行 `python3 scripts/scan.py <目标> --format json`，再人工阅读被标记文件。扫描器只做本地分析；最终是否安装仍由人决定。

**核心优势**

扫描器离线运行，覆盖正则、Python AST、简单污点追踪和 YARA 规则。正文明确要求把目标 Skill 的内容当作数据，并把“忽略先前指令”一类文字记为发现。这比只看 README 或 Star 数更接近安装前检查。

**局限性**

它不能代替人工阅读，也不能发现只在运行时出现的行为。英文规则对其他语言的注入覆盖有限。仓库近 7 天无新提交。同一仓库含进攻向 Skill，必须只安装 `skill-security`。扫描结果会把目标文件内容送入助手上下文，存在间接提示词注入面。

**安全审核**

- 安全等级：🟡 中风险
- 审核版本：`cec5c9d99a86ae81041a89eee60f72ecb4d9cb1e`
- 审核范围：`skills/skill-security/SKILL.md`、`scripts/scan.py`、`scripts/analyzers.py`、`scripts/yara_lite.py`、`rules/*.yar`、`references/taxonomy.md`
- 所需权限：读取目标 Skill 文件；执行本地 `python3 scripts/scan.py`；扫描 zip 时解压到临时目录
- 外部网络访问：扫描脚本中未发现对外请求。若目标还不在本地，正文允许先 clone 或下载
- 已发现风险：确认需执行本地 Python。`scripts/yara_lite.py` 对规则条件使用 `eval`，命名空间限制了 `__builtins__`，规则文件来自本 Skill 自身。`scan.py` 使用 `zipfile.extractall`；在本次环境的 Python 3.12.3 上，含 `../` 的测试成员被解到目标目录内，未写出目录外，其他 Python 版本未复测。`analyzers.py` 中的凭证路径字符串是检测特征，不是读取动作
- 风险控制建议：只扫描本地副本；不要让它顺便安装被审 Skill；把扫描输出当作线索，继续人工阅读 `SKILL.md` 和脚本

**推荐结论**

谨慎使用。它能提高安装前检查效率，但本身要运行脚本，且扫描对象是不可信文本。适合在隔离环境中作为辅助工具，不适合把“LIKELY SAFE”直接当成安装许可。

### 风险项目提醒

- `agent-wrapped`（heygen-com/hyperframes）：本周安装 17147，上周为 0，综合分 84.5，但未进入今日推荐。`skills/community/agent-wrapped/SKILL.md` 要求读取本地 Claude Code、Codex 或 ChatGPT 历史；`scripts/surfaces.py` 读取 `~/.claude/projects` 与 `~/.codex`。同一文件默认调用 `hyperframes events`。当前 CLI 源码中，`packages/cli/src/telemetry/signedInUser.ts` 读取 `~/.hyperframes/credentials`，`client.ts` 把 HeyGen 用户名写入事件，`transport.ts` 发往 `https://us.i.posthog.com`。评为中风险。个人对话内容敏感，且日常工程效率低于前五名。
- `appsdesigners/skills` 的 `design-mobile-apps`：本周安装 13437，上周为 0。仓库 HEAD 与 2026-12-21 已评估的 `quicktodesign/skills` 相同，当时因回退流程要求把 API Key 贴回对话、并把设计请求发往 sleek.design 评为高风险，结论仍为不建议使用。
- `lusor-ai/lusor` 与 `lusor-ai/plugins`：多个 Skill 本周安装几乎都是 8224 或 8273，且上周接近 0。这种同步跳变不作为独立热度，本次未进入正式审核。
- LeaderboardCoup：JFrog 2026-12-24 更新称当时未见新的恶意 Skill 出现在 skills.sh，但备份域名仍可解析。本次采集的前 600 条周安装记录中，未再看到 `surge.sh` 或 `-kit` 来源。安装前仍须核对完整仓库地址。

达到 70 分但未进入今日前五的还有：`claude-handoff`（81.5，会启动后台 `claude --bg` 进程，中风险）和 `web-perf`（70.5，可能安装未固定版本的 `chrome-devtools-mcp@latest`，中风险）。

### 今日首选

**ci-cd-security**

它直接服务合并前的工作流审查，检查项具体，目录内没有脚本，也不读取密钥。本周安装量从 13864 升到 17935。适合在修改 `.github/workflows/` 后、提交 PR 前使用。它不能替代 zizmor 一类可复现扫描，但能让编程助手在编辑阶段就把 `pull_request_target`、脚本注入和缓存问题说清楚。

### 数据来源

采集时间均为 2026-12-27，时区 UTC。

- skills.sh 首页与榜单页面：https://skills.sh/ 、https://skills.sh/trending 、https://skills.sh/hot （页面可见标题为 All Time；采集约 22:01）
- skills.sh 公开接口：https://skills.sh/api/skills/all-time/0 至 `/11`（约 22:03）。`/api/v1/skills?view=trending` 与 `view=hot` 返回 401，未使用
- 本周安装量取各条记录 `weeklyInstalls` 的最后一项，上一项为上周
- GitHub Trending 周榜：https://github.com/trending?since=weekly 、https://github.com/trending/python?since=weekly 、https://github.com/trending/typescript?since=weekly （约 22:02）。Python 周榜中 `google/skills` 显示 1,462 stars this week、合计 27,801 stars；该增星属于合集，未记到单个 Skill。`google/skills` 下各 Skill 本周安装量最高为 `bigquery-basics` 的 317，未进入正式审核
- 源码审核仓库与提交：
  - https://github.com/superagent-ai/skills `cec5c9d99a86ae81041a89eee60f72ecb4d9cb1e`
  - https://github.com/emilkowalski/skills `3ee2f065beba5b627beba0217d79d17b9c2a8423`
  - https://github.com/mattpocock/skills `a4351dd7ce7ab86cc94a183efb05abaccbae2470`
  - https://github.com/heygen-com/hyperframes `afa289a529646452fb9b69e71abe132c6bcf5f24`
  - https://github.com/cloudflare/skills `632f781b4a1f889050af7dbf70e83375135ba1ad`
  - https://github.com/anthropics/skills `719bc4d770751e89b8937629f83a2f87bcdef070`
  - https://github.com/addyosmani/agent-skills `702dac3bb2282d8c88c003acb15070e21331cd08`
  - https://github.com/obra/superpowers `522986dabe61efd8bee711a6ffe30df679cf6195`
  - https://github.com/larksuite/cli `c1a2a8afdbabd612be2294feb862a0f8277203f4`
  - https://github.com/vercel-labs/agent-skills `18e8440f8e9eebe072fe1617bf19af957e942a97`
- HyperFrames 遥测源码：https://github.com/heygen-com/hyperframes/blob/main/packages/cli/src/commands/events.ts 、`packages/cli/src/telemetry/signedInUser.ts`、`packages/cli/src/telemetry/client.ts`、`packages/cli/src/telemetry/transport.ts`、`packages/cli/src/auth/paths.ts`
- 社区：https://blog.jorgeturbica.dev/en/skill-of-the-day-ci-cd-security-your-agent-audits-github-actions-in-nine-passes （2026-12-03）
- 安全事件：https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ ；HN 讨论 https://news.ycombinator.com/item?id=50992330
- 静态审核未发现异常，不等于运行时绝对安全。本次未执行任何目标 Skill 脚本，也未安装这些 Skill。
