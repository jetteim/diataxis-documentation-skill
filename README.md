# Writing Diátaxis Documentation

An installable, dialogue-first agent skill for creating, revising, auditing, and organizing documentation around the four reader needs identified by the [Diátaxis framework](https://diataxis.fr/): tutorials, how-to guides, reference, and explanation.

The skill is intentionally broad enough to accompany any documentation task. Its core instructions and references are agent-agnostic: they assume no vendor-specific tools, paths, models, or interaction APIs. It controls authoring intent and information architecture while format-specific skills continue to handle Markdown, DOCX, PDF, Slides, publishing systems, and other delivery mechanics.

## Install the skill

Copy [`skill/writing-diataxis-documentation`](skill/writing-diataxis-documentation) into the skills directory used by any Agent Skills-compatible runtime. The optional `agents/openai.yaml` file supplies OpenAI adapter metadata without changing the portable workflow. The platform workstation bootstrap projects the same bundle into its managed Codex and Claude environments.

After installation, ask the agent to create or revise documentation normally—even with a vague prompt such as “write a doc on that thing.” In a Superpowers-style conversation, the skill first inspects what is already known, asks one question at a time, compares content approaches, and seeks progressive approval of the outline before drafting. It then guides section-level input, evidence review, self-review, and final user approval. Its metadata allows implicit use for README files, tutorials, runbooks, troubleshooting guides, API/CLI reference, architecture and concept documents, ADRs, and documentation-site work.

## Package contents

- `SKILL.md` defines classification, authoring, separation, and verification workflow.
- `references/dialogue-workflow.md` defines conversational states, mode-specific section prompts, and stop conditions.
- `references/authoring-contracts.md` contains focused contracts and QA checks for each documentation mode.
- `references/auditing-and-structure.md` covers mixed-content audits and incremental migration.
- `references/sources.md` records the primary Diátaxis material used for the adaptation.

## Framework and license

Diátaxis is the work of Daniele Procida. This agent-oriented adaptation and the source framework are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); no endorsement is implied.
