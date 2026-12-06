# Godot headless benchmarks

Compiler: `7168d7432d2f4b6a49eb97a5e5077f339001dbc9` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 904.32 | 232.39 |
| gcc | 3780.95 | 953.09 |
| clang | 3027.56 | 772.53 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.100× | 1.021× | 1.103× | 1.023× |
| arrays | 0.997× | 1.031× | 0.997× | 1.034× |
| strings | 0.977× | 1.006× | 0.977× | 1.007× |
| geometry | 1.080× | 0.981× | 1.083× | 0.982× |
| scene | 1.051× | 1.029× | 1.052× | 1.031× |

A/A variation above 2%: arrays gcc cpu before: 1.588×; arrays gcc measured_wall before: 1.603×; geometry clang cpu after: 1.144×; geometry clang measured_wall after: 1.149×; scene gcc cpu before: 0.910×; scene gcc measured_wall before: 0.909×; scene clang cpu after: 1.021×; scene clang measured_wall after: 1.021×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 8.38 | 9.22 | 8.59 |
| arrays | 2.51 | 2.49 | 2.58 |
| strings | 41.21 | 40.20 | 41.50 |
| geometry | 5.91 | 6.39 | 5.79 |
| scene | 14.06 | 14.74 | 14.58 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 9.22 | 9.27 | -0.5% | `fb7c0f3c4` | steady |
| arrays | GCC | 2.49 | 2.49 | +0.1% | `fb7c0f3c4` | steady |
| strings | GCC | 40.20 | 40.26 | -0.2% | `fb7c0f3c4` | steady |
| geometry | GCC | 6.39 | 6.41 | -0.3% | `fb7c0f3c4` | steady |
| scene | GCC | 14.74 | 14.76 | -0.1% | `fb7c0f3c4` | steady |
| dispatch | Clang | 8.59 | 8.57 | +0.2% | `fb7c0f3c4` | steady |
| arrays | Clang | 2.58 | 2.60 | -0.7% | `fb7c0f3c4` | steady |
| strings | Clang | 41.50 | 41.47 | +0.1% | `fb7c0f3c4` | steady |
| geometry | Clang | 5.79 | 5.81 | -0.3% | `fb7c0f3c4` | steady |
| scene | Clang | 14.58 | 14.50 | +0.5% | `fb7c0f3c4` | steady |

## Toolchains

- cppgm: cppgm 0.13.2 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173)
