# EEVDF backport status — SM-A920F / SDM660 / Linux 4.19

Target branch: `eevdf-backport-4.19`  
Base branch: `lineage-23.2`  
Target defconfig: `vendor/sdm660-perf_defconfig`

## Scope and architecture

This is an in-place EEVDF core backport to the existing Linux 4.19 fair scheduling class. It does not upgrade the kernel version, create a separate scheduler class, or remove the fair-class/CFS infrastructure.

That is the intended architecture: EEVDF replaces the fair class's task-selection policy, while the existing runqueue, load accounting, group scheduling, PELT, WALT, and balancing framework remain in use.

## Source-audited implementation

The current branch contains:

- `deadline`, `min_deadline`, `vlag`, and `slice` state in `struct sched_entity`.
- Weighted average virtual-runtime state (`avg_vruntime`, `avg_load`) in `struct cfs_rq`, with initialization and enqueue/dequeue accounting.
- Fork-time initialization for the new entity state in `__sched_fork()`.
- Eligibility calculation and bounded lag tracking.
- Lag-preserving entity placement, including the migration/wakeup placement path.
- An augmented red-black tree ordered for EEVDF selection, with subtree minimum-deadline tracking.
- `pick_eevdf()` / `__pick_eevdf()` for eligible-earliest-virtual-deadline selection.
- Virtual-deadline renewal during runtime accounting and EEVDF-aware wakeup preemption.
- Retained WALT load-accounting paths and the existing WALT high-priority wakeup placement bias.

## Current slice policy

The branch uses `sysctl_sched_base_slice` (default 750,000 ns in `fair.c`) as its base request size and scales the scheduler tunable with CPU count. It does **not** expose the later upstream per-task custom-slice interface through `sched_attr`.

## Deliberate scope limits

This is an initial EEVDF core, not a feature-complete copy of current upstream Linux. The following later features are not implemented in this port and must not be described as present:

- Delayed dequeue and the associated sleeping-task lag decay.
- `RUN_TO_PARITY`.
- Per-task custom slices / the corresponding `sched_attr` interface.
- The newer upstream EEVDF sysctl/tunable interface.

The port still depends on the Linux 4.19 fair-class infrastructure. That is not a defect and should not be “fixed” by deleting CFS runqueue/accounting code.

## Build and validation

- Initial Perf Neon CI run: [47831426986](https://github.com/aliiii73/perf_neon-builder/actions/runs/47831426986) — failed on a C89 declaration-order warning in `place_entity()`; the source was corrected.
- Follow-up Perf Neon CI run: [47832593620](https://github.com/aliiii73/perf_neon-builder/actions/runs/47832593620) — completed successfully.
- Device boot: user reported that the EEVDF test kernel booted. The exact flashed artifact and its source commit are not independently linked in this document, so this is recorded as user-reported rather than independently reproduced.
- No scheduler stress suite, long-duration runtime validation, or matched performance comparison has been recorded.

## Remaining validation

1. Tie the boot-tested artifact to an exact kernel source commit and build configuration.
2. Audit lag accounting across group scheduling, CFS throttling, migration, task exit, and reweight/policy changes.
3. Run scheduler-focused runtime and stress tests.
4. Only then consider a broader upstream feature backport; do not rewrite the already-working EEVDF core pre-emptively.

A successful compile or a reported boot is not proof of scheduler correctness or improved gaming performance.
