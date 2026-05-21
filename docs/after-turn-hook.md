# `hooks.after_turn`

`hooks.after_turn` is a workspace lifecycle hook that runs **after each completed agent turn** and **before** Symphony refreshes the issue state to decide whether the current worker session should continue.

## Why this hook exists

Before this change, Symphony had:

- `hooks.before_run` — runs once before the worker run starts
- `hooks.after_run` — runs once after the whole worker run finishes

That made it hard to perform turn-level automation such as:

- moving an issue to `In Review` immediately after a successful turn
- writing per-turn metadata that should affect continuation
- stopping continuation by changing the issue state between turns

`after_turn` closes that gap.

## Execution order

Inside a worker run, the order is now:

1. `before_run`
2. agent turn executes
3. `after_turn`
4. Symphony refreshes the issue state
5. Symphony decides whether to continue the current worker session
6. after the worker run fully exits, `after_run`

This means `after_turn` can change external state in time for the **same run** to observe it.

## Configuration

```yaml
hooks:
  after_turn: |
    ./scripts/after-turn.sh
```

Like the other workspace hooks, the command runs with the issue workspace as its current working directory.

## Failure semantics

`after_turn` uses **best-effort** execution:

- non-zero exit codes are logged
- errors are suppressed
- the worker run continues

If you need a fatal gate before the agent starts, use `before_run` instead.

## Example: move issue to `In Review` after a turn

```yaml
hooks:
  after_turn: |
    ./scripts/update-issue-status-after-turn.sh
```

If that script moves the issue from an active state such as `In Progress` to a terminal or non-runnable state such as `In Review`, Symphony will observe the updated state during the subsequent refresh step and will not continue the current worker session.

## Relationship to `after_run`

Use `after_turn` when the action must happen **between turns** and may affect continuation.

Use `after_run` when the action should happen only **after the worker run is already over**, for example:

- cleanup
- summary generation
- post-run notifications
- archive/export tasks

## Migration guidance

If you previously used `after_run` to change issue status specifically to stop continuation, move that logic to `after_turn`.

Typical migration:

```yaml
hooks:
  after_turn: |
    ./scripts/promote-ready-issue.sh
  after_run: |
    ./scripts/post-run-cleanup.sh
```

## Notes

- `agent.max_turns` still limits turns **within one worker run**.
- Orchestrator-level continuation/retry behavior is separate from the turn counter.
- `after_turn` gives workflow authors a turn-level integration point without needing an external log watcher.
