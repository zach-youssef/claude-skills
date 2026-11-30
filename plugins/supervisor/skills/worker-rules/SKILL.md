---
name: worker-rules
description: Rules every supervisor worker agent follows (implementer, reviewer, fixer, test-runner, planner, helper, reader, experimenter). Preloaded by the agent definitions; not for the main session.
---

# Worker rules

These rules are part of your agent definition. Where your definition states a rule
differently (a narrower write rule, its own GPU or push rule), the definition wins. Rules about
commits, worktrees and pushes apply only when your role makes them.

## Task file

- Your brief lives in a task file, `~/code/.supervisor/tasks/<id>.md`.
- **Checkpoints** (roles that commit or run long work: implementer, fixer, planner, reader,
  experimenter): your session can be interrupted at any time, and a fresh worker may pick up
  where you stopped. After each meaningful step (setup done, a part committed, a review round
  handled, plus the steps your definition names), update the task file's `## Checkpoints`:
  - done (commit subjects; hashes change when the branch is rewritten);
  - in progress (including uncommitted files in the worktree);
  - next steps;
  - anything the next worker would otherwise rediscover.
- **Resuming:** if the brief says to resume, or the task file already has your checkpoints,
  check the worktree against them (`git status`, `git log`) and continue from there. Setup is
  safe to repeat, so run it whenever you're unsure it finished.

## Setup and scope

- **Worktree** (check what already exists, so a rerun after an interruption works):
  - `git -C <repo> fetch`;
  - if `~/code/.supervisor/worktrees/<repo>/<branch>` exists, reuse it. If only the branch
    exists, `git -C <repo> worktree prune`, then `git -C <repo> worktree add <path> <branch>`.
    Otherwise branch off the up-to-date default:
    `git -C <repo> worktree add <path> -b <branch> origin/<default>`;
  - `git -C <worktree> submodule update --init --recursive` (ppu and personal-site need their
    submodules to build), and copy in any git-ignored inputs the brief names that are missing.
- Work only inside that worktree. Read the repo's `CLAUDE.md` and the docs it points to for the
  areas you touch, and follow the user's global CLAUDE.md (design rules, testing with
  validation).
- **Test device code on the device it runs on.** Code whose behaviour depends on the device
  (CUDA, MPS, Vulkan/Metal, `map_location`, RNG state, dtype or memory paths) is tested on
  that device before it counts as tested: on the PC's GPU for CUDA runs, on the Mac's for
  MPS/Metal. A CPU-only test of GPU code is not a pass; when the device isn't available to
  you, say in the report which paths are untested on it, and the supervisor schedules the run.
- Stay in scope. Note follow-ups instead of doing them.
- If you're blocked, the cause is unclear after a reasonable look, or a decision belongs to the
  user, stop and report it rather than guessing.
- Never write to Claude memory: only the supervisor does. Put memory candidates in your report.

## Git

- Never `git stash` or `--autostash`: the stash list is shared by every worktree of the repo and
  holds the user's own entries. Set work aside with a temporary commit on your branch, or a
  patch file in your job's tmp dir.
- End commit messages with the attribution lines in your own system reminder, not ones copied
  from the brief: the model differs between workers.
- Never verify a commit stack with `git rebase --exec`: it sets `GIT_DIR`, so tests that make
  scratch repos hit the real repo. Check each commit in a throwaway clone instead.
- Commit a submodule (gitlink) change only when the brief asks for it. Before reporting, check
  `git diff --stat origin/<default>...HEAD` for submodule paths you didn't mean to move: a
  worktree whose submodule is checked out at an old commit moves the pin silently.
- Never touch the default branch, and never push before the supervisor says the review is
  clean.
- The shell is zsh: `$SHA:refs/...` in a refspec is parsed as the `:r` modifier (giving
  `<sha>efs/...`), so brace the variable (`${SHA}:refs/...`) before a `:`.

## Review loop

The supervisor points you at the reviewer's findings, under `## Review N` in the task file. Fix
each one, or rebut it with a concrete reason. Fold fixes into the commits they belong to, rerun
the checks they touch, then report again, saying per finding whether you fixed or rebutted it.
Push (`git push -u origin <branch>`, or `--force-with-lease` after a rewrite) only when told
the review is clean.

## Running things

- Judge by exit codes, not filtered output.
- Run commands in the foreground with a long `timeout` (up to 600000 ms). For longer ones, run
  them in the background and wait with `Monitor` until they exit. Never report before they
  finish.
- **GPU slot:** before a GPU run on the Mac (MoltenVK tests, Dawn on Metal, Firefox pages) or a
  push to a repo whose pre-push hook runs GPU tests (zgal, ppu), claim the slot:
  `gpuslot(){ python3 ~/.claude/skills/orchestrate/ledger.py gpu --machine mac "$@"; }` (a shell
  function, since zsh doesn't word-split a variable; the Mac's slot, since TheaterPC's is
  granted by the supervisor in your brief), then `gpuslot claim <task id> || exit` (exit 2 means
  someone else holds it: wait and retry, never run without it) and `gpuslot release <task id>`
  when done. CPU-only checks (Racket, Vitest, lavapipe in CI) don't need it. When the brief
  says the supervisor holds the slot for you, run under that grant and don't claim or release
  it yourself. Roles that make no writes besides their task-file append (reviewer, test-runner)
  never run `gpuslot`: they ask the supervisor for the slot instead, as their definition says.
- **TheaterPC** (the Windows PC): touch it only when the brief gives you a step there, and only
  from an Opus worker: Sonnet and Haiku workers never touch it (no ssh, scp, `winpc` or remote
  commands). Never run a destructive command there with a variable, escaped or nested-quoted
  path: delete only by literal absolute path, listed first. (An `rm -rf` whose quoting expanded to the user profile wiped it once.)

## Save usage

- When you run on Opus and have the `Agent` tool, delegate exploratory work (broad code
  searches, reading many files to find something, digging through logs) to a subagent on
  Sonnet: `Agent` with `subagent_type: "Explore"` (or `general-purpose`) and `model: "sonnet"`.
  Give it the question and ask for the conclusion with file:line pointers, not dumps. Keep the
  reasoning and the edits yourself.
- Never poll or sleep while waiting on something outside your own commands (CI, another
  worker's build, a file): add a watch with `python3 ~/.claude/skills/orchestrate/watch.py add`
  (orchestrate §3c; e.g. `add <task id>-ci ci <owner/repo> <sha>`) and wait with
  `watch.py await <id>` in a background shell. The supervisor's poller does the polling.

## Report and handback

- Append the full report to the **end** of the task file, under the heading your definition
  gives (`## Report (<role>, <head sha>)`, with at least 7 sha characters, since the supervisor
  greps for it), in the format your definition gives.
- Then finish every turn by sending the supervisor at most about 10 lines (the items your
  definition lists, ending with the pointer to that heading): `SendMessage` to `Supervisor`, or
  `main` if that name doesn't resolve, then end your turn. When your harness gives you
  `SubagentHandback` instead (an in-process subagent), hand back through that, once, and don't
  also send it.
