# EEVDF backport audit — SM-A920F / SDM660 / Linux 4.19

Target kernel branch: `eevdf-completion-wip`
Perf Neon base branch: `perf-neon-verified`
Target defconfig: `vendor/sdm660-perf_defconfig`
Audited source revision: `10b715c56c370f76e5bcc97816e51ffb1e83e999`

## Architecture

This is an in-place EEVDF replacement of fair-class entity selection inside the existing Linux 4.19 scheduler. It is not a new scheduling class and does not remove CFS runqueue, group scheduling, PELT, WALT, schedtune, EAS, or load-balancing infrastructure. Keeping those 4.19 integration layers is intentional.

## Features confirmed in the current source

- EEVDF entity state: `deadline`, `min_deadline`, `vlag`, `vprot`, `slice`, and `custom_slice`.
- Weighted average virtual time: `avg_vruntime` and `avg_load`, including entity add/subtract and runtime advancement.
- Eligibility calculation and bounded lag tracking.
- Lag-aware placement on enqueue/wakeup/migration paths.
- Augmented RB-tree selection using subtree minimum-deadline metadata.
- `pick_eevdf()` / `__pick_eevdf()` selection of eligible entities by earliest virtual deadline.
- Runtime deadline renewal and EEVDF-aware wakeup preemption.
- `RUN_TO_PARITY`, `PREEMPT_SHORT`, and slice-protection state.
- Per-task custom request slices through `sched_attr.sched_runtime`; accepted values are clamped to 0.1–100 ms in the current `sched_setattr` path.
- Delayed dequeue, delayed-entity retirement, and delayed wake/requeue path.
- WALT early-detection cleanup on sleep and delayed-dequeue accounting adjustments.
- Core dequeue guards to avoid double PSI, sched_info, and uclamp accounting when a delayed entity is finally retired.

## Important implementation boundaries

- EEVDF owns fair-entity selection; the existing CFS/4.19 infrastructure remains the integration substrate.
- The current implementation is a custom 4.19 backport, not a byte-for-byte import of current upstream EEVDF.
- `DELAY_DEQUEUE` and `DELAY_ZERO` are enabled by default in `kernel/sched/features.h`.
- The current base request is driven by `sysctl_sched_base_slice`; custom per-task values are carried in `sched_entity.slice`.
- A source-level presence check is not proof that each path is race-free or correct under all group-throttle/migration combinations.

## Build evidence and boot regression

- EEVDF-only CI run [48424475305](https://github.com/aliiii73/perf_neon-builder/actions/runs/48424475305) completed successfully and uploaded artifact `a9y18qlte-eevdf-test`.
- EEVDF-only CI run [48505122963](https://github.com/aliiii73/perf_neon-builder/actions/runs/48505122963) also completed successfully and uploaded an artifact. The user subsequently reported that this EEVDF-only image did not boot on the device.
- EEVDF+MGLRU CI run [48431241858](https://github.com/aliiii73/perf_neon-builder/actions/runs/48431241858) compiled successfully, but the user reported a Samsung-logo hang after flashing it.
- The two inspected EEVDF-only artifacts have byte-identical `final.config` files (SHA-256 `1ccb7b10342024e5803a6862ee84ebef11a139b66183dd7a47cca7dbe40a2061`). The source branch and EEVDF build config are the same in the recorded builder configuration; the packaged `Image.gz-dtb` hashes differ, so the images are not byte-identical.
- The builder's image-vs-boot-tested-baseline comparison step was skipped in these runs. Therefore CI success does not establish image identity with a known bootable kernel.
- No pstore/ramoops panic log or recovery-captured kernel log has been attached to these failures. The exact boot failure cause is therefore **undetermined**. It is not valid to attribute it solely to MGLRU, solely to EEVDF, or to the AnyKernel package without additional evidence.

## Static audit findings requiring targeted validation

1. Delayed-dequeue lifecycle: verify sleep, wake-before-retirement, retirement-on-selection, task exit, and repeated dequeue transitions.
2. Hierarchical accounting: verify `nr_running`, `h_nr_running`, `load.weight`, `avg_load`, PELT runnable load, WALT counters, PSI, sched_info, and uclamp remain balanced with and without cgroup hierarchy.
3. Throttling: exercise delayed entities when a child or parent `cfs_rq` becomes throttled/unthrottled, including the partial hierarchy walk in `dequeue_delayed_entity()`.
4. Migration: exercise CPU affinity changes and migration while a task is delayed; verify source and destination runqueues and lag normalization.
5. Policy/weight changes: exercise nice changes, custom-slice changes, policy transitions, reweighting, and task-group changes while entities are queued or delayed.
6. Selection/tree invariants: validate RB-tree augmentation (`min_deadline`), eligibility pruning, current-entity handling, and deadline wrap-safe comparisons under randomized task weights/slices.
7. WALT/schedutil: verify delayed sleepers stop contributing to runnable WALT and utilization signals exactly once, and wakeups restore them exactly once.

These are audit/test requirements, not claims that a defect has already been proven in each path.

## Boot diagnosis required before further feature expansion

1. Capture the failure's `/sys/fs/pstore/console-ramoops*` or recovery-provided `last_kmsg`/kernel log immediately after a failed boot, if the device exposes one.
2. Record the exact flashed ZIP name and SHA-256, then compare the embedded `Image.gz-dtb` with the CI artifact.
3. Build a controlled matrix from the same kernel source and identical builder/config inputs: Perf Neon baseline, EEVDF with delayed dequeue disabled, then EEVDF with delayed dequeue enabled. Change one scheduler feature at a time; do not combine this diagnosis with MGLRU.
4. Only after a bootable EEVDF configuration is identified should delayed-dequeue fixes or additional upstream features be merged.

## Validation status

- CI compilation: confirmed for the listed runs.
- EEVDF source feature presence: source-audited at the revision above.
- Device boot of the latest EEVDF-only artifact: user-reported failure.
- Root cause of the boot failure: not yet established.
- Scheduler stress/race tests and matched performance measurements: not yet recorded.

A successful compile is not proof of bootability, scheduler correctness, or improved performance.
