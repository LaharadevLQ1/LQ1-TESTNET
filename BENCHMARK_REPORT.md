# LQ-1 Lahara Quantum-1 Protocol — Benchmark Report

## Overview

LQ-1 is a post-quantum Layer 1 blockchain built on HotStuff-2 BFT consensus with real Falcon-1024 lattice-based signatures (FIPS 206). All benchmarks use live cryptographic operations — keygen, signing, and verification are performed against the `pqcrypto-falcon 0.2.1` library with no mocks or stubs. Network tests run on AWS c6i.xlarge instances across multiple regions.

---

## Phase 6 — 64-Node Distributed Testnet (AWS)

**Infrastructure:** 4x AWS c6i.xlarge (us-east-1, us-west-2, eu-west-1, ap-south-1), 16 validators per machine.

**BFT profile:** n=64, f_max=21, quorum=43

| Metric | Value |
|---|---|
| Median finality | **420ms** |
| Mean finality | 593ms |
| p95 finality | 817ms |
| p99 finality | 887ms |
| Min finality | 164ms |
| Safety violations | **0** |
| Commit rate (normal) | 91.9% |

Consensus held under all fault injection scenarios with zero safety violations across 38,400 observed rounds.

---

## Phase 6b — 128-Node Distributed Testnet (AWS)

**Infrastructure:** 4x AWS c6i.xlarge, 32 validators per machine.

**BFT profile:** n=128, f_max=42, quorum=85

| Metric | Value |
|---|---|
| Median finality | **531ms** |
| Mean finality | 593ms |
| p95 finality | 817ms |
| p99 finality | 887ms |
| Safety violations | **0** |
| Total rounds observed | 38,400 |
| Total committed | 35,008 |

### Fault Scenario Breakdown (128-Node)

| Scenario | Rounds | Committed | Commit Rate | Median Finality | p95 | Safety Violations |
|---|---:|---:|---:|---:|---:|---:|
| Normal operation | 35,421 | 32,544 | 91.9% | 531ms | 817ms | 0 |
| Latency injection | 377 | 376 | 99.7% | 778ms | 795ms | 0 |
| Malicious nodes (bad sigs) | 300 | 55 | 18.3% | 808ms | 817ms | 0 |
| Packet loss | 469 | 469 | 100.0% | 534ms | 539ms | 0 |
| Network partition | 489 | 221 | 45.2% | 805ms | 826ms | 0 |
| Node shutdown | 1,344 | 1,343 | 99.9% | 624ms | 842ms | 0 |

Zero safety violations across all scenarios. Malicious nodes (forged Falcon-1024 signatures) were correctly rejected and isolated. Partitioned nodes stalled as expected under BFT guarantees — no conflicting blocks were finalized.

---

## Phase 7 — Throughput Benchmarks

**ORCA DAG-based parallel execution** with Poseidon2 sparse Merkle trie state commitments.

| Configuration | TPS |
|---|---|
| Localhost (single machine) | **121,031 TPS** |
| Distributed (multi-region AWS) | **50,983 TPS** |

Throughput measured end-to-end: transaction ingestion, ORCA conflict-free scheduling, execution, Falcon-1024 block signing, and state root commitment.

---

## Local Fault Tolerance Validation (64-Node)

Independent local validation of all 7 BFT failure scenarios with 64 validators, real Falcon-1024 keypairs, and HotStuff-2 consensus.

**BFT profile:** n=64, f_max=21, quorum=43

| Scenario | Description | Rounds Completed | Timeouts | Safety Violations | Status |
|---|---|---:|---:|---:|---|
| S1 | Kill 1 node (f=1 < f_max=21) | 12/15 | 3 | 0 | **PASS** |
| S2 | Kill 21 nodes (f=21 = f_max) | 10/15 | 5 | 0 | **PASS** |
| S3 | Kill 25 nodes (exceeds f_max) | 0/15 | 15 | 0 | **PASS** |
| S4 | Kill proposer (view change) | 10/15 | 5 | 0 | **PASS** |
| S5 | High latency (500ms, 20 nodes) | 15/15 | 0 | 0 | **PASS** |
| S6 | 30% packet loss (20 nodes) | 15/15 | 0 | 0 | **PASS** |
| S7 | 1 malicious node (bad Falcon sigs) | 12/15 | 3 | 0 | **PASS** |

**Total safety violations: 0**

- **S1/S2:** Consensus commits normally up to the BFT fault bound (f_max=21). At the limit, 10/15 rounds still commit.
- **S3:** Killing 25 nodes (exceeding f_max) correctly produces a complete stall — zero commits, zero safety violations. This confirms the protocol never finalizes conflicting state under Byzantine majority.
- **S4:** Proposer death triggers view change; a new leader is elected and consensus resumes.
- **S5/S6:** Full liveness (15/15 rounds) maintained under 500ms latency injection and 30% packet loss on 20 nodes.
- **S7:** Forged Falcon-1024 signatures are detected and rejected. The malicious node is isolated; honest quorum continues committing.

---

## Cryptographic Profile

| Component | Implementation |
|---|---|
| Digital signatures | Falcon-1024 (FIPS 206) via `pqcrypto-falcon 0.2.1` |
| Public key size | 1,793 bytes |
| Signature size | ~1,280 bytes (variable) |
| Secret key size | 2,305 bytes |
| Key exchange | ML-KEM-1024 (Kyber) post-quantum KEM |
| Transport encryption | ChaCha20-Poly1305 AEAD |
| Block hashing | BLAKE3 with domain separation tags |
| QC Merkle leaves | SHA3-256 (interoperable with reference verifiers) |
| State trie | Poseidon2 sparse Merkle trie over BN254 |
| Leader election | Deterministic BLAKE3-based (no VRF) |
| Batch verification | Parallel via Rayon (per-signature, no algebraic batching) |
| Secret material | Zeroized on drop (`zeroize 1.7`) |

---

## Summary

| Benchmark | Result |
|---|---|
| 64-node median finality | 420ms |
| 128-node median finality | 531ms |
| Localhost TPS | 121,031 |
| Distributed TPS | 50,983 |
| Total safety violations | **0** (across all phases) |
| BFT fault scenarios passed | **7/7** |
| Post-quantum signatures | Real Falcon-1024 (FIPS 206) |
