# Godot headless benchmarks

Compiler: `13680022d97de76de9626a3349e27dc47ab45b94` · CPU: Intel(R) Xeon(R) 6973P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 824.91 | 212.37 |
| gcc | 3487.01 | 879.91 |
| clang | 2785.09 | 710.24 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.105× | 1.025× | 1.107× | 1.027× |
| arrays | 0.996× | 1.057× | 0.996× | 1.058× |
| strings | 0.953× | 0.996× | 0.953× | 0.998× |
| geometry | 1.038× | 0.979× | 1.039× | 0.979× |
| scene | 1.048× | 1.012× | 1.049× | 1.014× |

A/A variation above 2%: dispatch clang cpu before: 1.020×; dispatch clang cpu after: 1.040×; dispatch clang measured_wall before: 1.020×; dispatch clang measured_wall after: 1.040×; arrays gcc cpu before: 0.943×; arrays gcc measured_wall before: 0.944×; arrays clang cpu before: 1.044×; arrays clang measured_wall before: 1.045×; strings clang cpu before: 1.029×; strings clang measured_wall before: 1.028×; scene clang cpu after: 0.961×; scene clang measured_wall after: 0.960×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 7.77 | 8.59 | 7.94 |
| arrays | 2.31 | 2.30 | 2.42 |
| strings | 37.95 | 36.94 | 37.93 |
| geometry | 5.46 | 5.90 | 5.33 |
| scene | 13.15 | 13.62 | 13.34 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 8.59 | - | - | - | no earlier run |
| arrays | GCC | 2.30 | - | - | - | no earlier run |
| strings | GCC | 36.94 | - | - | - | no earlier run |
| geometry | GCC | 5.90 | - | - | - | no earlier run |
| scene | GCC | 13.62 | - | - | - | no earlier run |
| dispatch | Clang | 7.94 | - | - | - | no earlier run |
| arrays | Clang | 2.42 | - | - | - | no earlier run |
| strings | Clang | 37.93 | - | - | - | no earlier run |
| geometry | Clang | 5.33 | - | - | - | no earlier run |
| scene | Clang | 13.34 | - | - | - | no earlier run |

## Toolchains

- cppgm: cppgm 0.13.8 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003)
