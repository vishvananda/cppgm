# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029813 | 0.054228 | 0.092149 | — | — | — |
| complex_h.test | COMPILE | 0.122248 | 0.258186 | 0.355112 | — | — | — |
| mp_size.test | RUN | 0.144701 | 0.856859 | 0.491535 | 0.001308 | 0.001371 | 0.001341 |
| mp_size_2.test | RUN | 0.012872 | 0.030052 | 0.040818 | 0.000531 | 0.000511 | 0.001316 |
| mp_empty.test | RUN | 0.136776 | 0.535800 | 0.462688 | 0.001184 | 0.001361 | 0.001264 |
| mp_empty_2.test | RUN | 0.012312 | 0.030691 | 0.045041 | 0.000432 | 0.000572 | 0.001228 |
| mp_assign.test | RUN | 0.163895 | 1.128456 | 0.609354 | 0.001137 | 0.001276 | 0.001192 |
| mp_assign_2.test | RUN | 0.013589 | 0.030219 | 0.045640 | 0.000414 | 0.000542 | 0.000950 |
| mp_clear.test | RUN | 0.134198 | 0.479968 | 0.450585 | 0.001334 | 0.001236 | 0.001241 |
| mp_clear_2.test | RUN | 0.012652 | 0.030083 | 0.044573 | 0.000523 | 0.000538 | 0.001237 |
| mp_front.test | RUN | 0.144542 | 0.771295 | 0.523175 | 0.001198 | 0.001282 | 0.001350 |
| mp_front_2.test | RUN | 0.011893 | 0.030143 | 0.044354 | 0.000512 | 0.000479 | 0.001153 |
| mp_pop_front.test | RUN | 0.147243 | 0.802079 | 0.527234 | 0.001336 | 0.001243 | 0.001252 |
| mp_pop_front_2.test | RUN | 0.012595 | 0.029111 | 0.042606 | 0.000526 | 0.000531 | 0.001140 |
| mp_second.test | RUN | 0.148381 | 0.500894 | 0.482169 | 0.001159 | 0.001314 | 0.001224 |
| mp_second_2.test | RUN | 0.012868 | 0.030688 | 0.045234 | 0.000509 | 0.000503 | 0.001331 |
| mp_third.test | RUN | 0.139688 | 0.472177 | 0.459028 | 0.001320 | 0.001232 | 0.001213 |
| mp_third_2.test | RUN | 0.014066 | 0.028379 | 0.045025 | 0.000495 | 0.000467 | 0.001084 |
| mp_push_front.test | RUN | 0.189038 | 1.735706 | 0.852286 | 0.001338 | 0.001343 | 0.001294 |
| mp_push_front_2.test | RUN | 0.010971 | 0.029862 | 0.042240 | 0.000555 | 0.000529 | 0.001242 |
| mp_push_back.test | RUN | 0.190652 | 1.741860 | 0.835518 | 0.001431 | 0.001324 | 0.001222 |
| mp_push_back_2.test | RUN | 0.012722 | 0.030780 | 0.045781 | 0.000568 | 0.000532 | 0.001381 |
| mp_rename.test | RUN | 0.180040 | 1.590334 | 0.733064 | 0.001251 | 0.001313 | 0.001386 |
| mp_rename_2.test | RUN | 0.012508 | 0.030657 | 0.046086 | 0.000496 | 0.000488 | 0.001431 |
| mp_append.test | RUN | 0.179293 | 1.805194 | 0.794749 | 0.001302 | 0.001259 | 0.001263 |
| mp_append_2.test | RUN | 0.419736 | 4.081455 | 1.089299 | 0.001416 | 0.001312 | 0.001207 |
| mp_append_3.test | RUN | 0.012776 | 0.030121 | 0.045614 | 0.000655 | 0.000524 | 0.001287 |
| mp_append_sf.test | RUN | 0.132286 | 0.424272 | 0.434675 | 0.001231 | 0.001241 | 0.001205 |
| mp_replace_front.test | RUN | 0.162521 | 1.282097 | 0.641181 | 0.001278 | 0.001362 | 0.001522 |
| mp_replace_front_2.test | RUN | 0.012731 | 0.030863 | 0.045099 | 0.000445 | 0.000540 | 0.001336 |
| mp_replace_second.test | RUN | 0.164285 | 0.816016 | 0.614055 | 0.001368 | 0.001343 | 0.001392 |
| mp_replace_second_2.test | RUN | 0.013665 | 0.030796 | 0.043234 | 0.000501 | 0.000572 | 0.001195 |
| mp_replace_third.test | RUN | 0.151094 | 0.677220 | 0.542591 | 0.001216 | 0.001288 | 0.001335 |
| mp_replace_third_2.test | RUN | 0.013285 | 0.030161 | 0.043188 | 0.000510 | 0.000499 | 0.001377 |
| mp_apply_q.test | RUN | 0.171651 | 1.578103 | 0.722897 | 0.001473 | 0.001333 | 0.001389 |
| mp_apply_q_sf.test | RUN | 0.140470 | 0.445798 | 0.447061 | 0.001209 | 0.001337 | 0.001426 |
| mp_is_list.test | RUN | 0.135342 | 0.534223 | 0.455411 | 0.001424 | 0.001257 | 0.001410 |
| mp_list_c.test | RUN | 0.149205 | 0.645396 | 0.513234 | 0.001247 | 0.001421 | 0.001353 |
| mp_transform_front.test | RUN | 0.162125 | 1.296531 | 0.639089 | 0.001034 | 0.001355 | 0.000934 |
| mp_transform_front_2.test | RUN | 0.012393 | 0.030529 | 0.045905 | 0.000527 | 0.000503 | 0.001409 |
| mp_transform_second.test | RUN | 0.152790 | 1.096794 | 0.591534 | 0.001206 | 0.001344 | 0.001321 |
| mp_transform_second_2.test | RUN | 0.013430 | 0.030336 | 0.045582 | 0.000469 | 0.000586 | 0.001429 |
| mp_transform_third.test | RUN | 0.147627 | 0.824837 | 0.517708 | 0.001422 | 0.001271 | 0.001548 |
| mp_transform_third_2.test | RUN | 0.013487 | 0.030450 | 0.045649 | 0.000499 | 0.000539 | 0.001140 |
| mp_list_v.test | RUN | 0.012231 | 0.030347 | 0.046156 | 0.000490 | 0.000525 | 0.001181 |
| mp_rename_v.test | RUN | 0.013373 | 0.029962 | 0.044613 | 0.000518 | 0.000533 | 0.001204 |
| mp_is_value_list.test | RUN | 0.133392 | 0.327821 | 0.426916 | 0.001502 | 0.001327 | 0.001301 |
| mp_transform.test | RUN | 0.340057 | 2.721034 | 1.355089 | 0.001570 | 0.001229 | 0.001460 |
| mp_transform_2.test | RUN | 0.128354 | 0.287266 | 0.388193 | 0.001416 | 0.001447 | 0.001314 |
| mp_transform_q.test | RUN | 0.327574 | 2.594528 | 1.301680 | 0.001452 | 0.001414 | 0.001109 |
| mp_transform_q_2.test | RUN | 0.341325 | 0.814417 | 1.686522 | 0.001256 | 0.001229 | 0.001212 |
| mp_transform_sf.test | RUN | 0.140536 | 0.452957 | 0.463807 | 0.001420 | 0.001385 | 0.001488 |
| mp_transform_if.test | RUN | 0.177762 | 1.288230 | 0.711990 | 0.001450 | 0.001506 | 0.001566 |
| mp_transform_if_q.test | RUN | 0.171543 | 1.282948 | 0.720539 | 0.001303 | 0.001356 | 0.001316 |
| mp_filter.test | RUN | 0.158752 | 0.753877 | 0.536146 | 0.001314 | 0.001450 | 0.001247 |
| mp_fill.test | RUN | 0.150808 | 0.570645 | 0.507732 | 0.001262 | 0.001430 | 0.001402 |
| mp_fill_2.test | RUN | 0.020201 | 0.047969 | 0.072111 | 0.000465 | 0.000490 | 0.001217 |
| mp_count.test | RUN | 0.288392 | 1.387712 | 0.803280 | 0.001263 | 0.001332 | 0.001292 |
| mp_count_if.test | RUN | 0.299680 | 1.419772 | 0.856976 | 0.001283 | 0.001206 | 0.001237 |
| mp_count_if_q.test | RUN | 0.150978 | 0.911249 | 0.503507 | 0.001229 | 0.001258 | 0.001397 |
| mp_contains.test | RUN | 0.142646 | 0.551003 | 0.477370 | 0.001195 | 0.001236 | 0.001187 |
| mp_starts_with.test | RUN | 0.146272 | 0.553152 | 0.484213 | 0.001346 | 0.001452 | 0.001033 |
| mp_starts_with_sf.test | RUN | 0.143807 | 0.458572 | 0.444370 | 0.001150 | 0.001221 | 0.001128 |
| mp_repeat.test | RUN | 0.216373 | 2.329494 | 0.905326 | 0.001383 | 0.001425 | 0.001349 |
| mp_repeat_2.test | RUN | 0.021761 | 0.047396 | 0.072547 | 0.000475 | 0.000615 | 0.001270 |
| mp_repeat_3.test | RUN | 0.181571 | 0.286478 | 0.452303 | 0.001300 | 0.001460 | 0.001281 |
| mp_product.test | RUN | 0.170994 | 1.388360 | 0.660855 | 0.001117 | 0.001452 | 0.001120 |
| mp_drop.test | RUN | 0.178671 | 1.739789 | 0.754946 | 0.001170 | 0.001308 | 0.001213 |
| mp_drop_2.test | RUN | 0.022500 | 0.047959 | 0.072506 | 0.000531 | 0.000595 | 0.001190 |
| mp_iota.test | RUN | 0.176575 | 1.446216 | 0.671015 | 0.001337 | 0.001273 | 0.001246 |
| mp_iota_2.test | RUN | 0.190932 | 1.768553 | 0.764913 | 0.001245 | 0.001601 | 0.001312 |
| mp_at.test | RUN | 0.152542 | 0.755553 | 0.523625 | 0.001348 | 0.001363 | 0.001469 |
| mp_at_2.test | RUN | 0.022696 | 0.046720 | 0.074894 | 0.000521 | 0.000570 | 0.001375 |
| mp_at_sf.test | RUN | 0.144263 | 0.458278 | 0.455034 | 0.001352 | 0.001394 | 0.001284 |
| mp_take.test | RUN | 0.248452 | 2.277238 | 0.900576 | 0.001383 | 0.001349 | 0.001364 |
| mp_take_2.test | RUN | 0.023343 | 0.047725 | 0.071431 | 0.000411 | 0.000501 | 0.001144 |
| mp_slice.test | RUN | 0.289881 | 2.336571 | 1.171457 | 0.001324 | 0.001370 | 0.001296 |
| mp_slice_2.test | RUN | 0.023199 | 0.046981 | 0.074556 | 0.000512 | 0.000567 | 0.001338 |
| mp_replace.test | RUN | 0.180009 | 1.166866 | 0.735114 | 0.001403 | 0.001333 | 0.001389 |
| mp_replace_if.test | RUN | 0.175946 | 1.019143 | 0.676825 | 0.001267 | 0.001296 | 0.001379 |
| mp_replace_if_q.test | RUN | 0.174193 | 1.031051 | 0.688952 | 0.001215 | 0.001384 | 0.001237 |
| mp_copy_if.test | RUN | 0.179071 | 1.441713 | 0.641975 | 0.001292 | 0.001315 | 0.001323 |
| mp_copy_if_q.test | RUN | 0.179086 | 1.436332 | 0.654767 | 0.001380 | 0.001253 | 0.001304 |
| mp_remove.test | RUN | 0.170839 | 0.971666 | 0.669464 | 0.001243 | 0.001317 | 0.001415 |
| mp_remove_if.test | RUN | 0.179977 | 1.519192 | 0.695317 | 0.001324 | 0.001263 | 0.001350 |
| mp_remove_if_q.test | RUN | 0.185260 | 1.523141 | 0.691453 | 0.001383 | 0.001256 | 0.001267 |
| mp_partition.test | RUN | 0.181171 | 1.429197 | 0.743136 | 0.001173 | 0.001472 | 0.001265 |
| mp_partition_q.test | RUN | 0.181886 | 1.437538 | 0.752811 | 0.001274 | 0.001568 | 0.001282 |
| mp_sort.test | RUN | 0.168548 | 1.036346 | 0.641929 | 0.001185 | 0.001462 | 0.001476 |
| mp_sort_q.test | RUN | 0.173525 | 1.030493 | 0.644824 | 0.001410 | 0.001225 | 0.001509 |
| mp_find.test | RUN | 0.163023 | 1.114169 | 0.562562 | 0.001337 | 0.001471 | 0.001236 |
| mp_find_if.test | RUN | 0.161722 | 1.018829 | 0.525140 | 0.001236 | 0.001533 | 0.001295 |
| mp_find_if_q.test | RUN | 0.173276 | 1.147271 | 0.646080 | 0.001194 | 0.001333 | 0.001342 |
| mp_reverse.test | RUN | 0.342934 | 3.089841 | 1.288389 | 0.001321 | 0.001554 | 0.001288 |
| mp_fold.test | RUN | 0.626568 | 2.416177 | 3.304818 | 0.001680 | 0.001354 | 0.001186 |
| mp_fold_q.test | RUN | 0.159869 | 1.015827 | 0.604560 | 0.001100 | 0.001289 | 0.001344 |
| mp_fold_q_sf.test | RUN | 0.140449 | 0.469680 | 0.463396 | 0.001228 | 0.001451 | 0.001483 |
| mp_reverse_fold.test | RUN | 0.293168 | 2.271495 | 0.900695 | 0.001423 | 0.001472 | 0.001047 |
| mp_reverse_fold_q.test | RUN | 0.166874 | 1.248073 | 0.657778 | 0.001154 | 0.001328 | 0.001087 |
| mp_unique.test | RUN | 0.165829 | 1.123421 | 0.639964 | 0.001314 | 0.001556 | 0.001252 |
| mp_unique_if.test | RUN | 0.314283 | 2.399767 | 1.022889 | 0.001176 | 0.001604 | 0.001525 |
| mp_unique_if_q.test | RUN | 0.257804 | 2.369786 | 0.827450 | 0.001066 | 0.001514 | 0.001336 |
| mp_all_of.test | RUN | 0.398130 | 1.277895 | 1.061497 | 0.001463 | 0.001421 | 0.001429 |
| mp_all_of_q.test | RUN | 0.142858 | 0.532714 | 0.478843 | 0.001152 | 0.001508 | 0.001413 |
| mp_any_of.test | RUN | 0.402269 | 1.348276 | 1.067074 | 0.001211 | 0.001490 | 0.001238 |
| mp_any_of_q.test | RUN | 0.144641 | 0.537306 | 0.489096 | 0.001539 | 0.001395 | 0.001411 |
| mp_none_of.test | RUN | 0.400968 | 1.356822 | 1.080133 | 0.001132 | 0.001477 | 0.001424 |
| mp_none_of_q.test | RUN | 0.142023 | 0.527513 | 0.446077 | 0.001265 | 0.001619 | 0.001164 |
| mp_replace_at.test | RUN | 0.177185 | 1.147012 | 0.701193 | 0.001191 | 0.001416 | 0.001283 |
| mp_replace_at_c.test | RUN | 0.179047 | 1.149158 | 0.734122 | 0.000953 | 0.001347 | 0.001466 |
| mp_for_each.test | RUN | 0.166197 | 0.739033 | 0.752025 | 0.001155 | 0.001308 | 0.001384 |
| mp_insert.test | RUN | 0.275837 | 2.311953 | 1.055401 | 0.001363 | 0.001204 | 0.001395 |
| mp_insert_2.test | RUN | 0.022387 | 0.048005 | 0.069644 | 0.000505 | 0.000537 | 0.001251 |
| mp_erase.test | RUN | 0.301755 | 2.431161 | 1.243098 | 0.001219 | 0.001391 | 0.001235 |
| mp_erase_2.test | RUN | 0.021191 | 0.047645 | 0.072284 | 0.000462 | 0.000506 | 0.001519 |
| mp_with_index.test | RUN | 0.400938 | 4.920383 | 2.660333 | 0.001851 | 0.001803 | 0.001564 |
| mp_with_index_cx.test | RUN | 0.003006 | 0.014797 | 0.023424 | 0.000539 | 0.000444 | 0.001314 |
| mp_from_sequence.test | RUN | 0.174064 | 1.289985 | 0.694401 | 0.001229 | 0.001352 | 0.001132 |
| mp_from_sequence_2.test | RUN | 0.187845 | 1.520344 | 0.756931 | 0.001381 | 0.001229 | 0.001554 |
| mp_from_sequence_3.test | RUN | 0.149923 | 0.664452 | 0.534465 | 0.001250 | 0.001412 | 0.001263 |
| mp_min_element.test | RUN | 0.152301 | 0.591002 | 0.483940 | 0.001306 | 0.001320 | 0.001272 |
| mp_min_element_2.test | RUN | 0.024313 | 0.047912 | 0.072768 | 0.000508 | 0.000559 | 0.001266 |
| mp_min_element_q.test | RUN | 0.148963 | 0.606886 | 0.496867 | 0.001217 | 0.001426 | 0.001293 |
| mp_min_element_q_2.test | RUN | 0.022617 | 0.046781 | 0.071792 | 0.000556 | 0.000538 | 0.001197 |
| mp_max_element.test | RUN | 0.149286 | 0.591116 | 0.500366 | 0.001225 | 0.001350 | 0.001140 |
| mp_max_element_2.test | RUN | 0.022853 | 0.046760 | 0.070756 | 0.000513 | 0.000557 | 0.001269 |
| mp_max_element_q.test | RUN | 0.145335 | 0.603912 | 0.491041 | 0.001268 | 0.001383 | 0.001325 |
| mp_max_element_q_2.test | RUN | 0.022406 | 0.046819 | 0.068904 | 0.000532 | 0.000568 | 0.001172 |
| mp_nth_element.test | RUN | 0.162591 | 0.860907 | 0.608110 | 0.001301 | 0.001308 | 0.001179 |
| mp_nth_element_q.test | RUN | 0.160401 | 0.832820 | 0.602422 | 0.001200 | 0.001274 | 0.001184 |
| mp_back.test | RUN | 0.156600 | 0.704518 | 0.570466 | 0.001306 | 0.001448 | 0.001184 |
| mp_back_2.test | RUN | 0.022690 | 0.047240 | 0.074424 | 0.000522 | 0.000495 | 0.001328 |
| mp_pop_back.test | RUN | 0.465800 | 4.722497 | 1.230866 | 0.001366 | 0.001329 | 0.001185 |
| mp_pop_back_2.test | RUN | 0.022789 | 0.046535 | 0.075235 | 0.000535 | 0.000473 | 0.001454 |
| mp_flatten.test | RUN | 0.187702 | 1.636267 | 0.824377 | 0.001365 | 0.001291 | 0.001240 |
| mp_rotate_left.test | RUN | 0.188092 | 1.767403 | 0.809502 | 0.001389 | 0.001305 | 0.001033 |
| mp_rotate_right.test | RUN | 0.194494 | 1.765686 | 0.821410 | 0.001359 | 0.001288 | 0.001231 |
| mp_power_set.test | RUN | 0.185761 | 1.689009 | 0.811633 | 0.001296 | 0.001391 | 0.001302 |
| mp_partial_sum.test | RUN | 0.256354 | 2.301742 | 0.924233 | 0.001274 | 0.001258 | 0.001242 |
| mp_iterate.test | RUN | 0.163343 | 0.668943 | 0.637377 | 0.001232 | 0.001466 | 0.001184 |
| mp_pairwise_fold.test | RUN | 0.185716 | 1.565157 | 0.823296 | 0.001279 | 0.001347 | 0.001356 |
| mp_pairwise_fold_q.test | RUN | 0.146001 | 0.448365 | 0.465392 | 0.001492 | 0.001497 | 0.001300 |
| mp_sliding_fold.test | RUN | 0.370811 | 3.025506 | 1.525630 | 0.001408 | 0.001417 | 0.001240 |
| mp_sliding_fold_q.test | RUN | 0.377858 | 3.053355 | 1.544455 | 0.001284 | 0.001334 | 0.001156 |
| mp_intersperse.test | RUN | 0.176123 | 1.123046 | 0.711415 | 0.001332 | 0.001372 | 0.001339 |
| mp_split.test | RUN | 0.259504 | 2.171962 | 0.991992 | 0.001251 | 0.001312 | 0.001264 |
| mp_join.test | RUN | 0.201925 | 1.801705 | 0.892300 | 0.001260 | 0.001243 | 0.001140 |
| integral.test | RUN | 0.153922 | 0.801042 | 0.535725 | 0.001237 | 0.001270 | 0.001206 |
| mp_value.test | RUN | 0.009828 | 0.025901 | 0.035918 | 0.000540 | 0.000520 | 0.001207 |
| mp_identity.test | RUN | 0.143486 | 0.732714 | 0.501220 | 0.001320 | 0.001468 | 0.001331 |
| mp_inherit.test | RUN | 0.141392 | 0.519617 | 0.473772 | 0.001346 | 0.001426 | 0.001449 |
| mp_if.test | RUN | 0.141823 | 0.593421 | 0.465847 | 0.001180 | 0.001415 | 0.001238 |
| mp_if_sf.test | RUN | 0.132442 | 0.439412 | 0.426161 | 0.001414 | 0.001303 | 0.001018 |
| mp_eval_if.test | RUN | 0.146119 | 0.637853 | 0.490735 | 0.001189 | 0.001337 | 0.001339 |
| mp_eval_if_sf.test | RUN | 0.133662 | 0.443834 | 0.427319 | 0.001219 | 0.001271 | 0.001351 |
| mp_valid.test | RUN | 0.134321 | 0.448024 | 0.444998 | 0.001280 | 0.001207 | 0.001292 |
| mp_defer.test | RUN | 0.147598 | 0.775428 | 0.531913 | 0.001221 | 0.001426 | 0.001395 |
| mp_quote.test | RUN | 0.151098 | 0.779465 | 0.554794 | 0.001298 | 0.001337 | 0.001265 |
| mp_invoke_q.test | RUN | 0.166594 | 1.015276 | 0.614441 | 0.001207 | 0.001418 | 0.001289 |
| mp_invoke_q_sf.test | RUN | 0.130417 | 0.450399 | 0.427568 | 0.001251 | 0.001446 | 0.001291 |
| mp_quote_trait.test | RUN | 0.146001 | 0.864722 | 0.532101 | 0.001338 | 0.001226 | 0.001135 |
| mp_cond.test | RUN | 0.141666 | 0.517783 | 0.454511 | 0.001230 | 0.001345 | 0.001284 |
| mp_cond_sf.test | RUN | 0.132266 | 0.446230 | 0.432552 | 0.001142 | 0.001337 | 0.001165 |
| mp_not_fn.test | RUN | 0.130838 | 0.448864 | 0.431901 | 0.001509 | 0.001420 | 0.001230 |
| mp_eval_if_not.test | RUN | 0.146427 | 0.637733 | 0.494967 | 0.001250 | 0.001310 | 0.001508 |
| mp_eval_or.test | RUN | 0.135239 | 0.336107 | 0.460017 | 0.001341 | 0.001460 | 0.001344 |
| mp_compose.test | RUN | 0.152992 | 1.053969 | 0.589891 | 0.001193 | 0.001244 | 0.001181 |
| mp_valid_and_true.test | RUN | 0.139367 | 0.540871 | 0.460487 | 0.001263 | 0.001420 | 0.001316 |
| mp_compose_sf.test | COMPILE | 0.031165 | 0.058441 | 0.101452 | — | — | — |
| integer_sequence.test | RUN | 0.163747 | 1.050561 | 0.654489 | 0.001226 | 0.001401 | 0.001453 |
| tuple_for_each.test | RUN | 0.134033 | 0.383774 | 0.467731 | 0.001232 | 0.001360 | 0.001405 |
| tuple_for_each_cx.test | COMPILE | 0.025334 | 0.052792 | 0.081459 | — | — | — |
| tuple_apply.test | RUN | 0.141513 | 0.364035 | 0.481541 | 0.001293 | 0.001314 | 0.001213 |
| tuple_apply_cx.test | COMPILE | 0.038467 | 0.077445 | 0.113733 | — | — | — |
| construct_from_tuple.test | RUN | 0.141453 | 0.392327 | 0.474223 | 0.001266 | 0.001411 | 0.001303 |
| construct_from_tuple_cx.test | COMPILE | 0.038718 | 0.075893 | 0.108748 | — | — | — |
| tuple_transform.test | RUN | 0.222839 | 0.823358 | 0.924440 | 0.001259 | 0.001303 | 0.001177 |
| tuple_transform_2.test | RUN | 0.191347 | 0.590279 | 0.834611 | 0.001262 | 0.001110 | 0.001283 |
| tuple_transform_cx.test | COMPILE | 0.032805 | 0.073808 | 0.108415 | — | — | — |
| mp_set_contains.test | RUN | 0.141974 | 0.541773 | 0.474812 | 0.001196 | 0.001275 | 0.001275 |
| mp_set_push_back.test | RUN | 0.189751 | 1.686873 | 0.814227 | 0.001354 | 0.001349 | 0.001293 |
| mp_set_push_front.test | RUN | 0.245944 | 2.038725 | 0.944428 | 0.001198 | 0.001455 | 0.001245 |
| mp_is_set.test | RUN | 0.140727 | 0.544879 | 0.481374 | 0.001450 | 0.001343 | 0.001392 |
| mp_set_union.test | RUN | 0.185480 | 1.444126 | 0.769306 | 0.001281 | 0.001348 | 0.001197 |
| mp_set_union_sf.test | RUN | 0.137220 | 0.434183 | 0.445622 | 0.001273 | 0.001400 | 0.001330 |
| mp_set_difference.test | RUN | 0.168987 | 1.130488 | 0.664073 | 0.001305 | 0.001362 | 0.001509 |
| mp_set_difference_sf.test | RUN | 0.133958 | 0.434074 | 0.446001 | 0.000952 | 0.001246 | 0.001406 |
| mp_set_intersection.test | RUN | 0.166538 | 1.117028 | 0.641007 | 0.001392 | 0.001261 | 0.001506 |
| mp_set_intersection_sf.test | RUN | 0.137937 | 0.436798 | 0.441766 | 0.001376 | 0.001232 | 0.001211 |
| mp_all.test | RUN | 0.145072 | 0.533829 | 0.478775 | 0.001348 | 0.001251 | 0.001284 |
| mp_all_2.test | RUN | 0.407134 | 1.184481 | 1.062809 | 0.001320 | 0.001447 | 0.001475 |
| mp_and.test | RUN | 0.138246 | 0.533220 | 0.474711 | 0.001356 | 0.001482 | 0.001403 |
| mp_any.test | RUN | 0.145336 | 0.542838 | 0.454632 | 0.001235 | 0.001480 | 0.001446 |
| mp_any_2.test | RUN | 0.405678 | 1.193128 | 1.074964 | 0.001295 | 0.001436 | 0.001199 |
| mp_or.test | RUN | 0.139986 | 0.532426 | 0.477329 | 0.001316 | 0.001517 | 0.001433 |
| mp_same.test | RUN | 0.277698 | 0.913473 | 0.739116 | 0.001083 | 0.001265 | 0.001207 |
| mp_plus.test | RUN | 0.146095 | 0.636667 | 0.520266 | 0.001115 | 0.001366 | 0.001425 |
| mp_less.test | RUN | 0.142904 | 0.528217 | 0.453202 | 0.001412 | 0.001186 | 0.001332 |
| mp_min.test | RUN | 0.137899 | 0.494867 | 0.463022 | 0.001588 | 0.001537 | 0.001270 |
| mp_max.test | RUN | 0.140569 | 0.551107 | 0.474142 | 0.001194 | 0.001403 | 0.001150 |
| mp_similar.test | RUN | 0.143035 | 0.532940 | 0.469015 | 0.001269 | 0.001400 | 0.001294 |
| mp_map_find.test | RUN | 0.164321 | 0.999963 | 0.629739 | 0.001423 | 0.001316 | 0.001334 |
| mp_map_find_2.test | RUN | 0.152326 | 0.375152 | 0.533391 | 0.001254 | 0.001432 | 0.001167 |
| mp_map_find_3.test | RUN | 0.152225 | 0.378307 | 0.533314 | 0.001251 | 0.001345 | 0.001116 |
| mp_map_find_4.test | RUN | 0.140954 | 0.350994 | 0.480004 | 0.001336 | 0.001233 | 0.001236 |
| mp_map_contains.test | RUN | 0.149769 | 0.546891 | 0.489595 | 0.001471 | 0.001339 | 0.001385 |
| mp_map_insert.test | RUN | 0.197992 | 1.901211 | 0.882925 | 0.001262 | 0.001339 | 0.001323 |
| mp_map_replace.test | RUN | 0.264955 | 2.160682 | 1.027095 | 0.001272 | 0.001378 | 0.001185 |
| mp_map_erase.test | RUN | 0.195893 | 1.600482 | 0.849366 | 0.001164 | 0.001518 | 0.001354 |
| mp_map_update.test | RUN | 0.171432 | 1.029279 | 0.654232 | 0.001189 | 0.001440 | 0.001107 |
| mp_map_update_q.test | RUN | 0.166595 | 1.034567 | 0.652754 | 0.001389 | 0.001262 | 0.001374 |
| mp_map_keys.test | RUN | 0.166907 | 0.929855 | 0.631125 | 0.001177 | 0.001336 | 0.001322 |
| mp_is_map.test | RUN | 0.149051 | 0.556137 | 0.498140 | 0.000995 | 0.001206 | 0.001158 |
| mp_bind.test | RUN | 0.189973 | 1.688457 | 0.765226 | 0.001308 | 0.001188 | 0.001332 |
| mp_bind_q.test | RUN | 0.163869 | 1.039145 | 0.620017 | 0.001441 | 0.001435 | 0.001262 |
| mp_bind_front.test | RUN | 0.162112 | 1.119810 | 0.588958 | 0.001221 | 0.001423 | 0.001178 |
| mp_bind_back.test | RUN | 0.158704 | 1.129588 | 0.608564 | 0.001318 | 0.001267 | 0.001344 |
| mp_lambda.test | RUN | 0.386331 | 3.381369 | 1.611098 | 0.001318 | 0.000969 | 0.001321 |
| mpl.test | RUN | 0.326698 | 0.861477 | 1.264693 | 0.001261 | 0.001230 | 0.001161 |
| mpl_list.test | RUN | 0.177513 | 0.663059 | 0.578017 | 0.001488 | 0.001271 | 0.001238 |
| mpl_tuple.test | RUN | 0.177967 | 0.657788 | 0.590868 | 0.001183 | 0.001277 | 0.001218 |
| version.test | RUN | 0.089278 | 0.234298 | 0.301325 | 0.001408 | 0.001251 | 0.001264 |
| mp11_version.test | RUN | 0.109709 | 0.267870 | 0.340700 | 0.001079 | 0.001345 | 0.001204 |
| list_version.test | RUN | 0.093718 | 0.241581 | 0.304127 | 0.001179 | 0.001233 | 0.001273 |
| algorithm_version.test | RUN | 0.105046 | 0.253841 | 0.324346 | 0.001308 | 0.001449 | 0.001267 |
| integral_version.test | RUN | 0.086148 | 0.234406 | 0.288995 | 0.001214 | 0.001185 | 0.001105 |
| utility_version.test | RUN | 0.092064 | 0.238344 | 0.297150 | 0.001278 | 0.001184 | 0.001170 |
| function_version.test | RUN | 0.095176 | 0.241459 | 0.307230 | 0.001179 | 0.001463 | 0.001299 |
| map_version.test | RUN | 0.108294 | 0.252613 | 0.324280 | 0.001297 | 0.001294 | 0.001178 |
| set_version.test | RUN | 0.095004 | 0.240356 | 0.306321 | 0.001246 | 0.001280 | 0.001197 |
| bind_version.test | RUN | 0.102690 | 0.252592 | 0.324821 | 0.001336 | 0.001426 | 0.001229 |
| integer_sequence_version.test | RUN | 0.091208 | 0.234928 | 0.290609 | 0.001127 | 0.001305 | 0.000955 |
| tuple_version.test | RUN | 0.105369 | 0.255213 | 0.199221 | 0.000958 | 0.000893 | 0.000937 |
| mpl_version.test | RUN | 0.078458 | 0.173719 | 0.321631 | 0.000981 | 0.000951 | 0.000950 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.001×, 1.004× | 0.996× |
| clang | 1.090× | 1.091×, 1.090× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000757s | 0.000752s | 0.000738s | byte equality observed |
| bind_version.test | 10 | 0.000748s | 0.000745s | 0.000734s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000758s | 0.000767s | 0.000763s | byte equality observed |
| function_version.test | 10 | 0.000751s | 0.000749s | 0.000732s | byte equality observed |
| integer_sequence.test | 10 | 0.000750s | 0.000766s | 0.000740s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000762s | 0.000753s | 0.000742s | byte equality observed |
| integral.test | 10 | 0.000758s | 0.000764s | 0.000744s | byte equality observed |
| integral_version.test | 10 | 0.000757s | 0.000755s | 0.000738s | byte equality observed |
| list_version.test | 10 | 0.000761s | 0.000752s | 0.000746s | byte equality observed |
| map_version.test | 10 | 0.000757s | 0.000758s | 0.000755s | byte equality observed |
| mp11_version.test | 10 | 0.000749s | 0.000756s | 0.000785s | byte equality observed |
| mp_all.test | 10 | 0.000753s | 0.000760s | 0.000797s | byte equality observed |
| mp_all_2.test | 10 | 0.000741s | 0.000761s | 0.000833s | byte equality observed |
| mp_all_of.test | 10 | 0.000758s | 0.000760s | 0.000829s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000751s | 0.000753s | 0.000819s | byte equality observed |
| mp_and.test | 10 | 0.000748s | 0.000757s | 0.000797s | byte equality observed |
| mp_any.test | 10 | 0.000753s | 0.000772s | 0.000841s | byte equality observed |
| mp_any_2.test | 10 | 0.000759s | 0.000762s | 0.000813s | byte equality observed |
| mp_any_of.test | 10 | 0.000760s | 0.000755s | 0.000842s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000774s | 0.000766s | 0.000846s | byte equality observed |
| mp_append.test | 10 | 0.000807s | 0.000772s | 0.000811s | byte equality observed |
| mp_append_2.test | 10 | 0.000839s | 0.000778s | 0.000822s | byte equality observed |
| mp_append_3.test | 10 | 0.000377s | 0.000358s | 0.000780s | byte equality observed |
| mp_append_sf.test | 10 | 0.000804s | 0.000762s | 0.000824s | byte equality observed |
| mp_apply_q.test | 10 | 0.000815s | 0.000764s | 0.000820s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000808s | 0.000762s | 0.000842s | byte equality observed |
| mp_assign.test | 10 | 0.000819s | 0.000761s | 0.000790s | byte equality observed |
| mp_assign_2.test | 10 | 0.000374s | 0.000363s | 0.000818s | byte equality observed |
| mp_at.test | 10 | 0.000818s | 0.000765s | 0.000783s | byte equality observed |
| mp_at_2.test | 10 | 0.000374s | 0.000363s | 0.000853s | byte equality observed |
| mp_at_sf.test | 10 | 0.000817s | 0.000802s | 0.000788s | byte equality observed |
| mp_back.test | 10 | 0.000818s | 0.000804s | 0.000844s | byte equality observed |
| mp_back_2.test | 10 | 0.000369s | 0.000376s | 0.000809s | byte equality observed |
| mp_bind.test | 10 | 0.000814s | 0.000808s | 0.000792s | byte equality observed |
| mp_bind_back.test | 10 | 0.000816s | 0.000850s | 0.000820s | byte equality observed |
| mp_bind_front.test | 10 | 0.000795s | 0.000825s | 0.000820s | byte equality observed |
| mp_bind_q.test | 10 | 0.000833s | 0.000833s | 0.000811s | byte equality observed |
| mp_clear.test | 10 | 0.000811s | 0.000822s | 0.000796s | byte equality observed |
| mp_clear_2.test | 10 | 0.000377s | 0.000381s | 0.000791s | byte equality observed |
| mp_compose.test | 10 | 0.000813s | 0.000847s | 0.000831s | byte equality observed |
| mp_cond.test | 10 | 0.000836s | 0.000835s | 0.000828s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000823s | 0.000834s | 0.000810s | byte equality observed |
| mp_contains.test | 10 | 0.000825s | 0.000821s | 0.000844s | byte equality observed |
| mp_copy_if.test | 10 | 0.000817s | 0.000825s | 0.000821s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000832s | 0.000809s | 0.000799s | byte equality observed |
| mp_count.test | 10 | 0.000829s | 0.000837s | 0.000825s | byte equality observed |
| mp_count_if.test | 10 | 0.000818s | 0.000830s | 0.000840s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000802s | 0.000826s | 0.000804s | byte equality observed |
| mp_defer.test | 10 | 0.000822s | 0.000838s | 0.000816s | byte equality observed |
| mp_drop.test | 10 | 0.000808s | 0.000830s | 0.000787s | byte equality observed |
| mp_drop_2.test | 10 | 0.000376s | 0.000384s | 0.000827s | byte equality observed |
| mp_empty.test | 10 | 0.000800s | 0.000837s | 0.000805s | byte equality observed |
| mp_empty_2.test | 10 | 0.000371s | 0.000369s | 0.000789s | byte equality observed |
| mp_erase.test | 10 | 0.000823s | 0.000825s | 0.000817s | byte equality observed |
| mp_erase_2.test | 10 | 0.000363s | 0.000375s | 0.000853s | byte equality observed |
| mp_eval_if.test | 10 | 0.000821s | 0.000818s | 0.000823s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000837s | 0.000827s | 0.000827s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000799s | 0.000842s | 0.000804s | byte equality observed |
| mp_eval_or.test | 10 | 0.000814s | 0.000829s | 0.000830s | byte equality observed |
| mp_fill.test | 10 | 0.000830s | 0.000813s | 0.000811s | byte equality observed |
| mp_fill_2.test | 10 | 0.000373s | 0.000370s | 0.000819s | byte equality observed |
| mp_filter.test | 10 | 0.000812s | 0.000828s | 0.000809s | byte equality observed |
| mp_find.test | 10 | 0.000813s | 0.000822s | 0.000815s | byte equality observed |
| mp_find_if.test | 10 | 0.000820s | 0.000827s | 0.000840s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000808s | 0.000822s | 0.000827s | byte equality observed |
| mp_flatten.test | 10 | 0.000828s | 0.000841s | 0.000823s | byte equality observed |
| mp_fold.test | 10 | 0.000849s | 0.000815s | 0.000824s | byte equality observed |
| mp_fold_q.test | 10 | 0.000832s | 0.000801s | 0.000812s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000849s | 0.000832s | 0.000807s | byte equality observed |
| mp_for_each.test | 10 | 0.000834s | 0.000813s | 0.000801s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000822s | 0.000805s | 0.000819s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000830s | 0.000845s | 0.000811s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000828s | 0.000816s | 0.000826s | byte equality observed |
| mp_front.test | 10 | 0.000810s | 0.000827s | 0.000815s | byte equality observed |
| mp_front_2.test | 10 | 0.000373s | 0.000375s | 0.000789s | byte equality observed |
| mp_identity.test | 10 | 0.000826s | 0.000818s | 0.000812s | byte equality observed |
| mp_if.test | 10 | 0.000803s | 0.000805s | 0.000842s | byte equality observed |
| mp_if_sf.test | 10 | 0.000818s | 0.000812s | 0.000816s | byte equality observed |
| mp_inherit.test | 10 | 0.000790s | 0.000813s | 0.000824s | byte equality observed |
| mp_insert.test | 10 | 0.000831s | 0.000816s | 0.000820s | byte equality observed |
| mp_insert_2.test | 10 | 0.000375s | 0.000378s | 0.000786s | byte equality observed |
| mp_intersperse.test | 10 | 0.000817s | 0.000815s | 0.000803s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000830s | 0.000808s | 0.000808s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000821s | 0.000819s | 0.000838s | byte equality observed |
| mp_iota.test | 10 | 0.000828s | 0.000817s | 0.000850s | byte equality observed |
| mp_iota_2.test | 10 | 0.000820s | 0.000828s | 0.000814s | byte equality observed |
| mp_is_list.test | 10 | 0.000815s | 0.000818s | 0.000833s | byte equality observed |
| mp_is_map.test | 10 | 0.000817s | 0.000792s | 0.000806s | byte equality observed |
| mp_is_set.test | 10 | 0.000819s | 0.000816s | 0.000840s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000819s | 0.000806s | 0.000832s | byte equality observed |
| mp_iterate.test | 10 | 0.000804s | 0.000850s | 0.000832s | byte equality observed |
| mp_join.test | 10 | 0.000814s | 0.000837s | 0.000825s | byte equality observed |
| mp_lambda.test | 10 | 0.000856s | 0.000833s | 0.000817s | byte equality observed |
| mp_less.test | 10 | 0.000834s | 0.000829s | 0.000811s | byte equality observed |
| mp_list_c.test | 10 | 0.000823s | 0.000825s | 0.000818s | byte equality observed |
| mp_list_v.test | 10 | 0.000380s | 0.000370s | 0.000821s | byte equality observed |
| mp_map_contains.test | 10 | 0.000796s | 0.000810s | 0.000816s | byte equality observed |
| mp_map_erase.test | 10 | 0.000796s | 0.000833s | 0.000831s | byte equality observed |
| mp_map_find.test | 10 | 0.000812s | 0.000815s | 0.000812s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000806s | 0.000816s | 0.000850s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000835s | 0.000830s | 0.000818s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000821s | 0.000824s | 0.000807s | byte equality observed |
| mp_map_insert.test | 10 | 0.000825s | 0.000848s | 0.000810s | byte equality observed |
| mp_map_keys.test | 10 | 0.000820s | 0.000867s | 0.000805s | byte equality observed |
| mp_map_replace.test | 10 | 0.000827s | 0.000851s | 0.000830s | byte equality observed |
| mp_map_update.test | 10 | 0.000812s | 0.000830s | 0.000811s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000799s | 0.000817s | 0.000816s | byte equality observed |
| mp_max.test | 10 | 0.000813s | 0.000810s | 0.000811s | byte equality observed |
| mp_max_element.test | 10 | 0.000818s | 0.000794s | 0.000795s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000369s | 0.000378s | 0.000799s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000816s | 0.000818s | 0.000825s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000378s | 0.000373s | 0.000821s | byte equality observed |
| mp_min.test | 10 | 0.000832s | 0.000846s | 0.000813s | byte equality observed |
| mp_min_element.test | 10 | 0.000815s | 0.000815s | 0.000807s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000374s | 0.000376s | 0.000783s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000816s | 0.000810s | 0.000808s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000373s | 0.000376s | 0.000806s | byte equality observed |
| mp_none_of.test | 10 | 0.000802s | 0.000819s | 0.000810s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000820s | 0.000825s | 0.000829s | byte equality observed |
| mp_not_fn.test | 10 | 0.000816s | 0.000837s | 0.000833s | byte equality observed |
| mp_nth_element.test | 10 | 0.000834s | 0.000825s | 0.000825s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000828s | 0.000850s | 0.000803s | byte equality observed |
| mp_or.test | 10 | 0.000834s | 0.000847s | 0.000817s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000829s | 0.000845s | 0.000814s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000824s | 0.000821s | 0.000811s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000837s | 0.000785s | 0.000851s | byte equality observed |
| mp_partition.test | 10 | 0.000831s | 0.000814s | 0.000827s | byte equality observed |
| mp_partition_q.test | 10 | 0.000846s | 0.000844s | 0.000837s | byte equality observed |
| mp_plus.test | 10 | 0.000828s | 0.000839s | 0.000831s | byte equality observed |
| mp_pop_back.test | 10 | 0.000837s | 0.000811s | 0.000830s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000373s | 0.000374s | 0.000779s | byte equality observed |
| mp_pop_front.test | 10 | 0.000815s | 0.000815s | 0.000796s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000377s | 0.000378s | 0.000790s | byte equality observed |
| mp_power_set.test | 10 | 0.000807s | 0.000851s | 0.000801s | byte equality observed |
| mp_product.test | 10 | 0.000818s | 0.000827s | 0.000808s | byte equality observed |
| mp_push_back.test | 10 | 0.000807s | 0.000801s | 0.000803s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000374s | 0.000381s | 0.000801s | byte equality observed |
| mp_push_front.test | 10 | 0.000799s | 0.000824s | 0.000792s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000377s | 0.000363s | 0.000801s | byte equality observed |
| mp_quote.test | 10 | 0.000814s | 0.000828s | 0.000815s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000831s | 0.000809s | 0.000822s | byte equality observed |
| mp_remove.test | 10 | 0.000812s | 0.000830s | 0.000815s | byte equality observed |
| mp_remove_if.test | 10 | 0.000822s | 0.000836s | 0.000823s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000806s | 0.000815s | 0.000794s | byte equality observed |
| mp_rename.test | 10 | 0.000822s | 0.000817s | 0.000803s | byte equality observed |
| mp_rename_2.test | 10 | 0.000370s | 0.000378s | 0.000824s | byte equality observed |
| mp_rename_v.test | 10 | 0.000366s | 0.000373s | 0.000810s | byte equality observed |
| mp_repeat.test | 10 | 0.000811s | 0.000812s | 0.000825s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000372s | 0.000373s | 0.000817s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000832s | 0.000802s | 0.000822s | byte equality observed |
| mp_replace.test | 10 | 0.000825s | 0.000815s | 0.000819s | byte equality observed |
| mp_replace_at.test | 10 | 0.000839s | 0.000821s | 0.000835s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000832s | 0.000835s | 0.000795s | byte equality observed |
| mp_replace_front.test | 10 | 0.000825s | 0.000840s | 0.000800s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000374s | 0.000376s | 0.000779s | byte equality observed |
| mp_replace_if.test | 10 | 0.000830s | 0.000797s | 0.000815s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000817s | 0.000833s | 0.000830s | byte equality observed |
| mp_replace_second.test | 10 | 0.000810s | 0.000802s | 0.000806s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000370s | 0.000377s | 0.000810s | byte equality observed |
| mp_replace_third.test | 10 | 0.000803s | 0.000827s | 0.000811s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000374s | 0.000366s | 0.000808s | byte equality observed |
| mp_reverse.test | 10 | 0.000838s | 0.000832s | 0.000822s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000822s | 0.000809s | 0.000826s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000818s | 0.000874s | 0.000818s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000832s | 0.000809s | 0.000817s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000817s | 0.000819s | 0.000817s | byte equality observed |
| mp_same.test | 10 | 0.000827s | 0.000852s | 0.000816s | byte equality observed |
| mp_second.test | 10 | 0.000812s | 0.000818s | 0.000819s | byte equality observed |
| mp_second_2.test | 10 | 0.000373s | 0.000377s | 0.000793s | byte equality observed |
| mp_set_contains.test | 10 | 0.000802s | 0.000796s | 0.000814s | byte equality observed |
| mp_set_difference.test | 10 | 0.000802s | 0.000835s | 0.000830s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000808s | 0.000830s | 0.000836s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000807s | 0.000832s | 0.000820s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000833s | 0.000828s | 0.000810s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000819s | 0.000815s | 0.000832s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000810s | 0.000821s | 0.000826s | byte equality observed |
| mp_set_union.test | 10 | 0.000818s | 0.000825s | 0.000812s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000829s | 0.000835s | 0.000809s | byte equality observed |
| mp_similar.test | 10 | 0.000833s | 0.000828s | 0.000815s | byte equality observed |
| mp_size.test | 10 | 0.000823s | 0.000811s | 0.000812s | byte equality observed |
| mp_size_2.test | 10 | 0.000375s | 0.000375s | 0.000784s | byte equality observed |
| mp_slice.test | 10 | 0.000831s | 0.000827s | 0.000829s | byte equality observed |
| mp_slice_2.test | 10 | 0.000372s | 0.000374s | 0.000809s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000853s | 0.000840s | 0.000817s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000835s | 0.000842s | 0.000843s | byte equality observed |
| mp_sort.test | 10 | 0.000825s | 0.000826s | 0.000832s | byte equality observed |
| mp_sort_q.test | 10 | 0.000819s | 0.000841s | 0.000802s | byte equality observed |
| mp_split.test | 10 | 0.000842s | 0.000829s | 0.000819s | byte equality observed |
| mp_starts_with.test | 10 | 0.000830s | 0.000830s | 0.000834s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000809s | 0.000860s | 0.000807s | byte equality observed |
| mp_take.test | 10 | 0.000806s | 0.000865s | 0.000816s | byte equality observed |
| mp_take_2.test | 10 | 0.000375s | 0.000374s | 0.000812s | byte equality observed |
| mp_third.test | 10 | 0.000805s | 0.000827s | 0.000825s | byte equality observed |
| mp_third_2.test | 10 | 0.000372s | 0.000374s | 0.000828s | byte equality observed |
| mp_transform.test | 10 | 0.000830s | 0.000828s | 0.000806s | byte equality observed |
| mp_transform_2.test | 10 | 0.000787s | 0.000799s | 0.000808s | byte equality observed |
| mp_transform_front.test | 10 | 0.000812s | 0.000837s | 0.000814s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000381s | 0.000364s | 0.000817s | byte equality observed |
| mp_transform_if.test | 10 | 0.000838s | 0.000824s | 0.000802s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000833s | 0.000827s | 0.000825s | byte equality observed |
| mp_transform_q.test | 10 | 0.000853s | 0.000835s | 0.000827s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000816s | 0.000836s | 0.000804s | byte equality observed |
| mp_transform_second.test | 10 | 0.000813s | 0.000842s | 0.000831s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000373s | 0.000365s | 0.000805s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000811s | 0.000835s | 0.000817s | byte equality observed |
| mp_transform_third.test | 10 | 0.000831s | 0.000832s | 0.000837s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000374s | 0.000372s | 0.000818s | byte equality observed |
| mp_unique.test | 10 | 0.000808s | 0.000810s | 0.000817s | byte equality observed |
| mp_unique_if.test | 10 | 0.000826s | 0.000815s | 0.000800s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000842s | 0.000826s | 0.000797s | byte equality observed |
| mp_valid.test | 10 | 0.000834s | 0.000807s | 0.000810s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000829s | 0.000805s | 0.000830s | byte equality observed |
| mp_value.test | 10 | 0.000368s | 0.000370s | 0.000843s | byte equality observed |
| mp_with_index.test | 10 | 0.001113s | 0.001076s | 0.001024s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000373s | 0.000374s | 0.000793s | byte equality observed |
| mpl.test | 10 | 0.000836s | 0.000822s | 0.000829s | byte equality observed |
| mpl_list.test | 10 | 0.000806s | 0.000848s | 0.000835s | byte equality observed |
| mpl_tuple.test | 10 | 0.000820s | 0.000824s | 0.000826s | byte equality observed |
| mpl_version.test | 10 | 0.000818s | 0.000815s | 0.000821s | byte equality observed |
| set_version.test | 10 | 0.000827s | 0.000801s | 0.000834s | byte equality observed |
| tuple_apply.test | 10 | 0.000821s | 0.000833s | 0.000809s | byte equality observed |
| tuple_for_each.test | 10 | 0.000823s | 0.000816s | 0.000811s | byte equality observed |
| tuple_transform.test | 10 | 0.000822s | 0.000812s | 0.000831s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000816s | 0.000804s | 0.000827s | byte equality observed |
| tuple_version.test | 10 | 0.000822s | 0.000813s | 0.000826s | byte equality observed |
| utility_version.test | 10 | 0.000809s | 0.000823s | 0.000841s | byte equality observed |
| version.test | 10 | 0.000817s | 0.000786s | 0.000806s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
