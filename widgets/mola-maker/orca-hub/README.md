# Orca Hub (`orca-hub`)

Pixel-art multi-agent command center for Omalauncher featuring 9 animated brand pixel mascots (`Claude`, `Codex`, `Kimi`, `Antigravity`, `OpenCode`, `Cursor`, `Pi`, `MiniMax`, `Grok`), Apache Arrow 26 + DataFusion 55 LayerFS worktrees, live worktree trajectory canvas with embedded interactive terminal, and a 16-shard lock-free Arrow IPC inter-agent message bus.

## Backend Companion

This widget pairs with [`Mola-maker/orca-layerfs`](https://github.com/Mola-maker/orca-layerfs) (zero FUSE / zero Docker / zero systemd, built for Arch Linux ARM under Android proot).

Install the backend CLI (`orca-hub` + `layerfs-arrow`) in one command (or tap the install button shown on the tile):

```bash
git clone https://github.com/Mola-maker/orca-layerfs.git ~/orca-layerfs
cd ~/orca-layerfs && ./install.sh
```

## Features

- **Home Tile**: Animated pixel Orca header, live session rows with animated agent mascots (`RUN` / `ASK!` / `IDLE` / `DONE`), latest Arrow Bus ticker, and quick jump buttons.
- **`RUN` Tab**: Live multi-line terminal tail, 1-tap `ASK!` `[ALLOW]` / `[DENY]` permission controls, `ATTACH`, `SAVE`, `PUB` (3-way merge), `CARRY` (cross-agent session conversion), `MSG`, `STOP`.
- **`+ GO` Tab**: Orca BYOS subscription/API-key readiness grid (`SUB OK` / `API KEY` / `NO SUB · LOGIN`), LayerFS workspace picker, frameless multi-line Goal Composer with slash-command bar (`/plan`, `/boost`, `/grill-me`, `/review`, `/test`, `/handoff`, `/revert`, `/publish`) and expandable local `SKILL.md` drawer.
- **`BUS` Tab**: Live 16-shard Arrow IPC message feed (`3,213 posts/s`, `1.23 ms` p50) with `@recipient` grid and bracketed-paste wakeup.
- **`TREE` Tab**: Live pixel Worktree Trajectory Graph (fork elbows, commits, pulsing `+NF` dirty indicators), 1-tap `TAIL` / embedded `LIVE` terminal, `APPEND PROMPT`, per-commit `WORK` (non-destructive fork from any commit) & `REVERT`, `LRU CACHE & AGENT GC` card (`GC REAP` / `CLR CACHE`), and archived `SESSION ARCHIVES` 1-tap resume list.
