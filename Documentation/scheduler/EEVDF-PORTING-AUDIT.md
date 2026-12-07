# EEVDF backport status — SM-A920F / SDM660 / Linux 4.19

Target branch: `eevdf-backport-4.19`  
Base branch: `lineage-23.2`  
Target defconfig: `vendor/sdm660-perf_defconfig`

## Scope

This is an in-place EEVDF core backport to the existing Linux 4.19 scheduler. It does not upgrade the kernel version or replace the Samsung WALT implementation.

The Perf Neon builder remains separate. Its isolated `a9y18qlte:eevdf-test` profile uses this branch and retains the already-tested BakaSU/SUSFS and AnyKernel3 packaging path.

## Implemented in the current branch

- Added `deadline`, `min_deadline`, `vlag`, and `slice` state to `struct sched_entity`.
- Added weighted average virtual-runtime state to `struct cfs_rq`, including initialization.
- Added fork-time initialization for the new task entity fields in `__sched_fork()`.
- Added average-vruntime accounting, eligibility calculation, and lag-preserving placement.
- Replaced the vruntime-only CFS RB-tree picker with an augmented min-deadline tree and EEVDF eligible-earliest-deadline selection.
- Connected deadline renewal to runtime accounting, and integrated lag handling with enqueue, dequeue, and reweight paths.
- Changed wakeup preemption to compare EEVDF eligibility and virtual deadlines.
- Retained WALT load-accounting paths and its high-priority wakeup placement bias.

## Deliberate scope limits

This is the initial EEVDF core, not a feature-complete copy of Linux 6.6. The current port uses the existing 4.19 `sysctl_sched_min_granularity` as a fixed request slice, giving lighter entities proportionally larger virtual deadlines. It does not yet include all later upstream features such as delayed dequeue, RUN_TO_PARITY, custom per-task slices, or the newer EEVDF sysctl interface.

These omissions must not be described as implemented.

## Build and validation

- Initial Perf Neon CI run: [47831426986](https://github.com/aliiii73/perf_neon-builder/actions/runs/47831426986) — failed on a C89 declaration-order warning in `place_entity()`. The source was corrected.
- Follow-up build run: [47832593620](https://github.com/aliiii73/perf_neon-builder/actions/runs/47832593620) — latest run; result must be checked before claiming compile success.
- Static source edits are committed, but compilation is not considered successful until the follow-up CI completes.
- No scheduler runtime stress test or device boot test has been performed.

## Required next validation

1. Confirm the full kernel compile using `vendor/sdm660-perf_defconfig`.
2. Review all compiler warnings and ensure the AnyKernel3 artifact is produced.
3. Audit lag accounting across group scheduling, CFS throttling, migration, task exit, and policy changes.
4. Run scheduler-focused runtime tests before considering a device boot test.

A successful compile or package is not proof of scheduler correctness, stable device boot, or improved gaming performance.
