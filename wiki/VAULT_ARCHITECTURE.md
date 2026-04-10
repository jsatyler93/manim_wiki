---
title: Vault Architecture
type: operating-instructions
related: [_schema.md, _index.md, INGEST_PIPELINE.md, sources/_overview.md, workflows/_overview.md]
---

# Vault Architecture

This vault follows the Karpathy LLM-wiki pattern, but it is scoped strictly to this repository.

## Core Principle

Three layers:

1. Raw sources
   - `../manim_3b1b/`
   - immutable example corpus
2. Curated wiki
   - this `wiki/` folder
   - markdown knowledge base for Manim Community work
3. Operating layer
   - schema, pipeline, workflows, templates, local tools
   - all stored inside this repository

## Repo-Local Policy

Everything created for this system must stay inside `c:\Users\Admin\manim_skills`.

- no global Claude skills
- no global Codex skills
- no cross-repo assumptions
- all tools, templates, ingest scripts, and workflows belong inside this repo

## Main Knowledge Areas

- API reference: `animations/`, `camera/`, `mobjects/`, `scenes/`, `utils/`
- Cross-cutting patterns: `patterns/`
- Capability and concept pages: `catalog/`
- Raw-source maps and external-reference maps: `sources/`
- Operating instructions: root files plus `workflows/`
- Templates and scaffolds: `templates/`
- Future scene-specific notes and production work: `projects/`

## Ultimate Goal

Build a specialized knowledge base that:

- understands the Manim Community reference structure
- learns reusable visual ideas from `manim_3b1b/`
- translates those ideas to current community-style Manim
- becomes a high-leverage system for building strong Manim videos quickly
