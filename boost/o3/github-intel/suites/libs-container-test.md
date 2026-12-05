# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.823435 | 29.166974 | 22.805389 | 0.004448 | 0.004410 | 0.006024 |
| vector_options_test.test | RUN | 0.257854 | 1.244201 | 0.967941 | 0.001401 | 0.001427 | 0.001190 |
| uses_allocator_test.test | RUN | 0.042135 | 0.096183 | 0.120805 | 0.000522 | 0.000462 | 0.001041 |
| uses_allocator_construction_test.test | RUN | 0.129210 | 0.369056 | 0.407936 | 0.001200 | 0.001294 | 0.001045 |
| unsynchronized_pool_resource_test.test | RUN | 0.178538 | 1.172696 | 0.554495 | 0.001169 | 0.001215 | 0.001093 |
| tree_test.test | RUN | 0.818213 | 4.320594 | 3.350264 | 0.001186 | 0.001289 | 0.001048 |
| throw_exception_test.test | RUN | 0.095472 | 0.236027 | 0.283321 | 0.001111 | 0.001198 | 0.001021 |
| synchronized_pool_resource_test.test | RUN | 0.170426 | 1.170888 | 0.562538 | 0.001186 | 0.001271 | 0.001142 |
| string_view_compat_test.test | RUN | 0.289995 | 2.373871 | 1.092736 | 0.001054 | 0.001245 | 0.001126 |
| string_test.test | RUN | 1.406199 | 9.217401 | 5.963312 | 0.013977 | 0.012864 | 0.013092 |
| string_options_test.test | RUN | 0.243597 | 1.913504 | 0.978626 | 0.001160 | 0.001336 | 0.001173 |
| static_vector_test.test | RUN | 1.432227 | 7.554703 | 6.280186 | 0.001718 | 0.001675 | 0.001576 |
| static_vector_options_test.test | RUN | 0.161995 | 0.470538 | 0.529256 | 0.001268 | 0.001215 | 0.001185 |
| stable_vector_test.test | RUN | 3.365661 | 15.848583 | 12.154617 | 0.031034 | 0.032301 | 0.033163 |
| small_vector_test.test | RUN | 2.169177 | 10.927681 | 8.465800 | 0.002755 | 0.002442 | 0.004178 |
| small_vector_options_test.test | RUN | 0.298874 | 1.284206 | 1.117299 | 0.001400 | 0.001481 | 0.001218 |
| slist_test.test | RUN | 2.020057 | 9.910455 | 7.669567 | 0.022833 | 0.022977 | 0.021947 |
| set_test.test | RUN | 3.110958 | 18.672776 | 13.632646 | 0.014341 | 0.012695 | 0.013557 |
| segtor_test.test | RUN | 3.993870 | 20.168384 | 15.504738 | 0.721025 | 0.738345 | 0.722591 |
| segtor_options_test.test | RUN | 0.186000 | 0.562611 | 0.703864 | 0.001195 | 0.001227 | 0.001398 |
| scoped_allocator_usage_test.test | RUN | 0.692249 | 2.903483 | 2.622293 | 0.001041 | 0.001206 | 0.001128 |
| scoped_allocator_adaptor_test.test | RUN | 0.287552 | 0.815231 | 1.068707 | 0.001199 | 0.001219 | 0.001016 |
| resource_adaptor_test.test | RUN | 0.149625 | 0.477172 | 0.497934 | 0.001367 | 0.001148 | 0.001090 |
| polymorphic_allocator_test.test | RUN | 0.123845 | 0.382629 | 0.407707 | 0.001186 | 0.001182 | 0.001128 |
| pmr_vector_test.test | RUN | 0.067714 | 0.144214 | 0.206681 | 0.000456 | 0.000507 | 0.000965 |
| pmr_string_test.test | RUN | 0.132991 | 0.300593 | 0.394760 | 0.000504 | 0.000504 | 0.001105 |
| pmr_stable_vector_test.test | RUN | 0.162695 | 0.499933 | 0.576706 | 0.001068 | 0.001266 | 0.001071 |
| pmr_small_vector_test.test | RUN | 0.082580 | 0.197003 | 0.241404 | 0.001177 | 0.001213 | 0.001057 |
| pmr_slist_test.test | RUN | 0.126697 | 0.685903 | 0.582765 | 0.001092 | 0.001223 | 0.001086 |
| pmr_set_test.test | RUN | 0.136349 | 0.333061 | 0.421351 | 0.001199 | 0.001206 | 0.001025 |
| pmr_nest_test.test | RUN | 0.102541 | 0.231264 | 0.281185 | 0.001055 | 0.001204 | 0.001067 |
| pmr_map_test.test | RUN | 0.138959 | 0.345208 | 0.422338 | 0.001291 | 0.001168 | 0.001030 |
| pmr_list_test.test | RUN | 0.091979 | 0.213530 | 0.265774 | 0.001016 | 0.001198 | 0.001073 |
| pmr_hub_test.test | RUN | 0.130139 | 0.292234 | 0.341099 | 0.001065 | 0.001110 | 0.001057 |
| pmr_flat_set_test.test | RUN | 0.095781 | 0.230997 | 0.296242 | 0.001236 | 0.001148 | 0.001027 |
| pmr_flat_map_test.test | RUN | 0.122350 | 0.264945 | 0.345333 | 0.001153 | 0.001165 | 0.001023 |
| pmr_devector_test.test | RUN | 0.079718 | 0.232911 | 0.267757 | 0.001087 | 0.001189 | 0.001021 |
| pmr_deque_test.test | RUN | 0.077325 | 0.194198 | 0.260315 | 0.001118 | 0.001300 | 0.001087 |
| pair_test.test | RUN | 0.198247 | 0.458070 | 0.578924 | 0.001205 | 0.001210 | 0.001054 |
| null_iterators_test.test | RUN | 0.310131 | 0.903196 | 0.999822 | 0.001172 | 0.001233 | 0.001028 |
| node_handle_test.test | RUN | 0.141633 | 1.183664 | 0.414182 | 0.001205 | 0.001136 | 0.001158 |
| node_allocator_test.test | RUN | 2.389172 | 12.341190 | 9.408407 | 0.008778 | 0.009245 | 0.008888 |
| new_delete_resource_test.test | RUN | 0.167958 | 0.701930 | 0.573571 | 0.001731 | 0.001715 | 0.001624 |
| nest_test.test | RUN | 0.485716 | 3.340978 | 2.057319 | 0.001235 | 0.001365 | 0.001288 |
| nest_api_test.test | RUN | 0.711718 | 6.403764 | 3.946982 | 0.002244 | 0.002279 | 0.002324 |
| monotonic_buffer_resource_test.test | RUN | 0.170284 | 1.307205 | 0.569459 | 0.001132 | 0.001232 | 0.001068 |
| memory_resource_test.test | RUN | 0.101538 | 0.353782 | 0.253305 | 0.001139 | 0.001236 | 0.000973 |
| map_test.test | RUN | 4.259914 | 20.819660 | 19.532270 | 0.010589 | 0.009905 | 0.009809 |
| list_test.test | RUN | 2.172190 | 10.859945 | 8.188084 | 0.021663 | 0.022162 | 0.022257 |
| is_constructible_test.test | RUN | 0.061189 | 0.124958 | 0.185386 | 0.000453 | 0.000507 | 0.001003 |
| insert_vs_emplace_test.test | RUN | 0.204414 | 0.840939 | 1.116496 | 0.001234 | 0.001213 | 0.001201 |
| hub_uses_allocator_test.test | RUN | 0.223539 | 0.705907 | 0.752284 | 0.001241 | 0.001257 | 0.001074 |
| hub_stability_test.test | RUN | 0.517798 | 3.455498 | 2.816383 | 0.001348 | 0.001498 | 0.001294 |
| hub_sort_test.test | RUN | 0.328877 | 1.531700 | 1.355538 | 0.512774 | 0.529079 | 0.498002 |
| hub_pocxx_test.test | RUN | 0.281277 | 1.767921 | 0.941105 | 0.001280 | 0.001208 | 0.001038 |
| hub_new_extended_alignment_test.test | RUN | 0.143256 | 0.536491 | 0.519979 | 0.001216 | 0.001271 | 0.001141 |
| hub_exception_safety_test.test | RUN | 0.605043 | 4.329398 | 2.829383 | 0.061532 | 0.061008 | 0.054750 |
| hub_empty_sort_test.test | RUN | 0.176839 | 0.473009 | 0.617316 | 0.001166 | 0.001297 | 0.001071 |
| hub_api_test.test | RUN | 2.010037 | 16.687070 | 8.713443 | 0.003387 | 0.003145 | 0.003049 |
| global_resource_test.test | RUN | 0.095734 | 0.322996 | 0.312464 | 0.001376 | 0.001322 | 0.001056 |
| flat_tree_test.test | RUN | 4.003210 | 26.729156 | 16.995919 | 0.001167 | 0.001310 | 0.001086 |
| flat_set_test.test | RUN | 4.987873 | 33.353579 | 21.860879 | 0.007443 | 0.006629 | 0.006750 |
| flat_set_adaptor_test.test | RUN | 3.728650 | 29.469594 | 17.272662 | 0.007445 | 0.006662 | 0.007029 |
| flat_map_test.test | RUN | 8.019916 | 50.029035 | 36.260855 | 0.008571 | 0.007997 | 0.007394 |
| flat_map_adaptor_test.test | RUN | 5.073822 | 36.404732 | 25.294287 | 0.007862 | 0.007388 | 0.007291 |
| explicit_inst_vector_test.test | RUN | 0.768545 | 4.910637 | 3.807978 | 0.001219 | 0.001205 | 0.001127 |
| explicit_inst_string_test.test | RUN | 1.055319 | 8.706551 | 5.415356 | 0.001149 | 0.001270 | 0.001080 |
| explicit_inst_static_vector_test.test | RUN | 0.096459 | 0.318962 | 0.348578 | 0.001377 | 0.001158 | 0.000998 |
| explicit_inst_stable_vector_test.test | RUN | 0.620754 | 3.111257 | 2.419887 | 0.001092 | 0.001273 | 0.001155 |
| explicit_inst_small_vector_test.test | RUN | 0.509302 | 2.800278 | 2.269468 | 0.001205 | 0.001197 | 0.001016 |
| explicit_inst_slist_test.test | RUN | 0.390377 | 2.550960 | 1.770570 | 0.001201 | 0.001313 | 0.001105 |
| explicit_inst_set_test.test | RUN | 0.535163 | 2.899599 | 2.023938 | 0.001237 | 0.001283 | 0.001176 |
| explicit_inst_map_test.test | RUN | 0.595178 | 3.056344 | 2.232846 | 0.001189 | 0.001278 | 0.001111 |
| explicit_inst_list_test.test | RUN | 0.131865 | 0.700901 | 0.556907 | 0.001229 | 0.001073 | 0.001056 |
| explicit_inst_flat_set_test.test | RUN | 3.286066 | 22.227645 | 13.082399 | 0.001292 | 0.001288 | 0.001231 |
| explicit_inst_flat_map_test.test | RUN | 3.570220 | 23.531934 | 14.582929 | 0.001174 | 0.001304 | 0.001237 |
| explicit_inst_devector_test.test | RUN | 0.428972 | 2.786077 | 1.866075 | 0.001101 | 0.001266 | 0.001138 |
| explicit_inst_deque_test.test | RUN | 0.433290 | 3.008091 | 2.030900 | 0.001492 | 0.001313 | 0.001071 |
| devector_test.test | RUN | 6.499159 | 36.091212 | 26.287764 | 0.003000 | 0.002917 | 0.003625 |
| devector_options_test.test | RUN | 0.261030 | 1.649414 | 1.034710 | 0.001533 | 0.001531 | 0.001268 |
| deque_test.test | RUN | 3.776441 | 21.747967 | 13.935230 | 0.362826 | 0.359413 | 0.434725 |
| deque_options_test.test | RUN | 0.192506 | 0.592681 | 0.746426 | 0.001233 | 0.001351 | 0.001182 |
| copy_move_algo_test.test | RUN | 0.183931 | 0.710781 | 0.681672 | 0.001533 | 0.001375 | 0.001346 |
| common_iterator_test.test | RUN | 0.013370 | 0.034324 | 0.035661 | 0.000495 | 0.000465 | 0.001157 |
| boost_iterator_comp_test.test | RUN | 0.261957 | 0.843017 | 0.981081 | 0.001146 | 0.001242 | 0.001086 |
| allocator_traits_test.test | RUN | 0.150100 | 0.368206 | 0.446877 | 0.001361 | 0.001191 | 0.001083 |
| alloc_full_test.test | RUN | 0.171713 | 0.802524 | 0.681587 | 0.003802 | 0.003990 | 0.003804 |
| alloc_basic_test.test | RUN | 0.144919 | 0.546375 | 0.508387 | 0.001179 | 0.001217 | 0.001154 |
| adaptive_pool_test.test | RUN | 2.307133 | 8.818115 | 9.473504 | 0.008539 | 0.007813 | 0.012015 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.002× | 0.998×, 1.006× | 0.996× |
| clang | 1.067× | 1.064×, 1.071× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.008964s | 0.008118s | 0.008745s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000801s | 0.000831s | 0.000822s | byte equality observed |
| alloc_full_test.test | 8 | 0.002720s | 0.002677s | 0.002865s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000760s | 0.000768s | 0.000797s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000805s | 0.000806s | 0.000780s | byte equality observed |
| common_iterator_test.test | 10 | 0.000368s | 0.000367s | 0.000778s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001184s | 0.000892s | 0.001016s | byte equality observed |
| deque_options_test.test | 10 | 0.000847s | 0.000839s | 0.000841s | byte equality observed |
| deque_test.test | 1 | 0.371258s | 0.369202s | 0.444805s | byte equality observed |
| devector_options_test.test | 10 | 0.000892s | 0.000842s | 0.000840s | byte equality observed |
| devector_test.test | 6 | 0.002864s | 0.002766s | 0.003586s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000716s | 0.000720s | 0.000716s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000708s | 0.000721s | 0.000708s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000712s | 0.000720s | 0.000712s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000711s | 0.000727s | 0.000715s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000709s | 0.000716s | 0.000708s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000725s | 0.000737s | 0.000713s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000728s | 0.000714s | 0.000726s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000727s | 0.000726s | 0.000730s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000723s | 0.000734s | 0.000722s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000731s | 0.000720s | 0.000737s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000721s | 0.000712s | 0.000723s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000726s | 0.000739s | 0.000725s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000741s | 0.000722s | 0.000725s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005630s | 0.005325s | 0.005373s | byte equality observed |
| flat_map_test.test | 4 | 0.006119s | 0.005692s | 0.005465s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005489s | 0.004992s | 0.005283s | byte equality observed |
| flat_set_test.test | 4 | 0.005436s | 0.004814s | 0.005130s | byte equality observed |
| flat_tree_test.test | 10 | 0.000734s | 0.000730s | 0.000730s | byte equality observed |
| global_resource_test.test | 10 | 0.000756s | 0.000768s | 0.000755s | byte equality observed |
| hub_api_test.test | 8 | 0.002543s | 0.002223s | 0.002177s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000749s | 0.000749s | 0.000745s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.048301s | 0.051007s | 0.048713s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000760s | 0.000763s | 0.000747s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000775s | 0.000784s | 0.000776s | byte equality observed |
| hub_sort_test.test | 1 | 0.415344s | 0.425652s | 0.401528s | byte equality observed |
| hub_stability_test.test | 10 | 0.000962s | 0.000965s | 0.000964s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000757s | 0.000776s | 0.000748s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000772s | 0.000776s | 0.000779s | byte equality observed |
| is_constructible_test.test | 10 | 0.000347s | 0.000356s | 0.000723s | byte equality observed |
| list_test.test | 2 | 0.015289s | 0.015416s | 0.015831s | byte equality observed |
| map_test.test | 3 | 0.007524s | 0.007302s | 0.007175s | byte equality observed |
| memory_resource_test.test | 10 | 0.000768s | 0.000768s | 0.000763s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000760s | 0.000786s | 0.000777s | byte equality observed |
| nest_api_test.test | 10 | 0.001631s | 0.001646s | 0.001647s | byte equality observed |
| nest_test.test | 10 | 0.000777s | 0.000799s | 0.000797s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001088s | 0.001103s | 0.001103s | byte equality observed |
| node_allocator_test.test | 3 | 0.006519s | 0.006504s | 0.006593s | byte equality observed |
| node_handle_test.test | 10 | 0.000779s | 0.000760s | 0.000768s | byte equality observed |
| null_iterators_test.test | 10 | 0.000754s | 0.000768s | 0.000757s | byte equality observed |
| pair_test.test | 10 | 0.000757s | 0.000755s | 0.000759s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000739s | 0.000761s | 0.000726s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000748s | 0.000764s | 0.000739s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000753s | 0.000748s | 0.000746s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000737s | 0.000757s | 0.000750s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000737s | 0.000749s | 0.000742s | byte equality observed |
| pmr_list_test.test | 10 | 0.000733s | 0.000765s | 0.000756s | byte equality observed |
| pmr_map_test.test | 10 | 0.000739s | 0.000758s | 0.000753s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000754s | 0.000750s | 0.000753s | byte equality observed |
| pmr_set_test.test | 10 | 0.000747s | 0.000735s | 0.000756s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000753s | 0.000750s | 0.000758s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000751s | 0.000737s | 0.000767s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000758s | 0.000744s | 0.000774s | byte equality observed |
| pmr_string_test.test | 10 | 0.000354s | 0.000356s | 0.000769s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000356s | 0.000350s | 0.000785s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000754s | 0.000780s | 0.000821s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000772s | 0.000777s | 0.000819s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000759s | 0.000765s | 0.000801s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000770s | 0.000773s | 0.000789s | byte equality observed |
| segtor_options_test.test | 10 | 0.000814s | 0.000800s | 0.000803s | byte equality observed |
| segtor_test.test | 1 | 0.456098s | 0.458836s | 0.495221s | byte equality observed |
| set_test.test | 2 | 0.010610s | 0.009358s | 0.010274s | byte equality observed |
| slist_test.test | 2 | 0.016045s | 0.015845s | 0.015837s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000839s | 0.000807s | 0.000814s | byte equality observed |
| small_vector_test.test | 7 | 0.001692s | 0.001568s | 0.002737s | byte equality observed |
| stable_vector_test.test | 1 | 0.027400s | 0.027756s | 0.028244s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000805s | 0.000775s | 0.000800s | byte equality observed |
| static_vector_test.test | 10 | 0.001071s | 0.000981s | 0.001028s | byte equality observed |
| string_options_test.test | 10 | 0.000799s | 0.000775s | 0.000778s | byte equality observed |
| string_test.test | 3 | 0.009149s | 0.008890s | 0.009249s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000763s | 0.000750s | 0.000734s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000790s | 0.000782s | 0.000768s | byte equality observed |
| throw_exception_test.test | 10 | 0.000741s | 0.000740s | 0.000721s | byte equality observed |
| tree_test.test | 10 | 0.000743s | 0.000739s | 0.000713s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000788s | 0.000775s | 0.000760s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000747s | 0.000740s | 0.000724s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000349s | 0.000350s | 0.000698s | byte equality observed |
| vector_options_test.test | 10 | 0.000853s | 0.000851s | 0.000841s | byte equality observed |
| vector_test.test | 5 | 0.002945s | 0.002933s | 0.003876s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
