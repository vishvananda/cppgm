# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.097899 | 0.223473 | 0.279794 | 0.001347 | 0.000594 | 0.001176 |
| variant_size.test | RUN | 0.160136 | 0.541002 | 0.539863 | 0.001246 | 0.001450 | 0.001186 |
| variant_alternative.test | RUN | 0.222521 | 1.786965 | 0.947099 | 0.001270 | 0.001457 | 0.001108 |
| variant_holds_alternative.test | RUN | 0.153741 | 0.403940 | 0.533382 | 0.001328 | 0.001454 | 0.001121 |
| variant_holds_alternative_cx.test | COMPILE | 0.098229 | 0.233485 | 0.295933 | — | — | — |
| variant_get_by_index.test | RUN | 0.254913 | 1.971859 | 1.159208 | 0.001592 | 0.001447 | 0.001124 |
| variant_get_by_index_cx.test | COMPILE | 0.101264 | 0.239183 | 0.312480 | — | — | — |
| variant_get_by_type.test | RUN | 0.261711 | 2.085602 | 1.244987 | 0.001434 | 0.001468 | 0.001216 |
| variant_get_by_type_cx.test | COMPILE | 0.092649 | 0.205667 | 0.254551 | — | — | — |
| variant_default_construct.test | RUN | 0.247006 | 1.523185 | 1.012132 | 0.001398 | 0.001126 | 0.001092 |
| variant_default_construct_cx.test | COMPILE | 0.101624 | 0.233572 | 0.283849 | — | — | — |
| variant_copy_construct.test | RUN | 0.389151 | 2.567400 | 1.799203 | 0.001274 | 0.001385 | 0.001183 |
| variant_copy_construct_cx.test | COMPILE | 0.117382 | 0.263415 | 0.355429 | — | — | — |
| variant_move_construct.test | RUN | 0.356909 | 2.213193 | 1.667776 | 0.001228 | 0.001398 | 0.001101 |
| variant_move_construct_cx.test | COMPILE | 0.089142 | 0.213675 | 0.255424 | — | — | — |
| variant_value_construct.test | RUN | 0.188560 | 0.552240 | 0.680991 | 0.001200 | 0.001347 | 0.001219 |
| variant_value_construct_cx.test | COMPILE | 0.102791 | 0.247820 | 0.303919 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.196401 | 0.553798 | 0.700214 | 0.001267 | 0.001214 | 0.001066 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.109005 | 0.242623 | 0.313000 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.191517 | 0.551310 | 0.669519 | 0.001282 | 0.001474 | 0.001060 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.102705 | 0.248063 | 0.319675 | — | — | — |
| variant_copy_assign.test | RUN | 0.267028 | 1.766184 | 1.101462 | 0.001226 | 0.001325 | 0.001230 |
| variant_copy_assign_cx.test | COMPILE | 0.092958 | 0.210985 | 0.252796 | — | — | — |
| variant_move_assign.test | RUN | 0.263967 | 1.764449 | 1.074972 | 0.001226 | 0.001355 | 0.001058 |
| variant_move_assign_cx.test | COMPILE | 0.091087 | 0.207932 | 0.254021 | — | — | — |
| variant_value_assign.test | RUN | 0.196775 | 0.609210 | 0.744409 | 0.001229 | 0.001426 | 0.001051 |
| variant_value_assign_cx.test | COMPILE | 0.090102 | 0.209915 | 0.259802 | — | — | — |
| variant_emplace_index.test | RUN | 0.225585 | 0.705695 | 0.823569 | 0.001191 | 0.001433 | 0.001213 |
| variant_emplace_index_cx.test | COMPILE | 0.092427 | 0.208584 | 0.245457 | — | — | — |
| variant_emplace_type.test | RUN | 0.201565 | 0.610830 | 0.728720 | 0.001431 | 0.001442 | 0.001098 |
| variant_emplace_type_cx.test | COMPILE | 0.090043 | 0.205012 | 0.248890 | — | — | — |
| variant_swap.test | RUN | 0.210834 | 0.759447 | 0.788194 | 0.001186 | 0.001425 | 0.001049 |
| variant_eq_ne.test | RUN | 0.170105 | 0.452718 | 0.568842 | 0.001266 | 0.001535 | 0.001074 |
| variant_eq_ne_cx.test | COMPILE | 0.090225 | 0.206010 | 0.243470 | — | — | — |
| variant_lt_gt.test | RUN | 0.175364 | 0.519839 | 0.585806 | 0.001433 | 0.001472 | 0.001098 |
| variant_lt_gt_cx.test | COMPILE | 0.094348 | 0.209406 | 0.253893 | — | — | — |
| variant_destroy.test | RUN | 0.180821 | 0.511008 | 0.609132 | 0.001338 | 0.001441 | 0.001141 |
| variant_visit.test | RUN | 1.106238 | 4.026213 | 10.399801 | 0.001225 | 0.001386 | 0.001067 |
| variant_convert_construct.test | RUN | 0.221809 | 0.672322 | 0.851276 | 0.001407 | 0.001479 | 0.001109 |
| variant_subset.test | RUN | 0.228971 | 0.745827 | 0.916703 | 0.001280 | 0.001424 | 0.001189 |
| variant_valueless.test | RUN | 0.164791 | 0.455061 | 0.584239 | 0.001239 | 0.001364 | 0.001159 |
| variant_copy_construct_throw.test | RUN | 0.129581 | 0.342399 | 0.419381 | 0.001364 | 0.001355 | 0.001102 |
| variant_move_construct_throw.test | RUN | 0.129749 | 0.344214 | 0.415858 | 0.001253 | 0.001431 | 0.001203 |
| variant_convert_construct_throw.test | RUN | 0.138462 | 0.365405 | 0.442563 | 0.001228 | 0.001192 | 0.001089 |
| variant_copy_assign_throw.test | RUN | 0.130153 | 0.327385 | 0.417062 | 0.001312 | 0.001402 | 0.001047 |
| variant_move_assign_throw.test | RUN | 0.131451 | 0.327052 | 0.413238 | 0.001193 | 0.001518 | 0.001043 |
| variant_get_by_index_nx.test | RUN | 0.318880 | 1.639185 | 1.112105 | 0.001377 | 0.001341 | 0.001164 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.104085 | 0.238749 | 0.290719 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.322210 | 1.852372 | 1.188822 | 0.001198 | 0.001330 | 0.001217 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.090520 | 0.210374 | 0.255747 | — | — | — |
| variant_subset_nx.test | RUN | 0.237387 | 0.711222 | 0.900788 | 0.001392 | 0.001306 | 0.000972 |
| variant_hash.test | RUN | 0.236185 | 0.815890 | 0.819340 | 0.001353 | 0.001319 | 0.001097 |
| variant_trivial.test | RUN | 1.322373 | 4.660750 | 6.048921 | 0.001309 | 0.001469 | 0.001209 |
| variant_special.test | RUN | 1.293620 | 4.976166 | 6.496783 | 0.001409 | 0.001502 | 0.001167 |
| variant_visit_derived.test | RUN | 0.159956 | 0.423355 | 0.612357 | 0.001393 | 0.001440 | 0.001238 |
| variant_many_types.test | RUN | 1.447440 | 6.359776 | 8.468894 | 0.001230 | 0.001440 | 0.001077 |
| variant_visit_r.test | RUN | 0.602973 | 1.973645 | 3.428912 | 0.001244 | 0.001210 | 0.000954 |
| variant_derived_construct.test | COMPILE | 0.093023 | 0.203725 | 0.256441 | — | — | — |
| variant_visit_by_index.test | RUN | 0.208750 | 0.543910 | 0.794958 | 0.001280 | 0.001279 | 0.001060 |
| variant_ostream_insert.test | RUN | 0.155974 | 0.473557 | 0.537930 | 0.001131 | 0.001365 | 0.001113 |
| is_output_streamable.test | RUN | 0.199525 | 0.930370 | 0.723526 | 0.001103 | 0.001449 | 0.001132 |
| variant_json_value_from.test | RUN | 0.294209 | 0.757951 | 0.922159 | 0.001416 | 0.001504 | 0.001107 |
| variant_json_value_to.test | RUN | 0.364868 | 1.041734 | 1.254688 | 0.001394 | 0.001425 | 0.001190 |
| variant_uses_double_storage.test | COMPILE | 0.098642 | 0.220349 | 0.299889 | — | — | — |
| variant_derived_construct2.test | RUN | 0.132193 | 0.364536 | 0.452275 | 0.001136 | 0.001309 | 0.001093 |
| variant_visit_cx.test | COMPILE | 0.093528 | 0.206464 | 0.246183 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.091252 | 0.204334 | 0.254981 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.090619 | 0.204620 | 0.257477 | — | — | — |
| variant_index_type_126.test | RUN | 0.835810 | 2.023608 | 3.727156 | 0.001368 | 0.001269 | 0.001176 |
| variant_index_type_127.test | RUN | 0.843956 | 2.002529 | 3.758297 | 0.001296 | 0.001497 | 0.001114 |
| variant_index_type_128.test | RUN | 0.860061 | 2.069536 | 3.853258 | 0.001331 | 0.001200 | 0.001094 |
| variant_index_type_129.test | RUN | 0.855936 | 2.051940 | 3.805404 | 0.001472 | 0.001352 | 0.000798 |
| variant_index_type_254.test | RUN | 3.004289 | 8.028127 | 12.445270 | 0.001299 | 0.001352 | 0.001124 |
| variant_index_type_255.test | RUN | 3.012330 | 8.060115 | 12.496236 | 0.001444 | 0.001548 | 0.001286 |
| variant_index_type_256.test | RUN | 3.042029 | 8.296924 | 12.575872 | 0.001207 | 0.001329 | 0.001081 |
| variant_index_type_257.test | RUN | 3.086640 | 8.430460 | 12.692816 | 0.001409 | 0.001322 | 0.001378 |
| variant_default_construct_cx_2.test | COMPILE | 0.088013 | 0.221432 | 0.249162 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.090536 | 0.223377 | 0.263238 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.092457 | 0.202776 | 0.250015 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.089583 | 0.204789 | 0.247998 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.090712 | 0.207871 | 0.251072 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.087270 | 0.203571 | 0.237774 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.089356 | 0.149946 | 0.200564 | — | — | — |
| variant_issue_55.test | RUN | 0.139008 | 0.353648 | 0.417958 | 0.000981 | 0.000998 | 0.000865 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.989× | 0.984×, 0.994× | 1.010× |
| clang | 0.991× | 1.003×, 0.980× | 1.009× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000804s | 0.000802s | 0.000813s | byte equality observed |
| quick.test | 10 | 0.000787s | 0.000370s | 0.000776s | byte equality observed |
| variant_alternative.test | 10 | 0.000806s | 0.000815s | 0.000798s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000821s | 0.000773s | 0.000809s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000810s | 0.000827s | 0.000829s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000811s | 0.000798s | 0.000814s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000815s | 0.000837s | 0.000801s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000787s | 0.000807s | 0.000792s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000805s | 0.000834s | 0.000827s | byte equality observed |
| variant_default_construct.test | 10 | 0.000798s | 0.000828s | 0.000789s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000808s | 0.000784s | 0.000802s | byte equality observed |
| variant_destroy.test | 10 | 0.000811s | 0.000800s | 0.000838s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000827s | 0.000815s | 0.000781s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000809s | 0.000805s | 0.000810s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000809s | 0.000778s | 0.000799s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000826s | 0.000854s | 0.000826s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000796s | 0.000784s | 0.000771s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000845s | 0.000816s | 0.000816s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000814s | 0.000810s | 0.000771s | byte equality observed |
| variant_hash.test | 10 | 0.000793s | 0.000824s | 0.000777s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000839s | 0.000851s | 0.000789s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000818s | 0.000845s | 0.000806s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000809s | 0.000841s | 0.000834s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000816s | 0.000809s | 0.000820s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000795s | 0.000800s | 0.000816s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000799s | 0.000804s | 0.000840s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000806s | 0.000803s | 0.000840s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000795s | 0.000785s | 0.000809s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000835s | 0.000813s | 0.000821s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000805s | 0.000816s | 0.000799s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000803s | 0.000782s | 0.000826s | byte equality observed |
| variant_issue_55.test | 10 | 0.000819s | 0.000815s | 0.000807s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000862s | 0.000849s | 0.000820s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000839s | 0.000809s | 0.000797s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000785s | 0.000806s | 0.000789s | byte equality observed |
| variant_many_types.test | 10 | 0.000828s | 0.000824s | 0.000841s | byte equality observed |
| variant_move_assign.test | 10 | 0.000818s | 0.000835s | 0.000808s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000804s | 0.000811s | 0.000828s | byte equality observed |
| variant_move_construct.test | 10 | 0.000787s | 0.000821s | 0.000808s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000799s | 0.000821s | 0.000831s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000814s | 0.000808s | 0.000832s | byte equality observed |
| variant_size.test | 10 | 0.000795s | 0.000824s | 0.000799s | byte equality observed |
| variant_special.test | 10 | 0.000852s | 0.000837s | 0.000829s | byte equality observed |
| variant_subset.test | 10 | 0.000822s | 0.000836s | 0.000836s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000802s | 0.000781s | 0.000779s | byte equality observed |
| variant_swap.test | 10 | 0.000832s | 0.000798s | 0.000791s | byte equality observed |
| variant_trivial.test | 10 | 0.000845s | 0.000846s | 0.000803s | byte equality observed |
| variant_value_assign.test | 10 | 0.000813s | 0.000815s | 0.000815s | byte equality observed |
| variant_value_construct.test | 10 | 0.000823s | 0.000798s | 0.000791s | byte equality observed |
| variant_valueless.test | 10 | 0.000825s | 0.000831s | 0.000825s | byte equality observed |
| variant_visit.test | 10 | 0.000817s | 0.000810s | 0.000784s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000822s | 0.000817s | 0.000788s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000789s | 0.000802s | 0.000783s | byte equality observed |
| variant_visit_r.test | 10 | 0.000805s | 0.000769s | 0.000790s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
