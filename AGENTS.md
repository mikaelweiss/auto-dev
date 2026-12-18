# AutoDev

Tauri 2 desktop app (Rust backend in `src-tauri/`, Svelte 5 frontend in `src/`) that turns GitHub issues into PRs through a Spec -> Implement -> Review pipeline shown as a kanban board. It spawns agent CLIs (Claude, Codex, OpenCode providers) as subprocesses; the `autodev_mcp` binary in `src-tauri/src/bin/` is the sole authority for state changes. Product spec: `specs/spec.md`.

## Commands

- `./setup.sh`: first-time setup (deps, type generation, Rust check).
- `./dev.sh`: run the full app. `bun run vite:dev` runs only the frontend.
- `bun run check`: type-check the frontend. `bun run test`: vitest.
- `cargo check --manifest-path src-tauri/Cargo.toml`: check the Rust backend.

## Notes

- Use Bun, not npm or yarn.
- Every Tauri command is registered in `src-tauri/src/lib.rs` and wrapped in `src/lib/stores/backend.ts`. Keep the TS types in `src/lib/types/index.ts` in sync with `src-tauri/src/types.rs`.
- The local database is `~/.autodev/autodev.db`. Issues are never stored locally; they are fetched from GitHub on every poll.
- Components use Svelte 5 runes, but stores still use `writable`/`derived` from `svelte/store`.
- Greenfield with no users: don't add backwards-compatibility shims.
