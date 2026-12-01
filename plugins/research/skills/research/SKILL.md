---
name: research
description: How the supervisor runs research work in ~/code/research - paper intake, reader tasks that write knowledge-base notes, note review, experiment proposals the user approves, experimenter runs, and recording results back into the knowledge base. Load together with orchestrate before reading papers, searching the knowledge base, or proposing or running an experiment.
---

# Research workflow

This skill adds research stages to the `orchestrate` lifecycle; it doesn't replace it. Load
`orchestrate` too: the ledger, task files, checkpoints, review loop, push, CI and merge work
exactly as there. What differs is the agents (`reader`, `experimenter`), the review checklists,
two user checkpoints, and budgets.

The knowledge base (KB) and experiments live in the research repo, `~/code/research`
(github.com/zoey-youssef/research, public, default branch `main`). Its
`CLAUDE.md` and `docs/` are the authority on formats: `docs/knowledge-base.md` (notes, claim ids,
links, generated blocks, the `kb.py` CLI), `docs/intake.md` (fetching, PDF storage, reading big
PDFs) and `docs/experiments.md` (layout, `plan.md`, `results.json`, reproducibility). This skill
summarises them for routing; where they disagree, the repo's docs win, and the difference is a
bug to fix here.

Below, `kb.py` is the KB CLI at the repo root (`docs/knowledge-base.md`, "Tools"), run from
the repo or worktree root. It and the other tools exist; if the repo's `CLAUDE.md` ever lists
one as not written yet, follow that format by hand, as it says.

## 1. Stages and checkpoints

| Stage | Who | Branch | Ends with |
|---|---|---|---|
| 1. Intake | supervisor, user | — | the user picks the papers, or a research worker nominates them (§2) |
| 2. Read | `reader` | `paper-<id>` (`papers-<topic>` for several) | `## Report (reader, <sha>)`, ready-for-review |
| 3. Note review | `reviewer`, note checklist (§4) | same | clean, then push, CI, user's merge |
| 4. Propose | `experimenter`, propose mode | `exp-<slug>` | `## Report (experimenter, <sha>)`, `### Status: awaiting-approval` |
| 5. Approve | **user** | same | approval written to the task file |
| 6. Implement | `experimenter`, run mode | same | code and smoke committed, `## Report (experimenter, <sha>)`, `### Status: code-ready` |
| 6a. Code review | `reviewer`, experiment code checklist (§4) | same | clean: `## Code review clean (<sha>)` in the task file |
| 6b. Run and record | `experimenter`, run mode | same | `## Report (experimenter, <sha>)`, ready-for-review |
| 7a. Reproduce | `test-runner`, reproduction brief (§3) | same | `## Report (test-runner, repro <sha>)`: the rerun reproduces, as `docs/experiments.md` "Reproducing" defines it |
| 7b. Experiment review | `reviewer`, experiment checklist (§4), given the 7a report | same | clean, then push, CI, user's merge |
| 8. Absorb | supervisor | — | as orchestrate step 7, plus §7 |

Reviewers never run anything (their only write is the findings append): they judge
reproducibility from the test-runner's 7a report and the committed results and logs. What binds
results to code is `results.json`'s `inputs` fingerprint, not the commit sha
(`docs/experiments.md`, "Branch rewrites"), so a 7a report stays valid for any later head whose
`inputs` and `results.json` are unchanged. A new commit that changes either (compare with
`git rev-parse HEAD:experiments/<id>/<path>` against the ids the 7a report lists) means a new 7a
run before the re-review. Results with `exploratory: true` skip 7a: they can't be reproduced,
and `kb.py check` exempts them from the `inputs` comparison. That's safe because their verdicts
may only be `inconclusive` (`kb.py check` enforces it), so they can't make a note `verified`.

**The user decides:**
- which papers are read: they supply arXiv ids, URLs or local PDFs, or ask for a search
  (stage 1). The one exception is papers a research worker nominates to fill a gap its task
  depends on (§2), which the supervisor queues without asking. Readers list "papers worth
  reading next" but never fetch them unasked;
