# Agent Skills Field Guide

**English** · [简体中文](README.zh-CN.md) · [Playbooks](docs/playbooks.md) · [Install & evaluate](docs/install-and-evaluate.md) · [Pinned sources](sources.lock.json)

![Agent Skills Field Guide: 16 curated skills and 7 bundled snapshots](assets/fieldguide.svg)

A test fails only in CI. A reviewer suggests a risky rewrite. The next agent needs to take over. **Which skill should you reach for?**

This guide pairs **16 Agent Skills** from **5 GitHub projects** with the problems they solve. Browse **7 bundled skills** or open **9 pinned upstream versions**. Every entry has a fixed source revision and a license record.

**Browse:** [Debugging and tests](#debugging-and-tests) · [Pull requests](#pull-requests) · [Software design](#software-design) · [Frontend](#frontend) · [Documents and teamwork](#documents-and-teamwork) · [Skill development](#skill-development)

## Try one task

Open a bundled `SKILL.md` and give your coding agent a task with a checkable outcome:

> Use [verification-before-completion](skills/verification-before-completion/SKILL.md) on my latest fix. Run the test that used to fail. Show the command, exit status, and result. Tell me what that test does not cover.

For repeat use, copy the whole skill folder to the location your agent supports. Some workflows refer to companion skills. Check the upstream setup before using them with Claude Code, Codex, or another agent.

| If you want to… | Use this sequence |
| --- | --- |
| Fix a bug that keeps coming back | `systematic-debugging` → `test-driven-development` → `verification-before-completion` |
| Unblock a pull request | `gh-fix-ci` → `gh-address-comments` → `receiving-code-review` |
| Investigate a slow React page | `react-best-practices` → `verification-before-completion`, measuring the same interaction before and after. |

## Skill catalog

Skill names open their pinned upstream directories. **Bundled** opens a local entry file. **Upstream only** means this repository contains no copy of that skill.

<a name="debugging-and-tests"></a>

### Debugging and tests

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [diagnosing-bugs](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/diagnosing-bugs) | A failure is intermittent. Build a repeatable check and shrink the failing case. | Upstream only |
| [systematic-debugging](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging) | You can reproduce the symptom. Trace the bad value back to its source before patching. | Upstream only |
| [test-driven-development](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development) | You know the expected behavior. Write a failing test, make it pass, then refactor. | [Bundled](skills/test-driven-development/SKILL.md) |
| [verification-before-completion](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion) | A fix looks complete. Run the check that would prove it and read the result. | [Bundled](skills/verification-before-completion/SKILL.md) |

<a name="pull-requests"></a>

### Pull requests

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [gh-fix-ci](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-fix-ci) | GitHub Actions fails. Identify the failing step and extract the relevant log lines with `gh`. | Upstream only |
| [gh-address-comments](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-address-comments) | Feedback is scattered across a PR. Use `gh` to collect the threads and choose which to address. | Upstream only |
| [receiving-code-review](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills/receiving-code-review) | A suggestion might break existing behavior. Check the code and assumptions before accepting it. | [Bundled](skills/receiving-code-review/SKILL.md) |

<a name="software-design"></a>

### Software design

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [domain-modeling](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/domain-modeling) | Two teams mean different things by “active.” Test edge cases, agree on a term, and record the decision. | [Bundled](skills/domain-modeling/SKILL.md) |
| [codebase-design](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/codebase-design) | Every caller repeats the same setup. Move that complexity behind a smaller module interface. | Upstream only |

<a name="frontend"></a>

### Frontend

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [frontend-design](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design) | A page looks generic. Choose a visual direction and carry it through typography, spacing, and motion. | [Bundled](skills/frontend-design/SKILL.md) |
| [react-best-practices](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-best-practices) | A React or Next.js page feels slow. Check request waterfalls, bundle size, and avoidable renders. | Upstream only |

<a name="documents-and-teamwork"></a>

### Documents and teamwork

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [docx](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/docx) | A Word document needs structural edits. Work on a copy and inspect the rendered layout. | Upstream only |
| [pdf](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/pdf) | You need text, tables, or form fields from a PDF. Check a sample against the original page. | Upstream only |
| [internal-comms](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/internal-comms) | Your notes need to become a weekly update. Separate progress, plans, and blockers. | [Bundled](skills/internal-comms/SKILL.md) |
| [handoff](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/handoff) | A new session needs to pick up the work. Request a dated handoff with references, next steps, and secrets removed. | [Bundled](skills/handoff/SKILL.md) |

<a name="skill-development"></a>

### Skill development

| Skill | Reach for it when… | Access |
| --- | --- | --- |
| [skill-creator](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator) | A workflow repeats. Turn it into a skill and compare outputs with and without it. | Upstream only |

## Selection and licenses

We look for a distinct task, an outcome you can check, and a traceable source. This is an editorial selection, not a performance ranking or an endorsement by the authors.

- **Bundled snapshots** keep their upstream license and do not update automatically.
- **Upstream-only skills** may need scripts, dependencies, service accounts, or extra permissions. The two `gh` skills require an authenticated GitHub CLI. The React skill declares MIT in its metadata; no separate license file was found at the pinned revision.
- **Provenance:** [Third-party notices](THIRD_PARTY_NOTICES.md) list authors and license sources. The [source lock](sources.lock.json) records commits and hashes. These identify snapshots; they do not certify runtime safety.

[Suggest a skill or correction](CONTRIBUTING.md) · Looking for standalone tools? See the [GitHub Project Field Guide](https://github.com/suzhiboy/github-project-fieldguide).
