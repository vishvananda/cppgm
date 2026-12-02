# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.092044 | 0.211234 | 0.280076 | 0.001339 | 0.000560 | 0.001269 |
| variant_size.test | RUN | 0.157564 | 0.521103 | 0.538953 | 0.001243 | 0.001238 | 0.001271 |
| variant_alternative.test | RUN | 0.217323 | 1.746982 | 0.939595 | 0.001240 | 0.001353 | 0.001173 |
| variant_holds_alternative.test | RUN | 0.152658 | 0.393855 | 0.510078 | 0.001105 | 0.001368 | 0.001241 |
| variant_holds_alternative_cx.test | COMPILE | 0.095022 | 0.223974 | 0.289638 | — | — | — |
| variant_get_by_index.test | RUN | 0.250254 | 1.902503 | 1.140332 | 0.001410 | 0.001313 | 0.001316 |
| variant_get_by_index_cx.test | COMPILE | 0.097322 | 0.234389 | 0.302952 | — | — | — |
| variant_get_by_type.test | RUN | 0.252343 | 2.038125 | 1.237996 | 0.001295 | 0.001339 | 0.001286 |
| variant_get_by_type_cx.test | COMPILE | 0.090976 | 0.204105 | 0.261429 | — | — | — |
| variant_default_construct.test | RUN | 0.237363 | 1.486509 | 0.986830 | 0.001280 | 0.001151 | 0.001371 |
| variant_default_construct_cx.test | COMPILE | 0.098932 | 0.226303 | 0.302779 | — | — | — |
| variant_copy_construct.test | RUN | 0.381894 | 2.514898 | 1.832846 | 0.001321 | 0.001272 | 0.001178 |
| variant_copy_construct_cx.test | COMPILE | 0.112922 | 0.256474 | 0.346557 | — | — | — |
| variant_move_construct.test | RUN | 0.347259 | 2.141900 | 1.624398 | 0.001278 | 0.001274 | 0.001257 |
| variant_move_construct_cx.test | COMPILE | 0.087170 | 0.207965 | 0.256177 | — | — | — |
| variant_value_construct.test | RUN | 0.181651 | 0.527593 | 0.666634 | 0.001138 | 0.001320 | 0.001251 |
| variant_value_construct_cx.test | COMPILE | 0.100357 | 0.235403 | 0.318490 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.193689 | 0.534384 | 0.690421 | 0.001189 | 0.001115 | 0.001139 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.102136 | 0.239097 | 0.308355 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.187978 | 0.521646 | 0.676116 | 0.001160 | 0.001348 | 0.001238 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.100427 | 0.242374 | 0.310290 | — | — | — |
| variant_copy_assign.test | RUN | 0.258511 | 1.725208 | 1.087896 | 0.001351 | 0.001229 | 0.001098 |
| variant_copy_assign_cx.test | COMPILE | 0.087762 | 0.199488 | 0.246732 | — | — | — |
| variant_move_assign.test | RUN | 0.259932 | 1.706656 | 1.081958 | 0.001290 | 0.001224 | 0.001170 |
| variant_move_assign_cx.test | COMPILE | 0.089455 | 0.200153 | 0.250842 | — | — | — |
| variant_value_assign.test | RUN | 0.191892 | 0.597225 | 0.743267 | 0.001254 | 0.001307 | 0.001138 |
| variant_value_assign_cx.test | COMPILE | 0.092087 | 0.203630 | 0.253690 | — | — | — |
| variant_emplace_index.test | RUN | 0.221598 | 0.682509 | 0.826867 | 0.001165 | 0.001292 | 0.001250 |
| variant_emplace_index_cx.test | COMPILE | 0.091573 | 0.199472 | 0.253161 | — | — | — |
| variant_emplace_type.test | RUN | 0.200929 | 0.589198 | 0.730644 | 0.001366 | 0.001294 | 0.001164 |
| variant_emplace_type_cx.test | COMPILE | 0.089788 | 0.197639 | 0.253668 | — | — | — |
| variant_swap.test | RUN | 0.204891 | 0.736998 | 0.794840 | 0.001259 | 0.001272 | 0.001093 |
| variant_eq_ne.test | RUN | 0.164097 | 0.442894 | 0.571819 | 0.001311 | 0.001204 | 0.001134 |
| variant_eq_ne_cx.test | COMPILE | 0.088236 | 0.200953 | 0.250234 | — | — | — |
| variant_lt_gt.test | RUN | 0.172490 | 0.506487 | 0.593260 | 0.001228 | 0.001439 | 0.001344 |
| variant_lt_gt_cx.test | COMPILE | 0.090368 | 0.204120 | 0.255964 | — | — | — |
| variant_destroy.test | RUN | 0.173246 | 0.499066 | 0.616632 | 0.001071 | 0.001355 | 0.001344 |
| variant_visit.test | RUN | 1.081259 | 3.818227 | 10.436237 | 0.001250 | 0.001249 | 0.001188 |
| variant_convert_construct.test | RUN | 0.214644 | 0.654100 | 0.861743 | 0.001231 | 0.001240 | 0.001212 |
| variant_subset.test | RUN | 0.220344 | 0.702235 | 0.923330 | 0.001520 | 0.001176 | 0.001186 |
| variant_valueless.test | RUN | 0.164096 | 0.469914 | 0.589520 | 0.001429 | 0.001242 | 0.001231 |
| variant_copy_construct_throw.test | RUN | 0.129503 | 0.335130 | 0.426258 | 0.001301 | 0.001358 | 0.001161 |
| variant_move_construct_throw.test | RUN | 0.129545 | 0.335549 | 0.418652 | 0.001282 | 0.001260 | 0.001289 |
| variant_convert_construct_throw.test | RUN | 0.134567 | 0.368916 | 0.442730 | 0.001246 | 0.001296 | 0.001146 |
| variant_copy_assign_throw.test | RUN | 0.124471 | 0.321680 | 0.413020 | 0.001269 | 0.001363 | 0.001117 |
| variant_move_assign_throw.test | RUN | 0.125805 | 0.313559 | 0.410878 | 0.001167 | 0.001383 | 0.001126 |
| variant_get_by_index_nx.test | RUN | 0.315158 | 1.600486 | 1.091842 | 0.001270 | 0.001291 | 0.001202 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.102534 | 0.226082 | 0.300042 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.306542 | 1.809452 | 1.183138 | 0.001239 | 0.001323 | 0.001325 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.085920 | 0.204277 | 0.259864 | — | — | — |
| variant_subset_nx.test | RUN | 0.232900 | 0.689851 | 0.902725 | 0.001196 | 0.001187 | 0.001130 |
| variant_hash.test | RUN | 0.229372 | 0.788517 | 0.841254 | 0.001414 | 0.001409 | 0.001338 |
| variant_trivial.test | RUN | 1.314206 | 4.520563 | 6.138176 | 0.001309 | 0.001254 | 0.001260 |
| variant_special.test | RUN | 1.278961 | 4.819100 | 6.533015 | 0.001591 | 0.001476 | 0.001238 |
| variant_visit_derived.test | RUN | 0.155934 | 0.407043 | 0.618183 | 0.001354 | 0.001266 | 0.001177 |
| variant_many_types.test | RUN | 1.416955 | 6.083752 | 8.744896 | 0.001257 | 0.001298 | 0.001233 |
| variant_visit_r.test | RUN | 0.576744 | 1.919488 | 3.481677 | 0.001336 | 0.001153 | 0.001261 |
| variant_derived_construct.test | COMPILE | 0.090625 | 0.188651 | 0.279191 | — | — | — |
| variant_visit_by_index.test | RUN | 0.208148 | 0.514997 | 0.812255 | 0.001333 | 0.001245 | 0.001278 |
| variant_ostream_insert.test | RUN | 0.146846 | 0.439387 | 0.498587 | 0.001400 | 0.001291 | 0.001278 |
| is_output_streamable.test | RUN | 0.187985 | 0.919157 | 0.740296 | 0.001124 | 0.001261 | 0.001282 |
| variant_json_value_from.test | RUN | 0.287454 | 0.730633 | 0.941870 | 0.001258 | 0.001198 | 0.001237 |
| variant_json_value_to.test | RUN | 0.356712 | 1.007708 | 1.290935 | 0.001407 | 0.001319 | 0.001224 |
| variant_uses_double_storage.test | COMPILE | 0.095533 | 0.214538 | 0.307180 | — | — | — |
| variant_derived_construct2.test | RUN | 0.134969 | 0.345731 | 0.442206 | 0.001230 | 0.001192 | 0.001090 |
| variant_visit_cx.test | COMPILE | 0.089246 | 0.203030 | 0.267183 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.088356 | 0.202231 | 0.259959 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.090957 | 0.200388 | 0.254049 | — | — | — |
| variant_index_type_126.test | RUN | 0.818285 | 1.942763 | 3.726447 | 0.001397 | 0.001190 | 0.001232 |
| variant_index_type_127.test | RUN | 0.816823 | 1.953617 | 3.799080 | 0.001270 | 0.001259 | 0.001228 |
| variant_index_type_128.test | RUN | 0.831963 | 1.967505 | 3.934225 | 0.001283 | 0.001402 | 0.001228 |
| variant_index_type_129.test | RUN | 0.827549 | 1.985448 | 3.881291 | 0.001246 | 0.001308 | 0.001333 |
| variant_index_type_254.test | RUN | 2.892676 | 7.549545 | 12.145135 | 0.001153 | 0.001311 | 0.001236 |
| variant_index_type_255.test | RUN | 2.910174 | 7.789901 | 12.261162 | 0.001232 | 0.001490 | 0.001460 |
| variant_index_type_256.test | RUN | 2.938844 | 7.990909 | 12.621951 | 0.001218 | 0.001298 | 0.001234 |
| variant_index_type_257.test | RUN | 2.973216 | 7.806963 | 12.693425 | 0.001245 | 0.001378 | 0.001178 |
| variant_default_construct_cx_2.test | COMPILE | 0.084567 | 0.215452 | 0.282459 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.086363 | 0.211216 | 0.291444 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.088498 | 0.202502 | 0.256684 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.090620 | 0.199301 | 0.248493 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.089380 | 0.200503 | 0.238949 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.069706 | 0.201614 | 0.254049 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.084668 | 0.178819 | 0.202761 | — | — | — |
| variant_issue_55.test | RUN | 0.142507 | 0.338417 | 0.381150 | 0.000913 | 0.000871 | 0.000862 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.990× | 1.000×, 0.980× | 0.998× |
| clang | 0.998× | 1.004×, 0.993× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000802s | 0.000826s | 0.000850s | byte equality observed |
| quick.test | 10 | 0.000814s | 0.000376s | 0.000810s | byte equality observed |
| variant_alternative.test | 10 | 0.000826s | 0.000832s | 0.000818s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000839s | 0.000805s | 0.000800s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000823s | 0.000840s | 0.000821s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000814s | 0.000825s | 0.000798s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000838s | 0.000847s | 0.000824s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000836s | 0.000826s | 0.000806s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000834s | 0.000824s | 0.000853s | byte equality observed |
| variant_default_construct.test | 10 | 0.000825s | 0.000806s | 0.000845s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000827s | 0.000811s | 0.000839s | byte equality observed |
| variant_destroy.test | 10 | 0.000849s | 0.000835s | 0.000805s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000839s | 0.000815s | 0.000870s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000824s | 0.000834s | 0.000821s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000797s | 0.000830s | 0.000850s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000852s | 0.000865s | 0.000867s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000833s | 0.000808s | 0.000794s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000863s | 0.000850s | 0.000837s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000836s | 0.000806s | 0.000816s | byte equality observed |
| variant_hash.test | 10 | 0.000829s | 0.000807s | 0.000789s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000804s | 0.000803s | 0.000821s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000811s | 0.000811s | 0.000828s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000823s | 0.000820s | 0.000824s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000814s | 0.000813s | 0.000802s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000841s | 0.000816s | 0.000803s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000829s | 0.000802s | 0.000828s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000833s | 0.000813s | 0.000845s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000824s | 0.000825s | 0.000825s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000818s | 0.000836s | 0.000811s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000824s | 0.000821s | 0.000808s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000810s | 0.000844s | 0.000797s | byte equality observed |
| variant_issue_55.test | 10 | 0.000826s | 0.000824s | 0.000811s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000834s | 0.000846s | 0.000831s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000849s | 0.000835s | 0.000848s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000794s | 0.000831s | 0.000837s | byte equality observed |
| variant_many_types.test | 10 | 0.000834s | 0.000839s | 0.000841s | byte equality observed |
| variant_move_assign.test | 10 | 0.000803s | 0.000843s | 0.000828s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000842s | 0.000837s | 0.000829s | byte equality observed |
| variant_move_construct.test | 10 | 0.000849s | 0.000853s | 0.000829s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000824s | 0.000855s | 0.000864s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000838s | 0.000847s | 0.000840s | byte equality observed |
| variant_size.test | 10 | 0.000809s | 0.000785s | 0.000826s | byte equality observed |
| variant_special.test | 10 | 0.000872s | 0.000862s | 0.000869s | byte equality observed |
| variant_subset.test | 10 | 0.000854s | 0.000857s | 0.000875s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000811s | 0.000817s | 0.000843s | byte equality observed |
| variant_swap.test | 10 | 0.000816s | 0.000842s | 0.000820s | byte equality observed |
| variant_trivial.test | 10 | 0.000848s | 0.000852s | 0.000817s | byte equality observed |
| variant_value_assign.test | 10 | 0.000808s | 0.000834s | 0.000816s | byte equality observed |
| variant_value_construct.test | 10 | 0.000827s | 0.000810s | 0.000817s | byte equality observed |
| variant_valueless.test | 10 | 0.000875s | 0.000810s | 0.000825s | byte equality observed |
| variant_visit.test | 10 | 0.000828s | 0.000812s | 0.000810s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000808s | 0.000798s | 0.000850s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000802s | 0.000810s | 0.000837s | byte equality observed |
| variant_visit_r.test | 10 | 0.000811s | 0.000808s | 0.000775s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
