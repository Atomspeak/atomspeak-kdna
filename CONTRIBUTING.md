# 贡献与协作指南（CONTRIBUTING）

感谢你关注并参与 [`Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)（《极简沟通判断系统》/ **Atomspeak Judgment System** 公开 `.kdna` 资产）。

与常规多人协作的开源软件库不同，本公开仓库承载的是一部**单作者原创思想与判断作品**（采用 `CC BY-NC-SA 4.0` 免费非商业署名共享许可，保留独家商业版权）。为了兼顾社区开放反馈与思想体系的纯粹一致，请你在提交 Issue 或 Pull Request 前先了解以下协作边界。

---

## 一、核心思想权属与修订机制

1. **单作者原创判断主权**：《极简沟通判断系统》（含 7 章 34 条核心判断、边界、条件例外与 68 条关联关系）由 **张零（Zhang Ling）** 原创并享有完整著作权。核心判断条款的新增、改写、边界调整与正式版本签发，**始终由作者本人审定拍板**。
2. **不接受直接改写核心立场的 Pull Request**：我们欢迎你在 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 中对任何一条判断提出质疑、反例或边界案例讨论，但**不接受直接修改 `source/atomspeak*.draft.json` 中核心立场或直接替换成品 `.kdna` 文件的 PR**。
3. **单源修订与透明演化**：作者在采纳社区有价值的边界反馈后，会统一在中英双语声明式修订源（[`source/atomspeak.draft.json`](source/atomspeak.draft.json) 与 [`source/atomspeak.en.draft.json`](source/atomspeak.en.draft.json)）中更新并升级版本号，通过 `@aikdna/kdna-cli@0.48.0` 重新编译、同步更新 `REVIEW.md` / `REVIEW.en.md` 与 `SHA256SUMS`，并利用 `kdna diff` 向社区公开每一代判断的具体变动，供采用者知情决定是否升级。

---

## 二、我们非常欢迎哪些贡献？

### 1. 通过 [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) 提交反馈与讨论

- **真实 Agent 边界案例**：你在 Claude Code、Codex、Cursor、OpenCode、GitHub Copilot、Antigravity 或其他兼容 Agent 中加载本 `.kdna` 文件后，如果遇到某类真实高压沟通场景下 Agent 仍然出现漏掉关键边界提醒、误读原则、话术跑偏或过度干预的情况，请提供**彻底脱敏后的情境摘要、触发问题、模型/宿主信息与实际表现**。
- **阅读与理解反馈**：在桌面端 **KDNA Reader** 或 [`REVIEW.md`](REVIEW.md) / [`REVIEW.en.md`](REVIEW.en.md) 中阅读时，若发现表述歧义、概念衔接不清、学术边界不够审慎或容易引发误读的句子，欢迎直接指出。
- **多语言译名与表达讨论**：欢迎讨论《极简沟通》（Atomspeak）核心概念在英文或其他语种中的地道自然表达。
- **后续场景延伸建议**：针对亲密关系、家庭代际、职场协作等细分高频场景的讨论与延伸建议。

### 2. 欢迎直接提交 Pull Request 的范围

- **文档勘误与清晰度优化**：修正 `README.md`、`README.en.md`、`USAGE.md`、`USAGE.en.md`、`HISTORY.md`、`HISTORY.en.md`、`EVIDENCE.md`、`EVIDENCE.en.md`、`CONTRIBUTING.md`、`SECURITY.md` 中的错别字、排版错误、断链或更易懂的说明措辞；
- **自动化校验与工程体验改进**：改进 `.github/workflows/verify-kdna.yml`、Issue/PR 模板或跨平台命令兼容性（macOS / Linux / Windows）；
- **经实测的宿主接入补充**：在 `USAGE.md` / `USAGE.en.md` 中补充经过本机实跑验证的合规 Agent 接入示例（须严守零账号、无明文口令泄漏及 CLI 参数规范）。

---

## 三、提交前必须遵守的隐私与质量红线

1. **严禁上传他人真实隐私与敏感材料**：
   - 在提交 Issue 案例、复现记录或 PR 时，**绝对禁止**上传真实他人的聊天记录截图、原话原文、真实姓名、手机号/微信号、家庭地址、公司内部机密、未公开合同或任何可识别特定个人的隐私数据；
   - 所有案例请改写为**最小化、彻底脱敏的说明性情境**（不改变核心冲突机制即可）。
2. **严禁提交未经授权的受版权保护内容**：不要将第三方书籍原文、付费课程文稿或未获授权的资料粘贴到 Issue 或 PR 中。
3. **提交 PR 前的本地自检**：
   - 确认你的 PR **未擅自改动** `atomspeak-1.2.0.*.kdna`、`source/atomspeak*.draft.json`、`REVIEW.md`、`REVIEW.en.md` 与 `SHA256SUMS`；
   - 确认未带入 `.DS_Store`、临时草稿或包含本机绝对路径的日志；
   - 在仓库根目录运行以下本地校验并确保全部通过：

```bash
# 1. 核验双语 4 文件 SHA-256（macOS 用 shasum -a 256，Linux 用 sha256sum）
shasum -a 256 -c SHA256SUMS

# 2. 校验中英双语单源与成品（要求 0 错误 0 建议、系统与 lint 检查全绿）
npx -y @aikdna/kdna-cli@0.48.0 validate-input source/atomspeak.draft.json --format human
npx -y @aikdna/kdna-cli@0.48.0 validate-input source/atomspeak.en.draft.json --format human
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.zh-CN.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.en.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 lint atomspeak-1.2.0.zh-CN.kdna --closure --trace-check --allow-read --format human
npx -y @aikdna/kdna-cli@0.48.0 lint atomspeak-1.2.0.en.kdna --closure --trace-check --allow-read --format human
```

---

## 四、基于本资产创作你自己的非商业衍生判断文件

如果你想按个人习惯增补条款、调整表达风格，或在本资产基础上做二次整理：

- 你完全可以依据 **`CC BY-NC-SA 4.0`** 在你自己的本地环境或独立非商业仓库中修改 `source/atomspeak.draft.json`（或 `source/atomspeak.en.draft.json`）并编译生成属于你的 `.kdna` 衍生文件（具体步骤见 [`USAGE.md`](USAGE.md)）；
- 公开发布衍生版本时，必须：**① 保留对原作者张零（Zhang Ling）与本仓库的清晰署名；② 明确标明你所做的修改，不得冒充作者张零的官方版本；③ 仅限非商业用途；④ 以相同的 `CC BY-NC-SA 4.0` 协议共享**。

---

## 五、许可协议与商业授权

- **贡献许可声明**：向本仓库提交文档、勘误或脚本 Pull Request，即表示你同意将你的贡献按本仓库现行的 [`CC BY-NC-SA 4.0`](LICENSE) 许可协议公开发布；
- **商业版权独有保留**：本仓库中《极简沟通判断系统》（Atomspeak Judgment System）及其全部原创内容的完整著作权与**独家商业版权归作者张零（Zhang Ling）独有**。任何商业用途（包括但不限于商业课程、企业培训、付费咨询工具包、商业 SaaS 或付费 AI 产品内置/转售等）均须事先获得作者书面授权。
- **商业授权联系**：`hi@aikdna.com`
