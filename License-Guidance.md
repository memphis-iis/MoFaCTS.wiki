# License Guidance

**Status:** Reference
**Last Reviewed:** 2026-04-24
**Source:** repository root `LICENSE`, `CITATION.cff`, and `mofacts/package.json`

## MoFaCTS Project License

The MoFaCTS project is licensed under the Business Source License 1.1 (`BUSL-1.1`). The canonical license text is at the repository root:

- `LICENSE`

Release metadata is aligned to `BUSL-1.1`:

- `CITATION.cff` identifies `license: BUSL-1.1`.
- `mofacts/package.json` uses `"license": "BUSL-1.1"`.

## `.deploy/LICENSE` Provenance

The file:

- `mofacts/.deploy/LICENSE`

is retained from upstream `geoffreybooth/meteor-base` build/deployment scaffolding that MoFaCTS vendors under `.deploy/`.

Important clarification:

- `mofacts/.deploy/LICENSE` applies to upstream deployment-tooling artifacts included in that subtree.
- It does **not** replace or override the MoFaCTS project license at repository root.

When distributing MoFaCTS, treat root `LICENSE` (`BUSL-1.1`) as the project license, and preserve upstream notices in `.deploy/` for provenance and attribution.



