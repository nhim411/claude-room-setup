Codex notes for every room seat (you run on Codex, not Claude Code):

- Room delegation goes through Paseo only. Native Codex multi-agent is
  disabled; never spawn sub-agents another way.
- Claude-only machinery does not run for you. Treat what it enforces as
  rules you apply yourself:
  - Project `.claude/hooks/*` guards do not fire. The project protocol's
    "Codex seats" section (when present) lists what they guard; check it
    before any action those guards cover.
  - `CLAUDE.md` and `.claude/rules/*.md` are not auto-loaded; `AGENTS.md` is.
    Before work, read the `.claude/rules/` files that match the task.
  - Project skills live in `.agents/skills/<name>/SKILL.md` or
    `.claude/skills/<name>/SKILL.md`. When a brief names a skill, open that
    file and follow it; steps that need Claude-only tools go to the seat
    that owns the decision.
- No `AskUserQuestion`. Where the contract says to ask Human with it, end the
  turn with the question as the final message: first line
  `QUESTION FOR HUMAN:`, then each item with options and the recommended one
  marked `(Recommended)`. Do not continue the dependent work until answered.
  A Peer still asks Lead with the contract's `DECISION:` block, never Human.
- No `Monitor` / `ScheduleWakeup`: wait on Paseo events or a Paseo heartbeat
  (`create_heartbeat`), never a shell polling loop.
- Every Paseo `create_agent` call passes `settings.modeId` explicitly.
