# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.028660 | 0.059664 | 0.086808 | — | — | — |
| complex_h.test | COMPILE | 0.113709 | 0.251480 | 0.357574 | — | — | — |
| mp_size.test | RUN | 0.136875 | 0.842417 | 0.478467 | 0.001050 | 0.001191 | 0.001093 |
| mp_size_2.test | RUN | 0.012532 | 0.030021 | 0.042749 | 0.000488 | 0.000503 | 0.000964 |
| mp_empty.test | RUN | 0.127917 | 0.517978 | 0.433663 | 0.001125 | 0.001349 | 0.001094 |
| mp_empty_2.test | RUN | 0.012198 | 0.030545 | 0.043074 | 0.000447 | 0.000492 | 0.001092 |
| mp_assign.test | RUN | 0.156716 | 1.109221 | 0.588439 | 0.001040 | 0.001235 | 0.001083 |
| mp_assign_2.test | RUN | 0.012343 | 0.030087 | 0.040862 | 0.000551 | 0.000474 | 0.001027 |
| mp_clear.test | RUN | 0.133196 | 0.474148 | 0.452500 | 0.001214 | 0.001266 | 0.001020 |
| mp_clear_2.test | RUN | 0.011872 | 0.028785 | 0.040373 | 0.000519 | 0.000496 | 0.001038 |
| mp_front.test | RUN | 0.141261 | 0.750987 | 0.521478 | 0.001147 | 0.001416 | 0.001078 |
| mp_front_2.test | RUN | 0.013155 | 0.029780 | 0.040902 | 0.000526 | 0.000562 | 0.001142 |
| mp_pop_front.test | RUN | 0.135134 | 0.795935 | 0.517916 | 0.001058 | 0.001251 | 0.001247 |
| mp_pop_front_2.test | RUN | 0.011165 | 0.028363 | 0.039269 | 0.000484 | 0.000523 | 0.001060 |
| mp_second.test | RUN | 0.136890 | 0.505310 | 0.468142 | 0.001146 | 0.001388 | 0.001146 |
| mp_second_2.test | RUN | 0.011993 | 0.029552 | 0.040609 | 0.000525 | 0.000495 | 0.001099 |
| mp_third.test | RUN | 0.128436 | 0.461228 | 0.454287 | 0.001160 | 0.001344 | 0.001069 |
| mp_third_2.test | RUN | 0.013264 | 0.029346 | 0.042035 | 0.000479 | 0.000477 | 0.001061 |
| mp_push_front.test | RUN | 0.181960 | 1.718832 | 0.844663 | 0.001172 | 0.001325 | 0.001268 |
| mp_push_front_2.test | RUN | 0.012228 | 0.028609 | 0.040177 | 0.000495 | 0.000494 | 0.001091 |
| mp_push_back.test | RUN | 0.185625 | 1.714168 | 0.825442 | 0.001092 | 0.001275 | 0.001113 |
| mp_push_back_2.test | RUN | 0.010717 | 0.029449 | 0.041803 | 0.000525 | 0.000519 | 0.001094 |
| mp_rename.test | RUN | 0.167933 | 1.560748 | 0.720652 | 0.001160 | 0.001270 | 0.001080 |
| mp_rename_2.test | RUN | 0.012217 | 0.029800 | 0.041305 | 0.000517 | 0.000493 | 0.001029 |
| mp_append.test | RUN | 0.177344 | 1.766207 | 0.779788 | 0.001124 | 0.001330 | 0.001098 |
| mp_append_2.test | RUN | 0.420857 | 4.006784 | 1.073302 | 0.001221 | 0.001391 | 0.001129 |
| mp_append_3.test | RUN | 0.010986 | 0.029941 | 0.040969 | 0.000478 | 0.000444 | 0.001109 |
| mp_append_sf.test | RUN | 0.130246 | 0.424008 | 0.417707 | 0.001261 | 0.001330 | 0.001018 |
| mp_replace_front.test | RUN | 0.163187 | 1.262569 | 0.642144 | 0.001185 | 0.001255 | 0.001056 |
| mp_replace_front_2.test | RUN | 0.011988 | 0.029599 | 0.039877 | 0.000550 | 0.000520 | 0.001057 |
| mp_replace_second.test | RUN | 0.159735 | 0.801556 | 0.582464 | 0.001192 | 0.001232 | 0.001056 |
| mp_replace_second_2.test | RUN | 0.012304 | 0.029316 | 0.042693 | 0.000467 | 0.000524 | 0.001014 |
| mp_replace_third.test | RUN | 0.151409 | 0.662100 | 0.526080 | 0.001199 | 0.001268 | 0.001086 |
| mp_replace_third_2.test | RUN | 0.012324 | 0.028506 | 0.040722 | 0.000500 | 0.000408 | 0.001051 |
| mp_apply_q.test | RUN | 0.167746 | 1.537558 | 0.714243 | 0.000893 | 0.001257 | 0.001073 |
| mp_apply_q_sf.test | RUN | 0.130841 | 0.438724 | 0.433662 | 0.001093 | 0.001249 | 0.001003 |
| mp_is_list.test | RUN | 0.133091 | 0.517158 | 0.433809 | 0.001047 | 0.001278 | 0.001070 |
| mp_list_c.test | RUN | 0.143757 | 0.639160 | 0.503917 | 0.001130 | 0.001247 | 0.001075 |
| mp_transform_front.test | RUN | 0.159285 | 1.264423 | 0.604878 | 0.001066 | 0.001304 | 0.001104 |
| mp_transform_front_2.test | RUN | 0.012129 | 0.029272 | 0.041060 | 0.000496 | 0.000530 | 0.001097 |
| mp_transform_second.test | RUN | 0.152143 | 1.082410 | 0.571257 | 0.001112 | 0.001159 | 0.001040 |
| mp_transform_second_2.test | RUN | 0.012370 | 0.030332 | 0.041824 | 0.000472 | 0.000461 | 0.001019 |
| mp_transform_third.test | RUN | 0.142733 | 0.810856 | 0.510977 | 0.001154 | 0.001181 | 0.001088 |
| mp_transform_third_2.test | RUN | 0.012234 | 0.030037 | 0.038655 | 0.000509 | 0.000401 | 0.000966 |
| mp_list_v.test | RUN | 0.011598 | 0.029870 | 0.041384 | 0.000462 | 0.000462 | 0.001030 |
| mp_rename_v.test | RUN | 0.011834 | 0.028995 | 0.040348 | 0.000445 | 0.000467 | 0.001034 |
| mp_is_value_list.test | RUN | 0.130478 | 0.320217 | 0.415400 | 0.001254 | 0.001171 | 0.001139 |
| mp_transform.test | RUN | 0.339157 | 2.709306 | 1.329497 | 0.000940 | 0.001293 | 0.001059 |
| mp_transform_2.test | RUN | 0.124943 | 0.279541 | 0.378723 | 0.001134 | 0.001334 | 0.001068 |
| mp_transform_q.test | RUN | 0.329290 | 2.544507 | 1.296093 | 0.001353 | 0.001246 | 0.001098 |
| mp_transform_q_2.test | RUN | 0.326284 | 0.803871 | 1.632262 | 0.001123 | 0.001337 | 0.001222 |
| mp_transform_sf.test | RUN | 0.138859 | 0.446226 | 0.458586 | 0.001122 | 0.001317 | 0.001267 |
| mp_transform_if.test | RUN | 0.175411 | 1.270167 | 0.701022 | 0.001496 | 0.001168 | 0.001125 |
| mp_transform_if_q.test | RUN | 0.177257 | 1.272494 | 0.703078 | 0.001134 | 0.001182 | 0.001046 |
| mp_filter.test | RUN | 0.152774 | 0.745933 | 0.512500 | 0.001042 | 0.001249 | 0.001024 |
| mp_fill.test | RUN | 0.142374 | 0.553227 | 0.490804 | 0.001130 | 0.001339 | 0.001094 |
| mp_fill_2.test | RUN | 0.021060 | 0.045578 | 0.069222 | 0.000484 | 0.000504 | 0.000994 |
| mp_count.test | RUN | 0.276066 | 1.351216 | 0.758681 | 0.001135 | 0.001240 | 0.001109 |
| mp_count_if.test | RUN | 0.285842 | 1.369043 | 0.821127 | 0.001056 | 0.001156 | 0.001066 |
| mp_count_if_q.test | RUN | 0.144578 | 0.886160 | 0.504705 | 0.001292 | 0.001299 | 0.001196 |
| mp_contains.test | RUN | 0.137517 | 0.541480 | 0.471511 | 0.001162 | 0.001279 | 0.001011 |
| mp_starts_with.test | RUN | 0.134934 | 0.542964 | 0.476683 | 0.001164 | 0.001361 | 0.001053 |
| mp_starts_with_sf.test | RUN | 0.135313 | 0.451343 | 0.451567 | 0.001165 | 0.001171 | 0.001114 |
| mp_repeat.test | RUN | 0.203158 | 2.265582 | 0.877815 | 0.001167 | 0.001242 | 0.001113 |
| mp_repeat_2.test | RUN | 0.021229 | 0.044123 | 0.068283 | 0.000473 | 0.000497 | 0.001030 |
| mp_repeat_3.test | RUN | 0.178714 | 0.287956 | 0.439626 | 0.001150 | 0.001152 | 0.001293 |
| mp_product.test | RUN | 0.163700 | 1.355870 | 0.642727 | 0.001360 | 0.001215 | 0.001091 |
| mp_drop.test | RUN | 0.177870 | 1.707263 | 0.749820 | 0.001189 | 0.001378 | 0.001073 |
| mp_drop_2.test | RUN | 0.021539 | 0.046805 | 0.068649 | 0.000498 | 0.000482 | 0.001134 |
| mp_iota.test | RUN | 0.169947 | 1.434843 | 0.642614 | 0.001168 | 0.001264 | 0.001084 |
| mp_iota_2.test | RUN | 0.185174 | 1.722633 | 0.755515 | 0.001184 | 0.001325 | 0.001082 |
| mp_at.test | RUN | 0.145468 | 0.741030 | 0.531530 | 0.001008 | 0.001247 | 0.001246 |
| mp_at_2.test | RUN | 0.021089 | 0.046830 | 0.070455 | 0.000517 | 0.000515 | 0.001143 |
| mp_at_sf.test | RUN | 0.132974 | 0.457832 | 0.444738 | 0.001167 | 0.001232 | 0.001116 |
| mp_take.test | RUN | 0.241821 | 2.239411 | 0.881972 | 0.001210 | 0.001330 | 0.001099 |
| mp_take_2.test | RUN | 0.020908 | 0.043658 | 0.072349 | 0.000509 | 0.000495 | 0.001073 |
| mp_slice.test | RUN | 0.289989 | 2.293459 | 1.151643 | 0.001111 | 0.001241 | 0.001046 |
| mp_slice_2.test | RUN | 0.021275 | 0.044610 | 0.070694 | 0.000480 | 0.000531 | 0.001020 |
| mp_replace.test | RUN | 0.174086 | 1.146630 | 0.725859 | 0.001080 | 0.001311 | 0.001141 |
| mp_replace_if.test | RUN | 0.164811 | 0.999420 | 0.661855 | 0.001202 | 0.001167 | 0.001088 |
| mp_replace_if_q.test | RUN | 0.167218 | 0.999988 | 0.664647 | 0.001069 | 0.001253 | 0.001079 |
| mp_copy_if.test | RUN | 0.168315 | 1.420372 | 0.640927 | 0.001122 | 0.001226 | 0.001181 |
| mp_copy_if_q.test | RUN | 0.168683 | 1.429505 | 0.630102 | 0.001173 | 0.001291 | 0.001110 |
| mp_remove.test | RUN | 0.163096 | 0.956549 | 0.657980 | 0.001074 | 0.001231 | 0.001070 |
| mp_remove_if.test | RUN | 0.171791 | 1.495642 | 0.669598 | 0.001124 | 0.001347 | 0.001101 |
| mp_remove_if_q.test | RUN | 0.174331 | 1.502598 | 0.688267 | 0.001081 | 0.001268 | 0.001176 |
| mp_partition.test | RUN | 0.170447 | 1.415241 | 0.735256 | 0.001011 | 0.001418 | 0.001155 |
| mp_partition_q.test | RUN | 0.177237 | 1.431789 | 0.733256 | 0.001285 | 0.001293 | 0.001105 |
| mp_sort.test | RUN | 0.156103 | 1.009907 | 0.629171 | 0.001227 | 0.001264 | 0.001197 |
| mp_sort_q.test | RUN | 0.162400 | 0.998823 | 0.639374 | 0.001109 | 0.001275 | 0.001096 |
| mp_find.test | RUN | 0.158844 | 1.085254 | 0.554079 | 0.001110 | 0.001284 | 0.001135 |
| mp_find_if.test | RUN | 0.154154 | 1.002505 | 0.510709 | 0.001324 | 0.001271 | 0.001114 |
| mp_find_if_q.test | RUN | 0.166578 | 1.107879 | 0.631070 | 0.001134 | 0.001215 | 0.001126 |
| mp_reverse.test | RUN | 0.335421 | 2.984880 | 1.287861 | 0.001186 | 0.001263 | 0.001173 |
| mp_fold.test | RUN | 0.610175 | 2.337085 | 3.231822 | 0.001295 | 0.001304 | 0.001245 |
| mp_fold_q.test | RUN | 0.158070 | 1.013819 | 0.591612 | 0.001159 | 0.001199 | 0.001141 |
| mp_fold_q_sf.test | RUN | 0.137131 | 0.452070 | 0.456459 | 0.001102 | 0.001200 | 0.001080 |
| mp_reverse_fold.test | RUN | 0.289710 | 2.224673 | 0.892987 | 0.001113 | 0.001267 | 0.001106 |
| mp_reverse_fold_q.test | RUN | 0.160537 | 1.215248 | 0.642791 | 0.001154 | 0.001343 | 0.001175 |
| mp_unique.test | RUN | 0.159952 | 1.094223 | 0.632164 | 0.001275 | 0.001345 | 0.001112 |
| mp_unique_if.test | RUN | 0.293013 | 2.325914 | 0.992103 | 0.001107 | 0.001246 | 0.001038 |
| mp_unique_if_q.test | RUN | 0.262996 | 2.252967 | 0.805965 | 0.001358 | 0.001304 | 0.001228 |
| mp_all_of.test | RUN | 0.390532 | 1.222483 | 1.049637 | 0.001196 | 0.001197 | 0.001189 |
| mp_all_of_q.test | RUN | 0.137804 | 0.533225 | 0.469743 | 0.001304 | 0.001341 | 0.001081 |
| mp_any_of.test | RUN | 0.389125 | 1.272117 | 1.037171 | 0.001241 | 0.001214 | 0.001154 |
| mp_any_of_q.test | RUN | 0.139594 | 0.540160 | 0.469752 | 0.001309 | 0.001328 | 0.001151 |
| mp_none_of.test | RUN | 0.387749 | 1.282476 | 1.015238 | 0.001124 | 0.001325 | 0.001286 |
| mp_none_of_q.test | RUN | 0.136574 | 0.529813 | 0.470408 | 0.001185 | 0.001441 | 0.001152 |
| mp_replace_at.test | RUN | 0.174494 | 1.083459 | 0.714380 | 0.001108 | 0.001272 | 0.001062 |
| mp_replace_at_c.test | RUN | 0.173010 | 1.095752 | 0.719784 | 0.001121 | 0.001265 | 0.001103 |
| mp_for_each.test | RUN | 0.155620 | 0.707189 | 0.698483 | 0.001107 | 0.001162 | 0.001133 |
| mp_insert.test | RUN | 0.270741 | 2.264126 | 1.045754 | 0.001207 | 0.001140 | 0.001188 |
| mp_insert_2.test | RUN | 0.021536 | 0.046676 | 0.066162 | 0.000501 | 0.000507 | 0.001039 |
| mp_erase.test | RUN | 0.299724 | 2.400794 | 1.193830 | 0.001246 | 0.001227 | 0.001151 |
| mp_erase_2.test | RUN | 0.021111 | 0.046241 | 0.066878 | 0.000479 | 0.000477 | 0.001109 |
| mp_with_index.test | RUN | 0.388817 | 4.773297 | 2.635171 | 0.001558 | 0.001560 | 0.001322 |
| mp_with_index_cx.test | RUN | 0.002661 | 0.013993 | 0.020834 | 0.000457 | 0.000463 | 0.001060 |
| mp_from_sequence.test | RUN | 0.167113 | 1.267321 | 0.672300 | 0.001311 | 0.001462 | 0.001292 |
| mp_from_sequence_2.test | RUN | 0.182253 | 1.481151 | 0.754153 | 0.001184 | 0.001256 | 0.001168 |
| mp_from_sequence_3.test | RUN | 0.140832 | 0.650221 | 0.525061 | 0.001149 | 0.001367 | 0.001069 |
| mp_min_element.test | RUN | 0.144080 | 0.581685 | 0.489226 | 0.001163 | 0.001197 | 0.001179 |
| mp_min_element_2.test | RUN | 0.022271 | 0.045547 | 0.070764 | 0.000482 | 0.000520 | 0.001159 |
| mp_min_element_q.test | RUN | 0.141819 | 0.587232 | 0.473176 | 0.001208 | 0.001446 | 0.001081 |
| mp_min_element_q_2.test | RUN | 0.020361 | 0.045751 | 0.070034 | 0.000458 | 0.000505 | 0.001139 |
| mp_max_element.test | RUN | 0.144282 | 0.582107 | 0.475243 | 0.001067 | 0.001351 | 0.001034 |
| mp_max_element_2.test | RUN | 0.021478 | 0.044871 | 0.069918 | 0.000487 | 0.000446 | 0.001166 |
| mp_max_element_q.test | RUN | 0.142596 | 0.581328 | 0.484269 | 0.001090 | 0.001383 | 0.001210 |
| mp_max_element_q_2.test | RUN | 0.021477 | 0.044725 | 0.066679 | 0.000464 | 0.000533 | 0.001089 |
| mp_nth_element.test | RUN | 0.157885 | 0.823429 | 0.592023 | 0.001152 | 0.001385 | 0.001169 |
| mp_nth_element_q.test | RUN | 0.158114 | 0.828505 | 0.591199 | 0.001103 | 0.001304 | 0.001083 |
| mp_back.test | RUN | 0.151671 | 0.689679 | 0.563096 | 0.000974 | 0.001254 | 0.001068 |
| mp_back_2.test | RUN | 0.021011 | 0.045706 | 0.067976 | 0.000465 | 0.000521 | 0.001043 |
| mp_pop_back.test | RUN | 0.471188 | 4.582504 | 1.216301 | 0.001151 | 0.001217 | 0.001131 |
| mp_pop_back_2.test | RUN | 0.021650 | 0.047357 | 0.069557 | 0.000473 | 0.000486 | 0.001025 |
| mp_flatten.test | RUN | 0.181211 | 1.629163 | 0.809705 | 0.001320 | 0.001200 | 0.001295 |
| mp_rotate_left.test | RUN | 0.183758 | 1.751470 | 0.787976 | 0.001120 | 0.001374 | 0.001097 |
| mp_rotate_right.test | RUN | 0.184747 | 1.744527 | 0.788613 | 0.001270 | 0.001167 | 0.001021 |
| mp_power_set.test | RUN | 0.179820 | 1.688837 | 0.796368 | 0.001120 | 0.001317 | 0.000984 |
| mp_partial_sum.test | RUN | 0.249896 | 2.239489 | 0.908665 | 0.001173 | 0.001356 | 0.001099 |
| mp_iterate.test | RUN | 0.156483 | 0.664089 | 0.624419 | 0.001173 | 0.001392 | 0.001214 |
| mp_pairwise_fold.test | RUN | 0.184400 | 1.555473 | 0.824309 | 0.001085 | 0.001342 | 0.001039 |
| mp_pairwise_fold_q.test | RUN | 0.137962 | 0.441782 | 0.461168 | 0.001182 | 0.001266 | 0.001164 |
| mp_sliding_fold.test | RUN | 0.364175 | 2.978847 | 1.533828 | 0.001298 | 0.001290 | 0.001184 |
| mp_sliding_fold_q.test | RUN | 0.362392 | 2.992984 | 1.541640 | 0.001079 | 0.001412 | 0.001219 |
| mp_intersperse.test | RUN | 0.170820 | 1.098672 | 0.696406 | 0.001185 | 0.001322 | 0.001123 |
| mp_split.test | RUN | 0.251415 | 2.124303 | 0.989219 | 0.001142 | 0.001368 | 0.001115 |
| mp_join.test | RUN | 0.192131 | 1.768724 | 0.878822 | 0.001164 | 0.001298 | 0.001201 |
| integral.test | RUN | 0.146909 | 0.776633 | 0.527121 | 0.001266 | 0.001362 | 0.001150 |
| mp_value.test | RUN | 0.009273 | 0.024653 | 0.034901 | 0.000505 | 0.000474 | 0.001062 |
| mp_identity.test | RUN | 0.141259 | 0.711342 | 0.493843 | 0.001193 | 0.001238 | 0.001177 |
| mp_inherit.test | RUN | 0.136735 | 0.499874 | 0.467752 | 0.001184 | 0.001210 | 0.001123 |
| mp_if.test | RUN | 0.134229 | 0.582960 | 0.461878 | 0.001051 | 0.001085 | 0.001086 |
| mp_if_sf.test | RUN | 0.130700 | 0.425694 | 0.415927 | 0.001159 | 0.001085 | 0.001090 |
| mp_eval_if.test | RUN | 0.138113 | 0.617047 | 0.463714 | 0.001089 | 0.001092 | 0.001084 |
| mp_eval_if_sf.test | RUN | 0.133633 | 0.440784 | 0.432857 | 0.001196 | 0.001302 | 0.001073 |
| mp_valid.test | RUN | 0.136102 | 0.442651 | 0.434834 | 0.001152 | 0.001221 | 0.001093 |
| mp_defer.test | RUN | 0.148236 | 0.746130 | 0.513039 | 0.001214 | 0.001215 | 0.001116 |
| mp_quote.test | RUN | 0.151368 | 0.769170 | 0.548056 | 0.001147 | 0.001314 | 0.001113 |
| mp_invoke_q.test | RUN | 0.163201 | 1.000996 | 0.603162 | 0.001158 | 0.001232 | 0.001028 |
| mp_invoke_q_sf.test | RUN | 0.132432 | 0.430703 | 0.406706 | 0.001187 | 0.001186 | 0.000981 |
| mp_quote_trait.test | RUN | 0.145042 | 0.843573 | 0.533904 | 0.001163 | 0.001126 | 0.001250 |
| mp_cond.test | RUN | 0.132375 | 0.509083 | 0.452993 | 0.001150 | 0.001459 | 0.001132 |
| mp_cond_sf.test | RUN | 0.126415 | 0.437868 | 0.415267 | 0.001226 | 0.001283 | 0.001059 |
| mp_not_fn.test | RUN | 0.124426 | 0.431396 | 0.420172 | 0.001283 | 0.001347 | 0.001002 |
| mp_eval_if_not.test | RUN | 0.142264 | 0.622753 | 0.486232 | 0.001137 | 0.001228 | 0.001103 |
| mp_eval_or.test | RUN | 0.130709 | 0.332537 | 0.450844 | 0.001074 | 0.001288 | 0.001069 |
| mp_compose.test | RUN | 0.147127 | 1.023379 | 0.567439 | 0.001075 | 0.001287 | 0.001124 |
| mp_valid_and_true.test | RUN | 0.136462 | 0.523705 | 0.447918 | 0.001191 | 0.001330 | 0.001092 |
| mp_compose_sf.test | COMPILE | 0.029919 | 0.058784 | 0.096062 | — | — | — |
| integer_sequence.test | RUN | 0.166355 | 1.020608 | 0.659925 | 0.001304 | 0.001240 | 0.001119 |
| tuple_for_each.test | RUN | 0.133347 | 0.372803 | 0.465929 | 0.001155 | 0.001194 | 0.001116 |
| tuple_for_each_cx.test | COMPILE | 0.024201 | 0.052428 | 0.074553 | — | — | — |
| tuple_apply.test | RUN | 0.138562 | 0.364104 | 0.458546 | 0.001147 | 0.001335 | 0.001072 |
| tuple_apply_cx.test | COMPILE | 0.036472 | 0.073416 | 0.106388 | — | — | — |
| construct_from_tuple.test | RUN | 0.131692 | 0.394961 | 0.460793 | 0.001164 | 0.001279 | 0.001132 |
| construct_from_tuple_cx.test | COMPILE | 0.039123 | 0.072417 | 0.100613 | — | — | — |
| tuple_transform.test | RUN | 0.215798 | 0.803127 | 0.877042 | 0.001149 | 0.001288 | 0.001057 |
| tuple_transform_2.test | RUN | 0.183038 | 0.572233 | 0.805243 | 0.001264 | 0.001137 | 0.001176 |
| tuple_transform_cx.test | COMPILE | 0.030695 | 0.071631 | 0.105000 | — | — | — |
| mp_set_contains.test | RUN | 0.136252 | 0.529591 | 0.466576 | 0.001127 | 0.001328 | 0.001239 |
| mp_set_push_back.test | RUN | 0.184891 | 1.666365 | 0.806756 | 0.001221 | 0.001399 | 0.001147 |
| mp_set_push_front.test | RUN | 0.247280 | 2.002428 | 0.928185 | 0.001118 | 0.001170 | 0.001301 |
| mp_is_set.test | RUN | 0.136395 | 0.535836 | 0.469076 | 0.001258 | 0.001320 | 0.001203 |
| mp_set_union.test | RUN | 0.176966 | 1.410922 | 0.767641 | 0.001153 | 0.001296 | 0.001199 |
| mp_set_union_sf.test | RUN | 0.131918 | 0.423339 | 0.434612 | 0.001100 | 0.001254 | 0.001158 |
| mp_set_difference.test | RUN | 0.165497 | 1.104029 | 0.637741 | 0.001122 | 0.001333 | 0.001130 |
| mp_set_difference_sf.test | RUN | 0.130579 | 0.429670 | 0.423819 | 0.001236 | 0.001307 | 0.001158 |
| mp_set_intersection.test | RUN | 0.161480 | 1.094099 | 0.631138 | 0.001195 | 0.001362 | 0.001168 |
| mp_set_intersection_sf.test | RUN | 0.137715 | 0.427528 | 0.426187 | 0.001161 | 0.001357 | 0.001082 |
| mp_all.test | RUN | 0.137460 | 0.528802 | 0.461353 | 0.001281 | 0.001355 | 0.001107 |
| mp_all_2.test | RUN | 0.404715 | 1.141895 | 1.039437 | 0.001316 | 0.001285 | 0.001129 |
| mp_and.test | RUN | 0.136764 | 0.524358 | 0.454210 | 0.001335 | 0.001248 | 0.001278 |
| mp_any.test | RUN | 0.138379 | 0.516806 | 0.430657 | 0.001188 | 0.001284 | 0.001163 |
| mp_any_2.test | RUN | 0.396425 | 1.140973 | 1.038684 | 0.001520 | 0.001357 | 0.001199 |
| mp_or.test | RUN | 0.140841 | 0.514559 | 0.452137 | 0.001308 | 0.001242 | 0.001127 |
| mp_same.test | RUN | 0.274239 | 0.874088 | 0.725036 | 0.001294 | 0.001164 | 0.001109 |
| mp_plus.test | RUN | 0.142926 | 0.613426 | 0.497388 | 0.001168 | 0.001059 | 0.001051 |
| mp_less.test | RUN | 0.138160 | 0.515882 | 0.442168 | 0.001129 | 0.001179 | 0.001047 |
| mp_min.test | RUN | 0.133814 | 0.464271 | 0.451492 | 0.001151 | 0.001252 | 0.001193 |
| mp_max.test | RUN | 0.136517 | 0.532506 | 0.457639 | 0.001192 | 0.001085 | 0.001121 |
| mp_similar.test | RUN | 0.133516 | 0.519096 | 0.459106 | 0.001095 | 0.001256 | 0.001042 |
| mp_map_find.test | RUN | 0.161953 | 0.968245 | 0.610041 | 0.001095 | 0.001281 | 0.001181 |
| mp_map_find_2.test | RUN | 0.145722 | 0.372211 | 0.519112 | 0.001391 | 0.001282 | 0.001016 |
| mp_map_find_3.test | RUN | 0.151292 | 0.365560 | 0.516504 | 0.001217 | 0.001220 | 0.001173 |
| mp_map_find_4.test | RUN | 0.139361 | 0.341938 | 0.460200 | 0.001118 | 0.001198 | 0.001085 |
| mp_map_contains.test | RUN | 0.144849 | 0.529976 | 0.469982 | 0.001155 | 0.001321 | 0.001135 |
| mp_map_insert.test | RUN | 0.194053 | 1.868700 | 0.871655 | 0.001155 | 0.001369 | 0.001142 |
| mp_map_replace.test | RUN | 0.261165 | 2.150411 | 1.001735 | 0.001176 | 0.001347 | 0.001045 |
| mp_map_erase.test | RUN | 0.186621 | 1.564447 | 0.827280 | 0.001169 | 0.001268 | 0.001179 |
| mp_map_update.test | RUN | 0.162663 | 1.012193 | 0.639899 | 0.001175 | 0.001257 | 0.001148 |
| mp_map_update_q.test | RUN | 0.166557 | 1.015574 | 0.635167 | 0.001234 | 0.001241 | 0.001235 |
| mp_map_keys.test | RUN | 0.162248 | 0.897935 | 0.624612 | 0.001200 | 0.001184 | 0.000981 |
| mp_is_map.test | RUN | 0.144108 | 0.538405 | 0.490082 | 0.001119 | 0.001396 | 0.001164 |
| mp_bind.test | RUN | 0.183247 | 1.651583 | 0.743537 | 0.001183 | 0.001397 | 0.001139 |
| mp_bind_q.test | RUN | 0.157008 | 1.014628 | 0.598560 | 0.001151 | 0.001464 | 0.001118 |
| mp_bind_front.test | RUN | 0.159510 | 1.118179 | 0.584924 | 0.001178 | 0.001188 | 0.001206 |
| mp_bind_back.test | RUN | 0.158343 | 1.113949 | 0.576052 | 0.001104 | 0.001203 | 0.001050 |
| mp_lambda.test | RUN | 0.376205 | 3.335439 | 1.595335 | 0.001188 | 0.001004 | 0.001130 |
| mpl.test | RUN | 0.319112 | 0.843275 | 1.244061 | 0.001109 | 0.001110 | 0.001072 |
| mpl_list.test | RUN | 0.172363 | 0.653151 | 0.575567 | 0.001369 | 0.001368 | 0.001137 |
| mpl_tuple.test | RUN | 0.174487 | 0.651737 | 0.567740 | 0.001104 | 0.001187 | 0.001146 |
| version.test | RUN | 0.084382 | 0.227614 | 0.286919 | 0.001249 | 0.000971 | 0.001101 |
| mp11_version.test | RUN | 0.103762 | 0.264761 | 0.341331 | 0.001169 | 0.001296 | 0.000956 |
| list_version.test | RUN | 0.088447 | 0.235677 | 0.296937 | 0.001159 | 0.001089 | 0.001146 |
| algorithm_version.test | RUN | 0.102760 | 0.250861 | 0.314667 | 0.001085 | 0.001078 | 0.001057 |
| integral_version.test | RUN | 0.085044 | 0.228746 | 0.279379 | 0.001120 | 0.001233 | 0.001015 |
| utility_version.test | RUN | 0.091584 | 0.235392 | 0.286510 | 0.001125 | 0.001146 | 0.001098 |
| function_version.test | RUN | 0.089619 | 0.237489 | 0.299798 | 0.001070 | 0.001267 | 0.001073 |
| map_version.test | RUN | 0.101799 | 0.252723 | 0.317930 | 0.001124 | 0.001198 | 0.001039 |
| set_version.test | RUN | 0.091876 | 0.236284 | 0.291508 | 0.001183 | 0.001158 | 0.001156 |
| bind_version.test | RUN | 0.102797 | 0.246027 | 0.312318 | 0.001088 | 0.001414 | 0.001023 |
| integer_sequence_version.test | RUN | 0.086757 | 0.231728 | 0.287710 | 0.001125 | 0.001239 | 0.000781 |
| tuple_version.test | RUN | 0.101149 | 0.249124 | 0.306971 | 0.000819 | 0.001171 | 0.000797 |
| mpl_version.test | RUN | 0.080372 | 0.184106 | 0.235027 | 0.000810 | 0.000912 | 0.001082 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 1.003×, 0.996× | 1.002× |
| clang | 1.096× | 1.098×, 1.095× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000729s | 0.000738s | 0.000767s | byte equality observed |
| bind_version.test | 10 | 0.000734s | 0.000738s | 0.000746s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000755s | 0.000746s | 0.000760s | byte equality observed |
| function_version.test | 10 | 0.000744s | 0.000730s | 0.000759s | byte equality observed |
| integer_sequence.test | 10 | 0.000729s | 0.000755s | 0.000761s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000756s | 0.000745s | 0.000759s | byte equality observed |
| integral.test | 10 | 0.000750s | 0.000727s | 0.000747s | byte equality observed |
| integral_version.test | 10 | 0.000751s | 0.000733s | 0.000734s | byte equality observed |
| list_version.test | 10 | 0.000749s | 0.000735s | 0.000759s | byte equality observed |
| map_version.test | 10 | 0.000750s | 0.000749s | 0.000757s | byte equality observed |
| mp11_version.test | 10 | 0.000760s | 0.000752s | 0.000836s | byte equality observed |
| mp_all.test | 10 | 0.000759s | 0.000745s | 0.000842s | byte equality observed |
| mp_all_2.test | 10 | 0.000751s | 0.000770s | 0.000808s | byte equality observed |
| mp_all_of.test | 10 | 0.000757s | 0.000754s | 0.000821s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000743s | 0.000757s | 0.000860s | byte equality observed |
| mp_and.test | 10 | 0.000760s | 0.000763s | 0.000834s | byte equality observed |
| mp_any.test | 10 | 0.000746s | 0.000767s | 0.000821s | byte equality observed |
| mp_any_2.test | 10 | 0.000764s | 0.000755s | 0.000826s | byte equality observed |
| mp_any_of.test | 10 | 0.000759s | 0.000754s | 0.000833s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000757s | 0.000763s | 0.000855s | byte equality observed |
| mp_append.test | 10 | 0.000773s | 0.000768s | 0.000829s | byte equality observed |
| mp_append_2.test | 10 | 0.000835s | 0.000759s | 0.000842s | byte equality observed |
| mp_append_3.test | 10 | 0.000375s | 0.000355s | 0.000816s | byte equality observed |
| mp_append_sf.test | 10 | 0.000816s | 0.000756s | 0.000835s | byte equality observed |
| mp_apply_q.test | 10 | 0.000811s | 0.000761s | 0.000854s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000849s | 0.000759s | 0.000813s | byte equality observed |
| mp_assign.test | 10 | 0.000850s | 0.000746s | 0.000814s | byte equality observed |
| mp_assign_2.test | 10 | 0.000374s | 0.000354s | 0.000803s | byte equality observed |
| mp_at.test | 10 | 0.000814s | 0.000750s | 0.000807s | byte equality observed |
| mp_at_2.test | 10 | 0.000384s | 0.000364s | 0.000826s | byte equality observed |
| mp_at_sf.test | 10 | 0.000826s | 0.000793s | 0.000812s | byte equality observed |
| mp_back.test | 10 | 0.000799s | 0.000800s | 0.000838s | byte equality observed |
| mp_back_2.test | 10 | 0.000382s | 0.000355s | 0.000844s | byte equality observed |
| mp_bind.test | 10 | 0.000812s | 0.000779s | 0.000828s | byte equality observed |
| mp_bind_back.test | 10 | 0.000821s | 0.000804s | 0.000840s | byte equality observed |
| mp_bind_front.test | 10 | 0.000822s | 0.000842s | 0.000858s | byte equality observed |
| mp_bind_q.test | 10 | 0.000840s | 0.000853s | 0.000831s | byte equality observed |
| mp_clear.test | 10 | 0.000823s | 0.000827s | 0.000834s | byte equality observed |
| mp_clear_2.test | 10 | 0.000378s | 0.000370s | 0.000820s | byte equality observed |
| mp_compose.test | 10 | 0.000824s | 0.000865s | 0.000802s | byte equality observed |
| mp_cond.test | 10 | 0.000806s | 0.000824s | 0.000849s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000805s | 0.000850s | 0.000804s | byte equality observed |
| mp_contains.test | 10 | 0.000819s | 0.000856s | 0.000837s | byte equality observed |
| mp_copy_if.test | 10 | 0.000827s | 0.000823s | 0.000839s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000825s | 0.000830s | 0.000850s | byte equality observed |
| mp_count.test | 10 | 0.000830s | 0.000853s | 0.000815s | byte equality observed |
| mp_count_if.test | 10 | 0.000828s | 0.000807s | 0.000844s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000826s | 0.000846s | 0.000830s | byte equality observed |
| mp_defer.test | 10 | 0.000818s | 0.000850s | 0.000832s | byte equality observed |
| mp_drop.test | 10 | 0.000818s | 0.000840s | 0.000838s | byte equality observed |
| mp_drop_2.test | 10 | 0.000382s | 0.000366s | 0.000804s | byte equality observed |
| mp_empty.test | 10 | 0.000809s | 0.000814s | 0.000835s | byte equality observed |
| mp_empty_2.test | 10 | 0.000373s | 0.000370s | 0.000824s | byte equality observed |
| mp_erase.test | 10 | 0.000826s | 0.000818s | 0.000804s | byte equality observed |
| mp_erase_2.test | 10 | 0.000375s | 0.000379s | 0.000787s | byte equality observed |
| mp_eval_if.test | 10 | 0.000819s | 0.000851s | 0.000810s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000822s | 0.000852s | 0.000848s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000821s | 0.000814s | 0.000843s | byte equality observed |
| mp_eval_or.test | 10 | 0.000828s | 0.000795s | 0.000826s | byte equality observed |
| mp_fill.test | 10 | 0.000823s | 0.000817s | 0.000822s | byte equality observed |
| mp_fill_2.test | 10 | 0.000377s | 0.000380s | 0.000824s | byte equality observed |
| mp_filter.test | 10 | 0.000812s | 0.000831s | 0.000811s | byte equality observed |
| mp_find.test | 10 | 0.000815s | 0.000813s | 0.000801s | byte equality observed |
| mp_find_if.test | 10 | 0.000802s | 0.000799s | 0.000818s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000827s | 0.000799s | 0.000803s | byte equality observed |
| mp_flatten.test | 10 | 0.000818s | 0.000826s | 0.000828s | byte equality observed |
| mp_fold.test | 10 | 0.000851s | 0.000831s | 0.000819s | byte equality observed |
| mp_fold_q.test | 10 | 0.000838s | 0.000821s | 0.000828s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000847s | 0.000854s | 0.000840s | byte equality observed |
| mp_for_each.test | 10 | 0.000826s | 0.000819s | 0.000803s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000841s | 0.000842s | 0.000807s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000824s | 0.000850s | 0.000844s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000826s | 0.000825s | 0.000838s | byte equality observed |
| mp_front.test | 10 | 0.000821s | 0.000828s | 0.000818s | byte equality observed |
| mp_front_2.test | 10 | 0.000372s | 0.000373s | 0.000808s | byte equality observed |
| mp_identity.test | 10 | 0.000826s | 0.000839s | 0.000829s | byte equality observed |
| mp_if.test | 10 | 0.000820s | 0.000812s | 0.000840s | byte equality observed |
| mp_if_sf.test | 10 | 0.000834s | 0.000809s | 0.000845s | byte equality observed |
| mp_inherit.test | 10 | 0.000832s | 0.000815s | 0.000815s | byte equality observed |
| mp_insert.test | 10 | 0.000821s | 0.000831s | 0.000811s | byte equality observed |
| mp_insert_2.test | 10 | 0.000375s | 0.000377s | 0.000833s | byte equality observed |
| mp_intersperse.test | 10 | 0.000806s | 0.000842s | 0.000828s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000819s | 0.000824s | 0.000827s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000832s | 0.000869s | 0.000817s | byte equality observed |
| mp_iota.test | 10 | 0.000835s | 0.000834s | 0.000817s | byte equality observed |
| mp_iota_2.test | 10 | 0.000818s | 0.000814s | 0.000829s | byte equality observed |
| mp_is_list.test | 10 | 0.000835s | 0.000849s | 0.000826s | byte equality observed |
| mp_is_map.test | 10 | 0.000855s | 0.000842s | 0.000828s | byte equality observed |
| mp_is_set.test | 10 | 0.000849s | 0.000837s | 0.000866s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000844s | 0.000861s | 0.000798s | byte equality observed |
| mp_iterate.test | 10 | 0.000823s | 0.000825s | 0.000841s | byte equality observed |
| mp_join.test | 10 | 0.000834s | 0.000852s | 0.000826s | byte equality observed |
| mp_lambda.test | 10 | 0.000847s | 0.000868s | 0.000807s | byte equality observed |
| mp_less.test | 10 | 0.000832s | 0.000821s | 0.000822s | byte equality observed |
| mp_list_c.test | 10 | 0.000804s | 0.000822s | 0.000793s | byte equality observed |
| mp_list_v.test | 10 | 0.000374s | 0.000378s | 0.000840s | byte equality observed |
| mp_map_contains.test | 10 | 0.000817s | 0.000828s | 0.000805s | byte equality observed |
| mp_map_erase.test | 10 | 0.000827s | 0.000849s | 0.000825s | byte equality observed |
| mp_map_find.test | 10 | 0.000832s | 0.000839s | 0.000818s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000818s | 0.000826s | 0.000813s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000831s | 0.000826s | 0.000801s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000838s | 0.000799s | 0.000825s | byte equality observed |
| mp_map_insert.test | 10 | 0.000816s | 0.000863s | 0.000808s | byte equality observed |
| mp_map_keys.test | 10 | 0.000833s | 0.000875s | 0.000845s | byte equality observed |
| mp_map_replace.test | 10 | 0.000861s | 0.000847s | 0.000867s | byte equality observed |
| mp_map_update.test | 10 | 0.000836s | 0.000837s | 0.000817s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000821s | 0.000804s | 0.000814s | byte equality observed |
| mp_max.test | 10 | 0.000828s | 0.000849s | 0.000808s | byte equality observed |
| mp_max_element.test | 10 | 0.000831s | 0.000830s | 0.000809s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000372s | 0.000365s | 0.000802s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000818s | 0.000818s | 0.000795s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000375s | 0.000367s | 0.000799s | byte equality observed |
| mp_min.test | 10 | 0.000815s | 0.000848s | 0.000828s | byte equality observed |
| mp_min_element.test | 10 | 0.000836s | 0.000833s | 0.000822s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000376s | 0.000371s | 0.000788s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000814s | 0.000811s | 0.000807s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000370s | 0.000384s | 0.000826s | byte equality observed |
| mp_none_of.test | 10 | 0.000835s | 0.000830s | 0.000827s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000809s | 0.000838s | 0.000840s | byte equality observed |
| mp_not_fn.test | 10 | 0.000820s | 0.000840s | 0.000848s | byte equality observed |
| mp_nth_element.test | 10 | 0.000833s | 0.000850s | 0.000812s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000813s | 0.000850s | 0.000831s | byte equality observed |
| mp_or.test | 10 | 0.000830s | 0.000837s | 0.000817s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000807s | 0.000865s | 0.000827s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000805s | 0.000834s | 0.000827s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000849s | 0.000832s | 0.000804s | byte equality observed |
| mp_partition.test | 10 | 0.000828s | 0.000819s | 0.000834s | byte equality observed |
| mp_partition_q.test | 10 | 0.000808s | 0.000823s | 0.000818s | byte equality observed |
| mp_plus.test | 10 | 0.000808s | 0.000827s | 0.000829s | byte equality observed |
| mp_pop_back.test | 10 | 0.000836s | 0.000848s | 0.000851s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000377s | 0.000368s | 0.000797s | byte equality observed |
| mp_pop_front.test | 10 | 0.000819s | 0.000823s | 0.000802s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000377s | 0.000373s | 0.000775s | byte equality observed |
| mp_power_set.test | 10 | 0.000827s | 0.000844s | 0.000834s | byte equality observed |
| mp_product.test | 10 | 0.000830s | 0.000828s | 0.000859s | byte equality observed |
| mp_push_back.test | 10 | 0.000836s | 0.000820s | 0.000809s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000375s | 0.000376s | 0.000839s | byte equality observed |
| mp_push_front.test | 10 | 0.000823s | 0.000831s | 0.000837s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000378s | 0.000371s | 0.000822s | byte equality observed |
| mp_quote.test | 10 | 0.000809s | 0.000842s | 0.000800s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000821s | 0.000831s | 0.000811s | byte equality observed |
| mp_remove.test | 10 | 0.000801s | 0.000817s | 0.000841s | byte equality observed |
| mp_remove_if.test | 10 | 0.000805s | 0.000802s | 0.000822s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000818s | 0.000819s | 0.000811s | byte equality observed |
| mp_rename.test | 10 | 0.000807s | 0.000813s | 0.000816s | byte equality observed |
| mp_rename_2.test | 10 | 0.000373s | 0.000376s | 0.000804s | byte equality observed |
| mp_rename_v.test | 10 | 0.000365s | 0.000374s | 0.000806s | byte equality observed |
| mp_repeat.test | 10 | 0.000819s | 0.000847s | 0.000811s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000377s | 0.000376s | 0.000813s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000822s | 0.000832s | 0.000808s | byte equality observed |
| mp_replace.test | 10 | 0.000809s | 0.000828s | 0.000811s | byte equality observed |
| mp_replace_at.test | 10 | 0.000824s | 0.000825s | 0.000842s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000823s | 0.000822s | 0.000846s | byte equality observed |
| mp_replace_front.test | 10 | 0.000808s | 0.000832s | 0.000827s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000379s | 0.000373s | 0.000842s | byte equality observed |
| mp_replace_if.test | 10 | 0.000837s | 0.000839s | 0.000835s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000822s | 0.000829s | 0.000830s | byte equality observed |
| mp_replace_second.test | 10 | 0.000812s | 0.000816s | 0.000805s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000381s | 0.000370s | 0.000803s | byte equality observed |
| mp_replace_third.test | 10 | 0.000810s | 0.000812s | 0.000819s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000370s | 0.000369s | 0.000838s | byte equality observed |
| mp_reverse.test | 10 | 0.000832s | 0.000855s | 0.000799s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000854s | 0.000826s | 0.000811s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000845s | 0.000831s | 0.000848s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000851s | 0.000816s | 0.000843s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000833s | 0.000806s | 0.000847s | byte equality observed |
| mp_same.test | 10 | 0.000818s | 0.000810s | 0.000854s | byte equality observed |
| mp_second.test | 10 | 0.000812s | 0.000823s | 0.000846s | byte equality observed |
| mp_second_2.test | 10 | 0.000377s | 0.000370s | 0.000792s | byte equality observed |
| mp_set_contains.test | 10 | 0.000844s | 0.000827s | 0.000817s | byte equality observed |
| mp_set_difference.test | 10 | 0.000804s | 0.000830s | 0.000832s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000831s | 0.000820s | 0.000838s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000836s | 0.000814s | 0.000835s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000824s | 0.000837s | 0.000837s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000816s | 0.000827s | 0.000830s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000837s | 0.000858s | 0.000863s | byte equality observed |
| mp_set_union.test | 10 | 0.000847s | 0.000833s | 0.000826s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000822s | 0.000799s | 0.000855s | byte equality observed |
| mp_similar.test | 10 | 0.000821s | 0.000838s | 0.000856s | byte equality observed |
| mp_size.test | 10 | 0.000807s | 0.000824s | 0.000866s | byte equality observed |
| mp_size_2.test | 10 | 0.000367s | 0.000374s | 0.000808s | byte equality observed |
| mp_slice.test | 10 | 0.000845s | 0.000822s | 0.000817s | byte equality observed |
| mp_slice_2.test | 10 | 0.000371s | 0.000369s | 0.000791s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000848s | 0.000838s | 0.000815s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000842s | 0.000827s | 0.000802s | byte equality observed |
| mp_sort.test | 10 | 0.000856s | 0.000833s | 0.000821s | byte equality observed |
| mp_sort_q.test | 10 | 0.000827s | 0.000832s | 0.000839s | byte equality observed |
| mp_split.test | 10 | 0.000829s | 0.000825s | 0.000831s | byte equality observed |
| mp_starts_with.test | 10 | 0.000818s | 0.000827s | 0.000834s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000837s | 0.000835s | 0.000840s | byte equality observed |
| mp_take.test | 10 | 0.000835s | 0.000852s | 0.000852s | byte equality observed |
| mp_take_2.test | 10 | 0.000375s | 0.000368s | 0.000816s | byte equality observed |
| mp_third.test | 10 | 0.000809s | 0.000826s | 0.000823s | byte equality observed |
| mp_third_2.test | 10 | 0.000374s | 0.000364s | 0.000801s | byte equality observed |
| mp_transform.test | 10 | 0.000826s | 0.000808s | 0.000822s | byte equality observed |
| mp_transform_2.test | 10 | 0.000785s | 0.000801s | 0.000808s | byte equality observed |
| mp_transform_front.test | 10 | 0.000829s | 0.000821s | 0.000806s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000380s | 0.000374s | 0.000792s | byte equality observed |
| mp_transform_if.test | 10 | 0.000828s | 0.000823s | 0.000806s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000791s | 0.000810s | 0.000826s | byte equality observed |
| mp_transform_q.test | 10 | 0.000843s | 0.000826s | 0.000840s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000837s | 0.000810s | 0.000844s | byte equality observed |
| mp_transform_second.test | 10 | 0.000815s | 0.000821s | 0.000836s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000379s | 0.000374s | 0.000841s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000819s | 0.000824s | 0.000835s | byte equality observed |
| mp_transform_third.test | 10 | 0.000821s | 0.000812s | 0.000851s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000370s | 0.000373s | 0.000836s | byte equality observed |
| mp_unique.test | 10 | 0.000814s | 0.000820s | 0.000799s | byte equality observed |
| mp_unique_if.test | 10 | 0.000836s | 0.000836s | 0.000799s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000827s | 0.000842s | 0.000813s | byte equality observed |
| mp_valid.test | 10 | 0.000824s | 0.000810s | 0.000820s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000822s | 0.000813s | 0.000798s | byte equality observed |
| mp_value.test | 10 | 0.000378s | 0.000368s | 0.000781s | byte equality observed |
| mp_with_index.test | 10 | 0.001117s | 0.001094s | 0.001042s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000373s | 0.000371s | 0.000800s | byte equality observed |
| mpl.test | 10 | 0.000840s | 0.000807s | 0.000827s | byte equality observed |
| mpl_list.test | 10 | 0.000823s | 0.000825s | 0.000845s | byte equality observed |
| mpl_tuple.test | 10 | 0.000804s | 0.000814s | 0.000850s | byte equality observed |
| mpl_version.test | 10 | 0.000823s | 0.000818s | 0.000840s | byte equality observed |
| set_version.test | 10 | 0.000808s | 0.000807s | 0.000813s | byte equality observed |
| tuple_apply.test | 10 | 0.000832s | 0.000812s | 0.000807s | byte equality observed |
| tuple_for_each.test | 10 | 0.000834s | 0.000830s | 0.000834s | byte equality observed |
| tuple_transform.test | 10 | 0.000825s | 0.000821s | 0.000797s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000826s | 0.000815s | 0.000837s | byte equality observed |
| tuple_version.test | 10 | 0.000819s | 0.000800s | 0.000816s | byte equality observed |
| utility_version.test | 10 | 0.000821s | 0.000799s | 0.000832s | byte equality observed |
| version.test | 10 | 0.000832s | 0.000819s | 0.000856s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
