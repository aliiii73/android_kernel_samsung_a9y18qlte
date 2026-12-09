# Perf Neon — Verified Feature Registry

This branch is a documentation-only registry for the Samsung Galaxy A9 2018
(SM-A920F / a9y18qlte) Perf Neon kernel project.

It is **not** a release branch and does not automatically promote or merge
kernel code. Experimental work remains in its own branches until the checks
below are completed.

## Promotion requirements

A feature may be marked **Verified** only when all applicable evidence is recorded:

1. The implementation and its source commit are identified.
2. The relevant CI build succeeds.
3. The resulting kernel is boot-tested on the SM-A920F.
4. Runtime behavior is checked on-device (config/sysfs/logs or a reproducible test).
5. The evidence, test conditions, and date are recorded here.

A successful compile alone is **Build-verified**, not device-verified.
Compiler pipeline presence alone does not prove a runtime performance gain.

## Verified baseline

| Feature | Current evidence | Status |
|---|---|---|
| MGLRU | User confirmed the MGLRU test kernel booted; runtime `/sys/kernel/mm/lru_gen/` was present and enabled. | **Boot + runtime verified** |
| EEVDF | User confirmed the EEVDF test kernel booted successfully. | **Boot verified** |
| SUSFS | User confirmed SUSFS was functioning in the running kernel. | **Runtime verified** |

These entries reflect previously reported device tests. Re-test them against
the exact source commit before treating a later build as an equivalent release.

## Compiler features — evidence is narrower

| Feature | Evidence | Status |
|---|---|---|
| IPSCCP | IPSCCP pass was observed in the Clang 24 default `-O2` pipeline. | **Compiler-pipeline verified** |
| AArch64 Machine Outliner | MachineOutliner pass was observed in the AArch64 `-O2` pipeline. | **Compiler-pipeline verified** |
| Loop vectorization | Audit build completed and emitted `loop-optimization-report.txt` and `loop-vectorization.log`. | **Audit artifact generated; device impact unverified** |
| LTO / ThinLTO | Enabled in project settings; final configuration still needs independent confirmation. | **Pending final .config verification** |

## Current Loop Optimization Audit

- Builder repository: https://github.com/aliiii73/perf_neon-builder
- Audit branch: `a9y18qlte-loop-opt-audit`
- Commit: `050375e61b886ee45b119dde925d27c4796c21e1`
- Workflow run: https://github.com/aliiii73/perf_neon-builder/actions/runs/48370839383
- Result: all three matrix build jobs succeeded.
- MGLRU audit artifacts include `loop-optimization-report.txt` and
  `loop-vectorization.log`.
- The audit is compiler diagnostics, not proof of improved FPS or latency.
- The resulting audit kernel has **not yet been recorded as device-boot-tested**.

## Change log

Add one dated subsection per promotion. Include:

- Feature and exact source commit / PR
- Builder workflow run and artifact
- Device model and ROM used for testing
- Boot result
- Runtime evidence and test commands/results
- Known regressions or limitations

Do not mark a feature verified based only on a successful CI build.
