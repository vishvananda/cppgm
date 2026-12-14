# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.837822 | 29.613472 | 24.370150 | 0.004591 | 0.004532 | 0.005856 |
| vector_options_test.test | RUN | 0.265352 | 1.268139 | 0.979827 | 0.001415 | 0.001306 | 0.001366 |
| uses_allocator_test.test | RUN | 0.044066 | 0.098745 | 0.122445 | 0.000530 | 0.000518 | 0.001222 |
| uses_allocator_construction_test.test | RUN | 0.136552 | 0.378750 | 0.442690 | 0.001538 | 0.001315 | 0.001176 |
| unsynchronized_pool_resource_test.test | RUN | 0.179743 | 1.200180 | 0.563312 | 0.001478 | 0.001344 | 0.001160 |
| tree_test.test | RUN | 0.841049 | 4.358677 | 3.347900 | 0.001217 | 0.001258 | 0.001107 |
| throw_exception_test.test | RUN | 0.095858 | 0.247611 | 0.283690 | 0.001083 | 0.001117 | 0.001144 |
| synchronized_pool_resource_test.test | RUN | 0.175554 | 1.212903 | 0.563240 | 0.001261 | 0.001338 | 0.001295 |
| string_view_compat_test.test | RUN | 0.304553 | 2.444655 | 1.111908 | 0.001127 | 0.001356 | 0.001208 |
| string_test.test | RUN | 1.403520 | 9.350000 | 6.280530 | 0.013607 | 0.012513 | 0.013212 |
| string_options_test.test | RUN | 0.251467 | 1.934463 | 0.990979 | 0.001268 | 0.001367 | 0.001424 |
| static_vector_test.test | RUN | 1.456065 | 7.579848 | 6.361821 | 0.001712 | 0.001634 | 0.001705 |
| static_vector_options_test.test | RUN | 0.168473 | 0.491783 | 0.553830 | 0.001384 | 0.001266 | 0.001368 |
| stable_vector_test.test | RUN | 3.428318 | 16.331416 | 12.486762 | 0.032460 | 0.032437 | 0.033201 |
| small_vector_test.test | RUN | 2.181866 | 11.414580 | 9.010949 | 0.002701 | 0.002620 | 0.004392 |
| small_vector_options_test.test | RUN | 0.304916 | 1.316364 | 1.150735 | 0.001268 | 0.001403 | 0.001358 |
| slist_test.test | RUN | 2.046625 | 10.288626 | 7.947203 | 0.023756 | 0.023154 | 0.022423 |
| set_test.test | RUN | 3.129892 | 18.881838 | 14.550916 | 0.013800 | 0.012862 | 0.013319 |
| segtor_test.test | RUN | 4.023262 | 20.926614 | 16.182865 | 0.713574 | 0.751407 | 0.720452 |
| segtor_options_test.test | RUN | 0.193565 | 0.583045 | 0.682804 | 0.001322 | 0.001360 | 0.001422 |
| scoped_allocator_usage_test.test | RUN | 0.706621 | 3.026444 | 2.670533 | 0.001079 | 0.001332 | 0.001200 |
| scoped_allocator_adaptor_test.test | RUN | 0.303219 | 0.829962 | 1.148404 | 0.001268 | 0.001165 | 0.001156 |
| resource_adaptor_test.test | RUN | 0.154486 | 0.503000 | 0.517795 | 0.001170 | 0.001334 | 0.001228 |
| polymorphic_allocator_test.test | RUN | 0.123857 | 0.386230 | 0.426718 | 0.001200 | 0.001184 | 0.001161 |
| pmr_vector_test.test | RUN | 0.070607 | 0.148713 | 0.219883 | 0.000482 | 0.000475 | 0.001240 |
| pmr_string_test.test | RUN | 0.142747 | 0.305608 | 0.417106 | 0.000509 | 0.000523 | 0.001352 |
| pmr_stable_vector_test.test | RUN | 0.170199 | 0.508139 | 0.600888 | 0.001290 | 0.001116 | 0.001226 |
| pmr_small_vector_test.test | RUN | 0.087372 | 0.201918 | 0.272771 | 0.001126 | 0.001078 | 0.001160 |
| pmr_slist_test.test | RUN | 0.132230 | 0.699739 | 0.610710 | 0.001121 | 0.001120 | 0.001172 |
| pmr_set_test.test | RUN | 0.137790 | 0.345244 | 0.440286 | 0.001151 | 0.001352 | 0.001263 |
| pmr_nest_test.test | RUN | 0.105164 | 0.232527 | 0.302293 | 0.001094 | 0.001074 | 0.001262 |
| pmr_map_test.test | RUN | 0.143065 | 0.357378 | 0.431117 | 0.001149 | 0.000898 | 0.001121 |
| pmr_list_test.test | RUN | 0.098640 | 0.219060 | 0.279215 | 0.001150 | 0.001416 | 0.001100 |
| pmr_hub_test.test | RUN | 0.132897 | 0.295146 | 0.353997 | 0.001109 | 0.001089 | 0.001097 |
| pmr_flat_set_test.test | RUN | 0.105580 | 0.240268 | 0.312817 | 0.001231 | 0.001304 | 0.001165 |
| pmr_flat_map_test.test | RUN | 0.128068 | 0.271760 | 0.357968 | 0.001246 | 0.001128 | 0.001151 |
| pmr_devector_test.test | RUN | 0.082102 | 0.241332 | 0.277302 | 0.001132 | 0.001294 | 0.001060 |
| pmr_deque_test.test | RUN | 0.083085 | 0.199079 | 0.277643 | 0.001206 | 0.001356 | 0.001189 |
| pair_test.test | RUN | 0.205737 | 0.483156 | 0.607053 | 0.001168 | 0.001370 | 0.001197 |
| null_iterators_test.test | RUN | 0.320610 | 0.936568 | 1.027564 | 0.001226 | 0.001319 | 0.001206 |
| node_handle_test.test | RUN | 0.141854 | 1.221418 | 0.424263 | 0.001276 | 0.001296 | 0.001276 |
| node_allocator_test.test | RUN | 2.330548 | 12.621866 | 9.864583 | 0.009274 | 0.008872 | 0.009343 |
| new_delete_resource_test.test | RUN | 0.172961 | 0.723666 | 0.583025 | 0.001765 | 0.001814 | 0.001750 |
| nest_test.test | RUN | 0.487510 | 3.439719 | 2.099127 | 0.001273 | 0.001506 | 0.001235 |
| nest_api_test.test | RUN | 0.831088 | 6.640430 | 3.981666 | 0.002341 | 0.002372 | 0.002294 |
| monotonic_buffer_resource_test.test | RUN | 0.179668 | 1.331574 | 0.595556 | 0.001242 | 0.001318 | 0.001305 |
| memory_resource_test.test | RUN | 0.103580 | 0.361735 | 0.341815 | 0.001140 | 0.001246 | 0.001116 |
| map_test.test | RUN | 4.264529 | 21.557008 | 20.356519 | 0.010573 | 0.010192 | 0.009896 |
| list_test.test | RUN | 2.200145 | 11.180569 | 8.641538 | 0.022070 | 0.022083 | 0.022370 |
| is_constructible_test.test | RUN | 0.064509 | 0.129494 | 0.192940 | 0.000506 | 0.000510 | 0.001143 |
| insert_vs_emplace_test.test | RUN | 0.208733 | 0.859090 | 1.136931 | 0.001374 | 0.001280 | 0.001285 |
| hub_uses_allocator_test.test | RUN | 0.232002 | 0.701509 | 0.799344 | 0.001158 | 0.001418 | 0.001204 |
| hub_stability_test.test | RUN | 0.530419 | 3.456528 | 2.936429 | 0.001477 | 0.001492 | 0.001496 |
| hub_sort_test.test | RUN | 0.331629 | 1.571839 | 1.347804 | 0.529911 | 0.539577 | 0.511270 |
| hub_pocxx_test.test | RUN | 0.295911 | 1.844038 | 1.005555 | 0.001160 | 0.001233 | 0.001273 |
| hub_new_extended_alignment_test.test | RUN | 0.158609 | 0.530016 | 0.523445 | 0.001162 | 0.001185 | 0.001073 |
| hub_exception_safety_test.test | RUN | 0.609816 | 4.340440 | 2.785826 | 0.058987 | 0.063947 | 0.063801 |
| hub_empty_sort_test.test | RUN | 0.183827 | 0.500124 | 0.621488 | 0.001165 | 0.001293 | 0.001331 |
| hub_api_test.test | RUN | 2.055847 | 17.248246 | 9.327036 | 0.003458 | 0.003318 | 0.003082 |
| global_resource_test.test | RUN | 0.096458 | 0.323574 | 0.323472 | 0.001321 | 0.001335 | 0.001347 |
| flat_tree_test.test | RUN | 3.998747 | 27.463422 | 17.974786 | 0.001183 | 0.001372 | 0.001150 |
| flat_set_test.test | RUN | 5.066164 | 34.495144 | 22.997524 | 0.007347 | 0.006419 | 0.007068 |
| flat_set_adaptor_test.test | RUN | 3.741802 | 29.935984 | 18.287260 | 0.007454 | 0.007026 | 0.007230 |
| flat_map_test.test | RUN | 8.155959 | 51.126988 | 38.135227 | 0.008463 | 0.007972 | 0.007703 |
| flat_map_adaptor_test.test | RUN | 5.131416 | 37.081410 | 27.100030 | 0.007838 | 0.007415 | 0.007490 |
| explicit_inst_vector_test.test | RUN | 0.785221 | 5.026110 | 4.002971 | 0.001166 | 0.001150 | 0.001307 |
| explicit_inst_string_test.test | RUN | 1.072829 | 8.927024 | 5.630131 | 0.001281 | 0.001217 | 0.001263 |
| explicit_inst_static_vector_test.test | RUN | 0.092955 | 0.315919 | 0.356817 | 0.001181 | 0.001224 | 0.001236 |
| explicit_inst_stable_vector_test.test | RUN | 0.623377 | 3.189211 | 2.495655 | 0.001220 | 0.001267 | 0.001292 |
| explicit_inst_small_vector_test.test | RUN | 0.516832 | 2.880712 | 2.364298 | 0.001217 | 0.001158 | 0.001348 |
| explicit_inst_slist_test.test | RUN | 0.390947 | 2.605032 | 1.793369 | 0.001242 | 0.001263 | 0.001281 |
| explicit_inst_set_test.test | RUN | 0.552469 | 2.982128 | 2.106596 | 0.001259 | 0.001160 | 0.001241 |
| explicit_inst_map_test.test | RUN | 0.603007 | 3.108443 | 2.359409 | 0.001112 | 0.001266 | 0.001270 |
| explicit_inst_list_test.test | RUN | 0.134557 | 0.716080 | 0.574865 | 0.001190 | 0.001233 | 0.001226 |
| explicit_inst_flat_set_test.test | RUN | 3.340387 | 22.764693 | 13.923590 | 0.001181 | 0.001369 | 0.001195 |
| explicit_inst_flat_map_test.test | RUN | 3.579384 | 23.985837 | 15.346720 | 0.001262 | 0.001338 | 0.001198 |
| explicit_inst_devector_test.test | RUN | 0.430847 | 2.830804 | 1.945013 | 0.001120 | 0.001257 | 0.001132 |
| explicit_inst_deque_test.test | RUN | 0.434903 | 3.046005 | 2.067779 | 0.001114 | 0.001213 | 0.001210 |
| devector_test.test | RUN | 6.068889 | 34.212793 | 25.339809 | 0.003028 | 0.002923 | 0.003722 |
| devector_options_test.test | RUN | 0.273667 | 1.669408 | 1.052491 | 0.001428 | 0.001345 | 0.001521 |
| deque_test.test | RUN | 4.362289 | 23.927761 | 18.094525 | 0.459476 | 0.360446 | 0.437942 |
| deque_options_test.test | RUN | 0.200762 | 0.601391 | 0.762216 | 0.001188 | 0.001352 | 0.001300 |
| copy_move_algo_test.test | RUN | 0.188103 | 0.734367 | 0.704142 | 0.001549 | 0.001404 | 0.001523 |
| common_iterator_test.test | RUN | 0.013290 | 0.036162 | 0.038491 | 0.000493 | 0.000455 | 0.001246 |
| boost_iterator_comp_test.test | RUN | 0.269266 | 0.851561 | 0.932379 | 0.001286 | 0.001136 | 0.001279 |
| allocator_traits_test.test | RUN | 0.156122 | 0.374101 | 0.493104 | 0.001154 | 0.001129 | 0.001311 |
| alloc_full_test.test | RUN | 0.182376 | 0.805086 | 0.665029 | 0.004156 | 0.003886 | 0.004149 |
| alloc_basic_test.test | RUN | 0.150561 | 0.570586 | 0.520336 | 0.001264 | 0.001281 | 0.001268 |
| adaptive_pool_test.test | RUN | 2.379334 | 13.495581 | 10.304550 | 0.008537 | 0.011119 | 0.012453 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.010× | 1.004×, 1.016× | 1.001× |
| clang | 1.067× | 1.072×, 1.061× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.009071s | 0.008389s | 0.009091s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000809s | 0.000824s | 0.000803s | byte equality observed |
| alloc_full_test.test | 8 | 0.002748s | 0.002757s | 0.002852s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000759s | 0.000762s | 0.000754s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000789s | 0.000790s | 0.000796s | byte equality observed |
| common_iterator_test.test | 10 | 0.000368s | 0.000377s | 0.000759s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001169s | 0.000902s | 0.000991s | byte equality observed |
| deque_options_test.test | 10 | 0.000847s | 0.000817s | 0.000840s | byte equality observed |
| deque_test.test | 1 | 0.371568s | 0.371910s | 0.444415s | byte equality observed |
| devector_options_test.test | 10 | 0.000884s | 0.000834s | 0.000832s | byte equality observed |
| devector_test.test | 5 | 0.002897s | 0.002802s | 0.003597s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000713s | 0.000714s | 0.000721s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000703s | 0.000715s | 0.000714s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000714s | 0.000727s | 0.000727s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000719s | 0.000721s | 0.000702s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000696s | 0.000716s | 0.000710s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000724s | 0.000726s | 0.000714s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000712s | 0.000711s | 0.000717s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000716s | 0.000723s | 0.000708s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000710s | 0.000702s | 0.000715s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000716s | 0.000711s | 0.000712s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000702s | 0.000692s | 0.000715s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000720s | 0.000717s | 0.000713s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000726s | 0.000704s | 0.000716s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005663s | 0.005342s | 0.005429s | byte equality observed |
| flat_map_test.test | 4 | 0.006154s | 0.005733s | 0.005530s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005521s | 0.005025s | 0.005336s | byte equality observed |
| flat_set_test.test | 4 | 0.005475s | 0.004856s | 0.005219s | byte equality observed |
| flat_tree_test.test | 10 | 0.000726s | 0.000729s | 0.000731s | byte equality observed |
| global_resource_test.test | 10 | 0.000752s | 0.000759s | 0.000758s | byte equality observed |
| hub_api_test.test | 8 | 0.002539s | 0.002241s | 0.002173s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000732s | 0.000730s | 0.000735s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.053782s | 0.057420s | 0.053079s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000790s | 0.000792s | 0.000797s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000770s | 0.000763s | 0.000757s | byte equality observed |
| hub_sort_test.test | 1 | 0.432326s | 0.444005s | 0.415198s | byte equality observed |
| hub_stability_test.test | 10 | 0.000957s | 0.000975s | 0.000984s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000748s | 0.000750s | 0.000752s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000758s | 0.000774s | 0.000771s | byte equality observed |
| is_constructible_test.test | 10 | 0.000354s | 0.000360s | 0.000725s | byte equality observed |
| list_test.test | 2 | 0.015444s | 0.015535s | 0.015964s | byte equality observed |
| map_test.test | 3 | 0.007605s | 0.007399s | 0.007246s | byte equality observed |
| memory_resource_test.test | 10 | 0.000763s | 0.000756s | 0.000762s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000773s | 0.000770s | 0.000764s | byte equality observed |
| nest_api_test.test | 10 | 0.001632s | 0.001643s | 0.001649s | byte equality observed |
| nest_test.test | 10 | 0.000780s | 0.000801s | 0.000782s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001129s | 0.001141s | 0.001138s | byte equality observed |
| node_allocator_test.test | 3 | 0.006699s | 0.006692s | 0.006696s | byte equality observed |
| node_handle_test.test | 10 | 0.000768s | 0.000773s | 0.000760s | byte equality observed |
| null_iterators_test.test | 10 | 0.000752s | 0.000765s | 0.000777s | byte equality observed |
| pair_test.test | 10 | 0.000753s | 0.000772s | 0.000753s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000724s | 0.000736s | 0.000738s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000731s | 0.000729s | 0.000750s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000735s | 0.000728s | 0.000739s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000742s | 0.000729s | 0.000749s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000746s | 0.000741s | 0.000749s | byte equality observed |
| pmr_list_test.test | 10 | 0.000742s | 0.000730s | 0.000745s | byte equality observed |
| pmr_map_test.test | 10 | 0.000744s | 0.000737s | 0.000730s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000745s | 0.000743s | 0.000736s | byte equality observed |
| pmr_set_test.test | 10 | 0.000744s | 0.000725s | 0.000737s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000738s | 0.000724s | 0.000742s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000719s | 0.000745s | 0.000739s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000742s | 0.000736s | 0.000744s | byte equality observed |
| pmr_string_test.test | 10 | 0.000359s | 0.000347s | 0.000778s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000357s | 0.000355s | 0.000798s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000774s | 0.000751s | 0.000803s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000765s | 0.000751s | 0.000797s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000763s | 0.000738s | 0.000792s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000771s | 0.000743s | 0.000778s | byte equality observed |
| segtor_options_test.test | 10 | 0.000814s | 0.000781s | 0.000804s | byte equality observed |
| segtor_test.test | 1 | 0.457051s | 0.465046s | 0.497258s | byte equality observed |
| set_test.test | 2 | 0.010714s | 0.009563s | 0.010338s | byte equality observed |
| slist_test.test | 2 | 0.016230s | 0.016044s | 0.016174s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000825s | 0.000824s | 0.000832s | byte equality observed |
| small_vector_test.test | 7 | 0.001693s | 0.001584s | 0.002747s | byte equality observed |
| stable_vector_test.test | 1 | 0.027565s | 0.028005s | 0.028493s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000788s | 0.000785s | 0.000796s | byte equality observed |
| static_vector_test.test | 10 | 0.001056s | 0.000983s | 0.001019s | byte equality observed |
| string_options_test.test | 10 | 0.000772s | 0.000797s | 0.000764s | byte equality observed |
| string_test.test | 3 | 0.009173s | 0.009051s | 0.009296s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000731s | 0.000763s | 0.000739s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000767s | 0.000779s | 0.000772s | byte equality observed |
| throw_exception_test.test | 10 | 0.000720s | 0.000727s | 0.000731s | byte equality observed |
| tree_test.test | 10 | 0.000713s | 0.000725s | 0.000705s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000776s | 0.000780s | 0.000770s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000731s | 0.000723s | 0.000720s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000341s | 0.000352s | 0.000705s | byte equality observed |
| vector_options_test.test | 10 | 0.000835s | 0.000836s | 0.000842s | byte equality observed |
| vector_test.test | 5 | 0.002958s | 0.002983s | 0.003928s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
