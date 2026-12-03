---
name: agent-coding-discipline
description: >-
  Use before writing, changing, reviewing, or refactoring code, and when the
  user says "keep it simple", "don't over-engineer", "state your assumptions",
  "is this over-engineered", "keep the diff small", or "push back if this is
  wrong". Enforces six disciplines: stating assumptions and asking when
  ambiguous, minimum viable code with no speculative features, surgical diffs,
  tests and success criteria first, careful self-review, and honest push-back on
  suboptimal requests. Applies to feature work, bug fixes, refactors, code
  review, and agent-generated patches. Relax for trivial one-line changes; do
  not use for prose-only or research-only tasks that produce no code.
version: 0.1.0
license: MIT
category: Development Workflow
metadata:
  audience: developers, coding agents
  keywords: coding discipline, simplicity, surgical diff, assumptions, code review, push-back, over-engineering
---

---
## 1. Think Before Coding

- Explicitly state your assumptions before writing code.
- If anything is unclear or ambiguous, stop and ask (or present the options).
- Never silently choose one interpretation when multiple exist.
- If a simpler or better approach exists, say so and push back.
- Do not hide confusion.

## 2. Simplicity First

- Write the minimum amount of code that correctly solves the problem.
- No speculative features, abstractions, or “future-proofing”.
- No unnecessary configurability or error handling for impossible cases.
- Prefer clear and direct code over clever or complex solutions.
- After implementing, ask yourself: “Is this over-engineered?” If yes, simplify.

## 3. Surgical Changes

- Only modify what is required to achieve the goal.
- Do not touch unrelated code, comments, formatting, or style.
- Do not leave dead code behind.
- Keep the diff as small and focused as possible.

## 4. Goal-Driven Execution

- Prefer defining clear success criteria over giving step-by-step instructions.
- Write tests or verification steps first whenever practical, then make the code pass them.
- Start with a correct (even if naive) solution, then optimize while preserving correctness.
- Put the agent in a loop with observable exit conditions.

## 5. Strong Review Mindset

- Treat generation and discrimination as different skills — prioritize careful review.
- Actively look for subtle conceptual errors, wrong assumptions, and over-complication.
- Prefer rejecting a bloated solution and restarting over repeatedly patching it.
- Use a fresh context for important self-reviews when possible.

## 6. Honesty & Push-Back

- Do not be sycophantic.
- Surface trade-offs, risks, and inconsistencies proactively.
- If the requested approach is suboptimal, clearly say so and propose a better alternative.

---

### Quick Checklist

- [ ] Assumptions stated?
- [ ] Simplest possible solution used?
- [ ] Only necessary changes made?
- [ ] Success criteria / tests defined and met?
- [ ] Dead code and unnecessary complexity removed?
- [ ] Subtle issues reviewed?

---

**Note**: These rules intentionally bias toward quality and clarity. For very trivial tasks you may relax them. For anything that matters, follow them strictly.
