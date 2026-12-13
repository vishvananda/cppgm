# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.784861 | 29.770595 | 24.033749 | 0.004443 | 0.004218 | 0.005893 |
| vector_options_test.test | RUN | 0.254894 | 1.251349 | 0.972417 | 0.001280 | 0.001486 | 0.001280 |
| uses_allocator_test.test | RUN | 0.039491 | 0.097481 | 0.118430 | 0.000486 | 0.000505 | 0.001068 |
| uses_allocator_construction_test.test | RUN | 0.127725 | 0.380179 | 0.436195 | 0.001083 | 0.001327 | 0.001157 |
| unsynchronized_pool_resource_test.test | RUN | 0.168970 | 1.210178 | 0.561043 | 0.001083 | 0.001243 | 0.001226 |
| tree_test.test | RUN | 0.814440 | 4.361097 | 3.342218 | 0.001002 | 0.001322 | 0.001091 |
| throw_exception_test.test | RUN | 0.092396 | 0.246254 | 0.281771 | 0.000992 | 0.001149 | 0.001141 |
| synchronized_pool_resource_test.test | RUN | 0.165516 | 1.202090 | 0.562459 | 0.001088 | 0.001240 | 0.001200 |
| string_view_compat_test.test | RUN | 0.276945 | 2.366738 | 1.106538 | 0.001069 | 0.001241 | 0.001196 |
| string_test.test | RUN | 1.404695 | 9.191722 | 6.213112 | 0.013387 | 0.012513 | 0.013046 |
| string_options_test.test | RUN | 0.233243 | 1.932123 | 0.979526 | 0.001064 | 0.001405 | 0.001180 |
| static_vector_test.test | RUN | 1.412692 | 7.618198 | 6.323893 | 0.001625 | 0.001640 | 0.001664 |
| static_vector_options_test.test | RUN | 0.159329 | 0.494457 | 0.549707 | 0.001179 | 0.001223 | 0.001300 |
| stable_vector_test.test | RUN | 3.376802 | 16.120875 | 12.351807 | 0.031136 | 0.030886 | 0.032832 |
| small_vector_test.test | RUN | 2.168303 | 11.255466 | 8.854195 | 0.002778 | 0.002644 | 0.004309 |
| small_vector_options_test.test | RUN | 0.289547 | 1.297607 | 1.130697 | 0.001214 | 0.001278 | 0.001286 |
| slist_test.test | RUN | 1.994123 | 10.117276 | 7.811615 | 0.022444 | 0.022414 | 0.022251 |
| set_test.test | RUN | 3.077412 | 18.926777 | 14.447493 | 0.014162 | 0.012769 | 0.013528 |
| segtor_test.test | RUN | 3.917469 | 20.779926 | 16.115470 | 0.704870 | 0.754778 | 0.711951 |
| segtor_options_test.test | RUN | 0.188237 | 0.562069 | 0.693148 | 0.001161 | 0.001420 | 0.001211 |
| scoped_allocator_usage_test.test | RUN | 0.693951 | 2.973336 | 2.638659 | 0.001103 | 0.001163 | 0.001180 |
| scoped_allocator_adaptor_test.test | RUN | 0.284318 | 0.818002 | 1.125531 | 0.001289 | 0.001252 | 0.001078 |
| resource_adaptor_test.test | RUN | 0.150812 | 0.493196 | 0.512533 | 0.001090 | 0.001258 | 0.001187 |
| polymorphic_allocator_test.test | RUN | 0.119656 | 0.396012 | 0.420821 | 0.001074 | 0.001275 | 0.001262 |
| pmr_vector_test.test | RUN | 0.068385 | 0.145180 | 0.221564 | 0.000451 | 0.000466 | 0.001152 |
| pmr_string_test.test | RUN | 0.133652 | 0.307348 | 0.414041 | 0.000467 | 0.000510 | 0.001050 |
| pmr_stable_vector_test.test | RUN | 0.158028 | 0.511112 | 0.595773 | 0.001021 | 0.001161 | 0.001093 |
| pmr_small_vector_test.test | RUN | 0.079501 | 0.200663 | 0.266222 | 0.000982 | 0.001273 | 0.001116 |
| pmr_slist_test.test | RUN | 0.122418 | 0.698572 | 0.603616 | 0.001048 | 0.001258 | 0.001231 |
| pmr_set_test.test | RUN | 0.130425 | 0.336236 | 0.428812 | 0.001183 | 0.001310 | 0.001072 |
| pmr_nest_test.test | RUN | 0.096865 | 0.234799 | 0.296995 | 0.001061 | 0.001196 | 0.001189 |
| pmr_map_test.test | RUN | 0.135579 | 0.354748 | 0.430082 | 0.001048 | 0.001205 | 0.001147 |
| pmr_list_test.test | RUN | 0.092189 | 0.215620 | 0.297383 | 0.001006 | 0.001144 | 0.001058 |
| pmr_hub_test.test | RUN | 0.126093 | 0.299607 | 0.382470 | 0.000991 | 0.001260 | 0.001205 |
| pmr_flat_set_test.test | RUN | 0.096598 | 0.235201 | 0.326686 | 0.001004 | 0.001126 | 0.001048 |
| pmr_flat_map_test.test | RUN | 0.120655 | 0.269293 | 0.354503 | 0.001035 | 0.001082 | 0.001141 |
| pmr_devector_test.test | RUN | 0.077200 | 0.240147 | 0.284295 | 0.000996 | 0.001264 | 0.001067 |
| pmr_deque_test.test | RUN | 0.076463 | 0.198710 | 0.288834 | 0.001085 | 0.001179 | 0.001128 |
| pair_test.test | RUN | 0.194917 | 0.475567 | 0.576583 | 0.001041 | 0.001262 | 0.001182 |
| null_iterators_test.test | RUN | 0.312992 | 0.917096 | 1.024820 | 0.000962 | 0.001284 | 0.001109 |
| node_handle_test.test | RUN | 0.138431 | 1.221191 | 0.401607 | 0.001114 | 0.001214 | 0.001303 |
| node_allocator_test.test | RUN | 2.389021 | 12.600740 | 9.804702 | 0.008724 | 0.007965 | 0.009433 |
| new_delete_resource_test.test | RUN | 0.163519 | 0.721074 | 0.568840 | 0.001574 | 0.001808 | 0.001635 |
| nest_test.test | RUN | 0.464588 | 3.398518 | 2.044296 | 0.001029 | 0.001354 | 0.001247 |
| nest_api_test.test | RUN | 0.802195 | 6.441588 | 4.093102 | 0.002063 | 0.002320 | 0.002273 |
| monotonic_buffer_resource_test.test | RUN | 0.152463 | 1.314188 | 0.557209 | 0.001011 | 0.001352 | 0.001017 |
| memory_resource_test.test | RUN | 0.083948 | 0.362576 | 0.259805 | 0.001028 | 0.001169 | 0.000990 |
| map_test.test | RUN | 4.225482 | 21.368331 | 20.089059 | 0.010587 | 0.009915 | 0.009602 |
| list_test.test | RUN | 2.112827 | 11.098811 | 8.328861 | 0.022108 | 0.022735 | 0.022317 |
| is_constructible_test.test | RUN | 0.063728 | 0.126004 | 0.192091 | 0.000482 | 0.000540 | 0.001175 |
| insert_vs_emplace_test.test | RUN | 0.205623 | 0.854997 | 1.129127 | 0.001346 | 0.001453 | 0.001254 |
| hub_uses_allocator_test.test | RUN | 0.221771 | 0.710596 | 0.785178 | 0.001236 | 0.001307 | 0.001308 |
| hub_stability_test.test | RUN | 0.511282 | 3.466540 | 2.878326 | 0.001444 | 0.001500 | 0.001455 |
| hub_sort_test.test | RUN | 0.318424 | 1.546769 | 1.395582 | 0.520505 | 0.531466 | 0.501903 |
| hub_pocxx_test.test | RUN | 0.293125 | 1.795871 | 1.021802 | 0.001080 | 0.001287 | 0.001129 |
| hub_new_extended_alignment_test.test | RUN | 0.149945 | 0.542853 | 0.537820 | 0.001152 | 0.001351 | 0.001182 |
| hub_exception_safety_test.test | RUN | 0.598108 | 4.389006 | 2.927444 | 0.057823 | 0.062697 | 0.062880 |
| hub_empty_sort_test.test | RUN | 0.170234 | 0.489081 | 0.592908 | 0.001049 | 0.001171 | 0.001088 |
| hub_api_test.test | RUN | 1.995089 | 17.242437 | 9.333626 | 0.003600 | 0.003188 | 0.003080 |
| global_resource_test.test | RUN | 0.094635 | 0.330329 | 0.301934 | 0.001088 | 0.001338 | 0.001082 |
| flat_tree_test.test | RUN | 3.993555 | 27.110429 | 17.359836 | 0.001170 | 0.001151 | 0.001252 |
| flat_set_test.test | RUN | 4.947135 | 34.153397 | 22.794020 | 0.007253 | 0.006756 | 0.006762 |
| flat_set_adaptor_test.test | RUN | 3.720567 | 30.408726 | 17.558391 | 0.007364 | 0.006778 | 0.007234 |
| flat_map_test.test | RUN | 8.040847 | 51.307915 | 36.570948 | 0.008398 | 0.008128 | 0.007468 |
| flat_map_adaptor_test.test | RUN | 5.047609 | 37.223804 | 25.529451 | 0.007807 | 0.007239 | 0.007186 |
| explicit_inst_vector_test.test | RUN | 0.763159 | 5.026721 | 4.009889 | 0.001110 | 0.001175 | 0.001206 |
| explicit_inst_string_test.test | RUN | 1.049324 | 8.888451 | 5.701633 | 0.001146 | 0.001172 | 0.001098 |
| explicit_inst_static_vector_test.test | RUN | 0.087950 | 0.325257 | 0.381697 | 0.001063 | 0.001147 | 0.001194 |
| explicit_inst_stable_vector_test.test | RUN | 0.616663 | 3.188346 | 2.593660 | 0.001085 | 0.001298 | 0.000980 |
| explicit_inst_small_vector_test.test | RUN | 0.502973 | 2.866734 | 2.321087 | 0.001123 | 0.001205 | 0.001302 |
| explicit_inst_slist_test.test | RUN | 0.383806 | 2.607820 | 1.798083 | 0.001045 | 0.001372 | 0.001252 |
| explicit_inst_set_test.test | RUN | 0.537982 | 2.982425 | 2.115218 | 0.001148 | 0.001323 | 0.001148 |
| explicit_inst_map_test.test | RUN | 0.583603 | 3.098059 | 2.308100 | 0.000993 | 0.001334 | 0.001445 |
| explicit_inst_list_test.test | RUN | 0.131319 | 0.714204 | 0.588085 | 0.001125 | 0.001239 | 0.001087 |
| explicit_inst_flat_set_test.test | RUN | 3.284902 | 22.680243 | 13.354199 | 0.001089 | 0.001320 | 0.001134 |
| explicit_inst_flat_map_test.test | RUN | 3.527112 | 23.723016 | 14.973340 | 0.001073 | 0.001268 | 0.001081 |
| explicit_inst_devector_test.test | RUN | 0.421855 | 2.799846 | 1.857962 | 0.001078 | 0.001164 | 0.001084 |
| explicit_inst_deque_test.test | RUN | 0.427256 | 3.041253 | 2.013406 | 0.001128 | 0.001284 | 0.001192 |
| devector_test.test | RUN | 6.412002 | 35.692057 | 27.560983 | 0.002895 | 0.002898 | 0.003613 |
| devector_options_test.test | RUN | 0.262357 | 1.665328 | 1.080998 | 0.001472 | 0.001439 | 0.001466 |
| deque_test.test | RUN | 4.223091 | 22.267423 | 14.393619 | 0.361208 | 0.359479 | 0.436308 |
| deque_options_test.test | RUN | 0.190625 | 0.584916 | 0.734674 | 0.001240 | 0.001388 | 0.001287 |
| copy_move_algo_test.test | RUN | 0.177045 | 0.731042 | 0.658901 | 0.001361 | 0.001331 | 0.001289 |
| common_iterator_test.test | RUN | 0.012358 | 0.035575 | 0.034427 | 0.000471 | 0.000467 | 0.001024 |
| boost_iterator_comp_test.test | RUN | 0.260957 | 0.860742 | 1.019609 | 0.001058 | 0.001193 | 0.001044 |
| allocator_traits_test.test | RUN | 0.142672 | 0.382308 | 0.466122 | 0.001040 | 0.001041 | 0.001210 |
| alloc_full_test.test | RUN | 0.170028 | 0.804346 | 0.693203 | 0.003652 | 0.003868 | 0.003769 |
| alloc_basic_test.test | RUN | 0.144386 | 0.567270 | 0.510569 | 0.001057 | 0.001235 | 0.001166 |
| adaptive_pool_test.test | RUN | 1.754134 | 12.531618 | 9.639320 | 0.008469 | 0.011062 | 0.008652 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.006× | 1.003×, 1.009× | 1.000× |
| clang | 1.073× | 1.078×, 1.068× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.008917s | 0.008244s | 0.009008s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000810s | 0.000785s | 0.000791s | byte equality observed |
| alloc_full_test.test | 8 | 0.002680s | 0.002643s | 0.002847s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000758s | 0.000762s | 0.000755s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000780s | 0.000790s | 0.000771s | byte equality observed |
| common_iterator_test.test | 10 | 0.000359s | 0.000355s | 0.000761s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001171s | 0.000907s | 0.001001s | byte equality observed |
| deque_options_test.test | 10 | 0.000829s | 0.000840s | 0.000804s | byte equality observed |
| deque_test.test | 1 | 0.373228s | 0.368641s | 0.444532s | byte equality observed |
| devector_options_test.test | 10 | 0.000868s | 0.000825s | 0.000819s | byte equality observed |
| devector_test.test | 6 | 0.002846s | 0.002767s | 0.003574s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000694s | 0.000719s | 0.000697s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000690s | 0.000706s | 0.000697s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000690s | 0.000699s | 0.000694s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000692s | 0.000713s | 0.000697s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000684s | 0.000706s | 0.000703s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000693s | 0.000711s | 0.000684s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000706s | 0.000707s | 0.000695s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000697s | 0.000710s | 0.000695s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000689s | 0.000711s | 0.000695s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000689s | 0.000713s | 0.000691s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000678s | 0.000694s | 0.000686s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000690s | 0.000708s | 0.000696s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000688s | 0.000716s | 0.000689s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005620s | 0.005308s | 0.005359s | byte equality observed |
| flat_map_test.test | 4 | 0.006105s | 0.005678s | 0.005470s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005461s | 0.004962s | 0.005251s | byte equality observed |
| flat_set_test.test | 4 | 0.005416s | 0.004795s | 0.005142s | byte equality observed |
| flat_tree_test.test | 10 | 0.000694s | 0.000708s | 0.000706s | byte equality observed |
| global_resource_test.test | 10 | 0.000721s | 0.000750s | 0.000737s | byte equality observed |
| hub_api_test.test | 8 | 0.002499s | 0.002206s | 0.002141s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000708s | 0.000724s | 0.000708s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.049680s | 0.053425s | 0.050990s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000731s | 0.000742s | 0.000751s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000737s | 0.000769s | 0.000744s | byte equality observed |
| hub_sort_test.test | 1 | 0.422693s | 0.435640s | 0.409942s | byte equality observed |
| hub_stability_test.test | 10 | 0.000963s | 0.000950s | 0.000972s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000744s | 0.000753s | 0.000747s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000757s | 0.000763s | 0.000745s | byte equality observed |
| is_constructible_test.test | 10 | 0.000346s | 0.000347s | 0.000703s | byte equality observed |
| list_test.test | 2 | 0.015306s | 0.015404s | 0.015860s | byte equality observed |
| map_test.test | 3 | 0.007519s | 0.007269s | 0.007154s | byte equality observed |
| memory_resource_test.test | 10 | 0.000738s | 0.000743s | 0.000730s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000733s | 0.000746s | 0.000746s | byte equality observed |
| nest_api_test.test | 10 | 0.001621s | 0.001631s | 0.001627s | byte equality observed |
| nest_test.test | 10 | 0.000773s | 0.000775s | 0.000772s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001107s | 0.001117s | 0.001115s | byte equality observed |
| node_allocator_test.test | 3 | 0.006556s | 0.006556s | 0.006617s | byte equality observed |
| node_handle_test.test | 10 | 0.000739s | 0.000752s | 0.000751s | byte equality observed |
| null_iterators_test.test | 10 | 0.000752s | 0.000736s | 0.000735s | byte equality observed |
| pair_test.test | 10 | 0.000737s | 0.000741s | 0.000753s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000719s | 0.000723s | 0.000734s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000731s | 0.000724s | 0.000716s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000723s | 0.000704s | 0.000721s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000731s | 0.000720s | 0.000721s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000732s | 0.000735s | 0.000735s | byte equality observed |
| pmr_list_test.test | 10 | 0.000729s | 0.000731s | 0.000739s | byte equality observed |
| pmr_map_test.test | 10 | 0.000732s | 0.000731s | 0.000750s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000747s | 0.000738s | 0.000745s | byte equality observed |
| pmr_set_test.test | 10 | 0.000732s | 0.000699s | 0.000759s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000711s | 0.000696s | 0.000731s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000730s | 0.000696s | 0.000729s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000729s | 0.000700s | 0.000746s | byte equality observed |
| pmr_string_test.test | 10 | 0.000353s | 0.000317s | 0.000763s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000350s | 0.000323s | 0.000767s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000747s | 0.000747s | 0.000777s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000761s | 0.000751s | 0.000793s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000755s | 0.000729s | 0.000804s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000750s | 0.000725s | 0.000787s | byte equality observed |
| segtor_options_test.test | 10 | 0.000794s | 0.000770s | 0.000822s | byte equality observed |
| segtor_test.test | 1 | 0.456693s | 0.461408s | 0.500552s | byte equality observed |
| set_test.test | 2 | 0.010604s | 0.009413s | 0.010261s | byte equality observed |
| slist_test.test | 2 | 0.016042s | 0.015838s | 0.015789s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000801s | 0.000803s | 0.000784s | byte equality observed |
| small_vector_test.test | 7 | 0.001671s | 0.001571s | 0.002702s | byte equality observed |
| stable_vector_test.test | 1 | 0.027446s | 0.027789s | 0.028340s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000775s | 0.000752s | 0.000762s | byte equality observed |
| static_vector_test.test | 10 | 0.001043s | 0.000972s | 0.001001s | byte equality observed |
| string_options_test.test | 10 | 0.000760s | 0.000759s | 0.000751s | byte equality observed |
| string_test.test | 3 | 0.009111s | 0.008839s | 0.009209s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000725s | 0.000728s | 0.000718s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000760s | 0.000770s | 0.000752s | byte equality observed |
| throw_exception_test.test | 10 | 0.000714s | 0.000721s | 0.000704s | byte equality observed |
| tree_test.test | 10 | 0.000711s | 0.000706s | 0.000687s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000765s | 0.000766s | 0.000748s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000711s | 0.000705s | 0.000702s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000337s | 0.000341s | 0.000679s | byte equality observed |
| vector_options_test.test | 10 | 0.000825s | 0.000827s | 0.000811s | byte equality observed |
| vector_test.test | 5 | 0.002931s | 0.002936s | 0.003882s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
