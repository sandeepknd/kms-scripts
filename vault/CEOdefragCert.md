# CEO Defrag Controller: Complete Analysis

## Table of Contents

- [1. Defragmentation Trigger Conditions](#1-defragmentation-trigger-conditions)
  - [1.1 Gate 1: Is Defrag Enabled?](#11-gate-1-is-defrag-enabled)
  - [1.2 Gate 2: Cluster Health](#12-gate-2-cluster-health)
  - [1.3 Gate 3: Fragmentation Threshold](#13-gate-3-fragmentation-threshold)
  - [1.4 Decision Flowchart](#14-decision-flowchart)
- [2. Defrag Execution Path](#2-defrag-execution-path)
  - [2.1 Cycle Management](#21-cycle-management)
  - [2.2 Defrag Ordering Strategy](#22-defrag-ordering-strategy)
  - [2.3 Leader Transfer Before Defrag](#23-leader-transfer-before-defrag)
  - [2.4 Defrag Execution](#24-defrag-execution)
  - [2.5 Failure Handling and Degraded Condition](#25-failure-handling-and-degraded-condition)
  - [2.6 Timing Parameters](#26-timing-parameters)
  - [2.7 Concrete Example: 3-Member HA Cluster](#27-concrete-example-3-member-ha-cluster)
- [3. Communication Channels](#3-communication-channels)
  - [3.1 Direct etcd gRPC Channel](#31-direct-etcd-grpc-channel)
  - [3.2 Kubernetes API Channel (via kube-apiserver)](#32-kubernetes-api-channel-via-kube-apiserver)
- [4. Authentication Deep Dive](#4-authentication-deep-dive)
  - [4.1 etcd Authentication: Mutual TLS (mTLS)](#41-etcd-authentication-mutual-tls-mtls)
  - [4.2 kube-apiserver Authentication: Bearer Token (JWT)](#42-kube-apiserver-authentication-bearer-token-jwt)
  - [4.3 ServiceAccount Purpose](#43-serviceaccount-purpose)
  - [4.4 mTLS vs Bearer Token Comparison](#44-mtls-vs-bearer-token-comparison)
- [5. kubeconfig and Authentication Methods](#5-kubeconfig-and-authentication-methods)
  - [5.1 kubeconfig Structure](#51-kubeconfig-structure)
  - [5.2 Authentication Variants in kubeconfig](#52-authentication-variants-in-kubeconfig)
  - [5.3 Kubernetes/OpenShift Authentication Methods Overview](#53-kubernetesopenshift-authentication-methods-overview)
- [6. Verifying Defrag State on a Live Cluster](#6-verifying-defrag-state-on-a-live-cluster)
- [7. Static Pod Revision Rollout Flow](#7-static-pod-revision-rollout-flow)
  - [7.1 The Five Controllers in the Pipeline](#71-the-five-controllers-in-the-pipeline)
  - [7.2 Step 1: Config Change Detection — ConfigObserver](#72-step-1-config-change-detection--configobserver)
  - [7.3 Step 2: Pod Template Rendering — TargetConfigController](#73-step-2-pod-template-rendering--targetconfigcontroller)
  - [7.4 Step 3: Revision Creation — RevisionController](#74-step-3-revision-creation--revisioncontroller)
  - [7.5 Step 4: Node Installation — InstallerController](#75-step-4-node-installation--installercontroller)
  - [7.6 Step 5: Status Reporting](#76-step-5-status-reporting)
  - [7.7 Failure Handling](#77-failure-handling)
  - [7.8 End-to-End Timeline Example](#78-end-to-end-timeline-example)
  - [7.9 Monitoring Revision Rollout](#79-monitoring-revision-rollout)
- [8. Config Reconciliation Mechanism](#8-config-reconciliation-mechanism)
  - [8.1 The ConfigObserver as Config Reconciler](#81-the-configobserver-as-config-reconciler)
  - [8.2 What Triggers Reconciliation](#82-what-triggers-reconciliation)
  - [8.3 Observer Functions](#83-observer-functions)
  - [8.4 Cascading Reconciliation Chain](#84-cascading-reconciliation-chain)
  - [8.5 Self-Healing Properties](#85-self-healing-properties)
- [9. Design Patterns](#9-design-patterns)
  - [9.1 Builder Pattern](#91-builder-pattern-primary-architectural-pattern)
  - [9.2 Factory Method Pattern](#92-factory-method-pattern)
  - [9.3 Strategy Pattern](#93-strategy-pattern)
  - [9.4 Observer / Listener Pattern](#94-observer--listener-pattern)
  - [9.5 Decorator / Wrapper Pattern](#95-decorator--wrapper-pattern)
  - [9.6 Interface Segregation](#96-interface-segregation-fine-grained-interfaces)
  - [9.7 Singleton Pattern](#97-singleton-pattern)
  - [9.8 Chain of Responsibility / Pipeline Pattern](#98-chain-of-responsibility--pipeline-pattern)
  - [9.9 Pattern Summary](#99-pattern-summary)

---

## 1. Defragmentation Trigger Conditions

The defrag controller's `sync` method is invoked on a periodic resync (~11 minutes). Three layers of gates must pass before any defragmentation happens.

### 1.1 Gate 1: Is Defrag Enabled?

Checked in `checkDefragEnabled()` (`defragcontroller.go:107`).

#### 1.1a Manual Disable ConfigMap

If a ConfigMap named `etcd-disable-defrag` exists in the `openshift-etcd-operator` namespace, defrag is unconditionally disabled:

```go
// defragcontroller.go:108-116
disableConfigMap, err := c.configmapLister.ConfigMaps(operatorclient.OperatorNamespace).Get(defragDisableConfigmapName)
if disableConfigMap != nil {
    klog.V(4).Infof("Defrag controller disabled manually via configmap: %s/%s", ...)
    return false, c.ensureControllerDisabledCondition(ctx, operatorv1.ConditionTrue, recorder)
}
```

#### 1.1b Topology Check

Defrag is only allowed on multi-node topologies:

```go
// defragcontroller.go:124-126
if !(controlPlaneTopology == configv1.HighlyAvailableTopologyMode ||
    controlPlaneTopology == configv1.HighlyAvailableArbiterMode ||
    controlPlaneTopology == configv1.DualReplicaTopologyMode) {
    return false, c.ensureControllerDisabledCondition(ctx, operatorv1.ConditionTrue, recorder)
}
```

| Allowed Topology | Meaning |
|---|---|
| `HighlyAvailableTopologyMode` | Standard 3+ control-plane nodes |
| `HighlyAvailableArbiterMode` | HA with arbiter node |
| `DualReplicaTopologyMode` | Two-node with fencing |

Single-node (SNO) and external topologies are excluded.

### 1.2 Gate 2: Cluster Health

Before evaluating fragmentation, the controller checks that **every** etcd member is healthy:

```go
// defragcontroller.go:150-156
memberHealth, err := c.memberLister.MemberHealth(ctx)
if !etcdcli.IsClusterHealthy(memberHealth) {
    return fmt.Errorf("cluster is unhealthy: %s", memberHealth.Status())
}
```

`IsClusterHealthy` returns `false` if **any** member is unhealthy. Even a single unhealthy member blocks defrag for the entire cluster.

Additionally, **learner members** and **unstarted members** (no `ClientURLs`) are filtered out:

```go
// defragcontroller.go:170-172
if member.IsLearner || len(member.ClientURLs) == 0 {
    continue
}
```

### 1.3 Gate 3: Fragmentation Threshold

Each member must meet **both** criteria simultaneously:

```go
// defragcontroller.go:332-338
func isEndpointBackendFragmented(member *etcdserverpb.Member, endpointStatus *clientv3.StatusResponse) bool {
    fragmentedPercentage := checkFragmentationPercentage(endpointStatus.DbSize, endpointStatus.DbSizeInUse)
    return fragmentedPercentage >= maxFragmentedPercentage && endpointStatus.DbSize >= minDefragBytes
}
```

| Condition | Threshold | Constant |
|---|---|---|
| Fragmentation ≥ **45%** | `(DbSize - DbSizeInUse) / DbSize × 100` | `maxFragmentedPercentage = 45` |
| Database size ≥ **100 MB** | `DbSize ≥ 100 * 1024 * 1024` | `minDefragBytes = 100 * 1024 * 1024` |

The fragmentation formula:

```go
// defragcontroller.go:340-343
func checkFragmentationPercentage(ondisk, inuse int64) float64 {
    diff := float64(ondisk - inuse)
    fragmentedPercentage := (diff / float64(ondisk)) * 100
    return math.Round(fragmentedPercentage*100) / 100
}
```

A member with 80% fragmentation but only 50 MB on disk **will not** be defragged. Similarly, a 500 MB database with only 10% fragmentation will be skipped.

### 1.4 Decision Flowchart

```
sync()
 │
 ├─ ConfigMap "etcd-disable-defrag" exists? ──→ SKIP (disabled)
 │
 ├─ Topology ∉ {HA, HA-Arbiter, DualReplica}? ──→ SKIP (disabled)
 │
 ├─ Any etcd member unhealthy? ──→ SKIP (return error)
 │
 ├─ For each member (excluding learners/unstarted):
 │    fragmentation ≥ 45% AND dbSize ≥ 100MB? ──→ Add to defragTargets
 │
 ├─ No targets? ──→ SKIP (nothing to do)
 │
 ├─ Sort: followers-most-fragmented-first, leader last
 │
 ├─ If target is leader → move leadership to least-fragmented follower, requeue
 │
 └─ Defragment first target → requeue after 10s settle time
```

---

## 2. Defrag Execution Path

Once all gates pass, execution enters `runDefrag()`.

### 2.1 Cycle Management

The controller maintains a **defrag cycle** using `c.defragTargets` — it only defrags **one member per sync**:

- **New cycle** (`len(c.defragTargets) == 0`): All members are evaluated via `isEndpointBackendFragmented` and qualifying members are added to `defragTargets`.
- **In-progress cycle**: Existing targets are re-validated — any target whose fragmentation has dropped below the threshold is removed from the list. This prevents unnecessary work if compaction naturally reclaimed space between syncs.

```go
// defragcontroller.go:193-203
if !isNewCycle {
    c.defragTargets = slices.DeleteFunc(c.defragTargets, func(targetID uint64) bool {
        statusMember, has := statusMembers[targetID]
        if !has {
            return true
        }
        return !isEndpointBackendFragmented(statusMember.Member, statusMember.Status)
    })
}
```

### 2.2 Defrag Ordering Strategy

When multiple members need defrag, they are sorted:

```go
// defragcontroller.go:218-226
slices.SortFunc(c.defragTargets, func(a, b uint64) int {
    aIsLeader, bIsLeader := statusMembers[a].IsLeader(), statusMembers[b].IsLeader()
    if aIsLeader && !bIsLeader {
        return 1
    } else if !aIsLeader && bIsLeader {
        return -1
    }
    return sortByMostFragmented(statusMembers[a], statusMembers[b])
})
```

1. **Followers first**, sorted by most fragmented first.
2. **Leader last** — when the leader is the target, the controller proactively moves leadership before defragging.

### 2.3 Leader Transfer Before Defrag

When the defrag target is the leader, the controller moves leadership to minimize churn:

```go
// defragcontroller.go:235-257
if defragTarget.IsLeader() && len(statusMembers) > 1 {
    // Collect followers, sort by least fragmented
    slices.SortFunc(followers, sortByLeastFragmented)

    // Try each follower as new leader candidate
    for _, newLeader := range followers {
        err := c.leaderMover.MoveLeader(ctx, defragTargetMember, newLeader.Member.ID)
        if err != nil {
            recorder.Warningf("DefragControllerLeaderTransferAttemptFailed", ...)
            continue
        }
        // On success: requeue after settle time, defrag on next sync
        syncCtx.Queue().AddAfter(syncCtx.QueueKey(), c.defragSettleTime)
        return nil
    }
    // If all transfers fail: proceed with in-place leader defrag
}
```

The `MoveLeader` call is a **direct gRPC call** to etcd's `MoveLeader` RPC:

```go
// etcdcli.go:253-267
func (g *etcdClientGetter) MoveLeader(ctx context.Context, leader *etcdserverpb.Member, toMember uint64) error {
    cli, err := newEtcdClientWithClientOpts([]string{leader.ClientURLs[0]}, false)
    // ...
    _, err = cli.MoveLeader(ctx, toMember)
    return err
}
```

The MoveLeader API requires the request to be sent to the current leader. A dedicated client is created to the leader's URL to ensure correctness.

### 2.4 Defrag Execution

The actual defragmentation creates a **fresh, dedicated etcd client** to the target member:

```go
// etcdcli.go:489-508
func (g *etcdClientGetter) Defragment(ctx context.Context, member *etcdserverpb.Member) (*clientv3.DefragmentResponse, error) {
    cli, err := newEtcdClientWithClientOpts([]string{member.ClientURLs[0]}, false, WithDialTimeout(DefragDialTimeout))
    // ...
    resp, err := cli.Defragment(ctx, member.ClientURLs[0])
    return resp, nil
}
```

On success:
1. Reset `numDefragFailures` to 0.
2. Clear `DefragControllerDegraded` condition.
3. Remove the completed member from `defragTargets`.
4. Requeue after 10s settle time for the next target.

```go
// defragcontroller.go:272-279
recorder.Eventf("DefragControllerDefragmentSuccess", ...)
c.numDefragFailures = 0
c.clearDegraded(ctx, recorder)
c.defragTargets = c.defragTargets[1:]
syncCtx.Queue().AddAfter(syncCtx.QueueKey(), c.defragSettleTime)
```

### 2.5 Failure Handling and Degraded Condition

On defrag failure:

```go
// defragcontroller.go:261-270
if _, err := c.defragClient.Defragment(ctx, defragTargetMember); err != nil {
    c.numDefragFailures++
    if c.numDefragFailures >= maxDefragFailuresBeforeDegrade {
        c.setDegraded(ctx, recorder)
    }
    syncCtx.Queue().AddAfter(syncCtx.QueueKey(), c.defragSettleTime)
    return nil
}
```

If defrag fails **3 or more times** consecutively (`maxDefragFailuresBeforeDegrade = 3`), the controller sets `DefragControllerDegraded` to `True`. A single success resets the counter and clears the condition.

### 2.6 Timing Parameters

| Parameter | Value | Purpose |
|---|---|---|
| `compactionInterval` | 10 min | etcd's own compaction interval |
| Resync period | **11 min** (`compactionInterval + 1 min`) | Sync just after compaction for maximum benefit |
| `defragSettleTime` | **10 sec** | Delay after leader transfer or defrag before next action |
| Liveness check timeout | **31 min** (`3 × compactionInterval + 1 min`) | Controller marked dead if no sync for ~31 min |
| `maxDefragFailuresBeforeDegrade` | **3** | Consecutive failures before setting Degraded |

### 2.7 Concrete Example: 3-Member HA Cluster

Imagine all 3 members are ≥45% fragmented and ≥100MB:

| Sync # | What happens |
|---|---|
| **Sync 1** | New cycle. All 3 added to `defragTargets`. Sorted: `[follower-A(55%), follower-B(50%), leader-C(48%)]`. Defrag **follower-A**. Requeue in 10s. |
| **Sync 2** | Mid-cycle. Re-validate targets (B and C still qualify). Defrag **follower-B**. Requeue in 10s. |
| **Sync 3** | Mid-cycle. Only leader-C remains. **Move leadership** from C to A (least fragmented). Requeue in 10s. |
| **Sync 4** | C is now a follower. Defrag **C**. Requeue in 10s. |
| **Sync 5** | `defragTargets` is empty → new cycle evaluation. Nobody qualifies → "Defrag skipped". |

---

## 3. Communication Channels

The cluster-etcd-operator uses **two distinct communication channels**: a direct gRPC connection to etcd and the Kubernetes API via kube-apiserver.

```
┌─────────────────────────────────┐
│  cluster-etcd-operator          │
│                                 │
│  Uses TWO communication         │
│  channels:                      │
└──────┬──────────┬───────────────┘
       │          │
       │          │  ② Direct gRPC (port 2379)
       │          │     - MoveLeader
       │          │     - Defragment
       │          │     - MemberList / MemberHealth
       │          │     - Status
       │          │     (mTLS via etcd client certs)
       │          │
       │          ▼
       │     ┌──────────┐
       │     │   etcd   │  (the operand)
       │     │ :2379    │
       │     └──────────┘
       │          ▲
       │          │  (etcd storage backend)
       │          │
       ▼          │
  ┌──────────────────┐
  │ kube-apiserver   │
  │ :6443            │
  └──────────────────┘
  ① Kubernetes API
     - Read/write ConfigMaps, Secrets
     - Watch Nodes, Infrastructure CR
     - Update operator status conditions
     (ServiceAccount token auth)
```

### 3.1 Direct etcd gRPC Channel

The etcd client is constructed with direct etcd endpoints (member IPs on port 2379):

```go
// etcdcli.go:107-111
tlsInfo := transport.TLSInfo{
    CertFile:      "/var/run/secrets/etcd-client/tls.crt",
    KeyFile:       "/var/run/secrets/etcd-client/tls.key",
    TrustedCAFile: "/var/run/configmaps/etcd-ca/ca-bundle.crt",
}
```

```go
// etcdcli.go:124-131
cfg := &clientv3.Config{
    DialOptions: dialOptions,
    Endpoints:   endpoints,   // e.g., https://10.0.0.5:2379
    DialTimeout: clientOpts.dialTimeout,
    TLS:         tlsConfig,
}
```

Operations that use this channel:
- `MoveLeader` — transfer etcd leadership
- `Defragment` — compact the backend database
- `MemberList` — list all etcd cluster members
- `MemberHealth` — health check all members
- `Status` — get DbSize, DbSizeInUse, leader ID

### 3.2 Kubernetes API Channel (via kube-apiserver)

Four types of interactions go through kube-apiserver:

#### 3.2a ConfigMap Read (cached via informer)

```go
// defragcontroller.go:108
disableConfigMap, err := c.configmapLister.ConfigMaps(operatorclient.OperatorNamespace).Get(defragDisableConfigmapName)
```

Backed by a shared informer performing `LIST + WATCH`:
```
GET /api/v1/namespaces/openshift-etcd-operator/configmaps         (initial LIST)
GET /api/v1/namespaces/openshift-etcd-operator/configmaps?watch=1 (ongoing WATCH)
```

The `Get()` call reads from the **local in-memory cache** — no API call per sync.

#### 3.2b Infrastructure CR Read (cached via informer)

```go
// ceohelpers/control_plane_topology.go:16-27
func GetControlPlaneTopology(infraLister configv1listers.InfrastructureLister) (configv1.TopologyMode, error) {
    infraData, err := infraLister.Get(InfrastructureClusterName)
    return infraData.Status.ControlPlaneTopology, nil
}
```

Also cached via informer:
```
GET /apis/config.openshift.io/v1/infrastructures         (initial LIST)
GET /apis/config.openshift.io/v1/infrastructures?watch=1 (ongoing WATCH)
```

#### 3.2c Operator Status Updates (live API calls)

Three status update sites:

- `ensureControllerDisabledCondition` — sets `DefragControllerDisabled` to True/False
- `setDegraded` — sets `DefragControllerDegraded` to True after ≥3 failures
- `clearDegraded` — sets `DefragControllerDegraded` to False on success

All use `v1helpers.UpdateStatus`, which performs a **read-modify-write** cycle:
```
GET  /apis/operator.openshift.io/v1/etcds/cluster          (read current state)
PUT  /apis/operator.openshift.io/v1/etcds/cluster/status    (write updated conditions)
```

These are **live API calls** on every invocation (not cached).

#### 3.2d Event Recording (live API calls)

9 event recording sites in the controller (`recorder.Eventf`, `recorder.Warningf`):
```
POST /api/v1/namespaces/openshift-etcd-operator/events
```

#### Summary of kube-apiserver interactions

| Interaction | API Resource | Verb | Frequency |
|---|---|---|---|
| ConfigMap check | `configmaps` in `openshift-etcd-operator` | **Cached** (WATCH) | Every sync (~11m), read from cache |
| Topology check | `infrastructures.config.openshift.io/cluster` | **Cached** (WATCH) | Every sync (~11m), read from cache |
| Status condition update | `etcds.operator.openshift.io/cluster/status` | **Live** GET+PUT | Only when condition changes |
| Event recording | `events` in `openshift-etcd-operator` | **Live** POST/PATCH | On each defrag action or error |

Reads are cheap (served from local informer cache). Writes are targeted (only when actual state changes or events occur).

---

## 4. Authentication Deep Dive

### 4.1 etcd Authentication: Mutual TLS (mTLS)

The operator uses **mutual TLS** to authenticate with etcd. This is the classic 3-cert model:

| Component | File Path in Pod | Purpose |
|---|---|---|
| **CA cert** | `/var/run/configmaps/etcd-ca/ca-bundle.crt` | Verify etcd server's certificate |
| **Client cert** (public key) | `/var/run/secrets/etcd-client/tls.crt` | Operator's identity presented to etcd |
| **Client private key** | `/var/run/secrets/etcd-client/tls.key` | Proves operator owns the client cert |

The mTLS handshake:

```
Operator ──── ClientHello ────────────────────→ etcd
         ←─── ServerHello + server cert ─────── 
         (operator verifies server cert against ca-bundle.crt)
         ──── client cert (tls.crt) ──────────→
         (etcd verifies client cert against its own CA)
         ──── proves ownership via tls.key ───→
         ←─── TLS session established ────────
         ──── gRPC: MoveLeader / Defragment ──→
```

etcd has no RBAC system — its only access control is "is this client certificate signed by my trusted CA?" If yes, the client gets full access.

### 4.2 kube-apiserver Authentication: Bearer Token (JWT)

The operator authenticates to kube-apiserver using a **ServiceAccount JWT token**, not mTLS.

#### How the token is obtained

The operator pod is deployed with `serviceAccountName: etcd-operator` (in `manifests/0000_20_etcd-operator_06_deployment.yaml`). Kubernetes auto-mounts a projected token:

```
/var/run/secrets/kubernetes.io/serviceaccount/token    ← JWT bearer token
/var/run/secrets/kubernetes.io/serviceaccount/ca.crt   ← kube-apiserver CA certificate
```

#### How the token is used

The library-go framework picks it up via `rest.InClusterConfig()`:

```go
// vendor/k8s.io/client-go/rest/config.go:543-573
func InClusterConfig() (*Config, error) {
    const (
        tokenFile  = "/var/run/secrets/kubernetes.io/serviceaccount/token"
        rootCAFile = "/var/run/secrets/kubernetes.io/serviceaccount/ca.crt"
    )
    host, port := os.Getenv("KUBERNETES_SERVICE_HOST"), os.Getenv("KUBERNETES_SERVICE_PORT")

    token, err := os.ReadFile(tokenFile)

    return &Config{
        Host:            "https://" + net.JoinHostPort(host, port),
        TLSClientConfig: tlsClientConfig,
        BearerToken:     string(token),
        BearerTokenFile: tokenFile,
    }, nil
}
```

Every HTTP request includes:
```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6...
```

#### What the JWT contains

The ServiceAccount token is a signed JWT with three parts: header, payload, signature.

**Header:**
```json
{
  "alg": "RS256",
  "kid": "<key-id>"
}
```

**Payload:**
```json
{
  "aud": ["https://kubernetes.default.svc"],
  "iss": "https://kubernetes.default.svc",
  "sub": "system:serviceaccount:openshift-etcd-operator:etcd-operator",
  "kubernetes.io": {
    "namespace": "openshift-etcd-operator",
    "serviceaccount": {
      "name": "etcd-operator",
      "uid": "<uid>"
    }
  },
  "exp": <expiration>,
  "iat": <issued-at>
}
```

kube-apiserver verifies the JWT signature using its own public key, extracts the identity, and applies RBAC.

#### RBAC: cluster-admin

The `etcd-operator` ServiceAccount is bound to `cluster-admin`:

```yaml
# manifests/0000_20_etcd-operator_04_clusterrolebinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:openshift:operator:etcd-operator
roleRef:
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  namespace: openshift-etcd-operator
  name: etcd-operator
```

#### Complete authentication flow

```
┌─────────────────────────────────────────────────────────┐
│  Operator Pod (namespace: openshift-etcd-operator)      │
│                                                         │
│  ServiceAccount: etcd-operator                          │
│                                                         │
│  Auto-mounted:                                          │
│   /var/run/secrets/kubernetes.io/serviceaccount/token    │
│   /var/run/secrets/kubernetes.io/serviceaccount/ca.crt   │
│                                                         │
│  rest.InClusterConfig() reads these ──┐                 │
│                                       │                 │
│  Every API call:                      ▼                 │
│   Authorization: Bearer <SA token>                      │
└───────────────────────┬─────────────────────────────────┘
                        │  HTTPS (port 443/6443)
                        ▼
┌─────────────────────────────────────────────────────────┐
│  kube-apiserver                                         │
│                                                         │
│  1. Validates JWT token signature                       │
│  2. Resolves identity:                                  │
│     system:serviceaccount:openshift-etcd-operator:      │
│       etcd-operator                                     │
│  3. RBAC check via ClusterRoleBinding:                  │
│     etcd-operator → cluster-admin  ✅                    │
│  4. Request authorized                                  │
└─────────────────────────────────────────────────────────┘
```

### 4.3 ServiceAccount Purpose

A **ServiceAccount** is a Kubernetes-native identity for processes running inside pods (as opposed to human users).

| Function | How |
|---|---|
| **Identity** | The pod gets a distinct identity like `system:serviceaccount:openshift-etcd-operator:etcd-operator` |
| **Authentication** | A signed JWT token is auto-mounted into the pod |
| **Authorization** | RBAC rules bind to the ServiceAccount (e.g., `etcd-operator` → `cluster-admin`) |
| **Scoping** | Each SA is namespaced — two different namespaces can have an SA with the same name but different permissions |
| **Image pull secrets** | SAs can have `imagePullSecrets` for pulling container images from private registries |

Every namespace has a `default` ServiceAccount. If you don't specify `serviceAccountName` in a pod spec, it uses `default`, which typically has no permissions beyond basic discovery.

### 4.4 mTLS vs Bearer Token Comparison

| Aspect | Bearer Token (JWT) | Mutual TLS (mTLS) |
|---|---|---|
| **What proves identity** | A signed JSON token (something you *have*) | A private key + certificate (cryptographic proof) |
| **Stolen credential impact** | Anyone with the token can impersonate the client until it expires | Attacker needs the private key file — harder to exfiltrate |
| **On the wire** | Token sent in every HTTP request as `Authorization: Bearer <token>` | Identity proven during TLS handshake — never sent in application layer |
| **Replay attack** | If intercepted, token can be reused | Private key never leaves the client — nothing to replay |
| **Expiration/rotation** | Token expires (projected tokens auto-rotate ~1hr) | Certificates expire (CEO rotates etcd certs periodically) |
| **Revocation** | kube-apiserver can reject tokens if the SA is deleted | Must revoke the CA or use CRLs (harder) |
| **Complexity** | Simple — just a string in a header | Complex — requires PKI infrastructure (CA, cert signing, distribution) |

#### Why Kubernetes uses JWT for pods

- **Simplicity at scale** — managing per-pod client certificates would be a massive PKI burden.
- **Automatic rotation** — projected tokens are rotated by the kubelet automatically.
- **Fine-grained identity** — JWT payload contains structured claims (namespace, SA name, UID, audience).
- **Easy revocation** — delete the ServiceAccount and all its tokens become invalid.

#### Why etcd uses mTLS

- **etcd has no RBAC system** — its only access control is certificate validation.
- **Security criticality** — etcd stores all cluster state including Secrets.
- **etcd predates Kubernetes** — mTLS was the standard approach for distributed KV stores.

#### Side-by-side in the operator pod

```
┌─────────────────────────────────────────────────────────┐
│              cluster-etcd-operator pod                   │
├─────────────────────────┬───────────────────────────────┤
│  → kube-apiserver       │  → etcd (direct gRPC)        │
│                         │                               │
│  Auth: Bearer Token     │  Auth: Mutual TLS (mTLS)     │
│  (JWT in HTTP header)   │  (3 certs in TLS handshake)  │
│                         │                               │
│  Token:                 │  CA:   /var/run/configmaps/   │
│   /var/run/secrets/     │         etcd-ca/ca-bundle.crt │
│    kubernetes.io/       │  Cert: /var/run/secrets/      │
│    serviceaccount/token │         etcd-client/tls.crt   │
│                         │  Key:  /var/run/secrets/      │
│  CA (server verify):    │         etcd-client/tls.key   │
│   /var/run/secrets/     │                               │
│    kubernetes.io/       │                               │
│    serviceaccount/ca.crt│                               │
└─────────────────────────┴───────────────────────────────┘
```

---

## 5. kubeconfig and Authentication Methods

### 5.1 kubeconfig Structure

A kubeconfig is a YAML file with three sections:

```
kubeconfig
├── clusters[]      → WHERE to connect (server URL + how to trust it)
├── users[]         → WHO you are (credentials)
└── contexts[]      → Binds a cluster + user + default namespace together
    current-context → Which context is active
```

Example from a typical OpenShift cluster (mTLS variant):

```yaml
clusters:
- cluster:
    certificate-authority-data: <base64 CA cert>  # verifies apiserver TLS
    server: https://api.mycluster.example.com:6443
  name: mycluster

users:
- name: admin
  user:
    client-certificate-data: <base64 cert>   # CN=system:admin, O=system:masters
    client-key-data: <base64 key>            # private key

contexts:
- context:
    cluster: mycluster
    user: admin
    namespace: default
  name: admin

current-context: admin
```

The client certificate identity is extracted by kube-apiserver:
- `CN` (Common Name) → Username (e.g., `system:admin`)
- `O` (Organization) → Groups (e.g., `system:masters`)

### 5.2 Authentication Variants in kubeconfig

A kubeconfig `users[]` section can carry different credential types:

#### Variant 1: mTLS (X.509 client cert)
```yaml
users:
- name: admin
  user:
    client-certificate-data: <base64 cert>
    client-key-data: <base64 key>
```

#### Variant 2: Bearer token (OAuth/JWT)
```yaml
users:
- name: developer
  user:
    token: sha256~aBcDeFgHiJkLmNoPqRsTuVwXyZ...
```
Created by `oc login -u developer -p password`.

#### Variant 3: Exec plugin (cloud providers)
```yaml
users:
- name: cloud-user
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1
      command: aws-iam-authenticator
      args: ["token", "-i", "my-cluster"]
```
Used by AWS EKS, GCP GKE. The CLI runs the external program which returns a token.

#### Variant 4: Both cert + token (rare)
```yaml
users:
- name: hybrid
  user:
    client-certificate-data: <cert>
    client-key-data: <key>
    token: <token>
```
If both are present, both are sent — kube-apiserver uses whichever authenticator accepts first.

### 5.3 Kubernetes/OpenShift Authentication Methods Overview

Kubernetes authentication is pluggable — the API server uses multiple authenticators simultaneously. A request is authenticated if **any one** succeeds.

| # | Method | Identity | Used By |
|---|---|---|---|
| 1 | **X.509 Client Certificates (mTLS)** | `CN` → username, `O` → groups | Admin kubeconfigs, kubelet, controller-manager, scheduler |
| 2 | **ServiceAccount Tokens (JWT)** | `system:serviceaccount:<ns>:<name>` | All pods communicating with kube-apiserver |
| 3 | **OpenID Connect (OIDC)** | JWT claims from external IdP | Human users via SSO (Google, Azure AD, Keycloak) |
| 4 | **Webhook Token Auth** | Whatever the webhook returns | Custom enterprise auth integrations |
| 5 | **Authenticating Proxy** | `X-Remote-User` header | OpenShift OAuth server, enterprise SSO gateways |
| 6 | **Bootstrap Tokens** | `system:bootstrap:<token-id>` | `kubeadm` node join process |
| 7 | **Static Token File** (deprecated) | From CSV file | Testing only — no expiry, no rotation |
| 8 | **Anonymous** | `system:anonymous` | Health checks (`/healthz`, `/readyz`), discovery API |

#### OpenShift-specific additions

| # | Method | Details |
|---|---|---|
| 9 | **OAuth Tokens** | Issued by OpenShift OAuth server via `oc login`. Stored as `OAuthAccessToken` CRs. Default 24hr lifetime. |
| 10 | **Identity Providers** (backends for OAuth) | HTPasswd, LDAP, OIDC, GitHub, GitLab, Request Header, Keystone |

---

## 6. Verifying Defrag State on a Live Cluster

### Check if the disable ConfigMap exists

```bash
oc get configmap etcd-disable-defrag -n openshift-etcd-operator
```
Expected: `Error from server (NotFound)` if defrag is enabled.

### Check control plane topology

```bash
oc get infrastructure cluster -o jsonpath='{.status.controlPlaneTopology}'
```
Expected: `HighlyAvailable`, `HighlyAvailableArbiter`, or `DualReplica` for defrag to be enabled.

### Check defrag controller conditions

```bash
oc get etcd cluster -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}' | grep -i defrag
```

Expected output when defrag is enabled and healthy:
```
DefragControllerDisabled    False   AsExpected
DefragControllerDegraded    False   AsExpected
```

### Check defrag events

```bash
oc get events -n openshift-etcd-operator --field-selector reason=DefragControllerDefragmentSuccess
oc get events -n openshift-etcd-operator --field-selector reason=DefragControllerDefragmentFailed
```

---

## 7. Static Pod Revision Rollout Flow

This section traces how the cluster-etcd-operator rolls out a new revision when a config change is applied — from informer detection through to static pod deployment on nodes.

### 7.1 The Five Controllers in the Pipeline

The revision rollout is a pipeline of 5 controllers, each reacting to changes made by the one before it. They are all wired up in `starter.go` via `staticpod.NewBuilder`:

```
User changes config
       │
       ▼
 ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
 │ 1. ConfigObserver │────→│ 2. TargetConfig  │────→│ 3. Revision      │
 │    Controller     │     │    Controller    │     │    Controller    │
 │                   │     │                  │     │                  │
 │ Watches: APIServer│     │ Renders etcd pod │     │ Compares current │
 │ Nodes, ConfigMaps │     │ template with    │     │ ConfigMaps/      │
 │                   │     │ new env vars     │     │ Secrets against  │
 │ Writes:           │     │                  │     │ last snapshot    │
 │ observedConfig on │     │ Writes:          │     │                  │
 │ Etcd CR spec      │     │ ConfigMap        │     │ Creates revision │
 └──────────────────┘     │ "etcd-pod" in    │     │ N+1 snapshots    │
                           │ openshift-etcd   │     │ Sets             │
                           └──────────────────┘     │ LatestAvailable  │
                                                     │ Revision         │
                                                     └────────┬─────────┘
                                                              │
       ┌──────────────────────────────────────────────────────┘
       ▼
 ┌──────────────────┐     ┌──────────────────┐
 │ 4. Installer     │────→│ 5. StaticPod     │
 │    Controller    │     │    State / Status │
 │                  │     │    Controller     │
 │ For each node:   │     │                  │
 │ Spawns installer │     │ Reports progress │
 │ pod on the node  │     │ conditions back  │
 │                  │     │ to the Etcd CR   │
 │ Installer pod    │     │                  │
 │ copies resources │     │ Sets Available,  │
 │ to node disk and │     │ Progressing,     │
 │ writes static    │     │ Degraded         │
 │ pod manifest     │     │ conditions       │
 └──────────────────┘     └──────────────────┘
```

### 7.2 Step 1: Config Change Detection — ConfigObserver

When a user changes configuration (e.g., TLS cipher suites via `APIServer` CR), the **ConfigObserver** detects it through informers watching:

- `APIServer` CR (TLS profiles, cipher suites)
- ConfigMaps in `openshift-etcd`, `openshift-config`, `openshift-config-managed`, `kube-system`
- Endpoints and Pods in `openshift-etcd`
- Master nodes

The controller runs observer functions (`ObserveTLSSecurityProfile`, `ObserveControlPlaneReplicas`) which compute the new desired config.

The library-go `ConfigObserver` sync logic:

1. **Decodes** the current `spec.observedConfig` from the Etcd CR
2. **Runs all observer functions** in random order to compute desired state
3. **Merges** all observer outputs into a single config
4. **Determinism check** — merges in reverse order and compares (catches conflicting outputs)
5. **Diffs** merged config against existing — only writes if there's a change

If the config changed, it writes back:
```
PUT /apis/operator.openshift.io/v1/etcds/cluster
  spec.observedConfig = { ... new TLS settings, replica count, etc ... }
```

The ConfigObserver also resyncs every 1 minute as a safety net, ensuring drift is always corrected.

### 7.3 Step 2: Pod Template Rendering — TargetConfigController

The **TargetConfigController** watches the operator CR and re-renders the etcd pod template whenever `observedConfig` changes. It is also directly notified by the **EnvVarController** via the listener pattern:

```go
// targetconfigcontroller.go:80
envVarGetter.AddListener(c)
```

When synced, it:
1. Gets env vars from the `EnvVarController` (IP addresses, cipher suites, etc.)
2. Renders the etcd pod template from `bindata/etcd/pod.gotpl.yaml` with substitutions (`${IMAGE}`, `${COMPUTED_ENV_VARS}`, etc.)
3. **Writes** the rendered pod YAML into the `etcd-pod` ConfigMap in `openshift-etcd`:

```go
// targetconfigcontroller.go:227-240
podConfigMap.Data["pod.yaml"] = renderedTemplate
podConfigMap.Data["forceRedeploymentReason"] = operatorSpec.ForceRedeploymentReason
podConfigMap.Data["version"] = version.Get().String()
resourceapply.ApplyConfigMap(ctx, client, recorder, podConfigMap)
```

This writes to kube-apiserver:
```
PUT /api/v1/namespaces/openshift-etcd/configmaps/etcd-pod
```

### 7.4 Step 3: Revision Creation — RevisionController

The **RevisionController** watches the ConfigMaps and Secrets that make up a revision and compares current resources against their last snapshotted revision copies.

The resources it tracks (defined in `starter.go`):

| Revisioned ConfigMaps | Revisioned Secrets |
|---|---|
| `etcd-pod` | `etcd-all-certs` |
| `etcd-endpoints` | |
| `etcd-all-bundles` | |

**Change detection** (`isLatestRevisionCurrent`): For each resource, it compares the **current** resource against the **revision-N snapshot**:

```go
// revision_controller.go:158-194
required, _ := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, cm.Name, ...)        // "etcd-pod"
existing, _ := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, nameFor(cm.Name, revision), ...) // "etcd-pod-7"

if !equality.Semantic.DeepEqual(existingData, requiredData) {
    configChanges = append(configChanges, fmt.Sprintf("required configmap/%s has changed", cm.Name))
}
```

**Quorum precondition check** — before creating a revision, the controller verifies etcd cluster safety:

```go
// starter.go:321-322
quorumSafe := func(ctx context.Context) (bool, error) {
    return quorumChecker.IsSafeToUpdateRevision()
}
```

This calls `CheckSafeToScaleCluster` which verifies enough healthy members exist to maintain quorum during the rollout.

**When a new revision is created** (e.g., revision 8):

1. Creates `revision-status-8` ConfigMap (marked `revision-ready: false`)
2. Copies `etcd-pod` → `etcd-pod-8` (snapshot)
3. Copies `etcd-endpoints` → `etcd-endpoints-8`
4. Copies `etcd-all-bundles` → `etcd-all-bundles-8`
5. Copies `etcd-all-certs` → `etcd-all-certs-8`
6. Marks `revision-status-8` as `revision-ready: true`
7. Updates `LatestAvailableRevision = 8` on the Etcd CR status

### 7.5 Step 4: Node Installation — InstallerController

The **InstallerController** watches `LatestAvailableRevision` and the per-node `NodeStatuses`. When a node's `CurrentRevision` < `LatestAvailableRevision`, it starts rolling out **one node at a time**.

**Node selection order** (`nodeToStartRevisionWith`):

1. Any node already in transition (has `TargetRevision` set)
2. Any node with a failed last revision
3. Any node with a not-ready static pod (oldest first)
4. Any node with wrong revision (oldest first)
5. Any node with the oldest `CurrentRevision`

**For each node, it creates an installer pod:**

```go
// installer_controller.go:933-1013
pod.Namespace = "openshift-etcd"
pod.Name = "installer-8-master-0"          // installer-<revision>-<nodeName>
pod.Spec.NodeName = ns.NodeName            // pinned to the target node
pod.Spec.Containers[0].Command = ["cluster-etcd-operator", "installer"]
pod.Spec.Containers[0].Args = [
    "--revision=8",
    "--namespace=openshift-etcd",
    "--pod=etcd-pod",
    "--resource-dir=/etc/kubernetes/static-pod-resources",
    "--pod-manifest-dir=/etc/kubernetes/manifests",
    "--configmaps=etcd-pod",
    "--configmaps=etcd-endpoints",
    "--configmaps=etcd-all-bundles",
    "--secrets=etcd-all-certs",
    "--cert-configmaps=...",
    "--cert-secrets=...",
]
```

The installer pod is a **privileged pod** with host filesystem access (`/etc/kubernetes/`). It:

1. Reads `etcd-pod-8`, `etcd-endpoints-8`, `etcd-all-bundles-8`, `etcd-all-certs-8` from the API
2. Writes them to disk at `/etc/kubernetes/static-pod-resources/etcd-pod-8/`
3. Writes the static pod manifest to `/etc/kubernetes/manifests/etcd-pod.yaml`

The **kubelet** on that node watches `/etc/kubernetes/manifests/` and automatically detects the updated manifest, stops the old etcd pod and starts the new one.

### 7.6 Step 5: Status Reporting

After the installer pod succeeds, the InstallerController monitors the **mirror pod** to verify the new static pod is running:

```go
// installer_controller.go:261-300
pod, _ := c.podsGetter.Pods(c.targetNamespace).Get(ctx, "etcd-master-0", ...)
// Check pod.Status.Phase and PodReady condition
```

Static pod states:
- `staticPodStatePending` — installed but not yet ready
- `staticPodStateReady` — running and ready
- `staticPodStateFailed` — pod has failed
- `staticPodStateFallback` — startup-monitor fell back to last-known-good revision

When Ready, the node's status is updated:
```go
ret.CurrentRevision = 8  // now at the new revision
ret.TargetRevision = 0   // no longer in transition
```

The controller generates **status conditions** that report overall cluster progress:

| Condition | Meaning |
|---|---|
| `NodeInstallerProgressing: True` | "2 nodes are at revision 7; 1 node is at revision 8" |
| `StaticPodsAvailable: True` | At least one pod is at the current revision |
| `NodeInstallerDegraded: True` | One or more nodes have failed installation |

These are written back to the Etcd CR status, visible to the cluster admin.

### 7.7 Failure Handling

| Failure | Recovery |
|---|---|
| Installer pod fails | Retried with exponential backoff (10s base, 1.5x factor, 10min max) |
| Static pod fails | If startup-monitor enabled: falls back to last-known-good revision. Retried with backoff (10min base, 2x factor, 2hr max) |
| Quorum unsafe | RevisionController blocks — no new revision is created until quorum is safe |
| Required resources missing | InstallerController waits and retries until all ConfigMaps/Secrets exist |

### 7.8 End-to-End Timeline Example

Imagine a user changes the TLS profile on the `APIServer` CR:

| Time | What happens | Controller |
|---|---|---|
| T+0s | User runs `oc edit apiserver cluster` | — |
| T+1s | APIServer informer fires | **ConfigObserver** |
| T+2s | Computes new cipher config, writes `observedConfig` | **ConfigObserver** |
| T+3s | Operator CR informer fires, EnvVarController notifies | **TargetConfigController** |
| T+4s | Re-renders pod template, writes `etcd-pod` ConfigMap | **TargetConfigController** |
| T+5s | Detects `etcd-pod` differs from `etcd-pod-7` | **RevisionController** |
| T+5s | Quorum precondition check passes | **RevisionController** |
| T+6s | Creates revision 8 snapshots, sets `LatestAvailableRevision=8` | **RevisionController** |
| T+8s | Sees master-0 needs revision 8, sets `targetRevision=8` | **InstallerController** |
| T+9s | Creates `installer-8-master-0` pod | **InstallerController** |
| T+10s | Installer pod copies resources to node disk | **installer binary** |
| T+15s | Kubelet detects new manifest, restarts etcd | **kubelet** |
| T+30s | New etcd pod is Ready | **InstallerController** |
| T+31s | master-0: `currentRevision=8, targetRevision=0` | **InstallerController** |
| T+32s | Moves to master-1, repeats | **InstallerController** |
| ... | Repeat for master-2 | |
| T+~90s | All 3 nodes at revision 8, `NodeInstallerProgressing: False` | **InstallerController** |

### 7.9 Monitoring Revision Rollout

```bash
# Watch revision progress per node
oc get etcd cluster -o jsonpath='{range .status.nodeStatuses[*]}{.nodeName}{"\t"}current={.currentRevision}{"\t"}target={.targetRevision}{"\n"}{end}'

# Watch installer pods
oc get pods -n openshift-etcd -l app=installer --watch

# Watch progressing condition
oc get etcd cluster -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}' | grep -i progress

# Check latest available revision
oc get etcd cluster -o jsonpath='{.status.latestAvailableRevision}'
```

---

## 8. Config Reconciliation Mechanism

The cluster-etcd-operator uses a **level-triggered reconciliation** pattern — rather than reacting to events (edge-triggered), each controller continuously compares "what is" against "what should be" and corrects the diff.

### 8.1 The ConfigObserver as Config Reconciler

The library-go `ConfigObserver` is the reconciliation engine. It continuously reconciles the observed cluster state into the operator CR's `spec.observedConfig` field.

The reconciliation loop:

1. **Decode** current `observedConfig` from the Etcd CR
2. **Run** all observer functions in random order to compute desired state from the cluster
3. **Merge** all observer outputs into a single config
4. **Determinism check** — merge in reverse order and compare (catches conflicting observer outputs)
5. **Diff and write** — only write if config actually changed

```go
// config_observer_controller.go:202-209
if !equality.Semantic.DeepEqual(existingConfig, mergedObservedConfig) {
    syncCtx.Recorder().Eventf("ObservedConfigChanged", "Writing updated observed config: %v",
        diff.Diff(existingConfig, mergedObservedConfig))
    return c.updateConfig(ctx, syncCtx, mergedObservedConfig, v1helpers.UpdateObservedConfigFn)
}
return nil  // no change → no write
```

### 8.2 What Triggers Reconciliation

| Trigger | Mechanism |
|---|---|
| Any watched resource changes | Informer event handler enqueues sync |
| Every 1 minute | Periodic resync (`ResyncEvery(time.Minute)`) |

### 8.3 Observer Functions

For the CEO, two observer functions are registered:

| Observer | What it reconciles | Source of truth |
|---|---|---|
| `ObserveTLSSecurityProfile` | TLS cipher suites and min TLS version | `APIServer` CR |
| `ObserveControlPlaneReplicas` | Control plane replica count | `cluster-config-v1` ConfigMap in `kube-system` |

### 8.4 Cascading Reconciliation Chain

Each controller in the pipeline is itself a reconciler:

```
Cluster State (source of truth)
       │ informer events + 1min resync
       ▼
ConfigObserver ──→ reconciles spec.observedConfig
       │ informer event on Etcd CR
       ▼
TargetConfigController ──→ reconciles ConfigMap "etcd-pod"
       │ informer event on ConfigMap
       ▼
RevisionController ──→ reconciles revision snapshots + LatestAvailableRevision
       │ informer event on Etcd CR status
       ▼
InstallerController ──→ reconciles node state (installer pods, CurrentRevision)
```

### 8.5 Self-Healing Properties

The reconciliation design provides self-healing:

| Failure scenario | Recovery |
|---|---|
| Someone manually edits `observedConfig` | ConfigObserver overwrites it on next sync (within 1 minute) |
| `etcd-pod` ConfigMap is deleted | TargetConfigController recreates it on next sync |
| A revision snapshot ConfigMap is deleted | RevisionController detects the diff and creates a new revision |
| An installer pod fails | InstallerController retries with exponential backoff |
| Static pod crashes | Kubelet restarts it; if persistently failing, InstallerController reports `NodeInstallerDegraded` |

Each controller is **idempotent** — if it runs again without any underlying change, it does nothing. If any controller's output is lost or corrupted, the next sync re-derives and re-writes it.

---

## 9. Design Patterns

The cluster-etcd-operator uses multiple design patterns, not just one. It is primarily a **Builder + Factory** architecture, with several other patterns deeply embedded throughout the codebase.

### 9.1 Builder Pattern (Primary Architectural Pattern)

The **Builder** is the most prominent pattern — used to construct both individual controllers and the entire static pod controller suite.

**Controller Factory Builder** — every controller is built with fluent method chaining:

```go
// defragcontroller.go:89-91
return factory.New().
    ResyncEvery(compactionInterval+1*time.Minute).
    WithBareInformers(operatorClient.Informer()).
    WithSync(syncer.Sync).
    ToController("DefragController", eventRecorder.WithComponentSuffix("defrag-controller"))
```

**Static Pod Builder** — the entire static pod controller suite is assembled via `staticpod.NewBuilder`:

```go
// starter.go:325-351
staticPodBuilderControllers := staticpod.NewBuilder(operatorClient, kubeClient, ...).
    WithEvents(controllerContext.EventRecorder).
    WithInstaller([]string{"cluster-etcd-operator", "installer"}).
    WithPruning([]string{"cluster-etcd-operator", "prune"}, "etcd-pod").
    WithRevisionedResources("openshift-etcd", "etcd", RevisionConfigMaps, RevisionSecrets).
    WithUnrevisionedCerts("etcd-certs", CertConfigMaps, CertSecrets).
    WithVersioning("etcd", versionRecorder).
    WithPodDisruptionBudgetGuard(...).
    WithRevisionControllerPrecondition(quorumSafe).
    WithOperandPodLabelSelector(labels.Set{"etcd": "true"}.AsSelector())
```

The `ToControllers()` method then creates the RevisionController, InstallerController, PruneController, NodeController, etc. all at once. This is the classic **Builder** — construct a complex object step-by-step, then finalize with a build/create call.

### 9.2 Factory Method Pattern

The `factory.New()` call itself is a **Factory Method** — it creates a generic controller from configurable parts without the caller needing to know the internal controller implementation:

```go
// factory.go:87-89
func New() *Factory {
    return &Factory{}
}

// factory.go:256
func (f *Factory) ToController(name string, eventRecorder events.Recorder) Controller {
    // creates the concrete controller implementation
}
```

The caller never instantiates the internal `baseController` directly — it always goes through the factory. Different configurations produce controllers with different behaviors (different informers, sync functions, resync intervals), but all return the same `Controller` interface.

### 9.3 Strategy Pattern

**Bootstrap scaling strategies** — different algorithm families for the same operation, selected at runtime:

- `HAScalingStrategy`
- `DelayedHAScalingStrategy`
- `TwoNodeScalingStrategy`
- `BootstrapInPlaceStrategy`
- `UnsafeScalingStrategy`

**Observer functions** in ConfigObserver — each `ObserveConfigFunc` is a strategy for observing a specific config aspect:

```go
// observe_config_controller.go:47
type ObserveConfigFunc func(listers Listers, recorder events.Recorder, existingConfig map[string]interface{}) (map[string]interface{}, []error)
```

The ConfigObserver doesn't care which observers are plugged in — it runs them all and merges results. The CEO plugs in `ObserveTLSSecurityProfile` and `ObserveControlPlaneReplicas` as interchangeable strategies.

### 9.4 Observer / Listener Pattern

The **EnvVarController** uses a classic Observer/Listener pattern to notify dependent controllers of env var changes:

```go
// envvarcontroller.go:67-69
type Enqueueable interface {
    Enqueue()
}

// envvarcontroller.go:128-130
func (c *EnvVarController) AddListener(listener Enqueueable) {
    c.listeners = append(c.listeners, listener)
}

// After computing new env vars:
for _, listener := range c.listeners {
    listener.Enqueue()
}
```

The TargetConfigController registers as a listener:

```go
// targetconfigcontroller.go:80
envVarGetter.AddListener(c)
```

When env vars change, the EnvVarController notifies all listeners, which re-enqueue their sync. This is **publish-subscribe** — the publisher (EnvVarController) doesn't know or care what the subscribers do.

### 9.5 Decorator / Wrapper Pattern

The **CheckingSyncWrapper** wraps a controller's sync function with liveness checking:

```go
// health/checking_sync_wrapper.go:12-19
type CheckingSyncWrapper struct {
    syncFunc          factory.SyncFunc      // the wrapped function
    livenessThreshold time.Duration
    lastSuccessfulRun int64
}

func (r *CheckingSyncWrapper) Sync(ctx context.Context, controllerContext factory.SyncContext) error {
    err := r.syncFunc(ctx, controllerContext)   // delegate to wrapped function
    if err == nil {
        atomic.StoreInt64(&r.lastSuccessfulRun, time.Now().UnixMilli())
    }
    return err
}
```

Used in every controller:

```go
// defragcontroller.go:86-87
syncer := health.NewCheckingSyncWrapper(c.sync, 3*compactionInterval+1*time.Minute)
livenessChecker.Add("DefragController", syncer)
```

The sync function is **decorated** with liveness tracking without modifying the original logic.

### 9.6 Interface Segregation (Fine-Grained Interfaces)

The etcd client uses **interface segregation** — many small, focused interfaces instead of one large one:

```go
// etcdcli/interfaces.go
type Defragment interface {
    Defragment(ctx context.Context, member *etcdserverpb.Member) (*clientv3.DefragmentResponse, error)
}
type Status interface {
    Status(ctx context.Context, target string) (*clientv3.StatusResponse, error)
}
type LeaderMover interface {
    MoveLeader(ctx context.Context, leader *etcdserverpb.Member, toMember uint64) error
}
type MemberLister interface {
    MemberList(ctx context.Context) ([]*etcdserverpb.Member, error)
    VotingMemberList(ctx context.Context) ([]*etcdserverpb.Member, error)
}
```

The `EtcdClient` interface composes them all:

```go
type EtcdClient interface {
    Defragment
    MemberAdder
    MemberPromoter
    MemberHealth
    MemberLister
    LeaderMover
    Status
    // ...
}
```

But controllers accept **only the interfaces they need**. The DefragController takes narrow interfaces:

```go
// defragcontroller.go:50-53
memberLister  etcdcli.AllMemberLister
defragClient  etcdcli.Defragment
statusClient  etcdcli.Status
leaderMover   etcdcli.LeaderMover
```

This enables testability — the `fakeEtcdClient` in tests only needs to implement the methods actually called.

### 9.7 Singleton Pattern

The **operator itself** runs as a singleton — enforced via **leader election** in library-go's `ControllerCommandConfig`. The Kubernetes Deployment runs one replica, and leader election provides fencing to ensure only one instance is active.

The **`AlivenessChecker`** is also effectively a singleton — one global instance shared across all controllers:

```go
// starter.go
var AlivenessChecker = &health.MultiAlivenessChecker{}
```

### 9.8 Chain of Responsibility / Pipeline Pattern

The entire revision rollout is a **pipeline** where each controller hands off to the next:

```
ConfigObserver → TargetConfigController → RevisionController → InstallerController → Status
```

Each controller watches the **output** of the previous one (via informers on the resources the previous controller writes). No controller calls the next directly — they communicate through the Kubernetes API (ConfigMaps, CR status fields). This is a **loosely-coupled chain of responsibility** mediated by the API server.

### 9.9 Pattern Summary

| Pattern | Where | Purpose |
|---|---|---|
| **Builder** | `factory.New().With...().ToController()`, `staticpod.NewBuilder()` | Construct complex controllers step-by-step |
| **Factory Method** | `factory.New()` → `ToController()` | Create controller instances without exposing internals |
| **Strategy** | Bootstrap scaling strategies, `ObserveConfigFunc` | Swap algorithms at runtime |
| **Observer/Listener** | `EnvVarController.AddListener()` | Notify dependents of changes |
| **Decorator/Wrapper** | `CheckingSyncWrapper` wrapping sync functions | Add liveness tracking transparently |
| **Interface Segregation** | Narrow etcd client interfaces (`Defragment`, `Status`, `LeaderMover`) | Accept only what you need, enable testing |
| **Singleton** | Leader election, global `AlivenessChecker` | One active operator instance |
| **Pipeline / Chain of Responsibility** | ConfigObserver → TargetConfig → Revision → Installer | Loosely-coupled multi-stage processing |

---

## 10. Raft Consensus Algorithm and Member Lifecycle

The cluster-etcd-operator does **not** implement the Raft algorithm itself. Raft runs inside the etcd binary — each etcd process maintains its own Raft state machine. The operator **orchestrates cluster membership** and reacts to Raft-level events (leader elections, log replication, term changes) through the etcd client API.

### 10.1 Raft Fundamentals in etcd

In etcd's Raft implementation, every member occupies one of three roles:

| Role | Behaviour |
|---|---|
| **Leader** | Accepts writes, drives commit, sends `AppendEntries` heartbeats to followers |
| **Follower** | Replicates log from leader, participates in voting and quorum |
| **Learner** (non-voting) | Replicates log from leader but does **not** participate in voting or quorum calculations |

**Quorum** = `(N/2) + 1` where N = number of **voting** members. This is calculated in:

```go
// pkg/etcdcli/health.go:326-331
func MinimumTolerableQuorum(members int) (int, error) {
    if members <= 0 {
        return 0, fmt.Errorf("invalid etcd member length: %v", members)
    }
    return (members / 2) + 1, nil
}
```

For a 3-member cluster: quorum = 2. For 5 members: quorum = 3.

### 10.2 Raft Term Tracking

Every Raft cluster has a **term** counter — a monotonically increasing integer that increments each time a new leader election happens. The operator tracks this via the `raftTermsCollector` in `pkg/etcdcli/health.go`:

```go
// pkg/etcdcli/health.go:280-295
type raftTermsCollector struct {
    desc  *prometheus.Desc
    terms map[string]uint64
    lock  sync.RWMutex
}
```

During health checks, the operator reads the Raft term from the etcd response header:

```go
// pkg/etcdcli/health.go:113-117
if err == nil {
    if resp.Header != nil {
        raftTerms.Set(member.Name, resp.Header.RaftTerm)
    }
    hc.Healthy = true
}
```

This is exposed as a Prometheus metric `etcd_debugging_raft_terms_total`, allowing monitoring of leader elections — every time the term increments, a leader election occurred.

### 10.3 Health Checks: Linearizable vs Serializable Reads

The operator uses **different read consistency levels** depending on the member's Raft role:

```go
// pkg/etcdcli/health.go:104-110
if member.IsLearner {
    // Learner members only support serializable (without consensus) read requests
    resp, err = cli.Get(ctx, "health", clientv3.WithSerializable())
} else {
    // Linearized request to verify health of a voting member
    resp, err = cli.Get(ctx, "health")
}
```

| Read Type | Used For | What It Proves |
|---|---|---|
| **Linearizable** (default) | Voting members | The member can participate in Raft consensus — it must contact the leader, get the latest committed index, and return. Proves the entire consensus path is working |
| **Serializable** | Learner members | The member can read from its local state. Learners can't participate in consensus, so a linearizable read would fail |

### 10.4 New Member Addition: Learner → Voter Promotion

The `ClusterMemberController` manages the full lifecycle of adding new etcd members.

#### Phase 1: Add as Learner

The controller detects new control-plane nodes that are not yet voting members:

```go
// pkg/operator/clustermembercontroller/clustermembercontroller.go:155-167
nodes, err := c.masterNodeLister.List(c.masterNodeSelector)
nonVotingMemberNodes, err := c.allNodesMapToVotingMembers(nodes)
if len(nonVotingMemberNodes) == 0 {
    return "", nil
}
```

Then adds the new member as a non-voting learner:

```go
// pkg/operator/clustermembercontroller/clustermembercontroller.go:137-141
if len(peerURL) > 0 {
    err = c.etcdClient.MemberAddAsLearner(ctx, peerURL)
}
```

Which calls the etcd gRPC API:

```go
// pkg/etcdcli/etcdcli.go:188
_, err = cli.MemberAddAsLearner(ctx, []string{peerURL})
```

**What happens in Raft:**
1. The leader receives the `MemberAddAsLearner` RPC
2. The leader proposes a **configuration change** to the Raft log
3. Once committed by quorum, the new member is added as a non-voting learner
4. The leader begins streaming Raft log entries to the learner
5. The learner replays the log to build its local state

**Why learner first?** If a brand new member joined directly as a voter, it would have an empty log and couldn't meaningfully vote until it caught up. During catch-up, it would count toward quorum but couldn't actually participate, potentially making the cluster unavailable.

#### Phase 2: Wait for Raft Log Sync (90% Threshold)

Inside etcd, the leader checks if the learner's Raft log has caught up to at least **90%** of the leader's log:

```go
// vendor/go.etcd.io/etcd/server/v3/etcdserver/server.go:1565-1607
func (s *EtcdServer) isLearnerReady(lg *zap.Logger, id uint64) error {
    rs := s.raftStatus()
    var learnerMatch uint64
    for memberID, progress := range rs.Progress {
        if id == memberID {
            learnerMatch = progress.Match
        }
    }
    leaderMatch := rs.Progress[leaderID].Match
    learnerReadyPercent := float64(learnerMatch) / float64(leaderMatch)

    if learnerReadyPercent < readyPercentThreshold {  // 0.9 = 90%
        return errors.ErrLearnerNotReady
    }
    return nil
}
```

The `readyPercentThreshold` constant is `0.9` (defined at line 111 of `server.go`).

The operator handles the "not ready" case gracefully — it retries on the next sync cycle (every 1 minute):

```go
// pkg/operator/clustermembercontroller/clustermembercontroller.go:302-309
if err.Error() == errors.ErrLearnerNotReady.Error() {
    klog.V(2).Infof("Not ready for promotion: etcd learner member (%s) is not yet in sync with leader's log ", member.PeerURLs[0])
    continue
}
```

#### Phase 3: Promote to Voting Member

Once the learner's log is ≥90% caught up:

```go
// pkg/etcdcli/etcdcli.go:215
_, err = cli.MemberPromote(ctx, member.ID)
```

Inside etcd, this proposes a Raft configuration change:

```go
// vendor/go.etcd.io/etcd/server/v3/etcdserver/server.go:1531-1538
cc := raftpb.ConfChange{
    Type:    raftpb.ConfChangeAddNode,
    NodeID:  id,
    Context: b,  // IsPromote: true
}
return s.configure(ctx, cc)
```

After quorum commits the change, the learner becomes a **voting follower** that participates in elections and quorum.

### 10.5 Leader Transfer (Explicit MoveLeader)

The operator explicitly moves the leader in one key scenario — **before defragmentation**:

```go
// pkg/operator/defragcontroller/defragcontroller.go:247-253
err := c.leaderMover.MoveLeader(ctx, defragTargetMember, newLeader.Member.ID)
```

The `MoveLeader` RPC must be sent to the **current leader**:

```go
// pkg/etcdcli/etcdcli.go:249-267
// MoveLeader creates a new client connected directly to the given leader member
// and issues the MoveLeader RPC. The MoveLeader API requires the request to be
// sent to the current leader; using the client pool can route to a follower and
// return "etcdserver: not leader".
func (g *etcdClientGetter) MoveLeader(ctx context.Context, leader *etcdserverpb.Member, toMember uint64) error {
    cli, err := newEtcdClientWithClientOpts([]string{leader.ClientURLs[0]}, false)
    _, err = cli.MoveLeader(ctx, toMember)
    return err
}
```

**What happens in Raft during MoveLeader:**
1. The current leader sends a `MsgTimeoutNow` message to the target follower
2. The target follower immediately starts an election (skips election timeout)
3. The old leader steps down
4. The target follower wins the election (it has an up-to-date log)
5. The Raft term increments by 1

This is a **graceful transfer** — no election timeout delay, minimal disruption.

### 10.6 Unplanned Leader Election

When a leader node goes down unexpectedly (crash, network partition, node drain):

```
T+0s     Leader node goes down
T+1-2s   Followers' election timers expire (randomized to avoid split votes)
T+1-2s   One follower transitions to Candidate, increments term, votes for itself
T+1-2s   Candidate sends RequestVote RPCs to all other voters
T+2-3s   Candidate receives quorum of votes → becomes new Leader
T+2-3s   New leader begins sending heartbeats and accepting writes
```

The operator detects this through Raft term increases (visible in `raftTerms` metrics) and health check failures on the downed member.

### 10.7 Member Removal and Quorum Safety

The `ClusterMemberRemovalController` removes members with strict quorum protection:

```go
// pkg/operator/clustermemberremovalcontroller/clustermemberremovalcontroller.go:248-256
minTolerableQuorum, err := etcdcli.MinimumTolerableQuorum(desiredControlPlaneReplicasCount)

if len(healthyLiveVotingMembers) < minTolerableQuorum {
    klog.V(2).Infof("ignoring scale down since the number of healthy voting, non-bootstrap etcd members (%d) < minimum required to maintain quorum (%d)", len(healthyLiveVotingMembers), minTolerableQuorum)
    return nil
}
```

The `IsQuorumFaultTolerantErr` function ensures the cluster can tolerate losing one member:

```go
// pkg/etcdcli/health.go:256-270
func IsQuorumFaultTolerantErr(memberHealth []healthCheck) error {
    totalMembers := len(memberHealth)
    quorum, _ := MinimumTolerableQuorum(totalMembers)
    healthyMembers := len(GetHealthyMemberNames(memberHealth))
    switch {
    case totalMembers-quorum < 1:
        return fmt.Errorf("etcd cluster has quorum of %d which is not fault tolerant")
    case healthyMembers-quorum < 1:
        return fmt.Errorf("etcd cluster has quorum of %d and %d healthy members which is not fault tolerant")
    }
    return nil
}
```

**Removal is only allowed when:**
- Healthy voting members ≥ minimum tolerable quorum
- The member's Machine is pending deletion (replacement exists)
- Only one member at a time is removed
- Revision rollout is stable (no concurrent static pod updates)

### 10.8 Complete Member Lifecycle Diagram

```
                         ┌─────────────────────────┐
                         │   New Node Appears       │
                         │   (etcd pod running      │
                         │    but not ready)         │
                         └────────┬────────────────┘
                                  │
                    ClusterMemberController
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ MemberAddAsLearner      │  ← Raft config change
                    │ (non-voting, receives   │     proposed & committed
                    │  log stream from leader)│     by existing quorum
                    └────────┬────────────────┘
                             │
                    Raft log replication
                    (learner catches up to ≥90%)
                             │
                             ▼
                    ┌─────────────────────────┐
               ┌───│ ErrLearnerNotReady?      │
               │   └────────┬────────────────┘
               │   No       │ Yes
               │            └──→ retry next sync (1 min)
               ▼
    ┌─────────────────────────┐
    │ MemberPromote           │  ← Raft config change
    │ (learner → voter)       │     proposed & committed
    │ Now participates in     │     by existing quorum
    │ elections and quorum    │
    └────────┬────────────────┘
             │
             ▼
    ┌─────────────────────────┐
    │ Voting Follower         │  Normal steady state:
    │ - Replicates leader log │  - Receives AppendEntries
    │ - Votes in elections    │  - Sends heartbeat responses
    │ - Counted in quorum     │  - Can become leader
    └────────┬────────────────┘
             │
             │  ┌──────── Machine deletion / Node drain ────────┐
             ▼  ▼                                                │
    ┌─────────────────────────┐                                  │
    │ MoveLeader (if leader)  │  ← Raft MsgTimeoutNow           │
    │ Transfer to healthy     │     sent to target follower      │
    │ follower first          │                                  │
    └────────┬────────────────┘                                  │
             │                                                   │
             ▼                                                   │
    ┌─────────────────────────┐          ClusterMemberRemoval    │
    │ MemberRemove            │  ← Raft config change            │
    │ Only if:                │     proposed & committed          │
    │ - Quorum is safe        │     by remaining quorum           │
    │ - Revision is stable    │                                   │
    │ - Machine pending delete│                                   │
    │ - One at a time         │                                   │
    └─────────────────────────┘                                   │
                                                                  │
    ┌─────────────────────────┐                                   │
    │ Machine deletion hook   │◄──────────────────────────────────┘
    │ released                │
    └─────────────────────────┘
```

### 10.9 Operator's Raft Interaction Summary

| Raft Concept | How the Operator Interacts | Code Location |
|---|---|---|
| **Leader election** | Detects via `Status.Leader` field and Raft term changes | `health.go:116`, `defragcontroller.go:143` |
| **Raft term** | Tracks as Prometheus metric for monitoring election frequency | `health.go:280-323` |
| **Quorum** | Calculates `(N/2)+1` and enforces fault tolerance before operations | `health.go:326-331`, `bootstrap.go:137-194` |
| **Learner (non-voting)** | Adds new members as learners via `MemberAddAsLearner` | `clustermembercontroller.go:138` |
| **Promotion (learner→voter)** | Promotes after log sync via `MemberPromote` | `clustermembercontroller.go:301` |
| **Leader transfer** | Explicitly moves via `MoveLeader` before defrag | `defragcontroller.go:247`, `etcdcli.go:253` |
| **Member removal** | Removes via `MemberRemove` with quorum safety guards | `clustermemberremovalcontroller.go:499` |
| **Linearizable reads** | Uses for voting member health checks (proves consensus path) | `health.go:109` |
| **Serializable reads** | Uses for learner health checks (can't do consensus) | `health.go:107` |

---

## 11. Bootstrap Lifecycle: From First Leader to Removal

The bootstrap process spans two distinct phases — one controlled by the **OpenShift installer** (pre-API server), and one controlled by the **cluster-etcd-operator** (post-API server).

### 11.1 Phase 0: The Render Command (Installation Time)

Before any etcd process exists, the OpenShift installer runs `cluster-etcd-operator render` to generate bootstrap assets on the bootstrap machine.

Two critical environment variables are set during render:

**`ETCD_NAME=etcd-bootstrap`** — names the first member:

```go
// pkg/cmd/render/env.go:61-69
func getEtcdName(e *envVarData) (map[string]string, error) {
    etcdBootstrapName := "etcd-bootstrap"
    if e.inPlaceBootstrap {
        etcdBootstrapName = fmt.Sprintf("etcd-%s", e.hostname)
    }
    return map[string]string{
        "ETCD_NAME": etcdBootstrapName,
    }, nil
}
```

**`ETCD_INITIAL_CLUSTER_STATE` is deliberately deleted**, causing etcd to default to `"new"` (create a brand-new cluster):

```go
// pkg/cmd/render/env.go:54-59
func getFixedEtcdEnvVars(_ *envVarData) (map[string]string, error) {
    env := etcdenvvar.FixedEtcdEnvVars
    // single member cluster needs to start with "new" (default).
    delete(env, "ETCD_INITIAL_CLUSTER_STATE")
    return env, nil
}
```

Compare with the **runtime** env vars used by control-plane nodes, which set `"existing"`:

```go
// pkg/etcdenvvar/etcd_env.go:49-56
var FixedEtcdEnvVars = map[string]string{
    "ETCD_DATA_DIR":              "/var/lib/etcd",
    "ETCD_INITIAL_CLUSTER_STATE": "existing",
    // ...
}
```

| | Bootstrap Node | Control-Plane Nodes |
|---|---|---|
| `ETCD_NAME` | `etcd-bootstrap` | `etcd-<hostname>` |
| `ETCD_INITIAL_CLUSTER_STATE` | `new` (creates a brand-new cluster) | `existing` (joins running cluster) |

### 11.2 Phase 1: Bootstrap etcd Starts (First Member, Automatic Leader)

The rendered template at `bindata/bootkube/bootstrap-manifests/etcd-member-pod.yaml` is picked up by the kubelet on the bootstrap machine as a static pod:

```yaml
# bindata/bootkube/bootstrap-manifests/etcd-member-pod.yaml:40-65
- name: etcd
  image: {{ .Image }}
  command:
  - /bin/sh
  - -c
  - |
    exec etcd \
      --logger=zap \
      --initial-advertise-peer-urls=https://{{ .EtcdAddress.EscapedBootstrapIP }}:2380 \
      --advertise-client-urls=https://{{ .EtcdAddress.EscapedBootstrapIP }}:2379 \
      --listen-peer-urls=https://{{ .EtcdAddress.ListenPeer }} \
      ...
```

**What happens in Raft:**
1. etcd starts with `ETCD_INITIAL_CLUSTER_STATE=new` and `ETCD_NAME=etcd-bootstrap`
2. It creates a single-member Raft cluster
3. Being the only member, it immediately elects itself leader (votes for itself, quorum = 1/1)
4. Raft term = 1

At this point, the kube-apiserver on the bootstrap machine starts against this single etcd. The API server becomes available, and the Cluster Version Operator (CVO) installs the cluster-etcd-operator deployment.

### 11.3 Phase 2: CEO Starts and Begins Monitoring

Once the CEO pod starts running (deployed by CVO into `openshift-etcd-operator` namespace), it initializes all its controllers. The CEO connects to etcd using the bootstrap member's IP from the `etcd-endpoints` ConfigMap annotation:

```go
// pkg/etcdenvvar/etcd_env.go:409-421
bootstrapAddress := etcdEndpoints.Annotations["alpha.installer.openshift.io/etcd-bootstrap"]
if !skipBootstrap && len(bootstrapAddress) > 0 {
    etcdURLs = append(etcdURLs, fmt.Sprintf("https://%s", net.JoinHostPort(bootstrapAddress, "2379")))
}
```

### 11.4 Phase 3: Control-Plane Nodes Join (One at a Time)

As control-plane machines boot, their kubelets register nodes with the API server. The `ClusterMemberController` detects new master nodes and adds them as learners, then promotes them to voters (see Section 10.4 for the detailed flow).

Each control-plane node's etcd static pod uses `discover-etcd-initial-cluster` to find the existing cluster:

```bash
# bindata/etcd/pod.gotpl.yaml:147-155
ETCD_INITIAL_CLUSTER=$(discover-etcd-initial-cluster \
  --cacert=/.../server-ca-bundle.crt \
  --cert=/.../etcd-peer-NODE_NAME.crt \
  --key=/.../etcd-peer-NODE_NAME.key \
  --endpoints=${ALL_ETCD_ENDPOINTS} \
  --data-dir=/var/lib/etcd \
  --target-peer-url-host=${NODE_NODE_ENVVAR_NAME_ETCD_URL_HOST} \
  --target-name=NODE_NAME)
export ETCD_INITIAL_CLUSTER
```

This command queries the existing etcd cluster's member list and constructs the `ETCD_INITIAL_CLUSTER` string (e.g., `etcd-bootstrap=https://10.0.0.5:2380,etcd-master-0=https://10.0.0.10:2380`). Combined with `ETCD_INITIAL_CLUSTER_STATE=existing`, the new etcd process joins the existing cluster.

The process repeats for each of the 3 control-plane nodes (master-0, master-1, master-2), one at a time.

**During this entire process, `etcd-bootstrap` remains the Raft leader.** New members join as learners (non-voting), then get promoted to followers (voting). No election is triggered because the leader never goes down.

### 11.5 Phase 4: Bootstrap Teardown Safety Check

The `BootstrapTeardownController` runs every 1 minute, checking if it's safe to remove the bootstrap member via `canRemoveEtcdBootstrap`:

**Member count check** — varies by scaling strategy:

```go
// pkg/operator/bootstrapteardown/bootstrap_teardown_controller.go:196-209
switch scalingStrategy {
case ceohelpers.HAScalingStrategy:
    if len(members) < 4 {            // bootstrap + 3 masters = 4
        return false, ...
    }
case ceohelpers.DelayedHAScalingStrategy, ceohelpers.TwoNodeScalingStrategy:
    if len(members) < 3 {            // bootstrap + 2 masters = 3
        return false, ...
    }
case ceohelpers.UnsafeScalingStrategy, ceohelpers.DelayedTwoNodeScalingStrategy:
    if len(members) < 2 {            // bootstrap + 1 master = 2
        return false, ...
    }
}
```

| Strategy | Min Members Before Bootstrap Removal | Members After Removal |
|---|---|---|
| **HA** | 4 (bootstrap + 3 masters) | 3 masters |
| **DelayedHA / TwoNode** | 3 (bootstrap + 2 masters) | 2 masters |
| **Unsafe / DelayedTwoNode** | 2 (bootstrap + 1 master) | 1 master |

**Health check** — all members must be healthy (bootstrap itself is allowed to be unhealthy):

```go
// pkg/operator/bootstrapteardown/bootstrap_teardown_controller.go:218-228
switch {
case len(unhealthyMembers) == 0:
    return true, ...   // all healthy → safe
case len(unhealthyMembers) > 1:
    return false, ...  // more than 1 unhealthy → not safe
default:
    if unhealthyMembers[0].Name == "etcd-bootstrap" {
        return true, ...  // only bootstrap is unhealthy → still safe
    }
    return false, ...
}
```

**Installer completion check** — the installer signals via a ConfigMap:

```go
// vendor/.../library-go/pkg/operator/bootstrap/bootstrap.go:24-41
func IsBootstrapComplete(configMapClient corev1listers.ConfigMapLister) (bool, error) {
    bootstrapFinishedConfigMap, err := configMapClient.ConfigMaps("kube-system").Get("bootstrap")
    if status, ok := bootstrapFinishedConfigMap.Data["status"]; !ok || status != "complete" {
        return false, nil
    }
    return true, nil
}
```

### 11.6 Phase 5: Bootstrap Member Removal (Leader Dies)

Once all safety conditions are met:

```go
// pkg/operator/bootstrapteardown/bootstrap_teardown_controller.go:150-162
klog.Warningf("Removing bootstrap member [%x]", bootstrapID)

if err := c.etcdClient.MemberRemove(ctx, bootstrapID); err != nil {
    return fmt.Errorf("error while removing bootstrap member [%x]: %w", bootstrapID, err)
}

// below might fail, since the member removal can cause some downtime
// for raft to settle on a quorum
```

**What happens in Raft:**
1. The `MemberRemove` RPC is sent to the etcd cluster
2. The leader (`etcd-bootstrap`) processes the config change and commits it
3. The `etcd-bootstrap` member is removed from Raft membership
4. Since the leader itself was removed, the remaining 3 voters **lose their leader**
5. Their election timers start (randomized 1-2 seconds)
6. One of master-0, master-1, or master-2 becomes **Candidate**, wins election → new **Leader**
7. Raft term increments (e.g., from term 5 to term 6)

The operator acknowledges the brief disruption — the status update after removal may fail and is retried on the next controller sync cycle.

### 11.7 Phase 6: Post-Removal Status Updates

After successful removal, two conditions are set:

**`EtcdBootstrapMemberRemoved=True`** — signals downstream components:

```go
// pkg/operator/bootstrapteardown/bootstrap_teardown_controller.go:165-171
_, _, updateErr := v1helpers.UpdateStatus(ctx, client, v1helpers.UpdateConditionFn(operatorv1.OperatorCondition{
    Type:    "EtcdBootstrapMemberRemoved",
    Status:  operatorv1.ConditionTrue,
    Reason:  "BootstrapMemberRemoved",
    Message: "etcd bootstrap member is removed",
}))
```

**`EtcdRunningInCluster=True`** — signals the installer to destroy the bootstrap machine.

Other components gate on `EtcdBootstrapMemberRemoved`. For example, the Two Node Fencing pacemaker refuses to start until the bootstrap member is confirmed gone:

```go
// pkg/tnf/operator/job_controllers.go:495-506
// setup must not start pacemaker while etcd-bootstrap is still a member:
// podman-etcd requires exactly 2 members and deadlocks on 3
bootstrapMemberRemoved, err := ceohelpers.IsEtcdBootstrapMemberRemoved(ctx, operatorClient)
if !bootstrapMemberRemoved {
    return fmt.Errorf("etcd-bootstrap member has not been removed yet")
}
```

### 11.8 Complete Bootstrap Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│ INSTALLER (pre-API server)                                          │
│                                                                     │
│  1. cluster-etcd-operator render                                    │
│     ├── Generates TLS certs for bootstrap member                    │
│     ├── Sets ETCD_NAME=etcd-bootstrap                               │
│     ├── Deletes ETCD_INITIAL_CLUSTER_STATE (defaults to "new")      │
│     └── Writes etcd-member-pod.yaml to bootstrap manifests dir      │
│                                                                     │
│  2. kubelet on bootstrap machine picks up static pod                │
│     └── etcd starts as single-member cluster → automatic LEADER     │
│         (Raft term 1, quorum 1/1)                                   │
│                                                                     │
│  3. Bootstrap kube-apiserver starts against this etcd               │
│  4. CVO installs cluster-etcd-operator deployment                   │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│ CLUSTER-ETCD-OPERATOR (post-API server)                             │
│                                                                     │
│  5. ClusterMemberController detects new master nodes                │
│     ├── masterNodeLister.List(masterNodeSelector)                   │
│     ├── For each node not yet a voting member:                      │
│     │   ├── Check etcd container is running-not-ready               │
│     │   ├── MemberAddAsLearner(peerURL)  ← Raft config change      │
│     │   │   └── Learner receives log stream from leader             │
│     │   ├── Wait for learner log ≥ 90% of leader's                 │
│     │   └── MemberPromote(memberID)      ← Raft config change      │
│     │       └── Learner → voting Follower                           │
│     └── Repeats for master-0, master-1, master-2 (one at a time)   │
│                                                                     │
│  6. Cluster state: [etcd-bootstrap(LEADER), master-0, master-1,     │
│                      master-2] = 4 voting members                   │
│                                                                     │
│  7. BootstrapTeardownController (every 1 minute):                   │
│     ├── canRemoveEtcdBootstrap:                                     │
│     │   ├── HAScalingStrategy → requires len(members) ≥ 4  ✓       │
│     │   └── All non-bootstrap members healthy?              ✓       │
│     ├── IsBootstrapComplete:                                        │
│     │   └── kube-system/bootstrap ConfigMap status=complete? ✓      │
│     ├── MemberRemove(bootstrapID)        ← Raft config change      │
│     │   └── Leader removed → triggers new election                  │
│     │       └── One of master-0/1/2 becomes new LEADER              │
│     │           (Raft term increments)                              │
│     └── Sets conditions:                                            │
│         ├── EtcdBootstrapMemberRemoved=True                         │
│         └── EtcdRunningInCluster=True                               │
│                                                                     │
│  8. Final cluster: [master-0, master-1, master-2]                   │
│     3 voting members, quorum=2, fault tolerant ✓                    │
│                                                                     │
│  9. Installer sees EtcdRunningInCluster=True                        │
│     └── Destroys the bootstrap machine entirely                     │
└─────────────────────────────────────────────────────────────────────┘
```

The bootstrap member is truly **ephemeral** — it exists only to seed the first etcd cluster so the kube-apiserver can start. Once the 3 permanent control-plane members are healthy and voting, the bootstrap member is removed and its machine is destroyed. The entire bootstrap etcd lifecycle, from birth to death, typically takes about 10-15 minutes during a standard HA cluster installation.

---

## 12. Upstream etcd vs OpenShift: What Belongs Where

The bootstrap/Raft/member-lifecycle mechanisms span two layers — **upstream etcd** (the etcd binary itself) and **OpenShift** (the operator + supporting tools). This section clarifies the boundary.

### 12.1 What Belongs to Upstream etcd (Raft Primitives)

All of the following exist in the upstream `etcd.io/etcd` codebase and are **not** OpenShift inventions.

**Cluster Formation Flags:**

```
--initial-cluster-state 'new'
    Initial cluster state ('new' when bootstrapping a new cluster or
    'existing' when adding new members to an existing cluster).
    After successful initialization, flag is ignored on restarts.
--initial-cluster 'default=http://localhost:2380'
    Initial cluster configuration for bootstrapping.
--initial-cluster-token 'etcd-cluster'
    Initial cluster token to protect from cross-cluster interaction.
```

**The Bootstrap Code Path Decision** (in `server/etcdserver/bootstrap.go`):

```go
func bootstrapCluster(cfg config.ServerConfig, bwal *bootstrappedWAL, prt http.RoundTripper) (*bootstrappedCluster, error) {
    switch {
    case bwal == nil && !cfg.NewCluster:
        c, err = bootstrapExistingClusterNoWAL(cfg, prt)   // --initial-cluster-state=existing
    case bwal == nil && cfg.NewCluster:
        c, err = bootstrapNewClusterNoWAL(cfg, prt)         // --initial-cluster-state=new
    case bwal != nil && bwal.haveWAL:
        c, err = bootstrapClusterWithWAL(cfg, bwal.meta)    // restart (WAL exists)
    }
}
```

**Four Discovery Mechanisms** (all upstream):

| Mechanism | Flag | Description |
|---|---|---|
| **Static** | `--initial-cluster` | Manually list all member peer URLs. This is what OpenShift uses |
| **V2 Discovery** | `--discovery` URL | Members register with a public discovery service (deprecated) |
| **V3 Discovery** | `--discovery-endpoints`, `--discovery-token` | Members register with a v3-based discovery service |
| **DNS SRV** | `--discovery-srv` | Members discovered via DNS SRV records |

**Member Management API** (in `client/v3/cluster.go`):

```go
// MemberAdd adds a new member into the cluster.
MemberAdd(ctx context.Context, peerAddrs []string) (*MemberAddResponse, error)

// MemberAddAsLearner adds a new learner member into the cluster.
MemberAddAsLearner(ctx context.Context, peerAddrs []string) (*MemberAddResponse, error)

// MemberRemove removes an existing member from the cluster.
MemberRemove(ctx context.Context, id uint64) (*MemberRemoveResponse, error)

// MemberPromote promotes a member from raft learner (non-voting) to raft voting member.
MemberPromote(ctx context.Context, id uint64) (*MemberPromoteResponse, error)
```

**The 90% Promotion Threshold** (in `server/etcdserver/server.go`):

```go
const readyPercentThreshold = 0.9

func (s *EtcdServer) isLearnerReady(lg *zap.Logger, id uint64) error {
    learnerReadyPercent := float64(learnerMatch) / float64(leaderMatch)
    if learnerReadyPercent < readyPercentThreshold {
        return errors.ErrLearnerNotReady
    }
    return nil
}
```

### 12.2 What OpenShift Adds (Orchestration Layer)

OpenShift's additions automate the manual steps that upstream etcd expects a human operator or external tooling to perform.

**1. The `discover-etcd-initial-cluster` Tool**

Lives in the `openshift-tools/` directory of the OpenShift etcd fork — it does **not** exist in upstream etcd.io. This tool automatically builds the `ETCD_INITIAL_CLUSTER` string by querying the live etcd cluster's member list:

```go
// openshift-tools/pkg/discover-etcd-initial-cluster/initial-cluster.go
func NewDiscoverEtcdInitialClusterCommand() *cobra.Command {
    cmd := &cobra.Command{
        Use:   "discover-etcd-initial-cluster",
        Short: "output the value for ETCD_INITIAL_CLUSTER in openshift etcd static pod",
    }
}
```

In upstream etcd, you'd either set `--initial-cluster` manually, use a discovery service, or use DNS SRV records.

**2. The Entire cluster-etcd-operator**

The CEO automates what upstream expects humans to do manually:

| What the Operator Automates | Upstream Manual Equivalent |
|---|---|
| `ClusterMemberController` calling `MemberAddAsLearner` | `etcdctl member add --learner --peer-urls=...` |
| `ClusterMemberController` calling `MemberPromote` | `etcdctl member promote <memberID>` |
| `ClusterMemberRemovalController` calling `MemberRemove` | `etcdctl member remove <memberID>` |
| `DefragController` calling `MoveLeader` | `etcdctl move-leader <transfereeID>` |
| `BootstrapTeardownController` removing bootstrap member | `etcdctl member remove <bootstrapID>` |
| Quorum safety checks (`IsQuorumFaultTolerantErr`) | Human judgment before running commands |
| `discover-etcd-initial-cluster` | Manually constructing the `--initial-cluster` string |
| The `render` command (setting env vars) | Manually writing the etcd config for the first node |

**3. The "Temporary Bootstrap Node" Pattern**

In upstream etcd, you bootstrap a 3-member cluster by starting all 3 with `--initial-cluster-state=new` and listing all 3 in `--initial-cluster` simultaneously. There is no temporary "seed" member.

OpenShift uses a different pattern because the control-plane machines don't exist yet when the cluster is first created:

```
UPSTREAM ETCD (all nodes known in advance):
  Node-1: etcd --initial-cluster=node1=...,node2=...,node3=... --initial-cluster-state=new
  Node-2: etcd --initial-cluster=node1=...,node2=...,node3=... --initial-cluster-state=new
  Node-3: etcd --initial-cluster=node1=...,node2=...,node3=... --initial-cluster-state=new
  → All 3 start together, form cluster as peers

OPENSHIFT (nodes appear asynchronously):
  Bootstrap: etcd --name=etcd-bootstrap --initial-cluster-state=new  (ONLY member)
  → API server starts
  → CEO deployed
  → master-0 appears → CEO: MemberAddAsLearner → MemberPromote
  → master-1 appears → CEO: MemberAddAsLearner → MemberPromote
  → master-2 appears → CEO: MemberAddAsLearner → MemberPromote
  → CEO: MemberRemove(etcd-bootstrap)
  → Installer destroys bootstrap machine
```

**4. Scaling Strategies**

The HA, DelayedHA, TwoNode, BootstrapInPlace, and Unsafe strategies are entirely OpenShift constructs. Upstream etcd has no concept of these — it's CEO's way of encoding different quorum requirements based on the deployment topology.

### 12.3 Feature Comparison Table

| Feature | Upstream etcd | OpenShift Addition |
|---|---|---|
| `--initial-cluster-state=new/existing` | ✅ | — |
| `MemberAddAsLearner` / `MemberPromote` / `MemberRemove` API | ✅ | — |
| `MoveLeader` API | ✅ | — |
| 90% log catch-up threshold for promotion | ✅ | — |
| `etcdctl member add --learner` | ✅ | — |
| V2/V3 discovery service | ✅ | — |
| DNS SRV discovery | ✅ | — |
| Raft consensus (leader election, terms, quorum) | ✅ | — |
| `discover-etcd-initial-cluster` tool | — | ✅ (in `openshift-tools/`) |
| Temporary bootstrap member pattern | — | ✅ |
| `BootstrapTeardownController` | — | ✅ |
| `ClusterMemberController` (automated add/promote) | — | ✅ |
| Quorum safety checks before scaling | — | ✅ |
| Scaling strategies (HA, DelayedHA, etc.) | — | ✅ |
| Static pod revision management | — | ✅ |
| `cluster-etcd-operator render` | — | ✅ |

---

## 13. Static Pod Revision/Installer Pattern: Origin and Shared Usage

The concepts of **revisions** and **installers** for static pods are **not** from upstream Kubernetes. They are an OpenShift invention implemented in the shared library **`openshift/library-go`**, consumed identically by multiple OpenShift operators.

### 13.1 What Upstream Kubernetes Provides for Static Pods

Upstream Kubernetes has exactly **one** concept for static pods: the kubelet watches a directory (typically `/etc/kubernetes/manifests/`) and any YAML file placed there becomes a pod. There is no concept of:

- Revisions (numbered config snapshots)
- Installer pods (coordinated manifest deployment to nodes)
- Rolling updates across nodes
- Revision rollback
- Version tracking per node

When you update a static pod manifest file on disk, the kubelet simply kills the old pod and starts a new one. There's no coordination across nodes, no rollback, no version history.

### 13.2 The library-go Static Pod Framework

OpenShift's control plane (kube-apiserver, etcd, kube-controller-manager, kube-scheduler) runs as static pods across multiple master nodes and needs **coordinated rolling updates with rollback safety**. This is implemented entirely in `openshift/library-go`.

The implementation lives at:

```
vendor/github.com/openshift/library-go/pkg/operator/
├── staticpod/
│   ├── controllers.go                    ← Builder pattern, wires everything
│   └── controller/
│       ├── installer/
│       │   └── installer_controller.go   ← InstallerController
│       ├── prune/
│       │   └── prune_controller.go       ← PruneController
│       ├── missingstaticpod/             ← MissingStaticPodController
│       └── staticpodstate/               ← StaticPodStateController
└── revisioncontroller/
    └── revision_controller.go            ← RevisionController
```

### 13.3 The Same Pattern in cluster-etcd-operator vs cluster-kube-apiserver-operator

Both operators wire up the **identical** library-go builder, just parameterised differently.

**cluster-etcd-operator** (`pkg/operator/starter.go`):

```go
staticpod.NewBuilder(operatorClient, kubeClient, kubeInformersForNamespaces, ...).
    WithEvents(controllerContext.EventRecorder).
    WithInstaller([]string{"cluster-etcd-operator", "installer"}).
    WithPruning([]string{"cluster-etcd-operator", "prune"}, "etcd-pod").
    WithRevisionedResources("openshift-etcd", "etcd", RevisionConfigMaps, RevisionSecrets).
    WithUnrevisionedCerts("etcd-certs", CertConfigMaps, CertSecrets).
    WithVersioning("etcd", versionRecorder).
    WithPodDisruptionBudgetGuard(...)
```

**cluster-kube-apiserver-operator** (`pkg/operator/starter.go`):

```go
staticpod.NewBuilder(operatorClient, kubeClient, kubeInformersForNamespaces, ...).
    WithEvents(controllerContext.EventRecorder).
    WithCustomInstaller([]string{"cluster-kube-apiserver-operator", "installer"}, installerErrorInjector(operatorClient)).
    WithPruning([]string{"cluster-kube-apiserver-operator", "prune"}, "kube-apiserver-pod").
    WithRevisionedResources(operatorclient.TargetNamespace, "kube-apiserver", RevisionConfigMaps, RevisionSecrets).
    WithUnrevisionedCerts("kube-apiserver-certs", CertConfigMaps, CertSecrets).
    WithVersioning("kube-apiserver", versionRecorder).
    WithMinReadyDuration(30*time.Second).
    WithStartupMonitor(...)
```

They are structurally identical — same builder, same controller chain, just different operand names and resource lists.

### 13.4 The OpenShift-Specific API Types

The revision tracking is backed by OpenShift-specific CRDs defined in `openshift/api`:

```go
// vendor/github.com/openshift/api/operator/v1/types.go
type StaticPodOperatorSpec struct {
    OperatorSpec `json:",inline"`
    ForceRedeploymentReason string `json:"forceRedeploymentReason"`
    FailedRevisionLimit     int32  `json:"failedRevisionLimit,omitempty"`
    SucceededRevisionLimit  int32  `json:"succeededRevisionLimit,omitempty"`
}

type StaticPodOperatorStatus struct {
    OperatorStatus `json:",inline"`
    LatestAvailableRevisionReason string       `json:"latestAvailableRevisionReason,omitempty"`
    NodeStatuses                  []NodeStatus `json:"nodeStatuses,omitempty"`
}

type NodeStatus struct {
    NodeName        string `json:"nodeName"`
    CurrentRevision int32  `json:"currentRevision,omitempty"`
    TargetRevision  int32  `json:"targetRevision,omitempty"`
    // ...
}
```

These CRDs are in the `operator.openshift.io/v1` API group — they do **not** exist in upstream Kubernetes.

### 13.5 The `ToControllers()` Method: What Gets Created

The `library-go` builder's `ToControllers()` creates the same set of controllers for all static pod operators:

```go
// vendor/github.com/openshift/library-go/pkg/operator/staticpod/controllers.go
func (b *staticPodOperatorControllerBuilder) ToControllers() (manager.ControllerManager, error) {
    // 1. RevisionController — detects config changes, creates revision-N snapshots
    manager.WithController(revisioncontroller.NewRevisionController(...), 1)

    // 2. InstallerController — creates installer pods on each node
    manager.WithController(installer.NewInstallerController(...), 1)

    // 3. InstallerStateController — monitors installer pod progress
    manager.WithController(installerstate.NewInstallerStateController(...), 1)

    // 4. StaticPodStateController — monitors actual static pod health
    manager.WithController(staticpodstate.NewStaticPodStateController(...), 1)

    // 5. PruneController — cleans up old revision resources from disk
    manager.WithController(prune.NewPruneController(...), 1)
}
```

### 13.6 All Four OpenShift Static Pod Operators

All four OpenShift static pod operators consume this shared framework:

| Operator | CRD | Operand Namespace | Static Pod |
|---|---|---|---|
| `cluster-etcd-operator` | `etcds.operator.openshift.io` | `openshift-etcd` | `etcd-pod` |
| `cluster-kube-apiserver-operator` | `kubeapiservers.operator.openshift.io` | `openshift-kube-apiserver` | `kube-apiserver-pod` |
| `cluster-kube-controller-manager-operator` | `kubecontrollermanagers.operator.openshift.io` | `openshift-kube-controller-manager` | `kube-controller-manager-pod` |
| `cluster-kube-scheduler-operator` | `kubeschedulers.operator.openshift.io` | `openshift-kube-scheduler` | `openshift-kube-scheduler-pod` |

Each has its own operator-specific controllers (e.g., CEO's `DefragController`, `ClusterMemberController`), but the revision/installer pipeline is identical shared `library-go` code.

### 13.7 Why OpenShift Needed This (vs Upstream kubeadm)

In upstream Kubernetes (e.g., `kubeadm`-based clusters):

```
Admin runs: kubeadm upgrade apply v1.30.0
  → kubeadm rewrites /etc/kubernetes/manifests/kube-apiserver.yaml on EACH master node
  → kubelet detects file change → kills old pod → starts new pod
  → No revision history, no rollback, no coordination between nodes
  → If the new pod crashes, kubelet just keeps restarting it (CrashLoopBackOff)
```

OpenShift needed something much more robust for production:

- **Rollback**: If revision N fails, fall back to revision N-1 automatically
- **Coordination**: Update one node at a time, wait for it to be healthy before proceeding
- **Audit trail**: Know what config was running at each revision on each node
- **Safety**: Don't start a rollout if the cluster can't tolerate losing one member (CEO's quorum check)
- **Pruning**: Clean up old revisions from disk so nodes don't run out of space

### 13.8 Layer Comparison

| Concept | Upstream Kubernetes | OpenShift library-go | Individual Operator |
|---|---|---|---|
| Static pods (file on disk → pod) | ✅ kubelet | — | — |
| Mirror pods (API visibility) | ✅ kubelet | — | — |
| Revisions (numbered config snapshots) | — | ✅ `RevisionController` | — |
| Installer pods (write manifests to nodes) | — | ✅ `InstallerController` | — |
| Rolling updates across nodes | — | ✅ `InstallerController` | — |
| Revision pruning | — | ✅ `PruneController` | — |
| Startup monitoring & fallback | — | ✅ `StartupMonitor` | — |
| PDB guard during rollout | — | ✅ `PodDisruptionBudgetGuard` | — |
| Per-node revision status tracking | — | ✅ `NodeStatus` in CRD | — |
| Config observation (what to put in revisions) | — | — | ✅ each operator's `ConfigObserver` |
| Quorum safety gate (pre-revision check) | — | — | ✅ CEO's `IsSafeToUpdateRevision` |
| Operand-specific health/defrag/certs | — | — | ✅ each operator's domain controllers |

In summary: **upstream Kubernetes provides only the static pod primitive** (kubelet watches a directory). **OpenShift's library-go builds the entire revision/installer/rollback machinery on top**, and **all four static pod operators share it identically**. The individual operators add only their operand-specific logic (config observation, health checks, domain-specific safety gates).

---

## 14. Deep Dive: Why the Static Pod Revision/Installer Pattern Exists

This section explains the **purpose** of the revision/installer pattern, the **problem** it solves that upstream Kubernetes does not address, and the **specific leverage** it provides to OpenShift.

### 14.1 The Problem: Static Pods Have Zero Lifecycle Management

In upstream Kubernetes, the kubelet's static pod mechanism is deliberately primitive:

1. Watch a directory (`/etc/kubernetes/manifests/`)
2. If a YAML file appears → start a pod
3. If a YAML file changes → kill old pod, start new pod
4. If a YAML file disappears → kill the pod

That's the **entire** mechanism. No transitions, no coordination, no safety checks.

Consider what happens when you update the kube-apiserver config on a 3-node cluster using `kubeadm` (upstream):

```
Admin runs: kubeadm upgrade apply v1.30.0

  Node-1: kubeadm rewrites /etc/kubernetes/manifests/kube-apiserver.yaml
          → kubelet kills old pod, starts new one
          → If new pod fails: CrashLoopBackOff. No rollback.
          → While this is happening...

  Node-2: kubeadm ALSO rewrites its manifest (possibly concurrently!)
          → kubelet kills old pod, starts new one
          → Now TWO kube-apiservers are down or degraded

  Node-3: kubeadm rewrites its manifest too
          → ALL THREE kube-apiservers are disrupted simultaneously
```

There is no guarantee that Node-1's new pod is healthy before touching Node-2. No rollback if the new config is broken. No record of what config was running before the change. No way to know which revision is on which node. No prevention of accidentally disrupting quorum.

**For a dev cluster this is acceptable. For production OpenShift, it is catastrophic.** A bad cipher suite change, a misconfigured audit policy, or a broken cert rotation could simultaneously take down all 3 kube-apiservers, making the cluster completely unrecoverable via the API.

### 14.2 What Revisions Solve: Immutable Config Snapshots

The `RevisionController` creates **immutable numbered snapshots** of every ConfigMap and Secret that feeds into the static pod. The detection logic:

```go
// vendor/.../revisioncontroller/revision_controller.go:158-193
func (c RevisionController) isLatestRevisionCurrent(ctx context.Context, revision int32) (bool, bool, string) {
    for _, cm := range c.configMaps {
        // Get the CURRENT configmap (live, mutable)
        required, _ := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, cm.Name, ...)
        // Get the SNAPSHOT at the latest revision (immutable)
        existing, _ := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, nameFor(cm.Name, revision), ...)

        if !equality.Semantic.DeepEqual(existingData, requiredData) {
            configChanges = append(configChanges, fmt.Sprintf("configmap/%s has changed", cm.Name))
        }
    }
    // If any changes detected → create revision N+1
}
```

The naming convention is simple: `nameFor("etcd-pod", 7)` = `"etcd-pod-7"`. On a running cluster, this looks like:

```
ConfigMaps in openshift-etcd:
  etcd-pod          ← CURRENT (mutable, being watched)
  etcd-pod-5        ← revision 5 snapshot (immutable)
  etcd-pod-6        ← revision 6 snapshot (immutable)
  etcd-pod-7        ← revision 7 snapshot (immutable, latest)
  revision-status-5 ← status of revision 5
  revision-status-6 ← status of revision 6
  revision-status-7 ← status of revision 7
```

**Why this matters:**

- You can always **diff** any two revisions to see exactly what changed
- Every node runs a **specific, identifiable** revision — no ambiguity about which config is on which node
- Rollback has a concrete target: "go back to revision 6" is a well-defined operation
- The snapshot is immutable — no one can accidentally modify a revision that's already deployed

### 14.3 What the Installer Solves: Coordinated Node-by-Node Rollout

The `InstallerController` creates a **privileged pod on each node** that writes the static pod manifest to disk. The critical design: **only one node at a time**.

The `nodeToStartRevisionWith` function encodes the selection priority:

```go
// vendor/.../installer/installer_controller.go:335-420
// nodeToStartRevisionWith returns a node index i and guarantees for every node < i that it is
// - not updating
// - ready
// - at the revision claimed in CurrentRevision.
func nodeToStartRevisionWith(ctx context.Context, ...) (int, string, error) {
    // Priority 1: Continue with a node already upgrading (don't abandon mid-rollout)
    for i := range nodes {
        if nodes[i].TargetRevision != 0 {
            return i, "node is progressing towards target", nil
        }
    }

    // Priority 2: Handle failed revisions first
    for i := range nodes {
        if nodes[i].LastFailedRevision > mostCurrent {
            return i, "node has failed revisions", nil
        }
    }

    // Priority 3: Pick the oldest not-ready node
    // Priority 4: Pick the node with the oldest wrong revision
    // Priority 5: Pick the node with the oldest current revision
}
```

The installer pod physically writes the manifest to the node's filesystem:

```go
// vendor/.../installerpod/cmd.go:625-640
    // Write the pod manifest to the revision-specific resource directory
    klog.Infof("Writing pod manifest %q ...", path.Join(resourceDir, manifestFileName))
    fsutil.WriteFileFsync(path.Join(resourceDir, manifestFileName), finalPodBytes, 0600)

    // Remove the existing manifest to ensure kubelet gets a "create" inotify event
    os.Remove(path.Join(o.PodManifestDir, manifestFileName))

    // Write the new manifest to the kubelet's watched directory
    klog.Infof("Writing static pod manifest %q ...", path.Join(o.PodManifestDir, manifestFileName))
    fsutil.WriteFileFsync(path.Join(o.PodManifestDir, manifestFileName), finalPodBytes, 0600)
```

The physical layout on each node:

```
/etc/kubernetes/static-pod-resources/
├── etcd-pod-7/              ← revision 7 resources (certs, configs)
│   ├── etcd-pod.yaml        ← pod manifest for revision 7
│   ├── configmaps/          ← snapshot of ConfigMaps at revision 7
│   └── secrets/             ← snapshot of Secrets at revision 7
├── etcd-pod-6/              ← revision 6 resources (still on disk for rollback)
└── ...

/etc/kubernetes/manifests/
└── etcd-pod.yaml            ← THE live manifest kubelet watches
                               (replaced by installer pod from revision-N dir)
```

**Why this matters:**

- **Only one node is disrupted at any time** — the other 2 keep serving, maintaining quorum
- **The previous revision's resources stay on disk** — available for instant rollback
- **The installer pod runs as a regular pod** — visible in `kubectl get pods`, has logs, can be debugged
- **If the installer pod fails** (e.g., node is unreachable), it's retried — the rollout doesn't silently stall

### 14.4 What the Startup Monitor Solves: Automatic Rollback

After the installer pod writes the new manifest and the kubelet starts the new static pod, **how do you know it's actually healthy?**

The startup monitor runs alongside the static pod and continuously probes the new revision. If the new pod doesn't become ready within the timeout, it executes the fallback procedure:

```go
// vendor/.../startupmonitor/fallback.go:90-145
    // step 1: create the last known good revision file
    f.createLastKnowGoodRevisionFor(prevRev)

    // step 2: copy the last known good revision manifest (= start the old revision pod)
    lastKnownGoodPod, _ := readPod(f.io, f.lastKnownGoodManifestDstPath())

    // annotate with fallback metadata
    lastKnownGoodPod.Annotations[annotations.FallbackForRevision] = fmt.Sprintf("%d", f.revision)
    lastKnownGoodPod.Annotations[annotations.FallbackReason] = reason
    lastKnownGoodPod.Annotations[annotations.FallbackMessage] = message

    // remove the existing (broken) manifest
    f.io.Remove(rootTargetManifestPath)

    // write the last-known-good manifest → kubelet starts the old (working) pod
    f.io.WriteFile(rootTargetManifestPath, lastKnownGoodPodBytes, 0644)
```

The concrete scenario:

1. Installer deploys revision 8 on Node-1
2. The new kube-apiserver pod starts but crashes (e.g., bad TLS config)
3. Startup monitor detects the failure after the timeout
4. Startup monitor **automatically replaces the manifest with revision 7** (last known good)
5. Kubelet restarts the pod with the working config
6. The operator sees the fallback and **stops the rollout** — Nodes 2 and 3 stay on revision 7

The `NodeStatus` tracks all of this:

```go
// vendor/github.com/openshift/api/operator/v1/types.go
type NodeStatus struct {
    NodeName                string   // which node
    CurrentRevision         int32    // what's running successfully
    TargetRevision          int32    // what we're trying to install (0 = not progressing)
    LastFailedRevision      int32    // last revision that failed
    LastFailedCount         int      // how many times it failed
    LastFallbackCount       int      // how many times we fell back to a previous revision
    LastFailedRevisionErrors []string // human-readable errors
}
```

**Why this matters:**

- **Bad configs don't cascade** — if revision 8 is broken, only 1 of 3 nodes is affected, and it automatically recovers
- **The cluster admin sees exactly what happened** — `LastFailedRevision=8`, `LastFallbackCount=1`, `LastFailedRevisionErrors=["readyz probe failed"]`
- **No human intervention required for recovery** — the startup monitor handles it autonomously

### 14.5 What the Quorum Gate Solves: etcd-Specific Safety

The CEO adds an additional safety layer that the kube-apiserver-operator doesn't need. Before the `RevisionController` is even allowed to create a new revision, it must pass a quorum check:

```go
// pkg/operator/starter.go:321-323
quorumSafe := func(ctx context.Context) (bool, error) {
    return quorumChecker.IsSafeToUpdateRevision()
}
```

This calls `CheckSafeToScaleCluster` which verifies:

- All etcd members are healthy
- The cluster is **fault tolerant** (healthy members > quorum + 1)
- No other revision rollout is in progress

**Why etcd needs this but kube-apiserver doesn't:**

- If you lose one kube-apiserver during a rollout, the load balancer routes to the other two — degraded but survivable
- If you lose one etcd member during a rollout **and** another member was already unhealthy, you **lose quorum** — the entire cluster becomes read-only and unrecoverable without manual intervention

### 14.6 Why Upstream Kubernetes Doesn't Have This

**1. Upstream Kubernetes doesn't manage its own control plane**

Upstream Kubernetes (`k8s.io/kubernetes`) is the platform itself — it provides Deployments, StatefulSets, DaemonSets for managing user workloads. But it deliberately does **not** manage its own control-plane components. That's left to external tools:

- `kubeadm` — the official bootstrapping/upgrade tool
- Cloud providers (GKE, EKS, AKS) — each has proprietary control-plane management
- Cluster API — a SIG project for declarative cluster lifecycle

**2. Different deployment models have different needs**

- **Cloud-managed K8s** (GKE, EKS): The control plane runs in the provider's infrastructure — you never see the static pods, and the provider handles updates
- **kubeadm**: Assumes you have SSH access to each node and run `kubeadm upgrade` manually
- **OpenShift**: Expects fully automated, operator-driven lifecycle — no SSH, no manual steps

A revision/installer system would be too opinionated for upstream K8s to mandate for all deployment models.

**3. The kubelet's static pod support is intentionally minimal**

The kubelet team's philosophy is that static pods are a **bootstrapping primitive** — they exist so the control plane can start before the API server is available. They're not intended to be a full lifecycle management system. The kubelet watches a directory, starts pods from YAML files, and creates mirror pods in the API for visibility. That's the contract.

### 14.7 The Complete Value Proposition

| Capability | Upstream K8s (kubeadm) | OpenShift with Revisions |
|---|---|---|
| **Update one node at a time** | ❌ Updates all nodes when you run it | ✅ InstallerController processes one node, waits for health, then proceeds |
| **Automatic rollback** | ❌ Bad config → CrashLoopBackOff → manual fix | ✅ Startup monitor detects failure → replaces with last known good revision |
| **Config diff between revisions** | ❌ No history — only the current file on disk | ✅ Every revision is an immutable snapshot of all ConfigMaps + Secrets |
| **Per-node status tracking** | ❌ No visibility into which node has which config | ✅ `NodeStatus.CurrentRevision`, `TargetRevision`, `LastFailedRevision` per node |
| **Quorum-aware updates (etcd)** | ❌ No concept of quorum | ✅ `IsSafeToUpdateRevision` blocks revision creation until fault-tolerant |
| **Audit trail** | ❌ No record of what changed or when | ✅ Revision-status ConfigMaps, operator conditions, events |
| **Disk cleanup** | ❌ Only current manifest on disk | ✅ PruneController keeps N successful + N failed revisions, deletes the rest |
| **Disruption budget** | ❌ Not applicable to static pods upstream | ✅ PDB guard pods ensure load balancers respect the rollout |
| **Automated (no SSH)** | ❌ kubeadm requires node access | ✅ Installer pod runs via the API — fully automated |

### 14.8 The Fundamental Design Insight

OpenShift treats the control plane as a **managed workload** that should have the same reliability guarantees as any production application — rolling updates, automatic rollback, health checking, audit trails.

Upstream Kubernetes treats the control plane as **infrastructure that external tooling manages**, and deliberately stays out of the lifecycle management business.

The `library-go` revision/installer framework bridges this gap — it turns the kubelet's primitive "watch a directory" mechanism into a full **production-grade rolling deployment system** with immutable snapshots, coordinated node-by-node updates, automatic fallback, per-node status tracking, and quorum-aware safety gates. This is the single biggest architectural difference between how OpenShift and vanilla Kubernetes manage their control planes.

---

## 15. How the Watcher Detects Config Changes — The Full Informer Chain

The previous section explained *what* the revision/installer pipeline does. This section traces *how* it knows when to run — the complete event chain from a ConfigMap modification in the kube-apiserver all the way to the RevisionController creating a new revision. This is a **seven-layer pipeline**.

### 15.1 Layer 1: The kube-apiserver Watch API (HTTP/2 Streaming)

When any client (e.g., `kubectl`, another controller like `TargetConfigController`) modifies a ConfigMap such as `etcd-pod` or `etcd-endpoints` in the `openshift-etcd` namespace, the kube-apiserver persists the change to its backing etcd store. The kube-apiserver then **pushes** this change to all active watch streams monitoring that resource type and namespace.

The ConfigMap informer sets up this connection via a generated `ListWatch` struct:

**Source**: `vendor/k8s.io/client-go/informers/core/v1/configmap.go` (lines 71–89)

```go
return cache.NewSharedIndexInformerWithOptions(
    cache.ToListWatcherWithWatchListSemantics(&cache.ListWatch{
        ListFunc: func(opts metav1.ListOptions) (runtime.Object, error) {
            return client.CoreV1().ConfigMaps(namespace).List(context.Background(), opts)
        },
        WatchFunc: func(opts metav1.ListOptions) (watch.Interface, error) {
            return client.CoreV1().ConfigMaps(namespace).Watch(context.Background(), opts)
        },
    }),
)
```

- `ListFunc` performs the initial full listing of all ConfigMaps in the namespace.
- `WatchFunc` opens a **long-lived HTTP/2 streaming connection** to the kube-apiserver, receiving events (Added, Modified, Deleted) as they happen in real time.

### 15.2 Layer 2: The Reflector — LIST + WATCH Loop

The `Reflector` is the client-go component that orchestrates the LIST-then-WATCH flow.

**Source**: `vendor/k8s.io/client-go/tools/cache/reflector.go`

**On startup:**

1. **LIST** — Fetches all existing ConfigMaps for the namespace, populating the local cache with the current state. Records the `ResourceVersion` from the response.

2. **WATCH** — Opens a persistent streaming connection starting from the LIST's `ResourceVersion`:

```go
// reflector.go lines 588–605
timeoutSeconds := int64(r.minWatchTimeout.Seconds() + rand.Float64()*(r.maxWatchTimeout.Seconds()-r.minWatchTimeout.Seconds()))
options := metav1.ListOptions{
    ResourceVersion: r.LastSyncResourceVersion(),
    TimeoutSeconds:  &timeoutSeconds,
    AllowWatchBookmarks: true,
}
w, err = r.listerWatcher.WatchWithContext(ctx, options)
```

Key design points:
- `ResourceVersion` ensures the watch starts **exactly where the LIST left off** — no duplicates, no gaps.
- `TimeoutSeconds` prevents hung watchers; the reflector automatically reconnects on timeout.
- `AllowWatchBookmarks` reduces load on the apiserver by receiving periodic bookmark events instead of full re-lists.

**When events arrive**, the `handleWatch` function updates the local store:

```go
// reflector.go lines 1037–1058
switch event.Type {
case watch.Added:
    err := store.Add(event.Object)
case watch.Modified:
    err := store.Update(event.Object)
case watch.Deleted:
    err := store.Delete(event.Object)
case watch.Bookmark:
    // just update resourceVersion, no object change
}
```

### 15.3 Layer 3: The SharedInformer's Processor — Fan-out to Handlers

When the Reflector updates the store, the `SharedIndexInformer` converts the store mutation into event notifications. It implements `ResourceEventHandler` on itself:

**Source**: `vendor/k8s.io/client-go/tools/cache/shared_informer.go` (lines 961–995)

```go
func (s *sharedIndexInformer) OnAdd(obj interface{}, isInInitialList bool) {
    s.cacheMutationDetector.AddObject(obj)
    s.processor.distribute(addNotification{newObj: obj, isInInitialList: isInInitialList}, false)
}

func (s *sharedIndexInformer) OnUpdate(old, new interface{}) {
    isSync := false
    // Events that didn't change resourceVersion are treated as resync events
    if accessor, err := meta.Accessor(new); err == nil {
        if oldAccessor, err := meta.Accessor(old); err == nil {
            isSync = accessor.GetResourceVersion() == oldAccessor.GetResourceVersion()
        }
    }
    s.processor.distribute(updateNotification{oldObj: old, newObj: new}, isSync)
}

func (s *sharedIndexInformer) OnDelete(old interface{}) {
    s.processor.distribute(deleteNotification{oldObj: old}, false)
}
```

The `distribute` method fans out the notification to **all registered listeners**:

```go
// shared_informer.go lines 1094–1118
func (p *sharedProcessor) distribute(obj interface{}, sync bool) {
    p.listenersLock.RLock()
    defer p.listenersLock.RUnlock()
    for listener, isSyncing := range p.listeners {
        switch {
        case !sync:
            listener.add(obj)  // non-sync messages go to every listener
        case isSyncing:
            listener.add(obj)  // sync messages go only to syncing listeners
        }
    }
}
```

Each `processorListener` has its own goroutine (`run`) with an unbounded ring buffer (`pop` goroutine) that delivers events to the registered handler:

```go
// shared_informer.go lines 1330–1370
func (p *processorListener) run() {
    for next := range p.nextCh {
        switch notification := next.(type) {
        case updateNotification:
            p.handler.OnUpdate(notification.oldObj, notification.newObj)
        case addNotification:
            p.handler.OnAdd(notification.newObj, notification.isInInitialList)
        case deleteNotification:
            p.handler.OnDelete(notification.oldObj)
        }
    }
}
```

### 15.4 Layer 4: The Factory Event Handler — Enqueue to Work Queue

The handler registered on the informer is **not** the RevisionController's `sync` function directly. It's the library-go factory's `eventHandler`, which was wired up during `ToController()`:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/factory.go` (lines 315–329)

```go
// ToController() — for each informer:
informer.AddEventHandler(
    c.syncContext.(syncContext).eventHandler(DefaultQueueKeysFunc, f.informers[i].filter),
)
```

The event handler converts any Add/Update/Delete notification into a **queue enqueue operation**:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/controller_context.go` (lines 47–93)

```go
func (c syncContext) eventHandler(queueKeysFunc ObjectQueueKeysFunc, filter EventFilterFunc) cache.ResourceEventHandler {
    resourceEventHandler := cache.ResourceEventHandlerFuncs{
        AddFunc: func(obj interface{}) {
            runtimeObj, ok := obj.(runtime.Object)
            if !ok { return }
            c.enqueueKeys(queueKeysFunc(runtimeObj)...)
        },
        UpdateFunc: func(old, new interface{}) {
            runtimeObj, ok := new.(runtime.Object)
            if !ok { return }
            c.enqueueKeys(queueKeysFunc(runtimeObj)...)
        },
        DeleteFunc: func(obj interface{}) {
            // ... (handles tombstones too)
            c.enqueueKeys(queueKeysFunc(runtimeObj)...)
        },
    }
}

func (c syncContext) enqueueKeys(keys ...string) {
    for _, qKey := range keys {
        c.queue.Add(qKey)
    }
}
```

For the RevisionController (and most library-go controllers), `DefaultQueueKeysFunc` is used, which returns a **single constant sentinel key**:

```go
// factory.go lines 19–25
const DefaultQueueKey = "key"

func DefaultQueueKeysFunc(_ runtime.Object) []string {
    return []string{DefaultQueueKey}
}
```

This is a critical design choice:
- The controller **doesn't care which specific ConfigMap changed**. It just knows "something changed, run my sync."
- The rate-limited work queue **deduplicates** items by key. So 10 rapid ConfigMap changes still result in a single `"key"` entry — a single sync pass.

### 15.5 Layer 5: The Worker Loop — Dequeue and Call sync()

The `baseController.Run` starts worker goroutines that continuously poll the queue:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/base_controller.go` (lines 87–181)

```go
func (c *baseController) Run(ctx context.Context, workers int) {
    // 1. Wait for all informer caches to sync (up to 10 minutes)
    err := waitForNamedCacheSync(c.name, cacheSyncCtx.Done(), c.cachesToSync...)

    // 2. Start worker goroutines
    for i := 1; i <= workers; i++ {
        go func() {
            c.runWorker(queueContext)
        }()
    }

    // 3. Start periodic resync timer
    if c.resyncEvery > 0 {
        go func() {
            wait.UntilWithContext(ctx, func(ctx context.Context) {
                c.syncContext.Queue().Add(DefaultQueueKey)
            }, c.resyncEvery)
        }()
    }

    <-ctx.Done()  // block until shutdown
}
```

Each worker loops calling `processNextWorkItem`:

```go
// base_controller.go lines 256–286
func (c *baseController) processNextWorkItem(queueCtx context.Context) {
    key, quit := c.syncContext.Queue().Get()  // blocks until item available
    if quit { return }
    defer c.syncContext.Queue().Done(key)

    if err := c.reconcile(queueCtx, syncCtx); err != nil {
        c.syncContext.Queue().AddRateLimited(key)  // re-enqueue with backoff
        return
    }
    c.syncContext.Queue().Forget(key)  // success — reset backoff
}
```

The `reconcile` call invokes the sync function that was registered via `WithSync(c.sync)`.

### 15.6 Layer 6: The RevisionController's sync — Content Comparison

The sync function calls `createRevisionIfNeeded` → `isLatestRevisionCurrent`. This is where **actual content diffing** happens:

**Source**: `vendor/github.com/openshift/library-go/pkg/operator/revisioncontroller/revision_controller.go` (lines 158–230)

```go
func (c RevisionController) isLatestRevisionCurrent(ctx context.Context, revision int32) (bool, bool, string) {
    configChanges := []string{}
    for _, cm := range c.configMaps {
        // Get the CURRENT config
        required, err := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, cm.Name, ...)
        // Get the REVISION SNAPSHOT
        existing, err := c.configMapGetter.ConfigMaps(c.targetNamespace).Get(ctx, nameFor(cm.Name, revision), ...)
        // Compare using semantic deep equal
        if !equality.Semantic.DeepEqual(existingData, requiredData) {
            configChanges = append(configChanges, fmt.Sprintf("%s configmap/%s has %s", req, cm.Name, verb))
        }
    }
    // Same loop for secrets...
}
```

For each tracked resource, it compares:
- **`etcd-pod`** (current live) vs **`etcd-pod-N`** (revision N snapshot)
- **`etcd-endpoints`** (current live) vs **`etcd-endpoints-N`** (revision N snapshot)
- **`etcd-all-bundles`** (current live) vs **`etcd-all-bundles-N`** (revision N snapshot)
- **`etcd-all-certs`** (current live) vs **`etcd-all-certs-N`** (revision N snapshot)

If `equality.Semantic.DeepEqual` returns `false` for **any** resource, a new revision N+1 is created.

### 15.7 Layer 7: The Resync Safety Net — Periodic Reconciliation

Even if a watch event is somehow missed (network glitch, apiserver restart, watch timeout), the factory provides a **periodic resync** timer. The RevisionController is configured with `ResyncEvery(1*time.Minute)`:

```go
// revision_controller.go lines 95–107
return factory.New().
    WithInformers(
        operatorClient.Informer(),
        kubeInformersForTargetNamespace.Core().V1().ConfigMaps().Informer(),
        kubeInformersForTargetNamespace.Core().V1().Secrets().Informer(),
    ).
    WithSync(c.sync).
    WithSyncDegradedOnError(operatorClient).
    ResyncEvery(1*time.Minute).
    ToController("RevisionController", eventRecorder)
```

Every 60 seconds, `DefaultQueueKey` (`"key"`) is enqueued regardless of any watch events:

```go
// base_controller.go line 150
wait.UntilWithContext(ctx, func(ctx context.Context) {
    c.syncContext.Queue().Add(DefaultQueueKey)
}, c.resyncEvery)
```

This guarantees the sync runs periodically for **convergence** — even in the absence of detected changes.

### 15.8 The Three Informers of the RevisionController

Here's exactly which informers the RevisionController registers:

```go
// revision_controller.go lines 95–100
return factory.New().
    WithInformers(
        operatorClient.Informer(),                                        // 1
        kubeInformersForTargetNamespace.Core().V1().ConfigMaps().Informer(), // 2
        kubeInformersForTargetNamespace.Core().V1().Secrets().Informer(),    // 3
    )
```

| # | Informer | What It Watches | Why It Triggers sync |
|---|----------|----------------|---------------------|
| 1 | `operatorClient.Informer()` | The `Etcd` CR (`operator.openshift.io/v1`) | Detects spec changes (e.g., `ForceRedeploymentReason`) |
| 2 | `ConfigMaps().Informer()` | All ConfigMaps in `openshift-etcd` | Detects changes to `etcd-pod`, `etcd-endpoints`, `etcd-all-bundles` |
| 3 | `Secrets().Informer()` | All Secrets in `openshift-etcd` | Detects changes to `etcd-all-certs` |

These are **namespace-scoped** informers created by `kubeInformersForNamespaces.InformersFor("openshift-etcd")`, so they only watch resources in that single namespace — not the entire cluster.

### 15.9 The CEO's Tracked Revision Resources

The CEO defines the specific resources whose content changes trigger new revisions:

**Source**: `pkg/operator/starter.go` (lines 686–694)

```go
var RevisionConfigMaps = []revision.RevisionResource{
    {Name: "etcd-pod"},
    {Name: "etcd-endpoints"},
    {Name: "etcd-all-bundles"},
}

var RevisionSecrets = []revision.RevisionResource{
    {Name: "etcd-all-certs"},
}
```

Important distinction: the informer watches are **broad** (all ConfigMaps/Secrets in the namespace), but the sync function is **selective** (only compares the 4 specific resources listed above). A change to any ConfigMap in `openshift-etcd` triggers a sync, but only changes to these 4 tracked resources actually produce a new revision.

### 15.10 Complete Event Flow

```
  kubectl edit cm etcd-pod -n openshift-etcd
  (or TargetConfigController modifies it)
              │
              ▼
  ┌───────────────────────────┐
  │     kube-apiserver        │  Persists to etcd, pushes event on watch stream
  │   (HTTP/2 streaming)      │
  └───────────┬───────────────┘
              │  watch.Modified event
              ▼
  ┌───────────────────────────┐
  │       Reflector           │  store.Update() — updates local DeltaFIFO
  │     (LIST + WATCH)        │
  └───────────┬───────────────┘
              │  processDeltas → OnUpdate()
              ▼
  ┌───────────────────────────┐
  │   SharedIndexInformer     │  processor.distribute(updateNotification)
  │     (local cache)         │
  └───────────┬───────────────┘
              │  notification via buffered channel
              ▼
  ┌───────────────────────────┐
  │   processorListener       │  handler.OnUpdate() — calls factory eventHandler
  │   (per-handler goroutine) │
  └───────────┬───────────────┘
              │  enqueueKeys("key")
              ▼
  ┌───────────────────────────┐
  │   Rate-Limited WorkQueue  │  Deduplicates: 10 rapid changes = 1 "key" entry
  │   (workqueue)             │
  └───────────┬───────────────┘
              │  processNextWorkItem() dequeues "key"
              ▼
  ┌───────────────────────────┐
  │   RevisionController      │  sync() → isLatestRevisionCurrent()
  │        .sync()            │  Compares etcd-pod vs etcd-pod-N
  │                           │  If different → createNewRevision(N+1)
  └───────────────────────────┘
```

### 15.11 Key Design Insights

1. **Push-based, not polling**: The watch stream is a push mechanism. The kube-apiserver notifies clients immediately when state changes. The 1-minute resync is purely a safety net.

2. **Shared informers**: Multiple controllers share the same ConfigMap informer for `openshift-etcd`. The `SharedInformerFactory` ensures only one watch connection exists per resource type per namespace, regardless of how many controllers need that data.

3. **Content-addressed revisions**: The system doesn't create a new revision just because "something was touched." It uses `equality.Semantic.DeepEqual` to compare actual data content. Touching a ConfigMap without changing its data produces no new revision.

4. **Constant queue key for deduplication**: Using `"key"` as the universal queue key means the work queue naturally coalesces multiple rapid changes into a single sync pass. This prevents thundering-herd behavior when multiple ConfigMaps change simultaneously (e.g., during a cert rotation where both `etcd-all-bundles` and `etcd-all-certs` change).

5. **Broad watch, selective action**: The informer watches *all* ConfigMaps in the namespace, but the sync only checks the 4 tracked resources. This is intentional — it's simpler and more reliable than trying to filter at the informer level, and the sync function is cheap when nothing relevant changed.

6. **Cache-first reads**: The `configMapGetter` used by `isLatestRevisionCurrent` is a `CachedConfigMapGetter` (set up in `ToControllers`), which reads from the informer's local cache rather than hitting the API server. This makes the content comparison fast and avoids additional API load.

### 15.12 Ownership Boundary — Upstream Kubernetes vs OpenShift

The seven-layer pipeline has a clean ownership split between upstream Kubernetes `client-go` and OpenShift's `library-go`:

| Layer | Package | Owner |
|-------|---------|-------|
| 1 — kube-apiserver watch API | `k8s.io/apiserver` | **Upstream Kubernetes** |
| 2 — Reflector (LIST+WATCH) | `k8s.io/client-go/tools/cache` | **Upstream Kubernetes** |
| 3 — SharedIndexInformer + processor | `k8s.io/client-go/tools/cache` | **Upstream Kubernetes** |
| 4 — Factory eventHandler + work queue | `github.com/openshift/library-go/pkg/controller/factory` | **OpenShift (library-go)** |
| 5 — Worker loop + processNextWorkItem | `github.com/openshift/library-go/pkg/controller/factory` | **OpenShift (library-go)** |
| 6 — RevisionController sync + content diff | `github.com/openshift/library-go/pkg/operator/revisioncontroller` | **OpenShift (library-go)** |
| 7 — Resync safety net (periodic enqueue) | `github.com/openshift/library-go/pkg/controller/factory` | **OpenShift (library-go)** |

**Layers 1–3** are pure upstream `client-go` — the same code that every Kubernetes controller uses (including upstream controllers like the Deployment controller, ReplicaSet controller, etc.). This is the standard Kubernetes informer framework.

**Layer 4 is the handoff point.** The upstream `SharedIndexInformer` exposes `AddEventHandler()` — a standard `client-go` API. The *handler* that gets registered is OpenShift's `syncContext.eventHandler()` from library-go's factory package. That's where OpenShift takes over.

The upstream informer framework is designed to be **handler-agnostic** — it calls whatever `ResourceEventHandler` you register. Library-go plugs in its own handler that converts informer events into work queue items, then drives its own worker loop, reconcile pattern, degraded-status reporting, and the entire revision/installer pipeline on top.

In essence:
- **Upstream `client-go`** answers: *"What changed?"* — watch stream → local cache → notify handlers.
- **OpenShift `library-go`** answers: *"What do we do about it?"* — enqueue → sync → diff content → create revision → install on node.

---

## 16. Rollback Scenario — What Happens When a New Revision Fails (e.g., OOM)

This section traces a concrete failure scenario end-to-end: revision 7 is healthy across all 3 control-plane nodes, a config change triggers revision 8, and the new etcd pod OOM-kills on the first node.

### 16.1 Setup: The Healthy State

Before the change, the cluster is stable:

```
master-0: CurrentRevision=7, TargetRevision=0 (not updating)
master-1: CurrentRevision=7, TargetRevision=0
master-2: CurrentRevision=7, TargetRevision=0
```

All three etcd pods are healthy, quorum is 2-of-3.

### 16.2 What Gets Installed on the Node

When the InstallerController writes a new revision to a node, it installs **a complete, self-contained snapshot** — not just the changed config. Specifically, the installer pod writes:

1. **The static pod manifest** → `/etc/kubernetes/manifests/etcd-pod.yaml`
   - This is the actual pod definition that tells the kubelet to run etcd, sourced from the `etcd-pod-N` ConfigMap's `pod.yaml` key.

2. **All tracked ConfigMaps** → `/etc/kubernetes/static-pod-resources/etcd-pod-N/configmaps/`
   - `etcd-pod/` — the pod template itself
   - `etcd-endpoints/` — member IP addresses
   - `etcd-all-bundles/` — CA bundles for TLS

3. **All tracked Secrets** → `/etc/kubernetes/static-pod-resources/etcd-pod-N/secrets/`
   - `etcd-all-certs/` — TLS certs and keys

**Source**: `vendor/github.com/openshift/library-go/pkg/operator/staticpod/controller/installer/installer_controller.go` (lines 45–46)

```go
hostResourceDirDir = "/etc/kubernetes/static-pod-resources"
hostPodManifestDir = "/etc/kubernetes/manifests"
```

The on-disk layout for revision 8 looks like:

```
/etc/kubernetes/static-pod-resources/
├── etcd-pod-7/            ← previous revision (immutable, never modified)
│   ├── configmaps/
│   │   ├── etcd-pod/
│   │   ├── etcd-endpoints/
│   │   └── etcd-all-bundles/
│   └── secrets/
│       └── etcd-all-certs/
└── etcd-pod-8/            ← new revision just written
    ├── configmaps/
    │   ├── etcd-pod/
    │   ├── etcd-endpoints/
    │   └── etcd-all-bundles/
    └── secrets/
        └── etcd-all-certs/
```

The etcd static pod mounts these directories as `hostPath` volumes. This means etcd reads its configuration **from local disk, not from the API server** — which is critical because etcd itself must boot before the API server is available (chicken-and-egg problem).

The installer writes the manifest using a delete-then-create pattern to force the kubelet's inotify watcher to detect the change:

**Source**: `vendor/github.com/openshift/library-go/pkg/operator/staticpod/installerpod/cmd.go` (lines 630–639)

```go
// remove the existing file to ensure kubelet gets "create" event from inotify watchers
if err := os.Remove(path.Join(o.PodManifestDir, manifestFileName)); err == nil {
    klog.Infof("Removed existing static pod manifest %q ...", ...)
}
if err := fsutil.WriteFileFsync(path.Join(o.PodManifestDir, manifestFileName), finalPodBytes, 0600); err != nil {
    return fmt.Errorf("failed writing %q: %w", ...)
}
```

### 16.3 Two Failure-Handling Paths

There are **two distinct mechanisms** depending on whether the **startup monitor** is enabled.

### 16.4 Path A: With Startup Monitor (Default in Recent OpenShift)

The startup monitor is a separate static pod that runs alongside the etcd pod on each node. It is the on-node watchdog.

#### Step 1 — InstallerController picks ONE node

The InstallerController uses `nodeToStartRevisionWith` to pick **exactly one node** to update first. It uses a priority ordering:

1. A node already in progress (has `TargetRevision` set) — continue it
2. A node with a failed revision — retry it
3. A node that is not ready — fix it
4. A node on the wrong revision — update it (oldest first)

**Source**: `vendor/github.com/openshift/library-go/pkg/operator/staticpod/controller/installer/installer_controller.go` (lines 333–412)

For our scenario, it picks `master-0` and sets:

```
master-0: CurrentRevision=7, TargetRevision=8  ← updating
master-1: CurrentRevision=7, TargetRevision=0  ← untouched
master-2: CurrentRevision=7, TargetRevision=0  ← untouched
```

#### Step 2 — Installer pod writes revision 8

The InstallerController creates an installer pod that copies `etcd-pod-8`, `etcd-endpoints-8`, `etcd-all-bundles-8`, `etcd-all-certs-8` to disk and writes the manifest to `/etc/kubernetes/manifests/etcd-pod.yaml`.

#### Step 3 — Kubelet restarts etcd

The kubelet's inotify watcher detects the manifest change, terminates the revision-7 etcd pod, and launches the revision-8 etcd pod.

#### Step 4 — Revision 8 etcd pod OOM-kills

The new etcd pod starts but gets killed by OOM. The kubelet sees the pod enter a `Failed` / `CrashLoopBackOff` state.

At this point, `master-1` and `master-2` are still running healthy revision-7 etcd — **quorum is safe** (2 of 3 members healthy).

#### Step 5 — Startup monitor detects the failure and rolls back

The startup monitor has been watching the new pod's readiness. After a timeout (up to ~5 minutes), it determines revision 8 is not going to become ready. It performs **automatic fallback**:

1. Takes the **last-known-good revision** (revision 7) manifest from `/etc/kubernetes/static-pod-resources/etcd-pod-7/` — this directory is still intact because each revision is immutable.
2. Annotates the manifest with fallback metadata:
   ```
   startup-monitor.static-pods.openshift.io/fallback-for-revision: "8"
   startup-monitor.static-pods.openshift.io/fallback-reason: "OOMKilled"
   startup-monitor.static-pods.openshift.io/fallback-message: "..."
   ```
3. Writes the revision-7 manifest **back** to `/etc/kubernetes/manifests/etcd-pod.yaml`
4. Kubelet detects the change, terminates the crashlooping revision-8 pod, and starts revision-7 etcd

**Source (annotations)**: `vendor/github.com/openshift/library-go/pkg/operator/staticpod/startupmonitor/annotations/annotations.go`

```go
const (
    FallbackForRevision = "startup-monitor.static-pods.openshift.io/fallback-for-revision"
    FallbackReason      = "startup-monitor.static-pods.openshift.io/fallback-reason"
    FallbackMessage     = "startup-monitor.static-pods.openshift.io/fallback-message"
)
```

After rollback, all 3 nodes are running revision 7 again. Full quorum is restored.

#### Step 6 — InstallerController detects the fallback

On its next sync, the InstallerController calls `getStaticPodState` for `master-0`. It sees the fallback annotations on the running pod:

**Source**: `installer_controller.go` (lines 270–291)

```go
if fallbackForRevision, ok := pod.Annotations[annotations.FallbackForRevision]; ok {
    // ...
    return staticPodStateFallback,
        fallbackForRevision,
        fmt.Sprintf("static pod for %s did not launch and last-known-good revision %s has been started", ...),
        []string{fmt.Sprintf("fallback to last-known-good revision %s took place after: %s (%s)", ...)},
        pod.CreationTimestamp.Time,
        nil
}
```

The state machine then records the failure:

**Source**: `installer_controller.go` (lines 847–860)

```go
case staticPodStateFallback:
    ret := deepCopyNodeStatusWithoutOldFailedState(currNodeState)
    if ret.LastFailedTime == nil || !ret.LastFailedTime.Time.Equal(ts) {
        failTime := metav1.NewTime(ts)
        ret.LastFailedTime = &failTime
        ret.LastFailedRevision = ret.TargetRevision
        ret.LastFailedRevisionErrors = staticPodErrors
        ret.LastFallbackCount++
        ret.LastFailedReason = nodeStatusOperandFailedFallbackReason
    }
    return ret, false, staticPodReason, nil
```

The node status becomes:

```
master-0:
  CurrentRevision:        7          ← never promoted to 8
  TargetRevision:         8          ← still trying
  LastFailedRevision:     8          ← records the failure
  LastFallbackCount:      1          ← first fallback
  LastFailedReason:       "OperandFailedFallback"
  LastFailedRevisionErrors: ["fallback to last-known-good revision 7 ..."]
```

#### Step 7 — Exponential backoff, then retry

The InstallerController doesn't give up permanently. It retries with **exponential backoff**:

**Source**: `installer_controller.go` (lines 213–214)

```go
installerBackOff:    backOffDuration(10*time.Second, 1.5, 10*time.Minute),
fallbackBackOff:     backOffDuration(10*time.Minute, 2, 2*time.Hour),
```

The backoff function uses `base × factor^count`, capped at `max`:

**Source**: `installer_controller.go` (lines 1263–1271)

```go
func backOffDuration(base time.Duration, factor float64, max time.Duration) func(count int) time.Duration {
    return func(count int) time.Duration {
        d := time.Duration(float64(base) * math.Pow(factor, float64(count)))
        if d > max { return max }
        return d
    }
}
```

For fallback retries, the schedule is: **10min → 20min → 40min → 1h20m → 2h (cap)**.

After each backoff period, the InstallerController creates a new installer pod to try revision 8 again on `master-0`. If the bad config hasn't been fixed, it will fail again and the cycle repeats with increasing backoff.

#### Step 8 — master-1 and master-2 are never touched

This is the critical safety guarantee. The InstallerController **blocks on the current node** and never moves to the next one until it succeeds:

**Source**: `installer_controller.go` (lines 558–561)

```go
klog.V(2).Infof("%q is in transition to %d, but has not made progress because %s", ...)
return false, 0, nil, nil, nil  // blocks — does NOT proceed to next node
```

`master-1` and `master-2` remain running revision 7 for the entire duration.

### 16.5 Path B: Without Startup Monitor (Older OpenShift or Disabled)

Without the startup monitor, there is no on-node watchdog to perform automatic rollback. The behavior differs:

**Source**: `installer_controller.go` (lines 800–822)

```go
case staticPodStateFailed:
    ret := deepCopyNodeStatusWithoutOldFailedState(currNodeState)
    ret.LastFailedRevision = currNodeState.TargetRevision
    ret.LastFailedReason = nodeStatusOperandFailedReason
    ret.LastFailedRevisionErrors = staticPodErrors

    if startupMonitor {
        ret.LastFailedRevisionErrors = append(ret.LastFailedRevisionErrors,
            "falling back to last-known-good revision, might take up to 5 min")
    } else {
        ret.TargetRevision = 0  // STOP retrying entirely
        ret.LastFailedCount++
    }
```

Key differences:
- `TargetRevision` is set to **0** — the controller **stops retrying** on that node
- There is no automatic rollback to the previous revision on disk
- The node is left running whatever the kubelet decides (likely crashlooping the failed pod)
- **Human intervention is required** to fix the config and trigger a new revision

### 16.6 Complete Timeline (With Startup Monitor)

```
Time  0:00  — Config change detected, RevisionController creates revision 8
Time  0:01  — InstallerController picks master-0, creates installer pod
Time  0:02  — Installer pod writes revision 8 to master-0 disk
Time  0:02  — Kubelet restarts etcd on master-0 with revision 8
Time  0:03  — Etcd revision 8 pod OOM-killed on master-0
              (master-1 and master-2 still healthy on revision 7 — quorum safe)

Time ~5:00  — Startup monitor on master-0 declares revision 8 failed
              Writes revision 7 manifest back to /etc/kubernetes/manifests/
              Kubelet starts revision 7 etcd — all 3 nodes now on revision 7

Time  5:01  — InstallerController sees fallback annotation on master-0
              Records: LastFailedRevision=8, LastFallbackCount=1
              Starts 10-minute backoff timer

Time 15:01  — Backoff expires, InstallerController creates new installer pod
              Tries revision 8 again on master-0 (same bad config → fails again)

Time ~20:00 — Second fallback, LastFallbackCount=2, 20-minute backoff
Time 40:00  — Third attempt, 40-minute backoff
              ...continues with exponential backoff up to 2-hour cap...

At no point does master-1 or master-2 get touched.
The etcd cluster never loses quorum.
```

### 16.7 Why This Design Works

1. **Immutable revision directories** — Revision 7's files exist on disk at `/etc/kubernetes/static-pod-resources/etcd-pod-7/` forever (until pruned by the PruneController). The startup monitor can always fall back to them.

2. **One node at a time** — The InstallerController never moves to the next node until the current one succeeds. A bad revision is contained to a single node.

3. **Automatic on-node rollback** — The startup monitor acts locally on the node within ~5 minutes, without waiting for the operator to react. This is critical because the operator itself might depend on etcd being available.

4. **Exponential backoff** — Prevents the system from hammering a known-bad revision. The gap between retries grows: 10min → 20min → 40min → 2h max. This gives operators time to investigate and fix the issue.

5. **Quorum preservation** — With only 1 of 3 nodes affected and automatically rolled back, the etcd cluster never loses quorum. The cluster remains fully operational throughout the entire failure-and-retry cycle.

6. **Observability** — Every failure is recorded in the `NodeStatus` with structured fields (`LastFailedRevision`, `LastFailedReason`, `LastFailedRevisionErrors`, `LastFallbackCount`), making it easy to diagnose via `oc get etcd -o yaml`.

---

## 17. How Controllers Are Spawned as Goroutines

This section traces the complete goroutine spawning chain — from the binary's `main()` to each controller's worker goroutines.

### 17.1 Level 1: `main()` → Cobra Command

The operator binary starts with a standard `main()` that constructs a Cobra command tree:

**Source**: `cmd/cluster-etcd-operator/main.go` (lines 35–84)

```go
func main() {
    // ...
    command := NewSSCSCommand(context.Background())
    if err := command.Execute(); err != nil {
        os.Exit(1)
    }
}

func NewSSCSCommand(ctx context.Context) *cobra.Command {
    cmd := &cobra.Command{Use: "cluster-etcd-operator"}
    cmd.AddCommand(operatorcmd.NewOperator())   // ← the "operator" subcommand
    cmd.AddCommand(installerpod.NewInstaller(ctx))
    cmd.AddCommand(prune.NewPrune())
    // ...
}
```

### 17.2 Level 2: `controllercmd` → Leader Election → `startFunc`

The `operator` subcommand registers `operator.RunOperator` as the `StartFunc`:

**Source**: `pkg/cmd/operator/cmd.go` (lines 19–30)

```go
func NewOperator() *cobra.Command {
    cmd := controllercmd.
        NewControllerCommandConfig("openshift-cluster-etcd-operator", version.Get(), operator.RunOperator, clock.RealClock{}).
        // ...
        NewCommandWithContext(context.Background())
}
```

The `controllercmd` framework first wins **leader election**, then calls `startFunc` inside a goroutine:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/controllercmd/builder.go` (lines 398–406)

```go
func (b ControllerBuilder) getOnStartedLeadingFunc(...) func(ctx context.Context) {
    return func(ctx context.Context) {
        stoppedCh := make(chan struct{})
        go func() {                              // ← goroutine: RunOperator
            defer close(stoppedCh)
            if err := b.startFunc(ctx, controllerContext); err != nil {
                b.nonZeroExitFn(...)
            }
        }()
    }
}
```

### 17.3 Level 3: `RunOperator` → Spawns Each Controller as `go`

`RunOperator` constructs all controllers, starts all informers, then launches each controller as a **separate goroutine**:

**Source**: `pkg/operator/starter.go` (lines 638–666)

```go
func RunOperator(ctx context.Context, controllerContext *controllercmd.ControllerContext) error {
    // ... (construct all controllers and informers)

    // Start informers first
    go controlPlaneNodeInformer.Run(ctx.Done())
    go etcdNamespaceInformer.Run(ctx.Done())
    dynamicInformers.Start(ctx.Done())
    operatorInformers.Start(ctx.Done())
    clusterInformers.Start(ctx.Done())
    kubeInformersForNamespaces.Start(ctx.Done())
    configInformers.Start(ctx.Done())

    // Launch every controller as its own goroutine
    go fsyncMetricController.Run(ctx, 1)
    go staticResourceController.Run(ctx, 1)
    go targetConfigReconciler.Run(ctx, 1)
    go etcdCertSignerController.Run(ctx, 1)
    go etcdCertCleanerController.Run(ctx, 1)
    go etcdEndpointsController.Run(ctx, 1)
    go resourceSyncController.Run(ctx, 1)
    go statusController.Run(ctx, 1)
    go configObserver.Run(ctx, 1)
    go clusterMemberController.Run(ctx, 1)
    go etcdMembersController.Run(ctx, 1)
    go bootstrapTeardownController.Run(ctx, 1)
    go unsupportedConfigOverridesController.Run(ctx, 1)
    go scriptController.Run(ctx, 1)
    go defragController.Run(ctx, 1)

    go envVarController.Run(1, ctx.Done())
    go staticPodControllers.Start(ctx)   // ← the ControllerManager

    <-ctx.Done()     // block forever until shutdown
    return nil
}
```

The `1` passed to each `.Run(ctx, 1)` is the **number of worker goroutines** per controller.

### 17.4 Level 4: `ControllerManager.Start` → Spawns the Static Pod Controllers

The `staticPodControllers` variable is a `ControllerManager` built from `ToControllers()`. Its `Start` method spawns **each managed controller as a goroutine**:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/manager/controller_manager.go` (lines 47–56)

```go
func (c controllerManager) Start(ctx context.Context) {
    var wg sync.WaitGroup
    wg.Add(len(c.controllers))
    for i := range c.controllers {
        go func(index int) {                     // ← one goroutine per controller
            defer klog.Infof("%s controller terminated", c.controllers[index].name)
            defer wg.Done()
            c.controllers[index].run(ctx, c.controllers[index].workersCount)
        }(i)
    }
    wg.Wait()   // blocks until ALL controllers terminate
}
```

The controllers registered inside `staticPodControllers` (added via `ToControllers()` in `controllers.go` lines 233–432) are:

| # | Controller | Workers | Purpose |
|---|-----------|---------|---------|
| 1 | `RevisionController` | 1 | Detects config changes, creates revision snapshots |
| 2 | `InstallerController` | 1 | Creates installer pods to write manifests to nodes |
| 3 | `InstallerStateController` | 1 | Reports installer pod status |
| 4 | `StaticPodStateController` | 1 | Tracks static pod readiness and version |
| 5 | `PruneController` | 1 | Garbage collects old revision directories |
| 6 | `StartupMonitorConditionController` | 1 | Reports startup monitor degraded conditions |
| 7 | `StaticPodFallbackController` | 1 | Reports fallback conditions |
| 8 | `NodeController` | 1 | Manages node status entries |
| 9 | `BackingResourceController` | 1 | Ensures installer ServiceAccount and RBAC |
| 10 | `UnsupportedConfigOverridesController` | 1 | Handles unsupported overrides |
| 11 | `LogLevelController` | 1 | Manages log level |
| 12 | `GuardController` | 1 | Manages PDB guard pods |
| 13 | `MissingStaticPodController` | 1 | Detects missing static pods |

### 17.5 Level 5: Each Controller's `Run` → Spawns Worker Goroutines

When each controller's `.Run(ctx, 1)` is called, the `baseController.Run` starts:

1. **Cache sync** — blocks until all informers are synced (up to 10 minutes)
2. **Worker goroutines** — one per `workers` count
3. **Resync timer goroutine** — periodic enqueue

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/base_controller.go` (lines 87–151)

```go
func (c *baseController) Run(ctx context.Context, workers int) {
    defer utilruntime.HandleCrash(c.degradedPanicHandler)

    // 1. Wait for caches to sync (up to 10 min)
    err := waitForNamedCacheSync(c.name, cacheSyncCtx.Done(), c.cachesToSync...)

    // 2. Start worker goroutines
    for i := 1; i <= workers; i++ {
        klog.Infof("Starting #%d worker of %s controller ...", i, c.name)
        workerWg.Add(1)
        go func() {                          // ← worker goroutine
            defer workerWg.Done()
            c.runWorker(queueContext)         // loops: dequeue → sync → repeat
        }()
    }

    // 3. Periodic resync goroutine
    if c.resyncEvery > 0 {
        workerWg.Add(1)
        go func() {                          // ← resync goroutine
            defer workerWg.Done()
            wait.UntilWithContext(ctx, func(ctx context.Context) {
                c.syncContext.Queue().Add(DefaultQueueKey)
            }, c.resyncEvery)
        }()
    }

    <-ctx.Done()                             // block until context cancelled
    c.syncContext.Queue().ShutDown()
    queueContextCancel()
}
```

### 17.6 Complete Goroutine Tree

```
main() goroutine
  │
  └─ controllercmd: leader election
       │
       └─ go RunOperator                               ← goroutine
            │
            ├─ go controlPlaneNodeInformer.Run()        ← informer goroutine
            ├─ go etcdNamespaceInformer.Run()           ← informer goroutine
            ├─ dynamicInformers.Start()                 ← spawns N informer goroutines
            ├─ operatorInformers.Start()                ← spawns N informer goroutines
            ├─ kubeInformersForNamespaces.Start()       ← spawns N informer goroutines
            ├─ configInformers.Start()                  ← spawns N informer goroutines
            │
            ├─ go targetConfigReconciler.Run(ctx, 1)    ← controller goroutine
            │    ├─ go worker #1                        ← worker goroutine
            │    └─ go resync timer                     ← resync goroutine
            │
            ├─ go etcdCertSignerController.Run(ctx, 1)
            │    ├─ go worker #1
            │    └─ go resync timer
            │
            ├─ go defragController.Run(ctx, 1)
            │    ├─ go worker #1
            │    └─ go resync timer
            │
            ├─ ... (12 more individual controllers)
            │
            └─ go staticPodControllers.Start(ctx)       ← ControllerManager goroutine
                 │
                 ├─ go RevisionController.Run(ctx, 1)
                 │    ├─ go worker #1                   ← dequeue → sync loop
                 │    └─ go resync timer (1 min)
                 │
                 ├─ go InstallerController.Run(ctx, 1)
                 │    ├─ go worker #1
                 │    └─ go resync timer
                 │
                 ├─ go PruneController.Run(ctx, 1)
                 │    ├─ go worker #1
                 │    └─ go resync timer
                 │
                 ├─ go StaticPodStateController.Run(ctx, 1)
                 ├─ go InstallerStateController.Run(ctx, 1)
                 ├─ go NodeController.Run(ctx, 1)
                 ├─ go GuardController.Run(ctx, 1)
                 └─ ... (6 more managed controllers)
```

In total, the single `cluster-etcd-operator` process runs roughly **~30 controller goroutines**, each with its own **worker goroutine(s)** and **resync timer goroutine** — plus all the **informer goroutines** (each informer has a Reflector goroutine doing LIST+WATCH, a processor goroutine distributing events, and per-listener goroutines).

---

## 18. Go Channels Used in the Controller/Informer Pipeline

The entire pipeline uses **six distinct categories of Go channels** for goroutine coordination. There are no external message brokers — all communication is via native Go `chan` types and `sync.Cond`.

### 18.1 Channel #1: The Watch Event Channel (`watch.Interface.ResultChan()`)

This channel carries events from the kube-apiserver HTTP/2 stream into the Reflector.

**Source**: `vendor/k8s.io/apimachinery/pkg/watch/watch.go` (lines 30–51)

```go
type Interface interface {
    Stop()
    ResultChan() <-chan Event
}
```

A background goroutine in the HTTP client decodes JSON/protobuf frames from the streaming response and pushes `watch.Event` structs into this channel. The Reflector's `handleWatch` reads from it:

```go
for event := range w.ResultChan() {    // blocks on this channel
    switch event.Type {
    case watch.Modified:
        store.Update(event.Object)
    }
}
```

**Type**: `chan watch.Event` — created by the HTTP watch client.

### 18.2 Channel #2: The Listener Notification Channels (`addCh`, `nextCh`, `done`)

Each `processorListener` (one per registered event handler per informer) has **three channels** for its internal producer-consumer pipeline:

**Source**: `vendor/k8s.io/client-go/tools/cache/shared_informer.go` (lines 1211–1216)

```go
type processorListener struct {
    nextCh chan interface{}
    addCh  chan interface{}
    done   chan struct{}
    handler ResourceEventHandler
    // ...
}
```

All three are created as **unbuffered** channels:

```go
// shared_informer.go lines 1272–1274
nextCh: make(chan interface{}),
addCh:  make(chan interface{}),
done:   make(chan struct{}),
```

These form a **three-goroutine pipeline** within each listener:

**`addCh`** — The `sharedProcessor.distribute()` sends notifications into this channel:

```go
// shared_informer.go lines 1289–1294
func (p *processorListener) add(notification interface{}) {
    p.addCh <- notification    // blocks until pop() goroutine reads it
}
```

**`pop()` goroutine** — Reads from `addCh`, buffers in a ring buffer, writes to `nextCh`. Uses a `select` to simultaneously send and receive:

```go
// shared_informer.go lines 1296–1326
func (p *processorListener) pop() {
    defer close(p.nextCh)     // Tell .run() to stop
    defer close(p.done)       // Tell .watchSynced() to stop

    var nextCh chan<- interface{}
    var notification interface{}
    for {
        select {
        case nextCh <- notification:              // send to run() goroutine
            notification, ok = p.pendingNotifications.ReadOne()
            if !ok {
                nextCh = nil                      // nothing to send, disable this case
            }
        case notificationToAdd, ok := <-p.addCh:  // receive from distribute()
            if !ok { return }
            if notification == nil {
                notification = notificationToAdd
                nextCh = p.nextCh                 // enable sending
            } else {
                p.pendingNotifications.WriteOne(notificationToAdd)  // buffer overflow
            }
        }
    }
}
```

**`nextCh`** — The `run()` goroutine reads from this and calls the actual handler:

```go
// shared_informer.go lines 1330–1371
func (p *processorListener) run() {
    for next := range p.nextCh {         // blocks until pop() sends something
        switch notification := next.(type) {
        case updateNotification:
            p.handler.OnUpdate(notification.oldObj, notification.newObj)
        case addNotification:
            p.handler.OnAdd(notification.newObj, notification.isInInitialList)
        case deleteNotification:
            p.handler.OnDelete(notification.oldObj)
        }
    }
}
```

**`done`** — A signal channel, closed by `pop()` when it exits:

```go
// shared_informer.go lines 1374–1381
func (p *processorListener) watchSynced() {
    select {
    case <-p.upstreamHasSynced.Done():
        p.syncTracker.UpstreamHasSynced()
    case <-p.done:    // gives up waiting if listener is shutting down
    }
}
```

### 18.3 "Channel" #3: The Work Queue (`sync.Cond`, Not a Channel)

The core work queue does **NOT** use a Go channel. It uses `sync.Cond` (a condition variable):

**Source**: `vendor/k8s.io/client-go/util/workqueue/queue.go` (lines 164–172)

```go
func newQueue[T comparable](...) *Typed[T] {
    t := &Typed[T]{
        queue:      queue,           // Go slice (FIFO)
        dirty:      sets.Set[T]{},   // deduplication set
        processing: sets.Set[T]{},   // in-flight items
        cond:       sync.NewCond(&sync.Mutex{}),   // ← condition variable
        stopCh:     make(chan struct{}),             // ← only for shutdown
    }
}
```

**`Add()`** — acquires the mutex, deduplicates, adds to slice, signals the condition:

```go
// queue.go lines 227–251
func (q *Typed[T]) Add(item T) {
    q.cond.L.Lock()
    defer q.cond.L.Unlock()
    if q.shuttingDown { return }
    if q.dirty.Has(item) { return }    // deduplication!

    q.dirty.Insert(item)
    if q.processing.Has(item) { return }

    q.queue.Push(item)
    q.cond.Signal()                    // wake up one waiting Get()
}
```

**`Get()`** — blocks on the condition variable until an item is available:

```go
// queue.go lines 265–284
func (q *Typed[T]) Get() (item T, shutdown bool) {
    q.cond.L.Lock()
    defer q.cond.L.Unlock()
    for q.queue.Len() == 0 && !q.shuttingDown {
        q.cond.Wait()                  // blocks here until Signal()
    }
    if q.queue.Len() == 0 {
        return *new(T), true           // shutting down
    }
    item = q.queue.Pop()
    q.processing.Insert(item)
    q.dirty.Delete(item)
    return item, false
}
```

**`ShutDown()`** — closes `stopCh` and broadcasts to wake all waiters:

```go
// queue.go lines 307–319
func (q *Typed[T]) ShutDown() {
    defer q.wg.Wait()
    q.stopOnce.Do(func() {
        defer close(q.stopCh)          // channel close for shutdown
    })
    q.cond.L.Lock()
    defer q.cond.L.Unlock()
    q.shuttingDown = true
    q.cond.Broadcast()                 // wake ALL waiting Get() calls
}
```

### 18.4 Channel #4: The Delaying Queue Channels (`stopCh`, `waitingForAddCh`)

The `delayingType` wraps the base queue and adds time-delayed re-enqueue using two channels:

**Source**: `vendor/k8s.io/client-go/util/workqueue/delaying_queue.go` (lines 162–178)

```go
type delayingType[T comparable] struct {
    TypedInterface[T]
    clock           clock.Clock
    stopCh          chan struct{}          // shutdown signal
    stopOnce        sync.Once
    heartbeat       clock.Ticker
    waitingForAddCh chan *waitFor[T]       // buffered channel for delayed items
}
```

**`AddAfter()`** — sends delayed items into the buffered channel:

```go
// delaying_queue.go lines 249–268
func (q *delayingType[T]) AddAfter(item T, duration time.Duration) {
    if duration <= 0 {
        q.Add(item)               // immediate, no channel
        return
    }
    select {
    case <-q.stopCh:              // don't block if shutting down
    case q.waitingForAddCh <- &waitFor[T]{data: item, readyAt: q.clock.Now().Add(duration)}:
    }
}
```

**`waitingLoop()` goroutine** — reads from `waitingForAddCh`, maintains a priority queue sorted by `readyAt`, and moves items to the base queue when ready. This is a classic `select` loop over **four channels**:

```go
// delaying_queue.go lines 320–350
select {
case <-q.stopCh:                           // shutdown
    return
case <-q.heartbeat.C():                    // periodic wake (10s max)
    // continue loop, add ready items
case <-nextReadyAt:                        // timer for next item's readyAt
    // continue loop, add ready items
case waitEntry := <-q.waitingForAddCh:     // new delayed item arrives
    if waitEntry.readyAt.After(q.clock.Now()) {
        insert(waitingForQueue, waitingEntryByData, waitEntry)
    } else {
        q.Add(waitEntry.data)              // already ready, add immediately
    }
}
```

### 18.5 Channel #5: The `stopCh` / `ctx.Done()` Shutdown Channels

Every goroutine in the system uses either `stopCh <-chan struct{}` or `ctx.Done()` (which is also a `<-chan struct{}`) for coordinated shutdown.

In `RunOperator`:
```go
// starter.go line 665
<-ctx.Done()     // blocks the main goroutine until shutdown signal
return nil
```

In `baseController.Run`:
```go
// base_controller.go lines 176–178
<-ctx.Done()                     // wait for context to be cancelled
c.syncContext.Queue().ShutDown() // shutdown the queue (closes stopCh, broadcasts cond)
queueContextCancel()             // cancel the queue context → workers exit
```

In informer `Run`:
```go
// shared_informer.go lines 768–773
wg.Start(func() {
    select {
    case <-ctx.Done():             // stopped externally
    case <-s.controller.HasSyncedChecker().Done():
        close(s.synced)            // initial list complete
    }
})
```

When the parent context is cancelled, all goroutines exit gracefully via this cascading pattern.

### 18.6 Channel #6: The `synced` Channel

Each `SharedIndexInformer` has a `synced` channel that is **closed once** the initial LIST is complete:

```go
synced chan struct{}    // closed when initial list is done
```

Controllers wait for this via `HasSynced()` checks before starting their worker loops. The `waitForNamedCacheSync` call in `baseController.Run` polls these until all informers report synced.

### 18.7 Summary: Channel Map

```
kube-apiserver
    │
    │  HTTP/2 stream decoded into:
    ▼
┌─────────────────────────────────────────────────┐
│  chan watch.Event  (ResultChan)                  │  Channel #1
│  Producer: HTTP client goroutine                │
│  Consumer: Reflector's handleWatch loop         │
└──────────────────────┬──────────────────────────┘
                       │ store.Update() triggers OnUpdate()
                       ▼
┌─────────────────────────────────────────────────┐
│  processorListener (per handler)                │  Channel #2
│                                                 │
│  distribute() ──► addCh ──► pop() ──► nextCh ──► run()
│                   (chan)    goroutine   (chan)    goroutine
│                                                 │
│  done (chan struct{}) — closed on exit          │
└──────────────────────┬──────────────────────────┘
                       │ handler.OnUpdate() calls enqueueKeys()
                       ▼
┌─────────────────────────────────────────────────┐
│  Work Queue (sync.Cond, NOT a channel)          │  "Channel" #3
│                                                 │
│  Add(): mutex.Lock → push → cond.Signal()       │
│  Get(): mutex.Lock → cond.Wait() → pop          │
│                                                 │
│  stopCh (chan struct{}) — for shutdown only      │
└──────────────────────┬──────────────────────────┘
                       │ Get() returns "key"
                       ▼
┌─────────────────────────────────────────────────┐
│  Delaying Queue (for AddRateLimited/AddAfter)   │  Channel #4
│                                                 │
│  waitingForAddCh (buffered chan *waitFor)        │
│  stopCh (chan struct{})                          │
│  heartbeat.C() (chan time.Time)                  │
│  nextReadyAt (chan time.Time — timer)            │
│                                                 │
│  waitingLoop goroutine: select on all 4 chans   │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  ctx.Done() / stopCh  (chan struct{})            │  Channel #5
│                                                 │
│  Every goroutine watches this for shutdown.     │
│  Closed when context is cancelled.              │
│  Cascades: main ctx → controllers → workers     │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  synced (chan struct{})                          │  Channel #6
│                                                 │
│  Closed once initial LIST completes.            │
│  Controllers block on HasSynced() before        │
│  starting worker goroutines.                    │
└─────────────────────────────────────────────────┘
```

### 18.8 Why `sync.Cond` Instead of a Channel for the Work Queue

The work queue (the most performance-critical component) deliberately uses `sync.Cond` instead of a Go channel because:

1. **Deduplication** — A channel can't deduplicate. With `sync.Cond` + a `dirty` set, adding `"key"` when it's already queued is a no-op (just a map lookup). A channel would require a separate deduplication layer.

2. **No fixed buffer size** — Go channels require a fixed capacity at creation. The work queue uses a growable slice, avoiding both the memory waste of a large buffer and the blocking risk of a small one.

3. **Broadcast shutdown** — `cond.Broadcast()` wakes all waiting goroutines simultaneously. With channels, you'd need to close the channel (one-shot) or maintain per-worker channels.

Go channels are used everywhere else because they're perfect for the other patterns: streaming events (`ResultChan`), producer-consumer pipelines (`addCh`/`nextCh`), and one-shot signals (`stopCh`/`done`/`synced`).

---

## 19. How Controllers Communicate With Each Other

Controllers do **NOT** communicate via Go channels. They use three distinct patterns, all of which avoid direct goroutine-to-goroutine coupling.

### 19.1 Pattern 1: Via the API Server (The Primary Pattern)

One controller writes a Kubernetes resource, and another controller's informer detects the change. The API server (backed by etcd) acts as the shared message bus.

**Concrete example — TargetConfigController → RevisionController:**

The `TargetConfigController` writes the `etcd-pod` ConfigMap to the API server:

**Source**: `pkg/operator/targetconfigcontroller/targetconfigcontroller.go` (line 224)

```go
return resourceapply.ApplyConfigMap(ctx, client, recorder, podConfigMap)
```

The `RevisionController` has an informer watching all ConfigMaps in `openshift-etcd`. When the `etcd-pod` ConfigMap changes, the informer fires → enqueues `"key"` → sync runs → `isLatestRevisionCurrent()` detects the content difference → creates revision N+1.

These two controllers never know about each other — they're completely decoupled:

```
TargetConfigController                    RevisionController
        │                                        │
        │  ApplyConfigMap("etcd-pod")             │
        ▼                                        │
   ┌──────────┐                                  │
   │  API      │  watch.Modified event           │
   │  Server   │ ─────────────────────────────► informer
   │  (etcd)   │                                  │
   └──────────┘                                  ▼
                                            sync() → new revision
```

More examples:
- **CertSignerController** writes `etcd-all-certs` Secret → **RevisionController** detects cert change → new revision
- **RevisionController** creates `etcd-pod-8` ConfigMap → **InstallerController** informer sees it → creates installer pod
- **BootstrapTeardownController** sets `EtcdBootstrapMemberRemoved=True` condition → any controller reading operator status sees it

### 19.2 Pattern 2: Via Shared In-Memory State (The Listener Pattern)

A few controllers share data through a **direct in-memory interface** — the `EnvVarController`'s listener pattern. This is the **only** place where controllers directly notify each other within the same process.

The `EnvVarController` maintains a map of etcd environment variables and a list of listeners:

**Source**: `pkg/etcdenvvar/envvarcontroller.go` (lines 37–69)

```go
type EnvVar interface {
    AddListener(listener Enqueueable)
    GetEnvVars() map[string]string
}

type Enqueueable interface {
    Enqueue()
}
```

Three controllers register themselves as listeners during construction:

```go
// targetconfigcontroller.go line 80
envVarGetter.AddListener(c)

// scriptcontroller.go line 57
envVarGetter.AddListener(c)

// external_etcd_support_controller.go line 98
envVarGetter.AddListener(c)
```

When the `EnvVarController` detects that environment variables have changed, it directly calls `Enqueue()` on each listener:

**Source**: `pkg/etcdenvvar/envvarcontroller.go` (lines 192–212)

```go
func() {
    c.envVarMapLock.Lock()
    defer c.envVarMapLock.Unlock()
    if !reflect.DeepEqual(c.envVarMap, currEnvVarMap) {
        c.envVarMap = currEnvVarMap
        updated = true
    }
}()

if !updated { return nil }

for _, listener := range c.listeners {
    listener.Enqueue()     // directly calls into the listener's queue
}
```

Each listener's `Enqueue()` adds `"key"` to **that controller's own work queue**:

**Source**: `pkg/operator/targetconfigcontroller/targetconfigcontroller.go` (lines 77–79)

```go
c.enqueueFn = func() {
    syncCtx.Queue().Add(syncCtx.QueueKey())
}
```

Even this "direct" pattern doesn't use Go channels between controllers — it's a function call that adds an item to the target controller's `sync.Cond`-based work queue.

```
EnvVarController.sync()
  │
  │  detects env vars changed
  │
  ├─ listener.Enqueue()  ──► TargetConfigController's queue.Add("key")
  ├─ listener.Enqueue()  ──► ScriptController's queue.Add("key")
  └─ listener.Enqueue()  ──► ExternalEtcdController's queue.Add("key")
```

### 19.3 Pattern 3: Via Operator Status Conditions (Structured State on the CR)

Controllers communicate high-level state by setting conditions on the shared `Etcd` operator CR. This is a specialized form of Pattern 1 using structured condition fields.

**Source**: `pkg/operator/bootstrapteardown/bootstrap_teardown_controller.go` (lines 165–173)

```go
func setSuccessfulBoostrapRemovalStatus(ctx context.Context, client v1helpers.StaticPodOperatorClient) error {
    _, _, updateErr := v1helpers.UpdateStatus(ctx, client, v1helpers.UpdateConditionFn(operatorv1.OperatorCondition{
        Type:    "EtcdBootstrapMemberRemoved",
        Status:  operatorv1.ConditionTrue,
        Reason:  "BootstrapMemberRemoved",
        Message: "etcd bootstrap member is removed",
    }))
    return updateErr
}
```

Other controllers and external processes read these conditions:

```go
// waitforceo.go lines 65–71
func done(etcd *operatorv1.Etcd) (bool, error) {
    if operatorv1helpers.IsOperatorConditionTrue(etcd.Status.Conditions, "EtcdRunningInCluster") {
        return true, nil
    }
    return false, nil
}
```

### 19.4 Why No Go Channels Between Controllers

This is a deliberate architectural choice:

1. **Crash resilience** — If the operator process restarts, Go channels are lost. API server resources survive. Informers re-LIST and every controller rebuilds state.
2. **Debuggability** — You can `oc get configmap etcd-pod -n openshift-etcd -o yaml` to see exactly what one controller wrote. Go channels are invisible.
3. **Decoupling** — Controllers don't need to run in the same process. The `wait-for-ceo` binary (a separate process during bootstrap) reads the same conditions.
4. **Idempotent convergence** — Each sync function reads current state and computes desired state. It doesn't matter how or when it was triggered.

### 19.5 Summary

| Pattern | Mechanism | Used for |
|---------|-----------|----------|
| **API Server** | Write resource → informer detects | ConfigMap/Secret changes, revision creation, installer pod creation |
| **Listener/Enqueue** | Direct function call to another controller's `queue.Add()` | EnvVarController → TargetConfigController, ScriptController, ExternalEtcdController |
| **Operator Conditions** | Set condition on Etcd CR → informer detects | Bootstrap status, degraded states, controller health |

Go channels are used **within** each controller (informer → work queue pipeline), but **never between** controllers.

---

## 20. Goroutine Topology — What's Inside vs Outside Each Controller

Each controller goroutine does NOT contain its own informers. Informers are shared, independent goroutines started **before** any controller launches.

### 20.1 Informers Are Started First, Controllers Second

**Source**: `pkg/operator/starter.go` (lines 638–663)

```go
// Informers start FIRST — they are their own goroutines
go controlPlaneNodeInformer.Run(ctx.Done())
go etcdNamespaceInformer.Run(ctx.Done())
kubeInformersForNamespaces.Start(ctx.Done())   // starts all namespace-scoped informers
configInformers.Start(ctx.Done())

// Controllers start AFTER — they are separate goroutines
go targetConfigReconciler.Run(ctx, 1)
go etcdCertSignerController.Run(ctx, 1)
go staticPodControllers.Start(ctx)
```

A single ConfigMap informer for `openshift-etcd` is a shared object used by many controllers. The `SharedInformerFactory` guarantees only one informer exists per resource type per namespace.

### 20.2 The Work Queue Bridges Two Independent Goroutine Trees

The work queue is a **passive data structure** (Go slice + mutex + `sync.Cond`), not a goroutine. It sits at the boundary between two independent goroutine trees:

**Writers** (informer side):
- The `processorListener.run()` goroutine calls `handler.OnUpdate()` → `enqueueKeys()` → `queue.Add("key")`
- This goroutine belongs to the **informer**, not to the controller

**Readers** (controller side):
- The worker goroutine calls `queue.Get()` → blocks on `cond.Wait()` → wakes when `Add()` calls `cond.Signal()`
- This goroutine belongs to the **controller**

### 20.3 Complete Goroutine Topology

```
              SHARED INFORMER GOROUTINES          CONTROLLER GOROUTINES
              (started before controllers)        (started after informers)

              ┌─────────────────────┐
              │ Reflector goroutine │    (1 per informer)
              │ LIST + WATCH loop   │
              └─────────┬───────────┘
                        │
              ┌─────────▼───────────┐
              │ processLoop         │    (1 per informer — internal)
              │ pops DeltaFIFO      │
              │ calls OnUpdate()    │
              │ → distribute()      │
              └─────────┬───────────┘
                        │
          ┌─────────────┼──────────────────┐
          │             │                  │
  ┌───────▼──────┐ ┌───▼───────────┐ ┌────▼──────────┐
  │ pop()        │ │ pop()         │ │ pop()          │  (1 per handler)
  │ goroutine    │ │ goroutine     │ │ goroutine      │
  │ addCh→nextCh │ │ addCh→nextCh  │ │ addCh→nextCh   │
  └──────┬───────┘ └───────┬───────┘ └────────┬───────┘
  ┌──────▼───────┐ ┌───────▼───────┐ ┌────────▼───────┐
  │ run()        │ │ run()         │ │ run()           │  (1 per handler)
  │ goroutine    │ │ goroutine     │ │ goroutine       │
  │ → queue.Add()│ │ → queue.Add() │ │ → queue.Add()   │
  └──────┬───────┘ └───────┬───────┘ └────────┬───────┘
         │                 │                   │
         │ enqueue "key"   │ enqueue "key"     │ enqueue "key"
         │                 │                   │
  ┌──────▼──────┐  ┌───────▼──────┐  ┌────────▼───────┐
  │ Work Queue  │  │ Work Queue   │  │ Work Queue     │  (data structure, NOT goroutine)
  │ (sync.Cond) │  │ (sync.Cond)  │  │ (sync.Cond)    │
  │ Revision    │  │ Installer    │  │ TargetConfig   │
  │ Controller  │  │ Controller   │  │ Controller     │
  └──────┬──────┘  └──────┬───────┘  └────────┬───────┘
         │                │                    │
  ┌──────▼──────┐  ┌──────▼───────┐  ┌────────▼───────┐
  │ Worker      │  │ Worker       │  │ Worker         │  (goroutine — started by Run())
  │ goroutine   │  │ goroutine    │  │ goroutine      │
  │ queue.Get() │  │ queue.Get()  │  │ queue.Get()    │
  │ → sync()    │  │ → sync()    │  │ → sync()       │
  └─────────────┘  └──────────────┘  └────────────────┘
  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐
  │ Resync timer│  │ Resync timer │  │ Resync timer   │  (goroutine — started by Run())
  │ goroutine   │  │ goroutine    │  │ goroutine      │
  │ Add() 1min  │  │ Add() 1min   │  │ Add() 1min     │
  └─────────────┘  └──────────────┘  └────────────────┘
```

### 20.4 Ownership Summary

| Component | Type | Owned by | Started by |
|-----------|------|----------|------------|
| Reflector | goroutine | SharedIndexInformer | `kubeInformersForNamespaces.Start()` |
| processorListener.pop() | goroutine | SharedIndexInformer | `sharedProcessor.run()`, one per handler |
| processorListener.run() | goroutine | SharedIndexInformer | `sharedProcessor.run()`, calls into controller's queue |
| Work Queue | data structure | Controller | created in `ToController()`, accessed from both sides |
| Worker | goroutine | Controller | `baseController.Run()` |
| Resync timer | goroutine | Controller | `baseController.Run()` |

### 20.5 The Queue as Cross-Goroutine Bridge

The work queue is thread-safe via `sync.Cond` / mutex:

```go
// Runs inside processorListener.run() — an INFORMER goroutine:
// The event handler registered during ToController():
c.enqueueKeys(queueKeysFunc(runtimeObj)...)   // calls queue.Add("key")

// Runs inside baseController.runWorker() — a CONTROLLER goroutine:
key, quit := c.syncContext.Queue().Get()       // blocks until Add() signals
c.reconcile(queueCtx, syncCtx)                // calls sync()
```

### 20.6 Queue Concurrency — Multiple Writers, One Reader

For a single controller's queue, multiple goroutines contend:

```
RevisionController's queue
       ▲               ▲               ▲               │
       │               │               │               │
  ConfigMap         Secrets         Resync           Worker
  informer's        informer's      timer            goroutine
  listener.run()    listener.run()  goroutine        queue.Get()
       │               │               │               │
  queue.Add("key") queue.Add("key") queue.Add("key")  queue.Get()
```

The mutex ensures only one goroutine touches the queue internals at a time. `Add()` acquires the mutex, checks the `dirty` set for deduplication, pushes to the slice, and calls `cond.Signal()`. `Get()` acquires the mutex, calls `cond.Wait()` (which releases the mutex and blocks), then pops when signaled.

The critical section is tiny (map lookups + slice push/pop = microseconds). The actual work (`sync()`) runs **outside** the lock.

---

## 21. The Reconciliation Logic

The reconciliation logic is the core decision-making that happens every time the worker goroutine processes an item from the queue.

### 21.1 The processNextWorkItem Wrapper

This outermost layer manages queue interaction and error handling:

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/base_controller.go` (lines 256–287)

```go
func (c *baseController) processNextWorkItem(queueCtx context.Context) {
    key, quit := c.syncContext.Queue().Get()   // blocks until "key" available
    if quit { return }
    defer c.syncContext.Queue().Done(key)

    if err := c.reconcile(queueCtx, syncCtx); err != nil {
        c.syncContext.Queue().AddRateLimited(key)   // re-enqueue with backoff
        return
    }
    c.syncContext.Queue().Forget(key)               // reset backoff on success
}
```

The flow:

```
processNextWorkItem()
│
├─ queue.Get()                         ← blocks until "key" is available
│
├─ reconcile()
│   │
│   ├─ sync() returns nil              → SUCCESS path
│   │   ├─ reportDegraded(nil)         → clears "XxxDegraded" condition
│   │   └─ queue.Forget("key")        → resets backoff counter
│   │
│   └─ sync() returns error            → FAILURE path
│       ├─ reportDegraded(err)         → sets "XxxDegraded=True" with error
│       └─ queue.AddRateLimited("key") → retry with exponential backoff
│
└─ queue.Done("key")                   ← always called (defer)
```

### 21.2 The reconcile Wrapper — Degraded Status Handling

**Source**: `vendor/github.com/openshift/library-go/pkg/controller/factory/base_controller.go` (lines 208–254)

```go
func (c *baseController) reconcile(ctx context.Context, syncCtx SyncContext) error {
    err := c.sync(ctx, syncCtx)
    degradedErr := c.reportDegraded(ctx, err)
    return degradedErr
}

func (c *baseController) reportDegraded(ctx context.Context, reportedError error) error {
    if reportedError != nil {
        // Set "RevisionControllerDegraded=True" with error message
        condition := applyoperatorv1.OperatorCondition().
            WithType(c.name + "Degraded").
            WithStatus(operatorv1.ConditionTrue).
            WithReason("SyncError").
            WithMessage(reportedError.Error())
        c.syncDegradedClient.ApplyOperatorStatus(ctx, ...)
        return reportedError
    }
    // Clear "RevisionControllerDegraded=False"
    condition := applyoperatorv1.OperatorCondition().
        WithType(c.name + "Degraded").
        WithStatus(operatorv1.ConditionFalse).
        WithReason("AsExpected")
    c.syncDegradedClient.ApplyOperatorStatus(ctx, ...)
    return nil
}
```

### 21.3 The RevisionController's sync() — Observe → Decide → Act

The actual reconciliation follows a classic **observe → decide → act** pattern:

**Source**: `vendor/github.com/openshift/library-go/pkg/operator/revisioncontroller/revision_controller.go` (lines 385–425)

```go
func (c RevisionController) sync(ctx context.Context, syncCtx factory.SyncContext) error {
    // ─── STEP 1: OBSERVE current state ───
    operatorSpec, operatorStatus, _, err := c.operatorClient.GetOperatorState()
    if err != nil { return err }

    if !management.IsOperatorManaged(operatorSpec.ManagementState) {
        return nil    // operator is Unmanaged, do nothing
    }

    // ─── STEP 2: RECONCILE observed revision vs status ───
    latestObservedRevision, err := c.getLatestAvailableRevision(ctx)
    if err != nil { return err }
    if latestObservedRevision != 0 && operatorStatus.LatestAvailableRevision != latestObservedRevision {
        status := applyoperatorv1.OperatorStatus().
            WithLatestAvailableRevision(latestObservedRevision)
        c.operatorClient.ApplyOperatorStatus(ctx, c.controllerInstanceName, status)
        return nil    // "we will be called again because the update will self-feed the informer"
    }

    // ─── STEP 3: CHECK PRECONDITION (quorum safety) ───
    if shouldCreate, err := c.revisionPrecondition(ctx); err != nil || !shouldCreate {
        return err    // etcd cluster not fault-tolerant, skip
    }

    // ─── STEP 4: ACT — create new revision if content changed ───
    return c.createRevisionIfNeeded(ctx, syncCtx.Recorder(), operatorStatus.LatestAvailableRevision)
}
```

### 21.4 The Decision Logic — createRevisionIfNeeded

**Source**: `revision_controller.go` (lines 110–150)

```go
func (c RevisionController) createRevisionIfNeeded(ctx context.Context, recorder events.Recorder,
    currentLastAvailableRevision int32) error {

    // ─── COMPARE: current content vs revision snapshot ───
    isLatestRevisionCurrent, requiredIsNotFound, reason := c.isLatestRevisionCurrent(ctx, currentLastAvailableRevision)

    if isLatestRevisionCurrent {
        return nil          // nothing changed
    }

    nextRevision := currentLastAvailableRevision + 1

    if requiredIsNotFound {
        return fmt.Errorf("%v", reason)    // required resource missing
    }

    // ─── CREATE the new revision ───
    recorder.Eventf("StartingNewRevision", "new revision %d triggered by %q", nextRevision, reason)
    createdNewRevision, err := c.createNewRevision(ctx, recorder, nextRevision, reason)
    if err != nil { return err }
    if !createdNewRevision { return nil }

    // ─── UPDATE STATUS ───
    recorder.Eventf("RevisionTriggered", "new revision %d triggered by %q", nextRevision, reason)
    status := applyoperatorv1.OperatorStatus().WithLatestAvailableRevision(nextRevision)
    return c.operatorClient.ApplyOperatorStatus(ctx, c.controllerInstanceName, status)
}
```

### 21.5 The Content Comparison — isLatestRevisionCurrent

For each tracked resource, it compares the **live** version against the **revision snapshot**:

**Source**: `revision_controller.go` (lines 158–237)

```
For each ConfigMap in [etcd-pod, etcd-endpoints, etcd-all-bundles]:
    live     = ConfigMaps("openshift-etcd").Get("etcd-pod")
    snapshot = ConfigMaps("openshift-etcd").Get("etcd-pod-7")

    if !equality.Semantic.DeepEqual(live.Data, snapshot.Data):
        configChanges += "required configmap/etcd-pod has changed"

For each Secret in [etcd-all-certs]:
    live     = Secrets("openshift-etcd").Get("etcd-all-certs")
    snapshot = Secrets("openshift-etcd").Get("etcd-all-certs-7")

    if !equality.Semantic.DeepEqual(live.Data, snapshot.Data):
        secretChanges += "required secret/etcd-all-certs has changed"

If no changes → return (true, false, "")      → NO new revision needed
If changes    → return (false, false, reason)  → CREATE new revision
```

### 21.6 The Revision Creation — createNewRevision

When a new revision IS needed, it performs four steps:

**Source**: `revision_controller.go` (lines 240–350)

```
Step 1: Create revision-status-(N+1) ConfigMap
        (with annotation "revision-ready": "false")

Step 2: Copy each tracked resource with revision suffix:
        etcd-pod         → etcd-pod-(N+1)
        etcd-endpoints   → etcd-endpoints-(N+1)
        etcd-all-bundles → etcd-all-bundles-(N+1)
        etcd-all-certs   → etcd-all-certs-(N+1)

Step 3: Run revisionReadinessCheck (quorum safety gate)
        If not ready → return false (will retry next sync)

Step 4: Mark revision-status-(N+1) with "revision-ready": "true"
        Update LatestAvailableRevision = N+1 on operator status
```

The `revision-status` ConfigMap with `"revision-ready": "true"` is what the InstallerController looks for to know it can start deploying.

### 21.7 The getLatestAvailableRevision Function

This function scans all `revision-status-*` ConfigMaps to find the highest ready revision:

**Source**: `revision_controller.go` (lines 355–383)

```go
func (c RevisionController) getLatestAvailableRevision(ctx context.Context) (int32, error) {
    configMaps, err := c.configMapGetter.ConfigMaps(c.targetNamespace).List(ctx, metav1.ListOptions{})
    var latestRevision int32
    for _, configMap := range configMaps.Items {
        if !strings.HasPrefix(configMap.Name, "revision-status-") {
            continue
        }
        if configMap.Annotations["operator.openshift.io/revision-ready"] != "true" {
            continue    // skip non-ready revisions
        }
        if revisionNumber > latestRevision {
            latestRevision = revisionNumber
        }
    }
    return latestRevision, nil
}
```

### 21.8 Complete Reconciliation Flow

```
queue.Get() returns "key"
     │
     ▼
processNextWorkItem()
     │
     ▼
reconcile()
     │
     ▼
sync()
     │
     ├─ 1. OBSERVE: GetOperatorState()
     │      Read LatestAvailableRevision from Etcd CR status
     │
     ├─ 2. RECONCILE STATUS: getLatestAvailableRevision()
     │      Scan all revision-status-N ConfigMaps
     │      If status is stale → update it → return (self-feeds informer)
     │
     ├─ 3. PRECONDITION: revisionPrecondition()
     │      = quorumChecker.IsSafeToUpdateRevision()
     │      If etcd can't tolerate member loss → return nil (skip)
     │
     ├─ 4. COMPARE: isLatestRevisionCurrent()
     │      For each of [etcd-pod, etcd-endpoints, etcd-all-bundles, etcd-all-certs]:
     │          Compare live.Data vs snapshot-N.Data using DeepEqual
     │      If all match → return nil (nothing to do)
     │
     ├─ 5. CREATE: createNewRevision()
     │      Create revision-status-(N+1) ConfigMap
     │      Copy etcd-pod → etcd-pod-(N+1)
     │      Copy etcd-endpoints → etcd-endpoints-(N+1)
     │      Copy etcd-all-bundles → etcd-all-bundles-(N+1)
     │      Copy etcd-all-certs → etcd-all-certs-(N+1)
     │      Run readiness check
     │      Mark revision-status-(N+1) as ready
     │
     └─ 6. UPDATE STATUS: ApplyOperatorStatus()
            Set LatestAvailableRevision = N+1
            (This triggers InstallerController via informer)
     │
     ▼
reconcile() handles result:
     │
     ├─ nil  → queue.Forget("key"), clear Degraded condition
     └─ error → queue.AddRateLimited("key"), set Degraded condition
     │
     ▼
queue.Done("key") → back to queue.Get()
```

### 21.9 Key Properties of the Reconciliation Pattern

1. **Level-triggered, not edge-triggered** — The sync function reads **current state** every time, not "what changed." Even if triggered by a ConfigMap change, it re-reads everything from scratch. This makes it idempotent — calling sync twice produces the same result.

2. **No-op on convergence** — If nothing has changed (step 4 finds all content matches), sync returns nil immediately. The 1-minute resync fires sync regularly, but most runs are no-ops completing in microseconds.

3. **Self-feeding** — When the RevisionController updates `LatestAvailableRevision` in step 6, the operator CR informer detects this, fires `queue.Add("key")`, and triggers another sync. The code comment says: *"we will be called again because the update will self-feed the informer."*

4. **Error → automatic retry** — Any step returning an error causes `AddRateLimited`, which re-enqueues with exponential backoff (starts at ~5ms, doubles each retry, capped at ~16s). The controller doesn't need explicit retry logic.

5. **Precondition gate** — Step 3 (`revisionPrecondition`) is the CEO's quorum safety check. Even if content has changed, the RevisionController won't create a new revision unless etcd can safely lose one member. It returns nil (not an error), so it doesn't go degraded — it silently skips and waits for the next trigger.

6. **Convergence guarantee** — The combination of informer-driven events (immediate reaction) + periodic resync (1-minute safety net) + idempotent sync (always compares current state) means the system converges to desired state regardless of missed events, restarts, or transient errors.

---

## 22. Reconciliation — Upstream Kubernetes vs OpenShift

Reconciliation is **NOT** specific to OpenShift. It is the foundational pattern of upstream Kubernetes itself. Every built-in K8s controller uses the exact same reconcile loop.

### 22.1 Reconciliation in Upstream Kubernetes

Every built-in Kubernetes controller follows the same observe → decide → act pattern:

| Upstream Controller | What it reconciles |
|---|---|
| **Deployment controller** | Observes Deployment spec → creates/updates ReplicaSets to match desired replica count |
| **ReplicaSet controller** | Observes ReplicaSet spec → creates/deletes Pods to match desired replica count |
| **Node controller** | Observes Node heartbeats → marks nodes NotReady, evicts pods |
| **Service controller** | Observes Service spec → creates/updates cloud load balancers |
| **Endpoint controller** | Observes Pods + Services → computes Endpoints |

They all use:
- `client-go` informers (LIST+WATCH) — same Layers 1–3 from Section 15
- `workqueue` with `sync.Cond` — same queue traced in Section 18
- A `syncHandler` function — same observe → decide → act pattern
- `AddRateLimited` on error — same retry with backoff

The upstream Deployment controller's reconcile loop (in `k8s.io/kubernetes/pkg/controller/deployment`) is structurally identical to what library-go's `baseController.processNextWorkItem` does:

```go
// Upstream K8s pattern — same as library-go
func (dc *DeploymentController) processNextWorkItem() bool {
    key, quit := dc.queue.Get()
    if quit { return false }
    defer dc.queue.Done(key)

    err := dc.syncHandler(key.(string))    // the reconcile
    if err != nil {
        dc.queue.AddRateLimited(key)       // retry with backoff
        return true
    }
    dc.queue.Forget(key)                   // reset backoff
    return true
}
```

The pattern was invented by upstream Kubernetes, not OpenShift.

### 22.2 What OpenShift Adds ON TOP of Upstream Reconciliation

The reconciliation pattern is the same everywhere. What differs is **what gets reconciled** and **what actions the controller takes**:

| Aspect | Upstream K8s | OpenShift library-go |
|--------|-------------|---------------------|
| **Reconcile pattern** | observe → decide → act → retry | Same |
| **Informers** | `client-go` SharedIndexInformer | Same |
| **Work queue** | `client-go/util/workqueue` | Same |
| **What gets reconciled** | Deployments, Pods, Services, etc. | Static pod manifests, revisions, TLS certs |
| **What actions are taken** | Create/update Pods via API | Write files to node disk, manage etcd members |
| **Degraded status reporting** | Not built-in | `reportDegraded()` standardized in factory |
| **Factory builder** | Not built-in | `factory.New().WithInformers().WithSync().ToController()` |
| **Revision/installer pipeline** | Doesn't exist | OpenShift-specific — immutable snapshots + installer pods |
| **Quorum preconditions** | Doesn't exist | OpenShift-specific — `IsSafeToUpdateRevision()` |

### 22.3 The Three Layers of Reconciliation

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: DOMAIN-SPECIFIC LOGIC (OpenShift-specific)        │
│                                                             │
│  RevisionController: isLatestRevisionCurrent, createRevision│
│  InstallerController: nodeToStartRevisionWith, installer pod│
│  BootstrapTeardownController: quorum check, member removal  │
│  DefragController: etcd defrag scheduling                   │
│                                                             │
│  This is what makes CEO different from other operators.     │
│  The "what do we reconcile" layer.                          │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: CONTROLLER FRAMEWORK (OpenShift library-go)       │
│                                                             │
│  factory.New().WithInformers().WithSync().ToController()    │
│  baseController.Run(), processNextWorkItem(), reconcile()   │
│  reportDegraded(), health checking, ResyncEvery()           │
│                                                             │
│  Convenience wrapper. Reduces boilerplate. But the          │
│  pattern underneath is identical to upstream.                │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: KUBERNETES PRIMITIVES (upstream client-go)        │
│                                                             │
│  SharedIndexInformer, Reflector, LIST+WATCH                 │
│  workqueue.RateLimitingQueue (sync.Cond + dirty set)        │
│  ResourceEventHandler (AddFunc, UpdateFunc, DeleteFunc)     │
│                                                             │
│  100% upstream. Same code used by kube-controller-manager,  │
│  every CRD operator, and every K8s controller ever written. │
└─────────────────────────────────────────────────────────────┘
```

### 22.4 What Upstream K8s Automates vs What It Doesn't

Upstream Kubernetes does **not** do "manual reconciliation" for application workloads — it's fully automated:

- `kubectl scale deployment nginx --replicas=5` → the **Deployment controller** (automated reconcile loop) detects the change via its informer, compares current vs desired replica count, and creates new Pods. No human intervention.
- A node goes down → the **Node controller** (automated reconcile loop) marks it NotReady → the **Pod eviction controller** reschedules pods. Fully automated.
- You create an Ingress → the **Ingress controller** (automated reconcile loop) creates the actual load balancer rules.

What upstream Kubernetes does **NOT** automate is **control plane lifecycle management**. In vanilla K8s:

- Updating etcd → SSH into each node and restart manually
- Rotating etcd TLS certs → run `kubeadm certs renew` manually
- Failed etcd member → manually remove and add a replacement
- kube-apiserver config changes → manually edit the static pod manifest on each node

| What gets reconciled | Upstream K8s | OpenShift |
|---------------------|-------------|-----------|
| Application workloads (Deployments, Pods) | ✅ Automated | ✅ Automated (same controllers) |
| Control plane components (etcd, kube-apiserver) | ❌ Manual (kubeadm, scripts, SSH) | ✅ Automated (CEO, library-go) |

### 22.5 The Core Insight

OpenShift takes the **exact same reconciliation pattern** that upstream Kubernetes uses for application workloads and applies it **downward** to the control plane itself. The cluster-etcd-operator watches etcd the same way the Deployment controller watches Pods — observe current state, compare to desired state, act to converge, retry on failure.

**The gap OpenShift fills = automating control plane lifecycle (etcd members, certs, static pods) that upstream K8s leaves to humans/external tools.**

This is the single most important architectural difference between how OpenShift and vanilla Kubernetes manage their control planes. The reconciliation *pattern* is identical. The *domain* it's applied to is what makes OpenShift unique.

---

## 23. Managed Kubernetes (EKS/AKS/GKE) vs OpenShift

Both solve the same problem — "who manages the control plane?" — but in fundamentally different ways.

### 23.1 The Three Models

| Model | Control Plane Managed By | Where It Runs | How It Updates | User Visibility |
|-------|-------------------------|---------------|----------------|-----------------|
| **Vanilla K8s** (kubeadm) | You (the human) | Your nodes | SSH + manual scripts | Full access |
| **Managed K8s** (EKS/AKS/GKE) | Cloud provider's hidden platform | Provider's infrastructure | Provider pushes updates behind the scenes | **No access** — black box |
| **OpenShift** (self-managed) | Operators running **inside** the cluster | Your nodes | CEO, CKO, etc. reconcile via standard K8s APIs | **Full access** — you can `oc get` everything |

### 23.2 EKS/AKS/GKE — Control Plane Is Hidden

In EKS, for example:

```
┌──────────────────────────────────────────┐
│  AWS-Managed Infrastructure              │
│  (you CANNOT see or access this)         │
│                                          │
│  ┌─────────┐  ┌──────────┐              │
│  │  etcd    │  │ kube-api │  ← AWS runs  │
│  │  cluster │  │ server   │    these for  │
│  └─────────┘  └──────────┘    you        │
│                                          │
│  AWS updates these on their schedule.    │
│  You have zero control or visibility.    │
│  No SSH. No manifests. No etcd access.   │
└──────────────────────────────────────────┘
              │
              │  API endpoint (the only thing you see)
              ▼
┌──────────────────────────────────────────┐
│  Your Worker Nodes                       │
│  (you CAN see and manage this)           │
│                                          │
│  ┌─────┐ ┌─────┐ ┌─────┐               │
│  │ Pod │ │ Pod │ │ Pod │  ← your apps   │
│  └─────┘ └─────┘ └─────┘               │
└──────────────────────────────────────────┘
```

### 23.3 OpenShift — Control Plane Manages Itself

```
┌──────────────────────────────────────────────────────┐
│  Your Control Plane Nodes (you CAN see everything)   │
│                                                      │
│  ┌─────────────────────────────────────┐             │
│  │  cluster-etcd-operator (CEO)        │             │
│  │  (a regular Pod in your cluster)    │             │
│  │                                     │             │
│  │  Watches: etcd pods, certs, config  │             │
│  │  Acts: creates revisions, installs  │             │
│  │        on nodes, rotates certs,     │             │
│  │        scales members, defrags      │             │
│  └──────────────┬──────────────────────┘             │
│                 │ manages                             │
│  ┌──────────────▼──────────────────────┐             │
│  │  etcd static pods                   │             │
│  │  (on master-0, master-1, master-2)  │             │
│  │                                     │             │
│  │  You can: oc get pods -n openshift-etcd           │
│  │           oc logs etcd-master-0                   │
│  │           oc get etcd cluster -o yaml             │
│  │           etcdctl member list                     │
│  └─────────────────────────────────────┘             │
└──────────────────────────────────────────────────────┘
```

### 23.4 Key Differences

| Aspect | Managed K8s (EKS/AKS) | OpenShift |
|--------|----------------------|-----------|
| **Who runs etcd** | Cloud provider | Your nodes, managed by CEO |
| **etcd visibility** | None — black box | Full — `oc get`, `etcdctl`, logs |
| **Cert rotation** | Provider handles silently | CEO's `EtcdCertSignerController` — every cert visible |
| **etcd scaling** | Provider decides | CEO's scaling strategies (HA, DelayedHA, TwoNode) |
| **Control plane updates** | Provider pushes on their schedule | You trigger via `oc adm upgrade`, operators reconcile |
| **Failure recovery** | Provider's SRE team | Startup monitor + automatic rollback |
| **Where it can run** | Only that provider's cloud | Anywhere — bare metal, VMware, AWS, Azure, GCP, edge |
| **Cost model** | Per-cluster fee for management | You run the operators yourself |

OpenShift's approach works **anywhere** — on-premises bare metal, disconnected air-gapped environments, edge locations, any cloud — because the management logic is embedded in the cluster, not dependent on a cloud provider's backend services.

---

## 24. What Is a Node in Kubernetes/OpenShift

### 24.1 The Physical Layer

A node starts as a machine (physical or virtual) with:

- **CPU** — allocated cores
- **Memory** — allocated RAM
- **Disk** — local storage
- **OS** — typically RHEL CoreOS (OpenShift) or Ubuntu/Amazon Linux (EKS)
- **Networking** — an IP address, NIC, reachable by other nodes

This is just a machine. It's not yet a Kubernetes node.

### 24.2 What Makes a Machine a "Kubernetes Node"

A machine becomes a node when the **kubelet** runs on it and registers with the API server:

```
┌──────────────────────────────────────────────────┐
│  Node (e.g., master-0)                           │
│                                                  │
│  Hardware / VM Layer:                            │
│  ┌────────────────────────────────────────────┐  │
│  │  CPU: 4 cores                              │  │
│  │  Memory: 16 GB                             │  │
│  │  Disk: 120 GB                              │  │
│  │  OS: RHEL CoreOS 4.x                       │  │
│  │  Network: 10.0.1.5, eth0                   │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  Kubernetes Software Layer:                      │
│  ┌────────────────────────────────────────────┐  │
│  │  kubelet                                   │  │
│  │  ├─ Registers node with API server         │  │
│  │  ├─ Watches /etc/kubernetes/manifests/     │  │
│  │  │   (inotify → starts static pods)        │  │
│  │  ├─ Pulls container images                 │  │
│  │  ├─ Runs pods via container runtime        │  │
│  │  ├─ Reports node status (heartbeat)        │  │
│  │  └─ Manages pod lifecycle                  │  │
│  │                                            │  │
│  │  container runtime (CRI-O in OpenShift)    │  │
│  │  ├─ Actually runs containers (OCI)         │  │
│  │  └─ Manages container images, storage      │  │
│  │                                            │  │
│  │  kube-proxy (or OVN-Kubernetes)            │  │
│  │  ├─ Manages network rules (iptables/eBPF)  │  │
│  │  └─ Routes Service traffic to pods         │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  Pods Running on This Node:                      │
│  ┌────────┐ ┌────────┐ ┌────────┐               │
│  │ etcd   │ │ kube-  │ │ your   │               │
│  │ pod    │ │ api    │ │ app    │               │
│  └────────┘ └────────┘ └────────┘               │
└──────────────────────────────────────────────────┘
```

### 24.3 Two Types of Nodes in OpenShift

| | Control Plane Node (master) | Worker Node |
|---|---|---|
| **Purpose** | Runs the Kubernetes control plane | Runs application workloads |
| **What runs on it** | etcd, kube-apiserver, kube-scheduler, kube-controller-manager (as static pods) + kubelet | Your Deployments, DaemonSets, StatefulSets + kubelet |
| **Managed by** | CEO, cluster-kube-apiserver-operator, etc. | Deployment controller, ReplicaSet controller |
| **Count** | Typically 3 (for HA quorum) | As many as needed (0 to thousands) |
| **Label** | `node-role.kubernetes.io/master` | `node-role.kubernetes.io/worker` |

### 24.4 The Node Object in the API Server

When the kubelet starts, it creates a `Node` resource:

```yaml
apiVersion: v1
kind: Node
metadata:
  name: master-0
  labels:
    node-role.kubernetes.io/master: ""
spec:
  podCIDR: 10.128.0.0/24
status:
  capacity:
    cpu: "4"
    memory: 16384Mi
    pods: "250"
    ephemeral-storage: 120Gi
  conditions:
  - type: Ready
    status: "True"          # kubelet heartbeat — "I'm alive"
  - type: MemoryPressure
    status: "False"
  - type: DiskPressure
    status: "False"
  addresses:
  - type: InternalIP
    address: 10.0.1.5
  nodeInfo:
    containerRuntimeVersion: cri-o://1.28.0
    kubeletVersion: v1.28.0
    osImage: Red Hat Enterprise Linux CoreOS 414.xx
```

The kubelet sends a heartbeat (`Lease` object update) every 10 seconds. If the API server doesn't receive a heartbeat for 40 seconds, the Node controller marks the node `NotReady`.

### 24.5 OpenShift Nodes vs Vanilla K8s Nodes

| Aspect | Vanilla K8s Node | OpenShift Node |
|--------|-----------------|----------------|
| **OS** | Any Linux (Ubuntu, CentOS, etc.) | RHEL CoreOS (immutable, auto-updating) |
| **Container runtime** | containerd (default) or CRI-O | CRI-O only |
| **OS updates** | You manage (apt, yum, manual) | Machine Config Operator manages automatically |
| **Static pod manifests** | Written by `kubeadm` once | Written by installer pods (managed by CEO, CKO) |
| **Node provisioning** | You create VMs manually | Machine API / cluster-autoscaler provisions automatically |
| **Network** | kube-proxy + your CNI choice | OVN-Kubernetes (default), managed by Cluster Network Operator |

---

## 25. Kubernetes Installation Process — From VM to Cluster

### 25.1 Vanilla Kubernetes (kubeadm)

#### Phase 1: Prepare the First VM

Before anything Kubernetes, you have a bare VM with an OS. You install the prerequisites:

```bash
# Install container runtime
apt-get install containerd

# Install kubelet, kubeadm, kubectl
apt-get install kubelet kubeadm kubectl

# Enable kubelet (will crashloop until configured)
systemctl enable kubelet
```

#### Phase 2: `kubeadm init` — Create the First Control Plane Node

```bash
kubeadm init --pod-network-cidr=10.244.0.0/16
```

What happens inside:

```
kubeadm init
│
├─ 1. GENERATE CERTIFICATES
│     ├─ CA cert + key (root of trust)
│     ├─ API server cert (signed by CA)
│     ├─ API server → kubelet client cert
│     ├─ API server → etcd client cert
│     ├─ etcd server cert
│     ├─ etcd peer cert
│     ├─ Service account signing key
│     └─ Front proxy certs
│     All written to /etc/kubernetes/pki/
│
├─ 2. GENERATE KUBECONFIG FILES
│     ├─ /etc/kubernetes/admin.conf
│     ├─ /etc/kubernetes/kubelet.conf
│     ├─ /etc/kubernetes/controller-manager.conf
│     └─ /etc/kubernetes/scheduler.conf
│
├─ 3. WRITE STATIC POD MANIFESTS
│     ├─ /etc/kubernetes/manifests/etcd.yaml
│     ├─ /etc/kubernetes/manifests/kube-apiserver.yaml
│     ├─ /etc/kubernetes/manifests/kube-controller-manager.yaml
│     └─ /etc/kubernetes/manifests/kube-scheduler.yaml
│
├─ 4. START KUBELET
│     kubelet scans /etc/kubernetes/manifests/
│     Sees the 4 YAML files → pulls images → starts static pods
│     etcd starts → API server starts → scheduler → controller-manager
│
├─ 5. WAIT FOR API SERVER TO BE READY
│     kubeadm polls https://localhost:6443/healthz
│
├─ 6. BOOTSTRAP CLUSTER OBJECTS
│     Creates via API: kube-system namespace, CoreDNS, kube-proxy,
│     RBAC roles, kubeadm-config ConfigMap
│
├─ 7. GENERATE BOOTSTRAP TOKEN
│     Token: abcdef.0123456789abcdef
│     CA cert hash: sha256:xxxx...
│
└─ 8. PRINT JOIN COMMAND
      "kubeadm join 10.0.1.5:6443 --token abcdef... --discovery-token-ca-cert-hash sha256:xxxx"
```

At this point: a single-node cluster with etcd, API server, scheduler, and controller-manager.

#### Phase 3: Join Additional Control Plane Nodes

```bash
# On second VM:
kubeadm join 10.0.1.5:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:xxxx \
  --control-plane \
  --certificate-key yyyy
```

What happens:

```
kubeadm join (control plane)
│
├─ 1. TLS BOOTSTRAP
│     Contacts API server, verifies CA cert hash,
│     authenticates with bootstrap token,
│     gets signed kubelet client certificate
│
├─ 2. DOWNLOAD CERTIFICATES
│     Downloads shared CA certs from first node
│
├─ 3. WRITE STATIC POD MANIFESTS
│     etcd.yaml (configured with ETCD_INITIAL_CLUSTER_STATE=existing)
│     kube-apiserver.yaml, scheduler.yaml, controller-manager.yaml
│
├─ 4. START KUBELET → starts static pods
│     etcd joins existing cluster as new member
│     API server, scheduler, controller-manager start
│
└─ 5. REGISTER NODE with API server
```

Repeat for the third VM. Result: a 3-node HA control plane.

#### Phase 4: Join Worker Nodes

```bash
# On worker VM (NO --control-plane flag):
kubeadm join 10.0.1.5:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:xxxx
```

Worker join is simpler:

```
kubeadm join (worker)
│
├─ 1. TLS BOOTSTRAP — get kubelet certificate
├─ 2. CONFIGURE KUBELET — write kubelet.conf
├─ 3. START KUBELET — no static pods (manifests dir is empty)
├─ 4. REGISTER as worker node
└─ 5. READY FOR WORKLOADS — scheduler can now place pods here
```

#### Final State

```
Control Plane                           Workers
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ master-0 │ │ master-1 │ │ master-2 │ │ worker-0 │ │ worker-1 │
│ etcd     │ │ etcd     │ │ etcd     │ │          │ │          │
│ apiserver│ │ apiserver│ │ apiserver│ │ your-app │ │ your-app │
│ sched    │ │ sched    │ │ sched    │ │ nginx    │ │ postgres │
│ ctrl-mgr │ │ ctrl-mgr │ │ ctrl-mgr │ │ kube-    │ │ kube-    │
│ kubelet  │ │ kubelet  │ │ kubelet  │ │ proxy    │ │ proxy    │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘

etcd: 3 members, quorum = 2
API server: 3 instances, load balanced
scheduler: 1 active (leader elected), 2 standby
controller-manager: 1 active (leader elected), 2 standby
```

### 25.2 How OpenShift Installation Differs

| Step | kubeadm (vanilla K8s) | OpenShift |
|------|----------------------|-----------|
| **Install tool** | `kubeadm init/join` (manual CLI) | `openshift-install create cluster` (declarative) |
| **VM provisioning** | You create VMs manually | Installer provisions VMs via Terraform/cloud APIs |
| **OS** | You install Ubuntu/CentOS manually | RHEL CoreOS — immutable, baked into the install |
| **Certificate generation** | `kubeadm` generates at init time | Installer generates, then CEO rotates automatically |
| **etcd setup** | `kubeadm` writes static pod manifest once | Bootstrap node starts etcd first, then CEO manages lifecycle |
| **Adding members** | `kubeadm join --control-plane` (manual) | CEO's `ClusterMemberController` does it automatically |
| **Removing members** | `etcdctl member remove` (manual) | CEO's `BootstrapTeardownController` does it automatically |
| **Config changes** | Edit manifest + restart (manual) | CEO detects → revision → installer → kubelet restart (automatic) |
| **Node scaling** | `kubeadm join` (manual) | Machine API creates VM + node auto-joins |
| **Ongoing management** | You (SSH, scripts, kubeadm upgrade) | Operators reconcile continuously |

### 25.3 The OpenShift Bootstrap Process

```
openshift-install create cluster
│
├─ 1. CREATE INFRASTRUCTURE
│     VPC, subnets, security groups, DNS, load balancers
│     Provision VMs: 1 bootstrap + 3 masters + N workers
│
├─ 2. BOOTSTRAP NODE STARTS
│     Boots RHEL CoreOS from ignition config
│     kubelet starts → temporary etcd + kube-apiserver
│     cluster-etcd-operator (CEO) starts
│     CEO manages the transition from here
│
├─ 3. CONTROL PLANE NODES JOIN
│     Masters boot from ignition config
│     CEO detects new nodes → adds etcd members (learner → promote)
│     API server, scheduler, controller-manager start on each
│
├─ 4. BOOTSTRAP TEARDOWN
│     CEO verifies 3 healthy etcd members
│     CEO removes bootstrap etcd member
│     Bootstrap node is destroyed
│
├─ 5. WORKER NODES JOIN
│     Workers boot RHEL CoreOS, kubelet registers
│     Workloads can be scheduled
│
└─ 6. CLUSTER IS READY
      All operators reconciling, all ClusterOperators Available
```

### 25.4 The Fundamental Difference

In vanilla K8s with `kubeadm`, the process is **imperative** — you run commands in a specific order, and if something fails, you debug and retry manually.

In OpenShift, the process is **declarative + operator-driven** — you declare the desired state ("I want a 3-master cluster"), and the operators continuously reconcile until reality matches. If a node fails during installation, the operators retry automatically.

This is the same principle traced throughout this document: **observe current state → compare to desired state → act to converge → retry on failure.** OpenShift applies this pattern to the installation process itself.
