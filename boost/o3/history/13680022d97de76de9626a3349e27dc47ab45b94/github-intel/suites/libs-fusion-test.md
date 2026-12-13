# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.276757 | 0.620571 | 0.792766 | 0.000994 | 0.001094 | 0.001088 |
| any.test | RUN | 0.265091 | 0.582039 | 0.760051 | 0.001033 | 0.001228 | 0.001129 |
| clear.test | RUN | 0.192258 | 0.552494 | 0.621007 | 0.000964 | 0.001118 | 0.001172 |
| copy.test | RUN | 0.163698 | 0.405796 | 0.501548 | 0.001282 | 0.001261 | 0.001168 |
| count.test | RUN | 0.179246 | 0.443096 | 0.559962 | 0.001100 | 0.001220 | 0.001141 |
| count_if.test | RUN | 0.165238 | 0.411471 | 0.500834 | 0.001057 | 0.001162 | 0.001042 |
| erase.test | RUN | 0.243652 | 0.751349 | 0.854448 | 0.001097 | 0.001288 | 0.001103 |
| erase_key.test | RUN | 0.233390 | 0.742867 | 0.795054 | 0.001208 | 0.001157 | 0.001198 |
| filter.test | RUN | 0.210532 | 0.611246 | 0.713038 | 0.001206 | 0.001281 | 0.001190 |
| filter_if.test | RUN | 0.238958 | 0.729401 | 0.851393 | 0.001056 | 0.001273 | 0.001106 |
| find.test | RUN | 0.198395 | 0.507059 | 0.633833 | 0.001159 | 0.001164 | 0.001105 |
| find_if.test | RUN | 0.191774 | 0.446754 | 0.599820 | 0.001072 | 0.001323 | 0.001030 |
| fold.test | RUN | 0.212460 | 0.567412 | 0.724021 | 0.001160 | 0.001147 | 0.001064 |
| for_each.test | RUN | 0.187637 | 0.509938 | 0.618692 | 0.001078 | 0.001184 | 0.001211 |
| insert.test | RUN | 0.283739 | 0.925385 | 1.029231 | 0.001102 | 0.001362 | 0.001163 |
| insert_range.test | RUN | 0.285740 | 0.906379 | 1.020913 | 0.000839 | 0.001291 | 0.001106 |
| iter_fold.test | RUN | 0.323085 | 0.859810 | 1.206882 | 0.001081 | 0.001306 | 0.001140 |
| move.test | RUN | 0.158028 | 0.413702 | 0.531228 | 0.001043 | 0.000819 | 0.001001 |
| none.test | RUN | 0.260051 | 0.590276 | 0.764272 | 0.001090 | 0.000819 | 0.001058 |
| pop_back.test | RUN | 0.263583 | 0.816205 | 0.929910 | 0.001064 | 0.001111 | 0.001086 |
| pop_front.test | RUN | 0.220154 | 0.661455 | 0.729794 | 0.001059 | 0.001212 | 0.001019 |
| push_back.test | RUN | 0.277288 | 0.932730 | 1.009773 | 0.001101 | 0.001171 | 0.001143 |
| push_front.test | RUN | 0.257014 | 0.771372 | 0.837207 | 0.001019 | 0.001219 | 0.001046 |
| remove.test | RUN | 0.267795 | 0.868975 | 0.982439 | 0.001131 | 0.001188 | 0.001127 |
| remove_if.test | RUN | 0.246743 | 0.728280 | 0.853335 | 0.001013 | 0.001323 | 0.001166 |
| replace.test | RUN | 0.237345 | 0.713210 | 0.798383 | 0.001091 | 0.001235 | 0.001221 |
| replace_if.test | RUN | 0.229732 | 0.709287 | 0.777011 | 0.001120 | 0.001283 | 0.001100 |
| reverse_fold.test | RUN | 0.363962 | 0.967149 | 1.326587 | 0.001109 | 0.001111 | 0.001087 |
| reverse_iter_fold.test | RUN | 0.356203 | 1.005070 | 1.394651 | 0.001066 | 0.001095 | 0.001100 |
| reverse.test | RUN | 0.236506 | 0.731210 | 0.832454 | 0.001052 | 0.001324 | 0.001066 |
| segmented_for_each.test | RUN | 0.393494 | 1.369957 | 1.656990 | 0.001283 | 0.001228 | 0.001059 |
| segmented_find.test | RUN | 0.252668 | 0.714852 | 0.890079 | 0.001166 | 0.001058 | 0.001029 |
| segmented_find_if.test | RUN | 0.236429 | 0.721129 | 0.923910 | 0.000972 | 0.001037 | 0.001001 |
| segmented_fold.test | RUN | 0.308085 | 0.946134 | 1.158016 | 0.001057 | 0.001267 | 0.001067 |
| transform.test | RUN | 0.239250 | 0.761380 | 0.856096 | 0.001075 | 0.001120 | 0.001067 |
| join.test | RUN | 0.182554 | 0.466723 | 0.579575 | 0.001016 | 0.001247 | 0.001210 |
| zip.test | RUN | 0.309269 | 0.873057 | 1.110008 | 0.000973 | 0.001284 | 0.001094 |
| zip2.test | RUN | 0.300791 | 0.858820 | 1.052412 | 0.001074 | 0.001099 | 0.000982 |
| zip_ignore.test | RUN | 0.242809 | 0.567385 | 0.721441 | 0.000968 | 0.001204 | 0.001085 |
| flatten.test | RUN | 0.216494 | 0.642256 | 0.740593 | 0.000993 | 0.001148 | 0.001136 |
| ticket-5490.test | COMPILE | 0.114626 | 0.273060 | 0.337371 | — | — | — |
| as_deque.test | RUN | 0.212652 | 0.607131 | 0.766313 | 0.001165 | 0.001217 | 0.001073 |
| as_list.test | RUN | 0.240747 | 0.760611 | 0.827072 | 0.001120 | 0.001147 | 0.001060 |
| as_map.test | RUN | 0.241926 | 0.736904 | 0.844356 | 0.001041 | 0.001395 | 0.001061 |
| as_map_assoc.test | RUN | 0.238822 | 0.689041 | 0.800206 | 0.001038 | 0.001161 | 0.001097 |
| as_set.test | RUN | 0.276055 | 0.874418 | 0.968098 | 0.001245 | 0.001128 | 0.001043 |
| as_vector.test | RUN | 0.255510 | 0.787076 | 0.854333 | 0.001173 | 0.001109 | 0.001126 |
| boost_tuple.test | RUN | 0.262850 | 0.753780 | 0.853863 | 0.001047 | 0.001126 | 0.000990 |
| boost_tuple_iterator.test | RUN | 0.169060 | 0.435578 | 0.518774 | 0.001012 | 0.001294 | 0.001198 |
| cons.test | RUN | 0.313267 | 0.859787 | 1.016797 | 0.001109 | 0.001134 | 0.001070 |
| convert_boost_tuple.test | RUN | 0.199789 | 0.657595 | 0.670988 | 0.001305 | 0.001204 | 0.001135 |
| convert_deque.test | RUN | 0.194968 | 0.657698 | 0.665912 | 0.001092 | 0.001358 | 0.001160 |
| convert_list.test | RUN | 0.196970 | 0.673663 | 0.672150 | 0.000965 | 0.001039 | 0.000967 |
| convert_std_pair.test | RUN | 0.208225 | 0.665153 | 0.679793 | 0.001093 | 0.001257 | 0.001024 |
| convert_std_tuple.test | RUN | 0.190946 | 0.657366 | 0.660625 | 0.001182 | 0.001360 | 0.001093 |
| convert_vector.test | RUN | 0.195559 | 0.657980 | 0.671380 | 0.001020 | 0.001116 | 0.001050 |
| filter_view.test | RUN | 0.233398 | 0.680036 | 0.787025 | 0.001030 | 0.001126 | 0.001034 |
| hash.test | RUN | 0.225097 | 0.626010 | 0.743990 | 0.001105 | 0.001229 | 0.001103 |
| io.test | RUN | 0.253546 | 0.896132 | 0.918217 | 0.001213 | 0.001545 | 0.001118 |
| iterator_range.test | RUN | 0.224457 | 0.657744 | 0.757630 | 0.001098 | 0.001224 | 0.001010 |
| joint_view.test | RUN | 0.299986 | 1.101077 | 1.119931 | 0.001004 | 0.001151 | 0.001220 |
| list_comparison.test | RUN | 0.169568 | 0.449469 | 0.559443 | 0.001038 | 0.001085 | 0.001021 |
| list_construction.test | RUN | 0.166927 | 0.436538 | 0.519211 | 0.001055 | 0.001113 | 0.001020 |
| list_copy.test | RUN | 0.263962 | 0.810609 | 0.930698 | 0.000985 | 0.001143 | 0.001194 |
| list_iterator.test | RUN | 0.169188 | 0.446057 | 0.501289 | 0.000971 | 0.001291 | 0.001149 |
| list_hash.test | RUN | 0.227597 | 0.902175 | 0.775007 | 0.001132 | 0.001186 | 0.001100 |
| list_make.test | RUN | 0.178869 | 0.489663 | 0.573982 | 0.001029 | 0.001066 | 0.001082 |
| list_misc.test | RUN | 0.236695 | 0.564058 | 0.709033 | 0.001058 | 0.001241 | 0.001154 |
| list_mutate.test | RUN | 0.158467 | 0.385085 | 0.473433 | 0.001020 | 0.001248 | 0.001136 |
| list_nest.test | RUN | 0.319972 | 1.108422 | 1.309661 | 0.000980 | 0.001164 | 0.000974 |
| list_tie.test | RUN | 0.170487 | 0.425787 | 0.532321 | 0.001066 | 0.001330 | 0.001076 |
| list_value_at.test | RUN | 0.166999 | 0.420590 | 0.493714 | 0.001013 | 0.001263 | 0.001075 |
| deque_comparison.test | RUN | 0.173642 | 0.456418 | 0.570743 | 0.000785 | 0.001200 | 0.001061 |
| deque_construction.test | RUN | 0.172946 | 0.430522 | 0.535398 | 0.001150 | 0.001259 | 0.000991 |
| deque_copy.test | RUN | 0.246157 | 0.746424 | 0.874256 | 0.001170 | 0.001172 | 0.001036 |
| deque_iterator.test | RUN | 0.171961 | 0.465058 | 0.511884 | 0.001052 | 0.001108 | 0.001129 |
| deque_hash.test | RUN | 0.237616 | 0.865099 | 0.764237 | 0.001064 | 0.001355 | 0.001085 |
| deque_is_constructible.test | COMPILE | 0.091963 | 0.205485 | 0.238006 | — | — | — |
| deque_make.test | RUN | 0.169615 | 0.459786 | 0.551932 | 0.001087 | 0.001255 | 0.001010 |
| deque_misc.test | RUN | 0.225771 | 0.569360 | 0.672762 | 0.000992 | 0.001178 | 0.001073 |
| deque_move.test | RUN | 0.172191 | 0.485238 | 0.536825 | 0.001182 | 0.001241 | 0.001071 |
| deque_mutate.test | RUN | 0.158261 | 0.391509 | 0.464739 | 0.001008 | 0.001107 | 0.001034 |
| deque_nest.test | RUN | 0.487165 | 1.774552 | 2.104406 | 0.001111 | 0.001292 | 0.001093 |
| deque_tie.test | RUN | 0.157927 | 0.418320 | 0.489309 | 0.001168 | 0.001182 | 0.001123 |
| deque_value_at.test | RUN | 0.162299 | 0.391795 | 0.492251 | 0.001163 | 0.001129 | 0.001070 |
| front_extended_deque.test | RUN | 0.232531 | 0.594569 | 0.714680 | 0.001018 | 0.001232 | 0.001162 |
| back_extended_deque.test | RUN | 0.238800 | 0.602339 | 0.760507 | 0.000997 | 0.001114 | 0.001148 |
| make_list.test | RUN | 0.178285 | 0.485321 | 0.564337 | 0.001003 | 0.001172 | 0.001180 |
| make_vector.test | RUN | 0.177307 | 0.462804 | 0.554457 | 0.001044 | 0.001291 | 0.001083 |
| map.test | RUN | 0.243847 | 0.736309 | 0.820491 | 0.001229 | 0.001221 | 0.001028 |
| map_comparison.test | RUN | 0.173625 | 0.472921 | 0.556466 | 0.001190 | 0.001124 | 0.001059 |
| map_construction.test | RUN | 0.177766 | 0.457179 | 0.548776 | 0.000996 | 0.001225 | 0.000982 |
| map_copy.test | RUN | 0.212086 | 0.571517 | 0.674501 | 0.001062 | 0.001274 | 0.001067 |
| map_misc.test | RUN | 0.221661 | 0.578973 | 0.673890 | 0.001088 | 0.001167 | 0.001035 |
| map_move.test | RUN | 0.177045 | 0.484680 | 0.534696 | 0.001256 | 0.001146 | 0.001085 |
| map_mutate.test | RUN | 0.156122 | 0.392637 | 0.471711 | 0.001113 | 0.001066 | 0.001126 |
| map_tie.test | RUN | 0.167972 | 0.385259 | 0.477696 | 0.001008 | 0.001189 | 0.001130 |
| nil.test | RUN | 0.108900 | 0.273610 | 0.331215 | 0.001111 | 0.001211 | 0.001053 |
| nview.test | RUN | 0.216725 | 0.570837 | 0.701825 | 0.001103 | 0.001296 | 0.001051 |
| reverse_view.test | RUN | 0.291670 | 0.946119 | 1.042977 | 0.001048 | 0.001371 | 0.001065 |
| segmented_iterator_range.test | RUN | 0.345814 | 1.123056 | 1.310699 | 0.001041 | 0.001351 | 0.001101 |
| set.test | RUN | 0.217094 | 0.647130 | 0.715694 | 0.001061 | 0.001090 | 0.001153 |
| single_view.test | RUN | 0.202444 | 0.597385 | 0.661789 | 0.001059 | 0.001110 | 0.001030 |
| std_pair.test | RUN | 0.251134 | 0.749141 | 0.843407 | 0.001031 | 0.001255 | 0.001070 |
| boost_array.test | RUN | 0.211622 | 0.520110 | 0.633988 | 0.000962 | 0.001176 | 0.001080 |
| array.test | RUN | 0.211555 | 0.515903 | 0.626150 | 0.001034 | 0.001132 | 0.000830 |
| std_array.test | RUN | 0.209798 | 0.508006 | 0.621098 | 0.001004 | 0.001123 | 0.001038 |
| tuple_comparison.test | RUN | 0.186496 | 0.475536 | 0.579779 | 0.000930 | 0.001196 | 0.001118 |
| tuple_construction.test | RUN | 0.187995 | 0.479374 | 0.566130 | 0.001063 | 0.001172 | 0.001024 |
| tuple_conversion.test | RUN | 0.426896 | 1.506518 | 1.935668 | 0.001056 | 0.001072 | 0.001071 |
| tuple_copy.test | RUN | 0.274253 | 0.861410 | 1.011611 | 0.001039 | 0.001106 | 0.001140 |
| tuple_element.test | RUN | 0.173111 | 0.436360 | 0.542562 | 0.001150 | 0.001223 | 0.001137 |
| tuple_make.test | RUN | 0.195015 | 0.513759 | 0.600034 | 0.001000 | 0.001184 | 0.001031 |
| tuple_misc.test | RUN | 0.242687 | 0.605370 | 0.725094 | 0.001124 | 0.001061 | 0.001047 |
| tuple_mutate.test | RUN | 0.166226 | 0.409301 | 0.557256 | 0.001149 | 0.001190 | 0.001142 |
| tuple_nest.test | RUN | 0.714650 | 3.060743 | 3.527823 | 0.001046 | 0.001319 | 0.001024 |
| tuple_hash.test | RUN | 0.248579 | 0.896875 | 0.752704 | 0.001243 | 0.001182 | 0.000999 |
| tuple_tie.test | RUN | 0.173720 | 0.465164 | 0.550979 | 0.001009 | 0.001329 | 0.001159 |
| tuple_traits__maybe_variadic.test | RUN | 0.196304 | 0.547048 | 0.594078 | 0.000970 | 0.001052 | 0.001050 |
| tuple_traits__no_variadic.test | RUN | 0.212926 | 0.575100 | 0.627068 | 0.001043 | 0.001298 | 0.001192 |
| transform_view.test | RUN | 0.295816 | 0.945620 | 1.049995 | 0.001217 | 0.001223 | 0.001116 |
| identity_view.test | RUN | 0.276224 | 0.878741 | 0.959136 | 0.001226 | 0.001147 | 0.001116 |
| vector_comparison.test | RUN | 0.175492 | 0.470017 | 0.545488 | 0.001049 | 0.001182 | 0.001075 |
| vector_construction.test | RUN | 0.174810 | 0.431131 | 0.526267 | 0.000929 | 0.001218 | 0.001106 |
| vector_conversion.test | RUN | 0.516334 | 1.991077 | 2.460569 | 0.001096 | 0.001144 | 0.001040 |
| vector_copy.test | RUN | 0.271947 | 0.869981 | 0.983383 | 0.001028 | 0.001306 | 0.001057 |
| vector_iterator.test | RUN | 0.165417 | 0.453972 | 0.541774 | 0.001160 | 0.001284 | 0.001038 |
| vector_make.test | RUN | 0.179702 | 0.480211 | 0.560364 | 0.001185 | 0.001180 | 0.000911 |
| vector_misc.test | RUN | 0.227811 | 0.592391 | 0.688238 | 0.001070 | 0.001201 | 0.001076 |
| vector_move.test | RUN | 0.177540 | 0.490291 | 0.534641 | 0.001025 | 0.001247 | 0.001224 |
| vector_mutate.test | RUN | 0.158757 | 0.391111 | 0.505226 | 0.000985 | 0.001170 | 0.001042 |
| vector_n.test | RUN | 0.195542 | 0.494098 | 0.636621 | 0.001177 | 0.001333 | 0.001115 |
| vector_nest.test | RUN | 0.719751 | 3.247444 | 3.669237 | 0.001070 | 0.001087 | 0.001076 |
| vector_hash.test | RUN | 0.237180 | 0.886729 | 0.750843 | 0.001114 | 0.001286 | 0.001155 |
| vector_tie.test | RUN | 0.166148 | 0.434427 | 0.510172 | 0.001125 | 0.001294 | 0.001143 |
| vector_traits__maybe_variadic.test | RUN | 0.183931 | 0.480818 | 0.535926 | 0.001071 | 0.001215 | 0.001017 |
| vector_traits__no_variadic.test | RUN | 0.192495 | 0.539036 | 0.553081 | 0.001006 | 0.001276 | 0.001158 |
| vector_value_at.test | RUN | 0.161307 | 0.395536 | 0.503036 | 0.001103 | 0.001308 | 0.001006 |
| zip_view.test | RUN | 0.338133 | 0.957483 | 1.208823 | 0.001229 | 0.001250 | 0.001060 |
| zip_view2.test | RUN | 0.268550 | 0.760996 | 0.996528 | 0.001097 | 0.001292 | 0.001060 |
| zip_view_ignore.test | RUN | 0.253640 | 0.688718 | 0.832524 | 0.001076 | 0.001159 | 0.001005 |
| repetitive_view.test | RUN | 0.426479 | 1.252226 | 1.578393 | 0.001140 | 0.001204 | 0.001226 |
| deduce_sequence.test | RUN | 0.203430 | 0.532236 | 0.634317 | 0.001152 | 0.001110 | 0.001175 |
| adapt_adt_named.test | RUN | 0.257834 | 0.782464 | 0.877199 | 0.001050 | 0.001199 | 0.001096 |
| adapt_adt_named_empty.test | RUN | 0.217502 | 0.614374 | 0.699081 | 0.001025 | 0.001177 | 0.001004 |
| adapt_adt.test | RUN | 0.283067 | 1.003830 | 1.003728 | 0.001168 | 0.001234 | 0.001042 |
| adapt_adt_empty.test | RUN | 0.216989 | 0.598820 | 0.698424 | 0.001131 | 0.001230 | 0.001201 |
| adapt_assoc_adt_named.test | RUN | 0.273837 | 0.796940 | 0.895970 | 0.001031 | 0.001184 | 0.001106 |
| adapt_assoc_adt_named_empty.test | RUN | 0.221573 | 0.610370 | 0.679706 | 0.001034 | 0.001172 | 0.001166 |
| adapt_assoc_adt.test | RUN | 0.284988 | 0.814730 | 0.933109 | 0.001151 | 0.001265 | 0.001057 |
| adapt_assoc_adt_empty.test | RUN | 0.209520 | 0.596536 | 0.680114 | 0.001318 | 0.001324 | 0.001225 |
| adapt_assoc_struct_named.test | RUN | 0.272653 | 0.776215 | 0.864467 | 0.000919 | 0.001220 | 0.001176 |
| adapt_assoc_struct_named_empty.test | RUN | 0.216166 | 0.612555 | 0.676139 | 0.001098 | 0.001194 | 0.000968 |
| adapt_assoc_struct.test | RUN | 0.251868 | 0.724042 | 0.811784 | 0.001210 | 0.001164 | 0.001041 |
| adapt_assoc_struct_empty.test | RUN | 0.211923 | 0.594756 | 0.682044 | 0.001284 | 0.001342 | 0.001130 |
| adapt_assoc_tpl_adt.test | RUN | 0.287694 | 0.844252 | 0.946490 | 0.001066 | 0.001210 | 0.001083 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.212781 | 0.612658 | 0.681180 | 0.001147 | 0.001254 | 0.001177 |
| adapt_assoc_tpl_struct.test | RUN | 0.239175 | 0.713255 | 0.797297 | 0.001291 | 0.001235 | 0.001076 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.212685 | 0.593026 | 0.686492 | 0.001248 | 0.001321 | 0.001070 |
| adapt_struct_named.test | RUN | 0.243686 | 0.741383 | 0.804630 | 0.001055 | 0.001185 | 0.001119 |
| adapt_struct_named_empty.test | RUN | 0.215005 | 0.603253 | 0.677323 | 0.001034 | 0.001257 | 0.000976 |
| adapt_struct.test | RUN | 0.271365 | 0.830294 | 0.916915 | 0.001178 | 0.001277 | 0.001050 |
| adapt_struct_empty.test | RUN | 0.216955 | 0.603898 | 0.679930 | 0.001437 | 0.001253 | 0.001077 |
| adapt_tpl_adt.test | RUN | 0.280065 | 0.990143 | 0.950783 | 0.001076 | 0.001153 | 0.001177 |
| adapt_tpl_adt_empty.test | RUN | 0.217896 | 0.609501 | 0.674265 | 0.001128 | 0.001221 | 0.001181 |
| adapt_tpl_struct.test | RUN | 0.223251 | 0.679723 | 0.757873 | 0.001209 | 0.001216 | 0.001041 |
| adapt_tpl_struct_empty.test | RUN | 0.210394 | 0.598875 | 0.695251 | 0.001175 | 0.001154 | 0.001099 |
| adt_attribute_proxy.test | RUN | 0.241256 | 0.597421 | 0.710308 | 0.001055 | 0.001174 | 0.001127 |
| define_struct.test | RUN | 0.304661 | 0.842474 | 0.958531 | 0.001030 | 0.001144 | 0.001166 |
| define_struct_empty.test | RUN | 0.255203 | 0.689286 | 0.786829 | 0.001096 | 0.001192 | 0.001230 |
| define_struct_move.test | RUN | 0.164018 | 0.374488 | 0.466897 | 0.001242 | 0.001184 | 0.001335 |
| define_struct_inline.test | RUN | 0.309367 | 0.992094 | 1.083238 | 0.001159 | 0.001132 | 0.001079 |
| define_struct_inline_empty.test | RUN | 0.258289 | 0.678779 | 0.796194 | 0.000968 | 0.001148 | 0.001040 |
| define_struct_inline_move.test | RUN | 0.161980 | 0.388319 | 0.481963 | 0.001088 | 0.001231 | 0.001099 |
| define_assoc_struct.test | RUN | 0.287417 | 0.794689 | 0.934875 | 0.001042 | 0.001298 | 0.001277 |
| define_assoc_struct_empty.test | RUN | 0.251179 | 0.683264 | 0.814673 | 0.001033 | 0.001292 | 0.001257 |
| define_assoc_struct_move.test | RUN | 0.160522 | 0.381588 | 0.467488 | 0.001001 | 0.001184 | 0.001119 |
| define_tpl_struct.test | RUN | 0.284133 | 0.796911 | 0.915582 | 0.001094 | 0.001330 | 0.001215 |
| define_tpl_struct_empty.test | RUN | 0.259934 | 0.704583 | 0.805284 | 0.001036 | 0.001175 | 0.001162 |
| define_tpl_struct_move.test | RUN | 0.158448 | 0.380665 | 0.480192 | 0.001059 | 0.001160 | 0.001127 |
| define_tpl_struct_inline.test | RUN | 0.297136 | 0.935247 | 1.024352 | 0.001022 | 0.001176 | 0.001149 |
| define_tpl_struct_inline_empty.test | RUN | 0.261410 | 0.681023 | 0.785961 | 0.001012 | 0.001284 | 0.001076 |
| define_tpl_struct_inline_move.test | RUN | 0.158387 | 0.399374 | 0.490534 | 0.001075 | 0.001215 | 0.001129 |
| define_assoc_tpl_struct.test | RUN | 0.289031 | 0.797957 | 0.929964 | 0.001047 | 0.001201 | 0.001103 |
| define_assoc_tpl_struct_empty.test | RUN | 0.255615 | 0.685217 | 0.810731 | 0.001085 | 0.001145 | 0.001197 |
| define_assoc_tpl_struct_move.test | RUN | 0.166108 | 0.389582 | 0.482528 | 0.000962 | 0.001140 | 0.001185 |
| std_tuple.test | RUN | 0.169033 | 0.442634 | 0.527006 | 0.001045 | 0.001253 | 0.001105 |
| std_tuple_iterator.test | RUN | 0.168989 | 0.448167 | 0.531464 | 0.001027 | 0.001252 | 0.001176 |
| ref_vector.test | RUN | 0.190178 | 0.468124 | 0.566844 | 0.001173 | 0.001149 | 0.001149 |
| flatten_view.test | RUN | 0.207402 | 0.576793 | 0.677359 | 0.001026 | 0.001216 | 0.001125 |
| github-159.test | COMPILE | 0.090625 | 0.207705 | 0.248195 | — | — | — |
| github-176.test | RUN | 0.185816 | 0.517390 | 0.572290 | 0.000987 | 0.001189 | 0.001043 |
| size.test | COMPILE | 0.159034 | 0.347742 | 0.456550 | — | — | — |
| fused.test | RUN | 0.226148 | 0.541444 | 0.672395 | 0.001043 | 0.001323 | 0.001187 |
| fused_function_object.test | RUN | 0.167643 | 0.416439 | 0.516199 | 0.001055 | 0.001113 | 0.001022 |
| fused_procedure.test | RUN | 0.217721 | 0.511613 | 0.633943 | 0.001029 | 0.001195 | 0.000997 |
| unfused.test | RUN | 0.175844 | 0.436241 | 0.520908 | 0.000968 | 0.001125 | 0.000952 |
| unfused_typed.test | RUN | 0.172934 | 0.452614 | 0.545822 | 0.001131 | 0.001153 | 0.001185 |
| make_fused.test | RUN | 0.232160 | 0.548232 | 0.675280 | 0.001020 | 0.001099 | 0.001110 |
| make_fused_function_object.test | RUN | 0.163899 | 0.406807 | 0.502098 | 0.001105 | 0.001180 | 0.001003 |
| make_fused_procedure.test | RUN | 0.219768 | 0.526092 | 0.628361 | 0.000982 | 0.001155 | 0.001181 |
| make_unfused.test | RUN | 0.170587 | 0.406578 | 0.520208 | 0.001094 | 0.001110 | 0.001078 |
| invoke.test | RUN | 0.434069 | 1.508256 | 1.792868 | 0.001175 | 0.001184 | 0.001058 |
| invoke_function_object.test | RUN | 0.216582 | 0.533139 | 0.653481 | 0.001029 | 0.001271 | 0.001239 |
| invoke_procedure.test | RUN | 0.356159 | 1.118809 | 1.324538 | 0.001092 | 0.001327 | 0.001164 |
| swap.test | RUN | 0.265257 | 0.688353 | 0.843244 | 0.000994 | 0.001158 | 0.001148 |
| is_sequence.test | COMPILE | 0.042782 | 0.093214 | 0.105713 | — | — | — |
| is_view.test | COMPILE | 0.043098 | 0.093661 | 0.105578 | — | — | — |
| pair_deque.test | COMPILE | 0.094121 | 0.218762 | 0.271513 | — | — | — |
| pair_list.test | COMPILE | 0.092134 | 0.212564 | 0.241753 | — | — | — |
| pair_map.test | COMPILE | 0.092204 | 0.223452 | 0.265537 | — | — | — |
| pair_set.test | COMPILE | 0.099365 | 0.219231 | 0.255427 | — | — | — |
| pair_vector.test | COMPILE | 0.093187 | 0.207894 | 0.250512 | — | — | — |
| pair_nest.test | COMPILE | 0.037142 | 0.086364 | 0.099393 | — | — | — |
| index_sequence.test | COMPILE | 0.031549 | 0.060805 | 0.073237 | — | — | — |
| and.test | COMPILE | 0.025056 | 0.042779 | 0.051929 | — | — | — |
| tag_of.test | COMPILE | 0.043420 | 0.087310 | 0.100449 | — | — | — |
| unused.test | COMPILE | 0.021623 | 0.055725 | 0.057985 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.043958 | 0.090640 | 0.098944 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.025356 | 0.072583 | 0.072832 | — | — | — |
| quick.test | RUN | 0.130041 | 0.294047 | 0.323376 | 0.000342 | 0.000850 | 0.000813 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 0.993×, 1.005× | 1.001× |
| clang | 1.003× | 1.006×, 0.999× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000812s | 0.000831s | 0.000835s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000819s | 0.000828s | 0.000783s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000818s | 0.000818s | 0.000807s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000798s | 0.000824s | 0.000843s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000812s | 0.000824s | 0.000828s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000818s | 0.000811s | 0.000831s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000837s | 0.000795s | 0.000819s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000824s | 0.000823s | 0.000840s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000809s | 0.000836s | 0.000822s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000814s | 0.000820s | 0.000813s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000808s | 0.000847s | 0.000792s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000801s | 0.000832s | 0.000820s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000812s | 0.000826s | 0.000828s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000805s | 0.000809s | 0.000804s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000815s | 0.000811s | 0.000824s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000835s | 0.000801s | 0.000810s | byte equality observed |
| adapt_struct.test | 10 | 0.000836s | 0.000801s | 0.000825s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000828s | 0.000799s | 0.000796s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000813s | 0.000790s | 0.000820s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000823s | 0.000818s | 0.000832s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000810s | 0.000790s | 0.000826s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000812s | 0.000805s | 0.000828s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000818s | 0.000784s | 0.000834s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000807s | 0.000826s | 0.000808s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000808s | 0.000836s | 0.000821s | byte equality observed |
| all.test | 10 | 0.000802s | 0.000819s | 0.000802s | byte equality observed |
| any.test | 10 | 0.000805s | 0.000814s | 0.000796s | byte equality observed |
| array.test | 10 | 0.000812s | 0.000797s | 0.000809s | byte equality observed |
| as_deque.test | 10 | 0.000806s | 0.000801s | 0.000778s | byte equality observed |
| as_list.test | 10 | 0.000853s | 0.000839s | 0.000808s | byte equality observed |
| as_map.test | 10 | 0.000864s | 0.000806s | 0.000816s | byte equality observed |
| as_map_assoc.test | 10 | 0.000819s | 0.000784s | 0.000816s | byte equality observed |
| as_set.test | 10 | 0.000824s | 0.000799s | 0.000826s | byte equality observed |
| as_vector.test | 10 | 0.000799s | 0.000837s | 0.000827s | byte equality observed |
| back_extended_deque.test | 10 | 0.000802s | 0.000795s | 0.000789s | byte equality observed |
| boost_array.test | 10 | 0.000805s | 0.000793s | 0.000818s | byte equality observed |
| boost_tuple.test | 10 | 0.000818s | 0.000813s | 0.000856s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000813s | 0.000790s | 0.000843s | byte equality observed |
| clear.test | 10 | 0.000814s | 0.000819s | 0.000820s | byte equality observed |
| cons.test | 10 | 0.000804s | 0.000848s | 0.000840s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000807s | 0.000818s | 0.000781s | byte equality observed |
| convert_deque.test | 10 | 0.000811s | 0.000815s | 0.000787s | byte equality observed |
| convert_list.test | 10 | 0.000788s | 0.000806s | 0.000777s | byte equality observed |
| convert_std_pair.test | 10 | 0.000796s | 0.000795s | 0.000801s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000814s | 0.000815s | 0.000831s | byte equality observed |
| convert_vector.test | 10 | 0.000807s | 0.000819s | 0.000834s | byte equality observed |
| copy.test | 10 | 0.000805s | 0.000786s | 0.000807s | byte equality observed |
| count.test | 10 | 0.000795s | 0.000790s | 0.000834s | byte equality observed |
| count_if.test | 10 | 0.000798s | 0.000770s | 0.000802s | byte equality observed |
| deduce_sequence.test | 10 | 0.000798s | 0.000790s | 0.000845s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000805s | 0.000782s | 0.000820s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000835s | 0.000805s | 0.000825s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000820s | 0.000795s | 0.000817s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000831s | 0.000804s | 0.000829s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000806s | 0.000798s | 0.000834s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000817s | 0.000784s | 0.000816s | byte equality observed |
| define_struct.test | 10 | 0.000845s | 0.000825s | 0.000801s | byte equality observed |
| define_struct_empty.test | 10 | 0.000852s | 0.000824s | 0.000813s | byte equality observed |
| define_struct_inline.test | 10 | 0.000813s | 0.000835s | 0.000832s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000815s | 0.000810s | 0.000839s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000816s | 0.000813s | 0.000811s | byte equality observed |
| define_struct_move.test | 10 | 0.000797s | 0.000809s | 0.000805s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000806s | 0.000806s | 0.000838s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000796s | 0.000815s | 0.000813s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000806s | 0.000822s | 0.000796s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000794s | 0.000830s | 0.000813s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000806s | 0.000800s | 0.000790s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000836s | 0.000789s | 0.000782s | byte equality observed |
| deque_comparison.test | 10 | 0.000800s | 0.000815s | 0.000817s | byte equality observed |
| deque_construction.test | 10 | 0.000790s | 0.000813s | 0.000810s | byte equality observed |
| deque_copy.test | 10 | 0.000810s | 0.000820s | 0.000794s | byte equality observed |
| deque_hash.test | 10 | 0.000816s | 0.000826s | 0.000776s | byte equality observed |
| deque_iterator.test | 10 | 0.000783s | 0.000795s | 0.000789s | byte equality observed |
| deque_make.test | 10 | 0.000811s | 0.000790s | 0.000792s | byte equality observed |
| deque_misc.test | 10 | 0.000818s | 0.000802s | 0.000823s | byte equality observed |
| deque_move.test | 10 | 0.000844s | 0.000818s | 0.000838s | byte equality observed |
| deque_mutate.test | 10 | 0.000820s | 0.000800s | 0.000826s | byte equality observed |
| deque_nest.test | 10 | 0.000813s | 0.000785s | 0.000802s | byte equality observed |
| deque_tie.test | 10 | 0.000819s | 0.000780s | 0.000805s | byte equality observed |
| deque_value_at.test | 10 | 0.000801s | 0.000804s | 0.000791s | byte equality observed |
| erase.test | 10 | 0.000807s | 0.000786s | 0.000832s | byte equality observed |
| erase_key.test | 10 | 0.000830s | 0.000830s | 0.000833s | byte equality observed |
| filter.test | 10 | 0.000812s | 0.000821s | 0.000811s | byte equality observed |
| filter_if.test | 10 | 0.000825s | 0.000832s | 0.000815s | byte equality observed |
| filter_view.test | 10 | 0.000823s | 0.000841s | 0.000826s | byte equality observed |
| find.test | 10 | 0.000804s | 0.000836s | 0.000823s | byte equality observed |
| find_if.test | 10 | 0.000798s | 0.000832s | 0.000842s | byte equality observed |
| flatten.test | 10 | 0.000796s | 0.000785s | 0.000815s | byte equality observed |
| flatten_view.test | 10 | 0.000816s | 0.000812s | 0.000796s | byte equality observed |
| fold.test | 10 | 0.000832s | 0.000821s | 0.000806s | byte equality observed |
| for_each.test | 10 | 0.000833s | 0.000809s | 0.000835s | byte equality observed |
| front_extended_deque.test | 10 | 0.000819s | 0.000793s | 0.000821s | byte equality observed |
| fused.test | 10 | 0.000825s | 0.000788s | 0.000795s | byte equality observed |
| fused_function_object.test | 10 | 0.000791s | 0.000811s | 0.000799s | byte equality observed |
| fused_procedure.test | 10 | 0.000798s | 0.000807s | 0.000788s | byte equality observed |
| github-176.test | 10 | 0.000793s | 0.000798s | 0.000782s | byte equality observed |
| hash.test | 10 | 0.000807s | 0.000831s | 0.000788s | byte equality observed |
| identity_view.test | 10 | 0.000832s | 0.000852s | 0.000811s | byte equality observed |
| insert.test | 10 | 0.000832s | 0.000842s | 0.000817s | byte equality observed |
| insert_range.test | 10 | 0.000837s | 0.000814s | 0.000812s | byte equality observed |
| invoke.test | 10 | 0.000804s | 0.000807s | 0.000796s | byte equality observed |
| invoke_function_object.test | 10 | 0.000795s | 0.000813s | 0.000813s | byte equality observed |
| invoke_procedure.test | 10 | 0.000809s | 0.000802s | 0.000799s | byte equality observed |
| io.test | 10 | 0.000898s | 0.000884s | 0.000901s | byte equality observed |
| iter_fold.test | 10 | 0.000801s | 0.000837s | 0.000831s | byte equality observed |
| iterator_range.test | 10 | 0.000823s | 0.000826s | 0.000842s | byte equality observed |
| join.test | 10 | 0.000811s | 0.000827s | 0.000857s | byte equality observed |
| joint_view.test | 10 | 0.000826s | 0.000824s | 0.000834s | byte equality observed |
| list_comparison.test | 10 | 0.000782s | 0.000786s | 0.000828s | byte equality observed |
| list_construction.test | 10 | 0.000787s | 0.000788s | 0.000789s | byte equality observed |
| list_copy.test | 10 | 0.000793s | 0.000798s | 0.000819s | byte equality observed |
| list_hash.test | 10 | 0.000821s | 0.000796s | 0.000832s | byte equality observed |
| list_iterator.test | 10 | 0.000806s | 0.000811s | 0.000822s | byte equality observed |
| list_make.test | 10 | 0.000800s | 0.000832s | 0.000808s | byte equality observed |
| list_misc.test | 10 | 0.000818s | 0.000823s | 0.000812s | byte equality observed |
| list_mutate.test | 10 | 0.000781s | 0.000804s | 0.000813s | byte equality observed |
| list_nest.test | 10 | 0.000806s | 0.000814s | 0.000813s | byte equality observed |
| list_tie.test | 10 | 0.000815s | 0.000813s | 0.000803s | byte equality observed |
| list_value_at.test | 10 | 0.000810s | 0.000803s | 0.000794s | byte equality observed |
| make_fused.test | 10 | 0.000820s | 0.000821s | 0.000802s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000806s | 0.000820s | 0.000805s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000810s | 0.000798s | 0.000785s | byte equality observed |
| make_list.test | 10 | 0.000819s | 0.000796s | 0.000799s | byte equality observed |
| make_unfused.test | 10 | 0.000797s | 0.000787s | 0.000795s | byte equality observed |
| make_vector.test | 10 | 0.000815s | 0.000780s | 0.000788s | byte equality observed |
| map.test | 10 | 0.000832s | 0.000833s | 0.000816s | byte equality observed |
| map_comparison.test | 10 | 0.000809s | 0.000811s | 0.000839s | byte equality observed |
| map_construction.test | 10 | 0.000794s | 0.000785s | 0.000847s | byte equality observed |
| map_copy.test | 10 | 0.000786s | 0.000822s | 0.000826s | byte equality observed |
| map_misc.test | 10 | 0.000814s | 0.000787s | 0.000842s | byte equality observed |
| map_move.test | 10 | 0.000803s | 0.000793s | 0.000807s | byte equality observed |
| map_mutate.test | 10 | 0.000783s | 0.000786s | 0.000834s | byte equality observed |
| map_tie.test | 10 | 0.000809s | 0.000787s | 0.000823s | byte equality observed |
| move.test | 10 | 0.000828s | 0.000825s | 0.000816s | byte equality observed |
| nil.test | 10 | 0.000789s | 0.000831s | 0.000822s | byte equality observed |
| none.test | 10 | 0.000780s | 0.000774s | 0.000799s | byte equality observed |
| nview.test | 10 | 0.000813s | 0.000807s | 0.000804s | byte equality observed |
| pop_back.test | 10 | 0.000819s | 0.000807s | 0.000822s | byte equality observed |
| pop_front.test | 10 | 0.000847s | 0.000834s | 0.000848s | byte equality observed |
| push_back.test | 10 | 0.000854s | 0.000817s | 0.000822s | byte equality observed |
| push_front.test | 10 | 0.000834s | 0.000849s | 0.000808s | byte equality observed |
| quick.test | 10 | 0.000366s | 0.000777s | 0.000774s | byte equality observed |
| ref_vector.test | 10 | 0.000821s | 0.000778s | 0.000799s | byte equality observed |
| remove.test | 10 | 0.000838s | 0.000819s | 0.000806s | byte equality observed |
| remove_if.test | 10 | 0.000826s | 0.000832s | 0.000819s | byte equality observed |
| repetitive_view.test | 10 | 0.000789s | 0.000795s | 0.000788s | byte equality observed |
| replace.test | 10 | 0.000805s | 0.000810s | 0.000816s | byte equality observed |
| replace_if.test | 10 | 0.000841s | 0.000825s | 0.000823s | byte equality observed |
| reverse.test | 10 | 0.000829s | 0.000814s | 0.000821s | byte equality observed |
| reverse_fold.test | 10 | 0.000800s | 0.000820s | 0.000811s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000808s | 0.000785s | 0.000807s | byte equality observed |
| reverse_view.test | 10 | 0.000831s | 0.000812s | 0.000817s | byte equality observed |
| segmented_find.test | 10 | 0.000801s | 0.000765s | 0.000792s | byte equality observed |
| segmented_find_if.test | 10 | 0.000799s | 0.000790s | 0.000788s | byte equality observed |
| segmented_fold.test | 10 | 0.000827s | 0.000826s | 0.000788s | byte equality observed |
| segmented_for_each.test | 10 | 0.000829s | 0.000808s | 0.000819s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000840s | 0.000803s | 0.000820s | byte equality observed |
| set.test | 10 | 0.000832s | 0.000822s | 0.000809s | byte equality observed |
| single_view.test | 10 | 0.000804s | 0.000807s | 0.000806s | byte equality observed |
| std_array.test | 10 | 0.000806s | 0.000792s | 0.000790s | byte equality observed |
| std_pair.test | 10 | 0.000821s | 0.000819s | 0.000807s | byte equality observed |
| std_tuple.test | 10 | 0.000815s | 0.000792s | 0.000821s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000798s | 0.000782s | 0.000779s | byte equality observed |
| swap.test | 10 | 0.000808s | 0.000823s | 0.000804s | byte equality observed |
| transform.test | 10 | 0.000813s | 0.000833s | 0.000834s | byte equality observed |
| transform_view.test | 10 | 0.000839s | 0.000823s | 0.000832s | byte equality observed |
| tuple_comparison.test | 10 | 0.000778s | 0.000798s | 0.000809s | byte equality observed |
| tuple_construction.test | 10 | 0.000813s | 0.000780s | 0.000775s | byte equality observed |
| tuple_conversion.test | 10 | 0.000791s | 0.000799s | 0.000791s | byte equality observed |
| tuple_copy.test | 10 | 0.000807s | 0.000797s | 0.000839s | byte equality observed |
| tuple_element.test | 10 | 0.000816s | 0.000801s | 0.000846s | byte equality observed |
| tuple_hash.test | 10 | 0.000796s | 0.000819s | 0.000825s | byte equality observed |
| tuple_make.test | 10 | 0.000791s | 0.000801s | 0.000807s | byte equality observed |
| tuple_misc.test | 10 | 0.000808s | 0.000809s | 0.000787s | byte equality observed |
| tuple_mutate.test | 10 | 0.000821s | 0.000802s | 0.000783s | byte equality observed |
| tuple_nest.test | 10 | 0.000809s | 0.000772s | 0.000782s | byte equality observed |
| tuple_tie.test | 10 | 0.000813s | 0.000814s | 0.000789s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000801s | 0.000770s | 0.000832s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000807s | 0.000788s | 0.000776s | byte equality observed |
| unfused.test | 10 | 0.000833s | 0.000801s | 0.000792s | byte equality observed |
| unfused_typed.test | 10 | 0.000811s | 0.000829s | 0.000796s | byte equality observed |
| vector_comparison.test | 10 | 0.000788s | 0.000826s | 0.000795s | byte equality observed |
| vector_construction.test | 10 | 0.000786s | 0.000815s | 0.000813s | byte equality observed |
| vector_conversion.test | 10 | 0.000780s | 0.000785s | 0.000801s | byte equality observed |
| vector_copy.test | 10 | 0.000793s | 0.000794s | 0.000824s | byte equality observed |
| vector_hash.test | 10 | 0.000815s | 0.000798s | 0.000825s | byte equality observed |
| vector_iterator.test | 10 | 0.000791s | 0.000801s | 0.000801s | byte equality observed |
| vector_make.test | 10 | 0.000805s | 0.000814s | 0.000788s | byte equality observed |
| vector_misc.test | 10 | 0.000806s | 0.000829s | 0.000815s | byte equality observed |
| vector_move.test | 10 | 0.000793s | 0.000828s | 0.000815s | byte equality observed |
| vector_mutate.test | 10 | 0.000798s | 0.000811s | 0.000773s | byte equality observed |
| vector_n.test | 10 | 0.000799s | 0.000807s | 0.000801s | byte equality observed |
| vector_nest.test | 10 | 0.000818s | 0.000787s | 0.000794s | byte equality observed |
| vector_tie.test | 10 | 0.000806s | 0.000820s | 0.000805s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000795s | 0.000806s | 0.000814s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000797s | 0.000788s | 0.000762s | byte equality observed |
| vector_value_at.test | 10 | 0.000807s | 0.000793s | 0.000776s | byte equality observed |
| zip.test | 10 | 0.000795s | 0.000791s | 0.000770s | byte equality observed |
| zip2.test | 10 | 0.000797s | 0.000789s | 0.000792s | byte equality observed |
| zip_ignore.test | 10 | 0.000809s | 0.000789s | 0.000791s | byte equality observed |
| zip_view.test | 10 | 0.000798s | 0.000779s | 0.000801s | byte equality observed |
| zip_view2.test | 10 | 0.000821s | 0.000813s | 0.000791s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000782s | 0.000798s | 0.000809s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
