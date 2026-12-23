---
name: lightweight-codebase-navigation
description: 'Navigate and search a codebase fast without a graph database: ripgrep, git grep, ctags-free symbol search, file discovery. Triggers on: find where X is defined, who calls this function, search the codebase, grep the repo, find usages, locate component, explore unfamiliar code, codebase overview, map the project.'
---

# Lightweight Codebase Navigation

No index, no graph DB, no background process. Tools already on disk.

## Pick the tool

| Need | Command |
|---|---|
| Text anywhere | `rg -n "pattern" -g '!node_modules'` |
| Only tracked files | `git grep -n "pattern"` |
| Symbol definition | `rg -n "function X\|const X\|class X\|def X" src` |
| Callers of `foo` | `rg -n "\bfoo\(" src` then filter `rg -l` per file |
| File by name | `rg --files -g '*.tsx' | rg -i "lyrics"` |
| Imports of a module | `rg -n "from ['\"]./path" src` |
| Big files / dead code | `rg --files -g '*.ts' | xargs wc -l | sort -rn | head` |

## First-pass repo map (run once per repo)

```sh
rg --files -g '!node_modules' -g '!dist' -g '!*.lock' | sed 's:/[^/]*$::' | sort | uniq -c | sort -rn | head -20
```

Then read the top 3 entry files fully before searching deeper.

## Discipline

- Search the narrowest glob first; widen only if empty.
- Prefer `git grep` over `rg` inside a repo (skips untracked noise).
- Read the file around a hit before claiming what it does; a name is not a contract.
- No database to keep fresh: results are always current — that is the point.
