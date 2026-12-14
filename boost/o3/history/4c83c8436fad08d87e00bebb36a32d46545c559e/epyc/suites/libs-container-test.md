# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 7.958924 | 41.607015 | 37.832859 | 0.007186 | 0.006822 | 0.009601 |
| vector_options_test.test | RUN | 0.409745 | 1.923337 | 1.796890 | 0.002406 | 0.002227 | 0.002396 |
| uses_allocator_test.test | RUN | 0.076966 | 0.168656 | 0.248593 | 0.000821 | 0.000941 | 0.002128 |
| uses_allocator_construction_test.test | RUN | 0.236154 | 0.637416 | 0.800657 | 0.001767 | 0.002049 | 0.002019 |
| unsynchronized_pool_resource_test.test | RUN | 0.291553 | 1.795936 | 1.136500 | 0.002010 | 0.001942 | 0.002106 |
| tree_test.test | RUN | 1.205568 | 6.230131 | 5.744910 | 0.001822 | 0.002064 | 0.001636 |
| throw_exception_test.test | RUN | 0.178816 | 0.381997 | 0.617358 | 0.002022 | 0.001747 | 0.001980 |
| synchronized_pool_resource_test.test | RUN | 0.297502 | 1.800105 | 1.137829 | 0.002101 | 0.002198 | 0.002062 |
| string_view_compat_test.test | RUN | 0.486039 | 3.597109 | 2.215434 | 0.001960 | 0.001908 | 0.002080 |
| string_test.test | RUN | 2.001172 | 13.510203 | 10.488492 | 0.023158 | 0.021658 | 0.021429 |
| string_options_test.test | RUN | 0.391445 | 2.908645 | 1.780561 | 0.002042 | 0.002178 | 0.002067 |
| static_vector_test.test | RUN | 2.031547 | 11.100004 | 10.848047 | 0.002739 | 0.002564 | 0.002280 |
| static_vector_options_test.test | RUN | 0.278875 | 0.778523 | 1.083587 | 0.002105 | 0.002038 | 0.002242 |
| stable_vector_test.test | RUN | 4.422501 | 22.244972 | 19.893203 | 0.036320 | 0.036976 | 0.038978 |
| small_vector_test.test | RUN | 3.018878 | 15.784575 | 14.820778 | 0.004216 | 0.003856 | 0.007158 |
| small_vector_options_test.test | RUN | 0.478050 | 1.945946 | 2.054989 | 0.002051 | 0.002026 | 0.002210 |
| slist_test.test | RUN | 2.816426 | 14.136973 | 12.770092 | 0.033054 | 0.033799 | 0.033551 |
| set_test.test | RUN | 4.347830 | 26.646005 | 23.188298 | 0.020053 | 0.017994 | 0.018833 |
| segtor_test.test | RUN | 5.288143 | 29.336212 | 25.613561 | 0.863922 | 0.886886 | 0.893420 |
| segtor_options_test.test | RUN | 0.319866 | 0.939080 | 1.237827 | 0.001993 | 0.002158 | 0.002124 |
| scoped_allocator_usage_test.test | RUN | 1.033001 | 4.329359 | 4.655677 | 0.002000 | 0.001958 | 0.002059 |
| scoped_allocator_adaptor_test.test | RUN | 0.497121 | 1.337930 | 2.201060 | 0.001896 | 0.001990 | 0.001982 |
| resource_adaptor_test.test | RUN | 0.263043 | 0.788541 | 0.931009 | 0.001904 | 0.002012 | 0.002072 |
| polymorphic_allocator_test.test | RUN | 0.215346 | 0.599773 | 0.786844 | 0.001795 | 0.002052 | 0.001853 |
| pmr_vector_test.test | RUN | 0.125628 | 0.250332 | 0.445235 | 0.000713 | 0.000813 | 0.001660 |
| pmr_string_test.test | RUN | 0.242101 | 0.498259 | 0.803656 | 0.000701 | 0.000898 | 0.001982 |
| pmr_stable_vector_test.test | RUN | 0.261736 | 0.787765 | 1.091749 | 0.001670 | 0.001822 | 0.001864 |
| pmr_small_vector_test.test | RUN | 0.149665 | 0.326755 | 0.562557 | 0.001828 | 0.001954 | 0.002012 |
| pmr_slist_test.test | RUN | 0.207398 | 1.011232 | 1.012291 | 0.001847 | 0.001943 | 0.002045 |
| pmr_set_test.test | RUN | 0.229671 | 0.573601 | 0.841064 | 0.001887 | 0.001941 | 0.002016 |
| pmr_nest_test.test | RUN | 0.176363 | 0.400567 | 0.557342 | 0.001697 | 0.001762 | 0.002104 |
| pmr_map_test.test | RUN | 0.239178 | 0.579720 | 0.832779 | 0.001858 | 0.001885 | 0.002042 |
| pmr_list_test.test | RUN | 0.162949 | 0.346767 | 0.556422 | 0.001966 | 0.002082 | 0.002101 |
| pmr_hub_test.test | RUN | 0.226990 | 0.498932 | 0.699113 | 0.001807 | 0.001786 | 0.001949 |
| pmr_flat_set_test.test | RUN | 0.172246 | 0.384704 | 0.619295 | 0.001662 | 0.001930 | 0.002008 |
| pmr_flat_map_test.test | RUN | 0.207754 | 0.439420 | 0.728080 | 0.001734 | 0.001678 | 0.001848 |
| pmr_devector_test.test | RUN | 0.133508 | 0.394874 | 0.549815 | 0.001650 | 0.002006 | 0.001552 |
| pmr_deque_test.test | RUN | 0.139121 | 0.328079 | 0.550782 | 0.001704 | 0.001893 | 0.001977 |
| pair_test.test | RUN | 0.345011 | 0.782278 | 1.242424 | 0.001614 | 0.001944 | 0.001904 |
| null_iterators_test.test | RUN | 0.475041 | 1.497380 | 1.997258 | 0.001878 | 0.001949 | 0.002110 |
| node_handle_test.test | RUN | 0.236010 | 1.778507 | 0.855123 | 0.001662 | 0.002040 | 0.001630 |
| node_allocator_test.test | RUN | 3.308773 | 17.242372 | 15.997753 | 0.012989 | 0.013412 | 0.014063 |
| new_delete_resource_test.test | RUN | 0.286811 | 1.111733 | 1.149280 | 0.002806 | 0.002634 | 0.002505 |
| nest_test.test | RUN | 0.696299 | 4.944512 | 3.576467 | 0.001829 | 0.002205 | 0.001700 |
| nest_api_test.test | RUN | 1.171271 | 9.452842 | 7.109814 | 0.003126 | 0.003073 | 0.003094 |
| monotonic_buffer_resource_test.test | RUN | 0.293124 | 1.981094 | 1.062743 | 0.001341 | 0.001938 | 0.002110 |
| memory_resource_test.test | RUN | 0.179513 | 0.569400 | 0.669505 | 0.002102 | 0.001952 | 0.001774 |
| map_test.test | RUN | 5.884210 | 29.977121 | 34.316107 | 0.014333 | 0.014544 | 0.013788 |
| list_test.test | RUN | 3.010797 | 15.451352 | 14.390633 | 0.031460 | 0.034098 | 0.035343 |
| is_constructible_test.test | RUN | 0.116732 | 0.206946 | 0.344647 | 0.000828 | 0.000711 | 0.001904 |
| insert_vs_emplace_test.test | RUN | 0.329216 | 1.288877 | 2.013184 | 0.002034 | 0.002072 | 0.001848 |
| hub_uses_allocator_test.test | RUN | 0.367816 | 1.120391 | 1.451307 | 0.001888 | 0.002108 | 0.001931 |
| hub_stability_test.test | RUN | 0.782823 | 5.026323 | 4.684849 | 0.002423 | 0.002361 | 0.002076 |
| hub_sort_test.test | RUN | 0.481615 | 2.271327 | 2.298232 | 0.628391 | 0.620209 | 0.619840 |
| hub_pocxx_test.test | RUN | 0.467788 | 2.666545 | 1.785140 | 0.001769 | 0.002039 | 0.001960 |
| hub_new_extended_alignment_test.test | RUN | 0.271880 | 0.837920 | 0.957864 | 0.002128 | 0.002134 | 0.002044 |
| hub_exception_safety_test.test | RUN | 0.903124 | 6.195325 | 4.923777 | 0.111639 | 0.113469 | 0.116242 |
| hub_empty_sort_test.test | RUN | 0.286138 | 0.768649 | 1.107358 | 0.001927 | 0.001952 | 0.002060 |
| hub_api_test.test | RUN | 2.860553 | 25.503688 | 15.238880 | 0.004741 | 0.004368 | 0.004490 |
| global_resource_test.test | RUN | 0.168367 | 0.528066 | 0.631967 | 0.002004 | 0.002030 | 0.002086 |
| flat_tree_test.test | RUN | 5.321725 | 37.515102 | 27.858266 | 0.001962 | 0.001974 | 0.001749 |
| flat_set_test.test | RUN | 6.626031 | 48.555559 | 36.478854 | 0.010656 | 0.009612 | 0.010647 |
| flat_set_adaptor_test.test | RUN | 4.909973 | 43.104131 | 28.194739 | 0.010756 | 0.009815 | 0.010800 |
| flat_map_test.test | RUN | 10.582184 | 71.003425 | 59.720106 | 0.011616 | 0.011770 | 0.010743 |
| flat_map_adaptor_test.test | RUN | 6.692935 | 52.425801 | 41.984459 | 0.010694 | 0.010412 | 0.010644 |
| explicit_inst_vector_test.test | RUN | 1.125292 | 7.255580 | 6.641263 | 0.001838 | 0.002078 | 0.002006 |
| explicit_inst_string_test.test | RUN | 1.460463 | 12.498515 | 8.933185 | 0.001908 | 0.002112 | 0.001832 |
| explicit_inst_static_vector_test.test | RUN | 0.153952 | 0.494357 | 0.694136 | 0.002014 | 0.002009 | 0.001974 |
| explicit_inst_stable_vector_test.test | RUN | 0.891300 | 4.445405 | 4.249289 | 0.001913 | 0.001880 | 0.001986 |
| explicit_inst_small_vector_test.test | RUN | 0.741010 | 4.093956 | 3.884324 | 0.001924 | 0.001939 | 0.002005 |
| explicit_inst_slist_test.test | RUN | 0.584659 | 3.770125 | 3.120566 | 0.001914 | 0.001935 | 0.001886 |
| explicit_inst_set_test.test | RUN | 0.810831 | 4.433401 | 3.706860 | 0.001882 | 0.002091 | 0.002002 |
| explicit_inst_map_test.test | RUN | 0.888056 | 4.635645 | 4.056588 | 0.001833 | 0.002096 | 0.002060 |
| explicit_inst_list_test.test | RUN | 0.207486 | 1.068909 | 1.025228 | 0.001839 | 0.001990 | 0.002046 |
| explicit_inst_flat_set_test.test | RUN | 4.331256 | 32.344406 | 22.703851 | 0.001804 | 0.002104 | 0.001995 |
| explicit_inst_flat_map_test.test | RUN | 4.757403 | 33.502840 | 24.793757 | 0.001758 | 0.001939 | 0.002057 |
| explicit_inst_devector_test.test | RUN | 0.619822 | 4.136138 | 3.203452 | 0.001846 | 0.001888 | 0.001940 |
| explicit_inst_deque_test.test | RUN | 0.642630 | 4.443287 | 3.506568 | 0.001892 | 0.001957 | 0.001943 |
| devector_test.test | RUN | 8.477168 | 52.574503 | 37.989529 | 0.004205 | 0.004009 | 0.005240 |
| devector_options_test.test | RUN | 0.404596 | 2.503190 | 1.877279 | 0.002442 | 0.002181 | 0.002168 |
| deque_test.test | RUN | 4.988334 | 26.846948 | 28.805919 | 0.429224 | 0.448356 | 0.539077 |
| deque_options_test.test | RUN | 0.328635 | 0.882560 | 1.412034 | 0.002017 | 0.002062 | 0.002200 |
| copy_move_algo_test.test | RUN | 0.301704 | 1.151921 | 1.175196 | 0.002082 | 0.002136 | 0.002312 |
| common_iterator_test.test | RUN | 0.025098 | 0.062517 | 0.068390 | 0.000755 | 0.000919 | 0.001870 |
| boost_iterator_comp_test.test | RUN | 0.445549 | 1.383918 | 1.879008 | 0.001804 | 0.002084 | 0.001953 |
| allocator_traits_test.test | RUN | 0.267483 | 0.573692 | 0.953967 | 0.001833 | 0.002014 | 0.001677 |
| alloc_full_test.test | RUN | 0.279325 | 1.252681 | 1.289049 | 0.005752 | 0.005996 | 0.006070 |
| alloc_basic_test.test | RUN | 0.238497 | 0.890883 | 0.957894 | 0.002080 | 0.002004 | 0.002135 |
| adaptive_pool_test.test | RUN | 2.970557 | 17.398440 | 16.276190 | 0.012901 | 0.011390 | 0.019670 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 1.012×, 0.985× | 1.016× |
| clang | 1.041× | 1.027×, 1.056× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 2 | 0.013179s | 0.012100s | 0.013539s | byte equality observed |
| alloc_basic_test.test | 10 | 0.001238s | 0.001235s | 0.001223s | byte equality observed |
| alloc_full_test.test | 6 | 0.003802s | 0.003843s | 0.003868s | byte equality observed |
| allocator_traits_test.test | 10 | 0.001157s | 0.001169s | 0.001152s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.001235s | 0.001216s | 0.001191s | byte equality observed |
| common_iterator_test.test | 10 | 0.000577s | 0.000576s | 0.001208s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001394s | 0.001324s | 0.001329s | byte equality observed |
| deque_options_test.test | 10 | 0.001245s | 0.001264s | 0.001310s | byte equality observed |
| deque_test.test | 1 | 0.470255s | 0.473602s | 0.572809s | byte equality observed |
| devector_options_test.test | 10 | 0.001383s | 0.001279s | 0.001271s | byte equality observed |
| devector_test.test | 4 | 0.003649s | 0.003571s | 0.004832s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.001104s | 0.001112s | 0.001115s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.001088s | 0.001085s | 0.001110s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.001112s | 0.001105s | 0.001116s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.001111s | 0.001094s | 0.001107s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.001114s | 0.001091s | 0.001093s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.001107s | 0.001098s | 0.001101s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.001112s | 0.001094s | 0.001127s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.001092s | 0.001118s | 0.001103s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.001119s | 0.001112s | 0.001104s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.001104s | 0.001105s | 0.001105s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.001115s | 0.001094s | 0.001108s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.001112s | 0.001118s | 0.001128s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.001105s | 0.001115s | 0.001109s | byte equality observed |
| flat_map_adaptor_test.test | 3 | 0.007075s | 0.006728s | 0.006812s | byte equality observed |
| flat_map_test.test | 3 | 0.007610s | 0.007289s | 0.007032s | byte equality observed |
| flat_set_adaptor_test.test | 3 | 0.007144s | 0.006473s | 0.007039s | byte equality observed |
| flat_set_test.test | 3 | 0.007066s | 0.006209s | 0.006906s | byte equality observed |
| flat_tree_test.test | 10 | 0.001116s | 0.001115s | 0.001134s | byte equality observed |
| global_resource_test.test | 10 | 0.001134s | 0.001140s | 0.001147s | byte equality observed |
| hub_api_test.test | 6 | 0.003259s | 0.002684s | 0.002652s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.001126s | 0.001100s | 0.001124s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.074381s | 0.079956s | 0.073350s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.001245s | 0.001194s | 0.001179s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.001181s | 0.001195s | 0.001143s | byte equality observed |
| hub_sort_test.test | 1 | 0.520159s | 0.510716s | 0.491649s | byte equality observed |
| hub_stability_test.test | 10 | 0.001378s | 0.001389s | 0.001444s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.001099s | 0.001129s | 0.001104s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.001151s | 0.001150s | 0.001134s | byte equality observed |
| is_constructible_test.test | 10 | 0.000538s | 0.000556s | 0.001077s | byte equality observed |
| list_test.test | 1 | 0.021421s | 0.020988s | 0.021276s | byte equality observed |
| map_test.test | 2 | 0.009454s | 0.009430s | 0.009229s | byte equality observed |
| memory_resource_test.test | 10 | 0.001136s | 0.001148s | 0.001154s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.001124s | 0.001166s | 0.001135s | byte equality observed |
| nest_api_test.test | 9 | 0.001922s | 0.001961s | 0.002007s | byte equality observed |
| nest_test.test | 10 | 0.001155s | 0.001177s | 0.001155s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001702s | 0.001702s | 0.001669s | byte equality observed |
| node_allocator_test.test | 3 | 0.008860s | 0.008481s | 0.008653s | byte equality observed |
| node_handle_test.test | 10 | 0.001159s | 0.001171s | 0.001131s | byte equality observed |
| null_iterators_test.test | 10 | 0.001129s | 0.001132s | 0.001113s | byte equality observed |
| pair_test.test | 10 | 0.001118s | 0.001129s | 0.001128s | byte equality observed |
| pmr_deque_test.test | 10 | 0.001105s | 0.001120s | 0.001097s | byte equality observed |
| pmr_devector_test.test | 10 | 0.001110s | 0.001137s | 0.001103s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.001109s | 0.001102s | 0.001099s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.001120s | 0.001108s | 0.001109s | byte equality observed |
| pmr_hub_test.test | 10 | 0.001116s | 0.001132s | 0.001103s | byte equality observed |
| pmr_list_test.test | 10 | 0.001106s | 0.001115s | 0.001102s | byte equality observed |
| pmr_map_test.test | 10 | 0.001116s | 0.001113s | 0.001119s | byte equality observed |
| pmr_nest_test.test | 10 | 0.001132s | 0.001123s | 0.001121s | byte equality observed |
| pmr_set_test.test | 10 | 0.001126s | 0.001116s | 0.001114s | byte equality observed |
| pmr_slist_test.test | 10 | 0.001114s | 0.001141s | 0.001148s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.001118s | 0.001107s | 0.001252s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.001133s | 0.001111s | 0.001178s | byte equality observed |
| pmr_string_test.test | 10 | 0.000555s | 0.000562s | 0.001226s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000550s | 0.000559s | 0.001193s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.001198s | 0.001178s | 0.001210s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.001158s | 0.001165s | 0.001229s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.001204s | 0.001214s | 0.001207s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.001232s | 0.001245s | 0.001222s | byte equality observed |
| segtor_options_test.test | 10 | 0.001187s | 0.001209s | 0.001166s | byte equality observed |
| segtor_test.test | 1 | 0.454021s | 0.448579s | 0.453574s | byte equality observed |
| set_test.test | 2 | 0.013426s | 0.011809s | 0.013235s | byte equality observed |
| slist_test.test | 1 | 0.020416s | 0.020193s | 0.020223s | byte equality observed |
| small_vector_options_test.test | 10 | 0.001277s | 0.001230s | 0.001210s | byte equality observed |
| small_vector_test.test | 5 | 0.002380s | 0.002198s | 0.004055s | byte equality observed |
| stable_vector_test.test | 1 | 0.029219s | 0.029376s | 0.030641s | byte equality observed |
| static_vector_options_test.test | 10 | 0.001220s | 0.001224s | 0.001211s | byte equality observed |
| static_vector_test.test | 10 | 0.001532s | 0.001459s | 0.001490s | byte equality observed |
| string_options_test.test | 10 | 0.001187s | 0.001185s | 0.001156s | byte equality observed |
| string_test.test | 2 | 0.014929s | 0.015520s | 0.015021s | byte equality observed |
| string_view_compat_test.test | 10 | 0.001128s | 0.001165s | 0.001127s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.001188s | 0.001194s | 0.001169s | byte equality observed |
| throw_exception_test.test | 10 | 0.001107s | 0.001140s | 0.001106s | byte equality observed |
| tree_test.test | 10 | 0.001117s | 0.001116s | 0.001094s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.001190s | 0.001199s | 0.001179s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.001108s | 0.001108s | 0.001130s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000545s | 0.000547s | 0.001090s | byte equality observed |
| vector_options_test.test | 10 | 0.001291s | 0.001278s | 0.001262s | byte equality observed |
| vector_test.test | 4 | 0.003921s | 0.003848s | 0.005539s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
