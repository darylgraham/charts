# Design

## Context

See proposal.md. `templates/service.yaml` renders three Services (`-web`, `-dns`, and `-cluster-dns` for the
cluster front). None sets IP family fields.

## Goals / Non-Goals

**Goals:** pass the two Kubernetes fields through, per Service, with no change to default output.

**Non-Goals:** validating the values in the chart (Kubernetes rejects bad ones), changing any other Service
field, or touching clustering behaviour.

## Decisions

- **Per-Service keys, no shared default.** Three places to set, but no merge rules to document, unlike
  `service.labels`. Users who want the same on both Services write it twice.
- **Names match the Kubernetes fields** (`ipFamilyPolicy`, `ipFamilies`), under each existing Service block.
- **Empty means unset.** `""` and `[]` render nothing, which keeps existing renders identical.
- **Rendered with `with`/`toYaml`**, in the same position as `type` so the diff for users is small.

## Risks / Trade-offs

- [Switching a live Service between families can be rejected by Kubernetes, for example changing the primary
  family] -> README notes that the first family of an existing Service cannot be changed.
- [A user keeps the post-renderer as well as the new values] -> harmless, the values are identical.
