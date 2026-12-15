# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Personal finance workspace. Markdown files authored by the user (with Claude's help) that analyze/summarize their Organizze data, plus project skills in `.claude/skills/` (mirrored in `.agents/skills/`).

## Organizze access

Always use the **official Organizze MCP** (claude.ai connector, tools named `mcp__claude_ai_Organizze__*`). There is no local MCP server in this repo anymore — don't recreate one.

The official MCP has many write tools (create/delete transactions, budgets, accounts, etc.). Only use the ones a skill or the user's request calls for; confirm before anything destructive.

## Skills

- `categorize-imports` — review today's Open Finance imports via `tmp-categorize-YYYY-MM-DD.md`, then apply with `update_transactions_categories`.
- `budget-targets` — compute monthly budget targets from salary.

Keep `.claude/skills/` and `.agents/skills/` in sync when editing a skill.
