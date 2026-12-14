# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.030504 | 0.060021 | 0.089161 | — | — | — |
| complex_h.test | COMPILE | 0.121374 | 0.269277 | 0.343636 | — | — | — |
| mp_size.test | RUN | 0.145072 | 0.863949 | 0.486788 | 0.001186 | 0.001305 | 0.001213 |
| mp_size_2.test | RUN | 0.013124 | 0.030816 | 0.039454 | 0.000545 | 0.000498 | 0.001033 |
| mp_empty.test | RUN | 0.139697 | 0.509548 | 0.452517 | 0.001205 | 0.001481 | 0.001076 |
| mp_empty_2.test | RUN | 0.013232 | 0.031678 | 0.040516 | 0.000497 | 0.000511 | 0.001037 |
| mp_assign.test | RUN | 0.157770 | 1.140914 | 0.593668 | 0.001178 | 0.001343 | 0.000978 |
| mp_assign_2.test | RUN | 0.012250 | 0.030219 | 0.040879 | 0.000554 | 0.000535 | 0.001051 |
| mp_clear.test | RUN | 0.137601 | 0.479923 | 0.456780 | 0.001249 | 0.001338 | 0.001024 |
| mp_clear_2.test | RUN | 0.013491 | 0.030484 | 0.039830 | 0.000531 | 0.000486 | 0.001052 |
| mp_front.test | RUN | 0.146944 | 0.768820 | 0.520489 | 0.001248 | 0.001337 | 0.001036 |
| mp_front_2.test | RUN | 0.014008 | 0.030337 | 0.041771 | 0.000461 | 0.000562 | 0.000862 |
| mp_pop_front.test | RUN | 0.151331 | 0.807820 | 0.504742 | 0.000937 | 0.001171 | 0.001105 |
| mp_pop_front_2.test | RUN | 0.011174 | 0.030474 | 0.040193 | 0.000470 | 0.000523 | 0.001061 |
| mp_second.test | RUN | 0.140957 | 0.500759 | 0.472235 | 0.000932 | 0.001505 | 0.001059 |
| mp_second_2.test | RUN | 0.013166 | 0.030890 | 0.041005 | 0.000477 | 0.000515 | 0.001069 |
| mp_third.test | RUN | 0.142293 | 0.468568 | 0.445352 | 0.001434 | 0.001200 | 0.000889 |
| mp_third_2.test | RUN | 0.013305 | 0.030062 | 0.042038 | 0.000434 | 0.000498 | 0.001002 |
| mp_push_front.test | RUN | 0.195071 | 1.746658 | 0.850370 | 0.001202 | 0.001295 | 0.001163 |
| mp_push_front_2.test | RUN | 0.012958 | 0.027857 | 0.041373 | 0.000482 | 0.000536 | 0.001116 |
| mp_push_back.test | RUN | 0.188123 | 1.732112 | 0.846456 | 0.001262 | 0.001217 | 0.001141 |
| mp_push_back_2.test | RUN | 0.012963 | 0.030917 | 0.041030 | 0.000626 | 0.000500 | 0.001188 |
| mp_rename.test | RUN | 0.173430 | 1.599914 | 0.701267 | 0.001213 | 0.001446 | 0.001208 |
| mp_rename_2.test | RUN | 0.012768 | 0.031033 | 0.043150 | 0.000364 | 0.000511 | 0.001022 |
| mp_append.test | RUN | 0.186684 | 1.817261 | 0.772565 | 0.001263 | 0.001377 | 0.001219 |
| mp_append_2.test | RUN | 0.418858 | 4.079951 | 1.079156 | 0.001144 | 0.001184 | 0.001050 |
| mp_append_3.test | RUN | 0.013483 | 0.025668 | 0.044233 | 0.000614 | 0.000558 | 0.001212 |
| mp_append_sf.test | RUN | 0.134230 | 0.429967 | 0.429705 | 0.001407 | 0.001276 | 0.001136 |
| mp_replace_front.test | RUN | 0.170598 | 1.285725 | 0.618283 | 0.001394 | 0.001368 | 0.001096 |
| mp_replace_front_2.test | RUN | 0.012846 | 0.031102 | 0.041231 | 0.000482 | 0.000531 | 0.001047 |
| mp_replace_second.test | RUN | 0.164571 | 0.814102 | 0.593812 | 0.001202 | 0.001192 | 0.001121 |
| mp_replace_second_2.test | RUN | 0.014373 | 0.030583 | 0.041771 | 0.000478 | 0.000512 | 0.001123 |
| mp_replace_third.test | RUN | 0.155617 | 0.677426 | 0.530858 | 0.001424 | 0.001115 | 0.001105 |
| mp_replace_third_2.test | RUN | 0.012966 | 0.030186 | 0.043173 | 0.000507 | 0.000520 | 0.000992 |
| mp_apply_q.test | RUN | 0.167834 | 1.589942 | 0.709938 | 0.001256 | 0.001308 | 0.001153 |
| mp_apply_q_sf.test | RUN | 0.141526 | 0.441316 | 0.435327 | 0.001596 | 0.001275 | 0.001191 |
| mp_is_list.test | RUN | 0.142886 | 0.530658 | 0.455190 | 0.001193 | 0.001278 | 0.001130 |
| mp_list_c.test | RUN | 0.144792 | 0.644707 | 0.501291 | 0.001136 | 0.001378 | 0.001154 |
| mp_transform_front.test | RUN | 0.159880 | 1.276652 | 0.636452 | 0.001164 | 0.001237 | 0.001156 |
| mp_transform_front_2.test | RUN | 0.012335 | 0.029823 | 0.043782 | 0.000549 | 0.000578 | 0.001060 |
| mp_transform_second.test | RUN | 0.157633 | 1.109058 | 0.587363 | 0.001167 | 0.001126 | 0.001137 |
| mp_transform_second_2.test | RUN | 0.012086 | 0.030115 | 0.041317 | 0.000481 | 0.000548 | 0.001080 |
| mp_transform_third.test | RUN | 0.149885 | 0.841636 | 0.501753 | 0.001422 | 0.001203 | 0.001011 |
| mp_transform_third_2.test | RUN | 0.013627 | 0.030658 | 0.041928 | 0.000439 | 0.000471 | 0.001023 |
| mp_list_v.test | RUN | 0.012568 | 0.029578 | 0.041695 | 0.000517 | 0.000458 | 0.001086 |
| mp_rename_v.test | RUN | 0.014004 | 0.028581 | 0.039250 | 0.000490 | 0.000474 | 0.000929 |
| mp_is_value_list.test | RUN | 0.133848 | 0.327506 | 0.421859 | 0.001245 | 0.001242 | 0.001162 |
| mp_transform.test | RUN | 0.346368 | 2.700422 | 1.358531 | 0.001540 | 0.001375 | 0.001114 |
| mp_transform_2.test | RUN | 0.132253 | 0.287911 | 0.377252 | 0.001213 | 0.001397 | 0.001141 |
| mp_transform_q.test | RUN | 0.336109 | 2.597973 | 1.293630 | 0.001068 | 0.001399 | 0.001177 |
| mp_transform_q_2.test | RUN | 0.337350 | 0.820633 | 1.663908 | 0.001298 | 0.001314 | 0.001059 |
| mp_transform_sf.test | RUN | 0.143157 | 0.457605 | 0.454358 | 0.001214 | 0.001168 | 0.001095 |
| mp_transform_if.test | RUN | 0.182151 | 1.288840 | 0.701204 | 0.001225 | 0.001404 | 0.001084 |
| mp_transform_if_q.test | RUN | 0.178710 | 1.280240 | 0.708401 | 0.001233 | 0.001099 | 0.001000 |
| mp_filter.test | RUN | 0.156524 | 0.753034 | 0.525914 | 0.001319 | 0.001281 | 0.001314 |
| mp_fill.test | RUN | 0.150270 | 0.575375 | 0.492291 | 0.001236 | 0.001320 | 0.001109 |
| mp_fill_2.test | RUN | 0.023948 | 0.045980 | 0.068526 | 0.000458 | 0.000502 | 0.001070 |
| mp_count.test | RUN | 0.288007 | 1.382789 | 0.773542 | 0.001087 | 0.001248 | 0.001060 |
| mp_count_if.test | RUN | 0.294682 | 1.427682 | 0.847447 | 0.001198 | 0.001224 | 0.001097 |
| mp_count_if_q.test | RUN | 0.150145 | 0.920293 | 0.488425 | 0.001072 | 0.001257 | 0.001329 |
| mp_contains.test | RUN | 0.142653 | 0.546170 | 0.445976 | 0.000878 | 0.001291 | 0.001053 |
| mp_starts_with.test | RUN | 0.144206 | 0.539183 | 0.479656 | 0.001111 | 0.001333 | 0.001127 |
| mp_starts_with_sf.test | RUN | 0.140801 | 0.462859 | 0.434944 | 0.001177 | 0.001354 | 0.001086 |
| mp_repeat.test | RUN | 0.219333 | 2.328217 | 0.910692 | 0.001270 | 0.001270 | 0.001118 |
| mp_repeat_2.test | RUN | 0.022706 | 0.046546 | 0.071497 | 0.000463 | 0.000547 | 0.001154 |
| mp_repeat_3.test | RUN | 0.191169 | 0.286594 | 0.433069 | 0.001043 | 0.001446 | 0.001142 |
| mp_product.test | RUN | 0.169758 | 1.408104 | 0.639608 | 0.001185 | 0.001344 | 0.001088 |
| mp_drop.test | RUN | 0.183768 | 1.751645 | 0.761705 | 0.001165 | 0.001229 | 0.001078 |
| mp_drop_2.test | RUN | 0.022437 | 0.050192 | 0.072211 | 0.000484 | 0.000666 | 0.001099 |
| mp_iota.test | RUN | 0.176853 | 1.463285 | 0.671192 | 0.001353 | 0.001324 | 0.001291 |
| mp_iota_2.test | RUN | 0.188664 | 1.770717 | 0.737080 | 0.001137 | 0.001419 | 0.001055 |
| mp_at.test | RUN | 0.156780 | 0.752822 | 0.536683 | 0.001202 | 0.001494 | 0.001027 |
| mp_at_2.test | RUN | 0.022636 | 0.046553 | 0.069825 | 0.000614 | 0.000556 | 0.001122 |
| mp_at_sf.test | RUN | 0.142278 | 0.464287 | 0.451961 | 0.001208 | 0.001394 | 0.001037 |
| mp_take.test | RUN | 0.252757 | 2.302813 | 0.899410 | 0.001304 | 0.001519 | 0.001203 |
| mp_take_2.test | RUN | 0.023157 | 0.046681 | 0.069435 | 0.000532 | 0.000473 | 0.001054 |
| mp_slice.test | RUN | 0.298530 | 2.310258 | 1.140722 | 0.001431 | 0.001367 | 0.001070 |
| mp_slice_2.test | RUN | 0.022385 | 0.046556 | 0.071852 | 0.000566 | 0.000562 | 0.001043 |
| mp_replace.test | RUN | 0.185975 | 1.171442 | 0.726474 | 0.001136 | 0.001262 | 0.001151 |
| mp_replace_if.test | RUN | 0.176994 | 1.031273 | 0.671772 | 0.001390 | 0.001218 | 0.001075 |
| mp_replace_if_q.test | RUN | 0.177693 | 1.023740 | 0.682644 | 0.001292 | 0.001295 | 0.001042 |
| mp_copy_if.test | RUN | 0.179541 | 1.448652 | 0.629842 | 0.001316 | 0.001406 | 0.001167 |
| mp_copy_if_q.test | RUN | 0.179513 | 1.459717 | 0.642979 | 0.001035 | 0.001291 | 0.001057 |
| mp_remove.test | RUN | 0.173689 | 0.961891 | 0.651223 | 0.001300 | 0.001250 | 0.001016 |
| mp_remove_if.test | RUN | 0.183427 | 1.527201 | 0.685437 | 0.001266 | 0.001446 | 0.001135 |
| mp_remove_if_q.test | RUN | 0.187176 | 1.529720 | 0.677514 | 0.001295 | 0.001165 | 0.001033 |
| mp_partition.test | RUN | 0.181258 | 1.448346 | 0.729774 | 0.001218 | 0.001374 | 0.001125 |
| mp_partition_q.test | RUN | 0.186591 | 1.435177 | 0.739520 | 0.001230 | 0.001203 | 0.001073 |
| mp_sort.test | RUN | 0.169867 | 1.025985 | 0.642686 | 0.001190 | 0.001408 | 0.001269 |
| mp_sort_q.test | RUN | 0.173423 | 1.021854 | 0.633642 | 0.001464 | 0.001274 | 0.001003 |
| mp_find.test | RUN | 0.165719 | 1.104631 | 0.552247 | 0.001186 | 0.001179 | 0.001085 |
| mp_find_if.test | RUN | 0.156653 | 1.008804 | 0.520399 | 0.001388 | 0.001366 | 0.001026 |
| mp_find_if_q.test | RUN | 0.169475 | 1.123446 | 0.643878 | 0.001195 | 0.001273 | 0.001193 |
| mp_reverse.test | RUN | 0.346328 | 3.040107 | 1.272929 | 0.001109 | 0.001378 | 0.001077 |
| mp_fold.test | RUN | 0.632134 | 2.381398 | 3.231503 | 0.001292 | 0.001290 | 0.001064 |
| mp_fold_q.test | RUN | 0.162332 | 1.007290 | 0.594294 | 0.001280 | 0.001379 | 0.001231 |
| mp_fold_q_sf.test | RUN | 0.142111 | 0.457561 | 0.463060 | 0.001149 | 0.001281 | 0.001165 |
| mp_reverse_fold.test | RUN | 0.301232 | 2.252502 | 0.907793 | 0.001332 | 0.001300 | 0.001227 |
| mp_reverse_fold_q.test | RUN | 0.166374 | 1.221604 | 0.660289 | 0.001104 | 0.001322 | 0.001074 |
| mp_unique.test | RUN | 0.166903 | 1.112941 | 0.625041 | 0.001155 | 0.001229 | 0.001038 |
| mp_unique_if.test | RUN | 0.315957 | 2.363305 | 1.012376 | 0.001154 | 0.001306 | 0.001168 |
| mp_unique_if_q.test | RUN | 0.263044 | 2.313289 | 0.827988 | 0.001111 | 0.001239 | 0.001099 |
| mp_all_of.test | RUN | 0.410780 | 1.246064 | 1.048492 | 0.001276 | 0.001289 | 0.001190 |
| mp_all_of_q.test | RUN | 0.144887 | 0.523561 | 0.473547 | 0.001392 | 0.001259 | 0.001162 |
| mp_any_of.test | RUN | 0.416056 | 1.290532 | 1.055388 | 0.001293 | 0.001312 | 0.001117 |
| mp_any_of_q.test | RUN | 0.145617 | 0.542299 | 0.478032 | 0.001337 | 0.001342 | 0.001111 |
| mp_none_of.test | RUN | 0.408823 | 1.283371 | 1.042541 | 0.001225 | 0.001266 | 0.001106 |
| mp_none_of_q.test | RUN | 0.145026 | 0.538415 | 0.440690 | 0.001118 | 0.001358 | 0.001171 |
| mp_replace_at.test | RUN | 0.173250 | 1.117378 | 0.683255 | 0.001222 | 0.001113 | 0.001038 |
| mp_replace_at_c.test | RUN | 0.183217 | 1.115986 | 0.723566 | 0.001236 | 0.001217 | 0.001004 |
| mp_for_each.test | RUN | 0.168286 | 0.718155 | 0.692802 | 0.001257 | 0.001034 | 0.000999 |
| mp_insert.test | RUN | 0.286110 | 2.296732 | 1.068766 | 0.001350 | 0.001276 | 0.001086 |
| mp_insert_2.test | RUN | 0.022319 | 0.047111 | 0.063441 | 0.000449 | 0.000467 | 0.001028 |
| mp_erase.test | RUN | 0.306534 | 2.427674 | 1.211605 | 0.001276 | 0.001302 | 0.001177 |
| mp_erase_2.test | RUN | 0.023512 | 0.046182 | 0.066314 | 0.000567 | 0.000482 | 0.001022 |
| mp_with_index.test | RUN | 0.401423 | 4.892420 | 2.633825 | 0.001948 | 0.001530 | 0.001406 |
| mp_with_index_cx.test | RUN | 0.003282 | 0.014643 | 0.020244 | 0.000529 | 0.000543 | 0.001075 |
| mp_from_sequence.test | RUN | 0.180878 | 1.277919 | 0.672017 | 0.001253 | 0.001201 | 0.000998 |
| mp_from_sequence_2.test | RUN | 0.190066 | 1.488178 | 0.758161 | 0.001371 | 0.001334 | 0.001224 |
| mp_from_sequence_3.test | RUN | 0.153080 | 0.647534 | 0.534496 | 0.001185 | 0.001249 | 0.001154 |
| mp_min_element.test | RUN | 0.144273 | 0.587162 | 0.495211 | 0.001257 | 0.001400 | 0.000946 |
| mp_min_element_2.test | RUN | 0.021901 | 0.048276 | 0.071468 | 0.000531 | 0.000469 | 0.001059 |
| mp_min_element_q.test | RUN | 0.149323 | 0.590203 | 0.484004 | 0.001178 | 0.001254 | 0.001135 |
| mp_min_element_q_2.test | RUN | 0.022185 | 0.048170 | 0.068014 | 0.000487 | 0.000505 | 0.001096 |
| mp_max_element.test | RUN | 0.151606 | 0.580287 | 0.474155 | 0.001282 | 0.001259 | 0.001108 |
| mp_max_element_2.test | RUN | 0.018951 | 0.048123 | 0.069928 | 0.000479 | 0.000499 | 0.001150 |
| mp_max_element_q.test | RUN | 0.150728 | 0.586736 | 0.483217 | 0.001370 | 0.001263 | 0.001214 |
| mp_max_element_q_2.test | RUN | 0.022268 | 0.048456 | 0.065647 | 0.000526 | 0.000483 | 0.001080 |
| mp_nth_element.test | RUN | 0.165588 | 0.838015 | 0.600078 | 0.001332 | 0.001211 | 0.001134 |
| mp_nth_element_q.test | RUN | 0.164449 | 0.826675 | 0.596704 | 0.001229 | 0.001171 | 0.001079 |
| mp_back.test | RUN | 0.163976 | 0.690711 | 0.556995 | 0.001160 | 0.001251 | 0.001032 |
| mp_back_2.test | RUN | 0.022357 | 0.046167 | 0.071290 | 0.000481 | 0.000407 | 0.001024 |
| mp_pop_back.test | RUN | 0.472200 | 4.653763 | 1.229868 | 0.001288 | 0.001294 | 0.001100 |
| mp_pop_back_2.test | RUN | 0.023213 | 0.045878 | 0.068136 | 0.000498 | 0.000499 | 0.001063 |
| mp_flatten.test | RUN | 0.189704 | 1.636379 | 0.808907 | 0.001242 | 0.001298 | 0.001196 |
| mp_rotate_left.test | RUN | 0.189008 | 1.750856 | 0.791827 | 0.001216 | 0.001246 | 0.001133 |
| mp_rotate_right.test | RUN | 0.193101 | 1.755031 | 0.791024 | 0.001263 | 0.001332 | 0.001110 |
| mp_power_set.test | RUN | 0.189268 | 1.684140 | 0.808816 | 0.001352 | 0.001298 | 0.001044 |
| mp_partial_sum.test | RUN | 0.262004 | 2.264533 | 0.924832 | 0.001414 | 0.001286 | 0.001040 |
| mp_iterate.test | RUN | 0.170712 | 0.664388 | 0.627237 | 0.001254 | 0.001336 | 0.001150 |
| mp_pairwise_fold.test | RUN | 0.192143 | 1.545355 | 0.822296 | 0.001206 | 0.001249 | 0.001033 |
| mp_pairwise_fold_q.test | RUN | 0.150028 | 0.440534 | 0.456067 | 0.001354 | 0.001300 | 0.001122 |
| mp_sliding_fold.test | RUN | 0.377237 | 3.010868 | 1.541779 | 0.001196 | 0.001230 | 0.001155 |
| mp_sliding_fold_q.test | RUN | 0.383502 | 3.021903 | 1.524123 | 0.000948 | 0.001173 | 0.000993 |
| mp_intersperse.test | RUN | 0.179332 | 1.099681 | 0.706762 | 0.001495 | 0.001314 | 0.001210 |
| mp_split.test | RUN | 0.262205 | 2.134618 | 0.975217 | 0.001177 | 0.001261 | 0.001019 |
| mp_join.test | RUN | 0.206708 | 1.780483 | 0.886486 | 0.001298 | 0.001338 | 0.001186 |
| integral.test | RUN | 0.154140 | 0.794585 | 0.534111 | 0.001199 | 0.001250 | 0.001120 |
| mp_value.test | RUN | 0.010033 | 0.025827 | 0.032330 | 0.000479 | 0.000472 | 0.001075 |
| mp_identity.test | RUN | 0.146617 | 0.722333 | 0.499221 | 0.001196 | 0.001269 | 0.001134 |
| mp_inherit.test | RUN | 0.141219 | 0.513825 | 0.471798 | 0.001162 | 0.001205 | 0.001039 |
| mp_if.test | RUN | 0.142822 | 0.585623 | 0.472510 | 0.001189 | 0.001250 | 0.001071 |
| mp_if_sf.test | RUN | 0.134032 | 0.427356 | 0.426750 | 0.001186 | 0.001391 | 0.001047 |
| mp_eval_if.test | RUN | 0.145668 | 0.631756 | 0.481079 | 0.001482 | 0.001003 | 0.001053 |
| mp_eval_if_sf.test | RUN | 0.136982 | 0.442470 | 0.432057 | 0.001370 | 0.001096 | 0.001053 |
| mp_valid.test | RUN | 0.137949 | 0.447535 | 0.435454 | 0.001177 | 0.001117 | 0.001037 |
| mp_defer.test | RUN | 0.148802 | 0.753981 | 0.522870 | 0.001176 | 0.001342 | 0.001088 |
| mp_quote.test | RUN | 0.149723 | 0.768300 | 0.540527 | 0.001112 | 0.001347 | 0.001100 |
| mp_invoke_q.test | RUN | 0.161551 | 1.015710 | 0.602212 | 0.001108 | 0.001315 | 0.001022 |
| mp_invoke_q_sf.test | RUN | 0.133861 | 0.443570 | 0.419712 | 0.001295 | 0.001294 | 0.001116 |
| mp_quote_trait.test | RUN | 0.148323 | 0.842630 | 0.519049 | 0.001220 | 0.001197 | 0.001042 |
| mp_cond.test | RUN | 0.139824 | 0.510935 | 0.448594 | 0.001268 | 0.001299 | 0.001093 |
| mp_cond_sf.test | RUN | 0.134092 | 0.444149 | 0.425020 | 0.001311 | 0.001286 | 0.001036 |
| mp_not_fn.test | RUN | 0.133567 | 0.439161 | 0.420212 | 0.001213 | 0.001205 | 0.001196 |
| mp_eval_if_not.test | RUN | 0.140706 | 0.640696 | 0.479045 | 0.001164 | 0.001233 | 0.001162 |
| mp_eval_or.test | RUN | 0.136852 | 0.332223 | 0.439037 | 0.001296 | 0.001286 | 0.001082 |
| mp_compose.test | RUN | 0.155931 | 1.058248 | 0.575854 | 0.001286 | 0.001256 | 0.001022 |
| mp_valid_and_true.test | RUN | 0.137501 | 0.534868 | 0.449228 | 0.001220 | 0.001307 | 0.001102 |
| mp_compose_sf.test | COMPILE | 0.031869 | 0.061785 | 0.094381 | — | — | — |
| integer_sequence.test | RUN | 0.172675 | 1.031099 | 0.665390 | 0.001196 | 0.001088 | 0.001081 |
| tuple_for_each.test | RUN | 0.139054 | 0.377094 | 0.446002 | 0.001338 | 0.001378 | 0.001049 |
| tuple_for_each_cx.test | COMPILE | 0.025186 | 0.053927 | 0.076985 | — | — | — |
| tuple_apply.test | RUN | 0.143864 | 0.370930 | 0.469748 | 0.001197 | 0.001371 | 0.001113 |
| tuple_apply_cx.test | COMPILE | 0.038710 | 0.073266 | 0.104154 | — | — | — |
| construct_from_tuple.test | RUN | 0.140783 | 0.396339 | 0.453483 | 0.001198 | 0.001201 | 0.001011 |
| construct_from_tuple_cx.test | COMPILE | 0.038634 | 0.075175 | 0.104282 | — | — | — |
| tuple_transform.test | RUN | 0.223889 | 0.816883 | 0.890975 | 0.001536 | 0.001389 | 0.001122 |
| tuple_transform_2.test | RUN | 0.197386 | 0.585443 | 0.789984 | 0.001285 | 0.001274 | 0.001101 |
| tuple_transform_cx.test | COMPILE | 0.033099 | 0.073584 | 0.104154 | — | — | — |
| mp_set_contains.test | RUN | 0.145025 | 0.534935 | 0.465710 | 0.001134 | 0.001328 | 0.001108 |
| mp_set_push_back.test | RUN | 0.190955 | 1.693155 | 0.798300 | 0.001338 | 0.001221 | 0.001111 |
| mp_set_push_front.test | RUN | 0.250215 | 2.008822 | 0.936151 | 0.001332 | 0.001335 | 0.001150 |
| mp_is_set.test | RUN | 0.142253 | 0.541259 | 0.461994 | 0.001236 | 0.001194 | 0.001280 |
| mp_set_union.test | RUN | 0.184111 | 1.418517 | 0.764939 | 0.001248 | 0.001321 | 0.001079 |
| mp_set_union_sf.test | RUN | 0.140624 | 0.429621 | 0.419806 | 0.001273 | 0.001154 | 0.001166 |
| mp_set_difference.test | RUN | 0.167629 | 1.121954 | 0.639134 | 0.001328 | 0.001167 | 0.001176 |
| mp_set_difference_sf.test | RUN | 0.135265 | 0.434617 | 0.423076 | 0.001326 | 0.001236 | 0.001056 |
| mp_set_intersection.test | RUN | 0.166598 | 1.100286 | 0.634042 | 0.001172 | 0.001321 | 0.001034 |
| mp_set_intersection_sf.test | RUN | 0.140497 | 0.428569 | 0.425981 | 0.001112 | 0.001161 | 0.001037 |
| mp_all.test | RUN | 0.142035 | 0.533826 | 0.460058 | 0.001140 | 0.001140 | 0.001165 |
| mp_all_2.test | RUN | 0.416780 | 1.154803 | 1.047649 | 0.001378 | 0.001179 | 0.001090 |
| mp_and.test | RUN | 0.145637 | 0.527303 | 0.440188 | 0.001325 | 0.001260 | 0.001039 |
| mp_any.test | RUN | 0.138413 | 0.538474 | 0.469915 | 0.001148 | 0.001309 | 0.001240 |
| mp_any_2.test | RUN | 0.411429 | 1.156387 | 1.032327 | 0.001202 | 0.001206 | 0.001047 |
| mp_or.test | RUN | 0.144052 | 0.530839 | 0.447674 | 0.001348 | 0.001240 | 0.001168 |
| mp_same.test | RUN | 0.277795 | 0.891104 | 0.696623 | 0.001206 | 0.001208 | 0.001196 |
| mp_plus.test | RUN | 0.141871 | 0.639018 | 0.534487 | 0.001130 | 0.001272 | 0.000953 |
| mp_less.test | RUN | 0.143725 | 0.539447 | 0.468799 | 0.001444 | 0.001157 | 0.000927 |
| mp_min.test | RUN | 0.137221 | 0.471824 | 0.453402 | 0.001049 | 0.001383 | 0.001134 |
| mp_max.test | RUN | 0.140278 | 0.544390 | 0.466069 | 0.001141 | 0.001285 | 0.001156 |
| mp_similar.test | RUN | 0.142307 | 0.537688 | 0.456601 | 0.001027 | 0.001346 | 0.001085 |
| mp_map_find.test | RUN | 0.165008 | 0.986538 | 0.614252 | 0.001462 | 0.001274 | 0.001084 |
| mp_map_find_2.test | RUN | 0.157452 | 0.373882 | 0.526842 | 0.001289 | 0.001254 | 0.001328 |
| mp_map_find_3.test | RUN | 0.152931 | 0.374012 | 0.512757 | 0.001164 | 0.001203 | 0.001006 |
| mp_map_find_4.test | RUN | 0.142248 | 0.352588 | 0.476224 | 0.001329 | 0.001229 | 0.001034 |
| mp_map_contains.test | RUN | 0.149895 | 0.545299 | 0.474258 | 0.001250 | 0.001257 | 0.001047 |
| mp_map_insert.test | RUN | 0.199349 | 1.898952 | 0.870541 | 0.001041 | 0.001261 | 0.001035 |
| mp_map_replace.test | RUN | 0.265823 | 2.134465 | 1.027177 | 0.001222 | 0.001397 | 0.001051 |
| mp_map_erase.test | RUN | 0.190930 | 1.587370 | 0.840567 | 0.001315 | 0.001324 | 0.001034 |
| mp_map_update.test | RUN | 0.169933 | 1.033933 | 0.640002 | 0.001192 | 0.001327 | 0.001039 |
| mp_map_update_q.test | RUN | 0.165482 | 1.033391 | 0.643690 | 0.001411 | 0.001387 | 0.001016 |
| mp_map_keys.test | RUN | 0.164246 | 0.901832 | 0.622901 | 0.001422 | 0.001242 | 0.001064 |
| mp_is_map.test | RUN | 0.150458 | 0.554500 | 0.489020 | 0.001362 | 0.001213 | 0.001175 |
| mp_bind.test | RUN | 0.188624 | 1.670018 | 0.769168 | 0.001232 | 0.001262 | 0.001153 |
| mp_bind_q.test | RUN | 0.163707 | 1.030138 | 0.614398 | 0.001444 | 0.001200 | 0.001153 |
| mp_bind_front.test | RUN | 0.164732 | 1.129663 | 0.588475 | 0.001147 | 0.001336 | 0.001074 |
| mp_bind_back.test | RUN | 0.160680 | 1.108590 | 0.588785 | 0.001414 | 0.001176 | 0.000962 |
| mp_lambda.test | RUN | 0.387348 | 3.384709 | 1.594182 | 0.001195 | 0.000891 | 0.001135 |
| mpl.test | RUN | 0.327662 | 0.855860 | 1.262558 | 0.001295 | 0.001303 | 0.001057 |
| mpl_list.test | RUN | 0.181418 | 0.662641 | 0.577785 | 0.001445 | 0.001363 | 0.001061 |
| mpl_tuple.test | RUN | 0.178834 | 0.656260 | 0.577083 | 0.001214 | 0.001276 | 0.000922 |
| version.test | RUN | 0.090576 | 0.233416 | 0.289635 | 0.001382 | 0.001331 | 0.001276 |
| mp11_version.test | RUN | 0.110670 | 0.271326 | 0.334036 | 0.001167 | 0.001198 | 0.001078 |
| list_version.test | RUN | 0.093066 | 0.241648 | 0.298721 | 0.001237 | 0.001147 | 0.001133 |
| algorithm_version.test | RUN | 0.102184 | 0.255873 | 0.315759 | 0.001167 | 0.001146 | 0.001112 |
| integral_version.test | RUN | 0.088817 | 0.232166 | 0.287426 | 0.001503 | 0.001238 | 0.001022 |
| utility_version.test | RUN | 0.091989 | 0.235842 | 0.289425 | 0.001197 | 0.001267 | 0.001074 |
| function_version.test | RUN | 0.094372 | 0.240838 | 0.300043 | 0.001136 | 0.001277 | 0.001088 |
| map_version.test | RUN | 0.108600 | 0.255869 | 0.314736 | 0.001326 | 0.001209 | 0.001045 |
| set_version.test | RUN | 0.093866 | 0.240010 | 0.296349 | 0.001239 | 0.001106 | 0.001090 |
| bind_version.test | RUN | 0.104734 | 0.255814 | 0.313400 | 0.001161 | 0.001224 | 0.001041 |
| integer_sequence_version.test | RUN | 0.092705 | 0.232286 | 0.196519 | 0.001305 | 0.001083 | 0.000829 |
| tuple_version.test | RUN | 0.105573 | 0.253277 | 0.294655 | 0.000929 | 0.000860 | 0.000832 |
| mpl_version.test | RUN | 0.074389 | 0.197900 | 0.303229 | 0.000920 | 0.000888 | 0.000811 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.005× | 1.004×, 1.007× | 1.008× |
| clang | 1.089× | 1.096×, 1.081× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000744s | 0.000726s | 0.000728s | byte equality observed |
| bind_version.test | 10 | 0.000734s | 0.000729s | 0.000737s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000755s | 0.000733s | 0.000729s | byte equality observed |
| function_version.test | 10 | 0.000742s | 0.000720s | 0.000741s | byte equality observed |
| integer_sequence.test | 10 | 0.000734s | 0.000739s | 0.000740s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000736s | 0.000745s | 0.000718s | byte equality observed |
| integral.test | 10 | 0.000741s | 0.000743s | 0.000716s | byte equality observed |
| integral_version.test | 10 | 0.000739s | 0.000735s | 0.000739s | byte equality observed |
| list_version.test | 10 | 0.000723s | 0.000748s | 0.000727s | byte equality observed |
| map_version.test | 10 | 0.000737s | 0.000753s | 0.000739s | byte equality observed |
| mp11_version.test | 10 | 0.000750s | 0.000744s | 0.000739s | byte equality observed |
| mp_all.test | 10 | 0.000738s | 0.000740s | 0.000746s | byte equality observed |
| mp_all_2.test | 10 | 0.000741s | 0.000748s | 0.000799s | byte equality observed |
| mp_all_of.test | 10 | 0.000743s | 0.000742s | 0.000821s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000729s | 0.000740s | 0.000812s | byte equality observed |
| mp_and.test | 10 | 0.000744s | 0.000747s | 0.000794s | byte equality observed |
| mp_any.test | 10 | 0.000741s | 0.000734s | 0.000823s | byte equality observed |
| mp_any_2.test | 10 | 0.000721s | 0.000752s | 0.000830s | byte equality observed |
| mp_any_of.test | 10 | 0.000729s | 0.000745s | 0.000808s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000715s | 0.000749s | 0.000825s | byte equality observed |
| mp_append.test | 10 | 0.000746s | 0.000763s | 0.000840s | byte equality observed |
| mp_append_2.test | 10 | 0.000806s | 0.000758s | 0.000830s | byte equality observed |
| mp_append_3.test | 10 | 0.000377s | 0.000356s | 0.000804s | byte equality observed |
| mp_append_sf.test | 10 | 0.000813s | 0.000750s | 0.000789s | byte equality observed |
| mp_apply_q.test | 10 | 0.000815s | 0.000757s | 0.000816s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000813s | 0.000752s | 0.000796s | byte equality observed |
| mp_assign.test | 10 | 0.000836s | 0.000743s | 0.000809s | byte equality observed |
| mp_assign_2.test | 10 | 0.000366s | 0.000344s | 0.000789s | byte equality observed |
| mp_at.test | 10 | 0.000799s | 0.000731s | 0.000770s | byte equality observed |
| mp_at_2.test | 10 | 0.000371s | 0.000356s | 0.000828s | byte equality observed |
| mp_at_sf.test | 10 | 0.000798s | 0.000741s | 0.000789s | byte equality observed |
| mp_back.test | 10 | 0.000797s | 0.000775s | 0.000789s | byte equality observed |
| mp_back_2.test | 10 | 0.000369s | 0.000367s | 0.000766s | byte equality observed |
| mp_bind.test | 10 | 0.000784s | 0.000814s | 0.000791s | byte equality observed |
| mp_bind_back.test | 10 | 0.000804s | 0.000845s | 0.000828s | byte equality observed |
| mp_bind_front.test | 10 | 0.000811s | 0.000858s | 0.000816s | byte equality observed |
| mp_bind_q.test | 10 | 0.000795s | 0.000843s | 0.000818s | byte equality observed |
| mp_clear.test | 10 | 0.000808s | 0.000806s | 0.000810s | byte equality observed |
| mp_clear_2.test | 10 | 0.000363s | 0.000373s | 0.000792s | byte equality observed |
| mp_compose.test | 10 | 0.000782s | 0.000818s | 0.000790s | byte equality observed |
| mp_cond.test | 10 | 0.000796s | 0.000834s | 0.000805s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000825s | 0.000853s | 0.000782s | byte equality observed |
| mp_contains.test | 10 | 0.000815s | 0.000858s | 0.000837s | byte equality observed |
| mp_copy_if.test | 10 | 0.000811s | 0.000813s | 0.000813s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000798s | 0.000818s | 0.000821s | byte equality observed |
| mp_count.test | 10 | 0.000799s | 0.000826s | 0.000824s | byte equality observed |
| mp_count_if.test | 10 | 0.000815s | 0.000813s | 0.000797s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000810s | 0.000836s | 0.000809s | byte equality observed |
| mp_defer.test | 10 | 0.000799s | 0.000813s | 0.000820s | byte equality observed |
| mp_drop.test | 10 | 0.000789s | 0.000805s | 0.000780s | byte equality observed |
| mp_drop_2.test | 10 | 0.000364s | 0.000370s | 0.000808s | byte equality observed |
| mp_empty.test | 10 | 0.000787s | 0.000802s | 0.000810s | byte equality observed |
| mp_empty_2.test | 10 | 0.000375s | 0.000371s | 0.000781s | byte equality observed |
| mp_erase.test | 10 | 0.000810s | 0.000831s | 0.000779s | byte equality observed |
| mp_erase_2.test | 10 | 0.000369s | 0.000370s | 0.000810s | byte equality observed |
| mp_eval_if.test | 10 | 0.000796s | 0.000802s | 0.000787s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000789s | 0.000813s | 0.000811s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000838s | 0.000820s | 0.000777s | byte equality observed |
| mp_eval_or.test | 10 | 0.000821s | 0.000819s | 0.000795s | byte equality observed |
| mp_fill.test | 10 | 0.000807s | 0.000810s | 0.000789s | byte equality observed |
| mp_fill_2.test | 10 | 0.000364s | 0.000368s | 0.000786s | byte equality observed |
| mp_filter.test | 10 | 0.000807s | 0.000808s | 0.000770s | byte equality observed |
| mp_find.test | 10 | 0.000805s | 0.000817s | 0.000780s | byte equality observed |
| mp_find_if.test | 10 | 0.000817s | 0.000847s | 0.000805s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000818s | 0.000834s | 0.000813s | byte equality observed |
| mp_flatten.test | 10 | 0.000823s | 0.000825s | 0.000830s | byte equality observed |
| mp_fold.test | 10 | 0.000835s | 0.000824s | 0.000797s | byte equality observed |
| mp_fold_q.test | 10 | 0.000848s | 0.000854s | 0.000785s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000813s | 0.000809s | 0.000771s | byte equality observed |
| mp_for_each.test | 10 | 0.000801s | 0.000803s | 0.000797s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000811s | 0.000812s | 0.000780s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000819s | 0.000830s | 0.000804s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000836s | 0.000790s | 0.000797s | byte equality observed |
| mp_front.test | 10 | 0.000793s | 0.000793s | 0.000797s | byte equality observed |
| mp_front_2.test | 10 | 0.000373s | 0.000371s | 0.000805s | byte equality observed |
| mp_identity.test | 10 | 0.000780s | 0.000821s | 0.000778s | byte equality observed |
| mp_if.test | 10 | 0.000782s | 0.000822s | 0.000804s | byte equality observed |
| mp_if_sf.test | 10 | 0.000821s | 0.000823s | 0.000840s | byte equality observed |
| mp_inherit.test | 10 | 0.000796s | 0.000831s | 0.000793s | byte equality observed |
| mp_insert.test | 10 | 0.000816s | 0.000832s | 0.000805s | byte equality observed |
| mp_insert_2.test | 10 | 0.000369s | 0.000364s | 0.000803s | byte equality observed |
| mp_intersperse.test | 10 | 0.000823s | 0.000839s | 0.000811s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000811s | 0.000823s | 0.000834s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000798s | 0.000824s | 0.000832s | byte equality observed |
| mp_iota.test | 10 | 0.000790s | 0.000832s | 0.000810s | byte equality observed |
| mp_iota_2.test | 10 | 0.000807s | 0.000834s | 0.000817s | byte equality observed |
| mp_is_list.test | 10 | 0.000813s | 0.000820s | 0.000801s | byte equality observed |
| mp_is_map.test | 10 | 0.000783s | 0.000801s | 0.000793s | byte equality observed |
| mp_is_set.test | 10 | 0.000801s | 0.000820s | 0.000825s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000792s | 0.000833s | 0.000829s | byte equality observed |
| mp_iterate.test | 10 | 0.000803s | 0.000832s | 0.000815s | byte equality observed |
| mp_join.test | 10 | 0.000811s | 0.000788s | 0.000770s | byte equality observed |
| mp_lambda.test | 10 | 0.000820s | 0.000822s | 0.000788s | byte equality observed |
| mp_less.test | 10 | 0.000798s | 0.000772s | 0.000817s | byte equality observed |
| mp_list_c.test | 10 | 0.000807s | 0.000806s | 0.000778s | byte equality observed |
| mp_list_v.test | 10 | 0.000373s | 0.000366s | 0.000782s | byte equality observed |
| mp_map_contains.test | 10 | 0.000792s | 0.000806s | 0.000796s | byte equality observed |
| mp_map_erase.test | 10 | 0.000791s | 0.000791s | 0.000795s | byte equality observed |
| mp_map_find.test | 10 | 0.000792s | 0.000796s | 0.000825s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000788s | 0.000794s | 0.000788s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000819s | 0.000793s | 0.000779s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000794s | 0.000809s | 0.000823s | byte equality observed |
| mp_map_insert.test | 10 | 0.000796s | 0.000833s | 0.000802s | byte equality observed |
| mp_map_keys.test | 10 | 0.000808s | 0.000834s | 0.000808s | byte equality observed |
| mp_map_replace.test | 10 | 0.000814s | 0.000856s | 0.000811s | byte equality observed |
| mp_map_update.test | 10 | 0.000790s | 0.000829s | 0.000823s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000803s | 0.000836s | 0.000786s | byte equality observed |
| mp_max.test | 10 | 0.000772s | 0.000853s | 0.000820s | byte equality observed |
| mp_max_element.test | 10 | 0.000806s | 0.000809s | 0.000806s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000372s | 0.000368s | 0.000784s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000791s | 0.000820s | 0.000811s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000368s | 0.000366s | 0.000776s | byte equality observed |
| mp_min.test | 10 | 0.000784s | 0.000802s | 0.000816s | byte equality observed |
| mp_min_element.test | 10 | 0.000794s | 0.000801s | 0.000828s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000372s | 0.000374s | 0.000767s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000785s | 0.000806s | 0.000782s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000373s | 0.000372s | 0.000821s | byte equality observed |
| mp_none_of.test | 10 | 0.000816s | 0.000814s | 0.000771s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000803s | 0.000811s | 0.000812s | byte equality observed |
| mp_not_fn.test | 10 | 0.000805s | 0.000802s | 0.000805s | byte equality observed |
| mp_nth_element.test | 10 | 0.000796s | 0.000803s | 0.000785s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000816s | 0.000820s | 0.000801s | byte equality observed |
| mp_or.test | 10 | 0.000804s | 0.000805s | 0.000791s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000794s | 0.000818s | 0.000814s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000818s | 0.000829s | 0.000826s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000837s | 0.000861s | 0.000785s | byte equality observed |
| mp_partition.test | 10 | 0.000809s | 0.000842s | 0.000822s | byte equality observed |
| mp_partition_q.test | 10 | 0.000799s | 0.000809s | 0.000831s | byte equality observed |
| mp_plus.test | 10 | 0.000808s | 0.000810s | 0.000789s | byte equality observed |
| mp_pop_back.test | 10 | 0.000801s | 0.000816s | 0.000799s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000372s | 0.000379s | 0.000768s | byte equality observed |
| mp_pop_front.test | 10 | 0.000794s | 0.000803s | 0.000782s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000370s | 0.000366s | 0.000807s | byte equality observed |
| mp_power_set.test | 10 | 0.000802s | 0.000817s | 0.000807s | byte equality observed |
| mp_product.test | 10 | 0.000796s | 0.000818s | 0.000823s | byte equality observed |
| mp_push_back.test | 10 | 0.000815s | 0.000813s | 0.000824s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000368s | 0.000374s | 0.000805s | byte equality observed |
| mp_push_front.test | 10 | 0.000794s | 0.000798s | 0.000800s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000370s | 0.000367s | 0.000786s | byte equality observed |
| mp_quote.test | 10 | 0.000825s | 0.000794s | 0.000773s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000828s | 0.000810s | 0.000816s | byte equality observed |
| mp_remove.test | 10 | 0.000806s | 0.000839s | 0.000801s | byte equality observed |
| mp_remove_if.test | 10 | 0.000815s | 0.000819s | 0.000821s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000806s | 0.000799s | 0.000791s | byte equality observed |
| mp_rename.test | 10 | 0.000790s | 0.000793s | 0.000795s | byte equality observed |
| mp_rename_2.test | 10 | 0.000376s | 0.000369s | 0.000783s | byte equality observed |
| mp_rename_v.test | 10 | 0.000366s | 0.000366s | 0.000756s | byte equality observed |
| mp_repeat.test | 10 | 0.000807s | 0.000830s | 0.000792s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000368s | 0.000371s | 0.000774s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000828s | 0.000806s | 0.000793s | byte equality observed |
| mp_replace.test | 10 | 0.000814s | 0.000813s | 0.000810s | byte equality observed |
| mp_replace_at.test | 10 | 0.000815s | 0.000818s | 0.000801s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000809s | 0.000805s | 0.000789s | byte equality observed |
| mp_replace_front.test | 10 | 0.000802s | 0.000794s | 0.000795s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000371s | 0.000362s | 0.000749s | byte equality observed |
| mp_replace_if.test | 10 | 0.000826s | 0.000812s | 0.000789s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000792s | 0.000808s | 0.000777s | byte equality observed |
| mp_replace_second.test | 10 | 0.000787s | 0.000808s | 0.000800s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000367s | 0.000373s | 0.000787s | byte equality observed |
| mp_replace_third.test | 10 | 0.000793s | 0.000815s | 0.000809s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000374s | 0.000380s | 0.000808s | byte equality observed |
| mp_reverse.test | 10 | 0.000796s | 0.000826s | 0.000778s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000830s | 0.000841s | 0.000822s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000792s | 0.000813s | 0.000827s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000798s | 0.000814s | 0.000808s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000808s | 0.000816s | 0.000838s | byte equality observed |
| mp_same.test | 10 | 0.000812s | 0.000820s | 0.000842s | byte equality observed |
| mp_second.test | 10 | 0.000792s | 0.000801s | 0.000822s | byte equality observed |
| mp_second_2.test | 10 | 0.000371s | 0.000371s | 0.000776s | byte equality observed |
| mp_set_contains.test | 10 | 0.000824s | 0.000795s | 0.000785s | byte equality observed |
| mp_set_difference.test | 10 | 0.000797s | 0.000794s | 0.000828s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000822s | 0.000797s | 0.000818s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000834s | 0.000780s | 0.000820s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000782s | 0.000769s | 0.000793s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000794s | 0.000791s | 0.000788s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000822s | 0.000804s | 0.000804s | byte equality observed |
| mp_set_union.test | 10 | 0.000812s | 0.000818s | 0.000820s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000836s | 0.000830s | 0.000811s | byte equality observed |
| mp_similar.test | 10 | 0.000835s | 0.000840s | 0.000804s | byte equality observed |
| mp_size.test | 10 | 0.000795s | 0.000819s | 0.000797s | byte equality observed |
| mp_size_2.test | 10 | 0.000378s | 0.000371s | 0.000793s | byte equality observed |
| mp_slice.test | 10 | 0.000824s | 0.000828s | 0.000790s | byte equality observed |
| mp_slice_2.test | 10 | 0.000368s | 0.000377s | 0.000766s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000834s | 0.000813s | 0.000779s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000836s | 0.000817s | 0.000774s | byte equality observed |
| mp_sort.test | 10 | 0.000802s | 0.000801s | 0.000822s | byte equality observed |
| mp_sort_q.test | 10 | 0.000783s | 0.000813s | 0.000828s | byte equality observed |
| mp_split.test | 10 | 0.000816s | 0.000821s | 0.000796s | byte equality observed |
| mp_starts_with.test | 10 | 0.000813s | 0.000803s | 0.000786s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000822s | 0.000785s | 0.000800s | byte equality observed |
| mp_take.test | 10 | 0.000810s | 0.000805s | 0.000817s | byte equality observed |
| mp_take_2.test | 10 | 0.000373s | 0.000373s | 0.000799s | byte equality observed |
| mp_third.test | 10 | 0.000798s | 0.000798s | 0.000798s | byte equality observed |
| mp_third_2.test | 10 | 0.000367s | 0.000369s | 0.000763s | byte equality observed |
| mp_transform.test | 10 | 0.000798s | 0.000819s | 0.000779s | byte equality observed |
| mp_transform_2.test | 10 | 0.000815s | 0.000765s | 0.000787s | byte equality observed |
| mp_transform_front.test | 10 | 0.000794s | 0.000810s | 0.000808s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000369s | 0.000367s | 0.000792s | byte equality observed |
| mp_transform_if.test | 10 | 0.000799s | 0.000797s | 0.000786s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000817s | 0.000825s | 0.000810s | byte equality observed |
| mp_transform_q.test | 10 | 0.000807s | 0.000804s | 0.000807s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000816s | 0.000836s | 0.000796s | byte equality observed |
| mp_transform_second.test | 10 | 0.000800s | 0.000819s | 0.000797s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000373s | 0.000375s | 0.000757s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000813s | 0.000779s | 0.000789s | byte equality observed |
| mp_transform_third.test | 10 | 0.000800s | 0.000803s | 0.000808s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000373s | 0.000373s | 0.000809s | byte equality observed |
| mp_unique.test | 10 | 0.000796s | 0.000790s | 0.000790s | byte equality observed |
| mp_unique_if.test | 10 | 0.000839s | 0.000819s | 0.000822s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000830s | 0.000835s | 0.000815s | byte equality observed |
| mp_valid.test | 10 | 0.000820s | 0.000814s | 0.000811s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000782s | 0.000850s | 0.000807s | byte equality observed |
| mp_value.test | 10 | 0.000365s | 0.000371s | 0.000779s | byte equality observed |
| mp_with_index.test | 10 | 0.001109s | 0.001087s | 0.000998s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000369s | 0.000364s | 0.000781s | byte equality observed |
| mpl.test | 10 | 0.000810s | 0.000795s | 0.000804s | byte equality observed |
| mpl_list.test | 10 | 0.000836s | 0.000816s | 0.000813s | byte equality observed |
| mpl_tuple.test | 10 | 0.000795s | 0.000796s | 0.000792s | byte equality observed |
| mpl_version.test | 10 | 0.000804s | 0.000801s | 0.000800s | byte equality observed |
| set_version.test | 10 | 0.000828s | 0.000825s | 0.000800s | byte equality observed |
| tuple_apply.test | 10 | 0.000818s | 0.000838s | 0.000786s | byte equality observed |
| tuple_for_each.test | 10 | 0.000815s | 0.000814s | 0.000810s | byte equality observed |
| tuple_transform.test | 10 | 0.000801s | 0.000820s | 0.000793s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000817s | 0.000793s | 0.000810s | byte equality observed |
| tuple_version.test | 10 | 0.000797s | 0.000820s | 0.000826s | byte equality observed |
| utility_version.test | 10 | 0.000782s | 0.000808s | 0.000807s | byte equality observed |
| version.test | 10 | 0.000822s | 0.000798s | 0.000810s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
