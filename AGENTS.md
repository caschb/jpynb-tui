# AGENTS.md

## Project Overview
A focused, single-binary, Vim-modal terminal user interface (TUI) for viewing, editing, and executing Jupyter notebooks (`.ipynb`) over local ZeroMQ kernels. Designed for instant startup and zero-dependency deployment over SSH/HPC environments.

**Core Design Philosophy:** Act like `less` + `vim` for `.ipynb` files—NOT a full IDE. Stay strictly focused on a single notebook canvas.

---

## Scope Guardrails (STRICT)
Do **NOT** implement or introduce dependencies for:
- File browsers, multi-tab layouts, or split-pane terminal consoles.
- Embedded multi-cursor editors rendered simultaneously for all cells (only ONE active editor widget may exist in Edit mode at a time; all other cells render statically).
- Remote Jupyter Server HTTP/WebSocket authentication or real-time CRDT collaboration.
- `ipywidgets` or complex interactive HTML/JS output emulation.

---

## Architecture & Module Boundaries

### Crate Stack
- **UI & Terminal:** `ratatui`, `crossterm`
- **Editor & Highlighting:** `edtui` (active cell editing only), `syntect` (static syntax highlighting), `ansi-to-tui` (ANSI escape parsing), `tui-markdown`
- **Images:** `ratatui-image` (Kitty, Sixel, iTerm2, and half-block fallbacks)
- **Jupyter Protocol & Format:** `nbformat`, `jupyter-protocol`, `runtimed` (or `zeromq`)
- **Async Runtime:** `tokio`

### Intended Module Layout
```text
src/
├── main.rs            # CLI args (clap), terminal setup/teardown (panic-safe), top-level event loop
├── app.rs             # Central App state, modal state machine (Command, Edit, Prompt), undo stack
├── notebook/
│   ├── model.rs       # Wrapper around nbformat::v4::Notebook preserving metadata & dirty state
│   └── output.rs      # Output normalization (ANSI, Markdown, HTML table stripping, image decoding)
├── kernel/
│   ├── discovery.rs   # Scan standard Jupyter kernelspec directories & active virtualenvs
│   ├── manager.rs     # Spawn/interrupt/restart kernel via runtimed/ZMQ
│   └── router.rs      # Map IOPub/Shell/Stdin messages back to cell Uuids via parent_header.msg_id
└── ui/
    ├── viewport.rs    # Variable-height cell layout calculation, scroll_y math, partial cell clipping
    ├── cell_view.rs   # Static cell renderer vs. active edtui widget swap
    └── status_bar.rs  # Mode indicator, kernel status (Idle/Busy), execution count, command prompt
```

---

## Worktrees
This repository is developed with `git worktree`. The checkouts are siblings inside a plain (non-git) parent directory:

```text
jpynb-tui-repo/
  main/            # primary checkout, always on the main branch
  <branch-name>/   # one worktree per branch, slashes replaced by dashes
  notes/           # private planning notes: separate git repo and Obsidian vault
```

- Work only inside the worktree you were started in. Do not read from, edit, or run commands in `main/` or any sibling worktree unless the task explicitly spans them.
- Never switch branches in place (`git checkout`/`git switch` to another branch). A different branch means a different worktree.
- Do not create or remove worktrees unless asked. When asked, create them as siblings of `main/` (`git worktree add ../<branch-name> -b <branch-name>`), not inside the repository.
- Do not put instruction files in the parent directory. It is not versioned; this file is the single source of truth and is present in every worktree.
- Each worktree has its own `target/`, so the first build in a new worktree is a full rebuild.

---

## Planning Notes
Roadmap and decision records live in `../notes/`, a private git repository and Obsidian vault that is not part of this repository. It may be absent in a fresh clone; if so, proceed without it.

- Reading and editing `../notes/` is allowed from any worktree; it is the one exception to the worktree boundary above.
- Never copy its contents into this repository (code, comments, commit messages, or PR descriptions), and never add it as a submodule or remote here.
- `roadmap.md` holds only future milestones. When a milestone ships, delete its section; git history and the code are the record of what was done.
- `decisions/` is append-only: one dated note per decision (`YYYY-MM-DD-short-slug.md`) stating what was chosen, why, and what was rejected. Never edit a past decision; add a new note that links to the one it supersedes.
- Do not record status there, and do not restate what the code or this file already says.
