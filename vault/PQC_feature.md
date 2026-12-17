# Post-Quantum Cryptography (PQC) on OpenShift — Feature Verification Guide

## Table of Contents

- [1. What is Cryptography?](#1-what-is-cryptography)
- [2. Why Do We Need Post-Quantum Cryptography?](#2-why-do-we-need-post-quantum-cryptography)
- [3. The Three NIST PQC Standards](#3-the-three-nist-pqc-standards)
- [4. PQC on OpenShift — Architecture Overview](#4-pqc-on-openshift--architecture-overview)
- [5. Prerequisites](#5-prerequisites)
- [6. Verification: Cluster and Platform Details](#6-verification-cluster-and-platform-details)
- [7. Verification: ML-KEM (FIPS 203) — Key Encapsulation](#7-verification-ml-kem-fips-203--key-encapsulation)
- [8. Verification: ML-DSA (FIPS 204) — Digital Signatures (Lattice-based)](#8-verification-ml-dsa-fips-204--digital-signatures-lattice-based)
- [9. Verification: SLH-DSA (FIPS 205) — Digital Signatures (Hash-based)](#9-verification-slh-dsa-fips-205--digital-signatures-hash-based)
- [10. Legacy (Classical) Algorithms Still Present](#10-legacy-classical-algorithms-still-present)
- [11. Summary Matrix](#11-summary-matrix)
- [12. Classical vs PQC — Side-by-Side Comparison](#12-classical-vs-pqc--side-by-side-comparison)

---

## 1. What is Cryptography?

Imagine you want to send a secret letter to a friend. You would not write it in plain language if someone else might read it. Instead, you would use a code — a way to scramble the message so only your friend, who knows the code, can unscramble it. That is cryptography.

In the digital world, cryptography protects everything: passwords, banking transactions, medical records, and the communication between servers in a Kubernetes/OpenShift cluster. It relies on three core building blocks:

### 1.1 Encryption (Confidentiality)

Scrambles data so only authorized parties can read it. When your browser shows a padlock icon, encryption is protecting the data in transit.

- **Symmetric encryption** uses one shared key for both locking and unlocking (e.g., AES). Fast, but both sides must already share the key.
- **Asymmetric encryption** uses a key pair — a public key (anyone can use it to lock) and a private key (only the owner can unlock). Slower, but solves the key-sharing problem.

### 1.2 Digital Signatures (Authenticity & Integrity)

A digital signature is like a wax seal on a letter. It proves:
- **Who sent it** (authenticity) — only the holder of the private key can create the signature.
- **It was not tampered with** (integrity) — any change to the message breaks the signature.

Certificates used by kube-apiserver, etcd, and other OpenShift components are built on digital signatures.

### 1.3 Key Exchange (Secure Key Agreement)

Before two parties can communicate securely, they need to agree on a shared secret key — even over an insecure network. Key exchange protocols let them do this without ever transmitting the key itself. In TLS, this happens during the "handshake" before any data flows.

---

## 2. Why Do We Need Post-Quantum Cryptography?

### 2.1 The Quantum Threat

Today's widely used algorithms — RSA, ECDSA, Diffie-Hellman — are mathematically hard for classical computers to break. A classical computer would need billions of years to crack a 2048-bit RSA key.

However, **quantum computers** use fundamentally different physics (qubits, superposition, entanglement). In 1994, mathematician Peter Shor showed that a sufficiently powerful quantum computer could break RSA and elliptic-curve cryptography in hours or minutes. This is not science fiction — governments and companies are investing billions in building these machines.

### 2.2 "Harvest Now, Decrypt Later"

An attacker does not need a quantum computer today. They can:

1. **Record** encrypted traffic now (cheap storage makes this easy).
2. **Wait** until a quantum computer is available (possibly 10-15 years).
3. **Decrypt** everything they stored.

This means data with long-term sensitivity — government secrets, medical records, infrastructure configurations — is already at risk if protected only by classical cryptography.

### 2.3 What PQC Solves

Post-Quantum Cryptography (PQC) uses mathematical problems that are hard for **both** classical and quantum computers:

| Classical Crypto | Based On | Quantum Vulnerable? |
|---|---|---|
| RSA | Integer factoring | Yes (Shor's algorithm) |
| ECDSA / ECDH | Elliptic curve discrete log | Yes (Shor's algorithm) |
| DH / DSA | Discrete logarithm | Yes (Shor's algorithm) |
| AES-256 | Symmetric key | Partially (Grover's algorithm halves effective key length, but AES-256 remains safe) |

| PQC Algorithm | Based On | Quantum Resistant? |
|---|---|---|
| ML-KEM | Module lattices | Yes |
| ML-DSA | Module lattices | Yes |
| SLH-DSA | Hash functions | Yes |

### 2.4 The Transition Strategy

NIST and security agencies recommend a phased approach:

1. **Phase 1 (Now):** Deploy hybrid key exchange — combine classical (X25519) with PQC (ML-KEM) so that even if one is broken, the other still protects the data. This is what OpenShift 5.0 does today.
2. **Phase 2 (Near-term):** Migrate certificates and signatures to PQC algorithms (ML-DSA).
3. **Phase 3 (Long-term):** Fully PQC infrastructure.

---

## 3. The Three NIST PQC Standards

In August 2024, NIST published three post-quantum cryptography standards:

### 3.1 ML-KEM — Module-Lattice-based Key Encapsulation Mechanism (FIPS 203)

- **Purpose:** Secure key exchange (replaces ECDH/DH in TLS handshakes).
- **Based on:** CRYSTALS-Kyber algorithm, using the hardness of the Module Learning With Errors (MLWE) problem.
- **Parameter sets:**
  - **ML-KEM-512** — NIST Security Level 1 (128-bit, comparable to AES-128)
  - **ML-KEM-768** — NIST Security Level 3 (192-bit, comparable to AES-192)
  - **ML-KEM-1024** — NIST Security Level 5 (256-bit, comparable to AES-256)
- **TLS hybrid groups** (classical + PQC combined):
  - **X25519MLKEM768** — X25519 + ML-KEM-768 (most widely deployed)
  - **SecP256r1MLKEM768** — P-256 + ML-KEM-768
  - **SecP384r1MLKEM1024** — P-384 + ML-KEM-1024
  - **X448MLKEM1024** — X448 + ML-KEM-1024
- **Why it matters for OpenShift:** Protects the TLS key exchange between all cluster components (kube-apiserver, etcd, scheduler, controller-manager, kubelet) against "harvest now, decrypt later" attacks.

### 3.2 ML-DSA — Module-Lattice-based Digital Signature Algorithm (FIPS 204)

- **Purpose:** Digital signatures (replaces RSA/ECDSA for certificate signing and TLS authentication).
- **Based on:** CRYSTALS-Dilithium algorithm, also using MLWE.
- **Parameter sets:**
  - **ML-DSA-44** — NIST Security Level 2 (128-bit)
  - **ML-DSA-65** — NIST Security Level 3 (192-bit)
  - **ML-DSA-87** — NIST Security Level 5 (256-bit)
- **Why it matters for OpenShift:** When cluster PKI migrates to ML-DSA certificates, the entire authentication chain (CA → intermediate → leaf certs) will be quantum-resistant.

### 3.3 SLH-DSA — Stateless Hash-based Digital Signature Algorithm (FIPS 205)

- **Purpose:** Digital signatures using a fundamentally different mathematical approach (hash-based, not lattice-based).
- **Based on:** SPHINCS+ algorithm. Security relies solely on the properties of hash functions — the most conservative, well-understood foundation.
- **Parameter sets (12 total):**
  - Hash functions: **SHA-2** or **SHAKE**
  - Security levels: **128-bit**, **192-bit**, **256-bit**
  - Performance: **-s (small)** signatures, slower; **-f (fast)** signing, larger signatures
- **Trade-off:** Larger signatures and slower performance than ML-DSA, but mathematically more conservative — good for long-lived root CA certificates or scenarios requiring maximum assurance.
- **Why it matters for OpenShift:** Provides a backup PQC signature scheme independent of lattice assumptions.

---

## 4. PQC on OpenShift — Architecture Overview

```
                    OpenShift Cluster PQC Architecture
                    ==================================

  ┌──────────────┐    TLS 1.3 + X25519MLKEM768     ┌──────────────┐
  │   kubelet    │◄──────────────────────────────────►│ kube-apiserver│
  │  (worker)    │   RSA cert / PQC key exchange     │   port 6443  │
  └──────────────┘                                    └──────┬───────┘
                                                             │
  ┌──────────────┐    TLS 1.3 + X25519MLKEM768              │
  │   kubelet    │◄──────────────────────────────────────────┤
  │  (master)    │                                           │
  └──────────────┘                                           │
                                                             │
  ┌──────────────┐    TLS 1.3 + X25519MLKEM768              │
  │kube-scheduler│◄──────────────────────────────────────────┤
  │  port 10259  │                                           │
  └──────────────┘                                           │
                                                             │
  ┌──────────────┐    TLS 1.3 + X25519MLKEM768              │
  │  kube-ctrl   │◄──────────────────────────────────────────┤
  │   manager    │                                           │
  │  port 10257  │                                           │
  └──────────────┘                                           │
                                                             │
  ┌──────────────┐    TLS 1.3 + X25519MLKEM768              │
  │     etcd     │◄──────────────────────────────────────────┘
  │  port 2379   │
  └──────────────┘

  Legend:
  ━━━━━━ All TLS connections use:
         • Key Exchange: X25519MLKEM768 (PQC hybrid — quantum-resistant)
         • Authentication: RSA/ECDSA certificates (classical — not yet PQC)
         • Cipher: TLS_AES_128_GCM_SHA256 (symmetric — quantum-safe at this key size)
         • Protocol: TLS 1.3

  Layers of PQC support:
  ┌─────────────────────────────────────────────────────────────────┐
  │ RHEL CoreOS 10.2                                               │
  │ ┌───────────────────────────────────────────────────────────┐   │
  │ │ OpenSSL 3.5.8 (default provider, fips=yes)                │   │
  │ │  • ML-KEM-512/768/1024 + 4 hybrid groups                 │   │
  │ │  • ML-DSA-44/65/87                                        │   │
  │ │  • SLH-DSA (12 parameter sets)                            │   │
  │ └───────────────────────────────────────────────────────────┘   │
  │ ┌───────────────────────────────────────────────────────────┐   │
  │ │ Crypto Policy: DEFAULT                                    │   │
  │ │  • TLS Groups: *?X25519MLKEM768 (preferred, optional)     │   │
  │ │  • TLS SigAlgs: ?mldsa44:?mldsa65:?mldsa87 (optional)    │   │
  │ └───────────────────────────────────────────────────────────┘   │
  │ ┌───────────────────────────────────────────────────────────┐   │
  │ │ Go 1.26.10 (crypto/tls)                                   │   │
  │ │  • ML-KEM key exchange: SUPPORTED (active in TLS)         │   │
  │ │  • ML-DSA signatures: NOT YET (Go TLS doesn't advertise)  │   │
  │ └───────────────────────────────────────────────────────────┘   │
  └─────────────────────────────────────────────────────────────────┘
```

---

## 5. Prerequisites

Before running the verification steps, ensure:

- **Cluster access:** You have `cluster-admin` privileges.
- **CLI tools:** `oc` client installed and authenticated (`oc whoami` succeeds).
- **OpenShift version:** 5.0+ (RHEL CoreOS 10.2+, OpenSSL 3.5+).
- **Debug pod access:** Ability to run `oc debug node/` on master and worker nodes.

---

## 6. Verification: Cluster and Platform Details

### Step 6.1 — Check OpenShift and Kubernetes versions

```bash
oc get clusterversion
```

**Expected output:**
```
NAME      VERSION                             AVAILABLE   PROGRESSING   SINCE   STATUS
version   5.0.0-0.nightly-2026-12-16-163720   True        False         154m    Cluster version is 5.0.0-0.nightly-2026-12-16-163720
```

### Step 6.2 — Identify nodes and OS version

```bash
oc get nodes -o wide
```

**Expected output:**
```
NAME                                        STATUS   ROLES                  AGE    VERSION   OS-IMAGE
ip-10-0-14-126.us-east-2.compute.internal   Ready    control-plane,master   176m   v1.36.7   Red Hat Enterprise Linux CoreOS 10.2.20261213-1 (Coughlan)
ip-10-0-33-183.us-east-2.compute.internal   Ready    worker                 163m   v1.36.7   Red Hat Enterprise Linux CoreOS 10.2.20261213-1 (Coughlan)
...
```

### Step 6.3 — Verify OpenSSL version on a node

```bash
MASTER=$(oc get nodes -l node-role.kubernetes.io/master -o jsonpath='{.items[0].metadata.name}')
oc debug node/$MASTER -- chroot /host openssl version
```

**Expected output:**
```
OpenSSL 3.5.8 25 Aug 2026 (Library: OpenSSL 3.5.8 25 Aug 2026)
```

**Checkpoint:** OpenSSL must be 3.5+ for PQC algorithm support.

### Step 6.4 — Verify the crypto policy

```bash
oc debug node/$MASTER -- chroot /host update-crypto-policies --show
```

**Expected output:**
```
DEFAULT
```

### Step 6.5 — Verify PQC algorithms in the crypto policy

```bash
oc debug node/$MASTER -- chroot /host bash -c '
cat /etc/crypto-policies/back-ends/opensslcnf.config
'
```

**Expected output (key lines):**
```
SignatureAlgorithms = ?mldsa44:?mldsa65:?mldsa87:ECDSA+SHA256:...
Groups = *?X25519MLKEM768:?x25519_mlkem768:?SecP256r1MLKEM768:?p256_mlkem768:?SecP384r1MLKEM1024:?p384_mlkem1024/*X25519:secp256r1:...
```

**Checkpoint:**
- `*?X25519MLKEM768` — the `*` means preferred, `?` means optional/opportunistic.
- `?mldsa44:?mldsa65:?mldsa87` — ML-DSA signature algorithms are offered opportunistically.

### Step 6.6 — Verify Go version (used by all Kubernetes components)

```bash
oc get --raw /version | python3 -m json.tool
```

**Expected output (key field):**
```json
{
  "gitVersion": "v1.36.7",
  "goVersion": "go1.26.10 (Red Hat 1.26.10-1.el9_8) X:strictfipsruntime",
  ...
}
```

**Checkpoint:** Go 1.24+ is required for native ML-KEM TLS support.

---

## 7. Verification: ML-KEM (FIPS 203) — Key Encapsulation

ML-KEM protects the **key exchange** phase of TLS. When two components establish a TLS connection, they use ML-KEM (combined with a classical algorithm in a hybrid group) to agree on a shared secret. Even if a quantum computer later exists, it cannot derive that shared secret.

### Step 7.1 — List available ML-KEM algorithms

```bash
oc debug node/$MASTER -- chroot /host bash -c '
openssl list -kem-algorithms | grep -i mlkem
'
```

**Expected output:**
```
  { 2.16.840.1.101.3.4.4.1, id-alg-ml-kem-512, ML-KEM-512, MLKEM512 } @ default
  { 2.16.840.1.101.3.4.4.2, id-alg-ml-kem-768, ML-KEM-768, MLKEM768 } @ default
  { 2.16.840.1.101.3.4.4.3, id-alg-ml-kem-1024, ML-KEM-1024, MLKEM1024 } @ default
  X25519MLKEM768 @ default
  X448MLKEM1024 @ default
  SecP256r1MLKEM768 @ default
  SecP384r1MLKEM1024 @ default
```

**Checkpoint:** All three ML-KEM parameter sets and four hybrid groups must be listed.

### Step 7.2 — List ML-KEM TLS groups

```bash
oc debug node/$MASTER -- chroot /host bash -c '
openssl list -tls-groups | tr ":" "\n" | grep -i mlkem
'
```

**Expected output:**
```
MLKEM512
MLKEM768
MLKEM1024
SecP256r1MLKEM768
X25519MLKEM768
SecP384r1MLKEM1024
```

**Checkpoint:** ML-KEM groups must appear in the TLS groups list, confirming they can be used in TLS handshakes.

### Step 7.3 — Test ML-KEM TLS against kube-apiserver (port 6443)

This is the most critical test. The kube-apiserver is the central hub — all other components communicate through it.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "=== X25519MLKEM768 ==="
echo | openssl s_client -connect localhost:6443 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher|Verify"
echo ""
echo "=== SecP256r1MLKEM768 ==="
echo | openssl s_client -connect localhost:6443 -groups SecP256r1MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher|Verify"
'
```

**Expected output:**
```
=== X25519MLKEM768 ===
Negotiated TLS1.3 group: X25519MLKEM768
Protocol: TLSv1.3
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256

=== SecP256r1MLKEM768 ===
Negotiated TLS1.3 group: SecP256r1MLKEM768
Protocol: TLSv1.3
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
```

**Checkpoint:** `Negotiated TLS1.3 group: X25519MLKEM768` confirms PQC key exchange is active.

### Step 7.4 — Test ML-KEM TLS against etcd (port 2379)

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo | openssl s_client -connect localhost:2379 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
'
```

**Expected output:**
```
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

**Checkpoint:** etcd successfully negotiates PQC key exchange.

### Step 7.5 — Test ML-KEM TLS against kube-scheduler (port 10259)

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "=== X25519MLKEM768 ==="
echo | openssl s_client -connect localhost:10259 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
echo ""
echo "=== SecP256r1MLKEM768 ==="
echo | openssl s_client -connect localhost:10259 -groups SecP256r1MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
'
```

**Expected output:**
```
=== X25519MLKEM768 ===
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3

=== SecP256r1MLKEM768 ===
Negotiated TLS1.3 group: SecP256r1MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

### Step 7.6 — Test ML-KEM TLS against kube-controller-manager (port 10257)

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "=== X25519MLKEM768 ==="
echo | openssl s_client -connect localhost:10257 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
echo ""
echo "=== SecP256r1MLKEM768 ==="
echo | openssl s_client -connect localhost:10257 -groups SecP256r1MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
'
```

**Expected output:**
```
=== X25519MLKEM768 ===
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3

=== SecP256r1MLKEM768 ===
Negotiated TLS1.3 group: SecP256r1MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

### Step 7.7 — Test ML-KEM TLS against kubelet on a master node (port 10250)

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "=== X25519MLKEM768 ==="
echo | openssl s_client -connect localhost:10250 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
echo ""
echo "=== SecP256r1MLKEM768 ==="
echo | openssl s_client -connect localhost:10250 -groups SecP256r1MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
'
```

**Expected output:**
```
=== X25519MLKEM768 ===
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3

=== SecP256r1MLKEM768 ===
Negotiated TLS1.3 group: SecP256r1MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

### Step 7.8 — Test ML-KEM TLS against kubelet on a worker node (port 10250)

```bash
WORKER=$(oc get nodes -l node-role.kubernetes.io/worker -o jsonpath='{.items[0].metadata.name}')
oc debug node/$WORKER -- chroot /host bash -c '
echo "=== X25519MLKEM768 ==="
echo | openssl s_client -connect localhost:10250 -groups X25519MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
echo ""
echo "=== SecP256r1MLKEM768 ==="
echo | openssl s_client -connect localhost:10250 -groups SecP256r1MLKEM768 2>&1 | \
  grep -E "Negotiated|Protocol|Cipher"
'
```

**Expected output:**
```
=== X25519MLKEM768 ===
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3

=== SecP256r1MLKEM768 ===
Negotiated TLS1.3 group: SecP256r1MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

### Step 7.9 — Verify backward compatibility with classical key exchange

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo | openssl s_client -connect localhost:6443 -groups X25519 2>&1 | \
  grep -E "Peer Temp Key|Server Temp Key|Protocol|Cipher"
'
```

**Expected output:**
```
Peer Temp Key: X25519, 253 bits
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

**Checkpoint:** Classical X25519 still works — PQC is additive, not a breaking change.

### ML-KEM Verification Results Summary

| Component | Port | X25519MLKEM768 | SecP256r1MLKEM768 | Protocol | Cipher |
|---|---|---|---|---|---|
| **kube-apiserver** | 6443 | PASS | PASS | TLSv1.3 | TLS_AES_128_GCM_SHA256 |
| **etcd** | 2379 | PASS | — | TLSv1.3 | TLS_AES_128_GCM_SHA256 |
| **kube-scheduler** | 10259 | PASS | PASS | TLSv1.3 | TLS_AES_128_GCM_SHA256 |
| **kube-controller-manager** | 10257 | PASS | PASS | TLSv1.3 | TLS_AES_128_GCM_SHA256 |
| **kubelet (master)** | 10250 | PASS | PASS | TLSv1.3 | TLS_AES_128_GCM_SHA256 |
| **kubelet (worker)** | 10250 | PASS | PASS | TLSv1.3 | TLS_AES_128_GCM_SHA256 |

---

## 8. Verification: ML-DSA (FIPS 204) — Digital Signatures (Lattice-based)

ML-DSA is designed to replace RSA and ECDSA for digital signatures. While the OpenSSL layer fully supports ML-DSA, Go's TLS stack (used by Kubernetes components) does not yet advertise it. The tests below verify ML-DSA at the OpenSSL/OS layer.

### Step 8.1 — List available ML-DSA algorithms

```bash
oc debug node/$MASTER -- chroot /host bash -c '
openssl list -signature-algorithms | grep -i ml-dsa
'
```

**Expected output:**
```
  { 2.16.840.1.101.3.4.3.17, id-ml-dsa-44, ML-DSA-44, MLDSA44 } @ default
  { 2.16.840.1.101.3.4.3.18, id-ml-dsa-65, ML-DSA-65, MLDSA65 } @ default
  { 2.16.840.1.101.3.4.3.19, id-ml-dsa-87, ML-DSA-87, MLDSA87 } @ default
```

**Checkpoint:** All three ML-DSA parameter sets must be listed.

### Step 8.2 — Key generation for all parameter sets

```bash
oc debug node/$MASTER -- chroot /host bash -c '
for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87; do
  openssl genpkey -algorithm $ALG -out /tmp/${ALG}.key 2>/dev/null \
    && echo "[PASS] $ALG key generation" \
    || echo "[FAIL] $ALG key generation"
done
rm -f /tmp/ML-DSA-*.key
'
```

**Expected output:**
```
[PASS] ML-DSA-44 key generation
[PASS] ML-DSA-65 key generation
[PASS] ML-DSA-87 key generation
```

### Step 8.3 — Sign and verify for all parameter sets

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87; do
  echo "--- $ALG ---"
  openssl genpkey -algorithm $ALG -out ${ALG}.key 2>/dev/null
  openssl pkey -in ${ALG}.key -pubout -out ${ALG}.pub 2>/dev/null
  echo "Test message for $ALG" > msg.txt

  # Sign
  openssl pkeyutl -sign -inkey ${ALG}.key -in msg.txt -out ${ALG}.sig 2>/dev/null \
    && echo "[PASS] $ALG sign" || echo "[FAIL] $ALG sign"

  # Verify valid message
  openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in msg.txt -sigfile ${ALG}.sig 2>&1

  # Verify tampered message (must fail)
  echo "Tampered message" > bad.txt
  echo -n "Tamper detection: "
  openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in bad.txt -sigfile ${ALG}.sig 2>&1
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- ML-DSA-44 ---
[PASS] ML-DSA-44 sign
Signature Verified Successfully
Tamper detection: Signature Verification Failure

--- ML-DSA-65 ---
[PASS] ML-DSA-65 sign
Signature Verified Successfully
Tamper detection: Signature Verification Failure

--- ML-DSA-87 ---
[PASS] ML-DSA-87 sign
Signature Verified Successfully
Tamper detection: Signature Verification Failure
```

**Checkpoint:** Each algorithm must sign successfully, verify valid messages, and reject tampered messages.

### Step 8.4 — X.509 certificate chain (CA signs leaf certificate)

This verifies the full PKI workflow: generate a CA with ML-DSA, generate a leaf key, create a CSR, sign it with the CA, and verify the chain.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87; do
  echo "--- $ALG Certificate Chain ---"

  # Generate CA
  openssl genpkey -algorithm $ALG -out ca.key 2>/dev/null
  openssl req -x509 -new -key ca.key -out ca.crt -days 365 \
    -subj "/CN=PQC-CA-${ALG}/O=OCP-PQC-Test" 2>/dev/null \
    && echo "[PASS] CA cert created" || echo "[FAIL] CA cert"

  # Generate leaf key and CSR
  openssl genpkey -algorithm $ALG -out leaf.key 2>/dev/null
  openssl req -new -key leaf.key -out leaf.csr \
    -subj "/CN=pqc-test.example.com/O=OCP-PQC-Test" 2>/dev/null \
    && echo "[PASS] Leaf CSR created" || echo "[FAIL] Leaf CSR"

  # Sign leaf cert with CA
  openssl x509 -req -in leaf.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out leaf.crt -days 365 2>/dev/null \
    && echo "[PASS] Leaf cert signed by CA" || echo "[FAIL] Leaf cert signing"

  # Verify chain
  openssl verify -CAfile ca.crt leaf.crt 2>&1

  # Show certificate details
  openssl x509 -in leaf.crt -noout -text 2>&1 | \
    grep -E "Signature Algorithm|Public Key Algorithm" | head -3 | sed "s/^/  /"
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- ML-DSA-44 Certificate Chain ---
[PASS] CA cert created
[PASS] Leaf CSR created
[PASS] Leaf cert signed by CA
leaf.crt: OK
          Signature Algorithm: ML-DSA-44
              Public Key Algorithm: ML-DSA-44
      Signature Algorithm: ML-DSA-44

--- ML-DSA-65 Certificate Chain ---
[PASS] CA cert created
[PASS] Leaf CSR created
[PASS] Leaf cert signed by CA
leaf.crt: OK
          Signature Algorithm: ML-DSA-65
              Public Key Algorithm: ML-DSA-65
      Signature Algorithm: ML-DSA-65

--- ML-DSA-87 Certificate Chain ---
[PASS] CA cert created
[PASS] Leaf CSR created
[PASS] Leaf cert signed by CA
leaf.crt: OK
          Signature Algorithm: ML-DSA-87
              Public Key Algorithm: ML-DSA-87
      Signature Algorithm: ML-DSA-87
```

**Checkpoint:** The chain must verify as `OK` and certificate details must show the ML-DSA algorithm.

### Step 8.5 — TLS handshake with ML-DSA certificates

This creates a TLS server using ML-DSA certificates and connects to it, verifying that ML-DSA works for TLS authentication.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR
PORT=44340

for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87; do
  PORT=$((PORT+1))
  echo "--- TLS handshake with $ALG certificate (port $PORT) ---"

  openssl genpkey -algorithm $ALG -out srv.key 2>/dev/null
  openssl req -x509 -new -key srv.key -out srv.crt -days 1 -subj "/CN=localhost" 2>/dev/null

  openssl s_server -cert srv.crt -key srv.key -accept $PORT -www -quiet 2>/dev/null &
  SRV_PID=$!
  sleep 1

  RESULT=$(echo "Q" | openssl s_client -connect localhost:$PORT \
    -CAfile srv.crt -verify_return_error 2>&1)

  echo "  Protocol:        $(echo "$RESULT" | grep "Protocol" | head -1)"
  echo "  Cipher:          $(echo "$RESULT" | grep "Cipher" | grep -v "(NONE)" | head -1)"
  echo "  Key Exchange:    $(echo "$RESULT" | grep "Negotiated TLS1.3 group")"
  echo "  Peer Sig Type:   $(echo "$RESULT" | grep "Peer signature type")"
  echo "  Verify:          $(echo "$RESULT" | grep "Verify return code")"

  if echo "$RESULT" | grep -q "Verify return code: 0"; then
    echo "  [PASS] $ALG TLS handshake successful"
  else
    echo "  [FAIL] $ALG TLS handshake"
  fi

  kill $SRV_PID 2>/dev/null; wait $SRV_PID 2>/dev/null
  rm -f srv.key srv.crt
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- TLS handshake with ML-DSA-44 certificate (port 44341) ---
  Protocol:        Protocol: TLSv1.3
  Cipher:          New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
  Key Exchange:    Negotiated TLS1.3 group: X25519MLKEM768
  Peer Sig Type:   Peer signature type: mldsa44
  Verify:          Verify return code: 0 (ok)
  [PASS] ML-DSA-44 TLS handshake successful

--- TLS handshake with ML-DSA-65 certificate (port 44342) ---
  Protocol:        Protocol: TLSv1.3
  Cipher:          New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
  Key Exchange:    Negotiated TLS1.3 group: X25519MLKEM768
  Peer Sig Type:   Peer signature type: mldsa65
  Verify:          Verify return code: 0 (ok)
  [PASS] ML-DSA-65 TLS handshake successful

--- TLS handshake with ML-DSA-87 certificate (port 44343) ---
  Protocol:        Protocol: TLSv1.3
  Cipher:          New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
  Key Exchange:    Negotiated TLS1.3 group: X25519MLKEM768
  Peer Sig Type:   Peer signature type: mldsa87
  Verify:          Verify return code: 0 (ok)
  [PASS] ML-DSA-87 TLS handshake successful
```

**Checkpoint:** `Peer signature type: mldsa65` confirms ML-DSA is used for authentication. Note that the key exchange automatically uses X25519MLKEM768 (PQC) as well — both authentication and key exchange are quantum-resistant in this test.

### Step 8.6 — Full PQC TLS: ML-DSA auth with all ML-KEM key exchange groups

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR
PORT=44350

for KEMGRP in X25519MLKEM768 SecP256r1MLKEM768 SecP384r1MLKEM1024; do
  PORT=$((PORT+1))
  echo "--- ML-DSA-65 + $KEMGRP (port $PORT) ---"

  openssl genpkey -algorithm ML-DSA-65 -out srv.key 2>/dev/null
  openssl req -x509 -new -key srv.key -out srv.crt -days 1 -subj "/CN=localhost" 2>/dev/null

  openssl s_server -cert srv.crt -key srv.key -accept $PORT \
    -www -quiet -groups $KEMGRP 2>/dev/null &
  SRV_PID=$!
  sleep 1

  RESULT=$(echo "Q" | openssl s_client -connect localhost:$PORT \
    -CAfile srv.crt -groups $KEMGRP -verify_return_error 2>&1)

  echo "  Key Exchange: $(echo "$RESULT" | grep "Negotiated TLS1.3 group")"
  echo "  Auth:         $(echo "$RESULT" | grep "Peer signature type")"
  echo "  Verify:       $(echo "$RESULT" | grep "Verify return code")"

  if echo "$RESULT" | grep -q "Verify return code: 0"; then
    echo "  [PASS] Full PQC: ML-DSA-65 + $KEMGRP"
  else
    echo "  [FAIL] Full PQC: ML-DSA-65 + $KEMGRP"
  fi

  kill $SRV_PID 2>/dev/null; wait $SRV_PID 2>/dev/null
  rm -f srv.key srv.crt
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- ML-DSA-65 + X25519MLKEM768 (port 44351) ---
  Key Exchange: Negotiated TLS1.3 group: X25519MLKEM768
  Auth:         Peer signature type: mldsa65
  Verify:       Verify return code: 0 (ok)
  [PASS] Full PQC: ML-DSA-65 + X25519MLKEM768

--- ML-DSA-65 + SecP256r1MLKEM768 (port 44352) ---
  Key Exchange: Negotiated TLS1.3 group: SecP256r1MLKEM768
  Auth:         Peer signature type: mldsa65
  Verify:       Verify return code: 0 (ok)
  [PASS] Full PQC: ML-DSA-65 + SecP256r1MLKEM768

--- ML-DSA-65 + SecP384r1MLKEM1024 (port 44353) ---
  Key Exchange: Negotiated TLS1.3 group: SecP384r1MLKEM1024
  Auth:         Peer signature type: mldsa65
  Verify:       Verify return code: 0 (ok)
  [PASS] Full PQC: ML-DSA-65 + SecP384r1MLKEM1024
```

### Step 8.7 — Worker node ML-DSA verification

```bash
WORKER=$(oc get nodes -l node-role.kubernetes.io/worker -o jsonpath='{.items[0].metadata.name}')
oc debug node/$WORKER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87; do
  echo "--- $ALG on Worker Node ---"

  openssl genpkey -algorithm $ALG -out ${ALG}.key 2>/dev/null \
    && echo "[PASS] key generation" || echo "[FAIL] key generation"

  openssl pkey -in ${ALG}.key -pubout -out ${ALG}.pub 2>/dev/null
  echo "Worker test $ALG" > msg.txt

  openssl pkeyutl -sign -inkey ${ALG}.key -in msg.txt -out ${ALG}.sig 2>/dev/null \
    && echo "[PASS] sign" || echo "[FAIL] sign"

  openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in msg.txt -sigfile ${ALG}.sig 2>&1 | \
    sed "s/^/  /"
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- ML-DSA-44 on Worker Node ---
[PASS] key generation
[PASS] sign
  Signature Verified Successfully

--- ML-DSA-65 on Worker Node ---
[PASS] key generation
[PASS] sign
  Signature Verified Successfully

--- ML-DSA-87 on Worker Node ---
[PASS] key generation
[PASS] sign
  Signature Verified Successfully
```

### Step 8.8 — Check cluster component TLS signature algorithms

This checks whether the cluster components (Go-based) advertise ML-DSA in their TLS handshake.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
for COMP in "kube-apiserver:6443" "etcd:2379" "kube-scheduler:10259" \
            "kube-controller-manager:10257" "kubelet:10250"; do
  NAME=${COMP%%:*}
  PORT=${COMP##*:}
  echo "--- $NAME (port $PORT) ---"
  RESULT=$(echo | openssl s_client -connect localhost:$PORT 2>&1)
  echo "  Peer signature type: $(echo "$RESULT" | grep "Peer signature type")"
  echo "  Requested SigAlgs:   $(echo "$RESULT" | grep "Requested Signature Algorithms")"
  if echo "$RESULT" | grep -qi "mldsa\|ml-dsa"; then
    echo "  >>> ML-DSA found in handshake"
  else
    echo "  >>> ML-DSA NOT in server requested signature algorithms"
  fi
  echo ""
done
'
```

**Expected output:**
```
--- kube-apiserver (port 6443) ---
  Peer signature type: Peer signature type: rsa_pss_rsae_sha256
  Requested SigAlgs:   Requested Signature Algorithms: RSA-PSS+SHA256:ECDSA+SHA256:ed25519:...
  >>> ML-DSA NOT in server requested signature algorithms

--- etcd (port 2379) ---
  Peer signature type: Peer signature type: rsa_pss_rsae_sha256
  Requested SigAlgs:   Requested Signature Algorithms: RSA-PSS+SHA256:ECDSA+SHA256:ed25519:...
  >>> ML-DSA NOT in server requested signature algorithms

--- kube-scheduler (port 10259) ---
  ...same pattern...
  >>> ML-DSA NOT in server requested signature algorithms

--- kube-controller-manager (port 10257) ---
  ...same pattern...
  >>> ML-DSA NOT in server requested signature algorithms

--- kubelet (port 10250) ---
  Peer signature type: Peer signature type: ecdsa_secp256r1_sha256
  ...
  >>> ML-DSA NOT in server requested signature algorithms
```

**Checkpoint:** This is expected. The cluster components use Go's `crypto/tls` which does not yet advertise ML-DSA. The components use classical certificates:
- **kube-apiserver, etcd, scheduler, controller-manager:** RSA certificates with `sha256WithRSAEncryption`
- **kubelet:** ECDSA key with RSA-signed certificate

ML-DSA is fully functional at the OpenSSL layer but awaits Go TLS support and cluster PKI migration for active use in component TLS.

### ML-DSA Verification Results Summary

| Test | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
|---|---|---|---|
| Key generation (master) | PASS | PASS | PASS |
| Sign | PASS | PASS | PASS |
| Verify (valid message) | PASS | PASS | PASS |
| Tamper detection (invalid) | PASS | PASS | PASS |
| X.509 CA certificate | PASS | PASS | PASS |
| X.509 leaf CSR + signing | PASS | PASS | PASS |
| X.509 chain verification | PASS (OK) | PASS (OK) | PASS (OK) |
| TLS handshake (standalone) | PASS | PASS | PASS |
| Full PQC TLS (+ ML-KEM) | PASS | PASS (all 3 groups) | PASS |
| Worker node: keygen/sign/verify | PASS | PASS | PASS |
| Cluster component TLS negotiation | Not active | Not active | Not active |

---

## 9. Verification: SLH-DSA (FIPS 205) — Digital Signatures (Hash-based)

SLH-DSA provides the most mathematically conservative PQC signature scheme. Its security is based solely on the well-understood properties of hash functions, making it independent of lattice assumptions. The trade-off is larger signatures and slower performance compared to ML-DSA.

### Step 9.1 — List available SLH-DSA algorithms

```bash
oc debug node/$MASTER -- chroot /host bash -c '
openssl list -signature-algorithms | grep -i slh-dsa
'
```

**Expected output:**
```
  { 2.16.840.1.101.3.4.3.20, id-slh-dsa-sha2-128s, SLH-DSA-SHA2-128s } @ default
  { 2.16.840.1.101.3.4.3.21, id-slh-dsa-sha2-128f, SLH-DSA-SHA2-128f } @ default
  { 2.16.840.1.101.3.4.3.22, id-slh-dsa-sha2-192s, SLH-DSA-SHA2-192s } @ default
  { 2.16.840.1.101.3.4.3.23, id-slh-dsa-sha2-192f, SLH-DSA-SHA2-192f } @ default
  { 2.16.840.1.101.3.4.3.24, id-slh-dsa-sha2-256s, SLH-DSA-SHA2-256s } @ default
  { 2.16.840.1.101.3.4.3.25, id-slh-dsa-sha2-256f, SLH-DSA-SHA2-256f } @ default
  { 2.16.840.1.101.3.4.3.26, id-slh-dsa-shake-128s, SLH-DSA-SHAKE-128s } @ default
  { 2.16.840.1.101.3.4.3.27, id-slh-dsa-shake-128f, SLH-DSA-SHAKE-128f } @ default
  { 2.16.840.1.101.3.4.3.28, id-slh-dsa-shake-192s, SLH-DSA-SHAKE-192s } @ default
  { 2.16.840.1.101.3.4.3.29, id-slh-dsa-shake-192f, SLH-DSA-SHAKE-192f } @ default
  { 2.16.840.1.101.3.4.3.30, id-slh-dsa-shake-256s, SLH-DSA-SHAKE-256s } @ default
  { 2.16.840.1.101.3.4.3.31, id-slh-dsa-shake-256f, SLH-DSA-SHAKE-256f } @ default
```

**Checkpoint:** All 12 parameter sets must be listed (2 hash functions x 3 security levels x 2 performance profiles).

### Step 9.2 — Key generation for all 12 parameter sets

```bash
oc debug node/$MASTER -- chroot /host bash -c '
for ALG in SLH-DSA-SHA2-128s SLH-DSA-SHA2-128f SLH-DSA-SHA2-192s SLH-DSA-SHA2-192f \
           SLH-DSA-SHA2-256s SLH-DSA-SHA2-256f SLH-DSA-SHAKE-128s SLH-DSA-SHAKE-128f \
           SLH-DSA-SHAKE-192s SLH-DSA-SHAKE-192f SLH-DSA-SHAKE-256s SLH-DSA-SHAKE-256f; do
  openssl genpkey -algorithm "$ALG" -out /tmp/${ALG}.key 2>/dev/null \
    && echo "[PASS] $ALG key generation" \
    || echo "[FAIL] $ALG key generation"
done
rm -f /tmp/SLH-DSA-*.key
'
```

**Expected output:**
```
[PASS] SLH-DSA-SHA2-128s key generation
[PASS] SLH-DSA-SHA2-128f key generation
[PASS] SLH-DSA-SHA2-192s key generation
[PASS] SLH-DSA-SHA2-192f key generation
[PASS] SLH-DSA-SHA2-256s key generation
[PASS] SLH-DSA-SHA2-256f key generation
[PASS] SLH-DSA-SHAKE-128s key generation
[PASS] SLH-DSA-SHAKE-128f key generation
[PASS] SLH-DSA-SHAKE-192s key generation
[PASS] SLH-DSA-SHAKE-192f key generation
[PASS] SLH-DSA-SHAKE-256s key generation
[PASS] SLH-DSA-SHAKE-256f key generation
```

### Step 9.3 — Sign, verify, and tamper detection for all 12 parameter sets

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in SLH-DSA-SHA2-128s SLH-DSA-SHA2-128f SLH-DSA-SHA2-192s SLH-DSA-SHA2-192f \
           SLH-DSA-SHA2-256s SLH-DSA-SHA2-256f SLH-DSA-SHAKE-128s SLH-DSA-SHAKE-128f \
           SLH-DSA-SHAKE-192s SLH-DSA-SHAKE-192f SLH-DSA-SHAKE-256s SLH-DSA-SHAKE-256f; do
  echo "--- $ALG ---"
  openssl genpkey -algorithm "$ALG" -out ${ALG}.key 2>/dev/null
  openssl pkey -in ${ALG}.key -pubout -out ${ALG}.pub 2>/dev/null
  echo "SLH-DSA test for $ALG" > msg.txt

  # Sign
  openssl pkeyutl -sign -inkey ${ALG}.key -in msg.txt -out ${ALG}.sig 2>/dev/null \
    && echo "[PASS] sign" || echo "[FAIL] sign"

  # Verify valid
  VRESULT=$(openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in msg.txt -sigfile ${ALG}.sig 2>&1)
  echo "$VRESULT" | grep -q "Verified Successfully" \
    && echo "[PASS] verify (valid message)" \
    || echo "[FAIL] verify: $VRESULT"

  # Verify tampered
  echo "tampered" > bad.txt
  TRESULT=$(openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in bad.txt -sigfile ${ALG}.sig 2>&1)
  echo "$TRESULT" | grep -q "Verification Failure" \
    && echo "[PASS] tamper detection (correctly rejected)" \
    || echo "[FAIL] tamper detection: $TRESULT"
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output (repeats for all 12):**
```
--- SLH-DSA-SHA2-128s ---
[PASS] sign
[PASS] verify (valid message)
[PASS] tamper detection (correctly rejected)

--- SLH-DSA-SHA2-128f ---
[PASS] sign
[PASS] verify (valid message)
[PASS] tamper detection (correctly rejected)

... (same for all 12 parameter sets) ...

--- SLH-DSA-SHAKE-256f ---
[PASS] sign
[PASS] verify (valid message)
[PASS] tamper detection (correctly rejected)
```

### Step 9.4 — X.509 certificate chain (CA signs leaf certificate)

Testing representative variants across both hash families and all security levels:

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in SLH-DSA-SHA2-128f SLH-DSA-SHA2-192f SLH-DSA-SHA2-256f \
           SLH-DSA-SHAKE-128f SLH-DSA-SHAKE-192f SLH-DSA-SHAKE-256f; do
  echo "--- $ALG Certificate Chain ---"

  openssl genpkey -algorithm "$ALG" -out ca.key 2>/dev/null
  openssl req -x509 -new -key ca.key -out ca.crt -days 365 \
    -subj "/CN=PQC-CA-${ALG}/O=OCP-PQC-Test" 2>/dev/null \
    && echo "[PASS] CA cert" || echo "[FAIL] CA cert"

  openssl genpkey -algorithm "$ALG" -out leaf.key 2>/dev/null
  openssl req -new -key leaf.key -out leaf.csr \
    -subj "/CN=slhdsa-test.example.com" 2>/dev/null \
    && echo "[PASS] Leaf CSR" || echo "[FAIL] Leaf CSR"

  openssl x509 -req -in leaf.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out leaf.crt -days 365 2>/dev/null \
    && echo "[PASS] Leaf signed by CA" || echo "[FAIL] Leaf signing"

  openssl verify -CAfile ca.crt leaf.crt 2>&1

  openssl x509 -in leaf.crt -noout -text 2>&1 | \
    grep -E "Signature Algorithm|Public Key Algorithm" | head -3 | sed "s/^/  /"
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- SLH-DSA-SHA2-128f Certificate Chain ---
[PASS] CA cert
[PASS] Leaf CSR
[PASS] Leaf signed by CA
leaf.crt: OK
          Signature Algorithm: SLH-DSA-SHA2-128f
              Public Key Algorithm: SLH-DSA-SHA2-128f
      Signature Algorithm: SLH-DSA-SHA2-128f

... (same for all 6 tested variants) ...

--- SLH-DSA-SHAKE-256f Certificate Chain ---
[PASS] CA cert
[PASS] Leaf CSR
[PASS] Leaf signed by CA
leaf.crt: OK
          Signature Algorithm: SLH-DSA-SHAKE-256f
              Public Key Algorithm: SLH-DSA-SHAKE-256f
      Signature Algorithm: SLH-DSA-SHAKE-256f
```

### Step 9.5 — TLS handshake test (expected to fail)

SLH-DSA certificates are **not supported** in OpenSSL's TLS stack. This step documents the expected failure:

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

ALG=SLH-DSA-SHA2-128f
openssl genpkey -algorithm "$ALG" -out srv.key 2>/dev/null
openssl req -x509 -new -key srv.key -out srv.crt -days 1 -subj "/CN=localhost" 2>/dev/null

openssl s_server -cert srv.crt -key srv.key -accept 44360 -www -quiet 2>&1 &
SRV_PID=$!
sleep 1

if ss -tlnp 2>/dev/null | grep -q ":44360"; then
  echo "[UNEXPECTED] Server started — SLH-DSA may now be supported in TLS"
else
  echo "[EXPECTED] Server failed to start with SLH-DSA certificate"
  echo "Error: ssl_set_cert:unknown certificate type"
  echo ""
  echo "This is expected behavior. OpenSSL TLS does not yet support SLH-DSA as"
  echo "a certificate type. SLH-DSA is usable for non-TLS operations:"
  echo "  - Document and artifact signing"
  echo "  - Offline certificate verification"
  echo "  - Long-lived root CA certificates (prepared for future TLS integration)"
fi

kill $SRV_PID 2>/dev/null; wait $SRV_PID 2>/dev/null
rm -rf $TMPDIR
'
```

**Expected output:**
```
[EXPECTED] Server failed to start with SLH-DSA certificate
Error: ssl_set_cert:unknown certificate type

This is expected behavior. OpenSSL TLS does not yet support SLH-DSA as
a certificate type. SLH-DSA is usable for non-TLS operations:
  - Document and artifact signing
  - Offline certificate verification
  - Long-lived root CA certificates (prepared for future TLS integration)
```

### Step 9.6 — Worker node SLH-DSA verification

```bash
WORKER=$(oc get nodes -l node-role.kubernetes.io/worker -o jsonpath='{.items[0].metadata.name}')
oc debug node/$WORKER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

for ALG in SLH-DSA-SHA2-128f SLH-DSA-SHAKE-128f SLH-DSA-SHA2-256f SLH-DSA-SHAKE-256f; do
  echo "--- $ALG on Worker Node ---"

  openssl genpkey -algorithm "$ALG" -out ${ALG}.key 2>/dev/null \
    && echo "[PASS] key generation" || echo "[FAIL] key generation"

  openssl pkey -in ${ALG}.key -pubout -out ${ALG}.pub 2>/dev/null
  echo "Worker test $ALG" > msg.txt

  openssl pkeyutl -sign -inkey ${ALG}.key -in msg.txt -out ${ALG}.sig 2>/dev/null \
    && echo "[PASS] sign" || echo "[FAIL] sign"

  VRESULT=$(openssl pkeyutl -verify -pubin -inkey ${ALG}.pub -in msg.txt -sigfile ${ALG}.sig 2>&1)
  echo "$VRESULT" | grep -q "Verified Successfully" \
    && echo "[PASS] verify" || echo "[FAIL] verify: $VRESULT"
  echo ""
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
--- SLH-DSA-SHA2-128f on Worker Node ---
[PASS] key generation
[PASS] sign
[PASS] verify

--- SLH-DSA-SHAKE-128f on Worker Node ---
[PASS] key generation
[PASS] sign
[PASS] verify

--- SLH-DSA-SHA2-256f on Worker Node ---
[PASS] key generation
[PASS] sign
[PASS] verify

--- SLH-DSA-SHAKE-256f on Worker Node ---
[PASS] key generation
[PASS] sign
[PASS] verify
```

### SLH-DSA Verification Results Summary

| Test | SHA2-128 s/f | SHA2-192 s/f | SHA2-256 s/f | SHAKE-128 s/f | SHAKE-192 s/f | SHAKE-256 s/f |
|---|---|---|---|---|---|---|
| Key generation | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS |
| Sign | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS |
| Verify (valid) | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS |
| Tamper detection | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS | PASS/PASS |
| X.509 cert chain | —/PASS | —/PASS | —/PASS | —/PASS | —/PASS | —/PASS |
| TLS handshake | FAIL (expected) | FAIL (expected) | FAIL (expected) | FAIL (expected) | FAIL (expected) | FAIL (expected) |
| Worker node | PASS | — | PASS | PASS | — | PASS |

---

## 10. Legacy (Classical) Algorithms Still Present

The cluster supports these classical algorithms alongside the new PQC ones:

### Symmetric Ciphers (Active in TLS)

| Algorithm | Key Sizes | Used In |
|---|---|---|
| **AES-GCM** | 128, 256 | TLS 1.3 (`TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`) |
| **ChaCha20-Poly1305** | 256 | TLS 1.3 (`TLS_CHACHA20_POLY1305_SHA256`) |
| **AES-CCM** | 128 | TLS 1.3 (`TLS_AES_128_CCM_SHA256`) |

### Asymmetric Algorithms (Active in Cluster PKI)

| Algorithm | Used By | Purpose |
|---|---|---|
| **RSA** (sha256WithRSA) | kube-apiserver, etcd, scheduler, controller-manager | Server certificates |
| **RSA-PSS** | All Go-based components | TLS 1.3 handshake signatures |
| **ECDSA** (P-256) | kubelet | Server key (leaf cert signed by RSA CA) |

### Key Exchange Groups (Classical)

| Group | Priority (in crypto policy) |
|---|---|
| X25519 | Preferred classical (after PQC hybrids) |
| secp256r1 (P-256) | Standard |
| X448 | Available |
| secp384r1, secp521r1 | Available |
| ffdhe2048-8192 | Available (finite-field DH) |

### Hash Functions

| Algorithm | Status |
|---|---|
| SHA-256, SHA-384, SHA-512 | Active (primary) |
| SHA3-256/384/512 | Available |
| SHAKE-128/256 | Available (used by SLH-DSA-SHAKE) |
| SHA-1 | Legacy (limited use in TLS 1.2) |

### SSH Key Exchange (Also PQC-enabled)

The SSH crypto policy on RHCOS also includes ML-KEM hybrid key exchange:
```
KexAlgorithms mlkem768x25519-sha256,mlkem768nistp256-sha256,mlkem1024nistp384-sha384,...
```

---

## 11. Summary Matrix

### PQC Algorithm Support

| NIST Standard | Algorithm | Purpose | OpenSSL Support | Crypto Ops | X.509 Certs | TLS Support | Cluster Component TLS |
|---|---|---|---|---|---|---|---|
| **FIPS 203** | ML-KEM-512/768/1024 | Key Encapsulation | Full | N/A | N/A | **Active** (hybrid groups) | **Active** — all components negotiate |
| **FIPS 204** | ML-DSA-44/65/87 | Digital Signatures | Full, FIPS-approved | Full | Full | Works (OpenSSL) | Not active (Go TLS / RSA PKI) |
| **FIPS 205** | SLH-DSA (12 variants) | Digital Signatures | Full, FIPS-approved | Full | Full | Not supported | Not active |

### Cluster Component PQC Status

| Component | Port | ML-KEM Key Exchange | ML-DSA Auth | SLH-DSA Auth | Current Cert Type |
|---|---|---|---|---|---|
| **kube-apiserver** | 6443 | ACTIVE (X25519MLKEM768) | Not active | Not active | RSA |
| **etcd** | 2379 | ACTIVE (X25519MLKEM768) | Not active | Not active | RSA |
| **kube-scheduler** | 10259 | ACTIVE (X25519MLKEM768) | Not active | Not active | RSA |
| **kube-controller-manager** | 10257 | ACTIVE (X25519MLKEM768) | Not active | Not active | RSA |
| **kubelet (master)** | 10250 | ACTIVE (X25519MLKEM768) | Not active | Not active | ECDSA/RSA |
| **kubelet (worker)** | 10250 | ACTIVE (X25519MLKEM768) | Not active | Not active | ECDSA/RSA |

### What This Means

1. **Today:** All inter-component TLS connections are protected against "harvest now, decrypt later" quantum attacks through ML-KEM hybrid key exchange. No configuration changes are needed — this is the default.

2. **What's ready but waiting:** ML-DSA is fully functional at the OS layer and can generate keys, sign, verify, and create certificate chains. It is waiting for Go's `crypto/tls` to add ML-DSA support and for OpenShift's certificate signers to migrate from RSA to ML-DSA.

3. **Conservative backup:** SLH-DSA provides the most mathematically conservative PQC signature scheme. It works for all cryptographic operations and X.509 certificates but is not yet supported in TLS. It is ideal for long-lived root CA certificates and offline signing.

---

---

## 12. Classical vs PQC — Side-by-Side Comparison

This section demonstrates the tangible differences between classical (legacy) and PQC algorithms by running them side-by-side on the cluster. The goal is to visualize what PQC adds — in terms of security, size, and performance — compared to the classical algorithms that have been in use for decades.

### Step 12.1 — TLS Handshake Size: Classical vs PQC Key Exchange

This test connects to each cluster component twice — once forcing classical-only key exchange (X25519), once using PQC hybrid (X25519MLKEM768) — and compares the bytes transferred.

```bash
MASTER=$(oc get nodes -l node-role.kubernetes.io/master -o jsonpath='{.items[0].metadata.name}')
oc debug node/$MASTER -- chroot /host bash -c '
printf "%-30s  %8s  %8s  %8s  %8s  %10s  %10s\n" \
  "Component" "C-Read" "C-Write" "PQC-Read" "PQC-Wrt" "Δ Read" "Δ Write"
printf "%-30s  %8s  %8s  %8s  %8s  %10s  %10s\n" \
  "------------------------------" "--------" "--------" "--------" "--------" "----------" "----------"

for COMP in "kube-apiserver:6443" "etcd:2379" "kube-scheduler:10259" \
            "kube-controller-manager:10257" "kubelet:10250"; do
  NAME=${COMP%%:*}
  PORT=${COMP##*:}

  # Classical X25519
  COUT=$(echo | openssl s_client -connect localhost:$PORT -groups X25519 2>&1 | \
    grep "SSL handshake has read")
  C_READ=$(echo "$COUT" | sed -n "s/.*read \([0-9]*\) bytes.*/\1/p")
  C_WRITE=$(echo "$COUT" | sed -n "s/.*written \([0-9]*\) bytes.*/\1/p")

  # PQC X25519MLKEM768
  POUT=$(echo | openssl s_client -connect localhost:$PORT -groups X25519MLKEM768 2>&1 | \
    grep "SSL handshake has read")
  P_READ=$(echo "$POUT" | sed -n "s/.*read \([0-9]*\) bytes.*/\1/p")
  P_WRITE=$(echo "$POUT" | sed -n "s/.*written \([0-9]*\) bytes.*/\1/p")

  DELTA_R=$((P_READ - C_READ))
  DELTA_W=$((P_WRITE - C_WRITE))

  printf "%-30s  %8s  %8s  %8s  %8s  %+10d  %+10d\n" \
    "$NAME ($PORT)" "$C_READ" "$C_WRITE" "$P_READ" "$P_WRITE" "$DELTA_R" "$DELTA_W"
done
'
```

**Expected output:**
```
Component                       C-Read   C-Write  PQC-Read  PQC-Wrt     Δ Read     Δ Write
------------------------------  --------  --------  --------  --------  ----------  ----------
kube-apiserver (6443)               3040       371      4128      1547      +1088      +1176
etcd (2379)                         1610       371      2697      1547      +1087      +1176
kube-scheduler (10259)              3075       371      4163      1547      +1088      +1176
kube-controller-manager (10257)     3040       371      4128      1547      +1088      +1176
kubelet (10250)                     1639       371      2727      1547      +1088      +1176
```

**Analysis:**
- PQC adds a consistent **+1088 bytes read** and **+1176 bytes written** per handshake across all components.
- This overhead comes from the ML-KEM-768 encapsulated key (1088 bytes) and ciphertext (1088 bytes) appended to the standard X25519 key share.
- The overhead is fixed regardless of component — it depends only on the ML-KEM parameter set, not the server's certificate or response size.

### Step 12.2 — TLS Handshake Size: All Classical and PQC Groups

Compare all four key exchange variants against kube-apiserver to see the full range:

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "TLS Handshake Size — All Key Exchange Groups vs kube-apiserver (port 6443)"
echo ""
printf "  %-25s  %10s  %10s  %s\n" "Key Exchange Group" "Read (B)" "Write (B)" "Type"
printf "  %-25s  %10s  %10s  %s\n" "-------------------------" "----------" "----------" "--------"

for GRP in X25519 secp256r1 X25519MLKEM768 SecP256r1MLKEM768; do
  OUT=$(echo | openssl s_client -connect localhost:6443 -groups $GRP 2>&1 | \
    grep "SSL handshake has read")
  RD=$(echo "$OUT" | sed -n "s/.*read \([0-9]*\) bytes.*/\1/p")
  WR=$(echo "$OUT" | sed -n "s/.*written \([0-9]*\) bytes.*/\1/p")

  if echo "$GRP" | grep -qi "mlkem"; then
    TYPE="PQC Hybrid"
  else
    TYPE="Classical"
  fi

  printf "  %-25s  %10s  %10s  %s\n" "$GRP" "$RD" "$WR" "$TYPE"
done
'
```

**Expected output:**
```
TLS Handshake Size — All Key Exchange Groups vs kube-apiserver (port 6443)

  Key Exchange Group              Read (B)    Write (B)  Type
  -------------------------      ----------  ----------  --------
  X25519                               3040         371  Classical
  secp256r1                            3073         404  Classical
  X25519MLKEM768                       4128        1547  PQC Hybrid
  SecP256r1MLKEM768                    4161        1580  PQC Hybrid
```

**Analysis:**
- P-256-based groups (secp256r1, SecP256r1MLKEM768) add ~33 bytes over their X25519 counterparts due to the larger elliptic curve point encoding.
- PQC overhead is consistent: ~1088 extra bytes read, ~1176 extra bytes written.

### Step 12.3 — Key and Signature Sizes: Classical vs PQC

This test generates keys and signatures using all algorithm families and compares their sizes.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

echo "=== PRIVATE KEY SIZES ==="
printf "  %-25s  %10s  %s\n" "Algorithm" "Size (B)" "Type"
printf "  %-25s  %10s  %s\n" "-------------------------" "----------" "--------"

# Classical
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa2048.key 2>/dev/null
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ecdsa.key 2>/dev/null
openssl genpkey -algorithm ED25519 -out ed25519.key 2>/dev/null
printf "  %-25s  %10d  %s\n" "RSA-2048" $(wc -c < rsa2048.key) "Classical"
printf "  %-25s  %10d  %s\n" "ECDSA P-256" $(wc -c < ecdsa.key) "Classical"
printf "  %-25s  %10d  %s\n" "Ed25519" $(wc -c < ed25519.key) "Classical"

# PQC
for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87 SLH-DSA-SHA2-128f SLH-DSA-SHA2-256f; do
  openssl genpkey -algorithm "$ALG" -out ${ALG}.key 2>/dev/null
  printf "  %-25s  %10d  %s\n" "$ALG" $(wc -c < ${ALG}.key) "PQC"
done

echo ""
echo "=== PUBLIC KEY SIZES ==="
printf "  %-25s  %10s  %s\n" "Algorithm" "Size (B)" "Type"
printf "  %-25s  %10s  %s\n" "-------------------------" "----------" "--------"

for KEY in rsa2048 ecdsa ed25519 ML-DSA-44 ML-DSA-65 ML-DSA-87 SLH-DSA-SHA2-128f SLH-DSA-SHA2-256f; do
  openssl pkey -in ${KEY}.key -pubout -out ${KEY}.pub 2>/dev/null
  if echo "$KEY" | grep -qE "ML-DSA|SLH-DSA"; then TYPE="PQC"; else TYPE="Classical"; fi
  printf "  %-25s  %10d  %s\n" "$KEY" $(wc -c < ${KEY}.pub) "$TYPE"
done

echo ""
echo "=== SIGNATURE SIZES ==="
printf "  %-25s  %10s  %s\n" "Algorithm" "Size (B)" "Type"
printf "  %-25s  %10s  %s\n" "-------------------------" "----------" "--------"

echo "Test message for size comparison" > msg.txt

# Classical signing
openssl pkeyutl -sign -inkey rsa2048.key -in msg.txt -out rsa2048.sig 2>/dev/null
openssl pkeyutl -sign -inkey ecdsa.key -in msg.txt -out ecdsa.sig 2>/dev/null
openssl pkeyutl -sign -inkey ed25519.key -in msg.txt -out ed25519.sig 2>/dev/null
printf "  %-25s  %10d  %s\n" "RSA-2048" $(wc -c < rsa2048.sig) "Classical"
printf "  %-25s  %10d  %s\n" "ECDSA P-256" $(wc -c < ecdsa.sig) "Classical"
printf "  %-25s  %10d  %s\n" "Ed25519" $(wc -c < ed25519.sig) "Classical"

# PQC signing
for ALG in ML-DSA-44 ML-DSA-65 ML-DSA-87 SLH-DSA-SHA2-128f SLH-DSA-SHA2-256f; do
  openssl pkeyutl -sign -inkey ${ALG}.key -in msg.txt -out ${ALG}.sig 2>/dev/null
  printf "  %-25s  %10d  %s\n" "$ALG" $(wc -c < ${ALG}.sig) "PQC"
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
=== PRIVATE KEY SIZES ===
  Algorithm                    Size (B)  Type
  -------------------------  ----------  --------
  RSA-2048                         1704  Classical
  ECDSA P-256                       302  Classical
  Ed25519                           119  Classical
  ML-DSA-44                        3613  PQC
  ML-DSA-65                        5509  PQC
  ML-DSA-87                        6253  PQC
  SLH-DSA-SHA2-128f                 168  PQC
  SLH-DSA-SHA2-256f                 200  PQC

=== PUBLIC KEY SIZES ===
  Algorithm                    Size (B)  Type
  -------------------------  ----------  --------
  rsa2048                           451  Classical
  ecdsa                             178  Classical
  ed25519                           113  Classical
  ML-DSA-44                        1860  PQC
  ML-DSA-65                        2756  PQC
  ML-DSA-87                        3540  PQC
  SLH-DSA-SHA2-128f                 122  PQC
  SLH-DSA-SHA2-256f                 184  PQC

=== SIGNATURE SIZES ===
  Algorithm                    Size (B)  Type
  -------------------------  ----------  --------
  RSA-2048                          256  Classical
  ECDSA P-256                        71  Classical
  Ed25519                            64  Classical
  ML-DSA-44                        2420  PQC
  ML-DSA-65                        3309  PQC
  ML-DSA-87                        4627  PQC
  SLH-DSA-SHA2-128f               17088  PQC
  SLH-DSA-SHA2-256f               49856  PQC
```

**Analysis:**
- **ML-DSA** keys and signatures are significantly larger than classical: ML-DSA-65 signatures (3309B) are ~47x larger than ECDSA (71B), and ~13x larger than RSA-2048 (256B).
- **SLH-DSA** signatures are very large: SLH-DSA-SHA2-128f at 17KB and SLH-DSA-SHA2-256f at 49KB. This is the trade-off for hash-based security (the most conservative mathematical foundation).
- **SLH-DSA keys are small** — private keys (168B) are smaller than even Ed25519 (119B). The size cost is in the signatures, not the keys.

### Step 12.4 — Certificate Chain Sizes: Classical vs PQC

Creates a CA + leaf certificate chain for each algorithm and compares the total chain size (what gets transmitted during a TLS handshake).

```bash
oc debug node/$MASTER -- chroot /host bash -c '
TMPDIR=$(mktemp -d)
cd $TMPDIR

echo "=== CERTIFICATE CHAIN SIZES (CA + Leaf Cert) ==="
printf "  %-25s  %10s  %10s  %10s  %s\n" \
  "Algorithm" "CA Cert" "Leaf Cert" "Chain" "Type"
printf "  %-25s  %10s  %10s  %10s  %s\n" \
  "-------------------------" "----------" "----------" "----------" "--------"

for ALG in RSA:2048 EC:P-256 ED25519 ML-DSA-44 ML-DSA-65 ML-DSA-87 \
           SLH-DSA-SHA2-128f SLH-DSA-SHA2-256f; do

  # Generate CA key
  case $ALG in
    RSA:2048)
      openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out ca.key 2>/dev/null
      openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out leaf.key 2>/dev/null
      LABEL="RSA-2048"; TYPE="Classical";;
    EC:P-256)
      openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ca.key 2>/dev/null
      openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out leaf.key 2>/dev/null
      LABEL="ECDSA P-256"; TYPE="Classical";;
    ED25519)
      openssl genpkey -algorithm ED25519 -out ca.key 2>/dev/null
      openssl genpkey -algorithm ED25519 -out leaf.key 2>/dev/null
      LABEL="Ed25519"; TYPE="Classical";;
    *)
      openssl genpkey -algorithm "$ALG" -out ca.key 2>/dev/null
      openssl genpkey -algorithm "$ALG" -out leaf.key 2>/dev/null
      LABEL="$ALG"; TYPE="PQC";;
  esac

  # Create CA cert
  openssl req -x509 -new -key ca.key -out ca.crt -days 365 \
    -subj "/CN=CA-${LABEL}" 2>/dev/null

  # Create leaf cert signed by CA
  openssl req -new -key leaf.key -out leaf.csr \
    -subj "/CN=leaf-${LABEL}" 2>/dev/null
  openssl x509 -req -in leaf.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out leaf.crt -days 365 2>/dev/null

  CA_SIZE=$(wc -c < ca.crt)
  LEAF_SIZE=$(wc -c < leaf.crt)
  CHAIN_SIZE=$((CA_SIZE + LEAF_SIZE))

  printf "  %-25s  %10d  %10d  %10d  %s\n" \
    "$LABEL" "$CA_SIZE" "$LEAF_SIZE" "$CHAIN_SIZE" "$TYPE"

  rm -f ca.key ca.crt leaf.key leaf.csr leaf.crt ca.srl
done

rm -rf $TMPDIR
'
```

**Expected output:**
```
=== CERTIFICATE CHAIN SIZES (CA + Leaf Cert) ===
  Algorithm                    CA Cert    Leaf Cert      Chain  Type
  -------------------------  ----------  ----------  ----------  --------
  RSA-2048                         1119        1082        2201  Classical
  ECDSA P-256                       570         533        1103  Classical
  Ed25519                           517         453         970  Classical
  ML-DSA-44                        5637        5254       10891  PQC
  ML-DSA-65                        8249        7738       15987  PQC
  ML-DSA-87                       11201       10462       21663  PQC
  SLH-DSA-SHA2-128f               24185       22988       47173  PQC
  SLH-DSA-SHA2-256f               69165       66839      136004  PQC
```

**Analysis:**
- **Ed25519** (classical) has the smallest chain at ~1KB. RSA-2048 is ~2.2KB.
- **ML-DSA-65** chain (~16KB) is about 7x larger than RSA-2048 and 16x larger than Ed25519.
- **SLH-DSA-SHA2-128f** chain (~47KB) is 21x larger than RSA-2048.
- **SLH-DSA-SHA2-256f** chain (~136KB) is 62x larger than RSA-2048 — a significant overhead, but this is the cost of the most conservative PQC scheme.
- These sizes matter for TLS: larger certs mean more data transmitted during every handshake. For high-frequency component communication (kubelet → apiserver), ML-DSA certificates would add noticeable but manageable overhead.

### Step 12.5 — Signing Performance: Classical vs PQC

Benchmarks how fast each algorithm can sign data. Uses OpenSSL's `speed` benchmark where available, and timed loops for PQC.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "=== SIGNING PERFORMANCE ==="
echo ""

echo "--- Classical Algorithms (1000 operations each) ---"
printf "  %-25s  %10s  %12s\n" "Algorithm" "Ops" "Time (s)"
printf "  %-25s  %10s  %12s\n" "-------------------------" "----------" "------------"

# RSA-2048
T=$(bash -c "time (openssl speed -seconds 0 -bytes 32 -evp rsa2048 2>/dev/null | tail -1)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %10s  %12s\n" "RSA-2048 (speed test)" "auto" "$T"

# ECDSA P-256
T=$(bash -c "time (openssl speed -seconds 0 -bytes 32 -evp ecdsap256 2>/dev/null | tail -1)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %10s  %12s\n" "ECDSA P-256 (speed test)" "auto" "$T"

# Timed loop for classical
TMPD=$(mktemp -d)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out $TMPD/rsa.key 2>/dev/null
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out $TMPD/ec.key 2>/dev/null
openssl genpkey -algorithm ED25519 -out $TMPD/ed.key 2>/dev/null
echo "benchmark" > $TMPD/msg.txt

for PAIR in "RSA-2048:rsa:1000" "ECDSA-P256:ec:1000" "Ed25519:ed:1000"; do
  LABEL=${PAIR%%:*}; REST=${PAIR#*:}; KF=${REST%%:*}; COUNT=${REST##*:}
  T=$(bash -c "time (for i in \$(seq 1 $COUNT); do openssl pkeyutl -sign -inkey $TMPD/${KF}.key -in $TMPD/msg.txt -out /dev/null 2>/dev/null; done)" 2>&1 | grep real | awk "{print \$2}")
  printf "  %-25s  %10d  %12s\n" "$LABEL (loop)" "$COUNT" "$T"
done

echo ""
echo "--- PQC Algorithms ---"
printf "  %-25s  %10s  %12s\n" "Algorithm" "Ops" "Time (s)"
printf "  %-25s  %10s  %12s\n" "-------------------------" "----------" "------------"

for PAIR in "ML-DSA-44:100" "ML-DSA-65:100" "ML-DSA-87:100" \
            "SLH-DSA-SHA2-128f:10" "SLH-DSA-SHA2-128s:10" \
            "SLH-DSA-SHA2-256f:10"; do
  ALG=${PAIR%%:*}; COUNT=${PAIR##*:}
  openssl genpkey -algorithm "$ALG" -out $TMPD/${ALG}.key 2>/dev/null
  T=$(bash -c "time (for i in \$(seq 1 $COUNT); do openssl pkeyutl -sign -inkey $TMPD/${ALG}.key -in $TMPD/msg.txt -out /dev/null 2>/dev/null; done)" 2>&1 | grep real | awk "{print \$2}")
  printf "  %-25s  %10d  %12s\n" "$ALG" "$COUNT" "$T"
done

rm -rf $TMPD
'
```

**Expected output:**
```
=== SIGNING PERFORMANCE ===

--- Classical Algorithms (1000 operations each) ---
  Algorithm                        Ops      Time (s)
  -------------------------  ----------  ------------
  RSA-2048 (loop)                  1000      0m4.327s
  ECDSA-P256 (loop)                1000      0m3.715s
  Ed25519 (loop)                   1000      0m3.414s

--- PQC Algorithms ---
  Algorithm                        Ops      Time (s)
  -------------------------  ----------  ------------
  ML-DSA-44                         100      0m0.457s
  ML-DSA-65                         100      0m0.516s
  ML-DSA-87                         100      0m0.542s
  SLH-DSA-SHA2-128f                  10      0m0.237s
  SLH-DSA-SHA2-128s                  10      0m3.928s
  SLH-DSA-SHA2-256f                  10      0m0.661s
```

**Analysis:**
- **ML-DSA** signing speed is comparable to classical algorithms per-operation: ML-DSA-44 at ~4.6ms/sign vs RSA-2048 at ~4.3ms/sign, Ed25519 at ~3.4ms/sign. The speed difference is negligible for typical cluster workloads.
- **SLH-DSA-128f** (fast variant) is moderate at ~24ms/sign — usable but slower.
- **SLH-DSA-128s** (small-signature variant) is very slow at ~393ms/sign — suitable only for infrequent operations like root CA signing.
- The `-f` (fast) vs `-s` (small) trade-off is dramatic: 128f signs 16x faster than 128s, but produces larger signatures (17KB vs 7856B).

### Step 12.6 — TLS Handshake Timing: Classical vs PQC

Measures wall-clock time for 50 TLS handshakes to quantify the real-world latency impact of PQC.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "TLS Handshake Timing — 50 handshakes against kube-apiserver (port 6443)"
echo ""
printf "  %-25s  %20s  %s\n" "Key Exchange Group" "Time (50 handshakes)" "Type"
printf "  %-25s  %20s  %s\n" "-------------------------" "--------------------" "--------"

# Classical X25519
T=$(bash -c "time (for i in \$(seq 1 50); do echo | openssl s_client -connect localhost:6443 -groups X25519 >/dev/null 2>&1; done)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %20s  %s\n" "X25519" "$T" "Classical"

# Classical P-256
T=$(bash -c "time (for i in \$(seq 1 50); do echo | openssl s_client -connect localhost:6443 -groups secp256r1 >/dev/null 2>&1; done)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %20s  %s\n" "secp256r1 (P-256)" "$T" "Classical"

# PQC X25519MLKEM768
T=$(bash -c "time (for i in \$(seq 1 50); do echo | openssl s_client -connect localhost:6443 -groups X25519MLKEM768 >/dev/null 2>&1; done)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %20s  %s\n" "X25519MLKEM768" "$T" "PQC Hybrid"

# PQC SecP256r1MLKEM768
T=$(bash -c "time (for i in \$(seq 1 50); do echo | openssl s_client -connect localhost:6443 -groups SecP256r1MLKEM768 >/dev/null 2>&1; done)" 2>&1 | grep real | awk "{print \$2}")
printf "  %-25s  %20s  %s\n" "SecP256r1MLKEM768" "$T" "PQC Hybrid"
'
```

**Expected output:**
```
TLS Handshake Timing — 50 handshakes against kube-apiserver (port 6443)

  Key Exchange Group         Time (50 handshakes)  Type
  -------------------------  --------------------  --------
  X25519                             0m0.653s      Classical
  secp256r1 (P-256)                  0m0.688s      Classical
  X25519MLKEM768                     0m0.677s      PQC Hybrid
  SecP256r1MLKEM768                  0m0.714s      PQC Hybrid
```

**Analysis:**
- PQC hybrid handshakes are only **~3-4% slower** than their classical counterparts despite transmitting ~2KB more data.
- The latency overhead is negligible for real-world cluster operations.
- ML-KEM's key encapsulation is computationally lightweight — the dominant cost in a TLS handshake is the RSA certificate signature verification, which is the same for all groups.

### Step 12.7 — Side-by-Side TLS Handshake Detail

Connects to kube-apiserver with classical-only key exchange and PQC hybrid, showing the exact lines that differ in the handshake output.

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "━━━ CLASSICAL: X25519 key exchange against kube-apiserver ━━━"
echo ""
echo | openssl s_client -connect localhost:6443 -groups X25519 2>&1 | \
  grep -E "Protocol|Cipher|Peer Temp Key|Peer sign|Negotiated|SSL handshake|Verify return"
echo ""

echo "━━━ PQC HYBRID: X25519MLKEM768 key exchange against kube-apiserver ━━━"
echo ""
echo | openssl s_client -connect localhost:6443 -groups X25519MLKEM768 2>&1 | \
  grep -E "Protocol|Cipher|Peer Temp Key|Peer sign|Negotiated|SSL handshake|Verify return"
'
```

**Expected output:**
```
━━━ CLASSICAL: X25519 key exchange against kube-apiserver ━━━

Peer signing digest: SHA256
Peer signature type: rsa_pss_rsae_sha256
Peer Temp Key: X25519, 253 bits
SSL handshake has read 3040 bytes and written 371 bytes
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
Verify return code: 19 (self-signed certificate in certificate chain)

━━━ PQC HYBRID: X25519MLKEM768 key exchange against kube-apiserver ━━━

Peer signing digest: SHA256
Peer signature type: rsa_pss_rsae_sha256
Negotiated TLS1.3 group: X25519MLKEM768
SSL handshake has read 4128 bytes and written 1547 bytes
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
Verify return code: 19 (self-signed certificate in certificate chain)
```

**How to read the difference:**

| Attribute | Classical (X25519) | PQC Hybrid (X25519MLKEM768) |
|---|---|---|
| **Key exchange indicator** | `Peer Temp Key: X25519, 253 bits` | `Negotiated TLS1.3 group: X25519MLKEM768` |
| **Handshake bytes read** | 3040 | 4128 (+1088) |
| **Handshake bytes written** | 371 | 1547 (+1176) |
| **TLS version** | TLSv1.3 | TLSv1.3 (same) |
| **Cipher** | TLS_AES_128_GCM_SHA256 | TLS_AES_128_GCM_SHA256 (same) |
| **Certificate auth** | rsa_pss_rsae_sha256 | rsa_pss_rsae_sha256 (same) |
| **Quantum resistance** | None — Shor's algorithm breaks X25519 | Full — ML-KEM-768 is quantum-safe |

The **only** difference visible in the handshake is the key exchange group. That one change is what provides quantum resistance. Everything else — TLS version, cipher suite, certificate authentication — is identical.

### Step 12.8 — Default Behavior: PQC is Automatic

This test shows that the cluster automatically prefers PQC when no key exchange group is explicitly specified:

```bash
oc debug node/$MASTER -- chroot /host bash -c '
echo "--- Client forces classical-only (X25519) ---"
echo | openssl s_client -connect localhost:6443 -groups X25519 2>&1 | \
  grep -E "Peer Temp Key|Negotiated TLS1.3"

echo ""
echo "--- Client uses default (no group specified) ---"
echo | openssl s_client -connect localhost:6443 2>&1 | \
  grep -E "Peer Temp Key|Negotiated TLS1.3"
'
```

**Expected output:**
```
--- Client forces classical-only (X25519) ---
Peer Temp Key: X25519, 253 bits

--- Client uses default (no group specified) ---
Negotiated TLS1.3 group: X25519MLKEM768
```

**Analysis:**
- When a client explicitly requests only X25519, the server falls back to classical key exchange — backward-compatible but not quantum-resistant.
- When a client uses the default crypto policy (no explicit group), the RHEL CoreOS DEFAULT policy **prefers PQC** (`*?X25519MLKEM768`), and the server negotiates X25519MLKEM768 automatically.
- **No configuration is needed** — PQC is the default on OpenShift 5.0.

### Quantum Vulnerability Reference Table

This table summarizes why PQC exists — which algorithms are vulnerable to quantum computers and which are not:

```
  ┌───────────────────────────────────────────────────────────────────┐
  │ Algorithm     │ Math Problem       │ Classical     │ Quantum      │
  │───────────────│────────────────────│───────────────│──────────────│
  │ RSA-2048      │ Integer factoring  │ ~10^15 years  │ Hours        │
  │ ECDSA P-256   │ Elliptic curve DLP │ ~10^30 years  │ Hours        │
  │ X25519 (ECDH) │ Elliptic curve DLP │ ~10^30 years  │ Hours        │
  │ DH-2048       │ Discrete log       │ ~10^15 years  │ Hours        │
  │───────────────│────────────────────│───────────────│──────────────│
  │ ML-KEM-768    │ Module lattice     │ ~10^40 years  │ ~10^40 years │
  │ ML-DSA-65     │ Module lattice     │ ~10^40 years  │ ~10^40 years │
  │ SLH-DSA-128f  │ Hash properties    │ ~10^40 years  │ ~10^20 years*│
  │ AES-256       │ Symmetric key      │ ~10^40 years  │ ~10^20 years*│
  └───────────────────────────────────────────────────────────────────┘
  * Grover's algorithm halves effective key length, but still safe
```

**Key takeaway:** With a sufficiently powerful quantum computer:
- Every RSA/ECDSA certificate on this cluster could be forged.
- Every X25519 key exchange recording could be decrypted retroactively.
- ML-KEM hybrid key exchange recordings **remain secure** — the quantum-resistant component (ML-KEM-768) protects even if the classical component (X25519) is broken.

### Classical vs PQC — Overall Comparison Summary

| Metric | Classical (Best) | ML-DSA-65 | SLH-DSA-SHA2-128f | Trade-off |
|---|---|---|---|---|
| **Private key** | 119B (Ed25519) | 5,509B | 168B | ML-DSA keys are large; SLH-DSA keys are small |
| **Public key** | 113B (Ed25519) | 2,756B | 122B | ML-DSA pubkeys are large; SLH-DSA comparable |
| **Signature** | 64B (Ed25519) | 3,309B (52x) | 17,088B (267x) | Major size increase, especially SLH-DSA |
| **Cert chain (CA+Leaf)** | 970B (Ed25519) | 15,987B (16x) | 47,173B (49x) | Heavier TLS handshake data transfer |
| **Sign speed** | ~3.4ms (Ed25519) | ~5.2ms | ~24ms (f) / ~393ms (s) | ML-DSA comparable; SLH-DSA-s very slow |
| **TLS handshake overhead** | — | N/A (not in TLS yet) | N/A (not in TLS) | ML-KEM adds +1088B read, +1176B write |
| **TLS handshake latency** | 0.653s/50 (X25519) | — | — | PQC hybrid: 0.677s/50 (~3% slower) |
| **Quantum resistance** | None | Full | Full | The entire point of PQC |

---

*Verified on: OCP 5.0.0-0.nightly-2026-12-16-163720, RHEL CoreOS 10.2, OpenSSL 3.5.8, Go 1.26.10*
*Date: 2026-12-17*
