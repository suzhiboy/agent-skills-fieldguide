# Install, check, and evaluate a skill / 安装、核查与评估

[Catalog](../README.md) · [目录](../README.zh-CN.md) · [Playbooks](playbooks.md) · [剧本](playbooks.zh-CN.md)

## Install (English)

A skill is a folder with a `SKILL.md` whose frontmatter has `name` and `description`, plus optional scripts and reference files. Copy the **whole folder**, not just the file.

| Client | Typical location | Notes |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/<name>/` (personal) or `.claude/skills/<name>/` (project) | Commit the project folder to share with your team. |
| Other agents (Codex and others) | See the client's current docs | Locations and invocation syntax differ and change; verify before copying. |
| No skill support | Paste `SKILL.md` into the prompt | Works for single-file skills; companion files must be pasted too. |

Quick start from this repo:
```bash
git clone https://github.com/suzhiboy/agent-skills-fieldguide
mkdir -p ~/.claude/skills
cp -r agent-skills-fieldguide/skills/verification-before-completion ~/.claude/skills/
```
Upstream-only skills: open the pinned link in the catalog, which fixes the exact commit, and copy that directory.

## Check before you trust a skill

1. Read `SKILL.md` end to end. Does the description say when it should trigger?
2. Search for scripts: `rg -n "curl|wget|rm -rf|sudo|eval|base64" <skill-dir>`. Read every script before running it.
3. Note the permissions it assumes: GitHub CLI login, network access, file writes.
4. Check the license file and keep it with the copy.
5. Pin the commit. Do not follow a moving branch.

## Evaluate whether it helps

Run the same task twice, with and without the skill, and score both:

| Criterion | Question |
| --- | --- |
| Trigger | Did the agent actually use the skill when it should? |
| Evidence | Does every success claim have a command output behind it? |
| Scope | Did it stay in the files and steps you asked for? |
| Cost | Did it add time or tokens without improving the result? |

Keep a skill only if it wins on at least two rows over a few real tasks. Remove it otherwise; unused skills add noise to the agent's choices.

## 安装（简体中文）

技能是一个文件夹：`SKILL.md`（frontmatter 含 `name` 与 `description`）加可选的脚本和参考文件。请复制**整个文件夹**，不要只复制一个文件。

| 客户端 | 常见位置 | 说明 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/<name>/`（个人）或 `.claude/skills/<name>/`（项目） | 项目目录提交到仓库即可与团队共享。 |
| 其他智能体（Codex 等） | 查看该客户端当前文档 | 位置和调用方式各不相同且会变化，复制前请核实。 |
| 不支持技能 | 把 `SKILL.md` 内容贴进提示词 | 适合单文件技能；附带文件也要一并贴。 |

信任之前先核查：通读 `SKILL.md`；用 `rg -n "curl|wget|rm -rf|sudo|eval|base64" <技能目录>` 搜索脚本中的风险命令并逐个阅读后再运行；确认它假定的权限（GitHub CLI 登录、联网、写文件）；保留许可文件；固定提交而不是跟随分支。

评估是否有用：同一任务有无技能各做一次，按“是否触发、结论是否有命令输出佐证、是否越界、是否徒增时间或 token”评分。几项真实任务中至少两项胜出才保留，否则移除，闲置技能只会干扰智能体的选择。
