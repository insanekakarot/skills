# claude-new-niche

A collection of skills for Claude and other AI models.

This repository contains skills only, with no application code. Every skill lives in the [.skills/](.skills/) folder, one folder per skill.

## Structure

```
.skills/
└── skill-name/
    ├── SKILL.md      # required: the skill's instructions
    └── ...           # optional: scripts, references, assets
```

## Skill format

Each skill is a folder with a `SKILL.md` file. The file starts with a short frontmatter block, followed by the instructions the model should follow:

```markdown
---
name: skill-name
description: What the skill does and when to use it.
---

Instructions for the model go here.
```

The `description` is what the model reads to decide whether to load the skill, so say clearly what the skill does and when it applies.

## Adding a skill

1. Create a folder in `.skills/` named after the skill, in lowercase with hyphens.
2. Add a `SKILL.md` with the `name` and `description` frontmatter and the instructions.
3. Put any supporting files in the same folder and refer to them from `SKILL.md`.

## Using a skill

Copy the skill's folder into the skills directory your tool reads. For Claude Code that is `.claude/skills/` in a project, or `~/.claude/skills/` for all projects.
