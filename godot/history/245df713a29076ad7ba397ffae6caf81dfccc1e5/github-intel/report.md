# Godot headless benchmarks

Compiler: `245df713a29076ad7ba397ffae6caf81dfccc1e5` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 884.36 | 227.02 |
| gcc | 3734.02 | 941.63 |
| clang | 2965.16 | 756.15 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.103× | 1.016× | 1.106× | 1.017× |
| arrays | 0.997× | 1.031× | 0.996× | 1.033× |
| strings | 0.972× | 0.995× | 0.971× | 0.996× |
| geometry | 1.078× | 0.977× | 1.079× | 0.978× |
| scene | 1.047× | 1.035× | 1.049× | 1.037× |

A/A variation above 2%: dispatch clang cpu before: 0.893×; dispatch clang measured_wall before: 0.890×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.36 | 9.21 | 8.57 |
| arrays | 2.50 | 2.48 | 2.60 |
| strings | 41.06 | 39.97 | 40.88 |
| geometry | 5.89 | 6.36 | 5.76 |
| scene | 14.07 | 14.68 | 14.41 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.21 | 9.26 | -0.5% | `c72c4052d` | steady |
| arrays | GCC | 2.48 | 2.47 | +0.4% | `c72c4052d` | steady |
| strings | GCC | 39.97 | 39.94 | +0.1% | `c72c4052d` | steady |
| geometry | GCC | 6.36 | 6.35 | +0.1% | `c72c4052d` | steady |
| scene | GCC | 14.68 | 14.58 | +0.6% | `c72c4052d` | steady |
| dispatch | Clang | 8.57 | 8.49 | +0.9% | `c72c4052d` | steady |
| arrays | Clang | 2.60 | 2.57 | +1.2% | `c72c4052d` | steady |
| strings | Clang | 40.88 | 41.01 | -0.3% | `c72c4052d` | steady |
| geometry | Clang | 5.76 | 5.75 | +0.2% | `c72c4052d` | steady |
| scene | Clang | 14.41 | 14.48 | -0.5% | `c72c4052d` | steady |

## Toolchains

- cppgm: cppgm 0.13.9 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560)
