# NetworkPolicy Reconciliation & Drift Tests — What We Test and How

A reviewer's guide to the specs in `test/e2e/operator.go`. Traffic-blocking specs are covered separately; this document covers the reconciliation and drift-recovery specs only.

## Object under test

One NetworkPolicy: `run-once-duration-override-operand` in namespace `openshift-run-once-duration-override-operator` — the deny-all policy the operator deploys. These specs prove the operator keeps it correct no matter how it gets broken.

`setupOperator` already waits for this policy to exist before any spec runs, so every spec starts from a known-good state.

## One helper defines "correct"

`verifyExpectedNetworkPolicySpec` is the single source of truth, reused by every spec:

- `PolicyTypes` = `[Ingress, Egress]`
- pod selector label `runoncedurationoverride=true`
- zero ingress rules, zero egress rules
- *(planned)* controller ownerReference to the operator CR `cluster`

Because every recovery spec ends with this check, we always prove the policy came back **correct** — not just back.

## Spec walkthrough

### Context: `NetworkPolicy Reconciliation` (operator running)

**1. `should revert all patched fields`**
- **How:** `patchAndExpectRevert(mutate, check)`. The `mutate` function breaks all four spec fields at once (via `patchNetworkPolicy`: Get → mutate → Update): adds a fake ingress rule (TCP/9999), a fake egress rule (CIDR `0.0.0.0/0`), flips the selector label to `"false"`, and empties `PolicyTypes`.
- **Assert:** `Eventually` (30 s, 2 s polls) all four fields match expected values again.
- **Proves:** spec drift is reverted completely, not partially.

**2. `should recreate a deleted NetworkPolicy`**
- **How:** delete the policy.
- **Assert:** `Eventually` a `Get` succeeds **and** `DeletionTimestamp` is nil. The nil check guarantees we are looking at the freshly recreated object, not the old one mid-deletion.
- **Proves:** deletion is recovered.

**3. `should recreate the NetworkPolicy with the correct spec`**
- **How:** read-only; no arrangement.
- **Assert:** `verifyExpectedNetworkPolicySpec` passes.
- **Proves:** the baseline invariant, standalone.

### Context: `NetworkPolicy Config Drift Recovery` (operator stopped)

**4. `should reconcile a tampered policy after operator restart`**
- **Arrange:** `g.DeferCleanup` scales the operator back to 1 — it runs even when the spec fails, so the suite is never left with a stopped operator.
- **How (`g.By` steps):** `scaleOperator(0)` → wait until operator pods are gone → tamper the same fields as spec 1 → `scaleOperator(1)` → wait for `ReadyReplicas ≥ 1`.
- **Assert:** `Eventually` the tampered fields are gone, then the full spec verify.
- **Proves:** drift that accumulates while the operator is down is corrected when it starts again.

## Planned additions (same style, same helpers)

1. **Safety net in spec 4:** after tampering at 0 replicas, assert the tamper is *still present* after 15 s, before scaling up. No operator is running, so nothing can revert it — this step proves the spec would fail if reconciliation were broken, so a pass means something.
2. **New spec `should recreate a deleted NetworkPolicy after operator restart`:** scale 0 → delete → scale 1 → assert recreate with correct spec. Covers the one drift shape not tested today (deletion while down).
3. **OwnerReference check in `verifyExpectedNetworkPolicySpec`** (three lines): if the policy ever loses its ownerReference, the operator's watch stops seeing it — recovery would silently stop working while these specs stay green. Adding it to the one shared helper covers every spec at once.
4. *(optional)* **New spec `should not rewrite an unchanged NetworkPolicy`:** record `resourceVersion`, force one reconcile, assert it is unchanged — proves the operator doesn't churn writes when nothing is wrong.

## Rules the test code follows

- **Every mutation is undone.** `DeferCleanup` restores operator replicas and deletes anything created; tampered fields are reverted by the operator itself.
- **Timeouts match the mechanism.** Live fixes are watch-driven (seconds in practice) → 30 s. Operator scale-up is a rollout → 2–3 min. No spec ever waits on the operator's slow periodic re-sync (hours).
- **Specs are independent and re-runnable:** serial + suite-tagged, each starting from the verified-good state.
