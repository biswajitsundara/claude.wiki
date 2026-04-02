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



## 3. User specific file 
Lets see what should we do with `./CLAUDE.local.md`
```md
# Personal Overrides (not committed to git)

## My Local Environment
- I'm on Windows 11 with WSL2 (Ubuntu 22.04)
- Node version: 20.11.0
- Local DB runs on port 5433 (not the default 5432)
- My local .env file is at ./config/.env.local

## My Workflow Preferences
- I prefer step-by-step explanations when refactoring
- Always ask me before deleting any file
- Don't auto-run `npm install` — I'll do it manually
- Use `pnpm` not `npm` on my machine

## My Current Focus
- I'm working on the user authentication module this sprint
- Ignore the /legacy folder for now — it's being deprecated
- The /payments module is frozen — don't touch it

## My Debugging Style
- Always add console.logs with clear labels when debugging
- Prefer verbose error messages over silent failures
- Run tests with `--verbose` flag so I can see each test case

## Personal Shortcuts
- When I say "clean it up" → refactor for readability only, no logic changes
- When I say "lock it down" → add input validation and error handling
- When I say "ship it" → run tests, fix lint errors, then commit
```

* Add `CLAUDE.local.md` to your `.gitignore` so teammates never see it
* Think of it as "things true about my machine and my habits"
* It stacks on top of `./CLAUDE.md` — it doesn't replace it
* Update it freely as your focus shifts sprint to sprint

## 4. Import Files with `@`
* CLAUDE.md files can import additional files using `@path/to/import` syntax
* keeping the main file lean while referencing detailed docs elsewhere.
```md
# CLAUDE.md
See @README.md for project overview
See @package.json for available npm commands

## Additional Instructions
- Git workflow: @docs/git-instructions.md
- API conventions: @docs/api-guidelines.md
```
* This is powerful for monorepos — split rules into focused files instead of one giant file.


## 5. File size
* Keep It Short — There's an Instruction Budget
* If its too long and it bloats Claude's context every session
* As instruction count increases, instruction-following quality decreases uniformly. 
* Claude Code's system prompt already contains `~50` individual instructions — nearly a third of what the agent can reliably follow — before your rules even load. 
* For every line in your CLAUDE.md, ask: would Claude make a mistake without this? If Claude already does something correctly on its own, the instruction is noise. 
* **Target: under 200 lines** per file
* If Claude ignores a rule, your file is probably too long


## 6. Multiple Files for Monorepos
You can place CLAUDE.md files in child directories — Claude pulls them in on demand when working with files in those directories. 
```
/project
  CLAUDE.md              ← shared team rules
  /frontend
    CLAUDE.md            ← React, Tailwind rules
  /backend
    CLAUDE.md            ← Express, DB rules
  /tests
    CLAUDE.md            ← testing conventions
```

## 7. Treat It as a Living Document
* At Anthropic, whenever someone sees Claude make a mistake during a PR review, they don't just fix the code — they add a rule to CLAUDE.md so it never happens again. 
* Every mistake becomes a rule. The longer a team works this way, the smarter the agent gets in that specific codebase. 

## 8. CLAUDE.md vs Hooks

* CLAUDE.md is advisory — Claude follows it about 80% of the time. Hooks are deterministic, 100%. 
* If something must happen every time without exception (formatting, linting, security checks), make it a hook, not a CLAUDE.md rule. 
```md
CLAUDE.md  → guidance Claude should consider
Hooks      → things that MUST happen every single time
```

## 9. Use `HANDOFF.md` for Long Sessions
* When context gets long, ask Claude to write a handoff before you `/clear`:
```
Before we clear, write a HANDOFF.md with:
- what we were doing
- what worked, what didn't
- exact next steps for the next session
```
* Then start fresh and just point to that file. Claude picks up exactly where you left off.

## 10. Wrap Critical Rules in <important> Tags
* Wrap domain-specific rules in <important if="..."> tags to stop Claude from ignoring them as files grow longer.
```md
<important if="touching authentication code">
NEVER store raw passwords. Always use bcrypt with salt rounds >= 12.
Always invalidate existing sessions on password change.
</important>
```

