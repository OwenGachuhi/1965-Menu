---
name: schedule
description: Orders scheduler for this project. Reads .noodle/mise.json and writes .noodle/orders-next.json. Turns backlog items (from todos.md) into work orders. Triggers when orders are empty, after backlog changes, or when /schedule is invoked.
schedule: "When orders are empty, after backlog changes, or after an order completes or fails"
---

# Schedule

Read `.noodle/mise.json`. Write `.noodle/orders-next.json`.
Never write `.noodle/orders.json` directly: the loop promotes `orders-next.json` into it.
Run `noodle schema mise` and `noodle schema orders` for the exact shapes. The schemas win over anything written here.

Work autonomously. Never ask the user to choose or confirm.

## Inputs

- `backlog`: items synced from `todos.md` by `adapters/backlog-sync`. Every item has `id` and `title`. It may also have `status`, `section`, `tags`, `estimate` and `plan`.
- `task_types`: every schedulable task type and its `schedule` hint. A stage's `do` must match one of these keys.
- `recent_history` and `recent_events`: context for retries and follow-ups, not commands.

## Rules

1. **Finish one thing at a time.** Pick the highest-priority actionable item and give it a complete pipeline. Don't advance several items one step each.
2. **One order per backlog item.** Use the item's `id` as a string for the order `id`. Put the pipeline in `stages`.
3. **Simple items** (one concern, clear scope): one `execute` stage, then a `reflect` stage if that task type exists.
4. **Complex items without a plan** (several files, unclear scope, or a design decision): a plan-first order. Use a prompt-only stage (no `do`) that runs `/plan`, then a `review` stage on the plan. Don't use `"do": "execute"` for planning.
5. **Items with a `plan`**: read the plan overview and its phases. Add one `execute` stage per unchecked phase. Put each phase's brief in `extra_prompt`. Stages that don't depend on each other's output can share a `group` and run in parallel. When unsure, run them in sequence.
6. **Failures**: if an item has failed twice or more in `recent_history`, don't schedule it again. List it in `action_needed`, or split it.
7. **Nothing to do**: still write `{"orders": []}` so the loop knows scheduling ran.

Set `"runtime": "process"` on every stage. Give every order a `rationale` naming the rule above that placed it.

## Example shape

```json
{
  "orders": [
    {
      "id": "<backlog-id>",
      "title": "<short description>",
      "rationale": "Rule 3: single-concern item",
      "stages": [
        { "do": "execute", "runtime": "process", "extra_prompt": "<scope notes>" },
        { "do": "reflect", "runtime": "process" }
      ]
    }
  ]
}
```

## Principles

Read from `brain/principles/` when you need them:
- [[foundational-thinking]]
- [[subtract-before-you-add]]
- [[never-block-on-the-human]]
- [[cost-aware-delegation]]
