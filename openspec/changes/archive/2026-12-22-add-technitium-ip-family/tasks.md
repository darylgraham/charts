# Tasks

## 1. IP family settings

- [x] 1.1 Add `ipFamilyPolicy` and `ipFamilies` (unset by default) to `service.web`, `service.dns` and `cluster.frontService` in `values.yaml` and render them in `templates/service.yaml`; verify default output is identical to before with a render diff, and `helm template` with each key set shows the fields on the right Service only
- [x] 1.2 Add `templates/tests/service-ip-family_test.yaml` covering the four spec scenarios; verify `TEST_EXIT:0`
- [x] 1.3 Document the keys in the chart README (including that an existing Service's first family cannot change); verify the README key table still covers every `values.yaml` key and `GATES_EXIT:0`

## 2. Review fixes: documentation and tests

- [x] 2.1 Say in the `values.yaml` comments and the README that listing two `ipFamilies` needs `ipFamilyPolicy` set to `PreferDualStack` or `RequireDualStack`, or Kubernetes rejects the Service; verify the text is in all three `values.yaml` blocks and the README, and `LINT_EXIT:0`
- [x] 2.2 Add tests that the cluster front Service has neither field by default and does not inherit `service.dns` settings; verify `TEST_EXIT:0`, and that pointing the front template at `service.dns` makes the new test fail

## Workflow follow-up

- Open the PR as `feat(technitium): ...`. It joins the open `technitium` release PR, so merge it before that release PR if it should ship in 0.6.2.
- Archive `publish-technitium-chart` and this change once released.
