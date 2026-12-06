# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.093507 | 0.205146 | 0.294329 | 0.001587 | 0.000740 | 0.001953 |
| variant_size.test | RUN | 0.148343 | 0.494389 | 0.547523 | 0.001700 | 0.001846 | 0.001858 |
| variant_alternative.test | RUN | 0.203451 | 1.574203 | 0.901945 | 0.001718 | 0.001762 | 0.001806 |
| variant_holds_alternative.test | RUN | 0.150872 | 0.376099 | 0.498782 | 0.001394 | 0.001842 | 0.001706 |
| variant_holds_alternative_cx.test | COMPILE | 0.096743 | 0.215013 | 0.288932 | — | — | — |
| variant_get_by_index.test | RUN | 0.228768 | 1.760282 | 1.064090 | 0.001686 | 0.001905 | 0.001950 |
| variant_get_by_index_cx.test | COMPILE | 0.101698 | 0.216376 | 0.282026 | — | — | — |
| variant_get_by_type.test | RUN | 0.236959 | 1.897754 | 1.189644 | 0.001770 | 0.001902 | 0.001900 |
| variant_get_by_type_cx.test | COMPILE | 0.087225 | 0.243883 | 0.251956 | — | — | — |
| variant_default_construct.test | RUN | 0.230454 | 1.373708 | 0.946309 | 0.001721 | 0.001502 | 0.001828 |
| variant_default_construct_cx.test | COMPILE | 0.093139 | 0.223132 | 0.321180 | — | — | — |
| variant_copy_construct.test | RUN | 0.330791 | 2.314045 | 1.823502 | 0.001564 | 0.001709 | 0.001424 |
| variant_copy_construct_cx.test | COMPILE | 0.105791 | 0.253037 | 0.334936 | — | — | — |
| variant_move_construct.test | RUN | 0.310075 | 1.990007 | 1.568003 | 0.001412 | 0.001602 | 0.001574 |
| variant_move_construct_cx.test | COMPILE | 0.086741 | 0.203523 | 0.247969 | — | — | — |
| variant_value_construct.test | RUN | 0.173830 | 0.500051 | 0.677374 | 0.001358 | 0.001854 | 0.001853 |
| variant_value_construct_cx.test | COMPILE | 0.094529 | 0.238800 | 0.296437 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.174724 | 0.555999 | 0.647316 | 0.001501 | 0.001891 | 0.001420 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.095625 | 0.219618 | 0.299056 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.171178 | 0.503213 | 0.632892 | 0.001481 | 0.001840 | 0.001741 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.097374 | 0.233296 | 0.308957 | — | — | — |
| variant_copy_assign.test | RUN | 0.231778 | 1.545307 | 1.021762 | 0.001404 | 0.001888 | 0.001868 |
| variant_copy_assign_cx.test | COMPILE | 0.086554 | 0.196057 | 0.244705 | — | — | — |
| variant_move_assign.test | RUN | 0.238039 | 1.549635 | 1.017557 | 0.001409 | 0.001806 | 0.001508 |
| variant_move_assign_cx.test | COMPILE | 0.086191 | 0.199887 | 0.251954 | — | — | — |
| variant_value_assign.test | RUN | 0.185214 | 0.551526 | 0.707580 | 0.001394 | 0.001756 | 0.001427 |
| variant_value_assign_cx.test | COMPILE | 0.087549 | 0.191198 | 0.242991 | — | — | — |
| variant_emplace_index.test | RUN | 0.203664 | 0.628702 | 0.783652 | 0.001656 | 0.001536 | 0.001956 |
| variant_emplace_index_cx.test | COMPILE | 0.088390 | 0.190766 | 0.253002 | — | — | — |
| variant_emplace_type.test | RUN | 0.185620 | 0.555251 | 0.740465 | 0.001756 | 0.001398 | 0.001686 |
| variant_emplace_type_cx.test | COMPILE | 0.088080 | 0.188564 | 0.255357 | — | — | — |
| variant_swap.test | RUN | 0.187556 | 0.650106 | 0.762453 | 0.001299 | 0.001804 | 0.001864 |
| variant_eq_ne.test | RUN | 0.160180 | 0.405762 | 0.536530 | 0.001905 | 0.001547 | 0.001839 |
| variant_eq_ne_cx.test | COMPILE | 0.088471 | 0.195055 | 0.255816 | — | — | — |
| variant_lt_gt.test | RUN | 0.161061 | 0.467923 | 0.532599 | 0.001699 | 0.001953 | 0.001678 |
| variant_lt_gt_cx.test | COMPILE | 0.090102 | 0.191172 | 0.241055 | — | — | — |
| variant_destroy.test | RUN | 0.164914 | 0.468531 | 0.546764 | 0.001644 | 0.001938 | 0.001831 |
| variant_visit.test | RUN | 0.969792 | 3.582342 | 9.701364 | 0.001652 | 0.001744 | 0.001566 |
| variant_convert_construct.test | RUN | 0.200700 | 0.613632 | 0.800654 | 0.001813 | 0.001932 | 0.001927 |
| variant_subset.test | RUN | 0.208133 | 0.666468 | 0.861609 | 0.001725 | 0.001968 | 0.001521 |
| variant_valueless.test | RUN | 0.164260 | 0.424070 | 0.591568 | 0.001475 | 0.001637 | 0.001810 |
| variant_copy_construct_throw.test | RUN | 0.128842 | 0.317628 | 0.398526 | 0.001585 | 0.001817 | 0.001866 |
| variant_move_construct_throw.test | RUN | 0.126012 | 0.290173 | 0.387018 | 0.001492 | 0.001551 | 0.001610 |
| variant_convert_construct_throw.test | RUN | 0.140561 | 0.341287 | 0.408502 | 0.001615 | 0.001665 | 0.001487 |
| variant_copy_assign_throw.test | RUN | 0.126350 | 0.298206 | 0.395507 | 0.001573 | 0.001702 | 0.001786 |
| variant_move_assign_throw.test | RUN | 0.126242 | 0.294307 | 0.400138 | 0.001396 | 0.001644 | 0.001825 |
| variant_get_by_index_nx.test | RUN | 0.279512 | 1.480578 | 1.014635 | 0.001454 | 0.001816 | 0.001680 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.099484 | 0.259890 | 0.287076 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.276849 | 1.653977 | 1.107416 | 0.001692 | 0.002117 | 0.001852 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.084604 | 0.195165 | 0.232157 | — | — | — |
| variant_subset_nx.test | RUN | 0.223053 | 0.633941 | 0.851220 | 0.001359 | 0.001605 | 0.001664 |
| variant_hash.test | RUN | 0.209184 | 0.771583 | 0.770504 | 0.001805 | 0.001703 | 0.001956 |
| variant_trivial.test | RUN | 1.172210 | 4.285163 | 5.987830 | 0.001698 | 0.001556 | 0.001888 |
| variant_special.test | RUN | 1.137508 | 4.420478 | 6.308849 | 0.001722 | 0.001994 | 0.001703 |
| variant_visit_derived.test | RUN | 0.150784 | 0.385017 | 0.610465 | 0.001733 | 0.001988 | 0.001852 |
| variant_many_types.test | RUN | 1.277772 | 5.656866 | 8.328616 | 0.001594 | 0.001840 | 0.001848 |
| variant_visit_r.test | RUN | 0.503863 | 1.665863 | 3.179458 | 0.001727 | 0.001864 | 0.001808 |
| variant_derived_construct.test | COMPILE | 0.090351 | 0.193310 | 0.267100 | — | — | — |
| variant_visit_by_index.test | RUN | 0.248002 | 0.516343 | 0.749944 | 0.001430 | 0.003892 | 0.001820 |
| variant_ostream_insert.test | RUN | 0.188920 | 0.416870 | 0.426548 | 0.001664 | 0.001656 | 0.001623 |
| is_output_streamable.test | RUN | 0.183997 | 0.808223 | 0.700936 | 0.001594 | 0.001532 | 0.001782 |
| variant_json_value_from.test | RUN | 0.279660 | 0.677150 | 0.839702 | 0.001488 | 0.001818 | 0.001767 |
| variant_json_value_to.test | RUN | 0.327497 | 0.913528 | 1.151509 | 0.001732 | 0.001778 | 0.001718 |
| variant_uses_double_storage.test | COMPILE | 0.095616 | 0.196963 | 0.263710 | — | — | — |
| variant_derived_construct2.test | RUN | 0.128527 | 0.324961 | 0.397612 | 0.001296 | 0.001872 | 0.001399 |
| variant_visit_cx.test | COMPILE | 0.086181 | 0.199491 | 0.243220 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.084844 | 0.200693 | 0.243103 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.083745 | 0.189591 | 0.219336 | — | — | — |
| variant_index_type_126.test | RUN | 0.891641 | 1.871183 | 3.495436 | 0.001739 | 0.001872 | 0.001789 |
| variant_index_type_127.test | RUN | 0.881966 | 1.874770 | 3.530580 | 0.001642 | 0.001668 | 0.001593 |
| variant_index_type_128.test | RUN | 0.890400 | 1.916480 | 3.673200 | 0.001529 | 0.001679 | 0.001579 |
| variant_index_type_129.test | RUN | 0.910634 | 1.882398 | 3.603892 | 0.001723 | 0.001793 | 0.001811 |
| variant_index_type_254.test | RUN | 2.948407 | 6.947819 | 11.534080 | 0.001708 | 0.001788 | 0.001752 |
| variant_index_type_255.test | RUN | 3.020425 | 6.970258 | 11.442349 | 0.001563 | 0.001464 | 0.001604 |
| variant_index_type_256.test | RUN | 3.049872 | 7.213570 | 11.651049 | 0.001232 | 0.001662 | 0.001699 |
| variant_index_type_257.test | RUN | 2.993283 | 7.270353 | 11.711397 | 0.001562 | 0.001692 | 0.001564 |
| variant_default_construct_cx_2.test | COMPILE | 0.090511 | 0.179593 | 0.241042 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.090180 | 0.188563 | 0.230382 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.089006 | 0.188529 | 0.231340 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.090883 | 0.189789 | 0.240291 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.094165 | 0.185149 | 0.248608 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.088514 | 0.185801 | 0.242106 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.087076 | 0.142517 | 0.219304 | — | — | — |
| variant_issue_55.test | RUN | 0.133742 | 0.322806 | 0.394195 | 0.001263 | 0.001185 | 0.001346 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.971× | 0.987×, 0.956× | 0.974× |
| clang | 0.971× | 0.976×, 0.966× | 0.976× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.001109s | 0.001044s | 0.001122s | byte equality observed |
| quick.test | 10 | 0.001100s | 0.000475s | 0.001079s | byte equality observed |
| variant_alternative.test | 10 | 0.001096s | 0.001061s | 0.001110s | byte equality observed |
| variant_convert_construct.test | 10 | 0.001118s | 0.001029s | 0.001116s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.001131s | 0.001053s | 0.001153s | byte equality observed |
| variant_copy_assign.test | 10 | 0.001105s | 0.001065s | 0.001110s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.001141s | 0.001058s | 0.001130s | byte equality observed |
| variant_copy_construct.test | 10 | 0.001101s | 0.001054s | 0.001103s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.001121s | 0.001053s | 0.001135s | byte equality observed |
| variant_default_construct.test | 10 | 0.001121s | 0.001074s | 0.001088s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.001110s | 0.001028s | 0.001113s | byte equality observed |
| variant_destroy.test | 10 | 0.001110s | 0.001034s | 0.001102s | byte equality observed |
| variant_emplace_index.test | 10 | 0.001108s | 0.001042s | 0.001109s | byte equality observed |
| variant_emplace_type.test | 10 | 0.001093s | 0.001039s | 0.001103s | byte equality observed |
| variant_eq_ne.test | 10 | 0.001116s | 0.001042s | 0.001108s | byte equality observed |
| variant_get_by_index.test | 10 | 0.001165s | 0.001114s | 0.001170s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.001114s | 0.001055s | 0.001112s | byte equality observed |
| variant_get_by_type.test | 10 | 0.001173s | 0.001133s | 0.001142s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.001136s | 0.001050s | 0.001098s | byte equality observed |
| variant_hash.test | 10 | 0.001111s | 0.001039s | 0.001086s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.001096s | 0.001017s | 0.001120s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.001117s | 0.001044s | 0.001100s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.001110s | 0.001058s | 0.001097s | byte equality observed |
| variant_index_type_126.test | 10 | 0.001122s | 0.001044s | 0.001094s | byte equality observed |
| variant_index_type_127.test | 10 | 0.001108s | 0.001045s | 0.001088s | byte equality observed |
| variant_index_type_128.test | 10 | 0.001125s | 0.001031s | 0.001106s | byte equality observed |
| variant_index_type_129.test | 10 | 0.001093s | 0.001060s | 0.001128s | byte equality observed |
| variant_index_type_254.test | 10 | 0.001095s | 0.001051s | 0.001128s | byte equality observed |
| variant_index_type_255.test | 10 | 0.001100s | 0.001042s | 0.001108s | byte equality observed |
| variant_index_type_256.test | 10 | 0.001106s | 0.001052s | 0.001095s | byte equality observed |
| variant_index_type_257.test | 10 | 0.001111s | 0.001049s | 0.001080s | byte equality observed |
| variant_issue_55.test | 10 | 0.001115s | 0.001072s | 0.001104s | byte equality observed |
| variant_json_value_from.test | 10 | 0.001146s | 0.001099s | 0.001131s | byte equality observed |
| variant_json_value_to.test | 10 | 0.001142s | 0.001101s | 0.001132s | byte equality observed |
| variant_lt_gt.test | 10 | 0.001111s | 0.001058s | 0.001078s | byte equality observed |
| variant_many_types.test | 10 | 0.001178s | 0.001095s | 0.001141s | byte equality observed |
| variant_move_assign.test | 10 | 0.001112s | 0.001083s | 0.001097s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.001128s | 0.001089s | 0.001145s | byte equality observed |
| variant_move_construct.test | 10 | 0.001112s | 0.001066s | 0.001109s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.001152s | 0.001101s | 0.001142s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.001121s | 0.001094s | 0.001130s | byte equality observed |
| variant_size.test | 10 | 0.001097s | 0.001062s | 0.001089s | byte equality observed |
| variant_special.test | 10 | 0.001228s | 0.001147s | 0.001220s | byte equality observed |
| variant_subset.test | 10 | 0.001124s | 0.001092s | 0.001125s | byte equality observed |
| variant_subset_nx.test | 10 | 0.001120s | 0.001057s | 0.001105s | byte equality observed |
| variant_swap.test | 10 | 0.001126s | 0.001063s | 0.001106s | byte equality observed |
| variant_trivial.test | 10 | 0.001208s | 0.001129s | 0.001136s | byte equality observed |
| variant_value_assign.test | 10 | 0.001112s | 0.001051s | 0.001107s | byte equality observed |
| variant_value_construct.test | 10 | 0.001106s | 0.001056s | 0.001125s | byte equality observed |
| variant_valueless.test | 10 | 0.001140s | 0.001112s | 0.001164s | byte equality observed |
| variant_visit.test | 10 | 0.001124s | 0.001086s | 0.001113s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.001085s | 0.001053s | 0.001125s | byte equality observed |
| variant_visit_derived.test | 10 | 0.001112s | 0.001043s | 0.001114s | byte equality observed |
| variant_visit_r.test | 10 | 0.001105s | 0.001044s | 0.001155s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
