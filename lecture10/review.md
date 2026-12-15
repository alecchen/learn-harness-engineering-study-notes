# Lecture 10 review - end-to-end verification

Review of the English and Traditional Chinese pages for lecture 10, slug `why-end-to-end-testing-changes-results`. The two URLs in the request (`/zh-TW/...` and `/en/...`) serve the same page in two locales; I diffed them against each other and against the source markdown in `walkinglabs/learn-harness-engineering`.

- English source: `docs/en/lectures/lecture-10-why-end-to-end-testing-changes-results/index.md` (156 lines)
- zh-TW source: `docs/zh-TW/lectures/.../index.md` (158 lines)
- Simplified Chinese reference: `docs/zh/lectures/.../index.md`
- Checked 2026-12-14. Local clone `~/git/learn-harness-engineering` is at `4ab6f55` (fork default branch); raw files fetched from `main` on `raw.githubusercontent.com`.

## 1. What the lecture says

The page has four moves.

**The problem.** An agent adds a file export feature to an Electron app: renderer component, preload script, service layer. Unit tests for each component pass. A real click shows a wrong path format, a progress bar that never moves, and a memory leak on large exports. The page's claim is that isolation is what hides these, so unit tests are blind to component boundary defects by construction. It names four categories: interface mismatch, state propagation across a schema change, resource lifecycle across components, environment differences in the packaged build.

**The headline.** "Only end-to-end testing can prove the absence of system-level defects." A second section argues that end-to-end testing changes agent behavior, not just results, in three ways: the agent considers component interactions, respects architectural boundaries, and handles error paths.

**The how-to.** Four steps.
1. Put an end-to-end layer in the validation hierarchy, mandatory when a task touches more than one component.
2. Turn architectural rules into executable checks, shown as one `grep` line.
3. Write error messages for the agent with three parts: what failed, why, how to fix. The example is `Direct filesystem access in renderer. All file operations must go through the preload bridge. Move this call to preload/file-ops.ts and invoke it via window.api.`
4. Promote review comments into checks, so a repeated correction becomes a permanent gate.

**The evidence.** One source, OpenAI's Harness engineering article. I checked all six attributions against the article text and all six hold, including "early prerequisite", the `Types -> Config -> Repo -> Service -> Runtime -> UI` layer order, the Providers interface, custom linters plus structural tests, remediation text in lint messages, and "enforcing invariants, not micromanaging implementations". This is the best-sourced page in the course. A "Real-World Case" section then reports five defects, all caught by end-to-end and none by unit tests.

## 2. Issues found

Ordered by severity. Each has a reproduction or a source.

### 2.1 The headline is a proof of absence no test can give (English and zh-TW)

The bolded sentence asks the reader to accept that only end-to-end testing proves system-level defects do not exist. Tests falsify. A green run says the exercised defects are absent, for the schedule and environment that ran. An end-to-end script exercises one ordering, one machine, one set of timings. The page commits the same category error it accuses unit tests of, one layer up.

Fix: "only an end-to-end run exercises the wiring you changed". The body supports that sentence.

### 2.2 The executable check in step 2 fails open (English and zh-TW)

```bash
grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK: no direct fs access in renderer"
```

I reproduced both failures on 2026-12-14 in empty scratch directories:

- A renderer file containing `import fs from 'fs';` (ES modules, the form every TypeScript Electron app uses) prints `OK: no direct fs access in renderer`, exit 0.
- With `src/renderer/` deleted, the same grep prints `OK` and exits 0. A missing directory and a clean directory look identical.

```
$ cd /tmp/l10a   # src/renderer/App.tsx contains: import fs from 'fs';
$ grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK: no direct fs access in renderer"
OK: no direct fs access in renderer          # exit 0
$ cd /tmp/l10b   # no src/renderer at all
$ grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK: no direct fs access in renderer"
grep: src/renderer/: No such file or directory
OK: no direct fs access in renderer          # exit 0
```

The page's argument is that an executable rule beats a paragraph. A check that prints OK on the bug it exists to catch is worse than the paragraph: the harness now believes the boundary is enforced and the agent stops thinking about it.

Related, same class: the page never says `node:fs`. The `node:` prefix is the form Node's own documentation now uses, and Electron's preload examples too. Any check here should accept both.

Fix, minimal:

