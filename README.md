# jpynb-tui

A simple Jupyter notebook (`.ipynb`) viewer and editor for the terminal.
Simply connect to a local server and start working. Ideal for working with
remote notebooks through ssh where exposing a Jupyter server is impractical
or not desired.

## Status

Nothing is done.

## Planned features

- Scrollable notebook view with variable-height cells and static syntax
  highlighting.
- Modal interaction: a Command mode for navigating and manipulating cells, an
  Edit mode with Vim keybindings for the active cell, and a prompt for
  commands.
- Cell execution over ZeroMQ against locally spawned kernels, with kernel
  discovery from the standard Jupyter kernelspec directories and active
  virtualenvs.
- Kernel interrupt and restart, with Idle/Busy status in the status bar.
- Output rendering for ANSI-colored text, Markdown, HTML tables (stripped to
  text), and images via the Kitty, Sixel, or iTerm2 protocols with a
  half-block fallback.
- Round-trip safe saving that preserves notebook metadata.

## Non-goals

These are deliberately out of scope:

- File browsers, tabs, or split panes.
- Connecting to a remote Jupyter Server over HTTP/WebSocket, or real-time
  collaboration.
- `ipywidgets` and other interactive HTML/JS outputs.

## Building

Requires a Rust toolchain with support for the 2024 edition (Rust 1.85 or
newer).

```sh
cargo build --release
```

The binary is written to `target/release/jpynb-tui`.

## Development

Enable the pre-commit hook once per clone:

```sh
git config core.hooksPath .githooks
```

It runs the same checks you can run by hand:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
```

`unsafe` code is forbidden crate-wide, and clippy warns on `unwrap`, `todo!`,
and `dbg!`, so with `-D warnings` those fail the hook.

See [AGENTS.md](AGENTS.md) for the intended module layout, crate stack, and
scope guardrails.
