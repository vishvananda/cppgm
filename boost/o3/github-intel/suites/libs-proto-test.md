# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.445023 | 1.185505 | 1.355377 | 0.002158 | 0.002076 | 0.002507 |
| constrained_ops.test | RUN | 0.520804 | 1.270519 | 1.523590 | 0.001880 | 0.002133 | 0.002055 |
| cpp-next_bug.test | RUN | 0.514266 | 1.365159 | 1.560953 | 0.001918 | 0.002248 | 0.002552 |
| deep_copy.test | RUN | 0.434268 | 1.220917 | 1.383287 | 0.002060 | 0.001870 | 0.001950 |
| display_expr.test | RUN | 0.526253 | 1.512555 | 1.659716 | 0.002132 | 0.002085 | 0.002114 |
| deduce_domain.test | RUN | 0.415847 | 1.052453 | 1.249177 | 0.002221 | 0.002028 | 0.002440 |
| env_var.test | RUN | 0.571805 | 2.653505 | 1.982109 | 0.002365 | 0.002529 | 0.002488 |
| examples.test | RUN | 0.547507 | 1.674628 | 1.854228 | 0.002049 | 0.001952 | 0.001984 |
| external_transforms.test | RUN | 0.533968 | 1.447971 | 1.648499 | 0.002062 | 0.002253 | 0.002364 |
| lambda.test | RUN | 0.519609 | 1.454588 | 1.683049 | 0.002058 | 0.002414 | 0.002224 |
| make_expr.test | RUN | 0.532869 | 2.447174 | 1.784614 | 0.002575 | 0.002727 | 0.002703 |
| matches.test | RUN | 0.461273 | 1.196843 | 1.426923 | 0.002334 | 0.002185 | 0.002034 |
| flatten.test | RUN | 0.901191 | 3.583429 | 3.612635 | 0.002250 | 0.002574 | 0.002365 |
| switch.test | RUN | 0.455297 | 1.200943 | 1.342428 | 0.002270 | 0.002400 | 0.002136 |
| toy_spirit.test | RUN | 0.514453 | 1.537128 | 1.737933 | 0.002560 | 0.002056 | 0.002087 |
| toy_spirit2.test | RUN | 0.547720 | 1.639062 | 1.838808 | 0.002247 | 0.002259 | 0.001904 |
| make.test | RUN | 0.452310 | 1.540566 | 1.329142 | 0.002318 | 0.002545 | 0.002446 |
| mem_ptr.test | RUN | 0.575816 | 2.581003 | 2.001137 | 0.002458 | 0.002750 | 0.002398 |
| mpl.test | RUN | 0.500338 | 1.267158 | 1.485301 | 0.001889 | 0.002534 | 0.002073 |
| noinvoke.test | RUN | 0.431586 | 1.076673 | 1.214453 | 0.002093 | 0.002319 | 0.002488 |
| pack_expansion.test | RUN | 0.467683 | 1.543364 | 1.475340 | 0.001666 | 0.001648 | 0.001649 |
| protect.test | RUN | 0.408296 | 1.054800 | 1.066032 | 0.001684 | 0.001593 | 0.001704 |
| bug2407.test | COMPILE | 0.383083 | 0.754751 | 0.910135 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.994× | 0.994×, 0.994× | 0.998× |
| clang | 0.977× | 0.973×, 0.980× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001290s | 0.001291s | 0.001273s | byte equality observed |
| constrained_ops.test | 10 | 0.001294s | 0.001253s | 0.001248s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001265s | 0.001235s | 0.001214s | byte equality observed |
| deduce_domain.test | 10 | 0.001259s | 0.001248s | 0.001236s | byte equality observed |
| deep_copy.test | 10 | 0.001246s | 0.001290s | 0.001223s | byte equality observed |
| display_expr.test | 10 | 0.001268s | 0.001271s | 0.001250s | byte equality observed |
| env_var.test | 10 | 0.001358s | 0.001380s | 0.001349s | byte equality observed |
| examples.test | 10 | 0.001289s | 0.001255s | 0.001253s | byte equality observed |
| external_transforms.test | 10 | 0.001273s | 0.001224s | 0.001229s | byte equality observed |
| flatten.test | 10 | 0.001288s | 0.001266s | 0.001250s | byte equality observed |
| lambda.test | 10 | 0.001263s | 0.001252s | 0.001204s | byte equality observed |
| make.test | 10 | 0.001300s | 0.001291s | 0.001261s | byte equality observed |
| make_expr.test | 10 | 0.001383s | 0.001396s | 0.001368s | byte equality observed |
| matches.test | 10 | 0.001274s | 0.001248s | 0.001239s | byte equality observed |
| mem_ptr.test | 10 | 0.001346s | 0.001378s | 0.001346s | byte equality observed |
| mpl.test | 10 | 0.001282s | 0.001263s | 0.001243s | byte equality observed |
| noinvoke.test | 10 | 0.001250s | 0.001225s | 0.001246s | byte equality observed |
| pack_expansion.test | 10 | 0.001278s | 0.001260s | 0.001233s | byte equality observed |
| protect.test | 10 | 0.001284s | 0.001262s | 0.001250s | byte equality observed |
| switch.test | 10 | 0.001254s | 0.001253s | 0.001201s | byte equality observed |
| toy_spirit.test | 10 | 0.001256s | 0.001259s | 0.001249s | byte equality observed |
| toy_spirit2.test | 10 | 0.001246s | 0.001269s | 0.001228s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
