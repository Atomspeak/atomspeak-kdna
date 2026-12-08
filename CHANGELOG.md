# 更新记录（CHANGELOG）

本文件记录《极简沟通判断系统》（`asset:minimalist-communication-system`）各正式版本的内容更新与文件校验信息。历次版本的归档文件可在 [GitHub Releases](https://github.com/Atomspeak/atomspeak-kdna/releases) 下载，并使用 `kdna diff` 查看任意两版之间的精确差异。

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

当前 `v1.0.x` 系列专注保持 **6 章 × 30 条核心主干**的清晰与纯粹；亲密关系、家庭代际与职场协作等具体场景延伸，将在作者逐条审定后考虑以独立场景扩展包或 `v1.1.0` 发布。
