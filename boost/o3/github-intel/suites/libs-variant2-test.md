# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.090570 | 0.204790 | 0.272033 | 0.001126 | 0.000497 | 0.001089 |
| variant_size.test | RUN | 0.157126 | 0.519649 | 0.524218 | 0.001223 | 0.001369 | 0.001145 |
| variant_alternative.test | RUN | 0.213355 | 1.714639 | 0.930396 | 0.001157 | 0.001335 | 0.001111 |
| variant_holds_alternative.test | RUN | 0.145033 | 0.384475 | 0.523033 | 0.000884 | 0.001339 | 0.001142 |
| variant_holds_alternative_cx.test | COMPILE | 0.094871 | 0.221548 | 0.290761 | — | — | — |
| variant_get_by_index.test | RUN | 0.241826 | 1.893144 | 1.140008 | 0.001201 | 0.001359 | 0.001247 |
| variant_get_by_index_cx.test | COMPILE | 0.095600 | 0.232842 | 0.308219 | — | — | — |
| variant_get_by_type.test | RUN | 0.255605 | 2.052161 | 1.222643 | 0.001214 | 0.001413 | 0.001145 |
| variant_get_by_type_cx.test | COMPILE | 0.084582 | 0.201407 | 0.250595 | — | — | — |
| variant_default_construct.test | RUN | 0.235150 | 1.462349 | 1.006531 | 0.001234 | 0.001181 | 0.001156 |
| variant_default_construct_cx.test | COMPILE | 0.093602 | 0.221618 | 0.278980 | — | — | — |
| variant_copy_construct.test | RUN | 0.374062 | 2.518943 | 1.793262 | 0.001202 | 0.001243 | 0.001091 |
| variant_copy_construct_cx.test | COMPILE | 0.112150 | 0.250721 | 0.354800 | — | — | — |
| variant_move_construct.test | RUN | 0.344386 | 2.151817 | 1.616041 | 0.001096 | 0.001394 | 0.001062 |
| variant_move_construct_cx.test | COMPILE | 0.086598 | 0.200948 | 0.267519 | — | — | — |
| variant_value_construct.test | RUN | 0.180777 | 0.521655 | 0.684300 | 0.001197 | 0.001282 | 0.001136 |
| variant_value_construct_cx.test | COMPILE | 0.098936 | 0.231264 | 0.315820 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.186596 | 0.526922 | 0.679886 | 0.001079 | 0.001240 | 0.001154 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.098349 | 0.235691 | 0.295022 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.183977 | 0.527990 | 0.665100 | 0.001124 | 0.001308 | 0.001121 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.096871 | 0.234683 | 0.306889 | — | — | — |
| variant_copy_assign.test | RUN | 0.251166 | 1.719305 | 1.081279 | 0.001167 | 0.001188 | 0.001197 |
| variant_copy_assign_cx.test | COMPILE | 0.088258 | 0.199432 | 0.257150 | — | — | — |
| variant_move_assign.test | RUN | 0.251037 | 1.712496 | 1.084251 | 0.001295 | 0.001327 | 0.001009 |
| variant_move_assign_cx.test | COMPILE | 0.088948 | 0.200157 | 0.256256 | — | — | — |
| variant_value_assign.test | RUN | 0.191489 | 0.591613 | 0.749608 | 0.001091 | 0.001365 | 0.001057 |
| variant_value_assign_cx.test | COMPILE | 0.091486 | 0.203938 | 0.258303 | — | — | — |
| variant_emplace_index.test | RUN | 0.215250 | 0.693823 | 0.801640 | 0.001148 | 0.001196 | 0.001133 |
| variant_emplace_index_cx.test | COMPILE | 0.088684 | 0.195727 | 0.253746 | — | — | — |
| variant_emplace_type.test | RUN | 0.195861 | 0.575985 | 0.725659 | 0.001486 | 0.001248 | 0.001123 |
| variant_emplace_type_cx.test | COMPILE | 0.085576 | 0.206021 | 0.252741 | — | — | — |
| variant_swap.test | RUN | 0.197514 | 0.720703 | 0.774884 | 0.001177 | 0.001288 | 0.001093 |
| variant_eq_ne.test | RUN | 0.161430 | 0.440257 | 0.556500 | 0.001097 | 0.001268 | 0.001069 |
| variant_eq_ne_cx.test | COMPILE | 0.090287 | 0.198418 | 0.257839 | — | — | — |
| variant_lt_gt.test | RUN | 0.162706 | 0.500052 | 0.577940 | 0.001084 | 0.001376 | 0.001210 |
| variant_lt_gt_cx.test | COMPILE | 0.091177 | 0.204720 | 0.246683 | — | — | — |
| variant_destroy.test | RUN | 0.176254 | 0.499297 | 0.606896 | 0.001151 | 0.001273 | 0.001117 |
| variant_visit.test | RUN | 1.058291 | 3.793982 | 10.350789 | 0.001101 | 0.001286 | 0.001234 |
| variant_convert_construct.test | RUN | 0.215761 | 0.649379 | 0.856008 | 0.001210 | 0.001376 | 0.001083 |
| variant_subset.test | RUN | 0.214536 | 0.721506 | 0.883960 | 0.001296 | 0.001326 | 0.001129 |
| variant_valueless.test | RUN | 0.160637 | 0.446748 | 0.590057 | 0.001347 | 0.001326 | 0.001287 |
| variant_copy_construct_throw.test | RUN | 0.127400 | 0.331187 | 0.416335 | 0.001158 | 0.001273 | 0.001164 |
| variant_move_construct_throw.test | RUN | 0.124391 | 0.336787 | 0.411319 | 0.001198 | 0.001395 | 0.001138 |
| variant_convert_construct_throw.test | RUN | 0.129415 | 0.351036 | 0.444762 | 0.001263 | 0.001190 | 0.001224 |
| variant_copy_assign_throw.test | RUN | 0.122869 | 0.310084 | 0.409212 | 0.001212 | 0.001419 | 0.001063 |
| variant_move_assign_throw.test | RUN | 0.127304 | 0.321634 | 0.407493 | 0.001268 | 0.001354 | 0.001349 |
| variant_get_by_index_nx.test | RUN | 0.309933 | 1.609534 | 1.087716 | 0.001183 | 0.001229 | 0.001084 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.100424 | 0.237891 | 0.299699 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.308881 | 1.777211 | 1.187952 | 0.001112 | 0.001213 | 0.001177 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.085851 | 0.199317 | 0.253625 | — | — | — |
| variant_subset_nx.test | RUN | 0.229643 | 0.685023 | 0.904434 | 0.001177 | 0.001196 | 0.001133 |
| variant_hash.test | RUN | 0.219509 | 0.799733 | 0.803991 | 0.001294 | 0.001281 | 0.001125 |
| variant_trivial.test | RUN | 1.255859 | 4.616445 | 6.027382 | 0.001197 | 0.001331 | 0.001227 |
| variant_special.test | RUN | 1.237190 | 4.937343 | 6.459311 | 0.001431 | 0.001495 | 0.001160 |
| variant_visit_derived.test | RUN | 0.146720 | 0.415340 | 0.607790 | 0.001195 | 0.001332 | 0.001162 |
| variant_many_types.test | RUN | 1.378534 | 6.021197 | 8.704357 | 0.001145 | 0.001245 | 0.001199 |
| variant_visit_r.test | RUN | 0.582752 | 1.945080 | 3.443494 | 0.001380 | 0.001190 | 0.001202 |
| variant_derived_construct.test | COMPILE | 0.087900 | 0.205038 | 0.271585 | — | — | — |
| variant_visit_by_index.test | RUN | 0.200819 | 0.540740 | 0.794278 | 0.001252 | 0.001219 | 0.001096 |
| variant_ostream_insert.test | RUN | 0.146827 | 0.437820 | 0.495963 | 0.001434 | 0.001268 | 0.001246 |
| is_output_streamable.test | RUN | 0.183950 | 0.902745 | 0.777923 | 0.001079 | 0.001283 | 0.001185 |
| variant_json_value_from.test | RUN | 0.277987 | 0.744670 | 0.927988 | 0.001220 | 0.001318 | 0.001128 |
| variant_json_value_to.test | RUN | 0.351666 | 1.006140 | 1.265187 | 0.001300 | 0.001321 | 0.000900 |
| variant_uses_double_storage.test | COMPILE | 0.091289 | 0.209166 | 0.296511 | — | — | — |
| variant_derived_construct2.test | RUN | 0.134065 | 0.347953 | 0.430211 | 0.001137 | 0.001338 | 0.001074 |
| variant_visit_cx.test | COMPILE | 0.085779 | 0.201032 | 0.258427 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.083487 | 0.198752 | 0.252234 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.083464 | 0.196928 | 0.248286 | — | — | — |
| variant_index_type_126.test | RUN | 0.808359 | 1.904349 | 3.686798 | 0.001263 | 0.001257 | 0.001350 |
| variant_index_type_127.test | RUN | 0.807477 | 1.933055 | 3.771671 | 0.001232 | 0.001302 | 0.001143 |
| variant_index_type_128.test | RUN | 0.825670 | 1.992554 | 3.847458 | 0.001153 | 0.001300 | 0.001073 |
| variant_index_type_129.test | RUN | 0.820139 | 1.967036 | 3.799614 | 0.001299 | 0.001153 | 0.001095 |
| variant_index_type_254.test | RUN | 2.832175 | 7.622086 | 12.082255 | 0.001221 | 0.001304 | 0.001216 |
| variant_index_type_255.test | RUN | 2.872654 | 7.699978 | 12.009506 | 0.001117 | 0.001357 | 0.001161 |
| variant_index_type_256.test | RUN | 2.907002 | 7.891609 | 12.382238 | 0.001115 | 0.001238 | 0.001118 |
| variant_index_type_257.test | RUN | 2.938735 | 8.028107 | 12.413530 | 0.000966 | 0.001300 | 0.001073 |
| variant_default_construct_cx_2.test | COMPILE | 0.085113 | 0.205650 | 0.281229 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.087981 | 0.208819 | 0.279938 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.084261 | 0.204952 | 0.244472 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.085451 | 0.196019 | 0.250543 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.085444 | 0.198136 | 0.246456 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.068069 | 0.175404 | 0.212101 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.085654 | 0.161510 | 0.202745 | — | — | — |
| variant_issue_55.test | RUN | 0.134204 | 0.366486 | 0.407635 | 0.000887 | 0.000918 | 0.000837 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.990× | 0.995×, 0.985× | 1.003× |
| clang | 1.006× | 1.004×, 1.008× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000822s | 0.000845s | 0.000820s | byte equality observed |
| quick.test | 10 | 0.000778s | 0.000377s | 0.000795s | byte equality observed |
| variant_alternative.test | 10 | 0.000798s | 0.000831s | 0.000816s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000818s | 0.000824s | 0.000831s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000847s | 0.000869s | 0.000872s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000821s | 0.000845s | 0.000881s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000822s | 0.000859s | 0.000848s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000839s | 0.000845s | 0.000846s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000821s | 0.000865s | 0.000894s | byte equality observed |
| variant_default_construct.test | 10 | 0.000841s | 0.000818s | 0.000837s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000838s | 0.000829s | 0.000808s | byte equality observed |
| variant_destroy.test | 10 | 0.000822s | 0.000845s | 0.000833s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000829s | 0.000848s | 0.000869s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000820s | 0.000860s | 0.000846s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000823s | 0.000842s | 0.000834s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000875s | 0.000874s | 0.000867s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000818s | 0.000811s | 0.000811s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000838s | 0.000889s | 0.000872s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000830s | 0.000811s | 0.000836s | byte equality observed |
| variant_hash.test | 10 | 0.000811s | 0.000804s | 0.000842s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000857s | 0.000838s | 0.000874s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000854s | 0.000824s | 0.000852s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000833s | 0.000820s | 0.000848s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000836s | 0.000815s | 0.000845s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000816s | 0.000847s | 0.000853s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000819s | 0.000837s | 0.000862s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000835s | 0.000841s | 0.000802s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000818s | 0.000850s | 0.000842s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000806s | 0.000826s | 0.000871s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000838s | 0.000822s | 0.000857s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000844s | 0.000826s | 0.000830s | byte equality observed |
| variant_issue_55.test | 10 | 0.000861s | 0.000834s | 0.000837s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000870s | 0.000849s | 0.000873s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000845s | 0.000881s | 0.000839s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000822s | 0.000817s | 0.000835s | byte equality observed |
| variant_many_types.test | 10 | 0.000838s | 0.000843s | 0.000890s | byte equality observed |
| variant_move_assign.test | 10 | 0.000838s | 0.000825s | 0.000824s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000838s | 0.000846s | 0.000847s | byte equality observed |
| variant_move_construct.test | 10 | 0.000838s | 0.000839s | 0.000799s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000846s | 0.000851s | 0.000825s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000863s | 0.000848s | 0.000861s | byte equality observed |
| variant_size.test | 10 | 0.000834s | 0.000817s | 0.000808s | byte equality observed |
| variant_special.test | 10 | 0.000878s | 0.000864s | 0.000849s | byte equality observed |
| variant_subset.test | 10 | 0.000848s | 0.000819s | 0.000890s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000816s | 0.000811s | 0.000839s | byte equality observed |
| variant_swap.test | 10 | 0.000877s | 0.000809s | 0.000811s | byte equality observed |
| variant_trivial.test | 10 | 0.000855s | 0.000842s | 0.000862s | byte equality observed |
| variant_value_assign.test | 10 | 0.000859s | 0.000826s | 0.000840s | byte equality observed |
| variant_value_construct.test | 10 | 0.000860s | 0.000833s | 0.000822s | byte equality observed |
| variant_valueless.test | 10 | 0.000844s | 0.000879s | 0.000862s | byte equality observed |
| variant_visit.test | 10 | 0.000852s | 0.000843s | 0.000826s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000839s | 0.000817s | 0.000804s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000845s | 0.000809s | 0.000824s | byte equality observed |
| variant_visit_r.test | 10 | 0.000817s | 0.000816s | 0.000812s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
