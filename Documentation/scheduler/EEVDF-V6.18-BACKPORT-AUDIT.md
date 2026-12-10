# EEVDF Linux v6.18 compatibility backport for the 4.19.325 SDM660 tree

## Scope

This branch backports selected EEVDF scheduler semantics and fixes from the upstream Linux v6.18 tag into the Samsung A9 / SDM660 Linux 4.19.325 fair scheduler. It is not a wholesale replacement of the 4.19 scheduler with the v6.18 `kernel/sched/fair.c`.

The existing 4.19 CFS hierarchy, WALT, PELT, schedtune, EAS, CFS bandwidth and Android scheduler interfaces remain the integration substrate.

## Backported or adapted from v6.18

- Add the v6.18 `PLACE_LAG` scheduler feature (enabled by default) and gate saved-lag placement with it, while retaining the separate WALT wakeup boost path.
- Preserve an entity's relative virtual deadline across weight changes. The scheduler records the relative deadline, rescales it together with virtual lag using old/new entity weights, and restores the absolute deadline after placement.
- Reweight the currently running entity and queued entities using the v6.18 lag/deadline treatment while retaining the legacy 4.19 runnable-load, PELT and WALT accounting hooks.
- Make deadline expiration explicit: `update_deadline()` reports whether a request expired, and `update_curr()` combines that result with slice protection before requesting rescheduling.
- Update the runqueue's monotonic `min_vruntime` after reweight placement, preserving the 4.19 CFS normalization/migration path.

## Existing EEVDF integration retained

- Eligibility based on the weighted average virtual time.
- EEVDF entity selection using the v6.18-style eligibility walk and subtree `min_vruntime` augmentation, adapted to the 4.19 augmented-RB-tree API.
- Per-entity request slices, custom slice support, slice protection, and `PREEMPT_SHORT`.
- Existing WALT wakeup-placement adjustments and WALT/PELT accounting compatibility.
- Existing delayed-dequeue implementation remains in source. The build profile for this candidate disables `DELAY_DEQUEUE` due to prior device boot failures; `DELAY_ZERO` remains enabled.

## Deliberately not transplanted verbatim

- The upstream `min_slice` augmentation and full cgroup propagation path. The current backport retains a bounded local-tree scan in the shortest-slice helper on selection/protection paths. This is a compatibility/performance trade-off; the v6.18 subtree `min_vruntime` eligibility augmentation and picker are now ported.
- The upstream fair-class and runqueue reorganization introduced after the 4.19 scheduler architecture, including single-runqueue changes. Those are not required to obtain EEVDF and would require a separate scheduler-wide redesign.
- Newer fair-server, proxy-execution and core-scheduling dependencies that do not map directly onto this device tree.

## Version boundary

This backport intentionally does not include `zero_vruntime` rebasing or the later "forfeit vruntime on yield" change: those are not present in the upstream `v6.18` tag checked for this work.

## Validation status

Source-level changes are committed on `eevdf-v6.18-port`. A successful cross-compile only establishes build compatibility. It does not establish correct scheduling, runtime stability, device boot success, or performance improvement. Those require separate boot and stress validation on the SM-A920F.
