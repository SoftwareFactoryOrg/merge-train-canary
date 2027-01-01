# merge-train-canary

Disposable **public** canary for the SoftwareFactory merge train (ADR-0045), mports-softwarefactory #215 / #218.
It exists so branch protection and required checks can be exercised on the current GitHub plan (ADR-0005).
Nothing here is product code. PRs are opened by the factory agents to prove the train merges only safe, gated
heads; see `docs/runbooks/merge-canary-go-no-go.md` in mports-softwarefactory.

Canary run log: PR opened 2026-12-03T03:24:54Z for the dry-run observation cycle.

Timer-twice run (runbook section 2 step 4): PR opened 2026-12-26T04:58:58Z; two consecutive train runs must merge it exactly once.

Mark-ready test (sfactory-provision #1384): a green draft PR for the factory sweep's dry `--mark-ready` run.
