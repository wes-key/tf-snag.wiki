Releases are cut by merging pull requests. Nothing is tagged or published by hand.

## CLI releases

Before merging a PR, label it with **exactly one** of:

| Label | Bump | For |
|---|---|---|
| `release:patch` | `v1.2.3` → `v1.2.4` | fixes |
| `release:minor` | `v1.2.3` → `v1.3.0` | new flags, task inputs, report fields |
| `release:major` | `v1.2.3` → `v2.0.0` | anything a pipeline has to change for |

Merging it runs the **Release** workflow (`.github/workflows/release.yml`), which:

1. works out the next version from the newest stable `vX.Y.Z` tag
2. tags the merge commit, re-runs vet and tests on it, builds the Linux and Windows binaries, and publishes a GitHub Release marked *latest*, with notes listing the PRs merged since the previous release
3. publishes the Azure DevOps extension
4. updates the README's release badge
5. comments the released version on the PR

A PR without a label releases nothing, so several PRs can land and go out together under the next labelled one.

To release without a PR, run **Release** from the Actions tab on `main` and choose the bump.

## Pre-releases

Push a hyphenated tag by hand. CI builds it and publishes a GitHub pre-release; nothing goes to the Marketplace.

```sh
git tag v1.3.0-dev.1 && git push origin v1.3.0-dev.1
```

A plain `vX.Y.Z` tag pushed by hand fails CI and publishes nothing, so every stable release goes through a PR. Delete one with `git push origin :refs/tags/vX.Y.Z`.

## The extension

The extension's version is independent of the CLI's: `0.<minor>.<patch>`, with the patch one past the newest version on the Marketplace. The major stays `0` because pipelines reference the tasks as `tf-snag@0`. Bump the minor in `extension/vss-extension.json` for a deliberate step.

Details, including the dev channel, are in the [extension README](https://github.com/wes-key/tf-snag/blob/main/extension/README.md).

## Release badge

The README's release badge is a [shields.io endpoint badge](https://shields.io/badges/endpoint-badge) that reads `tf-snag-release.json` from a public gist, which the Release workflow rewrites. It needs the repo variable `GIST_ID` and the secret `GIST_TOKEN`, a fine-grained token with *Gists: Read and write*. Without `GIST_ID` the step is skipped.
