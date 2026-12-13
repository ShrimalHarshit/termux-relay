# Same-session terminal competition on Android shared storage

**Hypothesis:** A disk- or memory-backed first window can show a filename sooner than existing terminal explorers.

**Change:** Interleave Strataview raw disk, Strataview std memory, nnn 5.2 and Yazi 26.5.6 on each shared synthetic fixture. One warm-up and ten timed runs per variant. Each run showed a matching synthetic filename and exited cleanly. Strataview also reported the expected complete live count. Competitor measurements cover first-row presentation only.

Xiaomi 17, Android 17. Warm FUSE fixture, fresh process launch, 96×26 PTY. Battery was unplugged and 46% at 33.1 °C before and after both jobs.

| Entries | Variant | First PTY row min / median / max ms | Full live viewport median ms |
|---:|---|---:|---:|
| 1000 | raw-disk | 20.77 / 32.80 / 46.84 | 33.05 |
| 1000 | std-memory | 22.32 / 30.14 / 34.49 | 69.85 |
| 1000 | nnn | 101.12 / 110.21 / 121.65 | — |
| 1000 | yazi | 2226.62 / 2265.53 / 2279.52 | — |
| 10000 | raw-disk | 38.20 / 43.93 / 49.84 | 44.03 |
| 10000 | std-memory | 32.76 / 36.74 / 46.17 | 69.88 |
| 10000 | nnn | 625.42 / 845.07 / 1060.89 | — |
| 10000 | yazi | 2730.52 / 3146.92 / 3289.68 | — |

**Verdict:** Both Strataview configurations led on first-row time at both tested sizes. Their first-row results tied each other under the 20% rule. At 10k entries the raw disk variant filled the live viewport at 44.03 ms median, compared with 69.88 ms for the 16-row memory window. Different apps may do different sorting and initialization work before first paint. These measurements compare these terminal versions and workloads.

**Next bottleneck:** The memory variant shows an incomplete viewport for longer. Compare memory windows of 20, 24 and 32 rows before choosing a replacement for raw disk.

[Raw data](2026-12-13-viewport-competitors-shared.json)
