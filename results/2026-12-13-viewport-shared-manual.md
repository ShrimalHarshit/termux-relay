# Manual shared viewport pilot

**Hypothesis:** Memory and saved-preview variants improve opening a shared folder.

**Change:** Measure what reaches the terminal on a warm 1,000-entry synthetic fixture. One warm-up and three timed runs per variant. All validated.

| Strategy | First row min / median / max (ms) | Full live viewport median (ms) | Complete frame median (ms) |
|---|---:|---:|---:|
| raw-disk | 19.01 / 24.27 / 24.43 | 24.39 | 61.77 |
| std-disk | 17.90 / 24.25 / 27.05 | 24.41 | 62.00 |
| raw-memory | 16.17 / 17.23 / 19.53 | 34.56 | 55.76 |
| std-memory | 17.57 / 17.65 / 18.53 | 37.19 | 57.54 |
| std-cached | 16.21 / 19.18 / 20.55 | 40.04 | 60.01 |
| std-idle-blocking | 16.31 / 20.75 / 21.01 | 41.48 | 66.23 |

**Verdict:** Raw-memory painted the first row sooner, then delivered the full viewport later. Selecting solely by time to first row would favor a visibly incomplete window. This remains a pilot under the 10-run rule.

**Next bottleneck:** Test first-window sizes 20, 24 and 32, which can cover the full 20-row viewport immediately.

[Raw data](2026-12-13-viewport-shared-manual.json)
