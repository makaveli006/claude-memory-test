# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code agent workspace for website design recreation and custom subagent definitions.

## Custom Subagents

Subagent definitions live in [.claude/agents/](.claude/agents/). Each file is a Markdown document with YAML frontmatter declaring `name`, `description`, `tools`, `model`, `maxTurns`, and `memory`.

Current agents:
- **stock-price** — fetches the latest stock price for any publicly traded company or ticker; uses `WebSearch` + `WebFetch`

To add a new agent, create a new `.md` file in `.claude/agents/` following the same frontmatter schema.

## Website Design Recreation Workflow

When given a reference screenshot, the workflow is:
1. Generate `index.html` with Tailwind CSS (CDN), all content inline
2. Screenshot via Puppeteer and compare against the reference
3. Fix every mismatch (spacing, color, font, alignment)
4. Re-screenshot and repeat until differences are within ~2–3px

Key rules are in [.claude/rules/](.claude/rules/) — `design-rules.md`, `technical-defaults.md`, and `workflow.md`.
