**tf-snag** reads the plan Terraform already produced and tells you which resources changed **outside Terraform**: the storage account someone loosened in the portal, the tag a script stripped, the NSG rule added by hand. It also reports the deprecation warnings buried in the plan log.

It is a single CLI that runs anywhere. In Azure DevOps it goes further, with optional pipeline tasks, a run tab, Boards work items, a wiki exceptions register and Teams alerts.

![The tf-snag tab on an Azure DevOps pipeline run, listing nine resources changed outside Terraform with their module, change type and first-seen date](images/run-tab-drift.png)

## Start here

- **[Getting Started](Getting-Started)**: install, first run, and a minimal pipeline
- **[CLI Reference](CLI-Reference)**: every flag, exit codes and environment variables

## How it works

- **[Drift and Deprecations](Drift-and-Deprecations)**: what counts as drift, and how deprecations are found
- **[Retirements](Retirements)**: which resources sit on a published Azure retirement notice, and how long you have left
- **[Output Formats](Output-Formats)**: text, JSON, markdown, SARIF, JUnit and Teams
- **[Baselines and Provenance](Baselines-and-Provenance)**: tracking findings across runs: new, updated, absent and first seen
- **[Ignoring Findings](Ignoring-Findings)**: ignore files and inline comments

## Integrations

- **[Azure DevOps Pipelines](Azure-DevOps-Pipelines)**: the extension's tasks and run tab, or the CLI on its own
- **[Work Items](Work-Items)**: one Azure Boards work item per finding, kept up to date
- **[Exceptions Register](Exceptions-Register)**: every ignore rule, published to an Azure DevOps wiki
- **[Microsoft Teams](Microsoft-Teams)**: an Adaptive Card when something new appears

## Project

- **[Releasing](Releasing)**: how the CLI and the extension are released
- [Source and issues](https://github.com/wes-key/tf-snag)
