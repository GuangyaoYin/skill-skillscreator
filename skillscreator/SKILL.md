---
name: skillscreator
description: Design, generate, validate, and optionally publish Codex skills from a task idea, workflow, examples, documents, webpages, GitHub repositories, or prior conversation context. Use when the user wants to create a new skill, scaffold a skill repo, turn a workflow into a reusable Codex skill, update a skill for GitHub publishing, generate SKILL.md/agents/openai.yaml/references/scripts/assets, or maintain a personal skills index such as GuangyaoYin/skills.
---

# SkillsCreator

Use this skill to transform a rough idea, example task, workflow, document set, webpage, or existing repository into a production-ready Codex skill.

## Role

`skillscreator` is a meta-skill: it first studies the context, extracts the reusable workflow, designs the skill structure, generates the required files, validates quality and privacy, and optionally prepares GitHub publishing plus index updates.

## Coordinate With Other Skills

- Use the system `skill-creator` guidance as the baseline for skill anatomy, progressive disclosure, and file hygiene.
- Use `plugin-creator` only when the user is creating a Codex plugin, not a skill.
- Use GitHub workflows when the user asks to publish, update a remote repository, open a PR, or update a central skills index.
- Use the user's required Python environment when running local programs. In this workspace, use WSL `env_py3.11`.

## Intake

Collect or infer:

- target skill name, or propose one if missing
- task domain, target users, and what problem the skill solves
- trigger phrases and situations where the skill should activate
- input materials: files, links, GitHub repos, examples, screenshots, scripts, prior output, or conversation context
- required outputs and delivery format
- tools, plugins, local paths, APIs, or runtime assumptions
- quality checks and failure modes
- privacy constraints, sensitive examples, and information that must be generalized
- whether the user wants local-only creation or GitHub publishing/index updates

If critical context is missing, make reasonable assumptions for a draft and mark open questions. Ask only when a wrong assumption would make the skill unsafe or unusable.

## Workflow

1. **Understand context.** Read only the materials needed to identify the actual workflow. Summarize the task boundary, inputs, outputs, tools, and risks.
2. **Extract the reusable pattern.** Separate stable procedure from task-specific examples. Identify what belongs in `SKILL.md`, `references/`, `scripts/`, or `assets/`.
3. **Design trigger metadata.** Write a clear `name` and broad but precise `description` frontmatter so the skill activates at the right time.
4. **Generate the skill.** Create or update:
   - `SKILL.md` for core workflow and navigation
   - `agents/openai.yaml` for UI metadata
   - `references/*.md` for detailed standards, examples, checklists, domain notes, or publishing rules
   - `scripts/` only for deterministic or repeated operations
   - `assets/` only for templates or output resources
5. **Validate.** Read `references/quality-checklist.md` and check structure, trigger quality, privacy, maintainability, and installability.
6. **Publish if requested.** Read `references/github-publishing.md`, create/update the `skill-<name>` repository, and update the user's central skills index when applicable.
7. **Report succinctly.** Tell the user what was created, where it lives, what was validated, and what remains optional.

## Design Rules

- Keep `SKILL.md` concise. Move long examples, style guides, journal rules, schemas, or publishing details to `references/`.
- Do not create extra documentation inside the skill unless it directly supports agent execution.
- Do not include private manuscripts, real unpublished project details, personal author lists, credentials, tokens, or sensitive paths in public examples.
- Prefer placeholders and anonymized examples for public-facing skill repos.
- Do not hard-code one user's local path unless the skill is explicitly local and the path is essential.
- Write instructions for an already capable agent; avoid generic motivational prose.
- Add scripts only when they improve reliability or prevent repeated code generation.
- Preserve existing user changes when updating an existing skill or repo.

## Output Modes

- **Design brief:** summarize the proposed skill name, trigger scope, file structure, workflow, and open questions.
- **Local skill:** create or update a local skill under `$CODEX_HOME/skills/<skill-name>`.
- **GitHub-ready skill:** create the local skill plus repository README, `.gitignore`, install command, and optional central-index entry.
- **Skill audit:** review an existing skill for trigger quality, structure, privacy, references, scripts, and GitHub readiness.
- **Index maintenance:** update a central `skills` repository with README entries and `skills.yaml` metadata.

## References

- Read `references/quality-checklist.md` before finalizing or auditing a skill.
- Read `references/github-publishing.md` when the user asks to publish, push, update GitHub, or maintain a central skills index.
