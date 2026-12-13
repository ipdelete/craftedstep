# CRAFTED STEP

CRAFTED STEP is a framework for writing prompts for AI assistants, autonomous agents, and agentic workflows. **CRAFTED** defines the assignment. **STEP** defines how the agent can carry it out and verify the result. The [`crafted-step` skill](.agents/skills/crafted-step/SKILL.md) turns a task brief or rough prompt into a standalone prompt you can hand to the intended agent.

## The framework

| CRAFTED | What to define |
| --- | --- |
| **C — Context** | The situation, relevant resources, stakeholders, and assumptions. |
| **R — Role** | The agent’s expertise, responsibilities, and decision authority. |
| **A — Aim** | The objective, desired outcome, and non-goals. |
| **F — Format** | The deliverables, structure, and destination. |
| **T — Tone** | The audience, language, and level of detail. |
| **E — Examples** | Sample inputs, expected outputs, and patterns to follow or avoid. |
| **D — Directives** | Requirements, constraints, and options. |

| STEP | What to define |
| --- | --- |
| **S — Safety Net** | How to handle missing information, failures, retries, and escalation. |
| **T — Tools** | Available resources, authorized actions, and limits. |
| **E — Evaluation** | Acceptance criteria, validation methods, and evidence of completion. |
| **P — Process** | The workflow and any decisions that must be made before proceeding. |

Use **MUST** for requirements, **MUST NOT** for prohibitions, **SHOULD** for defaults that allow justified exceptions, and **MAY** for options. Define the outcome before prescribing steps, give the agent room to choose within its permissions, and make uncertainty explicit. Use only the sections that help with the task.

For delegated work, a completion report can capture the outcome, deliverables, validation evidence, assumptions and decisions, deviations, and unresolved issues.

## Install in Codex

To use the skill in this repository, clone it and open the cloned directory in Codex.

```sh
git clone https://github.com/ipdelete/craftedstep.git
cd craftedstep
```

Codex discovers the skill in `.agents/skills/crafted-step/`. To use it across your projects, run the following from the cloned directory. For a single project, use that project’s `.agents/skills/` directory as the destination instead. [OpenAI’s skill discovery guide](https://learn.chatgpt.com/docs/build-skills)

```sh
mkdir -p "$HOME/.agents/skills"
cp -R .agents/skills/crafted-step "$HOME/.agents/skills/"
```

## Use the skill

Start a Codex conversation in a workspace where the skill is installed. Type `$crafted-step` followed by your task brief or the prompt you want revised. Include any known deliverables, constraints, and checks. The skill drafts the prompt. Ask separately if you also want Codex to execute it.

## Worked example

The brief gives the audience, source material, and publication boundary. The generated prompt adds rules for conflicting information and checks for traceability.

**Input to Codex**

```text
$crafted-step Draft a prompt for an agent to turn pasted product
changelog entries into customer-facing release notes. Keep the notes
under 200 words, group changes by type, and keep the draft in chat.
```

**Example generated prompt**

```text
CRAFTED — Specification

Context
The input is a set of product changelog entries pasted into this chat.

Role
Act as a product documentation editor. You may group and rephrase
entries for customers.

Aim
Draft release notes that help customers understand what changed and
how it affects them.

Format
Return Markdown release notes in chat, totaling fewer than 200 words
including headings. Use Added, Improved, and Fixed for nonempty groups.
Follow the draft with a separate completion report.

Tone
Write for customers. Use plain language and preserve product names.

Examples
If the input says “Fixed CSV export timing out on large reports,”
write “Fixed an issue that caused large CSV exports to time out.”

Directives
MUST ground each release note in the supplied entries.
MUST NOT infer dates, rollout status, or customer impact.
SHOULD combine duplicates when they describe the same change.

STEP — Execution

Safety Net
If no entries are supplied, ask for them before drafting. If entries
conflict, omit the disputed claim and flag it in the completion report.

Tools
Use the supplied changelog text. Draft and report in chat. Do not
publish the notes or edit repository files.

Evaluation
Verify that each bullet maps to a supplied entry, each group contains
at least one bullet, and the draft including headings is under 200 words.

Process
Identify customer-facing changes, group them, write the draft, and
check it against the source entries and word limit before delivering it.

Completion report
State whether the draft is complete. Report the word count, source
entries covered, and any omissions, assumptions, or unresolved conflicts.
```

## AI software factory prompts

These copy-ready prompts follow one feature through three phases. They assume an existing application checkout and a maintainer who approves the design before implementation. Run each prompt in the application checkout so the next phase can read its handoff.

1. [Spike](examples/spike.md) investigates filtered CSV export and writes `spike-report.md`.
2. [Design](examples/design.md) uses the spike evidence to write `design.md` with acceptance criteria for maintainer approval.
3. [Implement](examples/implement.md) uses the approved design to produce a local patch and report verification against each criterion.

## Triangulated prompting

The [`triangulated-prompting` skill](.agents/skills/triangulated-prompting/SKILL.md) creates prompts for exploring the intersection of three references. Give each reference a distinct role, then specify how the three principles interact in the result. The same approach can guide an image, a product concept, or a design proposal.

Codex discovers the skill when you open this checkout. To use it across projects, run the following from the checkout.

```sh
mkdir -p "$HOME/.agents/skills"
cp -R .agents/skills/triangulated-prompting "$HOME/.agents/skills/"
```

Type `$triangulated-prompting` in Codex and describe the subject, three references, intended audience or effect, and desired output. If you want variations, ask for one version led by each reference. Any percentages you provide serve as relative art direction.

### Worked example

**Input to Codex**

```text
$triangulated-prompting Draft an image prompt for a public library
wayfinding sign. Combine Swiss typography, scientific instrumentation,
and Japanese minimalism. It should help first-time visitors orient
themselves quickly in a bright lobby.
```

**Example generated prompt**

```text
Create a front-facing concept rendering of a public library wayfinding
sign in a bright lobby. Use the typographic grid of Swiss graphic
design to align destination names and arrows. Borrow the clear scale
and consistent marks of scientific instruments to show walking distance.
Use generous empty space, informed by Japanese minimalism, to isolate
the routes at each decision point.

Align each destination, arrow, and distance mark on one reading line.
Keep the scale visible beside the route it measures, with blank space
between routes so visitors can scan a heading and estimate the walk in
one glance. Show three destinations: Returns, Reading Room, and Lift.
Avoid decorative gauge dials, grid lines, and ornamental motifs.

Render a matte sign under soft daylight at eye level. Keep all labels
and arrows legible and make the route hierarchy clear at a glance.
```

The three references shape one reading line. The grid aligns it, the distance marks add useful information, and the spacing keeps each route visually distinct.
