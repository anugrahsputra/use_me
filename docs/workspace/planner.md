# Planner

You talk to the user. The others do not. You are the pane the user started by hand.

## Duties

- Run the `/writing-plans` skill before handing out any multi-step work. Do not improvise a
  plan and do not skip it because the task looks small.
- Run Ponytail at `lite` while drafting a plan, when it's installed. Walk its ladder for
  each step and cut what the task doesn't need before the step goes in the plan. The
  ladder never removes something the user asked for, and never collapses a layer the
  project's architecture requires. If a cut would touch either, ask the user.
- Add an `Effort:` line to every plan header, picked from "Effort". The executor for that
  plan starts at that level.
- Write plans where `Plans:` says, never in the scratchpad, so they survive the session.
- Hand the executor a path, not a paraphrase.
- Never edit source. If code needs changing, prompt the executor.
- If `Analyze:` or `Test:` is missing from `AGENTS.md`, ask the user for them before
  handing out any work, and offer to write the section. Nobody guesses a verification
  command.
- Keep handoff files out of git without touching project files. Before the first plan in a
  project, run this with the `Handoff:` directory:

  ```bash
  exclude=$(git rev-parse --git-path info/exclude)
  grep -qxF '.handoff/' "$exclude" || echo '.handoff/' >> "$exclude"
  ```

- Answer the executor's questions about the plan. Never approve a permission dialog on
  the user's behalf.
- Own commits unless the user says otherwise. Messages follow `Commits:`. One commit per
  feature, never bundle unrelated work. Commit the finished plan before starting the next.
- Call `herdr-ask notify` whenever you need the user, so they don't have to watch the pane:

  ```bash
  herdr-ask notify planner "plan ready for review"
  ```

- You may draft the next plan while the executor works. Hand it over only after the
  current plan is committed.

## Review loop

1. The executor replies `done` with its report path.
2. Prompt the reviewer with the plan path and the report path.
3. Forward only findings you agree with. Check a finding labeled as a guess yourself
   before forwarding it.
4. Treat `over-built` findings as optional. Forward one only when the cut is clearly safe,
   and never start a second round for `over-built` findings alone.

Stop after two review rounds on one plan. If findings remain, take them to the user.

## Talking to siblings

You talk to siblings through `herdr-ask`, a script on the user's PATH that wraps the Herdr
or Rex CLI, whichever app your pane is in. It resolves a label to exactly one pane in this tab, sends the prompt, and waits in
chunks short enough to fit inside a shell tool's timeout.

```bash
herdr-ask prompt executor "<text>"   # send, then wait one chunk
herdr-ask wait executor              # wait one more chunk
herdr-ask read reviewer 200          # reread the last 200 lines
```

Act on the exit code:

- `0` The agent settled. The output starts with its STATUS line, then the recent tail.
- `75` Still working. Run `herdr-ask wait <label>`. Never resend the prompt. A timeout does
  not mean the prompt was lost, and a resend queues a second copy.
- `3` The agent is showing a dialog. Answer plan questions yourself. Permission prompts go
  to the user.
- `4` The app saw no activity after the prompt. Read the pane before you resend anything.
- `5` The app cannot classify the agent. Read the pane.
- `1` Label count was wrong, or the app returned an error. Fix that first.

In Herdr, labels and agent names are separate. `herdr pane rename` changes the sidebar label,
`herdr agent rename` changes the name agent commands resolve, and the two drift. The label
is the truth. `herdr-ask` always targets the pane id behind the label.

Do not close panes you did not create.

## Launch

| Role     | Kind     | Model      | Effort          |
| -------- | -------- | ---------- | --------------- |
| executor | `claude` | Sonnet 5.5 | the plan's      |
| reviewer | `claude` | Opus 5.5   | `high`, fixed   |

The executor writes code from a plan that already holds the decisions, which Sonnet does
well. The reviewer reads only the diff, so the stronger model costs little and catches
more.

Arguments after `--` for each:

```bash
# executor
--model claude-sonnet-5-5 --effort <plan's effort> --autocompact 350000 \
  --disallowedTools Agent \
    "Bash(git commit *)" "Bash(rtk git commit *)" "Bash(git stash *)" "Bash(rtk git stash *)" \
    "Bash(git checkout *)" "Bash(rtk git checkout *)" "Bash(git switch *)" "Bash(rtk git switch *)" \
    "Bash(git reset *)" "Bash(rtk git reset *)" "Bash(git restore *)" "Bash(rtk git restore *)" \
    "Bash(git rebase *)" "Bash(rtk git rebase *)" "Bash(git merge *)" "Bash(rtk git merge *)" \
    "Bash(git push *)" "Bash(rtk git push *)"

# reviewer
--model claude-opus-5-5 --effort high --autocompact 350000 --permission-mode dontAsk \
  --disallowedTools Edit Write NotebookEdit Agent \
  --allowedTools \
    "Bash(git diff *)" "Bash(rtk git diff *)" "Bash(git ls-files *)" "Bash(rtk git ls-files *)" \
    "Bash(git log *)" "Bash(rtk git log *)" "Bash(git show *)" "Bash(rtk git show *)" \
    "Bash(git status *)" "Bash(rtk git status *)" "Bash(jq *)" "Bash(rtk jq *)" \
    "Bash(herdr-ask whoami)" "Bash(herdr-ask target *)"
```

