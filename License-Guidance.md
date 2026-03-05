# License Guidance

**Status:** Reference
**Last Reviewed:** 2026-02-15
**Source:** `svelte-app/docs/LICENSE_GUIDANCE.md`

## MoFaCTS Project License

The MoFaCTS project is licensed under the MIT License. The canonical license text is at the repository root:

- `LICENSE`

Runtime/package metadata is aligned to MIT (for example, `mofacts/package.json` uses `"license": "MIT"`).

## `.deploy/LICENSE` Provenance

The file:

- `mofacts/.deploy/LICENSE`

is retained from upstream `geoffreybooth/meteor-base` build/deployment scaffolding that MoFaCTS vendors under `.deploy/`.

Important clarification:

- `mofacts/.deploy/LICENSE` applies to upstream deployment-tooling artifacts included in that subtree.
- It does **not** replace or override the MoFaCTS project license at repository root.

When distributing MoFaCTS, treat root `LICENSE` (MIT) as the project license, and preserve upstream notices in `.deploy/` for provenance and attribution.



