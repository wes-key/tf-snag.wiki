tf-snag runs two independent checks, chosen with `-check`: `drift` (the default), `deprecations`, or `all`.

## Drift

Terraform's JSON plan has two lists of changes:

| List | What it is |
|---|---|
| `resource_drift` | differences Terraform found while refreshing state against the real world. **This is drift**: nobody wrote it in `.tf` |
| `resource_changes` | what applying would do, driven by your configuration |

tf-snag leads with drift and lists pending changes underneath for context. Pending changes never trip the exit code.

Each drifted resource is one of:

- **Updated**: changed in place. The changed attributes are listed, e.g. `min_tls_version: "TLS1_2" => "TLS1_0"`
- **Deleted**: gone from the real world but still in state
- **Created**: exists outside Terraform

Deleted and created resources are summarised in one line each, rather than diffed attribute by attribute against nothing.

**Noise is dropped.** Some providers re-emit empty values on every refresh (`tags: null => {}` and similar). An in-place drift whose only differences are these empty-form round trips is not reported: a clean `terraform plan` confirms it is not real drift.

## Deprecations

Deprecation warnings are **not** in `terraform show -json` output. They are diagnostics in the newline-delimited log `terraform plan -json` writes, so this check needs that log:

```sh
terraform plan -out tfplan -json > plan.jsonl
terraform show -json tfplan > plan.json
tf-snag -check all -plan plan.json -plan-log plan.jsonl
```

**One finding per distinct notice.** A deprecation is keyed on its summary and detail. Every place in the configuration that triggers the same notice is grouped under one finding, with each location listed (`address (file:line)`).

![The tf-snag tab's Deprecations view: two notices, one grouping three resources ("fixture_single +2"), each with a Warning badge and first-seen date](images/run-tab-deprecations.png)

*"Argument is deprecated" is triggered by three resources, so it is one finding with the extra sites counted ("+2").*

**Locations are relative to where the plan ran.** If Terraform ran with `-chdir=terraform`, pass `-plan-log-dir terraform` so the paths become repo-relative and links in the run tab and Scans tab resolve.

**Matching is a substring.** A warning counts as a deprecation when its summary or detail contains "deprecat". A provider notice worded differently is missed.

## Where each check appears

| Format | Drift | Deprecations | Pending changes |
|---|---|---|---|
| `text` | ✓ | ✓ | ✓ |
| `json` | ✓ | ✓ | ✓ |
| `markdown` | ✓ | ✓ | ✓ |
| `sarif` | ✓ | ✓ | |
| `teams` | ✓ | ✓ | |
| `junit` | ✓ | | |

See [Output Formats](Output-Formats).
