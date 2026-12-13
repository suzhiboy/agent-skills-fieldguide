# Agent Skills Fieldguide · GitHub 实用技能精选

[English](README.md) · **简体中文** · [实战剧本](docs/playbooks.zh-CN.md) · [安装与评估](docs/install-and-evaluate.md) · [固定版本索引](sources.lock.json)

![16 Agent Skills 精选，7 个随仓库收录](assets/fieldguide.svg)


先按你要解决的问题选技能，不按星数堆链接。每项都附原作者、固定提交、使用场景和许可。

## 从哪开始

- **修 bug**：systematic-debugging 定位根因 → test-driven-development 补回归 → verification-before-completion 运行实际验证。
- **处理 PR**：gh-fix-ci 定位失败步骤，gh-address-comments 整理问题，receiving-code-review 判断建议是否适用。
- **做界面**：frontend-design 先定视觉方向；已有 React/Next.js 页面卡顿，转查 react-best-practices 的相关规则。

## 目录

| 场景 | 技能 | 什么时候用 | 收录方式 |
| --- | --- | --- | --- |
| 交付核验 | [verification-before-completion](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion) | 在说“修好了”之前，现场运行对应的验证命令并读结果。 | [随仓库收录](skills/verification-before-completion/) |
| 代码评审 | [receiving-code-review](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/receiving-code-review) | 先核对评审意见是否适用，再修改；不把每条建议都当成正确答案。 | [随仓库收录](skills/receiving-code-review/) |
| 测试驱动 | [test-driven-development](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development) | 先写能稳定失败的测试，再最小实现，最后重构。 | [随仓库收录](skills/test-driven-development/) |
| 排查根因 | [systematic-debugging](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging) | 沿数据流追踪异常，验证根因后再修；上游目录含示例程序和脚本。 | 仅上游链接 |
| 架构设计 | [codebase-design](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/codebase-design) | 识别调用方负担过重的接口，用更小的接口封装真实复杂度。 | 仅上游链接 |
| 故障复现 | [diagnosing-bugs](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/diagnosing-bugs) | 先建立可重复的失败反馈，再缩小范围、验证假设并写回归测试。 | 仅上游链接 |
| 领域建模 | [domain-modeling](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/domain-modeling) | 把含糊的业务术语变成团队共用的词汇表，并把取舍记录成 ADR。 | [随仓库收录](skills/domain-modeling/) |
| 界面设计 | [frontend-design](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design) | 先确定界面的视觉方向，再统一字体、间距和动效，避免套模板感。 | [随仓库收录](skills/frontend-design/) |
| 文档处理 | [docx](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/docx) | 创建或编辑 Word 文件；上游含格式验证和渲染辅助脚本。 | 仅上游链接 |
| 技能开发 | [skill-creator](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator) | 用实例评估 Skill 是否触发、能否稳定改善结果，再据此迭代。 | 仅上游链接 |
| CI 排查 | [gh-fix-ci](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-fix-ci) | 定位 GitHub Actions 失败日志和失败步骤；需要有权限的 GitHub CLI。 | 仅上游链接 |
| PR 反馈 | [gh-address-comments](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-address-comments) | 整理当前分支 PR 的反馈，再明确这次要处理哪些项；需要 GitHub CLI。 | 仅上游链接 |
| 前端性能 | [react-best-practices](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-best-practices) | 按规则查 React/Next.js 请求瀑布、包体和渲染开销；从上游取得完整规则集。 | 仅上游链接 |
| PDF 处理 | [pdf](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/pdf) | 提取 PDF 或处理表单；先用副本验证页面和字段。 | 仅上游链接 |
| 任务交接 | [handoff](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/handoff) | 交接时保留目标、已验证状态和下一步，不传账号凭据。 | [随仓库收录](skills/handoff/) |
| 团队沟通 | [internal-comms](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/internal-comms) | 把零散进度整理成周报、内部 FAQ 与项目更新；不替你发送。 | [随仓库收录](skills/internal-comms/) |

## 使用方法

1. 随仓库收录的技能可先读入口 SKILL.md，或者按客户端指引复制整个技能文件夹。有些工作流引用同系列技能，需要完整集成时从上游安装。
2. 仅链接项请从固定版本查看。运行其中的脚本前，先核对它使用的依赖、账号权限和外部服务。本库没有执行第三方脚本。
3. 先拿一项小任务试：明确输入、输出和验收标准，对照启用前后的差异。

许可和归属见 [第三方授权](THIRD_PARTY_NOTICES.md)。提交版本和文件哈希见 [sources.lock.json](sources.lock.json)。本库不会自动更新快照，也不代表上游为精选排名背书。
