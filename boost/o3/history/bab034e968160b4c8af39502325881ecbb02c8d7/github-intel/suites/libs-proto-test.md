# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.443649 | 1.872497 | 1.567545 | 0.002438 | 0.005353 | 0.004364 |
| constrained_ops.test | RUN | 0.505817 | 2.506864 | 1.885223 | 0.002088 | 0.005504 | 0.002764 |
| cpp-next_bug.test | RUN | 0.524840 | 2.506829 | 1.902228 | 0.001959 | 0.005012 | 0.004385 |
| deep_copy.test | RUN | 0.434881 | 1.882351 | 1.584138 | 0.002078 | 0.005011 | 0.003777 |
| display_expr.test | RUN | 0.548816 | 2.324228 | 1.892999 | 0.002449 | 0.005481 | 0.003172 |
| deduce_domain.test | RUN | 0.429802 | 1.615435 | 1.445591 | 0.002287 | 0.004640 | 0.003164 |
| env_var.test | RUN | 0.588630 | 3.952974 | 2.288750 | 0.002411 | 0.004547 | 0.002868 |
| examples.test | RUN | 0.562843 | 2.570686 | 2.156667 | 0.002224 | 0.005216 | 0.002076 |
| external_transforms.test | RUN | 0.542276 | 2.130718 | 1.934088 | 0.002255 | 0.004640 | 0.002690 |
| lambda.test | RUN | 0.530409 | 2.200533 | 1.960758 | 0.002283 | 0.004555 | 0.002830 |
| make_expr.test | RUN | 0.541110 | 3.385606 | 2.121677 | 0.002518 | 0.005441 | 0.004943 |
| matches.test | RUN | 0.477239 | 1.747273 | 1.802681 | 0.002246 | 0.004702 | 0.002654 |
| flatten.test | RUN | 0.915011 | 6.063649 | 4.553980 | 0.002088 | 0.006009 | 0.003575 |
| switch.test | RUN | 0.459948 | 1.765106 | 1.637632 | 0.002224 | 0.005769 | 0.002854 |
| toy_spirit.test | RUN | 0.517490 | 2.347740 | 2.190973 | 0.002151 | 0.005635 | 0.004059 |
| toy_spirit2.test | RUN | 0.565895 | 2.616863 | 2.315097 | 0.002074 | 0.005324 | 0.002971 |
| make.test | RUN | 0.436156 | 2.300064 | 1.604911 | 0.002425 | 0.005994 | 0.004895 |
| mem_ptr.test | RUN | 0.581799 | 4.072049 | 2.308598 | 0.002470 | 0.006949 | 0.002836 |
| mpl.test | RUN | 0.513894 | 2.023597 | 1.700368 | 0.002169 | 0.004805 | 0.002402 |
| noinvoke.test | RUN | 0.438910 | 1.697853 | 1.415764 | 0.002144 | 0.006965 | 0.002578 |
| pack_expansion.test | RUN | 0.534331 | 2.478000 | 1.819045 | 0.001571 | 0.003574 | 0.002500 |
| protect.test | RUN | 0.335778 | 1.572380 | 1.128874 | 0.001505 | 0.003946 | 0.001585 |
| bug2407.test | COMPILE | 0.383608 | 1.126805 | 1.030299 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.057× | 1.071×, 1.042× | 1.023× |
| clang | 0.991×† | 1.030×, 0.951× | 1.073× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 8 | 0.001396s | 0.001592s | 0.001275s | byte equality observed |
| constrained_ops.test | 9 | 0.001346s | 0.001496s | 0.001282s | byte equality observed |
| cpp-next_bug.test | 8 | 0.001390s | 0.001520s | 0.001254s | byte equality observed |
| deduce_domain.test | 9 | 0.001406s | 0.001477s | 0.001240s | byte equality observed |
| deep_copy.test | 9 | 0.001416s | 0.001499s | 0.001233s | byte equality observed |
| display_expr.test | 10 | 0.001396s | 0.001520s | 0.001258s | byte equality observed |
| env_var.test | 9 | 0.001500s | 0.001609s | 0.001363s | byte equality observed |
| examples.test | 10 | 0.001336s | 0.001527s | 0.001271s | byte equality observed |
| external_transforms.test | 9 | 0.001325s | 0.001542s | 0.001283s | byte equality observed |
| flatten.test | 8 | 0.001367s | 0.001573s | 0.001317s | byte equality observed |
| lambda.test | 9 | 0.001357s | 0.001473s | 0.001249s | byte equality observed |
| make.test | 9 | 0.001435s | 0.001553s | 0.001318s | byte equality observed |
| make_expr.test | 9 | 0.001488s | 0.001677s | 0.001404s | byte equality observed |
| matches.test | 9 | 0.001368s | 0.001472s | 0.001234s | byte equality observed |
| mem_ptr.test | 9 | 0.001484s | 0.001594s | 0.001331s | byte equality observed |
| mpl.test | 10 | 0.001335s | 0.001547s | 0.001224s | byte equality observed |
| noinvoke.test | 10 | 0.001339s | 0.001473s | 0.001247s | byte equality observed |
| pack_expansion.test | 10 | 0.001371s | 0.001496s | 0.001274s | byte equality observed |
| protect.test | 9 | 0.001392s | 0.001534s | 0.001296s | byte equality observed |
| switch.test | 10 | 0.001331s | 0.001482s | 0.001253s | byte equality observed |
| toy_spirit.test | 10 | 0.001353s | 0.001501s | 0.001292s | byte equality observed |
| toy_spirit2.test | 9 | 0.001375s | 0.001544s | 0.001301s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
