---
title: Wiki Schema - Operating Instructions for the Local Vault
type: schema
---

# Manim Knowledge Wiki - Schema

This wiki follows the LLM Wiki pattern described by Karpathy: a persistent, compounding knowledge base that sits between raw sources and downstream questions.

This system is strictly local to this repository.
All workflows, templates, tools, and "skills" for this vault must live inside `c:\Users\Admin\manim_skills`.

## Three Core Layers

| Layer | Location | Description |
|-------|----------|-------------|
| Raw Sources | `../manim_3b1b/` | Immutable 3b1b example code and source corpus |
| Wiki | `./wiki/` | LLM-maintained markdown knowledge base |
| Schema | `./wiki/_schema.md` | Operating rules for maintaining the wiki |

## Supporting Local Layers

| Layer | Location | Description |
|-------|----------|-------------|
| Source Maps | `./wiki/sources/` | Maps to upstream sources and official docs |
| Workflows | `./wiki/workflows/` | Repo-local operating procedures |
| Templates | `./wiki/templates/` | Reusable scaffolds for pages and notes |
| Projects | `./wiki/projects/` | Scene-specific or project-specific notes |
| Tools | `./wiki/tools/` | Repo-local scripts and generators |

## Scope

This wiki targets Manim Community Edition.
Examples may come from `manim_3b1b/`, which uses an older/manimgl-style codebase, so translation is part of the job.
See `_differences.md`.

The API-facing structure should align with the official Manim reference:

- `animations/`
- `camera/`
- `mobjects/`
- `scenes/`
- `utils/`

The creative/example-facing structure should live in:

- `patterns/`
- `catalog/`
- `sources/`

## Core Operations

### INGEST

When new patterns are discovered from `manim_3b1b/` or from building scenes:

1. Identify the right concept and reference pages
2. Add the pattern with a usable Manim Community example
3. Update `_index.md` when a new durable page is created
4. Prefer adding to existing concept pages before creating redundant new notes

### QUERY

When answering a Manim question:

1. Start with the API/reference side if the question is class/module shaped
2. Start with `catalog/` if the question is concept/capability shaped
3. Use `patterns/` for composition and design patterns
4. Use `_differences.md` when translating 3b1b code
5. If the answer exposes a gap, write the missing knowledge into the vault

### LINT

Check periodically for:

- stale API assumptions
- orphaned pages
- missing cross-references
- concept pages that exist but remain thin
- source-rich areas of `manim_3b1b/` that still have no destination page

## Naming Conventions

- `_overview.md` - folder entry point
- `_index.md` - root home page
- `_schema.md` - this file
- `_differences.md` - translation notes from 3b1b/manimgl to community Manim
- other files - lowercase with underscores, named after concepts or modules

## Key Policy

The official Manim docs define API structure.
The 3b1b repository provides examples, visual ideas, and reusable scene patterns.
This local vault exists to combine both into one specialized Manim video-building knowledge base.
