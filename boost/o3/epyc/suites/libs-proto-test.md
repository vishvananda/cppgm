# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.753964 | 1.901462 | 2.601123 | 0.003519 | 0.003666 | 0.003844 |
| constrained_ops.test | RUN | 0.833356 | 1.993761 | 2.897334 | 0.003328 | 0.003908 | 0.003803 |
| cpp-next_bug.test | RUN | 0.849115 | 2.216788 | 2.983843 | 0.003074 | 0.003661 | 0.003797 |
| deep_copy.test | RUN | 0.723359 | 1.882908 | 2.523341 | 0.003222 | 0.003484 | 0.003281 |
| display_expr.test | RUN | 0.859466 | 2.383962 | 3.091055 | 0.003023 | 0.003360 | 0.003746 |
| deduce_domain.test | RUN | 0.698709 | 1.687500 | 2.207805 | 0.003317 | 0.003410 | 0.003670 |
| env_var.test | RUN | 0.942126 | 3.977933 | 3.627036 | 0.004154 | 0.004297 | 0.004763 |
| examples.test | RUN | 0.885318 | 2.527181 | 3.426885 | 0.003371 | 0.003325 | 0.003333 |
| external_transforms.test | RUN | 0.872077 | 2.223921 | 3.144385 | 0.003265 | 0.003456 | 0.003150 |
| lambda.test | RUN | 0.851014 | 2.291983 | 3.089443 | 0.003542 | 0.003562 | 0.003590 |
| make_expr.test | RUN | 0.854621 | 3.630651 | 3.261743 | 0.004441 | 0.005061 | 0.005300 |
| matches.test | RUN | 0.769058 | 1.874041 | 2.706286 | 0.003592 | 0.003675 | 0.003406 |
| flatten.test | RUN | 1.466789 | 5.203310 | 6.444939 | 0.004407 | 0.003687 | 0.003421 |
| switch.test | RUN | 0.768931 | 1.950115 | 2.556116 | 0.003746 | 0.003500 | 0.003877 |
| toy_spirit.test | RUN | 0.853424 | 2.326021 | 3.281245 | 0.003483 | 0.003641 | 0.003780 |
| toy_spirit2.test | RUN | 0.917954 | 2.543332 | 3.364007 | 0.003349 | 0.003512 | 0.003294 |
| make.test | RUN | 0.750305 | 2.448050 | 2.559281 | 0.004002 | 0.003804 | 0.003986 |
| mem_ptr.test | RUN | 0.961187 | 3.786665 | 3.692338 | 0.004177 | 0.004290 | 0.004134 |
| mpl.test | RUN | 0.873258 | 2.029436 | 2.782777 | 0.003550 | 0.003807 | 0.003221 |
| noinvoke.test | RUN | 0.732282 | 1.624721 | 2.351982 | 0.003407 | 0.003526 | 0.003196 |
| pack_expansion.test | RUN | 0.777612 | 2.490450 | 3.097005 | 0.002698 | 0.002680 | 0.003888 |
| protect.test | RUN | 0.642736 | 1.815996 | 1.506552 | 0.002666 | 0.002709 | 0.002735 |
| bug2407.test | COMPILE | 0.610445 | 1.013321 | 1.410665 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.992× | 0.990×, 0.993× | 0.994× |
| clang | 0.981× | 0.975×, 0.987× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 9 | 0.002050s | 0.002053s | 0.002055s | byte equality observed |
| constrained_ops.test | 9 | 0.001974s | 0.001998s | 0.001921s | byte equality observed |
| cpp-next_bug.test | 9 | 0.001976s | 0.002023s | 0.001911s | byte equality observed |
| deduce_domain.test | 9 | 0.002067s | 0.001988s | 0.001931s | byte equality observed |
| deep_copy.test | 9 | 0.001965s | 0.001987s | 0.001929s | byte equality observed |
| display_expr.test | 9 | 0.001990s | 0.001976s | 0.001966s | byte equality observed |
| env_var.test | 8 | 0.002311s | 0.002319s | 0.002291s | byte equality observed |
| examples.test | 9 | 0.002075s | 0.002029s | 0.001967s | byte equality observed |
| external_transforms.test | 9 | 0.002019s | 0.002093s | 0.001945s | byte equality observed |
| flatten.test | 9 | 0.002079s | 0.002057s | 0.001989s | byte equality observed |
| lambda.test | 9 | 0.002011s | 0.002126s | 0.001940s | byte equality observed |
| make.test | 8 | 0.002173s | 0.002223s | 0.002144s | byte equality observed |
| make_expr.test | 8 | 0.002449s | 0.002479s | 0.002423s | byte equality observed |
| matches.test | 9 | 0.002002s | 0.001936s | 0.001970s | byte equality observed |
| mem_ptr.test | 8 | 0.002368s | 0.002361s | 0.002328s | byte equality observed |
| mpl.test | 9 | 0.001938s | 0.002060s | 0.001907s | byte equality observed |
| noinvoke.test | 9 | 0.002019s | 0.001935s | 0.002006s | byte equality observed |
| pack_expansion.test | 9 | 0.002051s | 0.002030s | 0.002037s | byte equality observed |
| protect.test | 9 | 0.002119s | 0.002088s | 0.002033s | byte equality observed |
| switch.test | 9 | 0.001988s | 0.001920s | 0.001925s | byte equality observed |
| toy_spirit.test | 9 | 0.001944s | 0.001963s | 0.001907s | byte equality observed |
| toy_spirit2.test | 9 | 0.002027s | 0.002052s | 0.001973s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
