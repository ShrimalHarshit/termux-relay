# Phase 2 · In-app race

**Status:** implemented, phone timing pending.

The Race screen runs one warm-up and five rounds per selected backend. It measures listing, copy, deletion of the verified copy and move; restores the source outside timing; and saves JSON in test/results. Each accepted operation checks the full count, sizes, and sampled SHA-256. CPU, memory, JankStats, battery and Perfetto markers are included.

The phone verified the generated S1 corpus independently before the app install. No in-app timing has been recorded.

First-row layout time is a proxy. Use system tracing for actual rendered frame timing. MediaStore requires fixture visibility before its timing is eligible.

[JSON](2026-12-13-files-android-race.json)
