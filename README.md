# repowiki

DeepWiki-style repository analysis skill for AI coding agents.

## Install

```bash
npx skills add firgavin/repowiki -y -g
```

Then trigger with `/repowiki` or natural language like "generate repo report".

## Skill Structure

This repo is a skill hub. Each subdirectory under `skills/` is a standalone agent skill:

```
skills/
  repowiki/
    SKILL.md       # <- the skill definition (frontmatter + instructions)
```

Add a new skill by creating `skills/<name>/SKILL.md` following the [Agent Skills](https://agentskills.io) spec.

## What It Does

Analyzes a repository's code structure, configuration, and dependencies, then produces a structured report (`REPOWIKI.md`) containing:

- Project overview with tech stack table and Mermaid diagrams
- Design philosophy and key technical decisions
- Module deep-dives with architecture diagrams and source references
- Infrastructure & toolchain analysis (build, test, CI/CD)

## License

MIT
