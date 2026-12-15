# Godot headless benchmarks

Compiler: `4ce048f93c9e00461b22ef3942136948da35275e` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 863.91 | 221.85 |
| gcc | 3692.48 | 930.65 |
| clang | 2930.28 | 746.54 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.102× | 1.020× | 1.107× | 1.023× |
| arrays | 0.994× | 1.033× | 0.993× | 1.035× |
| strings | 0.981× | 0.998× | 0.981× | 0.999× |
| geometry | 1.081× | 0.978× | 1.084× | 0.978× |
| scene | 1.058× | 1.025× | 1.060× | 1.026× |

A/A variation above 2%: dispatch gcc cpu before: 0.971×; dispatch gcc measured_wall before: 0.971×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.36 | 9.25 | 8.56 |
| arrays | 2.51 | 2.48 | 2.61 |
| strings | 41.08 | 40.25 | 41.04 |
| geometry | 5.90 | 6.41 | 5.76 |
| scene | 14.01 | 14.70 | 14.48 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.25 | 9.25 | -0.1% | `583c3b54b` | steady |
| arrays | GCC | 2.48 | 2.48 | +0.0% | `583c3b54b` | steady |
| strings | GCC | 40.25 | 39.93 | +0.8% | `583c3b54b` | steady |
| geometry | GCC | 6.41 | 6.39 | +0.2% | `583c3b54b` | steady |
| scene | GCC | 14.70 | 14.63 | +0.5% | `583c3b54b` | steady |
| dispatch | Clang | 8.56 | 8.60 | -0.5% | `583c3b54b` | steady |
| arrays | Clang | 2.61 | 2.58 | +0.9% | `583c3b54b` | steady |
| strings | Clang | 41.04 | 41.16 | -0.3% | `583c3b54b` | steady |
| geometry | Clang | 5.76 | 5.78 | -0.3% | `583c3b54b` | steady |
| scene | Clang | 14.48 | 14.45 | +0.2% | `583c3b54b` | steady |

## Toolchains

- cppgm: cppgm 0.13.12 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238)
