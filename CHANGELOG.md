# 更新记录（CHANGELOG）

本文件记录《极简沟通判断系统》（**Atomspeak Judgment System**，`asset:atomspeak`，跨版本稳定标识 `asset_uid: uid:minimalist-communication-system`）各正式版本的内容更新与文件校验信息。历次版本的归档文件可在 [GitHub Releases](https://github.com/Atomspeak/atomspeak-kdna/releases) 下载，并使用 `kdna diff` 查看任意两版之间的精确差异。

---

## [1.2.0] - 2026-12-26

### 更新说明

- **体系结构自然演进至 `7 章 × 34 条核心判断`、`68 条关联关系`与 `6 条条件例外`**：不再受旧版章节或条数数字拘束，依第一性认知结构将原第 6 章清晰拆分为「第 6 章：知行合一（三工具切入、台下 ACE 与渡河之筏）」与「第 7 章：现实边界、安全底线、科学谦逊与体系演进」，并新增 2 条独立承重判断：
  1. **人情温度与真道歉（`diag:human-warmth-and-real-apology`，第 2 章）**：明确反对操控套路绝不消灭日常寒暄、公开场合留面子、铺台阶与非原则审美下的善意体贴，划清出于珍惜担责的「真道歉」与眼里无人的「策略性假道歉」界线；英文版自然融入跨文化日常表达分寸；
  2. **科学实证谦逊与日常不掉书袋（`meta:science-grounding-and-no-pedantry`，第 7 章）**：确立科学实证只做安静地基与透明边界、面对真实情绪困扰绝不主动抛出论文或脑区术语、仅在被主动追问时诚实说明机制共振与局限并剔除流行伪科学。
- **核心概念消歧、实用边界与最高北极星升级**：
  - 最高问题明确「用沟通去创造和捍卫生命里真正重要的事物」，纳入沟通作为双人意义共同生成的过程；
  - 清晰界分唯一一类「自动反应」（由三大困局牵引、未经审视的旧反应）与经行为训练内化的「习惯性模式下的新习惯」；
  - 在「AI 边界与表达示范」中明确重大人生决断（分手、离婚、决裂、冲动辞职）绝不由 AI 代写或代改待发定稿；
  - 阐明体系不另设倾听工具的原因（倾听是打碎四种陷阱式信念后自然发生的地基）；
  - 精确锁定状态象限衡量「我和对方这一次具体沟通的状态」、双轴坐标与顺逆时针圆周方位（无颜色标签、无第五状态），以及「标尺在对方、判断主体依然是你，精髓在于突破自我、看见对象」；
  - 明确目标模型三需求与七类型为向内探索的稳定骨架（「被理解」归入连接）、十二条路径保持开放演进（「重置固有认知」绝非说教、「真诚地表达欣赏」发自内心）；
  - 明确三工具严格平级独立，ACE 绝非第四个工具、脱离三工具则失去意义，且「准备资源」立体具身涵盖内在状态、姿态、时机与安全场域；
  - 补强精力极简与视角转身选择，完善跨境危机安全原则（脱离前不摊牌、不抛下幼童、静音联络、严守当地真实渠道、不以口头保证替代专业安全计划）；
  - 确立体系「变与不变」三层同心圆（内环第一性内核 / 中环框架工具 / 外环开放演进）与终极进化北极星（分子/分母判据），明确对《非暴力沟通》《关键对话》等经典学派的平等尊重与零概念混同。
- **英文正式正名与公开资产迁移（门面正名 + 底层血缘不断链）**：
  - 英文版资产标题正式正名为 **`Atomspeak Judgment System`**，英文正文与配套文档全面统一采用官方英文名称 **`Atomspeak`**，彻底清理历史破折号泛滥，使英文行文自然克制；
  - 发布文件名与单源草案更名为 `atomspeak-1.2.0.zh-CN.kdna` / `atomspeak-1.2.0.en.kdna` 及 `source/atomspeak.draft.json` / `source/atomspeak.en.draft.json`（`asset_id: asset:atomspeak`）；
  - **底层延续保留 `asset_uid: "uid:minimalist-communication-system"`**，已实机验证 `v1.1.0` 老用户可直接运行 `kdna diff` 与 `kdna activate` 无缝升级不断链。
- **同步新增科学实证总览与修正演进史**：[`EVIDENCE.md`](EVIDENCE.md) / [`EVIDENCE.en.md`](EVIDENCE.en.md) 在完整保留 `v1.0.0` 先导盲测归档的同时新增第二部分（四级证据标准、八大模块已核验同行评审 DOI 机制共振与边界局限、10 条流行伪科学排雷）；[`HISTORY.md`](HISTORY.md) / [`HISTORY.en.md`](HISTORY.en.md) 准确核正四大模块历史诞生顺序与《极简沟通 2.0》出版首发日期。

### 判断 ID 迁移对照表（`1.1.0 → 1.2.0`）

为使公开判断 ID 与最新概念定义及 `@aikdna/kdna-cli@0.48.0` 工艺规范完全一致，本版对两项历史公开 ID 进行一次性规范更名（其余 30 项旧 ID 保持不变，新增 2 项独立 ID）：

| `v1.1.0` 旧判断 ID | `v1.2.0` 新判断 ID | 更名说明 |
| :--- | :--- | :--- |
| `comm:two-auto-reactions-and-attention-trap` | `comm:automatic-reaction-and-attention-trap` | 与体系界分唯一一类「自动反应」vs「习惯性模式下的新习惯」保持一致 |
| `diag:snf-clear-expression-pass` | `diag:preserve-clear-expression` | 去除早期内部缩写残留，改为直白清晰的中立领域命名 |
| *(新增)* | `diag:human-warmth-and-real-apology` | 新增：日常寒暄、公开体面、人情温度与真假道歉边界 |
| *(新增)* | `meta:science-grounding-and-no-pedantry` | 新增：科学实证安静地基、机制共振边界、反伪科学与日常不掉书袋 |

### 文件与校验摘要
- 编译校验工具：`@aikdna/kdna-cli@0.48.0`（双语 `validate-input`、`validate --system`、`lint --closure --trace-check` 全零错误、全零告警 `[CLEAN]`，`max_closure = 5/34 (15%)`）；推荐配合 `@aikdna/kdna-mcp-server@0.10.0` 与 `KDNA Reader v0.3.11-build38` 使用。
- 简体中文：`atomspeak-1.2.0.zh-CN.kdna`（`5,431,489 B` / `5.18 MiB` · SHA-256 `17586e28284192c937b8c376fda098811d78ff47dfd3be93717b6d65fae2e72d` · 目录 `6,550 B` · `REVIEW.md` `213,772 B` / `1,038` 行）
- 英文版：`atomspeak-1.2.0.en.kdna`（`5,465,138 B` / `5.21 MiB` · SHA-256 `e3ad12a123326525525ab1b38afda7ccd5ab63b6730842493e533c3dd4ded768` · 目录 `6,433 B` · `REVIEW.en.md` `223,174 B` / `1,038` 行）
- `kdna diff`（`1.1.0 → 1.2.0`）：中文 `judgments: +4 -2 ~27 =3; conditions: +9 -8 ~0 =6; relations: +12 -3 ~21 =35; other declarations: +27 -10 ~66 =129`；英文 `judgments: +4 -2 ~30 =0; conditions: +9 -8 ~0 =6; relations: +12 -3 ~26 =30; other declarations: +27 -10 ~97 =98`。

---

## [1.1.0] - 2026-12-22

### 更新说明
- **新增两条核心判断（`6 章 × 32 条核心判断`）**：新增 `diag:wording-as-embodied-example`（表达与思想的骨肉关系）与 `quad:async-screen-and-group-boundaries`（隔屏互动与多人群聊公私边界）。
- **深化目标模型、核心原则与工具观的哲学纵深**：阐明沟通需求促成三类积极「改变」的主体性、以「椅子与镜子」界定工具中性、十二条路径的减法定位与开放性，并精修全卷行文。
- **完善安全、监护与生命危机联动（共 `59` 条关联关系、`6` 条条件例外）**：在权益原则中新增未成年人安全监护与他人轻生危机信号条件例外，并新增 7 条关联关系。

### 文件与校验摘要
- 编译校验工具：`@aikdna/kdna-cli@0.47.12`；简体中文归档 `minimalist-communication-system-1.1.0.zh-CN.kdna`（`4,707,079 B` / `4.49 MiB` · SHA-256 `d2b5a46740dcca60766fcd913aef0abe049b55e3eca5db5e10b36e8df4315517`）；英文归档 `minimalist-communication-system-1.1.0.en.kdna`（`4,741,182 B` / `4.52 MiB` · SHA-256 `693ac6a91ffc2ba70f48995252578d34a97b84af5cb2a70fa2c77e41029ce122`）。
- `kdna diff`（`1.0.5 → 1.1.0`）：中文 `judgments: +2 -0 ~30 =0; conditions: +2 -0 ~6 =6; relations: +14 -7 ~32 =13; other declarations: +16 -0 ~80 =109`；英文 `judgments: +2 -0 ~30 =0; conditions: +2 -0 ~4 =8; relations: +14 -7 ~27 =18; other declarations: +16 -0 ~73 =116`。

---

## [1.0.5] - 2026-12-08

### 更新说明
- **全篇中英双语表达优化与平衡原则安全提醒（`52` 条关联关系）**：统一为平实克制的日常语言，并新增平衡原则与人身安全底线的限定关联。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.5.zh-CN.kdna`（`3,592,793 B` · SHA-256 `1cba8163b82617ff3e83381c415391b872c28eb2b7b2d33419ad080c10534443`）；英文版：`minimalist-communication-system-1.0.5.en.kdna`（`3,635,265 B` · SHA-256 `e1ccb740fdf896f391cec7692b031a5c52127e500966288a30c6cd67dd477b8d`）。

---

## [1.0.4] - 2026-12-08

### 更新说明
- **优化中文目录问句与显式写入跨版本稳定标识**：显式写入 `asset_uid: "uid:minimalist-communication-system"`，精简 25 条中文目录问句；30 条判断正文、边界与关系保持不变。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.4.zh-CN.kdna`（`3,509,712 B` · SHA-256 `33d91b45d22977a6235db106edfad98d9899ec7462305f06c6b94c6b2a58878c`）；英文版：`minimalist-communication-system-1.0.4.en.kdna`（`3,547,988 B` · SHA-256 `959b943ee8dcacf89ec2aa82a40c3145c79b085bdeb010c25f814ecdd4137f7e`）。

---

## [1.0.3] - 2026-12-04

### 更新说明
- **完善作品简介与归属说明**：统一调整双语资产内的简介、来源注记与归属表述；30 条核心判断与 51 条关联关系保持不变。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.3.zh-CN.kdna`（`3,511,586 B` · SHA-256 `9b9a791f165d2ed84fd1cf6700f58502fd411706bffdc624ce85a461c9270223`）；英文版：`minimalist-communication-system-1.0.3.en.kdna`（`3,545,518 B` · SHA-256 `9fd5d1f6534b4b23c0e04e1e51b6ef7809152142cd0fb03f7696f0af970996ca`）。

---

## [1.0.2] - 2026-12-02

### 更新说明
- **完善四处适用边界与安全关联**：补充未成年人监护边界、新增 2 条安全与权益关联（共 `51` 条）、明确状态象限禁止向对方索取情绪价值，并细化 ACE 台下双边界。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.2.zh-CN.kdna`（`3,511,879 B` · SHA-256 `261ba83e39364bcb895aa532f28596f4ccc21965a3221a1010d00e87c714aa89`）；英文版：`minimalist-communication-system-1.0.2.en.kdna`（`3,546,149 B` · SHA-256 `436e314234dfc09148a3a03d648a77cdead3788c7c5ccc680f5c617ee7bcd683`）。

---

## [1.0.1] - 2026-12-02

### 更新说明
- **首次推出中英双语 1:1 平行版**：新增英文平行版 `.kdna`，增补台下训练与人机协作限定关联（共 `49` 条），完善内置完整性校验、类型化边界与单页审阅稿。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.1.zh-CN.kdna`（`3,308,464 B` · SHA-256 `863bc1a215435256753fa73fdbee6cd2e8ead1ef151a5d1e437cf0417547734c`）；英文版：`minimalist-communication-system-1.0.1.en.kdna`（`3,341,820 B` · SHA-256 `268c7a9ee5b13815238e0d8fc46134f09d7fe0ea9fd649edf8a670868673c520`）。

---

## [1.0.0] - 2026-11-30

### 更新说明
- **首次公开发布《极简沟通判断系统》中文版**：整理为 6 章 × 30 条核心判断、48 条关联关系与 6 项条件例外，按 `CC BY-NC-SA 4.0` 协议免费非商业公开共享；本版同时作为 [`EVIDENCE.md`](EVIDENCE.md) 第一部分 96 次先导对照实测的基线版本。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.0.zh-CN.kdna`（`3,109,447 B` · SHA-256 `fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`）。

---

## 演进方向

当前 `v1.2.0` 专注保持 **7 章 × 34 条核心主干**的清晰、克制与高信噪比，后续一切演进均对照终极北极星（分子/分母判据）与四把公开标尺审慎筛选；亲密关系、家庭代际与职场协作等细分专题延伸，留待作者逐条审定后以独立专题包或后续版本持续演进。
