# SkillsCreator Skill

`skillscreator` helps turn task ideas, examples, workflows, documents, webpages, existing repositories, or prior conversations into reusable Codex skills.

It is especially useful when you want an agent to understand the context first, extract the stable workflow, generate a clean skill structure, validate the result, and optionally publish it to GitHub.

## Install

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo GuangyaoYin/skill-skillscreator \
  --path skillscreator
```

Restart Codex after installation.

## Example Prompt

```text
Use $skillscreator to turn this workflow into a GitHub-ready Codex skill.
```
