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

1. Look for `maintenance/` at the target plugin root, then at the target skill root. A new
   skill starts with its parent plugin's records. A standalone skill uses its own root. Read
   the current `policy.md` at each applicable level and consult relevant `history.md` entries
   for the reasons behind earlier decisions.
2. Compare the proposed audience, outcome, and responsibilities with the applicable purpose,
   priorities, and division of work. If written policy is missing, identify the basis available
   in the user's stated goal, plugin manifest, or existing skills. Label any inferred intent.
3. Before choosing a design or starting an edit, state the fit and the specific criterion that
   supports it in the brief or handoff. For a mismatch, name the conflict and propose an
   adjustment to the change or its placement. If resolving it requires a new policy direction,
   use the user's explicit decision or ask before implementing the conflicting part.

## Maintain design records

For an implementation handoff, include the relevant decision and where to record it. Keep a
shared priority or a decision about how skills divide the work at plugin scope. Keep a decision
specific to one skill at skill scope. Record each decision in one place.

If the decision needs a new `maintenance/` directory, give its path and purpose and obtain the
user's permission before creating it. Reuse permission already granted for that location. If
permission is pending or declined, continue the requested skill work without creating the directory.

Initialize both files from the agreed design and the change actually made.

- `policy.md` describes who the plugin or skill serves, what it should achieve, and what takes
  priority in a trade-off. Revise it when that direction changes.
- `history.md` preserves the reason for a decision. After implementation, append a short dated
  entry with the observation or feedback and what changed as a result. Skip routine edits that
  add no insight for a future maintainer.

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
