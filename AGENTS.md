---
uri: meta/agents/syntagma
owner: edphos
status: living
updated: 2026-12-01
---

# AGENTS.md — phosphene/syntagma

## Scope & Distribution
`phosphene/syntagma` is a private source repository providing coordinate-preserving sequence order relations, AST optics, and topological morphisms.

## Distribution Rules
- **Do not publish directly to Clojars or public repositories.**
- Distributed packages are released as private Maven artifacts to `phosphene/phosphene-priv-pkgs` under `https://maven.pkg.github.com/phosphene/phosphene-priv-pkgs`.
- Tagging a release (`vX.Y.Z`) automatically triggers `.github/workflows/notify-priv-hub.yml`, which dispatches a `publish-package` event to `phosphene/phosphene-priv-pkgs`.
- Coordinate: `net.phosphene/syntagma`.
- AOT Mode: Enabled by default (`aot = true` in `packages.toml`) for bytecode-only distribution.
