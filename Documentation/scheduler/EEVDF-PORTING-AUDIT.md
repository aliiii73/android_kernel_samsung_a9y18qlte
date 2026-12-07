# EEVDF backport audit — SM-A920F / SDM660 / Linux 4.19

Target branch: `eevdf-backport-4.19`  
Base branch: `lineage-23.2`  
Target defconfig: `vendor/sdm660-perf_defconfig`

## Current source state

The target scheduler is the pre-EEVDF CFS implementation:

- `struct sched_entity` has `vruntime`, `exec_start`, `sum_exec_runtime`, and the existing load/group fields, but no EEVDF `deadline`, `vlag`, or request `slice` state.
- `struct cfs_rq` contains `min_vruntime` and `tasks_timeline` as an ordinary cached RB tree.
- `kernel/sched/fair.c` orders entities with `entity_before()` using `vruntime`; `__pick_first_entity()` selects the leftmost node.
- The scheduler tree contains Samsung WALT integration. WALT accounting and task-placement behavior must remain intact.

## Donor patch assessment

The available `fleur-overclock/eevdf/patches/0001-eevdf-core-618.py` is **not a drop-in backport** for this source. Its preconditions assume a different 4.19-derived tree that already has EEVDF fields and helper functions (for example `deadline`, `vlag`, `slice`, `avg_vruntime_add()`, and `entity_eligible()`). Those anchors are absent here. Applying it would fail its exact-anchor checks or, if adapted mechanically, risk replacing scheduler logic without preserving WALT.

## Required implementation stages

1. Introduce and initialize EEVDF entity state, including request slice and virtual deadline, with correct fork, reweight, migration, and policy-change handling.
2. Add average virtual-runtime accounting and eligibility calculation to each CFS runqueue.
3. Replace vruntime-only RB ordering/selection with an augmented tree capable of finding the earliest-deadline eligible entity. Keep the target kernel's 4.19 rbtree callback/API constraints.
4. Integrate lag placement, deadline renewal, wakeup preemption, and tick/accounting paths without bypassing WALT.
5. Audit all enqueue/dequeue paths, including group scheduling, throttling, migration, and task-group reweighting.
6. Build with the device defconfig and run scheduler-focused tests before considering device testing.

## Validation status

- Source inspection: complete for the core data structures and CFS tree/picker.
- EEVDF implementation: not yet applied.
- Kernel build: not run.
- Runtime/device behavior: not tested.

Do not treat this branch as an EEVDF kernel until implementation and build validation are complete.
