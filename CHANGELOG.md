# 更新记录（CHANGELOG）

本文件记录《极简沟通判断系统》（`asset:minimalist-communication-system`）各正式版本的内容更新与文件校验信息。历次版本的归档文件可在 [GitHub Releases](https://github.com/Atomspeak/atomspeak-kdna/releases) 下载，并使用 `kdna diff` 查看任意两版之间的精确差异。

---

## [1.1.0] - 2026-12-22

### 更新说明
- **新增两条核心判断（`6 章 × 32 条核心判断`）**：
  1. **表达与思想的骨肉关系（`diag:wording-as-embodied-example`，归入第 2 章「三大困局、间隙三问与坦诚表达」）**：阐明《极简沟通》拒绝的是脱离真诚的圆滑操控套路，而非排斥具体表达示范——思想、原则与对需求的理解是内在之「骨」，平实自然的示范话术则是承载思想、帮助善意落地的例子与「血肉」，并确立先明其理、言行一致、零虚构填充三条示范分寸；
  2. **隔屏互动与多人群聊公私边界（`quad:async-screen-and-group-boundaries`，归入第 4 章「看见对象：状态象限与真实反馈」）**：针对看不见即时表情与语气的文字沟通及线上群聊，提出「发前向内滤除四种陷阱式信念 + 向外做清醒视作『尚未获证假设』的换位思想实验」，并明确一对一私下分歧不越级抛入多人群聊施压、联系渠道关闭时尊重现实即刻停手。
- **深化目标模型、核心原则与工具观的哲学纵深**：阐明沟通需求的本质是发挥人的主体性促成美好的「改变」（三类改变指向分别落在他人、关系本身与外部共同事务，出于关爱的期盼并非控制）；以「椅子与镜子」界定工具中性与使用者初心责任；阐明十二条路径作为高压现场好记的高概率推荐方向并对更优诚实做法保持开放；点明「真看见」始于对自我笃定的一丝松动、路径耐心与平衡原则自我保护的互锁锋芒，以及单方修炼在关系中的定力与价值。
- **完善安全、监护与生命危机联动（共 `59` 条关联关系、`6` 条条件例外）**：在权益原则中新增未成年人安全监护与他人轻生危机信号的条件例外，并新增 `bound:safety-and-abuse-circuit-breaker -> princ:respect-choice-influence-vs-control` 等 7 条关联关系（全图任意单条判断自动带出的关联条目控制在 `≤ 5` 条），确保面对隐蔽胁迫、未成年人受侵害或生命危机信号时，守护生命与安全保护无条件优先于日常不干涉与保密约定。
- **全卷语言凝练与呼吸感精修**：进一步压缩全部 32 条核心判断主结论篇幅与句子长度，褪去防御性公文措辞，使阅读体验更清朗从容、边界表达更纯粹笃定。

### 文件与校验摘要
- 编译校验工具：`@aikdna/kdna-cli@0.47.12`（双语 `kdna lint --allow-read --closure --trace-check [CLEAN]`）；推荐配合 `@aikdna/kdna-mcp-server@0.9.4` 与 `KDNA Reader v0.3.11-build38` 使用。
- 简体中文：`minimalist-communication-system-1.1.0.zh-CN.kdna`（`4,707,079 B` / `4.49 MiB` · SHA-256 `d2b5a46740dcca60766fcd913aef0abe049b55e3eca5db5e10b36e8df4315517` · 目录 `6,381 B` · `REVIEW.md` `189,077 B` / 966 行）
- 英文版：`minimalist-communication-system-1.1.0.en.kdna`（`4,741,182 B` / `4.52 MiB` · SHA-256 `693ac6a91ffc2ba70f48995252578d34a97b84af5cb2a70fa2c77e41029ce122` · 目录 `7,050 B` · `REVIEW.en.md` `202,571 B` / 966 行）
- `kdna diff`（`1.0.5 → 1.1.0`）：中文 `judgments: +2 -0 ~30 =0; conditions: +2 -0 ~6 =6; relations: +14 -7 ~32 =13; other declarations: +16 -0 ~80 =109`；英文 `judgments: +2 -0 ~30 =0; conditions: +2 -0 ~4 =8; relations: +14 -7 ~27 =18; other declarations: +16 -0 ~73 =116`。

---

## [1.0.5] - 2026-12-08

### 更新说明
- **全篇中英双语表达优化**：经作者逐项审定，在完整保留全部正式概念、30 条核心判断、46 项边界与 5 条条件例外的基础上，进一步统一为平实、克制的日常语言，使人类阅读更流畅、AI 协作同样准确清晰。
- **平衡原则补充人身安全提醒（共 52 条关联关系）**：新增 `bound:safety-and-abuse-circuit-breaker -> princ:balance-dignity-and-humility` 限定关联，明确平衡原则适用于普通人际与职场互动中的不卑不亢；一旦涉及暴力、威胁、跟踪、胁迫控制或严重职场霸凌，应立即转向人身安全保护与外部求助。全图任意单条判断自动带出的关联条目仍保持不超过 4 条。
- **同步更新《十三年演进史》**：更完整地呈现系统整体感与梳理提炼过程本身的价值，与 AIKDNA 开放协议的定位保持一致。

### 文件与校验摘要
- 编译校验工具：`@aikdna/kdna-cli@0.47.7`（`Core 0.37.16` / `Read 0.13.10`）；推荐配合 `@aikdna/kdna-mcp-server@0.8.11` 与 `KDNA Reader v0.3.7-build33` 使用。
- 简体中文：`minimalist-communication-system-1.0.5.zh-CN.kdna`（`3,592,793 B` / `3.43 MiB` · SHA-256 `1cba8163b82617ff3e83381c415391b872c28eb2b7b2d33419ad080c10534443` · 目录 `6,707 B` · `REVIEW.md` `173,643 B` / 896 行）
- 英文版：`minimalist-communication-system-1.0.5.en.kdna`（`3,635,265 B` / `3.47 MiB` · SHA-256 `e1ccb740fdf896f391cec7692b031a5c52127e500966288a30c6cd67dd477b8d` · 目录 `7,464 B` · `REVIEW.en.md` `190,238 B` / 896 行）
- `kdna diff`（`1.0.4 → 1.0.5`）：中文 `judgments: +0 -0 ~30 =0; conditions: +0 -0 ~2 =10; relations: +1 -0 ~8 =43; other declarations: +1 -0 ~36 =152`；英文 `judgments: +0 -0 ~30 =0; conditions: +0 -0 ~1 =11; relations: +1 -0 ~6 =45; other declarations: +1 -0 ~8 =180`。

---

## [1.0.4] - 2026-12-08

### 更新说明
- **优化中文目录问句与跨版本标识**：进一步精简 25 条中文目录问句，使快速浏览与检索更轻快（中文目录缩至 `6,725 B`）；同时在中英双版显式写入资产稳定标识 `asset_uid: "uid:minimalist-communication-system"`，并同步适配 `@aikdna/kdna-cli@0.47.7` 与 `@aikdna/kdna-mcp-server@0.8.11`。30 条判断正文、边界、理由、例外与 51 条关联关系保持不变。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.4.zh-CN.kdna`（`3,509,712 B` · SHA-256 `33d91b45d22977a6235db106edfad98d9899ec7462305f06c6b94c6b2a58878c`）
- 英文版：`minimalist-communication-system-1.0.4.en.kdna`（`3,547,988 B` · SHA-256 `959b943ee8dcacf89ec2aa82a40c3145c79b085bdeb010c25f814ecdd4137f7e`）
- `kdna diff`（`1.0.3 → 1.0.4`）：中文 `judgments: +0 -0 ~25 =5; conditions: =12; relations: =51; other declarations: +1 =187`；英文 `judgments: +0 -0 ~0 =30; conditions: =12; relations: =51; other declarations: +1 =187`。

---

## [1.0.3] - 2026-12-04

### 更新说明
- **完善作品简介与归属说明**：统一调整了中英双语资产内的简介、来源注记、版权归属及仓库展示页表述，以更清晰、克制的读者视角呈现作品；30 条核心判断与 51 条关联关系保持不变。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.3.zh-CN.kdna`（`3,511,586 B` · SHA-256 `9b9a791f165d2ed84fd1cf6700f58502fd411706bffdc624ce85a461c9270223`）
- 英文版：`minimalist-communication-system-1.0.3.en.kdna`（`3,545,518 B` · SHA-256 `9fd5d1f6534b4b23c0e04e1e51b6ef7809152142cd0fb03f7696f0af970996ca`）
- `kdna diff`（`1.0.2 → 1.0.3`，中英一致）：`judgments: +0 -0 ~0 =30; conditions: +0 -0 ~0 =12; relations: +0 -0 ~0 =51; other declarations: +1 -0 ~7 =179`。

---

## [1.0.2] - 2026-12-02

### 更新说明
- **完善四处适用边界与安全关联**：
  1. 在权益原则中补充未成年人与受监护对象的保护边界，明确选择权范围须与其年龄、判断能力及法定安全监护责任相配；
  2. 新增 2 条安全与权益关联提醒（关联关系增至 `51` 条，全图单节点自动联动上限仍严格保持 `≤ 4`）：选用目标模型时自动带出权益原则，分析三大困局遇暴力胁迫时自动带出人身安全底线；
  3. 在状态象限中明确禁止反手向对方索取情绪价值；
  4. 以更清晰的双边界表达 ACE 的台下训练定位（全资产共计 46 项边界、5 条条件例外），并明确区隔底层 `Apache-2.0` 开源工具链与《极简沟通》`CC BY-NC-SA 4.0` 免费非商业公开共享许可。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.2.zh-CN.kdna`（`3,511,879 B` · SHA-256 `261ba83e39364bcb895aa532f28596f4ccc21965a3221a1010d00e87c714aa89`）
- 英文版：`minimalist-communication-system-1.0.2.en.kdna`（`3,546,149 B` · SHA-256 `436e314234dfc09148a3a03d648a77cdead3788c7c5ccc680f5c617ee7bcd683`）
- `kdna diff`（`1.0.1 → 1.0.2`）：中文 `judgments: +0 -0 ~3 =27; conditions: +0 -1 ~0 =12; relations: +2 -0 ~0 =49; other declarations: +1 -0 ~0 =185`；英文 `judgments: +0 -0 ~3 =27; conditions: +0 -1 ~0 =12; relations: +2 -0 ~0 =49; other declarations: +1 -0 ~1 =184`。

---

## [1.0.1] - 2026-12-02

### 更新说明
- **首次推出中英双语 1:1 平行版**：新增与中文版结构完全对应的英文版 `.kdna` 资产；补充台下训练与人机协作的限定关联（增至 `49` 条关联关系），完善内置完整性校验、边界分类（`exclude` / `out_of_domain` / `limit`）、校准理由标记、来源注记及 6 章分组单页审阅稿。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.1.zh-CN.kdna`（`3,308,464 B` · SHA-256 `863bc1a215435256753fa73fdbee6cd2e8ead1ef151a5d1e437cf0417547734c`）
- 英文版：`minimalist-communication-system-1.0.1.en.kdna`（`3,341,820 B` · SHA-256 `268c7a9ee5b13815238e0d8fc46134f09d7fe0ea9fd649edf8a670868673c520`）
- `kdna diff`（`1.0.0 → 1.0.1` 中文）：`judgments: +0 -0 ~11 =19; conditions: +2 -0 ~1 =10; relations: +1 -0 ~0 =48; other declarations: +2 -0 ~55 =128`。

---

## [1.0.0] - 2026-11-30

### 更新说明
- **首次公开发布《极简沟通判断系统》中文版**：将作者张零十三年原创《极简沟通》核心体系整理为 6 章 × 30 条核心判断、48 条关联关系与 6 项条件例外，按 `CC BY-NC-SA 4.0` 协议免费非商业公开共享；本版同时作为 [`EVIDENCE.md`](./EVIDENCE.md) 中 96 次先导对照实测的基线版本。

### 文件与校验摘要
- 简体中文：`minimalist-communication-system-1.0.0.zh-CN.kdna`（`3,109,447 B` · SHA-256 `fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`）

---

## 演进方向

当前 `v1.1.0` 专注保持 **6 章 × 32 条核心主干**的清晰、深邃与纯粹；亲密关系、家庭代际与职场协作等更细分的场景延伸，将在作者逐条审定后考虑以独立专题扩展包持续演进。
