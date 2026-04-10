# Obsidian Setup Guide

Open the `wiki/` folder as an Obsidian vault.

This vault is intentionally local to `manim_skills`.
It is not meant to become a global Claude or Codex skill pack.

## Open The Vault

1. Open Obsidian
2. Choose "Open folder as vault"
3. Select `c:\Users\Admin\manim_skills\wiki`

## Recommended Entry Points

- [_index.md](_index.md)
- [VAULT_ARCHITECTURE.md](VAULT_ARCHITECTURE.md)
- [INGEST_PIPELINE.md](INGEST_PIPELINE.md)
- [sources/_overview.md](sources/_overview.md)

## Vault Structure

- `animations/`, `camera/`, `mobjects/`, `scenes/`, `utils/`
  - API/reference side
- `patterns/`
  - reusable scene and composition patterns
- `catalog/`
  - concept and capability knowledge
- `sources/`
  - maps to upstream raw sources and official docs
- `workflows/`
  - repo-local operating procedures
- `templates/`
  - markdown templates for growth
- `projects/`
  - project-specific notes

## Recommended Plugins

- Dataview
- Graph View
- Templater

## How To Use The Vault

### API question

Start with:

- `animations/`
- `camera/`
- `mobjects/`
- `scenes/`
- `utils/`

### Concept question

Start with:

- `catalog/`
- `patterns/`

### Source mining

Start with:

- `sources/`
- `INGEST_PIPELINE.md`
- `catalog/concept_expansion_map.md`

## Graph View Tips

- `catalog/` should cluster by concept
- `patterns/` should be highly connected
- `_index.md` should remain a central hub
- `sources/` should connect outward to both raw material and derived pages
