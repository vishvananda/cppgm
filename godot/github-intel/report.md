# Godot headless benchmarks

Compiler: `fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 884.67 | 226.77 |
| gcc | 3741.56 | 943.93 |
| clang | 3033.85 | 775.92 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.101× | 1.024× | 1.105× | 1.026× |
| arrays | 0.995× | 1.027× | 0.995× | 1.029× |
| strings | 0.972× | 0.999× | 0.971× | 1.000× |
| geometry | 1.077× | 0.979× | 1.080× | 0.979× |
| scene | 1.038× | 1.042× | 1.040× | 1.044× |

A/A variation above 2%: dispatch gcc cpu before: 0.969×; dispatch gcc measured_wall before: 0.969×; scene gcc cpu after: 1.022×; scene gcc measured_wall after: 1.023×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.38 | 9.27 | 8.57 |
| arrays | 2.51 | 2.49 | 2.60 |
| strings | 41.54 | 40.26 | 41.47 |
| geometry | 5.93 | 6.41 | 5.81 |
| scene | 14.05 | 14.76 | 14.50 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.27 | 9.27 | +0.0% | `cebc59908` | steady |
| arrays | GCC | 2.49 | 2.49 | +0.1% | `cebc59908` | steady |
| strings | GCC | 40.26 | 40.14 | +0.3% | `cebc59908` | steady |
| geometry | GCC | 6.41 | 6.40 | +0.3% | `cebc59908` | steady |
| scene | GCC | 14.76 | 14.80 | -0.3% | `cebc59908` | steady |
| dispatch | Clang | 8.57 | 8.63 | -0.7% | `cebc59908` | steady |
| arrays | Clang | 2.60 | 2.59 | +0.2% | `cebc59908` | steady |
| strings | Clang | 41.47 | 41.16 | +0.8% | `cebc59908` | steady |
| geometry | Clang | 5.81 | 5.77 | +0.6% | `cebc59908` | steady |
| scene | Clang | 14.50 | 14.59 | -0.6% | `cebc59908` | steady |

## Toolchains

- cppgm: cppgm 0.13.0 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872)
