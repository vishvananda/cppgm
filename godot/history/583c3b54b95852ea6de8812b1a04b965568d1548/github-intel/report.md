# Godot headless benchmarks

Compiler: `583c3b54b95852ea6de8812b1a04b965568d1548` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 885.01 | 227.19 |
| gcc | 3711.93 | 936.00 |
| clang | 2966.46 | 757.98 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.102× | 1.027× | 1.105× | 1.029× |
| arrays | 0.994× | 1.033× | 0.994× | 1.034× |
| strings | 0.979× | 1.004× | 0.979× | 1.005× |
| geometry | 1.081× | 0.978× | 1.083× | 0.978× |
| scene | 1.025× | 1.020× | 1.026× | 1.021× |

A/A variation above 2%: dispatch gcc cpu before: 1.024×; dispatch gcc measured_wall before: 1.024×; dispatch clang cpu before: 1.043×; dispatch clang measured_wall before: 1.044×; scene clang cpu before: 1.021×; scene clang cpu after: 1.024×; scene clang measured_wall before: 1.022×; scene clang measured_wall after: 1.025×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.38 | 9.25 | 8.60 |
| arrays | 2.50 | 2.48 | 2.58 |
| strings | 40.89 | 39.93 | 41.16 |
| geometry | 5.90 | 6.39 | 5.78 |
| scene | 14.11 | 14.63 | 14.45 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.25 | 9.21 | +0.4% | `245df713a` | steady |
| arrays | GCC | 2.48 | 2.48 | +0.0% | `245df713a` | steady |
| strings | GCC | 39.93 | 39.97 | -0.1% | `245df713a` | steady |
| geometry | GCC | 6.39 | 6.36 | +0.6% | `245df713a` | steady |
| scene | GCC | 14.63 | 14.68 | -0.3% | `245df713a` | steady |
| dispatch | Clang | 8.60 | 8.57 | +0.4% | `245df713a` | steady |
| arrays | Clang | 2.58 | 2.60 | -0.8% | `245df713a` | steady |
| strings | Clang | 41.16 | 40.88 | +0.7% | `245df713a` | steady |
| geometry | Clang | 5.78 | 5.76 | +0.3% | `245df713a` | steady |
| scene | Clang | 14.45 | 14.41 | +0.3% | `245df713a` | steady |

## Toolchains

- cppgm: cppgm 0.13.11 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049)
