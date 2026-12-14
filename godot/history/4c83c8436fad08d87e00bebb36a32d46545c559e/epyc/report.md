# Godot headless benchmarks

Compiler: `4c83c8436fad08d87e00bebb36a32d46545c559e` · CPU: AMD EPYC 9V74 80-Core Processor

Unmodified Godot 4.7.2 (`ed1daf0bf001b61586d9930840f2f1394092c079`), full headless release template, C++17 `-O3`, all default engine modules, 3D and computed GDScript dispatch retained. C files and final linking use GCC for all three builds.

Full-build times below are one clean build per compiler, including SCons and linking. They are not paired microbenchmark measurements.

| Compiler | Build CPU seconds | Build wall seconds |
|---|---:|---:|
| cppgm | 1059.94 | 274.15 |
| gcc | 4272.27 | 1082.01 |
| clang | 3739.95 | 957.46 |

Runtime ratios are **reference time / cppgm time: higher is better**. Work wall time excludes engine startup; process CPU time includes it. Fixed checked GDScript workloads exercise dispatch, arrays, strings, geometry and scene transforms; these are not rendering or game frame-rate measurements. Every checksum must match an independent calculation. Repeated work exceeds the configured pilot duration. Paired ABBA/BAAB blocks include A/A calibration before and after.

| Workload | vs GCC CPU | vs Clang CPU | vs GCC work wall | vs Clang work wall |
|---|---:|---:|---:|---:|
| dispatch | 1.096× | 1.005× | 1.101× | 1.007× |
| arrays | 0.908× | 1.016× | 0.906× | 1.018× |
| strings | 0.975× | 0.968× | 0.975× | 0.969× |
| geometry | 1.046× | 1.016× | 1.048× | 1.018× |
| scene | 1.050× | 0.988× | 1.052× | 0.990× |

A/A variation above 2%: dispatch gcc cpu before: 0.966×; dispatch gcc cpu after: 1.021×; dispatch gcc measured_wall before: 0.964×; dispatch gcc measured_wall after: 1.022×; arrays gcc cpu before: 1.024×; arrays gcc cpu after: 1.046×; arrays gcc measured_wall before: 1.025×; arrays gcc measured_wall after: 1.047×; strings gcc cpu before: 0.976×; strings gcc measured_wall before: 0.975×; scene gcc cpu after: 1.057×; scene gcc measured_wall after: 1.060×; scene clang cpu before: 1.025×; scene clang measured_wall before: 1.026×. Every observation is retained.

A GCC pilot sets the repeats for at least 3 s of work per observation. Process CPU time is user plus system time from wait4 resource usage, in microseconds. Address-space layout: randomized (`setarch -R` refused: setarch: failed to set personality to x86_64: Operation not permitted). The badge uses `measured_wall`.

Observations whose work wall time exceeds their process CPU time (off the CPU during the work): none.

Median `measured_wall` time per pass (one call over 100,000 iterations), in milliseconds:

| Workload | cppgm | gcc | clang |
|---|---:|---:|---:|
| dispatch | 11.20 | 12.28 | 11.27 |
| arrays | 4.14 | 3.75 | 4.14 |
| strings | 38.94 | 37.91 | 37.54 |
| geometry | 8.35 | 8.67 | 8.50 |
| scene | 17.91 | 18.84 | 17.99 |

## Reference binaries against earlier runs

Each reference binary's `measured_wall` time per pass is compared with the latest earlier run that has the same binary SHA-256 and the same CPU model. A change above 5% reads **reference moved**. The ratio of that workload then shows a change of the reference binary or of the runner, not of cppgm.

| Workload | Reference | This run (ms) | Earlier run (ms) | Change | Earlier revision | State |
|---|---|---:|---:|---:|---|---|
| dispatch | GCC | 12.28 | 12.18 | +0.8% | `1bfec8c76` | steady |
| arrays | GCC | 3.75 | 3.74 | +0.1% | `1bfec8c76` | steady |
| strings | GCC | 37.91 | 38.34 | -1.1% | `1bfec8c76` | steady |
| geometry | GCC | 8.67 | 8.66 | +0.1% | `1bfec8c76` | steady |
| scene | GCC | 18.84 | 18.98 | -0.8% | `1bfec8c76` | steady |
| dispatch | Clang | 11.27 | 11.39 | -1.0% | `1bfec8c76` | steady |
| arrays | Clang | 4.14 | 4.12 | +0.4% | `1bfec8c76` | steady |
| strings | Clang | 37.54 | 38.29 | -1.9% | `1bfec8c76` | steady |
| geometry | Clang | 8.50 | 8.50 | -0.0% | `1bfec8c76` | steady |
| scene | Clang | 17.99 | 18.08 | -0.5% | `1bfec8c76` | steady |

## Toolchains

- cppgm: cppgm 0.13.10 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and build flags](metadata.json) · [Full-build observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[Shared comparison tables](standard/summary.md) · [Versioned records](standard/records.json) · [CI run and artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349)
