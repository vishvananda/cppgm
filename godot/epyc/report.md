# Godot headless benchmarks

Compiler: `1bfec8c765cff252346424b2f743f84c8091b0d1` · CPU: AMD EPYC 9V74 80-Core Processor

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 1052.03 | 272.00 |
| gcc | 4136.94 | 1047.42 |
| clang | 3725.14 | 954.92 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.082× | 1.017× | 1.085× | 1.019× |
| arrays | 0.914× | 1.010× | 0.913× | 1.011× |
| strings | 0.983× | 0.985× | 0.984× | 0.986× |
| geometry | 1.039× | 1.016× | 1.041× | 1.018× |
| scene | 1.026× | 1.005× | 1.028× | 1.008× |

A/A variation above 2%: dispatch gcc cpu before: 1.107×; dispatch gcc measured_wall before: 1.110×; arrays gcc cpu after: 0.971×; arrays gcc measured_wall after: 0.970×; scene gcc cpu before: 0.963×; scene gcc cpu after: 1.026×; scene gcc measured_wall before: 0.962×; scene gcc measured_wall after: 1.027×; scene clang cpu before: 1.040×; scene clang measured_wall before: 1.041×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 11.20 | 12.18 | 11.39 |
| arrays | 4.12 | 3.74 | 4.12 |
| strings | 38.92 | 38.34 | 38.29 |
| geometry | 8.34 | 8.66 | 8.50 |
| scene | 18.10 | 18.98 | 18.08 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 12.18 | 12.25 | -0.6% | `187a6d5ff` | steady |
| arrays | GCC | 3.74 | 3.76 | -0.4% | `187a6d5ff` | steady |
| strings | GCC | 38.34 | 37.99 | +0.9% | `187a6d5ff` | steady |
| geometry | GCC | 8.66 | 8.65 | +0.1% | `187a6d5ff` | steady |
| scene | GCC | 18.98 | 18.82 | +0.9% | `187a6d5ff` | steady |
| dispatch | Clang | 11.39 | 11.36 | +0.2% | `187a6d5ff` | steady |
| arrays | Clang | 4.12 | 4.12 | +0.0% | `187a6d5ff` | steady |
| strings | Clang | 38.29 | 38.33 | -0.1% | `187a6d5ff` | steady |
| geometry | Clang | 8.50 | 8.49 | +0.1% | `187a6d5ff` | steady |
| scene | Clang | 18.08 | 18.16 | -0.4% | `187a6d5ff` | steady |

## Toolchains

- cppgm: cppgm 0.13.4 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433)
