---
name: crafted-step
description: Draft or revise prompts for AI assistants, autonomous agents, and agentic workflows using the CRAFTED STEP framework. Use when the user wants a task brief, rough prompt, or workflow turned into a copy-ready prompt.
---

# CRAFTED STEP

Turn the user's brief into a prompt for the intended agent. Define the assignment with CRAFTED, then specify execution and verification with STEP. Deliver the prompt as the artifact. Carry out the underlying assignment only if the user also asks for execution.

## Draft the prompt

1. Extract the objective, deliverables, constraints, and permissions from the brief and relevant supplied material. When revising a prompt, preserve its intent and existing requirements unless the user requests changes.
2. Resolve consequential ambiguities from available context. Ask a focused question if a missing answer would materially change the objective, deliverable, or authorization. For reusable prompts, use named placeholders for values the caller supplies. State any working assumptions that affect execution.
3. Use the following sections in order. Omit fields or sections that add no value. Use the full structure when the user requests a complete template.
4. Review the assembled prompt for contradictory instructions, invented facts, unsupported tool access, and acceptance criteria that lack a way to verify them. Return a standalone, copy-ready prompt in the requested format.

## CRAFTED — Specification

| Section | What to specify |
| --- | --- |
| **C — Context** | Background, current state, environment, relevant resources, stakeholders, and known assumptions. |
| **R — Role** | Agent role, domain expertise, responsibilities, and decision-making authority. |
| **A — Aim** | Primary and secondary objectives, desired outcome, and non-goals. |
| **F — Format** | Deliverables, output format, required structure, and destination. |
| **T — Tone** | Audience, tone, level of detail, and terminology. |
| **E — Examples** | Representative inputs and expected outputs, preferred patterns, and anti-patterns. Label illustrative examples when needed. |
| **D — Directives** | Requirements, prohibitions, defaults, and optional actions. Use **MUST** for requirements, **MUST NOT** for prohibitions, **SHOULD** for defaults with room for justified exceptions, and **MAY** for options. |

## STEP — Execution

| Section | What to specify |
| --- | --- |
| **S — Safety Net** | Handling for missing information, ambiguity, and failures. Include retry limits, escalation criteria, stop conditions, and recovery steps where relevant. |
| **T — Tools** | Available capabilities, authorized and prohibited actions, resource limits, and tool requirements. Mentioning a tool does not grant permission to use it. |
| **E — Evaluation** | Observable acceptance criteria, validation methods, quality thresholds, required evidence, and definition of done. Tie each important criterion to a check or evidence source. |
| **P — Process** | Tailor the sequence and decision gates to the task. The default sequence is to understand the objective, identify assumptions and gaps, plan, execute within directives, validate, correct deficiencies within authorized boundaries, and deliver the result with evidence. |

## Completion report

For prompts that delegate execution, scale the report to the task. Ask for the outcome, deliverables, validation results and supporting evidence, assumptions and decisions, deviations from requirements, and unresolved issues. Have the agent identify checks it could not perform.

## Design principles

- **Declarative first.** Establish what must be delivered before prescribing the procedure.
- **Bounded autonomy.** Let the agent choose its methods within explicit limits.
- **Evidence over assertion.** Ground claims of completion in observable results.
- **Explicit uncertainty.** Surface assumptions, ambiguity, and unresolved issues.
- **Proportional complexity.** Include only the structure the assignment needs.
