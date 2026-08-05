---
name: design-in-practice
description: Apply Rich Hickey's Design in Practice framework to non-trivial software, product, system, API, architecture, feature, or defect decisions. Use when an agent must turn an ambiguous situation or requested feature into a precise problem statement, diagnose causes, capture user intentions, compare strategic or implementation approaches, produce auditable design artifacts, or decide whether work is ready for development. Do not use for trivial mechanical edits whose problem and design are already settled.
---

# Design in Practice

## Purpose

Increase shared understanding before and during implementation. Produce concise artifacts that expose evidence, assumptions, questions, alternatives, tradeoffs, decisions, and reasons.

Treat design as non-linear. Code and run experiments whenever they answer a design question. Backtrack explicitly when evidence changes an earlier conclusion.

## Prepare

1. Inspect the request, repository, existing design artifacts, evidence, and constraints.
2. Read [references/framework.md](references/framework.md) before applying the workflow.
3. Determine the current phase from the available evidence. Resume there; do not restart completed reasoning without cause.
4. Choose artifacts proportional to the decision. Copy only the useful templates from `assets/`.
5. Read the canonical [DesignInPractice.md](../../../DesignInPractice.md) when exact source wording, examples, or framework interpretation matters.

At the start and whenever the phase changes, state:

- What do you know?
- What do you need to know?
- Where are you at?
- Where are you going?

## Work Through the Phases

### 1. Describe the situation

- Record observations, reports, requests, and context without declaring the problem or solution.
- Attribute unverified assertions: write “X reports Y,” not “Y is true.”
- Produce or update the one-paragraph `Description` in the top story.

### 2. Diagnose possible problems

- Separate symptoms from possible causes and list more than one plausible hypothesis.
- For defects, apply the scientific method: use logic to rule out hypotheses, then design experiments with result templates written before execution.
- For feature requests, recover the user's intention and the obstruction. Reject “we do not have feature X” as a problem statement.
- Record evidence, hypotheses, experiment results, and unanswered questions.

### 3. Delimit the problem

- Choose the problem and scope to address now.
- Write a succinct problem statement containing unmet user objectives and causes.
- Exclude symptoms, anecdotes, desires, remedies, solutions, and feature names presented as solutions.
- Update the problem-focused title and keep the statement open to refinement.

### 4. Choose a direction

- Proceed from a supported problem statement and scope. If material evidence is missing but the user asks to explore Direction, label the work provisional and state the assumptions, risks, and evidence still needed; do not claim the phase is complete.
- Enumerate user intentions in a use-case table with `User intention/objective`, `How`, and `Notes` columns. Leave `How` blank.
- Compare multiple strategic approaches in a decision matrix, including the status quo when modifying an existing system.
- Derive criteria from the problem, use cases, costs, risks, compatibility, complexity, and other salient constraints.
- Describe each approach per criterion before applying subjective assessment.
- Synthesize new approaches when contrasts expose a better option; do not merely shop among initial ideas.
- For consequential decisions, allow time for background reflection before locking the direction when timing permits.
- Select a direction, record why, adjust scope if needed, and populate the top story's `Approach` section with the high-level strategy.

### 5. Design the implementation

- Compare implementation approaches with one or more decision matrices.
- Create diagrams when architecture, flows, relationships, representations, layouts, or UI are clearer visually.
- Record implementation decisions and their reasons.
- Fill the use-case `How` column with the way users will accomplish each intention.
- Add implementation detail to `Approach`.
- Backtrack to an earlier phase when implementation work exposes a mistaken problem, scope, use case, or direction.

### 6. Develop when ready

Enter development only when the evidence shows:

- why the work is being done—the problem being solved;
- how to make it—few or no material unknowns remain; and
- why the proposed solution is expected to work.

If the user requested implementation, build and verify it while keeping the design artifacts current. Otherwise, hand off the design package.

For non-urgent consequential work, do not build the final solution on the same day it is first conceived when a reflection interval is practical.

### Decide at any time

Explicitly decide to proceed, stop, defer, gather evidence, narrow scope, or abandon an approach. Record the decision and why.

## Keep the Work Auditable

- Maintain one top story with `Title`, `Description`, `Problem Statement`, and `Approach`.
- Create a glossary when specialized terms carry important or disputed meanings. Use terms uniformly and revise them when thinking changes.
- Keep questions visible where they arise. Mark unknown or uncertain matrix entries with `?`; do not hide them in comments.
- Keep descriptive matrix text factual. Encode subjective judgment separately with the matrix assessment markers.
- Record rejected approaches and clear benefits and tradeoffs, not only the winner.
- Link supporting diagnosis, experiments, matrices, diagrams, and implementation evidence from the top story.
- Measure progress by increased understanding and justified decisions, not by artifact count or completion of a checklist.

## Use the Assets

- Copy [assets/design-story.md](assets/design-story.md) for the primary design record.
- Copy [assets/use-cases.md](assets/use-cases.md) during Direction and fill `How` during Design.
- Copy [assets/decision-matrix.md](assets/decision-matrix.md) for strategy and implementation decisions.
- Copy [assets/experiment.md](assets/experiment.md) when diagnosis needs an experiment.

Adapt filenames and rowsets to the problem. Do not preserve irrelevant placeholder rows.

## Audit Before Handoff

Confirm that:

- observations, hypotheses, problems, and solutions are distinct;
- the problem statement is user-centered, causal, scoped, and solution-free;
- use cases express intentions rather than UI or implementation recipes before Design;
- approaches are meaningfully distinct and evaluated against the same salient criteria;
- matrix cells contain descriptive aspects rather than numeric ranks or unsupported yes/no claims;
- unknowns, evidence, decisions, benefits, tradeoffs, and backtracking are visible;
- the selected approach traces back to the problem and use cases; and
- by the end of Direction, the top story visibly contains `Title`, `Description`, `Problem Statement`, and `Approach`; and
- any claim of development readiness is supported by the actual artifacts and evidence.
