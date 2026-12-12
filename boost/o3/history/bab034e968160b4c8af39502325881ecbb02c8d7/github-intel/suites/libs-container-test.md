# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.970637 | 39.788484 | 30.692498 | 0.004655 | 0.006286 | 0.006400 |
| vector_options_test.test | RUN | 0.264885 | 1.460427 | 1.009469 | 0.001505 | 0.002856 | 0.001510 |
| uses_allocator_test.test | RUN | 0.043425 | 0.123398 | 0.129861 | 0.000546 | 0.000965 | 0.001332 |
| uses_allocator_construction_test.test | RUN | 0.135849 | 0.432817 | 0.455807 | 0.001424 | 0.002214 | 0.001299 |
| unsynchronized_pool_resource_test.test | RUN | 0.181789 | 1.380136 | 0.618524 | 0.001235 | 0.001842 | 0.002331 |
| tree_test.test | RUN | 0.836209 | 5.561072 | 5.063821 | 0.001355 | 0.002574 | 0.002425 |
| throw_exception_test.test | RUN | 0.099190 | 0.304624 | 0.347171 | 0.001290 | 0.002100 | 0.002206 |
| synchronized_pool_resource_test.test | RUN | 0.181467 | 1.372064 | 0.647226 | 0.001449 | 0.002860 | 0.001779 |
| string_view_compat_test.test | RUN | 0.305691 | 2.752825 | 1.247363 | 0.001354 | 0.002449 | 0.002374 |
| string_test.test | RUN | 1.440674 | 11.722166 | 8.769597 | 0.013351 | 0.014620 | 0.014367 |
| string_options_test.test | RUN | 0.251783 | 2.281374 | 1.579347 | 0.001182 | 0.002289 | 0.013665 |
| static_vector_test.test | RUN | 1.474668 | 10.066818 | 7.435204 | 0.001727 | 0.003665 | 0.002232 |
| static_vector_options_test.test | RUN | 0.171795 | 0.645933 | 0.596175 | 0.001424 | 0.002655 | 0.001634 |
| stable_vector_test.test | RUN | 3.451653 | 22.500532 | 15.112914 | 0.031393 | 0.034941 | 0.033888 |
| small_vector_test.test | RUN | 2.227310 | 16.054504 | 10.782339 | 0.002812 | 0.004368 | 0.004602 |
| small_vector_options_test.test | RUN | 0.304857 | 2.005796 | 1.266577 | 0.001418 | 0.003978 | 0.001726 |
| slist_test.test | RUN | 2.054607 | 14.350801 | 9.845041 | 0.022545 | 0.023972 | 0.023030 |
| set_test.test | RUN | 3.154181 | 27.355882 | 18.334719 | 0.014979 | 0.014487 | 0.014275 |
| segtor_test.test | RUN | 4.588389 | 27.927704 | 19.538843 | 0.691824 | 0.700448 | 0.715771 |
| segtor_options_test.test | RUN | 0.195925 | 0.779222 | 0.747597 | 0.001309 | 0.002478 | 0.001638 |
| scoped_allocator_usage_test.test | RUN | 0.721410 | 4.063940 | 3.261010 | 0.001206 | 0.003577 | 0.001780 |
| scoped_allocator_adaptor_test.test | RUN | 0.299862 | 1.249357 | 1.278271 | 0.001510 | 0.002650 | 0.001387 |
| resource_adaptor_test.test | RUN | 0.162294 | 0.660107 | 0.561330 | 0.001184 | 0.002456 | 0.002330 |
| polymorphic_allocator_test.test | RUN | 0.128574 | 0.498217 | 0.473635 | 0.001249 | 0.002574 | 0.001532 |
| pmr_vector_test.test | RUN | 0.072267 | 0.196999 | 0.246506 | 0.000490 | 0.001045 | 0.001461 |
| pmr_string_test.test | RUN | 0.143695 | 0.425615 | 0.448535 | 0.000522 | 0.001193 | 0.001899 |
| pmr_stable_vector_test.test | RUN | 0.169279 | 0.680271 | 0.646680 | 0.001159 | 0.002287 | 0.001880 |
| pmr_small_vector_test.test | RUN | 0.085867 | 0.265479 | 0.319712 | 0.001193 | 0.001962 | 0.001689 |
| pmr_slist_test.test | RUN | 0.131989 | 0.856947 | 0.638764 | 0.001134 | 0.002722 | 0.001604 |
| pmr_set_test.test | RUN | 0.139855 | 0.463798 | 0.464931 | 0.001240 | 0.002925 | 0.001871 |
| pmr_nest_test.test | RUN | 0.105507 | 0.326922 | 0.448867 | 0.001228 | 0.002574 | 0.002461 |
| pmr_map_test.test | RUN | 0.147342 | 0.483725 | 1.021598 | 0.000845 | 0.002462 | 0.001941 |
| pmr_list_test.test | RUN | 0.092714 | 0.294650 | 0.351731 | 0.001156 | 0.002962 | 0.002698 |
| pmr_hub_test.test | RUN | 0.134487 | 0.407915 | 0.445332 | 0.001109 | 0.002592 | 0.001747 |
| pmr_flat_set_test.test | RUN | 0.363157 | 0.330124 | 0.393746 | 0.003232 | 0.002394 | 0.002649 |
| pmr_flat_map_test.test | RUN | 0.365818 | 0.348288 | 0.458410 | 0.008050 | 0.002421 | 0.002146 |
| pmr_devector_test.test | RUN | 0.356276 | 0.301938 | 0.362951 | 0.001056 | 0.002194 | 0.003222 |
| pmr_deque_test.test | RUN | 0.081344 | 0.255730 | 0.377987 | 0.001361 | 0.002973 | 0.002548 |
| pair_test.test | RUN | 0.207895 | 0.659676 | 0.815817 | 0.001218 | 0.002658 | 0.001577 |
| null_iterators_test.test | RUN | 0.323750 | 1.291722 | 1.232053 | 0.001457 | 0.002574 | 0.001482 |
| node_handle_test.test | RUN | 0.143405 | 1.493765 | 0.469283 | 0.001210 | 0.002754 | 0.001209 |
| node_allocator_test.test | RUN | 2.600742 | 16.743203 | 12.271044 | 0.009441 | 0.011635 | 0.010722 |
| new_delete_resource_test.test | RUN | 0.176611 | 0.924761 | 0.629422 | 0.001815 | 0.003820 | 0.002110 |
| nest_test.test | RUN | 0.509957 | 4.149551 | 2.209217 | 0.009792 | 0.003009 | 0.002412 |
| nest_api_test.test | RUN | 1.431642 | 8.010175 | 5.908292 | 0.002326 | 0.004082 | 0.003393 |
| monotonic_buffer_resource_test.test | RUN | 0.179007 | 1.577562 | 0.627287 | 0.001136 | 0.002160 | 0.001602 |
| memory_resource_test.test | RUN | 0.104108 | 0.446928 | 0.374135 | 0.001385 | 0.002420 | 0.001770 |
| map_test.test | RUN | 4.315630 | 30.226966 | 26.192617 | 0.010804 | 0.012998 | 0.013301 |
| list_test.test | RUN | 2.196190 | 14.927945 | 11.488644 | 0.022631 | 0.023608 | 0.024315 |
| is_constructible_test.test | RUN | 0.064477 | 0.175177 | 0.247718 | 0.000463 | 0.001276 | 0.002190 |
| insert_vs_emplace_test.test | RUN | 0.209172 | 1.097025 | 1.281141 | 0.001229 | 0.003135 | 0.001432 |
| hub_uses_allocator_test.test | RUN | 0.229705 | 0.927655 | 0.847751 | 0.001184 | 0.002699 | 0.001566 |
| hub_stability_test.test | RUN | 0.527943 | 4.457156 | 3.122506 | 0.001575 | 0.003457 | 0.013034 |
| hub_sort_test.test | RUN | 0.332889 | 1.852374 | 1.486645 | 0.525376 | 0.733602 | 1.133489 |
| hub_pocxx_test.test | RUN | 0.304429 | 2.364475 | 1.547551 | 0.001216 | 0.002382 | 0.001578 |
| hub_new_extended_alignment_test.test | RUN | 0.153004 | 0.700906 | 0.605257 | 0.001224 | 0.003298 | 0.003253 |
| hub_exception_safety_test.test | RUN | 0.617183 | 5.614496 | 3.237716 | 0.066536 | 0.177267 | 0.216893 |
| hub_empty_sort_test.test | RUN | 0.184553 | 0.649616 | 0.686790 | 0.001283 | 0.002715 | 0.002721 |
| hub_api_test.test | RUN | 2.097464 | 29.068177 | 11.198631 | 0.003630 | 0.006184 | 0.004306 |
| global_resource_test.test | RUN | 0.098309 | 0.434908 | 0.371444 | 0.001385 | 0.003108 | 0.001723 |
| flat_tree_test.test | RUN | 4.120499 | 38.704846 | 21.177498 | 0.001198 | 0.003157 | 0.002213 |
| flat_set_test.test | RUN | 5.103332 | 49.990685 | 27.536898 | 0.007273 | 0.008712 | 0.008496 |
| flat_set_adaptor_test.test | RUN | 3.805128 | 43.462180 | 20.986380 | 0.007550 | 0.008619 | 0.008508 |
| flat_map_test.test | RUN | 8.330147 | 76.139701 | 45.004535 | 0.008902 | 0.011889 | 0.008964 |
| flat_map_adaptor_test.test | RUN | 5.257835 | 53.946099 | 31.083662 | 0.007854 | 0.010398 | 0.007333 |
| explicit_inst_vector_test.test | RUN | 0.791693 | 6.579872 | 4.535353 | 0.001247 | 0.003068 | 0.001556 |
| explicit_inst_string_test.test | RUN | 1.080377 | 11.480728 | 6.248653 | 0.001283 | 0.003187 | 0.002670 |
| explicit_inst_static_vector_test.test | RUN | 0.096206 | 0.412280 | 0.403415 | 0.001103 | 0.002688 | 0.002295 |
| explicit_inst_stable_vector_test.test | RUN | 0.635679 | 4.191137 | 2.960435 | 0.001440 | 0.002716 | 0.002880 |
| explicit_inst_small_vector_test.test | RUN | 0.525062 | 3.863383 | 2.881316 | 0.001118 | 0.003105 | 0.001788 |
| explicit_inst_slist_test.test | RUN | 0.396303 | 3.494868 | 2.255071 | 0.001270 | 0.002684 | 0.001718 |
| explicit_inst_set_test.test | RUN | 0.555057 | 4.418697 | 2.454862 | 0.001345 | 0.003118 | 0.001635 |
| explicit_inst_map_test.test | RUN | 0.621019 | 4.742785 | 2.655224 | 0.001334 | 0.003259 | 0.002104 |
| explicit_inst_list_test.test | RUN | 0.140709 | 1.001678 | 0.657664 | 0.001174 | 0.002575 | 0.002051 |
| explicit_inst_flat_set_test.test | RUN | 3.409620 | 33.211107 | 15.759509 | 0.001237 | 0.004606 | 0.001733 |
| explicit_inst_flat_map_test.test | RUN | 3.709805 | 34.821190 | 17.597567 | 0.001286 | 0.002944 | 0.002417 |
| explicit_inst_devector_test.test | RUN | 0.440670 | 3.684477 | 2.204331 | 0.001470 | 0.002803 | 0.003303 |
| explicit_inst_deque_test.test | RUN | 0.450125 | 4.104428 | 2.292269 | 0.001319 | 0.003653 | 0.001695 |
| devector_test.test | RUN | 7.040052 | 53.085927 | 36.179252 | 0.003059 | 0.005360 | 0.006367 |
| devector_options_test.test | RUN | 0.312199 | 2.265950 | 1.184220 | 0.001568 | 0.002875 | 0.003177 |
| deque_test.test | RUN | 4.798510 | 31.952817 | 24.416597 | 0.363956 | 0.364811 | 0.447686 |
| deque_options_test.test | RUN | 0.197913 | 0.878884 | 0.898320 | 0.001218 | 0.003870 | 0.001550 |
| copy_move_algo_test.test | RUN | 0.188644 | 0.986857 | 0.808149 | 0.001628 | 0.003781 | 0.003792 |
| common_iterator_test.test | RUN | 0.013254 | 0.052897 | 0.075191 | 0.000493 | 0.001331 | 0.002312 |
| boost_iterator_comp_test.test | RUN | 0.273004 | 1.271818 | 1.204866 | 0.001165 | 0.003012 | 0.002941 |
| allocator_traits_test.test | RUN | 0.154498 | 0.558215 | 0.585276 | 0.001187 | 0.003265 | 0.001972 |
| alloc_full_test.test | RUN | 0.186451 | 1.072746 | 0.836690 | 0.004120 | 0.006050 | 0.007422 |
| alloc_basic_test.test | RUN | 0.179176 | 0.788703 | 0.625086 | 0.001204 | 0.003270 | 0.003768 |
| adaptive_pool_test.test | RUN | 2.556010 | 13.736108 | 13.380148 | 0.008674 | 0.012099 | 0.015810 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.176×† | 1.292×, 1.060× | 0.967× |
| clang | 0.926×† | 1.009×, 0.842× | 0.982× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 2 | 0.010608s | 0.010522s | 0.009850s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000872s | 0.000941s | 0.000830s | byte equality observed |
| alloc_full_test.test | 6 | 0.003091s | 0.003344s | 0.003049s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000848s | 0.000897s | 0.000795s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000860s | 0.000880s | 0.000820s | byte equality observed |
| common_iterator_test.test | 10 | 0.000412s | 0.000426s | 0.000813s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001248s | 0.001011s | 0.001058s | byte equality observed |
| deque_options_test.test | 10 | 0.000915s | 0.000957s | 0.000861s | byte equality observed |
| deque_test.test | 1 | 0.374219s | 0.372207s | 0.444973s | byte equality observed |
| devector_options_test.test | 5 | 0.001014s | 0.001024s | 0.000866s | byte equality observed |
| devector_test.test | 3 | 0.003566s | 0.003475s | 0.003833s | byte equality observed |
| explicit_inst_deque_test.test | 9 | 0.000800s | 0.000810s | 0.000751s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000764s | 0.000845s | 0.000741s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000780s | 0.000828s | 0.000754s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000780s | 0.000866s | 0.000752s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000767s | 0.000812s | 0.000731s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000785s | 0.000825s | 0.000715s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000767s | 0.000823s | 0.000740s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000799s | 0.000852s | 0.000734s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000782s | 0.000832s | 0.000718s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000767s | 0.000844s | 0.000772s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000747s | 0.000796s | 0.000749s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000768s | 0.000842s | 0.000750s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000772s | 0.000817s | 0.000754s | byte equality observed |
| flat_map_adaptor_test.test | 3 | 0.006055s | 0.005827s | 0.005567s | byte equality observed |
| flat_map_test.test | 3 | 0.006751s | 0.006624s | 0.005959s | byte equality observed |
| flat_set_adaptor_test.test | 3 | 0.005922s | 0.005593s | 0.005515s | byte equality observed |
| flat_set_test.test | 3 | 0.005905s | 0.005445s | 0.005335s | byte equality observed |
| flat_tree_test.test | 10 | 0.000836s | 0.000895s | 0.000775s | byte equality observed |
| global_resource_test.test | 10 | 0.000828s | 0.000934s | 0.000797s | byte equality observed |
| hub_api_test.test | 6 | 0.002746s | 0.002569s | 0.002254s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000829s | 0.000875s | 0.000753s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.129226s | 0.181111s | 0.100213s | byte equality observed |
| hub_new_extended_alignment_test.test | 5 | 0.001313s | 0.001497s | 0.001069s | byte equality observed |
| hub_pocxx_test.test | 8 | 0.000915s | 0.001020s | 0.000840s | byte equality observed |
| hub_sort_test.test | 1 | 0.535390s | 0.646821s | 0.459000s | byte equality observed |
| hub_stability_test.test | 5 | 0.001339s | 0.001853s | 0.001104s | byte equality observed |
| hub_uses_allocator_test.test | 4 | 0.000844s | 0.000970s | 0.000809s | byte equality observed |
| insert_vs_emplace_test.test | 8 | 0.000868s | 0.000902s | 0.000816s | byte equality observed |
| is_constructible_test.test | 10 | 0.000389s | 0.000447s | 0.000775s | byte equality observed |
| list_test.test | 2 | 0.016346s | 0.017169s | 0.016488s | byte equality observed |
| map_test.test | 2 | 0.008278s | 0.008358s | 0.007674s | byte equality observed |
| memory_resource_test.test | 10 | 0.000888s | 0.000920s | 0.000843s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000856s | 0.000934s | 0.000824s | byte equality observed |
| nest_api_test.test | 7 | 0.001749s | 0.001894s | 0.001712s | byte equality observed |
| nest_test.test | 10 | 0.000880s | 0.000950s | 0.000821s | byte equality observed |
| new_delete_resource_test.test | 7 | 0.001492s | 0.001547s | 0.001299s | byte equality observed |
| node_allocator_test.test | 2 | 0.007728s | 0.007917s | 0.007314s | byte equality observed |
| node_handle_test.test | 10 | 0.000818s | 0.000993s | 0.000823s | byte equality observed |
| null_iterators_test.test | 10 | 0.000815s | 0.000868s | 0.000790s | byte equality observed |
| pair_test.test | 10 | 0.000798s | 0.000865s | 0.000776s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000782s | 0.000882s | 0.000762s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000788s | 0.000867s | 0.000788s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000810s | 0.000781s | 0.000744s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000791s | 0.000802s | 0.000748s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000790s | 0.000789s | 0.000734s | byte equality observed |
| pmr_list_test.test | 10 | 0.000790s | 0.000790s | 0.000733s | byte equality observed |
| pmr_map_test.test | 10 | 0.000772s | 0.000803s | 0.000748s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000793s | 0.000797s | 0.000768s | byte equality observed |
| pmr_set_test.test | 10 | 0.000790s | 0.000807s | 0.000754s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000796s | 0.000788s | 0.000798s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000785s | 0.000796s | 0.000749s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000801s | 0.000824s | 0.000784s | byte equality observed |
| pmr_string_test.test | 10 | 0.000386s | 0.000435s | 0.000762s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000387s | 0.000399s | 0.000745s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000900s | 0.000942s | 0.000802s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000830s | 0.000875s | 0.000879s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000820s | 0.000860s | 0.000878s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000823s | 0.000825s | 0.000838s | byte equality observed |
| segtor_options_test.test | 10 | 0.000867s | 0.000879s | 0.000842s | byte equality observed |
| segtor_test.test | 1 | 0.452826s | 0.462970s | 0.494195s | byte equality observed |
| set_test.test | 2 | 0.011756s | 0.011598s | 0.010857s | byte equality observed |
| slist_test.test | 1 | 0.017209s | 0.018121s | 0.016776s | byte equality observed |
| small_vector_options_test.test | 8 | 0.000992s | 0.001174s | 0.000976s | byte equality observed |
| small_vector_test.test | 5 | 0.001801s | 0.001959s | 0.002910s | byte equality observed |
| stable_vector_test.test | 1 | 0.028135s | 0.029064s | 0.028762s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000942s | 0.001066s | 0.000930s | byte equality observed |
| static_vector_test.test | 10 | 0.001157s | 0.001165s | 0.001091s | byte equality observed |
| string_options_test.test | 10 | 0.000836s | 0.000917s | 0.000822s | byte equality observed |
| string_test.test | 2 | 0.009643s | 0.009402s | 0.009480s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000833s | 0.000928s | 0.000824s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000883s | 0.000910s | 0.000827s | byte equality observed |
| throw_exception_test.test | 10 | 0.000800s | 0.000830s | 0.000746s | byte equality observed |
| tree_test.test | 10 | 0.000794s | 0.000864s | 0.000752s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000859s | 0.000887s | 0.000798s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000785s | 0.000809s | 0.000780s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000379s | 0.000412s | 0.000734s | byte equality observed |
| vector_options_test.test | 10 | 0.000937s | 0.001020s | 0.000861s | byte equality observed |
| vector_test.test | 4 | 0.003241s | 0.003391s | 0.004150s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
