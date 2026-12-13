# C · Android shared-storage idle behavior

**Hypothesis:** Blocking idle input eliminates timer polling while preserving interactive performance.

**Change:** Same binary, source, window and 1,000-entry FUSE fixture. Toggle idle blocking and measure `/proc` counters for 10 seconds after the terminal paints and finishes the listing. Ten matched interleaved samples plus warm-up. All validated.

Min / median / max for counters. One kernel tick is 10 ms at the recorded 100 Hz.

| Idle strategy | User CPU ticks | System CPU ticks | Total CPU ticks | Voluntary switches | Full viewport median ms |
|---|---:|---:|---:|---:|---:|
| std-memory | 0.00 / 1.00 / 1.00 | 1.00 / 2.00 / 3.00 | 2.00 / 3.00 / 4.00 | 802.00 / 808.00 / 820.00 | 61.84 |
| std-idle-blocking | 0.00 / 0.00 / 0.00 | 0.00 / 0.00 / 0.00 | 0.00 / 0.00 / 0.00 | 0.00 / 0.00 / 0.00 | 57.10 |

**Verdict:** Blocking wins on polling cost. The full live viewport tied within 20%. Voluntary switches are a proxy for polling activity. The kernel tick clock does not resolve sub-tick CPU use.

**Battery:** Unplugged and discharging. The Termux API reported 47% and 31.0 °C before and after. Android did not expose a readable charge counter to this Termux session, so charge consumption remains unmeasured.

**Next bottleneck:** Measure active-scroll and background Android scheduler behavior and use a readable charge counter on longer unplugged trials.

[Raw data](2026-12-13-c-idle-shared.json)
