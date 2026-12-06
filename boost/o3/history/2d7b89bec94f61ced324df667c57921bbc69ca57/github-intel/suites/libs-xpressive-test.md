# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.576230 | 17.349170 | 12.540198 | 0.009160 | 0.010576 | 0.008209 |
| regress_u.test | RUN | 2.748101 | 17.734310 | 12.827000 | 0.009328 | 0.011006 | 0.009025 |
| c_traits.test | RUN | 2.571565 | 17.093477 | 12.035853 | 0.007068 | 0.009137 | 0.006756 |
| c_traits_u.test | RUN | 2.787835 | 17.527860 | 12.397139 | 0.007836 | 0.009843 | 0.007525 |
| test1.test | RUN | 0.907922 | 4.254893 | 3.618875 | 0.002279 | 0.002510 | 0.002149 |
| test2.test | RUN | 1.229254 | 6.181261 | 5.209298 | 0.002202 | 0.002474 | 0.002096 |
| test3.test | RUN | 1.217823 | 6.179909 | 5.340171 | 0.002070 | 0.002578 | 0.002275 |
| test4.test | RUN | 1.059000 | 5.044063 | 4.363116 | 0.002194 | 0.002580 | 0.002201 |
| test5.test | RUN | 1.115796 | 5.475575 | 4.707242 | 0.002100 | 0.002582 | 0.002136 |
| test6.test | RUN | 1.017668 | 4.546018 | 3.976543 | 0.002099 | 0.002076 | 0.002296 |
| test7.test | RUN | 0.966023 | 4.638356 | 3.989865 | 0.002302 | 0.002488 | 0.002120 |
| test8.test | RUN | 0.963570 | 4.466042 | 3.824755 | 0.002036 | 0.002509 | 0.002404 |
| test9.test | RUN | 1.044993 | 4.960555 | 4.432096 | 0.002227 | 0.002576 | 0.002086 |
| test10.test | RUN | 1.039001 | 4.615304 | 4.018889 | 0.002184 | 0.002446 | 0.002133 |
| test11.test | RUN | 0.982641 | 4.479740 | 3.968817 | 0.002116 | 0.002364 | 0.002349 |
| test1u.test | RUN | 0.893311 | 4.205115 | 3.434380 | 0.002557 | 0.002537 | 0.002186 |
| test2u.test | RUN | 1.254058 | 6.299721 | 5.348444 | 0.002608 | 0.002543 | 0.002347 |
| test3u.test | RUN | 1.260932 | 6.460961 | 5.522008 | 0.002245 | 0.002618 | 0.002319 |
| test4u.test | RUN | 1.080547 | 4.981823 | 4.286084 | 0.002582 | 0.002477 | 0.002171 |
| test5u.test | RUN | 1.137382 | 5.512281 | 4.888850 | 0.002347 | 0.002490 | 0.002171 |
| test6u.test | RUN | 1.049193 | 4.634852 | 4.041341 | 0.002232 | 0.002607 | 0.002225 |
| test7u.test | RUN | 1.011677 | 4.834805 | 4.181654 | 0.002360 | 0.002413 | 0.002237 |
| test8u.test | RUN | 0.980066 | 4.470194 | 3.835855 | 0.002284 | 0.002598 | 0.002371 |
| test9u.test | RUN | 1.045106 | 4.836081 | 4.431590 | 0.002122 | 0.002493 | 0.002285 |
| test10u.test | RUN | 1.034418 | 4.581988 | 4.004116 | 0.002384 | 0.002514 | 0.002244 |
| test11u.test | RUN | 1.033101 | 4.613305 | 4.193615 | 0.002467 | 0.002548 | 0.002085 |
| misc1.test | RUN | 1.947841 | 11.929529 | 9.299816 | 0.002958 | 0.002766 | 0.002679 |
| misc2.test | RUN | 1.936370 | 11.130982 | 9.005286 | 0.002331 | 0.002638 | 0.002389 |
| test_format.test | RUN | 2.043554 | 13.800832 | 10.280681 | 0.002465 | 0.002603 | 0.002511 |
| test_cycles.test | RUN | 0.855705 | 4.081560 | 3.260676 | 0.002068 | 0.002390 | 0.002461 |
| test_non_char.test | RUN | 1.694698 | 9.675346 | 7.668437 | 0.002465 | 0.002402 | 0.002399 |
| test_static.test | RUN | 0.822635 | 3.674271 | 2.937785 | 0.002347 | 0.002456 | 0.002169 |
| test_actions.test | RUN | 2.065447 | 11.365290 | 9.421001 | 0.002818 | 0.002829 | 0.002684 |
| test_assert.test | RUN | 1.163552 | 4.866173 | 4.336797 | 0.002145 | 0.002584 | 0.002330 |
| test_assert_with_placeholder.test | RUN | 1.065920 | 4.401065 | 3.830408 | 0.002183 | 0.002344 | 0.002114 |
| test_symbols.test | RUN | 2.107931 | 11.163918 | 10.466059 | 0.002615 | 0.003071 | 0.002589 |
| test_dynamic.test | RUN | 1.325574 | 7.557542 | 5.938178 | 0.002304 | 0.002453 | 0.002250 |
| test_dynamic_grammar.test | RUN | 1.370217 | 8.025322 | 6.421031 | 0.002413 | 0.002593 | 0.002511 |
| test_skip.test | RUN | 1.607809 | 8.186038 | 7.361922 | 0.002256 | 0.002397 | 0.002279 |
| multiple_defs.test | LINK | 2.620923 | 14.637404 | 12.261540 | — | — | — |
| test_basic_regex.test | COMPILE | 0.520487 | 1.121033 | 1.540268 | — | — | — |
| test_match_results.test | COMPILE | 0.345324 | 0.768369 | 1.000756 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.350716 | 0.754123 | 1.014874 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.533554 | 1.249001 | 1.513958 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027314 | 0.050141 | 0.053963 | — | — | — |
| test_regex_error.test | COMPILE | 0.189313 | 0.414141 | 0.551837 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.351124 | 0.768973 | 0.965544 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.525060 | 1.266191 | 1.276934 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.327017 | 0.764275 | 0.960174 | — | — | — |
| test_regex_traits.test | COMPILE | 0.198104 | 0.415610 | 0.521379 | — | — | — |
| test_sub_match.test | COMPILE | 0.154570 | 0.332476 | 0.393014 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.083× | 1.079×, 1.087× | 0.997× |
| clang | 0.967× | 0.975×, 0.960× | 1.010× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 4 | 0.004890s | 0.006398s | 0.004879s | byte equality observed |
| c_traits_u.test | 3 | 0.005311s | 0.006758s | 0.005139s | byte equality observed |
| misc1.test | 10 | 0.001536s | 0.001545s | 0.001493s | byte equality observed |
| misc2.test | 10 | 0.001392s | 0.001365s | 0.001380s | byte equality observed |
| regress.test | 3 | 0.005987s | 0.007204s | 0.005454s | byte equality observed |
| regress_u.test | 3 | 0.006014s | 0.007575s | 0.005827s | byte equality observed |
| test1.test | 10 | 0.001299s | 0.001292s | 0.001246s | byte equality observed |
| test10.test | 10 | 0.001292s | 0.001258s | 0.001254s | byte equality observed |
| test10u.test | 10 | 0.001289s | 0.001308s | 0.001227s | byte equality observed |
| test11.test | 10 | 0.001275s | 0.001314s | 0.001265s | byte equality observed |
| test11u.test | 10 | 0.001302s | 0.001280s | 0.001260s | byte equality observed |
| test1u.test | 10 | 0.001325s | 0.001302s | 0.001271s | byte equality observed |
| test2.test | 10 | 0.001337s | 0.001330s | 0.001307s | byte equality observed |
| test2u.test | 10 | 0.001343s | 0.001344s | 0.001317s | byte equality observed |
| test3.test | 10 | 0.001325s | 0.001383s | 0.001340s | byte equality observed |
| test3u.test | 9 | 0.001339s | 0.001373s | 0.001345s | byte equality observed |
| test4.test | 10 | 0.001299s | 0.001282s | 0.001239s | byte equality observed |
| test4u.test | 10 | 0.001299s | 0.001312s | 0.001269s | byte equality observed |
| test5.test | 10 | 0.001320s | 0.001326s | 0.001267s | byte equality observed |
| test5u.test | 10 | 0.001323s | 0.001335s | 0.001286s | byte equality observed |
| test6.test | 10 | 0.001307s | 0.001280s | 0.001242s | byte equality observed |
| test6u.test | 10 | 0.001297s | 0.001295s | 0.001262s | byte equality observed |
| test7.test | 10 | 0.001308s | 0.001301s | 0.001242s | byte equality observed |
| test7u.test | 10 | 0.001289s | 0.001325s | 0.001269s | byte equality observed |
| test8.test | 10 | 0.001290s | 0.001291s | 0.001242s | byte equality observed |
| test8u.test | 10 | 0.001279s | 0.001281s | 0.001270s | byte equality observed |
| test9.test | 10 | 0.001306s | 0.001306s | 0.001250s | byte equality observed |
| test9u.test | 10 | 0.001313s | 0.001302s | 0.001271s | byte equality observed |
| test_actions.test | 10 | 0.001500s | 0.001547s | 0.001445s | byte equality observed |
| test_assert.test | 10 | 0.001365s | 0.001334s | 0.001327s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001279s | 0.001296s | 0.001239s | byte equality observed |
| test_cycles.test | 10 | 0.001318s | 0.001283s | 0.001287s | byte equality observed |
| test_dynamic.test | 10 | 0.001313s | 0.001310s | 0.001297s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001350s | 0.001338s | 0.001333s | byte equality observed |
| test_format.test | 10 | 0.001356s | 0.001333s | 0.001303s | byte equality observed |
| test_non_char.test | 10 | 0.001304s | 0.001282s | 0.001287s | byte equality observed |
| test_skip.test | 10 | 0.001286s | 0.001273s | 0.001231s | byte equality observed |
| test_static.test | 10 | 0.001275s | 0.001272s | 0.001247s | byte equality observed |
| test_symbols.test | 10 | 0.001449s | 0.001442s | 0.001408s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
