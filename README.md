# merge-train-canary

Disposable **public** canary for the SoftwareFactory merge train (ADR-0045), mports-softwarefactory #215 / #218.
It exists so branch protection and required checks can be exercised on the current GitHub plan (ADR-0005).
Nothing here is product code. PRs are opened by the factory agents to prove the train merges only safe, gated
heads; see `docs/runbooks/merge-canary-go-no-go.md` in mports-softwarefactory.

Conflicting canary line.
