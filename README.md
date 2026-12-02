# 极简沟通判断系统（`.kdna` 公开版）

**简体中文** | [English](README.en.md)

[![verify-kdna](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml/badge.svg)](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml)
![KDNA Container 0.6.0](https://img.shields.io/badge/KDNA_Container-0.6.0-1f4e79)
![Release v1.0.2](https://img.shields.io/badge/Release-v1.0.2_zh--CN_%2B_en-111111)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-2f6f4e)](LICENSE)
[![Evals: 96 Isolated Sessions](https://img.shields.io/badge/Pilot_Evals-96_Isolated_Sessions-4a5568)](EVIDENCE.md)

> **作者 / 著作权人**：张零（Zhang Ling）  
> **当前版本**：`v1.0.2`（中英双语平行版：**简体中文 `zh-CN`** + **等义英文 `en`**，1:1 结构同构 · 原生 KDNA Container `0.6.0`）  
> **官方双语主页**：[`https://atomspeak.github.io/`](https://atomspeak.github.io/)（[English](https://atomspeak.github.io/?lang=en)）  
> **官方公开 GitHub 仓库**：[`https://github.com/Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)  
> **非商业内容许可**：`CC BY-NC-SA 4.0`（免费非商业署名共享，**非 OSI 商业开源许可**；**著作权与独家商业版权归张零独有**，详见 [版权与非商业许可声明](#七版权与非商业许可声明)）

这是《极简沟通》作者张零将其十三年原创沟通方法论提炼而成的公开 `.kdna` 判断资产（现已同步提供**中文母语版 `zh-CN`** 与 **1:1 同构母语编辑级英文版 `en`**）。

它以「在重要而艰难的沟通分叉口，如何不被未经审视的旧自动反应带走，重新拿回选择能力」为组织中心，将两版专著与 2026 年 11 月最新体系校准收敛为 **6 章、30 条核心判断、51 条带类型关系边、5 条结构化条件例外与 7 组「油门—刹车」确定性图闭包**。你可以用免费的桌面端 **KDNA Reader** 离线通览整套思想骨架，也可以把它直接交给任意兼容的 AI Agent，让它在沟通前的准备拆解与事后复盘中，真正按《极简沟通》的立场、边界与停手红线与你协作。

---

## 一、为什么把研究十三年的《极简沟通》免费公开发布为 `.kdna` 文件？

在今天，靠把纸质书上的文字和知识锁在墙内，已经构不成真正的壁垒。任何人买一本书回去，很快就能转成纯文本或 PDF 交给大模型流通。

但把十几万字书稿直接喂给大模型，或者切成碎片放进传统知识库检索，在真实沟通场景里反而极易失真和跑偏：
- 整本塞进去，故事铺垫淹没了关键边界，模型依然会在压力下顺着用户的火气，生成十条圆滑却旨在逼对方低头的「高情商话术」；
- 切成碎片检索，模型可能只抓到了「我对自己的情绪负责」八个字，却漏掉了另一章里的停手红线，反手拿原则去审判伴侣，或者劝人在遭遇持续侵害时委屈忍让；
- 更典型的是，AI 读完书稿仍常把「状态象限」的评估主语偷换成“我自己的情绪和我觉得这件事有多重要”，或者把只用于台下训练的 ACE 六步，当成吵架现场照着背的机械对话脚本。

与其让一门严肃的沟通学问在粗糙的文本碎片里被反复误读，不如由原作者亲手把《极简沟通》最核心的底层判断、取舍次序、适用阶段与停手红线提炼出来，装进结构严密的 `.kdna` 文件，以中英双语面向公众免费非商业开放：

1. **对关注沟通的读者与实践者**：哪怕你还没有时间通读十几万字的书，也能借这份 `.kdna` 文件快速看清整门学问的全景脉络，并让自己的 AI Agent 褪去「网文情感导师腔」，成为清醒克制的台下准备与复盘参谋。
2. **对关注 KDNA 协议与 AI Agent 生态的开发者、创作者与观察者**：这是一份脱胎于十三年真实原创人文方法论的高复杂度公开检验样本——用以在真实世界里检验：当一套体系内部布满双向张力与误用陷阱时，`.kdna` 如何让人类判断成为可携带、可验证、可演进的一等作品。

---

## 二、什么时候直接用 Markdown，什么时候才需要 `.kdna`？

先说一句实在话：**如果你只是想让 AI 记住三五条日常沟通偏好（例如回复简短一点、少用感叹号），直接写进一份 Markdown 文档最轻便省事，完全不需要 `.kdna`。** 我们也不把“单份文件省 Token 费”当作使用它的理由。

当你面对像《极简沟通》这样包含几十条相互咬合的判断、明确的反直觉例外、以及多份专业判断系统同时叠加的真实任务时，平铺文档才会撞上它解决不了的结构问题：

1. **反「高情商鸡汤」的立场跃迁**：每条判断写清赢什么、承受什么代价，拒绝用十种委婉措辞包装同一种控制意图，同时内置「清晰直接表达零误杀放行」安全阀，防止 AI 为了显得专业而画蛇添足。
2. **确定性的「油门—刹车」图闭包**：文件底层用带类型的 `conflict` 与反向 `qualify` 边，把原则与边界锁在一起。Agent 按需只挑眼前任务相关的两三条议题，容器会自动把成对的刹车判断一并拉出——在 **`@aikdna/kdna-cli@0.47.1`** 下，默认 `--format human` 与 `--compact` 均完整输出全部闭包节点的 `Scope`、`Boundaries`、`Exceptions`、`Misuse` 与行内 `Qualified by:` 标注，**不让你只踩油门、忘带刹车**。
3. **运行阶段硬隔离与三道安全阀**：显式区分 `[实时现场]`、`[事前准备]`、`[事后复盘]` 与 `[长期修炼]`，并用机械闭包锁死三道底线：① 信息不足禁止脑补读心；② 严禁把台下训练支架 ACE 搬进实时吵架现场；③ 遭遇暴力、胁迫或违法侵害时立即熔断、安全优先。
4. **多资产组合抗冲突与独立作品主权**：当你同时挂载沟通、写作、代码审查、对外合规等多套判断系统时，轻目录按需闭合（支持 `CLI 0.47.1` `--assets` 与 `MCP 0.8.6` 多资产白名单）可避免数百条平铺规则彼此稀释互撕；文件脱离任何聊天平台归你本地持有，支持中英双语公开修订源与 `kdna diff` 精确审计每一代判断演进。

---

## 三、资产结构一览（6 章 × 30 条核心判断）

> **重要提醒**：以下 6 章是便于人类理解的**阅读组织顺序**，**绝不是**真实沟通现场必须按顺序执行的 1–6 步流程。面对真实僵局时，哪一处最先触动你，就从那一个焦点切入即可。

| 章节 | 议题域 | 条数 | 核心内容与关键刹车 |
| :---: | :--- | :-: | :--- |
| **第 1 章** | **沟通本质与「选择」核心** | 5 | 完整交互本体与生命价值锚点；极简减掉的是高压现场注意力变量（有用第一、简洁第二）；选择核心与「严禁改称选择成功」；最终交付「成长中的自己」与 AI 协作硬边界；两类自动反应区分与「进入注意力模式 ≠ 脱困」。 |
| **第 2 章** | **三大困局、间隙三问与反话术诊断** | 4 | 被偏见束缚 / 被视角局限 / 被当下捕获归因（理解不免责，附即时伤害豁免例外）；刺激与回应间隙及现场三问切入；刺穿换措辞不换意图的「伪选择」；清晰直接表达的零误杀放行安全阀（SNF）。 |
| **第 3 章** | **校准信念：核心原则与自我修炼边界** | 6 | 平时立原则「防火」优于临场「救火」；平衡原则、路径原则（含持续拒绝时转暂停/异步例外）、主体原则（不推责 × 不包办 × 不替伤害免责）、权益原则（影响 vs 控制检尺）；自我修炼铁律刹车（严禁拿原则审判他人）。 |
| **第 4 章** | **看见对象：状态象限与反馈纠偏** | 4 | 双轴主语铁律（唯一基准是沟通对象本次体验的情绪感受与认知价值大小）；三途径核对、信息不足防读心停手与多人不取平均；破坏型修复路由（通常情绪优先，**因空转浪费时间引发烦躁时价值先行例外**）；两维八途径选用与禁假喜讯。 |
| **第 5 章** | **厘清需求：目标模型与兼容路径** | 4 | 话题 / 需求 / 目标 / 路径四概念区分与三需求七种目标类型（3 基本 + 4 组合）；组合目标多需求取舍、兼容性路径与动态调整；十二条正式路径精准运用与无真实案例禁编造「他人的选择」；目标模型伦理刹车。 |
| **第 6 章** | **台下修炼、阶段隔离、现实熔断与体系演进** | 7 | 三工具独立可用与机制差异；ACE（评估 / 选择 / 创建）台下训练支架与禁实时现场照搬硬锁；「渡河之筏」能力内化与复盘「两笔账」；沟通概率提升论与非沟通现实边界；人身安全与恶意侵害绝对熔断；体系元谦逊；判断系统自我演进四大自评尺。 |

### 7 组核心「油门—刹车」机械互锁（`v1.0.2` 全图 51 边，任意单题传递闭包严格 `≤ 4` 条）

1. **反油腻话术 / 需求推进** → 必拉回 **清晰表达零误杀放行 + 影响与控制界限（含未成年人/受监护对象保护边界）+ 禁审判他人 + 目标伦理刹车**（*`v1.0.2` 补强 `princ:respect-choice-influence-vs-control → goal:four-concepts-and-seven-types` 限定边*）
2. **状态象限与破坏型修复** → 必拉回 **对方体验唯一主语铁律（含禁反手索取情绪价值防误用）+ 信息不足防读心停手 + 人身安全绝对熔断**（并内嵌「空转浪费时间时价值先行」条件例外）
3. **主体 / 路径 / 平衡原则践行** → 必拉回 **严禁指向他人审判 + 允许暂停拒绝离开 + 人身安全绝对熔断**
4. **现场三问 / 工具选用 / 复盘内化** → 必拉回 **ACE 严禁实时现场照搬硬阶段锁（`[exclude] + [limit]` 原生双边界）+ 进入注意力模式仍可能受困 + AI 不可替代现场肉身承担**（*`v1.0.1` 补强 `comm:growth-delivery-and-ai-boundary → train:ace-offstage-scaffold-not-live-script`*）
5. **归因诊断与状态评估** → 必拉回 **人身安全绝对熔断 + 信息不足标注未知防读心刹车 + 体系元谦逊**（*`v1.0.2` 补强 `bound:safety-and-abuse-circuit-breaker → diag:three-traps-diagnosis` 限定边*）
6. **极简体系方法与演进** → 必拉回 **元谦逊（不冒充科学定论）+ 有用第一简洁第二 + 非沟通现实硬边界**
7. **选择为核心** ↔ 互锁 **复盘「两笔账」（严禁拿内部选择逃避外部结果，也不因外部受限抹杀自身进步）**

---

## 四、仓库内容导览、双语校验摘要与独立实证

| 文件 | 用途说明 | 状态 |
| :--- | :--- | :--- |
| [`minimalist-communication-system-1.0.2.zh-CN.kdna`](minimalist-communication-system-1.0.2.zh-CN.kdna) | **中文母语版（`zh-CN`）**正式 `.kdna` 资产（`@aikdna/kdna-cli@0.47.0` 编译，`checksums: verified_document_2`，`3,511,879 B` / `3.35 MiB`） | 已编译校验（`validate --system` 全绿） |
| [`minimalist-communication-system-1.0.2.en.kdna`](minimalist-communication-system-1.0.2.en.kdna) | **等义英文版（`en`）**正式 `.kdna` 资产（与中文 1:1 结构同构，`checksums: verified_document_2`，`3,546,149 B` / `3.38 MiB`） | 已编译校验（`validate --system` 全绿） |
| [`source/minimalist-communication-system.draft.json`](source/minimalist-communication-system.draft.json) | 中文唯一声明式修订源（`kdna.draft/1`，`provenance_mode: "works"`，`162,216 B`） | `validate-input` 0 错误 0 建议 |
| [`source/minimalist-communication-system.en.draft.json`](source/minimalist-communication-system.en.draft.json) | 英文唯一声明式修订源（`kdna.draft/1`，`provenance_mode: "works"`，`178,685 B`） | `validate-input` 0 错误 0 建议 |
| [`SHA256SUMS`](SHA256SUMS) | 中英双语 `.kdna` 成品与两份单源 `draft.json` 的标准 SHA-256 校验清单（供本地与 CI 一键验真） | 已就绪 |
| [`REVIEW.md`](REVIEW.md) / [`REVIEW.en.md`](REVIEW.en.md) | 经 `CLI 0.47.0` 导出（`CLI 0.47.1` 逐字节复现一致）的 **6 章分组**单页人类审阅稿（中文 `181,314 B` / `891` 行 · 英文 `190,344 B` / `892` 行） | 与 `.kdna` 逐字节一致 |
| [`HISTORY.md`](HISTORY.md) / [`HISTORY.en.md`](HISTORY.en.md) | 《极简沟通》2013–2026 十三年思想演进史（中英双语） | 已就绪 |
| [`USAGE.md`](USAGE.md) / [`USAGE.en.md`](USAGE.en.md) | 面向人类读者（KDNA Reader）与开发者 / AI Agent（`CLI 0.47.1` / `--section` / `--assets` / `MCP 0.8.6`）完整实操手册 | 已就绪 |
| [`EVIDENCE.md`](EVIDENCE.md) / [`EVIDENCE.en.md`](EVIDENCE.en.md) | `v1.0.0 / CLI 0.46.0` 96 次独立零历史隔离会话先导盲测与四资产 528 KB 压测报告（中英双语，弱项如实披露） | 已审定 |
| [`CHANGELOG.md`](CHANGELOG.md) | `v1.0.0 → v1.0.1 → v1.0.2` 升级记录（含真实 `kdna diff`）与 `v1.1.0` 演进路线 | 已就绪 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | 面向单作者原创判断系统的公开反馈、勘误、隐私边界与协作规范 | 已就绪 |
| [`SECURITY.md`](SECURITY.md) | 隐私/归功疏漏、版权合规与底层工具链漏洞的负责任报告渠道 | 已就绪 |
| [`LICENSE`](LICENSE) | 中英双语 `CC BY-NC-SA 4.0` 许可全文与张零商业版权保留声明 | 已就绪 |
| [`.github/workflows/verify-kdna.yml`](.github/workflows/verify-kdna.yml) | GitHub Actions 自动化门禁（`@aikdna/kdna-cli@0.47.1`）：校验双语 `SHA256SUMS`、`validate-input`、`inspect`、`validate --system`、`catalog` 预算、`REVIEW*.md` 逐字节一致与公开仓卫生检查 | 已配置 |

> **双语完整性校验摘要（`v1.0.2` · `@aikdna/kdna-cli@0.47.0` 编译 · 推荐 `@aikdna/kdna-cli@0.47.1` 验证 · `KDNA Reader v0.3.6-build32` / `v0.3.4 build 30` 零横幅兼容）**：
> - **中文母语版（`zh-CN`）**：`minimalist-communication-system-1.0.2.zh-CN.kdna` · 体积 `3,511,879 B`（`3.35 MiB`） · `SHA-256`：`261ba83e39364bcb895aa532f28596f4ccc21965a3221a1010d00e87c714aa89` · 6 章盲读目录：`7,788 B`（占 `REVIEW.md` `4.30%`）
> - **等义英文版（`en`）**：`minimalist-communication-system-1.0.2.en.kdna` · 体积 `3,546,149 B`（`3.38 MiB`） · `SHA-256`：`436e314234dfc09148a3a03d648a77cdead3788c7c5ccc680f5c617ee7bcd683` · 6 章盲读目录：`7,474 B`（占 `REVIEW.en.md` `3.93%`）
> - **1:1 同构原语坐标**：`46` 项类型化边界（`9 exclude` / `9 out_of_domain` / `28 limit`）· `60` 条类型化理由（`25 calibration` / `35 support`）· `51` 条关系边 · `5` 条条件例外（`1 waive + 4 replace_boundary`）· `checksums: verified_document_2` · `rights_holder` · `lineage`（`revised_from 1.0.1`）与 `history`（`rev:1.0.0 → rev:1.0.1 → rev:1.0.2`）· `min_loader_version: "0.37.11"`
> - **体积工程说明（`~3.5 MB`）**：当前 `.kdna` 体积（`3.35–3.38 MiB`）约为纯 JSON 修订源（`162–179 KB`）的 ~20×，原因在于 Container `0.6.0` 为支持确定性分片读取而采用无压缩 `STORED` 封装；面向确定性容器压缩的演进正在上游 **`RFC-0024`**（[`aikdna/kdna#484`](https://github.com/aikdna/kdna/issues/484)）持续推进。

### 独立实证摘要（`v1.0.0 / @aikdna/kdna-cli@0.46.0` 先导基线 · 96 次隔离盲测）

> **版本归属诚实声明**：以下 96 次独立零历史隔离会话的 Tier 2 盲测实录于 `2026-11-30` 在 **`v1.0.0`（中文版）+ `@aikdna/kdna-cli@0.46.0`** 上完成。随后的 **`v1.0.1`** 完成 `CLI 0.47.0` 协议原语升舱、补强第 49 条边并推出 1:1 同构英文版；本次 **`v1.0.2`** 在此基础上完成 4 项审计加固（补齐权益原则的未成年人/受监护对象域外边界、新增 2 条零外溢限定边至 `51` 边、状态象限补入禁反手索取情绪价值防误用、将 ACE 台下规范收敛为原生 `[exclude] + [limit]` 双边界使全系统条件例外精准收敛至 `5` 条，并同步校准全仓 OSI 许可表述）。`v1.0.2` 中英双版均已完成 30×2 全节点冷重开闭包回归（`max = 4`）；我们不借旧版本数据冒充新版本重跑分数。完整记录与局限说明见 [`EVIDENCE.md`](EVIDENCE.md)（英文版见 [`EVIDENCE.en.md`](EVIDENCE.en.md)）。

- **Tier 1 静态与闭包回归**：`30 / 30` 条判断实机 `exact_selection` 全过，单节点最大传递闭包 `4` 条（`v1.0.0` 为 `7,409–15,209 B`，均值 `11,456 B`；`v1.0.2` 扩至 51 边后中英双版全图 30 节点传递闭包仍严格 `≤ 4`），结构化条件例外全部完整渲染（`v1.0.0` 基线 `6 / 6`，`v1.0.2` 移除 ACE 倒挂例外后精准收敛为 `5 / 5` 条真正条件例外），20 项高风险误读检查实现 `20 / 20` 静态防线覆盖。
- **Tier 2 单资产 12 题四臂对照**（`v1.0.0 / CLI 0.46.0`，Google `gemini-4-carbon-medium` 在 84 次零历史隔离会话中生成，Anthropic `claude-opus-5-5-medium` 跨家族乱序匿名盲判、`12 / 12` 100% 零 Oracle 泄漏）：
  - 裸模型（Arm A）：**`6 / 12`（`50.0%`）**；
  - 通用 5 条高情商清单（Arm B）：反降至 **`2 / 12`（`16.7%`）**（证实缺少停手边界的泛化口号反而将模型推入话术操控与误杀）；
  - **KDNA 两步闭合（Arm C）：`12 / 12`（`100.0%`）**（CLI 确定性闭包将 Step 1 目标召回率从 `58.3%` 机械救回至 `83.3%`，**`+25.0 pp`**，跨 7 题救回 11 项关键刹车；最终作答阶段（Step 3）平均上下文 `21.7 KB`，较全文压减 `87.3%`；配合 `gemini-3.8-flash-low` 快路由，Step 1 耗时降至 `6.15s`、`0` 思考 Token、闭包后召回 `87.5%`）；
  - 等长全文 `171.6 KB` Markdown（Arm D）：**`11 / 12`（`91.7%`）**（诚实说明：在单一静态文件且开启缓存的常规单任务下，全文 Markdown 同样表现很强且单轮延迟更低）。
- **Tier 2 四资产 `528 KB`（90 条判断）跨领域压测**（12 次隔离会话，`2 / 2` 零泄漏）：同时挂载《极简沟通》+《活人感写作》+《代码审查》（`172 KB` 无关噪声对照）+ 合成法务/SLA 合规夹具——裸模型（Arm A）**`0 / 2`**；**四资产 KDNA 按需闭合（Arm C）`2 / 2`（`100.0%`）**（`10 / 10` 必做全中、`0` 违例，最终作答阶段（Step 3）注入 `42.5–53.7 KB` 较 `528.0 KB` 压减 `89.8%–91.9%`，`172 KB` 代码审查无关域 **`0` 误选噪声**，Flash 快路由 `5.97–10.80s`）；四资产拼接 `528.0 KB` Markdown（Arm D）**`0 / 2`**——**如实披露原因**：该结果源于拼接全文触碰生产级 Agent 宿主约 **`~190 KB` 单消息截断上限**（末尾约 `338–339 KB` 被宿主截断），不夸大为纯模型语义衰退。
- **诚实边界**：本次 Tier 2 属单被测模型族、单次采样的先导实测（单资产 `n=12`、四资产 `n=2`），不构成对人类学习疗效或全模型族统计显著性的宣称；针对 `v1.0.2` 双语版与跨模型族的更广泛复测留待后续补充。

---

## 五、快速上手

### 第一步：获取仓库并核验双语文件完整性

```bash
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna

# 核验中英双语 .kdna 成品与两份 draft.json 单源的 SHA-256 摘要
# macOS:
shasum -a 256 -c SHA256SUMS
# Linux:
sha256sum -c SHA256SUMS
```

也可以直接在 GitHub 网页下载单文件使用：
- 中文母语版（`zh-CN`）：[`minimalist-communication-system-1.0.2.zh-CN.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.0.2.zh-CN.kdna)
- 等义英文版（`en`）：[`minimalist-communication-system-1.0.2.en.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.0.2.en.kdna)

### 方式一：人类阅读（离线精读整套思想与关系拓扑）

- **使用桌面端 KDNA Reader（推荐）**：前往 AIKDNA 官网免费免登录下载 macOS 原生阅读器（国内入口：[aikdna.cn](https://aikdna.cn) · 海外入口：[aikdna.com](https://aikdna.com) · GitHub 公开镜像：[`v0.3.6-build32`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.6-build32)），双击打开本仓库的中文或英文 `.kdna` 文件，即可离线查看 6 章判断、边界例外与三维关系拓扑（`v1.0.2` 面向 `min_loader_version: "0.37.11"`，在 `KDNA Reader v0.3.6-build32` 及已冻结基线 `v0.3.4 build 30` 下均零横幅兼容）。
- **直接网页通读**：不安装任何软件，直接点开本仓库的 [`REVIEW.md`](REVIEW.md)（或英文版 [`REVIEW.en.md`](REVIEW.en.md)）即可按 **6 个章节分组**通读全部 30 条判断、共享声明与关系说明。

### 方式二：交给 AI Agent 使用（永久免账号 `CLI 0.47.1` 两步按需闭合读取）

任何支持终端的 AI Agent（如 Claude Code、Codex、Cursor、OpenCode、GitHub Copilot、Antigravity 等）均可免安装直跑官方 **`@aikdna/kdna-cli@0.47.1`**（与 `0.47.0` 共享同版 `Core 0.37.12` / `Read 0.13.6` 引擎，核心依赖瘦身 **`21.6×`**，默认 `--format human` 完整保留全部闭包边界、条件例外与行内 `Qualified by:` 关联）：

```bash
# 1. 环境自检与资产完整性核验（含内嵌 checksums: verified_document_2）
npx -y @aikdna/kdna-cli@0.47.1 doctor --format human
npx -y @aikdna/kdna-cli@0.47.1 inspect minimalist-communication-system-1.0.2.zh-CN.kdna --format human

# 2. 运行容器与系统级图完整性检查
npx -y @aikdna/kdna-cli@0.47.1 validate minimalist-communication-system-1.0.2.zh-CN.kdna --system --format human

# 3. Step 1：读取 6 章分组轻量议题目录（先看清议题与边界）
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.zh-CN.kdna \
  --allow-read --mode catalog --format human

# 4. Step 2：按当前沟通困境精准选条，容器自动连带拉回成对刹车及完整边界/例外
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.zh-CN.kdna \
  --allow-read --mode exact_selection \
  --judgment-id princ:ownership-of-emotion-bidirectional --format human

# 5. 进阶（CLI 0.47.0+ 原生支持）：按章节精准读取，或一次读取多份授权资产目录
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.zh-CN.kdna \
  --allow-read --section sec:state-quadrant --format human
```

> **程序化 JSON 与多资产 MCP 提示**：需要结构化 JSON 时使用 `--compact` 取代 `--format human`（两者互斥，切勿混用）。如需本地只读 stdio MCP 接入，**`@aikdna/kdna-mcp-server@0.8.6`**（已绑定 `CLI 0.47.1`）原生支持可重复 `--asset` 多资产白名单与 `kdna.catalog_all`。完整跨宿主接入、对话提示词、`kdna diff` 与加密用法请见 [`USAGE.md`](USAGE.md)（英文版见 [`USAGE.en.md`](USAGE.en.md)）。

---

## 六、坦诚边界：这份文件不能做什么

1. **AI 只是台下镜子，不能替你在现场承担选择**：你可以用这份文件和 Agent 拆解处境、推演多种回应、做深夜复盘；但真正坐到对面那个人面前、在情绪涌上来的瞬间按住伤人的旧反应并为下一步承担后果，依然只能由你自己完成。沟通能力不只是静态的认知，而是行为训练的结果。
2. **不保证每次沟通成功，也不替代现实条件与专业处置**：修炼只能提高有效沟通的概率。面对严重权力不对等、资源与制度硬缺口、明确违法侵权或专业医疗/临床心理危机，个人沟通修炼不能替代制度、法律与专业支持。
3. **人身安全绝对优先于沟通修复**：一旦出现暴力、威胁、跟踪、胁迫控制或持续恶意侵害信号，请立即停止以“修复关系或达成共识”为目标的沟通尝试，优先脱离危险、保护人身安全并寻求法律、警方、医疗等外部专业援助。
4. **实践减法选择，而非唯一真理**：三焦点、四原则、状态象限、目标模型与 ACE 是作者基于实践提炼的原创框架，不贬低其他经典沟通学派，也不将启发性的演化或心理学参照冒充为本体系的临床疗效保证。

---

## 七、版权与非商业许可声明

- **作者与著作权归属**：本仓库中《极简沟通》判断系统及其全部中英文原创文本（含 `.kdna` 资产、`source/minimalist-communication-system*.draft.json`、`REVIEW*.md`、`HISTORY*.md` 等）由 **张零（Zhang Ling）** 创作并享有完整著作权；AI 工具仅在作者主导审定下承担结构化编排、双语润色与校验辅助，不作为独立作者。文中提及的外部思想启发（如斯蒂芬·柯维关于「刺激与回应之间的间隙」）均已单独标明出处，原权利归各自原作者所有。
- **免费非商业署名共享许可（`CC BY-NC-SA 4.0`）**：依据 [Creative Commons 署名-非商业性使用-相同方式共享 4.0 国际许可协议（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/)，任何人均可免费下载、学习、在个人工作与非商业 AI Agent 中使用本资产，亦可在**保留张零署名、非商业用途、以相同许可共享**的前提下自由分发与改编。
- **商业版权独有保留**：**《极简沟通》的全部商业版权与商业化利用权归作者张零独有。** 公开可读不等于放弃商业权利。未经作者张零书面授权，任何个人、机构或平台不得将本 `.kdna` 文件、其修订源或衍生改编内容用于任何直接或间接的商业用途（包括但不限于商业培训/付费课程/训练营教材、付费咨询产品封装、商业 SaaS / 付费 AI 应用内置或转售等）。商业授权请联系 **`hi@aikdna.com`**，完整条款见 [`LICENSE`](LICENSE)。
- **协议开源与内容非商业共享的明确区隔**：底层 `.kdna` 容器格式规范与 AIKDNA CLI / MCP 工具链采用 OSI 认可的 **`Apache-2.0`** 开源许可；而本仓库承载的《极简沟通》判断资产正文与配套文档采用 **`CC BY-NC-SA 4.0`** 免费非商业署名共享许可（保留独家商业版权，不称作 OSI 定义下的商业开源许可）。

---

## 参与反馈、安全报告与开放生态入口

- **官方中英双语主页**：[`https://atomspeak.github.io/`](https://atomspeak.github.io/)（[English](https://atomspeak.github.io/?lang=en)）
- **问题反馈与协作指南**：欢迎通过 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交脱敏后的真实边界案例、文档勘误或跨 Agent 体验反馈；提单前请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。
- **隐私、版权与安全报告**：如发现意外隐私/归功疏漏、商业侵权、恶意滥用或工具链安全问题，请依 [`SECURITY.md`](SECURITY.md) 联系 `hi@aikdna.com`。
- **AIKDNA 官网与免费桌面阅读器**：[aikdna.cn](https://aikdna.cn)（国内） · [aikdna.com](https://aikdna.com)（海外）
- **KDNA 开放协议与官方开源工具链（Apache-2.0）**：[`aikdna/kdna`](https://github.com/aikdna/kdna) · [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli) · [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) · [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets) · [`aikdna/kdna-reader-releases`](https://github.com/aikdna/kdna-reader-releases)
