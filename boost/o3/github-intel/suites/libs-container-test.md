# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.928695 | 30.376620 | 24.689159 | 0.004469 | 0.004622 | 0.006074 |
| vector_options_test.test | RUN | 0.252130 | 1.328456 | 0.993749 | 0.001319 | 0.001539 | 0.001482 |
| uses_allocator_test.test | RUN | 0.042063 | 0.099554 | 0.125227 | 0.000475 | 0.000526 | 0.001158 |
| uses_allocator_construction_test.test | RUN | 0.133924 | 0.385341 | 0.428031 | 0.001141 | 0.001402 | 0.001386 |
| unsynchronized_pool_resource_test.test | RUN | 0.174096 | 1.227249 | 0.582484 | 0.001150 | 0.001429 | 0.001318 |
| tree_test.test | RUN | 0.813651 | 4.595969 | 3.470461 | 0.001125 | 0.001314 | 0.001280 |
| throw_exception_test.test | RUN | 0.098820 | 0.235772 | 0.299043 | 0.001070 | 0.001412 | 0.001162 |
| synchronized_pool_resource_test.test | RUN | 0.175672 | 1.217912 | 0.587645 | 0.001131 | 0.001372 | 0.001464 |
| string_view_compat_test.test | RUN | 0.300366 | 2.450035 | 1.126288 | 0.001115 | 0.001539 | 0.001214 |
| string_test.test | RUN | 1.423172 | 9.491556 | 6.266242 | 0.013245 | 0.013055 | 0.013275 |
| string_options_test.test | RUN | 0.247646 | 1.960917 | 1.011576 | 0.001128 | 0.001466 | 0.001289 |
| static_vector_test.test | RUN | 1.445007 | 7.929287 | 6.534245 | 0.001607 | 0.001721 | 0.001905 |
| static_vector_options_test.test | RUN | 0.165101 | 0.472980 | 0.551879 | 0.001250 | 0.001494 | 0.001501 |
| stable_vector_test.test | RUN | 3.402490 | 16.605673 | 12.998839 | 0.031205 | 0.032424 | 0.033768 |
| small_vector_test.test | RUN | 2.184830 | 11.647802 | 9.123737 | 0.002718 | 0.002670 | 0.004566 |
| small_vector_options_test.test | RUN | 0.302349 | 1.338149 | 1.164892 | 0.001290 | 0.001411 | 0.001401 |
| slist_test.test | RUN | 2.029186 | 10.443000 | 8.080713 | 0.023237 | 0.023474 | 0.022688 |
| set_test.test | RUN | 3.111581 | 19.259201 | 14.726075 | 0.014017 | 0.013083 | 0.013562 |
| segtor_test.test | RUN | 3.994719 | 21.092048 | 16.447915 | 0.696744 | 0.751411 | 0.719384 |
| segtor_options_test.test | RUN | 0.201222 | 0.595336 | 0.716781 | 0.001329 | 0.001427 | 0.001316 |
| scoped_allocator_usage_test.test | RUN | 0.714807 | 3.046422 | 2.663834 | 0.001238 | 0.001339 | 0.001321 |
| scoped_allocator_adaptor_test.test | RUN | 0.296305 | 0.823953 | 1.166895 | 0.001220 | 0.001294 | 0.001227 |
| resource_adaptor_test.test | RUN | 0.154606 | 0.494821 | 0.516592 | 0.001120 | 0.001276 | 0.001241 |
| polymorphic_allocator_test.test | RUN | 0.126488 | 0.397932 | 0.420490 | 0.001229 | 0.001228 | 0.001146 |
| pmr_vector_test.test | RUN | 0.070888 | 0.148256 | 0.223228 | 0.000525 | 0.000533 | 0.001286 |
| pmr_string_test.test | RUN | 0.142047 | 0.311579 | 0.404365 | 0.000489 | 0.000523 | 0.001332 |
| pmr_stable_vector_test.test | RUN | 0.166259 | 0.523038 | 0.616253 | 0.001102 | 0.001271 | 0.001108 |
| pmr_small_vector_test.test | RUN | 0.084695 | 0.201150 | 0.269993 | 0.001139 | 0.001151 | 0.001313 |
| pmr_slist_test.test | RUN | 0.130377 | 0.705355 | 0.600792 | 0.001507 | 0.001329 | 0.001075 |
| pmr_set_test.test | RUN | 0.139914 | 0.344953 | 0.434828 | 0.001096 | 0.001384 | 0.001200 |
| pmr_nest_test.test | RUN | 0.104300 | 0.237049 | 0.305320 | 0.001060 | 0.001351 | 0.001299 |
| pmr_map_test.test | RUN | 0.140732 | 0.364271 | 0.433072 | 0.001221 | 0.001262 | 0.001336 |
| pmr_list_test.test | RUN | 0.094538 | 0.213215 | 0.303091 | 0.001146 | 0.001127 | 0.001342 |
| pmr_hub_test.test | RUN | 0.134965 | 0.308649 | 0.358094 | 0.001085 | 0.001141 | 0.001294 |
| pmr_flat_set_test.test | RUN | 0.103184 | 0.239600 | 0.320376 | 0.001125 | 0.001286 | 0.001304 |
| pmr_flat_map_test.test | RUN | 0.119413 | 0.278270 | 0.386095 | 0.001046 | 0.001244 | 0.001229 |
| pmr_devector_test.test | RUN | 0.081906 | 0.243451 | 0.273312 | 0.001095 | 0.001300 | 0.001290 |
| pmr_deque_test.test | RUN | 0.082045 | 0.202498 | 0.293177 | 0.001145 | 0.001290 | 0.001202 |
| pair_test.test | RUN | 0.198312 | 0.481070 | 0.583521 | 0.001135 | 0.001375 | 0.001248 |
| null_iterators_test.test | RUN | 0.316957 | 0.953969 | 1.044475 | 0.001116 | 0.001488 | 0.001171 |
| node_handle_test.test | RUN | 0.140903 | 1.223314 | 0.404412 | 0.001220 | 0.001335 | 0.001233 |
| node_allocator_test.test | RUN | 2.416316 | 12.666575 | 9.692655 | 0.008924 | 0.009415 | 0.009181 |
| new_delete_resource_test.test | RUN | 0.171496 | 0.726955 | 0.580376 | 0.001681 | 0.001941 | 0.001782 |
| nest_test.test | RUN | 0.475619 | 3.421357 | 2.113163 | 0.001363 | 0.001336 | 0.001337 |
| nest_api_test.test | RUN | 0.821488 | 6.593423 | 4.189424 | 0.002140 | 0.002482 | 0.002084 |
| monotonic_buffer_resource_test.test | RUN | 0.153595 | 1.327055 | 0.603366 | 0.001072 | 0.001245 | 0.001206 |
| memory_resource_test.test | RUN | 0.089009 | 0.366812 | 0.348092 | 0.001140 | 0.001268 | 0.001154 |
| map_test.test | RUN | 4.292520 | 21.716433 | 20.469071 | 0.010620 | 0.010405 | 0.009943 |
| list_test.test | RUN | 2.178458 | 11.157964 | 8.549877 | 0.021964 | 0.022058 | 0.022995 |
| is_constructible_test.test | RUN | 0.061922 | 0.122177 | 0.186571 | 0.000456 | 0.000481 | 0.001154 |
| insert_vs_emplace_test.test | RUN | 0.206055 | 0.847222 | 1.154494 | 0.001158 | 0.001340 | 0.001286 |
| hub_uses_allocator_test.test | RUN | 0.229189 | 0.735616 | 0.755546 | 0.001333 | 0.001492 | 0.001233 |
| hub_stability_test.test | RUN | 0.521797 | 3.513107 | 2.852919 | 0.001470 | 0.001749 | 0.001532 |
| hub_sort_test.test | RUN | 0.332818 | 1.582478 | 1.377818 | 0.517608 | 0.555766 | 0.506060 |
| hub_pocxx_test.test | RUN | 0.285515 | 1.854100 | 1.020374 | 0.000953 | 0.001457 | 0.001307 |
| hub_new_extended_alignment_test.test | RUN | 0.156026 | 0.553819 | 0.538528 | 0.001149 | 0.001195 | 0.001233 |
| hub_exception_safety_test.test | RUN | 0.610545 | 4.437765 | 2.838867 | 0.064972 | 0.070636 | 0.064437 |
| hub_empty_sort_test.test | RUN | 0.185495 | 0.495802 | 0.637379 | 0.001206 | 0.001252 | 0.001129 |
| hub_api_test.test | RUN | 2.050017 | 17.742314 | 9.306775 | 0.003660 | 0.003503 | 0.003040 |
| global_resource_test.test | RUN | 0.097574 | 0.336203 | 0.316437 | 0.001392 | 0.001364 | 0.001254 |
| flat_tree_test.test | RUN | 4.054636 | 27.856650 | 17.992935 | 0.001440 | 0.001428 | 0.001264 |
| flat_set_test.test | RUN | 5.074476 | 34.900328 | 23.234862 | 0.007406 | 0.006629 | 0.007226 |
| flat_set_adaptor_test.test | RUN | 3.754314 | 30.643738 | 18.206744 | 0.007469 | 0.006893 | 0.007263 |
| flat_map_test.test | RUN | 8.148913 | 51.969772 | 38.027392 | 0.008482 | 0.008037 | 0.007555 |
| flat_map_adaptor_test.test | RUN | 5.094088 | 37.701642 | 26.889942 | 0.007741 | 0.007525 | 0.007343 |
| explicit_inst_vector_test.test | RUN | 0.782760 | 5.120895 | 4.013237 | 0.001206 | 0.001196 | 0.001223 |
| explicit_inst_string_test.test | RUN | 1.069487 | 8.983831 | 5.525312 | 0.001165 | 0.001332 | 0.001242 |
| explicit_inst_static_vector_test.test | RUN | 0.094083 | 0.319387 | 0.359860 | 0.001244 | 0.001167 | 0.001390 |
| explicit_inst_stable_vector_test.test | RUN | 0.626437 | 3.167402 | 2.496079 | 0.001194 | 0.001193 | 0.001166 |
| explicit_inst_small_vector_test.test | RUN | 0.515446 | 2.923595 | 2.342475 | 0.001104 | 0.001229 | 0.001306 |
| explicit_inst_slist_test.test | RUN | 0.391268 | 2.638844 | 1.823482 | 0.001153 | 0.001202 | 0.001130 |
| explicit_inst_set_test.test | RUN | 0.545570 | 3.035020 | 2.080900 | 0.001133 | 0.001207 | 0.001200 |
| explicit_inst_map_test.test | RUN | 0.597886 | 3.210957 | 2.300811 | 0.001142 | 0.001218 | 0.001149 |
| explicit_inst_list_test.test | RUN | 0.133948 | 0.719903 | 0.573484 | 0.001179 | 0.001210 | 0.001236 |
| explicit_inst_flat_set_test.test | RUN | 3.341507 | 22.855009 | 13.744187 | 0.001184 | 0.001357 | 0.001244 |
| explicit_inst_flat_map_test.test | RUN | 3.584569 | 23.966321 | 15.154770 | 0.001167 | 0.001232 | 0.001195 |
| explicit_inst_devector_test.test | RUN | 0.429368 | 2.841667 | 1.928817 | 0.001092 | 0.001209 | 0.001096 |
| explicit_inst_deque_test.test | RUN | 0.432553 | 3.076856 | 2.046049 | 0.001254 | 0.001390 | 0.001228 |
| devector_test.test | RUN | 5.987090 | 38.268221 | 28.162815 | 0.003073 | 0.003043 | 0.003736 |
| devector_options_test.test | RUN | 0.266233 | 1.665708 | 1.056149 | 0.001562 | 0.001574 | 0.001408 |
| deque_test.test | RUN | 4.494713 | 19.180733 | 14.632306 | 0.415392 | 0.363188 | 0.437585 |
| deque_options_test.test | RUN | 0.200676 | 0.614245 | 0.758552 | 0.001357 | 0.001247 | 0.001386 |
| copy_move_algo_test.test | RUN | 0.187720 | 0.741581 | 0.702149 | 0.001554 | 0.001364 | 0.001475 |
| common_iterator_test.test | RUN | 0.013138 | 0.034816 | 0.036142 | 0.000499 | 0.000436 | 0.001113 |
| boost_iterator_comp_test.test | RUN | 0.270694 | 0.836013 | 1.016468 | 0.001301 | 0.001313 | 0.001319 |
| allocator_traits_test.test | RUN | 0.153932 | 0.373336 | 0.443611 | 0.001208 | 0.001120 | 0.001169 |
| alloc_full_test.test | RUN | 0.181096 | 0.792162 | 0.710579 | 0.003980 | 0.003856 | 0.004089 |
| alloc_basic_test.test | RUN | 0.151873 | 0.566964 | 0.510605 | 0.001250 | 0.001314 | 0.001330 |
| adaptive_pool_test.test | RUN | 2.434589 | 13.035767 | 9.623033 | 0.008555 | 0.008013 | 0.012271 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.012× | 1.004×, 1.020× | 1.007× |
| clang | 1.068× | 1.068×, 1.067× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.008924s | 0.008428s | 0.009048s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000817s | 0.000808s | 0.000822s | byte equality observed |
| alloc_full_test.test | 8 | 0.002716s | 0.002723s | 0.002876s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000770s | 0.000771s | 0.000767s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000785s | 0.000770s | 0.000771s | byte equality observed |
| common_iterator_test.test | 10 | 0.000367s | 0.000363s | 0.000773s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001153s | 0.000893s | 0.000999s | byte equality observed |
| deque_options_test.test | 10 | 0.000837s | 0.000814s | 0.000800s | byte equality observed |
| deque_test.test | 1 | 0.373876s | 0.371774s | 0.444865s | byte equality observed |
| devector_options_test.test | 10 | 0.000876s | 0.000825s | 0.000824s | byte equality observed |
| devector_test.test | 5 | 0.002882s | 0.002788s | 0.003610s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000710s | 0.000709s | 0.000718s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000708s | 0.000704s | 0.000712s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000719s | 0.000724s | 0.000706s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000710s | 0.000719s | 0.000700s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000700s | 0.000697s | 0.000693s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000705s | 0.000715s | 0.000688s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000703s | 0.000706s | 0.000695s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000701s | 0.000705s | 0.000717s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000699s | 0.000699s | 0.000707s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000702s | 0.000696s | 0.000721s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000700s | 0.000690s | 0.000705s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000709s | 0.000700s | 0.000705s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000712s | 0.000695s | 0.000717s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005651s | 0.005344s | 0.005390s | byte equality observed |
| flat_map_test.test | 4 | 0.006139s | 0.005689s | 0.005501s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005491s | 0.004993s | 0.005336s | byte equality observed |
| flat_set_test.test | 4 | 0.005445s | 0.004818s | 0.005208s | byte equality observed |
| flat_tree_test.test | 10 | 0.000714s | 0.000710s | 0.000743s | byte equality observed |
| global_resource_test.test | 10 | 0.000731s | 0.000749s | 0.000756s | byte equality observed |
| hub_api_test.test | 8 | 0.002535s | 0.002223s | 0.002156s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000727s | 0.000716s | 0.000746s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.052311s | 0.054685s | 0.054723s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000771s | 0.000752s | 0.000787s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000762s | 0.000751s | 0.000755s | byte equality observed |
| hub_sort_test.test | 1 | 0.426678s | 0.439852s | 0.413457s | byte equality observed |
| hub_stability_test.test | 10 | 0.000970s | 0.000977s | 0.001020s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000738s | 0.000735s | 0.000749s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000752s | 0.000766s | 0.000773s | byte equality observed |
| is_constructible_test.test | 10 | 0.000349s | 0.000345s | 0.000719s | byte equality observed |
| list_test.test | 2 | 0.015367s | 0.015459s | 0.016013s | byte equality observed |
| map_test.test | 3 | 0.007570s | 0.007316s | 0.007219s | byte equality observed |
| memory_resource_test.test | 10 | 0.000754s | 0.000733s | 0.000770s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000747s | 0.000769s | 0.000767s | byte equality observed |
| nest_api_test.test | 10 | 0.001622s | 0.001647s | 0.001648s | byte equality observed |
| nest_test.test | 10 | 0.000770s | 0.000787s | 0.000774s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001119s | 0.001132s | 0.001131s | byte equality observed |
| node_allocator_test.test | 3 | 0.006607s | 0.006609s | 0.006652s | byte equality observed |
| node_handle_test.test | 10 | 0.000762s | 0.000754s | 0.000761s | byte equality observed |
| null_iterators_test.test | 10 | 0.000746s | 0.000755s | 0.000747s | byte equality observed |
| pair_test.test | 10 | 0.000749s | 0.000743s | 0.000752s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000736s | 0.000726s | 0.000710s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000727s | 0.000720s | 0.000729s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000732s | 0.000724s | 0.000728s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000726s | 0.000720s | 0.000737s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000728s | 0.000731s | 0.000741s | byte equality observed |
| pmr_list_test.test | 10 | 0.000721s | 0.000716s | 0.000731s | byte equality observed |
| pmr_map_test.test | 10 | 0.000725s | 0.000711s | 0.000726s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000729s | 0.000730s | 0.000715s | byte equality observed |
| pmr_set_test.test | 10 | 0.000734s | 0.000739s | 0.000734s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000730s | 0.000726s | 0.000740s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000731s | 0.000738s | 0.000723s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000738s | 0.000745s | 0.000723s | byte equality observed |
| pmr_string_test.test | 10 | 0.000351s | 0.000350s | 0.000785s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000351s | 0.000356s | 0.000791s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000758s | 0.000754s | 0.000827s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000764s | 0.000755s | 0.000796s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000766s | 0.000750s | 0.000813s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000762s | 0.000751s | 0.000792s | byte equality observed |
| segtor_options_test.test | 10 | 0.000803s | 0.000797s | 0.000790s | byte equality observed |
| segtor_test.test | 1 | 0.458272s | 0.465345s | 0.496629s | byte equality observed |
| set_test.test | 2 | 0.010681s | 0.009494s | 0.010282s | byte equality observed |
| slist_test.test | 2 | 0.016110s | 0.015943s | 0.015973s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000820s | 0.000818s | 0.000822s | byte equality observed |
| small_vector_test.test | 7 | 0.001679s | 0.001572s | 0.002731s | byte equality observed |
| stable_vector_test.test | 1 | 0.027537s | 0.027956s | 0.028446s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000798s | 0.000775s | 0.000790s | byte equality observed |
| static_vector_test.test | 10 | 0.001051s | 0.000975s | 0.001027s | byte equality observed |
| string_options_test.test | 10 | 0.000765s | 0.000788s | 0.000771s | byte equality observed |
| string_test.test | 3 | 0.009162s | 0.008988s | 0.009291s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000731s | 0.000750s | 0.000729s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000760s | 0.000776s | 0.000778s | byte equality observed |
| throw_exception_test.test | 10 | 0.000721s | 0.000728s | 0.000726s | byte equality observed |
| tree_test.test | 10 | 0.000721s | 0.000712s | 0.000718s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000763s | 0.000760s | 0.000774s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000715s | 0.000720s | 0.000717s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000345s | 0.000347s | 0.000696s | byte equality observed |
| vector_options_test.test | 10 | 0.000832s | 0.000845s | 0.000830s | byte equality observed |
| vector_test.test | 5 | 0.002952s | 0.002957s | 0.003930s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
