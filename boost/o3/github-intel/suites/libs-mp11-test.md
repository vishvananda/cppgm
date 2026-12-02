# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029488 | 0.056792 | 0.089695 | — | — | — |
| complex_h.test | COMPILE | 0.120637 | 0.261519 | 0.333641 | — | — | — |
| mp_size.test | RUN | 0.145786 | 0.853022 | 0.472246 | 0.001312 | 0.001340 | 0.001118 |
| mp_size_2.test | RUN | 0.012556 | 0.029990 | 0.042395 | 0.000492 | 0.000501 | 0.001077 |
| mp_empty.test | RUN | 0.135468 | 0.513394 | 0.442162 | 0.001182 | 0.001448 | 0.001130 |
| mp_empty_2.test | RUN | 0.012650 | 0.030241 | 0.040000 | 0.000492 | 0.000535 | 0.001088 |
| mp_assign.test | RUN | 0.159628 | 1.129592 | 0.578128 | 0.001211 | 0.001326 | 0.001122 |
| mp_assign_2.test | RUN | 0.012697 | 0.030139 | 0.040962 | 0.000473 | 0.000523 | 0.001020 |
| mp_clear.test | RUN | 0.134290 | 0.470941 | 0.430487 | 0.001155 | 0.001266 | 0.001152 |
| mp_clear_2.test | RUN | 0.011610 | 0.029810 | 0.040973 | 0.000511 | 0.000511 | 0.001064 |
| mp_front.test | RUN | 0.141837 | 0.761559 | 0.503515 | 0.001169 | 0.001319 | 0.001112 |
| mp_front_2.test | RUN | 0.013558 | 0.028019 | 0.042088 | 0.000434 | 0.000430 | 0.001233 |
| mp_pop_front.test | RUN | 0.143015 | 0.797578 | 0.497984 | 0.001051 | 0.001212 | 0.001205 |
| mp_pop_front_2.test | RUN | 0.012589 | 0.029164 | 0.043075 | 0.000509 | 0.000535 | 0.001112 |
| mp_second.test | RUN | 0.129846 | 0.507617 | 0.479478 | 0.001245 | 0.001171 | 0.001124 |
| mp_second_2.test | RUN | 0.012610 | 0.029721 | 0.042531 | 0.000477 | 0.000501 | 0.001133 |
| mp_third.test | RUN | 0.136587 | 0.466204 | 0.453145 | 0.001284 | 0.001360 | 0.001091 |
| mp_third_2.test | RUN | 0.012629 | 0.030073 | 0.041379 | 0.000518 | 0.000481 | 0.001137 |
| mp_push_front.test | RUN | 0.187176 | 1.704228 | 0.842408 | 0.001332 | 0.001408 | 0.001118 |
| mp_push_front_2.test | RUN | 0.013386 | 0.028655 | 0.041042 | 0.000460 | 0.000506 | 0.001148 |
| mp_push_back.test | RUN | 0.182594 | 1.692257 | 0.821277 | 0.001170 | 0.001225 | 0.001218 |
| mp_push_back_2.test | RUN | 0.012701 | 0.030994 | 0.043122 | 0.000553 | 0.000474 | 0.001094 |
| mp_rename.test | RUN | 0.170091 | 1.572144 | 0.721712 | 0.000896 | 0.001391 | 0.001148 |
| mp_rename_2.test | RUN | 0.012428 | 0.030188 | 0.042823 | 0.000458 | 0.000533 | 0.001095 |
| mp_append.test | RUN | 0.178783 | 1.772836 | 0.776299 | 0.001312 | 0.001403 | 0.001123 |
| mp_append_2.test | RUN | 0.413316 | 4.036221 | 1.075440 | 0.001461 | 0.001297 | 0.001183 |
| mp_append_3.test | RUN | 0.012665 | 0.028820 | 0.042465 | 0.000553 | 0.000500 | 0.001060 |
| mp_append_sf.test | RUN | 0.130693 | 0.420952 | 0.427662 | 0.001414 | 0.001179 | 0.001262 |
| mp_replace_front.test | RUN | 0.164369 | 1.259796 | 0.615479 | 0.001157 | 0.001374 | 0.001126 |
| mp_replace_front_2.test | RUN | 0.013404 | 0.026124 | 0.041669 | 0.000427 | 0.000470 | 0.001081 |
| mp_replace_second.test | RUN | 0.158597 | 0.807708 | 0.587309 | 0.001308 | 0.001316 | 0.001305 |
| mp_replace_second_2.test | RUN | 0.012712 | 0.029121 | 0.040695 | 0.000425 | 0.000590 | 0.001032 |
| mp_replace_third.test | RUN | 0.149426 | 0.668905 | 0.528804 | 0.001197 | 0.001265 | 0.001125 |
| mp_replace_third_2.test | RUN | 0.012396 | 0.029977 | 0.041832 | 0.000479 | 0.000434 | 0.001231 |
| mp_apply_q.test | RUN | 0.168461 | 1.561441 | 0.709509 | 0.001194 | 0.001271 | 0.001170 |
| mp_apply_q_sf.test | RUN | 0.134269 | 0.439146 | 0.426462 | 0.001173 | 0.001255 | 0.001194 |
| mp_is_list.test | RUN | 0.133618 | 0.526645 | 0.443341 | 0.001170 | 0.001361 | 0.001156 |
| mp_list_c.test | RUN | 0.142755 | 0.635437 | 0.491392 | 0.001190 | 0.001323 | 0.001158 |
| mp_transform_front.test | RUN | 0.159900 | 1.266223 | 0.625525 | 0.001084 | 0.001285 | 0.001109 |
| mp_transform_front_2.test | RUN | 0.012890 | 0.030047 | 0.043420 | 0.000417 | 0.000531 | 0.001162 |
| mp_transform_second.test | RUN | 0.154827 | 1.079779 | 0.582599 | 0.001151 | 0.001059 | 0.001231 |
| mp_transform_second_2.test | RUN | 0.012818 | 0.029602 | 0.042069 | 0.000425 | 0.000482 | 0.001043 |
| mp_transform_third.test | RUN | 0.143019 | 0.815138 | 0.501961 | 0.001166 | 0.001273 | 0.001064 |
| mp_transform_third_2.test | RUN | 0.012621 | 0.030039 | 0.043251 | 0.000406 | 0.000505 | 0.001223 |
| mp_list_v.test | RUN | 0.011676 | 0.029960 | 0.041570 | 0.000480 | 0.000490 | 0.001150 |
| mp_rename_v.test | RUN | 0.013865 | 0.029997 | 0.043916 | 0.000486 | 0.000566 | 0.001056 |
| mp_is_value_list.test | RUN | 0.129648 | 0.321688 | 0.420600 | 0.001216 | 0.001315 | 0.001244 |
| mp_transform.test | RUN | 0.334301 | 2.711446 | 1.348777 | 0.001264 | 0.001309 | 0.001183 |
| mp_transform_2.test | RUN | 0.121473 | 0.286003 | 0.385458 | 0.001109 | 0.001375 | 0.001179 |
| mp_transform_q.test | RUN | 0.323547 | 2.562257 | 1.288133 | 0.001278 | 0.001469 | 0.001103 |
| mp_transform_q_2.test | RUN | 0.332663 | 0.809608 | 1.653169 | 0.001127 | 0.001137 | 0.001126 |
| mp_transform_sf.test | RUN | 0.139529 | 0.446548 | 0.455391 | 0.001151 | 0.001047 | 0.001294 |
| mp_transform_if.test | RUN | 0.177659 | 1.249564 | 0.675732 | 0.001350 | 0.001242 | 0.001147 |
| mp_transform_if_q.test | RUN | 0.174786 | 1.246857 | 0.696902 | 0.001212 | 0.001312 | 0.001112 |
| mp_filter.test | RUN | 0.152909 | 0.749215 | 0.509309 | 0.001109 | 0.001281 | 0.001154 |
| mp_fill.test | RUN | 0.145487 | 0.563470 | 0.495156 | 0.001345 | 0.001309 | 0.001300 |
| mp_fill_2.test | RUN | 0.021840 | 0.047054 | 0.066299 | 0.000503 | 0.000582 | 0.001052 |
| mp_count.test | RUN | 0.279329 | 1.378586 | 0.765377 | 0.001157 | 0.001269 | 0.001143 |
| mp_count_if.test | RUN | 0.285963 | 1.388127 | 0.845027 | 0.001155 | 0.001259 | 0.001229 |
| mp_count_if_q.test | RUN | 0.150154 | 0.904573 | 0.483887 | 0.001284 | 0.001323 | 0.001137 |
| mp_contains.test | RUN | 0.139881 | 0.540929 | 0.448292 | 0.001475 | 0.001223 | 0.001104 |
| mp_starts_with.test | RUN | 0.144461 | 0.537072 | 0.478764 | 0.001362 | 0.001357 | 0.001258 |
| mp_starts_with_sf.test | RUN | 0.141783 | 0.448583 | 0.456259 | 0.001325 | 0.001366 | 0.001210 |
| mp_repeat.test | RUN | 0.214677 | 2.281680 | 0.880460 | 0.001157 | 0.001264 | 0.001117 |
| mp_repeat_2.test | RUN | 0.022073 | 0.047806 | 0.070013 | 0.000501 | 0.000516 | 0.001156 |
| mp_repeat_3.test | RUN | 0.190062 | 0.282891 | 0.442968 | 0.001250 | 0.001389 | 0.001117 |
| mp_product.test | RUN | 0.168155 | 1.362216 | 0.661070 | 0.001188 | 0.001310 | 0.001041 |
| mp_drop.test | RUN | 0.181505 | 1.720560 | 0.749635 | 0.001108 | 0.001234 | 0.001150 |
| mp_drop_2.test | RUN | 0.021092 | 0.047184 | 0.069069 | 0.000498 | 0.000527 | 0.001152 |
| mp_iota.test | RUN | 0.169263 | 1.434883 | 0.660924 | 0.001334 | 0.001365 | 0.001258 |
| mp_iota_2.test | RUN | 0.185720 | 1.744500 | 0.761141 | 0.001185 | 0.001350 | 0.001122 |
| mp_at.test | RUN | 0.152321 | 0.744209 | 0.511893 | 0.001233 | 0.001315 | 0.001218 |
| mp_at_2.test | RUN | 0.021602 | 0.045119 | 0.070311 | 0.000426 | 0.000543 | 0.001166 |
| mp_at_sf.test | RUN | 0.141989 | 0.453158 | 0.448964 | 0.001282 | 0.001235 | 0.001174 |
| mp_take.test | RUN | 0.246809 | 2.232082 | 0.899200 | 0.001235 | 0.001224 | 0.001287 |
| mp_take_2.test | RUN | 0.022321 | 0.046975 | 0.069997 | 0.000549 | 0.000515 | 0.001107 |
| mp_slice.test | RUN | 0.290767 | 2.285779 | 1.139749 | 0.001413 | 0.001343 | 0.001344 |
| mp_slice_2.test | RUN | 0.021866 | 0.046514 | 0.068038 | 0.000604 | 0.000492 | 0.001172 |
| mp_replace.test | RUN | 0.174312 | 1.156520 | 0.730085 | 0.001159 | 0.001349 | 0.001268 |
| mp_replace_if.test | RUN | 0.175841 | 1.016114 | 0.673831 | 0.001376 | 0.001235 | 0.001148 |
| mp_replace_if_q.test | RUN | 0.172091 | 1.012477 | 0.669436 | 0.001163 | 0.001376 | 0.001309 |
| mp_copy_if.test | RUN | 0.176756 | 1.425124 | 0.639988 | 0.001294 | 0.001201 | 0.001189 |
| mp_copy_if_q.test | RUN | 0.175797 | 1.433482 | 0.642424 | 0.001186 | 0.001405 | 0.001115 |
| mp_remove.test | RUN | 0.174587 | 0.952198 | 0.661343 | 0.001393 | 0.001335 | 0.001204 |
| mp_remove_if.test | RUN | 0.180115 | 1.499547 | 0.687651 | 0.001171 | 0.001321 | 0.001200 |
| mp_remove_if_q.test | RUN | 0.179387 | 1.508873 | 0.683177 | 0.001277 | 0.001388 | 0.001174 |
| mp_partition.test | RUN | 0.176232 | 1.410023 | 0.737546 | 0.001167 | 0.001190 | 0.001193 |
| mp_partition_q.test | RUN | 0.178648 | 1.419595 | 0.740661 | 0.001299 | 0.001447 | 0.001205 |
| mp_sort.test | RUN | 0.166674 | 1.010775 | 0.643472 | 0.001154 | 0.001382 | 0.001221 |
| mp_sort_q.test | RUN | 0.170597 | 1.003735 | 0.633463 | 0.001308 | 0.001169 | 0.001276 |
| mp_find.test | RUN | 0.158731 | 1.088227 | 0.543672 | 0.001249 | 0.001306 | 0.001408 |
| mp_find_if.test | RUN | 0.154613 | 0.997520 | 0.524998 | 0.001368 | 0.001266 | 0.001159 |
| mp_find_if_q.test | RUN | 0.169958 | 1.108497 | 0.645892 | 0.001284 | 0.001442 | 0.001199 |
| mp_reverse.test | RUN | 0.339465 | 3.000356 | 1.277664 | 0.001113 | 0.001418 | 0.001204 |
| mp_fold.test | RUN | 0.620986 | 2.335545 | 3.205680 | 0.001553 | 0.001325 | 0.001192 |
| mp_fold_q.test | RUN | 0.156600 | 0.997775 | 0.610054 | 0.001379 | 0.001233 | 0.001173 |
| mp_fold_q_sf.test | RUN | 0.137595 | 0.457194 | 0.476034 | 0.001114 | 0.001562 | 0.001255 |
| mp_reverse_fold.test | RUN | 0.290852 | 2.234805 | 0.895879 | 0.001216 | 0.001394 | 0.001220 |
| mp_reverse_fold_q.test | RUN | 0.164955 | 1.208362 | 0.654081 | 0.001162 | 0.001312 | 0.001175 |
| mp_unique.test | RUN | 0.164539 | 1.106735 | 0.639326 | 0.001081 | 0.001349 | 0.001196 |
| mp_unique_if.test | RUN | 0.299430 | 2.328112 | 1.024500 | 0.001359 | 0.001378 | 0.001256 |
| mp_unique_if_q.test | RUN | 0.264792 | 2.287641 | 0.816593 | 0.001229 | 0.001363 | 0.001252 |
| mp_all_of.test | RUN | 0.397781 | 1.239386 | 1.056885 | 0.001285 | 0.001431 | 0.001144 |
| mp_all_of_q.test | RUN | 0.141173 | 0.536870 | 0.459191 | 0.001369 | 0.001427 | 0.001151 |
| mp_any_of.test | RUN | 0.396339 | 1.274092 | 1.052934 | 0.001251 | 0.001355 | 0.001238 |
| mp_any_of_q.test | RUN | 0.142057 | 0.540892 | 0.451304 | 0.001423 | 0.001412 | 0.001268 |
| mp_none_of.test | RUN | 0.397291 | 1.273277 | 1.054372 | 0.001164 | 0.001437 | 0.001119 |
| mp_none_of_q.test | RUN | 0.140183 | 0.536724 | 0.456234 | 0.001164 | 0.001263 | 0.001254 |
| mp_replace_at.test | RUN | 0.173127 | 1.108344 | 0.714256 | 0.001204 | 0.001197 | 0.001236 |
| mp_replace_at_c.test | RUN | 0.179020 | 1.108386 | 0.715044 | 0.001283 | 0.001281 | 0.001314 |
| mp_for_each.test | RUN | 0.163200 | 0.716501 | 0.701092 | 0.001157 | 0.001326 | 0.000985 |
| mp_insert.test | RUN | 0.276424 | 2.264416 | 1.060427 | 0.001209 | 0.001237 | 0.001236 |
| mp_insert_2.test | RUN | 0.022200 | 0.046764 | 0.070035 | 0.000579 | 0.000494 | 0.001191 |
| mp_erase.test | RUN | 0.307362 | 2.418891 | 1.227444 | 0.001283 | 0.001313 | 0.001092 |
| mp_erase_2.test | RUN | 0.022523 | 0.044690 | 0.066569 | 0.000551 | 0.000545 | 0.001210 |
| mp_with_index.test | RUN | 0.396573 | 4.813255 | 2.596054 | 0.001916 | 0.001690 | 0.001490 |
| mp_with_index_cx.test | RUN | 0.003090 | 0.014520 | 0.020986 | 0.000487 | 0.000559 | 0.001115 |
| mp_from_sequence.test | RUN | 0.172567 | 1.246165 | 0.678371 | 0.001143 | 0.001322 | 0.001122 |
| mp_from_sequence_2.test | RUN | 0.184564 | 1.469845 | 0.741289 | 0.001221 | 0.001357 | 0.001186 |
| mp_from_sequence_3.test | RUN | 0.152008 | 0.638822 | 0.521622 | 0.001242 | 0.001326 | 0.001049 |
| mp_min_element.test | RUN | 0.150139 | 0.583081 | 0.475083 | 0.001305 | 0.001357 | 0.001128 |
| mp_min_element_2.test | RUN | 0.021842 | 0.046583 | 0.071812 | 0.000483 | 0.000487 | 0.001144 |
| mp_min_element_q.test | RUN | 0.148260 | 0.581453 | 0.478903 | 0.001285 | 0.001358 | 0.001189 |
| mp_min_element_q_2.test | RUN | 0.021699 | 0.046628 | 0.072239 | 0.000485 | 0.000575 | 0.001225 |
| mp_max_element.test | RUN | 0.150717 | 0.583481 | 0.472184 | 0.001380 | 0.001264 | 0.001200 |
| mp_max_element_2.test | RUN | 0.023005 | 0.045260 | 0.072439 | 0.000505 | 0.000419 | 0.001297 |
| mp_max_element_q.test | RUN | 0.147163 | 0.589033 | 0.475179 | 0.001341 | 0.001295 | 0.001280 |
| mp_max_element_q_2.test | RUN | 0.023200 | 0.044868 | 0.066913 | 0.000468 | 0.000541 | 0.001163 |
| mp_nth_element.test | RUN | 0.162597 | 0.833809 | 0.592468 | 0.001159 | 0.001275 | 0.001120 |
| mp_nth_element_q.test | RUN | 0.161247 | 0.819875 | 0.590380 | 0.001392 | 0.001376 | 0.001045 |
| mp_back.test | RUN | 0.162431 | 0.681842 | 0.550542 | 0.001278 | 0.001512 | 0.000995 |
| mp_back_2.test | RUN | 0.022148 | 0.047175 | 0.071619 | 0.000569 | 0.000534 | 0.000908 |
| mp_pop_back.test | RUN | 0.471089 | 4.630971 | 1.207564 | 0.001227 | 0.001310 | 0.001201 |
| mp_pop_back_2.test | RUN | 0.022124 | 0.045827 | 0.069070 | 0.000539 | 0.000453 | 0.001185 |
| mp_flatten.test | RUN | 0.190752 | 1.614488 | 0.795944 | 0.001305 | 0.001368 | 0.001215 |
| mp_rotate_left.test | RUN | 0.186390 | 1.752589 | 0.784673 | 0.001108 | 0.001320 | 0.001215 |
| mp_rotate_right.test | RUN | 0.191256 | 1.739322 | 0.796433 | 0.001328 | 0.001156 | 0.001177 |
| mp_power_set.test | RUN | 0.190847 | 1.660894 | 0.802916 | 0.001330 | 0.001359 | 0.001115 |
| mp_partial_sum.test | RUN | 0.255931 | 2.241392 | 0.908117 | 0.001372 | 0.001233 | 0.001140 |
| mp_iterate.test | RUN | 0.167248 | 0.656374 | 0.627269 | 0.001493 | 0.001362 | 0.001171 |
| mp_pairwise_fold.test | RUN | 0.189605 | 1.528595 | 0.814755 | 0.001218 | 0.001019 | 0.001178 |
| mp_pairwise_fold_q.test | RUN | 0.145663 | 0.436100 | 0.460556 | 0.001292 | 0.001271 | 0.001259 |
| mp_sliding_fold.test | RUN | 0.368734 | 2.943769 | 1.523184 | 0.001352 | 0.001395 | 0.001233 |
| mp_sliding_fold_q.test | RUN | 0.367363 | 2.967138 | 1.518131 | 0.001243 | 0.001274 | 0.001168 |
| mp_intersperse.test | RUN | 0.173880 | 1.095829 | 0.695423 | 0.001256 | 0.001342 | 0.001081 |
| mp_split.test | RUN | 0.256773 | 2.114030 | 0.974215 | 0.001274 | 0.001299 | 0.001097 |
| mp_join.test | RUN | 0.201734 | 1.782954 | 0.860752 | 0.001348 | 0.001272 | 0.001145 |
| integral.test | RUN | 0.147790 | 0.783791 | 0.518574 | 0.001191 | 0.001202 | 0.001202 |
| mp_value.test | RUN | 0.010145 | 0.024585 | 0.035282 | 0.000537 | 0.000506 | 0.001060 |
| mp_identity.test | RUN | 0.143744 | 0.704885 | 0.506437 | 0.001162 | 0.001324 | 0.001114 |
| mp_inherit.test | RUN | 0.138232 | 0.502682 | 0.469896 | 0.001288 | 0.001276 | 0.001349 |
| mp_if.test | RUN | 0.139071 | 0.571557 | 0.464257 | 0.001286 | 0.001310 | 0.001130 |
| mp_if_sf.test | RUN | 0.133328 | 0.426366 | 0.412707 | 0.001204 | 0.001147 | 0.001052 |
| mp_eval_if.test | RUN | 0.144809 | 0.618899 | 0.483234 | 0.001184 | 0.001314 | 0.001212 |
| mp_eval_if_sf.test | RUN | 0.134896 | 0.437855 | 0.434228 | 0.001202 | 0.001292 | 0.001178 |
| mp_valid.test | RUN | 0.139345 | 0.442151 | 0.426428 | 0.001297 | 0.001258 | 0.001130 |
| mp_defer.test | RUN | 0.147943 | 0.749882 | 0.511478 | 0.001238 | 0.001284 | 0.001160 |
| mp_quote.test | RUN | 0.152091 | 0.767092 | 0.547535 | 0.001209 | 0.001267 | 0.001205 |
| mp_invoke_q.test | RUN | 0.162672 | 1.002873 | 0.604403 | 0.001253 | 0.001413 | 0.001118 |
| mp_invoke_q_sf.test | RUN | 0.131987 | 0.440100 | 0.419015 | 0.001327 | 0.001389 | 0.001091 |
| mp_quote_trait.test | RUN | 0.144563 | 0.838885 | 0.505840 | 0.001160 | 0.001167 | 0.001129 |
| mp_cond.test | RUN | 0.138122 | 0.504834 | 0.446223 | 0.001318 | 0.001277 | 0.001082 |
| mp_cond_sf.test | RUN | 0.132884 | 0.434956 | 0.415011 | 0.001251 | 0.001125 | 0.001176 |
| mp_not_fn.test | RUN | 0.134219 | 0.433126 | 0.412696 | 0.001160 | 0.001359 | 0.001143 |
| mp_eval_if_not.test | RUN | 0.142907 | 0.622935 | 0.468919 | 0.001229 | 0.001206 | 0.001154 |
| mp_eval_or.test | RUN | 0.135212 | 0.330045 | 0.432002 | 0.001209 | 0.001304 | 0.001212 |
| mp_compose.test | RUN | 0.156448 | 1.031261 | 0.573655 | 0.001179 | 0.001156 | 0.001111 |
| mp_valid_and_true.test | RUN | 0.134646 | 0.522929 | 0.436825 | 0.001210 | 0.001279 | 0.001082 |
| mp_compose_sf.test | COMPILE | 0.032020 | 0.058795 | 0.099495 | — | — | — |
| integer_sequence.test | RUN | 0.168834 | 1.017852 | 0.647069 | 0.001218 | 0.001274 | 0.000949 |
| tuple_for_each.test | RUN | 0.138295 | 0.364826 | 0.445085 | 0.001245 | 0.001175 | 0.001130 |
| tuple_for_each_cx.test | COMPILE | 0.025069 | 0.051509 | 0.075007 | — | — | — |
| tuple_apply.test | RUN | 0.139511 | 0.365126 | 0.464068 | 0.001167 | 0.001272 | 0.001057 |
| tuple_apply_cx.test | COMPILE | 0.037824 | 0.073367 | 0.105318 | — | — | — |
| construct_from_tuple.test | RUN | 0.138784 | 0.397032 | 0.444474 | 0.001243 | 0.001223 | 0.001133 |
| construct_from_tuple_cx.test | COMPILE | 0.038761 | 0.072735 | 0.105103 | — | — | — |
| tuple_transform.test | RUN | 0.220225 | 0.804250 | 0.882423 | 0.001225 | 0.001248 | 0.001064 |
| tuple_transform_2.test | RUN | 0.195517 | 0.574564 | 0.799935 | 0.001130 | 0.001363 | 0.001112 |
| tuple_transform_cx.test | COMPILE | 0.031922 | 0.071876 | 0.099139 | — | — | — |
| mp_set_contains.test | RUN | 0.142071 | 0.530233 | 0.458758 | 0.001187 | 0.001393 | 0.001165 |
| mp_set_push_back.test | RUN | 0.188456 | 1.671948 | 0.793907 | 0.001232 | 0.001276 | 0.001029 |
| mp_set_push_front.test | RUN | 0.243896 | 2.005151 | 0.911720 | 0.001248 | 0.001324 | 0.001109 |
| mp_is_set.test | RUN | 0.142100 | 0.534372 | 0.469192 | 0.001293 | 0.001254 | 0.001062 |
| mp_set_union.test | RUN | 0.181809 | 1.407757 | 0.755886 | 0.001335 | 0.001434 | 0.001001 |
| mp_set_union_sf.test | RUN | 0.134521 | 0.423759 | 0.420397 | 0.001268 | 0.001196 | 0.000984 |
| mp_set_difference.test | RUN | 0.168768 | 1.101922 | 0.637140 | 0.001289 | 0.001242 | 0.001270 |
| mp_set_difference_sf.test | RUN | 0.132121 | 0.418006 | 0.410015 | 0.001158 | 0.001380 | 0.001129 |
| mp_set_intersection.test | RUN | 0.169027 | 1.081139 | 0.622214 | 0.001214 | 0.001310 | 0.001091 |
| mp_set_intersection_sf.test | RUN | 0.136183 | 0.428685 | 0.420807 | 0.001292 | 0.001098 | 0.001042 |
| mp_all.test | RUN | 0.139110 | 0.531171 | 0.446917 | 0.001329 | 0.001194 | 0.001182 |
| mp_all_2.test | RUN | 0.404987 | 1.158303 | 1.045122 | 0.001431 | 0.001269 | 0.001176 |
| mp_and.test | RUN | 0.134805 | 0.525295 | 0.432564 | 0.001148 | 0.001348 | 0.001123 |
| mp_any.test | RUN | 0.140156 | 0.527265 | 0.460548 | 0.001153 | 0.001241 | 0.001203 |
| mp_any_2.test | RUN | 0.403301 | 1.151667 | 1.019458 | 0.001572 | 0.001261 | 0.001171 |
| mp_or.test | RUN | 0.143048 | 0.524176 | 0.453503 | 0.001485 | 0.001297 | 0.001123 |
| mp_same.test | RUN | 0.269882 | 0.876662 | 0.683175 | 0.001292 | 0.001303 | 0.001103 |
| mp_plus.test | RUN | 0.152662 | 0.626095 | 0.531829 | 0.001157 | 0.001098 | 0.001003 |
| mp_less.test | RUN | 0.140599 | 0.529928 | 0.466841 | 0.001418 | 0.001193 | 0.001063 |
| mp_min.test | RUN | 0.134588 | 0.474235 | 0.446512 | 0.001513 | 0.001254 | 0.001139 |
| mp_max.test | RUN | 0.139646 | 0.533038 | 0.455387 | 0.001187 | 0.001153 | 0.001064 |
| mp_similar.test | RUN | 0.139223 | 0.525779 | 0.452255 | 0.001318 | 0.001257 | 0.001113 |
| mp_map_find.test | RUN | 0.159736 | 0.971140 | 0.611085 | 0.001346 | 0.000973 | 0.001095 |
| mp_map_find_2.test | RUN | 0.151475 | 0.368365 | 0.509639 | 0.001259 | 0.001222 | 0.001061 |
| mp_map_find_3.test | RUN | 0.153961 | 0.367632 | 0.508510 | 0.001276 | 0.001266 | 0.001145 |
| mp_map_find_4.test | RUN | 0.138343 | 0.346917 | 0.465416 | 0.001254 | 0.001149 | 0.001023 |
| mp_map_contains.test | RUN | 0.147983 | 0.528467 | 0.468350 | 0.001317 | 0.001449 | 0.001199 |
| mp_map_insert.test | RUN | 0.195845 | 1.878690 | 0.857094 | 0.001112 | 0.001238 | 0.001195 |
| mp_map_replace.test | RUN | 0.266678 | 2.114845 | 0.999699 | 0.001129 | 0.001358 | 0.001089 |
| mp_map_erase.test | RUN | 0.188299 | 1.556237 | 0.828445 | 0.001240 | 0.001322 | 0.001216 |
| mp_map_update.test | RUN | 0.166146 | 1.012066 | 0.630895 | 0.001198 | 0.001356 | 0.001142 |
| mp_map_update_q.test | RUN | 0.163661 | 1.009336 | 0.621792 | 0.001513 | 0.001231 | 0.000970 |
| mp_map_keys.test | RUN | 0.161078 | 0.895024 | 0.619274 | 0.001227 | 0.001284 | 0.001139 |
| mp_is_map.test | RUN | 0.145907 | 0.542784 | 0.485888 | 0.001208 | 0.001211 | 0.001143 |
| mp_bind.test | RUN | 0.185372 | 1.643935 | 0.736184 | 0.001356 | 0.001160 | 0.001132 |
| mp_bind_q.test | RUN | 0.162160 | 1.011600 | 0.594891 | 0.001486 | 0.001202 | 0.001085 |
| mp_bind_front.test | RUN | 0.157788 | 1.109088 | 0.574749 | 0.001192 | 0.001210 | 0.001087 |
| mp_bind_back.test | RUN | 0.160963 | 1.100150 | 0.575570 | 0.001165 | 0.001170 | 0.001095 |
| mp_lambda.test | RUN | 0.387890 | 3.329164 | 1.570345 | 0.001073 | 0.000922 | 0.001092 |
| mpl.test | RUN | 0.329198 | 0.849064 | 1.227474 | 0.001160 | 0.001262 | 0.001051 |
| mpl_list.test | RUN | 0.176445 | 0.652201 | 0.553695 | 0.001381 | 0.001246 | 0.001141 |
| mpl_tuple.test | RUN | 0.175490 | 0.647599 | 0.563968 | 0.001107 | 0.001235 | 0.001122 |
| version.test | RUN | 0.087197 | 0.224878 | 0.287506 | 0.001502 | 0.001225 | 0.001167 |
| mp11_version.test | RUN | 0.108685 | 0.262577 | 0.326697 | 0.001189 | 0.001046 | 0.001077 |
| list_version.test | RUN | 0.091071 | 0.234072 | 0.290037 | 0.001289 | 0.001189 | 0.001047 |
| algorithm_version.test | RUN | 0.106871 | 0.246599 | 0.304317 | 0.001241 | 0.001201 | 0.001099 |
| integral_version.test | RUN | 0.092494 | 0.227419 | 0.278287 | 0.001379 | 0.001180 | 0.001005 |
| utility_version.test | RUN | 0.090824 | 0.220037 | 0.281021 | 0.001286 | 0.001187 | 0.000997 |
| function_version.test | RUN | 0.092693 | 0.226482 | 0.294694 | 0.001263 | 0.001476 | 0.001120 |
| map_version.test | RUN | 0.103394 | 0.248546 | 0.308195 | 0.001178 | 0.001240 | 0.001070 |
| set_version.test | RUN | 0.093831 | 0.230695 | 0.288630 | 0.001418 | 0.001134 | 0.001127 |
| bind_version.test | RUN | 0.104691 | 0.248457 | 0.308987 | 0.001155 | 0.001254 | 0.001059 |
| integer_sequence_version.test | RUN | 0.090030 | 0.225858 | 0.285778 | 0.001322 | 0.001320 | 0.000823 |
| tuple_version.test | RUN | 0.098177 | 0.248153 | 0.289208 | 0.000897 | 0.000866 | 0.000826 |
| mpl_version.test | RUN | 0.073344 | 0.192189 | 0.213935 | 0.000940 | 0.000873 | 0.000769 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.010×, 0.992× | 0.997× |
| clang | 1.100× | 1.105×, 1.095× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000743s | 0.000757s | 0.000755s | byte equality observed |
| bind_version.test | 10 | 0.000732s | 0.000715s | 0.000771s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000745s | 0.000721s | 0.000746s | byte equality observed |
| function_version.test | 10 | 0.000723s | 0.000748s | 0.000744s | byte equality observed |
| integer_sequence.test | 10 | 0.000733s | 0.000748s | 0.000762s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000718s | 0.000734s | 0.000741s | byte equality observed |
| integral.test | 10 | 0.000719s | 0.000755s | 0.000762s | byte equality observed |
| integral_version.test | 10 | 0.000742s | 0.000756s | 0.000751s | byte equality observed |
| list_version.test | 10 | 0.000752s | 0.000742s | 0.000739s | byte equality observed |
| map_version.test | 10 | 0.000726s | 0.000750s | 0.000788s | byte equality observed |
| mp11_version.test | 10 | 0.000733s | 0.000726s | 0.000842s | byte equality observed |
| mp_all.test | 10 | 0.000753s | 0.000754s | 0.000813s | byte equality observed |
| mp_all_2.test | 10 | 0.000750s | 0.000747s | 0.000830s | byte equality observed |
| mp_all_of.test | 10 | 0.000744s | 0.000762s | 0.000860s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000728s | 0.000750s | 0.000816s | byte equality observed |
| mp_and.test | 10 | 0.000728s | 0.000733s | 0.000813s | byte equality observed |
| mp_any.test | 10 | 0.000751s | 0.000759s | 0.000832s | byte equality observed |
| mp_any_2.test | 10 | 0.000728s | 0.000761s | 0.000848s | byte equality observed |
| mp_any_of.test | 10 | 0.000725s | 0.000736s | 0.000836s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000769s | 0.000759s | 0.000860s | byte equality observed |
| mp_append.test | 10 | 0.000750s | 0.000747s | 0.000837s | byte equality observed |
| mp_append_2.test | 10 | 0.000800s | 0.000760s | 0.000829s | byte equality observed |
| mp_append_3.test | 10 | 0.000371s | 0.000348s | 0.000819s | byte equality observed |
| mp_append_sf.test | 10 | 0.000804s | 0.000745s | 0.000804s | byte equality observed |
| mp_apply_q.test | 10 | 0.000808s | 0.000753s | 0.000817s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000798s | 0.000741s | 0.000787s | byte equality observed |
| mp_assign.test | 10 | 0.000808s | 0.000760s | 0.000817s | byte equality observed |
| mp_assign_2.test | 10 | 0.000368s | 0.000347s | 0.000771s | byte equality observed |
| mp_at.test | 10 | 0.000796s | 0.000768s | 0.000793s | byte equality observed |
| mp_at_2.test | 10 | 0.000375s | 0.000361s | 0.000804s | byte equality observed |
| mp_at_sf.test | 10 | 0.000827s | 0.000784s | 0.000806s | byte equality observed |
| mp_back.test | 10 | 0.000808s | 0.000757s | 0.000806s | byte equality observed |
| mp_back_2.test | 10 | 0.000378s | 0.000373s | 0.000807s | byte equality observed |
| mp_bind.test | 10 | 0.000798s | 0.000809s | 0.000811s | byte equality observed |
| mp_bind_back.test | 10 | 0.000817s | 0.000832s | 0.000828s | byte equality observed |
| mp_bind_front.test | 10 | 0.000811s | 0.000826s | 0.000817s | byte equality observed |
| mp_bind_q.test | 10 | 0.000828s | 0.000823s | 0.000834s | byte equality observed |
| mp_clear.test | 10 | 0.000809s | 0.000811s | 0.000807s | byte equality observed |
| mp_clear_2.test | 10 | 0.000368s | 0.000374s | 0.000802s | byte equality observed |
| mp_compose.test | 10 | 0.000817s | 0.000806s | 0.000797s | byte equality observed |
| mp_cond.test | 10 | 0.000798s | 0.000831s | 0.000806s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000809s | 0.000812s | 0.000817s | byte equality observed |
| mp_contains.test | 10 | 0.000831s | 0.000798s | 0.000815s | byte equality observed |
| mp_copy_if.test | 10 | 0.000831s | 0.000815s | 0.000839s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000836s | 0.000833s | 0.000835s | byte equality observed |
| mp_count.test | 10 | 0.000839s | 0.000796s | 0.000818s | byte equality observed |
| mp_count_if.test | 10 | 0.000825s | 0.000818s | 0.000844s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000814s | 0.000808s | 0.000822s | byte equality observed |
| mp_defer.test | 10 | 0.000817s | 0.000814s | 0.000824s | byte equality observed |
| mp_drop.test | 10 | 0.000805s | 0.000800s | 0.000818s | byte equality observed |
| mp_drop_2.test | 10 | 0.000369s | 0.000371s | 0.000800s | byte equality observed |
| mp_empty.test | 10 | 0.000806s | 0.000830s | 0.000806s | byte equality observed |
| mp_empty_2.test | 10 | 0.000364s | 0.000369s | 0.000793s | byte equality observed |
| mp_erase.test | 10 | 0.000826s | 0.000828s | 0.000809s | byte equality observed |
| mp_erase_2.test | 10 | 0.000373s | 0.000375s | 0.000808s | byte equality observed |
| mp_eval_if.test | 10 | 0.000834s | 0.000805s | 0.000810s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000814s | 0.000813s | 0.000813s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000820s | 0.000825s | 0.000829s | byte equality observed |
| mp_eval_or.test | 10 | 0.000831s | 0.000786s | 0.000813s | byte equality observed |
| mp_fill.test | 10 | 0.000809s | 0.000832s | 0.000827s | byte equality observed |
| mp_fill_2.test | 10 | 0.000375s | 0.000363s | 0.000801s | byte equality observed |
| mp_filter.test | 10 | 0.000812s | 0.000811s | 0.000811s | byte equality observed |
| mp_find.test | 10 | 0.000820s | 0.000838s | 0.000804s | byte equality observed |
| mp_find_if.test | 10 | 0.000819s | 0.000845s | 0.000795s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000831s | 0.000847s | 0.000807s | byte equality observed |
| mp_flatten.test | 10 | 0.000814s | 0.000824s | 0.000778s | byte equality observed |
| mp_fold.test | 10 | 0.000827s | 0.000861s | 0.000801s | byte equality observed |
| mp_fold_q.test | 10 | 0.000808s | 0.000826s | 0.000813s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000805s | 0.000840s | 0.000798s | byte equality observed |
| mp_for_each.test | 10 | 0.000792s | 0.000828s | 0.000807s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000806s | 0.000808s | 0.000827s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000816s | 0.000848s | 0.000810s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000806s | 0.000807s | 0.000798s | byte equality observed |
| mp_front.test | 10 | 0.000813s | 0.000823s | 0.000798s | byte equality observed |
| mp_front_2.test | 10 | 0.000377s | 0.000367s | 0.000798s | byte equality observed |
| mp_identity.test | 10 | 0.000806s | 0.000810s | 0.000787s | byte equality observed |
| mp_if.test | 10 | 0.000817s | 0.000808s | 0.000813s | byte equality observed |
| mp_if_sf.test | 10 | 0.000828s | 0.000831s | 0.000823s | byte equality observed |
| mp_inherit.test | 10 | 0.000828s | 0.000805s | 0.000827s | byte equality observed |
| mp_insert.test | 10 | 0.000821s | 0.000824s | 0.000805s | byte equality observed |
| mp_insert_2.test | 10 | 0.000374s | 0.000373s | 0.000785s | byte equality observed |
| mp_intersperse.test | 10 | 0.000827s | 0.000826s | 0.000818s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000803s | 0.000825s | 0.000843s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000802s | 0.000831s | 0.000808s | byte equality observed |
| mp_iota.test | 10 | 0.000821s | 0.000848s | 0.000804s | byte equality observed |
| mp_iota_2.test | 10 | 0.000817s | 0.000812s | 0.000840s | byte equality observed |
| mp_is_list.test | 10 | 0.000807s | 0.000802s | 0.000824s | byte equality observed |
| mp_is_map.test | 10 | 0.000813s | 0.000865s | 0.000818s | byte equality observed |
| mp_is_set.test | 10 | 0.000833s | 0.000806s | 0.000844s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000825s | 0.000797s | 0.000813s | byte equality observed |
| mp_iterate.test | 10 | 0.000827s | 0.000827s | 0.000823s | byte equality observed |
| mp_join.test | 10 | 0.000814s | 0.000821s | 0.000833s | byte equality observed |
| mp_lambda.test | 10 | 0.000842s | 0.000842s | 0.000829s | byte equality observed |
| mp_less.test | 10 | 0.000797s | 0.000836s | 0.000825s | byte equality observed |
| mp_list_c.test | 10 | 0.000817s | 0.000848s | 0.000816s | byte equality observed |
| mp_list_v.test | 10 | 0.000371s | 0.000369s | 0.000799s | byte equality observed |
| mp_map_contains.test | 10 | 0.000827s | 0.000811s | 0.000790s | byte equality observed |
| mp_map_erase.test | 10 | 0.000825s | 0.000816s | 0.000831s | byte equality observed |
| mp_map_find.test | 10 | 0.000847s | 0.000805s | 0.000845s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000836s | 0.000808s | 0.000830s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000806s | 0.000819s | 0.000823s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000812s | 0.000827s | 0.000854s | byte equality observed |
| mp_map_insert.test | 10 | 0.000804s | 0.000827s | 0.000838s | byte equality observed |
| mp_map_keys.test | 10 | 0.000821s | 0.000808s | 0.000836s | byte equality observed |
| mp_map_replace.test | 10 | 0.000844s | 0.000817s | 0.000840s | byte equality observed |
| mp_map_update.test | 10 | 0.000810s | 0.000821s | 0.000836s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000802s | 0.000838s | 0.000822s | byte equality observed |
| mp_max.test | 10 | 0.000807s | 0.000821s | 0.000814s | byte equality observed |
| mp_max_element.test | 10 | 0.000811s | 0.000802s | 0.000797s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000370s | 0.000363s | 0.000781s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000802s | 0.000838s | 0.000795s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000377s | 0.000379s | 0.000789s | byte equality observed |
| mp_min.test | 10 | 0.000816s | 0.000836s | 0.000812s | byte equality observed |
| mp_min_element.test | 10 | 0.000806s | 0.000805s | 0.000794s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000374s | 0.000371s | 0.000797s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000812s | 0.000805s | 0.000803s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000370s | 0.000369s | 0.000789s | byte equality observed |
| mp_none_of.test | 10 | 0.000824s | 0.000845s | 0.000806s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000825s | 0.000797s | 0.000858s | byte equality observed |
| mp_not_fn.test | 10 | 0.000810s | 0.000788s | 0.000848s | byte equality observed |
| mp_nth_element.test | 10 | 0.000815s | 0.000797s | 0.000832s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000834s | 0.000798s | 0.000820s | byte equality observed |
| mp_or.test | 10 | 0.000833s | 0.000833s | 0.000827s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000809s | 0.000847s | 0.000849s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000821s | 0.000839s | 0.000839s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000839s | 0.000837s | 0.000822s | byte equality observed |
| mp_partition.test | 10 | 0.000822s | 0.000820s | 0.000827s | byte equality observed |
| mp_partition_q.test | 10 | 0.000818s | 0.000818s | 0.000835s | byte equality observed |
| mp_plus.test | 10 | 0.000813s | 0.000822s | 0.000836s | byte equality observed |
| mp_pop_back.test | 10 | 0.000827s | 0.000834s | 0.000819s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000366s | 0.000370s | 0.000807s | byte equality observed |
| mp_pop_front.test | 10 | 0.000804s | 0.000808s | 0.000781s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000372s | 0.000372s | 0.000775s | byte equality observed |
| mp_power_set.test | 10 | 0.000811s | 0.000809s | 0.000832s | byte equality observed |
| mp_product.test | 10 | 0.000806s | 0.000799s | 0.000820s | byte equality observed |
| mp_push_back.test | 10 | 0.000815s | 0.000813s | 0.000797s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000372s | 0.000375s | 0.000819s | byte equality observed |
| mp_push_front.test | 10 | 0.000816s | 0.000807s | 0.000827s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000374s | 0.000369s | 0.000772s | byte equality observed |
| mp_quote.test | 10 | 0.000818s | 0.000813s | 0.000810s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000791s | 0.000790s | 0.000813s | byte equality observed |
| mp_remove.test | 10 | 0.000811s | 0.000816s | 0.000826s | byte equality observed |
| mp_remove_if.test | 10 | 0.000802s | 0.000826s | 0.000858s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000816s | 0.000827s | 0.000829s | byte equality observed |
| mp_rename.test | 10 | 0.000811s | 0.000838s | 0.000825s | byte equality observed |
| mp_rename_2.test | 10 | 0.000375s | 0.000367s | 0.000791s | byte equality observed |
| mp_rename_v.test | 10 | 0.000357s | 0.000367s | 0.000760s | byte equality observed |
| mp_repeat.test | 10 | 0.000806s | 0.000794s | 0.000810s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000369s | 0.000374s | 0.000794s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000829s | 0.000795s | 0.000814s | byte equality observed |
| mp_replace.test | 10 | 0.000826s | 0.000804s | 0.000828s | byte equality observed |
| mp_replace_at.test | 10 | 0.000811s | 0.000805s | 0.000827s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000813s | 0.000820s | 0.000814s | byte equality observed |
| mp_replace_front.test | 10 | 0.000812s | 0.000812s | 0.000817s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000371s | 0.000374s | 0.000836s | byte equality observed |
| mp_replace_if.test | 10 | 0.000815s | 0.000824s | 0.000801s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000802s | 0.000842s | 0.000822s | byte equality observed |
| mp_replace_second.test | 10 | 0.000817s | 0.000802s | 0.000813s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000368s | 0.000372s | 0.000795s | byte equality observed |
| mp_replace_third.test | 10 | 0.000805s | 0.000803s | 0.000796s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000368s | 0.000377s | 0.000797s | byte equality observed |
| mp_reverse.test | 10 | 0.000828s | 0.000816s | 0.000819s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000810s | 0.000843s | 0.000810s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000824s | 0.000808s | 0.000832s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000813s | 0.000818s | 0.000821s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000808s | 0.000839s | 0.000817s | byte equality observed |
| mp_same.test | 10 | 0.000846s | 0.000814s | 0.000816s | byte equality observed |
| mp_second.test | 10 | 0.000804s | 0.000816s | 0.000824s | byte equality observed |
| mp_second_2.test | 10 | 0.000373s | 0.000370s | 0.000825s | byte equality observed |
| mp_set_contains.test | 10 | 0.000818s | 0.000811s | 0.000829s | byte equality observed |
| mp_set_difference.test | 10 | 0.000810s | 0.000802s | 0.000858s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000798s | 0.000827s | 0.000858s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000816s | 0.000827s | 0.000833s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000828s | 0.000831s | 0.000828s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000801s | 0.000810s | 0.000844s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000844s | 0.000813s | 0.000811s | byte equality observed |
| mp_set_union.test | 10 | 0.000845s | 0.000802s | 0.000824s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000808s | 0.000813s | 0.000783s | byte equality observed |
| mp_similar.test | 10 | 0.000838s | 0.000824s | 0.000817s | byte equality observed |
| mp_size.test | 10 | 0.000808s | 0.000815s | 0.000797s | byte equality observed |
| mp_size_2.test | 10 | 0.000371s | 0.000373s | 0.000819s | byte equality observed |
| mp_slice.test | 10 | 0.000822s | 0.000810s | 0.000800s | byte equality observed |
| mp_slice_2.test | 10 | 0.000370s | 0.000364s | 0.000767s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000815s | 0.000831s | 0.000840s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000831s | 0.000808s | 0.000855s | byte equality observed |
| mp_sort.test | 10 | 0.000810s | 0.000816s | 0.000835s | byte equality observed |
| mp_sort_q.test | 10 | 0.000812s | 0.000818s | 0.000831s | byte equality observed |
| mp_split.test | 10 | 0.000811s | 0.000811s | 0.000833s | byte equality observed |
| mp_starts_with.test | 10 | 0.000817s | 0.000824s | 0.000835s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000801s | 0.000827s | 0.000838s | byte equality observed |
| mp_take.test | 10 | 0.000819s | 0.000808s | 0.000823s | byte equality observed |
| mp_take_2.test | 10 | 0.000374s | 0.000378s | 0.000811s | byte equality observed |
| mp_third.test | 10 | 0.000815s | 0.000816s | 0.000801s | byte equality observed |
| mp_third_2.test | 10 | 0.000367s | 0.000370s | 0.000792s | byte equality observed |
| mp_transform.test | 10 | 0.000814s | 0.000819s | 0.000808s | byte equality observed |
| mp_transform_2.test | 10 | 0.000782s | 0.000780s | 0.000800s | byte equality observed |
| mp_transform_front.test | 10 | 0.000815s | 0.000802s | 0.000808s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000378s | 0.000371s | 0.000805s | byte equality observed |
| mp_transform_if.test | 10 | 0.000818s | 0.000813s | 0.000814s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000828s | 0.000800s | 0.000825s | byte equality observed |
| mp_transform_q.test | 10 | 0.000843s | 0.000813s | 0.000824s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000828s | 0.000793s | 0.000835s | byte equality observed |
| mp_transform_second.test | 10 | 0.000827s | 0.000796s | 0.000830s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000377s | 0.000368s | 0.000810s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000803s | 0.000815s | 0.000798s | byte equality observed |
| mp_transform_third.test | 10 | 0.000809s | 0.000818s | 0.000811s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000377s | 0.000377s | 0.000817s | byte equality observed |
| mp_unique.test | 10 | 0.000806s | 0.000810s | 0.000818s | byte equality observed |
| mp_unique_if.test | 10 | 0.000813s | 0.000815s | 0.000825s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000823s | 0.000831s | 0.000850s | byte equality observed |
| mp_valid.test | 10 | 0.000823s | 0.000844s | 0.000808s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000813s | 0.000818s | 0.000828s | byte equality observed |
| mp_value.test | 10 | 0.000370s | 0.000374s | 0.000806s | byte equality observed |
| mp_with_index.test | 10 | 0.001118s | 0.001084s | 0.001021s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000377s | 0.000379s | 0.000811s | byte equality observed |
| mpl.test | 10 | 0.000820s | 0.000834s | 0.000811s | byte equality observed |
| mpl_list.test | 10 | 0.000807s | 0.000825s | 0.000831s | byte equality observed |
| mpl_tuple.test | 10 | 0.000809s | 0.000829s | 0.000821s | byte equality observed |
| mpl_version.test | 10 | 0.000816s | 0.000821s | 0.000799s | byte equality observed |
| set_version.test | 10 | 0.000821s | 0.000792s | 0.000799s | byte equality observed |
| tuple_apply.test | 10 | 0.000831s | 0.000829s | 0.000806s | byte equality observed |
| tuple_for_each.test | 10 | 0.000839s | 0.000855s | 0.000819s | byte equality observed |
| tuple_transform.test | 10 | 0.000829s | 0.000814s | 0.000809s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000812s | 0.000820s | 0.000812s | byte equality observed |
| tuple_version.test | 10 | 0.000813s | 0.000830s | 0.000816s | byte equality observed |
| utility_version.test | 10 | 0.000821s | 0.000839s | 0.000825s | byte equality observed |
| version.test | 10 | 0.000821s | 0.000821s | 0.000857s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