- each experiment's `plan.md` before it runs (stage 5): show them the hypothesis, the claim ids
  under test, the success criteria, the reproduction tolerances, and the budget (`gpu`,
  `budget_wall_min`, `budget_downloads_mb`), verbatim from `plan.md`. The budget covers the run
  plus the 7a reproduction (§5), so say it's the doubled figure;
- any budget change: more than 2× the wall clock, GPU use not in the plan, downloads past 1 GB
  in total that the approved plan doesn't cover (asked before the download starts);
- merges, as always.

Notes don't need the user's approval: the adversarial note review replaces it, and the user
sees the note at merge.

**Task ids** are `research-<branch>`, e.g. `research-paper-bridson2007poisson`. Worktrees are
`~/code/.supervisor/worktrees/research/<branch>`, as for any repo.

**Ledger stages:** the orchestrate stages, plus `awaiting-approval` (a `plan.md` waiting for the
user; next action "ask the user"), `code-review N` (the experiment's code is under review
before its full run) and `reproducing` (the 7a test-runner is rerunning the experiment). The propose, run and abandon modes of one experiment share a task id, branch and
task file; each is a fresh `experimenter` spawn. Transitions:
- spawning the propose run: `implementing` (agent `experimenter <id>`);
- its report with `### Status: awaiting-approval`: `awaiting-approval`, commit = its head sha,
  then ask the user;
- the user approves (as proposed or with changes): write `## User approval (<sha>)` and the run
  brief to the task file, then set `implementing` and spawn the run;
- the user rejects the plan: write `## Brief (abandon)` with the reason, set `implementing` and
  spawn the experimenter, which sets `status: abandoned`; the plan then goes through review and
  merge like any change, since abandoned plans stay in the repo. Dropping the branch instead is
  orchestrate's "abandoning a task", with the user's OK;
- the run's report with `### Status: code-ready`: `code-review N`, commit = its head sha, and
  spawn the reviewer with the experiment code checklist (§4) before any full run or GPU time.
  Findings go back to the experimenter (`addressing N`, its fixes end at `code-ready` again);
  the orchestrate review-round cap applies. Clean: write `## Code review clean (<sha>)` to the
  task file, set `implementing` and resume the experimenter, which then runs. A fix that changes
  `src/`, `run.sh` or `requirements.txt` after the full run started goes through a code review
  of that diff before its results count;
- the run's ready-for-review report: `reproducing`, commit = its head sha, and spawn the 7a
  test-runner (granting the GPU slot first with `gpu: yes`, released when its report lands);
  its report: `review N`, as orchestrate step 2 (exploratory results go straight to
  `review N`). A 7a report that stopped over budget (`### Result: fail`, reason over-budget) sets
  `blocked` and asks the user instead, since raising the reproduction's share is their call;
  it doesn't count as a repro report for the resume and reuse rules below;
- the abandon run's ready-for-review report: `review N`, with the abandon checklist (§4);
- `addressing N` on an experiment's results review: once the experimenter's report for the new head is
  ready-for-review, go to `reproducing` if the head's `inputs` or `results.json` differ from the
  last 7a report's, then `review N+1`; otherwise straight to `review N+1`.

**Resuming** follows orchestrate 3b, with `reader` and `experimenter` in place of `implementer`
in the report greps (`## Report (reader|experimenter, <first 7 chars of HEAD>`). At
`awaiting-approval`, check the task file for the approval of the head commit
(`grep -n '^## User approval (<first 7 chars of HEAD>' <task file>`): if it's there, set
`implementing` and spawn the run; otherwise re-ask the user. At `code-review N`, a clean review is
`grep -n '^## Code review clean (<first 7 chars of HEAD>' <task file>`: if it matches, set
`implementing` and resume the run; otherwise go on as orchestrate 3b does for `review N`. At `reproducing`, the 7a run is
done when `grep -n '^## Report (test-runner, repro <first 7 chars of HEAD>' <task file>`
matches a report that finished (not one stopped over budget): go to `review N`; otherwise spawn
a fresh 7a test-runner. The `repro` in the heading keeps it from passing for a CI report at `ci`.
Wherever 3b would go to `review N` or `N+1` for a run-mode experiment whose results aren't
exploratory, go to `reproducing` instead unless a repro report's `inputs` and
`results.json` ids equal HEAD's.

