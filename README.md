# LQ-1 Lahara Quantum-1 Protocol

Post-quantum Layer 1 blockchain built on **HotStuff-2 BFT consensus** with **real Falcon-1024 lattice-based signatures** (FIPS 206). All cryptographic operations — keygen, signing, verification — use the `pqcrypto-falcon 0.2.1` library with no mocks or stubs.

## Architecture

- **Consensus:** HotStuff-2 BFT with deterministic BLAKE3-based leader election
- **Signatures:** Falcon-1024 (1,793-byte public key, ~1,280-byte signatures, zeroized secret material)
- **Key Exchange:** ML-KEM-1024 (Kyber) post-quantum KEM
- **Transport:** ChaCha20-Poly1305 AEAD over authenticated TCP channels
- **Execution:** ORCA DAG-based parallel transaction scheduler with O(n) conflict detection
- **State:** Poseidon2 sparse Merkle trie over BN254 with sled persistence

## Testnet Results

### Phase 6 — 64-Node Distributed Testnet (AWS)

4x AWS c6i.xlarge across us-east-1, us-west-2, eu-west-1, ap-south-1.

| Metric | Value |
|---|---|
| Median finality | **420ms** |
| Safety violations | **0** |
| BFT profile | n=64, f_max=21, quorum=43 |

### Phase 6b — 128-Node Distributed Testnet (AWS)

4x AWS c6i.xlarge, 32 validators per machine.

| Metric | Value |
|---|---|
| Median finality | **531ms** |
| Safety violations | **0** |
| BFT profile | n=128, f_max=42, quorum=85 |
| Rounds observed | 38,400 |

Zero safety violations across all fault injection scenarios: latency injection, malicious nodes, packet loss, network partition, and node shutdown.

### Phase 7 — Throughput

| Configuration | TPS |
|---|---|
| Localhost (single machine) | **121,031** |
| Distributed (multi-region AWS) | **50,983** |

### Fault Tolerance Validation (64-Node, 7 Scenarios)

| Scenario | Rounds | Safety Violations | Status |
|---|---|---|---|
| S1: Kill 1 node | 12/15 | 0 | PASS |
| S2: Kill 21 nodes (BFT limit) | 10/15 | 0 | PASS |
| S3: Kill 25 nodes (exceeds f) | 0/15 (correct stall) | 0 | PASS |
| S4: Kill proposer (view change) | 10/15 | 0 | PASS |
| S5: 500ms latency on 20 nodes | 15/15 | 0 | PASS |
| S6: 30% packet loss on 20 nodes | 15/15 | 0 | PASS |
| S7: Malicious Falcon signatures | 12/15 | 0 | PASS |

Full details: **[BENCHMARK_REPORT.md](BENCHMARK_REPORT.md)**

## Requirements

- Rust 1.75 or later
- Windows, Linux, or macOS

## Build and Run

```bash
cargo build --release
cargo run --release
```

## License

Lahara Protocol Foundation
