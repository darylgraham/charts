# PR title check passes after allow-list fix

<!-- Section: 6 · Tasks: 6.1–6.2 · Base: 9193969 -->

Cause of the `startup_failure` confirmed: the repo's Actions allow-list. The Product Owner added `amannn/action-semantic-pull-request@*` and `googleapis/release-please-action@*`; run 47949700619 succeeded. PR #8 now has `conventional-title` and `lint-test` passing. A PR description edit via `gh api -X PATCH .../pulls/8` re-triggers it (`gh pr edit` fails on a Projects classic error). The release-please entry is only exercised once #8 is on main.

6.1 still not done at this check.

## Next

- Product Owner does 6.1; verify with the two `gh api` commands in tasks.md.
- Product Owner squash-merges #8 (blank body, admin bypass for the required approval), then verify the `Release Charts` run: success, no release, no release PR (6.2).
- Then 6.3, 6.4. Do not merge #9 before #8.
- Devlog notes since 9193969 are uncommitted.
