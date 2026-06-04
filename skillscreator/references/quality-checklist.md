# Skill Quality Checklist

Use this checklist before finalizing a new or updated skill.

## Structure

- `SKILL.md` exists and has YAML frontmatter with `name` and `description`.
- The `description` names both the task and the triggering situations.
- `SKILL.md` contains core workflow, guardrails, output modes, and reference navigation.
- Detailed or lengthy material is in directly linked `references/*.md` files.
- `agents/openai.yaml` exists and matches the skill's actual purpose.
- `scripts/` and `assets/` are present only when they directly support execution.

## Trigger Quality

- The skill can be triggered by natural user requests, not only by exact skill name.
- The description includes important synonyms, file types, domains, and bilingual terms when useful.
- The description is not so broad that it steals unrelated tasks.

## Workflow Quality

- The workflow begins by understanding context and inputs.
- Steps are concrete enough to guide behavior but leave room for judgment.
- Validation is explicit and tied to the skill's outputs.
- The skill states when to ask the user versus when to proceed with assumptions.

## Privacy And Safety

- Public examples are anonymized.
- No credentials, tokens, private repo URLs, unpublished manuscript details, or personal sensitive data are included.
- The skill says not to fabricate citations, results, line numbers, external requirements, or source facts when relevant.
- Local-only paths are either avoided or clearly labeled as local assumptions.

## Maintainability

- The skill is not padded with README-like installation prose inside `SKILL.md`.
- References are one level deep from `SKILL.md`.
- File names are stable and descriptive.
- Existing user changes are preserved when updating an existing skill.

## Final Checks

- Run a text scan for old names, private terms, and placeholder mistakes.
- Validate that all referenced files exist.
- If publishing, confirm the install command uses the correct repo and path.
