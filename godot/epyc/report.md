# Godot headless benchmarks

Compiler: `bab034e968160b4c8af39502325881ecbb02c8d7` · CPU: AMD EPYC 9V45 96-Core Processor

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 844.83 | 218.54 |
| gcc | 3194.66 | 809.01 |
| clang | 2660.22 | 683.31 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.150× | 0.995× | 1.154× | 0.997× |
| arrays | 1.106× | 1.041× | 1.109× | 1.044× |
| strings | 0.929× | 0.957× | 0.927× | 0.958× |
| geometry | 1.077× | 1.007× | 1.080× | 1.010× |
| scene | 1.066× | 1.022× | 1.069× | 1.024× |

A/A variation above 2%: dispatch gcc cpu after: 0.969×; dispatch gcc measured_wall after: 0.968×; dispatch clang cpu before: 0.977×; dispatch clang measured_wall before: 0.977×; scene gcc cpu after: 1.035×; scene gcc measured_wall after: 1.036×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 6.82 | 7.89 | 6.81 |
| arrays | 1.86 | 2.06 | 1.95 |
| strings | 33.03 | 30.92 | 31.59 |
| geometry | 4.73 | 5.07 | 4.80 |
| scene | 11.77 | 12.68 | 12.15 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 7.89 | - | - | - | no earlier run |
| arrays | GCC | 2.06 | - | - | - | no earlier run |
| strings | GCC | 30.92 | - | - | - | no earlier run |
| geometry | GCC | 5.07 | - | - | - | no earlier run |
| scene | GCC | 12.68 | - | - | - | no earlier run |
| dispatch | Clang | 6.81 | - | - | - | no earlier run |
| arrays | Clang | 1.95 | - | - | - | no earlier run |
| strings | Clang | 31.59 | - | - | - | no earlier run |
| geometry | Clang | 4.80 | - | - | - | no earlier run |
| scene | Clang | 12.15 | - | - | - | no earlier run |

## Toolchains

- cppgm: cppgm 0.13.6 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949)
