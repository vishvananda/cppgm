# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.455045 | 1.179386 | 1.300053 | 0.002376 | 0.002132 | 0.002144 |
| constrained_ops.test | RUN | 0.503973 | 1.279939 | 1.489195 | 0.002248 | 0.002042 | 0.002017 |
| cpp-next_bug.test | RUN | 0.518174 | 1.363035 | 1.608325 | 0.002087 | 0.002053 | 0.001848 |
| deep_copy.test | RUN | 0.444309 | 1.191250 | 1.311616 | 0.002067 | 0.002021 | 0.001826 |
| display_expr.test | RUN | 0.526159 | 1.531564 | 1.627275 | 0.002115 | 0.001995 | 0.001909 |
| deduce_domain.test | RUN | 0.425865 | 1.038880 | 1.195661 | 0.002306 | 0.001952 | 0.001900 |
| env_var.test | RUN | 0.570021 | 2.624181 | 1.966667 | 0.002220 | 0.002317 | 0.002292 |
| examples.test | RUN | 0.550061 | 1.691265 | 1.822565 | 0.002205 | 0.002008 | 0.001979 |
| external_transforms.test | RUN | 0.533315 | 1.423195 | 1.634542 | 0.002186 | 0.002049 | 0.001970 |
| lambda.test | RUN | 0.527414 | 1.478642 | 1.647965 | 0.002132 | 0.002086 | 0.001820 |
| make_expr.test | RUN | 0.521048 | 2.439078 | 1.732897 | 0.002490 | 0.002726 | 0.002366 |
| matches.test | RUN | 0.468393 | 1.196373 | 1.419647 | 0.002054 | 0.001888 | 0.001981 |
| flatten.test | RUN | 0.913826 | 3.568836 | 3.537468 | 0.002218 | 0.002067 | 0.001991 |
| switch.test | RUN | 0.454943 | 1.204438 | 1.344923 | 0.002177 | 0.002225 | 0.001910 |
| toy_spirit.test | RUN | 0.512949 | 1.554580 | 1.703406 | 0.002383 | 0.002260 | 0.001993 |
| toy_spirit2.test | RUN | 0.549550 | 1.620798 | 1.871810 | 0.002011 | 0.001987 | 0.002110 |
| make.test | RUN | 0.455898 | 1.535376 | 1.327929 | 0.002286 | 0.002350 | 0.002152 |
| mem_ptr.test | RUN | 0.573161 | 2.567051 | 1.910472 | 0.002288 | 0.002368 | 0.002158 |
| mpl.test | RUN | 0.500322 | 1.229088 | 1.450742 | 0.002057 | 0.002119 | 0.001751 |
| noinvoke.test | RUN | 0.428326 | 1.081316 | 1.181521 | 0.002022 | 0.002141 | 0.001899 |
| pack_expansion.test | RUN | 0.528148 | 1.574051 | 1.484449 | 0.001572 | 0.002308 | 0.001407 |
| protect.test | RUN | 0.406786 | 1.076895 | 0.991815 | 0.001720 | 0.001501 | 0.001441 |
| bug2407.test | COMPILE | 0.346301 | 0.683963 | 0.875406 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.998× | 0.998×, 0.997× | 1.009× |
| clang | 0.967× | 0.971×, 0.962× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001276s | 0.001279s | 0.001240s | byte equality observed |
| constrained_ops.test | 10 | 0.001272s | 0.001249s | 0.001196s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001268s | 0.001228s | 0.001222s | byte equality observed |
| deduce_domain.test | 10 | 0.001244s | 0.001259s | 0.001224s | byte equality observed |
| deep_copy.test | 10 | 0.001256s | 0.001229s | 0.001201s | byte equality observed |
| display_expr.test | 10 | 0.001254s | 0.001249s | 0.001223s | byte equality observed |
| env_var.test | 10 | 0.001355s | 0.001333s | 0.001305s | byte equality observed |
| examples.test | 10 | 0.001280s | 0.001270s | 0.001224s | byte equality observed |
| external_transforms.test | 10 | 0.001248s | 0.001256s | 0.001209s | byte equality observed |
| flatten.test | 10 | 0.001274s | 0.001259s | 0.001233s | byte equality observed |
| lambda.test | 10 | 0.001250s | 0.001211s | 0.001184s | byte equality observed |
| make.test | 10 | 0.001301s | 0.001307s | 0.001236s | byte equality observed |
| make_expr.test | 10 | 0.001382s | 0.001372s | 0.001346s | byte equality observed |
| matches.test | 10 | 0.001262s | 0.001280s | 0.001257s | byte equality observed |
| mem_ptr.test | 10 | 0.001354s | 0.001338s | 0.001305s | byte equality observed |
| mpl.test | 10 | 0.001228s | 0.001230s | 0.001237s | byte equality observed |
| noinvoke.test | 10 | 0.001226s | 0.001236s | 0.001199s | byte equality observed |
| pack_expansion.test | 10 | 0.001236s | 0.001250s | 0.001220s | byte equality observed |
| protect.test | 10 | 0.001262s | 0.001235s | 0.001235s | byte equality observed |
| switch.test | 10 | 0.001244s | 0.001240s | 0.001187s | byte equality observed |
| toy_spirit.test | 10 | 0.001242s | 0.001272s | 0.001204s | byte equality observed |
| toy_spirit2.test | 10 | 0.001226s | 0.001246s | 0.001204s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