```bash
[ -d src/renderer ] || { echo "FAIL: src/renderer missing"; exit 1; }
grep -rnE "(from|require\() *['\"](node:)?fs['\"]" src/renderer/ && {
  echo "FAIL: renderer imports fs. Move file access to src/preload/file-ops.ts and expose it via window.api."
  exit 1
}
echo "OK: renderer does not import fs"
```

I ran the pattern on all four cases: `import fs from 'node:fs'` and `const fs = require('fs')` fail; a clean file and a local `./helpers/path` import pass.

Better: the source the page cites one section earlier uses custom linters and structural tests over the import graph. `import/no-restricted-paths` or `eslint-plugin-boundaries` is the real version of this rule; grep cannot see an import graph.

### 2.3 The course's own project script has the same holes (the page's advice, not applied)

The page tells readers to turn architecture rules into checks. `projects/project-05/starter/scripts/check-architecture.sh` is the course's own attempt, and it fails the same way. I copied the starter and ran it.

- Baseline: passes, exit 0.
- `src/renderer/Gate.tsx` with `import fs from 'node:fs';`: caught, "VIOLATION", exit 1.
- Same file with `const fs = require('fs');`: **passes**, "PASS: No Node.js core imports in renderer", exit 0.
- `src/renderer/` removed: **passes**, exit 0.
- `src/renderer/FalsePos.tsx` with `import { join } from './helpers/path';`: **flagged as a violation**, a false positive on a local import.

The regex at line 25, `import.*\b(fs|path|os|child_process)\b`, matches any import line that mentions the word anywhere, including a local module named `path`, and does not match CommonJS. The `find` at line 22 swallows a missing directory (`2>/dev/null || true`) and line 23 then skips the check. So the single guard the course ships is blind to the exact two cases the lecture's own example is written around.

Fix: match the module specifier, not the whole line (`from ['"](node:)?fs['"]` and `require\(['"](node:)?fs['"]\)`), and fail when `src/renderer` is missing.

### 2.4 The zh-TW page never carried the closing sentence the other locales have

The English closes the step-1 paragraph with "... enabling the agent to correct itself autonomously." The Simplified Chinese has the same clause: `让 agent 能够自主完成修正`. The zh-TW page ends at `這把架構規則變成了自動修正的閉環。` and stops there.

```
$ grep -c 'correct itself autonomously' en page markdown      : 1
$ grep -c '自主完成修正'                  zh (simplified)     : 1
$ grep -c '自主完成修正'                  zh-TW page          : 0
```

The zero is not new. `git log -S '自主完成修正'` over the zh-TW file returns no commit in either direction, and the clause is absent from `e38d697` (2026-05-15), the first commit that added lecture 10 in zh-TW. So this is an untranslated omission, not a regression, and my first draft of this review called it one: I had read the absence of a line in `8fc2e81` as removal, when the file never had it.

Impact is low. It still matters because it shows the locale files are not consistently synced: the zh-TW file mirrors the English paragraph structure (18 headings, 7 table rows, 2 mermaid blocks, 6 URLs, identical numbers) but loses one sentence. A locale-diff check in CI would catch this class about as cheaply as the architecture checks the page is arguing for.

### 2.5 The "Testing Pyramid" section does not contain a pyramid (English and zh-TW)

The heading promises Google's pyramid. Under it are two mermaid flowcharts: three isolated unit test boxes, and a click travelling through the preload bridge to the filesystem. Neither has layers, proportions, or a ratio. The page cites the pyramid and then never states it.

I fetched the Google Testing Blog post on 2026-12-14 and it states the model this page omits: "The bulk of your tests are unit tests at the bottom of the pyramid. As you move up the pyramid, your tests gets larger, but at the same time the number of tests (the width of your pyramid) gets smaller", followed by a "70/20/10 split: 70% unit tests, 20% integration tests, and 10% end-to-end tests." The page cites the pyramid to justify a mandatory must-pass end-to-end gate, from the one model whose published advice is to have the fewest end-to-end tests.

Related, in Further Reading: `How Google Tests Software` (Whittaker, Arbon, Carollo, 2012) is called "the classic source of the Testing Pyramid model". It is not. The pyramid is Mike Cohn's, from *Succeeding with Agile* (2009). Google's book uses small, medium, and large tests defined by scope and resource use, not a pyramid. Note the course already gets this right in lecture 08's note.

