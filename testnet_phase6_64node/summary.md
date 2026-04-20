# LQ-1 Phase 6 — 64-Node BFT Testnet Results

Validators: 64  |  f_max: 21  |  quorum: 43

Scenario                                        Rounds  Timeout     Safety Avg Finality   Status
-----------------------------------------------------------------------------------------------
S1: Kill 1 node (f=1 < f_max=21)               12/15          3          0       7626ms     PASS
S2: Kill 21 nodes (f=21 = f_max) — BFT limit   10/15          5          0       7608ms     PASS
S3: Kill 25 nodes (39% — exceeds f_max=21)      0/15         15          0          N/A     PASS
S4: Kill proposer — view change                10/15          5          0       7728ms     PASS
S5: High latency (500ms on 20 nodes)           15/15          0          0       7812ms     PASS
S6: 30% packet loss (20 nodes)                 15/15          0          0       7775ms     PASS
S7: 1 malicious node (bad Falcon-1024 sigs)    12/15          3          0       7808ms     PASS

Total safety violations: 0
Overall safety: ALL PASS
