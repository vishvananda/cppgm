# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.028798 | 0.059478 | 0.090635 | — | — | — |
| complex_h.test | COMPILE | 0.114195 | 0.253785 | 0.338455 | — | — | — |
| mp_size.test | RUN | 0.138434 | 0.842928 | 0.478517 | 0.001037 | 0.001145 | 0.001089 |
| mp_size_2.test | RUN | 0.011989 | 0.028860 | 0.041156 | 0.000494 | 0.000460 | 0.001025 |
| mp_empty.test | RUN | 0.132102 | 0.511890 | 0.454538 | 0.001034 | 0.001252 | 0.001018 |
| mp_empty_2.test | RUN | 0.011918 | 0.029067 | 0.041636 | 0.000484 | 0.000488 | 0.001038 |
| mp_assign.test | RUN | 0.151155 | 1.116621 | 0.571923 | 0.001015 | 0.001294 | 0.001051 |
| mp_assign_2.test | RUN | 0.011618 | 0.028826 | 0.040177 | 0.000410 | 0.000471 | 0.000933 |
| mp_clear.test | RUN | 0.122064 | 0.473939 | 0.436636 | 0.001086 | 0.001245 | 0.001016 |
| mp_clear_2.test | RUN | 0.011562 | 0.027678 | 0.040123 | 0.000461 | 0.000477 | 0.001076 |
| mp_front.test | RUN | 0.136597 | 0.748029 | 0.500291 | 0.001027 | 0.001278 | 0.000996 |
| mp_front_2.test | RUN | 0.011502 | 0.026831 | 0.043143 | 0.000475 | 0.000498 | 0.001015 |
| mp_pop_front.test | RUN | 0.134692 | 0.789000 | 0.517039 | 0.001039 | 0.001281 | 0.001099 |
| mp_pop_front_2.test | RUN | 0.011519 | 0.029363 | 0.039413 | 0.000502 | 0.000512 | 0.000813 |
| mp_second.test | RUN | 0.128341 | 0.491488 | 0.489561 | 0.000921 | 0.001231 | 0.001050 |
| mp_second_2.test | RUN | 0.011730 | 0.028156 | 0.040953 | 0.000485 | 0.000502 | 0.001086 |
| mp_third.test | RUN | 0.129746 | 0.459326 | 0.433240 | 0.000974 | 0.000921 | 0.001027 |
| mp_third_2.test | RUN | 0.011557 | 0.028317 | 0.041164 | 0.000501 | 0.000523 | 0.001073 |
| mp_push_front.test | RUN | 0.181265 | 1.700312 | 0.817722 | 0.001057 | 0.001204 | 0.001057 |
| mp_push_front_2.test | RUN | 0.011114 | 0.028238 | 0.039632 | 0.000508 | 0.000490 | 0.001000 |
| mp_push_back.test | RUN | 0.181446 | 1.703242 | 0.831498 | 0.000966 | 0.001225 | 0.001109 |
| mp_push_back_2.test | RUN | 0.011124 | 0.029589 | 0.041372 | 0.000475 | 0.000515 | 0.000982 |
| mp_rename.test | RUN | 0.167307 | 1.564421 | 0.719259 | 0.001000 | 0.001216 | 0.001071 |
| mp_rename_2.test | RUN | 0.011258 | 0.029313 | 0.040417 | 0.000492 | 0.000454 | 0.001059 |
| mp_append.test | RUN | 0.167106 | 1.770362 | 0.787776 | 0.001011 | 0.001215 | 0.001053 |
| mp_append_2.test | RUN | 0.410170 | 3.972818 | 1.074324 | 0.000940 | 0.001194 | 0.001009 |
| mp_append_3.test | RUN | 0.010990 | 0.028905 | 0.041865 | 0.000476 | 0.000489 | 0.001014 |
| mp_append_sf.test | RUN | 0.120821 | 0.410259 | 0.419464 | 0.001000 | 0.001169 | 0.000958 |
| mp_replace_front.test | RUN | 0.152715 | 1.241947 | 0.634778 | 0.001038 | 0.001235 | 0.001094 |
| mp_replace_front_2.test | RUN | 0.011694 | 0.029861 | 0.040508 | 0.000479 | 0.000489 | 0.001039 |
| mp_replace_second.test | RUN | 0.154843 | 0.804701 | 0.569563 | 0.001020 | 0.001151 | 0.001010 |
| mp_replace_second_2.test | RUN | 0.011838 | 0.028806 | 0.042288 | 0.000505 | 0.000467 | 0.001025 |
| mp_replace_third.test | RUN | 0.140642 | 0.661633 | 0.525010 | 0.001023 | 0.001116 | 0.001129 |
| mp_replace_third_2.test | RUN | 0.010960 | 0.028379 | 0.040772 | 0.000487 | 0.000512 | 0.000998 |
| mp_apply_q.test | RUN | 0.165189 | 1.526216 | 0.709159 | 0.001088 | 0.001185 | 0.001070 |
| mp_apply_q_sf.test | RUN | 0.127514 | 0.430089 | 0.433121 | 0.001045 | 0.000895 | 0.001018 |
| mp_is_list.test | RUN | 0.133097 | 0.514906 | 0.432142 | 0.001069 | 0.001067 | 0.001115 |
| mp_list_c.test | RUN | 0.135033 | 0.632970 | 0.498016 | 0.001034 | 0.001271 | 0.001139 |
| mp_transform_front.test | RUN | 0.149614 | 1.271099 | 0.604638 | 0.001000 | 0.001279 | 0.001088 |
| mp_transform_front_2.test | RUN | 0.011250 | 0.029015 | 0.042367 | 0.000376 | 0.000504 | 0.001044 |
| mp_transform_second.test | RUN | 0.144597 | 1.072752 | 0.552767 | 0.001023 | 0.001102 | 0.001034 |
| mp_transform_second_2.test | RUN | 0.011812 | 0.028356 | 0.043245 | 0.000461 | 0.000456 | 0.000961 |
| mp_transform_third.test | RUN | 0.138311 | 0.793887 | 0.501026 | 0.001078 | 0.001262 | 0.001043 |
| mp_transform_third_2.test | RUN | 0.009141 | 0.029221 | 0.039989 | 0.000522 | 0.000490 | 0.000890 |
| mp_list_v.test | RUN | 0.011334 | 0.027818 | 0.038361 | 0.000415 | 0.000461 | 0.001056 |
| mp_rename_v.test | RUN | 0.011681 | 0.027708 | 0.039164 | 0.000501 | 0.000514 | 0.001046 |
| mp_is_value_list.test | RUN | 0.124804 | 0.314612 | 0.408545 | 0.001066 | 0.001266 | 0.001004 |
| mp_transform.test | RUN | 0.320390 | 2.685809 | 1.334858 | 0.001105 | 0.001188 | 0.000993 |
| mp_transform_2.test | RUN | 0.114378 | 0.272295 | 0.376773 | 0.001061 | 0.001217 | 0.000983 |
| mp_transform_q.test | RUN | 0.319268 | 2.524622 | 1.289200 | 0.001041 | 0.001176 | 0.001108 |
| mp_transform_q_2.test | RUN | 0.320300 | 0.786527 | 1.606168 | 0.001079 | 0.001181 | 0.001084 |
| mp_transform_sf.test | RUN | 0.128733 | 0.439218 | 0.445375 | 0.001039 | 0.001205 | 0.001216 |
| mp_transform_if.test | RUN | 0.163076 | 1.258343 | 0.683066 | 0.001066 | 0.001232 | 0.001226 |
| mp_transform_if_q.test | RUN | 0.166803 | 1.260438 | 0.696766 | 0.001017 | 0.001110 | 0.001127 |
| mp_filter.test | RUN | 0.143781 | 0.732853 | 0.523001 | 0.001078 | 0.001138 | 0.000873 |
| mp_fill.test | RUN | 0.137607 | 0.551233 | 0.479495 | 0.001039 | 0.001257 | 0.000974 |
| mp_fill_2.test | RUN | 0.021213 | 0.042152 | 0.066542 | 0.000479 | 0.000520 | 0.000977 |
| mp_count.test | RUN | 0.277846 | 1.325405 | 0.764840 | 0.001046 | 0.001260 | 0.001188 |
| mp_count_if.test | RUN | 0.278898 | 1.375621 | 0.826237 | 0.000949 | 0.001191 | 0.000997 |
| mp_count_if_q.test | RUN | 0.142814 | 0.894877 | 0.496025 | 0.001394 | 0.001131 | 0.001201 |
| mp_contains.test | RUN | 0.134903 | 0.531465 | 0.458585 | 0.001084 | 0.001254 | 0.001008 |
| mp_starts_with.test | RUN | 0.138838 | 0.529532 | 0.456085 | 0.001102 | 0.001239 | 0.001076 |
| mp_starts_with_sf.test | RUN | 0.131266 | 0.446286 | 0.450437 | 0.001165 | 0.001082 | 0.000993 |
| mp_repeat.test | RUN | 0.208678 | 2.242545 | 0.906581 | 0.001074 | 0.001175 | 0.001041 |
| mp_repeat_2.test | RUN | 0.019845 | 0.045334 | 0.065155 | 0.000482 | 0.000512 | 0.000966 |
| mp_repeat_3.test | RUN | 0.172995 | 0.279324 | 0.423569 | 0.001042 | 0.001092 | 0.001105 |
| mp_product.test | RUN | 0.164000 | 1.352212 | 0.634752 | 0.001111 | 0.001286 | 0.001045 |
| mp_drop.test | RUN | 0.178029 | 1.698215 | 0.753193 | 0.001051 | 0.001142 | 0.001139 |
| mp_drop_2.test | RUN | 0.020829 | 0.045060 | 0.070747 | 0.000464 | 0.000493 | 0.001000 |
| mp_iota.test | RUN | 0.168089 | 1.427503 | 0.656249 | 0.001222 | 0.001103 | 0.001112 |
| mp_iota_2.test | RUN | 0.180197 | 1.714306 | 0.751049 | 0.000964 | 0.001257 | 0.001020 |
| mp_at.test | RUN | 0.142384 | 0.734002 | 0.524675 | 0.001016 | 0.001186 | 0.001062 |
| mp_at_2.test | RUN | 0.020717 | 0.044712 | 0.072447 | 0.000448 | 0.000499 | 0.001025 |
| mp_at_sf.test | RUN | 0.135000 | 0.451454 | 0.441576 | 0.001057 | 0.001170 | 0.001017 |
| mp_take.test | RUN | 0.239014 | 2.216215 | 0.894623 | 0.001131 | 0.001245 | 0.001089 |
| mp_take_2.test | RUN | 0.019992 | 0.042283 | 0.067499 | 0.000505 | 0.000427 | 0.000973 |
| mp_slice.test | RUN | 0.280580 | 2.275937 | 1.149450 | 0.001166 | 0.001264 | 0.001029 |
| mp_slice_2.test | RUN | 0.019684 | 0.041953 | 0.066283 | 0.000524 | 0.000493 | 0.001128 |
| mp_replace.test | RUN | 0.170939 | 1.148774 | 0.725329 | 0.001028 | 0.001221 | 0.001126 |
| mp_replace_if.test | RUN | 0.165716 | 0.987597 | 0.663944 | 0.001065 | 0.001164 | 0.000998 |
| mp_replace_if_q.test | RUN | 0.164827 | 0.992311 | 0.654735 | 0.001039 | 0.001168 | 0.001153 |
| mp_copy_if.test | RUN | 0.167763 | 1.410855 | 0.629720 | 0.001080 | 0.001328 | 0.001074 |
| mp_copy_if_q.test | RUN | 0.169321 | 1.422223 | 0.632828 | 0.001119 | 0.001199 | 0.000981 |
| mp_remove.test | RUN | 0.163918 | 0.944908 | 0.638677 | 0.000977 | 0.001185 | 0.001093 |
| mp_remove_if.test | RUN | 0.176318 | 1.494638 | 0.674097 | 0.001090 | 0.001147 | 0.001044 |
| mp_remove_if_q.test | RUN | 0.177311 | 1.483381 | 0.680219 | 0.001037 | 0.001101 | 0.001030 |
| mp_partition.test | RUN | 0.169182 | 1.409464 | 0.734400 | 0.001044 | 0.001229 | 0.001075 |
| mp_partition_q.test | RUN | 0.169391 | 1.417808 | 0.736658 | 0.001036 | 0.001242 | 0.000973 |
| mp_sort.test | RUN | 0.158449 | 1.008543 | 0.626962 | 0.001030 | 0.001226 | 0.001067 |
| mp_sort_q.test | RUN | 0.159070 | 0.988796 | 0.629063 | 0.001035 | 0.001230 | 0.001036 |
| mp_find.test | RUN | 0.148776 | 1.069483 | 0.532002 | 0.001017 | 0.001169 | 0.001090 |
| mp_find_if.test | RUN | 0.146112 | 0.988513 | 0.515615 | 0.001110 | 0.001272 | 0.001044 |
| mp_find_if_q.test | RUN | 0.160984 | 1.105477 | 0.626153 | 0.001043 | 0.001233 | 0.001081 |
| mp_reverse.test | RUN | 0.331260 | 2.970758 | 1.255794 | 0.001077 | 0.001196 | 0.001003 |
| mp_fold.test | RUN | 0.605396 | 2.270693 | 3.201080 | 0.001126 | 0.001151 | 0.001069 |
| mp_fold_q.test | RUN | 0.147726 | 0.990141 | 0.602451 | 0.000976 | 0.001105 | 0.001019 |
| mp_fold_q_sf.test | RUN | 0.136072 | 0.450019 | 0.455773 | 0.001057 | 0.001193 | 0.001057 |
| mp_reverse_fold.test | RUN | 0.280106 | 2.224708 | 0.884784 | 0.001034 | 0.001202 | 0.001121 |
| mp_reverse_fold_q.test | RUN | 0.154853 | 1.206477 | 0.633547 | 0.001059 | 0.001200 | 0.001069 |
| mp_unique.test | RUN | 0.157111 | 1.084380 | 0.623741 | 0.000744 | 0.001210 | 0.001033 |
| mp_unique_if.test | RUN | 0.282057 | 2.301186 | 0.988479 | 0.001099 | 0.001189 | 0.001126 |
| mp_unique_if_q.test | RUN | 0.255351 | 2.246536 | 0.814695 | 0.001167 | 0.001158 | 0.001209 |
| mp_all_of.test | RUN | 0.379479 | 1.201089 | 1.037250 | 0.000999 | 0.001254 | 0.001026 |
| mp_all_of_q.test | RUN | 0.133319 | 0.526544 | 0.458781 | 0.001138 | 0.001236 | 0.001130 |
| mp_any_of.test | RUN | 0.378201 | 1.244854 | 1.023899 | 0.001210 | 0.001130 | 0.001023 |
| mp_any_of_q.test | RUN | 0.139975 | 0.530747 | 0.442865 | 0.001317 | 0.001274 | 0.001083 |
| mp_none_of.test | RUN | 0.375706 | 1.240414 | 1.026355 | 0.001098 | 0.001216 | 0.001103 |
| mp_none_of_q.test | RUN | 0.141099 | 0.521060 | 0.441384 | 0.001032 | 0.001167 | 0.000961 |
| mp_replace_at.test | RUN | 0.172349 | 1.095039 | 0.671280 | 0.001052 | 0.001290 | 0.001079 |
| mp_replace_at_c.test | RUN | 0.166082 | 1.108654 | 0.705384 | 0.001064 | 0.001161 | 0.001017 |
| mp_for_each.test | RUN | 0.152423 | 0.696776 | 0.697912 | 0.001011 | 0.001259 | 0.001032 |
| mp_insert.test | RUN | 0.268334 | 2.237058 | 1.048099 | 0.001181 | 0.001153 | 0.001034 |
| mp_insert_2.test | RUN | 0.020420 | 0.044143 | 0.066691 | 0.000510 | 0.000419 | 0.000989 |
| mp_erase.test | RUN | 0.285465 | 2.383367 | 1.231779 | 0.001033 | 0.001258 | 0.001083 |
| mp_erase_2.test | RUN | 0.020774 | 0.043259 | 0.065802 | 0.000454 | 0.000455 | 0.001000 |
| mp_with_index.test | RUN | 0.382189 | 4.811303 | 2.575800 | 0.001339 | 0.001520 | 0.001283 |
| mp_with_index_cx.test | RUN | 0.002502 | 0.013144 | 0.017602 | 0.000460 | 0.000497 | 0.001001 |
| mp_from_sequence.test | RUN | 0.164950 | 1.250459 | 0.673200 | 0.000969 | 0.001204 | 0.001079 |
| mp_from_sequence_2.test | RUN | 0.172664 | 1.454642 | 0.742340 | 0.001148 | 0.001173 | 0.001094 |
| mp_from_sequence_3.test | RUN | 0.139501 | 0.630424 | 0.518721 | 0.000936 | 0.001183 | 0.000947 |
| mp_min_element.test | RUN | 0.137145 | 0.572650 | 0.474584 | 0.001031 | 0.001160 | 0.001099 |
| mp_min_element_2.test | RUN | 0.020019 | 0.045910 | 0.071278 | 0.000500 | 0.000457 | 0.001172 |
| mp_min_element_q.test | RUN | 0.133444 | 0.571635 | 0.467778 | 0.001001 | 0.001238 | 0.000962 |
| mp_min_element_q_2.test | RUN | 0.019787 | 0.043293 | 0.064807 | 0.000440 | 0.000471 | 0.000994 |
| mp_max_element.test | RUN | 0.130424 | 0.578188 | 0.468833 | 0.000977 | 0.001134 | 0.001065 |
| mp_max_element_2.test | RUN | 0.020064 | 0.043715 | 0.066710 | 0.000458 | 0.000515 | 0.001005 |
| mp_max_element_q.test | RUN | 0.136044 | 0.582575 | 0.486078 | 0.001049 | 0.001136 | 0.001111 |
| mp_max_element_q_2.test | RUN | 0.019865 | 0.043908 | 0.063351 | 0.000490 | 0.000453 | 0.000964 |
| mp_nth_element.test | RUN | 0.150493 | 0.827214 | 0.596300 | 0.001051 | 0.001113 | 0.000782 |
| mp_nth_element_q.test | RUN | 0.147589 | 0.818822 | 0.582880 | 0.000960 | 0.001381 | 0.000991 |
| mp_back.test | RUN | 0.146551 | 0.660822 | 0.550589 | 0.001005 | 0.000815 | 0.000939 |
| mp_back_2.test | RUN | 0.022016 | 0.042662 | 0.071808 | 0.000481 | 0.000470 | 0.001001 |
| mp_pop_back.test | RUN | 0.463523 | 4.563051 | 1.227193 | 0.000936 | 0.001107 | 0.001084 |
| mp_pop_back_2.test | RUN | 0.019689 | 0.043285 | 0.068926 | 0.000446 | 0.000481 | 0.001057 |
| mp_flatten.test | RUN | 0.173083 | 1.602152 | 0.791511 | 0.001144 | 0.001247 | 0.001020 |
| mp_rotate_left.test | RUN | 0.181144 | 1.739233 | 0.778634 | 0.001027 | 0.001218 | 0.001069 |
| mp_rotate_right.test | RUN | 0.181319 | 1.725474 | 0.797722 | 0.001052 | 0.001166 | 0.001168 |
| mp_power_set.test | RUN | 0.180251 | 1.661787 | 0.807141 | 0.000989 | 0.001203 | 0.001165 |
| mp_partial_sum.test | RUN | 0.246513 | 2.258329 | 0.919821 | 0.001098 | 0.001196 | 0.001042 |
| mp_iterate.test | RUN | 0.156877 | 0.652374 | 0.624867 | 0.001084 | 0.001180 | 0.001103 |
| mp_pairwise_fold.test | RUN | 0.177606 | 1.517617 | 0.818264 | 0.001001 | 0.001175 | 0.000998 |
| mp_pairwise_fold_q.test | RUN | 0.132695 | 0.435893 | 0.449029 | 0.001031 | 0.001168 | 0.000924 |
| mp_sliding_fold.test | RUN | 0.359087 | 2.976832 | 1.530302 | 0.001076 | 0.001151 | 0.001228 |
| mp_sliding_fold_q.test | RUN | 0.363646 | 2.954991 | 1.510918 | 0.001026 | 0.001103 | 0.000993 |
| mp_intersperse.test | RUN | 0.166161 | 1.088550 | 0.700840 | 0.001068 | 0.001272 | 0.001135 |
| mp_split.test | RUN | 0.253244 | 2.124176 | 0.956041 | 0.001033 | 0.001202 | 0.001011 |
| mp_join.test | RUN | 0.192788 | 1.763286 | 0.875045 | 0.001048 | 0.001169 | 0.001101 |
| integral.test | RUN | 0.137723 | 0.774142 | 0.530717 | 0.001051 | 0.001213 | 0.001035 |
| mp_value.test | RUN | 0.008773 | 0.023597 | 0.030804 | 0.000480 | 0.000434 | 0.001031 |
| mp_identity.test | RUN | 0.124005 | 0.711927 | 0.489952 | 0.001080 | 0.001206 | 0.000992 |
| mp_inherit.test | RUN | 0.127389 | 0.509065 | 0.458179 | 0.001148 | 0.001186 | 0.001056 |
| mp_if.test | RUN | 0.127536 | 0.568715 | 0.469619 | 0.001027 | 0.001091 | 0.001086 |
| mp_if_sf.test | RUN | 0.121011 | 0.424469 | 0.411182 | 0.001044 | 0.001176 | 0.000810 |
| mp_eval_if.test | RUN | 0.133316 | 0.615697 | 0.475955 | 0.001019 | 0.001310 | 0.001008 |
| mp_eval_if_sf.test | RUN | 0.124920 | 0.427930 | 0.425586 | 0.001055 | 0.001285 | 0.001054 |
| mp_valid.test | RUN | 0.128434 | 0.436628 | 0.429092 | 0.001006 | 0.001071 | 0.001105 |
| mp_defer.test | RUN | 0.137367 | 0.740448 | 0.514152 | 0.001197 | 0.001174 | 0.000891 |
| mp_quote.test | RUN | 0.141613 | 0.752247 | 0.539684 | 0.000963 | 0.001249 | 0.001003 |
| mp_invoke_q.test | RUN | 0.154323 | 0.999185 | 0.596358 | 0.001176 | 0.001223 | 0.001014 |
| mp_invoke_q_sf.test | RUN | 0.124142 | 0.439151 | 0.424025 | 0.001076 | 0.001239 | 0.000999 |
| mp_quote_trait.test | RUN | 0.134239 | 0.821161 | 0.510830 | 0.001030 | 0.001193 | 0.001033 |
| mp_cond.test | RUN | 0.130813 | 0.508076 | 0.447544 | 0.001020 | 0.001130 | 0.001025 |
| mp_cond_sf.test | RUN | 0.124149 | 0.435253 | 0.416756 | 0.001073 | 0.001181 | 0.000979 |
| mp_not_fn.test | RUN | 0.119482 | 0.428593 | 0.408729 | 0.001047 | 0.001097 | 0.001025 |
| mp_eval_if_not.test | RUN | 0.133049 | 0.626095 | 0.463663 | 0.000986 | 0.001243 | 0.001048 |
| mp_eval_or.test | RUN | 0.121803 | 0.322637 | 0.438720 | 0.001021 | 0.001088 | 0.001058 |
| mp_compose.test | RUN | 0.140454 | 1.027030 | 0.573902 | 0.001076 | 0.001087 | 0.000998 |
| mp_valid_and_true.test | RUN | 0.129827 | 0.515241 | 0.441259 | 0.000993 | 0.001283 | 0.001028 |
| mp_compose_sf.test | COMPILE | 0.028961 | 0.057268 | 0.095447 | — | — | — |
| integer_sequence.test | RUN | 0.156125 | 1.013990 | 0.658744 | 0.001039 | 0.001125 | 0.001009 |
| tuple_for_each.test | RUN | 0.124019 | 0.365970 | 0.441276 | 0.001104 | 0.001270 | 0.001023 |
| tuple_for_each_cx.test | COMPILE | 0.022845 | 0.052364 | 0.074089 | — | — | — |
| tuple_apply.test | RUN | 0.128201 | 0.359780 | 0.462033 | 0.001059 | 0.001300 | 0.000954 |
| tuple_apply_cx.test | COMPILE | 0.033376 | 0.069170 | 0.104158 | — | — | — |
| construct_from_tuple.test | RUN | 0.125482 | 0.385520 | 0.447697 | 0.001047 | 0.001325 | 0.000967 |
| construct_from_tuple_cx.test | COMPILE | 0.033356 | 0.072423 | 0.100974 | — | — | — |
| tuple_transform.test | RUN | 0.210533 | 0.798351 | 0.887785 | 0.000987 | 0.001172 | 0.001049 |
| tuple_transform_2.test | RUN | 0.172700 | 0.567596 | 0.790352 | 0.001047 | 0.001220 | 0.001050 |
| tuple_transform_cx.test | COMPILE | 0.030086 | 0.070458 | 0.104473 | — | — | — |
| mp_set_contains.test | RUN | 0.128734 | 0.527531 | 0.459603 | 0.001003 | 0.001102 | 0.000999 |
| mp_set_push_back.test | RUN | 0.173667 | 1.668592 | 0.798625 | 0.001009 | 0.001177 | 0.000987 |
| mp_set_push_front.test | RUN | 0.238311 | 1.966052 | 0.926390 | 0.001013 | 0.001290 | 0.001019 |
| mp_is_set.test | RUN | 0.136874 | 0.529076 | 0.457625 | 0.000976 | 0.001273 | 0.001082 |
| mp_set_union.test | RUN | 0.171521 | 1.383972 | 0.762066 | 0.001004 | 0.001275 | 0.000981 |
| mp_set_union_sf.test | RUN | 0.123645 | 0.419064 | 0.409280 | 0.001036 | 0.001115 | 0.001072 |
| mp_set_difference.test | RUN | 0.150275 | 1.099169 | 0.629746 | 0.000998 | 0.001224 | 0.001142 |
| mp_set_difference_sf.test | RUN | 0.126521 | 0.430349 | 0.425013 | 0.001032 | 0.001182 | 0.001039 |
| mp_set_intersection.test | RUN | 0.153888 | 1.082474 | 0.635883 | 0.001014 | 0.001208 | 0.001025 |
| mp_set_intersection_sf.test | RUN | 0.130507 | 0.416965 | 0.420263 | 0.001035 | 0.001156 | 0.001040 |
| mp_all.test | RUN | 0.128115 | 0.522062 | 0.455581 | 0.001001 | 0.001070 | 0.001102 |
| mp_all_2.test | RUN | 0.387441 | 1.118140 | 1.032998 | 0.001023 | 0.001033 | 0.001083 |
| mp_and.test | RUN | 0.124510 | 0.517492 | 0.432057 | 0.001023 | 0.001211 | 0.001099 |
| mp_any.test | RUN | 0.131856 | 0.528078 | 0.461481 | 0.001072 | 0.001234 | 0.001098 |
| mp_any_2.test | RUN | 0.382638 | 1.103139 | 0.994853 | 0.001081 | 0.001248 | 0.001192 |
| mp_or.test | RUN | 0.139280 | 0.525054 | 0.471846 | 0.001108 | 0.001161 | 0.001071 |
| mp_same.test | RUN | 0.255378 | 0.866302 | 0.709436 | 0.001094 | 0.001327 | 0.001093 |
| mp_plus.test | RUN | 0.135871 | 0.632031 | 0.536319 | 0.001022 | 0.001151 | 0.001028 |
| mp_less.test | RUN | 0.130347 | 0.523865 | 0.463002 | 0.001050 | 0.001139 | 0.001112 |
| mp_min.test | RUN | 0.123384 | 0.470209 | 0.451327 | 0.001068 | 0.001161 | 0.000952 |
| mp_max.test | RUN | 0.136669 | 0.531360 | 0.468498 | 0.001042 | 0.001362 | 0.001120 |
| mp_similar.test | RUN | 0.129303 | 0.520416 | 0.451959 | 0.001026 | 0.001215 | 0.001026 |
| mp_map_find.test | RUN | 0.151212 | 0.975040 | 0.612071 | 0.001120 | 0.001343 | 0.001099 |
| mp_map_find_2.test | RUN | 0.138215 | 0.358801 | 0.526188 | 0.001045 | 0.001026 | 0.001179 |
| mp_map_find_3.test | RUN | 0.138555 | 0.363226 | 0.517063 | 0.000908 | 0.001172 | 0.001099 |
| mp_map_find_4.test | RUN | 0.138470 | 0.341609 | 0.471271 | 0.001043 | 0.001067 | 0.001074 |
| mp_map_contains.test | RUN | 0.132675 | 0.524982 | 0.480597 | 0.001074 | 0.001148 | 0.001083 |
| mp_map_insert.test | RUN | 0.181244 | 1.855131 | 0.871260 | 0.001135 | 0.001258 | 0.001121 |
| mp_map_replace.test | RUN | 0.255544 | 2.114460 | 1.010138 | 0.001113 | 0.001243 | 0.000994 |
| mp_map_erase.test | RUN | 0.181654 | 1.584945 | 0.842908 | 0.000997 | 0.001235 | 0.001173 |
| mp_map_update.test | RUN | 0.152443 | 0.997496 | 0.643051 | 0.001006 | 0.001135 | 0.001054 |
| mp_map_update_q.test | RUN | 0.153245 | 1.004390 | 0.639444 | 0.001004 | 0.001216 | 0.000963 |
| mp_map_keys.test | RUN | 0.157353 | 0.891511 | 0.623300 | 0.001089 | 0.001107 | 0.000995 |
| mp_is_map.test | RUN | 0.135791 | 0.542493 | 0.490921 | 0.001020 | 0.001008 | 0.001117 |
| mp_bind.test | RUN | 0.175203 | 1.619662 | 0.743551 | 0.001032 | 0.001154 | 0.001034 |
| mp_bind_q.test | RUN | 0.148399 | 1.003481 | 0.600370 | 0.001028 | 0.001246 | 0.001188 |
| mp_bind_front.test | RUN | 0.151524 | 1.127477 | 0.581169 | 0.001040 | 0.001448 | 0.001059 |
| mp_bind_back.test | RUN | 0.150672 | 1.118137 | 0.581346 | 0.001003 | 0.001121 | 0.001054 |
| mp_lambda.test | RUN | 0.375544 | 3.323914 | 1.574975 | 0.001193 | 0.000869 | 0.001060 |
| mpl.test | RUN | 0.307068 | 0.847047 | 1.249355 | 0.000969 | 0.001179 | 0.001040 |
| mpl_list.test | RUN | 0.170025 | 0.641020 | 0.570527 | 0.001262 | 0.001177 | 0.001187 |
| mpl_tuple.test | RUN | 0.167327 | 0.645884 | 0.560077 | 0.001011 | 0.001085 | 0.001171 |
| version.test | RUN | 0.079880 | 0.228724 | 0.294470 | 0.001145 | 0.001383 | 0.001101 |
| mp11_version.test | RUN | 0.099739 | 0.264208 | 0.327953 | 0.001097 | 0.001012 | 0.001062 |
| list_version.test | RUN | 0.083455 | 0.230575 | 0.292943 | 0.001062 | 0.001132 | 0.001056 |
| algorithm_version.test | RUN | 0.095136 | 0.245610 | 0.313436 | 0.000969 | 0.001266 | 0.000957 |
| integral_version.test | RUN | 0.084213 | 0.228160 | 0.283266 | 0.001089 | 0.001130 | 0.000985 |
| utility_version.test | RUN | 0.081540 | 0.228592 | 0.285868 | 0.001120 | 0.001086 | 0.000942 |
| function_version.test | RUN | 0.084381 | 0.235566 | 0.297125 | 0.001056 | 0.001447 | 0.000848 |
| map_version.test | RUN | 0.094304 | 0.251699 | 0.314953 | 0.000958 | 0.001063 | 0.000938 |
| set_version.test | RUN | 0.083198 | 0.234819 | 0.291787 | 0.001068 | 0.001010 | 0.001031 |
| bind_version.test | RUN | 0.093294 | 0.250542 | 0.308758 | 0.001075 | 0.001336 | 0.001045 |
| integer_sequence_version.test | RUN | 0.080577 | 0.227474 | 0.285465 | 0.001110 | 0.001118 | 0.000789 |
| tuple_version.test | RUN | 0.092179 | 0.243697 | 0.217939 | 0.000739 | 0.001076 | 0.001052 |
| mpl_version.test | RUN | 0.067201 | 0.176006 | 0.306070 | 0.000760 | 0.000834 | 0.000733 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 1.000×, 0.999× | 0.996× |
| clang | 1.094× | 1.097×, 1.092× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000721s | 0.000707s | 0.000725s | byte equality observed |
| bind_version.test | 10 | 0.000719s | 0.000727s | 0.000733s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000719s | 0.000746s | 0.000740s | byte equality observed |
| function_version.test | 10 | 0.000727s | 0.000728s | 0.000738s | byte equality observed |
| integer_sequence.test | 10 | 0.000722s | 0.000736s | 0.000736s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000715s | 0.000724s | 0.000726s | byte equality observed |
| integral.test | 10 | 0.000735s | 0.000739s | 0.000723s | byte equality observed |
| integral_version.test | 10 | 0.000729s | 0.000719s | 0.000733s | byte equality observed |
| list_version.test | 10 | 0.000729s | 0.000723s | 0.000723s | byte equality observed |
| map_version.test | 10 | 0.000730s | 0.000727s | 0.000733s | byte equality observed |
| mp11_version.test | 10 | 0.000732s | 0.000725s | 0.000741s | byte equality observed |
| mp_all.test | 10 | 0.000738s | 0.000730s | 0.000763s | byte equality observed |
| mp_all_2.test | 10 | 0.000729s | 0.000719s | 0.000791s | byte equality observed |
| mp_all_of.test | 10 | 0.000732s | 0.000733s | 0.000792s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000734s | 0.000714s | 0.000778s | byte equality observed |
| mp_and.test | 10 | 0.000723s | 0.000735s | 0.000783s | byte equality observed |
| mp_any.test | 10 | 0.000719s | 0.000736s | 0.000786s | byte equality observed |
| mp_any_2.test | 10 | 0.000733s | 0.000727s | 0.000784s | byte equality observed |
| mp_any_of.test | 10 | 0.000729s | 0.000708s | 0.000788s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000713s | 0.000708s | 0.000805s | byte equality observed |
| mp_append.test | 10 | 0.000728s | 0.000716s | 0.000812s | byte equality observed |
| mp_append_2.test | 10 | 0.000734s | 0.000730s | 0.000809s | byte equality observed |
| mp_append_3.test | 10 | 0.000347s | 0.000338s | 0.000784s | byte equality observed |
| mp_append_sf.test | 10 | 0.000763s | 0.000720s | 0.000795s | byte equality observed |
| mp_apply_q.test | 10 | 0.000784s | 0.000736s | 0.000819s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000778s | 0.000740s | 0.000797s | byte equality observed |
| mp_assign.test | 10 | 0.000791s | 0.000727s | 0.000823s | byte equality observed |
| mp_assign_2.test | 10 | 0.000369s | 0.000343s | 0.000758s | byte equality observed |
| mp_at.test | 10 | 0.000783s | 0.000731s | 0.000784s | byte equality observed |
| mp_at_2.test | 10 | 0.000369s | 0.000347s | 0.000785s | byte equality observed |
| mp_at_sf.test | 10 | 0.000803s | 0.000744s | 0.000796s | byte equality observed |
| mp_back.test | 10 | 0.000799s | 0.000742s | 0.000784s | byte equality observed |
| mp_back_2.test | 10 | 0.000365s | 0.000364s | 0.000802s | byte equality observed |
| mp_bind.test | 10 | 0.000782s | 0.000773s | 0.000816s | byte equality observed |
| mp_bind_back.test | 10 | 0.000807s | 0.000840s | 0.000792s | byte equality observed |
| mp_bind_front.test | 10 | 0.000821s | 0.000794s | 0.000800s | byte equality observed |
| mp_bind_q.test | 10 | 0.000813s | 0.000822s | 0.000823s | byte equality observed |
| mp_clear.test | 10 | 0.000790s | 0.000839s | 0.000787s | byte equality observed |
| mp_clear_2.test | 10 | 0.000365s | 0.000369s | 0.000780s | byte equality observed |
| mp_compose.test | 10 | 0.000784s | 0.000803s | 0.000771s | byte equality observed |
| mp_cond.test | 10 | 0.000800s | 0.000799s | 0.000835s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000781s | 0.000813s | 0.000791s | byte equality observed |
| mp_contains.test | 10 | 0.000805s | 0.000814s | 0.000834s | byte equality observed |
| mp_copy_if.test | 10 | 0.000804s | 0.000832s | 0.000820s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000801s | 0.000809s | 0.000788s | byte equality observed |
| mp_count.test | 10 | 0.000801s | 0.000795s | 0.000759s | byte equality observed |
| mp_count_if.test | 10 | 0.000793s | 0.000792s | 0.000799s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000807s | 0.000796s | 0.000802s | byte equality observed |
| mp_defer.test | 10 | 0.000807s | 0.000806s | 0.000811s | byte equality observed |
| mp_drop.test | 10 | 0.000778s | 0.000812s | 0.000790s | byte equality observed |
| mp_drop_2.test | 10 | 0.000365s | 0.000354s | 0.000817s | byte equality observed |
| mp_empty.test | 10 | 0.000783s | 0.000793s | 0.000806s | byte equality observed |
| mp_empty_2.test | 10 | 0.000363s | 0.000365s | 0.000804s | byte equality observed |
| mp_erase.test | 10 | 0.000803s | 0.000811s | 0.000780s | byte equality observed |
| mp_erase_2.test | 10 | 0.000362s | 0.000369s | 0.000816s | byte equality observed |
| mp_eval_if.test | 10 | 0.000804s | 0.000802s | 0.000791s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000780s | 0.000823s | 0.000834s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000791s | 0.000786s | 0.000809s | byte equality observed |
| mp_eval_or.test | 10 | 0.000798s | 0.000807s | 0.000812s | byte equality observed |
| mp_fill.test | 10 | 0.000801s | 0.000795s | 0.000794s | byte equality observed |
| mp_fill_2.test | 10 | 0.000364s | 0.000366s | 0.000776s | byte equality observed |
| mp_filter.test | 10 | 0.000798s | 0.000791s | 0.000794s | byte equality observed |
| mp_find.test | 10 | 0.000787s | 0.000813s | 0.000806s | byte equality observed |
| mp_find_if.test | 10 | 0.000808s | 0.000803s | 0.000801s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000823s | 0.000816s | 0.000824s | byte equality observed |
| mp_flatten.test | 10 | 0.000819s | 0.000811s | 0.000819s | byte equality observed |
| mp_fold.test | 10 | 0.000820s | 0.000804s | 0.000791s | byte equality observed |
| mp_fold_q.test | 10 | 0.000813s | 0.000798s | 0.000802s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000816s | 0.000816s | 0.000822s | byte equality observed |
| mp_for_each.test | 10 | 0.000806s | 0.000798s | 0.000802s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000807s | 0.000812s | 0.000820s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000805s | 0.000836s | 0.000825s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000815s | 0.000816s | 0.000821s | byte equality observed |
| mp_front.test | 10 | 0.000796s | 0.000800s | 0.000810s | byte equality observed |
| mp_front_2.test | 10 | 0.000362s | 0.000366s | 0.000809s | byte equality observed |
| mp_identity.test | 10 | 0.000800s | 0.000846s | 0.000808s | byte equality observed |
| mp_if.test | 10 | 0.000811s | 0.000810s | 0.000803s | byte equality observed |
| mp_if_sf.test | 10 | 0.000807s | 0.000811s | 0.000806s | byte equality observed |
| mp_inherit.test | 10 | 0.000797s | 0.000790s | 0.000816s | byte equality observed |
| mp_insert.test | 10 | 0.000806s | 0.000797s | 0.000803s | byte equality observed |
| mp_insert_2.test | 10 | 0.000361s | 0.000366s | 0.000785s | byte equality observed |
| mp_intersperse.test | 10 | 0.000797s | 0.000823s | 0.000776s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000797s | 0.000805s | 0.000772s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000779s | 0.000796s | 0.000811s | byte equality observed |
| mp_iota.test | 10 | 0.000797s | 0.000810s | 0.000799s | byte equality observed |
| mp_iota_2.test | 10 | 0.000821s | 0.000802s | 0.000815s | byte equality observed |
| mp_is_list.test | 10 | 0.000799s | 0.000819s | 0.000792s | byte equality observed |
| mp_is_map.test | 10 | 0.000792s | 0.000771s | 0.000793s | byte equality observed |
| mp_is_set.test | 10 | 0.000784s | 0.000825s | 0.000770s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000786s | 0.000801s | 0.000797s | byte equality observed |
| mp_iterate.test | 10 | 0.000781s | 0.000785s | 0.000784s | byte equality observed |
| mp_join.test | 10 | 0.000790s | 0.000809s | 0.000802s | byte equality observed |
| mp_lambda.test | 10 | 0.000802s | 0.000832s | 0.000799s | byte equality observed |
| mp_less.test | 10 | 0.000778s | 0.000789s | 0.000793s | byte equality observed |
| mp_list_c.test | 10 | 0.000787s | 0.000818s | 0.000803s | byte equality observed |
| mp_list_v.test | 10 | 0.000368s | 0.000363s | 0.000812s | byte equality observed |
| mp_map_contains.test | 10 | 0.000789s | 0.000780s | 0.000783s | byte equality observed |
| mp_map_erase.test | 10 | 0.000810s | 0.000803s | 0.000778s | byte equality observed |
| mp_map_find.test | 10 | 0.000812s | 0.000784s | 0.000791s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000804s | 0.000809s | 0.000778s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000785s | 0.000781s | 0.000803s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000810s | 0.000778s | 0.000800s | byte equality observed |
| mp_map_insert.test | 10 | 0.000818s | 0.000783s | 0.000783s | byte equality observed |
| mp_map_keys.test | 10 | 0.000791s | 0.000796s | 0.000816s | byte equality observed |
| mp_map_replace.test | 10 | 0.000806s | 0.000795s | 0.000809s | byte equality observed |
| mp_map_update.test | 10 | 0.000774s | 0.000798s | 0.000800s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000815s | 0.000790s | 0.000820s | byte equality observed |
| mp_max.test | 10 | 0.000830s | 0.000808s | 0.000821s | byte equality observed |
| mp_max_element.test | 10 | 0.000792s | 0.000793s | 0.000822s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000359s | 0.000361s | 0.000783s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000791s | 0.000798s | 0.000777s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000363s | 0.000365s | 0.000774s | byte equality observed |
| mp_min.test | 10 | 0.000792s | 0.000798s | 0.000789s | byte equality observed |
| mp_min_element.test | 10 | 0.000794s | 0.000786s | 0.000789s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000367s | 0.000361s | 0.000781s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000788s | 0.000793s | 0.000799s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000366s | 0.000363s | 0.000783s | byte equality observed |
| mp_none_of.test | 10 | 0.000785s | 0.000816s | 0.000783s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000800s | 0.000776s | 0.000784s | byte equality observed |
| mp_not_fn.test | 10 | 0.000832s | 0.000789s | 0.000786s | byte equality observed |
| mp_nth_element.test | 10 | 0.000823s | 0.000796s | 0.000803s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000833s | 0.000789s | 0.000820s | byte equality observed |
| mp_or.test | 10 | 0.000798s | 0.000834s | 0.000819s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000822s | 0.000816s | 0.000827s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000801s | 0.000819s | 0.000833s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000813s | 0.000797s | 0.000814s | byte equality observed |
| mp_partition.test | 10 | 0.000815s | 0.000779s | 0.000797s | byte equality observed |
| mp_partition_q.test | 10 | 0.000796s | 0.000814s | 0.000806s | byte equality observed |
| mp_plus.test | 10 | 0.000806s | 0.000812s | 0.000808s | byte equality observed |
| mp_pop_back.test | 10 | 0.000819s | 0.000809s | 0.000790s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000368s | 0.000356s | 0.000776s | byte equality observed |
| mp_pop_front.test | 10 | 0.000785s | 0.000807s | 0.000797s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000363s | 0.000361s | 0.000779s | byte equality observed |
| mp_power_set.test | 10 | 0.000794s | 0.000798s | 0.000774s | byte equality observed |
| mp_product.test | 10 | 0.000809s | 0.000806s | 0.000768s | byte equality observed |
| mp_push_back.test | 10 | 0.000810s | 0.000813s | 0.000774s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000368s | 0.000364s | 0.000773s | byte equality observed |
| mp_push_front.test | 10 | 0.000806s | 0.000801s | 0.000757s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000367s | 0.000363s | 0.000781s | byte equality observed |
| mp_quote.test | 10 | 0.000773s | 0.000793s | 0.000765s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000802s | 0.000801s | 0.000787s | byte equality observed |
| mp_remove.test | 10 | 0.000792s | 0.000826s | 0.000767s | byte equality observed |
| mp_remove_if.test | 10 | 0.000820s | 0.000809s | 0.000794s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000808s | 0.000816s | 0.000843s | byte equality observed |
| mp_rename.test | 10 | 0.000799s | 0.000819s | 0.000843s | byte equality observed |
| mp_rename_2.test | 10 | 0.000362s | 0.000371s | 0.000801s | byte equality observed |
| mp_rename_v.test | 10 | 0.000363s | 0.000365s | 0.000760s | byte equality observed |
| mp_repeat.test | 10 | 0.000793s | 0.000808s | 0.000787s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000366s | 0.000360s | 0.000779s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000785s | 0.000786s | 0.000801s | byte equality observed |
| mp_replace.test | 10 | 0.000803s | 0.000810s | 0.000806s | byte equality observed |
| mp_replace_at.test | 10 | 0.000811s | 0.000800s | 0.000814s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000803s | 0.000800s | 0.000814s | byte equality observed |
| mp_replace_front.test | 10 | 0.000796s | 0.000800s | 0.000807s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000362s | 0.000372s | 0.000786s | byte equality observed |
| mp_replace_if.test | 10 | 0.000796s | 0.000803s | 0.000786s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000811s | 0.000777s | 0.000802s | byte equality observed |
| mp_replace_second.test | 10 | 0.000785s | 0.000791s | 0.000813s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000365s | 0.000364s | 0.000796s | byte equality observed |
| mp_replace_third.test | 10 | 0.000788s | 0.000784s | 0.000772s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000361s | 0.000368s | 0.000809s | byte equality observed |
| mp_reverse.test | 10 | 0.000814s | 0.000817s | 0.000809s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000819s | 0.000830s | 0.000799s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000799s | 0.000825s | 0.000824s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000809s | 0.000816s | 0.000820s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000806s | 0.000820s | 0.000814s | byte equality observed |
| mp_same.test | 10 | 0.000795s | 0.000804s | 0.000814s | byte equality observed |
| mp_second.test | 10 | 0.000789s | 0.000811s | 0.000786s | byte equality observed |
| mp_second_2.test | 10 | 0.000362s | 0.000361s | 0.000799s | byte equality observed |
| mp_set_contains.test | 10 | 0.000798s | 0.000818s | 0.000827s | byte equality observed |
| mp_set_difference.test | 10 | 0.000789s | 0.000786s | 0.000831s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000781s | 0.000799s | 0.000815s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000787s | 0.000793s | 0.000825s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000784s | 0.000818s | 0.000838s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000792s | 0.000784s | 0.000816s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000821s | 0.000822s | 0.000800s | byte equality observed |
| mp_set_union.test | 10 | 0.000809s | 0.000794s | 0.000785s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000786s | 0.000801s | 0.000797s | byte equality observed |
| mp_similar.test | 10 | 0.000801s | 0.000837s | 0.000791s | byte equality observed |
| mp_size.test | 10 | 0.000785s | 0.000794s | 0.000799s | byte equality observed |
| mp_size_2.test | 10 | 0.000364s | 0.000373s | 0.000807s | byte equality observed |
| mp_slice.test | 10 | 0.000808s | 0.000805s | 0.000783s | byte equality observed |
| mp_slice_2.test | 10 | 0.000358s | 0.000366s | 0.000799s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000806s | 0.000797s | 0.000779s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000801s | 0.000807s | 0.000779s | byte equality observed |
| mp_sort.test | 10 | 0.000813s | 0.000808s | 0.000810s | byte equality observed |
| mp_sort_q.test | 10 | 0.000825s | 0.000818s | 0.000803s | byte equality observed |
| mp_split.test | 10 | 0.000818s | 0.000842s | 0.000827s | byte equality observed |
| mp_starts_with.test | 10 | 0.000823s | 0.000828s | 0.000787s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000796s | 0.000816s | 0.000800s | byte equality observed |
| mp_take.test | 10 | 0.000806s | 0.000808s | 0.000811s | byte equality observed |
| mp_take_2.test | 10 | 0.000360s | 0.000369s | 0.000773s | byte equality observed |
| mp_third.test | 10 | 0.000798s | 0.000804s | 0.000787s | byte equality observed |
| mp_third_2.test | 10 | 0.000364s | 0.000361s | 0.000751s | byte equality observed |
| mp_transform.test | 10 | 0.000800s | 0.000806s | 0.000792s | byte equality observed |
| mp_transform_2.test | 10 | 0.000785s | 0.000785s | 0.000770s | byte equality observed |
| mp_transform_front.test | 10 | 0.000776s | 0.000781s | 0.000774s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000370s | 0.000363s | 0.000747s | byte equality observed |
| mp_transform_if.test | 10 | 0.000814s | 0.000787s | 0.000765s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000790s | 0.000785s | 0.000813s | byte equality observed |
| mp_transform_q.test | 10 | 0.000803s | 0.000815s | 0.000783s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000782s | 0.000790s | 0.000792s | byte equality observed |
| mp_transform_second.test | 10 | 0.000788s | 0.000794s | 0.000788s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000367s | 0.000366s | 0.000799s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000809s | 0.000782s | 0.000803s | byte equality observed |
| mp_transform_third.test | 10 | 0.000809s | 0.000799s | 0.000776s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000365s | 0.000369s | 0.000774s | byte equality observed |
| mp_unique.test | 10 | 0.000791s | 0.000791s | 0.000790s | byte equality observed |
| mp_unique_if.test | 10 | 0.000828s | 0.000774s | 0.000814s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000815s | 0.000794s | 0.000794s | byte equality observed |
| mp_valid.test | 10 | 0.000816s | 0.000824s | 0.000819s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000793s | 0.000797s | 0.000819s | byte equality observed |
| mp_value.test | 10 | 0.000362s | 0.000366s | 0.000766s | byte equality observed |
| mp_with_index.test | 10 | 0.001097s | 0.001058s | 0.001016s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000369s | 0.000372s | 0.000779s | byte equality observed |
| mpl.test | 10 | 0.000796s | 0.000796s | 0.000783s | byte equality observed |
| mpl_list.test | 10 | 0.000806s | 0.000803s | 0.000788s | byte equality observed |
| mpl_tuple.test | 10 | 0.000801s | 0.000773s | 0.000780s | byte equality observed |
| mpl_version.test | 10 | 0.000803s | 0.000792s | 0.000829s | byte equality observed |
| set_version.test | 10 | 0.000784s | 0.000794s | 0.000823s | byte equality observed |
| tuple_apply.test | 10 | 0.000794s | 0.000775s | 0.000798s | byte equality observed |
| tuple_for_each.test | 10 | 0.000821s | 0.000786s | 0.000786s | byte equality observed |
| tuple_transform.test | 10 | 0.000783s | 0.000838s | 0.000775s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000799s | 0.000829s | 0.000798s | byte equality observed |
| tuple_version.test | 10 | 0.000800s | 0.000793s | 0.000798s | byte equality observed |
| utility_version.test | 10 | 0.000793s | 0.000788s | 0.000797s | byte equality observed |
| version.test | 10 | 0.000803s | 0.000808s | 0.000827s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
