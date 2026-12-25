# SM-A920F / a9y18qlte — Kernel Source Changelog

Last consolidated: 2026-12-25  
Target: Samsung Galaxy A9 2018 (SM-A920F / a9y18qlte), Qualcomm SDM660.  
Scope: kernel-source changes authored or maintained in the `aliiii73/android_kernel_samsung_a9y18qlte` project branches. Builder-only work is tracked in the companion [Perf Neon builder changelog](https://github.com/aliiii73/perf_neon-builder/blob/osm-bin-diagnostic-build/docs/SM-A920F-CHANGELOG.md).

This file is documentation only. It is not referenced by Kbuild, defconfig, initramfs, AnyKernel3 packaging, or the builder artifact upload paths.

## Base

The A9 source is based on the Samsung/LineageOS SDM660 Linux 4.19 tree, with the Perf Neon device configuration layered on top. The project keeps the existing Android 4.19 scheduler, WALT/PELT accounting, device drivers, and platform interfaces unless a change below explicitly describes an adaptation.

## EEVDF on Linux 4.19

The `eevdf-backport-4.19` work adds EEVDF fair-entity selection inside the existing 4.19 fair scheduler.

- Added EEVDF entity fields and weighted virtual-time accounting.
- Added eligibility and lag tracking, virtual deadlines, and augmented RB-tree selection.
- Added `pick_eevdf()` / `__pick_eevdf()` and connected it to fair entity selection.
- Integrated EEVDF accounting with enqueue/dequeue, fork initialization, reweighting, runtime updates, and wakeup preemption.
- Preserved WALT wakeup boost and the 4.19 WALT/PELT, CFS hierarchy, schedtune, EAS, and load-balancing substrate.
- Replaced CFS tunable exposure with an EEVDF base-slice tunable and aligned hrtick/RR timing.
- Added temporary picker instrumentation for validation and removed the temporary counter/output afterward.

Implementation milestones:
- [8ea9b2a7](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/8ea9b2a7ef) — EEVDF entity state.
- [f67cb3f3](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/f67cb3f381) — virtual-time accounting.
- [81d4973e](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/81d4973e4a) — virtual-deadline selection core.
- [d98b9b4d](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/d98b9b4d01) — fair-class integration.
- [1011ac3b](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/1011ac3bc8) — sole EEVDF fair-entity picker.
- [8f685160](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/8f68516021) — fixed EEVDF request slice.
- [4d367435](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/4d367435ae) — hrtick/RR alignment.

## EEVDF feature completion and v6.18 semantics

Later branches extended the backport with:
- Delayed dequeue and delayed entity retirement/wakeup handling.
- Slice protection and custom per-task request slices.
- WALT sleep cleanup and accounting guards for delayed entities.
- `PLACE_LAG` and relative virtual-deadline preservation across entity weight changes.
- v6.18-style EEVDF eligibility traversal and subtree `min_vruntime` augmentation.
- EEVDF deadline accounting and rescheduling updates adapted to the 4.19 codebase.

The v6.18 compatibility work is selective; it is not a wholesale replacement of Linux 4.19 scheduler internals with upstream v6.18 code. Newer runqueue/cgroup redesigns, `zero_vruntime` rebasing, and later yield semantics are outside the recorded scope.

The current candidate build profile disables `DELAY_DEQUEUE` due to prior device boot failures; this is a build-profile choice and should not be confused with the feature's source presence.

Audits:
- [EEVDF 4.19 port audit](EEVDF-PORTING-AUDIT.md)
- [EEVDF v6.18 backport audit](EEVDF-V6.18-BACKPORT-AUDIT.md)

## OSM diagnostics

- [f8ffe5b2](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/f8ffe5b207) added read-only SDM660 OSM fuse/LUT diagnostics on the isolated `osm-bin-diagnostic` branch.
- This was diagnostic visibility only, not CPU overclocking or voltage/OPP modification.
- The later builder profile points back to `eevdf-v6.18-port`, whose tip is [f50d4167](https://github.com/aliiii73/android_kernel_samsung_a9y18qlte/commit/f50d416750), the parent of the OSM diagnostic addition. Thus the current EEVDF v6.18 build candidate excludes that diagnostic change.

## Kernel-source validation status

- EEVDF source feature presence was audited.
- CI compile success was recorded for several candidates, but earlier EEVDF-only and EEVDF+MGLRU artifacts also had user-reported device boot regressions.
- A successful compile is not proof of bootability, scheduler correctness, race freedom, or performance uplift.
- No controlled scheduler stress/race suite or matched performance benchmark is claimed by this changelog.

## Related external A9 kernel line

The separate external repository `a9y18qlte-open/android_kernel_samsung_a9y18qlte-ack` contains an `android18-7.3-lts` branch with an A9 GKI config. It is a distinct 7.3/GKI investigation, not a commit series in this 4.19 kernel repository. No merge or successful SM-A920F boot is claimed here.
