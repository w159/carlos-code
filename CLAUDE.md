# Carlos Code — Personal Plugin Marketplace

## Overview

This is a personal plugin marketplace and skill library for full-stack web application development. It extends the [Impeccable](https://github.com/pbakaus/impeccable) design language with enterprise-grade development patterns, coding agent prompts, and production-ready architecture skills.

## Plugin: impeccable-fullstack

The primary plugin combines Impeccable's 17 frontend design commands with 6 custom enterprise development skills for complete full-stack coverage.

### Impeccable Design Commands (from pbakaus/impeccable)
Use these as slash commands: `/audit`, `/polish`, `/normalize`, `/animate`, `/harden`, `/distill`, `/clarify`, `/colorize`, `/critique`, `/delight`, `/extract`, `/adapt`, `/onboard`, `/optimize`, `/bolder`, `/quieter`, `/teach-impeccable`

### Custom Enterprise Skills
- `/progress-modal` — Build production-grade progress modal components
- `/enterprise-webapp` — Full-stack enterprise web app development guide
- `/frontend-refactor` — Refactor frontends to shadcn/ui + Tailwind + Radix
- `/codebase-refactor` — Systematic codebase reorganization (SOLID, naming, DRY)
- `/readme-generator` — Generate comprehensive enterprise-grade README.md docs
- `/refactoring-plan` — Multi-phase refactoring plan with validation gates

## Development Preferences

- **Python**: Always use UV for package management. Virtual env naming: `.venv.nosync.noindex`
- **Node.js**: Use Yarn over NPM to avoid large node_modules churn with cloud sync
- **Comments**: Include clear section comments explaining different code areas
- **Process**: Research → Check docs → Test → Validate before implementing
- **Changes**: Small incremental changes with repeated testing

## Design Context

Consult the `plugins/impeccable-fullstack/skills/frontend-design/SKILL.md` and its `reference/` directory for all design decisions. Key principles:
- No AI slop aesthetics (no Inter, no purple gradients, no card-in-card)
- Design tokens over hardcoded values
- WCAG 2.1 AA accessibility as baseline
- Mobile-first, responsive always
- Performance is a feature
