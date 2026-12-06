# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.916808 | 30.323913 | 25.655221 | 0.004353 | 0.004362 | 0.006531 |
| vector_options_test.test | RUN | 0.264882 | 1.312709 | 1.044893 | 0.001463 | 0.001557 | 0.001827 |
| uses_allocator_test.test | RUN | 0.045032 | 0.099377 | 0.127075 | 0.000507 | 0.000517 | 0.001499 |
| uses_allocator_construction_test.test | RUN | 0.135901 | 0.386397 | 0.460799 | 0.001275 | 0.001440 | 0.001556 |
| unsynchronized_pool_resource_test.test | RUN | 0.181939 | 1.222920 | 0.612247 | 0.001291 | 0.001317 | 0.001493 |
| tree_test.test | RUN | 0.821511 | 4.598575 | 3.607978 | 0.001345 | 0.001653 | 0.001574 |
| throw_exception_test.test | RUN | 0.096354 | 0.251468 | 0.332143 | 0.001104 | 0.001300 | 0.001572 |
| synchronized_pool_resource_test.test | RUN | 0.179035 | 1.201687 | 0.598526 | 0.001350 | 0.001668 | 0.001565 |
| string_view_compat_test.test | RUN | 0.302176 | 2.448208 | 1.187585 | 0.001156 | 0.001593 | 0.001410 |
| string_test.test | RUN | 1.419118 | 9.374848 | 6.872914 | 0.014239 | 0.012834 | 0.013479 |
| string_options_test.test | RUN | 0.248765 | 1.981672 | 0.945761 | 0.001219 | 0.001715 | 0.002220 |
| static_vector_test.test | RUN | 1.457801 | 7.871278 | 6.911012 | 0.001698 | 0.002004 | 0.002106 |
| static_vector_options_test.test | RUN | 0.168200 | 0.507284 | 0.581017 | 0.001506 | 0.001688 | 0.001526 |
| stable_vector_test.test | RUN | 3.399541 | 16.811436 | 13.252339 | 0.031668 | 0.032385 | 0.032979 |
| small_vector_test.test | RUN | 2.197013 | 11.542057 | 9.546533 | 0.002748 | 0.002806 | 0.004596 |
| small_vector_options_test.test | RUN | 0.297623 | 1.352014 | 1.212837 | 0.001465 | 0.001660 | 0.001670 |
| slist_test.test | RUN | 2.044094 | 10.530811 | 8.466401 | 0.023425 | 0.022710 | 0.022030 |
| set_test.test | RUN | 3.140616 | 19.511302 | 15.594087 | 0.014235 | 0.013128 | 0.013781 |
| segtor_test.test | RUN | 3.988890 | 21.309702 | 17.271701 | 0.708680 | 0.742461 | 0.698487 |
| segtor_options_test.test | RUN | 0.194072 | 0.575015 | 0.723601 | 0.001316 | 0.001516 | 0.001488 |
| scoped_allocator_usage_test.test | RUN | 0.706167 | 3.102092 | 2.781594 | 0.001184 | 0.001456 | 0.001468 |
| scoped_allocator_adaptor_test.test | RUN | 0.297256 | 0.859767 | 1.160910 | 0.001208 | 0.001450 | 0.001442 |
| resource_adaptor_test.test | RUN | 0.153601 | 0.507688 | 0.538278 | 0.001266 | 0.001407 | 0.001445 |
| polymorphic_allocator_test.test | RUN | 0.131667 | 0.391848 | 0.458093 | 0.001166 | 0.001286 | 0.001420 |
| pmr_vector_test.test | RUN | 0.071210 | 0.148555 | 0.217352 | 0.000534 | 0.000606 | 0.001420 |
| pmr_string_test.test | RUN | 0.139780 | 0.308303 | 0.443319 | 0.000524 | 0.000618 | 0.001552 |
| pmr_stable_vector_test.test | RUN | 0.165123 | 0.523130 | 0.618131 | 0.001167 | 0.001429 | 0.001259 |
| pmr_small_vector_test.test | RUN | 0.085207 | 0.198074 | 0.286350 | 0.001283 | 0.001233 | 0.001528 |
| pmr_slist_test.test | RUN | 0.128478 | 0.713283 | 0.596079 | 0.001149 | 0.001185 | 0.001438 |
| pmr_set_test.test | RUN | 0.137196 | 0.352666 | 0.458436 | 0.001384 | 0.001345 | 0.001440 |
| pmr_nest_test.test | RUN | 0.104386 | 0.236823 | 0.280680 | 0.001118 | 0.001610 | 0.001576 |
| pmr_map_test.test | RUN | 0.147965 | 0.366226 | 0.435831 | 0.001138 | 0.001345 | 0.001468 |
| pmr_list_test.test | RUN | 0.094945 | 0.221248 | 0.287970 | 0.001176 | 0.001290 | 0.001493 |
| pmr_hub_test.test | RUN | 0.132140 | 0.309948 | 0.398599 | 0.001077 | 0.001329 | 0.001560 |
| pmr_flat_set_test.test | RUN | 0.101452 | 0.240813 | 0.336232 | 0.001228 | 0.001419 | 0.001504 |
| pmr_flat_map_test.test | RUN | 0.121719 | 0.283596 | 0.402271 | 0.001257 | 0.001214 | 0.001307 |
| pmr_devector_test.test | RUN | 0.085030 | 0.240717 | 0.287076 | 0.001153 | 0.001446 | 0.001356 |
| pmr_deque_test.test | RUN | 0.081154 | 0.205958 | 0.303623 | 0.001240 | 0.001545 | 0.001378 |
| pair_test.test | RUN | 0.199481 | 0.491295 | 0.622995 | 0.001246 | 0.001473 | 0.001706 |
| null_iterators_test.test | RUN | 0.319714 | 0.948489 | 1.084195 | 0.001321 | 0.001466 | 0.001538 |
| node_handle_test.test | RUN | 0.143285 | 1.238336 | 0.414390 | 0.001074 | 0.001538 | 0.001320 |
| node_allocator_test.test | RUN | 2.432890 | 13.025144 | 10.433541 | 0.008926 | 0.009162 | 0.009346 |
| new_delete_resource_test.test | RUN | 0.171195 | 0.731438 | 0.601736 | 0.001657 | 0.002268 | 0.002140 |
| nest_test.test | RUN | 0.459043 | 3.501395 | 2.220954 | 0.001230 | 0.001639 | 0.001482 |
| nest_api_test.test | RUN | 0.821457 | 6.617217 | 4.424941 | 0.002313 | 0.002539 | 0.002506 |
| monotonic_buffer_resource_test.test | RUN | 0.154691 | 1.347217 | 0.603324 | 0.001195 | 0.001406 | 0.001504 |
| memory_resource_test.test | RUN | 0.091607 | 0.367762 | 0.278194 | 0.001287 | 0.001540 | 0.001521 |
| map_test.test | RUN | 4.339862 | 22.092688 | 21.708719 | 0.010847 | 0.010505 | 0.010181 |
| list_test.test | RUN | 2.209326 | 11.495643 | 9.252910 | 0.021824 | 0.022385 | 0.022685 |
| is_constructible_test.test | RUN | 0.062620 | 0.127534 | 0.184598 | 0.000503 | 0.000659 | 0.001291 |
| insert_vs_emplace_test.test | RUN | 0.206061 | 0.873195 | 1.177784 | 0.001221 | 0.001329 | 0.001634 |
| hub_uses_allocator_test.test | RUN | 0.226130 | 0.744932 | 0.847587 | 0.001380 | 0.001424 | 0.001607 |
| hub_stability_test.test | RUN | 0.525131 | 3.550419 | 3.113009 | 0.001512 | 0.001795 | 0.001820 |
| hub_sort_test.test | RUN | 0.335073 | 1.580512 | 1.389988 | 0.524456 | 0.555416 | 0.523934 |
| hub_pocxx_test.test | RUN | 0.289930 | 1.878088 | 1.036224 | 0.001463 | 0.001602 | 0.001699 |
| hub_new_extended_alignment_test.test | RUN | 0.158359 | 0.522174 | 0.560429 | 0.001285 | 0.001496 | 0.001354 |
| hub_exception_safety_test.test | RUN | 0.614134 | 4.444849 | 2.974105 | 0.066574 | 0.073731 | 0.080654 |
| hub_empty_sort_test.test | RUN | 0.180500 | 0.509249 | 0.657465 | 0.001208 | 0.001570 | 0.001566 |
| hub_api_test.test | RUN | 2.064536 | 18.260127 | 10.081123 | 0.003709 | 0.003420 | 0.003355 |
| global_resource_test.test | RUN | 0.097261 | 0.338691 | 0.331117 | 0.001365 | 0.001587 | 0.001648 |
| flat_tree_test.test | RUN | 4.072809 | 27.993161 | 18.900286 | 0.001433 | 0.001503 | 0.001460 |
| flat_set_test.test | RUN | 5.067362 | 34.915325 | 24.005824 | 0.007578 | 0.006752 | 0.007285 |
| flat_set_adaptor_test.test | RUN | 3.788387 | 30.553298 | 19.041144 | 0.007522 | 0.007186 | 0.007413 |
| flat_map_test.test | RUN | 8.145999 | 52.484081 | 39.308381 | 0.008687 | 0.008109 | 0.007966 |
| flat_map_adaptor_test.test | RUN | 5.139875 | 37.662032 | 27.641115 | 0.007989 | 0.007741 | 0.007814 |
| explicit_inst_vector_test.test | RUN | 0.785028 | 5.072153 | 4.106706 | 0.001256 | 0.001439 | 0.001365 |
| explicit_inst_string_test.test | RUN | 1.072172 | 9.042501 | 5.761769 | 0.001245 | 0.001482 | 0.001439 |
| explicit_inst_static_vector_test.test | RUN | 0.096285 | 0.322292 | 0.375924 | 0.001127 | 0.001414 | 0.001462 |
| explicit_inst_stable_vector_test.test | RUN | 0.626994 | 3.197956 | 2.635590 | 0.001223 | 0.001460 | 0.001522 |
| explicit_inst_small_vector_test.test | RUN | 0.526076 | 2.924498 | 2.366230 | 0.001234 | 0.001356 | 0.001409 |
| explicit_inst_slist_test.test | RUN | 0.394912 | 2.638436 | 1.892362 | 0.001356 | 0.001250 | 0.001305 |
| explicit_inst_set_test.test | RUN | 0.553387 | 3.064209 | 2.167313 | 0.001257 | 0.001600 | 0.001364 |
| explicit_inst_map_test.test | RUN | 0.609708 | 3.213181 | 2.384237 | 0.001287 | 0.001349 | 0.001435 |
| explicit_inst_list_test.test | RUN | 0.134320 | 0.722593 | 0.586799 | 0.001303 | 0.001290 | 0.001394 |
| explicit_inst_flat_set_test.test | RUN | 3.351428 | 23.322263 | 14.183232 | 0.001220 | 0.001505 | 0.001420 |
| explicit_inst_flat_map_test.test | RUN | 3.633089 | 24.271772 | 15.827692 | 0.001177 | 0.001381 | 0.001513 |
| explicit_inst_devector_test.test | RUN | 0.431589 | 2.850289 | 1.960504 | 0.001279 | 0.001398 | 0.001512 |
| explicit_inst_deque_test.test | RUN | 0.440190 | 3.106200 | 2.187172 | 0.001262 | 0.001567 | 0.001473 |
| devector_test.test | RUN | 6.078172 | 37.899286 | 28.768902 | 0.003231 | 0.003173 | 0.004088 |
| devector_options_test.test | RUN | 0.268174 | 1.723492 | 1.131870 | 0.001644 | 0.001710 | 0.001463 |
| deque_test.test | RUN | 4.485538 | 22.235563 | 17.415147 | 0.449081 | 0.365010 | 0.437546 |
| deque_options_test.test | RUN | 0.199937 | 0.614093 | 0.788019 | 0.001296 | 0.001588 | 0.001499 |
| copy_move_algo_test.test | RUN | 0.188449 | 0.752699 | 0.661349 | 0.001575 | 0.001444 | 0.001468 |
| common_iterator_test.test | RUN | 0.013329 | 0.034252 | 0.035916 | 0.000509 | 0.000605 | 0.001348 |
| boost_iterator_comp_test.test | RUN | 0.273354 | 0.872350 | 1.002930 | 0.001221 | 0.001405 | 0.001367 |
| allocator_traits_test.test | RUN | 0.155200 | 0.360943 | 0.501068 | 0.001211 | 0.001377 | 0.001481 |
| alloc_full_test.test | RUN | 0.181997 | 0.817871 | 0.682837 | 0.003997 | 0.004048 | 0.004138 |
| alloc_basic_test.test | RUN | 0.152788 | 0.574086 | 0.532136 | 0.001297 | 0.001507 | 0.001554 |
| adaptive_pool_test.test | RUN | 2.408557 | 9.372180 | 7.144328 | 0.013145 | 0.008109 | 0.009151 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.013× | 1.008×, 1.018× | 1.000× |
| clang | 1.066× | 1.074×, 1.059× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.009071s | 0.008294s | 0.008958s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000831s | 0.000820s | 0.000828s | byte equality observed |
| alloc_full_test.test | 8 | 0.002738s | 0.002795s | 0.002885s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000794s | 0.000773s | 0.000793s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000815s | 0.000778s | 0.000804s | byte equality observed |
| common_iterator_test.test | 10 | 0.000376s | 0.000374s | 0.000802s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001191s | 0.000906s | 0.001023s | byte equality observed |
| deque_options_test.test | 10 | 0.000877s | 0.000842s | 0.000869s | byte equality observed |
| deque_test.test | 1 | 0.371331s | 0.372053s | 0.443512s | byte equality observed |
| devector_options_test.test | 10 | 0.000905s | 0.000861s | 0.000868s | byte equality observed |
| devector_test.test | 5 | 0.002899s | 0.002820s | 0.003644s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000746s | 0.000753s | 0.000729s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000738s | 0.000712s | 0.000747s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000745s | 0.000733s | 0.000750s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000749s | 0.000749s | 0.000756s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000742s | 0.000725s | 0.000732s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000762s | 0.000731s | 0.000739s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000747s | 0.000744s | 0.000747s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000741s | 0.000743s | 0.000745s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000748s | 0.000741s | 0.000746s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000755s | 0.000741s | 0.000747s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000750s | 0.000717s | 0.000747s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000757s | 0.000752s | 0.000745s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000753s | 0.000749s | 0.000740s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005703s | 0.005436s | 0.005460s | byte equality observed |
| flat_map_test.test | 4 | 0.006210s | 0.005809s | 0.005537s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005542s | 0.005094s | 0.005355s | byte equality observed |
| flat_set_test.test | 4 | 0.005506s | 0.004915s | 0.005204s | byte equality observed |
| flat_tree_test.test | 10 | 0.000756s | 0.000772s | 0.000767s | byte equality observed |
| global_resource_test.test | 10 | 0.000777s | 0.000782s | 0.000773s | byte equality observed |
| hub_api_test.test | 8 | 0.002571s | 0.002287s | 0.002196s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000767s | 0.000762s | 0.000765s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.052605s | 0.058092s | 0.052723s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000824s | 0.000845s | 0.000794s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000822s | 0.000791s | 0.000783s | byte equality observed |
| hub_sort_test.test | 1 | 0.432472s | 0.444961s | 0.412797s | byte equality observed |
| hub_stability_test.test | 10 | 0.000971s | 0.000981s | 0.001027s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000771s | 0.000776s | 0.000765s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000788s | 0.000797s | 0.000787s | byte equality observed |
| is_constructible_test.test | 10 | 0.000357s | 0.000360s | 0.000728s | byte equality observed |
| list_test.test | 2 | 0.015500s | 0.015586s | 0.015990s | byte equality observed |
| map_test.test | 3 | 0.007634s | 0.007423s | 0.007240s | byte equality observed |
| memory_resource_test.test | 10 | 0.000777s | 0.000786s | 0.000788s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000784s | 0.000795s | 0.000787s | byte equality observed |
| nest_api_test.test | 10 | 0.001648s | 0.001671s | 0.001674s | byte equality observed |
| nest_test.test | 10 | 0.000797s | 0.000811s | 0.000810s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001158s | 0.001154s | 0.001153s | byte equality observed |
| node_allocator_test.test | 3 | 0.006678s | 0.006726s | 0.006699s | byte equality observed |
| node_handle_test.test | 10 | 0.000774s | 0.000790s | 0.000780s | byte equality observed |
| null_iterators_test.test | 10 | 0.000770s | 0.000786s | 0.000799s | byte equality observed |
| pair_test.test | 10 | 0.000772s | 0.000771s | 0.000779s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000749s | 0.000761s | 0.000751s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000766s | 0.000764s | 0.000750s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000735s | 0.000744s | 0.000733s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000736s | 0.000751s | 0.000736s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000724s | 0.000766s | 0.000753s | byte equality observed |
| pmr_list_test.test | 10 | 0.000728s | 0.000757s | 0.000772s | byte equality observed |
| pmr_map_test.test | 10 | 0.000731s | 0.000768s | 0.000764s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000728s | 0.000760s | 0.000757s | byte equality observed |
| pmr_set_test.test | 10 | 0.000738s | 0.000760s | 0.000751s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000726s | 0.000760s | 0.000733s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000716s | 0.000755s | 0.000740s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000721s | 0.000760s | 0.000764s | byte equality observed |
| pmr_string_test.test | 10 | 0.000358s | 0.000362s | 0.000794s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000354s | 0.000367s | 0.000799s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000779s | 0.000789s | 0.000849s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000764s | 0.000772s | 0.000856s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000771s | 0.000768s | 0.000853s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000776s | 0.000764s | 0.000863s | byte equality observed |
| segtor_options_test.test | 10 | 0.000822s | 0.000811s | 0.000817s | byte equality observed |
| segtor_test.test | 1 | 0.455727s | 0.463489s | 0.499895s | byte equality observed |
| set_test.test | 2 | 0.010788s | 0.009645s | 0.010331s | byte equality observed |
| slist_test.test | 2 | 0.016227s | 0.016190s | 0.016028s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000870s | 0.000848s | 0.000846s | byte equality observed |
| small_vector_test.test | 7 | 0.001721s | 0.001630s | 0.002770s | byte equality observed |
| stable_vector_test.test | 1 | 0.027796s | 0.028153s | 0.028645s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000839s | 0.000797s | 0.000828s | byte equality observed |
| static_vector_test.test | 10 | 0.001082s | 0.001019s | 0.001052s | byte equality observed |
| string_options_test.test | 10 | 0.000795s | 0.000813s | 0.000794s | byte equality observed |
| string_test.test | 3 | 0.009239s | 0.009030s | 0.009357s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000756s | 0.000771s | 0.000759s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000790s | 0.000809s | 0.000793s | byte equality observed |
| throw_exception_test.test | 10 | 0.000730s | 0.000725s | 0.000728s | byte equality observed |
| tree_test.test | 10 | 0.000744s | 0.000759s | 0.000736s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000792s | 0.000790s | 0.000788s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000740s | 0.000749s | 0.000743s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000357s | 0.000358s | 0.000726s | byte equality observed |
| vector_options_test.test | 10 | 0.000865s | 0.000872s | 0.000844s | byte equality observed |
| vector_test.test | 5 | 0.002988s | 0.002996s | 0.003960s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
