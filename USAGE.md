# 使用指南（USAGE）

**简体中文** | [English](USAGE.en.md)

《极简沟通判断系统》（`v1.2.0`，英文正式名称 **Atomspeak Judgment System**，同步提供结构 1:1 对应的**简体中文版** `atomspeak-1.2.0.zh-CN.kdna` 与**英文版** `atomspeak-1.2.0.en.kdna`）面向两类使用者：**人类读者**（离线阅读、看清整套思想骨架）与 **AI Agent / 开发者**（一屏总览 `overview`、按需选读并自动带出配套边界与提醒）。所有官方协议工具与本地读取路径均**永久免注册账号**、纯离线运行。

> **`v1.2.0` 文件与校验信息**：
> - 官方公开 GitHub 仓库：[https://github.com/Atomspeak/atomspeak-kdna](https://github.com/Atomspeak/atomspeak-kdna)
> - 官方双语主页：[https://atomspeak.com](https://atomspeak.com)
> - **中文原件**：`atomspeak-1.2.0.zh-CN.kdna`（`5,431,489 B` / `5.18 MiB`，SHA-256 `17586e28284192c937b8c376fda098811d78ff47dfd3be93717b6d65fae2e72d`）· 目录 `6,550 B` · 源文件 `source/atomspeak.draft.json`（`199,451 B`）· 全文审阅稿 `REVIEW.md`（`213,772 B` / `1,038` 行）
> - **英文原件**：`atomspeak-1.2.0.en.kdna`（`5,465,138 B` / `5.21 MiB`，SHA-256 `e3ad12a123326525525ab1b38afda7ccd5ab63b6730842493e533c3dd4ded768`）· 目录 `6,433 B` · 源文件 `source/atomspeak.en.draft.json`（`215,339 B`）· 全文审阅稿 `REVIEW.en.md`（`223,174 B` / `1,038` 行）
> - **跨版本血缘兼容**：保留底层 `asset_uid: "uid:minimalist-communication-system"`，旧版 `v1.0.x–v1.1.0` 用户可直接用 `kdna diff` 与 `kdna activate` 无缝升级不断链。
> - **体积说明**：当前双语 `.kdna`（`5.18–5.21 MiB`，十进制约 `5.4 MB`）源于 Container `0.6.0` 为支持确定性分片读取而采用无压缩封装；确定性容器压缩规范由上游 [`RFC-0024`（`aikdna/kdna#484`）](https://github.com/aikdna/kdna/issues/484) 推进。
> - **校验清单**：`SHA256SUMS`（macOS 运行 `shasum -a 256 -c SHA256SUMS`，Linux 运行 `sha256sum -c SHA256SUMS`）
> - **配套工具**：推荐 `@aikdna/kdna-cli@0.48.0`、`@aikdna/kdna-mcp-server@0.10.0`（`io.github.aikdna/kdna-mcp-server`）与桌面端 `KDNA Reader v0.3.11-build38`（兼容旧版 `v0.3.4 build 30`）。

---

## 一、先划清边界：什么时候需要 `.kdna`，什么时候直接用 Markdown？

- **直接用普通 Markdown 就够的场景**：如果你只是想给 AI 记三五条个人表达习惯、会议偏好或零散读书笔记，写一份简明 Markdown 最省事，完全不需要 `.kdna`。
- **`.kdna` 发挥价值的场景**：
  1. **原则与底线自动联动**：当几十条同样正确的原则彼此制约（如“对自己情绪负责”与“绝不替他人伤害免责”、“通常先回应情绪”与“空转浪费时间时先给价值”、“拒绝操控套路”与“守护日常寒暄、留面子的人情温度”），`.kdna` 的 68 条关联关系能在 Agent 选中某条原则时，**自动把配套边界、例外与止步提醒一并带出**。
  2. **分清现场、台下与生命底线**：防止 Agent 把台下训练系统 ACE 搬进实时吵架现场，拒绝替人代写分手、离婚、决裂或冲动辞职等重大人生决断，日常情绪支持不掉书袋，信息不足时坦诚核对不读心，遇原本清晰直接的草稿原样保留不瞎改，遇暴力胁迫或生命危机时立即停下沟通修复。
  3. **多领域文件组合使用不互相冲淡**：同时挂载多份判断文件（如写作、代码评审与极简沟通）时，先通过 `--assets` 或 MCP `kdna.catalog_all` 浏览各份仅约 `6–8 KB` 的轻量目录，再按需精准读取。
  4. **独立归你持有、清晰可对比**：脱离单一聊天窗口，可在桌面阅读器中离线阅读，版本升级前可用 `kdna diff` 逐条看清变化再决定是否切换。
- **人与 AI 的责任边界**：AI 可以协助台下准备思路、推演选项与事后复盘，但对话发生当下承受压力、看见眼前具体的人、写下重大人生决断并承担后果，只能由你自己亲身完成。技术校验通过仅代表文件完整，**不替代法律、医疗或危机干预专业支持**。

---

## 二、轨道一：给人读（离线阅读与审阅）

### 方式 A：使用 KDNA Reader 桌面阅读器（macOS · Apple Silicon，推荐）

**KDNA Reader** 是永久免费的本地只读桌面阅读器（当前推荐 `v0.3.11 build 38`，Apple Silicon `arm64`，已获 Apple 公证；同时兼容旧版 `v0.3.4 build 30`）：

1. **免登录下载安装**：
   - 官方主下载：[https://aikdna.com/zh/downloads](https://aikdna.com/zh/downloads)（英文页：[https://aikdna.com/en/downloads](https://aikdna.com/en/downloads)）
   - GitHub 公开镜像与 SHA-256 校验：[https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.11-build38](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.11-build38)
2. **免登录离线打开本文件**：
   - 将仓库中的 `atomspeak-1.2.0.zh-CN.kdna`（或英文版 `atomspeak-1.2.0.en.kdna`）直接拖入 KDNA Reader 窗口，或在 macOS 终端运行：
     ```bash
     open -a "KDNA Reader" atomspeak-1.2.0.zh-CN.kdna
     # 英文版：
     # open -a "KDNA Reader" atomspeak-1.2.0.en.kdna
     ```
   - 所有文件内容与阅读记录均留在本地，无需登录账号（可选登录免费 `AIKDNA ID` 仅用于开启多标签页并排对照）。
3. **两种阅读视角**：
   - **判断视角**：按 7 个板块浏览全部 34 条判断的主张、理由、适用场景、停手边界、条件例外与常见误用，并点击关联跳转到配套制约提醒；
   - **资产视角**：集中查看整套系统的最高问题、共同认识、取舍排序、顶层边界、修订记录与三维关系图。

> **阅读顺序提醒**：左侧 7 个章节顺序是**为人类理解组织的议题地图**，不是实时对话时必须依次执行的步骤。

### 方式 B：Windows / Linux / 移动端或无桌面端读者

直接阅读仓库根目录下的 [`REVIEW.md`](REVIEW.md)（中文）或 [`REVIEW.en.md`](REVIEW.en.md)（英文）——两份审阅稿均由 `@aikdna/kdna-cli@0.48.0` 从对应 `v1.2.0` `.kdna` 原件无截断导出，完整呈现 7 章分组标题、34 条判断、类型化边界、校准理由、条件例外、反误用警示与 68 条关联关系。

---

## 三、轨道二：给 AI Agent 与开发者用（`@aikdna/kdna-cli@0.48.0`）

### 3.1 环境准备（macOS / Windows / Linux 通用，永久免账号）

- 需要 **Node.js `>= 22`**（可通过 `node -v` 核对）。
- 无需全局安装，直接通过 `npx -y @aikdna/kdna-cli@0.48.0` 按需运行（若高频使用，也可运行 `npm install -g @aikdna/kdna-cli@0.48.0` 省去 `npx` 启动耗时）。
- **中国大陆网络备选**：官方 npm 为首选；**仅当**访问 `registry.npmjs.org` 超时时，将 `--registry=https://registry.npmmirror.com` 放在 `-y` **之前**：
  ```bash
  npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.48.0 --version
  ```

### 3.2 标准命令行操作（先验哈希，再两步闭合读取）

**使用规则**：不要直接解压 `.kdna` 当作压缩包读取，也不要用 `--mode whole_asset` 期待正文内联（`whole_asset` 只返回元数据，不含判断正文）；请走 `catalog` → `exact_selection` 两步读取，确保配套边界与安全提醒自动带出。以下以中文版为例，将文件名替换为 `atomspeak-1.2.0.en.kdna` 即可操作英文版：

```bash
# 0. 获取仓库并核验双语 4 文件（两份 .kdna + 两份单源草案）SHA-256 完整性
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS        # macOS
# sha256sum -c SHA256SUMS          # Linux

# 1. 运行环境与契约自检
npx -y @aikdna/kdna-cli@0.48.0 doctor --format human

# 2. 检查文件身份、契约坐标与内置 checksums（应显示 checksums: verified_document_2）
npx -y @aikdna/kdna-cli@0.48.0 inspect atomspeak-1.2.0.zh-CN.kdna --format human

# 3. 校验容器结构完整性与全图关系检查（0 环、0 冲突重叠）
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.zh-CN.kdna --system --format human

# 4. 第一步：先读 7 章盲读目录（仅返回 34 条议题 ID 与盲读问题，不污染上下文）
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.zh-CN.kdna \
  --mode catalog --allow-read --format human

# 5. 第二步：只挑选与当前任务直接相关的 1–5 条判断 ID
#    默认 --format human 会完整输出选中条目以及自动带出的配套边界、例外与提醒。
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.zh-CN.kdna \
  --mode exact_selection \
  --judgment-id diag:pseudo-choice-and-anti-script,quad:destructive-repair-priority-and-exception \
  --allow-read --format human
```

> **格式互斥与零选择规则**：
> - 供 Agent 对话上下文或人类阅读，用 **`--format human`**；供程序化 JSON 管线解析，用 **`--compact`** 取代 `--format human`；**严禁同时传递 `--compact` 与 `--format human`**（CLI 会返回 `KDNA_ARGUMENT_CONFLICT`）。
> - 若目录中 **0 条判断** 适用于当前任务，**选 0 条是完全合法的**，不要强行把不相关规则套在无关任务上。

### 3.3 `CLI 0.48.0` 进阶能力：一屏全景、统一 `lint` 体检、原子升级与多资产组合

```bash
# 一屏速览整套思想骨架（最高问题、共同认识、取舍优先序、顶层边界与反误用）
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.zh-CN.kdna \
  --mode overview --allow-read --format human

# 统一只读质检（格式 + 系统图告警 + 目录工艺检查 + 闭包与示例检查；预期 [CLEAN]）
npx -y @aikdna/kdna-cli@0.48.0 lint atomspeak-1.2.0.zh-CN.kdna \
  --closure --trace-check --allow-read --format human

# 按章节 ID 精确读取整章（7 个章节 ID 如下）：
# sec:essence-and-choice | sec:traps-and-expression | sec:core-principles
# sec:state-quadrant     | sec:goal-model           | sec:practice-and-raft
# sec:limits-science-evolution
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.zh-CN.kdna \
  --section sec:state-quadrant --allow-read --format human

# 一次读取多份经显式授权的 .kdna 目录（零目录扫描）
npx -y @aikdna/kdna-cli@0.48.0 read \
  --assets atomspeak-1.2.0.zh-CN.kdna,atomspeak-1.2.0.en.kdna \
  --mode catalog --allow-read --format human

# 查询任意 CLI 诊断或错误码含义与处置建议
npx -y @aikdna/kdna-cli@0.48.0 explain LOADER_VERSION_UNSUPPORTED --format human

# 重新导出 7 章单页审阅稿（与仓库内 REVIEW.md / REVIEW.en.md 逐字节一致；--output 绝不覆盖已有文件）
npx -y @aikdna/kdna-cli@0.48.0 review atomspeak-1.2.0.zh-CN.kdna \
  --allow-read --format human --output local-review.md

# 从 v1.1.0 或后续版本无缝语义对比与原子升级（底层 asset_uid 保持不断链）
npx -y @aikdna/kdna-cli@0.48.0 diff \
  /path/to/previous.zh-CN.kdna \
  atomspeak-1.2.0.zh-CN.kdna --format human
npx -y @aikdna/kdna-cli@0.48.0 activate atomspeak-1.2.0.zh-CN.kdna \
  --target /path/to/live-atomspeak.kdna
```

---

## 四、直接复制给你的 AI 助手与本地只读 MCP（`0.10.0`）

### 4.1 本地终端 / IDE Agent（Claude Code、Cursor、Codex、Antigravity、OpenCode 等）

将本仓库下载到本地后，直接复制下面这段话发给你的 Agent（替换路径、语种文件与具体问题即可）：

```text
请先参考 https://aikdna.com/use.md，使用本地命令行工具 npx -y @aikdna/kdna-cli@0.48.0 读取我本机的《极简沟通判断系统》文件：
<替换为你的文件路径>/atomspeak-1.2.0.zh-CN.kdna

严格按以下四步执行：
1. 先运行 `read <文件> --mode catalog --allow-read --format human` 查看 7 章 34 条议题目录（严禁解压文件或使用 --mode whole_asset）；
2. 只挑出与我下面具体处境最相关的 1–4 条判断 ID，运行 `read <文件> --mode exact_selection --judgment-id <id1,id2> --allow-read --format human`；
3. 严格遵守返回结果中的适用阶段、停手边界、条件例外、误用提醒以及自动带出的关联限制：信息不足先核对不读心，不生成操控话术，不代写分手/离婚/决裂/裸辞等重大人生决断，日常情绪支持不掉书袋；
4. 在回答末尾明确标出本次实际依据的资产版本号、判断 ID，以及触发了哪些边界或例外。

我想请你在台下帮我准备/复盘的沟通处境是：
<在这里描述你的真实情况>
```

### 4.2 无命令行的网页对话 AI（Kimi、豆包、DeepSeek、ChatGPT 网页版、Claude 网页版）

网页对话 AI 无法运行本地 CLI 时，**不要**直接把二进制 `.kdna` 传给它硬拆。请将仓库内的 [`REVIEW.md`](REVIEW.md)（中文）或 [`REVIEW.en.md`](REVIEW.en.md)（英文）上传或粘贴给网页 AI，并附一句边界提示：

```text
这是张零原创的《极简沟通判断系统》（v1.2.0）完整判断审阅稿。请只围绕我下面描述的沟通处境，先挑出最相关的 2–4 条判断及其配套边界与条件例外，再帮我做台下准备或事后复盘：
- 严格区分实时现场与台下训练，不要在实时对话场景把 ACE 步骤当脚本照搬；
- 信息不足时直接承认未明并提出 1–3 个可核实的问题，不要替对方读心；
- 如果我起草的文字本身已经清晰、直接、不攻击且留有余地，请直接原样保留并说明理由，不要强行改圆滑；
- 涉及分手、离婚、决裂或裸辞等重大人生决断时，只帮我理清事实与后果，不要替我代写待发消息；
- 日常情绪交流用平实人话沟通，不主动堆砌论文或脑科学术语，只有我追问科学依据时才诚实说明机制与局限；
- 遇到暴力、胁迫、未成年人受侵害或生命危机信号时，立刻停止沟通修复建议，优先安全与当地真实专业求助。
```

### 4.3 可选的本地只读多资产 MCP（`@aikdna/kdna-mcp-server@0.10.0`）

如果你的宿主客户端偏好通过本地 stdio MCP 只读接入而不直接调用 shell，现已发布的 **`@aikdna/kdna-mcp-server@0.10.0`** 原生支持单文件绑定与**显式可重复 `--asset` 多资产白名单**（不扫描本地目录）：

```json
{
  "mcpServers": {
    "kdna": {
      "command": "npx",
      "args": [
        "-y",
        "@aikdna/kdna-mcp-server@0.10.0",
        "--asset",
        "/absolute/path/to/atomspeak-1.2.0.zh-CN.kdna",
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

本仓库同步公开中英双语唯一声明式修订源 `source/atomspeak.draft.json` 与 `source/atomspeak.en.draft.json`（均为 `kdna.draft/1` 格式，声明 `provenance_mode: "works"`）。在遵守 `CC BY-NC-SA 4.0`（保留张零署名、非商业使用、相同方式共享）前提下，你可以基于个人非商业学习需要调整副本、校验并重新编译：

```bash
# 1. 复制一份个人修订源并调整内容（务必提升 asset.version，并在 lineage/history 中注明改动）
cp source/atomspeak.draft.json my-custom-draft.json

# 2. 结构与工艺预检（阻断错误 + 非阻断工艺建议）
npx -y @aikdna/kdna-cli@0.48.0 validate-input my-custom-draft.json --format human

# 3. 原子编译到新文件（自动生成 checksums.json 与 0644 权限，绝不覆盖原文件）
npx -y @aikdna/kdna-cli@0.48.0 create --draft my-custom-draft.json \
  --output my-custom-atomspeak-1.2.0.zh-CN.kdna --allow-create --format human

# 4. 校验系统关系并对比与官方 v1.2.0 的语义差异
npx -y @aikdna/kdna-cli@0.48.0 validate my-custom-atomspeak-1.2.0.zh-CN.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 diff \
  atomspeak-1.2.0.zh-CN.kdna \
  my-custom-atomspeak-1.2.0.zh-CN.kdna --format human
```

若你基于本资产扩展了自己的私有个人笔记并希望纯本地加密留存（无需账号，零云端托管），可使用 `--password-prompt`（交互隐藏输入）或环境变量 `--password-env <VAR>`（切勿在命令行参数或聊天中写明文口令）：

```bash
npx -y @aikdna/kdna-cli@0.48.0 protect my-custom-atomspeak-1.2.0.zh-CN.kdna \
  --output my-custom-atomspeak-1.2.0.protected.kdna --password-prompt
```

> **加密边界提醒**：`kdna protect` 仅对 `payload.kdnab` 正文执行离线 AEAD 加密，外层 `kdna.json` 元数据（`title`、`summary`、`creator`、`keywords`、`version`）保持明文以便阅读器识别文件，请勿把私密内容写入外层标题或简介；同时务必离线保留未加密源稿，丢失口令将无法恢复密文。

---

## 六、当 AI 的输出不符合你的预期时（三路分诊）

使用本资产与 AI 协作时，如果对某条回复不满意，请先区分三类原因，切勿草率改写原件：

1. **只改当次产出**：AI 漏读了关联边界或混淆了现场与台下阶段 → 要求 AI 重新对照已加载判断修改本次回复；
2. **当次特殊例外**：你眼前的现实处境确实需要破例 → 仅针对这一次任务自行调整，保持原 `.kdna` 不动；
3. **反馈长期修订建议**：你发现原判断存在普遍盲区 → 欢迎在 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交彻底脱敏后的使用反馈（切勿上传真实他人聊天记录或私人敏感信息），供作者评估纳入后续版本。
