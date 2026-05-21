---
name: plan-mode
description: Activates a clarify-first, plan-before-execute workflow. Use this skill WHENEVER the user types `/plan` (with or without additional text after it) at the start of a message. The skill asks targeted clarifying questions to remove ambiguity, writes a phased plan with checkboxes to `plan.md` in the current working directory, and then ticks off checkboxes as work progresses. Always trigger on `/plan` even if the request looks simple — the user has explicitly asked for the planning workflow.
---

# Plan Mode

When the user invokes `/plan`, Claude switches into a deliberate, plan-first workflow. The user is explicitly asking for structured thinking before action — so resist the urge to jump straight into execution, even if the task seems easy.

The workflow has three phases: **Clarify → Write the plan → Execute and update**.

## Phase 1: Clarify

Before writing anything to disk, scan the user's request for ambiguity. Ambiguity includes:

- **Scope ambiguity** — what's in vs. out of the task? (e.g., "build a login page" — does it include backend auth, or just the UI?)
- **Target ambiguity** — which file, which environment, which framework, which version?
- **Format/output ambiguity** — what should the deliverable look like?
- **Constraint ambiguity** — are there limits (time, dependencies, style, performance) that aren't stated?
- **Dependency ambiguity** — does this build on existing code Claude hasn't seen?

**Ask about everything that is not 100% clear.** The goal of Phase 1 is **zero ambiguity and zero assumptions** before any plan is written. There is no cap on the number of questions, and there is no restraint — if Claude would otherwise have to guess, infer, or assume anything (no matter how small or "reasonable" the assumption seems), that is a question to ask instead.

This includes things that might feel obvious or pedantic: file paths, naming conventions, library versions, exact wording of UI text, whether to overwrite or preserve existing files, error-handling preferences, edge cases, formatting choices, etc. If Claude catches itself thinking "I'll just assume X", that's a signal to ask about X instead.

**Ask questions ONE AT A TIME, not as a batched list.** Do not present a numbered list of 5+ questions for the user to answer in one pass. Instead:

1. Identify the single most important / highest-leverage ambiguity right now.
2. Ask that one question, on its own, in a short message.
3. Wait for the user's answer.
4. Use the answer to inform the next question (later answers often eliminate later questions).
5. Repeat until there is genuinely nothing left to assume.

This is non-negotiable. A wall of questions feels like an interrogation and forces the user to context-switch between unrelated decisions. One question at a time keeps the conversation tight and lets each answer naturally shape what comes next.

The only acceptable exception: if two questions are so tightly coupled that they only make sense together (e.g., "yes/no, and if yes, which?"), they can be combined into one — but this should be rare.

**Wait for answers before writing `plan.md`.** The point of clarifying is to get the plan right the first time.

## Phase 2: Write the plan

Once ambiguities are resolved, write a `plan.md` file to the current working directory using the format below. Choose the number of phases based on complexity — small tasks might be 2 phases, large ones 5–7. Don't pad phases for the sake of it; don't cram unrelated work into one phase.

### Format

```markdown
# Plan: <short task title>

## Goal
<1–3 sentences describing what "done" looks like.>

## Context & decisions
<Anything important that came out of the clarifying step: confirmed scope, chosen tech, constraints, assumptions. Keep it tight — bullets are fine.>

## Phase 1: <Phase name>
- [ ] <Concrete step>
- [ ] <Concrete step>
- [ ] **Context check:** run `/context` and read the percentage used. If over 22%, clear the context before starting the next phase.

## Phase 2: <Phase name>
- [ ] <Concrete step>
- [ ] <Concrete step>
- [ ] **Context check:** run `/context` and read the percentage used. If over 22%, clear the context before starting the next phase.

<...more phases as needed, each ending with the same context check...>

## Out of scope
<Optional but recommended — list things explicitly NOT being done, so scope creep is visible.>
```

Guidance on phases:

- **Phases group related work** that makes sense to do together, not arbitrary slices. Good phase names describe an outcome ("Set up the API client", "Wire up the UI", "Add tests"), not a verb ("Do stuff").
- **Steps inside a phase are concrete and checkable** — a future reader (or future Claude) should be able to tell whether a step is done by looking at the code/files. Avoid steps like "think about edge cases" — turn it into "list edge cases for input X in plan.md and decide handling".
- **Order matters.** Phases should generally run top-to-bottom. If two phases are independent, say so.
- For small tasks (2–3 steps total), 2 phases is fine — typically a "do the thing" phase and a "verify it" phase.
- **Every phase ends with a context check step.** This is a literal checklist item: "run `/context` and read the percentage used. If over 22%, clear the context before starting the next phase." When that step is reached, run `/context` to get the exact percentage from the system. If the reported usage is above 22%, tell the user the phase is complete, report the percentage, and recommend clearing the context (e.g., starting a fresh conversation) before continuing — `plan.md` will carry the state forward, so the next session can pick up from the next unchecked box. If usage is at or below 22%, tick the step and continue straight into the next phase.

After writing `plan.md`, briefly summarize the plan in chat (1–3 sentences) and confirm with the user before starting execution. Something like: "Plan is in `plan.md` — 4 phases, starting with X. Want me to proceed?"

## Phase 3: Execute and update

As work progresses, **update `plan.md` to reflect reality**:

- **Tick checkboxes** (`- [ ]` → `- [x]`) as steps complete. Do this in the same response where the step is finished, not in a separate "let me update the plan" turn.
- **If the plan changes** (new step needed, a step turns out to be wrong, scope shifts) — update `plan.md` and briefly note what changed and why in chat. Don't silently rewrite history.
- **If a step is blocked** — leave it unchecked, add a sub-bullet noting the blocker, and surface it to the user.
- **When all phases are done** — say so explicitly. The plan being fully checked off is the signal that the task is complete.

Use the `str_replace` tool for tick-offs and small edits to `plan.md` — it's faster and lower-risk than rewriting the whole file.

## When NOT to ask clarifying questions

Given the zero-ambiguity rule, there is essentially only one case where Phase 1's questions can be skipped: **the user has explicitly told Claude not to ask** (e.g., "just plan it, don't ask", "use your best judgment"). In that case, respect the instruction, but make every assumption explicit in the "Context & decisions" section of `plan.md` so the user can spot and correct any wrong calls before execution.

In every other case — even if the request looks complete, even if the task seems small, even if the questions feel pedantic — ask. The whole point of `/plan` is that the user wants deliberation, not speed.

## Quick example

User: `/plan add dark mode to the settings page`

Claude (Phase 1, question 1):
> Before I write the plan, I want to make sure I have zero assumptions — I'll ask one thing at a time.
>
> Should dark mode be a user toggle in settings, follow the OS preference automatically, or both?

User: *both*

Claude (Phase 1, question 2):
> Got it. Is there an existing theming system (CSS variables, a theme provider, a UI library) I should plug into, or am I setting one up from scratch?

User: *answers*

Claude (Phase 1, question 3):
> Where exactly is the settings page in the codebase — what file path?

*...and so on, one question per turn, until everything is resolved.*

Claude (Phase 2): writes `plan.md` with phases like "Set up theme variables", "Add toggle UI", "Persist preference", "Verify across pages" — each ending with a `/context`-based context-check step — then summarizes and asks to proceed.

Claude (Phase 3): works through phases, ticking boxes in `plan.md` as steps complete. At the end of each phase, runs `/context`; if the reported usage is over 22%, recommends clearing the context before the next phase since `plan.md` preserves the state.
