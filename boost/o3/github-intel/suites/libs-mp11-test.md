# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.028642 | 0.057094 | 0.086136 | — | — | — |
| complex_h.test | COMPILE | 0.113500 | 0.240270 | 0.346513 | — | — | — |
| mp_size.test | RUN | 0.138464 | 0.822298 | 0.454328 | 0.001139 | 0.001176 | 0.000962 |
| mp_size_2.test | RUN | 0.012601 | 0.028638 | 0.038131 | 0.000476 | 0.000469 | 0.001004 |
| mp_empty.test | RUN | 0.126743 | 0.516747 | 0.444404 | 0.001034 | 0.001266 | 0.001026 |
| mp_empty_2.test | RUN | 0.012280 | 0.029142 | 0.036854 | 0.000517 | 0.000455 | 0.001052 |
| mp_assign.test | RUN | 0.149572 | 1.100807 | 0.603519 | 0.001117 | 0.001264 | 0.001047 |
| mp_assign_2.test | RUN | 0.010518 | 0.029339 | 0.037583 | 0.000465 | 0.000491 | 0.000954 |
| mp_clear.test | RUN | 0.129366 | 0.460272 | 0.418967 | 0.001007 | 0.001198 | 0.000997 |
| mp_clear_2.test | RUN | 0.012345 | 0.027859 | 0.036747 | 0.000471 | 0.000495 | 0.001032 |
| mp_front.test | RUN | 0.139337 | 0.745557 | 0.500747 | 0.001130 | 0.001376 | 0.001045 |
| mp_front_2.test | RUN | 0.012079 | 0.028130 | 0.038477 | 0.000498 | 0.000495 | 0.000946 |
| mp_pop_front.test | RUN | 0.137443 | 0.783275 | 0.511346 | 0.000905 | 0.001178 | 0.001044 |
| mp_pop_front_2.test | RUN | 0.011920 | 0.026691 | 0.034429 | 0.000458 | 0.000507 | 0.000980 |
| mp_second.test | RUN | 0.140264 | 0.490304 | 0.457655 | 0.001026 | 0.001217 | 0.001018 |
| mp_second_2.test | RUN | 0.012301 | 0.027535 | 0.036800 | 0.000470 | 0.000476 | 0.000986 |
| mp_third.test | RUN | 0.127268 | 0.451627 | 0.444083 | 0.001098 | 0.001181 | 0.001060 |
| mp_third_2.test | RUN | 0.012169 | 0.027402 | 0.036595 | 0.000453 | 0.000407 | 0.001007 |
| mp_push_front.test | RUN | 0.178794 | 1.687409 | 0.819007 | 0.001101 | 0.001280 | 0.001078 |
| mp_push_front_2.test | RUN | 0.011121 | 0.028583 | 0.036037 | 0.000371 | 0.000504 | 0.001011 |
| mp_push_back.test | RUN | 0.181862 | 1.693500 | 0.808035 | 0.001061 | 0.001252 | 0.001091 |
| mp_push_back_2.test | RUN | 0.011638 | 0.029471 | 0.038518 | 0.000490 | 0.000482 | 0.000976 |
| mp_rename.test | RUN | 0.170851 | 1.559590 | 0.693219 | 0.001081 | 0.001196 | 0.000997 |
| mp_rename_2.test | RUN | 0.011710 | 0.027740 | 0.037149 | 0.000442 | 0.000476 | 0.000962 |
| mp_append.test | RUN | 0.176218 | 1.750446 | 0.762095 | 0.001195 | 0.001189 | 0.001028 |
| mp_append_2.test | RUN | 0.411318 | 3.930335 | 1.046141 | 0.001190 | 0.001196 | 0.001001 |
| mp_append_3.test | RUN | 0.011878 | 0.028442 | 0.039120 | 0.000502 | 0.000497 | 0.000996 |
| mp_append_sf.test | RUN | 0.126705 | 0.413581 | 0.415887 | 0.001075 | 0.001254 | 0.001023 |
| mp_replace_front.test | RUN | 0.153913 | 1.258349 | 0.627443 | 0.001142 | 0.001077 | 0.000961 |
| mp_replace_front_2.test | RUN | 0.011752 | 0.027727 | 0.040182 | 0.000473 | 0.000493 | 0.000981 |
| mp_replace_second.test | RUN | 0.146602 | 0.794052 | 0.571568 | 0.000996 | 0.001163 | 0.001024 |
| mp_replace_second_2.test | RUN | 0.012785 | 0.027703 | 0.037200 | 0.000480 | 0.000498 | 0.000996 |
| mp_replace_third.test | RUN | 0.143449 | 0.647739 | 0.522290 | 0.001131 | 0.000969 | 0.001049 |
| mp_replace_third_2.test | RUN | 0.011215 | 0.029880 | 0.037857 | 0.000458 | 0.000461 | 0.000978 |
| mp_apply_q.test | RUN | 0.166560 | 1.541086 | 0.706495 | 0.000951 | 0.001162 | 0.001055 |
| mp_apply_q_sf.test | RUN | 0.132190 | 0.433298 | 0.408064 | 0.001205 | 0.001195 | 0.001054 |
| mp_is_list.test | RUN | 0.129145 | 0.509480 | 0.435785 | 0.001064 | 0.001178 | 0.001025 |
| mp_list_c.test | RUN | 0.139474 | 0.627700 | 0.487989 | 0.001047 | 0.001296 | 0.001034 |
| mp_transform_front.test | RUN | 0.150649 | 1.265474 | 0.609543 | 0.001137 | 0.001199 | 0.001022 |
| mp_transform_front_2.test | RUN | 0.012306 | 0.029585 | 0.038770 | 0.000521 | 0.000455 | 0.001006 |
| mp_transform_second.test | RUN | 0.144542 | 1.072828 | 0.568713 | 0.000870 | 0.001283 | 0.001026 |
| mp_transform_second_2.test | RUN | 0.010630 | 0.027088 | 0.037571 | 0.000437 | 0.000490 | 0.000996 |
| mp_transform_third.test | RUN | 0.136678 | 0.807440 | 0.492976 | 0.001103 | 0.001246 | 0.000981 |
| mp_transform_third_2.test | RUN | 0.012033 | 0.027797 | 0.037134 | 0.000494 | 0.000475 | 0.001017 |
| mp_list_v.test | RUN | 0.012621 | 0.027273 | 0.037124 | 0.000476 | 0.000503 | 0.000930 |
| mp_rename_v.test | RUN | 0.012178 | 0.027705 | 0.037077 | 0.000479 | 0.000498 | 0.001012 |
| mp_is_value_list.test | RUN | 0.118383 | 0.311936 | 0.397088 | 0.001194 | 0.001114 | 0.001054 |
| mp_transform.test | RUN | 0.328672 | 2.657219 | 1.342504 | 0.001235 | 0.001148 | 0.001066 |
| mp_transform_2.test | RUN | 0.119886 | 0.272599 | 0.385257 | 0.001161 | 0.001279 | 0.001012 |
| mp_transform_q.test | RUN | 0.322151 | 2.555326 | 1.271260 | 0.001153 | 0.001134 | 0.001029 |
| mp_transform_q_2.test | RUN | 0.324188 | 0.781811 | 1.598311 | 0.001142 | 0.001269 | 0.001168 |
| mp_transform_sf.test | RUN | 0.138359 | 0.435038 | 0.443779 | 0.001098 | 0.001089 | 0.001108 |
| mp_transform_if.test | RUN | 0.168391 | 1.242112 | 0.677011 | 0.001346 | 0.001296 | 0.001088 |
| mp_transform_if_q.test | RUN | 0.172247 | 1.233577 | 0.676500 | 0.001073 | 0.000929 | 0.001046 |
| mp_filter.test | RUN | 0.147690 | 0.733676 | 0.507052 | 0.001093 | 0.001320 | 0.000932 |
| mp_fill.test | RUN | 0.143115 | 0.546807 | 0.489305 | 0.001045 | 0.001188 | 0.001056 |
| mp_fill_2.test | RUN | 0.021771 | 0.042288 | 0.062242 | 0.000469 | 0.000468 | 0.001002 |
| mp_count.test | RUN | 0.265741 | 1.325624 | 0.748245 | 0.001206 | 0.001343 | 0.001038 |
| mp_count_if.test | RUN | 0.282398 | 1.361007 | 0.843243 | 0.001031 | 0.001150 | 0.001019 |
| mp_count_if_q.test | RUN | 0.145783 | 0.891338 | 0.467305 | 0.001293 | 0.001307 | 0.001091 |
| mp_contains.test | RUN | 0.137774 | 0.530272 | 0.449465 | 0.001264 | 0.001258 | 0.001004 |
| mp_starts_with.test | RUN | 0.139507 | 0.526989 | 0.461586 | 0.001242 | 0.001161 | 0.001061 |
| mp_starts_with_sf.test | RUN | 0.132601 | 0.438966 | 0.432001 | 0.001129 | 0.001125 | 0.001051 |
| mp_repeat.test | RUN | 0.201126 | 2.245632 | 0.881167 | 0.001116 | 0.001180 | 0.001019 |
| mp_repeat_2.test | RUN | 0.021206 | 0.044400 | 0.065897 | 0.000450 | 0.000493 | 0.001064 |
| mp_repeat_3.test | RUN | 0.172356 | 0.281619 | 0.423997 | 0.001387 | 0.001139 | 0.001112 |
| mp_product.test | RUN | 0.165921 | 1.347480 | 0.641025 | 0.001228 | 0.001232 | 0.001010 |
| mp_drop.test | RUN | 0.172220 | 1.678848 | 0.708899 | 0.001025 | 0.001253 | 0.001025 |
| mp_drop_2.test | RUN | 0.020413 | 0.044497 | 0.065955 | 0.000518 | 0.000501 | 0.000771 |
| mp_iota.test | RUN | 0.166867 | 1.417705 | 0.653420 | 0.001249 | 0.001048 | 0.001005 |
| mp_iota_2.test | RUN | 0.182786 | 1.714372 | 0.748176 | 0.001119 | 0.001344 | 0.001027 |
| mp_at.test | RUN | 0.148676 | 0.742847 | 0.507112 | 0.001119 | 0.001134 | 0.001035 |
| mp_at_2.test | RUN | 0.020672 | 0.044216 | 0.065991 | 0.000455 | 0.000504 | 0.000991 |
| mp_at_sf.test | RUN | 0.133857 | 0.436226 | 0.437592 | 0.001223 | 0.001268 | 0.000976 |
| mp_take.test | RUN | 0.243191 | 2.203979 | 0.883548 | 0.001300 | 0.001175 | 0.001081 |
| mp_take_2.test | RUN | 0.021080 | 0.043248 | 0.064089 | 0.000462 | 0.000471 | 0.000928 |
| mp_slice.test | RUN | 0.284233 | 2.274707 | 1.150900 | 0.001153 | 0.001308 | 0.001041 |
| mp_slice_2.test | RUN | 0.019781 | 0.043141 | 0.063001 | 0.000490 | 0.000472 | 0.001013 |
| mp_replace.test | RUN | 0.172998 | 1.125741 | 0.713427 | 0.001177 | 0.001171 | 0.001011 |
| mp_replace_if.test | RUN | 0.165288 | 0.991762 | 0.659848 | 0.001108 | 0.001135 | 0.001040 |
| mp_replace_if_q.test | RUN | 0.165946 | 0.987385 | 0.671065 | 0.001095 | 0.001261 | 0.001083 |
| mp_copy_if.test | RUN | 0.167906 | 1.403185 | 0.611672 | 0.001094 | 0.001254 | 0.001026 |
| mp_copy_if_q.test | RUN | 0.166816 | 1.408748 | 0.632434 | 0.001081 | 0.001116 | 0.001023 |
| mp_remove.test | RUN | 0.162631 | 0.941398 | 0.630257 | 0.001063 | 0.001212 | 0.001053 |
| mp_remove_if.test | RUN | 0.171306 | 1.478858 | 0.671171 | 0.001167 | 0.001175 | 0.001070 |
| mp_remove_if_q.test | RUN | 0.175698 | 1.503409 | 0.660729 | 0.001102 | 0.001256 | 0.001022 |
| mp_partition.test | RUN | 0.169605 | 1.413521 | 0.729682 | 0.001088 | 0.001155 | 0.001070 |
| mp_partition_q.test | RUN | 0.172385 | 1.395783 | 0.720668 | 0.001099 | 0.001185 | 0.000993 |
| mp_sort.test | RUN | 0.162757 | 0.987491 | 0.624920 | 0.001121 | 0.001188 | 0.001048 |
| mp_sort_q.test | RUN | 0.156084 | 0.993803 | 0.618541 | 0.001064 | 0.001255 | 0.001010 |
| mp_find.test | RUN | 0.158414 | 1.073245 | 0.536161 | 0.001076 | 0.001192 | 0.001064 |
| mp_find_if.test | RUN | 0.153378 | 0.975593 | 0.497969 | 0.001098 | 0.001174 | 0.001027 |
| mp_find_if_q.test | RUN | 0.162569 | 1.089136 | 0.613026 | 0.001096 | 0.001303 | 0.001049 |
| mp_reverse.test | RUN | 0.337381 | 2.976892 | 1.261105 | 0.001297 | 0.001267 | 0.001082 |
| mp_fold.test | RUN | 0.610906 | 2.277660 | 3.215119 | 0.001211 | 0.001258 | 0.001052 |
| mp_fold_q.test | RUN | 0.155944 | 0.977743 | 0.579092 | 0.001102 | 0.001130 | 0.001044 |
| mp_fold_q_sf.test | RUN | 0.135068 | 0.442887 | 0.453828 | 0.001081 | 0.001300 | 0.001063 |
| mp_reverse_fold.test | RUN | 0.288691 | 2.183377 | 0.880814 | 0.001115 | 0.001271 | 0.001090 |
| mp_reverse_fold_q.test | RUN | 0.158674 | 1.205946 | 0.641771 | 0.001215 | 0.001288 | 0.001031 |
| mp_unique.test | RUN | 0.157793 | 1.070634 | 0.613234 | 0.001116 | 0.001315 | 0.001035 |
| mp_unique_if.test | RUN | 0.290489 | 2.329696 | 0.964147 | 0.001144 | 0.001288 | 0.001030 |
| mp_unique_if_q.test | RUN | 0.257311 | 2.285461 | 0.809705 | 0.001260 | 0.001304 | 0.001099 |
| mp_all_of.test | RUN | 0.387992 | 1.184087 | 1.019589 | 0.001057 | 0.001241 | 0.001100 |
| mp_all_of_q.test | RUN | 0.137419 | 0.503103 | 0.456488 | 0.001366 | 0.001131 | 0.001018 |
| mp_any_of.test | RUN | 0.387749 | 1.215328 | 1.023947 | 0.001168 | 0.001215 | 0.001145 |
| mp_any_of_q.test | RUN | 0.135746 | 0.504056 | 0.452949 | 0.001172 | 0.001295 | 0.001074 |
| mp_none_of.test | RUN | 0.383889 | 1.240063 | 1.010435 | 0.001042 | 0.001244 | 0.001065 |
| mp_none_of_q.test | RUN | 0.136442 | 0.513348 | 0.427523 | 0.001180 | 0.001304 | 0.001073 |
| mp_replace_at.test | RUN | 0.167243 | 1.092056 | 0.708482 | 0.001086 | 0.001234 | 0.001029 |
| mp_replace_at_c.test | RUN | 0.173844 | 1.088843 | 0.689393 | 0.001130 | 0.001233 | 0.001005 |
| mp_for_each.test | RUN | 0.151758 | 0.698253 | 0.692184 | 0.001159 | 0.001220 | 0.001035 |
| mp_insert.test | RUN | 0.271650 | 2.222562 | 1.002474 | 0.001197 | 0.001230 | 0.001061 |
| mp_insert_2.test | RUN | 0.021353 | 0.043426 | 0.065228 | 0.000536 | 0.000454 | 0.001065 |
| mp_erase.test | RUN | 0.297450 | 2.409398 | 1.209988 | 0.001162 | 0.001301 | 0.001134 |
| mp_erase_2.test | RUN | 0.019721 | 0.044679 | 0.064738 | 0.000472 | 0.000520 | 0.000966 |
| mp_with_index.test | RUN | 0.384807 | 4.726406 | 2.637833 | 0.001465 | 0.001513 | 0.001385 |
| mp_with_index_cx.test | RUN | 0.002660 | 0.014076 | 0.015667 | 0.000460 | 0.000515 | 0.000987 |
| mp_from_sequence.test | RUN | 0.169032 | 1.253294 | 0.656215 | 0.001089 | 0.001318 | 0.001123 |
| mp_from_sequence_2.test | RUN | 0.178070 | 1.441848 | 0.731102 | 0.001082 | 0.001191 | 0.000994 |
| mp_from_sequence_3.test | RUN | 0.149489 | 0.637034 | 0.498097 | 0.001064 | 0.001229 | 0.001035 |
| mp_min_element.test | RUN | 0.139871 | 0.571766 | 0.481381 | 0.001070 | 0.001354 | 0.001050 |
| mp_min_element_2.test | RUN | 0.020182 | 0.046354 | 0.064832 | 0.000470 | 0.000503 | 0.000989 |
| mp_min_element_q.test | RUN | 0.143067 | 0.579679 | 0.454485 | 0.001070 | 0.001280 | 0.001007 |
| mp_min_element_q_2.test | RUN | 0.021228 | 0.043708 | 0.064418 | 0.000470 | 0.000481 | 0.000979 |
| mp_max_element.test | RUN | 0.137845 | 0.566463 | 0.465692 | 0.001093 | 0.001275 | 0.001027 |
| mp_max_element_2.test | RUN | 0.021784 | 0.042687 | 0.061462 | 0.000467 | 0.000465 | 0.000935 |
| mp_max_element_q.test | RUN | 0.140903 | 0.583324 | 0.464837 | 0.001100 | 0.001200 | 0.001065 |
| mp_max_element_q_2.test | RUN | 0.020105 | 0.041747 | 0.064659 | 0.000451 | 0.000516 | 0.001008 |
| mp_nth_element.test | RUN | 0.157064 | 0.829827 | 0.560910 | 0.001060 | 0.001170 | 0.000996 |
| mp_nth_element_q.test | RUN | 0.157983 | 0.801342 | 0.584930 | 0.001065 | 0.001126 | 0.001002 |
| mp_back.test | RUN | 0.151242 | 0.671163 | 0.554857 | 0.001050 | 0.001217 | 0.001026 |
| mp_back_2.test | RUN | 0.021092 | 0.043673 | 0.066975 | 0.000434 | 0.000503 | 0.001182 |
| mp_pop_back.test | RUN | 0.460539 | 4.537430 | 1.189885 | 0.001211 | 0.000933 | 0.001014 |
| mp_pop_back_2.test | RUN | 0.020546 | 0.043900 | 0.064707 | 0.000489 | 0.000411 | 0.001004 |
| mp_flatten.test | RUN | 0.183241 | 1.591280 | 0.799476 | 0.001111 | 0.001270 | 0.001154 |
| mp_rotate_left.test | RUN | 0.183163 | 1.718400 | 0.780882 | 0.001149 | 0.001335 | 0.001102 |
| mp_rotate_right.test | RUN | 0.183780 | 1.707894 | 0.775171 | 0.001206 | 0.001235 | 0.001020 |
| mp_power_set.test | RUN | 0.182297 | 1.672525 | 0.792536 | 0.001111 | 0.001302 | 0.001081 |
| mp_partial_sum.test | RUN | 0.245675 | 2.213021 | 0.909511 | 0.001178 | 0.001270 | 0.001071 |
| mp_iterate.test | RUN | 0.158436 | 0.658719 | 0.612885 | 0.001081 | 0.001283 | 0.001114 |
| mp_pairwise_fold.test | RUN | 0.180121 | 1.529442 | 0.795333 | 0.001111 | 0.001167 | 0.000999 |
| mp_pairwise_fold_q.test | RUN | 0.135094 | 0.435062 | 0.441322 | 0.000994 | 0.001192 | 0.001046 |
| mp_sliding_fold.test | RUN | 0.373523 | 2.948069 | 1.510543 | 0.001152 | 0.001200 | 0.001106 |
| mp_sliding_fold_q.test | RUN | 0.358910 | 2.963191 | 1.510940 | 0.001092 | 0.001175 | 0.001021 |
| mp_intersperse.test | RUN | 0.170511 | 1.086469 | 0.686926 | 0.001089 | 0.001316 | 0.001072 |
| mp_split.test | RUN | 0.250601 | 2.102807 | 0.971309 | 0.001115 | 0.001294 | 0.001105 |
| mp_join.test | RUN | 0.193390 | 1.759709 | 0.863925 | 0.001076 | 0.001126 | 0.001068 |
| integral.test | RUN | 0.145756 | 0.768587 | 0.512107 | 0.001084 | 0.001088 | 0.001040 |
| mp_value.test | RUN | 0.009498 | 0.023456 | 0.030815 | 0.000452 | 0.000469 | 0.001007 |
| mp_identity.test | RUN | 0.139167 | 0.703948 | 0.495268 | 0.001055 | 0.001189 | 0.001012 |
| mp_inherit.test | RUN | 0.130945 | 0.500752 | 0.463884 | 0.001113 | 0.001194 | 0.001039 |
| mp_if.test | RUN | 0.132237 | 0.570612 | 0.437532 | 0.001219 | 0.001159 | 0.001025 |
| mp_if_sf.test | RUN | 0.126806 | 0.417297 | 0.407990 | 0.001114 | 0.001327 | 0.001002 |
| mp_eval_if.test | RUN | 0.136022 | 0.614636 | 0.463368 | 0.001167 | 0.001153 | 0.001036 |
| mp_eval_if_sf.test | RUN | 0.123359 | 0.427313 | 0.426135 | 0.001068 | 0.001289 | 0.000991 |
| mp_valid.test | RUN | 0.128310 | 0.439526 | 0.417892 | 0.001133 | 0.001061 | 0.001007 |
| mp_defer.test | RUN | 0.135020 | 0.733849 | 0.511984 | 0.001002 | 0.001248 | 0.001005 |
| mp_quote.test | RUN | 0.144567 | 0.754494 | 0.532955 | 0.001066 | 0.001306 | 0.000971 |
| mp_invoke_q.test | RUN | 0.156910 | 0.992922 | 0.590373 | 0.001079 | 0.001220 | 0.001003 |
| mp_invoke_q_sf.test | RUN | 0.129260 | 0.429608 | 0.404435 | 0.001212 | 0.001240 | 0.001021 |
| mp_quote_trait.test | RUN | 0.137602 | 0.823206 | 0.504134 | 0.001108 | 0.001140 | 0.001012 |
| mp_cond.test | RUN | 0.127345 | 0.497607 | 0.453482 | 0.001009 | 0.001283 | 0.001067 |
| mp_cond_sf.test | RUN | 0.128201 | 0.430431 | 0.425241 | 0.000992 | 0.001147 | 0.000899 |
| mp_not_fn.test | RUN | 0.125390 | 0.425252 | 0.404519 | 0.001136 | 0.001212 | 0.000990 |
| mp_eval_if_not.test | RUN | 0.130164 | 0.615071 | 0.462083 | 0.001093 | 0.001234 | 0.001009 |
| mp_eval_or.test | RUN | 0.132575 | 0.319522 | 0.436217 | 0.001022 | 0.001057 | 0.001033 |
| mp_compose.test | RUN | 0.147700 | 1.027632 | 0.571507 | 0.001021 | 0.001213 | 0.001068 |
| mp_valid_and_true.test | RUN | 0.131369 | 0.513360 | 0.434366 | 0.001173 | 0.001201 | 0.000937 |
| mp_compose_sf.test | COMPILE | 0.030146 | 0.057651 | 0.088577 | — | — | — |
| integer_sequence.test | RUN | 0.163335 | 1.007939 | 0.626819 | 0.001041 | 0.001137 | 0.001077 |
| tuple_for_each.test | RUN | 0.130287 | 0.363136 | 0.437141 | 0.001151 | 0.001252 | 0.001030 |
| tuple_for_each_cx.test | COMPILE | 0.024247 | 0.049690 | 0.070936 | — | — | — |
| tuple_apply.test | RUN | 0.132642 | 0.355605 | 0.459750 | 0.001084 | 0.001253 | 0.001055 |
| tuple_apply_cx.test | COMPILE | 0.033801 | 0.068759 | 0.102749 | — | — | — |
| construct_from_tuple.test | RUN | 0.130425 | 0.388329 | 0.442175 | 0.001107 | 0.001282 | 0.001017 |
| construct_from_tuple_cx.test | COMPILE | 0.035071 | 0.069310 | 0.096650 | — | — | — |
| tuple_transform.test | RUN | 0.213659 | 0.792144 | 0.882457 | 0.001145 | 0.001283 | 0.001062 |
| tuple_transform_2.test | RUN | 0.186410 | 0.559319 | 0.796168 | 0.001107 | 0.001426 | 0.001083 |
| tuple_transform_cx.test | COMPILE | 0.031140 | 0.067161 | 0.096904 | — | — | — |
| mp_set_contains.test | RUN | 0.133937 | 0.521394 | 0.451542 | 0.001139 | 0.000838 | 0.001077 |
| mp_set_push_back.test | RUN | 0.183976 | 1.634638 | 0.792070 | 0.001152 | 0.001252 | 0.001066 |
| mp_set_push_front.test | RUN | 0.243784 | 1.992661 | 0.905937 | 0.001062 | 0.001211 | 0.001012 |
| mp_is_set.test | RUN | 0.136628 | 0.526221 | 0.457271 | 0.001172 | 0.001289 | 0.001098 |
| mp_set_union.test | RUN | 0.172201 | 1.387409 | 0.752163 | 0.001121 | 0.001234 | 0.001010 |
| mp_set_union_sf.test | RUN | 0.129758 | 0.418166 | 0.415039 | 0.001092 | 0.001163 | 0.000977 |
| mp_set_difference.test | RUN | 0.161246 | 1.093871 | 0.637968 | 0.001184 | 0.001208 | 0.001083 |
| mp_set_difference_sf.test | RUN | 0.125640 | 0.406303 | 0.424656 | 0.001126 | 0.001253 | 0.001036 |
| mp_set_intersection.test | RUN | 0.160278 | 1.082393 | 0.612957 | 0.001119 | 0.001243 | 0.000994 |
| mp_set_intersection_sf.test | RUN | 0.132193 | 0.413789 | 0.416538 | 0.001129 | 0.001286 | 0.001027 |
| mp_all.test | RUN | 0.133997 | 0.521401 | 0.456001 | 0.001241 | 0.001268 | 0.001052 |
| mp_all_2.test | RUN | 0.391814 | 1.111109 | 1.034364 | 0.001132 | 0.001309 | 0.001086 |
| mp_and.test | RUN | 0.130751 | 0.519343 | 0.446204 | 0.001171 | 0.001291 | 0.000943 |
| mp_any.test | RUN | 0.138792 | 0.510890 | 0.460461 | 0.001106 | 0.001285 | 0.001020 |
| mp_any_2.test | RUN | 0.384940 | 1.098031 | 0.997926 | 0.001154 | 0.001152 | 0.001046 |
| mp_or.test | RUN | 0.130243 | 0.506187 | 0.464562 | 0.001069 | 0.001251 | 0.001033 |
| mp_same.test | RUN | 0.269063 | 0.868960 | 0.722168 | 0.001106 | 0.001267 | 0.001058 |
| mp_plus.test | RUN | 0.139541 | 0.619135 | 0.502963 | 0.001102 | 0.001289 | 0.000930 |
| mp_less.test | RUN | 0.131387 | 0.513011 | 0.434912 | 0.001150 | 0.001117 | 0.000973 |
| mp_min.test | RUN | 0.129463 | 0.463908 | 0.443980 | 0.001237 | 0.001244 | 0.001016 |
| mp_max.test | RUN | 0.133465 | 0.525306 | 0.465019 | 0.001132 | 0.001272 | 0.001021 |
| mp_similar.test | RUN | 0.132697 | 0.514929 | 0.443872 | 0.001090 | 0.001136 | 0.001017 |
| mp_map_find.test | RUN | 0.155518 | 0.954221 | 0.594065 | 0.001232 | 0.001191 | 0.000975 |
| mp_map_find_2.test | RUN | 0.145739 | 0.367701 | 0.518559 | 0.001234 | 0.001094 | 0.001014 |
| mp_map_find_3.test | RUN | 0.144920 | 0.357406 | 0.521266 | 0.001140 | 0.001102 | 0.001036 |
| mp_map_find_4.test | RUN | 0.137290 | 0.335606 | 0.450495 | 0.001103 | 0.001174 | 0.001042 |
| mp_map_contains.test | RUN | 0.141404 | 0.520681 | 0.458725 | 0.001172 | 0.001205 | 0.001061 |
| mp_map_insert.test | RUN | 0.188889 | 1.851849 | 0.863377 | 0.001168 | 0.001296 | 0.001066 |
| mp_map_replace.test | RUN | 0.258842 | 2.123774 | 0.995154 | 0.001095 | 0.001300 | 0.001023 |
| mp_map_erase.test | RUN | 0.184747 | 1.545498 | 0.828383 | 0.001086 | 0.001185 | 0.001099 |
| mp_map_update.test | RUN | 0.158798 | 0.999605 | 0.623467 | 0.001069 | 0.001305 | 0.001014 |
| mp_map_update_q.test | RUN | 0.159131 | 0.993660 | 0.624559 | 0.001273 | 0.001173 | 0.001123 |
| mp_map_keys.test | RUN | 0.153468 | 0.884572 | 0.616215 | 0.001098 | 0.001212 | 0.000772 |
| mp_is_map.test | RUN | 0.136539 | 0.533843 | 0.484191 | 0.001160 | 0.001205 | 0.001061 |
| mp_bind.test | RUN | 0.181328 | 1.646480 | 0.737186 | 0.001141 | 0.001146 | 0.000999 |
| mp_bind_q.test | RUN | 0.158418 | 0.999285 | 0.592865 | 0.001251 | 0.001300 | 0.001182 |
| mp_bind_front.test | RUN | 0.156107 | 1.099565 | 0.564855 | 0.001166 | 0.001301 | 0.001068 |
| mp_bind_back.test | RUN | 0.152565 | 1.102610 | 0.583453 | 0.001092 | 0.001247 | 0.001072 |
| mp_lambda.test | RUN | 0.374943 | 3.297729 | 1.544459 | 0.000997 | 0.000854 | 0.001000 |
| mpl.test | RUN | 0.320921 | 0.837345 | 1.228429 | 0.001124 | 0.001152 | 0.001017 |
| mpl_list.test | RUN | 0.172041 | 0.638982 | 0.561262 | 0.001136 | 0.001140 | 0.001076 |
| mpl_tuple.test | RUN | 0.173914 | 0.648574 | 0.555617 | 0.001184 | 0.001259 | 0.001151 |
| version.test | RUN | 0.081235 | 0.224690 | 0.280624 | 0.001140 | 0.001165 | 0.001139 |
| mp11_version.test | RUN | 0.106057 | 0.254068 | 0.337570 | 0.001077 | 0.001155 | 0.001004 |
| list_version.test | RUN | 0.087096 | 0.235128 | 0.281335 | 0.001010 | 0.001147 | 0.000991 |
| algorithm_version.test | RUN | 0.101422 | 0.245509 | 0.313611 | 0.001036 | 0.000894 | 0.000981 |
| integral_version.test | RUN | 0.084544 | 0.223641 | 0.287374 | 0.001054 | 0.000997 | 0.000957 |
| utility_version.test | RUN | 0.086954 | 0.229660 | 0.274182 | 0.001134 | 0.001097 | 0.001067 |
| function_version.test | RUN | 0.091518 | 0.231534 | 0.281294 | 0.001023 | 0.001137 | 0.001051 |
| map_version.test | RUN | 0.099558 | 0.243224 | 0.312828 | 0.001078 | 0.001089 | 0.001136 |
| set_version.test | RUN | 0.088363 | 0.234888 | 0.290738 | 0.001062 | 0.001151 | 0.001079 |
| bind_version.test | RUN | 0.096204 | 0.243778 | 0.296890 | 0.001115 | 0.001208 | 0.001002 |
| integer_sequence_version.test | RUN | 0.086213 | 0.225885 | 0.259758 | 0.001084 | 0.001191 | 0.000746 |
| tuple_version.test | RUN | 0.091220 | 0.245324 | 0.283625 | 0.000797 | 0.001189 | 0.000739 |
| mpl_version.test | RUN | 0.066680 | 0.169798 | 0.249595 | 0.000804 | 0.000800 | 0.000757 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.996×, 1.004× | 1.007× |
| clang | 1.094× | 1.093×, 1.094× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000746s | 0.000750s | 0.000734s | byte equality observed |
| bind_version.test | 10 | 0.000743s | 0.000730s | 0.000741s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000752s | 0.000752s | 0.000754s | byte equality observed |
| function_version.test | 10 | 0.000750s | 0.000736s | 0.000746s | byte equality observed |
| integer_sequence.test | 10 | 0.000753s | 0.000753s | 0.000738s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000751s | 0.000740s | 0.000739s | byte equality observed |
| integral.test | 10 | 0.000752s | 0.000755s | 0.000750s | byte equality observed |
| integral_version.test | 10 | 0.000745s | 0.000734s | 0.000743s | byte equality observed |
| list_version.test | 10 | 0.000744s | 0.000715s | 0.000747s | byte equality observed |
| map_version.test | 10 | 0.000744s | 0.000736s | 0.000757s | byte equality observed |
| mp11_version.test | 10 | 0.000743s | 0.000730s | 0.000814s | byte equality observed |
| mp_all.test | 10 | 0.000748s | 0.000730s | 0.000828s | byte equality observed |
| mp_all_2.test | 10 | 0.000748s | 0.000739s | 0.000838s | byte equality observed |
| mp_all_of.test | 10 | 0.000750s | 0.000735s | 0.000855s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000753s | 0.000732s | 0.000812s | byte equality observed |
| mp_and.test | 10 | 0.000728s | 0.000742s | 0.000812s | byte equality observed |
| mp_any.test | 10 | 0.000723s | 0.000751s | 0.000791s | byte equality observed |
| mp_any_2.test | 10 | 0.000747s | 0.000754s | 0.000822s | byte equality observed |
| mp_any_of.test | 10 | 0.000748s | 0.000745s | 0.000787s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000732s | 0.000726s | 0.000786s | byte equality observed |
| mp_append.test | 10 | 0.000748s | 0.000747s | 0.000800s | byte equality observed |
| mp_append_2.test | 10 | 0.000817s | 0.000755s | 0.000804s | byte equality observed |
| mp_append_3.test | 10 | 0.000359s | 0.000342s | 0.000822s | byte equality observed |
| mp_append_sf.test | 10 | 0.000817s | 0.000749s | 0.000832s | byte equality observed |
| mp_apply_q.test | 10 | 0.000807s | 0.000737s | 0.000813s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000814s | 0.000752s | 0.000822s | byte equality observed |
| mp_assign.test | 10 | 0.000822s | 0.000738s | 0.000794s | byte equality observed |
| mp_assign_2.test | 10 | 0.000368s | 0.000340s | 0.000783s | byte equality observed |
| mp_at.test | 10 | 0.000801s | 0.000742s | 0.000811s | byte equality observed |
| mp_at_2.test | 10 | 0.000371s | 0.000339s | 0.000809s | byte equality observed |
| mp_at_sf.test | 10 | 0.000811s | 0.000749s | 0.000801s | byte equality observed |
| mp_back.test | 10 | 0.000801s | 0.000787s | 0.000828s | byte equality observed |
| mp_back_2.test | 10 | 0.000375s | 0.000364s | 0.000792s | byte equality observed |
| mp_bind.test | 10 | 0.000820s | 0.000813s | 0.000803s | byte equality observed |
| mp_bind_back.test | 10 | 0.000818s | 0.000844s | 0.000795s | byte equality observed |
| mp_bind_front.test | 10 | 0.000796s | 0.000859s | 0.000794s | byte equality observed |
| mp_bind_q.test | 10 | 0.000818s | 0.000838s | 0.000824s | byte equality observed |
| mp_clear.test | 10 | 0.000818s | 0.000814s | 0.000852s | byte equality observed |
| mp_clear_2.test | 10 | 0.000371s | 0.000368s | 0.000781s | byte equality observed |
| mp_compose.test | 10 | 0.000820s | 0.000835s | 0.000809s | byte equality observed |
| mp_cond.test | 10 | 0.000824s | 0.000815s | 0.000794s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000821s | 0.000825s | 0.000819s | byte equality observed |
| mp_contains.test | 10 | 0.000806s | 0.000795s | 0.000813s | byte equality observed |
| mp_copy_if.test | 10 | 0.000820s | 0.000813s | 0.000806s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000810s | 0.000822s | 0.000826s | byte equality observed |
| mp_count.test | 10 | 0.000844s | 0.000805s | 0.000807s | byte equality observed |
| mp_count_if.test | 10 | 0.000835s | 0.000816s | 0.000824s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000825s | 0.000833s | 0.000828s | byte equality observed |
| mp_defer.test | 10 | 0.000823s | 0.000805s | 0.000829s | byte equality observed |
| mp_drop.test | 10 | 0.000803s | 0.000824s | 0.000842s | byte equality observed |
| mp_drop_2.test | 10 | 0.000372s | 0.000370s | 0.000806s | byte equality observed |
| mp_empty.test | 10 | 0.000803s | 0.000815s | 0.000794s | byte equality observed |
| mp_empty_2.test | 10 | 0.000373s | 0.000368s | 0.000789s | byte equality observed |
| mp_erase.test | 10 | 0.000822s | 0.000816s | 0.000790s | byte equality observed |
| mp_erase_2.test | 10 | 0.000366s | 0.000365s | 0.000792s | byte equality observed |
| mp_eval_if.test | 10 | 0.000818s | 0.000840s | 0.000811s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000821s | 0.000841s | 0.000799s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000831s | 0.000827s | 0.000825s | byte equality observed |
| mp_eval_or.test | 10 | 0.000823s | 0.000830s | 0.000793s | byte equality observed |
| mp_fill.test | 10 | 0.000818s | 0.000836s | 0.000821s | byte equality observed |
| mp_fill_2.test | 10 | 0.000373s | 0.000367s | 0.000786s | byte equality observed |
| mp_filter.test | 10 | 0.000822s | 0.000816s | 0.000807s | byte equality observed |
| mp_find.test | 10 | 0.000807s | 0.000823s | 0.000796s | byte equality observed |
| mp_find_if.test | 10 | 0.000824s | 0.000824s | 0.000816s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000829s | 0.000840s | 0.000844s | byte equality observed |
| mp_flatten.test | 10 | 0.000840s | 0.000813s | 0.000818s | byte equality observed |
| mp_fold.test | 10 | 0.000841s | 0.000840s | 0.000815s | byte equality observed |
| mp_fold_q.test | 10 | 0.000832s | 0.000810s | 0.000792s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000830s | 0.000804s | 0.000784s | byte equality observed |
| mp_for_each.test | 10 | 0.000803s | 0.000817s | 0.000829s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000814s | 0.000815s | 0.000847s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000835s | 0.000816s | 0.000852s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000829s | 0.000820s | 0.000797s | byte equality observed |
| mp_front.test | 10 | 0.000824s | 0.000805s | 0.000807s | byte equality observed |
| mp_front_2.test | 10 | 0.000371s | 0.000369s | 0.000794s | byte equality observed |
| mp_identity.test | 10 | 0.000817s | 0.000833s | 0.000839s | byte equality observed |
| mp_if.test | 10 | 0.000813s | 0.000859s | 0.000852s | byte equality observed |
| mp_if_sf.test | 10 | 0.000819s | 0.000858s | 0.000835s | byte equality observed |
| mp_inherit.test | 10 | 0.000833s | 0.000858s | 0.000822s | byte equality observed |
| mp_insert.test | 10 | 0.000827s | 0.000824s | 0.000835s | byte equality observed |
| mp_insert_2.test | 10 | 0.000373s | 0.000369s | 0.000814s | byte equality observed |
| mp_intersperse.test | 10 | 0.000813s | 0.000852s | 0.000833s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000844s | 0.000814s | 0.000840s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000801s | 0.000822s | 0.000857s | byte equality observed |
| mp_iota.test | 10 | 0.000828s | 0.000854s | 0.000835s | byte equality observed |
| mp_iota_2.test | 10 | 0.000823s | 0.000814s | 0.000809s | byte equality observed |
| mp_is_list.test | 10 | 0.000823s | 0.000821s | 0.000815s | byte equality observed |
| mp_is_map.test | 10 | 0.000822s | 0.000822s | 0.000807s | byte equality observed |
| mp_is_set.test | 10 | 0.000791s | 0.000842s | 0.000816s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000811s | 0.000798s | 0.000841s | byte equality observed |
| mp_iterate.test | 10 | 0.000807s | 0.000819s | 0.000835s | byte equality observed |
| mp_join.test | 10 | 0.000804s | 0.000837s | 0.000801s | byte equality observed |
| mp_lambda.test | 10 | 0.000847s | 0.000834s | 0.000828s | byte equality observed |
| mp_less.test | 10 | 0.000829s | 0.000810s | 0.000824s | byte equality observed |
| mp_list_c.test | 10 | 0.000837s | 0.000798s | 0.000838s | byte equality observed |
| mp_list_v.test | 10 | 0.000375s | 0.000369s | 0.000800s | byte equality observed |
| mp_map_contains.test | 10 | 0.000798s | 0.000806s | 0.000808s | byte equality observed |
| mp_map_erase.test | 10 | 0.000798s | 0.000796s | 0.000822s | byte equality observed |
| mp_map_find.test | 10 | 0.000798s | 0.000811s | 0.000802s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000819s | 0.000812s | 0.000820s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000797s | 0.000792s | 0.000826s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000817s | 0.000833s | 0.000829s | byte equality observed |
| mp_map_insert.test | 10 | 0.000813s | 0.000832s | 0.000839s | byte equality observed |
| mp_map_keys.test | 10 | 0.000824s | 0.000830s | 0.000846s | byte equality observed |
| mp_map_replace.test | 10 | 0.000837s | 0.000815s | 0.000810s | byte equality observed |
| mp_map_update.test | 10 | 0.000846s | 0.000841s | 0.000806s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000847s | 0.000863s | 0.000817s | byte equality observed |
| mp_max.test | 10 | 0.000811s | 0.000830s | 0.000813s | byte equality observed |
| mp_max_element.test | 10 | 0.000812s | 0.000829s | 0.000817s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000366s | 0.000374s | 0.000804s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000811s | 0.000821s | 0.000813s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000370s | 0.000365s | 0.000796s | byte equality observed |
| mp_min.test | 10 | 0.000810s | 0.000842s | 0.000796s | byte equality observed |
| mp_min_element.test | 10 | 0.000814s | 0.000842s | 0.000816s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000370s | 0.000373s | 0.000786s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000808s | 0.000821s | 0.000800s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000371s | 0.000368s | 0.000782s | byte equality observed |
| mp_none_of.test | 10 | 0.000810s | 0.000813s | 0.000815s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000817s | 0.000812s | 0.000795s | byte equality observed |
| mp_not_fn.test | 10 | 0.000797s | 0.000826s | 0.000821s | byte equality observed |
| mp_nth_element.test | 10 | 0.000813s | 0.000845s | 0.000813s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000829s | 0.000821s | 0.000810s | byte equality observed |
| mp_or.test | 10 | 0.000829s | 0.000834s | 0.000827s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000826s | 0.000832s | 0.000779s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000822s | 0.000818s | 0.000816s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000839s | 0.000855s | 0.000803s | byte equality observed |
| mp_partition.test | 10 | 0.000833s | 0.000832s | 0.000821s | byte equality observed |
| mp_partition_q.test | 10 | 0.000827s | 0.000829s | 0.000811s | byte equality observed |
| mp_plus.test | 10 | 0.000802s | 0.000839s | 0.000809s | byte equality observed |
| mp_pop_back.test | 10 | 0.000821s | 0.000830s | 0.000800s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000364s | 0.000366s | 0.000773s | byte equality observed |
| mp_pop_front.test | 10 | 0.000811s | 0.000809s | 0.000790s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000366s | 0.000366s | 0.000784s | byte equality observed |
| mp_power_set.test | 10 | 0.000798s | 0.000808s | 0.000792s | byte equality observed |
| mp_product.test | 10 | 0.000798s | 0.000842s | 0.000825s | byte equality observed |
| mp_push_back.test | 10 | 0.000804s | 0.000808s | 0.000817s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000374s | 0.000368s | 0.000825s | byte equality observed |
| mp_push_front.test | 10 | 0.000818s | 0.000825s | 0.000825s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000364s | 0.000370s | 0.000813s | byte equality observed |
| mp_quote.test | 10 | 0.000831s | 0.000845s | 0.000793s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000812s | 0.000852s | 0.000797s | byte equality observed |
| mp_remove.test | 10 | 0.000816s | 0.000815s | 0.000828s | byte equality observed |
| mp_remove_if.test | 10 | 0.000801s | 0.000817s | 0.000832s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000833s | 0.000831s | 0.000778s | byte equality observed |
| mp_rename.test | 10 | 0.000808s | 0.000807s | 0.000801s | byte equality observed |
| mp_rename_2.test | 10 | 0.000376s | 0.000374s | 0.000791s | byte equality observed |
| mp_rename_v.test | 10 | 0.000371s | 0.000372s | 0.000809s | byte equality observed |
| mp_repeat.test | 10 | 0.000820s | 0.000812s | 0.000819s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000367s | 0.000366s | 0.000822s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000821s | 0.000842s | 0.000792s | byte equality observed |
| mp_replace.test | 10 | 0.000817s | 0.000819s | 0.000795s | byte equality observed |
| mp_replace_at.test | 10 | 0.000827s | 0.000859s | 0.000798s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000808s | 0.000851s | 0.000811s | byte equality observed |
| mp_replace_front.test | 10 | 0.000815s | 0.000823s | 0.000834s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000371s | 0.000366s | 0.000814s | byte equality observed |
| mp_replace_if.test | 10 | 0.000806s | 0.000838s | 0.000807s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000807s | 0.000840s | 0.000796s | byte equality observed |
| mp_replace_second.test | 10 | 0.000814s | 0.000811s | 0.000805s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000370s | 0.000375s | 0.000769s | byte equality observed |
| mp_replace_third.test | 10 | 0.000808s | 0.000821s | 0.000805s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000368s | 0.000367s | 0.000806s | byte equality observed |
| mp_reverse.test | 10 | 0.000827s | 0.000851s | 0.000808s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000822s | 0.000819s | 0.000806s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000819s | 0.000818s | 0.000800s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000815s | 0.000807s | 0.000818s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000811s | 0.000834s | 0.000826s | byte equality observed |
| mp_same.test | 10 | 0.000837s | 0.000821s | 0.000834s | byte equality observed |
| mp_second.test | 10 | 0.000799s | 0.000830s | 0.000814s | byte equality observed |
| mp_second_2.test | 10 | 0.000371s | 0.000370s | 0.000776s | byte equality observed |
| mp_set_contains.test | 10 | 0.000806s | 0.000828s | 0.000797s | byte equality observed |
| mp_set_difference.test | 10 | 0.000811s | 0.000820s | 0.000811s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000813s | 0.000817s | 0.000800s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000806s | 0.000842s | 0.000828s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000841s | 0.000808s | 0.000816s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000836s | 0.000819s | 0.000799s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000825s | 0.000829s | 0.000832s | byte equality observed |
| mp_set_union.test | 10 | 0.000798s | 0.000844s | 0.000816s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000808s | 0.000826s | 0.000812s | byte equality observed |
| mp_similar.test | 10 | 0.000798s | 0.000815s | 0.000819s | byte equality observed |
| mp_size.test | 10 | 0.000821s | 0.000824s | 0.000824s | byte equality observed |
| mp_size_2.test | 10 | 0.000366s | 0.000373s | 0.000797s | byte equality observed |
| mp_slice.test | 10 | 0.000821s | 0.000836s | 0.000805s | byte equality observed |
| mp_slice_2.test | 10 | 0.000367s | 0.000367s | 0.000766s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000820s | 0.000829s | 0.000801s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000830s | 0.000862s | 0.000813s | byte equality observed |
| mp_sort.test | 10 | 0.000835s | 0.000823s | 0.000827s | byte equality observed |
| mp_sort_q.test | 10 | 0.000835s | 0.000806s | 0.000807s | byte equality observed |
| mp_split.test | 10 | 0.000829s | 0.000830s | 0.000813s | byte equality observed |
| mp_starts_with.test | 10 | 0.000807s | 0.000812s | 0.000810s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000816s | 0.000831s | 0.000821s | byte equality observed |
| mp_take.test | 10 | 0.000819s | 0.000832s | 0.000837s | byte equality observed |
| mp_take_2.test | 10 | 0.000370s | 0.000369s | 0.000810s | byte equality observed |
| mp_third.test | 10 | 0.000807s | 0.000814s | 0.000802s | byte equality observed |
| mp_third_2.test | 10 | 0.000368s | 0.000373s | 0.000811s | byte equality observed |
| mp_transform.test | 10 | 0.000830s | 0.000835s | 0.000800s | byte equality observed |
| mp_transform_2.test | 10 | 0.000795s | 0.000794s | 0.000807s | byte equality observed |
| mp_transform_front.test | 10 | 0.000807s | 0.000818s | 0.000790s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000367s | 0.000365s | 0.000811s | byte equality observed |
| mp_transform_if.test | 10 | 0.000809s | 0.000803s | 0.000843s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000801s | 0.000820s | 0.000831s | byte equality observed |
| mp_transform_q.test | 10 | 0.000832s | 0.000852s | 0.000812s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000807s | 0.000830s | 0.000815s | byte equality observed |
| mp_transform_second.test | 10 | 0.000808s | 0.000821s | 0.000817s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000370s | 0.000376s | 0.000777s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000817s | 0.000823s | 0.000796s | byte equality observed |
| mp_transform_third.test | 10 | 0.000795s | 0.000804s | 0.000799s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000372s | 0.000377s | 0.000805s | byte equality observed |
| mp_unique.test | 10 | 0.000814s | 0.000796s | 0.000793s | byte equality observed |
| mp_unique_if.test | 10 | 0.000841s | 0.000844s | 0.000806s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000833s | 0.000864s | 0.000824s | byte equality observed |
| mp_valid.test | 10 | 0.000827s | 0.000860s | 0.000831s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000808s | 0.000802s | 0.000808s | byte equality observed |
| mp_value.test | 10 | 0.000365s | 0.000373s | 0.000790s | byte equality observed |
| mp_with_index.test | 10 | 0.001119s | 0.001069s | 0.001035s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000374s | 0.000369s | 0.000792s | byte equality observed |
| mpl.test | 10 | 0.000821s | 0.000818s | 0.000822s | byte equality observed |
| mpl_list.test | 10 | 0.000824s | 0.000798s | 0.000859s | byte equality observed |
| mpl_tuple.test | 10 | 0.000813s | 0.000825s | 0.000844s | byte equality observed |
| mpl_version.test | 10 | 0.000828s | 0.000812s | 0.000836s | byte equality observed |
| set_version.test | 10 | 0.000836s | 0.000793s | 0.000837s | byte equality observed |
| tuple_apply.test | 10 | 0.000824s | 0.000815s | 0.000837s | byte equality observed |
| tuple_for_each.test | 10 | 0.000835s | 0.000808s | 0.000826s | byte equality observed |
| tuple_transform.test | 10 | 0.000841s | 0.000849s | 0.000825s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000792s | 0.000789s | 0.000822s | byte equality observed |
| tuple_version.test | 10 | 0.000793s | 0.000827s | 0.000815s | byte equality observed |
| utility_version.test | 10 | 0.000793s | 0.000816s | 0.000812s | byte equality observed |
| version.test | 10 | 0.000814s | 0.000830s | 0.000792s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
