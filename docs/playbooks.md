# Playbooks: ready-to-paste prompts and acceptance checks

**English** · [简体中文](playbooks.zh-CN.md) · [Back to catalog](../README.md)

Each playbook chains skills for one job. Every step has a **prompt** you can paste and an **acceptance check** so you can tell whether the skill changed the outcome. Skills marked (bundled) are in this repo under `skills/`; the others are linked in the [catalog](../README.md) and must be installed from the pinned upstream. If a skill is not installed, paste the relevant SKILL.md into the chat instead.

Naming: write the skill name in the prompt (for example "Use test-driven-development"). Some clients invoke skills by name or slash command; the exact syntax is client-specific.

---

## 1. Fix a bug that keeps coming back

Skills: systematic-debugging, test-driven-development (bundled), verification-before-completion (bundled)

**Step 1, find the root cause**
> Use systematic-debugging. Bug: [symptom, exact error, how to trigger]. Do not change code yet. Give me: (1) the reproduction command, (2) the data flow from input to the failing line, (3) your top hypothesis and one experiment that would disprove it.

Accept when: you can run the reproduction yourself and the hypothesis names a specific file and line.

**Step 2, lock it with a test**
> Use test-driven-development. Write one test that fails for the reason in the hypothesis. Run it and show me the failure output. Then make the smallest change that passes. Do not refactor yet.

Accept when: the test failed before the fix for the right reason (not an import error or typo), and passes after.

**Step 3, verify before declaring done**
> Use verification-before-completion. Run the new test, the full test file, and the project's lint/type check. For each, show the command, exit code, and last 10 lines of output. List what these checks do not cover.

Accept when: every claim in the final message maps to a command output you can see.

---

## 2. Unblock a pull request

Skills: gh-fix-ci, gh-address-comments, receiving-code-review (bundled)

Prerequisite: the GitHub CLI is installed and authenticated (`gh auth status`) with access to the repo.

**Step 1, find why CI fails**
> Use gh-fix-ci on the current branch's PR. Name the failing job and step, quote the first error line, and say whether it is a code failure, a flaky test, or an infrastructure issue. Do not push anything.

**Step 2, triage review comments**
> Use gh-address-comments. List every unresolved review comment as a table: author, file, request, effort (S/M/L). Wait for me to pick which ones to do.

**Step 3, evaluate before implementing**
> Use receiving-code-review. For comment #[n], restate what the reviewer wants, check it against the code and tests, and tell me if it is correct, partly correct, or wrong, with evidence. Only then implement the ones that hold up. Draft a reply for any you decline.

Accept when: each declined suggestion has a technical reason, and each accepted one has a commit referencing it.

---

## 3. Speed up a slow React or Next.js page

Skills: react-best-practices, verification-before-completion (bundled)

**Step 1, measure first**
> Before changing anything, record a baseline for [the interaction]: Lighthouse or React Profiler numbers, bundle size from the build output, and the number of network requests. Save them in `perf-baseline.md`.

**Step 2, apply rules**
> Use react-best-practices. Review [component or route] against the request waterfall, bundle size, and re-render rules. Rank the top 3 findings by expected impact. Change one at a time.

**Step 3, compare**
> Use verification-before-completion. Re-measure the same interaction the same way. Show before and after in a table. If a number did not improve, say so and revert that change.

Accept when: the table has real before/after numbers from the same method.

---

## 4. Design a distinctive UI

Skills: frontend-design (bundled)

> Use frontend-design. Build [screen] for [audience]. First write a 5-line design brief: tone, one memorable element, type pair, color palette with hex codes, motion rule. Show it before coding. Then implement, and list which choices avoid generic defaults.

Accept when: the brief commits to specific choices (fonts, colors), and the result matches it. Check at mobile width and with keyboard navigation yourself; a skill does not guarantee accessibility.

---

## 5. Turn a fuzzy domain into shared vocabulary

Skills: domain-modeling (bundled)

> Use domain-modeling. Read the code in [directory]. Propose a GLOSSARY.md with the 10 most overloaded terms (for example "account", "order", "user"), the definition you infer for each, and where the code contradicts it. Ask me to confirm before writing the file.

Then, for a design decision:

> Use domain-modeling. Write an ADR for the decision to [decision]. Include context, options considered, the choice, and consequences. See ADR-FORMAT.md.

Accept when: a teammate reads the glossary and disagrees with no more than a few definitions, which you then fix.

---

## 6. Hand off work cleanly

Skills: handoff (bundled)

> Use handoff. The next session will [goal]. Include verified state, what failed, exact commands to resume, and open questions. Reference PRs and files by path or URL instead of copying them. Redact secrets.

Start the new session with: "Read [path]. Verify the state it describes before acting on it."

Accept when: a fresh agent can resume without asking you what the goal was.

---

## 7. Weekly update from scattered notes

Skills: internal-comms (bundled)

> Use internal-comms with the 3P format (Progress, Plans, Problems). Source notes: [paste]. Keep only facts present in the notes. Mark anything you inferred with [inferred]. Do not send.

Accept when: every sentence traces to your notes and no inferred claim survives to the final draft.

---

## 8. Edit Word or PDF files safely

Skills: docx, pdf

> Work on a copy named `[file]-copy`. Use docx to [change]. Afterwards, render pages to images and show me page [n]. List every change you made.

Accept when: the original is untouched, and you have visually checked the rendered page.

---

## 9. Write your own skill

Skills: skill-creator

> Use skill-creator. I want a skill for [repeatable task]. Write 5 test prompts: 3 that should trigger it, 2 that should not. Run each with and without the skill and compare. Then tighten the description field.

Accept when: it triggers on the right prompts, stays quiet on the others, and the with-skill output is measurably better.
