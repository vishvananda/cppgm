# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.932585 | 30.046650 | 23.774955 | 0.004470 | 0.004639 | 0.005765 |
| vector_options_test.test | RUN | 0.266812 | 1.316774 | 0.971678 | 0.001442 | 0.001707 | 0.001451 |
| uses_allocator_test.test | RUN | 0.044346 | 0.099426 | 0.119949 | 0.000563 | 0.000589 | 0.001228 |
| uses_allocator_construction_test.test | RUN | 0.135395 | 0.380550 | 0.433898 | 0.001509 | 0.001556 | 0.001167 |
| unsynchronized_pool_resource_test.test | RUN | 0.180686 | 1.214871 | 0.560247 | 0.001475 | 0.001451 | 0.001200 |
| tree_test.test | RUN | 0.841203 | 4.417513 | 3.273735 | 0.001365 | 0.001409 | 0.001146 |
| throw_exception_test.test | RUN | 0.098653 | 0.246693 | 0.281995 | 0.001365 | 0.001452 | 0.001163 |
| synchronized_pool_resource_test.test | RUN | 0.183910 | 1.206182 | 0.563750 | 0.001506 | 0.001519 | 0.001262 |
| string_view_compat_test.test | RUN | 0.308350 | 2.473573 | 1.108819 | 0.001226 | 0.001504 | 0.001196 |
| string_test.test | RUN | 1.440424 | 9.534522 | 6.195254 | 0.014216 | 0.013052 | 0.013236 |
| string_options_test.test | RUN | 0.252279 | 1.972716 | 0.978280 | 0.001169 | 0.001570 | 0.001431 |
| static_vector_test.test | RUN | 1.474128 | 7.750517 | 6.317826 | 0.001818 | 0.002028 | 0.001684 |
| static_vector_options_test.test | RUN | 0.170857 | 0.502707 | 0.536889 | 0.001375 | 0.001521 | 0.001269 |
| stable_vector_test.test | RUN | 3.422051 | 16.553014 | 12.162131 | 0.031632 | 0.032646 | 0.033130 |
| small_vector_test.test | RUN | 2.209114 | 11.441024 | 8.848172 | 0.002764 | 0.002839 | 0.004223 |
| small_vector_options_test.test | RUN | 0.305336 | 1.338185 | 1.137619 | 0.001409 | 0.001618 | 0.001285 |
| slist_test.test | RUN | 2.044686 | 10.368663 | 7.848933 | 0.023675 | 0.022721 | 0.022601 |
| set_test.test | RUN | 3.158549 | 19.197290 | 14.101685 | 0.014692 | 0.012896 | 0.013537 |
| segtor_test.test | RUN | 4.028303 | 20.999333 | 15.996351 | 0.707908 | 0.753482 | 0.718763 |
| segtor_options_test.test | RUN | 0.193524 | 0.559933 | 0.684477 | 0.001283 | 0.001477 | 0.001227 |
| scoped_allocator_usage_test.test | RUN | 0.708276 | 3.025146 | 2.656556 | 0.001209 | 0.001555 | 0.001150 |
| scoped_allocator_adaptor_test.test | RUN | 0.298247 | 0.837546 | 1.090906 | 0.001252 | 0.001331 | 0.001142 |
| resource_adaptor_test.test | RUN | 0.156296 | 0.511557 | 0.508838 | 0.001485 | 0.001250 | 0.001318 |
| polymorphic_allocator_test.test | RUN | 0.129884 | 0.388709 | 0.423016 | 0.001281 | 0.001209 | 0.001292 |
| pmr_vector_test.test | RUN | 0.072178 | 0.149444 | 0.200762 | 0.000503 | 0.000431 | 0.001121 |
| pmr_string_test.test | RUN | 0.143505 | 0.308868 | 0.412966 | 0.000485 | 0.000625 | 0.001236 |
| pmr_stable_vector_test.test | RUN | 0.167826 | 0.524333 | 0.574107 | 0.001147 | 0.001241 | 0.001116 |
| pmr_small_vector_test.test | RUN | 0.089329 | 0.198559 | 0.268175 | 0.001314 | 0.001169 | 0.001145 |
| pmr_slist_test.test | RUN | 0.135001 | 0.705015 | 0.574571 | 0.001170 | 0.001178 | 0.001167 |
| pmr_set_test.test | RUN | 0.141868 | 0.343930 | 0.427404 | 0.001315 | 0.001390 | 0.001122 |
| pmr_nest_test.test | RUN | 0.111808 | 0.235785 | 0.281519 | 0.001204 | 0.001281 | 0.001186 |
| pmr_map_test.test | RUN | 0.150182 | 0.357869 | 0.436974 | 0.001201 | 0.001321 | 0.001100 |
| pmr_list_test.test | RUN | 0.095971 | 0.220283 | 0.296640 | 0.001188 | 0.001447 | 0.001240 |
| pmr_hub_test.test | RUN | 0.140055 | 0.303824 | 0.353935 | 0.001173 | 0.001208 | 0.001225 |
| pmr_flat_set_test.test | RUN | 0.102083 | 0.238666 | 0.328036 | 0.001413 | 0.001273 | 0.001051 |
| pmr_flat_map_test.test | RUN | 0.125467 | 0.270089 | 0.341885 | 0.001392 | 0.001156 | 0.001329 |
| pmr_devector_test.test | RUN | 0.083141 | 0.243673 | 0.284936 | 0.001118 | 0.001336 | 0.001095 |
| pmr_deque_test.test | RUN | 0.080650 | 0.200310 | 0.263717 | 0.001261 | 0.001386 | 0.001190 |
| pair_test.test | RUN | 0.202438 | 0.481996 | 0.591845 | 0.001418 | 0.001459 | 0.001256 |
| null_iterators_test.test | RUN | 0.334273 | 0.934698 | 0.980816 | 0.001256 | 0.001303 | 0.001202 |
| node_handle_test.test | RUN | 0.142306 | 1.207290 | 0.419184 | 0.001210 | 0.001294 | 0.001148 |
| node_allocator_test.test | RUN | 2.411229 | 12.776046 | 9.621618 | 0.009455 | 0.009403 | 0.009055 |
| new_delete_resource_test.test | RUN | 0.170712 | 0.718868 | 0.566569 | 0.001841 | 0.002091 | 0.001735 |
| nest_test.test | RUN | 0.493893 | 3.363152 | 2.041057 | 0.001242 | 0.001533 | 0.001338 |
| nest_api_test.test | RUN | 0.830099 | 6.428868 | 3.860161 | 0.002797 | 0.002547 | 0.002390 |
| monotonic_buffer_resource_test.test | RUN | 0.160158 | 1.312313 | 0.583587 | 0.001177 | 0.001342 | 0.001203 |
| memory_resource_test.test | RUN | 0.105318 | 0.361842 | 0.333426 | 0.001402 | 0.001730 | 0.001151 |
| map_test.test | RUN | 4.326386 | 21.671385 | 19.829652 | 0.010742 | 0.010402 | 0.009619 |
| list_test.test | RUN | 2.205092 | 11.059614 | 8.423165 | 0.023205 | 0.022820 | 0.022261 |
| is_constructible_test.test | RUN | 0.064859 | 0.129301 | 0.187599 | 0.000528 | 0.000566 | 0.001244 |
| insert_vs_emplace_test.test | RUN | 0.209805 | 0.856473 | 1.120955 | 0.001394 | 0.001290 | 0.001230 |
| hub_uses_allocator_test.test | RUN | 0.231476 | 0.728492 | 0.783464 | 0.001415 | 0.001324 | 0.001211 |
| hub_stability_test.test | RUN | 0.524063 | 3.461695 | 2.841818 | 0.001540 | 0.001577 | 0.001407 |
| hub_sort_test.test | RUN | 0.336504 | 1.565364 | 1.321780 | 0.519029 | 0.546681 | 0.507208 |
| hub_pocxx_test.test | RUN | 0.288686 | 1.845561 | 0.975465 | 0.001201 | 0.001286 | 0.001151 |
| hub_new_extended_alignment_test.test | RUN | 0.160631 | 0.552590 | 0.510628 | 0.001327 | 0.001490 | 0.001062 |
| hub_exception_safety_test.test | RUN | 0.616132 | 4.443562 | 2.719639 | 0.064439 | 0.070432 | 0.056386 |
| hub_empty_sort_test.test | RUN | 0.176841 | 0.493631 | 0.585410 | 0.001274 | 0.001365 | 0.001108 |
| hub_api_test.test | RUN | 2.055163 | 17.598420 | 9.009549 | 0.003613 | 0.003442 | 0.003055 |
| global_resource_test.test | RUN | 0.097953 | 0.335427 | 0.308155 | 0.001282 | 0.001327 | 0.001249 |
| flat_tree_test.test | RUN | 4.024721 | 27.579770 | 17.492840 | 0.001277 | 0.001387 | 0.001233 |
| flat_set_test.test | RUN | 5.051269 | 34.629550 | 22.554842 | 0.007626 | 0.006830 | 0.006835 |
| flat_set_adaptor_test.test | RUN | 3.749640 | 30.390199 | 17.524329 | 0.007590 | 0.007082 | 0.006991 |
| flat_map_test.test | RUN | 8.168249 | 51.955911 | 36.978261 | 0.008678 | 0.008357 | 0.007429 |
| flat_map_adaptor_test.test | RUN | 5.153392 | 37.531449 | 25.859615 | 0.007990 | 0.007697 | 0.007340 |
| explicit_inst_vector_test.test | RUN | 0.789489 | 5.033864 | 3.841632 | 0.001267 | 0.001331 | 0.001290 |
| explicit_inst_string_test.test | RUN | 1.081092 | 9.050232 | 5.441285 | 0.001364 | 0.001269 | 0.001396 |
| explicit_inst_static_vector_test.test | RUN | 0.096408 | 0.324071 | 0.359836 | 0.001178 | 0.001346 | 0.001260 |
| explicit_inst_stable_vector_test.test | RUN | 0.629426 | 3.239110 | 2.492973 | 0.001384 | 0.001296 | 0.001194 |
| explicit_inst_small_vector_test.test | RUN | 0.523956 | 2.908249 | 2.260284 | 0.001340 | 0.001419 | 0.001088 |
| explicit_inst_slist_test.test | RUN | 0.395542 | 2.632512 | 1.775763 | 0.001241 | 0.001329 | 0.001091 |
| explicit_inst_set_test.test | RUN | 0.552951 | 3.010289 | 2.021531 | 0.001212 | 0.001365 | 0.001122 |
| explicit_inst_map_test.test | RUN | 0.606893 | 3.149519 | 2.206370 | 0.001228 | 0.001346 | 0.001146 |
| explicit_inst_list_test.test | RUN | 0.135664 | 0.724234 | 0.560445 | 0.001279 | 0.001288 | 0.001166 |
| explicit_inst_flat_set_test.test | RUN | 3.352460 | 22.969411 | 13.203252 | 0.001233 | 0.001325 | 0.001267 |
| explicit_inst_flat_map_test.test | RUN | 3.591270 | 24.077157 | 14.863802 | 0.001067 | 0.001314 | 0.001208 |
| explicit_inst_devector_test.test | RUN | 0.436192 | 2.820897 | 1.871567 | 0.001193 | 0.001367 | 0.001214 |
| explicit_inst_deque_test.test | RUN | 0.435265 | 3.069706 | 2.041186 | 0.001284 | 0.001281 | 0.001056 |
| devector_test.test | RUN | 6.120392 | 34.723592 | 24.308573 | 0.003182 | 0.003072 | 0.003777 |
| devector_options_test.test | RUN | 0.273106 | 1.687305 | 1.025513 | 0.001520 | 0.001590 | 0.001388 |
| deque_test.test | RUN | 4.305528 | 23.808112 | 17.158441 | 0.434936 | 0.361657 | 0.435304 |
| deque_options_test.test | RUN | 0.201377 | 0.611086 | 0.744632 | 0.001444 | 0.001399 | 0.001346 |
| copy_move_algo_test.test | RUN | 0.188349 | 0.716806 | 0.655218 | 0.001788 | 0.001447 | 0.001828 |
| common_iterator_test.test | RUN | 0.013210 | 0.035523 | 0.036698 | 0.000531 | 0.000476 | 0.001170 |
| boost_iterator_comp_test.test | RUN | 0.271461 | 0.869555 | 0.993943 | 0.001282 | 0.001262 | 0.001139 |
| allocator_traits_test.test | RUN | 0.154819 | 0.376624 | 0.465590 | 0.001202 | 0.001367 | 0.001167 |
| alloc_full_test.test | RUN | 0.181474 | 0.794503 | 0.684366 | 0.004181 | 0.004000 | 0.003907 |
| alloc_basic_test.test | RUN | 0.152640 | 0.569021 | 0.501814 | 0.001246 | 0.001565 | 0.001324 |
| adaptive_pool_test.test | RUN | 2.411108 | 13.543333 | 9.530510 | 0.012367 | 0.011330 | 0.012141 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.011× | 1.013×, 1.010× | 1.013× |
| clang | 1.075× | 1.071×, 1.078× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.009033s | 0.008110s | 0.009175s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000830s | 0.000828s | 0.000818s | byte equality observed |
| alloc_full_test.test | 8 | 0.002783s | 0.002793s | 0.002961s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000775s | 0.000758s | 0.000774s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000791s | 0.000766s | 0.000779s | byte equality observed |
| common_iterator_test.test | 10 | 0.000371s | 0.000373s | 0.000794s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001194s | 0.000909s | 0.001019s | byte equality observed |
| deque_options_test.test | 10 | 0.000853s | 0.000835s | 0.000860s | byte equality observed |
| deque_test.test | 1 | 0.371037s | 0.370086s | 0.445734s | byte equality observed |
| devector_options_test.test | 10 | 0.000902s | 0.000841s | 0.000845s | byte equality observed |
| devector_test.test | 5 | 0.002888s | 0.002800s | 0.003674s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000726s | 0.000751s | 0.000746s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000723s | 0.000746s | 0.000760s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000741s | 0.000746s | 0.000747s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000723s | 0.000758s | 0.000741s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000738s | 0.000735s | 0.000749s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000741s | 0.000742s | 0.000759s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000753s | 0.000746s | 0.000751s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000757s | 0.000726s | 0.000763s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000746s | 0.000737s | 0.000753s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000752s | 0.000739s | 0.000754s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000728s | 0.000707s | 0.000750s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000748s | 0.000724s | 0.000746s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000743s | 0.000728s | 0.000763s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005692s | 0.005357s | 0.005474s | byte equality observed |
| flat_map_test.test | 4 | 0.006180s | 0.005720s | 0.005588s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005523s | 0.005046s | 0.005393s | byte equality observed |
| flat_set_test.test | 4 | 0.005476s | 0.004837s | 0.005233s | byte equality observed |
| flat_tree_test.test | 10 | 0.000744s | 0.000737s | 0.000760s | byte equality observed |
| global_resource_test.test | 10 | 0.000771s | 0.000766s | 0.000783s | byte equality observed |
| hub_api_test.test | 8 | 0.002563s | 0.002236s | 0.002204s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000754s | 0.000737s | 0.000764s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.051601s | 0.055200s | 0.057127s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000785s | 0.000798s | 0.000831s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000809s | 0.000797s | 0.000787s | byte equality observed |
| hub_sort_test.test | 1 | 0.428642s | 0.438639s | 0.417268s | byte equality observed |
| hub_stability_test.test | 10 | 0.000973s | 0.000975s | 0.001018s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000762s | 0.000769s | 0.000763s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000774s | 0.000777s | 0.000776s | byte equality observed |
| is_constructible_test.test | 10 | 0.000359s | 0.000357s | 0.000734s | byte equality observed |
| list_test.test | 2 | 0.015409s | 0.015520s | 0.016091s | byte equality observed |
| map_test.test | 3 | 0.007608s | 0.007339s | 0.007282s | byte equality observed |
| memory_resource_test.test | 10 | 0.000781s | 0.000777s | 0.000770s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000775s | 0.000771s | 0.000775s | byte equality observed |
| nest_api_test.test | 10 | 0.001644s | 0.001661s | 0.001666s | byte equality observed |
| nest_test.test | 10 | 0.000798s | 0.000804s | 0.000795s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001123s | 0.001125s | 0.001150s | byte equality observed |
| node_allocator_test.test | 3 | 0.006630s | 0.006580s | 0.006696s | byte equality observed |
| node_handle_test.test | 10 | 0.000777s | 0.000779s | 0.000770s | byte equality observed |
| null_iterators_test.test | 10 | 0.000767s | 0.000759s | 0.000761s | byte equality observed |
| pair_test.test | 10 | 0.000766s | 0.000757s | 0.000755s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000754s | 0.000736s | 0.000755s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000758s | 0.000752s | 0.000759s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000750s | 0.000741s | 0.000759s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000760s | 0.000729s | 0.000750s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000747s | 0.000747s | 0.000747s | byte equality observed |
| pmr_list_test.test | 10 | 0.000756s | 0.000735s | 0.000752s | byte equality observed |
| pmr_map_test.test | 10 | 0.000759s | 0.000724s | 0.000761s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000756s | 0.000746s | 0.000765s | byte equality observed |
| pmr_set_test.test | 10 | 0.000758s | 0.000738s | 0.000764s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000759s | 0.000740s | 0.000761s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000754s | 0.000742s | 0.000758s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000773s | 0.000754s | 0.000767s | byte equality observed |
| pmr_string_test.test | 10 | 0.000364s | 0.000359s | 0.000759s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000355s | 0.000363s | 0.000801s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000774s | 0.000775s | 0.000846s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000775s | 0.000771s | 0.000847s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000761s | 0.000763s | 0.000829s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000771s | 0.000768s | 0.000839s | byte equality observed |
| segtor_options_test.test | 10 | 0.000823s | 0.000808s | 0.000817s | byte equality observed |
| segtor_test.test | 1 | 0.456483s | 0.462878s | 0.498189s | byte equality observed |
| set_test.test | 2 | 0.010743s | 0.009516s | 0.010357s | byte equality observed |
| slist_test.test | 2 | 0.016152s | 0.015955s | 0.016133s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000851s | 0.000822s | 0.000847s | byte equality observed |
| small_vector_test.test | 7 | 0.001704s | 0.001580s | 0.002762s | byte equality observed |
| stable_vector_test.test | 1 | 0.027666s | 0.027921s | 0.028671s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000801s | 0.000773s | 0.000819s | byte equality observed |
| static_vector_test.test | 10 | 0.001069s | 0.000994s | 0.001029s | byte equality observed |
| string_options_test.test | 10 | 0.000789s | 0.000794s | 0.000792s | byte equality observed |
| string_test.test | 3 | 0.009217s | 0.008995s | 0.009345s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000768s | 0.000750s | 0.000775s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000797s | 0.000805s | 0.000797s | byte equality observed |
| throw_exception_test.test | 10 | 0.000738s | 0.000727s | 0.000742s | byte equality observed |
| tree_test.test | 10 | 0.000743s | 0.000753s | 0.000725s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000787s | 0.000787s | 0.000791s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000738s | 0.000746s | 0.000741s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000352s | 0.000354s | 0.000734s | byte equality observed |
| vector_options_test.test | 10 | 0.000859s | 0.000851s | 0.000862s | byte equality observed |
| vector_test.test | 5 | 0.002975s | 0.002971s | 0.003989s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
