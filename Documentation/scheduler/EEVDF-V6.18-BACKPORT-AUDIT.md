# EEVDF Linux v6.18 backport audit for the 4.19.325 SDM660 tree

## Scope

This is a compatibility backport of selected EEVDF scheduler fixes and semantics from upstream Linux v6.18 into the existing Samsung A9 / SDM660 Linux 4.19.325 scheduler. It is not a wholesale replacement of the 4.19 fair scheduler with the v6.18 `kernel/sched/fair.c`.

The existing 4.19 CFS hierarchy, WALT, PELT, schedtune, EAS, CFS bandwidth and Android scheduler interfaces remain the integration substrate.

## Backported in this branch

- Separate `cfs_rq->zero_vruntime` from the monotonic CFS `min_vruntime` for the EEVDF weighted-average origin. The average accumulator is rebased on enqueue/dequeue, while normal CFS `min_vruntime` advancement remains available to the 4.19 migration and placement paths.
- Preserve the entity's relative virtual deadline across weight changes. The lag and relative deadline are rescaled using old/new entity weights, then restored relative to the entity's newly placed `vruntime`.
- On yield, an eligible entity forfeits its outstanding request by advancing to its virtual deadline and receiving the next request.
- Initialize the new EEVDF state in `__sched_fork()` and `init_cfs_rq()`.

## Existing EEVDF integration retained

- Eligibility based on weighted average virtual time.
- EEVDF entity selection with the existing 4.19-compatible augmented RB-tree implementation.
- Per-entity request slices, custom slice support, slice protection, and `PREEMPT_SHORT`.
- Existing WALT wakeup-placement adjustments and WALT/PELT accounting compatibility.
- Existing delayed-dequeue implementation remains in source. The build profile for this candidate disables `DELAY_DEQUEUE` due to prior device boot failures; `DELAY_ZERO` remains enabled.

## Deliberately not transplanted verbatim

- The newer upstream `min_slice` augmented-tree and full cgroup propagation path. This 4.19 tree retains its existing `min_deadline` augmentation; the shortest-slice helper scans the local entity tree on selection/protection paths. This is a compatibility/performance trade-off, not an assertion of exact v6.18 tree internals.
- The upstream fair-class and runqueue reorganization introduced after the 4.19 scheduler architecture, including single-runqueue changes. Those are not required to obtain the EEVDF algorithm and would require a separate scheduler-wide redesign.
- Newer fair-server, proxy-execution and core-scheduling dependencies that do not map directly onto this device tree.

## Validation status

Source-level changes are committed on `eevdf-v6.18-port`. A successful cross-compile only establishes build compatibility. It does not establish correct scheduling, runtime stability, device boot success, or performance improvement. Those require separate boot and stress validation on the SM-A920F.
