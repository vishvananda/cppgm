# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.953380 | 31.837582 | 26.387273 | 0.005220 | 0.005588 | 0.006605 |
| vector_options_test.test | RUN | 0.312689 | 1.434885 | 1.079879 | 0.002005 | 0.002288 | 0.002260 |
| uses_allocator_test.test | RUN | 0.059326 | 0.112614 | 0.137958 | 0.000809 | 0.000846 | 0.001870 |
| uses_allocator_construction_test.test | RUN | 0.173665 | 0.417766 | 0.436526 | 0.002046 | 0.001714 | 0.001844 |
| unsynchronized_pool_resource_test.test | RUN | 0.222103 | 1.308973 | 0.614046 | 0.001776 | 0.001768 | 0.002039 |
| tree_test.test | RUN | 0.916471 | 4.711680 | 3.530950 | 0.001818 | 0.001953 | 0.001918 |
| throw_exception_test.test | RUN | 0.123524 | 0.281295 | 0.325826 | 0.002018 | 0.001726 | 0.002050 |
| synchronized_pool_resource_test.test | RUN | 0.221769 | 1.264046 | 0.642651 | 0.001960 | 0.002328 | 0.002176 |
| string_view_compat_test.test | RUN | 0.361737 | 2.476413 | 1.222957 | 0.001770 | 0.002040 | 0.001867 |
| string_test.test | RUN | 1.518472 | 9.887854 | 6.911265 | 0.014990 | 0.013810 | 0.014062 |
| string_options_test.test | RUN | 0.304129 | 2.032085 | 1.033222 | 0.002224 | 0.002082 | 0.002078 |
| static_vector_test.test | RUN | 1.575776 | 8.234428 | 7.063617 | 0.002634 | 0.002604 | 0.002262 |
| static_vector_options_test.test | RUN | 0.228926 | 0.513296 | 0.584710 | 0.002232 | 0.002028 | 0.002101 |
| stable_vector_test.test | RUN | 3.509137 | 17.758409 | 13.580613 | 0.028327 | 0.028984 | 0.027503 |
| small_vector_test.test | RUN | 2.303737 | 12.528767 | 9.678637 | 0.003658 | 0.003344 | 0.004840 |
| small_vector_options_test.test | RUN | 0.372962 | 1.480879 | 1.218961 | 0.002212 | 0.002273 | 0.002104 |
| slist_test.test | RUN | 2.084845 | 11.084089 | 8.719713 | 0.022627 | 0.022766 | 0.021183 |
| set_test.test | RUN | 3.137995 | 21.382360 | 16.297610 | 0.014654 | 0.013664 | 0.014224 |
| segtor_test.test | RUN | 3.904611 | 22.706350 | 18.055019 | 0.488028 | 0.520006 | 0.463507 |
| segtor_options_test.test | RUN | 0.239268 | 0.664019 | 0.662018 | 0.002100 | 0.002088 | 0.002072 |
| scoped_allocator_usage_test.test | RUN | 0.801910 | 3.520731 | 3.071525 | 0.001686 | 0.002117 | 0.002064 |
| scoped_allocator_adaptor_test.test | RUN | 0.352280 | 0.931214 | 1.299732 | 0.001852 | 0.001952 | 0.001896 |
| resource_adaptor_test.test | RUN | 0.189571 | 0.555108 | 0.528357 | 0.001881 | 0.002244 | 0.001822 |
| polymorphic_allocator_test.test | RUN | 0.156166 | 0.447468 | 0.449153 | 0.001602 | 0.001837 | 0.002055 |
| pmr_vector_test.test | RUN | 0.086532 | 0.167144 | 0.206291 | 0.000841 | 0.000867 | 0.001897 |
| pmr_string_test.test | RUN | 0.174298 | 0.348023 | 0.417758 | 0.000829 | 0.000904 | 0.001842 |
| pmr_stable_vector_test.test | RUN | 0.190172 | 0.571971 | 0.691601 | 0.001789 | 0.001983 | 0.001708 |
| pmr_small_vector_test.test | RUN | 0.104627 | 0.218530 | 0.299315 | 0.001514 | 0.001911 | 0.001849 |
| pmr_slist_test.test | RUN | 0.144002 | 0.791256 | 0.672522 | 0.001848 | 0.002184 | 0.001761 |
| pmr_set_test.test | RUN | 0.160847 | 0.395706 | 0.398514 | 0.001366 | 0.002010 | 0.001800 |
| pmr_nest_test.test | RUN | 0.128012 | 0.259939 | 0.286547 | 0.001528 | 0.001928 | 0.001940 |
| pmr_map_test.test | RUN | 0.165684 | 0.430564 | 0.472030 | 0.001762 | 0.002062 | 0.001960 |
| pmr_list_test.test | RUN | 0.111884 | 0.263745 | 0.336279 | 0.001594 | 0.001922 | 0.001922 |
| pmr_hub_test.test | RUN | 0.158004 | 0.351900 | 0.415769 | 0.001580 | 0.001709 | 0.001978 |
| pmr_flat_set_test.test | RUN | 0.114440 | 0.273154 | 0.327606 | 0.001653 | 0.001807 | 0.001932 |
| pmr_flat_map_test.test | RUN | 0.143628 | 0.325154 | 0.362911 | 0.001443 | 0.001708 | 0.001823 |
| pmr_devector_test.test | RUN | 0.093443 | 0.276712 | 0.309953 | 0.001554 | 0.002044 | 0.001670 |
| pmr_deque_test.test | RUN | 0.094000 | 0.223676 | 0.273154 | 0.001683 | 0.001946 | 0.001836 |
| pair_test.test | RUN | 0.235577 | 0.566460 | 0.700222 | 0.001885 | 0.001988 | 0.002074 |
| null_iterators_test.test | RUN | 0.368199 | 1.106813 | 1.082984 | 0.001762 | 0.002062 | 0.002032 |
| node_handle_test.test | RUN | 0.168836 | 1.365914 | 0.454982 | 0.001475 | 0.002103 | 0.002000 |
| node_allocator_test.test | RUN | 2.374096 | 13.546524 | 11.376170 | 0.009488 | 0.009535 | 0.010024 |
| new_delete_resource_test.test | RUN | 0.207671 | 0.820325 | 0.651006 | 0.002526 | 0.002812 | 0.002862 |
| nest_test.test | RUN | 0.518756 | 3.732261 | 2.308481 | 0.001519 | 0.002016 | 0.001928 |
| nest_api_test.test | RUN | 0.857730 | 6.880240 | 4.745977 | 0.002338 | 0.002998 | 0.002927 |
| monotonic_buffer_resource_test.test | RUN | 0.211151 | 1.397411 | 0.687383 | 0.001914 | 0.001972 | 0.002035 |
| memory_resource_test.test | RUN | 0.127244 | 0.409006 | 0.385416 | 0.001960 | 0.001892 | 0.002030 |
| map_test.test | RUN | 4.184273 | 23.648652 | 23.689693 | 0.010888 | 0.011352 | 0.010816 |
| list_test.test | RUN | 2.114608 | 12.138336 | 9.791806 | 0.022626 | 0.023262 | 0.023425 |
| is_constructible_test.test | RUN | 0.076857 | 0.138786 | 0.211078 | 0.000852 | 0.000814 | 0.002020 |
| insert_vs_emplace_test.test | RUN | 0.232662 | 0.975459 | 1.215385 | 0.001966 | 0.002118 | 0.002072 |
| hub_uses_allocator_test.test | RUN | 0.261421 | 0.812770 | 0.899174 | 0.001629 | 0.002154 | 0.001933 |
| hub_stability_test.test | RUN | 0.541654 | 3.957618 | 3.310562 | 0.002212 | 0.002526 | 0.002338 |
| hub_sort_test.test | RUN | 0.361994 | 1.683496 | 1.549978 | 0.542402 | 0.569017 | 0.539770 |
| hub_pocxx_test.test | RUN | 0.318293 | 2.055184 | 1.187151 | 0.001862 | 0.001838 | 0.002132 |
| hub_new_extended_alignment_test.test | RUN | 0.183979 | 0.619332 | 0.591586 | 0.001853 | 0.001929 | 0.001969 |
| hub_exception_safety_test.test | RUN | 0.639069 | 4.776244 | 3.428466 | 0.081632 | 0.088275 | 0.090447 |
| hub_empty_sort_test.test | RUN | 0.216568 | 0.562209 | 0.689040 | 0.001822 | 0.002203 | 0.002000 |
| hub_api_test.test | RUN | 2.093075 | 21.303996 | 11.228265 | 0.004109 | 0.003832 | 0.003998 |
| global_resource_test.test | RUN | 0.117488 | 0.375307 | 0.375525 | 0.001956 | 0.002116 | 0.002079 |
| flat_tree_test.test | RUN | 3.948035 | 29.973435 | 20.277899 | 0.001890 | 0.001903 | 0.002002 |
| flat_set_test.test | RUN | 4.925471 | 38.420302 | 26.098373 | 0.008707 | 0.007705 | 0.007777 |
| flat_set_adaptor_test.test | RUN | 3.609374 | 34.703861 | 19.715490 | 0.008491 | 0.007836 | 0.007932 |
| flat_map_test.test | RUN | 7.866556 | 58.576985 | 41.620142 | 0.009795 | 0.009698 | 0.008472 |
| flat_map_adaptor_test.test | RUN | 5.027617 | 42.921568 | 28.863874 | 0.008987 | 0.008585 | 0.008430 |
| explicit_inst_vector_test.test | RUN | 0.846400 | 5.570010 | 4.347604 | 0.001896 | 0.002090 | 0.001840 |
| explicit_inst_string_test.test | RUN | 1.147355 | 10.025540 | 5.922304 | 0.001896 | 0.002108 | 0.001732 |
| explicit_inst_static_vector_test.test | RUN | 0.110740 | 0.378293 | 0.406591 | 0.001942 | 0.002132 | 0.002100 |
| explicit_inst_stable_vector_test.test | RUN | 0.674237 | 3.609277 | 2.596155 | 0.001924 | 0.001671 | 0.001920 |
| explicit_inst_small_vector_test.test | RUN | 0.566286 | 3.251363 | 2.429678 | 0.001850 | 0.002017 | 0.001868 |
| explicit_inst_slist_test.test | RUN | 0.449117 | 3.047094 | 1.897696 | 0.001961 | 0.002090 | 0.001943 |
| explicit_inst_set_test.test | RUN | 0.585220 | 3.455203 | 2.251656 | 0.001702 | 0.002129 | 0.001874 |
| explicit_inst_map_test.test | RUN | 0.647327 | 3.701737 | 2.467097 | 0.001636 | 0.002154 | 0.001670 |
| explicit_inst_list_test.test | RUN | 0.158989 | 0.855675 | 0.603018 | 0.001668 | 0.002142 | 0.001932 |
| explicit_inst_flat_set_test.test | RUN | 3.263659 | 26.939045 | 14.987786 | 0.002031 | 0.002116 | 0.001916 |
| explicit_inst_flat_map_test.test | RUN | 3.600111 | 27.909575 | 16.853335 | 0.002001 | 0.002028 | 0.002008 |
| explicit_inst_devector_test.test | RUN | 0.457595 | 3.220458 | 2.051863 | 0.002053 | 0.001844 | 0.002073 |
| explicit_inst_deque_test.test | RUN | 0.512915 | 3.479947 | 2.338033 | 0.001949 | 0.001962 | 0.001869 |
| devector_test.test | RUN | 6.138078 | 43.220342 | 29.224249 | 0.004313 | 0.004040 | 0.004631 |
| devector_options_test.test | RUN | 0.321650 | 1.856692 | 1.170685 | 0.002299 | 0.002391 | 0.002349 |
| deque_test.test | RUN | 4.412799 | 25.290767 | 18.188646 | 0.584758 | 0.372045 | 0.353020 |
| deque_options_test.test | RUN | 0.262160 | 0.732040 | 0.853852 | 0.002178 | 0.002230 | 0.002073 |
| copy_move_algo_test.test | RUN | 0.232518 | 0.818736 | 0.783164 | 0.002151 | 0.002211 | 0.002096 |
| common_iterator_test.test | RUN | 0.020696 | 0.046883 | 0.047035 | 0.000895 | 0.000791 | 0.001933 |
| boost_iterator_comp_test.test | RUN | 0.337947 | 0.995200 | 1.091340 | 0.001918 | 0.002292 | 0.001926 |
| allocator_traits_test.test | RUN | 0.197493 | 0.451381 | 0.502482 | 0.002112 | 0.002158 | 0.001904 |
| alloc_full_test.test | RUN | 0.221064 | 0.930333 | 0.756129 | 0.004614 | 0.004552 | 0.004465 |
| alloc_basic_test.test | RUN | 0.187351 | 0.675330 | 0.538755 | 0.001857 | 0.002084 | 0.002045 |
| adaptive_pool_test.test | RUN | 2.468662 | 10.892986 | 7.243645 | 0.009123 | 0.009130 | 0.009463 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.042× | 1.037×, 1.048× | 0.995× |
| clang | 1.015× | 1.018×, 1.013× | 0.975× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.007927s | 0.007296s | 0.008173s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000943s | 0.000953s | 0.000917s | byte equality observed |
| alloc_full_test.test | 8 | 0.002634s | 0.002645s | 0.002713s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000890s | 0.000884s | 0.000881s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000891s | 0.000901s | 0.000878s | byte equality observed |
| common_iterator_test.test | 10 | 0.000422s | 0.000431s | 0.000870s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001047s | 0.001007s | 0.000999s | byte equality observed |
| deque_options_test.test | 10 | 0.000934s | 0.000956s | 0.000925s | byte equality observed |
| deque_test.test | 1 | 0.303391s | 0.346089s | 0.333074s | byte equality observed |
| devector_options_test.test | 10 | 0.001027s | 0.001004s | 0.000964s | byte equality observed |
| devector_test.test | 5 | 0.002943s | 0.002929s | 0.003577s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000922s | 0.000892s | 0.000853s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000853s | 0.000863s | 0.000855s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000866s | 0.000869s | 0.000849s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000862s | 0.000868s | 0.000851s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000842s | 0.000859s | 0.000830s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000864s | 0.000854s | 0.000849s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000852s | 0.000861s | 0.000840s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000858s | 0.000844s | 0.000844s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000838s | 0.000849s | 0.000856s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000861s | 0.000860s | 0.000861s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000836s | 0.000836s | 0.000854s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000844s | 0.000847s | 0.000840s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000839s | 0.000847s | 0.000844s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005194s | 0.005008s | 0.004852s | byte equality observed |
| flat_map_test.test | 4 | 0.005793s | 0.005388s | 0.005070s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.004977s | 0.004539s | 0.004819s | byte equality observed |
| flat_set_test.test | 4 | 0.005050s | 0.004488s | 0.004619s | byte equality observed |
| flat_tree_test.test | 10 | 0.000928s | 0.000955s | 0.000881s | byte equality observed |
| global_resource_test.test | 10 | 0.000901s | 0.000909s | 0.000882s | byte equality observed |
| hub_api_test.test | 9 | 0.002341s | 0.002024s | 0.001915s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000902s | 0.000905s | 0.000864s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.059802s | 0.059298s | 0.058662s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000878s | 0.000992s | 0.000875s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000908s | 0.000958s | 0.000923s | byte equality observed |
| hub_sort_test.test | 1 | 0.426868s | 0.428650s | 0.406588s | byte equality observed |
| hub_stability_test.test | 10 | 0.001221s | 0.001238s | 0.001115s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000886s | 0.000879s | 0.000866s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000894s | 0.000942s | 0.000890s | byte equality observed |
| is_constructible_test.test | 10 | 0.000392s | 0.000413s | 0.000847s | byte equality observed |
| list_test.test | 2 | 0.013526s | 0.013694s | 0.013473s | byte equality observed |
| map_test.test | 3 | 0.006815s | 0.006850s | 0.006595s | byte equality observed |
| memory_resource_test.test | 10 | 0.000973s | 0.000979s | 0.000983s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000873s | 0.000907s | 0.000893s | byte equality observed |
| nest_api_test.test | 10 | 0.001414s | 0.001456s | 0.001456s | byte equality observed |
| nest_test.test | 10 | 0.000904s | 0.000896s | 0.000914s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001314s | 0.001269s | 0.001297s | byte equality observed |
| node_allocator_test.test | 3 | 0.006299s | 0.006627s | 0.005978s | byte equality observed |
| node_handle_test.test | 10 | 0.000995s | 0.000942s | 0.000935s | byte equality observed |
| null_iterators_test.test | 10 | 0.000900s | 0.000876s | 0.000893s | byte equality observed |
| pair_test.test | 10 | 0.000860s | 0.000865s | 0.000867s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000830s | 0.000864s | 0.000846s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000836s | 0.000849s | 0.000840s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000831s | 0.000851s | 0.000848s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000839s | 0.000848s | 0.000863s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000832s | 0.000845s | 0.000841s | byte equality observed |
| pmr_list_test.test | 10 | 0.000845s | 0.000852s | 0.000846s | byte equality observed |
| pmr_map_test.test | 10 | 0.000830s | 0.000855s | 0.000847s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000865s | 0.000843s | 0.000828s | byte equality observed |
| pmr_set_test.test | 10 | 0.000855s | 0.000832s | 0.000853s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000831s | 0.000831s | 0.000829s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000846s | 0.000846s | 0.000840s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000851s | 0.000881s | 0.000851s | byte equality observed |
| pmr_string_test.test | 10 | 0.000411s | 0.000426s | 0.000850s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000402s | 0.000421s | 0.000882s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000941s | 0.000965s | 0.000891s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000902s | 0.000922s | 0.000886s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000907s | 0.000913s | 0.000920s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000926s | 0.000916s | 0.000901s | byte equality observed |
| segtor_options_test.test | 10 | 0.000920s | 0.000943s | 0.000927s | byte equality observed |
| segtor_test.test | 1 | 0.262018s | 0.275089s | 0.266792s | byte equality observed |
| set_test.test | 3 | 0.008913s | 0.008039s | 0.008700s | byte equality observed |
| slist_test.test | 2 | 0.013614s | 0.013719s | 0.013417s | byte equality observed |
| small_vector_options_test.test | 10 | 0.001087s | 0.001076s | 0.001008s | byte equality observed |
| small_vector_test.test | 7 | 0.001690s | 0.001650s | 0.002753s | byte equality observed |
| stable_vector_test.test | 1 | 0.021092s | 0.021744s | 0.021908s | byte equality observed |
| static_vector_options_test.test | 10 | 0.001046s | 0.001009s | 0.001027s | byte equality observed |
| static_vector_test.test | 10 | 0.001181s | 0.001133s | 0.001139s | byte equality observed |
| string_options_test.test | 10 | 0.000920s | 0.000959s | 0.000894s | byte equality observed |
| string_test.test | 3 | 0.008442s | 0.008911s | 0.008685s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000930s | 0.000935s | 0.000903s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000917s | 0.000932s | 0.000938s | byte equality observed |
| throw_exception_test.test | 10 | 0.000868s | 0.000852s | 0.000855s | byte equality observed |
| tree_test.test | 10 | 0.000874s | 0.000865s | 0.000842s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000923s | 0.000919s | 0.000919s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000899s | 0.000881s | 0.000852s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000419s | 0.000416s | 0.000856s | byte equality observed |
| vector_options_test.test | 10 | 0.001033s | 0.001013s | 0.001007s | byte equality observed |
| vector_test.test | 6 | 0.002978s | 0.003101s | 0.004047s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