## 2. Intake (stage 1)

- **User-supplied** arXiv id, URL or local PDF: the reader's brief names it, and the reader
  fetches it with the repo's intake tool (`docs/intake.md`).
- **Search on request:** run the intake tool's search mode yourself (it lists candidates and
  downloads nothing), show the user the list, and brief a reader with the ones they pick. Never
  fetch or read autonomously beyond what the user picked, except nominations (next item).
- **Nominated by a research worker** (user, 2026-11-29: "if you think you need more info than
  what is currently in the knowledge base, read more papers dont just keep going knowing there
  are gaps in your understanding"): any agent on research work (planner, experimenter, reader,
  reviewer) that finds a gap the KB doesn't cover, which matters to its task, must not carry on
  past it on guesswork. It nominates the papers likely to fill it under `### Papers to pull` in
  its report, or messages the supervisor mid-task when the answer could change its work, and
  waits on the parts that depend on it. A reader's general "papers worth reading next" still go
  to the user; only gap-filling papers are nominated.
  The supervisor checks the KB, then briefs a reader without asking the user: up to 3 papers per
  task, and a chain (a pulled paper's reader nominating more, and so on) totals at most 3
  papers counted from the task's first pull (user, 2026-11-29); more go to the user as a
  choice. Record each pull's chain root in the reader's brief, open-access copies only (arXiv, open proceedings, the
  authors' pages), the fair-use rule applying. The worker itself never fetches papers. The note
  reaches the user at merge, and the next summary to the user lists what was pulled and why.
- **Check the KB first** (§6): a paper already in `kb/INDEX.md` gets a re-read only if the user
  asks, and then the brief says to keep the existing claim ids.
- **PDFs are never committed.** They live git-ignored in `<main>/papers/<id>/`, the main
  checkout's (`~/code/research`), even when working from a worktree; `docs/intake.md` "Storing
  PDFs" gives the layout and how tools resolve `<main>`. Writing there is safe: it's ignored, so
  it can't touch the user's tracked work.
- Licensing: notes paraphrase, with short quotes only where the wording matters; no figures
  copied from papers.

## 3. Brief templates

Write the brief to the task file (orchestrate §3), then spawn with its path.

**Reader:**
```
# research-paper-<id>
## Brief
- Task: read <paper: arXiv id | URL | ~/code/research/papers/<id>/paper.pdf> into kb/papers/<id>.md, status `read` (or `verified`, on a re-read where docs/knowledge-base.md "Statuses" says so).
- Repo: /Users/zyoussef/code/research, branch paper-<id> off origin/main, worktree ~/code/.supervisor/worktrees/research/paper-<id>.
- Note id: <the id the note will get, predicted by the id rules in docs/knowledge-base.md (first author's family name, the year docs/knowledge-base.md picks from the venue, the title's most distinctive word); a suggestion the reader checks and reports on (docs/knowledge-base.md "Paper ids")>.
- Focus: <what the user cares about, e.g. "the claims an O(N) NumPy implementation can test">; or "general". Name the claims or the topic in words, never assumption ids: a reader's assumption ids are its own and don't exist before the note does.
- Existing notes: see `ls kb/papers` on origin/main; the reader checks its id isn't taken.
- Related notes already in the KB: <ids from §6, or none>.
- Existing note: <none | re-read: keep claim ids, add new ones after the last>.
- Done when: kb.py check and kb.py index --check exit 0, every claim has a page or section reference, every count or table the note quotes was recounted row by row against the paper (not copied from its prose summary), the note has an `## Assumptions` section and every live claim its assumption list (docs/knowledge-base.md "Assumptions"), committed, report in this file.
## Rules
- PDFs stay in ~/code/research/papers/<id>/, never committed. Don't fetch papers beyond the ones above; list them under "Papers worth reading next".
- Commit on the working branch only; don't push until the supervisor says the review is clean.
- Commit attribution: <line from the system reminder>.
## Checkpoints
```

**Experimenter, propose mode:**
```
# research-exp-<slug>
## Brief
- Mode: propose.
- Task: propose an experiment testing <claim ids, e.g. bridson2007poisson#C1, #C3; none withdrawn>. Name claims, never assumption ids (the plan's `assumptions` are derived from the claims' lists).
- Repo: /Users/zyoussef/code/research, branch exp-<slug> off origin/main, worktree ~/code/.supervisor/worktrees/research/exp-<slug>.
- Constraints: <CPU only | GPU allowed (needs the slot at run time)>, budget ceiling <budget_wall_min, budget_downloads_mb>, ci_smoke <true | false>, domain repo <none | repo + what it must provide>.
- Done when: experiments/<YYYY-MM-DD>-<slug>/plan.md is complete per docs/experiments.md (status: proposed, approved: empty), with its `assumptions` covering every assumption the tested claims use, `## Method` saying how each is met (or broken on purpose) and listing the planned correctness checks, a budget covering the run plus the supervisor's reproduction run, kb.py check and kb.py index --check exit 0, committed, report with Status: awaiting-approval.
## Rules
- Write plan.md, plus the INDEX.md and Experiments blocks kb.py index regenerates from it: no code, no runs, no downloads.
- Commit on the working branch only; don't push.
- Commit attribution: <line>.
## Checkpoints
```

**Experimenter, run mode** (same task file; add below the propose report):
```
## User approval (<sha of the approved plan.md commit>)
- Approved by the user on <date>: <verbatim, or "as proposed">. Changes requested: <none | …>.

## Brief (run)
- Mode: run. Resume the worktree from the checkpoints above.
- First commit: fill `approved: <user> <YYYY-MM-DD>` and set `status: approved` in plan.md, plus only the changes the User approval section requests and what kb.py index regenerates.
- GPU: <not allowed | allowed only after the supervisor grants the slot; ask (SendMessage to "Supervisor", or "main" if that name doesn't resolve) first and say when done>.
- Code review: implement and commit the code and the smoke first, then stop with `### Status: code-ready`. Run the full experiment (and take GPU time beyond the smoke) only after `## Code review clean (<HEAD sha7>)` is in this file.
- Waiting: worker-rules' waiting rules apply; a TheaterPC run is the exception (§5).
- Setup gotchas: `python -u` so logs aren't buffered; pin the full resolved dependency set in `requirements.txt` (`uv pip freeze`), not just the top-level packages; ale-py only in the experiment's venv; a resizer named "area" isn't necessarily cv2 `INTER_AREA`, so compare at native size (docs/experiments.md); make each correctness check able to fail (a check true by construction proves nothing).
- Done when: results.json passes kb.py check (including its `inputs` against HEAD), results.md matches it (`## Reproduce` restating plan.md's tolerances, `## Checks` reporting the correctness checks in `src/checks/`, which run first in both modes and pass), plan.md has `status: done`, the tested notes' statuses follow the `verified` rule in docs/knowledge-base.md "Statuses", kb.py index has regenerated the backlinks, the smoke mode runs in under a minute, committed, report with Status: ready-for-review.
```

**Experimenter, abandon mode** (same task file, when the user rejects the plan):
```
## Brief (abandon)
- Mode: abandon. Resume the worktree from the checkpoints above.
- Reason: <the user's words>.
- Done when: plan.md has `status: abandoned` and the reason under `## Method`, kb.py index has regenerated INDEX.md and the Experiments blocks, kb.py check and kb.py index --check exit 0, committed, report with Status: ready-for-review.
```

The task file's last `## Brief…` heading is the current one, so an experimenter told only
"resume" picks the run mode.

**Test-runner, reproduction (stage 7a):** "Clone the research repo into
`$TMPDIR/research-repro-<slug>-<sha7>`, removing that directory first if it exists
(`git clone --branch exp-<slug> ~/code/research <dir>`, then `git -C <dir> checkout <sha>`; the
branch needn't be pushed, since worktree branches live in the main repo's refs). Check that the
committed `results.json` `inputs` equal `git rev-parse HEAD:experiments/<id>/<path>` for `src`,
`run.sh` and `requirements.txt` (for a missing or empty `src/`, git's empty-tree id
`4b825dc642cb6eb9a060e54bf8d69288fbee4904`, as `docs/experiments.md` says). Run
`experiments/<id>/run.sh --smoke`, then reproduce in place in the clone as
`docs/experiments.md` "Reproducing" says (the full `experiments/<id>/run.sh`, compared with
`git show HEAD:experiments/<id>/results.json` using `plan.md`'s tolerance lines, then
`git restore` and `git clean` the outputs). Budget: the reproduction's share of the plan's
budget (`plan.md` `## Budget`), with the stops in the skill's §5: report `### Result: fail` with
the reason over-budget instead of going on. <With gpu: yes: You hold the GPU slot, granted for
this run; don't ask for it.>
Report under `## Report (test-runner, repro <sha>)`: the `inputs` ids and the `results.json`
blob id (`git rev-parse HEAD:experiments/<id>/results.json`), each criterion's recorded and
rerun verdict, each toleranced metric's recorded and rerun value against its tolerance, the
other metrics as informational, wall clock and downloads spent, and reproduces yes or no. Then
remove the clone." With `gpu: yes`, set the slot's `Holder:` to the task id before spawning,
and release it when the repro report lands.

**TheaterPC variant** (an experiment that runs on TheaterPC): instead of the `$TMPDIR` clone,
`git bundle` the branch at `<sha>`, copy it over, clone it on the PC under `D:\research`,
check the `inputs` and run the smoke and the full `run.sh` there, then compare with the
committed `results.json` as above. The research repo's `docs/experiments.md` "TheaterPC"
section has the commands and the Windows gotchas; point the brief at it rather than restating
them. Wait on the run as §5 says.

**Reviewer:** the orchestrate brief, plus "apply the <note | abandoned plan | experiment>
checklist in `~/.claude/skills/research/SKILL.md` §4" and, where judging it needs a paper the KB lacks, list it
under `### Papers to pull` instead of guessing". For a note, give the PDF path and the
page renders the reader left in `<main>/papers/<id>/pages/`. For an experiment, give the 7a
report's heading.

## 4. Review checklists

**Note** (stage 3). The reviewer reads the PDF itself (Read with `pages`, at most 20 per call),
or for big PDFs the page text and PNGs the reader left in `<main>/papers/<id>/pages/`. It
doesn't generate renders itself: if they're missing, that's a finding. It checks:
- every claim against its cited page, section, table or equation: the paper says it, with the
  stated numbers, conditions and caveats; every count or table recounted row by row, not taken
  from the paper's own summary. A claim the paper doesn't make, or makes more weakly,
  is a high finding;
- every claim line follows the grammar in `docs/knowledge-base.md` "Claims" (its reference
  holds at least a page or a section, withdrawn claims are marked as it says), and no reference
  points to a page that doesn't hold the claim. Pages are PDF pages counted from 1, not printed
  page numbers;
- the important claims are there (the abstract's and the conclusion's at least), each with an
  id; existing claim ids aren't renumbered or reused;
- `Implementation notes` give a source for every value the paper doesn't state (another paper,
  the authors' code, a guess marked as one). A reader's inference never sits inside a claim:
  it goes in `Implementation notes` as `source: assumption`, or in `Assumptions` as
  `(reader's inference)`;
- `## Assumptions` (`docs/knowledge-base.md` "Assumptions") lists every condition another
  setting could break, each with a reference or marked `(reader's inference)`; ids are stable;
  every live claim carries the list of the assumptions it rests on, and the lists are right
  (a claim that needs an unlisted condition is a medium finding);
- frontmatter (title, authors, year, venue, ids, `pdf_sha256`) matches the paper; the TL;DR
  keeps to the format in `docs/knowledge-base.md` "Note format" and matches the claims;
- `Related` links resolve and their relations (`extends`, `uses`, `contradicts`, `related`) are
  right;
- `status` is `read`, or `verified` where the rule in `docs/knowledge-base.md` "Statuses"
  says so (a re-read); every section filled in (`- none` where there's nothing to say);
- `kb.py check` and `kb.py index --check` exit 0; the note is under the length the docs give.

**Abandoned plan** (after an abandon run): plan.md has `status: abandoned`; the user's reason
is under `## Method`; nothing else changed besides what `kb.py index` regenerates
(`kb.py index --check` exits 0).

**Experiment code** (stage 6a, and at 7b on the diff since the clean code review). Apply the
reviewer's ordinary code review to `src/`, `run.sh`, `requirements.txt` and any domain-repo
change, plus these, each from real failures:
- every branch the run will take is exercised before it costs real time: each stage, row and
  setting, and each failure path (out of GPU memory, a memory-guard trip, a timeout, a missing
  file) runs in the smoke or a check. A path that only the full run reaches is a finding;
- one setting failing doesn't end the run where the plan expects some not to fit: it's recorded
  and the run goes on. Long stages write each result as it completes and can resume, so a late
  crash loses at most the current item;
- gates and checks implement the plan's text exactly, no stricter and no looser (which data
  they gate, which thresholds, which mode);
- resource guards measure what can actually run out (e.g. private or committed memory, not RSS
  that counts memory-mapped files), have a test that makes them trip, and fail with a message
  saying what to change;
- the code is the method `plan.md` describes: names, shapes, dtypes, devices, seeds and the
  data actually fed; no silent fallback (to a CPU, another dtype, a default path) that would
  change results;
- platform: what runs on TheaterPC works under Windows (spawned workers, paths, quoting,
  encodings, no NCCL); no hard-coded absolute paths in committed code; the setup a fresh clone
  needs is in `run.sh` or `results.md` `## Reproduce`;
- for GPU runs, the plan's performance or profiling step measures where step time goes
  (data wait vs compute) before long runs, and the data path isn't obviously starving the GPU;
- logic used twice lives once, and code shared with another experiment or a domain repo is
  imported or pinned rather than copied where that's practical.

**Experiment** (stage 7b, together with the experiment code checklist on the diff since the
clean code review):
- the measurement tests the claim: the metric, inputs and conditions match what the claim
  says, not an easier neighbour of it;
- the criterion applied is the one fixed in the approved `plan.md` (diff `plan.md` against the
  approved commit in the task file's `## User approval (<sha>)`, before any rebase makes that
  sha unreachable; afterwards plan.md's `approved:` is the lasting record): no hypothesis,
  claim, assumption, criterion, metric, threshold or tolerance changed after approval, and
  `approved:` matches that section;
- `assumptions` in plan.md covers every assumption the tested claims use, and the setup meets
  each one as `## Method` says, or breaks it deliberately with the reason given;
- the correctness checks in `src/checks/` (`docs/experiments.md`) test the implementation's
  math, not just that it runs; they ran first in both the full and smoke modes and passed, and
  `results.md` `## Checks` reports them;
- each claim under test has a verdict (`supports | contradicts | inconclusive`) that follows
  from the criterion and the numbers; a near miss is `inconclusive` or `contradicts`, not
  `supports`. With `exploratory: true`, every verdict is `inconclusive`;
- reproducibility (`docs/experiments.md` "Reproducibility"): dependencies pinned with `==`,
  seeds fixed and recorded, the environment recorded, results from a clean tree (or marked
  exploratory), and everything that affects the results inside `src/`, `run.sh` and
  `requirements.txt`. Unless exploratory, a 7a report whose `inputs` and `results.json` ids
  equal HEAD's says the rerun reproduces, against the tolerances in the approved `plan.md`
  (restated, unchanged, in `results.md` `## Reproduce`);
- the numbers in `results.md` match `results.json`, and both match the run logs; figures come
  from the recorded run;
- the budget was kept (wall clock, downloads, GPU only under a grant, no download past 1 GB
  without the user's OK);
- domain-repo code is pinned by a merged commit sha in `results.json`;
- statuses: plan.md `status: done` (the approval commit set `approved`), and the tested notes'
  statuses follow the `verified` rule in `docs/knowledge-base.md` "Statuses", including notes
  that lose `verified` to this run's verdict;
- the paper notes' generated `Experiments` blocks are current (`kb.py index --check`).

## 5. Budgets and the GPU slot

- `plan.md`'s budget is three frontmatter keys: `gpu` (`yes|no`), `budget_wall_min` and
  `budget_downloads_mb` (`docs/experiments.md`). It covers the experimenter's run plus the 7a
  reproduction (wall clock, downloads, GPU), with `## Budget` giving each one's share. The
  clone's `runs/` starts empty, so count the reproduction's downloads again unless a cache
  outside the checkout (pip's) serves them. The experimenter and the 7a test-runner each
  **stop at 2× their share** and report `blocked` (reason over-budget, with what was spent and
  what's left to do). Raising the budget is the user's call.
- **Downloads past 1 GB** in total (the run's and the reproduction's together) need the user's
  OK before they start, whatever the 2× rule allows: unless the approved plan's budget already
  covers them, the experimenter stops before that download and reports `blocked` (reason
  downloads). A plan that budgets more than 1 GB says so in its report, so the user sees it at
  approval.
- GPU work follows the ledger's `## GPU slot` (one Mac GPU workload at a time). The experimenter
  asks the supervisor (SendMessage to "Supervisor", or "main" if that name doesn't resolve) before any GPU step, waits for the grant (the
  supervisor's reply; the slot's `Holder:` records it, naming the task by its ledger id or its
  plan code, e.g. X3), and says when it's done. With `gpu: no` in the plan, or no
  grant, it stops and reports `blocked` instead of running.
- **Sharing the slot** (user 2026-11-24): the slot is exclusive for any step that measures speed
  (latency, throughput, timing cells). Small steps (under about 1 GB of memory) that measure
  only scores or behaviour may share it with the holder, provided the holder isn't timing at the
  time. The experimenter says which kind its step is when it asks. The supervisor records a
  sharer in the slot line (`Shared: <task>`), and both runs log in `results.md` what else was on
  the GPU while they ran.
- **TheaterPC runs** (the experimenter's and the 7a reproduction's): run the smoke on the PC
  before a long run, since the Mac smoke can't catch Windows-only failures. Wait on a run by
  polling an exit-code file the remote script writes (the log is buffered and can look empty
  while the run goes): add a `watch.py` `cmd` watch that checks that file over ssh, so the
  poller polls it, and `await` it instead of sleeping.
- Experiments that need domain code (ZGAL in zgal, vulkan_splatting) build it as a
  separate `implementer` task on a working branch in that repo, through the normal lifecycle.
  The experiment runs against the merged commit and records its sha.

## 6. Searching the KB

Don't load notes whole. In order, stopping when you have enough:
1. If you know the research area, read its primer `~/code/research/kb/primers/<area>.md` if one
   exists (when `kb.py check` says it is stale, trust the notes' claims over it), then the area
   page `kb/areas/<area>.md`. Otherwise read `kb/INDEX.md` (one line per paper: id, year, title,
   tags, status, TL;DR; and the experiments table) to find the area, then its primer and page.
2. `kb.py search <query> [--tag t] [--status s] [--limit n]`: prints `id §section L<line>:
   snippet`.
3. `kb.py show <id>`: frontmatter, the heading outline with line numbers, the claims and the
   backlinks, without the body.
4. Read only the line ranges you need from the note (`offset`/`limit`), with Grep as a fallback.

The repo's mirror of this order is `docs/knowledge-base.md`, "Searching the KB". When
`kb.py check` warns after a reader's or experimenter's change that a primer is stale, the report
lists the warnings and the supervisor decides whether to refresh it (edit, then
`kb.py stamp <area>`).

Run them in the main checkout for merged knowledge, or in a worktree for a branch's. Put the ids
and line ranges in briefs, not the text.

## 7. Absorbing research work

On top of orchestrate step 7:
- the knowledge itself is in the KB, committed and reviewed; don't copy it into memory;
- the reader's "papers worth reading next" go to the user as a choice (stage 1), not into a
  queue of reads; a research worker's `### Papers to pull` are queued (§2);
- friction with the workflow (unclear docs, a tool that fell short, a checklist item that missed
  something) goes into the research repo's docs, or this plugin, on a follow-up branch; bump the
  plugin's patch version for changes here.
