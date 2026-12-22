# Proposal

## Why

The Technitium chart cannot set `ipFamilyPolicy` or `ipFamilies` on its Services, so anyone who wants
dual-stack DNS has to patch the rendered Services with a Flux post-renderer. DNS is the workload where
dual-stack matters most.

## What Changes

- Add optional `ipFamilyPolicy` and `ipFamilies` to the web Service (`service.web`), the DNS Service
  (`service.dns`) and the cluster front Service (`cluster.frontService`).
- Unset by default, so existing installs render exactly as before.
- Unit tests and README documentation.

No **BREAKING** changes: the new keys default to unset.

## Capabilities

### New Capabilities
- `technitium-service-networking`: Which IP families the chart's Services use, and how users choose them.

### Modified Capabilities

None.

## Impact

- `charts/technitium/templates/service.yaml`, `values.yaml`, README, a new unit test suite.
- Ships as `feat(technitium)`, which release-please turns into the next patch release (the chart is below 1.0).
