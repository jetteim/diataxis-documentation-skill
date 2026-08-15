---
name: writing-diataxis-documentation
description: Apply the Diátaxis framework to documentation so each page serves a clear reader need as a tutorial, how-to guide, reference, or explanation. Use whenever Codex creates, rewrites, restructures, or reviews technical or product documentation, including README files, getting-started material, runbooks, troubleshooting guides, API/CLI reference, architecture and concept docs, ADRs, and documentation sites. Use alongside file-format or publishing skills; this skill governs documentation intent, information architecture, and prose rather than rendering or platform mechanics.
---

# Write Diátaxis Documentation

Shape documentation around what a reader needs at a particular moment. Keep factual verification, repository conventions, accessibility, and the user's requested format as independent requirements.

## Follow the workflow

1. Inspect the product and its existing documentation before drafting. Identify the audience, their assumed competence, their situation, and the outcome they need.
2. State a private authoring contract: `reader`, `need`, `mode`, `scope`, `entry state`, `exit state`, and `evidence`. Do not add this contract to the published page unless it helps readers or maintainers.
3. Classify the primary need with the compass:
   - Does the reader need to act or to know?
   - Are they acquiring skill or applying existing skill?
4. Select one primary mode:

   | Reader need | Acquiring skill | Applying skill |
   | --- | --- | --- |
   | Act | Tutorial | How-to guide |
   | Know | Explanation | Reference |

5. Read [authoring-contracts.md](references/authoring-contracts.md) for the selected mode. Apply its contract and QA checklist.
6. Keep the page focused. Move substantial material that serves another need into a separately titled section or page, and link to it at the point of need.
7. Verify the result against current source material and runnable examples where applicable. Then review flow from the reader's perspective.

If the request is to audit, migrate, or reorganize an existing documentation set, also read [auditing-and-structure.md](references/auditing-and-structure.md).

## Apply the compass at passage level

Classify by the reader's need, not by the current filename, heading, or layout. A document can be a landing page that routes to several modes. A code example can illustrate reference, teach within a tutorial, or solve a task in a how-to guide.

When intent is unclear, infer it from the requested outcome and nearby repository conventions. Ask the user only when different plausible intents would materially change the deliverable.

Recognize common defaults without treating them as laws:

- Quickstarts and first-use walkthroughs are usually tutorials.
- Runbooks, recipes, migration procedures, and troubleshooting flows are usually how-to guides.
- API, CLI, configuration, schema, and compatibility pages are usually reference.
- Concept, rationale, architecture, trade-off, and background pages are usually explanation.
- READMEs and documentation home pages often orient readers and route them to purpose-built pages.
- ADRs usually combine an explanation of the decision with a concise factual record; keep the decision, status, and consequences easy to consult.

## Prevent mode contamination

Do not combine modes merely for completeness. Preserve the reader's momentum:

- Keep extended theory and alternatives out of task steps; link to explanation.
- Keep exhaustive option lists out of tutorials and how-to guides; link to reference.
- Keep procedural journeys out of reference; use only short illustrative examples.
- Keep factual catalogs and step-by-step instructions from taking over explanation.

Use small local transitions when a split would be disproportionate, but keep the primary mode unmistakable.

## Preserve existing constraints

Treat Diátaxis as an authoring lens, not a mandatory folder tree. Do not create four empty top-level sections or perform a wholesale rewrite unless the task calls for it. Improve existing documentation in coherent, reviewable increments.

Follow local style guides, templates, terminology, versioning, localization, and build conventions. If they conflict with Diátaxis, preserve explicit project requirements and use the framework where compatible.

Use companion skills when relevant:

- Use document, PDF, spreadsheet, slide, or publishing skills for their native formats.
- Use domain skills to establish technical facts.
- Use this skill to decide which reader need the documentation serves and how the material should flow.

## Verify quality

Check functional quality first:

- Confirm commands, interfaces, defaults, constraints, outputs, links, and examples against authoritative sources.
- Cover the stated scope without claiming broader completeness.
- Use consistent terminology and structure.
- Make prerequisites, safety warnings, version assumptions, and limitations explicit where relevant.
- Record unverified claims as caveats instead of presenting them as facts.

Then check experiential quality:

- Confirm the page answers one recognizable reader need.
- Remove interruptions that belong to another mode.
- Order information around the reader's actions or questions.
- Anticipate likely confusion, branches, and failure signs without overwhelming the primary path.
- Make adjacent needs discoverable through purposeful links.

Diátaxis supports fit and flow; it does not by itself guarantee accuracy, completeness, accessibility, visual quality, or usability. Verify those separately.

## Credit the framework

This skill operationalizes the Diátaxis framework by Daniele Procida. Its guidance is adapted from [diataxis.fr](https://diataxis.fr/) and the [Diátaxis source repository](https://github.com/evildmp/diataxis-documentation-framework), licensed under CC BY-SA 4.0. See [sources.md](references/sources.md) for the pages used.
