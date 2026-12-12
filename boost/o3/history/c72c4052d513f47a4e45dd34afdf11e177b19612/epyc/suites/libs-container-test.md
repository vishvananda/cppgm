# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 7.995899 | 41.540425 | 39.143080 | 0.006969 | 0.006219 | 0.009510 |
| vector_options_test.test | RUN | 0.406811 | 1.985780 | 1.886004 | 0.002248 | 0.002210 | 0.002485 |
| uses_allocator_test.test | RUN | 0.077128 | 0.169034 | 0.240897 | 0.000838 | 0.000879 | 0.002104 |
| uses_allocator_construction_test.test | RUN | 0.235543 | 0.616365 | 0.781192 | 0.001920 | 0.002037 | 0.002134 |
| unsynchronized_pool_resource_test.test | RUN | 0.290017 | 1.815685 | 1.089903 | 0.002031 | 0.002125 | 0.002209 |
| tree_test.test | RUN | 1.205738 | 6.251459 | 5.850225 | 0.002032 | 0.002131 | 0.001640 |
| throw_exception_test.test | RUN | 0.179820 | 0.349146 | 0.603943 | 0.001696 | 0.002046 | 0.002124 |
| synchronized_pool_resource_test.test | RUN | 0.295282 | 1.839285 | 1.161454 | 0.002101 | 0.002292 | 0.002131 |
| string_view_compat_test.test | RUN | 0.487672 | 3.628684 | 2.157551 | 0.001624 | 0.002033 | 0.002144 |
| string_test.test | RUN | 2.015578 | 13.424286 | 10.835827 | 0.023770 | 0.021656 | 0.022535 |
| string_options_test.test | RUN | 0.413007 | 2.905987 | 1.813698 | 0.002114 | 0.002096 | 0.001861 |
| static_vector_test.test | RUN | 2.039393 | 10.976254 | 10.860299 | 0.002817 | 0.002694 | 0.002742 |
| static_vector_options_test.test | RUN | 0.281413 | 0.764955 | 1.096097 | 0.002076 | 0.001901 | 0.002338 |
| stable_vector_test.test | RUN | 4.444096 | 22.514636 | 20.315519 | 0.036359 | 0.037047 | 0.038731 |
| small_vector_test.test | RUN | 3.015612 | 15.840719 | 14.503553 | 0.004374 | 0.004006 | 0.006664 |
| small_vector_options_test.test | RUN | 0.487973 | 1.986285 | 2.067530 | 0.002108 | 0.002282 | 0.002092 |
| slist_test.test | RUN | 2.826265 | 14.228936 | 13.269456 | 0.033826 | 0.033864 | 0.033861 |
| set_test.test | RUN | 4.361396 | 26.595113 | 22.678232 | 0.019971 | 0.017334 | 0.019691 |
| segtor_test.test | RUN | 5.327071 | 28.674937 | 25.802070 | 0.865264 | 0.914231 | 0.905711 |
| segtor_options_test.test | RUN | 0.329704 | 0.881031 | 1.214566 | 0.002077 | 0.002227 | 0.002042 |
| scoped_allocator_usage_test.test | RUN | 1.039793 | 4.338954 | 4.607028 | 0.001935 | 0.001976 | 0.001967 |
| scoped_allocator_adaptor_test.test | RUN | 0.490085 | 1.239362 | 2.180186 | 0.001891 | 0.002068 | 0.001977 |
| resource_adaptor_test.test | RUN | 0.257110 | 0.782449 | 0.967749 | 0.001902 | 0.001968 | 0.001861 |
| polymorphic_allocator_test.test | RUN | 0.217949 | 0.638686 | 0.738103 | 0.001863 | 0.001992 | 0.002028 |
| pmr_vector_test.test | RUN | 0.126868 | 0.251162 | 0.409030 | 0.000698 | 0.000840 | 0.001930 |
| pmr_string_test.test | RUN | 0.250095 | 0.528119 | 0.838321 | 0.000845 | 0.000805 | 0.001882 |
| pmr_stable_vector_test.test | RUN | 0.263748 | 0.800846 | 1.063765 | 0.001893 | 0.001790 | 0.001907 |
| pmr_small_vector_test.test | RUN | 0.153616 | 0.331588 | 0.516999 | 0.001924 | 0.001844 | 0.001777 |
| pmr_slist_test.test | RUN | 0.208392 | 1.022413 | 0.944897 | 0.001894 | 0.002002 | 0.001772 |
| pmr_set_test.test | RUN | 0.231305 | 0.576513 | 0.846101 | 0.001859 | 0.001936 | 0.001958 |
| pmr_nest_test.test | RUN | 0.176875 | 0.377072 | 0.514105 | 0.001666 | 0.002026 | 0.001944 |
| pmr_map_test.test | RUN | 0.246992 | 0.557814 | 0.868689 | 0.001865 | 0.001981 | 0.001990 |
| pmr_list_test.test | RUN | 0.163714 | 0.353002 | 0.585231 | 0.001978 | 0.001841 | 0.001948 |
| pmr_hub_test.test | RUN | 0.220406 | 0.484671 | 0.646500 | 0.001860 | 0.001852 | 0.001941 |
| pmr_flat_set_test.test | RUN | 0.180873 | 0.388263 | 0.648010 | 0.001869 | 0.001589 | 0.002036 |
| pmr_flat_map_test.test | RUN | 0.207127 | 0.445085 | 0.628429 | 0.001755 | 0.001676 | 0.001826 |
| pmr_devector_test.test | RUN | 0.138257 | 0.379332 | 0.547487 | 0.001747 | 0.001868 | 0.001792 |
| pmr_deque_test.test | RUN | 0.135228 | 0.312799 | 0.460552 | 0.001851 | 0.001981 | 0.002021 |
| pair_test.test | RUN | 0.350296 | 0.747613 | 1.233445 | 0.001876 | 0.002092 | 0.001782 |
| null_iterators_test.test | RUN | 0.470572 | 1.445694 | 2.028077 | 0.001977 | 0.001914 | 0.001868 |
| node_handle_test.test | RUN | 0.237205 | 1.826282 | 0.824632 | 0.001729 | 0.002066 | 0.001608 |
| node_allocator_test.test | RUN | 3.325469 | 17.579560 | 16.174627 | 0.013217 | 0.013229 | 0.013871 |
| new_delete_resource_test.test | RUN | 0.297177 | 1.139131 | 1.130519 | 0.002884 | 0.003023 | 0.002946 |
| nest_test.test | RUN | 0.736527 | 4.850773 | 3.417151 | 0.002094 | 0.001920 | 0.001849 |
| nest_api_test.test | RUN | 1.183718 | 9.329042 | 6.999808 | 0.003054 | 0.003280 | 0.003157 |
| monotonic_buffer_resource_test.test | RUN | 0.297156 | 1.944208 | 0.874495 | 0.001911 | 0.001890 | 0.002160 |
| memory_resource_test.test | RUN | 0.179492 | 0.532641 | 0.614124 | 0.001843 | 0.001794 | 0.002125 |
| map_test.test | RUN | 5.863226 | 29.883137 | 34.014943 | 0.014371 | 0.014325 | 0.014039 |
| list_test.test | RUN | 2.960421 | 15.411699 | 14.059573 | 0.032243 | 0.033649 | 0.035074 |
| is_constructible_test.test | RUN | 0.117740 | 0.213814 | 0.382602 | 0.000968 | 0.000826 | 0.001918 |
| insert_vs_emplace_test.test | RUN | 0.352268 | 1.323605 | 2.015179 | 0.002057 | 0.002011 | 0.001770 |
| hub_uses_allocator_test.test | RUN | 0.380745 | 1.101555 | 1.428451 | 0.001944 | 0.002124 | 0.002073 |
| hub_stability_test.test | RUN | 0.763169 | 4.962171 | 4.891512 | 0.002192 | 0.002383 | 0.002458 |
| hub_sort_test.test | RUN | 0.494162 | 2.328281 | 2.377509 | 0.627638 | 0.635662 | 0.623937 |
| hub_pocxx_test.test | RUN | 0.468661 | 2.678602 | 1.635389 | 0.001982 | 0.001930 | 0.002179 |
| hub_new_extended_alignment_test.test | RUN | 0.252689 | 0.826503 | 0.980207 | 0.001875 | 0.001856 | 0.001927 |
| hub_exception_safety_test.test | RUN | 0.890254 | 6.413151 | 4.862151 | 0.106109 | 0.111550 | 0.109558 |
| hub_empty_sort_test.test | RUN | 0.308972 | 0.785444 | 1.195562 | 0.001925 | 0.002014 | 0.002003 |
| hub_api_test.test | RUN | 2.811122 | 25.676770 | 15.094278 | 0.004897 | 0.004492 | 0.004335 |
| global_resource_test.test | RUN | 0.168182 | 0.525929 | 0.627627 | 0.001898 | 0.001965 | 0.002024 |
| flat_tree_test.test | RUN | 5.309750 | 38.379768 | 27.803822 | 0.001880 | 0.001986 | 0.002004 |
| flat_set_test.test | RUN | 6.707262 | 49.423603 | 36.292747 | 0.010575 | 0.009252 | 0.010473 |
| flat_set_adaptor_test.test | RUN | 4.982375 | 42.626378 | 28.392772 | 0.010784 | 0.010217 | 0.010561 |
| flat_map_test.test | RUN | 10.669686 | 72.191946 | 59.931915 | 0.011840 | 0.011419 | 0.010892 |
| flat_map_adaptor_test.test | RUN | 6.683685 | 52.883532 | 41.981672 | 0.010208 | 0.010700 | 0.010733 |
| explicit_inst_vector_test.test | RUN | 1.122508 | 7.169437 | 6.288044 | 0.001948 | 0.002009 | 0.002001 |
| explicit_inst_string_test.test | RUN | 1.472286 | 12.806523 | 8.685530 | 0.001899 | 0.002062 | 0.001878 |
| explicit_inst_static_vector_test.test | RUN | 0.151483 | 0.492823 | 0.674784 | 0.001986 | 0.001904 | 0.001981 |
| explicit_inst_stable_vector_test.test | RUN | 0.885473 | 4.594888 | 4.208945 | 0.001864 | 0.002048 | 0.002066 |
| explicit_inst_small_vector_test.test | RUN | 0.755293 | 4.177409 | 3.897771 | 0.001651 | 0.001958 | 0.002037 |
| explicit_inst_slist_test.test | RUN | 0.584007 | 3.753757 | 3.093853 | 0.001886 | 0.001983 | 0.001677 |
| explicit_inst_set_test.test | RUN | 0.800233 | 4.352462 | 3.681112 | 0.001941 | 0.002060 | 0.001978 |
| explicit_inst_map_test.test | RUN | 0.881883 | 4.708436 | 3.930568 | 0.001756 | 0.002006 | 0.001952 |
| explicit_inst_list_test.test | RUN | 0.211464 | 1.094910 | 0.959726 | 0.001920 | 0.001892 | 0.001898 |
| explicit_inst_flat_set_test.test | RUN | 4.447370 | 32.981097 | 21.858137 | 0.002032 | 0.002156 | 0.001889 |
| explicit_inst_flat_map_test.test | RUN | 4.878317 | 33.768116 | 24.120779 | 0.001926 | 0.002022 | 0.001573 |
| explicit_inst_devector_test.test | RUN | 0.623328 | 4.195149 | 3.253439 | 0.001901 | 0.002293 | 0.001983 |
| explicit_inst_deque_test.test | RUN | 0.647948 | 4.639415 | 3.394710 | 0.001942 | 0.001972 | 0.001881 |
| devector_test.test | RUN | 8.547761 | 52.407745 | 42.711287 | 0.004088 | 0.004128 | 0.005083 |
| devector_options_test.test | RUN | 0.410840 | 2.650992 | 1.805878 | 0.002448 | 0.002079 | 0.002137 |
| deque_test.test | RUN | 5.916893 | 31.000438 | 22.747480 | 0.421776 | 0.444926 | 0.552236 |
| deque_options_test.test | RUN | 0.328368 | 0.985731 | 1.291881 | 0.001971 | 0.002200 | 0.001953 |
| copy_move_algo_test.test | RUN | 0.305424 | 1.148068 | 1.174628 | 0.002262 | 0.002179 | 0.001898 |
| common_iterator_test.test | RUN | 0.024620 | 0.053826 | 0.059327 | 0.000849 | 0.001038 | 0.002048 |
| boost_iterator_comp_test.test | RUN | 0.444388 | 1.345694 | 1.819885 | 0.001876 | 0.002012 | 0.002024 |
| allocator_traits_test.test | RUN | 0.268898 | 0.628960 | 0.959391 | 0.001956 | 0.001808 | 0.001967 |
| alloc_full_test.test | RUN | 0.285030 | 1.203460 | 1.277471 | 0.006100 | 0.005732 | 0.006661 |
| alloc_basic_test.test | RUN | 0.245349 | 0.898895 | 0.963378 | 0.001958 | 0.001946 | 0.002046 |
| adaptive_pool_test.test | RUN | 2.354096 | 12.810217 | 15.936093 | 0.015952 | 0.011638 | 0.012363 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 1.005×, 0.982× | 1.002× |
| clang | 1.059× | 1.061×, 1.056× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 2 | 0.012934s | 0.012171s | 0.013197s | byte equality observed |
| alloc_basic_test.test | 10 | 0.001215s | 0.001210s | 0.001220s | byte equality observed |
| alloc_full_test.test | 6 | 0.003752s | 0.003792s | 0.003958s | byte equality observed |
| allocator_traits_test.test | 10 | 0.001136s | 0.001141s | 0.001147s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.001199s | 0.001208s | 0.001178s | byte equality observed |
| common_iterator_test.test | 10 | 0.000576s | 0.000580s | 0.001147s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001404s | 0.001329s | 0.001340s | byte equality observed |
| deque_options_test.test | 10 | 0.001248s | 0.001239s | 0.001220s | byte equality observed |
| deque_test.test | 1 | 0.472618s | 0.484826s | 0.595024s | byte equality observed |
| devector_options_test.test | 10 | 0.001374s | 0.001290s | 0.001241s | byte equality observed |
| devector_test.test | 4 | 0.003606s | 0.003561s | 0.004790s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.001104s | 0.001112s | 0.001071s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.001079s | 0.001109s | 0.001073s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.001096s | 0.001119s | 0.001100s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.001093s | 0.001102s | 0.001091s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.001096s | 0.001087s | 0.001077s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.001094s | 0.001116s | 0.001069s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.001107s | 0.001106s | 0.001080s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.001100s | 0.001111s | 0.001072s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.001125s | 0.001122s | 0.001069s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.001097s | 0.001114s | 0.001077s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.001085s | 0.001082s | 0.001082s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.001107s | 0.001105s | 0.001083s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.001093s | 0.001114s | 0.001076s | byte equality observed |
| flat_map_adaptor_test.test | 3 | 0.007038s | 0.006860s | 0.006766s | byte equality observed |
| flat_map_test.test | 2 | 0.007648s | 0.007330s | 0.007012s | byte equality observed |
| flat_set_adaptor_test.test | 3 | 0.007128s | 0.006530s | 0.006998s | byte equality observed |
| flat_set_test.test | 3 | 0.007048s | 0.006222s | 0.006941s | byte equality observed |
| flat_tree_test.test | 10 | 0.001123s | 0.001112s | 0.001120s | byte equality observed |
| global_resource_test.test | 10 | 0.001138s | 0.001149s | 0.001121s | byte equality observed |
| hub_api_test.test | 6 | 0.003244s | 0.002686s | 0.002625s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.001116s | 0.001100s | 0.001144s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.072968s | 0.079039s | 0.073031s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.001147s | 0.001183s | 0.001186s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.001168s | 0.001152s | 0.001132s | byte equality observed |
| hub_sort_test.test | 1 | 0.514426s | 0.517502s | 0.490410s | byte equality observed |
| hub_stability_test.test | 10 | 0.001391s | 0.001401s | 0.001425s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.001118s | 0.001100s | 0.001116s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.001162s | 0.001148s | 0.001140s | byte equality observed |
| is_constructible_test.test | 10 | 0.000543s | 0.000530s | 0.001101s | byte equality observed |
| list_test.test | 1 | 0.021361s | 0.020955s | 0.021148s | byte equality observed |
| map_test.test | 2 | 0.009457s | 0.009576s | 0.009147s | byte equality observed |
| memory_resource_test.test | 10 | 0.001158s | 0.001119s | 0.001127s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.001156s | 0.001119s | 0.001133s | byte equality observed |
| nest_api_test.test | 8 | 0.001955s | 0.001911s | 0.001947s | byte equality observed |
| nest_test.test | 10 | 0.001153s | 0.001138s | 0.001150s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001694s | 0.001649s | 0.001690s | byte equality observed |
| node_allocator_test.test | 3 | 0.008648s | 0.008716s | 0.008698s | byte equality observed |
| node_handle_test.test | 10 | 0.001135s | 0.001138s | 0.001121s | byte equality observed |
| null_iterators_test.test | 10 | 0.001143s | 0.001087s | 0.001103s | byte equality observed |
| pair_test.test | 10 | 0.001140s | 0.001092s | 0.001117s | byte equality observed |
| pmr_deque_test.test | 10 | 0.001112s | 0.001115s | 0.001110s | byte equality observed |
| pmr_devector_test.test | 10 | 0.001104s | 0.001105s | 0.001102s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.001110s | 0.001109s | 0.001110s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.001119s | 0.001096s | 0.001117s | byte equality observed |
| pmr_hub_test.test | 10 | 0.001097s | 0.001119s | 0.001102s | byte equality observed |
| pmr_list_test.test | 10 | 0.001093s | 0.001110s | 0.001116s | byte equality observed |
| pmr_map_test.test | 10 | 0.001116s | 0.001098s | 0.001198s | byte equality observed |
| pmr_nest_test.test | 10 | 0.001104s | 0.001093s | 0.001144s | byte equality observed |
| pmr_set_test.test | 10 | 0.001101s | 0.001099s | 0.001195s | byte equality observed |
| pmr_slist_test.test | 10 | 0.001110s | 0.001134s | 0.001189s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.001093s | 0.001117s | 0.001177s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.001112s | 0.001123s | 0.001222s | byte equality observed |
| pmr_string_test.test | 10 | 0.000557s | 0.000548s | 0.001169s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000553s | 0.000544s | 0.001157s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.001177s | 0.001190s | 0.001166s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.001145s | 0.001152s | 0.001207s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.001165s | 0.001153s | 0.001218s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.001230s | 0.001239s | 0.001167s | byte equality observed |
| segtor_options_test.test | 10 | 0.001225s | 0.001208s | 0.001160s | byte equality observed |
| segtor_test.test | 1 | 0.456415s | 0.452758s | 0.444914s | byte equality observed |
| set_test.test | 2 | 0.013354s | 0.011980s | 0.013228s | byte equality observed |
| slist_test.test | 1 | 0.020327s | 0.020162s | 0.020143s | byte equality observed |
| small_vector_options_test.test | 10 | 0.001259s | 0.001215s | 0.001214s | byte equality observed |
| small_vector_test.test | 5 | 0.002352s | 0.002258s | 0.004055s | byte equality observed |
| stable_vector_test.test | 1 | 0.029179s | 0.029513s | 0.030557s | byte equality observed |
| static_vector_options_test.test | 10 | 0.001220s | 0.001213s | 0.001192s | byte equality observed |
| static_vector_test.test | 10 | 0.001525s | 0.001449s | 0.001517s | byte equality observed |
| string_options_test.test | 10 | 0.001167s | 0.001167s | 0.001169s | byte equality observed |
| string_test.test | 2 | 0.014934s | 0.015484s | 0.014774s | byte equality observed |
| string_view_compat_test.test | 10 | 0.001122s | 0.001160s | 0.001115s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.001171s | 0.001174s | 0.001164s | byte equality observed |
| throw_exception_test.test | 10 | 0.001101s | 0.001093s | 0.001099s | byte equality observed |
| tree_test.test | 10 | 0.001102s | 0.001092s | 0.001097s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.001193s | 0.001162s | 0.001180s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.001104s | 0.001094s | 0.001112s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000543s | 0.000540s | 0.001087s | byte equality observed |
| vector_options_test.test | 10 | 0.001276s | 0.001309s | 0.001256s | byte equality observed |
| vector_test.test | 4 | 0.003882s | 0.003819s | 0.005467s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
