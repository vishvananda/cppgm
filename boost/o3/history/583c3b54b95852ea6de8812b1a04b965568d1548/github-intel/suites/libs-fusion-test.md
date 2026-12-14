# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.283247 | 0.617025 | 0.812742 | 0.001008 | 0.001132 | 0.001205 |
| any.test | RUN | 0.273959 | 0.583577 | 0.771335 | 0.001244 | 0.001224 | 0.001157 |
| clear.test | RUN | 0.203485 | 0.557036 | 0.636473 | 0.001153 | 0.001206 | 0.001033 |
| copy.test | RUN | 0.168900 | 0.416384 | 0.508415 | 0.001174 | 0.001195 | 0.001161 |
| count.test | RUN | 0.191239 | 0.450497 | 0.576856 | 0.001194 | 0.001336 | 0.001261 |
| count_if.test | RUN | 0.177458 | 0.417412 | 0.520589 | 0.001131 | 0.001322 | 0.001231 |
| erase.test | RUN | 0.254192 | 0.758455 | 0.861804 | 0.001247 | 0.001310 | 0.001110 |
| erase_key.test | RUN | 0.246535 | 0.756450 | 0.816848 | 0.001092 | 0.001207 | 0.001029 |
| filter.test | RUN | 0.228629 | 0.632656 | 0.724232 | 0.001265 | 0.001375 | 0.001194 |
| filter_if.test | RUN | 0.255007 | 0.741488 | 0.858847 | 0.001234 | 0.001126 | 0.001221 |
| find.test | RUN | 0.217291 | 0.508889 | 0.651165 | 0.001137 | 0.001210 | 0.001195 |
| find_if.test | RUN | 0.207742 | 0.466003 | 0.601934 | 0.001230 | 0.001125 | 0.001363 |
| fold.test | RUN | 0.226055 | 0.577653 | 0.734249 | 0.001391 | 0.001436 | 0.001190 |
| for_each.test | RUN | 0.198546 | 0.522351 | 0.645523 | 0.001330 | 0.001308 | 0.001137 |
| insert.test | RUN | 0.300189 | 0.945989 | 1.046591 | 0.001187 | 0.001216 | 0.001323 |
| insert_range.test | RUN | 0.303429 | 0.944542 | 1.046447 | 0.001143 | 0.001296 | 0.001076 |
| iter_fold.test | RUN | 0.340699 | 0.880466 | 1.212903 | 0.001220 | 0.001254 | 0.001244 |
| move.test | RUN | 0.171885 | 0.420925 | 0.519164 | 0.001209 | 0.001105 | 0.001054 |
| none.test | RUN | 0.274561 | 0.597288 | 0.787897 | 0.001212 | 0.001220 | 0.001246 |
| pop_back.test | RUN | 0.281328 | 0.809629 | 0.928412 | 0.001160 | 0.001165 | 0.001172 |
| pop_front.test | RUN | 0.237926 | 0.668627 | 0.751392 | 0.001340 | 0.001116 | 0.001254 |
| push_back.test | RUN | 0.296700 | 0.947429 | 1.015488 | 0.001258 | 0.001291 | 0.001250 |
| push_front.test | RUN | 0.262265 | 0.778668 | 0.869265 | 0.001260 | 0.001200 | 0.001194 |
| remove.test | RUN | 0.290355 | 0.869797 | 1.027316 | 0.001142 | 0.001225 | 0.001098 |
| remove_if.test | RUN | 0.262626 | 0.736564 | 0.868705 | 0.001289 | 0.001351 | 0.001196 |
| replace.test | RUN | 0.250002 | 0.728167 | 0.797210 | 0.001213 | 0.001225 | 0.001154 |
| replace_if.test | RUN | 0.246647 | 0.719358 | 0.795047 | 0.001201 | 0.001185 | 0.001046 |
| reverse_fold.test | RUN | 0.384634 | 0.975143 | 1.367487 | 0.001281 | 0.001324 | 0.001150 |
| reverse_iter_fold.test | RUN | 0.381161 | 1.012523 | 1.422341 | 0.001308 | 0.001166 | 0.001197 |
| reverse.test | RUN | 0.238429 | 0.747609 | 0.806116 | 0.001121 | 0.001240 | 0.001070 |
| segmented_for_each.test | RUN | 0.409252 | 1.397233 | 1.685408 | 0.001278 | 0.001334 | 0.001053 |
| segmented_find.test | RUN | 0.258379 | 0.721362 | 0.897849 | 0.001069 | 0.001152 | 0.001239 |
| segmented_find_if.test | RUN | 0.254308 | 0.724183 | 0.885349 | 0.001064 | 0.001199 | 0.001164 |
| segmented_fold.test | RUN | 0.310674 | 0.968732 | 1.202450 | 0.001281 | 0.001240 | 0.001244 |
| transform.test | RUN | 0.262675 | 0.772756 | 0.873217 | 0.001312 | 0.001227 | 0.001230 |
| join.test | RUN | 0.187523 | 0.470378 | 0.588663 | 0.001296 | 0.001249 | 0.001232 |
| zip.test | RUN | 0.321977 | 0.870854 | 1.132053 | 0.001110 | 0.001181 | 0.001274 |
| zip2.test | RUN | 0.320109 | 0.854717 | 1.111111 | 0.001205 | 0.001259 | 0.001123 |
| zip_ignore.test | RUN | 0.244874 | 0.575649 | 0.728839 | 0.001097 | 0.001286 | 0.001063 |
| flatten.test | RUN | 0.237429 | 0.650019 | 0.747446 | 0.001064 | 0.001224 | 0.001253 |
| ticket-5490.test | COMPILE | 0.123597 | 0.275244 | 0.337538 | — | — | — |
| as_deque.test | RUN | 0.229231 | 0.610087 | 0.794213 | 0.001300 | 0.001166 | 0.001250 |
| as_list.test | RUN | 0.256526 | 0.773981 | 0.863527 | 0.001202 | 0.001377 | 0.001143 |
| as_map.test | RUN | 0.252984 | 0.750231 | 0.870102 | 0.001142 | 0.001057 | 0.001341 |
| as_map_assoc.test | RUN | 0.260993 | 0.696926 | 0.826490 | 0.001201 | 0.001208 | 0.001231 |
| as_set.test | RUN | 0.290280 | 0.873131 | 0.997212 | 0.001316 | 0.001216 | 0.001185 |
| as_vector.test | RUN | 0.263523 | 0.800317 | 0.882540 | 0.001356 | 0.001171 | 0.001086 |
| boost_tuple.test | RUN | 0.267393 | 0.759732 | 0.852703 | 0.001090 | 0.001168 | 0.001180 |
| boost_tuple_iterator.test | RUN | 0.176551 | 0.442200 | 0.534463 | 0.001306 | 0.001129 | 0.001023 |
| cons.test | RUN | 0.329755 | 0.867829 | 1.041652 | 0.001212 | 0.001397 | 0.001264 |
| convert_boost_tuple.test | RUN | 0.207938 | 0.670856 | 0.674999 | 0.001338 | 0.001255 | 0.001128 |
| convert_deque.test | RUN | 0.208157 | 0.661554 | 0.675440 | 0.000948 | 0.001116 | 0.001104 |
| convert_list.test | RUN | 0.205753 | 0.679916 | 0.670019 | 0.001216 | 0.001154 | 0.001091 |
| convert_std_pair.test | RUN | 0.218266 | 0.676454 | 0.687536 | 0.001141 | 0.001245 | 0.001155 |
| convert_std_tuple.test | RUN | 0.204430 | 0.656077 | 0.671277 | 0.001204 | 0.001154 | 0.001074 |
| convert_vector.test | RUN | 0.208345 | 0.665337 | 0.678750 | 0.001042 | 0.001166 | 0.001011 |
| filter_view.test | RUN | 0.247047 | 0.680677 | 0.818290 | 0.001060 | 0.001192 | 0.001202 |
| hash.test | RUN | 0.241918 | 0.631611 | 0.768365 | 0.001208 | 0.001343 | 0.001334 |
| io.test | RUN | 0.262664 | 0.907313 | 0.935233 | 0.001137 | 0.001455 | 0.001461 |
| iterator_range.test | RUN | 0.235674 | 0.668919 | 0.765764 | 0.001230 | 0.001280 | 0.001135 |
| joint_view.test | RUN | 0.320917 | 1.125188 | 1.176250 | 0.001242 | 0.001407 | 0.001320 |
| list_comparison.test | RUN | 0.181759 | 0.462873 | 0.556377 | 0.001212 | 0.001133 | 0.001169 |
| list_construction.test | RUN | 0.180234 | 0.442232 | 0.556715 | 0.001071 | 0.001221 | 0.001216 |
| list_copy.test | RUN | 0.272704 | 0.824058 | 0.954093 | 0.001236 | 0.001084 | 0.001262 |
| list_iterator.test | RUN | 0.181020 | 0.458623 | 0.523339 | 0.001166 | 0.001368 | 0.001207 |
| list_hash.test | RUN | 0.244427 | 0.921812 | 0.765258 | 0.001284 | 0.001326 | 0.001135 |
| list_make.test | RUN | 0.189495 | 0.492189 | 0.605146 | 0.001390 | 0.001128 | 0.001146 |
| list_misc.test | RUN | 0.243424 | 0.589501 | 0.719602 | 0.001134 | 0.001186 | 0.001092 |
| list_mutate.test | RUN | 0.165230 | 0.388961 | 0.473799 | 0.001404 | 0.001104 | 0.001150 |
| list_nest.test | RUN | 0.338543 | 1.141569 | 1.349399 | 0.001090 | 0.001127 | 0.001139 |
| list_tie.test | RUN | 0.179591 | 0.440519 | 0.528279 | 0.001362 | 0.001216 | 0.001135 |
| list_value_at.test | RUN | 0.169807 | 0.425855 | 0.497620 | 0.001257 | 0.001187 | 0.001181 |
| deque_comparison.test | RUN | 0.176760 | 0.456816 | 0.579539 | 0.001070 | 0.001312 | 0.001083 |
| deque_construction.test | RUN | 0.178725 | 0.439599 | 0.542658 | 0.001514 | 0.001230 | 0.001032 |
| deque_copy.test | RUN | 0.261979 | 0.769320 | 0.864916 | 0.001120 | 0.001206 | 0.001206 |
| deque_iterator.test | RUN | 0.175545 | 0.461689 | 0.523711 | 0.001168 | 0.001234 | 0.001230 |
| deque_hash.test | RUN | 0.245005 | 0.893734 | 0.772696 | 0.001158 | 0.001219 | 0.001116 |
| deque_is_constructible.test | COMPILE | 0.099503 | 0.201355 | 0.236647 | — | — | — |
| deque_make.test | RUN | 0.182706 | 0.472606 | 0.569608 | 0.001308 | 0.001180 | 0.001055 |
| deque_misc.test | RUN | 0.240885 | 0.590031 | 0.693758 | 0.000845 | 0.001335 | 0.001198 |
| deque_move.test | RUN | 0.185506 | 0.483974 | 0.546918 | 0.001198 | 0.001191 | 0.001035 |
| deque_mutate.test | RUN | 0.166479 | 0.385008 | 0.472149 | 0.001105 | 0.001229 | 0.001071 |
| deque_nest.test | RUN | 0.525172 | 1.823657 | 2.124525 | 0.001236 | 0.001212 | 0.001218 |
| deque_tie.test | RUN | 0.170496 | 0.414796 | 0.493585 | 0.001236 | 0.001196 | 0.001116 |
| deque_value_at.test | RUN | 0.172845 | 0.413849 | 0.506884 | 0.001180 | 0.001192 | 0.001078 |
| front_extended_deque.test | RUN | 0.246002 | 0.600812 | 0.733625 | 0.001155 | 0.001344 | 0.001174 |
| back_extended_deque.test | RUN | 0.242965 | 0.597747 | 0.721697 | 0.001078 | 0.001344 | 0.001085 |
| make_list.test | RUN | 0.197445 | 0.494107 | 0.611348 | 0.001376 | 0.001303 | 0.001155 |
| make_vector.test | RUN | 0.185715 | 0.483647 | 0.553072 | 0.001168 | 0.001385 | 0.001124 |
| map.test | RUN | 0.256012 | 0.758833 | 0.846678 | 0.001421 | 0.001321 | 0.001113 |
| map_comparison.test | RUN | 0.184795 | 0.479675 | 0.556607 | 0.001177 | 0.001253 | 0.001146 |
| map_construction.test | RUN | 0.183662 | 0.456071 | 0.550217 | 0.001057 | 0.001196 | 0.001142 |
| map_copy.test | RUN | 0.222618 | 0.579881 | 0.695263 | 0.001088 | 0.001173 | 0.001136 |
| map_misc.test | RUN | 0.235881 | 0.589626 | 0.688441 | 0.001126 | 0.001204 | 0.001442 |
| map_move.test | RUN | 0.185069 | 0.486451 | 0.538091 | 0.001208 | 0.001346 | 0.001107 |
| map_mutate.test | RUN | 0.165729 | 0.395778 | 0.477923 | 0.001214 | 0.001186 | 0.001017 |
| map_tie.test | RUN | 0.172191 | 0.398439 | 0.498213 | 0.001088 | 0.001190 | 0.001218 |
| nil.test | RUN | 0.117987 | 0.276022 | 0.344931 | 0.001358 | 0.001350 | 0.001088 |
| nview.test | RUN | 0.230201 | 0.580090 | 0.707951 | 0.000949 | 0.001350 | 0.001129 |
| reverse_view.test | RUN | 0.317262 | 0.962102 | 1.054599 | 0.001240 | 0.001442 | 0.001175 |
| segmented_iterator_range.test | RUN | 0.355543 | 1.156621 | 1.305899 | 0.001374 | 0.001249 | 0.001161 |
| set.test | RUN | 0.230411 | 0.652526 | 0.744574 | 0.001187 | 0.001208 | 0.001165 |
| single_view.test | RUN | 0.209174 | 0.599970 | 0.677076 | 0.001240 | 0.001117 | 0.001085 |
| std_pair.test | RUN | 0.272271 | 0.761681 | 0.859964 | 0.001212 | 0.001143 | 0.001212 |
| boost_array.test | RUN | 0.224232 | 0.528593 | 0.628386 | 0.001247 | 0.001200 | 0.001126 |
| array.test | RUN | 0.220035 | 0.521107 | 0.636855 | 0.001159 | 0.001188 | 0.001089 |
| std_array.test | RUN | 0.227084 | 0.515305 | 0.611027 | 0.001130 | 0.001262 | 0.001207 |
| tuple_comparison.test | RUN | 0.193311 | 0.484903 | 0.582525 | 0.001222 | 0.001212 | 0.001121 |
| tuple_construction.test | RUN | 0.197791 | 0.490080 | 0.588045 | 0.001103 | 0.001199 | 0.001121 |
| tuple_conversion.test | RUN | 0.445927 | 1.534296 | 1.942769 | 0.001135 | 0.001138 | 0.001064 |
| tuple_copy.test | RUN | 0.287623 | 0.873618 | 1.014502 | 0.001151 | 0.001189 | 0.001141 |
| tuple_element.test | RUN | 0.182344 | 0.441487 | 0.553315 | 0.001264 | 0.001197 | 0.001131 |
| tuple_make.test | RUN | 0.198228 | 0.508130 | 0.605941 | 0.001073 | 0.001166 | 0.001044 |
| tuple_misc.test | RUN | 0.254511 | 0.626404 | 0.733553 | 0.001438 | 0.001316 | 0.001086 |
| tuple_mutate.test | RUN | 0.178039 | 0.406648 | 0.550788 | 0.001228 | 0.001208 | 0.001107 |
| tuple_nest.test | RUN | 0.769099 | 3.180445 | 3.606114 | 0.001190 | 0.001331 | 0.001202 |
| tuple_hash.test | RUN | 0.255870 | 0.922803 | 0.764055 | 0.001318 | 0.001198 | 0.001068 |
| tuple_tie.test | RUN | 0.187934 | 0.461662 | 0.565607 | 0.001398 | 0.001161 | 0.001045 |
| tuple_traits__maybe_variadic.test | RUN | 0.202782 | 0.573714 | 0.590830 | 0.001097 | 0.001176 | 0.001104 |
| tuple_traits__no_variadic.test | RUN | 0.224903 | 0.579383 | 0.645264 | 0.001207 | 0.001207 | 0.001229 |
| transform_view.test | RUN | 0.300438 | 0.951980 | 1.044433 | 0.001448 | 0.001232 | 0.001042 |
| identity_view.test | RUN | 0.285338 | 0.876936 | 0.989570 | 0.001268 | 0.001248 | 0.001336 |
| vector_comparison.test | RUN | 0.181974 | 0.479528 | 0.575655 | 0.001186 | 0.001156 | 0.001158 |
| vector_construction.test | RUN | 0.185762 | 0.439908 | 0.535070 | 0.001062 | 0.001237 | 0.001094 |
| vector_conversion.test | RUN | 0.545218 | 2.069624 | 2.498185 | 0.001214 | 0.001356 | 0.001079 |
| vector_copy.test | RUN | 0.283903 | 0.873221 | 0.978216 | 0.001100 | 0.001165 | 0.001140 |
| vector_iterator.test | RUN | 0.176889 | 0.470944 | 0.534810 | 0.001199 | 0.001211 | 0.001155 |
| vector_make.test | RUN | 0.191964 | 0.488736 | 0.571604 | 0.001108 | 0.001352 | 0.001218 |
| vector_misc.test | RUN | 0.242092 | 0.602134 | 0.704366 | 0.001251 | 0.001125 | 0.001115 |
| vector_move.test | RUN | 0.186264 | 0.483690 | 0.550731 | 0.000876 | 0.001303 | 0.001195 |
| vector_mutate.test | RUN | 0.170223 | 0.395487 | 0.520760 | 0.001138 | 0.001037 | 0.001189 |
| vector_n.test | RUN | 0.206709 | 0.499764 | 0.633925 | 0.001243 | 0.001371 | 0.001149 |
| vector_nest.test | RUN | 0.775007 | 3.354402 | 3.691704 | 0.001235 | 0.001214 | 0.001161 |
| vector_hash.test | RUN | 0.247167 | 0.911308 | 0.716822 | 0.001161 | 0.001156 | 0.001139 |
| vector_tie.test | RUN | 0.176414 | 0.441390 | 0.528547 | 0.001269 | 0.001271 | 0.001074 |
| vector_traits__maybe_variadic.test | RUN | 0.189480 | 0.487310 | 0.542921 | 0.001337 | 0.001205 | 0.001126 |
| vector_traits__no_variadic.test | RUN | 0.204208 | 0.547360 | 0.569547 | 0.001176 | 0.001316 | 0.000762 |
| vector_value_at.test | RUN | 0.170331 | 0.401769 | 0.499602 | 0.001153 | 0.001330 | 0.001122 |
| zip_view.test | RUN | 0.346446 | 0.973718 | 1.322676 | 0.001454 | 0.001389 | 0.001175 |
| zip_view2.test | RUN | 0.283835 | 0.769566 | 0.951767 | 0.001330 | 0.001146 | 0.001029 |
| zip_view_ignore.test | RUN | 0.266547 | 0.697427 | 0.848248 | 0.001180 | 0.001127 | 0.001014 |
| repetitive_view.test | RUN | 0.456354 | 1.272970 | 1.606560 | 0.001212 | 0.001183 | 0.001168 |
| deduce_sequence.test | RUN | 0.210684 | 0.539053 | 0.638421 | 0.001119 | 0.001147 | 0.001214 |
| adapt_adt_named.test | RUN | 0.261954 | 0.785227 | 0.876730 | 0.001186 | 0.001224 | 0.001060 |
| adapt_adt_named_empty.test | RUN | 0.237127 | 0.623042 | 0.701248 | 0.001144 | 0.001169 | 0.001072 |
| adapt_adt.test | RUN | 0.297361 | 1.022107 | 1.005204 | 0.001222 | 0.001314 | 0.001160 |
| adapt_adt_empty.test | RUN | 0.225283 | 0.633795 | 0.702265 | 0.001254 | 0.001336 | 0.001328 |
| adapt_assoc_adt_named.test | RUN | 0.287504 | 0.793445 | 0.906637 | 0.001184 | 0.001315 | 0.001126 |
| adapt_assoc_adt_named_empty.test | RUN | 0.227314 | 0.626153 | 0.684651 | 0.001251 | 0.001145 | 0.001240 |
| adapt_assoc_adt.test | RUN | 0.298821 | 0.825298 | 0.952678 | 0.001168 | 0.000951 | 0.001068 |
| adapt_assoc_adt_empty.test | RUN | 0.222507 | 0.630164 | 0.689183 | 0.001309 | 0.001320 | 0.001166 |
| adapt_assoc_struct_named.test | RUN | 0.280507 | 0.792566 | 0.870070 | 0.001126 | 0.001129 | 0.001107 |
| adapt_assoc_struct_named_empty.test | RUN | 0.224252 | 0.620340 | 0.680974 | 0.001100 | 0.001063 | 0.000996 |
| adapt_assoc_struct.test | RUN | 0.254013 | 0.738792 | 0.831905 | 0.001074 | 0.001229 | 0.001157 |
| adapt_assoc_struct_empty.test | RUN | 0.221722 | 0.618074 | 0.694039 | 0.001154 | 0.001375 | 0.001112 |
| adapt_assoc_tpl_adt.test | RUN | 0.307510 | 0.855280 | 0.957890 | 0.001128 | 0.001185 | 0.001219 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.228275 | 0.628420 | 0.679847 | 0.001218 | 0.001190 | 0.001244 |
| adapt_assoc_tpl_struct.test | RUN | 0.255246 | 0.734513 | 0.806037 | 0.001272 | 0.001251 | 0.001047 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.224964 | 0.634505 | 0.696305 | 0.001139 | 0.001195 | 0.001205 |
| adapt_struct_named.test | RUN | 0.257960 | 0.755874 | 0.811184 | 0.001147 | 0.001199 | 0.001134 |
| adapt_struct_named_empty.test | RUN | 0.229720 | 0.627999 | 0.696157 | 0.001239 | 0.001065 | 0.001182 |
| adapt_struct.test | RUN | 0.284585 | 0.875322 | 0.928344 | 0.001176 | 0.001168 | 0.001193 |
| adapt_struct_empty.test | RUN | 0.227634 | 0.633937 | 0.694320 | 0.001502 | 0.001331 | 0.001224 |
| adapt_tpl_adt.test | RUN | 0.292191 | 0.990158 | 0.964813 | 0.001173 | 0.001287 | 0.001072 |
| adapt_tpl_adt_empty.test | RUN | 0.228573 | 0.630825 | 0.693942 | 0.001150 | 0.001200 | 0.001081 |
| adapt_tpl_struct.test | RUN | 0.243278 | 0.690422 | 0.764206 | 0.001339 | 0.001312 | 0.001388 |
| adapt_tpl_struct_empty.test | RUN | 0.220962 | 0.636495 | 0.694504 | 0.001261 | 0.001302 | 0.001052 |
| adt_attribute_proxy.test | RUN | 0.252728 | 0.600176 | 0.724013 | 0.001269 | 0.001377 | 0.001115 |
| define_struct.test | RUN | 0.316193 | 0.847973 | 0.963007 | 0.001189 | 0.001260 | 0.001140 |
| define_struct_empty.test | RUN | 0.268355 | 0.700111 | 0.789528 | 0.001198 | 0.001090 | 0.001134 |
| define_struct_move.test | RUN | 0.171695 | 0.398239 | 0.469745 | 0.001370 | 0.001383 | 0.001130 |
| define_struct_inline.test | RUN | 0.328003 | 1.023303 | 1.087489 | 0.001314 | 0.001348 | 0.001135 |
| define_struct_inline_empty.test | RUN | 0.267245 | 0.706138 | 0.789378 | 0.001227 | 0.001198 | 0.001261 |
| define_struct_inline_move.test | RUN | 0.172870 | 0.395293 | 0.474422 | 0.001188 | 0.001227 | 0.001128 |
| define_assoc_struct.test | RUN | 0.297237 | 0.818673 | 0.934495 | 0.001228 | 0.001231 | 0.001083 |
| define_assoc_struct_empty.test | RUN | 0.264121 | 0.702935 | 0.800793 | 0.001123 | 0.001224 | 0.001198 |
| define_assoc_struct_move.test | RUN | 0.175483 | 0.387461 | 0.469949 | 0.001125 | 0.001190 | 0.001259 |
| define_tpl_struct.test | RUN | 0.299763 | 0.832484 | 0.932118 | 0.001212 | 0.001253 | 0.001152 |
| define_tpl_struct_empty.test | RUN | 0.270418 | 0.693342 | 0.799474 | 0.001198 | 0.001182 | 0.001178 |
| define_tpl_struct_move.test | RUN | 0.171746 | 0.402711 | 0.491810 | 0.001000 | 0.001121 | 0.001205 |
| define_tpl_struct_inline.test | RUN | 0.302787 | 0.957396 | 1.016213 | 0.001277 | 0.001354 | 0.001110 |
| define_tpl_struct_inline_empty.test | RUN | 0.264320 | 0.717750 | 0.795870 | 0.001178 | 0.001143 | 0.001127 |
| define_tpl_struct_inline_move.test | RUN | 0.171882 | 0.383159 | 0.491897 | 0.001214 | 0.001385 | 0.001110 |
| define_assoc_tpl_struct.test | RUN | 0.299369 | 0.803023 | 0.948087 | 0.001263 | 0.001265 | 0.001098 |
| define_assoc_tpl_struct_empty.test | RUN | 0.267464 | 0.693100 | 0.800658 | 0.001103 | 0.001161 | 0.001079 |
| define_assoc_tpl_struct_move.test | RUN | 0.173250 | 0.393222 | 0.480040 | 0.001126 | 0.001139 | 0.001183 |
| std_tuple.test | RUN | 0.180489 | 0.444208 | 0.541167 | 0.001171 | 0.001246 | 0.001180 |
| std_tuple_iterator.test | RUN | 0.175704 | 0.465976 | 0.526159 | 0.001238 | 0.001273 | 0.001111 |
| ref_vector.test | RUN | 0.201287 | 0.463750 | 0.558616 | 0.001212 | 0.001306 | 0.001166 |
| flatten_view.test | RUN | 0.216067 | 0.587375 | 0.671508 | 0.001207 | 0.001420 | 0.001078 |
| github-159.test | COMPILE | 0.095993 | 0.213704 | 0.253033 | — | — | — |
| github-176.test | RUN | 0.205046 | 0.522152 | 0.576712 | 0.001327 | 0.001210 | 0.001122 |
| size.test | COMPILE | 0.169449 | 0.366432 | 0.446556 | — | — | — |
| fused.test | RUN | 0.242356 | 0.544875 | 0.657383 | 0.001186 | 0.001294 | 0.001091 |
| fused_function_object.test | RUN | 0.176942 | 0.421370 | 0.509230 | 0.001189 | 0.001109 | 0.001019 |
| fused_procedure.test | RUN | 0.233932 | 0.529232 | 0.633397 | 0.001098 | 0.001216 | 0.001135 |
| unfused.test | RUN | 0.182664 | 0.431109 | 0.528847 | 0.001040 | 0.001339 | 0.001082 |
| unfused_typed.test | RUN | 0.188664 | 0.466315 | 0.533806 | 0.001227 | 0.001229 | 0.001115 |
| make_fused.test | RUN | 0.236323 | 0.546168 | 0.666267 | 0.001244 | 0.001073 | 0.001275 |
| make_fused_function_object.test | RUN | 0.182962 | 0.422742 | 0.511616 | 0.001166 | 0.001196 | 0.001080 |
| make_fused_procedure.test | RUN | 0.229099 | 0.531912 | 0.633505 | 0.001269 | 0.001185 | 0.001101 |
| make_unfused.test | RUN | 0.182631 | 0.428010 | 0.520824 | 0.001323 | 0.001207 | 0.001185 |
| invoke.test | RUN | 0.465928 | 1.537154 | 1.783749 | 0.001227 | 0.001267 | 0.001226 |
| invoke_function_object.test | RUN | 0.219027 | 0.552202 | 0.661289 | 0.001326 | 0.001173 | 0.001215 |
| invoke_procedure.test | RUN | 0.376911 | 1.163395 | 1.324465 | 0.000997 | 0.001315 | 0.001279 |
| swap.test | RUN | 0.275429 | 0.714852 | 0.850768 | 0.001123 | 0.001328 | 0.001194 |
| is_sequence.test | COMPILE | 0.045680 | 0.097728 | 0.105673 | — | — | — |
| is_view.test | COMPILE | 0.046235 | 0.094815 | 0.103554 | — | — | — |
| pair_deque.test | COMPILE | 0.099793 | 0.222861 | 0.277209 | — | — | — |
| pair_list.test | COMPILE | 0.098584 | 0.214607 | 0.252494 | — | — | — |
| pair_map.test | COMPILE | 0.102124 | 0.225873 | 0.272246 | — | — | — |
| pair_set.test | COMPILE | 0.102576 | 0.223073 | 0.259219 | — | — | — |
| pair_vector.test | COMPILE | 0.100127 | 0.222275 | 0.255413 | — | — | — |
| pair_nest.test | COMPILE | 0.039429 | 0.087420 | 0.102606 | — | — | — |
| index_sequence.test | COMPILE | 0.034360 | 0.060546 | 0.074533 | — | — | — |
| and.test | COMPILE | 0.025371 | 0.047269 | 0.055004 | — | — | — |
| tag_of.test | COMPILE | 0.044287 | 0.092426 | 0.100895 | — | — | — |
| unused.test | COMPILE | 0.023406 | 0.058419 | 0.059426 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.036520 | 0.094308 | 0.099461 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.040446 | 0.079258 | 0.073738 | — | — | — |
| quick.test | RUN | 0.134102 | 0.302862 | 0.325116 | 0.000376 | 0.000884 | 0.000792 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 0.998×, 1.015× | 1.003× |
| clang | 0.996× | 1.002×, 0.991× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000814s | 0.000829s | 0.000799s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000824s | 0.000832s | 0.000809s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000812s | 0.000831s | 0.000806s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000819s | 0.000823s | 0.000802s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000815s | 0.000852s | 0.000806s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000820s | 0.000860s | 0.000818s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000835s | 0.000790s | 0.000819s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000803s | 0.000817s | 0.000806s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000829s | 0.000844s | 0.000827s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000826s | 0.000834s | 0.000818s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000803s | 0.000845s | 0.000806s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000819s | 0.000842s | 0.000810s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000809s | 0.000851s | 0.000829s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000813s | 0.000835s | 0.000835s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000828s | 0.000837s | 0.000831s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000836s | 0.000857s | 0.000804s | byte equality observed |
| adapt_struct.test | 10 | 0.000816s | 0.000822s | 0.000834s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000825s | 0.000790s | 0.000815s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000802s | 0.000832s | 0.000825s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000823s | 0.000823s | 0.000831s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000846s | 0.000852s | 0.000835s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000811s | 0.000851s | 0.000827s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000842s | 0.000853s | 0.000841s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000832s | 0.000851s | 0.000800s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000808s | 0.000825s | 0.000806s | byte equality observed |
| all.test | 10 | 0.000796s | 0.000801s | 0.000800s | byte equality observed |
| any.test | 10 | 0.000822s | 0.000806s | 0.000805s | byte equality observed |
| array.test | 10 | 0.000824s | 0.000829s | 0.000822s | byte equality observed |
| as_deque.test | 10 | 0.000797s | 0.000795s | 0.000834s | byte equality observed |
| as_list.test | 10 | 0.000818s | 0.000851s | 0.000851s | byte equality observed |
| as_map.test | 10 | 0.000829s | 0.000806s | 0.000826s | byte equality observed |
| as_map_assoc.test | 10 | 0.000821s | 0.000811s | 0.000814s | byte equality observed |
| as_set.test | 10 | 0.000820s | 0.000851s | 0.000824s | byte equality observed |
| as_vector.test | 10 | 0.000819s | 0.000830s | 0.000826s | byte equality observed |
| back_extended_deque.test | 10 | 0.000811s | 0.000817s | 0.000790s | byte equality observed |
| boost_array.test | 10 | 0.000802s | 0.000840s | 0.000800s | byte equality observed |
| boost_tuple.test | 10 | 0.000826s | 0.000833s | 0.000826s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000833s | 0.000814s | 0.000822s | byte equality observed |
| clear.test | 10 | 0.000847s | 0.000811s | 0.000815s | byte equality observed |
| cons.test | 10 | 0.000841s | 0.000808s | 0.000833s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000814s | 0.000818s | 0.000804s | byte equality observed |
| convert_deque.test | 10 | 0.000822s | 0.000844s | 0.000840s | byte equality observed |
| convert_list.test | 10 | 0.000808s | 0.000857s | 0.000821s | byte equality observed |
| convert_std_pair.test | 10 | 0.000810s | 0.000853s | 0.000784s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000800s | 0.000806s | 0.000782s | byte equality observed |
| convert_vector.test | 10 | 0.000811s | 0.000816s | 0.000836s | byte equality observed |
| copy.test | 10 | 0.000827s | 0.000786s | 0.000803s | byte equality observed |
| count.test | 10 | 0.000823s | 0.000803s | 0.000828s | byte equality observed |
| count_if.test | 10 | 0.000796s | 0.000801s | 0.000801s | byte equality observed |
| deduce_sequence.test | 10 | 0.000818s | 0.000813s | 0.000813s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000840s | 0.000852s | 0.000805s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000848s | 0.000837s | 0.000830s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000797s | 0.000827s | 0.000821s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000828s | 0.000818s | 0.000787s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000812s | 0.000843s | 0.000804s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000822s | 0.000800s | 0.000791s | byte equality observed |
| define_struct.test | 10 | 0.000816s | 0.000839s | 0.000827s | byte equality observed |
| define_struct_empty.test | 10 | 0.000819s | 0.000838s | 0.000809s | byte equality observed |
| define_struct_inline.test | 10 | 0.000832s | 0.000834s | 0.000832s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000840s | 0.000808s | 0.000830s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000845s | 0.000783s | 0.000821s | byte equality observed |
| define_struct_move.test | 10 | 0.000811s | 0.000776s | 0.000795s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000812s | 0.000821s | 0.000804s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000814s | 0.000827s | 0.000819s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000828s | 0.000832s | 0.000817s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000826s | 0.000830s | 0.000825s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000781s | 0.000785s | 0.000792s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000810s | 0.000804s | 0.000796s | byte equality observed |
| deque_comparison.test | 10 | 0.000804s | 0.000837s | 0.000815s | byte equality observed |
| deque_construction.test | 10 | 0.000809s | 0.000827s | 0.000764s | byte equality observed |
| deque_copy.test | 10 | 0.000809s | 0.000817s | 0.000840s | byte equality observed |
| deque_hash.test | 10 | 0.000812s | 0.000805s | 0.000796s | byte equality observed |
| deque_iterator.test | 10 | 0.000797s | 0.000781s | 0.000819s | byte equality observed |
| deque_make.test | 10 | 0.000788s | 0.000788s | 0.000792s | byte equality observed |
| deque_misc.test | 10 | 0.000789s | 0.000776s | 0.000811s | byte equality observed |
| deque_move.test | 10 | 0.000810s | 0.000790s | 0.000822s | byte equality observed |
| deque_mutate.test | 10 | 0.000812s | 0.000814s | 0.000799s | byte equality observed |
| deque_nest.test | 10 | 0.000797s | 0.000825s | 0.000811s | byte equality observed |
| deque_tie.test | 10 | 0.000818s | 0.000831s | 0.000818s | byte equality observed |
| deque_value_at.test | 10 | 0.000818s | 0.000806s | 0.000831s | byte equality observed |
| erase.test | 10 | 0.000824s | 0.000822s | 0.000810s | byte equality observed |
| erase_key.test | 10 | 0.000806s | 0.000852s | 0.000819s | byte equality observed |
| filter.test | 10 | 0.000808s | 0.000828s | 0.000839s | byte equality observed |
| filter_if.test | 10 | 0.000818s | 0.000843s | 0.000825s | byte equality observed |
| filter_view.test | 10 | 0.000835s | 0.000836s | 0.000821s | byte equality observed |
| find.test | 10 | 0.000811s | 0.000825s | 0.000808s | byte equality observed |
| find_if.test | 10 | 0.000824s | 0.000813s | 0.000829s | byte equality observed |
| flatten.test | 10 | 0.000834s | 0.000829s | 0.000782s | byte equality observed |
| flatten_view.test | 10 | 0.000800s | 0.000811s | 0.000804s | byte equality observed |
| fold.test | 10 | 0.000833s | 0.000812s | 0.000811s | byte equality observed |
| for_each.test | 10 | 0.000812s | 0.000836s | 0.000802s | byte equality observed |
| front_extended_deque.test | 10 | 0.000816s | 0.000792s | 0.000780s | byte equality observed |
| fused.test | 10 | 0.000807s | 0.000813s | 0.000796s | byte equality observed |
| fused_function_object.test | 10 | 0.000818s | 0.000792s | 0.000811s | byte equality observed |
| fused_procedure.test | 10 | 0.000815s | 0.000805s | 0.000825s | byte equality observed |
| github-176.test | 10 | 0.000806s | 0.000800s | 0.000813s | byte equality observed |
| hash.test | 10 | 0.000819s | 0.000825s | 0.000798s | byte equality observed |
| identity_view.test | 10 | 0.000817s | 0.000853s | 0.000808s | byte equality observed |
| insert.test | 10 | 0.000840s | 0.000841s | 0.000803s | byte equality observed |
| insert_range.test | 10 | 0.000845s | 0.000844s | 0.000829s | byte equality observed |
| invoke.test | 10 | 0.000797s | 0.000788s | 0.000792s | byte equality observed |
| invoke_function_object.test | 10 | 0.000800s | 0.000795s | 0.000777s | byte equality observed |
| invoke_procedure.test | 10 | 0.000815s | 0.000785s | 0.000806s | byte equality observed |
| io.test | 10 | 0.000887s | 0.000888s | 0.000889s | byte equality observed |
| iter_fold.test | 10 | 0.000811s | 0.000811s | 0.000788s | byte equality observed |
| iterator_range.test | 10 | 0.000798s | 0.000849s | 0.000784s | byte equality observed |
| join.test | 10 | 0.000806s | 0.000800s | 0.000791s | byte equality observed |
| joint_view.test | 10 | 0.000823s | 0.000823s | 0.000824s | byte equality observed |
| list_comparison.test | 10 | 0.000819s | 0.000804s | 0.000813s | byte equality observed |
| list_construction.test | 10 | 0.000822s | 0.000805s | 0.000813s | byte equality observed |
| list_copy.test | 10 | 0.000816s | 0.000834s | 0.000822s | byte equality observed |
| list_hash.test | 10 | 0.000834s | 0.000834s | 0.000812s | byte equality observed |
| list_iterator.test | 10 | 0.000813s | 0.000805s | 0.000795s | byte equality observed |
| list_make.test | 10 | 0.000816s | 0.000830s | 0.000788s | byte equality observed |
| list_misc.test | 10 | 0.000811s | 0.000808s | 0.000796s | byte equality observed |
| list_mutate.test | 10 | 0.000813s | 0.000799s | 0.000816s | byte equality observed |
| list_nest.test | 10 | 0.000803s | 0.000834s | 0.000827s | byte equality observed |
| list_tie.test | 10 | 0.000794s | 0.000821s | 0.000813s | byte equality observed |
| list_value_at.test | 10 | 0.000800s | 0.000773s | 0.000836s | byte equality observed |
| make_fused.test | 10 | 0.000799s | 0.000808s | 0.000809s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000829s | 0.000805s | 0.000797s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000827s | 0.000815s | 0.000844s | byte equality observed |
| make_list.test | 10 | 0.000808s | 0.000842s | 0.000810s | byte equality observed |
| make_unfused.test | 10 | 0.000808s | 0.000837s | 0.000794s | byte equality observed |
| make_vector.test | 10 | 0.000826s | 0.000832s | 0.000812s | byte equality observed |
| map.test | 10 | 0.000822s | 0.000847s | 0.000853s | byte equality observed |
| map_comparison.test | 10 | 0.000818s | 0.000836s | 0.000842s | byte equality observed |
| map_construction.test | 10 | 0.000792s | 0.000795s | 0.000820s | byte equality observed |
| map_copy.test | 10 | 0.000805s | 0.000815s | 0.000790s | byte equality observed |
| map_misc.test | 10 | 0.000810s | 0.000820s | 0.000800s | byte equality observed |
| map_move.test | 10 | 0.000834s | 0.000844s | 0.000823s | byte equality observed |
| map_mutate.test | 10 | 0.000814s | 0.000793s | 0.000806s | byte equality observed |
| map_tie.test | 10 | 0.000793s | 0.000808s | 0.000808s | byte equality observed |
| move.test | 10 | 0.000803s | 0.000817s | 0.000832s | byte equality observed |
| nil.test | 10 | 0.000815s | 0.000798s | 0.000805s | byte equality observed |
| none.test | 10 | 0.000793s | 0.000787s | 0.000819s | byte equality observed |
| nview.test | 10 | 0.000791s | 0.000776s | 0.000774s | byte equality observed |
| pop_back.test | 10 | 0.000849s | 0.000828s | 0.000825s | byte equality observed |
| pop_front.test | 10 | 0.000840s | 0.000819s | 0.000808s | byte equality observed |
| push_back.test | 10 | 0.000834s | 0.000844s | 0.000835s | byte equality observed |
| push_front.test | 10 | 0.000814s | 0.000863s | 0.000809s | byte equality observed |
| quick.test | 10 | 0.000374s | 0.000814s | 0.000798s | byte equality observed |
| ref_vector.test | 10 | 0.000816s | 0.000829s | 0.000790s | byte equality observed |
| remove.test | 10 | 0.000828s | 0.000820s | 0.000809s | byte equality observed |
| remove_if.test | 10 | 0.000826s | 0.000854s | 0.000831s | byte equality observed |
| repetitive_view.test | 10 | 0.000791s | 0.000811s | 0.000773s | byte equality observed |
| replace.test | 10 | 0.000824s | 0.000794s | 0.000807s | byte equality observed |
| replace_if.test | 10 | 0.000810s | 0.000819s | 0.000824s | byte equality observed |
| reverse.test | 10 | 0.000819s | 0.000850s | 0.000827s | byte equality observed |
| reverse_fold.test | 10 | 0.000805s | 0.000797s | 0.000803s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000808s | 0.000825s | 0.000815s | byte equality observed |
| reverse_view.test | 10 | 0.000817s | 0.000839s | 0.000826s | byte equality observed |
| segmented_find.test | 10 | 0.000822s | 0.000836s | 0.000775s | byte equality observed |
| segmented_find_if.test | 10 | 0.000829s | 0.000835s | 0.000807s | byte equality observed |
| segmented_fold.test | 10 | 0.000853s | 0.000855s | 0.000780s | byte equality observed |
| segmented_for_each.test | 10 | 0.000851s | 0.000814s | 0.000835s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000835s | 0.000849s | 0.000849s | byte equality observed |
| set.test | 10 | 0.000833s | 0.000807s | 0.000823s | byte equality observed |
| single_view.test | 10 | 0.000816s | 0.000816s | 0.000825s | byte equality observed |
| std_array.test | 10 | 0.000807s | 0.000788s | 0.000793s | byte equality observed |
| std_pair.test | 10 | 0.000833s | 0.000839s | 0.000810s | byte equality observed |
| std_tuple.test | 10 | 0.000823s | 0.000802s | 0.000796s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000818s | 0.000799s | 0.000793s | byte equality observed |
| swap.test | 10 | 0.000800s | 0.000821s | 0.000813s | byte equality observed |
| transform.test | 10 | 0.000826s | 0.000836s | 0.000836s | byte equality observed |
| transform_view.test | 10 | 0.000827s | 0.000833s | 0.000821s | byte equality observed |
| tuple_comparison.test | 10 | 0.000800s | 0.000833s | 0.000860s | byte equality observed |
| tuple_construction.test | 10 | 0.000798s | 0.000807s | 0.000796s | byte equality observed |
| tuple_conversion.test | 10 | 0.000817s | 0.000816s | 0.000795s | byte equality observed |
| tuple_copy.test | 10 | 0.000815s | 0.000788s | 0.000809s | byte equality observed |
| tuple_element.test | 10 | 0.000842s | 0.000811s | 0.000798s | byte equality observed |
| tuple_hash.test | 10 | 0.000830s | 0.000834s | 0.000796s | byte equality observed |
| tuple_make.test | 10 | 0.000833s | 0.000823s | 0.000823s | byte equality observed |
| tuple_misc.test | 10 | 0.000814s | 0.000827s | 0.000795s | byte equality observed |
| tuple_mutate.test | 6 | 0.000819s | 0.000821s | 0.000838s | byte equality observed |
| tuple_nest.test | 10 | 0.000806s | 0.000824s | 0.000834s | byte equality observed |
| tuple_tie.test | 10 | 0.000782s | 0.000811s | 0.000841s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000811s | 0.000800s | 0.000811s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000834s | 0.000781s | 0.000806s | byte equality observed |
| unfused.test | 10 | 0.000817s | 0.000794s | 0.000826s | byte equality observed |
| unfused_typed.test | 10 | 0.000808s | 0.000803s | 0.000800s | byte equality observed |
| vector_comparison.test | 10 | 0.000790s | 0.000826s | 0.000830s | byte equality observed |
| vector_construction.test | 10 | 0.000791s | 0.000822s | 0.000826s | byte equality observed |
| vector_conversion.test | 10 | 0.000800s | 0.000818s | 0.000827s | byte equality observed |
| vector_copy.test | 10 | 0.000807s | 0.000820s | 0.000787s | byte equality observed |
| vector_hash.test | 10 | 0.000809s | 0.000807s | 0.000790s | byte equality observed |
| vector_iterator.test | 10 | 0.000796s | 0.000778s | 0.000778s | byte equality observed |
| vector_make.test | 10 | 0.000830s | 0.000792s | 0.000792s | byte equality observed |
| vector_misc.test | 10 | 0.000825s | 0.000838s | 0.000794s | byte equality observed |
| vector_move.test | 10 | 0.000804s | 0.000800s | 0.000802s | byte equality observed |
| vector_mutate.test | 10 | 0.000818s | 0.000823s | 0.000784s | byte equality observed |
| vector_n.test | 10 | 0.000843s | 0.000833s | 0.000822s | byte equality observed |
| vector_nest.test | 10 | 0.000826s | 0.000801s | 0.000807s | byte equality observed |
| vector_tie.test | 10 | 0.000801s | 0.000830s | 0.000819s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000781s | 0.000797s | 0.000810s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000809s | 0.000839s | 0.000818s | byte equality observed |
| vector_value_at.test | 10 | 0.000814s | 0.000813s | 0.000797s | byte equality observed |
| zip.test | 10 | 0.000816s | 0.000821s | 0.000820s | byte equality observed |
| zip2.test | 10 | 0.000812s | 0.000814s | 0.000828s | byte equality observed |
| zip_ignore.test | 10 | 0.000807s | 0.000795s | 0.000818s | byte equality observed |
| zip_view.test | 10 | 0.000803s | 0.000815s | 0.000814s | byte equality observed |
| zip_view2.test | 10 | 0.000828s | 0.000793s | 0.000823s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000814s | 0.000823s | 0.000803s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
