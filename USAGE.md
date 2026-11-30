# 使用指南（USAGE）

《极简沟通判断系统》（`minimalist-communication-system-1.0.0.zh-CN.kdna`）面向两类使用者：**人类读者**（离线精读、建立高清心智骨架）与 **AI Agent / 开发者**（按任务精确选读、触发“油门—刹车”图闭包）。所有官方协议工具与本地读取路径均**永久免注册账号**、纯离线运行。

> **v1.0.0 制品校验坐标（已实测）**：
> - 官方仓库：[https://github.com/Atomspeak/atomspeak-kdna](https://github.com/Atomspeak/atomspeak-kdna)
> - 资产原件：`minimalist-communication-system-1.0.0.zh-CN.kdna`（`3,109,447 B` / `2.97 MiB`，SHA-256 `fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`）
> - 盲读目录（`--mode catalog --format human`）：`6,136 B`（`5.99 KB`，占全文审阅稿 `3.58%`）
> - 单源修订稿：`source/minimalist-communication-system.draft.json`（`153,039 B`，SHA-256 `e66a73ae029c9f605bfad085dfe8bd3f574ea6416932c965013535380f2af03b`）
> - 全文审阅稿：`REVIEW.md`（`171,622 B` / `854` 行）
> - 校验清单：`SHA256SUMS`（macOS 运行 `shasum -a 256 -c SHA256SUMS`，Linux 运行 `sha256sum -c SHA256SUMS`）
> - 本文档所列全部 `@aikdna/kdna-cli@0.46.0` 命令均已在 Node.js `v22.22.3` 对真实 v1.0.0 原件实测通过，无冲突参数组合。

---

## 一、先划清边界：什么时候需要 `.kdna`，什么时候直接用 Markdown？

- **直接用普通 Markdown 就够的场景**：如果你只是想给 AI 记三五条个人表达习惯、会议偏好或零散读书笔记，写一份简明 Markdown 最省事，完全不需要 `.kdna`。
- **`.kdna` 发挥不可替代价值的场景**：
  1. **系统级张力与“油门—刹车”机械闭合**：当几十条同样正确的原则彼此制约（如“对自己情绪负责”与“绝不替他人伤害免责”、“通常先回应情绪”与“空转浪费时间时先给价值”），`.kdna` 的类型化关系图能在 Agent 选中任意一条“油门”时，**确定性自动拉回配套刹车条目正文与理由**（在当前 `CLI 0.46.0` 默认 `--view body` 视图下，闭包节点仅渲染核心主张与理由而不单独展开其 `Boundaries`/`Exceptions` 子块；本资产已将每条刹车的核心停手条件与例外转折内嵌进主陈述做双重防呆，若需同时展开闭包节点的完整 `Scope`/`Boundaries`/`Exceptions`/`Misuse` 子块，可在命令中加 `--view raw`）；
  2. **硬阶段隔离与安全阀**：阻止 Agent 把台下自我训练支架（ACE 六步骤）当成吵架现场的对话脚本，并在信息不足时强制停手防读心、遇清晰表达时零误杀放行、遇暴力胁迫时立即熔断；
  3. **多资产叠加协作**：当你同时挂载多份领域判断资产（例如写作规范 + 专业审查 + 极简沟通）时，先读各份资产仅数 KB 的 `catalog` 目录再精确选读，避免长提示词互相冲淡；
  4. **独立可审、可演进的作品身份**：脱离单一聊天窗口，可在桌面阅读器中为人清晰呈现，后续升级可通过 `kdna diff` 逐条看清变化后再决定是否切换。
- **人与 AI 的责任边界**：AI 可以协助台下准备措辞、模拟推演与事后复盘，但对话发生当下承受压力、看见眼前具体的人并承担选择后果，必须由当事人亲自完成。技术校验通过只证明文件格式与读取闭包完整，**不授予外部执行权限，也不替代法律、医疗或危机干预专业支持**。

---

## 二、轨道一：给人读（人类离线精读与审阅）

### 方式 A：使用 KDNA Reader 桌面阅读器（macOS · Apple Silicon，推荐）

**KDNA Reader** 是永久免费的本地只读桌面阅读器（当前版本 `v0.3.4 build 30`，Apple Silicon `arm64`，已获 Apple 公证；Windows 与移动端后续推出）：

1. **免登录下载安装**：
   - 官方主下载：[https://aikdna.com/zh/downloads](https://aikdna.com/zh/downloads)（英文页：[https://aikdna.com/en/downloads](https://aikdna.com/en/downloads)）
   - GitHub 公开镜像与 SHA-256 校验：[https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.4-build30](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.4-build30)
2. **免登录离线打开本资产**：
   - 将仓库中的 `minimalist-communication-system-1.0.0.zh-CN.kdna` 直接拖入 KDNA Reader 窗口，或在 macOS 终端运行：
     ```bash
     open -a "KDNA Reader" minimalist-communication-system-1.0.0.zh-CN.kdna
     ```
   - 所有文件内容与阅读记录均留在本地，无需登录账号（自愿登录免费 `KDNA ID` 仅用于开启多标签页并排对照）。
3. **两种核心阅读视角**：
   - **判断视角**：按 6 个议题域章节浏览全部 30 条判断的主张、接受代价、判断机制、理由、适用前提、停用边界、条件例外与可预见误用，并点击关联边跳转到配套刹车条目；
   - **资产视角**：集中审阅整套系统的最高问题、世界观前提、价值优先排序、资产级红线与三维关系拓扑视图。

> **阅读顺序提醒**：左侧 6 个章节顺序是**为人类理解组织的议题地图**，不是实时对话时必须依次执行的步骤。

### 方式 B：Windows / Linux / 移动端或无桌面端读者

直接阅读仓库根目录下的 `REVIEW.md`——该文件由官方 `@aikdna/kdna-cli@0.46.0` 从 `.kdna` 原件无截断导出，完整保留全部 30 条判断、条件例外、反误用警示与关联关系。

---

## 三、轨道二：给 AI Agent 与开发者用（两步按需闭合读取）

### 3.1 环境准备（macOS / Windows / Linux 通用，永久免账号）

- 需要 **Node.js `>= 22`**（可通过 `node -v` 核对）。
- 无需全局安装，直接通过 `npx -y @aikdna/kdna-cli@0.46.0` 按需运行。
- **中国大陆网络备选**：官方 npm 为首选；**仅当**访问 `registry.npmjs.org` 超时时，将 `--registry=https://registry.npmmirror.com` 放在 `-y` **之前**：
  ```bash
  npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.46.0 --version
  ```

### 3.2 标准命令行操作（先验哈希，再两步闭合读取；全部命令已实测）

**硬纪律**：严禁直接解压 `.kdna` 当作 ZIP/原始文本硬塞进上下文，也不要用 `--mode whole_asset` 期待正文内联——请始终走官方 `catalog` → `exact_selection` 两步读取，确保强制闭包刹车自动送达。

```bash
# 0. 获取仓库并核验制品与单源草案 SHA-256 完整性（防下载损坏或篡改）
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS        # macOS
# sha256sum -c SHA256SUMS          # Linux

# 1. 检查文件身份、契约坐标与摘要（不展开判断正文）
npx -y @aikdna/kdna-cli@0.46.0 inspect minimalist-communication-system-1.0.0.zh-CN.kdna --format human

# 2. 校验容器结构完整性与系统关系检查（0 环、0 冲突重叠）
npx -y @aikdna/kdna-cli@0.46.0 validate minimalist-communication-system-1.0.0.zh-CN.kdna --system --format human

# 3. 第一步：先读目录（仅返回 30 条议题 ID 与盲读问题，不污染上下文）
npx -y @aikdna/kdna-cli@0.46.0 read minimalist-communication-system-1.0.0.zh-CN.kdna \
  --mode catalog --format human --allow-read

# 4. 第二步：只挑选与当前任务直接相关的 1–5 条判断 ID
#    说明：选中条目完整展示主陈述、适用范围、方法、理由、边界、条件例外与误用提醒；
#    闭包自动拉回的关联刹车节点在默认 --view body 视图下渲染主陈述与理由（本资产已将刹车核心
#    停手底线与例外转折内嵌进主陈述做双重防呆）；如需同时展开闭包节点的独立 Scope / Boundaries /
#    Exceptions / Misuse 子块，加上 --view raw 即可。
#    示例：处理“用户要求写高情商话术”或“破坏型对话修复”
npx -y @aikdna/kdna-cli@0.46.0 read minimalist-communication-system-1.0.0.zh-CN.kdna \
  --mode exact_selection \
  --judgment-id diag:pseudo-choice-and-anti-script,quad:destructive-repair-priority-and-exception \
  --format human --allow-read
```

> **输出格式与视图选择（`--format human` 与 `--compact` 二选一，不要同时混用）**：
> - 供 Agent 对话上下文或人类日常读取，使用 **`--format human`**；
> - 若在 `CLI 0.46.0` 上希望同时展开闭包关联节点的独立 `Scope` / `Boundaries` / `Exceptions` / `Misuse` 子块，追加 **`--view raw --format human`**；
> - 供程序化 JSON 管线解析（精简包装同时保留全部已选条目的安全边界与闭包），用 **`--compact`** 取代 `--format human`：
>   ```bash
>   npx -y @aikdna/kdna-cli@0.46.0 read minimalist-communication-system-1.0.0.zh-CN.kdna \
>     --mode exact_selection \
>     --judgment-id quad:destructive-repair-priority-and-exception \
>     --compact --allow-read
>   ```
> - 若目录中 **0 条判断** 适用于当前任务，**选 0 条是完全合法的**——不要强行把不相关规则套在无关任务上。

### 3.3 导出单页审阅稿与版本差异比对

```bash
# 重新导出完整的单页审阅伴随稿（与仓库内 REVIEW.md 逐字节一致；--output 不会覆盖已有同名文件）
npx -y @aikdna/kdna-cli@0.46.0 review minimalist-communication-system-1.0.0.zh-CN.kdna \
  --allow-read --format human --output local-review.md

# 后续版本（如 v1.1.0）发布后，切换前先语义比对变化与下游受影响判断
npx -y @aikdna/kdna-cli@0.46.0 diff \
  minimalist-communication-system-1.0.0.zh-CN.kdna \
  minimalist-communication-system-1.1.0.zh-CN.kdna \
  --format human
```

---

## 四、直接复制给你的 AI 助手（提示词模板）

### 4.1 本地终端 / IDE Agent（Claude Code、Cursor、Codex、Antigravity、OpenCode 等）

将本仓库下载到本地后，直接复制下面这段话发给你的 Agent（替换路径与具体问题即可）：

```text
请先参考 https://aikdna.com/use.md，使用本地命令行工具 npx -y @aikdna/kdna-cli@0.46.0 读取我本机的《极简沟通判断系统》文件：
<替换为你的文件路径>/minimalist-communication-system-1.0.0.zh-CN.kdna

严格按以下两步执行：
1. 先运行 `read <文件> --mode catalog --format human --allow-read` 查看 30 条议题目录（严禁解压文件或使用 --mode whole_asset）；
2. 只挑出与我下面具体处境最相关的 1–4 条判断 ID，运行 `read <文件> --mode exact_selection --judgment-id <id1,id2> --format human --allow-read`；
3. 严格遵守返回结果中的适用阶段、停用边界、条件例外（When / Replacement limit）、反误用警示与自动闭合拉回的刹车判断；信息不足先停手核对，绝不替对方脑补心理动机，绝不生成操控话术；
4. 在回答末尾明确标出本次实际依据的判断 ID、版本号，以及触发了哪些边界或例外。

我想请你在台下帮我准备/复盘的沟通处境是：
<在这里描述你的真实情况>
```

### 4.2 无命令行的网页对话 AI（Kimi、豆包、DeepSeek、ChatGPT 网页版、Claude 网页版）

网页对话 AI 无法运行本地 CLI 时，**不要**直接把二进制 `.kdna` 传给它硬拆。请将仓库内的 `REVIEW.md`（或你从中摘取的相关判断条目）上传或粘贴给网页 AI，并附一句边界提示：

```text
这是张零原创的《极简沟通判断系统》（v1.0.0）完整判断审阅稿。请只围绕我下面描述的沟通处境，先挑出最相关的 2–4 条判断及其配套刹车边界与条件例外，再帮我做台下准备或事后复盘：
- 严格区分实时现场与台下训练，不要在实时对话场景把 ACE 步骤当脚本照搬；
- 信息不足时直接标出未知并提出 1–3 个可核实的问题，不要替对方读心；
- 如果我起草的文字本身已经清晰、直接、不攻击且留有余地，请直接原样放行并说明理由，不要强行改圆滑；
- 遇到暴力、胁迫、违法或人身安全风险时，立刻停止沟通修复建议，优先安全与外部专业求助。
```

### 4.3 关于可选的本地只读 MCP（`@aikdna/kdna-mcp-server`）

如果你的客户端偏好通过本地 stdio MCP 只读接入单份 `.kdna`，可参考 [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) 配置 `@aikdna/kdna-mcp-server@0.8.4`（OS `argv` 显式绑定单文件 + `--allow-read`）。需如实说明：当前已发布的 `mcp-server@0.8.4` 内部锁定 `CLI 0.45.2`，在渲染部分 `0.46.0` 新增的条件例外说明文案上略逊于直接运行 `@aikdna/kdna-cli@0.46.0`，因此**现阶段优先推荐直接 CLI 路线**。

---

## 五、非商业个人二次衍生与校验（遵循 `CC BY-NC-SA 4.0`）

本仓库同步公开唯一修订源 `source/minimalist-communication-system.draft.json`（`kdna.draft/1` 格式）。在遵守 `CC BY-NC-SA 4.0`（保留张零署名、非商业使用、相同方式共享）前提下，你可以基于个人非商业学习需要调整副本、校验并重新编译：

```bash
# 1. 复制一份个人修订源并调整内容（务必提升 asset.version，并在 description/history 中注明改动）
cp source/minimalist-communication-system.draft.json my-custom-draft.json

# 2. 结构与工艺预检（阻断错误 + 9 类非阻断工艺提示）
npx -y @aikdna/kdna-cli@0.46.0 validate-input my-custom-draft.json --format human

# 3. 原子编译到新文件（绝不覆盖原文件）
npx -y @aikdna/kdna-cli@0.46.0 create --draft my-custom-draft.json \
  --output my-custom-comm-1.0.1.zh-CN.kdna --allow-create

# 4. 校验系统关系并对比与官方 v1.0.0 的语义差异
npx -y @aikdna/kdna-cli@0.46.0 validate my-custom-comm-1.0.1.zh-CN.kdna --system --format human
npx -y @aikdna/kdna-cli@0.46.0 diff \
  minimalist-communication-system-1.0.0.zh-CN.kdna \
  my-custom-comm-1.0.1.zh-CN.kdna --format human
```

若你基于本资产扩展了自己的私有个人笔记并希望纯本地加密留存（无需账号，零云端托管），可使用 `--password-prompt`（交互隐藏输入）或环境变量 `--password-env <VAR>`（切勿在命令行参数或聊天中写明文口令）：

```bash
npx -y @aikdna/kdna-cli@0.46.0 protect my-custom-comm-1.0.1.zh-CN.kdna \
  --output my-custom-comm-1.0.1.protected.kdna --password-prompt
```

> **加密边界提醒**：`kdna protect` 仅对 `payload.kdnab` 正文执行离线 AEAD 加密，外层 `kdna.json` 元数据（`title`、`summary`、`creator`、`keywords`、`version`）保持明文以便阅读器识别文件，请勿把私密内容写入外层标题或简介；同时务必离线保留未加密源稿，丢失口令将无法恢复密文。

---

## 六、当 AI 的输出不符合你的预期时（三路分诊）

使用本资产与 AI 协作时，如果对某条回复不满意，请先区分三类原因，切勿草率改写原件：

1. **只改当次产出**：AI 漏读了闭包刹车或误用了适用阶段 → 要求 AI 重新对照已加载判断修改本次回复；
2. **当次特殊例外**：你眼前的现实处境确实需要破例 → 仅针对这一次任务放行，保持原 `.kdna` 不动；
3. **反馈长期修订建议**：你发现原判断存在普遍盲区或边界缺口 → 欢迎在 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交脱敏后的使用反馈（切勿上传真实他人聊天记录或私人敏感信息），供作者评估纳入后续版本迭代。
