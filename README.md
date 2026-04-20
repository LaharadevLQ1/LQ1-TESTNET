<div align="center">

# LQ-1 Lahara Quantum-1 Protocol

**Post-quantum Layer 1 blockchain — quantum-resistant from block zero.**

[![Post-Quantum](https://img.shields.io/badge/Post--Quantum-NIST%20FIPS%20206-blueviolet?style=for-the-badge)](https://csrc.nist.gov/pubs/fips/206/ipd)
[![Falcon-1024](https://img.shields.io/badge/Signatures-Falcon--1024-blue?style=for-the-badge)]()
[![HotStuff-2 BFT](https://img.shields.io/badge/Consensus-HotStuff--2%20BFT-orange?style=for-the-badge)]()
[![AWS Tested](https://img.shields.io/badge/AWS-4%20Region%20Testnet-FF9900?style=for-the-badge&logo=amazonaws)]()
[![Rust](https://img.shields.io/badge/Built%20with-Rust-000000?style=for-the-badge&logo=rust)]()
[![Safety](https://img.shields.io/badge/Safety%20Violations-0-brightgreen?style=for-the-badge)]()

---

### 🔬 Verified Testnet Performance

<table>
<tr>
<td align="center"><h3>420ms</h3><sub>Median Finality<br/>64-Node Testnet</sub></td>
<td align="center"><h3>121,031</h3><sub>TPS Localhost<br/>End-to-End</sub></td>
<td align="center"><h3>50,983</h3><sub>TPS Distributed<br/>Multi-Region AWS</sub></td>
<td align="center"><h3>0</h3><sub>Safety Violations<br/>All Scenarios</sub></td>
</tr>
</table>

---

</div>

## 🏗️ Architecture

| Layer | Implementation |
|---|---|
| **Digital Signatures** | Falcon-1024 (FIPS 206) — 1,793-byte public keys, ~1,280-byte signatures |
| **Consensus** | HotStuff-2 BFT — deterministic BLAKE3 leader election, 3-phase commit |
| **Execution** | ORCA — DAG-based parallel transaction scheduler, O(n) conflict detection |
| **Key Exchange** | ML-KEM-1024 (FIPS 203) — post-quantum authenticated key encapsulation |
| **Transport** | ChaCha20-Poly1305 AEAD over Falcon-authenticated TCP channels |
| **State** | Poseidon2 sparse Merkle trie over BN254 with sled persistence |

All cryptographic operations use `pqcrypto-falcon 0.2.1` — real lattice-based keygen, signing, and verification. No mocks, no stubs.

---

## 🌐 Phase 6 — 64-Node Distributed Testnet

> **☁️ Verified on AWS**
>
> 4x c6i.xlarge instances across **us-east-1**, **us-west-2**, **eu-west-1**, **ap-south-1**.
> Real Falcon-1024 key generation, signing, and verification on every consensus round.

| Metric | Value |
|---|---|
| Validators | **64** |
| Median finality | **420ms** |
| Byzantine fault tolerance | **f ≤ 21** (quorum = 43) |
| Safety violations | **0** |
| Fault scenarios passed | **7 / 7** |

---

## ⚡ Phase 7 — Throughput

End-to-end measurement: transaction ingestion → ORCA scheduling → execution → Falcon-1024 block signing → Poseidon2 state root commitment.

| Configuration | Transactions Per Second |
|---|---|
| Localhost (single machine) | **121,031 TPS** |
| Distributed (multi-region AWS) | **50,983 TPS** |

---

## 🛡️ Fault Tolerance Validation

64 validators, real Falcon-1024 keypairs, HotStuff-2 BFT consensus.
**BFT profile:** n=64, f_max=21, quorum=43.

| Scenario | Description | Rounds | Safety | Result |
|:---:|---|:---:|:---:|:---:|
| **S1** | Kill 1 node (f=1 < f_max) | 12/15 | 0 violations | ✅ **PASS** |
| **S2** | Kill 21 nodes (at BFT limit) | 10/15 | 0 violations | ✅ **PASS** |
| **S3** | Kill 25 nodes (exceeds f_max) | 0/15 — correct stall | 0 violations | ✅ **PASS** |
| **S4** | Kill proposer (view change) | 10/15 | 0 violations | ✅ **PASS** |
| **S5** | 500ms latency on 20 nodes | 15/15 | 0 violations | ✅ **PASS** |
| **S6** | 30% packet loss on 20 nodes | 15/15 | 0 violations | ✅ **PASS** |
| **S7** | Malicious Falcon-1024 signatures | 12/15 | 0 violations | ✅ **PASS** |

> **S3** confirms provable BFT safety: killing 25/64 nodes exceeds the fault bound (f_max=21), producing a clean stall with zero commits and zero conflicting state — exactly as specified.

---

## 📊 Full Benchmark Report

Detailed per-scenario statistics, finality distributions, and methodology:

**➡️ [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md)**

---

## 🔧 Requirements

- Rust 1.75 or later
- Windows, Linux, or macOS

```bash
cargo build --release
cargo run --release
```

---

<div align="center">

**Lahara Protocol Foundation** · [lq1.org](https://lq1.org) · pavi@lq1.org

`Rust` · `Falcon-1024` · `ML-KEM-1024` · `HotStuff-2` · `ORCA` · `Poseidon2` · `BLAKE3` · `ChaCha20-Poly1305`

</div>