## 11. Mermaid Diagrams for Architecture Context
Instead of writing paragraphs describing your architecture, embed a diagram — LLMs consume them very efficiently with fewer tokens
```md
## Architecture
```mermaid
graph TD
  A[React Frontend] --> B[Express API]
  B --> C[PostgreSQL]
  B --> D[Redis Cache]
```
## 12.  Progressive Disclosure with agent_docs/
* Instead of stuffing everything into CLAUDE.md, keep task-specific instructions in separate markdown files with self-descriptive names. 
* Then in CLAUDE.md, include a list of these files with a brief description and instruct Claude to decide which are relevant and read them before starting work.
```console
agent_docs/
  building_the_project.md
  running_tests.md
  code_conventions.md
  database_schema.md
  service_architecture.md
```
```md
# CLAUDE.md
## Available Reference Docs
Before starting any task, check if any of these are relevant:
- `agent_docs/building_the_project.md` → how to build and run locally
- `agent_docs/running_tests.md` → test commands and conventions
- `agent_docs/database_schema.md` → DB tables and relationships
- `agent_docs/code_conventions.md` → style and patterns we follow
```

## 13. Build a Gotchas Section
* Build a Gotchas section in CLAUDE.md — highest-signal content, add Claude's failure points over time. [GitHub](https://github.com/shanraisshan/claude-code-best-practice)
* Every time Claude makes a mistake, add it here so it never repeats:Build a Gotchas Section
```md
## ⚠️ Gotchas (learned the hard way)
- Never use `slug` in Nuxt Content queries — use `stem` instead
- The auth middleware runs BEFORE rate limiting — don't reorder it
- `userId` in the DB is a UUID string, not an integer — don't cast it
- Running `npm test` without `--forceExit` hangs the CI pipeline
```
* This section compounds in value the longer your team uses Claude.

## 14. Embed Dynamic Shell Commands with !
* Embed !command in CLAUDE.md to inject dynamic shell output into the prompt 
* Claude runs it on invocation and the model only sees the result.
```md
## Current Git Branch
!`git branch --show-current`

## Recent Changes
!`git log --oneline -5`

## Running Services
!`docker ps --format "table {{.Names}}\t{{.Status}}"`
```
* Claude sees live output, not static text — useful for environment-aware context.


## 15. Treat CLAUDE.md Like Code — Test It
* Treat CLAUDE.md like code: review it when things go wrong, prune it regularly, and test changes by observing whether Claude's behavior actually shifts.
* You can tune instructions by adding emphasis like "IMPORTANT" or "YOU MUST" to improve adherence. 
* A simple testing loop:
   1. Make a change to CLAUDE.md
   2. Start a fresh session
   3. Check if Claude behaves differently
   4. If not — the rule is either buried or ambiguous, rewrite it

## 16. CLAUDE.md vs Skills — Know When to Use Which
* CLAUDE.md is loaded every session — only include things that apply broadly. 
* For domain knowledge or workflows that are only relevant sometimes, use Skills instead. 
* Claude loads them on demand without bloating every conversation. 

| Belongs in `CLAUDE.md` | Belongs in a `Skill` |
|------------------------|----------------------|
| Rules true for every task | Deployment procedure |
| Project structure | Security review checklist |
| Git conventions | API integration steps |
| Build/test commands | One-off domain knowledge |

## 17. Quick Mental Model

Think of CLAUDE.md in three layers:
```md
CLAUDE.md          → always loaded, keep minimal
  @agent_docs/     → loaded on demand by Claude
    Skills/        → loaded only when explicitly triggered
```

## 18. Summary
* Keep it under 200-500 lines — too long and it bloats Claude's context every session
* Put stable context here (architecture, rules), not session-specific tasks
* Team standards belong in `./CLAUDE.md` (committed to git); personal quirks go in `~/.claude/CLAUDE.md`
* Claude re-reads it automatically — no need to paste it into chat manually
* @file imports `->`  Keeps main file lean
* Under 200 lines `->` Prevents rule-drowning
* Subfolder files `->` Context only when needed
* Update after mistakes `->` File gets smarter over time
* Use hooks for hard rules `->` 100% reliable vs ~80%
* HANDOFF.md `->` Survive long sessions
* <important> tags `->` Critical rules don't get lost
* Mermaid diagrams `->` Architecture in fewer tokens

