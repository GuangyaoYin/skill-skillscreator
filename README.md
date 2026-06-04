# SkillsCreator Skill

`skillscreator` is a Codex meta-skill for turning rough task ideas, examples, workflows, documents, webpages, GitHub repositories, or prior conversation context into production-ready Codex skills.

It first studies the context, extracts the reusable workflow, designs the skill structure, generates the required files, validates quality and privacy, and can optionally prepare GitHub publishing plus central-index updates.

## What It Does

- Turns vague workflow ideas into concrete skill designs.
- Generates `SKILL.md`, `agents/openai.yaml`, and optional `references/`, `scripts/`, or `assets/`.
- Checks trigger metadata, structure, workflow quality, privacy, and maintainability.
- Prepares GitHub-ready skill repositories using the `skill-<name>` convention.
- Helps update a central skills index such as `GuangyaoYin/skills`.

## Installation

Install this skill into Codex from this repository:

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo GuangyaoYin/skill-skillscreator \
  --path skillscreator
```

After installation, restart Codex so the new skill is loaded.

## Usage

```text
Use $skillscreator to study this workflow and generate a validated Codex skill.
```

Chinese example:

```text
使用 skillscreator，把这个工作流整理成一个可复用、可上架 GitHub 的 Codex skill。
```

## Files

- `skillscreator/SKILL.md`: main workflow and triggering instructions.
- `skillscreator/agents/openai.yaml`: Codex UI metadata.
- `skillscreator/references/quality-checklist.md`: skill validation checklist.
- `skillscreator/references/github-publishing.md`: GitHub publishing and central-index guide.

## Notes

This skill is designed for skill creation and maintenance. It does not replace the built-in `skill-creator` guidance; it packages that guidance into a more opinionated workflow for context absorption, skill generation, validation, GitHub publishing, and personal skill-index maintenance.
