---
name: herdr-hc-orchestration
description: 'Orchestrate terminal agents with hc (herdr-core) and the Herdr app: spawn background agents, wait without sleeping, read screens, chain sub-agents, avoid hung terminals. Triggers on: run an agent in background, delegate to another agent, spawn sub-agent, terminal stuck, hc run, herdr, orchestrate agents, wait for agent, kill hung terminal, coordinate terminals.'
compatibility: Requiere Herdr y el comando hc
---

> **Requisitos:** Herdr y el comando `hc`. Si falta algo en este entorno, dilo, haz la parte que no lo necesita y explica cómo completarla. No simules resultados.

# Herdr/hc Orchestration

`hc` runs persistent terminals and agents; `herdr-app` is the window.
You are the orchestrator: spawn, wait, read, collect, clean up.

## Launch agents

```sh
hc run --bg --name <role> --cwd <repo> <agent> "<exact scope; report with hc send $HC_TERMINAL_ID>"
```

- Always `--bg`; otherwise their screen floods your output.
- Put the task in `run`, not in a later `send` (boot drops sends).
- Scope each child narrowly; forbid recursion into more agents unless asked.
- Templates: `hc templates` (reviewer, simplifier, implementer).

## Wait, never sleep

```sh
hc wait <name>                       # until it stops working
hc wait <name> --output "DONE"       # until it prints DONE
hc wait --children all|any           # for your children
```

Never `sleep` or poll loops for things hc runs.

## Read results

```sh
hc read --lines 80 <name>            # screen + history
hc get <name>                        # status (idle/working/blocked/done/error)
```

- `blocked` = a human is needed (permission/question): surface it, do not force.
- `send` refuses while blocked unless `--force`; never bypass a permission prompt.
- Read the real output; never infer success from an expected outcome.
- Have children write long answers to a file and send the path.

## Cleanup

```sh
hc kill <t>; hc rm <t>               # only terminals you started
```

Children die with you unless `--outlive-parent`.

## Herdr app window

- `herdr-app status` shows screen state + file errors; `herdr-app shot x.png`
  captures the window for UI debugging.
- Edit `layouts/*.json`, `keys.json`, `mods/<name>/` for interface changes;
  `herdr-app check <mod>` before calling a mod done; `ctrl-alt-shift-escape`
  resets a broken layout/keys.

## Discipline

- One idea per child; verify its report yourself before passing it on.
- If a terminal hangs > 5 min with no output: `hc interrupt`, then read, then
  kill+rm and relaunch with a tighter scope.