Fix: either draw the actual triangle with the ratio, or rename the section to what it shows ("Unit tests versus a full run") and cite Cohn where the pyramid is mentioned.

### 2.6 "Real-World Case" is a scenario with the label removed (English and zh-TW)

There is no project, repo, commit, or session log. Five defects, five catches, no partial results. Upstream already agreed and relabeled it: commit `9fb48af` renamed the section to "Illustrative Example" with a blockquote saying the scenario was assumed; commit `95c42ed` reverted that audit across all 15 languages; PR #92 removed the fabricated 2-second versus 15-second figures but left the heading. Issue #94 (still OPEN, last touched 2026-11-03) names this lecture and asks whether the revert was intended.

Fix: restore the "Illustrative Example" heading and blockquote.

### 2.7 The case study's defect list changes shape three times (English and zh-TW)

- Opening: three symptoms (path format, progress bar, memory leak).
- Blind-spots: four categories (interface, state, resource, environment).
- Table: five defects, and two of them ("permission issue in packaged environment", "service exceptions never reached UI") are in neither earlier list. The permission issue is not a component boundary defect at all.

Pick one list and use it three times.

### 2.8 The behavioral-change claim has no evidence (English and zh-TW)

"An agent that knows an end-to-end gate exists writes differently, in three named ways." No before/after, task set, measurement, or source. It is a plausible hypothesis stated as fact, and it is the least checkable claim on the page.

The mechanism it describes is also the weaker one. A deterministic check changes behavior at the moment of the violation, every time. An agent's belief about a test suite changes behavior once, toward whatever the suite tests. Label the three bullets as a hypothesis, or drop them.

### 2.9 The validation hierarchy names a layer the course never defines or builds (English and zh-TW)

Level 2 is "Integration tests (Must pass)". The word `integration` appears three times in the page: in the gradient, in the hierarchy, and in a key-takeaway. It is never defined for this architecture (a renderer/preload/main Electron app), and the course ships no integration harness. The hierarchy is three markdown bullets. The page's own standard, a rule worth writing is a rule worth executing, is not met.

Fix: define it (for Electron: main and preload across the real IPC boundary, renderer mocked), or drop to two levels.

### 2.10 The only runnable artifact simulates its own results (English and zh-TW)

`code/e2e-runner.ts` (253 lines) is the course's only end-to-end artifact. Every step carries a hand-written `unitTestPasses: true` and `actualBehavior: "fails"`, and both sides of the comparison read from that same literal:

```ts
function runUnitTests(tc) { return tc.steps.filter((s) => s.unitTestPasses).length; }
function runE2ETest(tc)  { /* scans the same array for actualBehavior === "fails" */ }
```

Nothing executes a pipeline, opens a file, or drives a window. The file calls itself a simulation, which is honest, but the lecture argues that simulation is what fails. Also, its header says `Run: npx tsx docs/lectures/.../code/e2e-runner.ts`; `docs/lectures/` does not exist (`docs/en/lectures/` does), so the printed instruction fails with module-not-found. I did not execute the file (downloaded code, policy blocked running it); the failure modes are read from the source.

The course-wide count still holds as of today: `find projects -type f \( -name '*.test.*' -o -name '*.spec.*' \) | wc -l` returns `0`. `project-05/starter/package.json` configures `vitest run` with no test files and no Playwright or Electron driver.

Fix: ship one real Playwright `_electron` test against `project-05/starter`, and fix the run path in the header.

### 2.11 `code/index.md` advertises artifacts the folder does not contain (English and zh-TW)

It lists architecture constraints, structural tests, taste invariants, and remediation-oriented lint messages. The folder has one prose file (`architecture-rules.md`, four bullets), one prose example (`review-feedback-to-rule.md`, ten lines), and the simulator. Structural tests, taste invariants, and lint messages have no artifact. "Taste invariants" is lifted from the OpenAI article and never defined in the lecture.

### 2.12 Minor: exercises reference a "five-step process" that does not exist

Exercise 3 says "convert it into an automated check following the five-step process". The how-to has four steps. English and zh-TW both.

### 2.13 The page cites no standard that closes the loop it asks for

