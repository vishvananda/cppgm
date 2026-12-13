# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.423223 | 1.156057 | 1.281479 | 0.001944 | 0.001950 | 0.001733 |
| constrained_ops.test | RUN | 0.489916 | 1.240932 | 1.421068 | 0.001800 | 0.002072 | 0.001755 |
| cpp-next_bug.test | RUN | 0.503224 | 1.334389 | 1.482858 | 0.001803 | 0.001976 | 0.001810 |
| deep_copy.test | RUN | 0.418647 | 1.178704 | 1.322587 | 0.001898 | 0.002045 | 0.001686 |
| display_expr.test | RUN | 0.505651 | 1.487910 | 1.618571 | 0.001960 | 0.001887 | 0.001766 |
| deduce_domain.test | RUN | 0.394716 | 1.010689 | 1.142413 | 0.002010 | 0.001953 | 0.001652 |
| env_var.test | RUN | 0.549516 | 2.563621 | 1.896227 | 0.002002 | 0.002207 | 0.002035 |
| examples.test | RUN | 0.519504 | 1.651515 | 1.753632 | 0.001868 | 0.001713 | 0.001892 |
| external_transforms.test | RUN | 0.502895 | 1.374177 | 1.586273 | 0.002126 | 0.001780 | 0.001863 |
| lambda.test | RUN | 0.499824 | 1.424277 | 1.574917 | 0.001928 | 0.002012 | 0.001872 |
| make_expr.test | RUN | 0.516332 | 2.347938 | 1.713419 | 0.002110 | 0.002363 | 0.002250 |
| matches.test | RUN | 0.447974 | 1.156791 | 1.373848 | 0.001890 | 0.001978 | 0.001922 |
| flatten.test | RUN | 0.850503 | 3.408488 | 3.401731 | 0.001916 | 0.002185 | 0.001844 |
| switch.test | RUN | 0.439198 | 1.178818 | 1.312959 | 0.001743 | 0.001962 | 0.001774 |
| toy_spirit.test | RUN | 0.499661 | 1.480145 | 1.678545 | 0.001893 | 0.002114 | 0.001804 |
| toy_spirit2.test | RUN | 0.533286 | 1.557639 | 1.760759 | 0.001946 | 0.001994 | 0.001760 |
| make.test | RUN | 0.420948 | 1.510323 | 1.330262 | 0.002116 | 0.002158 | 0.002093 |
| mem_ptr.test | RUN | 0.557901 | 2.481545 | 1.924814 | 0.002052 | 0.002184 | 0.001898 |
| mpl.test | RUN | 0.487042 | 1.220375 | 1.405351 | 0.002034 | 0.002247 | 0.001748 |
| noinvoke.test | RUN | 0.402353 | 1.040226 | 1.170676 | 0.001810 | 0.002044 | 0.001716 |
| pack_expansion.test | RUN | 0.490811 | 1.540451 | 1.579217 | 0.001490 | 0.002128 | 0.001784 |
| protect.test | RUN | 0.373650 | 1.046013 | 0.839353 | 0.001412 | 0.001384 | 0.001336 |
| bug2407.test | COMPILE | 0.270364 | 0.655859 | 0.791418 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 0.992×, 1.006× | 1.009× |
| clang | 0.978× | 0.977×, 0.980× | 0.991× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001254s | 0.001286s | 0.001253s | byte equality observed |
| constrained_ops.test | 10 | 0.001246s | 0.001240s | 0.001236s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001232s | 0.001221s | 0.001229s | byte equality observed |
| deduce_domain.test | 10 | 0.001229s | 0.001224s | 0.001223s | byte equality observed |
| deep_copy.test | 10 | 0.001229s | 0.001233s | 0.001220s | byte equality observed |
| display_expr.test | 10 | 0.001225s | 0.001230s | 0.001222s | byte equality observed |
| env_var.test | 10 | 0.001357s | 0.001350s | 0.001294s | byte equality observed |
| examples.test | 10 | 0.001278s | 0.001240s | 0.001205s | byte equality observed |
| external_transforms.test | 10 | 0.001231s | 0.001280s | 0.001229s | byte equality observed |
| flatten.test | 10 | 0.001276s | 0.001295s | 0.001231s | byte equality observed |
| lambda.test | 10 | 0.001225s | 0.001214s | 0.001240s | byte equality observed |
| make.test | 10 | 0.001297s | 0.001284s | 0.001284s | byte equality observed |
| make_expr.test | 10 | 0.001373s | 0.001374s | 0.001361s | byte equality observed |
| matches.test | 10 | 0.001276s | 0.001243s | 0.001183s | byte equality observed |
| mem_ptr.test | 10 | 0.001347s | 0.001315s | 0.001340s | byte equality observed |
| mpl.test | 10 | 0.001263s | 0.001216s | 0.001200s | byte equality observed |
| noinvoke.test | 10 | 0.001231s | 0.001191s | 0.001205s | byte equality observed |
| pack_expansion.test | 10 | 0.001256s | 0.001247s | 0.001210s | byte equality observed |
| protect.test | 10 | 0.001254s | 0.001223s | 0.001221s | byte equality observed |
| switch.test | 10 | 0.001221s | 0.001224s | 0.001218s | byte equality observed |
| toy_spirit.test | 10 | 0.001231s | 0.001207s | 0.001233s | byte equality observed |
| toy_spirit2.test | 10 | 0.001249s | 0.001252s | 0.001226s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
