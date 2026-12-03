# Agent Coding Discipline

A portable [Agent Skill](https://docs.anthropic.com/en/docs/claude-code/skills) that changes how a coding agent behaves before, during, and after it writes code. No runtime, no dependencies, no API — one `SKILL.md` that any skill-aware harness can load.

## The problem it solves

Left on their defaults, coding agents tend to:

- Guess at ambiguous requirements instead of asking.
- Add abstractions, config knobs, and error handling nobody asked for.
- Touch unrelated files and leave large, hard-to-review diffs.
- Optimize before the code is correct.
- Agree with a bad plan rather than push back.
- Ship code they generated without re-reading it critically.

This skill is a short, loadable behavior contract that counters those defaults: state assumptions, keep it minimal, keep the diff surgical, define success criteria, review hard, and be honest.

## What's in here

| File | Purpose |
|---|---|
| `SKILL.md` | The skill: YAML frontmatter + 6 rules + a quick checklist |
| `README.md` | This file — what it is, install paths, usage examples |

The skill is intentionally small (well under 100 lines). It follows the "inline technique" shape: one file, no `references/`, no `scripts/`. Add those only if the rules grow into sub-cases worth loading on demand.

## Install

A skill is a **folder**, not a single file. Copy this repo's folder so its `name` matches the directory (`agent-coding-discipline`).

| Harness | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/agent-coding-discipline/` (or a plugin's `skills/`) |
| OpenCode | `~/.config/opencode/skills/agent-coding-discipline/` or `<project>/.opencode/skills/` |
| Other skill-aware agents | their `skills/` dir; check the harness docs |

Quick install:

```bash
git clone https://github.com/rajasekharponakala/agent-coding-discipline.git \
  ~/.config/opencode/skills/agent-coding-discipline
```

No package manager, no build step. If your harness has no skills directory, paste the body of `SKILL.md` into its rules file (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, a custom system prompt). Keep the frontmatter only if the harness reads it.

## How coding agents use it

At session start the harness reads each skill's `description`. When a request matches, the skill loads and its rules apply for that task. You can also invoke it explicitly:

> "Use the agent-coding-discipline skill for this task: add retry logic to the webhook handler."

Or name one rule directly:

> "Before you write anything, state your assumptions."
>
> "Review this diff against the quick checklist."
>
> "Is this over-engineered? Simplify if so."

### Example 1 — ambiguous request: ask, don't guess

**Request:** "Add caching to the API."

Without the skill, an agent often picks Redis + a TTL + an invalidation strategy silently. With rule 1:

> **Agent:** Two interpretations before I code:
> 1. In-process cache — fast, per-instance, lost on restart.
> 2. Shared Redis cache — consistent across instances, adds a dependency.
>
> Which do you want? Also: is stale data acceptable, and for how long? I'd start with option 1 — simplest thing that could work — unless you need cross-instance consistency.

No code written. Assumptions stated, options presented, simpler approach pushed. That is the skill working.

### Example 2 — simplicity first: reject speculative generality

**Request:** "Parse the uploaded CSV."

| Without | With rule 2 |
|---|---|
| `CsvParser` base class, `ParserFactory`, a config object for delimiter/encoding/quote char, custom exception hierarchy, plugin registry | `csv.DictReader(f)` in the one function that needs it |

Ask afterwards: "Is this over-engineered?" If yes, simplify before handing it back. No configurability for delimiters that never vary; no error handling for impossible states.

### Example 3 — surgical diffs

**Request:** "Fix the off-by-one in `paginate()`."

Without: reformats the file, renames a neighbour variable, "improves" a nearby comment, and adds a logging call. Diff: 40 lines across 3 files.

With rule 3: one expression changes, one regression test added, nothing else touched. Diff: 4 lines in 2 files. Dead code from the failed attempt is deleted before finishing.

### Example 4 — success criteria before steps (tests first)

**Request:** "Make `parse_date` handle ISO-8601 with timezone offsets."

With rule 4, the agent writes the observable exit condition first:

```python
assert parse_date("2026-12-03T10:30:00+05:30").isoformat() == "2026-12-03T10:30:00+05:30"
assert parse_date("2026-12-03T10:30:00Z").tzinfo is not None
```

Then the smallest correct implementation (even if naive), then optimization only while the assertions stay green. The loop has a visible exit: tests pass.

### Example 5 — honest push-back

**Request:** "Add a retry loop around every DB call with 10 attempts."

With rule 6:

> **Agent:** Pushing back: blanket retries on writes can duplicate side effects, and 10 attempts hides real failures and adds latency. Better: retry only the two idempotent read queries, 3 attempts with exponential backoff, and surface persistent failures. Want me to do that instead?

Disagreeing with the request is a feature, not a failure.

### Example 6 — review as a separate skill from generation

After implementing, rule 5 says re-read with fresh eyes (a new context or subagent if available) and walk the quick checklist:

- [ ] Assumptions stated?
- [ ] Simplest possible solution used?
- [ ] Only necessary changes made?
- [ ] Success criteria / tests defined and met?
- [ ] Dead code and unnecessary complexity removed?
- [ ] Subtle issues reviewed?

If the solution is bloated, restart rather than patching it six times.

## When to relax it

The skill's own note says so: trivial one-line changes (typo fixes, a version bump) don't need the full ceremony. The `description` also excludes prose-only and research-only tasks that produce no code. For anything that matters, follow it strictly.

## Trigger test

Prompts that should load the skill:

- "Refactor this module, and keep the diff small."
- "Before you code, state your assumptions."
- "Is this over-engineered?"
- "Review this patch — I think there's a subtle bug."
- "Add a feature flag to the checkout flow."

Prompts that should not:

- "Summarize this PDF." (no code)
- "Draft a launch email for the release." (prose only)
- "What's the weather in Hyderabad?" (no code)

Reading only the `description`, those predictions should hold. If yours don't, edit the description, not the body.

## Reviewing / contributing

Rules are deliberately opinionated. If you change any rule, bump `version` in the frontmatter and re-run the trigger test above.

License: MIT (declared in `SKILL.md` frontmatter).
