# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.283364 | 0.910083 | 1.510927 | 0.000869 | 0.001913 | 0.003386 |
| any.test | RUN | 0.268591 | 0.856120 | 1.384792 | 0.001250 | 0.002643 | 0.004688 |
| clear.test | RUN | 0.200822 | 0.786253 | 1.046052 | 0.001374 | 0.003660 | 0.003774 |
| copy.test | RUN | 0.155367 | 0.590320 | 0.852401 | 0.001302 | 0.002401 | 0.005337 |
| count.test | RUN | 0.191186 | 0.650894 | 1.018116 | 0.001410 | 0.002840 | 0.004710 |
| count_if.test | RUN | 0.176602 | 0.596409 | 0.891157 | 0.001220 | 0.002893 | 0.002164 |
| erase.test | RUN | 0.263812 | 1.111345 | 1.457394 | 0.001236 | 0.002817 | 0.004404 |
| erase_key.test | RUN | 0.255159 | 1.102835 | 1.426000 | 0.001203 | 0.002713 | 0.003213 |
| filter.test | RUN | 0.229063 | 0.912612 | 1.308500 | 0.001441 | 0.002955 | 0.004382 |
| filter_if.test | RUN | 0.257434 | 1.096565 | 1.562490 | 0.001232 | 0.001954 | 0.005394 |
| find.test | RUN | 0.222973 | 0.720032 | 1.217152 | 0.001175 | 0.002258 | 0.004608 |
| find_if.test | RUN | 0.208756 | 0.660371 | 1.093886 | 0.001124 | 0.002238 | 0.005542 |
| fold.test | RUN | 0.225910 | 0.842085 | 1.319502 | 0.001444 | 0.002661 | 0.005331 |
| for_each.test | RUN | 0.200809 | 0.747276 | 1.131995 | 0.001165 | 0.003423 | 0.004037 |
| insert.test | RUN | 0.298755 | 1.380215 | 1.931787 | 0.001334 | 0.003354 | 0.005820 |
| insert_range.test | RUN | 0.296255 | 1.407070 | 1.923566 | 0.001154 | 0.001938 | 0.005592 |
| iter_fold.test | RUN | 0.344482 | 1.338095 | 2.417941 | 0.001121 | 0.002886 | 0.003165 |
| move.test | RUN | 0.170558 | 0.592851 | 0.950152 | 0.001254 | 0.001736 | 0.005337 |
| none.test | RUN | 0.272110 | 0.865825 | 1.380436 | 0.001310 | 0.002758 | 0.003009 |
| pop_back.test | RUN | 0.270212 | 1.226413 | 1.706817 | 0.001053 | 0.003952 | 0.005148 |
| pop_front.test | RUN | 0.233147 | 0.957012 | 1.274865 | 0.001240 | 0.002896 | 0.003591 |
| push_back.test | RUN | 0.292676 | 1.406553 | 1.793307 | 0.001303 | 0.003663 | 0.004316 |
| push_front.test | RUN | 0.262594 | 1.144364 | 1.455720 | 0.001267 | 0.004328 | 0.004081 |
| remove.test | RUN | 0.284371 | 1.385037 | 1.868693 | 0.001330 | 0.003351 | 0.002725 |
| remove_if.test | RUN | 0.249434 | 1.142088 | 1.558231 | 0.000946 | 0.002142 | 0.001948 |
| replace.test | RUN | 0.251861 | 1.100156 | 1.154746 | 0.001218 | 0.002036 | 0.003982 |
| replace_if.test | RUN | 0.244844 | 1.059327 | 1.164766 | 0.001285 | 0.004834 | 0.003936 |
| reverse_fold.test | RUN | 0.378674 | 1.576454 | 2.634378 | 0.001434 | 0.003234 | 0.004478 |
| reverse_iter_fold.test | RUN | 0.386734 | 1.631193 | 2.804806 | 0.001268 | 0.002392 | 0.003850 |
| reverse.test | RUN | 0.246583 | 1.054184 | 1.437597 | 0.001172 | 0.003001 | 0.002988 |
| segmented_for_each.test | RUN | 0.412087 | 2.096913 | 3.333666 | 0.001548 | 0.002856 | 0.005186 |
| segmented_find.test | RUN | 0.257437 | 1.050648 | 1.744647 | 0.001142 | 0.002711 | 0.004597 |
| segmented_find_if.test | RUN | 0.253953 | 1.056271 | 1.803156 | 0.001300 | 0.004072 | 0.003837 |
| segmented_fold.test | RUN | 0.330218 | 1.467298 | 2.341022 | 0.001170 | 0.002934 | 0.005541 |
| transform.test | RUN | 0.256127 | 1.127917 | 1.728358 | 0.001250 | 0.003594 | 0.005046 |
| join.test | RUN | 0.187295 | 0.668511 | 1.133547 | 0.001966 | 0.003794 | 0.006032 |
| zip.test | RUN | 0.335789 | 1.310334 | 2.476440 | 0.001233 | 0.002769 | 0.007113 |
| zip2.test | RUN | 0.335549 | 1.251498 | 2.437604 | 0.001197 | 0.002646 | 0.003862 |
| zip_ignore.test | RUN | 0.247914 | 0.814576 | 1.485620 | 0.009166 | 0.002644 | 0.003756 |
| flatten.test | RUN | 0.253760 | 0.922863 | 1.459515 | 0.004549 | 0.003273 | 0.002362 |
| ticket-5490.test | COMPILE | 0.261213 | 0.370970 | 0.709624 | — | — | — |
| as_deque.test | RUN | 1.164126 | 0.953054 | 1.328350 | 0.001242 | 0.004078 | 0.006376 |
| as_list.test | RUN | 1.134133 | 1.160914 | 1.361762 | 0.001338 | 0.003961 | 0.006301 |
| as_map.test | RUN | 1.053328 | 1.186946 | 1.388366 | 0.001286 | 0.003057 | 0.003498 |
| as_map_assoc.test | RUN | 0.954721 | 1.123958 | 1.305104 | 0.001123 | 0.002941 | 0.004220 |
| as_set.test | RUN | 0.293903 | 1.373607 | 1.839833 | 0.001208 | 0.003382 | 0.003183 |
| as_vector.test | RUN | 0.261484 | 1.228469 | 1.547829 | 0.001336 | 0.001546 | 0.006471 |
| boost_tuple.test | RUN | 0.270890 | 1.186830 | 1.487659 | 0.001090 | 0.002532 | 0.003019 |
| boost_tuple_iterator.test | RUN | 0.178498 | 0.692860 | 0.954646 | 0.001139 | 0.002835 | 0.003212 |
| cons.test | RUN | 0.334571 | 1.343416 | 1.619219 | 0.001080 | 0.002477 | 0.004712 |
| convert_boost_tuple.test | RUN | 0.207246 | 0.961783 | 0.998233 | 0.001301 | 0.001606 | 0.003241 |
| convert_deque.test | RUN | 0.208893 | 0.936090 | 0.986134 | 0.001366 | 0.001628 | 0.003043 |
| convert_list.test | RUN | 0.208565 | 0.955908 | 1.045980 | 0.001107 | 0.001486 | 0.003678 |
| convert_std_pair.test | RUN | 0.265222 | 0.835003 | 1.045857 | 0.001130 | 0.001801 | 0.003228 |
| convert_std_tuple.test | RUN | 0.250832 | 0.794343 | 0.991816 | 0.001326 | 0.001725 | 0.003276 |
| convert_vector.test | RUN | 0.255138 | 0.797512 | 1.002907 | 0.001106 | 0.002388 | 0.003168 |
| filter_view.test | RUN | 0.281873 | 0.897176 | 1.267198 | 0.001108 | 0.002806 | 0.004534 |
| hash.test | RUN | 0.246790 | 0.868111 | 1.257311 | 0.001488 | 0.003800 | 0.003868 |
| io.test | RUN | 0.267820 | 1.293165 | 1.493350 | 0.000999 | 0.004153 | 0.003741 |
| iterator_range.test | RUN | 0.236833 | 0.961515 | 1.323238 | 0.001123 | 0.003234 | 0.002119 |
| joint_view.test | RUN | 0.327888 | 1.752926 | 2.120771 | 0.001246 | 0.002513 | 0.004432 |
| list_comparison.test | RUN | 0.181107 | 0.684413 | 1.017093 | 0.001280 | 0.003389 | 0.004358 |
| list_construction.test | RUN | 0.179605 | 0.655430 | 1.037452 | 0.001222 | 0.003130 | 0.003520 |
| list_copy.test | RUN | 0.273078 | 1.245062 | 1.665487 | 0.001095 | 0.002793 | 0.005198 |
| list_iterator.test | RUN | 0.173644 | 0.633089 | 0.858567 | 0.001110 | 0.002791 | 0.004846 |
| list_hash.test | RUN | 0.243374 | 1.297119 | 1.427188 | 0.001278 | 0.002496 | 0.004808 |
| list_make.test | RUN | 0.188273 | 0.730681 | 1.030443 | 0.001309 | 0.003415 | 0.004383 |
| list_misc.test | RUN | 0.246211 | 0.824071 | 1.459866 | 0.001122 | 0.002638 | 0.003397 |
| list_mutate.test | RUN | 0.167468 | 0.556372 | 0.895974 | 0.001006 | 0.002678 | 0.002643 |
| list_nest.test | RUN | 0.346697 | 1.659999 | 2.446504 | 0.001101 | 0.003621 | 0.004040 |
| list_tie.test | RUN | 0.176819 | 0.624343 | 0.999933 | 0.001288 | 0.002878 | 0.005502 |
| list_value_at.test | RUN | 0.172372 | 0.576124 | 0.902410 | 0.001506 | 0.003396 | 0.003477 |
| deque_comparison.test | RUN | 0.178773 | 0.675254 | 0.964288 | 0.001162 | 0.003247 | 0.002187 |
| deque_construction.test | RUN | 0.182528 | 0.743644 | 0.981912 | 0.001268 | 0.004086 | 0.003672 |
| deque_copy.test | RUN | 0.262556 | 1.269438 | 1.445642 | 0.001176 | 0.002026 | 0.004418 |
| deque_iterator.test | RUN | 0.185701 | 0.759794 | 0.839163 | 0.001142 | 0.002660 | 0.003285 |
| deque_hash.test | RUN | 0.246568 | 1.277245 | 1.317408 | 0.001156 | 0.003480 | 0.004458 |
| deque_is_constructible.test | COMPILE | 0.099253 | 0.284631 | 0.424334 | — | — | — |
| deque_make.test | RUN | 0.185360 | 0.719544 | 1.020802 | 0.001411 | 0.003121 | 0.004870 |
| deque_misc.test | RUN | 0.234771 | 0.861474 | 1.288834 | 0.001055 | 0.002302 | 0.003216 |
| deque_move.test | RUN | 0.181659 | 0.704135 | 1.020458 | 0.001357 | 0.002259 | 0.003768 |
| deque_mutate.test | RUN | 0.165921 | 0.560920 | 0.897532 | 0.001068 | 0.003486 | 0.003630 |
| deque_nest.test | RUN | 0.508360 | 2.936176 | 3.935527 | 0.001219 | 0.003472 | 0.006706 |
| deque_tie.test | RUN | 0.167277 | 0.597215 | 0.895366 | 0.001082 | 0.003730 | 0.003949 |
| deque_value_at.test | RUN | 0.167763 | 0.594583 | 0.825477 | 0.001155 | 0.003145 | 0.005820 |
| front_extended_deque.test | RUN | 0.244660 | 0.887381 | 1.270596 | 0.001171 | 0.004048 | 0.004316 |
| back_extended_deque.test | RUN | 0.245089 | 0.853197 | 1.136374 | 0.001107 | 0.002509 | 0.002149 |
| make_list.test | RUN | 0.183612 | 0.719597 | 0.828208 | 0.000839 | 0.002511 | 0.003253 |
| make_vector.test | RUN | 0.182032 | 0.708947 | 0.802024 | 0.001059 | 0.003844 | 0.003548 |
| map.test | RUN | 0.250373 | 1.190596 | 1.392835 | 0.001188 | 0.002985 | 0.003195 |
| map_comparison.test | RUN | 0.185298 | 0.735108 | 0.998740 | 0.001022 | 0.002520 | 0.005943 |
| map_construction.test | RUN | 0.187979 | 0.736195 | 0.989393 | 0.000963 | 0.003675 | 0.004875 |
| map_copy.test | RUN | 0.224510 | 0.911037 | 1.290384 | 0.001074 | 0.002851 | 0.003641 |
| map_misc.test | RUN | 0.228620 | 0.911369 | 1.275446 | 0.001071 | 0.002789 | 0.003808 |
| map_move.test | RUN | 0.183446 | 0.726949 | 0.962791 | 0.001228 | 0.002656 | 0.004060 |
| map_mutate.test | RUN | 0.167268 | 0.581496 | 0.835186 | 0.001272 | 0.002460 | 0.006148 |
| map_tie.test | RUN | 0.172074 | 0.603644 | 0.857878 | 0.001109 | 0.003345 | 0.005846 |
| nil.test | RUN | 0.119076 | 0.435329 | 0.603264 | 0.001305 | 0.002680 | 0.004657 |
| nview.test | RUN | 0.229221 | 0.882673 | 1.344126 | 0.001170 | 0.002623 | 0.004966 |
| reverse_view.test | RUN | 0.309593 | 1.422403 | 2.025016 | 0.001238 | 0.003543 | 0.005972 |
| segmented_iterator_range.test | RUN | 0.359305 | 1.675651 | 2.659453 | 0.001186 | 0.002707 | 0.004888 |
| set.test | RUN | 0.229716 | 0.897800 | 1.443036 | 0.001128 | 0.002181 | 0.004230 |
| single_view.test | RUN | 0.202945 | 0.778218 | 1.194982 | 0.001209 | 0.002352 | 0.004080 |
| std_pair.test | RUN | 0.268192 | 1.089855 | 1.590979 | 0.001232 | 0.003181 | 0.004326 |
| boost_array.test | RUN | 0.215641 | 0.735888 | 1.230866 | 0.001109 | 0.003572 | 0.006778 |
| array.test | RUN | 0.214735 | 0.749641 | 1.250476 | 0.001208 | 0.003186 | 0.004148 |
| std_array.test | RUN | 0.217562 | 0.756041 | 1.274818 | 0.001178 | 0.004453 | 0.004369 |
| tuple_comparison.test | RUN | 0.195524 | 0.801662 | 1.038954 | 0.001085 | 0.002629 | 0.003780 |
| tuple_construction.test | RUN | 0.195180 | 0.789080 | 1.025616 | 0.001153 | 0.003480 | 0.005240 |
| tuple_conversion.test | RUN | 0.439502 | 2.459092 | 3.617582 | 0.001058 | 0.002205 | 0.002538 |
| tuple_copy.test | RUN | 0.290159 | 1.352628 | 1.618731 | 0.001489 | 0.002337 | 0.006002 |
| tuple_element.test | RUN | 0.182282 | 0.636494 | 0.837808 | 0.001249 | 0.002415 | 0.004277 |
| tuple_make.test | RUN | 0.202609 | 0.750489 | 1.017228 | 0.001067 | 0.002889 | 0.003978 |
| tuple_misc.test | RUN | 0.252542 | 0.907737 | 1.325814 | 0.001116 | 0.002613 | 0.002821 |
| tuple_mutate.test | RUN | 0.175646 | 0.620952 | 0.915519 | 0.001349 | 0.002169 | 0.003621 |
| tuple_nest.test | RUN | 0.756742 | 5.572055 | 6.854869 | 0.001065 | 0.002354 | 0.002382 |
| tuple_hash.test | RUN | 0.254598 | 1.240187 | 1.238731 | 0.001213 | 0.002763 | 0.004036 |
| tuple_tie.test | RUN | 0.189751 | 0.643518 | 0.886324 | 0.001367 | 0.002479 | 0.002676 |
| tuple_traits__maybe_variadic.test | RUN | 0.202009 | 0.771262 | 0.898614 | 0.001337 | 0.003159 | 0.002858 |
| tuple_traits__no_variadic.test | RUN | 0.226190 | 0.854773 | 0.983832 | 0.001140 | 0.004116 | 0.006073 |
| transform_view.test | RUN | 0.306898 | 1.519114 | 1.678719 | 0.001218 | 0.002856 | 0.003412 |
| identity_view.test | RUN | 0.296143 | 1.393266 | 1.634405 | 0.001388 | 0.002143 | 0.003964 |
| vector_comparison.test | RUN | 0.184797 | 0.687297 | 0.906098 | 0.001244 | 0.003270 | 0.003472 |
| vector_construction.test | RUN | 0.184510 | 0.651794 | 0.850815 | 0.001050 | 0.002434 | 0.005497 |
| vector_conversion.test | RUN | 0.540927 | 3.053444 | 4.314228 | 0.001135 | 0.003316 | 0.002635 |
| vector_copy.test | RUN | 0.284629 | 1.267310 | 1.676393 | 0.001079 | 0.002200 | 0.002931 |
| vector_iterator.test | RUN | 0.175835 | 0.643651 | 0.849818 | 0.001104 | 0.003127 | 0.002913 |
| vector_make.test | RUN | 0.186196 | 0.646685 | 0.857758 | 0.001200 | 0.002274 | 0.001954 |
| vector_misc.test | RUN | 0.239702 | 0.780415 | 1.066959 | 0.001153 | 0.001978 | 0.002658 |
| vector_move.test | RUN | 0.187522 | 0.646648 | 0.817946 | 0.001121 | 0.002744 | 0.003272 |
| vector_mutate.test | RUN | 0.163725 | 0.537642 | 0.771173 | 0.001188 | 0.002512 | 0.002682 |
| vector_n.test | RUN | 0.204746 | 0.694079 | 0.983409 | 0.001408 | 0.003974 | 0.004106 |
| vector_nest.test | RUN | 0.784860 | 6.319243 | 6.744936 | 0.001466 | 0.002746 | 0.002935 |
| vector_hash.test | RUN | 0.242293 | 1.278687 | 1.148118 | 0.001171 | 0.002883 | 0.002767 |
| vector_tie.test | RUN | 0.172045 | 0.664703 | 0.813385 | 0.001266 | 0.002878 | 0.002605 |
| vector_traits__maybe_variadic.test | RUN | 0.196101 | 0.750827 | 0.872798 | 0.001172 | 0.003424 | 0.003712 |
| vector_traits__no_variadic.test | RUN | 0.209604 | 0.771845 | 0.886456 | 0.001156 | 0.003199 | 0.004862 |
| vector_value_at.test | RUN | 0.171338 | 0.578266 | 0.745646 | 0.001119 | 0.002841 | 0.002565 |
| zip_view.test | RUN | 0.368382 | 1.523372 | 2.258911 | 0.001308 | 0.002794 | 0.004015 |
| zip_view2.test | RUN | 0.286061 | 1.128814 | 1.637213 | 0.001172 | 0.016885 | 0.002382 |
| zip_view_ignore.test | RUN | 0.269801 | 1.017589 | 1.450644 | 0.000989 | 0.014659 | 0.002640 |
| repetitive_view.test | RUN | 0.462633 | 2.467242 | 2.662119 | 0.001502 | 0.002462 | 0.002986 |
| deduce_sequence.test | RUN | 0.221123 | 0.884061 | 0.968547 | 0.001229 | 0.003315 | 0.003739 |
| adapt_adt_named.test | RUN | 0.260308 | 1.072328 | 1.270861 | 0.001191 | 0.002440 | 0.003394 |
| adapt_adt_named_empty.test | RUN | 0.228158 | 0.866465 | 0.946589 | 0.001271 | 0.003286 | 0.003120 |
| adapt_adt.test | RUN | 0.295269 | 1.526360 | 1.390838 | 0.001320 | 0.002696 | 0.002270 |
| adapt_adt_empty.test | RUN | 0.225842 | 0.900345 | 0.924594 | 0.001216 | 0.002950 | 0.002959 |
| adapt_assoc_adt_named.test | RUN | 0.290529 | 1.176658 | 1.296926 | 0.001110 | 0.002106 | 0.002910 |
| adapt_assoc_adt_named_empty.test | RUN | 0.225500 | 0.886795 | 0.971112 | 0.001088 | 0.002053 | 0.004766 |
| adapt_assoc_adt.test | RUN | 0.300533 | 1.201539 | 1.382441 | 0.001239 | 0.002974 | 0.002382 |
| adapt_assoc_adt_empty.test | RUN | 0.224593 | 0.850441 | 1.002941 | 0.001444 | 0.001898 | 0.003285 |
| adapt_assoc_struct_named.test | RUN | 0.285143 | 1.155037 | 1.350506 | 0.001084 | 0.002938 | 0.002940 |
| adapt_assoc_struct_named_empty.test | RUN | 0.221998 | 0.885463 | 1.011709 | 0.001170 | 0.002864 | 0.004625 |
| adapt_assoc_struct.test | RUN | 0.263198 | 1.013737 | 1.260515 | 0.001071 | 0.002732 | 0.003690 |
| adapt_assoc_struct_empty.test | RUN | 0.225050 | 0.832858 | 0.988181 | 0.001321 | 0.002396 | 0.003330 |
| adapt_assoc_tpl_adt.test | RUN | 0.307091 | 1.169094 | 1.484220 | 0.001258 | 0.002474 | 0.002373 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.224798 | 0.809136 | 1.009016 | 0.001170 | 0.002505 | 0.002650 |
| adapt_assoc_tpl_struct.test | RUN | 0.252690 | 1.019899 | 1.182205 | 0.001257 | 0.002692 | 0.002713 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.225183 | 0.838197 | 1.008661 | 0.001286 | 0.002569 | 0.002493 |
| adapt_struct_named.test | RUN | 0.256240 | 1.086363 | 1.296178 | 0.001153 | 0.002444 | 0.002850 |
| adapt_struct_named_empty.test | RUN | 0.224052 | 0.858643 | 1.046691 | 0.001087 | 0.003840 | 0.002852 |
| adapt_struct.test | RUN | 0.281035 | 1.260053 | 1.464248 | 0.001192 | 0.002526 | 0.003667 |
| adapt_struct_empty.test | RUN | 0.224487 | 0.886137 | 1.040139 | 0.001347 | 0.002785 | 0.002714 |
| adapt_tpl_adt.test | RUN | 0.286392 | 1.445309 | 1.417709 | 0.001211 | 0.003666 | 0.003385 |
| adapt_tpl_adt_empty.test | RUN | 0.221301 | 0.866375 | 1.027784 | 0.000874 | 0.002349 | 0.004498 |
| adapt_tpl_struct.test | RUN | 0.247969 | 1.041519 | 1.134823 | 0.001273 | 0.002366 | 0.002907 |
| adapt_tpl_struct_empty.test | RUN | 0.229669 | 0.889451 | 1.038286 | 0.001228 | 0.002408 | 0.001792 |
| adt_attribute_proxy.test | RUN | 0.255797 | 0.888657 | 1.108602 | 0.001229 | 0.002583 | 0.004164 |
| define_struct.test | RUN | 0.317333 | 1.234254 | 1.458874 | 0.001179 | 0.001830 | 0.003004 |
| define_struct_empty.test | RUN | 0.268524 | 0.980677 | 1.191496 | 0.001185 | 0.003083 | 0.003192 |
| define_struct_move.test | RUN | 0.169412 | 0.535683 | 0.675413 | 0.001330 | 0.002781 | 0.004150 |
| define_struct_inline.test | RUN | 0.335632 | 1.454996 | 1.616522 | 0.001430 | 0.002718 | 0.002406 |
| define_struct_inline_empty.test | RUN | 0.272963 | 0.987573 | 1.162033 | 0.001142 | 0.003906 | 0.002815 |
| define_struct_inline_move.test | RUN | 0.164045 | 0.548447 | 0.658137 | 0.001146 | 0.002904 | 0.002544 |
| define_assoc_struct.test | RUN | 0.315489 | 1.183431 | 1.328574 | 0.001252 | 0.003229 | 0.002739 |
| define_assoc_struct_empty.test | RUN | 0.305015 | 0.976827 | 1.169866 | 0.001499 | 0.004041 | 0.003595 |
| define_assoc_struct_move.test | RUN | 0.195085 | 0.538558 | 0.673752 | 0.001290 | 0.002120 | 0.003327 |
| define_tpl_struct.test | RUN | 0.341836 | 1.158277 | 1.399791 | 0.001198 | 0.002926 | 0.003614 |
| define_tpl_struct_empty.test | RUN | 0.297490 | 0.978853 | 1.284864 | 0.001164 | 0.004328 | 0.004700 |
| define_tpl_struct_move.test | RUN | 0.188836 | 0.555761 | 0.748442 | 0.001730 | 0.002784 | 0.003695 |
| define_tpl_struct_inline.test | RUN | 0.342870 | 1.392645 | 1.779784 | 0.001514 | 0.002898 | 0.003822 |
| define_tpl_struct_inline_empty.test | RUN | 0.297893 | 1.006869 | 1.325936 | 0.001267 | 0.003129 | 0.003640 |
| define_tpl_struct_inline_move.test | RUN | 0.181267 | 0.566081 | 0.779736 | 0.001510 | 0.003671 | 0.005200 |
| define_assoc_tpl_struct.test | RUN | 0.362032 | 1.229407 | 1.580827 | 0.001538 | 0.004424 | 0.002873 |
| define_assoc_tpl_struct_empty.test | RUN | 0.302890 | 1.005988 | 1.250456 | 0.001514 | 0.002513 | 0.004232 |
| define_assoc_tpl_struct_move.test | RUN | 0.185373 | 0.572805 | 0.750413 | 0.001187 | 0.003885 | 0.002976 |
| std_tuple.test | RUN | 0.191456 | 0.648634 | 0.783424 | 0.001063 | 0.002751 | 0.003952 |
| std_tuple_iterator.test | RUN | 0.177073 | 0.664158 | 0.889555 | 0.001438 | 0.002538 | 0.003288 |
| ref_vector.test | RUN | 0.207877 | 0.658268 | 0.952256 | 0.001603 | 0.003388 | 0.004505 |
| flatten_view.test | RUN | 0.224461 | 0.830253 | 1.085846 | 0.001312 | 0.002778 | 0.001826 |
| github-159.test | COMPILE | 0.096497 | 0.284736 | 0.393552 | — | — | — |
| github-176.test | RUN | 0.214755 | 0.726416 | 0.906271 | 0.001113 | 0.003127 | 0.003350 |
| size.test | COMPILE | 0.171996 | 0.516937 | 0.744090 | — | — | — |
| fused.test | RUN | 0.236811 | 0.766354 | 1.011943 | 0.001424 | 0.002907 | 0.003720 |
| fused_function_object.test | RUN | 0.179412 | 0.576495 | 0.787085 | 0.001129 | 0.001910 | 0.002191 |
| fused_procedure.test | RUN | 0.227542 | 0.746146 | 1.005669 | 0.001230 | 0.004038 | 0.004005 |
| unfused.test | RUN | 0.180431 | 0.632148 | 0.867357 | 0.001136 | 0.002479 | 0.005137 |
| unfused_typed.test | RUN | 0.184521 | 0.658001 | 0.948106 | 0.001327 | 0.002236 | 0.003543 |
| make_fused.test | RUN | 0.239660 | 0.775337 | 1.144892 | 0.001181 | 0.002932 | 0.002745 |
| make_fused_function_object.test | RUN | 0.176603 | 0.575828 | 0.853114 | 0.001321 | 0.001840 | 0.004240 |
| make_fused_procedure.test | RUN | 0.226705 | 0.730039 | 1.128147 | 0.001418 | 0.003282 | 0.004870 |
| make_unfused.test | RUN | 0.179913 | 0.596554 | 0.855524 | 0.001415 | 0.002973 | 0.005637 |
| invoke.test | RUN | 0.478379 | 2.354336 | 3.420285 | 0.001158 | 0.002942 | 0.003481 |
| invoke_function_object.test | RUN | 0.222635 | 0.792841 | 1.115977 | 0.001394 | 0.003658 | 0.003212 |
| invoke_procedure.test | RUN | 0.377693 | 1.671443 | 2.423675 | 0.001126 | 0.002790 | 0.003420 |
| swap.test | RUN | 0.277801 | 1.007730 | 1.436094 | 0.001173 | 0.001884 | 0.004176 |
| is_sequence.test | COMPILE | 0.046502 | 0.132454 | 0.193596 | — | — | — |
| is_view.test | COMPILE | 0.047868 | 0.129227 | 0.191447 | — | — | — |
| pair_deque.test | COMPILE | 0.100165 | 0.293472 | 0.499128 | — | — | — |
| pair_list.test | COMPILE | 0.098228 | 0.304516 | 0.499082 | — | — | — |
| pair_map.test | COMPILE | 0.101396 | 0.297434 | 0.459530 | — | — | — |
| pair_set.test | COMPILE | 0.104581 | 0.335429 | 0.485119 | — | — | — |
| pair_vector.test | COMPILE | 0.104612 | 0.314525 | 0.440442 | — | — | — |
| pair_nest.test | COMPILE | 0.039826 | 0.133982 | 0.199725 | — | — | — |
| index_sequence.test | COMPILE | 0.034627 | 0.087336 | 0.190243 | — | — | — |
| and.test | COMPILE | 0.026740 | 0.067923 | 0.133345 | — | — | — |
| tag_of.test | COMPILE | 0.045212 | 0.128509 | 0.193901 | — | — | — |
| unused.test | COMPILE | 0.022761 | 0.093161 | 0.135373 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.042326 | 0.129989 | 0.186176 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.037299 | 0.130469 | 0.165995 | — | — | — |
| quick.test | RUN | 0.136345 | 0.441180 | 0.567699 | 0.000432 | 0.002236 | 0.003954 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.028×† | 1.034×, 1.022× | 0.768× |
| clang | 1.017× | 1.000×, 1.034× | 0.986× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000874s | 0.000918s | 0.000912s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000862s | 0.000914s | 0.000889s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000859s | 0.000949s | 0.000883s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000866s | 0.000910s | 0.000871s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000847s | 0.000920s | 0.000899s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000879s | 0.000945s | 0.000868s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000870s | 0.000932s | 0.000893s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000852s | 0.000917s | 0.000902s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000870s | 0.000929s | 0.000901s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000862s | 0.000921s | 0.000904s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000886s | 0.000940s | 0.000900s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000856s | 0.000905s | 0.000896s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000879s | 0.000898s | 0.000883s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000861s | 0.000905s | 0.000878s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000896s | 0.000879s | 0.000930s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000865s | 0.000929s | 0.000863s | byte equality observed |
| adapt_struct.test | 10 | 0.000863s | 0.000944s | 0.000887s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000880s | 0.000905s | 0.000883s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000866s | 0.000906s | 0.000881s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000871s | 0.000944s | 0.000911s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000853s | 0.000902s | 0.000919s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000880s | 0.000862s | 0.000891s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000877s | 0.000898s | 0.000887s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000880s | 0.000964s | 0.000860s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000842s | 0.000909s | 0.000856s | byte equality observed |
| all.test | 10 | 0.000837s | 0.000875s | 0.000815s | byte equality observed |
| any.test | 10 | 0.000861s | 0.000863s | 0.000854s | byte equality observed |
| array.test | 10 | 0.000853s | 0.000896s | 0.000865s | byte equality observed |
| as_deque.test | 10 | 0.000846s | 0.000877s | 0.000836s | byte equality observed |
| as_list.test | 10 | 0.000881s | 0.000906s | 0.000882s | byte equality observed |
| as_map.test | 10 | 0.000856s | 0.000913s | 0.000878s | byte equality observed |
| as_map_assoc.test | 10 | 0.000845s | 0.000885s | 0.000858s | byte equality observed |
| as_set.test | 10 | 0.000872s | 0.000906s | 0.000879s | byte equality observed |
| as_vector.test | 10 | 0.000888s | 0.000921s | 0.000890s | byte equality observed |
| back_extended_deque.test | 10 | 0.000867s | 0.000876s | 0.000828s | byte equality observed |
| boost_array.test | 10 | 0.000844s | 0.000896s | 0.000853s | byte equality observed |
| boost_tuple.test | 10 | 0.000857s | 0.000918s | 0.000893s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000854s | 0.000888s | 0.000869s | byte equality observed |
| clear.test | 10 | 0.000881s | 0.000917s | 0.000845s | byte equality observed |
| cons.test | 10 | 0.000902s | 0.000956s | 0.000861s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000876s | 0.000885s | 0.000875s | byte equality observed |
| convert_deque.test | 10 | 0.000858s | 0.000889s | 0.000853s | byte equality observed |
| convert_list.test | 10 | 0.000862s | 0.000884s | 0.000864s | byte equality observed |
| convert_std_pair.test | 10 | 0.000848s | 0.000918s | 0.000847s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000858s | 0.000872s | 0.000841s | byte equality observed |
| convert_vector.test | 10 | 0.000851s | 0.000902s | 0.000858s | byte equality observed |
| copy.test | 10 | 0.000886s | 0.000888s | 0.000864s | byte equality observed |
| count.test | 10 | 0.000896s | 0.000920s | 0.000868s | byte equality observed |
| count_if.test | 10 | 0.000862s | 0.000923s | 0.000868s | byte equality observed |
| deduce_sequence.test | 10 | 0.000870s | 0.000898s | 0.000864s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000866s | 0.000912s | 0.000872s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000880s | 0.000931s | 0.000854s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000884s | 0.000913s | 0.000871s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000892s | 0.000948s | 0.000902s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000886s | 0.000931s | 0.000888s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000884s | 0.000900s | 0.000862s | byte equality observed |
| define_struct.test | 10 | 0.000882s | 0.000887s | 0.000877s | byte equality observed |
| define_struct_empty.test | 10 | 0.000892s | 0.000914s | 0.000903s | byte equality observed |
| define_struct_inline.test | 10 | 0.000885s | 0.000896s | 0.000885s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000872s | 0.000904s | 0.000870s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000839s | 0.000858s | 0.000884s | byte equality observed |
| define_struct_move.test | 10 | 0.000835s | 0.000890s | 0.000884s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000868s | 0.000932s | 0.000872s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000866s | 0.000924s | 0.000890s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000860s | 0.000928s | 0.000876s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000850s | 0.000920s | 0.000859s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000821s | 0.000907s | 0.000852s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000809s | 0.000887s | 0.000851s | byte equality observed |
| deque_comparison.test | 10 | 0.000824s | 0.000874s | 0.000854s | byte equality observed |
| deque_construction.test | 10 | 0.000820s | 0.000899s | 0.000846s | byte equality observed |
| deque_copy.test | 10 | 0.000845s | 0.000895s | 0.000864s | byte equality observed |
| deque_hash.test | 10 | 0.000846s | 0.000877s | 0.000863s | byte equality observed |
| deque_iterator.test | 10 | 0.000828s | 0.000868s | 0.000865s | byte equality observed |
| deque_make.test | 10 | 0.000851s | 0.000901s | 0.000883s | byte equality observed |
| deque_misc.test | 10 | 0.000860s | 0.000915s | 0.000892s | byte equality observed |
| deque_move.test | 10 | 0.000861s | 0.000917s | 0.000906s | byte equality observed |
| deque_mutate.test | 10 | 0.000844s | 0.000900s | 0.000859s | byte equality observed |
| deque_nest.test | 10 | 0.000860s | 0.000883s | 0.000829s | byte equality observed |
| deque_tie.test | 10 | 0.000858s | 0.000894s | 0.000869s | byte equality observed |
| deque_value_at.test | 10 | 0.000855s | 0.000892s | 0.000848s | byte equality observed |
| erase.test | 10 | 0.000874s | 0.000903s | 0.000855s | byte equality observed |
| erase_key.test | 10 | 0.000893s | 0.000929s | 0.000863s | byte equality observed |
| filter.test | 10 | 0.000897s | 0.000912s | 0.000850s | byte equality observed |
| filter_if.test | 10 | 0.000917s | 0.000905s | 0.000877s | byte equality observed |
| filter_view.test | 10 | 0.000913s | 0.000930s | 0.000882s | byte equality observed |
| find.test | 10 | 0.000896s | 0.000895s | 0.000885s | byte equality observed |
| find_if.test | 10 | 0.000845s | 0.000902s | 0.000892s | byte equality observed |
| flatten.test | 10 | 0.000866s | 0.000898s | 0.000886s | byte equality observed |
| flatten_view.test | 10 | 0.000870s | 0.000877s | 0.000880s | byte equality observed |
| fold.test | 10 | 0.000875s | 0.000902s | 0.000855s | byte equality observed |
| for_each.test | 10 | 0.000877s | 0.000918s | 0.000849s | byte equality observed |
| front_extended_deque.test | 10 | 0.000841s | 0.000910s | 0.000855s | byte equality observed |
| fused.test | 10 | 0.000838s | 0.000901s | 0.000856s | byte equality observed |
| fused_function_object.test | 10 | 0.000853s | 0.000888s | 0.000860s | byte equality observed |
| fused_procedure.test | 10 | 0.000852s | 0.000873s | 0.000867s | byte equality observed |
| github-176.test | 10 | 0.000868s | 0.000884s | 0.000883s | byte equality observed |
| hash.test | 10 | 0.000873s | 0.000868s | 0.000885s | byte equality observed |
| identity_view.test | 10 | 0.000870s | 0.000902s | 0.000919s | byte equality observed |
| insert.test | 10 | 0.000871s | 0.000891s | 0.000890s | byte equality observed |
| insert_range.test | 10 | 0.000904s | 0.000883s | 0.000911s | byte equality observed |
| invoke.test | 10 | 0.000883s | 0.000871s | 0.000883s | byte equality observed |
| invoke_function_object.test | 10 | 0.000840s | 0.000869s | 0.000839s | byte equality observed |
| invoke_procedure.test | 10 | 0.000842s | 0.000885s | 0.000878s | byte equality observed |
| io.test | 10 | 0.000980s | 0.000973s | 0.000954s | byte equality observed |
| iter_fold.test | 10 | 0.000875s | 0.000906s | 0.000895s | byte equality observed |
| iterator_range.test | 10 | 0.000888s | 0.000897s | 0.000867s | byte equality observed |
| join.test | 10 | 0.000858s | 0.000855s | 0.000880s | byte equality observed |
| joint_view.test | 10 | 0.000872s | 0.000937s | 0.000914s | byte equality observed |
| list_comparison.test | 10 | 0.000837s | 0.000891s | 0.000873s | byte equality observed |
| list_construction.test | 10 | 0.000838s | 0.000877s | 0.000868s | byte equality observed |
| list_copy.test | 10 | 0.000877s | 0.000881s | 0.000843s | byte equality observed |
| list_hash.test | 10 | 0.000860s | 0.000920s | 0.000875s | byte equality observed |
| list_iterator.test | 10 | 0.000837s | 0.000923s | 0.000842s | byte equality observed |
| list_make.test | 10 | 0.000851s | 0.000898s | 0.000879s | byte equality observed |
| list_misc.test | 10 | 0.000866s | 0.000849s | 0.000827s | byte equality observed |
| list_mutate.test | 10 | 0.000856s | 0.000891s | 0.000862s | byte equality observed |
| list_nest.test | 10 | 0.000857s | 0.000875s | 0.000858s | byte equality observed |
| list_tie.test | 10 | 0.000849s | 0.000877s | 0.000866s | byte equality observed |
| list_value_at.test | 10 | 0.000856s | 0.000906s | 0.000869s | byte equality observed |
| make_fused.test | 10 | 0.000840s | 0.000902s | 0.000850s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000845s | 0.000848s | 0.000880s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000844s | 0.000874s | 0.000851s | byte equality observed |
| make_list.test | 10 | 0.000860s | 0.000864s | 0.000867s | byte equality observed |
| make_unfused.test | 10 | 0.000869s | 0.000851s | 0.000830s | byte equality observed |
| make_vector.test | 10 | 0.000850s | 0.000883s | 0.000838s | byte equality observed |
| map.test | 10 | 0.000865s | 0.000879s | 0.000867s | byte equality observed |
| map_comparison.test | 10 | 0.000847s | 0.000885s | 0.000838s | byte equality observed |
| map_construction.test | 10 | 0.000856s | 0.000874s | 0.000841s | byte equality observed |
| map_copy.test | 10 | 0.000843s | 0.000871s | 0.000863s | byte equality observed |
| map_misc.test | 10 | 0.000854s | 0.000884s | 0.000827s | byte equality observed |
| map_move.test | 10 | 0.000855s | 0.000866s | 0.000868s | byte equality observed |
| map_mutate.test | 10 | 0.000858s | 0.000873s | 0.000852s | byte equality observed |
| map_tie.test | 10 | 0.000850s | 0.000850s | 0.000834s | byte equality observed |
| move.test | 10 | 0.000853s | 0.000883s | 0.000829s | byte equality observed |
| nil.test | 10 | 0.000839s | 0.000890s | 0.000855s | byte equality observed |
| none.test | 10 | 0.000860s | 0.000864s | 0.000871s | byte equality observed |
| nview.test | 10 | 0.000844s | 0.000909s | 0.000845s | byte equality observed |
| pop_back.test | 10 | 0.000856s | 0.000901s | 0.000875s | byte equality observed |
| pop_front.test | 10 | 0.000881s | 0.000895s | 0.000862s | byte equality observed |
| push_back.test | 10 | 0.000876s | 0.000905s | 0.000867s | byte equality observed |
| push_front.test | 10 | 0.000869s | 0.000888s | 0.000883s | byte equality observed |
| quick.test | 10 | 0.000387s | 0.000864s | 0.000834s | byte equality observed |
| ref_vector.test | 10 | 0.000841s | 0.000903s | 0.000858s | byte equality observed |
| remove.test | 10 | 0.000872s | 0.000903s | 0.000898s | byte equality observed |
| remove_if.test | 10 | 0.000895s | 0.000926s | 0.000882s | byte equality observed |
| repetitive_view.test | 10 | 0.000881s | 0.000917s | 0.000889s | byte equality observed |
| replace.test | 10 | 0.000862s | 0.000892s | 0.000843s | byte equality observed |
| replace_if.test | 10 | 0.000879s | 0.000921s | 0.000845s | byte equality observed |
| reverse.test | 10 | 0.000898s | 0.000947s | 0.000905s | byte equality observed |
| reverse_fold.test | 10 | 0.000883s | 0.000883s | 0.000872s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000829s | 0.000887s | 0.000868s | byte equality observed |
| reverse_view.test | 10 | 0.000850s | 0.000890s | 0.000843s | byte equality observed |
| segmented_find.test | 10 | 0.000850s | 0.000849s | 0.000832s | byte equality observed |
| segmented_find_if.test | 10 | 0.000846s | 0.000845s | 0.000810s | byte equality observed |
| segmented_fold.test | 10 | 0.000864s | 0.000876s | 0.000867s | byte equality observed |
| segmented_for_each.test | 10 | 0.000876s | 0.000907s | 0.000894s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000887s | 0.000940s | 0.000895s | byte equality observed |
| set.test | 10 | 0.000876s | 0.000928s | 0.000898s | byte equality observed |
| single_view.test | 10 | 0.000883s | 0.000920s | 0.000876s | byte equality observed |
| std_array.test | 10 | 0.000857s | 0.000866s | 0.000864s | byte equality observed |
| std_pair.test | 10 | 0.000870s | 0.000895s | 0.000895s | byte equality observed |
| std_tuple.test | 10 | 0.000845s | 0.000890s | 0.000888s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000826s | 0.000930s | 0.000853s | byte equality observed |
| swap.test | 10 | 0.000866s | 0.000919s | 0.000854s | byte equality observed |
| transform.test | 10 | 0.000875s | 0.000913s | 0.000874s | byte equality observed |
| transform_view.test | 10 | 0.000897s | 0.000921s | 0.000915s | byte equality observed |
| tuple_comparison.test | 10 | 0.000840s | 0.000926s | 0.000876s | byte equality observed |
| tuple_construction.test | 10 | 0.000824s | 0.000845s | 0.000873s | byte equality observed |
| tuple_conversion.test | 10 | 0.000840s | 0.000876s | 0.000844s | byte equality observed |
| tuple_copy.test | 10 | 0.000859s | 0.000876s | 0.000857s | byte equality observed |
| tuple_element.test | 10 | 0.000824s | 0.000885s | 0.000857s | byte equality observed |
| tuple_hash.test | 10 | 0.000860s | 0.000918s | 0.000851s | byte equality observed |
| tuple_make.test | 10 | 0.000867s | 0.000882s | 0.000847s | byte equality observed |
| tuple_misc.test | 10 | 0.000841s | 0.000890s | 0.000856s | byte equality observed |
| tuple_mutate.test | 10 | 0.000848s | 0.000870s | 0.000842s | byte equality observed |
| tuple_nest.test | 10 | 0.000836s | 0.000862s | 0.000834s | byte equality observed |
| tuple_tie.test | 10 | 0.000837s | 0.000855s | 0.000831s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000846s | 0.000879s | 0.000858s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000843s | 0.000900s | 0.000823s | byte equality observed |
| unfused.test | 10 | 0.000821s | 0.000906s | 0.000826s | byte equality observed |
| unfused_typed.test | 10 | 0.000821s | 0.000894s | 0.000812s | byte equality observed |
| vector_comparison.test | 10 | 0.000817s | 0.000902s | 0.000845s | byte equality observed |
| vector_construction.test | 10 | 0.000837s | 0.000866s | 0.000829s | byte equality observed |
| vector_conversion.test | 10 | 0.000853s | 0.000873s | 0.000837s | byte equality observed |
| vector_copy.test | 10 | 0.000868s | 0.000900s | 0.000840s | byte equality observed |
| vector_hash.test | 10 | 0.000884s | 0.000890s | 0.000813s | byte equality observed |
| vector_iterator.test | 10 | 0.000848s | 0.000875s | 0.000810s | byte equality observed |
| vector_make.test | 10 | 0.000839s | 0.000883s | 0.000807s | byte equality observed |
| vector_misc.test | 10 | 0.000874s | 0.000895s | 0.000836s | byte equality observed |
| vector_move.test | 10 | 0.000882s | 0.000904s | 0.000866s | byte equality observed |
| vector_mutate.test | 10 | 0.000864s | 0.000912s | 0.000832s | byte equality observed |
| vector_n.test | 10 | 0.000870s | 0.000909s | 0.000824s | byte equality observed |
| vector_nest.test | 10 | 0.000890s | 0.000895s | 0.000823s | byte equality observed |
| vector_tie.test | 10 | 0.000873s | 0.000872s | 0.000829s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000865s | 0.000884s | 0.000883s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000874s | 0.000885s | 0.000853s | byte equality observed |
| vector_value_at.test | 10 | 0.000861s | 0.000869s | 0.000835s | byte equality observed |
| zip.test | 10 | 0.000889s | 0.000895s | 0.000858s | byte equality observed |
| zip2.test | 10 | 0.000854s | 0.000881s | 0.000830s | byte equality observed |
| zip_ignore.test | 10 | 0.000856s | 0.000890s | 0.000840s | byte equality observed |
| zip_view.test | 10 | 0.000881s | 0.000876s | 0.000826s | byte equality observed |
| zip_view2.test | 10 | 0.000858s | 0.000907s | 0.000806s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000825s | 0.000913s | 0.000839s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
