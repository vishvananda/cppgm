# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.445061 | 1.067685 | 1.179408 | 0.002908 | 0.002946 | 0.002560 |
| constrained_ops.test | RUN | 0.494356 | 1.108416 | 1.277131 | 0.002931 | 0.002816 | 0.002607 |
| cpp-next_bug.test | RUN | 0.504474 | 1.241918 | 1.371341 | 0.002623 | 0.002669 | 0.002563 |
| deep_copy.test | RUN | 0.440998 | 1.059534 | 1.104667 | 0.002694 | 0.002638 | 0.002644 |
| display_expr.test | RUN | 0.509769 | 1.309125 | 1.355376 | 0.002622 | 0.002403 | 0.002527 |
| deduce_domain.test | RUN | 0.421633 | 0.923108 | 1.003159 | 0.002631 | 0.002616 | 0.002360 |
| env_var.test | RUN | 0.551599 | 2.270750 | 1.593234 | 0.003129 | 0.002988 | 0.003136 |
| examples.test | RUN | 0.536495 | 1.450599 | 1.511121 | 0.002633 | 0.002798 | 0.002738 |
| external_transforms.test | RUN | 0.517600 | 1.272751 | 1.349996 | 0.003001 | 0.002576 | 0.002807 |
| lambda.test | RUN | 0.514140 | 1.292580 | 1.353886 | 0.002761 | 0.002956 | 0.002259 |
| make_expr.test | RUN | 0.516163 | 2.105635 | 1.481528 | 0.003564 | 0.003798 | 0.003426 |
| matches.test | RUN | 0.467738 | 1.059114 | 1.182659 | 0.003046 | 0.002497 | 0.002776 |
| flatten.test | RUN | 0.844828 | 3.070719 | 2.992422 | 0.003139 | 0.003032 | 0.002690 |
| switch.test | RUN | 0.455246 | 1.069187 | 1.145491 | 0.002647 | 0.002769 | 0.002655 |
| toy_spirit.test | RUN | 0.504334 | 1.348121 | 1.457705 | 0.002811 | 0.003040 | 0.002754 |
| toy_spirit2.test | RUN | 0.542503 | 1.415116 | 1.602916 | 0.002590 | 0.002547 | 0.002384 |
| make.test | RUN | 0.454967 | 1.356368 | 1.166309 | 0.003468 | 0.003037 | 0.003152 |
| mem_ptr.test | RUN | 0.570565 | 2.204603 | 1.683118 | 0.003265 | 0.003664 | 0.003206 |
| mpl.test | RUN | 0.497937 | 1.126232 | 1.227188 | 0.002766 | 0.002946 | 0.002817 |
| noinvoke.test | RUN | 0.446858 | 0.903964 | 1.017644 | 0.002899 | 0.002826 | 0.002426 |
| pack_expansion.test | RUN | 0.521561 | 1.353373 | 1.361898 | 0.002578 | 0.002304 | 0.002813 |
| protect.test | RUN | 0.329671 | 0.997379 | 0.858116 | 0.002382 | 0.002155 | 0.002043 |
| bug2407.test | COMPILE | 0.385619 | 0.704940 | 0.590854 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 1.001×, 0.956× | 0.990× |
| clang | 0.945× | 0.951×, 0.940× | 1.008× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001647s | 0.001532s | 0.001657s | byte equality observed |
| constrained_ops.test | 10 | 0.001611s | 0.001606s | 0.001645s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001585s | 0.001540s | 0.001620s | byte equality observed |
| deduce_domain.test | 10 | 0.001602s | 0.001531s | 0.001605s | byte equality observed |
| deep_copy.test | 10 | 0.001681s | 0.001546s | 0.001604s | byte equality observed |
| display_expr.test | 10 | 0.001628s | 0.001540s | 0.001620s | byte equality observed |
| env_var.test | 10 | 0.001936s | 0.001836s | 0.001913s | byte equality observed |
| examples.test | 10 | 0.001652s | 0.001535s | 0.001666s | byte equality observed |
| external_transforms.test | 10 | 0.001695s | 0.001577s | 0.001692s | byte equality observed |
| flatten.test | 10 | 0.001700s | 0.001623s | 0.001694s | byte equality observed |
| lambda.test | 10 | 0.001640s | 0.001557s | 0.001638s | byte equality observed |
| make.test | 10 | 0.001835s | 0.001654s | 0.001768s | byte equality observed |
| make_expr.test | 10 | 0.002061s | 0.001895s | 0.002046s | byte equality observed |
| matches.test | 10 | 0.001714s | 0.001522s | 0.001637s | byte equality observed |
| mem_ptr.test | 10 | 0.001948s | 0.001828s | 0.001937s | byte equality observed |
| mpl.test | 10 | 0.001706s | 0.001539s | 0.001622s | byte equality observed |
| noinvoke.test | 10 | 0.001698s | 0.001569s | 0.001637s | byte equality observed |
| pack_expansion.test | 10 | 0.001749s | 0.001653s | 0.001653s | byte equality observed |
| protect.test | 10 | 0.001726s | 0.001591s | 0.001728s | byte equality observed |
| switch.test | 10 | 0.001670s | 0.001555s | 0.001619s | byte equality observed |
| toy_spirit.test | 10 | 0.001637s | 0.001548s | 0.001632s | byte equality observed |
| toy_spirit2.test | 10 | 0.001679s | 0.001529s | 0.001649s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
