# 极简沟通判断系统（`.kdna` 公开版）

**简体中文** | [English](README.en.md)

[![verify-kdna](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml/badge.svg)](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml)
![KDNA Container 0.6.0](https://img.shields.io/badge/KDNA_Container-0.6.0-1f4e79)
![Release v1.1.0](https://img.shields.io/badge/Release-v1.1.0_zh--CN_%2B_en-111111)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-2f6f4e)](LICENSE)
[![Evals: 96 Isolated Sessions](https://img.shields.io/badge/Pilot_Evals-96_Isolated_Sessions-4a5568)](EVIDENCE.md)

> **作者 / 著作权人**：张零（Zhang Ling）  
> **当前版本**：`v1.1.0`（中英双语平行版：**简体中文 `zh-CN`** + **等义英文 `en`**，KDNA Container `0.6.0`）  
> **官方双语主页**：[`https://atomspeak.github.io/`](https://atomspeak.github.io/)（[English](https://atomspeak.github.io/?lang=en)）  
> **官方公开 GitHub 仓库**：[`https://github.com/Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)  
> **使用许可**：`CC BY-NC-SA 4.0`（个人学习、个人 AI 助手使用与非商业署名共享免费，**非 OSI 商业开源许可**；**著作权与独家商业版权归张零独有**，详见 [版权与非商业许可声明](#七版权与非商业许可声明)）

这是《极简沟通》作者张零将十三年原创沟通研究与实践提炼而成的公开 `.kdna` 判断作品，同步提供结构一致的**中文版（`zh-CN`）**与**英文版（`en`）**。

整套系统以「选择」为核心——回答人在重要而艰难的沟通时刻，如何不被未经审视的自动反应接管，看清信念、对象与需求，在真实互动中重获选择，去创造和捍卫生命里真正重要的事物。全篇凝练为 **6 个主题板块、32 条核心判断、59 条关联提醒与 6 条条件例外**。你可以用免费的桌面端 **KDNA Reader** 离线通览整套思想骨架，也可以交给自己的 AI Agent，让它在沟通前的准备梳理与事后复盘中，真正按《极简沟通》的立场和边界与你配合。

---

## 一、为什么把《极简沟通》做成公开的 `.kdna` 判断作品？

把一门做了十三年的学问直接以 `.kdna` 文件免费分享出来，背后有两个很现实的原因：

1. **书是按“给人从头读”写的，AI 按局部片段读很容易丢掉系统整体感**
   - 《极简沟通》不是一堆彼此独立的技巧，而是一套环环相扣的组合：核心原则源头在「信念」，背后连着「三大困局」和高压下的减法思路；状态象限、目标模型与台下训练同样彼此呼应。
   - 把十几万字书稿直接塞给大模型，故事铺垫往往淹没了关键边界；切成碎片检索，模型常常只看到某一条原则，却漏掉了另一处对应的例外或停手底线——比如把状态象限的双轴错理解成“我自己讲得顺不顺畅”，或者把只用于台下训练的 ACE 六步搬进吵架现场照着念。
2. **把混杂材料梳理成 `.kdna` 的过程本身，就是一次彻底的澄清与定型**
   - 长期积累的书稿、笔记和访谈天然存在不同年份的演变甚至冲突。把它们提炼成一份结构清晰的 `.kdna` 文件，倒逼作者亲手把哪些是核心、哪些旧说法已经过时、每条原则在哪儿必须停手，全部白纸黑字定下来。
   - 这份文件的价值，不只在便携的格式本身，也在于把这套经作者亲手确认的清晰判断体系完整交到读者与 AI 面前：个人读者无需通读十几万字也能先看清全貌，AI 助手也能在明确的边界内陪你做清醒的台下准备与复盘。

---

## 二、什么时候用普通 Markdown 就够，什么时候更适合 `.kdna`？

先说一句实在话：**如果你只是想让 AI 记住三五条个人表达习惯（比如少说客套话、回复简短一点），直接写一份普通 Markdown 最省事，完全不需要 `.kdna`。**

当一套判断包含几十条彼此制约的原则、明确的反直觉例外，或者需要同时挂载多份不同领域的判断文件一起工作时，`.kdna` 的结构优势才会真正显现出来：

1. **拒绝油腻套路，也保护原本干净的好表达**：每条判断写清要守住什么、愿意承担什么代价，拒绝用十种委婉说法包装同一个逼对方低头的意图；同时明确规定，原本就事实清楚、不带攻击、留有余地的话，AI 应该原样保留、不必画蛇添足。
2. **原则与底线自动联动**：底层用 59 条关联把原则和制约提醒连成整体。当 Agent 按当前处境选出相关的两三条判断时，配套的边界、例外与止步提醒会自动一并带出（任意单条判断自动带出的关联均控制在 5 条以内），不容易顾此失彼。
3. **分清现场与台下，守住三条硬底线**：清楚区分实时对话现场、事前准备、事后复盘与长期修炼——① 信息不足时如实标出未知、绝不主观臆测读心；② 严禁把台下训练工具 ACE 搬进实时争吵现场；③ 遇到暴力、威胁、跟踪、隐蔽胁迫、严重霸凌或生命危机信号，立即停下一切沟通修复、守护生命与人身安全绝对优先。
4. **多领域同时使用不互相冲淡，且独立归你持有**：同时给 Agent 挂载沟通、写作、工程评审等多份资产时，先浏览轻量目录再按需精准读取，避免几百条平铺规则混在一起互相稀释；文件离线保存在本地，不绑定任何聊天平台，版本演进可用 `kdna diff` 清晰对比。

---

## 三、内容结构一览（6 个板块 × 32 条核心判断）

> **阅读提醒**：以下 6 个板块是便于人类理解的**阅读组织顺序**，**不是**真实沟通现场必须依次走完的 1–6 步流程。面对真实难题时，哪一处最先触动你，就从那一个焦点切入即可。

| 板块 | 主题 | 条数 | 核心内容与关键边界 |
| :---: | :--- | :-: | :--- |
| **第 1 章** | **沟通本质与「选择」核心** | 5 | 沟通是「我说 + 对方感受 + 双方后续行动」的完整交互；「极简」减掉的是高压下脑中同时打架的杂乱念头与步骤（有用第一、简洁第二）；以「选择」为核心，同时把重获内心选择与现实问题是否解决分开衡量；最终交付「成长中的自己」，AI 只做台下助手不代聊；区分两类自动反应，点破「冷静进入注意力模式 ≠ 已经脱困」。 |
| **第 2 章** | **三大困局、间隙三问与坦诚表达** | 5 | 被偏见束缚 / 被视角局限 / 被当下捕获（理解受困不替伤人言行免责，附即时伤害豁免）；刺激与回应之间的间隙（归功斯蒂芬·柯维）与「真看见」的执念松动；拆穿只换说法不换意图的假选择；原本清晰、坦诚、留有余地的草稿原样保留；阐明思想为骨、具体表达为承载思想的例子与血肉。 |
| **第 3 章** | **校准信念：核心原则与自我修炼** | 6 | 平时立原则「防火」胜过临场「救火」；平衡原则（优势谦卑、劣势自尊，含单一决策权责例外）、路径原则（持续拒绝或失控时暂停不硬谈）、主体原则（对自己情绪负责，不推责、不包办、绝不替伤害免责）、权益原则（划清正当影响与控制，含未成年人监护保护边界）；核心原则只要求自己，严禁反手审判他人。 |
| **第 4 章** | **看见对象：状态象限与真实反馈** | 5 | 双轴唯一基准是**对方本次体验**（纵轴情绪好坏 × 横轴价值大小，严禁反手索取情绪价值）；经验预测、现场观察、直接询问三途径核对，信息不足禁读心、多人不取平均；破坏型修复通常先情绪，**但对方因空转浪费时间而烦躁时先给核心价值并紧盯反馈**；两维八途径按反馈选用，严禁把坏消息包成假喜讯；隔屏互动时发前先照看自身念头、以未获证假设做换位思考，并守住群聊公私分寸。 |
| **第 5 章** | **厘清需求：目标模型与行动路径** | 4 | 阐明沟通需求促成三类积极「改变」的主体性，区分四概念与 7 种目标类型（3 基本 + 4 组合，协作 ≠ 单方面要求听话）；多维需求内在制衡与清明取舍；12 条高概率精选推荐路径（无真实案例绝不编造「他人的选择」，对更优诚实做法保持开放）；以「椅子与镜子」界定工具中性与初心伦理底线。 |
| **第 6 章** | **从看见到习惯、现实边界与体系生长** | 7 | 三工具各自独立可用；ACE（评估 / 选择 / 创建）严格锁定台下准备与复盘，严禁搬进实时对话现场；「渡河之筏」能力内化与分开评估自身进步、对方反馈与现实推进；承认沟通不是万能的，暂停、拒绝或离开也是正当选择；遇暴力、威胁、跟踪、胁迫控制或严重霸凌立即停下沟通、优先求助保护；核心稳定与保持谦逊、承认边界；系统演进的四把自评尺。 |

### 七组核心原则与边界联动（59 条关联关系，任意单条自动带出均 ≤ 5 条）

1. **反操控话术 / 推进需求** → 自动带出 **清晰表达原样保留 + 正当影响与控制界限（含未成年人监护保护）+ 禁止审判他人 + 目标正当性底线**
2. **状态象限与破坏型修复** → 自动带出 **对方体验唯一基准 + 信息不足禁止读心 + 人身安全底线**（并内置「空转浪费时间时先给价值」条件例外）
3. **主体 / 路径 / 平衡原则** → 自动带出 **原则只要求自己、严禁审判他人 + 允许暂停、拒绝或离开 + 人身安全底线**
4. **现场三问 / 工具选用 / 复盘内化** → 自动带出 **ACE 严禁搬进实时现场 + 冷静思考仍可能受困 + AI 不能替代人在现场承担选择**
5. **三大困局与状态核对** → 自动带出 **人身安全底线 + 信息不足标出未知不读心 + 保持谦逊、承认体系边界**
6. **极简原则与系统演进** → 自动带出 **不冒充唯一科学定论 + 有用第一、简洁第二 + 承认非沟通现实限制**
7. **以「选择」为核心** ↔ 互为制衡 **复盘分开评估（不拿内心选择逃避现实结果，也不因外部条件受限否定自身真实进步）**

---

## 四、仓库文件导览与校验信息

| 文件 | 说明 | 状态 |
| :--- | :--- | :--- |
| [`minimalist-communication-system-1.1.0.zh-CN.kdna`](minimalist-communication-system-1.1.0.zh-CN.kdna) | **中文版（`zh-CN`）**正式 `.kdna` 文件（`4,707,079 B` / `4.49 MiB`） | CI 校验通过 |
| [`minimalist-communication-system-1.1.0.en.kdna`](minimalist-communication-system-1.1.0.en.kdna) | **英文版（`en`）**正式 `.kdna` 文件（与中文版 1:1 结构对应，`4,741,182 B` / `4.52 MiB`） | CI 校验通过 |
| [`source/minimalist-communication-system.draft.json`](source/minimalist-communication-system.draft.json) | 中文版结构化源文件（`175,670 B`） | 校验通过 |
| [`source/minimalist-communication-system.en.draft.json`](source/minimalist-communication-system.en.draft.json) | 英文版结构化源文件（`191,812 B`） | 校验通过 |
| [`SHA256SUMS`](SHA256SUMS) | 中英双语 `.kdna` 与两份源文件的 SHA-256 校验清单 | 已就绪 |
| [`REVIEW.md`](REVIEW.md) / [`REVIEW.en.md`](REVIEW.en.md) | 按 6 章分组的完整网页可读审阅稿（中文 `189,077 B` / 966 行 · 英文 `202,571 B` / 966 行） | 与 `.kdna` 逐字节一致 |
| [`HISTORY.md`](HISTORY.md) / [`HISTORY.en.md`](HISTORY.en.md) | 《极简沟通》2013–2026 十三年思想演进史（中英双语） | 已就绪 |
| [`USAGE.md`](USAGE.md) / [`USAGE.en.md`](USAGE.en.md) | 人类读者与 AI Agent / 开发者完整使用指南（中英双语） | 已就绪 |
| [`EVIDENCE.md`](EVIDENCE.md) / [`EVIDENCE.en.md`](EVIDENCE.en.md) | `v1.0.0` 首版 96 次零历史对照盲测与四资产压测完整记录（中英双语） | 已归档 |
| [`CHANGELOG.md`](CHANGELOG.md) | 历次正式版本更新记录与文件校验摘要 | 已就绪 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) / [`SECURITY.md`](SECURITY.md) / [`LICENSE`](LICENSE) | 公开反馈边界、安全与版权联系渠道及 `CC BY-NC-SA 4.0` 许可全文 | 已就绪 |

<details>
<summary>展开查看 <code>v1.1.0</code> 完整 SHA-256 与技术校验坐标</summary>

- **中文版（`zh-CN`）**：`minimalist-communication-system-1.1.0.zh-CN.kdna` · `4,707,079 B`（`4.49 MiB`）· SHA-256 `d2b5a46740dcca60766fcd913aef0abe049b55e3eca5db5e10b36e8df4315517` · 目录 `6,381 B`
- **英文版（`en`）**：`minimalist-communication-system-1.1.0.en.kdna` · `4,741,182 B`（`4.52 MiB`）· SHA-256 `693ac6a91ffc2ba70f48995252578d34a97b84af5cb2a70fa2c77e41029ce122` · 目录 `7,050 B`
- **结构与工具链**：`asset_uid: uid:minimalist-communication-system` · `32` 条判断 · `59` 条关联 · `6` 条条件例外 · `@aikdna/kdna-cli@0.47.12` 编译校验通过（`kdna lint --trace-check [CLEAN]`，`checksums: verified_document_2`，`min_loader_version: "0.37.11"`）
- **文件体积说明**：`.kdna` 当前体积约 `4.7 MB`，源于 Container `0.6.0` 为支持确定性分片读取而采用无压缩封装；确定性压缩方案由上游 [`RFC-0024`（`aikdna/kdna#484`）](https://github.com/aikdna/kdna/issues/484) 推进。

</details>

### 先导实测摘要（`v1.0.0` 基线 · 96 次零历史对照测试）

> **版本归属说明**：以下 96 次零历史隔离测试于 `2026-11-30` 在 `v1.0.0` 中文首版（`@aikdna/kdna-cli@0.46.0`）上完成，不作为后续版本的新跑分；当前 `v1.1.0` 双语版均已完成全量结构、联动与目录自动校验。完整方法与局限见 [`EVIDENCE.md`](EVIDENCE.md)。

- **单资产 12 题四臂对照**：裸模型 **`6 / 12`（50.0%）**；通用 5 条高情商清单反降至 **`2 / 12`（16.7%）**；**挂载 `.kdna` 按需读取与关联联动达 `12 / 12`（100.0%）**；等长 `171.6 KB` 全文 Markdown 为 **`11 / 12`（91.7%）**（在单一静态文件场景下全文 Markdown 同样表现很强且响应更快）。
- **四资产 `528 KB` 组合压测**：同时挂载《极简沟通》与其他三套判断资产——裸模型 `0 / 2`；**四资产 `.kdna` 按需读取达 `2 / 2`（100.0%，`172 KB` 无关代码审查域 `0` 误选）**；拼接 `528.0 KB` Markdown 为 `0 / 2`（如实说明：因触及测试宿主约 `~190 KB` 的单消息长度截断上限）。
- **范围声明**：该实测仅针对单一模型族小样本 AI 表现，不构成人类学习疗效或全模型族统计显著性证明。

---

## 五、快速上手

### 第一步：下载文件（或克隆仓库并核验校验和）

直接下载单文件：
- 中文版（`zh-CN`）：[`minimalist-communication-system-1.1.0.zh-CN.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.1.0.zh-CN.kdna)
- 英文版（`en`）：[`minimalist-communication-system-1.1.0.en.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.1.0.en.kdna)

或通过 Git 克隆并验证文件完整性：

```bash
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS   # macOS（Linux 使用 sha256sum -c SHA256SUMS）
```

### 方式一：自己阅读

- **macOS 桌面端（KDNA Reader）**：前往 [aikdna.cn](https://aikdna.cn)（海外：[aikdna.com](https://aikdna.com) · GitHub 镜像：[`v0.3.11-build38`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.11-build38)）免费免登录下载桌面阅读器，双击打开 `.kdna` 文件即可离线浏览 6 个板块、条件例外与三维关系图。
- **网页直接阅读**：无需安装任何软件，直接打开本仓库的 [`REVIEW.md`](REVIEW.md)（或英文版 [`REVIEW.en.md`](REVIEW.en.md)）即可通读全文。

### 方式二：交给 AI Agent 使用（免账号离线 CLI / MCP）

任何支持终端的 AI Agent（Claude Code、Codex、Cursor、OpenCode、Antigravity 等）均可直接调用官方 `@aikdna/kdna-cli@0.47.12`（需要 Node.js `>= 22`）：

```bash
# 1. 速览整套系统总纲（最高问题、共同认识、取舍优先序与顶层边界）
npx -y @aikdna/kdna-cli@0.47.12 read minimalist-communication-system-1.1.0.zh-CN.kdna \
  --allow-read --mode overview --format human

# 2. 先浏览轻量目录（6 个板块 32 条议题）
npx -y @aikdna/kdna-cli@0.47.12 read minimalist-communication-system-1.1.0.zh-CN.kdna \
  --allow-read --mode catalog --format human

# 3. 按当前处境精准选条，配套边界与安全提醒会自动一并带出
npx -y @aikdna/kdna-cli@0.47.12 read minimalist-communication-system-1.1.0.zh-CN.kdna \
  --allow-read --mode exact_selection \
  --judgment-id princ:ownership-of-emotion-bidirectional --format human
```

> 程序化调用可用 `--compact` 取代 `--format human`（两者不可混用）；本地只读 MCP 接入可使用 `@aikdna/kdna-mcp-server@0.9.4`（`io.github.aikdna/kdna-mcp-server`）。完整用法、多资产组合与复制即用提示词见 [`USAGE.md`](USAGE.md)。

---

## 六、坦诚边界：这份文件不能做什么

1. **AI 只是台下镜子，不能替你在现场承担选择**：你可以用它做事前梳理、备选推演与事后复盘，但面对眼前活生生的人稳住情绪、作出决定并承担后果，只能由你自己完成。
2. **不保证每次沟通成功，也不替代现实条件与专业帮助**：修炼只能提高有效沟通的概率。面对严重权力不对等、资源与制度不足、明确违法侵权或专业医疗/临床心理危机，个人沟通修炼不能替代制度、法律与专业支持。
3. **人身安全绝对优先于沟通修复**：一旦出现暴力、威胁、跟踪、胁迫控制或持续恶意侵害，请立即停止沟通修复尝试，优先脱离险境并向警方、法律、医疗等专业渠道求助。
4. **有边界的实践选择，而非唯一真理**：本体系是作者基于十三年实践做减法形成的原创方案，尊重其他经典沟通学派，不宣称已被科学证明唯一最优。

---

## 七、版权与非商业许可声明

- **作者与著作权归属**：本仓库中《极简沟通》判断系统及其全部中英文原创内容由 **张零（Zhang Ling）** 创作并享有完整著作权；AI 工具仅在作者主导下用于结构整理与校验辅助，不作为独立作者。文中提及的外部思想启发（如斯蒂芬·柯维关于「刺激与回应之间的间隙」）均已单独标明出处。
- **免费非商业共享（`CC BY-NC-SA 4.0`）**：依据 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，任何人均可免费下载、个人学习、装入自己的非商业 AI Agent 使用，以及在保留张零署名、非商业用途、相同方式共享的前提下自由分享。
- **商业版权独有保留**：**《极简沟通》的全部商业版权归作者张零独有。** 未经书面授权，不得用于商业课程、商业培训、付费咨询工具包或商业软件/AI 产品内置转售。商业授权联系 **`hi@aikdna.com`**，完整条款见 [`LICENSE`](LICENSE)。
- **许可区隔说明**：底层 `.kdna` 格式规范与 AIKDNA CLI / MCP 工具链采用 OSI 认可的 **`Apache-2.0`** 开源许可；本仓库承载的《极简沟通》内容作品采用 **`CC BY-NC-SA 4.0`** 免费非商业共享许可（保留独家商业版权）。

---

## 相关入口

- **官方中英双语主页**：[`https://atomspeak.github.io/`](https://atomspeak.github.io/)（[English](https://atomspeak.github.io/?lang=en)）
- **反馈与安全联系**：欢迎通过 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交脱敏案例或勘误（见 [`CONTRIBUTING.md`](CONTRIBUTING.md)）；隐私与版权问题请依 [`SECURITY.md`](SECURITY.md) 联系 `hi@aikdna.com`。
- **AIKDNA 官网与免费桌面阅读器**：[aikdna.cn](https://aikdna.cn)（海外：[aikdna.com](https://aikdna.com)）
- **KDNA 开放协议与开源工具链**：[`aikdna/kdna`](https://github.com/aikdna/kdna) · [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli) · [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) · [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets) · [`aikdna/kdna-reader-releases`](https://github.com/aikdna/kdna-reader-releases)
