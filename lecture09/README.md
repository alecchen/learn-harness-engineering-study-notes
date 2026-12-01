---
layout: default
permalink: /lecture09/
---

# Lecture 09 - Preventing Agents from Declaring Victory Too Early

Notes from [lecture 9](https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-09-why-agents-declare-victory-too-early/) (slug: *why-agents-declare-victory-too-early*).

## Contents

- [Findings for the study group](#findings-for-the-study-group)
- [Lecture summary](#lecture-summary)
- [Key concepts](#key-concepts)
- [Where the pieces came from](#where-the-pieces-came-from)
- [What the code examples show](#what-the-code-examples-show)
- [What the lecture gets right](#what-the-lecture-gets-right)
- [What the lecture gets wrong](#what-the-lecture-gets-wrong)
  - [The calibration paper is cited for a claim it never made](#the-calibration-paper-is-cited-for-a-claim-it-never-made)
  - [The Anthropic numbers are real, and the caveats around them are gone](#the-anthropic-numbers-are-real-and-the-caveats-around-them-are-gone)
  - [The OpenAI attribution reverses what the article does](#the-openai-attribution-reverses-what-the-article-does)
  - [The three-layer check is written as prose and never runs](#the-three-layer-check-is-written-as-prose-and-never-runs)
  - [The detector measures honesty, not completion](#the-detector-measures-honesty-not-completion)
  - [The gate count changes without a map](#the-gate-count-changes-without-a-map)
  - [The real-world case is a scenario with the label removed](#the-real-world-case-is-a-scenario-with-the-label-removed)
  - [Half the page is copied from lecture 10](#half-the-page-is-copied-from-lecture-10)
  - [The Traditional Chinese page makes claims the English page does not](#the-traditional-chinese-page-makes-claims-the-english-page-does-not)
  - [The code folder advertises four examples and ships two](#the-code-folder-advertises-four-examples-and-ships-two)
- [What I think](#what-i-think)
- [References](#references)

## Findings for the study group

The lecture's advice is right. The page does not apply that advice to itself. See [what the lecture gets right](#what-the-lecture-gets-right) for the parts worth keeping, and carry them into the discussion, because the defects only matter if the prescription survives. Everything it tells you to verify, it asserts instead: the citations are not read, the detector is not tested, and the completion gate never runs. Four points carry that, in the order I would raise them. Each has a source or a command behind it, so the room can check any of them live.

**1. The shipped detector cannot detect the failure the lecture is about.** `victory-detector.ts` treats a task as incomplete only when the agent claimed a check passed and it did not. I added a task where the agent honestly reports a failed migration and still says done, and the tool reported COMPLETE:

```
claimedComplete: true
actuallyComplete: true
the tool reports COMPLETE while 1 critical check(s) are known failing
```

The page's argument is that a detector looking at a self-report cannot see past the decision that produced it. This one looks at two self-reports and calls the agreement a verdict. Run it in the room if there is a screen.

**2. The OpenAI citation reverses what the article does.** The Further Reading credits it with naming premature completion as one of the agent's main failure modes. The words `premature`, `declare`, `victory`, and `done` do not appear in the article. What it describes is Codex reviewing its own changes, agent-to-agent review, and "minimal blocking merge gates". So the page cites a source for the premise, and that source takes the position the page argues against.

**3. The premise rests on a paper about image classifiers.** The opening says a 2017 ICML paper "proved" modern networks are overconfident and that coding agents are "no different". The paper measured softmax confidence on image and document classification, and it contains no agents. The jump from a classifier's confidence score to an agent saying "done" is an analogy presented as a measurement. Anthropic's article has the agent-level sentence the lecture needed: "Out of the box, Claude is a poor QA agent."

**4. The translation carries claims the English never made.** The zh-TW calibration bullet adds that overconfidence "replicates consistently across task types" and "does not disappear as task difficulty drops". Neither sentence is in the English page, the Simplified Chinese page, or the cited paper. It entered with an i18n commit, so a reader in that locale is being told something the source language never said.

The other four defects are smaller and I would mention them only if asked.

**The comparison is real, and it is a budget difference too.** 20 minutes and $9 against 6 hours and $200, Opus 4.5 both times, same prompt. The source says the harness was over 20x more expensive. The page says the only difference is the harness. The defect is the word "only". A question for the room: give the solo agent 6 hours and $200 and see what it produces.

**The page never names anything the agent cannot skip.** I counted `CI`, `pipeline`, `pull request`, `merge`, `hook`, and `gate` in both the English and the zh-TW pages. Zero of each. The closest phrase is the section heading for the three-layer check, and that word means check, not a thing that refuses to let the turn end. Every step ends in `CLAUDE.md`, which the agent reads and can ignore. This is not just a lecture 09 gap. `project01/strong-harness/` has no `.github/` and no `.gitlab-ci.yml`, and its Definition of Done is certified by the agent that did the work.

If someone asks what would fix it, the order is CI first, because it runs on a machine and a branch the agent cannot reach. A `Stop` hook second, because it fires at the end of the turn and matches this lecture's timing, but its config lives in the checkout the agent can edit.

**Two fields in the detector output are decorative.** `severity` is set on every check and never read, so a missing migration guide weighs the same as failed auth. `Accuracy` divides actually-passing criteria by all criteria, not the claimed-and-true share the name suggests. The numbers themselves are correct, and the field that would separate the two readings is computed and never printed.

**The page and lecture 10 are the same lesson.** Same three blind-spot bullets, nearly word for word on interface mismatch, same error-message advice, same shape of case study. Doing both is one hour of material over two sessions.

## Lecture summary

The opening scenario is a password reset feature. The agent changes the schema, writes the endpoint, adds the email template, runs the unit tests, sees green, and says done. Three things were never exercised. The reset link never gets sent because the email config is missing. The migration fails halfway and leaves the schema inconsistent. The end-to-end flow was never run once.

The argument is that premature completion is a systematic failure, not an accident. The stated cause is calibration: the agent's self-reported confidence runs ahead of its actual success rate, so the harness has to replace the agent's feeling with externalized, execution-based verification.

The mechanics it proposes:

1. Define completion in `CLAUDE.md` as a checklist the agent must satisfy, not a judgment it makes.
2. Run three gates in order: lint and typecheck, then tests and a startup check, then the full user flow.
3. Write error messages that carry the repair, so the agent can fix itself without a human reading the log.
4. Feed the completion judgment runtime signals: did the app start, did the key path execute, did the side effects land, were temporary resources cleaned up.

It also argues against a second failure pattern. The agent refactors "along the way", before the core feature is verified. The page prescribes a priority order instead: correctness first, performance second, style last.

The strongest card in the page is a comparison from Anthropic's harness design write-up. A bare single agent built a broken game in 20 minutes for $9. A planner, generator, and evaluator harness, on the same model and the same prompt, produced one whose core loop worked in 6 hours for $200.

## Key concepts

- **Premature completion declaration** - the agent asserts done while correctness requirements are unmet.
- **Calibration bias** - the gap between an agent's reported confidence and its actual success.
- **Termination criteria** - an explicit, executable set of conditions defined in the harness, all of which the agent must satisfy.
- **Verification-confirmation dual gate** - a correctness gate, then a system-level gate.
- **Runtime feedback signals** - logs, process state, and health checks, as the objective basis for a completion decision.
- **Completion priority constraint** - correctness before performance before style, and no refactors before the core feature passes.

## Where the pieces came from

The page leans on four sources. I fetched each on 2026-12-01 and checked the claims against it. Two hold and two do not.

**Guo et al., On Calibration of Modern Neural Networks (ICML 2017).** The abstract says "modern neural networks, unlike those from a decade ago, are poorly calibrated." The paper measures expected calibration error on image and document classification. It has no code agents, no LLM agents, and no task success rates. The lecture says the paper "proved" that modern networks are "systematically overconfident" and that agents are "no different". Neither sentence is in the paper. The second one could not be, since the paper has no agents in it. The paper's confidence is also the softmax probability of a classifier, while an agent saying "done" is a sentence, not a probability. The citation is an analogy presented as a measurement.

**Anthropic, Harness design for long-running application development.** This one is real, and the headline numbers check out. I fetched the article and confirmed:

| Lecture claim | Article |
|---|---|
| Solo run: 20 minutes, $9 | "Solo" / "20 min" / "$9" |
| Full harness: 6 hours, $200 | "Full harness" / "6 hr" / "$200" |
| Solo run broken | "the actual game was broken", "My entities appeared on screen but nothing responded to input" |
| Same model | "For the first version of this harness, I used Claude Opus 4.5" |
| Self-evaluation inflates | "agents tend to respond by confidently praising the work", "even when, to a human observer, the quality is obviously mediocre" |
| Separate evaluator wins | "Separating the agent doing the work from the agent judging it proves to be a strong lever" |
| Evaluator drives the app | "I gave the evaluator the Playwright MCP" |

Three things it does not support are covered [below](#the-anthropic-numbers-are-real-and-the-caveats-around-them-are-gone). This is the one well-sourced comparison in the lecture.

**OpenAI, Harness engineering.** The Further Reading says this article establishes that "premature completion declaration is one of the main failure modes of agents." I searched the article for `premature`, `declare`, `victory`, and `done`. Zero matches. The only hit for `completion` is "To drive a PR to completion, we instruct Codex to review its own changes locally". The article describes agents reviewing their own work, running lint-driven auto-fixes, and operating with "minimal blocking merge gates". It does not name premature completion as a failure mode.

**Anthropic, Building Effective Agents.** The Further Reading says the article covers "the critical role of runtime evidence in completion judgment". That is a fair paraphrase of "gain ground truth from the environment at each step (such as tool call results or code execution)". The substance holds even though the article never uses the phrase completion judgment. This is the honest version of what the other two attributions attempt.

## What the code examples show

The `code/` folder has three files: a runnable script, a checklist, and an index page that describes a different folder.

`victory-detector.ts` defines three tasks, each with a list of `VerificationCheck` entries carrying two hand-written booleans:

```ts
{ description: "Authentication middleware applied", claimed: true, actual: false }
```

`verifyTask` counts `claimed && !actual` as a gap. I ran it on 2026-12-01. It prints three false victories out of three and nine total gaps, and exits 0.

So the program compares the agent's claim to a ground truth the author typed in. It never runs a test, opens a file, or checks anything. Like lecture 10's runner, it formats its own input. Here the formatting is offered as a detector, and a detector that reads a self-report cannot see past the decision that produced the report. This one reads two self-reports.

`clean-state-checklist.md` is four lines about whether the app starts without manual repair and whether progress was recorded. It is a session handoff checklist, which is lecture 12's topic, and it shares nothing with completion verification beyond the word check.

`index.md` says the folder contains examples of "logs as feedback, runtime-state visibility, clean-state checks, recovery examples". Two of the four do not exist anywhere in the tree. There is no log example and no runtime-state example. That absence matters because step 4 of the lecture is titled Capture Runtime Signals, and a reader gets no way to collect one.

The script is identical in 13 locales. `pt-BR` and `uz` have their own copies, which for a file with no prose in it is a sign the sync script did not handle it.

## What the lecture gets right

The defects below are real, and most of them are about evidence, not about the prescription. The prescription is good, and three parts of it are better than the rest of the course.

**Layered gates, cheap first.** Lint and typecheck, then tests and a startup check, then the full flow. Each layer costs more than the one before it and answers a question the earlier one cannot. This is the right shape for a completion check, and it is the same ladder the wiki puts underneath its prose layer. A defect caught by the typecheck costs seconds. The same defect caught at the end-to-end layer costs minutes and a lot of reading.

**Unit tests stay, and they are the base.** The page could have argued for replacing unit tests with end-to-end tests. It does not. "Passing unit tests does not equal done" is a statement about sufficiency, not about value, and the page keeps the pyramid's base where it belongs. That distinction is easy to lose and the lecture holds it.

**Error messages that carry the repair.** Step 3 is the best idea on the page, and it is the one that compiles into infrastructure. "Test failed" leaves the agent guessing. "POST /api/reset-password returned 500. Check that the email service config exists in environment variables. The template file should be at templates/reset-email.html." gives it three concrete things to try. The difference matters most in exactly the situation this lecture is about, when nobody is watching. Anthropic's "Out of the box, Claude is a poor QA agent" and OpenAI's remediation lints both point the same way.

**Separate the doer from the checker.** The section on self-evaluation bias is the strongest argument on the page, and the one piece of evidence that is both real and correctly described. An agent asked to grade its own work praises it, even when a human sees mediocre output. A tuned, skeptical evaluator catches more. That is a transferable design rule, not just advice for one task.

**A priority order for finishing.** Correctness, then performance, then style, with no refactoring before the core feature passes. Agents refactor "along the way" by default, and a refactor moves the boundary between what was verified and what was not. That rule is worth stealing as written.

## What the lecture gets wrong

### The calibration paper is cited for a claim it never made

The opening's second paragraph is the load-bearing one. If premature completion is "not an isolated incident" because agents are miscalibrated, the whole page's framing follows. That paragraph rests on a 2017 paper about classifier confidence on image classification, and it attributes to that paper four things it does not contain:

| Lecture claim | Paper |
|---|---|
| "proved" modern networks are "systematically overconfident" | Abstract says "poorly calibrated". "Overconfident" is the lecture's word for one direction of miscalibration |
| "the confidence reported by models is significantly higher than their actual accuracy" | Confidence is the softmax score on a held-out set. Nothing is "reported" by the model |
| "AI coding agents are no different" | No agents in the paper |
| The zh-TW page adds that the bias "replicates consistently across task types" and "does not disappear as task difficulty drops" | No task-type or difficulty experiment exists in the paper to replicate. The English page does not make these two claims, so they are also a translation addition (see [the translation section](#the-traditional-chinese-page-makes-claims-the-english-page-does-not)) |

The third row is the serious one, because it is the step where an analogy becomes an asserted observation. The paper is evidence that a class of model can be miscalibrated on a classification benchmark. Whether an LLM's "I'm done" is well calibrated is a separate, empirical question about LLM agents. Anthropic's harness article has the sentence this lecture needs, verbatim. "Out of the box, Claude is a poor QA agent." That is a claim about an agent, from a source that studied agents, and it makes the point better than a 2017 classifier paper can.

Fix: replace the citation with a source that measured agents, or keep Guo et al. and label it as the analogy it is. The first sentence would then read "bad neural network calibration is old news, and whether agents know when they are done is the new question." That is true, and it still motivates the page.

### The Anthropic numbers are real, and the caveats around them are gone

This is the best-evidenced comparison in the course so far, and the page reports the numbers accurately. What it does not report is that the comparison does not isolate the harness.

The gap is 20x in cost and 18x in runtime. The article says so itself. "The harness was over 20x more expensive, but the difference in output quality was immediately apparent." A $9 run and a $200 run differ in budget, in number of model calls, in retries, and in the evaluator's feedback loops. Attributing the outcome to "the only difference is the harness" assumes the budget difference is not a cause. Nothing in the source supports that assumption. The article's own framing is an "experiment" whose author reports what happened, on one prompt, in one session.

Upstream already wrote exactly this caveat. Commit [9fb48af](https://github.com/walkinglabs/learn-harness-engineering/commit/9fb48af904acdf3d56171e5479e2e1101b95d173) inserted, under the Externalize Termination Judgment heading:

> Same model and prompt, different runtime and cost budgets. This is a reported application comparison, not an equal-budget experiment isolating one harness component.

Commit [95c42ed](https://github.com/walkinglabs/learn-harness-engineering/commit/95c42ed2) reverted it on 2026-10-20. [Issue 94](https://github.com/walkinglabs/learn-harness-engineering/issues/94) is my open question about whether that revert intended to drop this labeling, and it names this lecture.

Two smaller misquotes sit in the same paragraph. The page says the prompt was "build a 2D retro game editor". The article's prompt is "Create a 2D retro game maker with features including a level editor, sprite editor, entity behaviors, and a playable test mode." A game maker that contains an editor is a different artifact from an editor. The page also calls the numbers "Anthropic's experimental data", which upgrades one engineer's blog-post experiment into an institutional finding. PR #92 did fix the outcome column, from "the game is fully playable" to "core gameplay worked; physics and level issues remained", and the correction matches the source.

### The OpenAI attribution reverses what the article does

Further Reading says the article establishes that premature completion is "one of the main failure modes of agents". Searched: zero occurrences of `premature`, `declare`, `victory`, or `done`.

What the article actually describes is the opposite posture. Codex "review[s] its own changes locally", then requests "additional specific agent reviews both locally and in the cloud", and it "pushed almost all review effort towards being handled agent-to-agent". The repository runs with "minimal blocking merge gates". Its completion mechanism is verification the agent runs, plus lint messages that "inject remediation instructions into agent context". The article is a source for gates the agent runs itself. The lecture's argument is that the agent cannot be trusted to judge itself.

That does not make the lecture wrong. It makes this citation wrong, and it hides the more interesting disagreement. The OpenAI setup gets away with agent self-review because the verification is executable and the lint errors carry repairs, which is the lecture's own step 3. The lecture attributes its premise to that article and then recommends a different remedy. The better move is to say plainly that the two reports disagree about who should hold the completion decision, and then argue for the lecture's side.

### The three-layer check is written as prose and never runs

Step 1 tells the reader to write the completion definition in `CLAUDE.md`:

```
## Completion Definition
- Feature complete = end-to-end verification passes, not "the code is written"
- Validation levels that must run: 1 unit, 2 integration, 3 end-to-end
- Do not enter level 2 until level 1 passes
```

Step 2 describes the three gates. No step attaches them to anything. I searched the page: zero occurrences of `hook`, `CI`, `pipeline`, or `merge`. The mechanism that would make the completion definition external, which is the page's own thesis, appears nowhere in the instructions for building it.

This is the third lecture in a row with the same defect. Lecture 08 put the gate in `CLAUDE.md`. Lecture 10 put it in a grep that prints OK on a failing file. This one puts it back in `CLAUDE.md`, where the agent reads the rule and the agent decides whether it ran the rule. The owner of the judgment is the party being judged.

There are two ways to move this out of prose, and both are cheap:

- A `Stop` hook on the session that runs one script and blocks the turn when it exits nonzero. This matches the lecture's own definition, since the harness, not the agent, ends the turn.
- A CI job on the PR that runs the same script. This catches what the hook misses, because the agent can edit hook config in its own checkout.

The wiki line this note came from has the rule in one sentence: prose cannot be enforced, and a check fires at the right moment and nowhere else. A completion definition in `CLAUDE.md` is prose that fails at exactly the moment it matters, which is when a tired context window is deciding whether to stop.

### The detector measures honesty, not completion

`victory-detector.ts` defines `actuallyComplete` as `gaps.length === 0`, where a gap is a check the agent claimed passed and did not. That is a measure of overclaiming. It cannot see a check the agent honestly reports as failed.

I wrote a two-check task where the agent truthfully reports a failed database migration (`claimed: false, actual: false`) and still says the task is complete. Ran against the same `verifyTask` code:

```
claimedComplete: true
actuallyComplete: true
the tool reports COMPLETE while 1 critical check(s) are known failing
```

A critical check fails, the agent says done, and the detector agrees. The case the lecture is written about, an agent that "feels" done and is wrong, is the one case this tool cannot detect, because it only ever notices dishonesty.

The repair follows from the lecture's own thesis. `actuallyComplete` should be computed from whether each check actually passes, not from whether the agent overstated it. The tool needs a check executor that returns a boolean, and that executor is exactly what a real detector would have. Its absence is the same gap lecture 08's validator had.

The numbers it prints are correct. Gaps come out 4, 2, and 3, which sums to the 9 in the summary. Two fields show where the model is thinner than its own types say.

`severity` is collected and then discarded. Every check declares `"critical"` or `"warning"`, and `verifyTask` copies it into `gaps`. Nothing downstream reads it. The detail table has no severity column, the summary has no severity count, and `actuallyComplete` fails a task for any gap at all. In the "Add search endpoint" run, `Documentation updated` is a warning and it weighs the same as `Authentication middleware applied`. In "Refactor auth module", two of the three gaps are warnings, `Old code removed` and `Migration guide written`. A task that ships without a migration guide is reported exactly as broken as one that ships without auth.

`Accuracy` is misnamed. The column is `actualPassing / totalChecks`, the share of all criteria that actually hold. It is not the share of the agent's claims that held, which is what the word suggests. The two readings coincide here only because every check in the file has `claimed: true`. `claimedPassing`, the field that would separate them, is computed and stored and then never printed, so the number that would expose the difference is dead code.

Also worth knowing before quoting the output: all three tasks have `claimedComplete: true` and all fifteen checks have `claimed: true`. The claim side of the comparison is a constant. Delete every `claimed` field, derive the gaps from `actual` alone, and the report would not change.

### The gate count changes without a map

The page uses three different shapes for the same mechanism and never reconciles them:

| Where | Layers |
|---|---|
| The mermaid diagram | lint/typecheck, then tests and startup, then full user flow |
| The core concepts | a two-part gate: verification, then confirmation |
| The how-to | a three-level hierarchy: static analysis, runtime behavior, system level |

The core concept list says two gates and the how-to says three levels, one of which the page never defines. `integration` appears in the checklist and nowhere else. A reader cannot write the script because the page never settles on what levels exist.

There is also a design error inside the ordering. "Do not enter level 2 until level 1 passes" saves time. But the page then calls level 2 "the core completion evidence", so a cheap static gate decides whether the expensive evidence runs at all. This is the same mistake lecture 10 makes with its gradient, where a later layer is said to detect more than an earlier one. A unit test that catches the migration bug is quietly demoted below a typecheck that cannot.

### The real-world case is a scenario with the label removed

The section headed Real-World Case walks the password reset feature from the opening: the agent claims done, the harness runs three checks, everything surfaces inside the session. It is the same story as the introduction, retold, with the word "real-world" over the top. No project, repository, commit, or log is named.

Commit 9fb48af renamed the section to Illustrative Example with the "assumed for explanation" blockquote. Commit 95c42ed reverted it. This is the same defect in lectures 08 and 10, from the same revert, and it is tracked in issue 94.

### Half the page is copied from lecture 10

Lectures 09 and 10 are the same lesson with different openings. One is a password reset, the other a file export. The diagnosis is identical: the agent ran unit tests, saw green, and called it done while three integration failures hid behind the mocks. After that the pages converge.

| Section | Lecture 09 | Lecture 10 |
|---|---|---|
| Blind spots of unit tests | Interface mismatch, state propagation, environment dependency | The same three, plus resource lifecycle |
| Interface mismatch example | Renderer passes a relative path, preload expects absolute | Word for word the same example |
| Error messages for agents | The `POST /api/reset-password returned 500` example, attributed to OpenAI | The `Direct filesystem access in renderer` example, attributed to OpenAI |
| The case study | Password reset, agent claims done, harness catches three defects | File export, five defects, none caught by unit tests |
| The conclusion | Externalize the completion judgment | Only end-to-end counts |

Two lectures, one idea, two copies of the same three bullets. The interface-mismatch paragraphs are nearly word for word. A reader who does both learns the same thing twice and spends the second hour on prose instead of a check. This is the clearest candidate in the course for a merge, and the merged page would be stronger than either. Keep lecture 09's title and its material on self-evaluation bias and the separate evaluator, which lecture 10 does not have. Keep lecture 10's material on executable architectural rules, which this page does not have.

### The Traditional Chinese page makes claims the English page does not

I verified against the zh-TW page, because that is the one linked from the course site in this locale. It contains assertions with no counterpart in English:

- The calibration bullet adds that overconfidence "replicates consistently across task types" and "does not disappear as task difficulty drops". Zero occurrences of `task types` or `difficulty` in the English page, and none in the Simplified Chinese page either. Commit `12f5edf` ("i18n(zh-TW): enforce Hard Constraints across all zh-TW content") is where the sentence entered, so this is an artifact of the translation pass, not of the original. Neither claim is in Guo et al., and no source is offered for either.
- The comparison table's outcome column differed in kind until PR #92. It said "game is fully playable" where the English said "core gameplay worked; physics and level issues remained". Both languages now match the source, so this one is fixed.

The second item is history, the first is live. A translation that adds quantitative claims the source language does not make is the most damaging kind of drift, because a reader in that locale has no way to notice it. The fix belongs in the translation pipeline, not in another editing pass. A localized page that introduces a frequency word such as `一致`, or a claim of generality such as `不因...而消失`, should fail review unless the English page has the same sentence. The i18n errata row in the root README already tracks a related problem, that heading ids drift per locale.

### The code folder advertises four examples and ships two

`code/index.md` lists logs as feedback, runtime-state visibility, clean-state checks, and recovery examples. The folder contains a detector and a checklist. Logs, runtime visibility, and recovery have no artifact, which matters because step 4 is entirely about runtime signals and a reader is given no way to collect one.

The checklist is also filed under the wrong lecture. Its four items, does the app start, was progress recorded, are there unfinished steps, can the next agent continue, are lecture 12's clean-state requirements. They do not verify a completion claim, and a reader who follows the index expecting completion examples gets a handoff checklist.

## What I think

The thesis is right and the page argues it with weaker evidence than the idea deserves. Preventing the agent from deciding it is done is the correct move, and it is the same move three of these lectures are reaching for from different directions.

What holds. The Anthropic comparison is real, accurately reported, and does support the design it is used for, once it is labeled as one author's experiment rather than an institutional finding. The distinction between generation and evaluation, and the observation that a tuned, skeptical evaluator beats a generator asked to grade itself, are both worth keeping. The priority rule, no refactors before the core feature passes, is a good rule that most agents violate by default.

What I would change, in cost order:

- **Make the completion definition executable before making it a document.** The page tells the reader to write it in `CLAUDE.md` and stop. One `Stop` hook running one script turns the definition into something the harness owns. Same fix as [lecture 10](../lecture10/), and the two pages should point at the same script rather than describing it twice.
- **Replace the Guo et al. frame.** Either cite something that measured agents, such as Anthropic's "Out of the box, Claude is a poor QA agent", or label the calibration paper as the analogy it is. The page's argument gets stronger when the evidence matches the claim.
- **Restore the equal-budget caveat that was already written.** It costs one blockquote and it protects the reader from drawing a causal conclusion the source does not draw.
- **Drop the OpenAI attribution or state the disagreement.** The article is evidence for agent self-review with executable checks, which is a real alternative to the lecture's position. Naming that disagreement would be more useful than a citation that cannot survive being checked.
- **Fix the detector's definition.** Completion should be computed from the checks, not from the agent's claims about them. Then the tool can catch the honest mistake, which is the failure the lecture is actually about.
- **Pick one layer list.** Three layers, defined once, with a name for integration, and no claim that a later layer subsumes an earlier one.

Against the wiki's ordering, this lecture argues for the top layer. Everything it prescribes, the completion definition, the level ordering, the priority constraint, is prose in an instruction file. The wiki's spending order puts prose last, behind the code, the types, and the verification. It also says every correction should become a deterministic check rather than another line of text. This lecture is one long, well-motivated correction that never becomes a check. Its own advice about what an error message should carry would apply to the page itself.

## References

- [Lecture 09: the course page](https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-09-why-agents-declare-victory-too-early/)
- [Lecture 09: code examples](https://github.com/walkinglabs/learn-harness-engineering/tree/main/docs/en/lectures/lecture-09-why-agents-declare-victory-too-early/code) - `victory-detector.ts` (three tasks of hand-written booleans, exits 0, cannot detect an honest failure), `clean-state-checklist.md` (four session handoff items), `index.md` (advertises four topics, ships two)
- [Guo, Pleiss, Sun, Weinberger: On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) - ICML 2017. "Poorly calibrated", measured by expected calibration error on image and document classification. No agents, no task success rates, and no confidence "reported" by a model
- [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) - Prithvi Rajasekaran, 2026-03-24. The solo run, the full harness, the Opus 4.5 model, the Playwright MCP evaluator, "agents tend to respond by confidently praising the work", "Out of the box, Claude is a poor QA agent", and "The harness was over 20x more expensive". Read in full on 2026-12-01
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - "gain ground truth from the environment at each step (such as tool call results or code execution)", and the evaluator-optimizer workflow, where "one LLM call generates a response while another provides evaluation and feedback in a loop". The substance of the lecture's Further Reading line holds
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) - Ryan Lopopolo, 2026-02-11. Contains no occurrence of `premature`, `declare`, `victory`, or `done`. Describes agent self-review, agent-to-agent review, "minimal blocking merge gates", and lints that "inject remediation instructions into agent context". Does not name premature completion as a failure mode
- [Myers: The Art of Software Testing](https://www.goodreads.com/book/show/137543.The_Art_of_Software_Testing) - the source for testing method hierarchies. The linked page returned no content when fetched on 2026-12-01, so the link is unverified. [Issue 54](https://github.com/walkinglabs/learn-harness-engineering/issues/54) records a wrong Goodreads target on lecture 10, which is a reason to re-check the ids in every lecture
- [`projects/project-05/starter/`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-05/starter) - the project this lecture points to, with vitest configured and no test files. Its [evaluator rubric](https://github.com/walkinglabs/learn-harness-engineering/blob/main/docs/en/resources/templates/evaluator-rubric.md) and its evaluator tuning loop, five rounds against your own judgment, are the concrete version of the separate-evaluator argument
- [Commit 12f5edf](https://github.com/walkinglabs/learn-harness-engineering/commit/12f5edf) - "i18n(zh-TW): enforce Hard Constraints across all zh-TW content", 2026-05-27. This is where the "across task types" and "does not disappear as task difficulty drops" clauses entered the Traditional Chinese page
- [Issue 94](https://github.com/walkinglabs/learn-harness-engineering/issues/94) - the open question about whether the 2026-10-20 revert intended to drop the illustrative labeling, naming L06, L07, L08, L09, L10, and L12
- [Issue 73](https://github.com/walkinglabs/learn-harness-engineering/issues/73) - the original request to source or relabel the real-world case sections, closed 2026-09-30 after 9fb48af
- [Commit 9fb48af](https://github.com/walkinglabs/learn-harness-engineering/commit/9fb48af904acdf3d56171e5479e2e1101b95d173) - added the Illustrative Example heading, the "assumed for explanation" blockquote, and the equal-budget caveat under Externalize Termination Judgment
- [Commit 95c42ed](https://github.com/walkinglabs/learn-harness-engineering/commit/95c42ed2) - "Revert course evidence audit across all 15 languages", 2026-10-20
- [PR #92](https://github.com/walkinglabs/learn-harness-engineering/pull/92) - merged 2026-10-22. Replaced "the game is fully playable" with "core gameplay worked; physics and level issues remained", which matches the source
- [Knuth: Structured Programming with go to Statements](https://dl.acm.org/doi/10.1145/356635.356640) - "premature optimization is the root of all evil", 1974. The lecture stretches it from efficiency to refactors that move the verification boundary, which is a different and defensible point that the quote does not make. The ACM record returned 403 when fetched on 2026-12-01, so this citation is from the standard attribution rather than a read
- Related notes: [lecture01](../lecture01/), [lecture02](../lecture02/), [lecture03](../lecture03/), [lecture04](../lecture04/), [lecture05](../lecture05/), [lecture06](../lecture06/), [lecture07](../lecture07/), [lecture08](../lecture08/), [lecture10](../lecture10/)
