# Framework Reference

This operational reference is derived from the canonical repository document at [DesignInPractice.md](../../../../DesignInPractice.md). Consult the canonical document for the exact transcript and examples.

## Table of contents

- [Core stance](#core-stance)
- [Language and inquiry](#language-and-inquiry)
- [Top story](#top-story)
- [Description and diagnosis](#description-and-diagnosis)
- [Problem statement](#problem-statement)
- [Use cases](#use-cases)
- [Decision matrices](#decision-matrices)
- [Design and development readiness](#design-and-development-readiness)

## Core stance

- Measure design progress by increasing understanding of the world and the available opportunities.
- Write thoughts down to refine, share, resume, validate, and eventually document them.
- Treat the phases as a trajectory rather than a waterfall. Movement can be incremental and non-monotonic.
- Perform exploratory coding and experiments throughout when they answer questions; do not confuse exploratory code with building the final solution.
- Make backtracking explicit because design changes are cheapest before development.
- Treat ideas dispassionately: people generate ideas but are not their ideas. Discover rather than declare the truth.

## Language and inquiry

Choose precise, succinct words. Avoid nicknames that conceal evolving or fuzzy meanings. Look up definitions and word origins when they clarify the useful abstract meaning or composition of a contested term. When a term stops matching the current understanding, revise or abandon it.

Create a glossary when terms provide valuable shorthand or could be understood differently. Define each term once and use it consistently.

Use questions as visible design artifacts. Apply the Socratic method to examine assumptions and consistency dispassionately. Apply reflective inquiry repeatedly:

| | Understanding | Activity |
| --- | --- | --- |
| Status | What do you know? | Where are you at? |
| Agenda | What do you need to know? | Where are you going? |

## Top story

Maintain a structured top story:

1. **Title** — evolve from an initial symptom-oriented title to a problem-oriented title.
2. **Description** — summarize the situation and context.
3. **Problem Statement** — state the scoped unmet user objective and cause.
4. **Approach** — begin with the selected direction and add implementation detail during Design.

Design investigations may use separate stories or documents. Link their results into the top story so context can be reloaded.

## Description and diagnosis

A Description is one paragraph covering situation, context, symptoms, reports, observations, and requests. It must not declare the problem or accept problem-implying assertions as facts. Attribute uncertain claims.

Diagnosis unfolds possible problems:

- **Defects:** apply the scientific method to move from symptom to several possible problems to the likely problem. Rule out with logic before experimenting. If several remain, test the most likely or the hypothesis that divides the problem space most effectively. For an experiment, write the expected result interpretation first: “If this result were filled in, we would know X.” Conduct the experiment, apply conjecture logic, and repeat.
- **Feature requests:** treat the requested feature as an answer, not the problem. Determine what the user intends to accomplish and what prevents it.

## Problem statement

Write a succinct statement of unmet user objectives and causes. Exclude:

- symptoms and anecdotes;
- desires without an underlying objective;
- remedies, solutions, and feature requests; and
- stale assumptions contradicted by later evidence.

Refine the statement as understanding increases. It is the central artifact because an unfocused problem can produce a system that solves no problem.

## Use cases

During Direction, use `User intention/objective`, `How`, and `Notes` columns to list what users could accomplish if the problem were solved. Express intentions and objectives, not interaction recipes. Keep `How` blank.

During Design, fill `How` with the feature, API, interaction, or operational recipe that enables each intention. This separation prevents a preconceived interface from foreclosing better directions.

## Decision matrices

Use a shared, visible table when comparing directions or implementation approaches. Prefer a live-editing spreadsheet for group work and a Markdown table for repository-native documentation:

- Put the problem and decision at the top.
- Use columns for succinctly named and described approaches.
- Keep approach titles and succinct descriptions visible while navigating a large spreadsheet.
- Include the current approach or status quo first when modifying an existing system.
- Include approaches used by others and the team's initial ideas, then look for new synthesized approaches.
- Use rows for criteria salient to this problem. Sort by importance and ability to distinguish approaches.
- Use cells for concise descriptions of how an approach handles a criterion.
- Use a visible `?` wherever importance or information is unknown.

Common criteria include fitness for use cases, relevant qualities, cost, development effort, risk, compatibility, and complexity. Do not apply a generic exhaustive rowset.

Keep description separate from judgment. Use these unsaturated assessment markers in Markdown:

- ⬜ neutral or clear
- 🟨 challenge or negative
- 🟥 blocking or failing to address the problem
- 🟩 particularly desirable or better

Avoid numeric ranks, yes/no-only cells, questions as criteria, links as primary cell content, hidden comments, all-positive columns, and columns with no meaningful distinctions. Split early pros/cons into explicit criteria before deciding.

A useful matrix yields a clear decision, several approaches, explicit criteria, aligned descriptive aspects, visible subjective assessment, follow-up questions, and understandable benefits and tradeoffs. Its deeper purpose is to improve the approaches, not merely select an initial option. When the decision is consequential and timing permits, revisit the matrix after a period of background reflection before locking the direction.

## Design and development readiness

Direction selects strategy. Design selects tactics and creates the implementation plan. Use implementation matrices, diagrams, decisions, and completed use-case `How` entries to make the solution concrete.

Development is ready only when the team understands the problem, knows how to build the solution with few or no material unknowns, and has evidence-based confidence that it will work. The supporting material should keep work on track and allow others to join or resume it. For non-urgent consequential work, preserve a reflection interval instead of building the final solution on the day it is first conceived.
