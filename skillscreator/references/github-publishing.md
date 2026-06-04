# GitHub Publishing Guide

Use this when the user asks to publish a skill, update GitHub, or maintain a central skills index.

## Repository Convention

- Default repository name: `skill-<skill-name>`.
- Default branch: `main`.
- Recommended structure for a single-skill repo:

```text
skill-name/
├── SKILL.md
├── agents/openai.yaml
└── references/
README.md
README.en.md        # optional, useful for public bilingual repos
.gitignore
```

- If the skill is intentionally stored at repo root, set install path to `.`.
- If the skill is stored in a subdirectory, set install path to that subdirectory.

## README Content

For public repos, include:

- one-sentence purpose
- main capabilities
- installation command
- one English usage prompt and optionally one Chinese prompt
- file list
- notes about privacy, local dependencies, or official guideline verification

Keep README examples anonymized.

## Install Command

Use:

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo OWNER/REPO \
  --path SKILL_PATH
```

## Central Skills Index

When maintaining a central index such as `GuangyaoYin/skills`, update:

- `README.md` skill table and install command
- `README.en.md` skill table when present
- `skills.yaml` machine-readable entry

Suggested `skills.yaml` fields:

```yaml
skills:
  - name: skill-name
    repository: OWNER/skill-skill-name
    url: https://github.com/OWNER/skill-skill-name
    path: skill-name
    language: zh-CN,en
    category: category-name
    description: Short functional description.
    install: python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo OWNER/skill-skill-name --path skill-name
```

## Publish Checks

- Inspect `git status -sb` and avoid staging unrelated changes.
- Commit with a concise message.
- Push and verify the remote branch.
- Confirm GitHub files are accessible.
- Report repository URL, install command, and any validation limits.
