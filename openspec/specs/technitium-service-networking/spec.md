# technitium-service-networking Specification

## Purpose

Lets users choose the IP families of the Services created by the Technitium chart, such as dual-stack,
without patching rendered manifests.

## Requirements

### Requirement: IP family settings are optional and off by default
The chart SHALL render `ipFamilyPolicy` and `ipFamilies` on a Service only when the user sets them, so a
release installed without them renders the same Services as before.

#### Scenario: Defaults
- **WHEN** the chart is rendered with default values
- **THEN** no Service has `ipFamilyPolicy` or `ipFamilies`

### Requirement: Each Service can be configured
The user SHALL be able to set `ipFamilyPolicy` and `ipFamilies` separately on the web Service
(`service.web`), the DNS Service (`service.dns`) and, when enabled, the cluster front Service
(`cluster.frontService`).

#### Scenario: Dual-stack DNS only
- **WHEN** `service.dns.ipFamilyPolicy` is `PreferDualStack` and the web settings are unset
- **THEN** the DNS Service has `ipFamilyPolicy: PreferDualStack` and the web Service has neither field

#### Scenario: Family order
- **WHEN** `service.dns.ipFamilies` is `[IPv6, IPv4]`
- **THEN** the DNS Service lists `IPv6` before `IPv4`

#### Scenario: Front Service
- **WHEN** clustering and `cluster.frontService` are enabled with `ipFamilyPolicy` set
- **THEN** the `-cluster-dns` Service carries it
