# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.089386 | 0.200447 | 0.266734 | 0.001189 | 0.000505 | 0.001061 |
| variant_size.test | RUN | 0.159767 | 0.508248 | 0.523988 | 0.001131 | 0.001314 | 0.001050 |
| variant_alternative.test | RUN | 0.216015 | 1.695642 | 0.930418 | 0.001296 | 0.001225 | 0.001065 |
| variant_holds_alternative.test | RUN | 0.143703 | 0.378772 | 0.498994 | 0.001174 | 0.001217 | 0.001173 |
| variant_holds_alternative_cx.test | COMPILE | 0.095325 | 0.215387 | 0.280762 | — | — | — |
| variant_get_by_index.test | RUN | 0.239949 | 1.872306 | 1.119867 | 0.001272 | 0.001287 | 0.001131 |
| variant_get_by_index_cx.test | COMPILE | 0.096611 | 0.230162 | 0.293743 | — | — | — |
| variant_get_by_type.test | RUN | 0.261159 | 2.032182 | 1.223470 | 0.001232 | 0.001236 | 0.001139 |
| variant_get_by_type_cx.test | COMPILE | 0.081804 | 0.201414 | 0.251758 | — | — | — |
| variant_default_construct.test | RUN | 0.232069 | 1.462526 | 0.973323 | 0.001190 | 0.001191 | 0.001076 |
| variant_default_construct_cx.test | COMPILE | 0.096496 | 0.213659 | 0.288843 | — | — | — |
| variant_copy_construct.test | RUN | 0.367173 | 2.452961 | 1.770552 | 0.001176 | 0.001184 | 0.001069 |
| variant_copy_construct_cx.test | COMPILE | 0.108687 | 0.242024 | 0.334340 | — | — | — |
| variant_move_construct.test | RUN | 0.346021 | 2.104395 | 1.608366 | 0.001136 | 0.001286 | 0.001075 |
| variant_move_construct_cx.test | COMPILE | 0.085811 | 0.199012 | 0.248544 | — | — | — |
| variant_value_construct.test | RUN | 0.183936 | 0.523422 | 0.659384 | 0.001093 | 0.001287 | 0.001158 |
| variant_value_construct_cx.test | COMPILE | 0.099115 | 0.232545 | 0.314482 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.187234 | 0.525225 | 0.658675 | 0.001142 | 0.001341 | 0.001114 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.095586 | 0.226700 | 0.293337 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.182466 | 0.520349 | 0.651913 | 0.001098 | 0.001377 | 0.001037 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.096738 | 0.232382 | 0.301210 | — | — | — |
| variant_copy_assign.test | RUN | 0.255329 | 1.703736 | 1.079111 | 0.001149 | 0.001222 | 0.001133 |
| variant_copy_assign_cx.test | COMPILE | 0.081991 | 0.202569 | 0.243458 | — | — | — |
| variant_move_assign.test | RUN | 0.251136 | 1.702621 | 1.058196 | 0.001323 | 0.001211 | 0.001083 |
| variant_move_assign_cx.test | COMPILE | 0.087647 | 0.195110 | 0.248633 | — | — | — |
| variant_value_assign.test | RUN | 0.184851 | 0.578111 | 0.730804 | 0.001130 | 0.001320 | 0.001035 |
| variant_value_assign_cx.test | COMPILE | 0.085397 | 0.191034 | 0.253843 | — | — | — |
| variant_emplace_index.test | RUN | 0.209580 | 0.670364 | 0.805750 | 0.001139 | 0.001230 | 0.001090 |
| variant_emplace_index_cx.test | COMPILE | 0.082218 | 0.191900 | 0.246648 | — | — | — |
| variant_emplace_type.test | RUN | 0.192929 | 0.585983 | 0.718848 | 0.001163 | 0.001225 | 0.001054 |
| variant_emplace_type_cx.test | COMPILE | 0.090982 | 0.202134 | 0.237668 | — | — | — |
| variant_swap.test | RUN | 0.200400 | 0.728159 | 0.760438 | 0.001120 | 0.001374 | 0.001023 |
| variant_eq_ne.test | RUN | 0.158979 | 0.420754 | 0.540617 | 0.001167 | 0.001156 | 0.000997 |
| variant_eq_ne_cx.test | COMPILE | 0.086492 | 0.198427 | 0.238467 | — | — | — |
| variant_lt_gt.test | RUN | 0.169239 | 0.495456 | 0.583206 | 0.001185 | 0.001209 | 0.001070 |
| variant_lt_gt_cx.test | COMPILE | 0.087148 | 0.192195 | 0.251880 | — | — | — |
| variant_destroy.test | RUN | 0.166236 | 0.488682 | 0.589732 | 0.001184 | 0.001217 | 0.001060 |
| variant_visit.test | RUN | 1.039916 | 3.718355 | 10.303145 | 0.001156 | 0.001193 | 0.001033 |
| variant_convert_construct.test | RUN | 0.212573 | 0.654872 | 0.830288 | 0.001091 | 0.001320 | 0.001060 |
| variant_subset.test | RUN | 0.219808 | 0.689069 | 0.892897 | 0.001202 | 0.001338 | 0.000981 |
| variant_valueless.test | RUN | 0.159413 | 0.448025 | 0.573861 | 0.001161 | 0.001356 | 0.001147 |
| variant_copy_construct_throw.test | RUN | 0.124615 | 0.336839 | 0.394915 | 0.001152 | 0.001211 | 0.001064 |
| variant_move_construct_throw.test | RUN | 0.120812 | 0.337329 | 0.412734 | 0.001290 | 0.001368 | 0.001144 |
| variant_convert_construct_throw.test | RUN | 0.130340 | 0.362375 | 0.429901 | 0.001127 | 0.001231 | 0.001023 |
| variant_copy_assign_throw.test | RUN | 0.127227 | 0.316657 | 0.398304 | 0.001274 | 0.001317 | 0.001002 |
| variant_move_assign_throw.test | RUN | 0.127966 | 0.315341 | 0.416420 | 0.001304 | 0.001252 | 0.001066 |
| variant_get_by_index_nx.test | RUN | 0.312509 | 1.588443 | 1.060165 | 0.001195 | 0.001280 | 0.001058 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.100097 | 0.234926 | 0.290062 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.307494 | 1.793630 | 1.159242 | 0.001127 | 0.001200 | 0.001094 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.085257 | 0.200094 | 0.250628 | — | — | — |
| variant_subset_nx.test | RUN | 0.225118 | 0.667398 | 0.870660 | 0.001279 | 0.001264 | 0.001047 |
| variant_hash.test | RUN | 0.215170 | 0.778822 | 0.806131 | 0.001165 | 0.001376 | 0.001064 |
| variant_trivial.test | RUN | 1.270198 | 4.421441 | 5.873613 | 0.001318 | 0.001350 | 0.001093 |
| variant_special.test | RUN | 1.216720 | 4.800520 | 6.267729 | 0.001244 | 0.001506 | 0.001160 |
| variant_visit_derived.test | RUN | 0.155166 | 0.396751 | 0.601517 | 0.001184 | 0.001203 | 0.001125 |
| variant_many_types.test | RUN | 1.373634 | 5.978766 | 8.350655 | 0.001161 | 0.001347 | 0.001142 |
| variant_visit_r.test | RUN | 0.584814 | 1.910573 | 3.343617 | 0.001206 | 0.001133 | 0.001112 |
| variant_derived_construct.test | COMPILE | 0.092527 | 0.187892 | 0.268850 | — | — | — |
| variant_visit_by_index.test | RUN | 0.200689 | 0.511139 | 0.793662 | 0.001154 | 0.001522 | 0.001127 |
| variant_ostream_insert.test | RUN | 0.142709 | 0.448895 | 0.502428 | 0.001464 | 0.001313 | 0.001138 |
| is_output_streamable.test | RUN | 0.189623 | 0.903877 | 0.753787 | 0.001011 | 0.001161 | 0.001216 |
| variant_json_value_from.test | RUN | 0.279998 | 0.725736 | 0.932547 | 0.001145 | 0.001158 | 0.001013 |
| variant_json_value_to.test | RUN | 0.345862 | 0.996279 | 1.224535 | 0.001098 | 0.001288 | 0.001016 |
| variant_uses_double_storage.test | COMPILE | 0.090734 | 0.208184 | 0.289779 | — | — | — |
| variant_derived_construct2.test | RUN | 0.131156 | 0.343388 | 0.439086 | 0.001098 | 0.001350 | 0.001062 |
| variant_visit_cx.test | COMPILE | 0.086683 | 0.202928 | 0.247887 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.084837 | 0.202429 | 0.253286 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.085519 | 0.194910 | 0.237243 | — | — | — |
| variant_index_type_126.test | RUN | 0.780417 | 1.894552 | 3.664190 | 0.001149 | 0.001283 | 0.001260 |
| variant_index_type_127.test | RUN | 0.784706 | 1.915514 | 3.652041 | 0.001140 | 0.001345 | 0.001053 |
| variant_index_type_128.test | RUN | 0.813807 | 1.991095 | 3.713139 | 0.001194 | 0.001317 | 0.001110 |
| variant_index_type_129.test | RUN | 0.800390 | 1.920906 | 3.632007 | 0.001141 | 0.001239 | 0.001025 |
| variant_index_type_254.test | RUN | 2.842474 | 7.450342 | 12.006482 | 0.001249 | 0.001317 | 0.001260 |
| variant_index_type_255.test | RUN | 2.828326 | 7.540642 | 11.957359 | 0.001210 | 0.001208 | 0.001039 |
| variant_index_type_256.test | RUN | 2.879913 | 7.717196 | 12.198995 | 0.001228 | 0.001177 | 0.001023 |
| variant_index_type_257.test | RUN | 2.894424 | 7.738625 | 12.038914 | 0.001167 | 0.001084 | 0.001038 |
| variant_default_construct_cx_2.test | COMPILE | 0.087997 | 0.204783 | 0.241213 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.085045 | 0.195292 | 0.228006 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.084848 | 0.199441 | 0.233152 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.085747 | 0.188693 | 0.246481 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.088000 | 0.197752 | 0.244348 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.084536 | 0.147984 | 0.242061 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.060308 | 0.182259 | 0.204208 | — | — | — |
| variant_issue_55.test | RUN | 0.116474 | 0.381045 | 0.366688 | 0.000952 | 0.000885 | 0.000745 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.991× | 0.990×, 0.993× | 0.989× |
| clang | 0.998× | 1.003×, 0.994× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000823s | 0.000826s | 0.000827s | byte equality observed |
| quick.test | 10 | 0.000820s | 0.000375s | 0.000810s | byte equality observed |
| variant_alternative.test | 10 | 0.000820s | 0.000811s | 0.000814s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000821s | 0.000827s | 0.000806s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000829s | 0.000854s | 0.000809s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000850s | 0.000821s | 0.000814s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000837s | 0.000849s | 0.000819s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000846s | 0.000813s | 0.000848s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000846s | 0.000845s | 0.000821s | byte equality observed |
| variant_default_construct.test | 10 | 0.000803s | 0.000828s | 0.000819s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000806s | 0.000827s | 0.000843s | byte equality observed |
| variant_destroy.test | 10 | 0.000795s | 0.000840s | 0.000836s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000809s | 0.000810s | 0.000838s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000810s | 0.000826s | 0.000844s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000810s | 0.000803s | 0.000847s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000860s | 0.000868s | 0.000851s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000830s | 0.000816s | 0.000838s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000880s | 0.000859s | 0.000851s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000828s | 0.000828s | 0.000835s | byte equality observed |
| variant_hash.test | 10 | 0.000827s | 0.000820s | 0.000788s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000837s | 0.000816s | 0.000810s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000850s | 0.000850s | 0.000829s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000857s | 0.000822s | 0.000834s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000830s | 0.000831s | 0.000852s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000849s | 0.000829s | 0.000852s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000809s | 0.000836s | 0.000838s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000832s | 0.000816s | 0.000848s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000840s | 0.000841s | 0.000816s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000812s | 0.000842s | 0.000806s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000836s | 0.000815s | 0.000811s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000844s | 0.000846s | 0.000819s | byte equality observed |
| variant_issue_55.test | 10 | 0.000804s | 0.000842s | 0.000806s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000851s | 0.000827s | 0.000823s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000870s | 0.000835s | 0.000825s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000844s | 0.000822s | 0.000802s | byte equality observed |
| variant_many_types.test | 10 | 0.000857s | 0.000813s | 0.000823s | byte equality observed |
| variant_move_assign.test | 10 | 0.000829s | 0.000837s | 0.000830s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000857s | 0.000857s | 0.000860s | byte equality observed |
| variant_move_construct.test | 10 | 0.000824s | 0.000868s | 0.000842s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000828s | 0.000844s | 0.000849s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000841s | 0.000830s | 0.000855s | byte equality observed |
| variant_size.test | 10 | 0.000792s | 0.000831s | 0.000820s | byte equality observed |
| variant_special.test | 10 | 0.000858s | 0.000877s | 0.000840s | byte equality observed |
| variant_subset.test | 10 | 0.000855s | 0.000837s | 0.000838s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000848s | 0.000820s | 0.000829s | byte equality observed |
| variant_swap.test | 10 | 0.000812s | 0.000825s | 0.000845s | byte equality observed |
| variant_trivial.test | 10 | 0.000827s | 0.000856s | 0.000864s | byte equality observed |
| variant_value_assign.test | 10 | 0.000828s | 0.000835s | 0.000803s | byte equality observed |
| variant_value_construct.test | 10 | 0.000837s | 0.000849s | 0.000804s | byte equality observed |
| variant_valueless.test | 10 | 0.000839s | 0.000843s | 0.000852s | byte equality observed |
| variant_visit.test | 10 | 0.000842s | 0.000850s | 0.000808s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000815s | 0.000830s | 0.000837s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000806s | 0.000859s | 0.000843s | byte equality observed |
| variant_visit_r.test | 10 | 0.000795s | 0.000777s | 0.000791s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