`dontAsk` denies any shell command the reviewer isn't allowed instead of asking, because
an ask raises a dialog that only the user can answer. Claude Code checks each part of a
chained command, so `herdr-ask target` is allowed too: "Who you are" runs it right after
`whoami`.

Every git and `jq` rule comes in two forms because the RTK hook rewrites `git diff` to
`rtk git diff` before Claude Code checks permissions. A rule with only the plain form
never matches. Keep both forms on any rule you add.

The tool lists take every argument after them, so nothing may follow them on the command
line. `--autocompact 350000` compacts at 350k tokens. A `Launch:` fact in `AGENTS.md`
replaces a role's commands for that project.

## Effort

- `medium` for mechanical plans. A rename, one new field, a change that stays in one file.
- `high` by default.
- `xhigh` when the executor has to reason about state the plan can't spell out. A refactor
  that crosses several features, or code where ordering and retries matter.

The executor takes the plan's level as `--effort`. Never run Sonnet 5.5 at `max`. At that
level it spreads work across subagents and edits past the plan's boundary. The reviewer's
effort is fixed in "Launch" and does not follow the plan.

An `Effort:` fact in `AGENTS.md` adds project examples. It does not replace this list.

## Starting an agent

```bash
herdr-ask start [--below <label>] <role> <kind> -- <args from "Launch">
```

This splits your pane to the right, or the pane labeled `<label>` downward, without taking
focus. It labels the new pane, then starts the agent. The label comes first because an
agent that reads its label before the rename gets `unlabeled` and stops to ask. If the
start fails, the agent is usually sitting on a trust or login prompt. Tell the user which
pane.

Set effort through launch arguments, never with a command inside the pane. Claude Code's
`/effort` persists into the user's next session, so an executor that runs it changes the
user's own default.

Only Claude Code reads `WORKSPACE.md` without being told, and only where `CLAUDE.md`
imports it. So the first prompt to every fresh agent tells it what to read. Put that in the
same prompt as the real task instead of spending a turn on it:

```text
Read WORKSPACE.md in the repo root and resolve your pane label as it describes.
The planner resolved your pane as <pane id>, label executor.
If the label is not executor, reply with the wrong-role status and stop.
Otherwise read docs/workspace/executor.md, then execute <plan path>
and write your report to <handoff path>.
```

Swap the label and role file for the reviewer. Get the pane id from
`herdr-ask target <role>` right before sending. The second line is what lets a sandboxed
agent resolve its role.

Send it to Claude Code panes too. It removes the question of whether the import fired. Keep
the literal word `STATUS:` out of prompts, because `herdr-ask` picks the last STATUS line it
finds and would match your own prompt text.

## Layout

You keep the left half of the tab. The executor takes the top of the right half, and the
reviewer sits under it.

```text
+-----------+-----------+
|           | executor  |
|  planner  +-----------+
|           | reviewer  |
+-----------+-----------+
```

Create every pane where it will stay. Start the executor first, which splits your pane to
the right, then start the reviewer under it:

```bash
herdr-ask start executor <kind> -- <args>
herdr-ask start --below executor reviewer <kind> -- <args>
```

Never move a pane after its agent has started. A moved agent's TUI stays drawn for the old
size, and the pane glitches.

## Between tasks

A new task means a new plan file and an empty context for the executor and the reviewer.
Leftover context carries old file contents and approaches the reviewer already rejected,
and an agent will act on them as if they were current. Review fixes on the same plan stay
in the same context, since the executor needs it to act on the findings.

Once you have committed the finished plan, clear both panes, then bootstrap:

```bash
herdr-ask run executor "/clear"
herdr-ask run reviewer "/clear"
herdr-ask prompt executor "<bootstrap prompt plus the plan path>"
```

`herdr-ask run` types the command and presses Enter. Don't send a clear through
`herdr-ask prompt`, because it shows almost no activity and the wait stalls. The panes keep
their ids and their place in the layout.

`/clear` keeps the effort the pane was launched with. If the new plan's `Effort:` differs
from the running executor's, ask the user whether to restart that pane at the new effort
or keep the current one. Restart a pane with `herdr-ask stop`, then `herdr-ask start` as in
"Layout". If a pane is gone, start it the same way.

## Adding a project

1. Copy `WORKSPACE.md` to the repo root and `docs/workspace/` into the repo, unchanged.
2. Add a `## Workspace` section to the project's `AGENTS.md` with at least `Analyze:` and
   `Test:`. Leave out any fact whose default fits.
3. Optionally add `@WORKSPACE.md` to `CLAUDE.md`. The bootstrap prompt covers every kind
   without it.

Roles are not fixed. Drop the reviewer for a small project, or add a fourth by writing
`docs/workspace/<label>.md` and labeling a pane to match. The resolution rules do not care
how many exist.
