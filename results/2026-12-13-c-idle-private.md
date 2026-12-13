# C · Private-storage idle control

**Hypothesis:** The idle CPU improvement also holds on f2fs.

**Change:** Toggle polling and blocking with the same 1,000-entry private fixture. One warm-up and 10 interleaved trials per strategy. Record counters for 10 seconds after the full viewport and listing. Each trial validated the rendered row, listing count and clean exit.

Min / median / max. The CPU time tick is 10 ms.

| Variant | Total CPU ticks | User ticks | System ticks | Voluntary switches | Viewport ms |
|---|---:|---:|---:|---:|---:|
| std-memory | 1 / 2 / 3 | 0 / 0 / 2 | 1 / 1.5 / 2 | 817 / 819.5 / 822 | 13.99 / 21.88 / 27.66 |
| std-idle-blocking | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 11.79 / 24.22 / 28.52 |

**Battery and temperature:** {'percentage': 45, 'temperature': 34.0, 'status': 'DISCHARGING', 'plugged': 'UNPLUGGED'} → {'percentage': 45, 'temperature': 34.0, 'status': 'DISCHARGING', 'plugged': 'UNPLUGGED'}. The charge counter was unavailable.

**Verdict:** Blocking again removed periodic wakeup activity. Check CPU at finer resolution and measure actual charge separately.

[Raw data](2026-12-13-c-idle-private.json)
