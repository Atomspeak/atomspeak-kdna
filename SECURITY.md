# 安全、隐私与合规响应政策（SECURITY）

本仓库（[`Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)）发布的是《极简沟通判断系统》（**Atomspeak Judgment System**）公开 `.kdna` 判断资产、声明式单源与配套说明文档，不包含服务端运行程序或任何用户数据采集代码。

为保障社区使用者的隐私安全、尊重原创知识产权并维护底层工具链可靠性，如你发现以下任意一类问题，请遵循本文件的负责任报告路径，**不要直接在公开 Issue 中披露未脱敏隐私或尚未修复的安全漏洞细节**。

---

## 一、三类事项的负责任报告渠道

### 1. 仓库内容中的隐私、敏感信息或归功疏漏

如果你在本仓库的 `.kdna` 资产、单源 JSON、说明文档、评测摘录或提交历史中，发现任何以下问题：
- 意外残留的个人隐私、第三方可识别信息或敏感路径；
- 外部思想来源、科学文献或引用的归功疏漏、事实偏差；
- 校验和（`SHA256SUMS`）异常或疑似被篡改的第三方镜像分发链接。

**报告方式**：请发送私密邮件至 **`hi@aikdna.com`**，邮件标题建议注明 `[Privacy/Attribution] Atomspeak/atomspeak-kdna`，并附上具体文件路径、行号与问题描述。我们将在核实后尽快处理并同步更新。

### 2. 版权侵权、违反 `CC BY-NC-SA 4.0` 或恶意滥用

本仓库《极简沟通》（Atomspeak）核心判断系统采用 **`CC BY-NC-SA 4.0`** 免费非商业署名共享许可公开发布，**著作权与独家商业版权归作者张零（Zhang Ling）独有**；同时，本资产在底层边界与反误用条款中明确禁止用作操控话术生成器、重大人生决断代笔工具，或在暴力/胁迫情境下劝和忍让。

如果你发现以下情形，欢迎向我们通报：
- 未经作者书面授权的商业使用（例如将本 `.kdna` 资产、单源或改编版打包进付费课程、商业培训教材、付费咨询产品或商业 SaaS / 付费 AI 应用中售卖或内置）；
- 冒充作者张零名义发布篡改版 `.kdna` 文件；
- 将本资产恶意改写并包装用于欺诈、骚扰、胁迫或操控他人。

**报告方式**：请将相关页面链接、截图或线索发送至 **`hi@aikdna.com`**，邮件标题建议注明 `[Compliance/Abuse] Atomspeak/atomspeak-kdna`。

### 3. 底层 `.kdna` 容器、`CLI` 或 `KDNA Reader` 工具链自身的安全漏洞

本仓库仅托管《极简沟通》（Atomspeak）领域判断内容，底层文件格式规范、命令行工具链与桌面阅读器由 AIKDNA 官方上游维护。如你发现底层容器解析、离线 AEAD 加密、CLI 执行或桌面端阅读器的安全漏洞，请按对应组件提交至官方上游渠道：

| 受影响组件 | 对应公开上游入口与安全报告渠道 |
| :--- | :--- |
| **`.kdna` 容器规范、`@aikdna/kdna-core`、`@aikdna/kdna-read`** | 公开上游仓库 [`aikdna/kdna`](https://github.com/aikdna/kdna)（请参阅该仓 `SECURITY.md`）或私密邮件至 **`hi@aikdna.com`** |
| **命令行工具 `@aikdna/kdna-cli` 与 Agent 技能包** | 公开上游仓库 [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli) / [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) 或私密邮件至 **`hi@aikdna.com`** |
| **桌面端软件 `KDNA Reader`** | 官方签名发布与校验镜像见 [`aikdna/kdna-reader-releases`](https://github.com/aikdna/kdna-reader-releases)；安全漏洞请直接私密邮件报告至 **`hi@aikdna.com`**（标题注明 `[Security] KDNA Reader`），避免提前公开未修复细节 |

---

## 二、使用者本地完整性校验建议

如果你不是通过本官方仓库（`https://github.com/Atomspeak/atomspeak-kdna`）直接克隆，而是从他人转发或镜像站获得了 `.kdna` 文件，请务必在交给 AI Agent 或导入阅读器之前先做离线校验：

```bash
# 1. 对照官方 SHA256SUMS 核验字节未被篡改
shasum -a 256 -c SHA256SUMS   # macOS
sha256sum -c SHA256SUMS       # Linux

# 2. 使用官方 CLI 核验中英双语容器完整性与图语义状态
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.zh-CN.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.en.kdna --system --format human
```

若校验和不匹配或容器报出格式/完整性异常，请立即停止使用并重新从本官方仓库获取原件。

---

## 三、紧急现实安全声明

本仓库发布的判断资产仅服务于成年人日常沟通的自我觉察、事前准备与事后复盘，**不提供且不能替代紧急安全救援、法律意见、医疗急救或临床心理危机干预**。

如果你或身边的人正在遭遇家庭暴力、跟踪威胁、胁迫控制、未成年人受侵害或任何自伤轻生危机，请**立即优先脱离危险并联系当地警方、急救中心或专业危机与法律支持机构**。
