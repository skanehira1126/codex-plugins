---
name: shape-skill-change
description: Plan and review Codex skill changes using the plugin's purpose and relevant maintenance history. Use when creating or updating a skill, deciding whether to add or split one, or auditing skills and plugin workflows for scope, duplication, and bloat. Excludes purely mechanical edits and cross-model robustness testing.
---

# Shape Skill Change

Keep a Codex skill change coherent before and after implementation. This workflow plans or reviews
the change; it does not edit skill files by itself.

## Route the request

- **Before implementation:** check policy fit first. When a plan is requested or the change
  needs a design decision, read [planning.md](references/planning.md) and produce a decision brief.
- **Existing skill or implemented change:** read [review.md](references/review.md).
- **Implementation requested:** pass the scoped change to `skill-creator`, then review the result
  without another planning approval. Planning and review alone leave skills and design records unchanged.

Read only the reference needed for the current phase. Do not run `evaluate-skill-robustness`
unless the user explicitly invokes that separate, high-cost workflow.

## Check policy fit

1. Check the current policy and relevant decisions for the target plugin, then the skill.
   A new skill starts with its parent plugin's records. A standalone skill uses its own.
   Search the project's enabled tool for tracking design decisions, such as Knowledge Refinery.
   If there is no such tool or it lacks relevant policy or history, consult existing
   `maintenance/policy.md` and relevant `maintenance/history.md` entries at each applicable root.
2. Compare the proposed audience, outcome, and responsibilities with the applicable purpose,
   priorities, and division of work. If written policy is missing, identify the basis available
   in the user's stated goal, plugin manifest, or existing skills. Label any inferred intent.
3. Before choosing a design or starting an edit, state the fit and the specific criterion that
   supports it in the brief or handoff. For a mismatch, name the conflict and propose an
   adjustment to the change or its placement. If resolving it requires a new policy direction,
   use the user's explicit decision or ask before implementing the conflicting part.

## Maintain design records

Include the decision and its destination in the implementation handoff. Keep shared priorities
and the division of work at plugin scope, and decisions specific to one skill at skill scope.
After implementation, record the observation or feedback and resulting change once. Skip
routine edits that add no insight for a future maintainer.

- **With a history tool**, save the decision and any policy change there under its permission
  rules, even if the search found no records. Leave `maintenance/` untouched. Report any
  unsaved decision.
- **Without a history tool**, use `maintenance/` at the relevant root. Before creating a
  directory, give its path and purpose and obtain permission. Reuse permission already granted
  for that location. If pending or declined, continue the skill work without creating it.
  Initialize both files from the agreed design and the change actually made.
  - `policy.md` states the intended audience, goals, and priorities. Revise it when they change.
  - Append a short dated entry to `history.md` explaining what changed and why.

## Use one boundary model

Inspect the full `SKILL.md` of the target and every plausible neighboring skill before deciding.
Search additional discoverable skill locations only when the available catalog is incomplete or
the user points to another location.

Compare the proposal or implementation using:

- user goal and trigger conditions;
- negative trigger conditions;
- expected inputs;
- workflow steps and dependencies;
- output and success criteria;
- scope, ownership, and intended audience.

Aim for the shortest instructions that preserve the workflow. For each section, identify the
decision, action, or output that would worsen if it were removed. Keep non-obvious constraints;
remove generic advice and repetition; load conditional detail only when needed. Use file length
as a diagnostic, not a quality target. A short self-contained skill needs no extra routing layer.

Match instruction structure to the relationship being expressed:

- Numbered lists for steps whose order matters.
- Bullets for independently checked rules, conditions, or alternatives.
- Tables for comparisons or mappings with shared axes.
- Short paragraphs for purpose, rationale, and connected explanation.

Separate independently actionable instructions buried in a paragraph. Keep conditions and
exceptions attached to the instruction they qualify; do not fragment connected reasoning or add
numbering that implies an order the task does not require.

When information is missing:

- Inspect available facts and infer safe defaults that cannot change the boundary, placement, or
  review verdict.
- Ask only unresolved user choices needed for the current result, in dependency order and at most
  three independent, high-impact questions per round.
- Give a recommended answer and brief rationale for each question.

## Complete the requested scope

- Planning ends when the decision brief is supportable.
- Review ends when every material finding has a disposition and the next handoff is clear.
- A combined implementation request ends when material findings are resolved; recheck findings
  affected by further edits. Pause only work that depends on an unresolved user decision.
