# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.094002 | 0.219939 | 0.280914 | 0.001306 | 0.000475 | 0.001117 |
| variant_size.test | RUN | 0.162847 | 0.540464 | 0.530785 | 0.001398 | 0.001238 | 0.001199 |
| variant_alternative.test | RUN | 0.213720 | 1.746004 | 0.960001 | 0.001169 | 0.001404 | 0.001184 |
| variant_holds_alternative.test | RUN | 0.156771 | 0.395595 | 0.531377 | 0.001224 | 0.001320 | 0.001284 |
| variant_holds_alternative_cx.test | COMPILE | 0.098634 | 0.230714 | 0.303521 | — | — | — |
| variant_get_by_index.test | RUN | 0.251475 | 1.927381 | 1.180809 | 0.001548 | 0.001430 | 0.001243 |
| variant_get_by_index_cx.test | COMPILE | 0.100732 | 0.234022 | 0.313348 | — | — | — |
| variant_get_by_type.test | RUN | 0.268019 | 2.060929 | 1.267510 | 0.001420 | 0.001165 | 0.001247 |
| variant_get_by_type_cx.test | COMPILE | 0.092085 | 0.207571 | 0.257799 | — | — | — |
| variant_default_construct.test | RUN | 0.246084 | 1.508674 | 1.031740 | 0.001264 | 0.001329 | 0.001283 |
| variant_default_construct_cx.test | COMPILE | 0.103544 | 0.217691 | 0.295458 | — | — | — |
| variant_copy_construct.test | RUN | 0.383051 | 2.538905 | 1.829058 | 0.001208 | 0.001257 | 0.001377 |
| variant_copy_construct_cx.test | COMPILE | 0.114990 | 0.258575 | 0.360268 | — | — | — |
| variant_move_construct.test | RUN | 0.359854 | 2.196127 | 1.671701 | 0.001096 | 0.001305 | 0.001181 |
| variant_move_construct_cx.test | COMPILE | 0.089200 | 0.208569 | 0.262180 | — | — | — |
| variant_value_construct.test | RUN | 0.193089 | 0.542363 | 0.693395 | 0.001228 | 0.001432 | 0.001211 |
| variant_value_construct_cx.test | COMPILE | 0.104594 | 0.242462 | 0.312641 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.197083 | 0.549423 | 0.709516 | 0.001305 | 0.001295 | 0.001128 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.104726 | 0.242735 | 0.320609 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.192177 | 0.543123 | 0.680736 | 0.001170 | 0.001291 | 0.001240 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.105164 | 0.237084 | 0.327188 | — | — | — |
| variant_copy_assign.test | RUN | 0.261093 | 1.767853 | 1.103322 | 0.001282 | 0.001260 | 0.001242 |
| variant_copy_assign_cx.test | COMPILE | 0.091112 | 0.206598 | 0.248830 | — | — | — |
| variant_move_assign.test | RUN | 0.257590 | 1.745981 | 1.106326 | 0.001176 | 0.001232 | 0.001079 |
| variant_move_assign_cx.test | COMPILE | 0.093455 | 0.205503 | 0.259434 | — | — | — |
| variant_value_assign.test | RUN | 0.196062 | 0.601427 | 0.745802 | 0.001220 | 0.001288 | 0.001286 |
| variant_value_assign_cx.test | COMPILE | 0.089259 | 0.207124 | 0.262309 | — | — | — |
| variant_emplace_index.test | RUN | 0.221156 | 0.705352 | 0.828909 | 0.001269 | 0.001352 | 0.001259 |
| variant_emplace_index_cx.test | COMPILE | 0.088968 | 0.201915 | 0.253249 | — | — | — |
| variant_emplace_type.test | RUN | 0.194875 | 0.597153 | 0.752700 | 0.001208 | 0.001280 | 0.001126 |
| variant_emplace_type_cx.test | COMPILE | 0.087972 | 0.212220 | 0.264439 | — | — | — |
| variant_swap.test | RUN | 0.211628 | 0.746241 | 0.821504 | 0.001390 | 0.001196 | 0.001168 |
| variant_eq_ne.test | RUN | 0.164279 | 0.444519 | 0.550224 | 0.001209 | 0.001416 | 0.001245 |
| variant_eq_ne_cx.test | COMPILE | 0.087500 | 0.209378 | 0.266949 | — | — | — |
| variant_lt_gt.test | RUN | 0.169162 | 0.509925 | 0.601920 | 0.001325 | 0.001284 | 0.001341 |
| variant_lt_gt_cx.test | COMPILE | 0.089574 | 0.204272 | 0.247805 | — | — | — |
| variant_destroy.test | RUN | 0.179536 | 0.505253 | 0.619229 | 0.001313 | 0.001374 | 0.001258 |
| variant_visit.test | RUN | 1.084817 | 3.905972 | 10.784518 | 0.001169 | 0.001387 | 0.001406 |
| variant_convert_construct.test | RUN | 0.221394 | 0.676080 | 0.860874 | 0.001449 | 0.001347 | 0.001221 |
| variant_subset.test | RUN | 0.227525 | 0.714596 | 0.909691 | 0.001230 | 0.001168 | 0.001204 |
| variant_valueless.test | RUN | 0.164126 | 0.468479 | 0.601118 | 0.001217 | 0.001247 | 0.001216 |
| variant_copy_construct_throw.test | RUN | 0.127263 | 0.349790 | 0.424502 | 0.001162 | 0.001272 | 0.001330 |
| variant_move_construct_throw.test | RUN | 0.126934 | 0.348028 | 0.429279 | 0.001293 | 0.001557 | 0.001422 |
| variant_convert_construct_throw.test | RUN | 0.133685 | 0.376592 | 0.448264 | 0.001191 | 0.001374 | 0.001188 |
| variant_copy_assign_throw.test | RUN | 0.128248 | 0.324906 | 0.405214 | 0.001258 | 0.001459 | 0.001315 |
| variant_move_assign_throw.test | RUN | 0.125905 | 0.325093 | 0.427775 | 0.001322 | 0.001324 | 0.001324 |
| variant_get_by_index_nx.test | RUN | 0.317467 | 1.641380 | 1.132108 | 0.001286 | 0.001323 | 0.001342 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.101517 | 0.240483 | 0.312592 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.314900 | 1.837972 | 1.210651 | 0.001305 | 0.001364 | 0.001205 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.089899 | 0.209209 | 0.247549 | — | — | — |
| variant_subset_nx.test | RUN | 0.230876 | 0.688878 | 0.945836 | 0.001205 | 0.001311 | 0.001329 |
| variant_hash.test | RUN | 0.229462 | 0.817229 | 0.841782 | 0.001520 | 0.001280 | 0.001177 |
| variant_trivial.test | RUN | 1.305107 | 4.637865 | 6.239080 | 0.001390 | 0.001412 | 0.001211 |
| variant_special.test | RUN | 1.278596 | 5.133166 | 6.767884 | 0.001596 | 0.001352 | 0.001308 |
| variant_visit_derived.test | RUN | 0.160662 | 0.431094 | 0.623927 | 0.001291 | 0.001392 | 0.001271 |
| variant_many_types.test | RUN | 1.445284 | 6.228692 | 8.842760 | 0.001298 | 0.001287 | 0.001246 |
| variant_visit_r.test | RUN | 0.605612 | 1.999691 | 3.503673 | 0.001378 | 0.001436 | 0.001219 |
| variant_derived_construct.test | COMPILE | 0.095199 | 0.217119 | 0.269752 | — | — | — |
| variant_visit_by_index.test | RUN | 0.209334 | 0.558917 | 0.830245 | 0.001196 | 0.001279 | 0.001296 |
| variant_ostream_insert.test | RUN | 0.148148 | 0.465594 | 0.549712 | 0.001343 | 0.001397 | 0.001382 |
| is_output_streamable.test | RUN | 0.196229 | 0.960114 | 0.750628 | 0.001170 | 0.001347 | 0.001254 |
| variant_json_value_from.test | RUN | 0.292042 | 0.740999 | 0.957481 | 0.001321 | 0.001405 | 0.001242 |
| variant_json_value_to.test | RUN | 0.361381 | 1.040916 | 1.301051 | 0.001459 | 0.001470 | 0.001158 |
| variant_uses_double_storage.test | COMPILE | 0.096269 | 0.219405 | 0.303720 | — | — | — |
| variant_derived_construct2.test | RUN | 0.136140 | 0.362083 | 0.463794 | 0.001233 | 0.001453 | 0.001211 |
| variant_visit_cx.test | COMPILE | 0.093378 | 0.206643 | 0.251194 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.089763 | 0.207288 | 0.248936 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.089737 | 0.206580 | 0.264059 | — | — | — |
| variant_index_type_126.test | RUN | 0.830158 | 2.016189 | 3.833208 | 0.001460 | 0.001266 | 0.001175 |
| variant_index_type_127.test | RUN | 0.839365 | 2.010278 | 3.886357 | 0.001193 | 0.001366 | 0.001335 |
| variant_index_type_128.test | RUN | 0.853142 | 2.026042 | 3.901687 | 0.001294 | 0.001358 | 0.001194 |
| variant_index_type_129.test | RUN | 0.858859 | 2.076671 | 3.883128 | 0.001276 | 0.001351 | 0.001173 |
| variant_index_type_254.test | RUN | 2.967097 | 7.845808 | 12.481214 | 0.001243 | 0.001274 | 0.001187 |
| variant_index_type_255.test | RUN | 2.969538 | 7.864890 | 12.594135 | 0.001203 | 0.001345 | 0.001344 |
| variant_index_type_256.test | RUN | 3.057462 | 8.063649 | 12.789846 | 0.001198 | 0.001350 | 0.001220 |
| variant_index_type_257.test | RUN | 3.051662 | 8.049960 | 12.771817 | 0.001316 | 0.001125 | 0.001156 |
| variant_default_construct_cx_2.test | COMPILE | 0.089399 | 0.217356 | 0.248715 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.091007 | 0.211270 | 0.254806 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.090605 | 0.200985 | 0.241023 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.090848 | 0.203089 | 0.262640 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.093319 | 0.205798 | 0.260711 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.076723 | 0.188577 | 0.261805 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.077056 | 0.163094 | 0.255715 | — | — | — |
| variant_issue_55.test | RUN | 0.140347 | 0.346745 | 0.388976 | 0.001010 | 0.000921 | 0.000885 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 1.006×, 0.993× | 1.011× |
| clang | 0.988× | 0.989×, 0.986× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000807s | 0.000826s | 0.000780s | byte equality observed |
| quick.test | 10 | 0.000784s | 0.000379s | 0.000799s | byte equality observed |
| variant_alternative.test | 10 | 0.000795s | 0.000798s | 0.000803s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000802s | 0.000808s | 0.000801s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000825s | 0.000813s | 0.000839s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000825s | 0.000834s | 0.000850s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000808s | 0.000826s | 0.000866s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000805s | 0.000836s | 0.000824s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000805s | 0.000832s | 0.000809s | byte equality observed |
| variant_default_construct.test | 10 | 0.000816s | 0.000862s | 0.000811s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000832s | 0.000792s | 0.000780s | byte equality observed |
| variant_destroy.test | 10 | 0.000827s | 0.000813s | 0.000816s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000808s | 0.000818s | 0.000794s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000820s | 0.000810s | 0.000804s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000796s | 0.000816s | 0.000793s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000855s | 0.000865s | 0.000837s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000826s | 0.000819s | 0.000812s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000828s | 0.000847s | 0.000852s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000822s | 0.000807s | 0.000789s | byte equality observed |
| variant_hash.test | 10 | 0.000813s | 0.000816s | 0.000821s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000804s | 0.000817s | 0.000813s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000798s | 0.000827s | 0.000825s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000828s | 0.000825s | 0.000838s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000820s | 0.000834s | 0.000805s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000809s | 0.000833s | 0.000825s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000810s | 0.000828s | 0.000840s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000790s | 0.000794s | 0.000822s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000819s | 0.000785s | 0.000821s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000824s | 0.000809s | 0.000782s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000807s | 0.000824s | 0.000811s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000836s | 0.000815s | 0.000791s | byte equality observed |
| variant_issue_55.test | 10 | 0.000824s | 0.000842s | 0.000830s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000830s | 0.000850s | 0.000851s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000858s | 0.000824s | 0.000815s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000794s | 0.000808s | 0.000800s | byte equality observed |
| variant_many_types.test | 10 | 0.000812s | 0.000841s | 0.000817s | byte equality observed |
| variant_move_assign.test | 10 | 0.000815s | 0.000842s | 0.000794s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000814s | 0.000821s | 0.000807s | byte equality observed |
| variant_move_construct.test | 10 | 0.000839s | 0.000839s | 0.000806s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000840s | 0.000830s | 0.000813s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000851s | 0.000839s | 0.000837s | byte equality observed |
| variant_size.test | 10 | 0.000813s | 0.000826s | 0.000783s | byte equality observed |
| variant_special.test | 10 | 0.000857s | 0.000864s | 0.000831s | byte equality observed |
| variant_subset.test | 10 | 0.000828s | 0.000851s | 0.000806s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000808s | 0.000830s | 0.000799s | byte equality observed |
| variant_swap.test | 10 | 0.000815s | 0.000852s | 0.000805s | byte equality observed |
| variant_trivial.test | 10 | 0.000862s | 0.000854s | 0.000813s | byte equality observed |
| variant_value_assign.test | 10 | 0.000822s | 0.000824s | 0.000810s | byte equality observed |
| variant_value_construct.test | 10 | 0.000803s | 0.000831s | 0.000806s | byte equality observed |
| variant_valueless.test | 10 | 0.000837s | 0.000872s | 0.000824s | byte equality observed |
| variant_visit.test | 10 | 0.000814s | 0.000815s | 0.000783s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000812s | 0.000789s | 0.000795s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000822s | 0.000825s | 0.000773s | byte equality observed |
| variant_visit_r.test | 10 | 0.000797s | 0.000819s | 0.000768s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