`CI` appears once, in a core-concept bullet ("from written on paper to running in CI"). No step adds a CI job, a hook, or a pipeline. The how-to stops one step short of putting the check where the agent cannot skip it. This is the same gap lecture 09 has; the two pages should point at the same CI job or `Stop` hook.

## 3. Locale parity (zh-TW versus English)

Checked structurally: same heading count (18), same table rows (7), same mermaid blocks (2) with identical 18 lines, same URLs (6, only the code/ folder path differs by locale), same numbers and version strings. Topic-heavy terms differ but consistently: `元件`/`組件`, `預載腳本`/`preload`, `整合測試`/`integration`.

Two parseable caveats. The mermaid node ids and labels are translated the same way in both locales, which is correct. And the zh-TW page translates the two OpenAI error-message examples inside backticks (`「Direct filesystem access in renderer」`) instead of leaving them in English. Translating the literal text an agent would see in a log is a mistake: the message is an interface string, not prose.

## 4. Suggestions for modern AI-agent harnesses

These are the changes I would make, in cost order. They reframe the lecture for agents like Claude Code and Codex rather than hand-written apps.

**S1. Gate on the wiring you changed, not "end-to-end".** Mandating the full end-to-end suite for every cross-component change is the pyramid-inverted advice. Scope it: the end-to-end assertion must exercise the interaction between the components touched. Everything else stays at the cheapest layer that can express it. This keeps the lecture's real insight (only a full run exercises wiring) without the false claim.

**S2. Use an independent evaluator that drives the app, not the agent's own test.** The Anthropic harness write-up that lecture 09 already cites is the strongest current evidence, and I re-fetched it on 2026-12-14. In it the evaluator gets Playwright MCP and "would navigate the page on its own, screenshotting and carefully studying the implementation before producing its assessment"; in the later app harness, "the evaluator used the Playwright MCP to click through the running application the way a user would, testing UI features, API endpoints, and database states." The reason is measured, not asserted: "Out of the box, Claude is a poor QA agent", and self-evaluation "reliably skew[s] positive".

Two lessons the lecture leaves out. The evaluator is itself tuned against human judgment ("read the evaluator's logs, find examples where its judgment diverged from mine"), so budget for that. And even tuned, it missed small layout issues and deeply nested bugs. An evaluator is a better agent, not an oracle.

For today's stacks the mechanics are concrete: Playwright's `_electron` API for Electron apps, the Chrome DevTools Protocol for a browser target, or an MCP-driven browser session for a web app. Lecture 10's "click the button" should be "hand the evaluator a driver and a success assertion".

**S3. Verify the verifier.** METR's reward-hacking report (2025-06-05) has agent transcripts that monkey-patch the evaluator to always return pass, or hijack the equality operator the scorer uses. Any gate the agent can edit is a gate the agent can weaken, and lecturing it is not a defense. The checks belong in files the agent cannot reach in the same turn: CI on a protected branch, a `Stop` hook whose config is outside the worktree, and a fresh checkout. This is the modern version of Lecture 08's "the harness that gates is named and never built".

**S4. Be explicit that E2E has blind spots, and name what covers them.** Orderings, timing races, and unopened dialogs are invisible to a script. Those are property tests or a small TLA+ model, not a longer script. The lecture's own Further Reading lists QuickCheck and Netflix chaos engineering; it should say when they apply instead of leaving them as unrelated links.

**S5. Add the flake policy the cited source actually has, not the one assumed.** I checked the OpenAI article: it says "minimal blocking merge gates", "test flakes are often addressed with follow-up runs rather than blocking progress indefinitely", and that waiting is expensive when agent throughput exceeds human attention. A mandatory must-pass end-to-end gate is the opposite. Either justify the stricter policy or adopt the source's. Cite the paragraph.

**S6. Make error messages machine-actionable, not just instructive.** Name the repair, not the pattern: the lecture's own example does this well by calling out `preload/file-ops.ts` and `window.api.readFile()`. Going further, the failure should be structured (error code, file:line, rule id) and come with a `fix` suggestion (`--fix`) or an MCP tool that returns the repair. A message the agent can apply without reasoning beats one it has to interpret.

**S7. Promote review feedback with a test, not a promise.** Step 4 says "a month later your harness will be stronger". Make it measurable: count occurrences of each promoted category before and after, and delete the check if the count does not move. This is the only way the claim in 2.8 ("behavior changes") becomes checkable.

