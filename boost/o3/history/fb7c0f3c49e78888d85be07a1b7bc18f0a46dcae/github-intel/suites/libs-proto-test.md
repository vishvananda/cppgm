# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.441857 | 1.158665 | 1.282594 | 0.002120 | 0.002045 | 0.001949 |
| constrained_ops.test | RUN | 0.497622 | 1.257441 | 1.463336 | 0.001823 | 0.002179 | 0.002367 |
| cpp-next_bug.test | RUN | 0.512895 | 1.327194 | 1.505243 | 0.001948 | 0.002032 | 0.002168 |
| deep_copy.test | RUN | 0.426429 | 1.171658 | 1.350196 | 0.002193 | 0.002064 | 0.002231 |
| display_expr.test | RUN | 0.533342 | 1.499560 | 1.611358 | 0.002571 | 0.002078 | 0.002212 |
| deduce_domain.test | RUN | 0.409523 | 1.009486 | 1.223546 | 0.001890 | 0.002053 | 0.001965 |
| env_var.test | RUN | 0.570277 | 2.561965 | 1.928201 | 0.002204 | 0.002253 | 0.002333 |
| examples.test | RUN | 0.538487 | 1.630394 | 1.815185 | 0.002162 | 0.001990 | 0.001996 |
| external_transforms.test | RUN | 0.532916 | 1.384488 | 1.616674 | 0.002151 | 0.001873 | 0.002092 |
| lambda.test | RUN | 0.523131 | 1.425545 | 1.611111 | 0.001993 | 0.002099 | 0.002128 |
| make_expr.test | RUN | 0.512903 | 2.391348 | 1.734913 | 0.002506 | 0.002373 | 0.002271 |
| matches.test | RUN | 0.457848 | 1.162368 | 1.403837 | 0.002046 | 0.001804 | 0.002022 |
| flatten.test | RUN | 0.902756 | 3.439073 | 3.479005 | 0.002329 | 0.002256 | 0.002243 |
| switch.test | RUN | 0.443636 | 1.160687 | 1.311776 | 0.002212 | 0.002108 | 0.002066 |
| toy_spirit.test | RUN | 0.515668 | 1.488262 | 1.708189 | 0.002214 | 0.002060 | 0.002091 |
| toy_spirit2.test | RUN | 0.549845 | 1.597768 | 1.844580 | 0.002000 | 0.002055 | 0.002025 |
| make.test | RUN | 0.437835 | 1.510780 | 1.310270 | 0.002407 | 0.002309 | 0.002140 |
| mem_ptr.test | RUN | 0.570199 | 2.478464 | 1.924853 | 0.002476 | 0.002296 | 0.002173 |
| mpl.test | RUN | 0.507923 | 1.211548 | 1.473729 | 0.001979 | 0.002182 | 0.002192 |
| noinvoke.test | RUN | 0.430802 | 1.057001 | 1.193554 | 0.002056 | 0.001978 | 0.001956 |
| pack_expansion.test | RUN | 0.456469 | 1.549446 | 1.473519 | 0.001955 | 0.002369 | 0.001533 |
| protect.test | RUN | 0.416531 | 1.080927 | 1.045668 | 0.001671 | 0.001513 | 0.001518 |
| bug2407.test | COMPILE | 0.394450 | 0.651484 | 0.869184 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.995×, 0.990× | 1.004× |
| clang | 0.978× | 0.986×, 0.971× | 1.026× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001302s | 0.001300s | 0.001235s | byte equality observed |
| constrained_ops.test | 10 | 0.001292s | 0.001218s | 0.001255s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001245s | 0.001244s | 0.001223s | byte equality observed |
| deduce_domain.test | 10 | 0.001252s | 0.001232s | 0.001246s | byte equality observed |
| deep_copy.test | 10 | 0.001257s | 0.001254s | 0.001242s | byte equality observed |
| display_expr.test | 10 | 0.001276s | 0.001242s | 0.001225s | byte equality observed |
| env_var.test | 10 | 0.001359s | 0.001337s | 0.001314s | byte equality observed |
| examples.test | 10 | 0.001285s | 0.001269s | 0.001275s | byte equality observed |
| external_transforms.test | 10 | 0.001267s | 0.001262s | 0.001241s | byte equality observed |
| flatten.test | 10 | 0.001276s | 0.001255s | 0.001284s | byte equality observed |
| lambda.test | 10 | 0.001261s | 0.001216s | 0.001218s | byte equality observed |
| make.test | 10 | 0.001333s | 0.001302s | 0.001282s | byte equality observed |
| make_expr.test | 10 | 0.001415s | 0.001424s | 0.001370s | byte equality observed |
| matches.test | 10 | 0.001262s | 0.001260s | 0.001245s | byte equality observed |
| mem_ptr.test | 10 | 0.001350s | 0.001345s | 0.001311s | byte equality observed |
| mpl.test | 10 | 0.001274s | 0.001283s | 0.001246s | byte equality observed |
| noinvoke.test | 10 | 0.001263s | 0.001225s | 0.001245s | byte equality observed |
| pack_expansion.test | 10 | 0.001261s | 0.001275s | 0.001258s | byte equality observed |
| protect.test | 10 | 0.001260s | 0.001239s | 0.001241s | byte equality observed |
| switch.test | 10 | 0.001250s | 0.001238s | 0.001246s | byte equality observed |
| toy_spirit.test | 10 | 0.001252s | 0.001262s | 0.001234s | byte equality observed |
| toy_spirit2.test | 10 | 0.001266s | 0.001256s | 0.001244s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
