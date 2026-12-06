# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.097701 | 0.222062 | 0.279906 | 0.001216 | 0.000620 | 0.001180 |
| variant_size.test | RUN | 0.160221 | 0.537099 | 0.555188 | 0.001296 | 0.001608 | 0.001356 |
| variant_alternative.test | RUN | 0.218715 | 1.777094 | 0.949652 | 0.001315 | 0.001571 | 0.001266 |
| variant_holds_alternative.test | RUN | 0.151497 | 0.400796 | 0.524850 | 0.001231 | 0.001592 | 0.001378 |
| variant_holds_alternative_cx.test | COMPILE | 0.095352 | 0.235148 | 0.294772 | — | — | — |
| variant_get_by_index.test | RUN | 0.250059 | 1.943216 | 1.159889 | 0.001439 | 0.001585 | 0.001297 |
| variant_get_by_index_cx.test | COMPILE | 0.086554 | 0.235478 | 0.313033 | — | — | — |
| variant_get_by_type.test | RUN | 0.235180 | 2.089646 | 1.259821 | 0.001364 | 0.001210 | 0.001282 |
| variant_get_by_type_cx.test | COMPILE | 0.080799 | 0.211482 | 0.266168 | — | — | — |
| variant_default_construct.test | RUN | 0.243496 | 1.531336 | 1.019341 | 0.001357 | 0.001292 | 0.001300 |
| variant_default_construct_cx.test | COMPILE | 0.101580 | 0.223931 | 0.311413 | — | — | — |
| variant_copy_construct.test | RUN | 0.341776 | 2.545518 | 1.889011 | 0.001576 | 0.001321 | 0.001370 |
| variant_copy_construct_cx.test | COMPILE | 0.099693 | 0.260533 | 0.361056 | — | — | — |
| variant_move_construct.test | RUN | 0.343765 | 2.195132 | 1.669942 | 0.001318 | 0.001177 | 0.001302 |
| variant_move_construct_cx.test | COMPILE | 0.087954 | 0.209265 | 0.258475 | — | — | — |
| variant_value_construct.test | RUN | 0.186229 | 0.539142 | 0.680253 | 0.001393 | 0.001580 | 0.001354 |
| variant_value_construct_cx.test | COMPILE | 0.103304 | 0.242734 | 0.338352 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.195415 | 0.548365 | 0.696663 | 0.001375 | 0.001130 | 0.001130 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.099211 | 0.243922 | 0.309753 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.192837 | 0.547146 | 0.732676 | 0.001339 | 0.001377 | 0.001287 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.103887 | 0.243731 | 0.312366 | — | — | — |
| variant_copy_assign.test | RUN | 0.259180 | 1.770693 | 1.101727 | 0.001631 | 0.001616 | 0.001223 |
| variant_copy_assign_cx.test | COMPILE | 0.093920 | 0.208484 | 0.262772 | — | — | — |
| variant_move_assign.test | RUN | 0.258210 | 1.759306 | 1.123550 | 0.001254 | 0.001601 | 0.001252 |
| variant_move_assign_cx.test | COMPILE | 0.090959 | 0.208573 | 0.262425 | — | — | — |
| variant_value_assign.test | RUN | 0.189661 | 0.617417 | 0.757735 | 0.001532 | 0.001654 | 0.001283 |
| variant_value_assign_cx.test | COMPILE | 0.092404 | 0.210616 | 0.269696 | — | — | — |
| variant_emplace_index.test | RUN | 0.222238 | 0.720267 | 0.866449 | 0.001276 | 0.001546 | 0.001266 |
| variant_emplace_index_cx.test | COMPILE | 0.088994 | 0.212486 | 0.256048 | — | — | — |
| variant_emplace_type.test | RUN | 0.200118 | 0.600356 | 0.751673 | 0.001220 | 0.001532 | 0.001431 |
| variant_emplace_type_cx.test | COMPILE | 0.090042 | 0.211843 | 0.259867 | — | — | — |
| variant_swap.test | RUN | 0.210425 | 0.760133 | 0.807997 | 0.001342 | 0.001281 | 0.001156 |
| variant_eq_ne.test | RUN | 0.166465 | 0.446393 | 0.580929 | 0.001340 | 0.001362 | 0.001327 |
| variant_eq_ne_cx.test | COMPILE | 0.089919 | 0.205645 | 0.257710 | — | — | — |
| variant_lt_gt.test | RUN | 0.175102 | 0.512706 | 0.601277 | 0.001326 | 0.001403 | 0.001460 |
| variant_lt_gt_cx.test | COMPILE | 0.092518 | 0.205765 | 0.262541 | — | — | — |
| variant_destroy.test | RUN | 0.173901 | 0.519391 | 0.619771 | 0.001566 | 0.001516 | 0.001227 |
| variant_visit.test | RUN | 1.099281 | 4.044575 | 10.673700 | 0.001277 | 0.001889 | 0.001239 |
| variant_convert_construct.test | RUN | 0.222144 | 0.679782 | 0.872931 | 0.001197 | 0.001548 | 0.001318 |
| variant_subset.test | RUN | 0.223688 | 0.729678 | 0.935790 | 0.001374 | 0.001337 | 0.001364 |
| variant_valueless.test | RUN | 0.164173 | 0.479532 | 0.592434 | 0.001360 | 0.001543 | 0.001202 |
| variant_copy_construct_throw.test | RUN | 0.132466 | 0.345827 | 0.426913 | 0.001382 | 0.001598 | 0.001280 |
| variant_move_construct_throw.test | RUN | 0.132289 | 0.347002 | 0.425145 | 0.001317 | 0.001517 | 0.001314 |
| variant_convert_construct_throw.test | RUN | 0.133287 | 0.371143 | 0.454863 | 0.001404 | 0.001610 | 0.001300 |
| variant_copy_assign_throw.test | RUN | 0.129030 | 0.331481 | 0.424615 | 0.001505 | 0.001123 | 0.001349 |
| variant_move_assign_throw.test | RUN | 0.129370 | 0.335854 | 0.414031 | 0.001315 | 0.001512 | 0.001305 |
| variant_get_by_index_nx.test | RUN | 0.318635 | 1.634296 | 1.109674 | 0.001320 | 0.001708 | 0.001365 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.101899 | 0.241360 | 0.307041 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.315055 | 1.836084 | 1.214230 | 0.001460 | 0.001339 | 0.001277 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.090282 | 0.206894 | 0.266019 | — | — | — |
| variant_subset_nx.test | RUN | 0.239484 | 0.718401 | 0.934988 | 0.001507 | 0.001316 | 0.001386 |
| variant_hash.test | RUN | 0.233571 | 0.831512 | 0.822619 | 0.001466 | 0.001637 | 0.001462 |
| variant_trivial.test | RUN | 1.315192 | 4.713678 | 6.187055 | 0.001494 | 0.001648 | 0.001383 |
| variant_special.test | RUN | 1.286739 | 5.198497 | 6.599101 | 0.001447 | 0.001518 | 0.001230 |
| variant_visit_derived.test | RUN | 0.157338 | 0.428641 | 0.635359 | 0.001422 | 0.001711 | 0.001313 |
| variant_many_types.test | RUN | 1.443563 | 6.326710 | 9.072450 | 0.001452 | 0.001314 | 0.001433 |
| variant_visit_r.test | RUN | 0.603924 | 2.066653 | 3.493494 | 0.001286 | 0.001627 | 0.001280 |
| variant_derived_construct.test | COMPILE | 0.095066 | 0.219760 | 0.269324 | — | — | — |
| variant_visit_by_index.test | RUN | 0.216357 | 0.557998 | 0.748322 | 0.001305 | 0.001551 | 0.001373 |
| variant_ostream_insert.test | RUN | 0.149944 | 0.468240 | 0.539691 | 0.001188 | 0.001428 | 0.001393 |
| is_output_streamable.test | RUN | 0.193070 | 0.955887 | 0.735895 | 0.001301 | 0.001403 | 0.001445 |
| variant_json_value_from.test | RUN | 0.290818 | 0.746292 | 1.004331 | 0.001293 | 0.001632 | 0.001305 |
| variant_json_value_to.test | RUN | 0.361705 | 1.055175 | 1.312525 | 0.001428 | 0.001278 | 0.001456 |
| variant_uses_double_storage.test | COMPILE | 0.098122 | 0.220641 | 0.301029 | — | — | — |
| variant_derived_construct2.test | RUN | 0.133811 | 0.370841 | 0.453054 | 0.001184 | 0.001611 | 0.001292 |
| variant_visit_cx.test | COMPILE | 0.089393 | 0.204842 | 0.260452 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.090405 | 0.204571 | 0.258945 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.089932 | 0.207832 | 0.255281 | — | — | — |
| variant_index_type_126.test | RUN | 0.824045 | 2.016935 | 3.876804 | 0.001334 | 0.001576 | 0.001208 |
| variant_index_type_127.test | RUN | 0.827117 | 2.031216 | 3.886707 | 0.001220 | 0.001553 | 0.001363 |
| variant_index_type_128.test | RUN | 0.848285 | 2.125691 | 4.048194 | 0.001306 | 0.001298 | 0.001148 |
| variant_index_type_129.test | RUN | 0.849177 | 2.100469 | 3.973960 | 0.001438 | 0.001309 | 0.001252 |
| variant_index_type_254.test | RUN | 2.929530 | 8.248950 | 12.506676 | 0.001373 | 0.001246 | 0.001327 |
| variant_index_type_255.test | RUN | 2.953191 | 8.036353 | 12.471204 | 0.001293 | 0.001232 | 0.001259 |
| variant_index_type_256.test | RUN | 3.007777 | 8.435772 | 12.752677 | 0.001252 | 0.001403 | 0.001125 |
| variant_index_type_257.test | RUN | 3.004311 | 8.509534 | 12.894675 | 0.001216 | 0.001420 | 0.001212 |
| variant_default_construct_cx_2.test | COMPILE | 0.093624 | 0.201500 | 0.285873 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.084455 | 0.202159 | 0.286304 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.089662 | 0.202753 | 0.248596 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.090755 | 0.200374 | 0.250346 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.089559 | 0.206121 | 0.249826 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.087498 | 0.203655 | 0.253357 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.064794 | 0.192181 | 0.245503 | — | — | — |
| variant_issue_55.test | RUN | 0.141549 | 0.373740 | 0.417389 | 0.001027 | 0.001102 | 0.000899 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.988× | 0.990×, 0.986× | 0.990× |
| clang | 0.999× | 0.997×, 1.001× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000820s | 0.000835s | 0.000822s | byte equality observed |
| quick.test | 10 | 0.000807s | 0.000371s | 0.000835s | byte equality observed |
| variant_alternative.test | 10 | 0.000819s | 0.000847s | 0.000819s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000837s | 0.000838s | 0.000853s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000863s | 0.000849s | 0.000882s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000838s | 0.000823s | 0.000805s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000850s | 0.000861s | 0.000840s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000827s | 0.000852s | 0.000824s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000844s | 0.000861s | 0.000860s | byte equality observed |
| variant_default_construct.test | 10 | 0.000819s | 0.000863s | 0.000826s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000832s | 0.000862s | 0.000821s | byte equality observed |
| variant_destroy.test | 10 | 0.000836s | 0.000818s | 0.000849s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000840s | 0.000829s | 0.000827s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000824s | 0.000864s | 0.000847s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000822s | 0.000823s | 0.000841s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000873s | 0.000858s | 0.000881s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000851s | 0.000829s | 0.000852s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000885s | 0.000867s | 0.000838s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000830s | 0.000853s | 0.000833s | byte equality observed |
| variant_hash.test | 10 | 0.000842s | 0.000814s | 0.000825s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000838s | 0.000802s | 0.000824s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000859s | 0.000824s | 0.000844s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000855s | 0.000843s | 0.000849s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000838s | 0.000829s | 0.000815s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000827s | 0.000796s | 0.000824s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000833s | 0.000841s | 0.000808s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000861s | 0.000822s | 0.000832s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000815s | 0.000813s | 0.000844s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000846s | 0.000821s | 0.000831s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000852s | 0.000831s | 0.000833s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000837s | 0.000813s | 0.000831s | byte equality observed |
| variant_issue_55.test | 10 | 0.000829s | 0.000811s | 0.000849s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000854s | 0.000838s | 0.000831s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000872s | 0.000847s | 0.000842s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000819s | 0.000819s | 0.000821s | byte equality observed |
| variant_many_types.test | 10 | 0.000848s | 0.000859s | 0.000845s | byte equality observed |
| variant_move_assign.test | 10 | 0.000834s | 0.000811s | 0.000818s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000841s | 0.000847s | 0.000854s | byte equality observed |
| variant_move_construct.test | 10 | 0.000842s | 0.000818s | 0.000862s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000862s | 0.000856s | 0.000830s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000867s | 0.000874s | 0.000848s | byte equality observed |
| variant_size.test | 10 | 0.000831s | 0.000843s | 0.000850s | byte equality observed |
| variant_special.test | 10 | 0.000876s | 0.000918s | 0.000870s | byte equality observed |
| variant_subset.test | 10 | 0.000859s | 0.000854s | 0.000863s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000826s | 0.000836s | 0.000871s | byte equality observed |
| variant_swap.test | 10 | 0.000836s | 0.000862s | 0.000842s | byte equality observed |
| variant_trivial.test | 10 | 0.000865s | 0.000873s | 0.000858s | byte equality observed |
| variant_value_assign.test | 10 | 0.000854s | 0.000831s | 0.000859s | byte equality observed |
| variant_value_construct.test | 10 | 0.000882s | 0.000826s | 0.000848s | byte equality observed |
| variant_valueless.test | 10 | 0.000890s | 0.000879s | 0.000845s | byte equality observed |
| variant_visit.test | 10 | 0.000835s | 0.000846s | 0.000828s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000812s | 0.000818s | 0.000835s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000806s | 0.000837s | 0.000838s | byte equality observed |
| variant_visit_r.test | 10 | 0.000779s | 0.000812s | 0.000805s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
