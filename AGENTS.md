# MoFaCTS Wiki Agent Guide

**Last Updated:** 2026-04-24

## Purpose
- Repository: `C:\Users\ppavl\OneDrive\Active projects\mofacts.wiki`
- Canonical user and developer documentation for MoFaCTS behavior, workflows, setup, and operational guidance.

## Sibling Repositories In This Workspace
- `C:\dev\MoFaCTS` (main codebase; application source lives under `mofacts/`)
- `C:\Users\ppavl\OneDrive\Active projects\mofacts_config` (config and content definitions)

## When To Inspect Siblings
- If user-facing behavior or workflows change in code, inspect `C:\dev\MoFaCTS\mofacts` and update wiki pages accordingly.
- If configuration requirements, field names, schemas, or setup steps change, inspect `mofacts_config` and keep docs aligned.

## Cross-Repo Coordination Is Expected
- Do not assume this wiki is self-contained.
- Update docs to match current behavior and current config expectations.
- Remove obsolete or contradictory guidance rather than preserving parallel old and new narratives.

## Editing Rules
- Keep filenames and titles in existing wiki style.
- Prefer targeted edits over broad rewrites when possible.
- Preserve internal links, image paths, and `_Sidebar.md` consistency.
- Include exact field names and concrete steps for operationally important behavior.
- If a file is necessary to complete the task correctly, work in it even if it was not part of the initially expected file set.
- Do not comment on unrelated local diffs, pre-existing modified files, or surprising worktree state unless they materially conflict with the task or create real risk.