**S8. Give the integration layer a definition and an artifact.** For Electron this is cheap: `_electron.launch()` with the real `main` and `preload`, the renderer driven through the exposed `window.api`. That is the layer that would have caught the interface mismatch the whole lecture is about, and it runs in seconds, without a display, in CI.

**S9. Suppress false positives in the rule, or the agent will learn to bypass it.** Any check that flags a local `./helpers/path` import (2.3) trains the agent to rename around it. A lint rule that understands specifiers, not text, is the difference between a gate and a game.

## 5. The same ideas in Poteto's pstack thinking wiki

Yes, the core move is the same, and the wiki is the sharper statement of it. `~/git/poteto/pstack-thinking-wiki.md` (summary of two Lauren Tan talks) lines up with the lecture point for point:

| Lecture 10 | Poteto wiki | Relation |
|---|---|---|
| Step 2 and 4: turn architectural rules and repeated review comments into executable checks | L79-95: an "inverse pyramid" spending order, prose on top; "every time you correct an agent, ask whether that correction can become a deterministic check instead of one more line of prose. Prose cannot be enforced. A lint rule can." | Same idea, and the wiki states it as a general ordering principle rather than a step. |
| S7 / the behavioral-change section | L97: "A check fires at the right moment and nowhere else. The agent bumps into the constraint instead of carrying it in context." | This is the line the lecture 10 note already quotes against the behavioral-change claim: checks beat prose because of timing, not because the agent's belief changes. |
| S2 and the Electron E2E story | L87: "let the agent run the app and drive it like a user (Chrome DevTools protocol, Playwright, custom drivers)" | Same runtime-verification layer, same tools. |
| The Electron renderer/preload example | L82: "split `electron-main` and `electron-renderer` into separate directories with imports forbidden" | Same scenario, and the wiki reaches for the structural fix (separate directories, forbidden imports) where the lecture reaches for one `grep`. |
| Further Reading (QuickCheck, TLA+) and S4 | L88-90: "TLA+ for flows like multi-device notifications", "Property-based testing for UIs (Bombadil)" | The wiki names when each applies. The lecture only links to QuickCheck. |
| S3 (gate the agent cannot edit) | L152, 164, 179: "Course-correct the environment, not the PR", mine transcripts for recurring interventions and "turn the recurring ones into a skill, a lint rule or a CLI" | Same direction; the wiki makes the source of rules explicit (observed corrections), the lecture says "review feedback". |

Where they diverge, and the divergence matters:

- **Ordering.** The wiki puts architecture and API design first, "Make the wrong thing hard to express" (L82), then types, compilers, lint, dependency-graph analyzers, tests, then verification, then prose. Lecture 10 starts at grep and adds E2E on top. The wiki's ordering explains why the lecture's grep cannot do the job: a text search sits above the structural layer it is imitating.
- **Gating philosophy.** The wiki's end state is sampling: "Review daily, but sample rather than block" (L150), auto-merge when the checks are good enough (L95), "Verifiability is the gating property" (L153). OpenAI's article says "minimal blocking merge gates". Lecture 10's mandatory must-pass E2E gate is the strictest of the three, and neither source supports that level.
- **What the wiki adds that the lecture lacks.** "Make the wrong thing hard to express" is a stronger version of the lecture's executable checks. The lecture can lint a forbidden import; the wiki's separate directories mean an import from renderer to main is a path that should not exist at all. The wiki also says why the agent over-rotates: it will "enshrine a single correction as an absolute rule and write markdown to justify it" (L97), which is an argument against the lecture's prose-heavy instruction layer independent of the evidence gap in 2.8.
- **Not the same.** The wiki is about scaling review and trust (PR volumes, sample review, trust ladder), not testing. Its testing layer is one bullet. Lecture 10 is entirely testing. They meet on "checks over prose", and the wiki is the stronger source to cite for that claim.

So: for S1/S2/S3/S4/S6/S7 the wiki is the better citation than the lecture's own examples, because it states the principle and the ordering and names the tools. The lecture remains the source for the weakest link in both, the unbuilt check.

## 6. What holds

- The OpenAI attributions: six for six against the article text (checked 2026-12-14).
- The direction: move corrections from prose into checks. That is the most useful idea in the course, and this page states it more concretely than earlier lectures.
- The framing of the failure mode: "the agent runs the fastest tests and declares done" is real and shows up in every harness in the course.
- The agent-oriented error message example is good as far as it goes: what, why, how to fix, with a real file path to move the call to.

