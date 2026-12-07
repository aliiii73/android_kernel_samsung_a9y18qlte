# EEVDF backport audit — SM-A920F / SDM660

Target branch: `lineage-23.2`
Work branch: `eevdf-backport-wip`
Target kernel family: Linux 4.19

## Verified baseline

The current target is a CFS-era scheduler, not an existing EEVDF backport.

- `include/linux/sched.h`: `struct sched_entity` has `vruntime`, but no `deadline`, `vlag`, `slice`, `min_vruntime`, or EEVDF state.
- `kernel/sched/sched.h`: `struct cfs_rq` has `min_vruntime` and a cached RB tree; it has no `avg_vruntime` / `avg_load` accounting.
- `kernel/sched/fair.c`: the timeline is inserted using `entity_before()` (vruntime ordering), and uses the classic cached RB-tree helpers. There is no `entity_eligible()`, `avg_vruntime()`, or EEVDF deadline selection.
- `kernel/sched/features.h`: no EEVDF feature flags are present.
- WALT is enabled in this tree; WALT-specific accounting and scheduler hooks must remain intact.

## Compatibility finding

The existing `mmm13921/fleur-overclock/eevdf/patches/0001-eevdf-core-618.py` is **not a drop-in port** for this source. Its preconditions assume a prior EEVDF implementation already exists (including `deadline`, `vlag`, `slice`, `avg_vruntime`, `entity_eligible()`, and a deadline-augmented RB tree). Those prerequisites are absent here. Applying that script to this baseline would fail its anchors or leave the scheduler inconsistent.

## Required implementation layers

1. Introduce EEVDF entity state and per-`cfs_rq` virtual-time accounting.
2. Port lag calculation, eligibility, virtual deadlines, and deadline updates.
3. Replace vruntime-only RB ordering with a compatible augmented tree, using the Linux 4.19 RB augmentation API.
4. Integrate enqueue/dequeue, current-task accounting, wakeup placement, preemption, migration, group scheduling, and task initialization.
5. Audit interactions with WALT and preserve all WALT accounting paths.
6. Add focused scheduler tests/build checks; only then wire the kernel branch into the Perf Neon builder.

## Status

- Source audit: complete for the core scheduler structures and primary CFS paths listed above.
- EEVDF implementation: not yet applied.
- Kernel build: not run.
- Device boot/runtime validation: not run.

A partial EEVDF implementation must not be presented as a completed scheduler port. No claim is made that EEVDF will improve game FPS; that requires controlled measurements on the device.
