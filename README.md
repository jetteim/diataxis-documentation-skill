# Writing Diátaxis Documentation

An installable agent skill for creating, revising, auditing, and organizing documentation around the four reader needs identified by the [Diátaxis framework](https://diataxis.fr/): tutorials, how-to guides, reference, and explanation.

The skill is intentionally broad enough to accompany any documentation task. It controls authoring intent and information architecture while format-specific skills continue to handle Markdown, DOCX, PDF, Slides, publishing systems, and other delivery mechanics.

## Install the skill

Copy [`skill/writing-diataxis-documentation`](skill/writing-diataxis-documentation) into the skills directory used by your agent runtime. The platform workstation bootstrap installs it automatically for its managed Codex and Claude environments.

After installation, ask the agent to create or revise documentation normally. The skill's metadata allows implicit use for README files, tutorials, runbooks, troubleshooting guides, API/CLI reference, architecture and concept documents, ADRs, and documentation-site work.

## Package contents

- `SKILL.md` defines classification, authoring, separation, and verification workflow.
- `references/authoring-contracts.md` contains focused contracts and QA checks for each documentation mode.
- `references/auditing-and-structure.md` covers mixed-content audits and incremental migration.
- `references/sources.md` records the primary Diátaxis material used for the adaptation.

## Framework and license

Diátaxis is the work of Daniele Procida. This agent-oriented adaptation and the source framework are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); no endorsement is implied.
