Every time we start a new session, Claude knows nothing about our project — `CLAUDE.md` fixes this.

* It contains project structure, coding standards, and personal preferences
* Place it at the project root so Claude picks it up automatically
* Claude loads it at the start of every session as persistent memory
* Write rules like "always write unit tests" or "never hardcode API keys" and Claude follows them every session
* No strict format required — just keep it crisp and clear (markdown works best)
* Run `/init` in any Claude session to auto-generate the file for your current project

## 1. File Locations & Scope

| File                   | Scope                                   | Used For                                  |    
| :----------------------| :-------------------------------------: | ---------------------------------------:  |
| `~/.claude/CLAUDE.md`  |   Global — all projects                 | Personal coding style, preferences        |
| `./CLAUDE.md`          |   Project — shared via git              | Team standards, architecture rules        |
| `./CLAUDE.local.md`    |   Project — gitignored                  | Your personal overrides per project       |
| `./subdir/CLAUDE.md`   |   Subfolder only                        | Folder-specific rules (e.g. /api, /tests) |

## 2. Sample file
```md
## Project Overview
This is a React + Node.js app with a PostgreSQL database.

## Coding Standards
- Always write unit tests before implementation (TDD)
- Use TypeScript strict mode
- Never hardcode API keys — use .env files
- Use functional components in React, no class components

## Folder Structure
- /src/components → UI components
- /src/api → Express routes
- /src/utils → Helper functions

## Git Rules
- Write descriptive commit messages
- Always create a branch before making changes
```

## 3. Points to remember
* Keep it under 500 lines — too long and it bloats Claude's context every session
* Put stable context here (architecture, rules), not session-specific tasks
* Team standards belong in `./CLAUDE.md` (committed to git); personal quirks go in `~/.claude/CLAUDE.md`
* Claude re-reads it automatically — no need to paste it into chat manually