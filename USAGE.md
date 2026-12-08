# 使用指南（USAGE）

**简体中文** | [English](USAGE.en.md)

《极简沟通判断系统》（`v1.0.5`，同步提供结构 1:1 同构的**简体中文版** `minimalist-communication-system-1.0.5.zh-CN.kdna` 与**英文版** `minimalist-communication-system-1.0.5.en.kdna`）面向两类使用者：**人类读者**（离线精读、建立高清心智骨架）与 **AI Agent / 开发者**（一屏全景 `overview`、按任务精确选读与“油门—刹车”图闭包）。所有官方协议工具与本地读取路径均**永久免注册账号**、纯离线运行。

> **`v1.0.5` 制品校验坐标（`@aikdna/kdna-cli@0.47.7` 编译校验 · 双语 `kdna lint [CLEAN]`）**：
> - 官方公开 GitHub 仓库：[https://github.com/Atomspeak/atomspeak-kdna](https://github.com/Atomspeak/atomspeak-kdna)
> - 官方双语主页：[https://atomspeak.github.io/](https://atomspeak.github.io/)（英文页：[https://atomspeak.github.io/?lang=en](https://atomspeak.github.io/?lang=en)）
> - **中文原件**：`minimalist-communication-system-1.0.5.zh-CN.kdna`（`3,592,793 B` / `3.43 MiB`，SHA-256 `1cba8163b82617ff3e83381c415391b872c28eb2b7b2d33419ad080c10534443`）· 盲读目录 `6,707 B`（`6.55 KB`，占审阅稿 `3.84%`）· 单源修订稿 `source/minimalist-communication-system.draft.json`（`158,921 B`，SHA-256 `800098441bfc9ec84888ae7dc00049488f037ca62e8b47505d7e13fac4d17b5f`）· 全文审阅稿 `REVIEW.md`（`173,643 B` / `896` 行）
> - **英文原件**：`minimalist-communication-system-1.0.5.en.kdna`（`3,635,265 B` / `3.47 MiB`，SHA-256 `e1ccb740fdf896f391cec7692b031a5c52127e500966288a30c6cd67dd477b8d`）· 盲读目录 `7,464 B`（`7.29 KB`，占审阅稿 `3.94%`）· 单源修订稿 `source/minimalist-communication-system.en.draft.json`（`177,995 B`，SHA-256 `4145fa5a8b97fe481c805ec6b7a7303bae02c2d443716d446aebb7588044fe85`）· 全文审阅稿 `REVIEW.en.md`（`190,238 B` / `896` 行）
> - **体积说明**：当前双语 `.kdna`（`~3.5 MB`）约为纯文本单源草案的 20 倍，是因为 Container `0.6.0` 为保证确定性切片读取采用无压缩 `STORED` 打包；上游确定性容器压缩规范已在 [`RFC-0024`（`aikdna/kdna#484`）](https://github.com/aikdna/kdna/issues/484) 演进中。
> - 校验清单：`SHA256SUMS`（覆盖中英双语 `.kdna` 与 `.draft.json` 共 4 个文件；macOS 运行 `shasum -a 256 -c SHA256SUMS`，Linux 运行 `sha256sum -c SHA256SUMS`）
> - 工具链与兼容性：`v1.0.5` 双语原件由 **`@aikdna/kdna-cli@0.47.7`**（底层绑定 `@aikdna/kdna-core@0.37.16` + `@aikdna/kdna-read@0.13.10`）编译并实测 **`kdna lint [CLEAN]`**；显式包含 `asset_uid: uid:minimalist-communication-system`、`52` 条关系边、`46` 项类型化边界、`5` 项条件例外、内置 `checksums.json`（`verified_document_2`），`min_loader_version: "0.37.11"` 完整零告警兼容最新 `KDNA Reader v0.3.7 (build 33)` 及旧版 `v0.3.4 (build 30)`；推荐只读 MCP **`@aikdna/kdna-mcp-server@0.8.11`**（已入驻 Official MCP Registry `io.github.aikdna/kdna-mcp-server`）。

---

## 一、先划清边界：什么时候需要 `.kdna`，什么时候直接用 Markdown？

- **直接用普通 Markdown 就够的场景**：如果你只是想给 AI 记三五条个人表达习惯、会议偏好或零散读书笔记，写一份简明 Markdown 最省事，完全不需要 `.kdna`。
- **`.kdna` 发挥不可替代价值的场景**：
  1. **系统级张力与“油门—刹车”机械闭合**：当几十条同样正确的原则彼此制约（如“对自己情绪负责”与“绝不替他人伤害免责”、“通常先回应情绪”与“空转浪费时间时先给价值”），`.kdna` 的类型化关系图能在 Agent 选中任意一条“油门”时，**确定性自动拉回配套刹车条目**。在 **`@aikdna/kdna-cli@0.47.7`** 上，默认的 `--format human` 视图（以及程序化 `--compact` JSON 视图）已**原生完整渲染全部闭合关联节点的 `Scope`、`Boundaries`（含原生 `exclude`/`out_of_domain`/`limit` 语义标签）、`Exceptions`、`Misuse` 与行内 `Qualified by:` 引用**，无需再用旧版 `--view raw` 绕过；
  2. **硬阶段隔离与安全阀**：阻止 Agent 把台下自我训练支架（ACE 六步骤）当成吵架现场的对话脚本，并在信息不足时强制停手防读心、遇清晰表达时零误杀放行、遇暴力胁迫时立即熔断；
  3. **多资产叠加协作**：当你同时挂载多份领域判断资产（例如写作规范 + 工程审查 + 极简沟通）时，先通过单次 `--assets` 聚合或 MCP `kdna.catalog_all` 读取各份资产仅约 `7–8 KB` 的 `catalog` 目录，再按任务精确选读，避免长提示词互相冲淡；
  4. **独立可审、可演进的作品身份**：脱离单一聊天窗口，可在桌面阅读器中为人清晰呈现，后续升级可通过 `kdna diff` 逐条看清语义变化与受影响的下游判断，再知情决定是否切换。
- **人与 AI 的责任边界**：AI 可以协助台下准备措辞、模拟推演与事后复盘，但对话发生当下承受压力、看见眼前具体的人并承担选择后果，必须由当事人亲自完成。技术校验通过只证明文件格式、内置校验和与读取闭包完整，**不授予外部执行权限，也不替代法律、医疗或危机干预专业支持**。

---

## 二、轨道一：给人读（人类离线精读与审阅）

### 方式 A：使用 KDNA Reader 桌面阅读器（macOS · Apple Silicon，推荐）

**KDNA Reader** 是永久免费的本地只读桌面阅读器（当前推荐版本 **`v0.3.7 build 33`**，Apple Silicon `arm64`，已获 Apple 公证；Windows 与移动端后续推出）。`v1.0.5` 双语制品保持 `min_loader_version: "0.37.11"` 并补齐 `rights_holder` 归属信息，在 `v0.3.7` 及向后兼容的 `v0.3.4 (build 30)` 上打开均实现**零告警横幅呈现**：

1. **免登录下载安装**：
   - 官方主下载：[https://aikdna.com/zh/downloads](https://aikdna.com/zh/downloads)（英文页：[https://aikdna.com/en/downloads](https://aikdna.com/en/downloads)）
   - GitHub 公开镜像与 SHA-256 校验：[https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.7-build33](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.7-build33)
2. **免登录离线打开本资产**：
   - 将仓库中的 `minimalist-communication-system-1.0.5.zh-CN.kdna`（或英文版 `minimalist-communication-system-1.0.5.en.kdna`）直接拖入 KDNA Reader 窗口，或在 macOS 终端运行：
     ```bash
     open -a "KDNA Reader" minimalist-communication-system-1.0.5.zh-CN.kdna
     # 英文版：
     # open -a "KDNA Reader" minimalist-communication-system-1.0.5.en.kdna
     ```
   - 所有文件内容与阅读记录均留在本地，无需登录账号（自愿登录免费 `KDNA ID` 仅用于开启多标签页并排对照）。
3. **两种核心阅读视角**：
   - **判断视角**：按 6 个议题域章节浏览全部 30 条判断的主张、接受代价、判断机制、理由（含原生校准理由 `calibration`）、适用前提、类型化停用边界（`exclude` / `out_of_domain` / `limit`）、条件例外与可预见误用，并点击关联边跳转到配套刹车条目；
   - **资产视角**：集中审阅整套系统的最高问题、世界观前提、价值优先排序、资产级红线、修订谱系与三维关系拓扑视图。

> **阅读顺序提醒**：左侧 6 个章节顺序是**为人类理解组织的议题地图**，不是实时对话时必须依次执行的步骤。

### 方式 B：Windows / Linux / 移动端或无桌面端读者

直接阅读仓库根目录下的 [`REVIEW.md`](REVIEW.md)（中文）或 [`REVIEW.en.md`](REVIEW.en.md)（英文）——两份审阅稿均由 `@aikdna/kdna-cli@0.47.7` 从对应 `v1.0.5` `.kdna` 原件无截断导出，完整呈现 6 章分组标题、30 条判断、类型化边界、校准理由、条件例外、反误用警示与 52 条关联关系。

---

## 三、轨道二：给 AI Agent 与开发者用（`@aikdna/kdna-cli@0.47.7`）

### 3.1 环境准备（macOS / Windows / Linux 通用，永久免账号）

- 需要 **Node.js `>= 22`**（可通过 `node -v` 核对）。
- 无需全局安装，直接通过 `npx -y @aikdna/kdna-cli@0.47.7` 按需运行（若高频使用，也可运行 `npm install -g @aikdna/kdna-cli@0.47.7` 省去 `npx` 启动耗时）。
- **中国大陆网络备选**：官方 npm 为首选；**仅当**访问 `registry.npmjs.org` 超时时，将 `--registry=https://registry.npmmirror.com` 放在 `-y` **之前**：
  ```bash
  npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.47.7 --version
  ```

### 3.2 标准命令行操作（先验哈希，再两步闭合读取；以下命令均已实测）

**硬纪律**：严禁直接解压 `.kdna` 当作 ZIP/原始文本硬塞进上下文，也不要用 `--mode whole_asset` 期待正文内联（`whole_asset` 只返回治理元数据与延迟句柄，不含判断正文）——请始终走官方 `catalog` → `exact_selection` 两步读取，确保强制闭包刹车自动送达。以下以中文版为例，将文件名替换为 `minimalist-communication-system-1.0.5.en.kdna` 即可操作英文版：

```bash
# 0. 获取仓库并核验双语 4 文件（两份 .kdna + 两份单源草案）SHA-256 完整性
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS        # macOS
# sha256sum -c SHA256SUMS          # Linux

# 1. 运行环境与契约自检（CLI 0.47+ 新增）
npx -y @aikdna/kdna-cli@0.47.7 doctor --format human

# 2. 检查文件身份、契约坐标与内置 checksums（应显示 checksums: verified_document_2）
npx -y @aikdna/kdna-cli@0.47.7 inspect minimalist-communication-system-1.0.5.zh-CN.kdna --format human

# 3. 校验容器结构完整性与全图关系检查（0 环、0 冲突重叠）
npx -y @aikdna/kdna-cli@0.47.7 validate minimalist-communication-system-1.0.5.zh-CN.kdna --system --format human

# 4. 第一步：先读 6 章盲读目录（仅返回 30 条议题 ID 与盲读问题，不污染上下文）
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.5.zh-CN.kdna \
  --mode catalog --allow-read --format human

# 5. 第二步：只挑选与当前任务直接相关的 1–5 条判断 ID
#    CLI 0.47.7 默认 --format human 视图已完整输出选中条目与所有自动拉回闭包刹车节点的
#    Scope / Boundaries / Exceptions / Misuse 与行内 Qualified by:，无需再加 --view raw。
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.5.zh-CN.kdna \
  --mode exact_selection \
  --judgment-id diag:pseudo-choice-and-anti-script,quad:destructive-repair-priority-and-exception \
  --allow-read --format human
```

> **格式互斥与零选择规则**：
> - 供 Agent 对话上下文或人类阅读，用 **`--format human`**；供程序化 JSON 管线解析（同样完整保留闭包约束与安全边界），用 **`--compact`** 取代 `--format human`；**严禁同时传递 `--compact` 与 `--format human`**（`CLI 0.47+` 会直接返回 `KDNA_ARGUMENT_CONFLICT`）：
>   ```bash
>   npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.5.zh-CN.kdna \
>     --mode exact_selection \
>     --judgment-id quad:destructive-repair-priority-and-exception \
>     --compact --allow-read
>   ```
> - 若目录中 **0 条判断** 适用于当前任务，**选 0 条是完全合法的**——不要强行把不相关规则套在无关任务上。

### 3.3 `CLI 0.47.7` 进阶能力：一屏全景、统一 `lint` 体检、原子升级与多资产组合

```bash
# 一屏速览整套思想骨架（最高问题、共同认识、取舍优先序、顶层边界与反误用）
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.5.zh-CN.kdna \
  --mode overview --allow-read --format human

# 统一只读质检（格式 + 系统图告警 + 目录工艺检查 + 强制闭包下限；预期 [CLEAN]）
npx -y @aikdna/kdna-cli@0.47.7 lint minimalist-communication-system-1.0.5.zh-CN.kdna --format human

# 按章节 ID 精确读取整章（无需加 --mode catalog；6 个章节 ID 如下）：
# sec:essence-and-choice | sec:traps-and-gap | sec:core-principles
# sec:state-quadrant     | sec:goal-model    | sec:training-boundaries-meta
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.5.zh-CN.kdna \
  --section sec:state-quadrant --allow-read --format human

# 一次读取多份经显式授权的 .kdna 目录（零目录扫描；示例同时聚合本仓中英双语目录，实际可换为你的其他领域资产）
npx -y @aikdna/kdna-cli@0.47.7 read \
  --assets minimalist-communication-system-1.0.5.zh-CN.kdna,minimalist-communication-system-1.0.5.en.kdna \
  --mode catalog --allow-read --format human

# 查询任意 CLI 诊断或错误码含义与处置建议
npx -y @aikdna/kdna-cli@0.47.7 explain LOADER_VERSION_UNSUPPORTED --format human

# 重新导出 6 章单页审阅稿（与仓库内 REVIEW.md / REVIEW.en.md 逐字节一致；--output 绝不覆盖已有文件）
npx -y @aikdna/kdna-cli@0.47.7 review minimalist-communication-system-1.0.5.zh-CN.kdna \
  --allow-read --format human --output local-review.md

# 后续新版本发布或自建衍生版后，切换前先做语义差异与受影响下游判断审计，再原子切换（自动留存只读归档并支持 --restore 回滚）
npx -y @aikdna/kdna-cli@0.47.7 diff \
  minimalist-communication-system-1.0.5.zh-CN.kdna \
  /path/to/next-release.zh-CN.kdna \
  --format human
npx -y @aikdna/kdna-cli@0.47.7 activate /path/to/next-release.zh-CN.kdna \
  --target /path/to/live-minimalist-communication.kdna
```

---

## 四、直接复制给你的 AI 助手与本地只读 MCP（`0.8.11`）

### 4.1 本地终端 / IDE Agent（Claude Code、Cursor、Codex、Antigravity、OpenCode 等）

将本仓库下载到本地后，直接复制下面这段话发给你的 Agent（替换路径、语种文件与具体问题即可）：

```text
请先参考 https://aikdna.com/use.md，使用本地命令行工具 npx -y @aikdna/kdna-cli@0.47.7 读取我本机的《极简沟通判断系统》文件：
<替换为你的文件路径>/minimalist-communication-system-1.0.5.zh-CN.kdna

严格按以下四步执行：
1. 先运行 `read <文件> --mode catalog --allow-read --format human` 查看 6 章 30 条议题目录（严禁解压文件或使用 --mode whole_asset）；
2. 只挑出与我下面具体处境最相关的 1–4 条判断 ID，运行 `read <文件> --mode exact_selection --judgment-id <id1,id2> --allow-read --format human`；
3. 严格遵守返回结果中的适用阶段、类型化边界（exclude / out_of_domain / limit）、条件例外（When / Replacement limit）、反误用警示与自动闭合拉回的刹车判断；信息不足先停手核对，绝不替对方脑补心理动机，绝不生成操控话术；
4. 在回答末尾明确标出本次实际依据的资产版本号、判断 ID，以及触发了哪些边界或例外。

我想请你在台下帮我准备/复盘的沟通处境是：
<在这里描述你的真实情况>
```

### 4.2 无命令行的网页对话 AI（Kimi、豆包、DeepSeek、ChatGPT 网页版、Claude 网页版）

网页对话 AI 无法运行本地 CLI 时，**不要**直接把二进制 `.kdna` 传给它硬拆。请将仓库内的 [`REVIEW.md`](REVIEW.md)（中文）或 [`REVIEW.en.md`](REVIEW.en.md)（英文）上传或粘贴给网页 AI，并附一句边界提示：

```text
这是张零原创的《极简沟通判断系统》（v1.0.5）完整判断审阅稿。请只围绕我下面描述的沟通处境，先挑出最相关的 2–4 条判断及其配套刹车边界与条件例外，再帮我做台下准备或事后复盘：
- 严格区分实时现场与台下训练，不要在实时对话场景把 ACE 步骤当脚本照搬；
- 信息不足时直接标出未知并提出 1–3 个可核实的问题，不要替对方读心；
- 如果我起草的文字本身已经清晰、直接、不攻击且留有余地，请直接原样保留并说明理由，不要强行改圆滑；
- 遇到暴力、胁迫、违法或人身安全风险时，立刻停止沟通修复建议，优先安全与外部专业求助。
```

### 4.3 可选的本地只读多资产 MCP（`@aikdna/kdna-mcp-server@0.8.11`）

如果你的宿主客户端偏好通过本地 stdio MCP 只读接入而不直接调用 shell，现已发布的 **`@aikdna/kdna-mcp-server@0.8.11`**（约 `113 KB`，完整绑定 **`@aikdna/kdna-cli@0.47.7` / `Core 0.37.12` / `Read 0.13.6`**）原生支持单文件绑定与**显式可重复 `--asset` 多资产白名单**（零目录扫描，不越权发现文件）：

```json
{
  "mcpServers": {
    "kdna": {
      "command": "npx",
      "args": [
        "-y",
        "@aikdna/kdna-mcp-server@0.8.11",
        "--asset",
        "/absolute/path/to/minimalist-communication-system-1.0.5.zh-CN.kdna",
        "--asset",
        "/absolute/path/to/second-authorized-asset.kdna",
        "--allow-read"
      ]
    }
  }
}
```

接入后，宿主可调用 `kdna.catalog_all` 一次查看白名单内全部资产目录（或用 `kdna.catalog` 读取单份），再按 `asset_id`、`asset_version` 与 `judgment_ids` 精确调用 `kdna.read` 获取带完整闭包边界的正文。若在 MCP 下挂载加密 `.kdna` 文件，请使用 `--password-file <0600-path>` 或 `--password-fd <n>`（切勿使用 `/dev/stdin`）。完整配置说明请参阅 [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills)。

---

## 五、非商业个人二次衍生与本地加密（遵循 `CC BY-NC-SA 4.0`）

本仓库同步公开中英双语唯一声明式修订源 `source/minimalist-communication-system.draft.json` 与 `source/minimalist-communication-system.en.draft.json`（均为 `kdna.draft/1` 格式，声明 `provenance_mode: "works"`）。在遵守 `CC BY-NC-SA 4.0`（保留张零署名、非商业使用、相同方式共享）前提下，你可以基于个人非商业学习需要调整副本、校验并重新编译：

```bash
# 1. 复制一份个人修订源并调整内容（务必提升 asset.version，并在 lineage/history 中注明改动）
cp source/minimalist-communication-system.draft.json my-custom-draft.json

# 2. 结构与工艺预检（阻断错误 + 非阻断工艺建议）
npx -y @aikdna/kdna-cli@0.47.7 validate-input my-custom-draft.json --format human

# 3. 原子编译到新文件（自动生成 checksums.json 与 0644 权限，绝不覆盖原文件）
npx -y @aikdna/kdna-cli@0.47.7 create --draft my-custom-draft.json \
  --output my-custom-comm-1.0.5.zh-CN.kdna --allow-create --format human

# 4. 校验系统关系并对比与官方 v1.0.5 的语义差异
npx -y @aikdna/kdna-cli@0.47.7 validate my-custom-comm-1.0.5.zh-CN.kdna --system --format human
npx -y @aikdna/kdna-cli@0.47.7 diff \
  minimalist-communication-system-1.0.5.zh-CN.kdna \
  my-custom-comm-1.0.5.zh-CN.kdna --format human
```

若你基于本资产扩展了自己的私有个人笔记并希望纯本地加密留存（无需账号，零云端托管），可使用 `--password-prompt`（交互隐藏输入）或环境变量 `--password-env <VAR>`（切勿在命令行参数或聊天中写明文口令）：

```bash
npx -y @aikdna/kdna-cli@0.47.7 protect my-custom-comm-1.0.5.zh-CN.kdna \
  --output my-custom-comm-1.0.5.protected.kdna --password-prompt
```

> **加密边界提醒**：`kdna protect` 仅对 `payload.kdnab` 正文执行离线 AEAD 加密，外层 `kdna.json` 元数据（`title`、`summary`、`creator`、`keywords`、`version`）保持明文以便阅读器识别文件，请勿把私密内容写入外层标题或简介；同时务必离线保留未加密源稿，丢失口令将无法恢复密文。

---

## 六、当 AI 的输出不符合你的预期时（三路分诊）

使用本资产与 AI 协作时，如果对某条回复不满意，请先区分三类原因，切勿草率改写原件：

1. **只改当次产出**：AI 漏读了闭包刹车或误用了适用阶段 → 要求 AI 重新对照已加载判断修改本次回复；
2. **当次特殊例外**：你眼前的现实处境确实需要破例 → 仅针对这一次任务放行，保持原 `.kdna` 不动；
3. **反馈长期修订建议**：你发现原判断存在普遍盲区或边界缺口 → 欢迎在 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交彻底脱敏后的使用反馈（切勿上传真实他人聊天记录或私人敏感信息），供作者评估纳入后续版本迭代。
