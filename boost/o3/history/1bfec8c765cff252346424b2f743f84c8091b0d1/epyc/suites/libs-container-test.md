# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.052226 | 27.148521 | 21.501561 | 0.004850 | 0.004961 | 0.005228 |
| vector_options_test.test | RUN | 0.269560 | 1.234241 | 0.847632 | 0.001958 | 0.001974 | 0.001740 |
| uses_allocator_test.test | RUN | 0.048135 | 0.096068 | 0.112233 | 0.000692 | 0.000797 | 0.001614 |
| uses_allocator_construction_test.test | RUN | 0.142381 | 0.367839 | 0.394414 | 0.001582 | 0.001782 | 0.001574 |
| unsynchronized_pool_resource_test.test | RUN | 0.186161 | 1.145683 | 0.520340 | 0.001621 | 0.001746 | 0.001672 |
| tree_test.test | RUN | 0.774457 | 4.058415 | 2.950796 | 0.001459 | 0.001876 | 0.001606 |
| throw_exception_test.test | RUN | 0.103075 | 0.214824 | 0.260190 | 0.001782 | 0.001812 | 0.001619 |
| synchronized_pool_resource_test.test | RUN | 0.198124 | 1.089094 | 0.523219 | 0.001818 | 0.001914 | 0.001708 |
| string_view_compat_test.test | RUN | 0.322189 | 2.216790 | 0.977455 | 0.001425 | 0.001824 | 0.001657 |
| string_test.test | RUN | 1.302170 | 8.447887 | 5.576475 | 0.012888 | 0.011934 | 0.012354 |
| string_options_test.test | RUN | 0.233452 | 1.718709 | 0.889504 | 0.001943 | 0.001976 | 0.001703 |
| static_vector_test.test | RUN | 1.265475 | 7.158702 | 5.835403 | 0.002392 | 0.002546 | 0.002074 |
| static_vector_options_test.test | RUN | 0.190115 | 0.467282 | 0.476453 | 0.002012 | 0.001942 | 0.001870 |
| stable_vector_test.test | RUN | 3.011954 | 14.936360 | 11.238665 | 0.024481 | 0.025332 | 0.025801 |
| small_vector_test.test | RUN | 1.923883 | 10.451887 | 8.044490 | 0.003093 | 0.002893 | 0.004254 |
| small_vector_options_test.test | RUN | 0.306191 | 1.222343 | 1.047207 | 0.002100 | 0.001934 | 0.001772 |
| slist_test.test | RUN | 1.869507 | 9.367725 | 6.994773 | 0.019809 | 0.020913 | 0.018292 |
| set_test.test | RUN | 2.925211 | 17.583638 | 12.452445 | 0.013108 | 0.010909 | 0.012343 |
| segtor_test.test | RUN | 3.537101 | 18.725334 | 14.164320 | 0.415256 | 0.441946 | 0.394004 |
| segtor_options_test.test | RUN | 0.215546 | 0.547305 | 0.584490 | 0.001990 | 0.001941 | 0.001700 |
| scoped_allocator_usage_test.test | RUN | 0.702046 | 2.890698 | 2.285134 | 0.001647 | 0.001850 | 0.001503 |
| scoped_allocator_adaptor_test.test | RUN | 0.320703 | 0.759558 | 0.944084 | 0.001800 | 0.001645 | 0.001523 |
| resource_adaptor_test.test | RUN | 0.177091 | 0.473203 | 0.414267 | 0.001698 | 0.001679 | 0.001600 |
| polymorphic_allocator_test.test | RUN | 0.143905 | 0.410428 | 0.354784 | 0.001824 | 0.001658 | 0.001541 |
| pmr_vector_test.test | RUN | 0.080660 | 0.150893 | 0.170230 | 0.000884 | 0.000825 | 0.001555 |
| pmr_string_test.test | RUN | 0.161035 | 0.292070 | 0.329643 | 0.000822 | 0.000743 | 0.001610 |
| pmr_stable_vector_test.test | RUN | 0.170664 | 0.492039 | 0.502106 | 0.003565 | 0.002041 | 0.001360 |
| pmr_small_vector_test.test | RUN | 0.096380 | 0.203052 | 0.244207 | 0.001600 | 0.001777 | 0.001324 |
| pmr_slist_test.test | RUN | 0.126396 | 0.680089 | 0.501334 | 0.001451 | 0.001718 | 0.001696 |
| pmr_set_test.test | RUN | 0.145222 | 0.364994 | 0.370199 | 0.001496 | 0.001520 | 0.001382 |
| pmr_nest_test.test | RUN | 0.112883 | 0.226500 | 0.298193 | 0.001598 | 0.001888 | 0.001492 |
| pmr_map_test.test | RUN | 0.149873 | 0.343267 | 0.365480 | 0.001690 | 0.001848 | 0.001623 |
| pmr_list_test.test | RUN | 0.100703 | 0.215001 | 0.238977 | 0.001464 | 0.001826 | 0.001674 |
| pmr_hub_test.test | RUN | 0.138219 | 0.294493 | 0.314874 | 0.001618 | 0.001761 | 0.001581 |
| pmr_flat_set_test.test | RUN | 0.103014 | 0.234507 | 0.277157 | 0.001523 | 0.001709 | 0.001638 |
| pmr_flat_map_test.test | RUN | 0.122828 | 0.263910 | 0.299318 | 0.001466 | 0.001492 | 0.001626 |
| pmr_devector_test.test | RUN | 0.084681 | 0.223412 | 0.254414 | 0.001441 | 0.001702 | 0.001727 |
| pmr_deque_test.test | RUN | 0.085466 | 0.185073 | 0.249395 | 0.001894 | 0.001753 | 0.001564 |
| pair_test.test | RUN | 0.226056 | 0.470453 | 0.545173 | 0.001708 | 0.001827 | 0.001866 |
| null_iterators_test.test | RUN | 0.341765 | 0.880362 | 0.930297 | 0.001662 | 0.001748 | 0.001650 |
| node_handle_test.test | RUN | 0.148429 | 1.070127 | 0.381404 | 0.003066 | 0.001833 | 0.001773 |
| node_allocator_test.test | RUN | 2.166726 | 11.336549 | 8.785065 | 0.008766 | 0.008299 | 0.008269 |
| new_delete_resource_test.test | RUN | 0.219950 | 0.663963 | 0.507127 | 0.002450 | 0.002388 | 0.002220 |
| nest_test.test | RUN | 0.454378 | 3.064247 | 1.847041 | 0.001845 | 0.001898 | 0.001762 |
| nest_api_test.test | RUN | 0.795094 | 5.666849 | 3.647338 | 0.002521 | 0.002618 | 0.002496 |
| monotonic_buffer_resource_test.test | RUN | 0.194070 | 1.088671 | 0.515372 | 0.001689 | 0.001623 | 0.001612 |
| memory_resource_test.test | RUN | 0.116232 | 0.306274 | 0.300293 | 0.002016 | 0.001674 | 0.001562 |
| map_test.test | RUN | 3.742736 | 19.496603 | 18.144463 | 0.009898 | 0.009942 | 0.008451 |
| list_test.test | RUN | 1.922512 | 9.858690 | 7.659112 | 0.019918 | 0.019059 | 0.019600 |
| is_constructible_test.test | RUN | 0.067914 | 0.120581 | 0.164894 | 0.000812 | 0.000754 | 0.001652 |
| insert_vs_emplace_test.test | RUN | 0.215046 | 0.756996 | 1.011388 | 0.001912 | 0.001701 | 0.001720 |
| hub_uses_allocator_test.test | RUN | 0.257005 | 0.603367 | 0.665292 | 0.001905 | 0.001842 | 0.001586 |
| hub_stability_test.test | RUN | 0.526985 | 3.178789 | 2.566407 | 0.002226 | 0.002094 | 0.001930 |
| hub_sort_test.test | RUN | 0.332427 | 1.438408 | 1.217100 | 0.483347 | 0.471493 | 0.446722 |
| hub_pocxx_test.test | RUN | 0.292197 | 1.586561 | 0.881679 | 0.001759 | 0.001912 | 0.001637 |
| hub_new_extended_alignment_test.test | RUN | 0.170417 | 0.510243 | 0.461191 | 0.001788 | 0.001862 | 0.001381 |
| hub_exception_safety_test.test | RUN | 0.558350 | 3.912204 | 2.507333 | 0.070836 | 0.075210 | 0.073733 |
| hub_empty_sort_test.test | RUN | 0.190864 | 0.474995 | 0.548942 | 0.001867 | 0.001896 | 0.001586 |
| hub_api_test.test | RUN | 1.911373 | 16.570356 | 8.047856 | 0.003715 | 0.003381 | 0.002995 |
| global_resource_test.test | RUN | 0.107981 | 0.308388 | 0.290810 | 0.001728 | 0.001768 | 0.001838 |
| flat_tree_test.test | RUN | 3.559342 | 24.259639 | 15.357869 | 0.001798 | 0.001776 | 0.001513 |
| flat_set_test.test | RUN | 4.440150 | 29.986862 | 20.235137 | 0.007710 | 0.006265 | 0.006438 |
| flat_set_adaptor_test.test | RUN | 3.227304 | 26.681978 | 15.545698 | 0.007542 | 0.006640 | 0.006744 |
| flat_map_test.test | RUN | 7.049826 | 45.462749 | 32.812981 | 0.008232 | 0.007817 | 0.007506 |
| flat_map_adaptor_test.test | RUN | 4.425175 | 32.990736 | 22.926203 | 0.007883 | 0.007121 | 0.007092 |
| explicit_inst_vector_test.test | RUN | 0.739987 | 4.611789 | 3.505213 | 0.001807 | 0.001755 | 0.001681 |
| explicit_inst_string_test.test | RUN | 0.984078 | 8.086489 | 4.879647 | 0.002119 | 0.001629 | 0.001614 |
| explicit_inst_static_vector_test.test | RUN | 0.097529 | 0.320684 | 0.323761 | 0.001776 | 0.001704 | 0.001656 |
| explicit_inst_stable_vector_test.test | RUN | 0.609201 | 2.897581 | 2.219720 | 0.001847 | 0.001777 | 0.001549 |
| explicit_inst_small_vector_test.test | RUN | 0.473565 | 2.667660 | 1.966728 | 0.001865 | 0.001833 | 0.001551 |
| explicit_inst_slist_test.test | RUN | 0.378742 | 2.384219 | 1.527121 | 0.001818 | 0.001636 | 0.001587 |
| explicit_inst_set_test.test | RUN | 0.554084 | 2.737309 | 1.802171 | 0.001894 | 0.001743 | 0.001583 |
| explicit_inst_map_test.test | RUN | 0.610169 | 2.927212 | 1.982604 | 0.001612 | 0.001870 | 0.001564 |
| explicit_inst_list_test.test | RUN | 0.133456 | 0.665376 | 0.487114 | 0.001782 | 0.001776 | 0.001568 |
| explicit_inst_flat_set_test.test | RUN | 2.859920 | 19.924195 | 12.188682 | 0.001717 | 0.001837 | 0.001597 |
| explicit_inst_flat_map_test.test | RUN | 3.138020 | 20.850511 | 13.644933 | 0.001558 | 0.001838 | 0.001308 |
| explicit_inst_devector_test.test | RUN | 0.387827 | 2.486737 | 1.637239 | 0.001495 | 0.001724 | 0.001619 |
| explicit_inst_deque_test.test | RUN | 0.416741 | 2.708454 | 1.803562 | 0.001819 | 0.001877 | 0.001676 |
| devector_test.test | RUN | 5.639681 | 33.901440 | 23.499174 | 0.003409 | 0.003250 | 0.003821 |
| devector_options_test.test | RUN | 0.255830 | 1.447246 | 0.945929 | 0.002086 | 0.001910 | 0.001930 |
| deque_test.test | RUN | 3.560406 | 16.890772 | 14.535994 | 0.291583 | 0.303925 | 0.323853 |
| deque_options_test.test | RUN | 0.212045 | 0.587301 | 0.645063 | 0.001600 | 0.001919 | 0.001684 |
| copy_move_algo_test.test | RUN | 0.190982 | 0.639151 | 0.595031 | 0.001892 | 0.001925 | 0.001896 |
| common_iterator_test.test | RUN | 0.016623 | 0.039963 | 0.036680 | 0.000737 | 0.000798 | 0.001430 |
| boost_iterator_comp_test.test | RUN | 0.269738 | 0.811716 | 0.849896 | 0.001854 | 0.001725 | 0.001688 |
| allocator_traits_test.test | RUN | 0.166561 | 0.336835 | 0.407320 | 0.001735 | 0.001735 | 0.001610 |
| alloc_full_test.test | RUN | 0.182044 | 0.737814 | 0.610764 | 0.004092 | 0.003478 | 0.003965 |
| alloc_basic_test.test | RUN | 0.155568 | 0.536860 | 0.454285 | 0.001888 | 0.001650 | 0.001709 |
| adaptive_pool_test.test | RUN | 2.057641 | 11.403553 | 5.907754 | 0.007564 | 0.007368 | 0.007425 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.005×† | 0.962×, 1.048× | 0.971× |
| clang | 1.003× | 1.008×, 0.998× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.008185s | 0.007233s | 0.008365s | byte equality observed |
| alloc_basic_test.test | 10 | 0.001022s | 0.000962s | 0.001063s | byte equality observed |
| alloc_full_test.test | 8 | 0.002749s | 0.002634s | 0.002942s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000970s | 0.000916s | 0.000990s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000980s | 0.000927s | 0.000984s | byte equality observed |
| common_iterator_test.test | 10 | 0.000452s | 0.000434s | 0.000973s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001157s | 0.001024s | 0.001075s | byte equality observed |
| deque_options_test.test | 10 | 0.001025s | 0.000956s | 0.001020s | byte equality observed |
| deque_test.test | 1 | 0.307708s | 0.334269s | 0.351065s | byte equality observed |
| devector_options_test.test | 10 | 0.001133s | 0.001019s | 0.001097s | byte equality observed |
| devector_test.test | 6 | 0.002915s | 0.002752s | 0.003964s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000952s | 0.000892s | 0.001044s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000917s | 0.000877s | 0.000927s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000928s | 0.000880s | 0.000961s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000922s | 0.000885s | 0.000954s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000933s | 0.000875s | 0.000920s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000922s | 0.000902s | 0.000925s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000928s | 0.000904s | 0.000942s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000924s | 0.000910s | 0.000923s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000925s | 0.000892s | 0.000957s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000927s | 0.000886s | 0.000963s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000906s | 0.000866s | 0.000942s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000946s | 0.000874s | 0.000942s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000923s | 0.000900s | 0.000951s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005378s | 0.004640s | 0.005314s | byte equality observed |
| flat_map_test.test | 4 | 0.005745s | 0.004975s | 0.005517s | byte equality observed |
| flat_set_adaptor_test.test | 5 | 0.005119s | 0.004306s | 0.005084s | byte equality observed |
| flat_set_test.test | 5 | 0.005218s | 0.004180s | 0.005158s | byte equality observed |
| flat_tree_test.test | 10 | 0.001003s | 0.000896s | 0.001083s | byte equality observed |
| global_resource_test.test | 10 | 0.000988s | 0.000925s | 0.001010s | byte equality observed |
| hub_api_test.test | 9 | 0.002487s | 0.001980s | 0.002194s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000980s | 0.000885s | 0.001001s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.062949s | 0.057756s | 0.060587s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000963s | 0.000889s | 0.000980s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.001038s | 0.000904s | 0.001093s | byte equality observed |
| hub_sort_test.test | 1 | 0.445470s | 0.419458s | 0.421382s | byte equality observed |
| hub_stability_test.test | 10 | 0.001314s | 0.001202s | 0.001369s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000938s | 0.000922s | 0.001019s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000983s | 0.000929s | 0.001098s | byte equality observed |
| is_constructible_test.test | 10 | 0.000449s | 0.000432s | 0.000984s | byte equality observed |
| list_test.test | 2 | 0.013594s | 0.013460s | 0.013986s | byte equality observed |
| map_test.test | 3 | 0.006667s | 0.006249s | 0.007149s | byte equality observed |
| memory_resource_test.test | 10 | 0.001023s | 0.000917s | 0.001156s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000997s | 0.000934s | 0.001025s | byte equality observed |
| nest_api_test.test | 10 | 0.001616s | 0.001477s | 0.001682s | byte equality observed |
| nest_test.test | 10 | 0.001027s | 0.000971s | 0.001097s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001446s | 0.001324s | 0.001566s | byte equality observed |
| node_allocator_test.test | 4 | 0.006373s | 0.005808s | 0.006753s | byte equality observed |
| node_handle_test.test | 10 | 0.001094s | 0.000933s | 0.001150s | byte equality observed |
| null_iterators_test.test | 10 | 0.001005s | 0.000920s | 0.001035s | byte equality observed |
| pair_test.test | 10 | 0.000992s | 0.000909s | 0.001043s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000983s | 0.000881s | 0.000995s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000959s | 0.000886s | 0.000968s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000957s | 0.000873s | 0.000988s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000947s | 0.000880s | 0.000980s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000954s | 0.000907s | 0.000991s | byte equality observed |
| pmr_list_test.test | 10 | 0.000970s | 0.000888s | 0.001054s | byte equality observed |
| pmr_map_test.test | 10 | 0.000981s | 0.000875s | 0.000968s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000980s | 0.000902s | 0.001004s | byte equality observed |
| pmr_set_test.test | 10 | 0.000967s | 0.000887s | 0.000980s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000945s | 0.000911s | 0.000971s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000956s | 0.000894s | 0.000964s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000975s | 0.000892s | 0.000987s | byte equality observed |
| pmr_string_test.test | 10 | 0.000461s | 0.000431s | 0.000985s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000448s | 0.000416s | 0.000962s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000985s | 0.000943s | 0.000997s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000986s | 0.000935s | 0.001026s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.001000s | 0.000929s | 0.001012s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000970s | 0.000956s | 0.001001s | byte equality observed |
| segtor_options_test.test | 10 | 0.001033s | 0.000959s | 0.001054s | byte equality observed |
| segtor_test.test | 1 | 0.275931s | 0.277049s | 0.277585s | byte equality observed |
| set_test.test | 3 | 0.009395s | 0.007647s | 0.009306s | byte equality observed |
| slist_test.test | 2 | 0.014030s | 0.013083s | 0.014215s | byte equality observed |
| small_vector_options_test.test | 10 | 0.001184s | 0.001014s | 0.001252s | byte equality observed |
| small_vector_test.test | 7 | 0.001825s | 0.001640s | 0.003106s | byte equality observed |
| stable_vector_test.test | 1 | 0.021624s | 0.021283s | 0.022774s | byte equality observed |
| static_vector_options_test.test | 10 | 0.001142s | 0.000934s | 0.001240s | byte equality observed |
| static_vector_test.test | 10 | 0.001257s | 0.001117s | 0.001378s | byte equality observed |
| string_options_test.test | 10 | 0.000998s | 0.000939s | 0.001033s | byte equality observed |
| string_test.test | 3 | 0.008483s | 0.008481s | 0.009118s | byte equality observed |
| string_view_compat_test.test | 10 | 0.001034s | 0.000910s | 0.001082s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000998s | 0.000928s | 0.001063s | byte equality observed |
| throw_exception_test.test | 10 | 0.000961s | 0.000868s | 0.000947s | byte equality observed |
| tree_test.test | 10 | 0.000997s | 0.000866s | 0.000945s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.001047s | 0.000937s | 0.001058s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000985s | 0.000908s | 0.000969s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000461s | 0.000423s | 0.000977s | byte equality observed |
| vector_options_test.test | 10 | 0.001119s | 0.001029s | 0.001108s | byte equality observed |
| vector_test.test | 5 | 0.003167s | 0.003018s | 0.004163s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
