# Phase 3 · Independent Termux observer

**Status:** host-verified, staged on phone.

observer.py uses stat at a requested 2 ms cadence on the specified first and last paths. It records actual cadence, creation and expected size, and source disappearance for moves. It never enumerates a live test folder.

Host cp -a and mv tests detected the S1 endpoints. Name, size, sampled SHA-256, and move source-disappearance validation passed. The scripts are in the phone project race tools directory.

Sentinel intervals are proxies for whole-operation completion. More files may finish after the sentinels during parallel copy.

[JSON](2026-12-13-files-android-observer.json)
