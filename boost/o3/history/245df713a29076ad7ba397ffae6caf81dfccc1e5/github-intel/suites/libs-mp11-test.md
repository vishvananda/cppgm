# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029435 | 0.060842 | 0.093657 | — | — | — |
| complex_h.test | COMPILE | 0.121545 | 0.256271 | 0.349208 | — | — | — |
| mp_size.test | RUN | 0.142213 | 0.873118 | 0.486997 | 0.001101 | 0.001278 | 0.001154 |
| mp_size_2.test | RUN | 0.012397 | 0.030837 | 0.041928 | 0.000457 | 0.000552 | 0.001185 |
| mp_empty.test | RUN | 0.136333 | 0.534120 | 0.455457 | 0.001040 | 0.001563 | 0.001080 |
| mp_empty_2.test | RUN | 0.012311 | 0.031415 | 0.044340 | 0.000466 | 0.000695 | 0.001202 |
| mp_assign.test | RUN | 0.160716 | 1.165214 | 0.600887 | 0.001063 | 0.001529 | 0.001066 |
| mp_assign_2.test | RUN | 0.012608 | 0.032071 | 0.043918 | 0.000480 | 0.000599 | 0.000943 |
| mp_clear.test | RUN | 0.138596 | 0.491025 | 0.462147 | 0.001337 | 0.001287 | 0.001201 |
| mp_clear_2.test | RUN | 0.012495 | 0.030874 | 0.043994 | 0.000492 | 0.000528 | 0.001068 |
| mp_front.test | RUN | 0.147866 | 0.789996 | 0.522871 | 0.001268 | 0.001503 | 0.001010 |
| mp_front_2.test | RUN | 0.012701 | 0.029896 | 0.042892 | 0.000476 | 0.000575 | 0.000911 |
| mp_pop_front.test | RUN | 0.142997 | 0.831254 | 0.523863 | 0.001116 | 0.001267 | 0.001072 |
| mp_pop_front_2.test | RUN | 0.012446 | 0.030143 | 0.041859 | 0.000470 | 0.000605 | 0.001019 |
| mp_second.test | RUN | 0.141315 | 0.529311 | 0.490993 | 0.001118 | 0.001310 | 0.001126 |
| mp_second_2.test | RUN | 0.012971 | 0.031228 | 0.041378 | 0.000476 | 0.000659 | 0.001073 |
| mp_third.test | RUN | 0.138004 | 0.483301 | 0.439042 | 0.001170 | 0.001260 | 0.001124 |
| mp_third_2.test | RUN | 0.012975 | 0.031219 | 0.042484 | 0.000515 | 0.000435 | 0.001069 |
| mp_push_front.test | RUN | 0.184206 | 1.775063 | 0.849909 | 0.001300 | 0.001406 | 0.001148 |
| mp_push_front_2.test | RUN | 0.012524 | 0.030062 | 0.040658 | 0.000468 | 0.000526 | 0.001079 |
| mp_push_back.test | RUN | 0.187183 | 1.774748 | 0.843857 | 0.001232 | 0.001327 | 0.000994 |
| mp_push_back_2.test | RUN | 0.012048 | 0.031231 | 0.043860 | 0.000473 | 0.000538 | 0.001092 |
| mp_rename.test | RUN | 0.173438 | 1.633423 | 0.707643 | 0.001126 | 0.001586 | 0.001092 |
| mp_rename_2.test | RUN | 0.013393 | 0.031631 | 0.043984 | 0.000498 | 0.000654 | 0.001154 |
| mp_append.test | RUN | 0.179228 | 1.853101 | 0.795623 | 0.001071 | 0.001360 | 0.001197 |
| mp_append_2.test | RUN | 0.420687 | 4.165003 | 1.078514 | 0.001128 | 0.001409 | 0.001061 |
| mp_append_3.test | RUN | 0.011554 | 0.031515 | 0.043041 | 0.000479 | 0.000612 | 0.001085 |
| mp_append_sf.test | RUN | 0.132380 | 0.440215 | 0.427025 | 0.001145 | 0.001352 | 0.001125 |
| mp_replace_front.test | RUN | 0.162970 | 1.302800 | 0.656504 | 0.001196 | 0.001421 | 0.001005 |
| mp_replace_front_2.test | RUN | 0.012546 | 0.031554 | 0.042066 | 0.000452 | 0.000615 | 0.001028 |
| mp_replace_second.test | RUN | 0.159065 | 0.833381 | 0.586447 | 0.001229 | 0.001355 | 0.001071 |
| mp_replace_second_2.test | RUN | 0.012955 | 0.031293 | 0.043230 | 0.000427 | 0.000652 | 0.001107 |
| mp_replace_third.test | RUN | 0.148160 | 0.686901 | 0.533421 | 0.001135 | 0.000925 | 0.001227 |
| mp_replace_third_2.test | RUN | 0.012669 | 0.029700 | 0.039976 | 0.000476 | 0.000496 | 0.001151 |
| mp_apply_q.test | RUN | 0.171683 | 1.609060 | 0.710253 | 0.001097 | 0.001331 | 0.001052 |
| mp_apply_q_sf.test | RUN | 0.139161 | 0.451999 | 0.436376 | 0.001231 | 0.001284 | 0.001100 |
| mp_is_list.test | RUN | 0.131865 | 0.539372 | 0.442041 | 0.001277 | 0.001367 | 0.001110 |
| mp_list_c.test | RUN | 0.149262 | 0.656422 | 0.496742 | 0.001059 | 0.001498 | 0.001048 |
| mp_transform_front.test | RUN | 0.162812 | 1.318246 | 0.615042 | 0.001018 | 0.001342 | 0.001170 |
| mp_transform_front_2.test | RUN | 0.013945 | 0.030981 | 0.043213 | 0.000477 | 0.000538 | 0.001170 |
| mp_transform_second.test | RUN | 0.151888 | 1.125145 | 0.580052 | 0.001143 | 0.001358 | 0.001046 |
| mp_transform_second_2.test | RUN | 0.012360 | 0.031444 | 0.043087 | 0.000473 | 0.000616 | 0.001066 |
| mp_transform_third.test | RUN | 0.143901 | 0.850655 | 0.513554 | 0.001109 | 0.001578 | 0.001071 |
| mp_transform_third_2.test | RUN | 0.012348 | 0.030877 | 0.042964 | 0.000471 | 0.000527 | 0.001084 |
| mp_list_v.test | RUN | 0.012444 | 0.031074 | 0.042378 | 0.000450 | 0.000673 | 0.001158 |
| mp_rename_v.test | RUN | 0.010255 | 0.031372 | 0.040054 | 0.000485 | 0.000570 | 0.001062 |
| mp_is_value_list.test | RUN | 0.125976 | 0.335575 | 0.415984 | 0.001163 | 0.001418 | 0.001140 |
| mp_transform.test | RUN | 0.335979 | 2.800438 | 1.357233 | 0.001255 | 0.001360 | 0.001195 |
| mp_transform_2.test | RUN | 0.125117 | 0.304888 | 0.379725 | 0.001118 | 0.001590 | 0.001167 |
| mp_transform_q.test | RUN | 0.321466 | 2.667234 | 1.305587 | 0.001010 | 0.001528 | 0.001122 |
| mp_transform_q_2.test | RUN | 0.332097 | 0.834577 | 1.664713 | 0.001160 | 0.001282 | 0.001022 |
| mp_transform_sf.test | RUN | 0.138905 | 0.456032 | 0.459090 | 0.001142 | 0.001401 | 0.001160 |
| mp_transform_if.test | RUN | 0.174546 | 1.321780 | 0.702805 | 0.001134 | 0.001618 | 0.001121 |
| mp_transform_if_q.test | RUN | 0.173313 | 1.324270 | 0.710323 | 0.001083 | 0.001136 | 0.001140 |
| mp_filter.test | RUN | 0.147601 | 0.764504 | 0.521475 | 0.001086 | 0.001375 | 0.001057 |
| mp_fill.test | RUN | 0.140543 | 0.578767 | 0.497434 | 0.001169 | 0.001391 | 0.001070 |
| mp_fill_2.test | RUN | 0.021959 | 0.046919 | 0.070264 | 0.000468 | 0.000552 | 0.001205 |
| mp_count.test | RUN | 0.281807 | 1.412520 | 0.764528 | 0.001371 | 0.001344 | 0.001081 |
| mp_count_if.test | RUN | 0.289994 | 1.438609 | 0.830991 | 0.001171 | 0.001525 | 0.001168 |
| mp_count_if_q.test | RUN | 0.149595 | 0.929307 | 0.510620 | 0.001212 | 0.001248 | 0.001184 |
| mp_contains.test | RUN | 0.140043 | 0.559843 | 0.470660 | 0.001138 | 0.001328 | 0.001001 |
| mp_starts_with.test | RUN | 0.143018 | 0.555227 | 0.485887 | 0.001143 | 0.001371 | 0.001165 |
| mp_starts_with_sf.test | RUN | 0.140703 | 0.470937 | 0.451139 | 0.001013 | 0.001298 | 0.001039 |
| mp_repeat.test | RUN | 0.206348 | 2.353007 | 0.895738 | 0.001154 | 0.001401 | 0.001105 |
| mp_repeat_2.test | RUN | 0.021594 | 0.047581 | 0.067678 | 0.000473 | 0.000674 | 0.001123 |
| mp_repeat_3.test | RUN | 0.179044 | 0.297908 | 0.455569 | 0.001199 | 0.001424 | 0.001351 |
| mp_product.test | RUN | 0.161233 | 1.403875 | 0.666319 | 0.001130 | 0.001404 | 0.001148 |
| mp_drop.test | RUN | 0.184379 | 1.767033 | 0.753647 | 0.001101 | 0.001216 | 0.001111 |
| mp_drop_2.test | RUN | 0.021729 | 0.048764 | 0.070712 | 0.000506 | 0.000637 | 0.001021 |
| mp_iota.test | RUN | 0.173753 | 1.467529 | 0.668838 | 0.001372 | 0.001431 | 0.001104 |
| mp_iota_2.test | RUN | 0.189567 | 1.792535 | 0.743599 | 0.001135 | 0.001464 | 0.001082 |
| mp_at.test | RUN | 0.149892 | 0.781306 | 0.536846 | 0.001138 | 0.001505 | 0.001085 |
| mp_at_2.test | RUN | 0.022137 | 0.047030 | 0.071236 | 0.000440 | 0.000579 | 0.001158 |
| mp_at_sf.test | RUN | 0.138628 | 0.467079 | 0.453364 | 0.001128 | 0.001458 | 0.001024 |
| mp_take.test | RUN | 0.249122 | 2.316005 | 0.907707 | 0.001496 | 0.001286 | 0.001211 |
| mp_take_2.test | RUN | 0.021193 | 0.047919 | 0.073159 | 0.000495 | 0.000629 | 0.001159 |
| mp_slice.test | RUN | 0.286679 | 2.376096 | 1.171178 | 0.001175 | 0.001448 | 0.001210 |
| mp_slice_2.test | RUN | 0.022497 | 0.048708 | 0.071671 | 0.000484 | 0.000668 | 0.001093 |
| mp_replace.test | RUN | 0.179916 | 1.183232 | 0.726598 | 0.001180 | 0.001503 | 0.001188 |
| mp_replace_if.test | RUN | 0.174118 | 1.046905 | 0.680736 | 0.001396 | 0.001398 | 0.001105 |
| mp_replace_if_q.test | RUN | 0.169856 | 1.046441 | 0.687363 | 0.001145 | 0.001509 | 0.001101 |
| mp_copy_if.test | RUN | 0.172868 | 1.479269 | 0.648494 | 0.001118 | 0.001434 | 0.001076 |
| mp_copy_if_q.test | RUN | 0.177411 | 1.465507 | 0.639823 | 0.001210 | 0.001337 | 0.001184 |
| mp_remove.test | RUN | 0.174700 | 0.999042 | 0.648004 | 0.001066 | 0.001384 | 0.001036 |
| mp_remove_if.test | RUN | 0.178600 | 1.563760 | 0.688141 | 0.001290 | 0.001656 | 0.001178 |
| mp_remove_if_q.test | RUN | 0.177201 | 1.566441 | 0.692131 | 0.001141 | 0.001291 | 0.001236 |
| mp_partition.test | RUN | 0.182711 | 1.471940 | 0.727117 | 0.001225 | 0.001144 | 0.001375 |
| mp_partition_q.test | RUN | 0.177448 | 1.471503 | 0.725657 | 0.001215 | 0.001380 | 0.001284 |
| mp_sort.test | RUN | 0.164692 | 1.049719 | 0.633304 | 0.001200 | 0.001457 | 0.001211 |
| mp_sort_q.test | RUN | 0.167863 | 1.040769 | 0.644471 | 0.001092 | 0.001435 | 0.001289 |
| mp_find.test | RUN | 0.163099 | 1.123068 | 0.555259 | 0.001208 | 0.001427 | 0.001224 |
| mp_find_if.test | RUN | 0.155987 | 1.016315 | 0.523729 | 0.001219 | 0.001523 | 0.001300 |
| mp_find_if_q.test | RUN | 0.167538 | 1.151855 | 0.641330 | 0.001245 | 0.001434 | 0.001141 |
| mp_reverse.test | RUN | 0.343481 | 3.106513 | 1.285520 | 0.001293 | 0.001501 | 0.001246 |
| mp_fold.test | RUN | 0.626480 | 2.421263 | 3.265981 | 0.001325 | 0.001420 | 0.001126 |
| mp_fold_q.test | RUN | 0.159801 | 1.032135 | 0.607034 | 0.001416 | 0.001252 | 0.001215 |
| mp_fold_q_sf.test | RUN | 0.139458 | 0.478423 | 0.462561 | 0.001113 | 0.001234 | 0.001128 |
| mp_reverse_fold.test | RUN | 0.294537 | 2.294527 | 0.922853 | 0.001323 | 0.001527 | 0.001128 |
| mp_reverse_fold_q.test | RUN | 0.165835 | 1.256304 | 0.665037 | 0.001368 | 0.001596 | 0.001097 |
| mp_unique.test | RUN | 0.163880 | 1.130086 | 0.640383 | 0.001301 | 0.001339 | 0.001171 |
| mp_unique_if.test | RUN | 0.312234 | 2.420612 | 1.020786 | 0.001145 | 0.001511 | 0.001292 |
| mp_unique_if_q.test | RUN | 0.268704 | 2.373034 | 0.830569 | 0.001240 | 0.001384 | 0.001249 |
| mp_all_of.test | RUN | 0.404143 | 1.283265 | 1.071821 | 0.001278 | 0.001374 | 0.001218 |
| mp_all_of_q.test | RUN | 0.140765 | 0.532555 | 0.467763 | 0.001370 | 0.001576 | 0.001343 |
| mp_any_of.test | RUN | 0.393992 | 1.331513 | 1.036523 | 0.001302 | 0.001325 | 0.001167 |
| mp_any_of_q.test | RUN | 0.143320 | 0.538897 | 0.473866 | 0.001307 | 0.001167 | 0.001345 |
| mp_none_of.test | RUN | 0.407347 | 1.338840 | 1.027240 | 0.001077 | 0.001391 | 0.001216 |
| mp_none_of_q.test | RUN | 0.140373 | 0.528874 | 0.480106 | 0.001394 | 0.001285 | 0.001236 |
| mp_replace_at.test | RUN | 0.172580 | 1.143720 | 0.738889 | 0.001157 | 0.001222 | 0.001225 |
| mp_replace_at_c.test | RUN | 0.174957 | 1.148858 | 0.724594 | 0.001365 | 0.001211 | 0.001174 |
| mp_for_each.test | RUN | 0.160766 | 0.732733 | 0.730564 | 0.001164 | 0.001316 | 0.000995 |
| mp_insert.test | RUN | 0.280926 | 2.305544 | 1.064793 | 0.001234 | 0.001278 | 0.001072 |
| mp_insert_2.test | RUN | 0.021488 | 0.049450 | 0.068444 | 0.000488 | 0.000496 | 0.001094 |
| mp_erase.test | RUN | 0.301737 | 2.479795 | 1.244578 | 0.001055 | 0.001403 | 0.001126 |
| mp_erase_2.test | RUN | 0.022233 | 0.046465 | 0.070860 | 0.000537 | 0.000708 | 0.001154 |
| mp_with_index.test | RUN | 0.397775 | 5.002487 | 2.685283 | 0.001724 | 0.001850 | 0.001445 |
| mp_with_index_cx.test | RUN | 0.002982 | 0.015118 | 0.022313 | 0.000475 | 0.000657 | 0.001114 |
| mp_from_sequence.test | RUN | 0.170899 | 1.277095 | 0.683129 | 0.001127 | 0.001281 | 0.001220 |
| mp_from_sequence_2.test | RUN | 0.186505 | 1.534333 | 0.757249 | 0.001182 | 0.001335 | 0.001131 |
| mp_from_sequence_3.test | RUN | 0.151264 | 0.658307 | 0.523313 | 0.001180 | 0.001345 | 0.001141 |
| mp_min_element.test | RUN | 0.150689 | 0.607529 | 0.490511 | 0.001104 | 0.001504 | 0.001155 |
| mp_min_element_2.test | RUN | 0.021507 | 0.047757 | 0.071482 | 0.000478 | 0.000626 | 0.001248 |
| mp_min_element_q.test | RUN | 0.151420 | 0.595578 | 0.492255 | 0.001118 | 0.001351 | 0.001255 |
| mp_min_element_q_2.test | RUN | 0.023329 | 0.046648 | 0.070802 | 0.000506 | 0.000503 | 0.001115 |
| mp_max_element.test | RUN | 0.149195 | 0.601902 | 0.485241 | 0.001101 | 0.001535 | 0.001203 |
| mp_max_element_2.test | RUN | 0.024945 | 0.046757 | 0.069671 | 0.000477 | 0.000558 | 0.001126 |
| mp_max_element_q.test | RUN | 0.148298 | 0.598915 | 0.476279 | 0.001198 | 0.001538 | 0.001326 |
| mp_max_element_q_2.test | RUN | 0.022471 | 0.048578 | 0.070242 | 0.000487 | 0.000666 | 0.001240 |
| mp_nth_element.test | RUN | 0.165060 | 0.853643 | 0.612983 | 0.001210 | 0.001242 | 0.001283 |
| mp_nth_element_q.test | RUN | 0.161800 | 0.867495 | 0.592832 | 0.001089 | 0.001378 | 0.001118 |
| mp_back.test | RUN | 0.155882 | 0.711427 | 0.576367 | 0.001057 | 0.001262 | 0.001136 |
| mp_back_2.test | RUN | 0.021851 | 0.046948 | 0.073224 | 0.000462 | 0.000498 | 0.001156 |
| mp_pop_back.test | RUN | 0.470376 | 4.799209 | 1.249868 | 0.001184 | 0.001416 | 0.001140 |
| mp_pop_back_2.test | RUN | 0.022269 | 0.047565 | 0.071042 | 0.000497 | 0.000500 | 0.001294 |
| mp_flatten.test | RUN | 0.189552 | 1.662886 | 0.825968 | 0.001122 | 0.001341 | 0.001260 |
| mp_rotate_left.test | RUN | 0.185694 | 1.786871 | 0.816159 | 0.001123 | 0.001448 | 0.001140 |
| mp_rotate_right.test | RUN | 0.191327 | 1.792706 | 0.814312 | 0.001169 | 0.001369 | 0.001098 |
| mp_power_set.test | RUN | 0.189157 | 1.726067 | 0.817748 | 0.001147 | 0.001460 | 0.001167 |
| mp_partial_sum.test | RUN | 0.256114 | 2.348100 | 0.930270 | 0.001186 | 0.001513 | 0.001242 |
| mp_iterate.test | RUN | 0.160673 | 0.680866 | 0.638365 | 0.001096 | 0.001496 | 0.001333 |
| mp_pairwise_fold.test | RUN | 0.185099 | 1.597198 | 0.828894 | 0.001141 | 0.001398 | 0.001165 |
| mp_pairwise_fold_q.test | RUN | 0.145432 | 0.461323 | 0.466950 | 0.001246 | 0.001310 | 0.001233 |
| mp_sliding_fold.test | RUN | 0.374912 | 3.082998 | 1.562927 | 0.001149 | 0.001531 | 0.001248 |
| mp_sliding_fold_q.test | RUN | 0.367050 | 3.081068 | 1.547528 | 0.001256 | 0.001393 | 0.001084 |
| mp_intersperse.test | RUN | 0.175930 | 1.133471 | 0.715572 | 0.001430 | 0.001372 | 0.001221 |
| mp_split.test | RUN | 0.257129 | 2.194435 | 1.001621 | 0.001106 | 0.001393 | 0.001122 |
| mp_join.test | RUN | 0.197595 | 1.846921 | 0.891916 | 0.001168 | 0.001549 | 0.001235 |
| integral.test | RUN | 0.146570 | 0.802388 | 0.544989 | 0.001110 | 0.001405 | 0.001029 |
| mp_value.test | RUN | 0.009000 | 0.026814 | 0.037338 | 0.000485 | 0.000644 | 0.001026 |
| mp_identity.test | RUN | 0.142888 | 0.746113 | 0.516553 | 0.001155 | 0.001413 | 0.001058 |
| mp_inherit.test | RUN | 0.139522 | 0.524558 | 0.478938 | 0.001078 | 0.001420 | 0.001092 |
| mp_if.test | RUN | 0.139409 | 0.601474 | 0.480906 | 0.001212 | 0.001400 | 0.001056 |
| mp_if_sf.test | RUN | 0.134515 | 0.442370 | 0.430139 | 0.001109 | 0.001294 | 0.001421 |
| mp_eval_if.test | RUN | 0.143450 | 0.646573 | 0.487464 | 0.001128 | 0.001230 | 0.001213 |
| mp_eval_if_sf.test | RUN | 0.134292 | 0.456215 | 0.439394 | 0.001161 | 0.001636 | 0.001076 |
| mp_valid.test | RUN | 0.132750 | 0.456132 | 0.445073 | 0.001145 | 0.001321 | 0.001101 |
| mp_defer.test | RUN | 0.146739 | 0.787873 | 0.544063 | 0.001152 | 0.001375 | 0.001203 |
| mp_quote.test | RUN | 0.150134 | 0.783052 | 0.561397 | 0.001111 | 0.001556 | 0.001314 |
| mp_invoke_q.test | RUN | 0.162779 | 1.036227 | 0.615992 | 0.001077 | 0.001494 | 0.001138 |
| mp_invoke_q_sf.test | RUN | 0.135432 | 0.451916 | 0.441988 | 0.001191 | 0.001540 | 0.001080 |
| mp_quote_trait.test | RUN | 0.148455 | 0.874384 | 0.543424 | 0.001088 | 0.001226 | 0.001156 |
| mp_cond.test | RUN | 0.143276 | 0.522460 | 0.471015 | 0.001163 | 0.001435 | 0.001410 |
| mp_cond_sf.test | RUN | 0.130181 | 0.457641 | 0.440203 | 0.001260 | 0.001210 | 0.001107 |
| mp_not_fn.test | RUN | 0.131796 | 0.451843 | 0.435717 | 0.001190 | 0.001504 | 0.001123 |
| mp_eval_if_not.test | RUN | 0.141947 | 0.637807 | 0.489506 | 0.001070 | 0.001292 | 0.001250 |
| mp_eval_or.test | RUN | 0.137962 | 0.335816 | 0.454208 | 0.001217 | 0.001251 | 0.001217 |
| mp_compose.test | RUN | 0.149207 | 1.072716 | 0.596346 | 0.001093 | 0.001419 | 0.001117 |
| mp_valid_and_true.test | RUN | 0.133153 | 0.538034 | 0.461097 | 0.001132 | 0.001491 | 0.001109 |
| mp_compose_sf.test | COMPILE | 0.032580 | 0.059937 | 0.100689 | — | — | — |
| integer_sequence.test | RUN | 0.169147 | 1.058839 | 0.668426 | 0.001139 | 0.001324 | 0.001194 |
| tuple_for_each.test | RUN | 0.137853 | 0.379856 | 0.466651 | 0.001284 | 0.001244 | 0.001155 |
| tuple_for_each_cx.test | COMPILE | 0.024324 | 0.055286 | 0.079518 | — | — | — |
| tuple_apply.test | RUN | 0.140709 | 0.377534 | 0.483945 | 0.001123 | 0.001288 | 0.001151 |
| tuple_apply_cx.test | COMPILE | 0.036621 | 0.075182 | 0.111786 | — | — | — |
| construct_from_tuple.test | RUN | 0.138164 | 0.408139 | 0.473949 | 0.001321 | 0.001222 | 0.001088 |
| construct_from_tuple_cx.test | COMPILE | 0.037133 | 0.077847 | 0.110216 | — | — | — |
| tuple_transform.test | RUN | 0.222535 | 0.841827 | 0.932357 | 0.001336 | 0.001342 | 0.001124 |
| tuple_transform_2.test | RUN | 0.190062 | 0.613785 | 0.839398 | 0.001308 | 0.001189 | 0.001139 |
| tuple_transform_cx.test | COMPILE | 0.031787 | 0.075387 | 0.106185 | — | — | — |
| mp_set_contains.test | RUN | 0.138953 | 0.550340 | 0.469810 | 0.001165 | 0.001272 | 0.001257 |
| mp_set_push_back.test | RUN | 0.189297 | 1.718617 | 0.821917 | 0.001158 | 0.001276 | 0.001220 |
| mp_set_push_front.test | RUN | 0.247230 | 2.075069 | 0.944509 | 0.001158 | 0.001531 | 0.001353 |
| mp_is_set.test | RUN | 0.140124 | 0.545651 | 0.482672 | 0.001273 | 0.001437 | 0.001354 |
| mp_set_union.test | RUN | 0.178120 | 1.455247 | 0.779824 | 0.001226 | 0.001467 | 0.001112 |
| mp_set_union_sf.test | RUN | 0.133661 | 0.433736 | 0.438712 | 0.001069 | 0.001231 | 0.001330 |
| mp_set_difference.test | RUN | 0.161002 | 1.140580 | 0.662833 | 0.001163 | 0.001160 | 0.001333 |
| mp_set_difference_sf.test | RUN | 0.127187 | 0.435216 | 0.437501 | 0.001259 | 0.001520 | 0.001235 |
| mp_set_intersection.test | RUN | 0.160584 | 1.140638 | 0.647147 | 0.001113 | 0.001408 | 0.001251 |
| mp_set_intersection_sf.test | RUN | 0.138270 | 0.440259 | 0.440835 | 0.001169 | 0.001563 | 0.001237 |
| mp_all.test | RUN | 0.143779 | 0.548485 | 0.469687 | 0.001159 | 0.001307 | 0.001357 |
| mp_all_2.test | RUN | 0.408849 | 1.222991 | 1.084974 | 0.001155 | 0.001571 | 0.001328 |
| mp_and.test | RUN | 0.146738 | 0.539640 | 0.476279 | 0.001215 | 0.001567 | 0.001321 |
| mp_any.test | RUN | 0.144430 | 0.551252 | 0.494067 | 0.001125 | 0.001656 | 0.001444 |
| mp_any_2.test | RUN | 0.398665 | 1.204946 | 1.049799 | 0.001271 | 0.001534 | 0.001104 |
| mp_or.test | RUN | 0.145202 | 0.530035 | 0.490062 | 0.001146 | 0.001324 | 0.001317 |
| mp_same.test | RUN | 0.265090 | 0.933849 | 0.757081 | 0.001263 | 0.001518 | 0.001125 |
| mp_plus.test | RUN | 0.151396 | 0.651597 | 0.511136 | 0.001134 | 0.001302 | 0.001165 |
| mp_less.test | RUN | 0.139280 | 0.542271 | 0.458040 | 0.001244 | 0.001498 | 0.001373 |
| mp_min.test | RUN | 0.141208 | 0.501918 | 0.466245 | 0.001219 | 0.001546 | 0.000937 |
| mp_max.test | RUN | 0.138100 | 0.557963 | 0.475333 | 0.001136 | 0.001129 | 0.001253 |
| mp_similar.test | RUN | 0.137775 | 0.538172 | 0.466028 | 0.001112 | 0.001390 | 0.001153 |
| mp_map_find.test | RUN | 0.162696 | 1.026910 | 0.630126 | 0.001225 | 0.001399 | 0.001295 |
| mp_map_find_2.test | RUN | 0.145819 | 0.392065 | 0.538296 | 0.001258 | 0.001504 | 0.001014 |
| mp_map_find_3.test | RUN | 0.145047 | 0.381420 | 0.534107 | 0.001061 | 0.001073 | 0.001124 |
| mp_map_find_4.test | RUN | 0.142178 | 0.361603 | 0.480170 | 0.001111 | 0.001288 | 0.001300 |
| mp_map_contains.test | RUN | 0.139612 | 0.564171 | 0.489781 | 0.001093 | 0.001526 | 0.001213 |
| mp_map_insert.test | RUN | 0.198635 | 1.955379 | 0.888395 | 0.001319 | 0.001552 | 0.001556 |
| mp_map_replace.test | RUN | 0.266310 | 2.184704 | 1.045714 | 0.001251 | 0.001545 | 0.001153 |
| mp_map_erase.test | RUN | 0.188551 | 1.617438 | 0.854255 | 0.001350 | 0.001526 | 0.001171 |
| mp_map_update.test | RUN | 0.167141 | 1.051089 | 0.658827 | 0.001226 | 0.001568 | 0.001266 |
| mp_map_update_q.test | RUN | 0.168637 | 1.059526 | 0.655016 | 0.001268 | 0.001491 | 0.001219 |
| mp_map_keys.test | RUN | 0.161275 | 0.939559 | 0.632523 | 0.001266 | 0.001436 | 0.001120 |
| mp_is_map.test | RUN | 0.142507 | 0.573181 | 0.509530 | 0.001156 | 0.001325 | 0.001292 |
| mp_bind.test | RUN | 0.186959 | 1.722079 | 0.776933 | 0.001248 | 0.001322 | 0.001313 |
| mp_bind_q.test | RUN | 0.157636 | 1.054653 | 0.623114 | 0.001128 | 0.001520 | 0.001125 |
| mp_bind_front.test | RUN | 0.155557 | 1.162137 | 0.600616 | 0.001106 | 0.001487 | 0.001086 |
| mp_bind_back.test | RUN | 0.158676 | 1.145219 | 0.593613 | 0.001023 | 0.001257 | 0.001088 |
| mp_lambda.test | RUN | 0.382923 | 3.498328 | 1.640457 | 0.001221 | 0.001129 | 0.001152 |
| mpl.test | RUN | 0.324305 | 0.893960 | 1.279061 | 0.001141 | 0.001458 | 0.001438 |
| mpl_list.test | RUN | 0.174949 | 0.677516 | 0.580164 | 0.001171 | 0.001358 | 0.001290 |
| mpl_tuple.test | RUN | 0.174653 | 0.674667 | 0.591898 | 0.001053 | 0.001316 | 0.001195 |
| version.test | RUN | 0.089043 | 0.243259 | 0.301940 | 0.001362 | 0.001368 | 0.001629 |
| mp11_version.test | RUN | 0.108622 | 0.273249 | 0.353920 | 0.001102 | 0.001215 | 0.001131 |
| list_version.test | RUN | 0.092833 | 0.246681 | 0.307632 | 0.001170 | 0.001423 | 0.000976 |
| algorithm_version.test | RUN | 0.102666 | 0.262676 | 0.328633 | 0.001036 | 0.001316 | 0.001173 |
| integral_version.test | RUN | 0.086578 | 0.240480 | 0.293758 | 0.001309 | 0.001206 | 0.001130 |
| utility_version.test | RUN | 0.090743 | 0.244748 | 0.296681 | 0.001222 | 0.001422 | 0.001268 |
| function_version.test | RUN | 0.091151 | 0.248741 | 0.304243 | 0.001076 | 0.001266 | 0.001463 |
| map_version.test | RUN | 0.106949 | 0.259834 | 0.322280 | 0.001095 | 0.001222 | 0.001143 |
| set_version.test | RUN | 0.090934 | 0.247533 | 0.300684 | 0.001249 | 0.001516 | 0.001122 |
| bind_version.test | RUN | 0.098351 | 0.260866 | 0.329886 | 0.001214 | 0.001478 | 0.001330 |
| integer_sequence_version.test | RUN | 0.088155 | 0.237939 | 0.226497 | 0.001071 | 0.001241 | 0.000961 |
| tuple_version.test | RUN | 0.103222 | 0.255040 | 0.315404 | 0.000862 | 0.001522 | 0.000944 |
| mpl_version.test | RUN | 0.071219 | 0.199366 | 0.323811 | 0.000857 | 0.001063 | 0.000885 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.008× | 1.000×, 1.016× | 1.001× |
| clang | 1.089× | 1.089×, 1.088× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000739s | 0.000729s | 0.000735s | byte equality observed |
| bind_version.test | 10 | 0.000732s | 0.000713s | 0.000739s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000740s | 0.000737s | 0.000747s | byte equality observed |
| function_version.test | 10 | 0.000733s | 0.000731s | 0.000727s | byte equality observed |
| integer_sequence.test | 10 | 0.000735s | 0.000741s | 0.000727s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000736s | 0.000734s | 0.000721s | byte equality observed |
| integral.test | 10 | 0.000741s | 0.000743s | 0.000730s | byte equality observed |
| integral_version.test | 10 | 0.000734s | 0.000737s | 0.000727s | byte equality observed |
| list_version.test | 10 | 0.000739s | 0.000726s | 0.000733s | byte equality observed |
| map_version.test | 10 | 0.000731s | 0.000719s | 0.000738s | byte equality observed |
| mp11_version.test | 10 | 0.000729s | 0.000741s | 0.000764s | byte equality observed |
| mp_all.test | 10 | 0.000721s | 0.000749s | 0.000819s | byte equality observed |
| mp_all_2.test | 10 | 0.000731s | 0.000731s | 0.000785s | byte equality observed |
| mp_all_of.test | 10 | 0.000749s | 0.000739s | 0.000775s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000735s | 0.000746s | 0.000823s | byte equality observed |
| mp_and.test | 10 | 0.000718s | 0.000739s | 0.000816s | byte equality observed |
| mp_any.test | 10 | 0.000726s | 0.000721s | 0.000829s | byte equality observed |
| mp_any_2.test | 10 | 0.000739s | 0.000713s | 0.000825s | byte equality observed |
| mp_any_of.test | 10 | 0.000722s | 0.000740s | 0.000818s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000724s | 0.000737s | 0.000809s | byte equality observed |
| mp_append.test | 10 | 0.000737s | 0.000738s | 0.000807s | byte equality observed |
| mp_append_2.test | 10 | 0.000792s | 0.000728s | 0.000779s | byte equality observed |
| mp_append_3.test | 10 | 0.000370s | 0.000347s | 0.000784s | byte equality observed |
| mp_append_sf.test | 10 | 0.000793s | 0.000729s | 0.000769s | byte equality observed |
| mp_apply_q.test | 10 | 0.000786s | 0.000727s | 0.000775s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000816s | 0.000746s | 0.000785s | byte equality observed |
| mp_assign.test | 10 | 0.000807s | 0.000737s | 0.000807s | byte equality observed |
| mp_assign_2.test | 10 | 0.000366s | 0.000351s | 0.000783s | byte equality observed |
| mp_at.test | 10 | 0.000790s | 0.000724s | 0.000778s | byte equality observed |
| mp_at_2.test | 10 | 0.000362s | 0.000345s | 0.000763s | byte equality observed |
| mp_at_sf.test | 10 | 0.000792s | 0.000749s | 0.000776s | byte equality observed |
| mp_back.test | 10 | 0.000802s | 0.000795s | 0.000777s | byte equality observed |
| mp_back_2.test | 10 | 0.000368s | 0.000370s | 0.000781s | byte equality observed |
| mp_bind.test | 10 | 0.000789s | 0.000809s | 0.000794s | byte equality observed |
| mp_bind_back.test | 10 | 0.000785s | 0.000806s | 0.000778s | byte equality observed |
| mp_bind_front.test | 10 | 0.000781s | 0.000802s | 0.000788s | byte equality observed |
| mp_bind_q.test | 10 | 0.000811s | 0.000811s | 0.000789s | byte equality observed |
| mp_clear.test | 10 | 0.000800s | 0.000809s | 0.000810s | byte equality observed |
| mp_clear_2.test | 10 | 0.000364s | 0.000367s | 0.000784s | byte equality observed |
| mp_compose.test | 10 | 0.000806s | 0.000843s | 0.000793s | byte equality observed |
| mp_cond.test | 10 | 0.000792s | 0.000822s | 0.000783s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000818s | 0.000813s | 0.000774s | byte equality observed |
| mp_contains.test | 10 | 0.000827s | 0.000822s | 0.000785s | byte equality observed |
| mp_copy_if.test | 10 | 0.000798s | 0.000824s | 0.000793s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000804s | 0.000819s | 0.000795s | byte equality observed |
| mp_count.test | 10 | 0.000794s | 0.000808s | 0.000785s | byte equality observed |
| mp_count_if.test | 10 | 0.000804s | 0.000802s | 0.000789s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000814s | 0.000807s | 0.000789s | byte equality observed |
| mp_defer.test | 10 | 0.000787s | 0.000802s | 0.000797s | byte equality observed |
| mp_drop.test | 10 | 0.000799s | 0.000825s | 0.000789s | byte equality observed |
| mp_drop_2.test | 10 | 0.000370s | 0.000365s | 0.000763s | byte equality observed |
| mp_empty.test | 10 | 0.000801s | 0.000807s | 0.000798s | byte equality observed |
| mp_empty_2.test | 10 | 0.000360s | 0.000370s | 0.000745s | byte equality observed |
| mp_erase.test | 10 | 0.000807s | 0.000810s | 0.000778s | byte equality observed |
| mp_erase_2.test | 10 | 0.000373s | 0.000361s | 0.000763s | byte equality observed |
| mp_eval_if.test | 10 | 0.000806s | 0.000773s | 0.000813s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000786s | 0.000790s | 0.000770s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000787s | 0.000808s | 0.000811s | byte equality observed |
| mp_eval_or.test | 10 | 0.000795s | 0.000791s | 0.000785s | byte equality observed |
| mp_fill.test | 10 | 0.000794s | 0.000792s | 0.000784s | byte equality observed |
| mp_fill_2.test | 10 | 0.000371s | 0.000371s | 0.000784s | byte equality observed |
| mp_filter.test | 10 | 0.000774s | 0.000805s | 0.000775s | byte equality observed |
| mp_find.test | 10 | 0.000789s | 0.000814s | 0.000782s | byte equality observed |
| mp_find_if.test | 10 | 0.000792s | 0.000793s | 0.000817s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000800s | 0.000788s | 0.000805s | byte equality observed |
| mp_flatten.test | 10 | 0.000798s | 0.000809s | 0.000818s | byte equality observed |
| mp_fold.test | 10 | 0.000799s | 0.000813s | 0.000800s | byte equality observed |
| mp_fold_q.test | 10 | 0.000810s | 0.000821s | 0.000819s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000783s | 0.000826s | 0.000832s | byte equality observed |
| mp_for_each.test | 10 | 0.000781s | 0.000813s | 0.000795s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000787s | 0.000835s | 0.000798s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000804s | 0.000835s | 0.000793s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000805s | 0.000848s | 0.000796s | byte equality observed |
| mp_front.test | 10 | 0.000801s | 0.000808s | 0.000786s | byte equality observed |
| mp_front_2.test | 10 | 0.000365s | 0.000368s | 0.000766s | byte equality observed |
| mp_identity.test | 10 | 0.000792s | 0.000817s | 0.000775s | byte equality observed |
| mp_if.test | 10 | 0.000789s | 0.000801s | 0.000798s | byte equality observed |
| mp_if_sf.test | 10 | 0.000820s | 0.000786s | 0.000820s | byte equality observed |
| mp_inherit.test | 10 | 0.000811s | 0.000799s | 0.000820s | byte equality observed |
| mp_insert.test | 10 | 0.000810s | 0.000803s | 0.000791s | byte equality observed |
| mp_insert_2.test | 10 | 0.000361s | 0.000372s | 0.000791s | byte equality observed |
| mp_intersperse.test | 10 | 0.000788s | 0.000805s | 0.000763s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000795s | 0.000798s | 0.000784s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000769s | 0.000788s | 0.000798s | byte equality observed |
| mp_iota.test | 10 | 0.000798s | 0.000846s | 0.000811s | byte equality observed |
| mp_iota_2.test | 10 | 0.000788s | 0.000822s | 0.000817s | byte equality observed |
| mp_is_list.test | 10 | 0.000813s | 0.000853s | 0.000819s | byte equality observed |
| mp_is_map.test | 10 | 0.000819s | 0.000840s | 0.000793s | byte equality observed |
| mp_is_set.test | 10 | 0.000794s | 0.000807s | 0.000770s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000810s | 0.000790s | 0.000795s | byte equality observed |
| mp_iterate.test | 10 | 0.000783s | 0.000793s | 0.000783s | byte equality observed |
| mp_join.test | 10 | 0.000798s | 0.000797s | 0.000810s | byte equality observed |
| mp_lambda.test | 10 | 0.000817s | 0.000820s | 0.000808s | byte equality observed |
| mp_less.test | 10 | 0.000788s | 0.000794s | 0.000821s | byte equality observed |
| mp_list_c.test | 10 | 0.000797s | 0.000800s | 0.000810s | byte equality observed |
| mp_list_v.test | 10 | 0.000365s | 0.000367s | 0.000788s | byte equality observed |
| mp_map_contains.test | 10 | 0.000786s | 0.000788s | 0.000812s | byte equality observed |
| mp_map_erase.test | 10 | 0.000793s | 0.000808s | 0.000804s | byte equality observed |
| mp_map_find.test | 10 | 0.000798s | 0.000783s | 0.000819s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000806s | 0.000799s | 0.000808s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000794s | 0.000787s | 0.000829s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000785s | 0.000793s | 0.000815s | byte equality observed |
| mp_map_insert.test | 10 | 0.000804s | 0.000816s | 0.000814s | byte equality observed |
| mp_map_keys.test | 10 | 0.000786s | 0.000819s | 0.000812s | byte equality observed |
| mp_map_replace.test | 10 | 0.000828s | 0.000812s | 0.000824s | byte equality observed |
| mp_map_update.test | 10 | 0.000802s | 0.000847s | 0.000819s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000834s | 0.000817s | 0.000801s | byte equality observed |
| mp_max.test | 10 | 0.000823s | 0.000794s | 0.000816s | byte equality observed |
| mp_max_element.test | 10 | 0.000808s | 0.000800s | 0.000787s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000366s | 0.000378s | 0.000795s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000794s | 0.000819s | 0.000762s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000372s | 0.000367s | 0.000771s | byte equality observed |
| mp_min.test | 10 | 0.000778s | 0.000818s | 0.000780s | byte equality observed |
| mp_min_element.test | 10 | 0.000789s | 0.000817s | 0.000805s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000369s | 0.000369s | 0.000769s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000790s | 0.000786s | 0.000776s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000367s | 0.000367s | 0.000765s | byte equality observed |
| mp_none_of.test | 10 | 0.000791s | 0.000802s | 0.000775s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000803s | 0.000793s | 0.000788s | byte equality observed |
| mp_not_fn.test | 10 | 0.000803s | 0.000831s | 0.000814s | byte equality observed |
| mp_nth_element.test | 10 | 0.000788s | 0.000835s | 0.000827s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000811s | 0.000839s | 0.000797s | byte equality observed |
| mp_or.test | 10 | 0.000810s | 0.000824s | 0.000781s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000791s | 0.000788s | 0.000801s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000785s | 0.000810s | 0.000808s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000817s | 0.000822s | 0.000824s | byte equality observed |
| mp_partition.test | 10 | 0.000785s | 0.000801s | 0.000823s | byte equality observed |
| mp_partition_q.test | 10 | 0.000802s | 0.000817s | 0.000790s | byte equality observed |
| mp_plus.test | 10 | 0.000817s | 0.000795s | 0.000781s | byte equality observed |
| mp_pop_back.test | 10 | 0.000807s | 0.000812s | 0.000792s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000365s | 0.000369s | 0.000769s | byte equality observed |
| mp_pop_front.test | 10 | 0.000800s | 0.000806s | 0.000780s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000371s | 0.000357s | 0.000806s | byte equality observed |
| mp_power_set.test | 10 | 0.000791s | 0.000803s | 0.000787s | byte equality observed |
| mp_product.test | 10 | 0.000780s | 0.000803s | 0.000797s | byte equality observed |
| mp_push_back.test | 10 | 0.000781s | 0.000798s | 0.000793s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000362s | 0.000370s | 0.000771s | byte equality observed |
| mp_push_front.test | 10 | 0.000796s | 0.000795s | 0.000797s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000371s | 0.000371s | 0.000768s | byte equality observed |
| mp_quote.test | 10 | 0.000780s | 0.000805s | 0.000786s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000772s | 0.000823s | 0.000804s | byte equality observed |
| mp_remove.test | 10 | 0.000793s | 0.000847s | 0.000832s | byte equality observed |
| mp_remove_if.test | 10 | 0.000818s | 0.000839s | 0.000845s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000812s | 0.000814s | 0.000824s | byte equality observed |
| mp_rename.test | 10 | 0.000813s | 0.000810s | 0.000832s | byte equality observed |
| mp_rename_2.test | 10 | 0.000369s | 0.000371s | 0.000793s | byte equality observed |
| mp_rename_v.test | 10 | 0.000359s | 0.000363s | 0.000776s | byte equality observed |
| mp_repeat.test | 10 | 0.000796s | 0.000807s | 0.000801s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000368s | 0.000364s | 0.000775s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000791s | 0.000786s | 0.000786s | byte equality observed |
| mp_replace.test | 10 | 0.000792s | 0.000829s | 0.000791s | byte equality observed |
| mp_replace_at.test | 10 | 0.000791s | 0.000842s | 0.000801s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000827s | 0.000781s | 0.000784s | byte equality observed |
| mp_replace_front.test | 10 | 0.000783s | 0.000807s | 0.000765s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000373s | 0.000366s | 0.000751s | byte equality observed |
| mp_replace_if.test | 10 | 0.000814s | 0.000803s | 0.000796s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000816s | 0.000823s | 0.000759s | byte equality observed |
| mp_replace_second.test | 10 | 0.000791s | 0.000779s | 0.000771s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000367s | 0.000369s | 0.000782s | byte equality observed |
| mp_replace_third.test | 10 | 0.000785s | 0.000797s | 0.000774s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000368s | 0.000365s | 0.000756s | byte equality observed |
| mp_reverse.test | 10 | 0.000793s | 0.000801s | 0.000785s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000815s | 0.000828s | 0.000807s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000808s | 0.000811s | 0.000788s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000796s | 0.000834s | 0.000764s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000780s | 0.000843s | 0.000829s | byte equality observed |
| mp_same.test | 10 | 0.000788s | 0.000823s | 0.000776s | byte equality observed |
| mp_second.test | 10 | 0.000791s | 0.000797s | 0.000784s | byte equality observed |
| mp_second_2.test | 10 | 0.000368s | 0.000356s | 0.000753s | byte equality observed |
| mp_set_contains.test | 10 | 0.000819s | 0.000802s | 0.000771s | byte equality observed |
| mp_set_difference.test | 10 | 0.000809s | 0.000814s | 0.000771s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000792s | 0.000800s | 0.000786s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000789s | 0.000787s | 0.000806s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000796s | 0.000779s | 0.000800s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000808s | 0.000809s | 0.000809s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000788s | 0.000831s | 0.000812s | byte equality observed |
| mp_set_union.test | 10 | 0.000797s | 0.000821s | 0.000815s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000785s | 0.000803s | 0.000792s | byte equality observed |
| mp_similar.test | 10 | 0.000795s | 0.000793s | 0.000798s | byte equality observed |
| mp_size.test | 10 | 0.000806s | 0.000808s | 0.000800s | byte equality observed |
| mp_size_2.test | 10 | 0.000367s | 0.000378s | 0.000760s | byte equality observed |
| mp_slice.test | 10 | 0.000819s | 0.000802s | 0.000782s | byte equality observed |
| mp_slice_2.test | 10 | 0.000366s | 0.000372s | 0.000771s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000785s | 0.000812s | 0.000816s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000800s | 0.000822s | 0.000831s | byte equality observed |
| mp_sort.test | 10 | 0.000796s | 0.000846s | 0.000796s | byte equality observed |
| mp_sort_q.test | 10 | 0.000789s | 0.000819s | 0.000793s | byte equality observed |
| mp_split.test | 10 | 0.000795s | 0.000821s | 0.000802s | byte equality observed |
| mp_starts_with.test | 10 | 0.000780s | 0.000815s | 0.000797s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000814s | 0.000809s | 0.000833s | byte equality observed |
| mp_take.test | 10 | 0.000815s | 0.000834s | 0.000815s | byte equality observed |
| mp_take_2.test | 10 | 0.000359s | 0.000366s | 0.000777s | byte equality observed |
| mp_third.test | 10 | 0.000786s | 0.000785s | 0.000764s | byte equality observed |
| mp_third_2.test | 10 | 0.000369s | 0.000367s | 0.000752s | byte equality observed |
| mp_transform.test | 10 | 0.000810s | 0.000808s | 0.000782s | byte equality observed |
| mp_transform_2.test | 10 | 0.000779s | 0.000786s | 0.000790s | byte equality observed |
| mp_transform_front.test | 10 | 0.000779s | 0.000817s | 0.000797s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000368s | 0.000365s | 0.000774s | byte equality observed |
| mp_transform_if.test | 10 | 0.000794s | 0.000801s | 0.000779s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000788s | 0.000818s | 0.000809s | byte equality observed |
| mp_transform_q.test | 10 | 0.000822s | 0.000803s | 0.000807s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000824s | 0.000799s | 0.000823s | byte equality observed |
| mp_transform_second.test | 10 | 0.000792s | 0.000793s | 0.000835s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000368s | 0.000367s | 0.000766s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000799s | 0.000791s | 0.000787s | byte equality observed |
| mp_transform_third.test | 10 | 0.000803s | 0.000787s | 0.000787s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000364s | 0.000367s | 0.000776s | byte equality observed |
| mp_unique.test | 10 | 0.000788s | 0.000793s | 0.000807s | byte equality observed |
| mp_unique_if.test | 10 | 0.000808s | 0.000781s | 0.000808s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000825s | 0.000798s | 0.000792s | byte equality observed |
| mp_valid.test | 10 | 0.000811s | 0.000782s | 0.000819s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000800s | 0.000793s | 0.000815s | byte equality observed |
| mp_value.test | 10 | 0.000366s | 0.000374s | 0.000797s | byte equality observed |
| mp_with_index.test | 10 | 0.001121s | 0.001077s | 0.001004s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000364s | 0.000364s | 0.000773s | byte equality observed |
| mpl.test | 10 | 0.000796s | 0.000801s | 0.000784s | byte equality observed |
| mpl_list.test | 10 | 0.000799s | 0.000811s | 0.000776s | byte equality observed |
| mpl_tuple.test | 10 | 0.000814s | 0.000791s | 0.000802s | byte equality observed |
| mpl_version.test | 10 | 0.000802s | 0.000791s | 0.000789s | byte equality observed |
| set_version.test | 10 | 0.000804s | 0.000777s | 0.000782s | byte equality observed |
| tuple_apply.test | 10 | 0.000830s | 0.000791s | 0.000804s | byte equality observed |
| tuple_for_each.test | 10 | 0.000829s | 0.000782s | 0.000792s | byte equality observed |
| tuple_transform.test | 10 | 0.000805s | 0.000780s | 0.000792s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000791s | 0.000776s | 0.000802s | byte equality observed |
| tuple_version.test | 10 | 0.000783s | 0.000780s | 0.000792s | byte equality observed |
| utility_version.test | 10 | 0.000800s | 0.000801s | 0.000842s | byte equality observed |
| version.test | 10 | 0.000804s | 0.000790s | 0.000832s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
