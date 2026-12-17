# Public Data Research Workflow

A reusable Agent Skill for planning and running a public-data secondary research project: from literature scoping to candidate selection, data audit, evidence-chain analysis, review, and close-out.

## What it covers

- **S0 Direction scanning** — forward literature review, database-anchored reverse review, and open method transfer (with a transferable-paradigm card).
- **S1 Proposal freeze** — a one-page charter with question, data, evidence layers, methods, thresholds, deliverables, and stop rules.
- **S2 Data and audit** — provenance manifests, full-versus-partial download decisions, allele/version/coverage checks, and browser verification.
- **S3 Layered analysis** — evidence layers L0–L5; use an existing Skill first, or do a methods gap search in the literature when no Skill covers it.
- **S4 Review and judgement** — cross-checks, sensitivity analysis, evidence grading, and write-back.
- **S5 Close-out and archive** — report, writing, review, status, archive.

The Skill also defines stage gates, three working ledgers, and a short copy-paste handoff prompt for starting the next conversation.

## Contents

- `skills/public-data-research-workflow/SKILL.md` — entry point (routing, hard rules, workflow map)
- `skills/public-data-research-workflow/references/workflow.md` — full workflow rules
- `skills/public-data-research-workflow/references/templates.md` — cards, ledgers, checklists and the handoff prompt

## Install (DeepSeek Harness)

Copy the skill folder into the DSH skills directory:

```bash
cp -R skills/public-data-research-workflow ~/.dsh/skills/public-data-research-workflow
```

Then start a conversation and say: “按公开数据研究工作流，看下一步”.

## Install (Agent Skills CLI)

```bash
npx skills add GarrySuper/skills --skill public-data-research-workflow
```

This repository uses the common `skills/<skill-name>/SKILL.md` layout.

## License

MIT
