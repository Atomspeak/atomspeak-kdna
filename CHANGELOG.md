# 更新日志（CHANGELOG）

本文件记录《极简沟通判断系统》（`asset:minimalist-communication-system`）每个正式公开版本的实质语义变更、协议工具链坐标与制品校验摘要。前序正式发布制品可在 [GitHub Releases](https://github.com/Atomspeak/atomspeak-kdna/releases) 归档获取，并通过 `kdna diff` 提供可核验的逐条差异说明。

---

## [1.0.5] - 2026-12-08

### 摘要
- **作者逐项审定：全资产通俗平实语言打磨（兼顾人类阅读与 AI 协作）**：在完整保留《极简沟通》全部正式术语（三大困局、核心原则、状态象限、目标模型、ACE 自我训练、刺激与回应之间的间隙、渡河之筏、成长中的自己等）、30 条核心判断立场、46 项边界与 5 条条件例外的前提下，系统清理了非本体系的工程/互联网行话与 30 条适用场景开头的中英混排标签，并精简正文末尾的重复性防御措辞，让中英双语版对人类读者更清晰平实、对 AI 助手同样严谨可控。
- **平衡原则补充第 52 条人身安全保护提醒边（`51 → 52` 条边，全图最大闭包严格保持 `≤ 4`）**：新增 `[qualify] bound:safety-and-abuse-circuit-breaker -> princ:balance-dignity-and-humility`，明确平衡原则用于普通互动中的不卑不亢，一旦遭遇暴力、威胁、跟踪、胁迫控制或严重职场霸凌，不再停留在「劣势中保持自尊」的姿态调整，立即转向人身安全保护与外部求助。更新后关系网络为 **`52` 条类型化边**（`conflict` 5 / `qualify` 29 / `support` 4 / `complement` 14，仅 `princ:balance-dignity-and-humility` 闭包 `3 → 4`，其余 29 条零外溢，传递闭包分布 `size 1: 7 / size 2: 4 / size 3: 2 / size 4: 17`）。
- **双语 `kdna lint [CLEAN]` 与最新工具链坐标**：由 **`@aikdna/kdna-cli@0.47.7`**（`Core 0.37.16` / `Read 0.13.10`）编译校验，中英双版均实现 **`kdna lint [CLEAN]`（0 系统告警 / 0 工艺建议 / 闭包 max `4/30` / max hops `3`）**，同步校准《十三年演进史》中关于局部片段、系统整体感与提炼过程本身价值的表述。
  - 简体中文：`minimalist-communication-system-1.0.5.zh-CN.kdna`（`3,592,793 B` / `3.43 MiB` · SHA-256 `1cba8163b82617ff3e83381c415391b872c28eb2b7b2d33419ad080c10534443` · 盲读目录 `6,707 B` · `REVIEW.md` `173,643 B` / 896 行）
  - 原生英文：`minimalist-communication-system-1.0.5.en.kdna`（`3,635,265 B` / `3.47 MiB` · SHA-256 `e1ccb740fdf896f391cec7692b031a5c52127e500966288a30c6cd67dd477b8d` · 盲读目录 `7,464 B` · `REVIEW.en.md` `190,238 B` / 896 行）
  - 真实 `kdna diff`（`1.0.4 → 1.0.5`）：中文 `judgments: +0 -0 ~30 =0; conditions: +0 -0 ~2 =10; relations: +1 -0 ~8 =43; other declarations: +1 -0 ~36 =152`；英文 `judgments: +0 -0 ~30 =0; conditions: +0 -0 ~1 =11; relations: +1 -0 ~6 =45; other declarations: +1 -0 ~8 =180`。

---

## [1.0.4] - 2026-12-08

### 摘要
- **双语 `kdna lint [CLEAN]` 达成与中文目录精炼**：按 `@aikdna/kdna-cli@0.47.6+` 的中英加权目录工艺检查，将中文版 25 条超长目录问句（`43–56` 语义单元）精炼为干脆自足的短问句（全部 `≤ 38` 单元），中文盲读目录由 `7,788 B` 压轻至 **`6,725 B`（`-13.6%`）**；中英双语版均实现 **`kdna lint [CLEAN]`（0 系统告警 / 0 工艺建议 / 闭包 max `4/30` / max hops `3`）**。
- **显式 `asset_uid` 与最新工具链全面对齐**：双语单源显式写入 `asset.asset_uid: "uid:minimalist-communication-system"`，原生适配 `kdna activate` 原子切换回滚与 `kdna draft-patch`；同步由 **`@aikdna/kdna-cli@0.47.7`**（`Core 0.37.16` / `Read 0.13.10`）编译校验，推荐搭配 **`@aikdna/kdna-mcp-server@0.8.11`**（Official MCP Registry `io.github.aikdna/kdna-mcp-server`）与 **`KDNA Reader v0.3.7-build33`**（同时向后兼容 `v0.3.4 build 30` 零横幅打开）。
- **核心判断正文、边界与关系完全不变**：30 条判断主陈述、46 项边界、60 条理由、5 条条件例外与 51 条关系边零改动。
  - 简体中文：`minimalist-communication-system-1.0.4.zh-CN.kdna`（`3,509,712 B` / `3.35 MiB` · SHA-256 `33d91b45d22977a6235db106edfad98d9899ec7462305f06c6b94c6b2a58878c` · 盲读目录 `6,725 B`）
  - 原生英文：`minimalist-communication-system-1.0.4.en.kdna`（`3,547,988 B` / `3.38 MiB` · SHA-256 `959b943ee8dcacf89ec2aa82a40c3145c79b085bdeb010c25f814ecdd4137f7e` · 盲读目录 `7,474 B`）
  - 真实 `kdna diff`（`1.0.3 → 1.0.4`）：中文 `judgments: +0 -0 ~25 =5`（仅精炼 25 条 `focus` 问句）`conditions: =12; relations: =51; other declarations: +1 =187`；英文 `judgments: +0 -0 ~0 =30; conditions: =12; relations: =51; other declarations: +1 =187`。

---

## [1.0.3] - 2026-12-04

### 摘要
- **面向读者的作品级表述润色**：全面清洗中英双语 `.kdna` 资产内的版本履历（`history`）、来源说明（`sources`）与归属表述，去掉面向内部工程校验的晦涩术语与防杠措辞，改为克制、自然的作品语言；同步重写 GitHub Release 下载页与双语 README 门面说明。
- **核心判断与关系结构保持稳定**：30 条核心判断、51 条关系边、46 项类型化边界、60 条理由与 5 条条件例外 100% 保持不变，全图传递闭包仍严格 `≤ 4`。
- **工具链与校验坐标**：由 `@aikdna/kdna-cli@0.47.1` 编译校验，保持 `min_loader_version: "0.37.11"` 与 `checksums: verified_document_2`，在 `KDNA Reader v0.3.6-build32` 及 `v0.3.4 (build 30)` 均零告警横幅打开。
  - 简体中文：`minimalist-communication-system-1.0.3.zh-CN.kdna`（`3,511,586 B` / `3.35 MiB` · SHA-256 `9b9a791f165d2ed84fd1cf6700f58502fd411706bffdc624ce85a461c9270223` · 盲读目录 `7,788 B`）
  - 原生英文：`minimalist-communication-system-1.0.3.en.kdna`（`3,545,518 B` / `3.38 MiB` · SHA-256 `9fd5d1f6534b4b23c0e04e1e51b6ef7809152142cd0fb03f7696f0af970996ca` · 盲读目录 `7,474 B`）
  - 真实 `kdna diff`（`1.0.2 → 1.0.3`，中英一致）：`judgments: +0 -0 ~0 =30; conditions: +0 -0 ~0 =12; relations: +0 -0 ~0 =51; other declarations: +1 -0 ~7 =179`

---

## [1.0.2] - 2026-12-02

### 摘要
- **边界与关联细化**：在保持 6 章 30 条核心主干稳定的前提下，于中英双语平行版同步完成四处细节完善：补充权益原则涉及未成年人与受监护对象的保护边界；新增 2 条安全与权益关联提示边（关系网由 49 条增至 51 条，全图最大闭包仍严格 `= 4`）；明确禁止反手拿状态象限向对方索取情绪价值；以原生双边界清晰表达 ACE 台下训练定位（结构化条件例外收敛为 5 条）；同步明确区分底层 `Apache-2.0` 开源协议工具链与 `CC BY-NC-SA 4.0` 免费非商业公开共享内容许可。
- **双代内核零告警兼容延续**：维持 `min_loader_version: "0.37.11"`、容器内置 `checksums.json`（`checksums: verified_document_2`）与 `semantics: verified_whole_graph`，双语制品均通过 `@aikdna/kdna-cli@0.47.0`（`Core 0.37.12`）与冻结版桌面阅读器 `KDNA Reader v0.3.4 (build 30)` 同源内核（`Core 0.37.11`）冷重开全绿验证。

### 详细技术变更记录（经真实 `kdna diff` 核验）
1. **权益原则补充未成年人与受监护对象边界（`princ:respect-choice-influence-vs-control`）**：将 `boundaries` 调整为 `[limit, out_of_domain]`——明确成年人沟通中的选择权范围，并注明涉及未成年人或受监护对象时须与年龄、判断能力及法定监护保护义务相配。
2. **新增 2 条 `qualify` 关联边（`49 → 51` 边，全图闭包严格保持 `≤ 4`）**：
   - `+ [qualify] princ:respect-choice-influence-vs-control -> goal:four-concepts-and-seven-types`（闭包 `2 → 4`）；
   - `+ [qualify] bound:safety-and-abuse-circuit-breaker -> diag:three-traps-diagnosis`（闭包 `3 → 4`）；
   - 更新后关系网络为 **`51` 条类型化边**（`conflict` 5 / `qualify` 28 / `support` 4 / `complement` 14，平均度数 `3.40`，`30/30` 全连通，传递闭包分布 `size 1: 7 / size 2: 4 / size 3: 3 / size 4: 16`）。
3. **状态象限补充防误用条款（`quad:other-centered-two-axes`）**：在 `misuse` 新增明确条款禁止反手拿状态象限向对方索取情绪价值。
4. **ACE 台下定位边界表达优化（`train:ace-offstage-scaffold-not-live-script`）**：改用原生双边界 `[0] exclude`（严禁搬入实时对话现场）+ `[1] limit`（台下准备与复盘范围），结构化条件例外收敛为 5 条（`1 waive` + `4 replace_boundary`）。
5. **边界总数与谱系更新**：类型化边界升至 **`46` 项**（顶层 3 + 30 判断 43 = `9 exclude / 9 out_of_domain / 28 limit`），`60` 条理由保持 `25 calibration / 35 support`；`lineage` 升级为 `revised_from 1.0.1`，`history` 追加 `rev:1.0.2`；资产内归属声明同步校准为 `CC BY-NC-SA 4.0` 免费非商业公开共享。

### 真实 `kdna diff` 摘要（`1.0.1 → 1.0.2`，`@aikdna/kdna-cli@0.47.0`）
- **中文版总计**：`judgments: +0 -0 ~3 =27; conditions: +0 -1 ~0 =12; relations: +2 -0 ~0 =49; other declarations: +1 -0 ~0 =185`（`Digests differ: digests.A, digests.C, digests.E, ir_digest`）
  - **清单与身份（`Manifest / identity: 10 changed`）**：版本升至 `1.0.2`、`lineage[0].source_version` 升至 `1.0.1`、`creator` / `rights_holder` 声明同步校准为 `CC BY-NC-SA 4.0` 免费非商业公开共享、更新 `history.statement`。
  - **判断条目（`~3 changed, 27 unchanged`）**：精准修订 `princ:respect-choice-influence-vs-control`、`quad:other-centered-two-axes`、`train:ace-offstage-scaffold-not-live-script`（`15` 个受影响下游语义邻居已全量冷重开复核）。
  - **条件（`Conditions: +0 -1 ~0, 12 unchanged`）**：移除原 `condition:train:ace-offstage-scaffold-not-live-script:exception:1`。
  - **关系边（`Relations: +2 -0 ~0, 49 unchanged`）**：新增上述 2 条零外溢 `qualify` 刹车边。
  - **其他声明（`Other declarations: +1 -0 ~0, 185 unchanged`）**：新增 `rev:1.0.2` 修订记录。
- **英文版总计**：`judgments: +0 -0 ~3 =27; conditions: +0 -1 ~0 =12; relations: +2 -0 ~0 =49; other declarations: +1 -0 ~1 =184`（与中文版 1:1 精确同构，并同步清理 `train:ace-offstage-scaffold-not-live-script` 示例旧措辞）。

### 双语制品与校验摘要（双代内核 `CLI 0.47.0 / Core 0.37.12` & `CLI 0.46.0 / Core 0.37.11` 冷重开实测）
- **编译与协议坐标**：
  - 工具链：`@aikdna/kdna-cli@0.47.0`（绑定 `@aikdna/kdna-core@0.37.12` / `@aikdna/kdna-read@0.13.6`）· 配套只读 MCP：`@aikdna/kdna-mcp-server@0.8.5`
  - 协议元组：Container `0.6.0` · `kdna.core/0.8.2` · `kdna.payload.judgment 0.5.1` · `kdna.canonical-ir/0.6.1` · `kdna.read/0.7.0-candidate` · `kdna.read.model-view/0.2.0`
  - 兼容与校验状态：`min_loader_version: "0.37.11"` · `checksums: verified_document_2` · `semantics: verified_whole_graph` · `interpretation: complete` · `System checks: clean`
- **简体中文版（`zh-CN`）**：
  - 制品文件：`minimalist-communication-system-1.0.2.zh-CN.kdna`（`3,511,879 B` / `3.35 MiB`）
  - 容器整包 SHA-256（`A`）：`261ba83e39364bcb895aa532f28596f4ccc21965a3221a1010d00e87c714aa89`
  - 内容树摘要（`C`）：`sha256:2b4d39715c4593ed7b2761ddf65073c5ebdab35f8e612644e0454f83b540f42c`
  - 运行时条目摘要（`E`）：`sha256:a85dbf410c47c007adab0dff0045de033d07aecda09bfbfe54182b80df8bc65e`（`[matched]`）
  - Canonical IR 摘要（`IR`）：`sha256:017c1f72e3123562ac6f4a52df5a6e3096a64a6eb9a2965f4c24326a91215720`
  - 盲读目录体积（`read --mode catalog --allow-read --format human`）：`7,788 B`（`7.61 KB`，含 6 章分组标题，严格 `≤ 8,192 B`，占 `REVIEW.md` `4.30%`）
  - 30× 全量冷重开按需选读：`30/30` 零误差命中，返回 `7,821 B – 20,713 B`（均 `15,505 B`，占 `REVIEW.md` `8.55%`），主例外 `5/5`，`58/58` 闭包关联块默认完整输出 `Scope`/`Boundaries`/`Misuse` 与 `5/5` 闭包 `Exceptions`，`23/30` 含行内 `Qualified by:`
  - 单源草案：`source/minimalist-communication-system.draft.json`（`162,216 B`，SHA-256 `33b0d9c353f3c163f4bfeaca1a9ef496e5f8a3473e8b527f1222fe893d8ea8ff`，`validate-input` 0 错误 / 0 建议）
  - 单页审阅稿：[`REVIEW.md`](./REVIEW.md)（`181,314 B` / `891` 行，SHA-256 `31752230eb236e83daa333af250a34c1ba91e83432bbb8ba305083605c93e9ca`，与 `kdna review` 输出逐字节一致）
- **原生英文版（`en`）**：
  - 制品文件：`minimalist-communication-system-1.0.2.en.kdna`（`3,546,149 B` / `3.38 MiB`）
  - 容器整包 SHA-256（`A`）：`436e314234dfc09148a3a03d648a77cdead3788c7c5ccc680f5c617ee7bcd683`
  - 内容树摘要（`C`）：`sha256:ac877722795445a7bbb14e389c506d19a06728810f1287776007050bc275df70`
  - 运行时条目摘要（`E`）：`sha256:9daacc7a79838691abe131b592a206dfc4d877f280d8a11b4788efdaf48c0fb8`（`[matched]`）
  - Canonical IR 摘要（`IR`）：`sha256:3590e85d79840d7694c8ca1a92b5a9f70781df5558da1f8ce03bc4865be8e12b`
  - 盲读目录体积（`read --mode catalog --allow-read --format human`）：`7,474 B`（`7.30 KB`，含 6 章分组标题，严格 `≤ 8,192 B`，占 `REVIEW.en.md` `3.93%`）
  - 30× 全量冷重开按需选读：`30/30` 零误差命中，返回 `9,314 B – 23,569 B`（均 `17,774 B`，占 `REVIEW.en.md` `9.34%`），主例外 `5/5`，`58/58` 闭包关联块默认完整输出 `Scope`/`Boundaries`/`Misuse` 与 `5/5` 闭包 `Exceptions`，`23/30` 含行内 `Qualified by:`
  - 单源草案：`source/minimalist-communication-system.en.draft.json`（`178,685 B`，SHA-256 `a99502fd01f721802d670c425e7b7a2d42f13380bd8439e6bba33c0f6608d7c4`，`validate-input` 0 错误 / 0 建议）
  - 单页审阅稿：[`REVIEW.en.md`](./REVIEW.en.md)（`190,344 B` / `892` 行，SHA-256 `b2d1bede3e6706371aef9e2197058751384abcb9fcb1f968d87db1e8181e8c9b`，与 `kdna review` 输出逐字节一致）
- **校验清单与实证归属说明**：
  - 校验清单：[`SHA256SUMS`](./SHA256SUMS)（覆盖 `v1.0.2` 中英双语 `.kdna` 与双语 `.draft.json` 共 4 个文件）
  - 评测归属说明：[`EVIDENCE.md`](./EVIDENCE.md) / [`EVIDENCE.en.md`](./EVIDENCE.en.md) 中归档的 96 次零历史对照盲测数据为 `v1.0.0（zh-CN）+ @aikdna/kdna-cli@0.46.0` 先导实测结果，保持原始版本与工具链归属不变；`v1.0.2` 双语制品已完成全量 30×2 节点双代内核结构与闭包回归验证。

---

## [1.0.1] - 2026-12-02

### 定位与发布亮点
- **原生中英双语 1:1 同构发布 + `@aikdna/kdna-cli@0.47.0` 原语升舱**：在保持 6 章 30 条核心主干判断立场完全稳定的前提下，基于 `@aikdna/kdna-cli@0.47.0` 完成协议原语升舱，并首次同步发布结构 **1:1 精确同构**的原生英文旗舰资产 `minimalist-communication-system-1.0.1.en.kdna`（母语编辑级原生转写，覆盖全部 30 条判断、6 项条件例外、44 项类型化边界、60 条理由与 49 条关系边）。
- **工具链减重与默认完整闭包**：由 `@aikdna/kdna-cli@0.47.0`（`@aikdna/kdna-core@0.37.12` + `@aikdna/kdna-read@0.13.6`，合计解压 `7.21 MB`，较 `0.46.0` 减重 `21.6×`）编译，默认 `--format human` 与 `--compact` 视图现直接完整输出所有自动闭包关联节点的 `Scope` / `Boundaries` / `Exceptions` / `Misuse` 与行内 `Qualified by:`，不再需要 `0.46.0` 时期的 `--view raw` 绕过；同时保持 `min_loader_version: "0.37.11"`，与冻结版桌面阅读器 **`KDNA Reader v0.3.4 (build 30)` 保持 100% 零告警横幅兼容**。

### 核心语义与协议原语演进（经真实 `kdna diff` 核验）
- **新增第 49 条台下/AI 边界限定边（`48 → 49` 边）**：依据 `v1.0.0` 零泄漏对照盲测洞察，新增 `qualify: comm:growth-delivery-and-ai-boundary -> train:ace-offstage-scaffold-not-live-script`，在关系图中机械焊死“即便在台下使用 ACE 与 AI 做准备和复盘，真实现场的交互与承压仍须由人自己完成”的限定边界。更新后关系网络为 **`49` 条类型化边**（`conflict` 5 / `qualify` 26 / `support` 4 / `complement` 14，平均度数 `3.27`，`30/30` 全连通，`0` `support` 环、`0` 冲突重叠，全部 30 节点传递闭包规模严格 `≤ 4`：`size 1: 7 / size 2: 5 / size 3: 4 / size 4: 14`）。
- **原生类型化边界（`44` 项：`8 exclude / 8 out_of_domain / 28 limit`）**：将顶层 3 项资产边界与 30 条判断下 41 项局部边界按协议原生语义精确区分 `exclude`（明确排除适用，如暴力胁迫、操控话术、反手审判）、`out_of_domain`（个人沟通修炼域外，如违法侵权、制度/资源硬缺口、专业医疗与临床危机）与 `limit`（适用内限制条件）。全部 6 个例外节点首边界均为 `limit`，其中 `diag:three-traps-diagnosis` 的 `waive` 精确仅豁免首条常规审视限制，保留 `out_of_domain` 边界不动。
- **校准理由角色标注（`60` 条理由：`25 calibration / 35 support`）**：显式区分 25 条负责划清误解与防止过犹不及的 `calibration`（校准）理由与 35 条支撑主干主张的 `support`（支持）理由。
- **出处、谱系、权利人与内置校验和补齐**：启用 `provenance_mode: "works"`（保留 4 处公开真源与 `30/30` `source_refs`）、显式 `lineage`（`revised_from 1.0.0`）与 `history`（`rev:1.0.0 → rev:1.0.1`）、显式 `rights_holder` 归属（同步补齐 `KDNA Reader v0.3.4` 文件页权利人展示）、容器内置 `checksums.json`（`verified_document_2`），以及中文示例 `30/30` 本地化前缀 `输入：`（英文版 `30/30` `Input:`）与 6 章分组 `REVIEW.md` / `REVIEW.en.md`。

### 真实 `kdna diff` 摘要（中文版 `1.0.0 → 1.0.1`，`@aikdna/kdna-cli@0.47.0`）
- **总计**：`judgments: +0 -0 ~11 =19; conditions: +2 -0 ~1 =10; relations: +1 -0 ~0 =48; other declarations: +2 -0 ~55 =128`（`Digests differ: digests.A, digests.C, digests.E, ir_digest`）
- **清单与身份（`Manifest / identity: 9 changed`）**：`asset_version` / `judgment_version` / `version` 升至 `1.0.1`，新增 `attributions.value[1]`（`[rights_holder]`）、`lineage[0]`（`revised_from 1.0.0`）与 `history.statement` 修订说明。
- **判断条目（`~11 changed, 19 unchanged`）**：在 11 条判断（`bound:probability-and-non-comm-limits`、`bound:safety-and-abuse-circuit-breaker`、`comm:growth-delivery-and-ai-boundary`、`comm:interaction-and-value-anchor`、`diag:pseudo-choice-and-anti-script`、`diag:three-traps-diagnosis`、`goal:legitimacy-and-ethics-boundary`、`meta:system-evolution-four-criteria`、`princ:ownership-of-emotion-bidirectional`、`princ:self-cultivation-only-no-judging`、`quad:eight-pathways-and-feedback-check`）上完成原生 `exclude` / `out_of_domain` / `limit` 边界拆分与语义定型，影响 `16` 个下游语义邻居（均已冷重开复核）。
- **资产级条件（`Conditions: +2 -0 ~1, 10 unchanged`）**：将原单条合并红线精确拆分为 3 条独立类型化顶层边界（`[exclude]` 人身安全熔断、`[out_of_domain]` 违法/制度/医疗域外、`[exclude]` 反操控与反审判排除）。
- **关系边（`Relations: +1 -0 ~0, 48 unchanged`）**：新增 `+ [qualify] comm:growth-delivery-and-ai-boundary -> train:ace-offstage-scaffold-not-live-script`。
- **其他声明（`Other declarations: +2 -0 ~55, 128 unchanged`）**：新增 `rev:1.0.0` 与 `rev:1.0.1` 两条修订记录、`~25` 条理由角色升级为 `calibration`、`~30` 条中文示例统一本地化为 `输入：`。

### 双语制品与校验摘要（双代内核 `CLI 0.47.0 / Core 0.37.12` & `CLI 0.46.0 / Core 0.37.11` 冷重开实测）
- **编译与协议坐标**：
  - 工具链：`@aikdna/kdna-cli@0.47.0`（绑定 `@aikdna/kdna-core@0.37.12` / `@aikdna/kdna-read@0.13.6`）· 配套只读 MCP：`@aikdna/kdna-mcp-server@0.8.5`
  - 协议元组：Container `0.6.0` · `kdna.core/0.8.2` · `kdna.payload.judgment 0.5.1` · `kdna.canonical-ir/0.6.1` · `kdna.read/0.7.0-candidate` · `kdna.read.model-view/0.2.0`
  - 兼容与校验状态：`min_loader_version: "0.37.11"` · `checksums: verified_document_2` · `semantics: verified_whole_graph` · `interpretation: complete` · `System checks: clean`
- **简体中文版（`zh-CN`）**：
  - 制品文件：`minimalist-communication-system-1.0.1.zh-CN.kdna`（`3,308,464 B` / `3.16 MiB`）
  - 容器整包 SHA-256（`A`）：`863bc1a215435256753fa73fdbee6cd2e8ead1ef151a5d1e437cf0417547734c`
  - 内容树摘要（`C`）：`sha256:eaa38ce1a9fa8ab4aac169c0fd397f9ac34613e812825859dde7c4ca2276bece`
  - 运行时条目摘要（`E`）：`sha256:3dd8cae3510fe85964b7c96db32a480751c0eb9de5bb38d3886ab5dd3e9dddfa`（`[matched]`）
  - Canonical IR 摘要（`IR`）：`sha256:fa4c53499e37f675de460b6947565f7c01c9dc94ef79a8e7f5a368dac01ea3ee`
  - 盲读目录体积（`read --mode catalog --allow-read --format human`）：`7,788 B`（`7.61 KB`，含 6 章分组标题，严格 `≤ 8,192 B`，占 `REVIEW.md` `4.36%`）
  - 30× 全量冷重开按需选读：`30/30` 零误差命中，返回 `7,821 B – 20,133 B`（均 `14,931 B`，占 `REVIEW.md` `8.37%`），`55/55` 闭包关联块默认完整输出 `Scope`/`Boundaries`/`Misuse` 与 `10/10` 闭包 `Exceptions`，`23/30` 含行内 `Qualified by:`
  - 单源草案：`source/minimalist-communication-system.draft.json`（`159,798 B`，SHA-256 `c38c0d06a8976f9176dec300816d77ad08703fdbf77496c9c5e9b05fd936dea0`，`validate-input` 0 错误 / 0 建议）
  - 单页审阅稿：[`REVIEW.md`](./REVIEW.md)（`178,436 B` / `885` 行，6 章分组标题，与 `kdna review` 输出逐字节一致）
- **原生英文版（`en`）**：
  - 制品文件：`minimalist-communication-system-1.0.1.en.kdna`（`3,341,820 B` / `3.19 MiB`）
  - 容器整包 SHA-256（`A`）：`268c7a9ee5b13815238e0d8fc46134f09d7fe0ea9fd649edf8a670868673c520`
  - 内容树摘要（`C`）：`sha256:dd9620551353795532c4df10643f859f8c2ae7244e6873f9091149f4907a0484`
  - 运行时条目摘要（`E`）：`sha256:78c61e8338d3b3dbc7032e1d2ef535bbf759ca22da69bb5b981363bca5c61704`（`[matched]`）
  - Canonical IR 摘要（`IR`）：`sha256:5787f09b18877daebc09149a3f5d5fe28a04332bb9936958d1d1cc8a1ae79553`
  - 盲读目录体积（`read --mode catalog --allow-read --format human`）：`7,474 B`（`7.30 KB`，含 6 章分组标题，严格 `≤ 8,192 B`，占 `REVIEW.en.md` `3.99%`）
  - 30× 全量冷重开按需选读：`30/30` 零误差命中，返回 `9,314 B – 22,870 B`（均 `17,105 B`，占 `REVIEW.en.md` `9.14%`），`55/55` 闭包关联块默认完整输出 `Scope`/`Boundaries`/`Misuse` 与 `10/10` 闭包 `Exceptions`，`23/30` 含行内 `Qualified by:`
  - 单源草案：`source/minimalist-communication-system.en.draft.json`（`175,824 B`，SHA-256 `15d32d45b1775cd863c276c9ec342eadd546d6064cd216a2b9386d3dedd71720`，`validate-input` 0 错误 / 0 建议）
  - 单页审阅稿：[`REVIEW.en.md`](./REVIEW.en.md)（`187,113 B` / `885` 行，6 章分组标题，与 `kdna review` 输出逐字节一致）
- **校验清单与实证归属说明**：
  - 校验清单：[`SHA256SUMS`](./SHA256SUMS)（归档于 `v1.0.1` Release，覆盖中英双语 `.kdna` 与双语 `.draft.json` 共 4 个文件）
  - 评测归属说明：[`EVIDENCE.md`](./EVIDENCE.md) / [`EVIDENCE.en.md`](./EVIDENCE.en.md) 中归档的 96 次零历史对照盲测数据为 `v1.0.0（zh-CN）+ @aikdna/kdna-cli@0.46.0` 先导实测结果，保持原始版本与工具链归属不变；`v1.0.1` 双语制品已完成全量 30×2 节点双代内核结构与闭包回归验证。

---

## [1.0.0] - 2026-11-30

### 定位与发布说明
- **首个正式公开发布版本**：由原作者 **张零（Zhang Ling）** 基于 13 年《极简沟通》研究与实践提炼定稿，以原生 KDNA `Container 0.6.0` 公开判断资产形式面向公众免费非商业开放。
- **许可与权属**：采用 `CC BY-NC-SA 4.0` 非商业署名共享许可（区别于底层 `Apache-2.0` 开源的 KDNA 协议与工具链），任何人可免费用于非商业学习、个人 AI 挂载与署名共享；完整著作权与独家商业版权归张零独有（详见 [`LICENSE`](./LICENSE)）。

### 核心体系结构（6 章 × 30 条核心主干判断）
- **第 1 章 · 沟通本质与「选择」核心（5 条）**：确立沟通交互本体与生命价值锚点、「极简」压缩高压注意力变量定义、「选择」核心与严禁改称「选择成功」、最终交付「成长中的自己」与 AI 协作边界、两类自动反应区分与「进入注意力模式 ≠ 脱困」。
- **第 2 章 · 三大困局、间隙三问与反话术诊断（4 条）**：三大困局归因（含现场即时伤害豁免例外）、柯维“刺激与回应间隙”与现场三问、刺穿高情商伪选择反操控、清晰直接表达零误杀放行安全阀（SNF）。
- **第 3 章 · 校准信念：核心原则与自我修炼边界（6 条）**：事前防火立场、平衡原则（含单一权责拍板替代边界）、路径原则（含剧烈失控/持续拒谈暂停替代边界）、主体原则双向防线、权益原则与影响/控制检尺、自我修炼铁律禁止审判他人刹车。
- **第 4 章 · 看见对象：状态象限与反馈纠偏（4 条）**：状态象限双轴主语铁律（以对方本次体验为唯一基准）、三途径核对与信息不足防读心/多人不取平均（含紧急避险例外）、破坏型修复路由与「空转浪费时间时价值先行」例外、两维八途径按反馈选用。
- **第 5 章 · 厘清需求：目标模型与兼容路径（4 条）**：四概念区分与三需求七种目标类型、组合目标多需求取舍与兼容性路径、十二条正式路径与「他人的选择」防篡改/防捏造、目标模型伦理刹车。
- **第 6 章 · 台下修炼、阶段隔离、现实熔断与体系演进（7 条）**：三工具独立可用与章节顺序≠执行步骤、ACE 台下训练支架硬阶段锁（含离场准备/复盘例外）、渡河之筏内化与复盘两笔账、沟通概率论与非沟通现实边界、人身安全/暴力胁迫绝对熔断刹车、体系元谦逊、系统自我演进四把自评尺。

### 图闭包拓扑与协议合规基线
- **关系网络**：`48` 条类型化关系边（`conflict` 5 / `qualify` 25 / `support` 4 / `complement` 14），`30/30` 全连通，平均度数 `3.20`，`0` 个 `support` 环、`0` 组同对 `support+conflict` 冲突，全部 30 节点传递闭包规模严格 `≤ 4` 条，机械焊死 7 组核心“油门—刹车”互锁结构。
- **条件例外与方法多样性**：`6` 条可判定条件例外（`5` 条 `replace_boundary` + `1` 条 `waive`）；全量 30 条均显式声明 `form: "conclusion"`、覆盖 `9` 种具名 `answer_kind` 与 `10` 种具名基础 `method`，满足冻结版桌面端 **`KDNA Reader v0.3.4 (build 30)` 零告警横幅呈现**。
- **编译与协议坐标**：
  - 工具链：`@aikdna/kdna-cli@0.46.0`（绑定 `@aikdna/kdna-core@0.37.11` / `@aikdna/kdna-read@0.13.5`）
  - 协议元组：Container `0.6.0` · `kdna.core/0.8.2` · `kdna.payload.judgment 0.5.1` · `kdna.canonical-ir/0.6.1` · `kdna.read/0.7.0-candidate`

### 制品与校验摘要（已冷重开实测核验）
- **制品文件**：`minimalist-communication-system-1.0.0.zh-CN.kdna`
  - 体积：`3,109,447 B`（`2.97 MiB`）
  - 容器整包 SHA-256（`A`）：`fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`
  - 内容树摘要（`C`）：`sha256:a43cc5c6d277440a425b64362273504b90cc30854f9a6f65a7920b5d2f458f67`
  - 运行时条目摘要（`E`）：`sha256:d94648dc8ebee482133166f4203b870ebad8621d6402308ddf9af7b7a5bce568`
  - Canonical IR 摘要（`IR`）：`sha256:767f0dda738ed4d24377d6a2e6d06b781c9a004886b9b6bc14203208187e4956`
  - 盲读目录体积（`read --mode catalog --format human`）：`6,136 B`（`5.99 KB`，严格 `≤ 7 KB`，占全文审阅稿 `3.58%`）
  - 单次按需选读平均体积（全量 30 条冷重开实测）：`11.46 KB`（占全文审阅稿 `6.68%`）
- **官方仓库**：[https://github.com/Atomspeak/atomspeak-kdna](https://github.com/Atomspeak/atomspeak-kdna)
- **校验清单**：[`SHA256SUMS`](./SHA256SUMS)（归档于 `v1.0.0` Release，覆盖 `.kdna` 制品与单源草案）
- **单源草案**：`source/minimalist-communication-system.draft.json`（`153,039 B`，SHA-256 `e66a73ae029c9f605bfad085dfe8bd3f574ea6416932c965013535380f2af03b`，`kdna.draft/1`，`validate-input` 0 错误 / 0 建议）
- **单页审阅稿**：`REVIEW.md`（`171,622 B` / `854` 行，由 `kdna review --allow-read --format human` 从 `.kdna` 原件无截断生成）
- **实证报告**：[`EVIDENCE.md`](./EVIDENCE.md)（Tier 1 30/30 全量闭包与 `KDNA Reader v0.3.4` 零告警验证 + Tier 2 `CLI 0.46.0` 零泄漏对照盲测与四资产抗上下文衰减压测）

---

## [Unreleased / 演进规划]

### 计划纳入 `v1.1.0`（待作者逐条审定）
- **高频场景延伸（45 条候选待审）**：围绕亲密关系、代际家庭与职场协作三类高频具体情境，经作者张零逐条审阅采纳后以 `v1.1.0` 增量版本或独立专题子包形式发布，并附完整 `kdna diff minimalist-communication-system-1.0.2.zh-CN.kdna minimalist-communication-system-1.1.0.zh-CN.kdna --format human` 语义变更审计记录。
- **后续生态版本跟进**：随新版 `KDNA Reader` 完整渲染支持 `form: "rule"` 与未决开放问题标记，按需评估是否将部分规则型条款或作者开放演进议题以更丰富协议形态表达。
