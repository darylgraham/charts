# Stopped: task 4.1 needs a real cluster

<!-- Section: 4 · Tasks: 4.1 · Base: see `git log` (§3 commit) -->

Sections 1-3 are committed on `change/publish-technitium-chart`. Task 4.1 is human verification. This note
is the only uncommitted file.

Recipe, from the repo root on this branch (uses a throwaway namespace):

```sh
helm install technitium ./charts/technitium -n technitium-test --create-namespace
kubectl -n technitium-test rollout status deploy/technitium
kubectl -n technitium-test get pods            # 1/1 Running, 0 restarts
PW1=$(kubectl -n technitium-test get secret technitium-admin -o jsonpath='{.data.password}' | base64 -d); echo "$PW1"
kubectl -n technitium-test port-forward svc/technitium-web 5380:5380   # log in at http://127.0.0.1:5380 as admin
kubectl -n technitium-test get svc technitium-dns
dig @<EXTERNAL-IP> example.com +short          # returns addresses
helm upgrade technitium ./charts/technitium -n technitium-test
PW2=$(kubectl -n technitium-test get secret technitium-admin -o jsonpath='{.data.password}' | base64 -d)
[ "$PW1" = "$PW2" ] && echo SAME || echo CHANGED
helm uninstall technitium -n technitium-test && kubectl delete namespace technitium-test
```

No LoadBalancer: add `--set service.dns.type=ClusterIP`, then
`kubectl -n technitium-test port-forward svc/technitium-dns 5353:53` and `dig +tcp @127.0.0.1 -p 5353 example.com +short`.

## Next

- Waiting for the user's result: pod Ready, login, DNS query, password `SAME`.
- On PASS: tick 4.1, devlog, commit; whole-change review of `git diff b91bbfe..HEAD`; offer `code-review`.
- On FAIL: get `kubectl describe pod` and logs; add a fix section and agree it with the user.
