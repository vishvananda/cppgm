# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.959201 | 30.341465 | 24.714424 | 0.004765 | 0.004646 | 0.005434 |
| vector_options_test.test | RUN | 0.267137 | 1.324224 | 1.007900 | 0.001597 | 0.001824 | 0.001587 |
| uses_allocator_test.test | RUN | 0.045509 | 0.100393 | 0.121492 | 0.000520 | 0.000697 | 0.001316 |
| uses_allocator_construction_test.test | RUN | 0.136866 | 0.384415 | 0.426536 | 0.001185 | 0.001446 | 0.001231 |
| unsynchronized_pool_resource_test.test | RUN | 0.182995 | 1.224248 | 0.570941 | 0.001255 | 0.001460 | 0.001575 |
| tree_test.test | RUN | 0.851328 | 4.511199 | 3.476987 | 0.001255 | 0.001573 | 0.001236 |
| throw_exception_test.test | RUN | 0.096612 | 0.249684 | 0.300964 | 0.001213 | 0.001368 | 0.001433 |
| synchronized_pool_resource_test.test | RUN | 0.178091 | 1.222647 | 0.589859 | 0.001273 | 0.001444 | 0.001564 |
| string_view_compat_test.test | RUN | 0.304325 | 2.460556 | 1.154858 | 0.001254 | 0.001634 | 0.001369 |
| string_test.test | RUN | 1.449886 | 9.511082 | 6.422286 | 0.013751 | 0.012836 | 0.013244 |
| string_options_test.test | RUN | 0.250727 | 1.990541 | 0.902830 | 0.001325 | 0.001678 | 0.001330 |
| static_vector_test.test | RUN | 1.472592 | 7.947381 | 6.472410 | 0.001831 | 0.001759 | 0.001937 |
| static_vector_options_test.test | RUN | 0.171190 | 0.509422 | 0.550392 | 0.001451 | 0.001583 | 0.001457 |
| stable_vector_test.test | RUN | 3.480598 | 16.734519 | 12.677754 | 0.031824 | 0.032727 | 0.032898 |
| small_vector_test.test | RUN | 2.223205 | 11.633015 | 9.059340 | 0.002854 | 0.002616 | 0.005190 |
| small_vector_options_test.test | RUN | 0.309559 | 1.332896 | 1.171567 | 0.001499 | 0.001704 | 0.001581 |
| slist_test.test | RUN | 2.055928 | 10.489744 | 8.060424 | 0.022604 | 0.023180 | 0.022443 |
| set_test.test | RUN | 3.169564 | 19.378489 | 14.698520 | 0.014765 | 0.012939 | 0.013993 |
| segtor_test.test | RUN | 4.058636 | 21.129862 | 16.261380 | 0.706070 | 0.727396 | 0.713332 |
| segtor_options_test.test | RUN | 0.195065 | 0.597563 | 0.687517 | 0.001233 | 0.001387 | 0.001472 |
| scoped_allocator_usage_test.test | RUN | 0.724643 | 3.111184 | 2.650524 | 0.001287 | 0.001546 | 0.001486 |
| scoped_allocator_adaptor_test.test | RUN | 0.301561 | 0.867136 | 1.136166 | 0.001439 | 0.001385 | 0.001189 |
| resource_adaptor_test.test | RUN | 0.163423 | 0.503505 | 0.501282 | 0.001270 | 0.001507 | 0.001258 |
| polymorphic_allocator_test.test | RUN | 0.129885 | 0.391052 | 0.423083 | 0.001352 | 0.001580 | 0.001408 |
| pmr_vector_test.test | RUN | 0.076445 | 0.151740 | 0.211768 | 0.000483 | 0.000635 | 0.001305 |
| pmr_string_test.test | RUN | 0.142690 | 0.312557 | 0.404732 | 0.000537 | 0.000679 | 0.001276 |
| pmr_stable_vector_test.test | RUN | 0.173293 | 0.528413 | 0.604064 | 0.001306 | 0.001277 | 0.001233 |
| pmr_small_vector_test.test | RUN | 0.087655 | 0.205690 | 0.280590 | 0.001172 | 0.001648 | 0.001213 |
| pmr_slist_test.test | RUN | 0.132233 | 0.715217 | 0.600703 | 0.001326 | 0.001368 | 0.001534 |
| pmr_set_test.test | RUN | 0.143906 | 0.355412 | 0.445953 | 0.001480 | 0.001638 | 0.001155 |
| pmr_nest_test.test | RUN | 0.107696 | 0.238091 | 0.301202 | 0.001186 | 0.001447 | 0.001471 |
| pmr_map_test.test | RUN | 0.149842 | 0.358856 | 0.440461 | 0.001161 | 0.001310 | 0.001488 |
| pmr_list_test.test | RUN | 0.098346 | 0.225489 | 0.288348 | 0.001306 | 0.001354 | 0.001325 |
| pmr_hub_test.test | RUN | 0.136830 | 0.306364 | 0.365955 | 0.001336 | 0.001279 | 0.001358 |
| pmr_flat_set_test.test | RUN | 0.108595 | 0.241160 | 0.317381 | 0.001236 | 0.001478 | 0.001416 |
| pmr_flat_map_test.test | RUN | 0.130048 | 0.274825 | 0.373316 | 0.001243 | 0.001374 | 0.001384 |
| pmr_devector_test.test | RUN | 0.088573 | 0.243441 | 0.284034 | 0.001153 | 0.001191 | 0.001201 |
| pmr_deque_test.test | RUN | 0.082812 | 0.205294 | 0.284026 | 0.001391 | 0.001433 | 0.001278 |
| pair_test.test | RUN | 0.210915 | 0.493164 | 0.626144 | 0.001438 | 0.001462 | 0.001341 |
| null_iterators_test.test | RUN | 0.336832 | 0.957852 | 1.041700 | 0.001330 | 0.001454 | 0.001341 |
| node_handle_test.test | RUN | 0.145832 | 1.217631 | 0.426798 | 0.001320 | 0.001557 | 0.001292 |
| node_allocator_test.test | RUN | 2.481328 | 12.869608 | 9.915517 | 0.009447 | 0.009493 | 0.009478 |
| new_delete_resource_test.test | RUN | 0.177871 | 0.732243 | 0.597710 | 0.001938 | 0.002157 | 0.002046 |
| nest_test.test | RUN | 0.461709 | 3.480564 | 2.097744 | 0.001223 | 0.001586 | 0.001396 |
| nest_api_test.test | RUN | 0.838674 | 6.710410 | 4.222562 | 0.002617 | 0.002582 | 0.002440 |
| monotonic_buffer_resource_test.test | RUN | 0.161238 | 1.319470 | 0.606007 | 0.001188 | 0.001549 | 0.001414 |
| memory_resource_test.test | RUN | 0.107312 | 0.370395 | 0.344530 | 0.001342 | 0.001596 | 0.001489 |
| map_test.test | RUN | 4.356090 | 22.157166 | 20.906356 | 0.010770 | 0.010618 | 0.010113 |
| list_test.test | RUN | 2.225844 | 11.386326 | 8.762560 | 0.023076 | 0.022795 | 0.022024 |
| is_constructible_test.test | RUN | 0.065475 | 0.130512 | 0.193584 | 0.000559 | 0.000610 | 0.001291 |
| insert_vs_emplace_test.test | RUN | 0.213058 | 0.864174 | 1.123563 | 0.001456 | 0.001555 | 0.001331 |
| hub_uses_allocator_test.test | RUN | 0.233593 | 0.724918 | 0.802327 | 0.001216 | 0.001564 | 0.001380 |
| hub_stability_test.test | RUN | 0.534915 | 3.567243 | 2.922911 | 0.001530 | 0.001737 | 0.001601 |
| hub_sort_test.test | RUN | 0.336056 | 1.583753 | 1.355401 | 0.525585 | 0.558268 | 0.513596 |
| hub_pocxx_test.test | RUN | 0.292544 | 1.886602 | 0.995441 | 0.001440 | 0.001574 | 0.001434 |
| hub_new_extended_alignment_test.test | RUN | 0.161299 | 0.551834 | 0.519942 | 0.001459 | 0.001536 | 0.001376 |
| hub_exception_safety_test.test | RUN | 0.621205 | 4.496969 | 2.935600 | 0.063931 | 0.078063 | 0.070124 |
| hub_empty_sort_test.test | RUN | 0.181040 | 0.507716 | 0.602400 | 0.001523 | 0.001398 | 0.001248 |
| hub_api_test.test | RUN | 2.100594 | 18.073965 | 9.542252 | 0.003579 | 0.003666 | 0.003298 |
| global_resource_test.test | RUN | 0.100475 | 0.344269 | 0.318717 | 0.001364 | 0.001526 | 0.001228 |
| flat_tree_test.test | RUN | 4.072306 | 27.843004 | 17.975373 | 0.001341 | 0.001387 | 0.001258 |
| flat_set_test.test | RUN | 5.091004 | 35.336108 | 23.216182 | 0.007592 | 0.007127 | 0.007068 |
| flat_set_adaptor_test.test | RUN | 3.796909 | 31.075137 | 18.246523 | 0.007716 | 0.006848 | 0.007222 |
| flat_map_test.test | RUN | 8.228041 | 52.426941 | 38.217760 | 0.007861 | 0.008409 | 0.008028 |
| flat_map_adaptor_test.test | RUN | 5.185542 | 37.859336 | 26.890665 | 0.008082 | 0.007586 | 0.007646 |
| explicit_inst_vector_test.test | RUN | 0.799532 | 5.102768 | 3.965996 | 0.001371 | 0.001316 | 0.001216 |
| explicit_inst_string_test.test | RUN | 1.090954 | 9.079132 | 5.496239 | 0.001442 | 0.001278 | 0.001268 |
| explicit_inst_static_vector_test.test | RUN | 0.097123 | 0.331408 | 0.357894 | 0.001382 | 0.001327 | 0.001318 |
| explicit_inst_stable_vector_test.test | RUN | 0.646547 | 3.258945 | 2.481789 | 0.001294 | 0.001445 | 0.001282 |
| explicit_inst_small_vector_test.test | RUN | 0.523567 | 2.903540 | 2.334937 | 0.001248 | 0.001402 | 0.001421 |
| explicit_inst_slist_test.test | RUN | 0.405350 | 2.631653 | 1.811287 | 0.001214 | 0.001377 | 0.001281 |
| explicit_inst_set_test.test | RUN | 0.561893 | 3.047136 | 2.080779 | 0.001364 | 0.001442 | 0.001316 |
| explicit_inst_map_test.test | RUN | 0.624312 | 3.208511 | 2.310061 | 0.001269 | 0.001290 | 0.001195 |
| explicit_inst_list_test.test | RUN | 0.138828 | 0.729064 | 0.574168 | 0.001324 | 0.001611 | 0.001189 |
| explicit_inst_flat_set_test.test | RUN | 3.380332 | 23.326718 | 13.858285 | 0.001222 | 0.001427 | 0.001357 |
| explicit_inst_flat_map_test.test | RUN | 3.637916 | 24.437530 | 15.421702 | 0.001334 | 0.001558 | 0.001220 |
| explicit_inst_devector_test.test | RUN | 0.442000 | 2.888696 | 1.933029 | 0.001168 | 0.001330 | 0.001147 |
| explicit_inst_deque_test.test | RUN | 0.447856 | 3.121814 | 2.046517 | 0.001366 | 0.001652 | 0.001208 |
| devector_test.test | RUN | 6.672412 | 35.606781 | 25.459971 | 0.003201 | 0.003181 | 0.003853 |
| devector_options_test.test | RUN | 0.278690 | 1.708078 | 1.049024 | 0.001514 | 0.001597 | 0.001513 |
| deque_test.test | RUN | 3.859638 | 24.285418 | 17.924923 | 0.366192 | 0.363644 | 0.440748 |
| deque_options_test.test | RUN | 0.199381 | 0.597119 | 0.759514 | 0.001601 | 0.001485 | 0.001392 |
| copy_move_algo_test.test | RUN | 0.192898 | 0.726654 | 0.698560 | 0.001656 | 0.001744 | 0.001396 |
| common_iterator_test.test | RUN | 0.013955 | 0.036577 | 0.037890 | 0.000531 | 0.000610 | 0.001330 |
| boost_iterator_comp_test.test | RUN | 0.274005 | 0.878145 | 0.981658 | 0.001361 | 0.001293 | 0.001276 |
| allocator_traits_test.test | RUN | 0.157798 | 0.382553 | 0.470448 | 0.001143 | 0.001281 | 0.001272 |
| alloc_full_test.test | RUN | 0.183775 | 0.818702 | 0.665188 | 0.004070 | 0.004045 | 0.004040 |
| alloc_basic_test.test | RUN | 0.152880 | 0.576401 | 0.516369 | 0.001347 | 0.001556 | 0.001300 |
| adaptive_pool_test.test | RUN | 2.403560 | 13.885768 | 10.144795 | 0.008696 | 0.011832 | 0.012638 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.006× | 1.009×, 1.002× | 0.998× |
| clang | 1.065× | 1.068×, 1.061× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.009158s | 0.008305s | 0.009226s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000834s | 0.000809s | 0.000795s | byte equality observed |
| alloc_full_test.test | 7 | 0.002780s | 0.002725s | 0.002878s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000779s | 0.000773s | 0.000789s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000803s | 0.000810s | 0.000818s | byte equality observed |
| common_iterator_test.test | 10 | 0.000380s | 0.000382s | 0.000803s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001184s | 0.000921s | 0.001019s | byte equality observed |
| deque_options_test.test | 10 | 0.000856s | 0.000835s | 0.000860s | byte equality observed |
| deque_test.test | 1 | 0.373527s | 0.375094s | 0.444233s | byte equality observed |
| devector_options_test.test | 10 | 0.000901s | 0.000851s | 0.000854s | byte equality observed |
| devector_test.test | 5 | 0.002918s | 0.002835s | 0.003647s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000724s | 0.000715s | 0.000733s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000727s | 0.000698s | 0.000742s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000750s | 0.000716s | 0.000738s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000741s | 0.000712s | 0.000748s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000723s | 0.000709s | 0.000742s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000746s | 0.000702s | 0.000741s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000752s | 0.000708s | 0.000744s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000747s | 0.000709s | 0.000744s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000753s | 0.000715s | 0.000753s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000745s | 0.000709s | 0.000753s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000733s | 0.000701s | 0.000733s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000734s | 0.000714s | 0.000752s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000729s | 0.000721s | 0.000739s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005699s | 0.005375s | 0.005438s | byte equality observed |
| flat_map_test.test | 4 | 0.006223s | 0.005768s | 0.005558s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005554s | 0.005042s | 0.005354s | byte equality observed |
| flat_set_test.test | 4 | 0.005503s | 0.004844s | 0.005217s | byte equality observed |
| flat_tree_test.test | 10 | 0.000752s | 0.000733s | 0.000765s | byte equality observed |
| global_resource_test.test | 10 | 0.000761s | 0.000759s | 0.000765s | byte equality observed |
| hub_api_test.test | 8 | 0.002557s | 0.002251s | 0.002186s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000758s | 0.000733s | 0.000746s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.053470s | 0.057141s | 0.053599s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000839s | 0.000809s | 0.000828s | byte equality observed |
| hub_pocxx_test.test | 8 | 0.000814s | 0.000794s | 0.000785s | byte equality observed |
| hub_sort_test.test | 1 | 0.432496s | 0.442089s | 0.413586s | byte equality observed |
| hub_stability_test.test | 10 | 0.000982s | 0.000985s | 0.001021s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000774s | 0.000768s | 0.000775s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000767s | 0.000785s | 0.000785s | byte equality observed |
| is_constructible_test.test | 10 | 0.000357s | 0.000356s | 0.000741s | byte equality observed |
| list_test.test | 2 | 0.015690s | 0.015778s | 0.016189s | byte equality observed |
| map_test.test | 3 | 0.007642s | 0.007379s | 0.007286s | byte equality observed |
| memory_resource_test.test | 10 | 0.000771s | 0.000771s | 0.000773s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000781s | 0.000776s | 0.000781s | byte equality observed |
| nest_api_test.test | 10 | 0.001651s | 0.001664s | 0.001668s | byte equality observed |
| nest_test.test | 10 | 0.000792s | 0.000801s | 0.000806s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001146s | 0.001149s | 0.001151s | byte equality observed |
| node_allocator_test.test | 3 | 0.006688s | 0.006711s | 0.006748s | byte equality observed |
| node_handle_test.test | 10 | 0.000777s | 0.000775s | 0.000773s | byte equality observed |
| null_iterators_test.test | 10 | 0.000770s | 0.000770s | 0.000771s | byte equality observed |
| pair_test.test | 10 | 0.000771s | 0.000771s | 0.000762s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000754s | 0.000756s | 0.000759s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000758s | 0.000749s | 0.000745s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000743s | 0.000752s | 0.000761s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000748s | 0.000754s | 0.000753s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000755s | 0.000760s | 0.000769s | byte equality observed |
| pmr_list_test.test | 10 | 0.000747s | 0.000760s | 0.000753s | byte equality observed |
| pmr_map_test.test | 10 | 0.000755s | 0.000755s | 0.000777s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000750s | 0.000753s | 0.000757s | byte equality observed |
| pmr_set_test.test | 10 | 0.000738s | 0.000747s | 0.000748s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000749s | 0.000747s | 0.000757s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000746s | 0.000736s | 0.000751s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000758s | 0.000762s | 0.000770s | byte equality observed |
| pmr_string_test.test | 10 | 0.000360s | 0.000359s | 0.000788s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000357s | 0.000361s | 0.000811s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000757s | 0.000766s | 0.000821s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000778s | 0.000773s | 0.000809s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000772s | 0.000763s | 0.000815s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000774s | 0.000747s | 0.000855s | byte equality observed |
| segtor_options_test.test | 10 | 0.000815s | 0.000810s | 0.000841s | byte equality observed |
| segtor_test.test | 1 | 0.459021s | 0.464350s | 0.495734s | byte equality observed |
| set_test.test | 2 | 0.010805s | 0.009591s | 0.010375s | byte equality observed |
| slist_test.test | 2 | 0.016401s | 0.016279s | 0.016291s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000855s | 0.000831s | 0.000863s | byte equality observed |
| small_vector_test.test | 7 | 0.001717s | 0.001585s | 0.002773s | byte equality observed |
| stable_vector_test.test | 1 | 0.027687s | 0.027917s | 0.028717s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000828s | 0.000799s | 0.000826s | byte equality observed |
| static_vector_test.test | 10 | 0.001080s | 0.000974s | 0.001032s | byte equality observed |
| string_options_test.test | 10 | 0.000790s | 0.000777s | 0.000790s | byte equality observed |
| string_test.test | 3 | 0.009199s | 0.008950s | 0.009345s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000750s | 0.000741s | 0.000747s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000793s | 0.000781s | 0.000774s | byte equality observed |
| throw_exception_test.test | 10 | 0.000740s | 0.000749s | 0.000741s | byte equality observed |
| tree_test.test | 10 | 0.000746s | 0.000743s | 0.000739s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000789s | 0.000778s | 0.000781s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000751s | 0.000751s | 0.000730s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000354s | 0.000353s | 0.000723s | byte equality observed |
| vector_options_test.test | 10 | 0.000869s | 0.000864s | 0.000856s | byte equality observed |
| vector_test.test | 5 | 0.002996s | 0.002980s | 0.003940s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
