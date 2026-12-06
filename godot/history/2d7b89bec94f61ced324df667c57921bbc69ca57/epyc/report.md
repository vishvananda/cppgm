# Godot headless benchmarks

Compiler: `2d7b89bec94f61ced324df667c57921bbc69ca57` · CPU: AMD EPYC 7763 64-Core Processor

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 1412.71 | 363.43 |
| gcc | 5556.01 | 1405.82 |
| clang | 5564.63 | 1415.16 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.160× | 1.012× | 1.168× | 1.015× |
| arrays | 0.797× | 0.925× | 0.792× | 0.924× |
| strings | 0.959× | 0.976× | 0.958× | 0.977× |
| geometry | 1.127× | 0.903× | 1.134× | 0.901× |
| scene | 1.024× | 0.973× | 1.026× | 0.974× |

A/A variation above 2%: dispatch gcc cpu before: 1.029×; dispatch gcc measured_wall before: 1.029×; dispatch clang cpu after: 0.831×; dispatch clang measured_wall after: 0.825×; geometry gcc cpu before: 0.956×; geometry gcc measured_wall before: 0.955×; geometry clang cpu after: 1.032×; geometry clang measured_wall after: 1.033×; scene clang measured_wall after: 0.980×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 14.27 | 17.39 | 14.46 |
| arrays | 5.23 | 4.14 | 4.83 |
| strings | 55.03 | 53.77 | 53.32 |
| geometry | 12.35 | 13.91 | 11.09 |
| scene | 24.81 | 25.48 | 24.61 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 17.39 | - | - | - | no earlier run |
| arrays | GCC | 4.14 | - | - | - | no earlier run |
| strings | GCC | 53.77 | - | - | - | no earlier run |
| geometry | GCC | 13.91 | - | - | - | no earlier run |
| scene | GCC | 25.48 | - | - | - | no earlier run |
| dispatch | Clang | 14.46 | - | - | - | no earlier run |
| arrays | Clang | 4.83 | - | - | - | no earlier run |
| strings | Clang | 53.32 | - | - | - | no earlier run |
| geometry | Clang | 11.09 | - | - | - | no earlier run |
| scene | Clang | 24.61 | - | - | - | no earlier run |

## Toolchains

- cppgm: cppgm 0.13.3 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975)
