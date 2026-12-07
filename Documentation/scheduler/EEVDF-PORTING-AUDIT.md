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

## Follow-up inspection (2026-12-07)

Additional source-level checks on the target branch:

- `sched_entity` is declared in `include/linux/sched.h`. Its existing Android KABI reserve slots are not a substitute for EEVDF state: consuming them would create fragile, configuration-dependent layout assumptions and would not provide the required initialization/accounting semantics.
- `cfs_rq` is declared in `kernel/sched/sched.h`. It has no average-vruntime accumulator or augmented subtree metadata for deadline selection.
- `update_curr()` in `kernel/sched/fair.c` advances `vruntime` using `calc_delta_fair()` and then updates `min_vruntime`. EEVDF requires consistent virtual-time and lag accounting alongside execution accounting; changing only the picker would be incorrect.
- The current `features.h` has the legacy CFS sleeper/buddy features. A new EEVDF mode switch alone cannot make the scheduler EEVDF; it would only expose a misleading configuration knob.
- WALT is directly included by `fair.c` and contributes to runnable-demand tracking and CPU placement. The initial port must preserve those paths and should not alter WALT policy as part of the EEVDF conversion.

## Implementation decision

No scheduler source files were changed in this follow-up. A partial patch that only adds fields, a feature flag, or a new RB comparator would leave the scheduler internally inconsistent. In particular, it could compile while violating lag invariants during wakeup, migration, group scheduling, or reweighting. The next code change should be a cohesive EEVDF core port, not a cosmetic or compile-only approximation.

## Recommended validation additions

Before enabling EEVDF by default, add checks for:
- eligible-entity selection versus a simple reference model;
- virtual deadline ordering and wrap-safe virtual-time comparisons;
- lag preservation across enqueue/dequeue and migration;
- reweighting and task-group transitions;
- WALT accounting invariance under the same synthetic runnable workload;
- build coverage for the actual `vendor/sdm660-perf_defconfig` and relevant group/WALT options.