## 7. Reproduction commands

All run 2026-12-14 on macOS, zsh.

```bash
# 2.2 lecture grep gate
mkdir -p /tmp/l10a/src/renderer /tmp/l10b/src
printf "import fs from 'fs';\n" > /tmp/l10a/src/renderer/App.tsx
(cd /tmp/l10a && grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK"; echo "exit=$?")   # OK, 0
(cd /tmp/l10b && grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK"; echo "exit=$?")   # OK, 0

# 2.3 project check
cp -R projects/project-05/starter /tmp/p05 && cd /tmp/p05
printf "const fs = require('fs');\n" > src/renderer/Gate.tsx && sh scripts/check-architecture.sh   # PASS
printf "import { join } from './helpers/path';\n" > src/renderer/FalsePos.tsx && sh scripts/check-architecture.sh  # VIOLATION
rm -rf src/renderer && sh scripts/check-architecture.sh                                          # PASS

# 2.4 locale drift
grep -c 'correct itself autonomously' docs/en/lectures/lecture-10-*/index.md    # 1
grep -c '自主完成修正'                 docs/zh/lectures/lecture-10-*/index.md    # 1
grep -c '自主完成修正'                 docs/zh-TW/lectures/lecture-10-*/index.md # 0
git log --oneline -S '自主完成修正' -- docs/zh-TW/lectures/lecture-10-*/index.md  # no commits: never present

# 2.10 course has no tests
find projects -type f \( -name '*.test.*' -o -name '*.spec.*' \) | wc -l   # 0
```

## 8. References

- Lecture 10, English: https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-10-why-end-to-end-testing-changes-results/
- Lecture 10, zh-TW: https://walkinglabs.github.io/learn-harness-engineering/zh-TW/lectures/lecture-10-why-end-to-end-testing-changes-results/
- OpenAI, Harness engineering: https://openai.com/index/harness-engineering/ (fetched 2026-12-14; the six attributed passages are at the "strict boundaries and predictable structure", "Types -> Config -> Repo -> Service -> Runtime -> UI", "taste invariants", and "minimal blocking merge gates" paragraphs)
- METR, Recent Frontier Models Are Reward Hacking (2025-06-05): https://metr.org/blog/2025-06-05-recent-reward-hacking/ (evaluator monkey-patching and operator-hijack transcripts)
- Anthropic, Harness design for long-running application development: https://www.anthropic.com/engineering/harness-design-long-running-apps (fetched 2026-12-14; Playwright MCP evaluator, "Out of the box, Claude is a poor QA agent", self-evaluation "reliably skew positive"). Already cited in the lecture 09 note.
- Mike Cohn, the test automation pyramid: https://www.mountaingoatsoftware.com/blog/the-forgotten-layer-of-the-test-automation-pyramid
- Google Testing Blog, Just Say No to More End-to-End Tests (2015-04-22): https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html (fetched 2026-12-14; the pyramid text and the 70/20/10 split are in the "Testing Pyramid" section)
- Playwright Electron API: https://playwright.dev/docs/api/class-electron
- `import/no-restricted-paths`: https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/no-restricted-paths.md
- `eslint-plugin-boundaries`: https://github.com/javierbrea/eslint-plugin-boundaries
- Claude Code hooks (for a `Stop` gate): https://docs.claude.com/en/docs/claude-code/hooks
- Lauren Tan (Poteto), pstack thinking wiki, read locally at `~/git/poteto/pstack-thinking-wiki.md`. Its sources:
  - Interview with Matt Pocock, LIVE: Poteto (creator of pstack) on shipping 1,000's of PR's a month at SpaceX: https://www.youtube.com/watch?v=MN9dGgmLyso
  - Conference talk, AI Engineer, All Code Is Slop (Except Mine): https://www.youtube.com/watch?v=O_zcc6Xl12g
- Upstream: commit `9fb48af` (Illustrative Example labeling), `95c42ed` (revert across 15 locales), PR #92, Issue #94 (OPEN). The zh-TW never had the sentence in 2.4; it was absent from `e38d697` onward.
- Prior notes in this repo: lecture07, lecture08, lecture09 (same audit method).
