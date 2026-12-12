# Godot headless benchmarks

Compiler: `c72c4052d513f47a4e45dd34afdf11e177b19612` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 867.69 | 222.73 |
| gcc | 3661.34 | 923.08 |
| clang | 2940.58 | 749.79 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.097× | 1.014× | 1.099× | 1.016× |
| arrays | 0.992× | 1.033× | 0.992× | 1.035× |
| strings | 0.970× | 0.994× | 0.969× | 0.995× |
| geometry | 1.083× | 0.979× | 1.085× | 0.979× |
| scene | 1.040× | 1.051× | 1.041× | 1.054× |

A/A variation above 2%: none. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.33 | 9.26 | 8.49 |
| arrays | 2.49 | 2.47 | 2.57 |
| strings | 40.98 | 39.94 | 41.01 |
| geometry | 5.87 | 6.35 | 5.75 |
| scene | 14.05 | 14.58 | 14.48 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.26 | 9.20 | +0.7% | `ef7af0a28` | steady |
| arrays | GCC | 2.47 | 2.47 | -0.1% | `ef7af0a28` | steady |
| strings | GCC | 39.94 | 39.96 | -0.1% | `ef7af0a28` | steady |
| geometry | GCC | 6.35 | 6.36 | -0.3% | `ef7af0a28` | steady |
| scene | GCC | 14.58 | 14.59 | -0.1% | `ef7af0a28` | steady |
| dispatch | Clang | 8.49 | 8.54 | -0.7% | `ef7af0a28` | steady |
| arrays | Clang | 2.57 | 2.56 | +0.4% | `ef7af0a28` | steady |
| strings | Clang | 41.01 | 40.92 | +0.2% | `ef7af0a28` | steady |
| geometry | Clang | 5.75 | 5.76 | -0.2% | `ef7af0a28` | steady |
| scene | Clang | 14.48 | 14.43 | +0.4% | `ef7af0a28` | steady |

## Toolchains

- cppgm: cppgm 0.13.7 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664)
