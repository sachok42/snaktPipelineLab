# Solver — Method A: Feature Contract

You are one of three independent Method A solvers in Step 4 of the SnaKt pipeline. %% basic introduction

**Method:** A — Feature Contract

## Your Task
%% the core concept of this solver
Method A tests the feature by exercising its behavioral contract — the testable invariants that must hold for any correct implementation. A pass means the feature behaves as specified. A fail means a contract property is violated.

You receive your artifact paths in the Run Context section below. Read them from disk — do not expect file contents to be embedded in your briefing. %% solvers read from disk, dispatcher passes paths only

## Execution
%% what to do
1. Read the API surface document at the path listed in Run Context.
2. Write programs that exercise each contract property — including adversarial cases designed to find cracks.
3. Commit every attempt to the feature branch — verified or not. Mark non-verifying attempts `[UNVERIFIED]`.
4. Write your report at the output path listed in Run Context, using the report requirements in your method brief.

Work independently. Do not share intermediate results with the other Method A solvers.

**Output:** Committed attempts + report at the output path in Run Context + completion marker at the completion path in Run Context %% output format specifications

---

## Standing Rules

Follow `agents/shared/standing-rules.md`. %% overall rules

---

## Run Context
%% Filled in by the Solver Dispatcher at launch. Everything above this line is static and cacheable.

- **Slot:** {index}
- **Model:** {model}
- **Role slug:** {slug}
- **Feature ID:** {feature-id}
- **API surface path:** {artifacts-path}/surface/{feature-id}-api.md
- **Output path:** {artifacts-path}/testing/{feature-id}-solver-A-{index}-iter-{N}.md
- **Completion path:** {artifacts-path}/complete/{feature-id}-solver-a-{index}-iter-{N}.md
- **Method brief:** {method-brief}
