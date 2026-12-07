# Godot headless benchmarks

Compiler: `ef7af0a28bbd6cef84abb11fccc9a3394e012c9a` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 856.49 | 219.66 |
| gcc | 3739.29 | 943.13 |
| clang | 2987.47 | 764.02 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.101× | 1.026× | 1.104× | 1.027× |
| arrays | 0.994× | 1.031× | 0.993× | 1.032× |
| strings | 0.973× | 0.995× | 0.972× | 0.996× |
| geometry | 1.078× | 0.979× | 1.081× | 0.980× |
| scene | 1.050× | 1.052× | 1.051× | 1.054× |

A/A variation above 2%: dispatch clang cpu after: 1.032×; dispatch clang measured_wall after: 1.033×; strings gcc cpu after: 1.029×; strings gcc measured_wall after: 1.029×; geometry clang cpu before: 1.121×; geometry clang measured_wall before: 1.124×; scene clang cpu before: 1.021×; scene clang measured_wall before: 1.021×; scene clang measured_wall after: 1.020×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.32 | 9.20 | 8.54 |
| arrays | 2.49 | 2.47 | 2.56 |
| strings | 41.06 | 39.96 | 40.92 |
| geometry | 5.88 | 6.36 | 5.76 |
| scene | 14.04 | 14.59 | 14.43 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.20 | 9.22 | -0.3% | `7168d7432` | steady |
| arrays | GCC | 2.47 | 2.49 | -0.8% | `7168d7432` | steady |
| strings | GCC | 39.96 | 40.20 | -0.6% | `7168d7432` | steady |
| geometry | GCC | 6.36 | 6.39 | -0.5% | `7168d7432` | steady |
| scene | GCC | 14.59 | 14.74 | -1.0% | `7168d7432` | steady |
| dispatch | Clang | 8.54 | 8.59 | -0.5% | `7168d7432` | steady |
| arrays | Clang | 2.56 | 2.58 | -0.8% | `7168d7432` | steady |
| strings | Clang | 40.92 | 41.50 | -1.4% | `7168d7432` | steady |
| geometry | Clang | 5.76 | 5.79 | -0.5% | `7168d7432` | steady |
| scene | Clang | 14.43 | 14.58 | -1.0% | `7168d7432` | steady |

## Toolchains

- cppgm: cppgm 0.13.5 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433)
