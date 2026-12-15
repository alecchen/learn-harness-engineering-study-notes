---
layout: default
permalink: /lecture10/
---

# Lecture 10 - Only a Full Pipeline Run Counts as Real Verification

Notes from [lecture 10](https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-10-why-end-to-end-testing-changes-results/) (slug: *why-end-to-end-testing-changes-results*).

The full review of the English and zh-TW pages, with reproduction commands, is in [review.md](review.md). This note keeps the findings; the review adds the live checks, the locale diff, and the Poteto comparison. The short version is in [Review summary](#review-summary).

## Contents

- [Lecture summary](#lecture-summary)
- [Review summary](#review-summary)
- [Key concepts](#key-concepts)
- [Where the pieces came from](#where-the-pieces-came-from)
- [What the code examples show](#what-the-code-examples-show)
- [What the lecture gets wrong](#what-the-lecture-gets-wrong)
  - [The headline claim is a proof of absence no test can give](#the-headline-claim-is-a-proof-of-absence-no-test-can-give)
  - [The adequacy gradient contradicts the pyramid it sits under](#the-adequacy-gradient-contradicts-the-pyramid-it-sits-under)
  - [The diagram under the pyramid heading is not a pyramid](#the-diagram-under-the-pyramid-heading-is-not-a-pyramid)
  - [The executable check fails open in two ways](#the-executable-check-fails-open-in-two-ways)
  - [The pyramid is attributed to the wrong book](#the-pyramid-is-attributed-to-the-wrong-book)
  - [The real-world case is a scenario with the label removed](#the-real-world-case-is-a-scenario-with-the-label-removed)
  - [The behavioral-change claim has no evidence](#the-behavioral-change-claim-has-no-evidence)
  - [The validation hierarchy names a layer the course never builds](#the-validation-hierarchy-names-a-layer-the-course-never-builds)
  - [The code folder claims two artifacts it does not ship](#the-code-folder-claims-two-artifacts-it-does-not-ship)
- [What I think](#what-i-think)
- [Unit tests, coverage, and mutation testing](#unit-tests-coverage-and-mutation-testing)
- [References](#references)

## Lecture summary

The opening scenario is a file export feature in an Electron app. The renderer component, the preload script, and the service layer all have passing unit tests. The agent says done. A real click on the export button shows a wrong path format, a progress bar that never moves, and a memory leak on large files. Five boundary defects, none caught.

The argument is that unit tests are blind to a class of defect by construction. Isolation is the design, and it hides four kinds of problem. An interface mismatch between two mocked components. A stale cache entry that outlives a schema change. A file handle leaked across a component boundary. A configuration difference in the packaged build. The page names those four categories and asks for a third validation layer on top of unit and integration tests.

The mechanics it proposes:

1. Put an end-to-end layer in the validation hierarchy, mandatory when a task touches more than one component.
2. Turn every architectural rule into an executable check, so "the renderer must not access the filesystem" runs rather than sits in a document.
3. Write error messages for the agent, with three parts: what failed, why, and how to fix it.
4. Promote review comments into checks, so every repeated correction becomes a permanent gate.

Two of those four come straight from OpenAI's harness engineering article, and the page quotes it for the architectural layer. Then a case study compares unit tests against end-to-end on the export feature. Five defects, five caught, zero by unit.

## Review summary

The full audit is [review.md](review.md). Its conclusions, in order of severity:

1. **The headline is false as stated.** "Only end-to-end testing can prove the absence of system-level defects" is a proof of absence no test can give. Tests falsify; an end-to-end run exercises one ordering on one machine. Rewrite it as "only an end-to-end run exercises the wiring you changed".
2. **The lecture's own executable check fails open.** Its `grep -r "require('fs')"` passes an ES module `import fs from 'fs'`, and passes when `src/renderer/` is deleted. Reproduced in scratch directories.
3. **The course's project-05 `check-architecture.sh` has the same holes plus a false positive.** CommonJS `require('fs')` passes, a missing renderer dir passes, and a local `./helpers/path` import is flagged as a violation.
4. **The zh-TW page never carried a closing sentence the English and Simplified Chinese have.** Checked with `git log -S`; it was absent from the first translation onward, not removed.
5. **The "Testing Pyramid" section contains no pyramid, and the pyramid is attributed to the wrong book.** The pyramid is Cohn's, not Whittaker et al.'s; the Google testing blog states the 70/20/10 split the page omits.
6. **"Real-World Case" is an unlabeled scenario.** Upstream relabelled it in `9fb48af` and reverted in `95c42ed`; Issue #94 is still open.
7. **The defect list changes shape three times.** Three symptoms in the opening, four categories in the blind-spots section, five table rows, two of them new.
8. **The behavioral-change claim has no evidence.** No before-after, task set, measurement, or source.
9. **Integration is named three times and never defined**, and no artifact ships for any layer.
10. **The only runnable E2E artifact simulates its own results.** `e2e-runner.ts` reads both sides from hand-written booleans; its printed run path is 404. The course has zero test files under `projects/`.
11. **`code/index.md` lists four artifacts and ships one runnable one**; three of the four are prose or missing.
12. **Minor:** exercises reference a "five-step process" that is four steps, and CI is named once and never wired.

The core move, turn corrections into executable checks, is right. The page does not apply it to itself. For modern harnesses the review's suggestions are: gate the wiring that changed rather than the whole E2E suite, use a separate evaluator that drives the app (Playwright MCP), keep gates out of the agent's edit path, and measure review-feedback promotion. The same idea appears in Poteto's pstack thinking wiki, which states it more sharply: prose cannot be enforced, a lint rule can.

## Key concepts

- **Component boundary defect** - A and B each pass their own tests, and the interaction between them is wrong.
- **Executable architectural rule** - A constraint from a design document turned into a lint rule or a script that runs on every commit.
- **Agent-oriented error message** - A failure that carries its own repair instructions, so the agent can fix itself without a human reading the log.
- **Review feedback promotion** - A repeated review comment becomes a check, and the check fires before the comment would have been needed.
- **Testing adequacy gradient** - The page's claim that unit tests detect the fewest defect classes, integration more, end-to-end the most.

## Where the pieces came from

The page's factual core rests on one source, OpenAI's [Harness engineering](https://openai.com/index/harness-engineering/) article (Ryan Lopopolo, 2026-02-11). I fetched it on 2026-12-01 and checked each attribution.

| Lecture claim | What the source says | Verdict |
|---|---|---|
| Architectural constraints must exist on day one, not once the team grows | "With coding agents, it's an early prerequisite", about a rigid layered architecture whose boundaries are enforced rather than conventional | Holds |
| Layers are `Types -> Config -> Repo -> Service -> Runtime -> UI`, dependencies forward only, cross-cutting concerns through a Providers interface | Quoted almost verbatim, "code can only depend forward through ... (Types -> Config -> Repo -> Service -> Runtime -> UI)", and "enter through a single explicit interface: Providers" | Holds |
| Any other dependency is forbidden and mechanically enforced by custom lint | "These constraints are enforced mechanically via custom linters (Codex-generated, of course!) and structural tests" | Holds |
| Error messages for agents must carry fix instructions | "Because the lints are custom, we write the error messages to inject remediation instructions into agent context" | Holds |
| Enforce invariants, do not micromanage implementation | "By enforcing invariants, not micromanaging implementations" | Holds |
| Agents copy existing repository patterns, even bad ones | "Codex replicates patterns that already exist in the repository - even uneven or suboptimal ones" | Holds |

Six for six. This is the best-sourced lecture in the series so far. Lecture 08 invented a phrase and attributed it to Anthropic. This one quotes OpenAI accurately and labels the quote. Its defects lie elsewhere, in what it does with the material after citing it.

The second source it leans on is Google's testing pyramid, and that attribution it gets wrong. See [below](#the-pyramid-is-attributed-to-the-wrong-book).

## What the code examples show

The `code/` folder has four files: one program and three pages of prose. `architecture-rules.md` (four rules), `review-feedback-to-rule.md` (ten lines, an example of promotion), `index.md` (a list of topics), and `e2e-runner.ts`, the only runnable artifact at 253 lines.

I ran the runner with `npx tsx` on 2026-12-01. It exits 0 and prints a comparison table that always reads "UNIT PASS BUT E2E FAIL" for all three test cases, closing with "False confidence count: 3 of 3".

The result is fixed before the program starts. Each pipeline step carries a hand-written field:

```ts
{
  name: "Retrieve relevant chunks",
  unitTestPasses: true,          // unit test uses mock data with correct dimensions
  actualBehavior: "fails",
  failureReason: "Empty results due to dimension mismatch from previous step",
}
```

`runUnitTests` is `steps.filter((s) => s.unitTestPasses).length`, and `runE2ETest` scans the same array for `actualBehavior === "fails"`. Both sides of the comparison read from one literal. Nothing executes a pipeline, opens a file, or drives a window. The output formats the author's assertions about what would happen.

That is not a sin by itself, since the file calls itself a simulation. The problem is that this is the only end-to-end artifact the course ships, and the lecture is the one arguing that simulation is what fails. `projects/project-05/` has zero test files, and its `package.json` has vitest with no Playwright or Electron driver. Across every `projects/` directory I found zero `*.test.ts` files. So the claim that end-to-end tests are the layer that counts is demonstrated by a script that cannot fail, in a course whose own projects have no tests of any kind.

Two smaller facts about the folder. The run instruction in the file header says `npx tsx docs/lectures/lecture-10-.../code/e2e-runner.ts`, and `docs/lectures/` does not exist. The correct path is `docs/en/lectures/...`, so the instruction as printed fails with a module-not-found. The runner is also copied to all 15 locales, identical in 13. `pt-BR` and `uz` have their own versions, which is unusual for a file with no natural language in it.

## What the lecture gets wrong

### The headline claim is a proof of absence no test can give

The bolded sentence in the opening asks the reader to accept that only end-to-end testing can prove system-level defects do not exist.

Tests falsify. A green run says the defects your script exercised are absent, over the schedule it ran, in the environment it ran. End-to-end has its own blind spots for the same structural reason unit tests do. It runs one ordering of steps, on one machine, with one set of timing values. A defect in a dialog the script never opens, or an ordering the script happens to avoid, is invisible. The page opens with the same category error it accuses unit tests of, shifted one rung up.

The body does not need the claim. What it demonstrates is that end-to-end is the only layer that exercises the wiring. That is true and useful. Rewrite the sentence as "only an end-to-end run exercises the integration you just changed" and the argument survives intact.

### The adequacy gradient contradicts the pyramid it sits under

The core concepts section defines a gradient. Unit detects the fewest kinds of defect, integration more, end-to-end the most, and each layer strengthens detection.

That is a set inclusion claim, and it is false. Consider a keyboard handler on a modal that the end-to-end script never opens. A component test catches it, and nothing above the component test does. The gradient has the ordering backwards for that defect. Integration tests mock fewer things than unit tests, so some failures an integration test cannot even express, a focused unit test catches in milliseconds.

Two paragraphs earlier, the page states the pyramid correctly, many unit tests at the base. The pyramid says end-to-end is the thinnest layer and should stay that way. The gradient says it is the strongest layer and implies you should build the most of it. The page holds both positions at once. Google's engineering blog takes the pyramid side, and argues at length against more end-to-end tests, on exactly the grounds the gradient denies.

Each layer catches a different class of defect. That is the useful statement, and it supports the lecture's actual advice, which is to add a layer rather than replace one.

### The diagram under the pyramid heading is not a pyramid

The section headed Testing Pyramid has two mermaid flowcharts. One shows three isolated unit tests. The other shows a click travelling through the preload bridge, the service layer, and the filesystem.

Neither is a pyramid. There is no proportion, no layer count, and no statement of how many of each a project should have. The heading promises the model. The diagram shows the comparison the rest of the page is already making, in a section that never mentions a ratio. A reader looking for the argument that unit tests should be numerous and end-to-end tests few finds nothing. That silence matches the gradient above and contradicts the heading.

### The executable check fails open in two ways

The how-to's second step is the one piece of code the reader is meant to copy. It is a grep:

```bash
grep -r "require('fs')" src/renderer/ && exit 1 || echo "OK: no direct fs access in renderer"
```

I ran it on a renderer file containing `import fs from 'fs';`, which is the form every Electron app in this course uses. It printed `OK: no direct fs access in renderer` and exited 0. With `src/renderer/` deleted it also printed `OK` and exited 0.

Two defects in one line. It only recognises the CommonJS form, so the ES module import, the form used everywhere in TypeScript projects, passes. And when it finds nothing because there is nothing to search, it prints the success message. A deleted directory and a clean directory look the same.

This matters more here than in a normal tutorial, because the lecture's whole argument is that an executable rule is worth more than a paragraph. A weak paragraph is advisory. A weak check that prints OK is worse than nothing, because the harness now believes the boundary is enforced and the agent stops thinking about it. Lecture 08 found the same defect in `pass-gate-policy.md`, where four prose conditions stood in for the promised gate. Here the prose is dressed as a script.

The fix is small. Widen the pattern to both import forms and fail closed on a missing directory. Then print the repair instruction the lecture asks for in step 3, so the failure and the fix live together:

```bash
# fail closed when the directory is absent
[ -d src/renderer ] || { echo "FAIL: src/renderer missing"; exit 1; }
grep -rnE "(import .* from ['\"](node:)?fs['\"]|require\(['\"](node:)?fs['\"]\))" src/renderer/ && {
  echo "FAIL: renderer imports fs. Move file access to src/preload/file-ops.ts and expose it via window.api."
  exit 1
}
echo "OK: renderer does not import fs"
```

I ran this on 2026-12-01 and all three branches behave. A `node:fs` import fails the gate with exit 1. A clean file passes with exit 0. A missing directory fails with exit 1 instead of printing OK.

Even this is weaker than what the source recommends. OpenAI enforces boundaries with custom linters and structural tests over the import graph, and the page cites that sentence one section above its grep. A real rule would be an `import/no-restricted-paths` or `eslint-plugin-boundaries` configuration, which understands that `renderer` reaches `preload` only through `window.api` and that no dependency edge back is allowed. Grep cannot see an import graph. The page had the right source and then wrote the check by hand.

One more gap, and it is the important one. Nothing in the lecture wires the check to anything. The word CI appears once, inside a core-concept bullet, and no step adds a job, a hook, or a pipeline. The page describes the mechanism as a rule that "runs in CI instead of being written on paper", and the how-to stops one step short of putting it there.

### The pyramid is attributed to the wrong book

Further Reading calls How Google Tests Software (Whittaker, Arbon, Carollo, 2012) "the classic source of the Testing Pyramid model". It is not.

The test automation pyramid comes from Mike Cohn's Succeeding with Agile (2009), with the unit, service, and UI layers the lecture describes. Google's book uses a different model, small, medium, and large tests, defined by scope, resource use, and runtime rather than arranged in a pyramid. The course already does this better elsewhere. Lecture 08's note quotes the same book for its cost ladder and gets the attribution right.

The consequence is not just a wrong citation. The pyramid's widely quoted ratio is roughly 70 percent unit, 20 percent integration, 10 percent end-to-end. Google's engineering blog post on the pyramid, the article usually cited alongside it, argues against writing more end-to-end tests because they are slow and flaky and their failures are ambiguous. A page that cites the pyramid in support of a mandatory end-to-end gate cites the one model in the field whose main published advice is to have fewer of them.

I fetched the Google blog post twice and both times got only its comment thread, so treat that paragraph as a lead to check, not a quoted source. I confirmed the Cohn attribution through a search result and the course's own lecture 08 reference, not through the book.

### The real-world case is a scenario with the label removed

The section headed Real-World Case describes a file export feature and a table of five defects, all missed by unit tests and all caught by end-to-end.

There is no project, no repository, no commit, no session log, and no report behind any of it. The clean sweep, five defects and five catches with no partial results, is the shape of a list written to make a point, not the shape of a run. Upstream already agreed. Commit [9fb48af](https://github.com/walkinglabs/learn-harness-engineering/commit/9fb48af904acdf3d56171e5479e2e1101b95d173) renamed the section to Illustrative Example and added a blockquote saying the scenario was assumed for explanation. Commit [95c42ed](https://github.com/walkinglabs/learn-harness-engineering/commit/95c42ed2) reverted that audit across all 15 languages on 2026-10-20. PR #92 then removed one detail, the claim that the run cost 2 seconds versus 15, and left the heading at Real-World Case. [Issue 94](https://github.com/walkinglabs/learn-harness-engineering/issues/94) is my open question about whether the revert was intended to drop the labeling, and it names this lecture.

The scenario also changes shape inside the page. The opening lists three symptoms: path format, progress bar, and memory leak. The blind-spots section lists four categories. The table lists five defects, and two of them, a permission difference in the packaged build and an exception not reaching the UI, are in neither earlier list. The permission issue is not a component boundary defect at all. Pick one list and use it three times.

### The behavioral-change claim has no evidence

The section End-to-End Testing Not Only Changes Results, It Changes Behavior says an agent that knows an end-to-end gate exists writes differently, in three named ways. It thinks about component interactions. It respects architectural boundaries. It handles error paths.

There is no before-and-after, no task set, no measurement, and no source. As stated, this is a plausible hypothesis and the least checkable claim on the page.

The wiki line this note came from points the other way, and it is worth recording. A deterministic check fires at the moment of the violation and nowhere else, and the agent bumps into the constraint instead of carrying it in context. An agent that knows a gate exists writes to satisfy the gate. Its behavior changes to match the script, not the principle behind it. The lint rule blocking an `fs` import changes behavior every time. The agent's belief about the end-to-end suite changes behavior once, and only toward whatever the suite happens to test.

Label the three bullets as a hypothesis, or drop them and keep the part the page can defend. That part is that a test suite shapes what gets built, because it defines what failure looks like.

### The validation hierarchy names a layer the course never builds

The how-to's first step gives a three-level hierarchy. Unit tests must pass, integration tests must pass, and end-to-end must pass when a task touches more than one component.

Two problems. First, the page defines no integration level anywhere. The level appears in the hierarchy, in the gradient, and in the Further Reading. The blind-spots section never says what an integration test is in this architecture, or what it would catch that unit and end-to-end do not. A reader is told a gate is mandatory and given no check to put behind it.

Second, the course ships no artifact for any level. `projects/project-05/starter/package.json` has vitest as the test runner and no test files to run. The validation hierarchy is a block of markdown with three bullet points. The page's own standard, that a rule worth writing is a rule worth executing, applies to it and is not met.

### The code folder claims two artifacts it does not ship

`code/index.md` lists four topics: architecture constraints, structural tests, taste invariants, and remediation-oriented lint messages. The folder contains none of the last three as a runnable artifact. Taste invariants is lifted from OpenAI's "small set of taste invariants" and never defined in the lecture. Structural tests are named in the OpenAI quote and never shown. A reader who follows the folder's own index looks for four things and finds one prose file, one example, and a simulator.

## What I think

The lecture's advice is right and its evidence is thin, and the thinness sits exactly where the advice says to be careful.

What holds up is the direction. Moving corrections out of prose and into checks is the most useful idea in this course, and the lecture states it more concretely than any earlier page. The OpenAI quotes support it precisely, and the page renders them accurately. If a reader takes one thing from lecture 10, it should be that line, from the article and not from the page's own examples.

What I would change, in cost order:

- **Fix the check before teaching anything else.** The grep is the page's only executable artifact, and it reports green on the bug it exists to catch. Widen it to both import forms, fail closed on a missing directory, and put the repair instruction in the failure message. Better, replace it with an import-boundary lint rule, which is what the cited source does and what the page recommends in prose one section earlier. A check that cannot fail teaches agents that the boundary is handled.
- **Scope the end-to-end gate to wiring.** Keep the mandate for cross-component changes, and say what it covers: the interaction between the components you just touched. Say what it does not cover: interleavings and orderings the script never runs. For those, generated inputs and interleavings through property tests find more per minute of runtime than a longer script. A small formal model covers the cases where the ordering is the hazard. TLA+ sits in that last slot, for a concurrency or protocol invariant whose interleavings a script cannot enumerate. Name it as the tool for those two cases, not as a general replacement.
- **Put the check where the agent cannot skip it.** Add the CI job. The lecture already says the rule should run in CI, in its core-concepts list, and then the how-to never adds it. One line in a workflow file closes the gap. That line is the difference between a convention and a gate, the same distinction lecture 08's note reached from the other direction.
- **Relabel the case.** Real-World Case becomes Illustrative Example, with the blockquote the reverted commit already wrote. Then reduce the table to the categories the blind-spots section actually argues, so the page tells one story.
- **Rewrite the headline.** Replace the proof-of-absence sentence with the claim the body supports: an end-to-end run is the only check that exercises the wiring you changed. Keep the falsification framing. It is stronger, and it is true.
- **Define the integration level or remove it.** As written, the hierarchy demands a layer the reader cannot identify. Either give it a definition and a job in this architecture, which for an Electron app is a test that runs main and preload across the real IPC boundary with the renderer mocked, or collapse the hierarchy to two levels.

One thing the lecture does better than its own code: it names the right failure. An agent that runs the fastest tests and then declares done is the actual pattern, and every harness in this course has hit it. The lecture's answer, move the definition of done into something a machine runs, is correct. Its own artifact does not implement it.

## Unit tests, coverage, and mutation testing

The lecture treats unit tests as the layer that misses everything, then moves on to end-to-end. That leaves the unit layer unexamined. Static analysis, coverage, and mutation testing each answer a different question about it: static tools read the code without running it, coverage says what the tests executed, mutation says whether the tests would notice a change. None of them is an end-to-end run, and none substitutes for one.

**Where the layers sit.** Poteto's pyramid is a reverse pyramid: the top is the widest layer and the bottom is the tip. The left axis is cost, upper high and lower low. Five layers, top to bottom: codebase (good api design, architecture, refactoring), static analysis (lints, types, compilers, tests, CI), verification (formal, runtime), prose (rules, skills, AGENTS.md), human review. The question above it is "how do i trust my agents more?" The lecture's end-to-end layer is verification, and its executable checks are static analysis. gcov, Mull, cppcheck, clang-tidy, and static_assert are the static analysis layer; the codebase layer is where the wrong thing becomes hard to express.

![Poteto pyramid: how do I trust my agents more?](../assets/images/poteto-pyramid.svg)

**Unit tests as a layer.** Isolation is the design, not a flaw. A unit test is the only layer that can target one branch deterministically, in milliseconds, with no display, no IPC, and no timing. The lecture's own defense of the pyramid says the base should be the widest layer. Its gradient contradicts that. The two statements cannot both stand: if unit tests catch the fewest defect classes, the base is the wrong shape; if the base is the widest, unit tests catch a large class the upper layers catch only by accident. The honest split is by input: unit tests cover the branches and edge cases inside one module's contract, and the E2E layer covers the wiring between modules. Neither substitutes for the other.

**gcov for coverage.** GCC's `gcov` (and the `lcov` and `gcovr` wrappers around it) reports which lines, branches, and functions the tests executed. Build with `-fprofile-arcs -ftest-coverage` (or `--coverage`), run the tests, then read the `.gcda` files:

```bash
gcc --coverage -O0 -c src/foo.c -o foo.o
# link and run the test binary
gcov foo.c                 # foo.c.gcov: per-line counts and ##### for unexecuted lines
gcovr --root . --txt-summary --html-details coverage.html   # summary and HTML
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory coverage-html
```

What it proves: the line ran. What it does not prove: the test would notice if the line were wrong. A test that calls a function and asserts nothing gets 100 percent line coverage. Branch coverage (`gcov -b` in GCC, on by default in recent gcovr) exposes the half-covered `if` a line report hides. Coverage is an upper bound on how much the tests could be checking, not a measure of how much they do. Wired as a gate, it should fail on a drop from the previous run, not on an absolute threshold: a repo-wide 80 percent target says nothing about the 20 percent the agent just wrote.

**Mull for mutation testing.** Mull is a mutation testing and fault injection tool for C and C++, built on LLVM IR (Alex Denisov and Stanislav Pankevich, ICSTW 2018, "Mull It Over: Mutation Testing Based on LLVM"). It compiles instrumented test binaries, then mutates the code under test in the IR and reruns the suite against each mutant. A mutant that survives is a change no test detected. The build is Clang/LLVM, not GCC, so a project that builds with `gcc --coverage` needs a second Clang build for Mull. The run uses an LLVM-based test runner such as GoogleTest or a standalone test program; the flags changed between Mull releases, so take the invocation from the installed version's docs:

```bash
mull-cxx -test-framework=GoogleTest -mutators=cxx_add_to_sub \
  --compilation-flags="..." --linker-flags="..." \
  -- ./tests
```

The output is the mutation score, killed over total, plus the list of surviving mutants with the operator and source location. Read the survivors, not the score. A surviving `cxx_add_to_sub` on a boundary check is a real missing assertion. A surviving mutant in logging or an unreachable branch is noise, and the fix is to exclude the file, not to write a test for it.

**Static tests: cppcheck, clang-tidy, static_assert.** These read the source and never run it, so they catch the defect class no test can be expected to enumerate by hand: undefined behavior, style-enforced invariants, and compile-time contracts. They run in milliseconds to seconds per file and are deterministic, which is exactly the property the lecture wants from a check.

*cppcheck* is a standalone C/C++ analyzer with no build-system requirements. It parses the code itself rather than needing a compiler, so it works on code that does not fully compile. Its checks are grouped by severity; `--enable=warning,performance,portability,style` plus `--inconclusive` and `--check-level=exhaustive` widen the net at the cost of time. It ships addons for MISRA C 2012, MISRA C++ 2008/2023, and CERT, and its own findings carry CWE ids:

```bash
cppcheck --enable=warning,performance,portability,style \
  --inconclusive --check-level=exhaustive \
  --std=c++20 --language=c++ \
  --inline-suppr --error-exitcode=1 \
  src/
```

`--error-exitcode=1` turns a finding into a failing build, which is the difference between a report and a gate. `--inline-suppr` allows `// cppcheck-suppress <id>` comments, which is an escape hatch to use sparsely, since a suppression is how a rule quietly dies.

*clang-tidy* is the LLVM linter. It needs `compile_commands.json` (generate it with `bear -- make`, `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON`, or `ninja -t compdb`), which means it sees real compiler flags and real include paths. It runs Clang's static analyzer diagnostics plus hundreds of checks grouped in families: `bugprone-*`, `modernize-*`, `readability-*`, `performance-*`, `cppcoreguidelines-*`, `concurrency-*`. It also applies fixes, which is what makes it usable in an agent loop:

```bash
clang-tidy -p build --checks='bugprone-*,performance-*,clang-analyzer-*' \
  --warnings-as-errors='*' src/foo.cpp
clang-tidy -p build --checks='modernize-*' --fix --fix-errors src/foo.cpp
```

`--warnings-as-errors` is the gate: without it, clang-tidy prints and exits 0. Treat `--fix` as a codemod, not a gate: the agent gets a mechanical patch, then the tests decide whether it was right. A project with no `compile_commands.json` gets a `clang-tidy` run that reports only syntax, so the integration step is the real prerequisite, not the linter.

*static_assert* is the cheap third tool: assertions the compiler evaluates, not the test runner. A `static_assert(std::is_trivially_copyable_v<T>)` or a `static_assert(sizeof(Header) == 16)` is a contract checked on every build for zero runtime cost, and it is the only one of the three that can fail a build on a template instantiation the tests never taste. It checks constants, types, and sizes, not runtime behavior.

**How the static tools fit.** cppcheck and clang-tidy overlap on some checks and diverge on others: both catch buffer overruns and suspicious constructs, clang-tidy's `modernize-` and `cppcoreguidelines-` families are code quality, cppcheck's MISRA addons are standards compliance and defect density. Running both is normal; deduplicate the findings by id and location rather than picking one tool. A `static_assert` is the only one here that cannot be suppressed by a comment, so put the invariants that matter most, sizes, alignment, type traits, in it, and put the rest in lint rules with an error message that tells the agent how to fix the finding. Then gate all three with an exit code; a report nobody fails on is the same advisory paragraph the lecture is arguing against.

**How the three fit.** Coverage says which lines ran. Mutation says which of those lines a test would catch if broken. Static analysis says what is wrong before anything runs. None replaces the E2E layer, and none replaces another: a module at 100 percent line coverage can kill zero mutants, and a suite with a high mutation score can still miss the preload-to-renderer path because no unit test crosses it. For the export feature in the lecture, gcov on the three components would have shown the mocks left the IPC call unexecuted, Mull on the service layer would have shown whether the path and progress assertions were actually asserted, and clang-tidy with `clang-analyzer-*` would have flagged a path handled by only one branch before the tests ran.

**Relevance to agents.** This layer is where the loop closes. cppcheck, clang-tidy, gcov, and Mull are deterministic and repeatable, so they belong to the bottom of Poteto's spending order, not to prose. An agent can run static analysis and coverage on every change, read the uncovered lines and the surviving mutants as a task list, and apply clang-tidy's `--fix` as a first patch. All four fit the lecture's own standard, a check a machine runs, better than its grep does.

## References

- [Lecture 10: the course page](https://walkinglabs.github.io/learn-harness-engineering/zh-TW/lectures/lecture-10-why-end-to-end-testing-changes-results/)
- [Lecture 10: code examples](https://github.com/walkinglabs/learn-harness-engineering/tree/main/docs/en/lectures/lecture-10-why-end-to-end-testing-changes-results/code) - `e2e-runner.ts` (253 lines, both unit and end-to-end results computed from hand-written booleans, exits 0), `architecture-rules.md` (four prose rules), `review-feedback-to-rule.md` (an example of promotion), `index.md` (lists two artifacts the folder does not contain)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) - Ryan Lopopolo, 2026-02-11. The source for the layered architecture, the Providers interface, the custom linters, the remediation instructions in error messages, the taste invariants, the Chrome DevTools Protocol wiring, and the sentence that Codex replicates existing patterns "even uneven or suboptimal ones". Read in full on 2026-12-01. Every attribution in the lecture's source block holds
- [Mike Cohn: Succeeding with Agile](https://www.mountaingoatsoftware.com/blog/the-forgotten-layer-of-the-test-automation-pyramid) - the origin of the test automation pyramid, unit, service, and UI layers, 2009. Confirmed by search on 2026-12-01, not read in the book
- [Mike Wacker: Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) - Google Testing Blog, 2015-04-22. The argument against an enlarged end-to-end layer, on runtime and flake cost. Only the comment thread was retrievable on 2026-12-01, so treat this as a lead to verify before citing
- [How Google Tests Software - Whittaker, Arbon, Carollo](https://books.google.dk/books/about/How_Google_Tests_Software.html?id=VrAx1ATf-RoC) - small, medium, and large tests by scope and resource use, not a pyramid. Cited by the lecture as the pyramid's classic source
- [`docs/en/resources/templates/evaluator-rubric.md`](https://github.com/walkinglabs/learn-harness-engineering/blob/main/docs/en/resources/templates/evaluator-rubric.md) - the rubric lecture 10's hands-on project uses, where the completion judgment moves from the author of the code to a separate evaluator
- [`projects/project-05/starter/`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-05/starter) - the run the lecture points to, with vitest configured and zero test files
- [Issue 94](https://github.com/walkinglabs/learn-harness-engineering/issues/94) - the open question about whether the 2026-10-20 revert intended to drop the illustrative labeling, naming L06, L07, L08, L09, L10, and L12
- [Issue 73](https://github.com/walkinglabs/learn-harness-engineering/issues/73) - the original request to source or relabel the real-world case sections, closed 2026-09-30 after 9fb48af
- [Commit 9fb48af](https://github.com/walkinglabs/learn-harness-engineering/commit/9fb48af904acdf3d56171e5479e2e1101b95d173) - added the Illustrative Example heading and the "assumed for explanation" blockquote, and an engineering-guideline blockquote to this lecture
- [Commit 95c42ed](https://github.com/walkinglabs/learn-harness-engineering/commit/95c42ed2) - "Revert course evidence audit across all 15 languages", 2026-10-20
- [PR #92](https://github.com/walkinglabs/learn-harness-engineering/pull/92) - merged 2026-10-22, removed the 2 second versus 15 second figures and kept the Real-World Case heading
- [Lamport: The TLA+ Home Page](https://lamport.azurewebsites.net/tla/tla.html) - "a high-level language for modeling programs and systems - especially concurrent and distributed ones", for design errors that are hard to find in code. The tool for the interleaving cases in [What I think](#what-i-think)
- [GCC: gcov](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html) - the coverage tool behind `--coverage`, with line, branch, and function counts per source file
- [lcov](https://github.com/linux-test-project/lcov) and [gcovr](https://gcovr.com/) - capture gcov data into reports (HTML, text, Cobertura XML) for CI
- [cppcheck](https://cppcheck.sourceforge.io/) - standalone C/C++ static analyzer; manual at https://raw.githubusercontent.com/danmar/cppcheck/master/man/manual.md, with MISRA, CERT, and CWE addons
- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) - LLVM's C/C++ linter and fixer over `compile_commands.json`
- [cppreference: static_assert](https://en.cppreference.com/w/c/language/static_assert) - compile-time assertion in C11 (`static_assert` in C++11, `_Static_assert` in C)
- [Mull](https://github.com/mull-project/mull) - mutation testing and fault injection for C and C++ on LLVM IR, docs at https://mull-project.com
- [Denisov and Pankevich, Mull It Over: Mutation Testing Based on LLVM](https://lowlevelbits.org/pdfs/Mull_Mutation_2018.pdf) - ICSTW 2018, the paper describing Mull's LLVM IR approach
- [review.md](review.md) - the full review of the lecture 10 pages: reproduced defects, locale diff, and the pstack wiki comparison
- Related notes: [lecture01](../lecture01/), [lecture02](../lecture02/), [lecture03](../lecture03/), [lecture04](../lecture04/), [lecture05](../lecture05/), [lecture06](../lecture06/), [lecture07](../lecture07/), [lecture08](../lecture08/)
