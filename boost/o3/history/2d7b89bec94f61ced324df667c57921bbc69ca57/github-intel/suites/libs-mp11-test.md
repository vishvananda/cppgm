# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029088 | 0.059211 | 0.093180 | — | — | — |
| complex_h.test | COMPILE | 0.117012 | 0.244473 | 0.350287 | — | — | — |
| mp_size.test | RUN | 0.140117 | 0.855992 | 0.491837 | 0.001286 | 0.001370 | 0.001019 |
| mp_size_2.test | RUN | 0.012971 | 0.029413 | 0.042758 | 0.000449 | 0.000538 | 0.001295 |
| mp_empty.test | RUN | 0.130948 | 0.531345 | 0.463743 | 0.001250 | 0.001389 | 0.001386 |
| mp_empty_2.test | RUN | 0.012623 | 0.030181 | 0.043915 | 0.000508 | 0.000482 | 0.001279 |
| mp_assign.test | RUN | 0.154055 | 1.112148 | 0.597299 | 0.001184 | 0.001359 | 0.001314 |
| mp_assign_2.test | RUN | 0.012766 | 0.029914 | 0.045153 | 0.000453 | 0.000550 | 0.001358 |
| mp_clear.test | RUN | 0.131912 | 0.476137 | 0.448600 | 0.001129 | 0.001294 | 0.001355 |
| mp_clear_2.test | RUN | 0.012356 | 0.030595 | 0.045304 | 0.000475 | 0.000553 | 0.001450 |
| mp_front.test | RUN | 0.140366 | 0.761181 | 0.524933 | 0.001282 | 0.001434 | 0.001180 |
| mp_front_2.test | RUN | 0.012042 | 0.028497 | 0.045614 | 0.000448 | 0.000503 | 0.001365 |
| mp_pop_front.test | RUN | 0.138605 | 0.799004 | 0.526982 | 0.001183 | 0.001236 | 0.001404 |
| mp_pop_front_2.test | RUN | 0.012005 | 0.028276 | 0.044679 | 0.000452 | 0.000546 | 0.001385 |
| mp_second.test | RUN | 0.141918 | 0.503793 | 0.487495 | 0.001252 | 0.001212 | 0.001226 |
| mp_second_2.test | RUN | 0.013242 | 0.029908 | 0.044756 | 0.000486 | 0.000533 | 0.001407 |
| mp_third.test | RUN | 0.126744 | 0.460145 | 0.462542 | 0.001215 | 0.001274 | 0.001300 |
| mp_third_2.test | RUN | 0.012530 | 0.030470 | 0.041811 | 0.000509 | 0.000482 | 0.001120 |
| mp_push_front.test | RUN | 0.174464 | 1.715218 | 0.864656 | 0.001255 | 0.001098 | 0.001387 |
| mp_push_front_2.test | RUN | 0.013104 | 0.029174 | 0.044210 | 0.000493 | 0.000582 | 0.001152 |
| mp_push_back.test | RUN | 0.184044 | 1.712831 | 0.844891 | 0.001175 | 0.001306 | 0.001400 |
| mp_push_back_2.test | RUN | 0.011800 | 0.030623 | 0.044954 | 0.000470 | 0.000637 | 0.001451 |
| mp_rename.test | RUN | 0.169225 | 1.573184 | 0.738463 | 0.001233 | 0.001280 | 0.001423 |
| mp_rename_2.test | RUN | 0.012279 | 0.029998 | 0.046472 | 0.000490 | 0.000567 | 0.001310 |
| mp_append.test | RUN | 0.177518 | 1.788275 | 0.805197 | 0.001174 | 0.001435 | 0.001374 |
| mp_append_2.test | RUN | 0.413732 | 4.012600 | 1.084210 | 0.001296 | 0.001368 | 0.001173 |
| mp_append_3.test | RUN | 0.011125 | 0.029951 | 0.045140 | 0.000488 | 0.000551 | 0.001317 |
| mp_append_sf.test | RUN | 0.129521 | 0.430845 | 0.437888 | 0.001148 | 0.001303 | 0.001548 |
| mp_replace_front.test | RUN | 0.166587 | 1.272180 | 0.663409 | 0.001214 | 0.001490 | 0.001278 |
| mp_replace_front_2.test | RUN | 0.011980 | 0.029436 | 0.047395 | 0.000419 | 0.000520 | 0.001392 |
| mp_replace_second.test | RUN | 0.153700 | 0.810486 | 0.595670 | 0.001445 | 0.001364 | 0.001368 |
| mp_replace_second_2.test | RUN | 0.012183 | 0.030390 | 0.045437 | 0.000504 | 0.000577 | 0.001408 |
| mp_replace_third.test | RUN | 0.147552 | 0.662632 | 0.546055 | 0.001213 | 0.001222 | 0.001380 |
| mp_replace_third_2.test | RUN | 0.013539 | 0.027495 | 0.044353 | 0.000502 | 0.000524 | 0.001211 |
| mp_apply_q.test | RUN | 0.169811 | 1.565811 | 0.720583 | 0.001148 | 0.001387 | 0.001235 |
| mp_apply_q_sf.test | RUN | 0.132726 | 0.437806 | 0.431939 | 0.001115 | 0.001252 | 0.001328 |
| mp_is_list.test | RUN | 0.132684 | 0.527241 | 0.460723 | 0.001155 | 0.001281 | 0.001417 |
| mp_list_c.test | RUN | 0.134350 | 0.637812 | 0.513381 | 0.001107 | 0.001356 | 0.001267 |
| mp_transform_front.test | RUN | 0.155009 | 1.259884 | 0.623989 | 0.001100 | 0.001355 | 0.001351 |
| mp_transform_front_2.test | RUN | 0.012658 | 0.030223 | 0.046262 | 0.000394 | 0.000516 | 0.001251 |
| mp_transform_second.test | RUN | 0.146046 | 1.081970 | 0.581019 | 0.001292 | 0.001174 | 0.001191 |
| mp_transform_second_2.test | RUN | 0.012614 | 0.029955 | 0.044351 | 0.000499 | 0.000550 | 0.001304 |
| mp_transform_third.test | RUN | 0.142804 | 0.822206 | 0.522806 | 0.001356 | 0.001318 | 0.001267 |
| mp_transform_third_2.test | RUN | 0.010665 | 0.029441 | 0.042290 | 0.000477 | 0.000526 | 0.001234 |
| mp_list_v.test | RUN | 0.012039 | 0.029434 | 0.043901 | 0.000558 | 0.000498 | 0.001312 |
| mp_rename_v.test | RUN | 0.012192 | 0.029800 | 0.042338 | 0.000516 | 0.000512 | 0.001229 |
| mp_is_value_list.test | RUN | 0.122262 | 0.325138 | 0.425847 | 0.001242 | 0.001225 | 0.001370 |
| mp_transform.test | RUN | 0.334143 | 2.716958 | 1.353879 | 0.001481 | 0.001175 | 0.001342 |
| mp_transform_2.test | RUN | 0.127433 | 0.287894 | 0.386688 | 0.001144 | 0.001266 | 0.001387 |
| mp_transform_q.test | RUN | 0.323892 | 2.562223 | 1.329665 | 0.001202 | 0.001281 | 0.001471 |
| mp_transform_q_2.test | RUN | 0.329576 | 0.807778 | 1.714345 | 0.001192 | 0.001263 | 0.001158 |
| mp_transform_sf.test | RUN | 0.139335 | 0.444081 | 0.471907 | 0.001207 | 0.001225 | 0.001382 |
| mp_transform_if.test | RUN | 0.177848 | 1.278839 | 0.717623 | 0.001291 | 0.001319 | 0.001327 |
| mp_transform_if_q.test | RUN | 0.174586 | 1.276476 | 0.729219 | 0.001208 | 0.001298 | 0.001264 |
| mp_filter.test | RUN | 0.152614 | 0.738273 | 0.536124 | 0.001171 | 0.001398 | 0.001151 |
| mp_fill.test | RUN | 0.144952 | 0.562772 | 0.513768 | 0.001143 | 0.001358 | 0.001342 |
| mp_fill_2.test | RUN | 0.022366 | 0.045677 | 0.074436 | 0.000478 | 0.000516 | 0.001320 |
| mp_count.test | RUN | 0.275510 | 1.369791 | 0.782547 | 0.001448 | 0.001357 | 0.001269 |
| mp_count_if.test | RUN | 0.284453 | 1.377985 | 0.867803 | 0.001334 | 0.001288 | 0.001208 |
| mp_count_if_q.test | RUN | 0.150937 | 0.898494 | 0.492881 | 0.001085 | 0.001144 | 0.001240 |
| mp_contains.test | RUN | 0.139853 | 0.542354 | 0.462003 | 0.001088 | 0.001357 | 0.001212 |
| mp_starts_with.test | RUN | 0.140626 | 0.545988 | 0.485127 | 0.001183 | 0.001353 | 0.001256 |
| mp_starts_with_sf.test | RUN | 0.137858 | 0.452682 | 0.451649 | 0.001107 | 0.001099 | 0.001416 |
| mp_repeat.test | RUN | 0.212492 | 2.260694 | 0.919557 | 0.001206 | 0.001234 | 0.001329 |
| mp_repeat_2.test | RUN | 0.021790 | 0.044957 | 0.074728 | 0.000502 | 0.000598 | 0.001505 |
| mp_repeat_3.test | RUN | 0.177105 | 0.290299 | 0.450218 | 0.001308 | 0.001267 | 0.001379 |
| mp_product.test | RUN | 0.163049 | 1.372373 | 0.680990 | 0.001149 | 0.001469 | 0.001322 |
| mp_drop.test | RUN | 0.184826 | 1.702711 | 0.751027 | 0.001200 | 0.001410 | 0.001486 |
| mp_drop_2.test | RUN | 0.021878 | 0.046543 | 0.075352 | 0.000502 | 0.000521 | 0.001535 |
| mp_iota.test | RUN | 0.171864 | 1.426733 | 0.679586 | 0.001393 | 0.001255 | 0.001492 |
| mp_iota_2.test | RUN | 0.187531 | 1.748624 | 0.778006 | 0.001187 | 0.001454 | 0.001268 |
| mp_at.test | RUN | 0.149490 | 0.742291 | 0.554711 | 0.001160 | 0.001359 | 0.001506 |
| mp_at_2.test | RUN | 0.021590 | 0.047092 | 0.076493 | 0.000529 | 0.000556 | 0.001521 |
| mp_at_sf.test | RUN | 0.141673 | 0.456412 | 0.463815 | 0.001213 | 0.001370 | 0.001334 |
| mp_take.test | RUN | 0.242774 | 2.259240 | 0.939492 | 0.001408 | 0.001335 | 0.001562 |
| mp_take_2.test | RUN | 0.021646 | 0.044782 | 0.072475 | 0.000486 | 0.000466 | 0.001229 |
| mp_slice.test | RUN | 0.291175 | 2.290112 | 1.170686 | 0.001216 | 0.001392 | 0.001410 |
| mp_slice_2.test | RUN | 0.021325 | 0.042315 | 0.074771 | 0.000549 | 0.000566 | 0.001468 |
| mp_replace.test | RUN | 0.175894 | 1.153212 | 0.751390 | 0.001164 | 0.001334 | 0.001501 |
| mp_replace_if.test | RUN | 0.164778 | 1.015355 | 0.690812 | 0.001438 | 0.001297 | 0.001234 |
| mp_replace_if_q.test | RUN | 0.170423 | 1.024753 | 0.696312 | 0.001157 | 0.001400 | 0.001537 |
| mp_copy_if.test | RUN | 0.171092 | 1.414141 | 0.662536 | 0.001173 | 0.001387 | 0.001546 |
| mp_copy_if_q.test | RUN | 0.172134 | 1.444714 | 0.651094 | 0.001221 | 0.001232 | 0.001527 |
| mp_remove.test | RUN | 0.164589 | 0.961892 | 0.661525 | 0.001254 | 0.001336 | 0.001200 |
| mp_remove_if.test | RUN | 0.173159 | 1.529847 | 0.691694 | 0.001289 | 0.001227 | 0.001338 |
| mp_remove_if_q.test | RUN | 0.179620 | 1.513245 | 0.695724 | 0.001331 | 0.001267 | 0.001378 |
| mp_partition.test | RUN | 0.176888 | 1.407472 | 0.740540 | 0.001230 | 0.001189 | 0.001533 |
| mp_partition_q.test | RUN | 0.171580 | 1.425124 | 0.750489 | 0.001270 | 0.001178 | 0.001184 |
| mp_sort.test | RUN | 0.163251 | 1.019042 | 0.657540 | 0.001199 | 0.001425 | 0.001336 |
| mp_sort_q.test | RUN | 0.164808 | 1.010993 | 0.658280 | 0.001434 | 0.001324 | 0.001406 |
| mp_find.test | RUN | 0.155620 | 1.088445 | 0.559616 | 0.001151 | 0.001272 | 0.001209 |
| mp_find_if.test | RUN | 0.151674 | 1.000375 | 0.529875 | 0.001195 | 0.001280 | 0.001190 |
| mp_find_if_q.test | RUN | 0.166548 | 1.121411 | 0.660072 | 0.001239 | 0.001291 | 0.001561 |
| mp_reverse.test | RUN | 0.339448 | 3.014961 | 1.317378 | 0.001229 | 0.001236 | 0.001244 |
| mp_fold.test | RUN | 0.622213 | 2.369725 | 3.367696 | 0.001225 | 0.001068 | 0.001334 |
| mp_fold_q.test | RUN | 0.157112 | 0.996913 | 0.618624 | 0.001484 | 0.001426 | 0.001312 |
| mp_fold_q_sf.test | RUN | 0.139332 | 0.465572 | 0.486824 | 0.001191 | 0.001309 | 0.001444 |
| mp_reverse_fold.test | RUN | 0.286618 | 2.235557 | 0.897915 | 0.001260 | 0.001230 | 0.001450 |
| mp_reverse_fold_q.test | RUN | 0.165886 | 1.213053 | 0.670263 | 0.001188 | 0.001265 | 0.001237 |
| mp_unique.test | RUN | 0.162153 | 1.103999 | 0.649489 | 0.001163 | 0.001328 | 0.001574 |
| mp_unique_if.test | RUN | 0.290908 | 2.341096 | 1.042266 | 0.001152 | 0.001461 | 0.001357 |
| mp_unique_if_q.test | RUN | 0.264755 | 2.263843 | 0.836743 | 0.001344 | 0.001292 | 0.001365 |
| mp_all_of.test | RUN | 0.389049 | 1.222631 | 1.088945 | 0.001273 | 0.001330 | 0.001420 |
| mp_all_of_q.test | RUN | 0.138908 | 0.532782 | 0.486042 | 0.001072 | 0.001597 | 0.001374 |
| mp_any_of.test | RUN | 0.391412 | 1.300696 | 1.060150 | 0.001246 | 0.001317 | 0.001455 |
| mp_any_of_q.test | RUN | 0.142318 | 0.514252 | 0.451013 | 0.001346 | 0.001321 | 0.001461 |
| mp_none_of.test | RUN | 0.397543 | 1.284691 | 1.071199 | 0.001286 | 0.001279 | 0.001476 |
| mp_none_of_q.test | RUN | 0.138685 | 0.511546 | 0.459595 | 0.001260 | 0.001325 | 0.001335 |
| mp_replace_at.test | RUN | 0.175119 | 1.088123 | 0.737740 | 0.001294 | 0.001279 | 0.001358 |
| mp_replace_at_c.test | RUN | 0.178013 | 1.114741 | 0.743807 | 0.001213 | 0.001278 | 0.001262 |
| mp_for_each.test | RUN | 0.158317 | 0.717909 | 0.762663 | 0.001113 | 0.001258 | 0.001344 |
| mp_insert.test | RUN | 0.277828 | 2.242172 | 1.076958 | 0.001257 | 0.001238 | 0.001399 |
| mp_insert_2.test | RUN | 0.022635 | 0.047035 | 0.070927 | 0.000529 | 0.000506 | 0.001198 |
| mp_erase.test | RUN | 0.296302 | 2.424591 | 1.240535 | 0.001273 | 0.001378 | 0.001276 |
| mp_erase_2.test | RUN | 0.021896 | 0.046865 | 0.074525 | 0.000557 | 0.000509 | 0.001309 |
| mp_with_index.test | RUN | 0.395855 | 4.820999 | 2.745771 | 0.001628 | 0.001788 | 0.001656 |
| mp_with_index_cx.test | RUN | 0.002819 | 0.014263 | 0.023040 | 0.000555 | 0.000553 | 0.001338 |
| mp_from_sequence.test | RUN | 0.176663 | 1.272859 | 0.703473 | 0.001231 | 0.001244 | 0.001244 |
| mp_from_sequence_2.test | RUN | 0.184275 | 1.473307 | 0.767129 | 0.001182 | 0.001276 | 0.001321 |
| mp_from_sequence_3.test | RUN | 0.152313 | 0.643306 | 0.527938 | 0.001175 | 0.001269 | 0.001194 |
| mp_min_element.test | RUN | 0.149777 | 0.582235 | 0.502117 | 0.001344 | 0.001293 | 0.001367 |
| mp_min_element_2.test | RUN | 0.020718 | 0.047176 | 0.074521 | 0.000549 | 0.000488 | 0.001393 |
| mp_min_element_q.test | RUN | 0.144516 | 0.584117 | 0.498831 | 0.001278 | 0.001157 | 0.001375 |
| mp_min_element_q_2.test | RUN | 0.023081 | 0.046651 | 0.073775 | 0.000539 | 0.000510 | 0.001494 |
| mp_max_element.test | RUN | 0.146105 | 0.579680 | 0.486886 | 0.001301 | 0.001386 | 0.001392 |
| mp_max_element_2.test | RUN | 0.021065 | 0.045877 | 0.073310 | 0.000516 | 0.000491 | 0.000942 |
| mp_max_element_q.test | RUN | 0.145287 | 0.592775 | 0.501287 | 0.001234 | 0.001476 | 0.001355 |
| mp_max_element_q_2.test | RUN | 0.022894 | 0.046425 | 0.072442 | 0.000509 | 0.000586 | 0.001307 |
| mp_nth_element.test | RUN | 0.165875 | 0.849692 | 0.626772 | 0.001446 | 0.001428 | 0.001257 |
| mp_nth_element_q.test | RUN | 0.159596 | 0.821136 | 0.615813 | 0.001144 | 0.001337 | 0.001333 |
| mp_back.test | RUN | 0.157843 | 0.684100 | 0.573700 | 0.001177 | 0.001242 | 0.001360 |
| mp_back_2.test | RUN | 0.022324 | 0.046592 | 0.075742 | 0.000453 | 0.000454 | 0.000992 |
| mp_pop_back.test | RUN | 0.459955 | 4.655267 | 1.238662 | 0.001360 | 0.001228 | 0.001500 |
| mp_pop_back_2.test | RUN | 0.022365 | 0.046619 | 0.073245 | 0.000520 | 0.000559 | 0.001346 |
| mp_flatten.test | RUN | 0.187714 | 1.641660 | 0.824046 | 0.001225 | 0.001366 | 0.001583 |
| mp_rotate_left.test | RUN | 0.184929 | 1.749360 | 0.810887 | 0.001145 | 0.001342 | 0.001210 |
| mp_rotate_right.test | RUN | 0.190254 | 1.758855 | 0.826696 | 0.001316 | 0.001276 | 0.001434 |
| mp_power_set.test | RUN | 0.185878 | 1.699077 | 0.823097 | 0.001239 | 0.001416 | 0.001027 |
| mp_partial_sum.test | RUN | 0.254353 | 2.240619 | 0.935720 | 0.001196 | 0.001498 | 0.001362 |
| mp_iterate.test | RUN | 0.167284 | 0.665819 | 0.646149 | 0.001177 | 0.001310 | 0.001140 |
| mp_pairwise_fold.test | RUN | 0.184283 | 1.564348 | 0.826828 | 0.001158 | 0.001280 | 0.001478 |
| mp_pairwise_fold_q.test | RUN | 0.141918 | 0.444400 | 0.473558 | 0.001227 | 0.001366 | 0.001482 |
| mp_sliding_fold.test | RUN | 0.373107 | 3.012711 | 1.573116 | 0.001139 | 0.001409 | 0.001181 |
| mp_sliding_fold_q.test | RUN | 0.363043 | 3.006907 | 1.580345 | 0.001340 | 0.001361 | 0.001187 |
| mp_intersperse.test | RUN | 0.172383 | 1.108749 | 0.715273 | 0.001225 | 0.001406 | 0.001360 |
| mp_split.test | RUN | 0.254397 | 2.111783 | 1.010965 | 0.001233 | 0.001270 | 0.001276 |
| mp_join.test | RUN | 0.196090 | 1.797486 | 0.904393 | 0.001414 | 0.001239 | 0.001568 |
| integral.test | RUN | 0.146128 | 0.782707 | 0.543728 | 0.001280 | 0.001530 | 0.001375 |
| mp_value.test | RUN | 0.009505 | 0.025360 | 0.036589 | 0.000508 | 0.000484 | 0.001378 |
| mp_identity.test | RUN | 0.141983 | 0.729469 | 0.509753 | 0.000940 | 0.001392 | 0.001417 |
| mp_inherit.test | RUN | 0.139903 | 0.511027 | 0.474560 | 0.001529 | 0.001392 | 0.001239 |
| mp_if.test | RUN | 0.142599 | 0.588178 | 0.480377 | 0.001398 | 0.001265 | 0.001460 |
| mp_if_sf.test | RUN | 0.128201 | 0.429402 | 0.435509 | 0.001257 | 0.001278 | 0.001374 |
| mp_eval_if.test | RUN | 0.137603 | 0.630110 | 0.490136 | 0.001175 | 0.001185 | 0.001300 |
| mp_eval_if_sf.test | RUN | 0.137222 | 0.444424 | 0.439793 | 0.001327 | 0.001338 | 0.001375 |
| mp_valid.test | RUN | 0.134429 | 0.451378 | 0.450284 | 0.001364 | 0.001348 | 0.001540 |
| mp_defer.test | RUN | 0.144776 | 0.761490 | 0.543941 | 0.001266 | 0.001388 | 0.001322 |
| mp_quote.test | RUN | 0.150930 | 0.765113 | 0.556624 | 0.001149 | 0.001452 | 0.001414 |
| mp_invoke_q.test | RUN | 0.166538 | 1.011686 | 0.622218 | 0.001293 | 0.001381 | 0.001180 |
| mp_invoke_q_sf.test | RUN | 0.130863 | 0.447368 | 0.433840 | 0.001374 | 0.001351 | 0.001400 |
| mp_quote_trait.test | RUN | 0.143617 | 0.839318 | 0.542665 | 0.001363 | 0.001237 | 0.001424 |
| mp_cond.test | RUN | 0.139968 | 0.508232 | 0.457288 | 0.001476 | 0.001271 | 0.001318 |
| mp_cond_sf.test | RUN | 0.132349 | 0.446042 | 0.442788 | 0.001218 | 0.001252 | 0.001544 |
| mp_not_fn.test | RUN | 0.127964 | 0.437529 | 0.433899 | 0.001373 | 0.001394 | 0.001281 |
| mp_eval_if_not.test | RUN | 0.135645 | 0.624334 | 0.497304 | 0.001332 | 0.001216 | 0.001238 |
| mp_eval_or.test | RUN | 0.134438 | 0.327431 | 0.449538 | 0.001321 | 0.001222 | 0.001361 |
| mp_compose.test | RUN | 0.155046 | 1.031148 | 0.593447 | 0.001286 | 0.001221 | 0.001418 |
| mp_valid_and_true.test | RUN | 0.133678 | 0.524835 | 0.452791 | 0.001291 | 0.001276 | 0.001260 |
| mp_compose_sf.test | COMPILE | 0.030936 | 0.059709 | 0.105449 | — | — | — |
| integer_sequence.test | RUN | 0.168336 | 1.033165 | 0.657262 | 0.001354 | 0.001367 | 0.001396 |
| tuple_for_each.test | RUN | 0.130695 | 0.365556 | 0.474615 | 0.001308 | 0.001144 | 0.001436 |
| tuple_for_each_cx.test | COMPILE | 0.025433 | 0.052028 | 0.082995 | — | — | — |
| tuple_apply.test | RUN | 0.139321 | 0.370107 | 0.487138 | 0.001389 | 0.001285 | 0.001314 |
| tuple_apply_cx.test | COMPILE | 0.037911 | 0.071632 | 0.113476 | — | — | — |
| construct_from_tuple.test | RUN | 0.137804 | 0.392472 | 0.477117 | 0.001352 | 0.001231 | 0.001302 |
| construct_from_tuple_cx.test | COMPILE | 0.036526 | 0.074344 | 0.110962 | — | — | — |
| tuple_transform.test | RUN | 0.224213 | 0.804389 | 0.930746 | 0.001242 | 0.001236 | 0.001522 |
| tuple_transform_2.test | RUN | 0.189592 | 0.585830 | 0.852565 | 0.001247 | 0.001174 | 0.001174 |
| tuple_transform_cx.test | COMPILE | 0.032541 | 0.072420 | 0.111283 | — | — | — |
| mp_set_contains.test | RUN | 0.140357 | 0.531842 | 0.471087 | 0.001229 | 0.001340 | 0.001165 |
| mp_set_push_back.test | RUN | 0.181912 | 1.664942 | 0.820839 | 0.001219 | 0.001302 | 0.001334 |
| mp_set_push_front.test | RUN | 0.243518 | 2.020947 | 0.954715 | 0.001306 | 0.001216 | 0.001442 |
| mp_is_set.test | RUN | 0.138260 | 0.531677 | 0.480720 | 0.001436 | 0.001324 | 0.001458 |
| mp_set_union.test | RUN | 0.179432 | 1.425884 | 0.785077 | 0.001494 | 0.001237 | 0.001462 |
| mp_set_union_sf.test | RUN | 0.132554 | 0.420399 | 0.450565 | 0.001182 | 0.001198 | 0.001261 |
| mp_set_difference.test | RUN | 0.162935 | 1.100344 | 0.656577 | 0.001339 | 0.001220 | 0.001214 |
| mp_set_difference_sf.test | RUN | 0.130298 | 0.425981 | 0.436066 | 0.001261 | 0.001325 | 0.001123 |
| mp_set_intersection.test | RUN | 0.163163 | 1.105252 | 0.641268 | 0.001366 | 0.001371 | 0.001279 |
| mp_set_intersection_sf.test | RUN | 0.135193 | 0.425264 | 0.437308 | 0.001226 | 0.001316 | 0.001256 |
| mp_all.test | RUN | 0.138715 | 0.535109 | 0.452842 | 0.001474 | 0.001405 | 0.001401 |
| mp_all_2.test | RUN | 0.404899 | 1.152350 | 1.058517 | 0.001177 | 0.001418 | 0.001355 |
| mp_and.test | RUN | 0.135663 | 0.524114 | 0.475652 | 0.001223 | 0.001401 | 0.001486 |
| mp_any.test | RUN | 0.142647 | 0.536692 | 0.484141 | 0.001210 | 0.001329 | 0.001229 |
| mp_any_2.test | RUN | 0.397462 | 1.166909 | 1.053627 | 0.001261 | 0.001424 | 0.001436 |
| mp_or.test | RUN | 0.132926 | 0.526047 | 0.459369 | 0.001320 | 0.001395 | 0.001338 |
| mp_same.test | RUN | 0.269561 | 0.895456 | 0.729855 | 0.001167 | 0.001217 | 0.001290 |
| mp_plus.test | RUN | 0.143631 | 0.628049 | 0.505147 | 0.001232 | 0.001010 | 0.001305 |
| mp_less.test | RUN | 0.142111 | 0.534184 | 0.461281 | 0.001177 | 0.001162 | 0.001408 |
| mp_min.test | RUN | 0.131519 | 0.486528 | 0.459273 | 0.001277 | 0.001269 | 0.001344 |
| mp_max.test | RUN | 0.135991 | 0.531758 | 0.462946 | 0.001171 | 0.001252 | 0.001151 |
| mp_similar.test | RUN | 0.141297 | 0.521394 | 0.458366 | 0.001233 | 0.001221 | 0.001201 |
| mp_map_find.test | RUN | 0.157539 | 0.980328 | 0.626221 | 0.001318 | 0.001370 | 0.001318 |
| mp_map_find_2.test | RUN | 0.142092 | 0.376310 | 0.532961 | 0.001230 | 0.001332 | 0.001206 |
| mp_map_find_3.test | RUN | 0.147721 | 0.364414 | 0.528724 | 0.001122 | 0.001172 | 0.001199 |
| mp_map_find_4.test | RUN | 0.140132 | 0.345817 | 0.478270 | 0.001142 | 0.001134 | 0.000990 |
| mp_map_contains.test | RUN | 0.140316 | 0.539841 | 0.496472 | 0.001153 | 0.001400 | 0.001436 |
| mp_map_insert.test | RUN | 0.190618 | 1.884064 | 0.886649 | 0.001306 | 0.001404 | 0.001346 |
| mp_map_replace.test | RUN | 0.269249 | 2.149179 | 1.020367 | 0.001125 | 0.001346 | 0.001423 |
| mp_map_erase.test | RUN | 0.189467 | 1.585534 | 0.842070 | 0.001213 | 0.001326 | 0.001156 |
| mp_map_update.test | RUN | 0.169130 | 1.024470 | 0.656626 | 0.001338 | 0.001275 | 0.001172 |
| mp_map_update_q.test | RUN | 0.162066 | 1.029679 | 0.638234 | 0.001244 | 0.001362 | 0.001079 |
| mp_map_keys.test | RUN | 0.158679 | 0.910484 | 0.621915 | 0.001178 | 0.001405 | 0.001241 |
| mp_is_map.test | RUN | 0.147972 | 0.550117 | 0.498214 | 0.001237 | 0.001441 | 0.001201 |
| mp_bind.test | RUN | 0.185577 | 1.687048 | 0.759053 | 0.001328 | 0.001226 | 0.001401 |
| mp_bind_q.test | RUN | 0.160652 | 1.032551 | 0.607654 | 0.001155 | 0.001436 | 0.001129 |
| mp_bind_front.test | RUN | 0.157516 | 1.120364 | 0.592700 | 0.001475 | 0.001315 | 0.001146 |
| mp_bind_back.test | RUN | 0.156487 | 1.121706 | 0.597031 | 0.001093 | 0.001411 | 0.001195 |
| mp_lambda.test | RUN | 0.379487 | 3.368408 | 1.600950 | 0.001152 | 0.000946 | 0.001187 |
| mpl.test | RUN | 0.327391 | 0.857334 | 1.259634 | 0.001125 | 0.001276 | 0.001287 |
| mpl_list.test | RUN | 0.176129 | 0.664887 | 0.578440 | 0.001160 | 0.001198 | 0.001180 |
| mpl_tuple.test | RUN | 0.176817 | 0.658871 | 0.567608 | 0.001326 | 0.001262 | 0.001220 |
| version.test | RUN | 0.087609 | 0.234052 | 0.287612 | 0.001179 | 0.001390 | 0.001296 |
| mp11_version.test | RUN | 0.108801 | 0.264899 | 0.354684 | 0.001338 | 0.001253 | 0.001169 |
| list_version.test | RUN | 0.089888 | 0.239599 | 0.296434 | 0.001271 | 0.001110 | 0.001416 |
| algorithm_version.test | RUN | 0.099815 | 0.252321 | 0.317159 | 0.001205 | 0.001270 | 0.001159 |
| integral_version.test | RUN | 0.090912 | 0.230966 | 0.286401 | 0.001440 | 0.001291 | 0.001147 |
| utility_version.test | RUN | 0.090395 | 0.239019 | 0.295145 | 0.001358 | 0.001104 | 0.001391 |
| function_version.test | RUN | 0.094410 | 0.237501 | 0.305040 | 0.001062 | 0.001179 | 0.001410 |
| map_version.test | RUN | 0.101304 | 0.251422 | 0.318405 | 0.001071 | 0.001287 | 0.001269 |
| set_version.test | RUN | 0.093740 | 0.243887 | 0.303397 | 0.001286 | 0.001305 | 0.001297 |
| bind_version.test | RUN | 0.100009 | 0.252035 | 0.314084 | 0.001255 | 0.001324 | 0.001288 |
| integer_sequence_version.test | RUN | 0.087614 | 0.232790 | 0.227071 | 0.000898 | 0.001200 | 0.000896 |
| tuple_version.test | RUN | 0.101608 | 0.253549 | 0.308071 | 0.000895 | 0.001228 | 0.000885 |
| mpl_version.test | RUN | 0.089604 | 0.174511 | 0.319790 | 0.000905 | 0.000929 | 0.000853 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 0.997×, 1.009× | 1.013× |
| clang | 1.100× | 1.105×, 1.095× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000753s | 0.000770s | 0.000759s | byte equality observed |
| bind_version.test | 10 | 0.000758s | 0.000759s | 0.000753s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000763s | 0.000759s | 0.000777s | byte equality observed |
| function_version.test | 10 | 0.000754s | 0.000753s | 0.000747s | byte equality observed |
| integer_sequence.test | 10 | 0.000749s | 0.000771s | 0.000762s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000750s | 0.000746s | 0.000752s | byte equality observed |
| integral.test | 10 | 0.000764s | 0.000763s | 0.000765s | byte equality observed |
| integral_version.test | 10 | 0.000759s | 0.000758s | 0.000761s | byte equality observed |
| list_version.test | 10 | 0.000760s | 0.000756s | 0.000758s | byte equality observed |
| map_version.test | 10 | 0.000744s | 0.000754s | 0.000756s | byte equality observed |
| mp11_version.test | 10 | 0.000746s | 0.000760s | 0.000817s | byte equality observed |
| mp_all.test | 10 | 0.000740s | 0.000770s | 0.000822s | byte equality observed |
| mp_all_2.test | 10 | 0.000742s | 0.000773s | 0.000811s | byte equality observed |
| mp_all_of.test | 10 | 0.000743s | 0.000753s | 0.000813s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000741s | 0.000778s | 0.000849s | byte equality observed |
| mp_and.test | 10 | 0.000750s | 0.000756s | 0.000854s | byte equality observed |
| mp_any.test | 10 | 0.000762s | 0.000774s | 0.000834s | byte equality observed |
| mp_any_2.test | 10 | 0.000747s | 0.000768s | 0.000804s | byte equality observed |
| mp_any_of.test | 10 | 0.000765s | 0.000759s | 0.000825s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000752s | 0.000773s | 0.000813s | byte equality observed |
| mp_append.test | 10 | 0.000756s | 0.000768s | 0.000829s | byte equality observed |
| mp_append_2.test | 10 | 0.000784s | 0.000773s | 0.000835s | byte equality observed |
| mp_append_3.test | 10 | 0.000367s | 0.000370s | 0.000821s | byte equality observed |
| mp_append_sf.test | 10 | 0.000834s | 0.000765s | 0.000816s | byte equality observed |
| mp_apply_q.test | 10 | 0.000828s | 0.000754s | 0.000829s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000824s | 0.000768s | 0.000819s | byte equality observed |
| mp_assign.test | 10 | 0.000818s | 0.000754s | 0.000841s | byte equality observed |
| mp_assign_2.test | 10 | 0.000373s | 0.000354s | 0.000808s | byte equality observed |
| mp_at.test | 10 | 0.000810s | 0.000770s | 0.000815s | byte equality observed |
| mp_at_2.test | 10 | 0.000379s | 0.000376s | 0.000798s | byte equality observed |
| mp_at_sf.test | 10 | 0.000815s | 0.000783s | 0.000817s | byte equality observed |
| mp_back.test | 10 | 0.000827s | 0.000845s | 0.000845s | byte equality observed |
| mp_back_2.test | 10 | 0.000371s | 0.000370s | 0.000796s | byte equality observed |
| mp_bind.test | 10 | 0.000843s | 0.000837s | 0.000812s | byte equality observed |
| mp_bind_back.test | 10 | 0.000849s | 0.000830s | 0.000830s | byte equality observed |
| mp_bind_front.test | 10 | 0.000837s | 0.000852s | 0.000799s | byte equality observed |
| mp_bind_q.test | 10 | 0.000817s | 0.000829s | 0.000835s | byte equality observed |
| mp_clear.test | 10 | 0.000827s | 0.000832s | 0.000835s | byte equality observed |
| mp_clear_2.test | 10 | 0.000377s | 0.000386s | 0.000826s | byte equality observed |
| mp_compose.test | 10 | 0.000823s | 0.000868s | 0.000816s | byte equality observed |
| mp_cond.test | 10 | 0.000808s | 0.000870s | 0.000827s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000815s | 0.000844s | 0.000829s | byte equality observed |
| mp_contains.test | 10 | 0.000833s | 0.000872s | 0.000844s | byte equality observed |
| mp_copy_if.test | 10 | 0.000831s | 0.000856s | 0.000828s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000824s | 0.000813s | 0.000818s | byte equality observed |
| mp_count.test | 10 | 0.000826s | 0.000840s | 0.000818s | byte equality observed |
| mp_count_if.test | 10 | 0.000828s | 0.000826s | 0.000836s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000826s | 0.000811s | 0.000841s | byte equality observed |
| mp_defer.test | 10 | 0.000844s | 0.000828s | 0.000833s | byte equality observed |
| mp_drop.test | 10 | 0.000815s | 0.000822s | 0.000843s | byte equality observed |
| mp_drop_2.test | 10 | 0.000375s | 0.000375s | 0.000784s | byte equality observed |
| mp_empty.test | 10 | 0.000841s | 0.000827s | 0.000812s | byte equality observed |
| mp_empty_2.test | 10 | 0.000372s | 0.000374s | 0.000806s | byte equality observed |
| mp_erase.test | 10 | 0.000835s | 0.000823s | 0.000822s | byte equality observed |
| mp_erase_2.test | 10 | 0.000374s | 0.000368s | 0.000803s | byte equality observed |
| mp_eval_if.test | 10 | 0.000818s | 0.000815s | 0.000799s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000834s | 0.000844s | 0.000862s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000845s | 0.000862s | 0.000861s | byte equality observed |
| mp_eval_or.test | 10 | 0.000841s | 0.000829s | 0.000841s | byte equality observed |
| mp_fill.test | 10 | 0.000837s | 0.000816s | 0.000819s | byte equality observed |
| mp_fill_2.test | 10 | 0.000375s | 0.000377s | 0.000813s | byte equality observed |
| mp_filter.test | 10 | 0.000822s | 0.000835s | 0.000841s | byte equality observed |
| mp_find.test | 10 | 0.000842s | 0.000828s | 0.000860s | byte equality observed |
| mp_find_if.test | 10 | 0.000830s | 0.000834s | 0.000846s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000847s | 0.000818s | 0.000809s | byte equality observed |
| mp_flatten.test | 10 | 0.000838s | 0.000838s | 0.000847s | byte equality observed |
| mp_fold.test | 10 | 0.000842s | 0.000856s | 0.000844s | byte equality observed |
| mp_fold_q.test | 10 | 0.000841s | 0.000811s | 0.000860s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000839s | 0.000817s | 0.000852s | byte equality observed |
| mp_for_each.test | 10 | 0.000815s | 0.000843s | 0.000839s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000820s | 0.000856s | 0.000850s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000824s | 0.000845s | 0.000811s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000824s | 0.000829s | 0.000867s | byte equality observed |
| mp_front.test | 10 | 0.000829s | 0.000815s | 0.000845s | byte equality observed |
| mp_front_2.test | 10 | 0.000381s | 0.000375s | 0.000823s | byte equality observed |
| mp_identity.test | 10 | 0.000814s | 0.000815s | 0.000821s | byte equality observed |
| mp_if.test | 10 | 0.000806s | 0.000833s | 0.000835s | byte equality observed |
| mp_if_sf.test | 10 | 0.000824s | 0.000853s | 0.000857s | byte equality observed |
| mp_inherit.test | 10 | 0.000841s | 0.000837s | 0.000827s | byte equality observed |
| mp_insert.test | 10 | 0.000829s | 0.000818s | 0.000837s | byte equality observed |
| mp_insert_2.test | 10 | 0.000381s | 0.000368s | 0.000815s | byte equality observed |
| mp_intersperse.test | 10 | 0.000812s | 0.000816s | 0.000849s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000815s | 0.000819s | 0.000853s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000827s | 0.000801s | 0.000838s | byte equality observed |
| mp_iota.test | 10 | 0.000812s | 0.000813s | 0.000856s | byte equality observed |
| mp_iota_2.test | 10 | 0.000833s | 0.000850s | 0.000852s | byte equality observed |
| mp_is_list.test | 10 | 0.000831s | 0.000817s | 0.000837s | byte equality observed |
| mp_is_map.test | 10 | 0.000831s | 0.000847s | 0.000857s | byte equality observed |
| mp_is_set.test | 10 | 0.000822s | 0.000831s | 0.000831s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000809s | 0.000819s | 0.000821s | byte equality observed |
| mp_iterate.test | 10 | 0.000849s | 0.000810s | 0.000828s | byte equality observed |
| mp_join.test | 10 | 0.000839s | 0.000855s | 0.000810s | byte equality observed |
| mp_lambda.test | 10 | 0.000869s | 0.000850s | 0.000843s | byte equality observed |
| mp_less.test | 10 | 0.000827s | 0.000829s | 0.000853s | byte equality observed |
| mp_list_c.test | 10 | 0.000821s | 0.000822s | 0.000843s | byte equality observed |
| mp_list_v.test | 10 | 0.000383s | 0.000377s | 0.000816s | byte equality observed |
| mp_map_contains.test | 10 | 0.000807s | 0.000831s | 0.000831s | byte equality observed |
| mp_map_erase.test | 10 | 0.000825s | 0.000820s | 0.000822s | byte equality observed |
| mp_map_find.test | 10 | 0.000824s | 0.000853s | 0.000840s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000817s | 0.000833s | 0.000827s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000818s | 0.000835s | 0.000838s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000830s | 0.000847s | 0.000841s | byte equality observed |
| mp_map_insert.test | 10 | 0.000840s | 0.000849s | 0.000846s | byte equality observed |
| mp_map_keys.test | 10 | 0.000829s | 0.000849s | 0.000863s | byte equality observed |
| mp_map_replace.test | 10 | 0.000824s | 0.000861s | 0.000822s | byte equality observed |
| mp_map_update.test | 10 | 0.000826s | 0.000845s | 0.000808s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000825s | 0.000843s | 0.000829s | byte equality observed |
| mp_max.test | 10 | 0.000826s | 0.000853s | 0.000838s | byte equality observed |
| mp_max_element.test | 10 | 0.000816s | 0.000838s | 0.000850s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000369s | 0.000370s | 0.000814s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000807s | 0.000826s | 0.000835s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000375s | 0.000376s | 0.000817s | byte equality observed |
| mp_min.test | 10 | 0.000835s | 0.000833s | 0.000811s | byte equality observed |
| mp_min_element.test | 10 | 0.000814s | 0.000841s | 0.000839s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000383s | 0.000374s | 0.000828s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000832s | 0.000822s | 0.000805s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000373s | 0.000373s | 0.000791s | byte equality observed |
| mp_none_of.test | 10 | 0.000858s | 0.000812s | 0.000835s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000830s | 0.000824s | 0.000840s | byte equality observed |
| mp_not_fn.test | 10 | 0.000827s | 0.000818s | 0.000846s | byte equality observed |
| mp_nth_element.test | 10 | 0.000833s | 0.000838s | 0.000832s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000831s | 0.000844s | 0.000822s | byte equality observed |
| mp_or.test | 10 | 0.000814s | 0.000835s | 0.000820s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000828s | 0.000849s | 0.000817s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000816s | 0.000850s | 0.000836s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000840s | 0.000827s | 0.000827s | byte equality observed |
| mp_partition.test | 10 | 0.000839s | 0.000834s | 0.000817s | byte equality observed |
| mp_partition_q.test | 10 | 0.000834s | 0.000828s | 0.000821s | byte equality observed |
| mp_plus.test | 10 | 0.000822s | 0.000842s | 0.000812s | byte equality observed |
| mp_pop_back.test | 10 | 0.000827s | 0.000830s | 0.000805s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000375s | 0.000367s | 0.000805s | byte equality observed |
| mp_pop_front.test | 10 | 0.000834s | 0.000833s | 0.000815s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000370s | 0.000374s | 0.000790s | byte equality observed |
| mp_power_set.test | 10 | 0.000828s | 0.000825s | 0.000808s | byte equality observed |
| mp_product.test | 10 | 0.000824s | 0.000832s | 0.000847s | byte equality observed |
| mp_push_back.test | 10 | 0.000815s | 0.000822s | 0.000833s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000370s | 0.000368s | 0.000798s | byte equality observed |
| mp_push_front.test | 10 | 0.000814s | 0.000811s | 0.000805s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000379s | 0.000379s | 0.000803s | byte equality observed |
| mp_quote.test | 10 | 0.000819s | 0.000860s | 0.000818s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000824s | 0.000852s | 0.000844s | byte equality observed |
| mp_remove.test | 10 | 0.000821s | 0.000847s | 0.000822s | byte equality observed |
| mp_remove_if.test | 10 | 0.000822s | 0.000829s | 0.000805s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000823s | 0.000840s | 0.000840s | byte equality observed |
| mp_rename.test | 10 | 0.000829s | 0.000840s | 0.000827s | byte equality observed |
| mp_rename_2.test | 10 | 0.000368s | 0.000379s | 0.000831s | byte equality observed |
| mp_rename_v.test | 10 | 0.000370s | 0.000370s | 0.000812s | byte equality observed |
| mp_repeat.test | 10 | 0.000823s | 0.000825s | 0.000817s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000369s | 0.000375s | 0.000820s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000830s | 0.000809s | 0.000814s | byte equality observed |
| mp_replace.test | 10 | 0.000821s | 0.000855s | 0.000822s | byte equality observed |
| mp_replace_at.test | 10 | 0.000836s | 0.000829s | 0.000823s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000859s | 0.000803s | 0.000865s | byte equality observed |
| mp_replace_front.test | 10 | 0.000824s | 0.000820s | 0.000838s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000379s | 0.000374s | 0.000815s | byte equality observed |
| mp_replace_if.test | 10 | 0.000836s | 0.000837s | 0.000834s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000840s | 0.000830s | 0.000832s | byte equality observed |
| mp_replace_second.test | 10 | 0.000797s | 0.000816s | 0.000832s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000374s | 0.000374s | 0.000817s | byte equality observed |
| mp_replace_third.test | 10 | 0.000815s | 0.000818s | 0.000808s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000366s | 0.000378s | 0.000798s | byte equality observed |
| mp_reverse.test | 10 | 0.000843s | 0.000848s | 0.000825s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000833s | 0.000858s | 0.000812s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000845s | 0.000856s | 0.000835s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000849s | 0.000847s | 0.000855s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000828s | 0.000844s | 0.000834s | byte equality observed |
| mp_same.test | 10 | 0.000803s | 0.000848s | 0.000839s | byte equality observed |
| mp_second.test | 10 | 0.000828s | 0.000841s | 0.000812s | byte equality observed |
| mp_second_2.test | 10 | 0.000372s | 0.000369s | 0.000790s | byte equality observed |
| mp_set_contains.test | 10 | 0.000850s | 0.000825s | 0.000810s | byte equality observed |
| mp_set_difference.test | 10 | 0.000823s | 0.000804s | 0.000826s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000847s | 0.000818s | 0.000822s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000852s | 0.000825s | 0.000820s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000840s | 0.000826s | 0.000826s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000830s | 0.000837s | 0.000808s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000859s | 0.000813s | 0.000846s | byte equality observed |
| mp_set_union.test | 10 | 0.000844s | 0.000838s | 0.000833s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000820s | 0.000825s | 0.000848s | byte equality observed |
| mp_similar.test | 10 | 0.000830s | 0.000826s | 0.000839s | byte equality observed |
| mp_size.test | 10 | 0.000824s | 0.000839s | 0.000847s | byte equality observed |
| mp_size_2.test | 10 | 0.000375s | 0.000373s | 0.000810s | byte equality observed |
| mp_slice.test | 10 | 0.000836s | 0.000839s | 0.000832s | byte equality observed |
| mp_slice_2.test | 10 | 0.000375s | 0.000376s | 0.000836s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000825s | 0.000839s | 0.000825s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000837s | 0.000869s | 0.000854s | byte equality observed |
| mp_sort.test | 10 | 0.000847s | 0.000834s | 0.000826s | byte equality observed |
| mp_sort_q.test | 10 | 0.000821s | 0.000849s | 0.000797s | byte equality observed |
| mp_split.test | 10 | 0.000866s | 0.000821s | 0.000818s | byte equality observed |
| mp_starts_with.test | 10 | 0.000834s | 0.000815s | 0.000827s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000820s | 0.000833s | 0.000846s | byte equality observed |
| mp_take.test | 10 | 0.000852s | 0.000829s | 0.000852s | byte equality observed |
| mp_take_2.test | 10 | 0.000370s | 0.000387s | 0.000806s | byte equality observed |
| mp_third.test | 10 | 0.000819s | 0.000806s | 0.000809s | byte equality observed |
| mp_third_2.test | 10 | 0.000380s | 0.000372s | 0.000809s | byte equality observed |
| mp_transform.test | 10 | 0.000836s | 0.000828s | 0.000802s | byte equality observed |
| mp_transform_2.test | 10 | 0.000794s | 0.000817s | 0.000813s | byte equality observed |
| mp_transform_front.test | 10 | 0.000818s | 0.000843s | 0.000839s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000376s | 0.000373s | 0.000822s | byte equality observed |
| mp_transform_if.test | 10 | 0.000836s | 0.000851s | 0.000812s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000824s | 0.000859s | 0.000843s | byte equality observed |
| mp_transform_q.test | 10 | 0.000859s | 0.000839s | 0.000829s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000851s | 0.000822s | 0.000835s | byte equality observed |
| mp_transform_second.test | 10 | 0.000832s | 0.000827s | 0.000856s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000378s | 0.000383s | 0.000808s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000823s | 0.000820s | 0.000820s | byte equality observed |
| mp_transform_third.test | 10 | 0.000810s | 0.000813s | 0.000824s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000377s | 0.000382s | 0.000815s | byte equality observed |
| mp_unique.test | 10 | 0.000819s | 0.000824s | 0.000811s | byte equality observed |
| mp_unique_if.test | 10 | 0.000828s | 0.000879s | 0.000832s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000864s | 0.000871s | 0.000822s | byte equality observed |
| mp_valid.test | 10 | 0.000798s | 0.000851s | 0.000849s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000809s | 0.000867s | 0.000820s | byte equality observed |
| mp_value.test | 10 | 0.000380s | 0.000373s | 0.000811s | byte equality observed |
| mp_with_index.test | 10 | 0.001132s | 0.001092s | 0.001037s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000367s | 0.000374s | 0.000811s | byte equality observed |
| mpl.test | 10 | 0.000837s | 0.000839s | 0.000822s | byte equality observed |
| mpl_list.test | 10 | 0.000812s | 0.000873s | 0.000827s | byte equality observed |
| mpl_tuple.test | 10 | 0.000824s | 0.000842s | 0.000844s | byte equality observed |
| mpl_version.test | 10 | 0.000825s | 0.000868s | 0.000847s | byte equality observed |
| set_version.test | 10 | 0.000839s | 0.000813s | 0.000841s | byte equality observed |
| tuple_apply.test | 10 | 0.000841s | 0.000832s | 0.000820s | byte equality observed |
| tuple_for_each.test | 10 | 0.000833s | 0.000818s | 0.000863s | byte equality observed |
| tuple_transform.test | 10 | 0.000833s | 0.000817s | 0.000885s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000817s | 0.000816s | 0.000875s | byte equality observed |
| tuple_version.test | 10 | 0.000813s | 0.000837s | 0.000848s | byte equality observed |
| utility_version.test | 10 | 0.000833s | 0.000832s | 0.000832s | byte equality observed |
| version.test | 10 | 0.000813s | 0.000818s | 0.000818s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
