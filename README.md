# Animus Task Pack

First-party task workflows for Animus — installable, versioned, released
independently from the CLI binary.

Exports six workflows under the `animus.task/` namespace:

- `animus.task/standard` — implement + review + push + PR
- `animus.task/ui-ux` — adds ux-research / wireframe / mockup-review phases
- `animus.task/quick-fix` — single-phase implement
- `animus.task/gated` — implement + gated review (no auto-merge)
- `animus.task/triage` — evaluate, deduplicate, close obsolete
- `animus.task/refine` — convert vague tasks to acceptance-criteria

Depends on `animus.review >= 0.1.0` for the review-cycle sub-workflow.

## Install

```bash
animus pack install --name animus.task
# or for local dev:
animus pack install --path /path/to/animus-pack-task
```

## Compatibility

- `animus_core >= 0.1.0`
- `workflow_schema v2`, `subject_schema v2`

## License

Elastic License 2.0
