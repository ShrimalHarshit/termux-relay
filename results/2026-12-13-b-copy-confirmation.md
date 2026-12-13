# B · Tiny-file copy

**Hypothesis:** Overlapping file creation and transfer lowers tiny-file copy latency.

**Change:** Compare 1, 4 and 8 workers and GNU cp 9.11 on the same synthetic 64-byte files. Shared fixture has 1,000 files. Private control has 100. The timed action uses buffered completion. Each output was validated outside timing for name, size, SHA-256, mode and mtime.

| Volume | Variant | Min / median / max (ms) |
|---|---|---:|
| shared | 1 | 3727.28 / 4491.61 / 5396.03 |
| shared | cp | 3740.53 / 4561.24 / 5604.45 |
| shared | 4 | 2641.62 / 4081.55 / 4411.49 |
| shared | 8 | 2409.62 / 3872.78 / 4557.67 |
| private | 1 | 10.91 / 13.48 / 19.08 |
| private | cp | 11.01 / 20.48 / 27.07 |
| private | 4 | 6.53 / 10.54 / 14.90 |
| private | 8 | 7.68 / 12.13 / 16.00 |

**Verdict:** Eight workers had the lowest shared median, 13.8% below serial and 15.1% below cp. Both are ties at the 20% threshold. The small private control favored four workers over serial by 21.8%. Different fixture sizes preclude a cross-volume speed ratio.

**Next bottleneck:** Measure destination creation and metadata calls separately from data transfer.

Xiaomi 17 · Android 17 · warm cache · 10 timed trials plus warm-up · zero failed runs. These earlier reports lack a usable numeric battery temperature. Aggregation was checked against raw samples.

[Raw data](2026-12-13-b-copy-confirmation.json)
