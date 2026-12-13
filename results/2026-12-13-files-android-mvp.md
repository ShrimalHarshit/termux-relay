# Phase 1 · Android file manager MVP

**Status:** implemented, host-verified.

Compose windowing and the JNI handle registry connect raw paths, DocumentsContract and MediaStore. Listings wait for revisions; active transfers report progress and cancel. Raw moves use renameat2 for same-volume directory moves, with whole-tree verification before cross-volume source deletion.

Nine Rust tests passed. The host JVM smoke passed raw and provider windows, stale handles, cancellation, and the same-directory inode after move. This is host coverage, pending phone permissions and provider behavior.

SAF delegates same-tree moves to the provider. MediaStore exposes indexed files and uses raw paths for mutations. Timing and completeness at 100,000 rows remain device gates.

[JSON](2026-12-13-files-android-mvp.json)
