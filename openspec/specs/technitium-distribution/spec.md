# technitium-distribution Specification

## Purpose

Defines what users get from the Technitium DNS Server chart published by this repository: its releases,
licence, documentation and security warnings.

## Requirements

### Requirement: Chart is published from this repository
The `technitium` chart SHALL be released through the repository's release pipeline and installable from
its Helm repository.

#### Scenario: First release
- **WHEN** the change is merged to `main`
- **THEN** a release PR for `technitium` with a version higher than `0.6.1` is opened, and merging it
  adds the chart to the Helm repository index

### Requirement: Package contains only chart content
The packaged chart SHALL render and install without including any unit test suite.

#### Scenario: Packaged chart
- **WHEN** the chart is packaged
- **THEN** the archive holds no test suite files and `helm template` of the archive succeeds with
  default values

### Requirement: Upstream licence and provenance are preserved
The packaged chart SHALL include the upstream MIT licence with its copyright notice, and its README SHALL
state where the chart came from.

#### Scenario: Inspecting a published package
- **WHEN** a user unpacks the published chart
- **THEN** it contains a `LICENSE` file naming `Shane & Contributors`, and the README names the upstream
  repository

### Requirement: Installation and configuration are documented
The chart README SHALL explain how to install the chart, how to get the admin password, and what each
top-level `values.yaml` key configures.

#### Scenario: New user
- **WHEN** a user follows the README from adding the Helm repository
- **THEN** it gives the install command and a command that prints the admin password

### Requirement: Clustering risk is disclosed
The chart README SHALL warn, before any clustering instructions, that enabling clustering sends
administrator passwords without verifying TLS certificates and may send them over plain HTTP, and that
clustering is off by default.

#### Scenario: Considering clustering
- **WHEN** a user reads how to set `cluster.enabled`
- **THEN** they have already been shown the warning
