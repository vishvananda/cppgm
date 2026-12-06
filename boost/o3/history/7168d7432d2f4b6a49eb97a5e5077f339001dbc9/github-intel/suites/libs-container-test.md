# libs/container/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| vector_test.test | RUN | 5.918028 | 29.555327 | 24.160926 | 0.004430 | 0.004501 | 0.005760 |
| vector_options_test.test | RUN | 0.257549 | 1.257976 | 0.987346 | 0.001407 | 0.001454 | 0.001354 |
| uses_allocator_test.test | RUN | 0.041761 | 0.098005 | 0.126709 | 0.000487 | 0.000513 | 0.001218 |
| uses_allocator_construction_test.test | RUN | 0.130505 | 0.380923 | 0.413259 | 0.001264 | 0.001328 | 0.001269 |
| unsynchronized_pool_resource_test.test | RUN | 0.174391 | 1.211514 | 0.564094 | 0.001308 | 0.001270 | 0.001224 |
| tree_test.test | RUN | 0.812564 | 4.382785 | 3.406547 | 0.001204 | 0.001379 | 0.001286 |
| throw_exception_test.test | RUN | 0.099274 | 0.242471 | 0.297754 | 0.001123 | 0.001177 | 0.001295 |
| synchronized_pool_resource_test.test | RUN | 0.175198 | 1.201693 | 0.573506 | 0.001430 | 0.001297 | 0.001331 |
| string_view_compat_test.test | RUN | 0.299608 | 2.367632 | 1.132815 | 0.001159 | 0.001287 | 0.001282 |
| string_test.test | RUN | 1.427502 | 9.228840 | 6.276593 | 0.014232 | 0.012667 | 0.013044 |
| string_options_test.test | RUN | 0.247536 | 1.915886 | 0.920388 | 0.001230 | 0.001482 | 0.001295 |
| static_vector_test.test | RUN | 1.442780 | 7.636781 | 6.297194 | 0.001736 | 0.001616 | 0.001619 |
| static_vector_options_test.test | RUN | 0.172594 | 0.484212 | 0.541166 | 0.001389 | 0.001327 | 0.001356 |
| stable_vector_test.test | RUN | 3.382488 | 16.236068 | 12.278343 | 0.031399 | 0.032234 | 0.033007 |
| small_vector_test.test | RUN | 2.198867 | 11.317143 | 8.709780 | 0.002760 | 0.002630 | 0.004347 |
| small_vector_options_test.test | RUN | 0.296329 | 1.292946 | 1.147121 | 0.001313 | 0.001266 | 0.001415 |
| slist_test.test | RUN | 2.016757 | 10.131117 | 7.775529 | 0.022541 | 0.023118 | 0.022276 |
| set_test.test | RUN | 3.121424 | 18.698663 | 14.363217 | 0.013937 | 0.012892 | 0.013503 |
| segtor_test.test | RUN | 3.972158 | 20.700790 | 15.865760 | 0.697536 | 0.736513 | 0.714168 |
| segtor_options_test.test | RUN | 0.194346 | 0.580598 | 0.694593 | 0.001376 | 0.001417 | 0.001410 |
| scoped_allocator_usage_test.test | RUN | 0.717154 | 2.971311 | 2.649446 | 0.001330 | 0.001207 | 0.001295 |
| scoped_allocator_adaptor_test.test | RUN | 0.295567 | 0.810817 | 1.116115 | 0.001230 | 0.001305 | 0.001203 |
| resource_adaptor_test.test | RUN | 0.154093 | 0.481578 | 0.501825 | 0.001269 | 0.001300 | 0.001231 |
| polymorphic_allocator_test.test | RUN | 0.127548 | 0.387528 | 0.422157 | 0.001227 | 0.001266 | 0.001176 |
| pmr_vector_test.test | RUN | 0.075715 | 0.143897 | 0.212999 | 0.000511 | 0.000474 | 0.001144 |
| pmr_string_test.test | RUN | 0.143831 | 0.303298 | 0.404822 | 0.000529 | 0.000516 | 0.001256 |
| pmr_stable_vector_test.test | RUN | 0.168150 | 0.513037 | 0.596834 | 0.001174 | 0.001232 | 0.001143 |
| pmr_small_vector_test.test | RUN | 0.089128 | 0.199673 | 0.255206 | 0.001270 | 0.001143 | 0.001123 |
| pmr_slist_test.test | RUN | 0.130426 | 0.696830 | 0.596052 | 0.001154 | 0.001195 | 0.000961 |
| pmr_set_test.test | RUN | 0.139805 | 0.343539 | 0.429352 | 0.001186 | 0.001163 | 0.001104 |
| pmr_nest_test.test | RUN | 0.105519 | 0.237232 | 0.293234 | 0.001102 | 0.001156 | 0.001280 |
| pmr_map_test.test | RUN | 0.145806 | 0.351580 | 0.428557 | 0.001111 | 0.001272 | 0.001271 |
| pmr_list_test.test | RUN | 0.092955 | 0.220606 | 0.275726 | 0.001126 | 0.001319 | 0.001255 |
| pmr_hub_test.test | RUN | 0.135885 | 0.300637 | 0.351176 | 0.001119 | 0.001184 | 0.001043 |
| pmr_flat_set_test.test | RUN | 0.102857 | 0.237510 | 0.309389 | 0.001220 | 0.001262 | 0.001158 |
| pmr_flat_map_test.test | RUN | 0.125322 | 0.266708 | 0.363361 | 0.001168 | 0.001245 | 0.001126 |
| pmr_devector_test.test | RUN | 0.086288 | 0.234712 | 0.275666 | 0.001144 | 0.001201 | 0.001149 |
| pmr_deque_test.test | RUN | 0.082389 | 0.197339 | 0.274174 | 0.001301 | 0.001266 | 0.001174 |
| pair_test.test | RUN | 0.205761 | 0.471311 | 0.604379 | 0.001393 | 0.001244 | 0.001159 |
| null_iterators_test.test | RUN | 0.318802 | 0.934072 | 1.014772 | 0.001272 | 0.001211 | 0.001131 |
| node_handle_test.test | RUN | 0.146426 | 1.207628 | 0.421685 | 0.001320 | 0.001432 | 0.001233 |
| node_allocator_test.test | RUN | 2.437166 | 12.481663 | 9.840066 | 0.008826 | 0.008920 | 0.008989 |
| new_delete_resource_test.test | RUN | 0.170897 | 0.711252 | 0.586574 | 0.001743 | 0.001774 | 0.001663 |
| nest_test.test | RUN | 0.463492 | 3.410388 | 2.124300 | 0.001239 | 0.001331 | 0.001244 |
| nest_api_test.test | RUN | 0.830920 | 6.595355 | 3.961016 | 0.002360 | 0.002483 | 0.002379 |
| monotonic_buffer_resource_test.test | RUN | 0.151600 | 1.320111 | 0.600154 | 0.001206 | 0.001331 | 0.001195 |
| memory_resource_test.test | RUN | 0.103336 | 0.359072 | 0.343124 | 0.001227 | 0.001333 | 0.001252 |
| map_test.test | RUN | 4.289220 | 21.337380 | 20.184947 | 0.010428 | 0.010148 | 0.009617 |
| list_test.test | RUN | 2.181451 | 10.879371 | 8.502888 | 0.020604 | 0.022226 | 0.021781 |
| is_constructible_test.test | RUN | 0.062885 | 0.128205 | 0.184401 | 0.000493 | 0.000521 | 0.001117 |
| insert_vs_emplace_test.test | RUN | 0.207004 | 0.856916 | 1.144956 | 0.001360 | 0.001299 | 0.001305 |
| hub_uses_allocator_test.test | RUN | 0.228281 | 0.720499 | 0.740089 | 0.001230 | 0.001410 | 0.001229 |
| hub_stability_test.test | RUN | 0.520004 | 3.467132 | 2.829734 | 0.001471 | 0.001624 | 0.001578 |
| hub_sort_test.test | RUN | 0.330951 | 1.542100 | 1.390037 | 0.518171 | 0.544406 | 0.502356 |
| hub_pocxx_test.test | RUN | 0.289794 | 1.841957 | 0.982288 | 0.001296 | 0.001352 | 0.001102 |
| hub_new_extended_alignment_test.test | RUN | 0.158419 | 0.553051 | 0.525663 | 0.001393 | 0.001393 | 0.001262 |
| hub_exception_safety_test.test | RUN | 0.611564 | 4.389161 | 2.902774 | 0.068383 | 0.063194 | 0.067791 |
| hub_empty_sort_test.test | RUN | 0.179420 | 0.495319 | 0.591243 | 0.001179 | 0.001412 | 0.001152 |
| hub_api_test.test | RUN | 2.049870 | 17.247325 | 9.338566 | 0.004394 | 0.003402 | 0.003102 |
| global_resource_test.test | RUN | 0.100062 | 0.332865 | 0.312742 | 0.001407 | 0.001375 | 0.001316 |
| flat_tree_test.test | RUN | 4.054353 | 27.295794 | 17.566233 | 0.001236 | 0.001460 | 0.001109 |
| flat_set_test.test | RUN | 5.063947 | 34.069280 | 22.965766 | 0.007434 | 0.006680 | 0.006869 |
| flat_set_adaptor_test.test | RUN | 3.761457 | 30.009545 | 17.720126 | 0.007425 | 0.007025 | 0.007138 |
| flat_map_test.test | RUN | 8.161279 | 51.333146 | 36.822093 | 0.008529 | 0.008227 | 0.007345 |
| flat_map_adaptor_test.test | RUN | 5.159955 | 37.344000 | 25.645843 | 0.007771 | 0.007366 | 0.007210 |
| explicit_inst_vector_test.test | RUN | 0.784777 | 5.033190 | 3.895259 | 0.001536 | 0.001355 | 0.001194 |
| explicit_inst_string_test.test | RUN | 1.071183 | 8.943754 | 5.592307 | 0.001173 | 0.001249 | 0.001088 |
| explicit_inst_static_vector_test.test | RUN | 0.094756 | 0.324735 | 0.386989 | 0.001179 | 0.001240 | 0.001350 |
| explicit_inst_stable_vector_test.test | RUN | 0.626784 | 3.168241 | 2.604241 | 0.001384 | 0.001230 | 0.001202 |
| explicit_inst_small_vector_test.test | RUN | 0.516572 | 2.872826 | 2.313808 | 0.001053 | 0.001174 | 0.001311 |
| explicit_inst_slist_test.test | RUN | 0.389652 | 2.619286 | 1.782874 | 0.001173 | 0.001408 | 0.001191 |
| explicit_inst_set_test.test | RUN | 0.545280 | 2.998025 | 2.080080 | 0.001250 | 0.001297 | 0.001169 |
| explicit_inst_map_test.test | RUN | 0.601705 | 3.123175 | 2.315702 | 0.001391 | 0.001342 | 0.001217 |
| explicit_inst_list_test.test | RUN | 0.139316 | 0.719257 | 0.595816 | 0.001128 | 0.001429 | 0.001209 |
| explicit_inst_flat_set_test.test | RUN | 3.346559 | 22.773118 | 13.469384 | 0.001273 | 0.001423 | 0.001266 |
| explicit_inst_flat_map_test.test | RUN | 3.584759 | 23.883374 | 14.980974 | 0.001173 | 0.001309 | 0.001172 |
| explicit_inst_devector_test.test | RUN | 0.432150 | 2.812107 | 1.862575 | 0.001174 | 0.001226 | 0.001103 |
| explicit_inst_deque_test.test | RUN | 0.436130 | 3.052021 | 2.015235 | 0.001500 | 0.001368 | 0.001138 |
| devector_test.test | RUN | 6.594603 | 37.555555 | 27.064169 | 0.003114 | 0.003001 | 0.003751 |
| devector_options_test.test | RUN | 0.274069 | 1.693248 | 1.091076 | 0.001510 | 0.001378 | 0.001356 |
| deque_test.test | RUN | 3.847703 | 19.091223 | 16.676899 | 0.364676 | 0.359966 | 0.435595 |
| deque_options_test.test | RUN | 0.190797 | 0.610450 | 0.729705 | 0.001153 | 0.001380 | 0.001288 |
| copy_move_algo_test.test | RUN | 0.187877 | 0.720185 | 0.662297 | 0.001684 | 0.001350 | 0.001387 |
| common_iterator_test.test | RUN | 0.013037 | 0.037049 | 0.037955 | 0.000504 | 0.000464 | 0.001166 |
| boost_iterator_comp_test.test | RUN | 0.266673 | 0.863278 | 1.017453 | 0.001206 | 0.001272 | 0.001195 |
| allocator_traits_test.test | RUN | 0.154909 | 0.376141 | 0.463139 | 0.001386 | 0.001473 | 0.001162 |
| alloc_full_test.test | RUN | 0.178818 | 0.815123 | 0.701466 | 0.004174 | 0.004009 | 0.004026 |
| alloc_basic_test.test | RUN | 0.147105 | 0.562226 | 0.503439 | 0.001218 | 0.001299 | 0.001235 |
| adaptive_pool_test.test | RUN | 2.320830 | 12.654987 | 6.534334 | 0.008549 | 0.008224 | 0.012147 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 1.005×, 1.002× | 0.999× |
| clang | 1.070× | 1.075×, 1.065× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adaptive_pool_test.test | 3 | 0.009151s | 0.008378s | 0.009191s | byte equality observed |
| alloc_basic_test.test | 10 | 0.000804s | 0.000826s | 0.000823s | byte equality observed |
| alloc_full_test.test | 8 | 0.002763s | 0.002746s | 0.002939s | byte equality observed |
| allocator_traits_test.test | 10 | 0.000787s | 0.000774s | 0.000784s | byte equality observed |
| boost_iterator_comp_test.test | 10 | 0.000807s | 0.000800s | 0.000809s | byte equality observed |
| common_iterator_test.test | 10 | 0.000373s | 0.000370s | 0.000783s | byte equality observed |
| copy_move_algo_test.test | 10 | 0.001200s | 0.000931s | 0.001024s | byte equality observed |
| deque_options_test.test | 10 | 0.000873s | 0.000872s | 0.000842s | byte equality observed |
| deque_test.test | 1 | 0.371931s | 0.369687s | 0.445356s | byte equality observed |
| devector_options_test.test | 10 | 0.000908s | 0.000854s | 0.000865s | byte equality observed |
| devector_test.test | 6 | 0.002875s | 0.002789s | 0.003629s | byte equality observed |
| explicit_inst_deque_test.test | 10 | 0.000727s | 0.000731s | 0.000721s | byte equality observed |
| explicit_inst_devector_test.test | 10 | 0.000718s | 0.000733s | 0.000716s | byte equality observed |
| explicit_inst_flat_map_test.test | 10 | 0.000734s | 0.000750s | 0.000718s | byte equality observed |
| explicit_inst_flat_set_test.test | 10 | 0.000729s | 0.000733s | 0.000721s | byte equality observed |
| explicit_inst_list_test.test | 10 | 0.000719s | 0.000717s | 0.000712s | byte equality observed |
| explicit_inst_map_test.test | 10 | 0.000731s | 0.000730s | 0.000718s | byte equality observed |
| explicit_inst_set_test.test | 10 | 0.000729s | 0.000740s | 0.000704s | byte equality observed |
| explicit_inst_slist_test.test | 10 | 0.000721s | 0.000727s | 0.000713s | byte equality observed |
| explicit_inst_small_vector_test.test | 10 | 0.000719s | 0.000725s | 0.000748s | byte equality observed |
| explicit_inst_stable_vector_test.test | 10 | 0.000720s | 0.000720s | 0.000723s | byte equality observed |
| explicit_inst_static_vector_test.test | 10 | 0.000724s | 0.000708s | 0.000720s | byte equality observed |
| explicit_inst_string_test.test | 10 | 0.000716s | 0.000718s | 0.000719s | byte equality observed |
| explicit_inst_vector_test.test | 10 | 0.000725s | 0.000720s | 0.000721s | byte equality observed |
| flat_map_adaptor_test.test | 4 | 0.005664s | 0.005339s | 0.005384s | byte equality observed |
| flat_map_test.test | 4 | 0.006137s | 0.005697s | 0.005499s | byte equality observed |
| flat_set_adaptor_test.test | 4 | 0.005492s | 0.004988s | 0.005287s | byte equality observed |
| flat_set_test.test | 4 | 0.005446s | 0.004802s | 0.005170s | byte equality observed |
| flat_tree_test.test | 10 | 0.000738s | 0.000735s | 0.000732s | byte equality observed |
| global_resource_test.test | 10 | 0.000756s | 0.000761s | 0.000761s | byte equality observed |
| hub_api_test.test | 8 | 0.002539s | 0.002219s | 0.002172s | byte equality observed |
| hub_empty_sort_test.test | 10 | 0.000745s | 0.000738s | 0.000744s | byte equality observed |
| hub_exception_safety_test.test | 1 | 0.050066s | 0.051899s | 0.051517s | byte equality observed |
| hub_new_extended_alignment_test.test | 10 | 0.000761s | 0.000745s | 0.000764s | byte equality observed |
| hub_pocxx_test.test | 10 | 0.000771s | 0.000775s | 0.000750s | byte equality observed |
| hub_sort_test.test | 1 | 0.425086s | 0.432298s | 0.410034s | byte equality observed |
| hub_stability_test.test | 10 | 0.000978s | 0.000988s | 0.000987s | byte equality observed |
| hub_uses_allocator_test.test | 10 | 0.000764s | 0.000771s | 0.000770s | byte equality observed |
| insert_vs_emplace_test.test | 10 | 0.000781s | 0.000788s | 0.000789s | byte equality observed |
| is_constructible_test.test | 10 | 0.000358s | 0.000361s | 0.000733s | byte equality observed |
| list_test.test | 2 | 0.015661s | 0.015699s | 0.016124s | byte equality observed |
| map_test.test | 3 | 0.007569s | 0.007312s | 0.007597s | byte equality observed |
| memory_resource_test.test | 10 | 0.000769s | 0.000779s | 0.000785s | byte equality observed |
| monotonic_buffer_resource_test.test | 10 | 0.000778s | 0.000787s | 0.000776s | byte equality observed |
| nest_api_test.test | 10 | 0.001639s | 0.001660s | 0.001661s | byte equality observed |
| nest_test.test | 10 | 0.000790s | 0.000800s | 0.000798s | byte equality observed |
| new_delete_resource_test.test | 10 | 0.001127s | 0.001135s | 0.001133s | byte equality observed |
| node_allocator_test.test | 3 | 0.006684s | 0.006617s | 0.006779s | byte equality observed |
| node_handle_test.test | 10 | 0.000773s | 0.000774s | 0.000767s | byte equality observed |
| null_iterators_test.test | 10 | 0.000773s | 0.000771s | 0.000783s | byte equality observed |
| pair_test.test | 10 | 0.000762s | 0.000769s | 0.000771s | byte equality observed |
| pmr_deque_test.test | 10 | 0.000757s | 0.000760s | 0.000752s | byte equality observed |
| pmr_devector_test.test | 10 | 0.000758s | 0.000753s | 0.000765s | byte equality observed |
| pmr_flat_map_test.test | 10 | 0.000760s | 0.000751s | 0.000751s | byte equality observed |
| pmr_flat_set_test.test | 10 | 0.000761s | 0.000751s | 0.000754s | byte equality observed |
| pmr_hub_test.test | 10 | 0.000753s | 0.000757s | 0.000772s | byte equality observed |
| pmr_list_test.test | 10 | 0.000752s | 0.000757s | 0.000740s | byte equality observed |
| pmr_map_test.test | 10 | 0.000756s | 0.000761s | 0.000728s | byte equality observed |
| pmr_nest_test.test | 10 | 0.000753s | 0.000765s | 0.000720s | byte equality observed |
| pmr_set_test.test | 10 | 0.000762s | 0.000768s | 0.000720s | byte equality observed |
| pmr_slist_test.test | 10 | 0.000753s | 0.000761s | 0.000733s | byte equality observed |
| pmr_small_vector_test.test | 10 | 0.000746s | 0.000757s | 0.000751s | byte equality observed |
| pmr_stable_vector_test.test | 10 | 0.000754s | 0.000771s | 0.000795s | byte equality observed |
| pmr_string_test.test | 10 | 0.000360s | 0.000365s | 0.000824s | byte equality observed |
| pmr_vector_test.test | 10 | 0.000361s | 0.000370s | 0.000827s | byte equality observed |
| polymorphic_allocator_test.test | 10 | 0.000773s | 0.000780s | 0.000815s | byte equality observed |
| resource_adaptor_test.test | 10 | 0.000776s | 0.000783s | 0.000843s | byte equality observed |
| scoped_allocator_adaptor_test.test | 10 | 0.000777s | 0.000776s | 0.000827s | byte equality observed |
| scoped_allocator_usage_test.test | 10 | 0.000784s | 0.000777s | 0.000856s | byte equality observed |
| segtor_options_test.test | 10 | 0.000824s | 0.000816s | 0.000813s | byte equality observed |
| segtor_test.test | 1 | 0.457473s | 0.462056s | 0.500813s | byte equality observed |
| set_test.test | 2 | 0.010636s | 0.009391s | 0.010244s | byte equality observed |
| slist_test.test | 2 | 0.016383s | 0.016106s | 0.016179s | byte equality observed |
| small_vector_options_test.test | 10 | 0.000838s | 0.000816s | 0.000815s | byte equality observed |
| small_vector_test.test | 7 | 0.001692s | 0.001596s | 0.002726s | byte equality observed |
| stable_vector_test.test | 1 | 0.027470s | 0.027786s | 0.028345s | byte equality observed |
| static_vector_options_test.test | 10 | 0.000803s | 0.000776s | 0.000798s | byte equality observed |
| static_vector_test.test | 10 | 0.001071s | 0.000983s | 0.001030s | byte equality observed |
| string_options_test.test | 10 | 0.000791s | 0.000791s | 0.000785s | byte equality observed |
| string_test.test | 3 | 0.009154s | 0.008924s | 0.009231s | byte equality observed |
| string_view_compat_test.test | 10 | 0.000764s | 0.000769s | 0.000748s | byte equality observed |
| synchronized_pool_resource_test.test | 10 | 0.000794s | 0.000790s | 0.000772s | byte equality observed |
| throw_exception_test.test | 10 | 0.000740s | 0.000729s | 0.000742s | byte equality observed |
| tree_test.test | 10 | 0.000747s | 0.000739s | 0.000734s | byte equality observed |
| unsynchronized_pool_resource_test.test | 10 | 0.000776s | 0.000786s | 0.000778s | byte equality observed |
| uses_allocator_construction_test.test | 10 | 0.000733s | 0.000734s | 0.000746s | byte equality observed |
| uses_allocator_test.test | 10 | 0.000348s | 0.000351s | 0.000714s | byte equality observed |
| vector_options_test.test | 10 | 0.000863s | 0.000858s | 0.000853s | byte equality observed |
| vector_test.test | 5 | 0.002960s | 0.002957s | 0.003908s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
