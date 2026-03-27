# gws-cli Plugin for Claude Code

A Claude Code plugin that provides contextual guidance for the [Google Workspace CLI (gws)](https://github.com/googleworkspace/cli) — auth setup, command reference, schema discovery, and common usage patterns for all Google Workspace services.

## What it does

When you mention `gws`, Google Workspace services, or ask to interact with Gmail, Drive, Sheets, Calendar, Docs, Contacts, or Tasks from the command line, this plugin injects the right context so Claude can help you effectively.

## Covered services

Drive, Sheets, Gmail, Calendar, Docs, Slides, Tasks, People/Contacts, Chat, Classroom, Forms, Keep, Meet

## Installation

Copy this plugin to your Claude Code plugins directory, or install from the marketplace.

## Auth setup

1. Save your OAuth `client_secret.json` to `~/.config/gws/`
2. Run `gws auth login` (interactive, opens browser)
3. Verify with `gws auth status`

See `skills/gws/SKILL.md` for full setup instructions.
