# A and D · Directory response batches, cache freshness, and syscall availability

**Hypotheses:** Larger buffers affect response size on FUSE. Directory mtime can screen stale previews. Android permits `io_uring_setup` from Termux.

**Change:** Record each raw `getdents64` return size for synthetic fixtures. Validate identical filename counts and checksums across seven buffers. Separately observe directory device, inode and modification time immediately before and after ten create, rename, child rewrite and remove operations. Check `io_uring_setup` in a disposable child process.

| Volume | Entries | 4 KiB calls | 64 KiB calls | 1 MiB calls | Observed pattern |
|---|---:|---:|---:|---:|---|
| Shared FUSE | 1,000 | 45 | 45 | 45 | 43 full batches carried 23 names and 920 bytes each |
| Shared FUSE | 10,000 | 436 | 436 | 436 | 434 full batches carried 23 names and 920–936 bytes each |
| Private f2fs | 1,000 | 11 | 2 | 2 | 64 KiB returned 1,000 names in one nonempty batch |

One diagnostic pass per buffer and fixture, separate from whole-process timing. Every call count includes the final EOF. The observed FUSE returns were far below the requested buffer capacity. The device-side batching mechanism remains an implementation hypothesis.

| Directory mtime changed | Shared | Private |
|---|---:|---:|
| Create | 10/10 | 0/10 |
| Rename | 9/10 | 0/10 |
| Child content rewrite | 0/10 | 0/10 |
| Remove | 5/10 | 1/10 |

**Verdict:** A larger user buffer did not change these FUSE batch boundaries. An unchanged directory mtime can miss immediate mutations on both mounts. Use it as a preview heuristic and still revalidate live names. The isolated `io_uring_setup` check exited with SIGSYS on both mount conditions. Availability is a property of this Termux execution environment and does not establish behavior under another Android app identity.

**Next bottleneck:** Measure the round-trip cost per shared-storage response and compare bounded statx workloads before changing the reader. A lower-syscall private reader is a different optimization problem.

[Raw data](2026-12-13-a-d-storage-abi.json)
