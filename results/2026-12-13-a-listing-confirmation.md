# A · Listing

**Hypothesis:** Reader method and buffer capacity affect FUSE enumeration.

**Change:** Compare readers with identical validated filename checksums. Shared fixture has 10,000 names. Private control has 1,000.

| Volume | Variant | Min / median / max (ms) |
|---|---|---:|
| shared | std | 156.09 / 365.12 / 531.80 |
| shared | readdir | 100.79 / 306.18 / 530.91 |
| shared | raw-64 | 98.77 / 342.84 / 577.32 |
| shared | raw-128 | 94.77 / 392.93 / 517.16 |
| private | std | 5.78 / 10.32 / 13.44 |
| private | readdir | 8.48 / 11.20 / 12.98 |
| private | raw-64 | 9.17 / 11.89 / 12.92 |
| private | raw-128 | 9.37 / 10.95 / 13.55 |

**Verdict:** On shared storage, all tested alternatives tied the raw 64 KiB control under the 20% threshold. Libc readdir had the lowest median. In the separate 1,000-name trace, all seven raw buffer sizes made 45 getdents64 calls. A FUSE response-size limit is still a hypothesis.

**Next bottleneck:** Separate syscall response size, daemon wait, and metadata access.

Xiaomi 17 · Android 17 · warm cache · 10 timed trials plus warm-up · zero failed runs. These earlier reports lack a usable numeric battery temperature. Aggregation was checked against raw samples.

[Raw data](2026-12-13-a-listing-confirmation.json)
