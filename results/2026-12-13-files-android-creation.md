# Phase 4 · Creation-cost probe

**Status:** implemented, measurements pending.

The Android Creation probe supports five app-accessible locations, one versus ten folders, and worker counts 1/2/4/8/16. It separates open(O_CREAT), write, close and stat times, and measures battery and thermal state. Cleanup is scoped to generated scratch files.

The first sweep takes one trial per condition. Phone-side sample data is pending the user installing and opening the app.

Confirm any apparent winner with repeated interleaved trials in comparable phone states. Location differences can identify a candidate for deeper tracing of MediaProvider overhead.

[JSON](2026-12-13-files-android-creation.json)
