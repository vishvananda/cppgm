# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.426931 | 1.164531 | 1.279881 | 0.002052 | 0.002094 | 0.001812 |
| constrained_ops.test | RUN | 0.491306 | 1.248663 | 1.420065 | 0.001906 | 0.001911 | 0.001771 |
| cpp-next_bug.test | RUN | 0.494557 | 1.315404 | 1.474784 | 0.001801 | 0.001828 | 0.001758 |
| deep_copy.test | RUN | 0.418426 | 1.168659 | 1.313125 | 0.001977 | 0.001822 | 0.001831 |
| display_expr.test | RUN | 0.514076 | 1.491994 | 1.527262 | 0.001992 | 0.001868 | 0.001743 |
| deduce_domain.test | RUN | 0.402357 | 0.998389 | 1.190280 | 0.002230 | 0.001784 | 0.001778 |
| env_var.test | RUN | 0.548057 | 2.539562 | 1.887348 | 0.001972 | 0.002005 | 0.001983 |
| examples.test | RUN | 0.515421 | 1.620529 | 1.739074 | 0.001999 | 0.001800 | 0.001725 |
| external_transforms.test | RUN | 0.512459 | 1.383933 | 1.583633 | 0.002098 | 0.001848 | 0.001908 |
| lambda.test | RUN | 0.500503 | 1.424743 | 1.564028 | 0.002012 | 0.001990 | 0.001747 |
| make_expr.test | RUN | 0.496020 | 2.388283 | 1.697803 | 0.002063 | 0.002343 | 0.002233 |
| matches.test | RUN | 0.443666 | 1.144350 | 1.359498 | 0.002060 | 0.001884 | 0.001842 |
| flatten.test | RUN | 0.851487 | 3.353688 | 3.397830 | 0.002086 | 0.002135 | 0.001828 |
| switch.test | RUN | 0.439207 | 1.166356 | 1.264506 | 0.002107 | 0.001991 | 0.001683 |
| toy_spirit.test | RUN | 0.493830 | 1.489800 | 1.700624 | 0.002037 | 0.002169 | 0.001862 |
| toy_spirit2.test | RUN | 0.526434 | 1.561268 | 1.748845 | 0.001913 | 0.002000 | 0.001810 |
| make.test | RUN | 0.427516 | 1.513887 | 1.264008 | 0.002089 | 0.002199 | 0.001932 |
| mem_ptr.test | RUN | 0.554998 | 2.483333 | 1.958100 | 0.002165 | 0.002326 | 0.002159 |
| mpl.test | RUN | 0.487936 | 1.211656 | 1.401583 | 0.002018 | 0.002009 | 0.001628 |
| noinvoke.test | RUN | 0.414334 | 1.026953 | 1.141368 | 0.001833 | 0.002016 | 0.001809 |
| pack_expansion.test | RUN | 0.508447 | 1.560426 | 1.576831 | 0.001552 | 0.002176 | 0.001831 |
| protect.test | RUN | 0.363696 | 1.068576 | 0.984088 | 0.001457 | 0.001450 | 0.001356 |
| bug2407.test | COMPILE | 0.311183 | 0.680692 | 0.708694 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.986× | 0.990×, 0.982× | 0.991× |
| clang | 0.977× | 0.971×, 0.983× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001294s | 0.001269s | 0.001230s | byte equality observed |
| constrained_ops.test | 10 | 0.001259s | 0.001209s | 0.001265s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001264s | 0.001238s | 0.001219s | byte equality observed |
| deduce_domain.test | 10 | 0.001247s | 0.001246s | 0.001233s | byte equality observed |
| deep_copy.test | 10 | 0.001250s | 0.001241s | 0.001211s | byte equality observed |
| display_expr.test | 10 | 0.001276s | 0.001274s | 0.001228s | byte equality observed |
| env_var.test | 10 | 0.001351s | 0.001385s | 0.001311s | byte equality observed |
| examples.test | 10 | 0.001297s | 0.001236s | 0.001272s | byte equality observed |
| external_transforms.test | 10 | 0.001260s | 0.001248s | 0.001221s | byte equality observed |
| flatten.test | 10 | 0.001279s | 0.001275s | 0.001254s | byte equality observed |
| lambda.test | 10 | 0.001248s | 0.001249s | 0.001222s | byte equality observed |
| make.test | 10 | 0.001321s | 0.001284s | 0.001279s | byte equality observed |
| make_expr.test | 10 | 0.001386s | 0.001376s | 0.001371s | byte equality observed |
| matches.test | 10 | 0.001280s | 0.001252s | 0.001252s | byte equality observed |
| mem_ptr.test | 10 | 0.001354s | 0.001344s | 0.001304s | byte equality observed |
| mpl.test | 10 | 0.001285s | 0.001245s | 0.001260s | byte equality observed |
| noinvoke.test | 10 | 0.001248s | 0.001222s | 0.001198s | byte equality observed |
| pack_expansion.test | 10 | 0.001272s | 0.001240s | 0.001237s | byte equality observed |
| protect.test | 10 | 0.001282s | 0.001265s | 0.001254s | byte equality observed |
| switch.test | 10 | 0.001260s | 0.001233s | 0.001222s | byte equality observed |
| toy_spirit.test | 10 | 0.001256s | 0.001231s | 0.001252s | byte equality observed |
| toy_spirit2.test | 10 | 0.001257s | 0.001255s | 0.001242s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
