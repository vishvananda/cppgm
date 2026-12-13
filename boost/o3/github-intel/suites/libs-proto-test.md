# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.449036 | 1.206533 | 1.373874 | 0.002428 | 0.002343 | 0.001979 |
| constrained_ops.test | RUN | 0.507708 | 1.302149 | 1.504378 | 0.002189 | 0.002118 | 0.002249 |
| cpp-next_bug.test | RUN | 0.521399 | 1.413691 | 1.572573 | 0.002281 | 0.002232 | 0.002160 |
| deep_copy.test | RUN | 0.446667 | 1.244674 | 1.404611 | 0.002045 | 0.002061 | 0.001978 |
| display_expr.test | RUN | 0.531393 | 1.543893 | 1.679486 | 0.002424 | 0.002224 | 0.002277 |
| deduce_domain.test | RUN | 0.426549 | 1.107070 | 1.206180 | 0.002126 | 0.002008 | 0.002010 |
| env_var.test | RUN | 0.573927 | 2.717230 | 1.993099 | 0.002294 | 0.002541 | 0.002544 |
| examples.test | RUN | 0.557867 | 1.754179 | 1.879111 | 0.001977 | 0.002420 | 0.002019 |
| external_transforms.test | RUN | 0.541913 | 1.476729 | 1.648688 | 0.001991 | 0.002201 | 0.002079 |
| lambda.test | RUN | 0.534304 | 1.516190 | 1.662127 | 0.002334 | 0.002485 | 0.002104 |
| make_expr.test | RUN | 0.533108 | 2.492064 | 1.798863 | 0.002318 | 0.002626 | 0.002553 |
| matches.test | RUN | 0.477663 | 1.225288 | 1.439669 | 0.002041 | 0.002307 | 0.002067 |
| flatten.test | RUN | 0.932393 | 3.637596 | 3.629060 | 0.002295 | 0.002394 | 0.002089 |
| switch.test | RUN | 0.460023 | 1.240537 | 1.358706 | 0.002240 | 0.002158 | 0.001981 |
| toy_spirit.test | RUN | 0.527746 | 1.570224 | 1.754358 | 0.002270 | 0.002399 | 0.002103 |
| toy_spirit2.test | RUN | 0.567562 | 1.653273 | 1.871072 | 0.002148 | 0.001971 | 0.002013 |
| make.test | RUN | 0.447170 | 1.585074 | 1.331035 | 0.002444 | 0.002478 | 0.002405 |
| mem_ptr.test | RUN | 0.585205 | 2.574377 | 2.050088 | 0.002295 | 0.002673 | 0.002358 |
| mpl.test | RUN | 0.518476 | 1.283419 | 1.512426 | 0.002334 | 0.002431 | 0.002009 |
| noinvoke.test | RUN | 0.440625 | 1.065269 | 1.257066 | 0.002327 | 0.002292 | 0.002034 |
| pack_expansion.test | RUN | 0.535708 | 1.608217 | 1.656105 | 0.001574 | 0.002439 | 0.002201 |
| protect.test | RUN | 0.336181 | 1.002265 | 0.932067 | 0.001470 | 0.001607 | 0.001604 |
| bug2407.test | COMPILE | 0.398163 | 0.758781 | 0.905840 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.990× | 0.985×, 0.994× | 1.000× |
| clang | 0.972× | 0.972×, 0.973× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001273s | 0.001266s | 0.001209s | byte equality observed |
| constrained_ops.test | 10 | 0.001232s | 0.001212s | 0.001239s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001247s | 0.001204s | 0.001192s | byte equality observed |
| deduce_domain.test | 10 | 0.001249s | 0.001211s | 0.001188s | byte equality observed |
| deep_copy.test | 10 | 0.001240s | 0.001223s | 0.001219s | byte equality observed |
| display_expr.test | 10 | 0.001244s | 0.001240s | 0.001204s | byte equality observed |
| env_var.test | 10 | 0.001346s | 0.001307s | 0.001295s | byte equality observed |
| examples.test | 10 | 0.001295s | 0.001287s | 0.001253s | byte equality observed |
| external_transforms.test | 10 | 0.001222s | 0.001228s | 0.001226s | byte equality observed |
| flatten.test | 10 | 0.001263s | 0.001266s | 0.001273s | byte equality observed |
| lambda.test | 10 | 0.001227s | 0.001216s | 0.001199s | byte equality observed |
| make.test | 10 | 0.001285s | 0.001287s | 0.001250s | byte equality observed |
| make_expr.test | 10 | 0.001377s | 0.001360s | 0.001339s | byte equality observed |
| matches.test | 10 | 0.001265s | 0.001284s | 0.001251s | byte equality observed |
| mem_ptr.test | 10 | 0.001328s | 0.001339s | 0.001318s | byte equality observed |
| mpl.test | 10 | 0.001243s | 0.001253s | 0.001200s | byte equality observed |
| noinvoke.test | 10 | 0.001230s | 0.001195s | 0.001196s | byte equality observed |
| pack_expansion.test | 10 | 0.001246s | 0.001236s | 0.001211s | byte equality observed |
| protect.test | 10 | 0.001267s | 0.001214s | 0.001207s | byte equality observed |
| switch.test | 10 | 0.001239s | 0.001233s | 0.001193s | byte equality observed |
| toy_spirit.test | 10 | 0.001254s | 0.001212s | 0.001215s | byte equality observed |
| toy_spirit2.test | 10 | 0.001250s | 0.001242s | 0.001211s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
