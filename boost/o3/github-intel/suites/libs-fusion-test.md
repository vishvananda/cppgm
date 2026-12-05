# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.277723 | 0.615545 | 0.779784 | 0.000998 | 0.001035 | 0.001056 |
| any.test | RUN | 0.263630 | 0.579830 | 0.744689 | 0.001145 | 0.001279 | 0.001062 |
| clear.test | RUN | 0.196073 | 0.545207 | 0.612546 | 0.001128 | 0.001230 | 0.001088 |
| copy.test | RUN | 0.167690 | 0.407720 | 0.495895 | 0.001308 | 0.001225 | 0.001103 |
| count.test | RUN | 0.185921 | 0.442267 | 0.548341 | 0.001191 | 0.001362 | 0.001044 |
| count_if.test | RUN | 0.168616 | 0.409079 | 0.500604 | 0.001099 | 0.001278 | 0.001078 |
| erase.test | RUN | 0.251144 | 0.745615 | 0.823883 | 0.001153 | 0.001263 | 0.001062 |
| erase_key.test | RUN | 0.246608 | 0.733681 | 0.794927 | 0.001063 | 0.001168 | 0.001127 |
| filter.test | RUN | 0.218677 | 0.622830 | 0.718611 | 0.001211 | 0.001266 | 0.001043 |
| filter_if.test | RUN | 0.243875 | 0.741539 | 0.831955 | 0.001189 | 0.001239 | 0.001044 |
| find.test | RUN | 0.207305 | 0.494989 | 0.629068 | 0.001089 | 0.001196 | 0.001069 |
| find_if.test | RUN | 0.195404 | 0.451249 | 0.580218 | 0.001143 | 0.001177 | 0.001055 |
| fold.test | RUN | 0.223313 | 0.562252 | 0.717737 | 0.001446 | 0.001358 | 0.001090 |
| for_each.test | RUN | 0.193895 | 0.529016 | 0.608102 | 0.001277 | 0.001218 | 0.001060 |
| insert.test | RUN | 0.291282 | 0.907661 | 0.996060 | 0.001270 | 0.001266 | 0.001138 |
| insert_range.test | RUN | 0.288458 | 0.923191 | 1.021337 | 0.001116 | 0.001370 | 0.001083 |
| iter_fold.test | RUN | 0.325505 | 0.861990 | 1.209825 | 0.001160 | 0.001220 | 0.001106 |
| move.test | RUN | 0.171699 | 0.410671 | 0.512963 | 0.001091 | 0.001125 | 0.001023 |
| none.test | RUN | 0.269807 | 0.594284 | 0.784890 | 0.001167 | 0.001230 | 0.001136 |
| pop_back.test | RUN | 0.272969 | 0.815684 | 0.882241 | 0.001173 | 0.001316 | 0.001061 |
| pop_front.test | RUN | 0.226492 | 0.652603 | 0.719257 | 0.001109 | 0.001248 | 0.001074 |
| push_back.test | RUN | 0.283938 | 0.918080 | 0.999573 | 0.001141 | 0.001435 | 0.001108 |
| push_front.test | RUN | 0.250373 | 0.763690 | 0.822913 | 0.001297 | 0.001225 | 0.001126 |
| remove.test | RUN | 0.277581 | 0.868515 | 0.998779 | 0.001184 | 0.001185 | 0.001066 |
| remove_if.test | RUN | 0.250394 | 0.718328 | 0.841318 | 0.001186 | 0.001224 | 0.001047 |
| replace.test | RUN | 0.244762 | 0.726903 | 0.771976 | 0.001211 | 0.001232 | 0.001120 |
| replace_if.test | RUN | 0.232592 | 0.698150 | 0.776133 | 0.001190 | 0.001229 | 0.001171 |
| reverse_fold.test | RUN | 0.364050 | 0.970678 | 1.276004 | 0.001111 | 0.001304 | 0.001089 |
| reverse_iter_fold.test | RUN | 0.373120 | 1.007620 | 1.369341 | 0.000992 | 0.001180 | 0.001110 |
| reverse.test | RUN | 0.241274 | 0.727013 | 0.788503 | 0.001157 | 0.001224 | 0.001067 |
| segmented_for_each.test | RUN | 0.400589 | 1.360686 | 1.627276 | 0.001351 | 0.001195 | 0.001021 |
| segmented_find.test | RUN | 0.252604 | 0.718025 | 0.866955 | 0.001100 | 0.000887 | 0.001083 |
| segmented_find_if.test | RUN | 0.249301 | 0.715989 | 0.908214 | 0.001136 | 0.001178 | 0.001017 |
| segmented_fold.test | RUN | 0.315744 | 0.932472 | 1.118503 | 0.001155 | 0.001412 | 0.001082 |
| transform.test | RUN | 0.248257 | 0.775683 | 0.836725 | 0.001088 | 0.001265 | 0.001045 |
| join.test | RUN | 0.183076 | 0.465612 | 0.580207 | 0.001242 | 0.001282 | 0.001025 |
| zip.test | RUN | 0.311504 | 0.849618 | 1.072128 | 0.001321 | 0.001211 | 0.001123 |
| zip2.test | RUN | 0.319431 | 0.838512 | 1.041583 | 0.001255 | 0.001230 | 0.001017 |
| zip_ignore.test | RUN | 0.233164 | 0.566875 | 0.706737 | 0.001219 | 0.001181 | 0.001119 |
| flatten.test | RUN | 0.217737 | 0.648752 | 0.713602 | 0.001005 | 0.001199 | 0.001047 |
| ticket-5490.test | COMPILE | 0.120844 | 0.272273 | 0.316506 | — | — | — |
| as_deque.test | RUN | 0.223791 | 0.596125 | 0.755084 | 0.001345 | 0.001183 | 0.001164 |
| as_list.test | RUN | 0.248797 | 0.756072 | 0.842988 | 0.001175 | 0.001246 | 0.001032 |
| as_map.test | RUN | 0.245395 | 0.739659 | 0.823779 | 0.001207 | 0.001200 | 0.001183 |
| as_map_assoc.test | RUN | 0.243002 | 0.688693 | 0.779536 | 0.001195 | 0.001302 | 0.001035 |
| as_set.test | RUN | 0.279673 | 0.855513 | 0.969862 | 0.001213 | 0.001307 | 0.000977 |
| as_vector.test | RUN | 0.250530 | 0.772978 | 0.863003 | 0.001172 | 0.000877 | 0.001090 |
| boost_tuple.test | RUN | 0.253305 | 0.764965 | 0.833876 | 0.001035 | 0.001111 | 0.000997 |
| boost_tuple_iterator.test | RUN | 0.172859 | 0.444002 | 0.506457 | 0.001282 | 0.001251 | 0.001208 |
| cons.test | RUN | 0.320728 | 0.851107 | 0.989428 | 0.001133 | 0.001110 | 0.001076 |
| convert_boost_tuple.test | RUN | 0.199375 | 0.659945 | 0.659544 | 0.001184 | 0.001356 | 0.001160 |
| convert_deque.test | RUN | 0.200481 | 0.651134 | 0.647003 | 0.001167 | 0.001148 | 0.001092 |
| convert_list.test | RUN | 0.197677 | 0.673210 | 0.649722 | 0.001049 | 0.001069 | 0.001129 |
| convert_std_pair.test | RUN | 0.210102 | 0.665831 | 0.674031 | 0.001203 | 0.001220 | 0.000941 |
| convert_std_tuple.test | RUN | 0.198291 | 0.638428 | 0.647402 | 0.001272 | 0.001158 | 0.001128 |
| convert_vector.test | RUN | 0.199523 | 0.655037 | 0.644794 | 0.000995 | 0.001088 | 0.001112 |
| filter_view.test | RUN | 0.242144 | 0.683614 | 0.782776 | 0.001151 | 0.001122 | 0.001059 |
| hash.test | RUN | 0.236603 | 0.617424 | 0.745570 | 0.000925 | 0.001261 | 0.001043 |
| io.test | RUN | 0.256476 | 0.903539 | 0.909807 | 0.001214 | 0.001413 | 0.001226 |
| iterator_range.test | RUN | 0.228565 | 0.650100 | 0.744980 | 0.001377 | 0.001228 | 0.001172 |
| joint_view.test | RUN | 0.309352 | 1.103270 | 1.132434 | 0.001173 | 0.001076 | 0.001171 |
| list_comparison.test | RUN | 0.172744 | 0.450794 | 0.526764 | 0.001152 | 0.001008 | 0.001040 |
| list_construction.test | RUN | 0.176282 | 0.437117 | 0.533429 | 0.001182 | 0.001078 | 0.001059 |
| list_copy.test | RUN | 0.264111 | 0.810263 | 0.902949 | 0.001044 | 0.001290 | 0.001123 |
| list_iterator.test | RUN | 0.171297 | 0.431123 | 0.500078 | 0.001123 | 0.001195 | 0.001133 |
| list_hash.test | RUN | 0.237688 | 0.923451 | 0.748445 | 0.001234 | 0.001343 | 0.001027 |
| list_make.test | RUN | 0.182588 | 0.478295 | 0.560913 | 0.001280 | 0.001169 | 0.001075 |
| list_misc.test | RUN | 0.231811 | 0.555897 | 0.690607 | 0.001111 | 0.001167 | 0.001024 |
| list_mutate.test | RUN | 0.165354 | 0.384527 | 0.467245 | 0.001059 | 0.001343 | 0.001068 |
| list_nest.test | RUN | 0.333604 | 1.092122 | 1.296343 | 0.001059 | 0.001179 | 0.001032 |
| list_tie.test | RUN | 0.174461 | 0.427177 | 0.502548 | 0.001177 | 0.001234 | 0.001017 |
| list_value_at.test | RUN | 0.170942 | 0.411478 | 0.510349 | 0.001096 | 0.001118 | 0.001149 |
| deque_comparison.test | RUN | 0.175215 | 0.453626 | 0.521899 | 0.001164 | 0.001159 | 0.001044 |
| deque_construction.test | RUN | 0.159305 | 0.425871 | 0.525442 | 0.001155 | 0.001287 | 0.000986 |
| deque_copy.test | RUN | 0.250814 | 0.748141 | 0.868641 | 0.001150 | 0.001077 | 0.001063 |
| deque_iterator.test | RUN | 0.175845 | 0.470309 | 0.505651 | 0.001213 | 0.001225 | 0.001049 |
| deque_hash.test | RUN | 0.233516 | 0.855010 | 0.760457 | 0.001216 | 0.001288 | 0.001065 |
| deque_is_constructible.test | COMPILE | 0.092563 | 0.197220 | 0.234550 | — | — | — |
| deque_make.test | RUN | 0.174081 | 0.462952 | 0.535164 | 0.001324 | 0.001099 | 0.001063 |
| deque_misc.test | RUN | 0.228337 | 0.585920 | 0.669284 | 0.001168 | 0.001202 | 0.001074 |
| deque_move.test | RUN | 0.178560 | 0.469301 | 0.529169 | 0.001074 | 0.001256 | 0.001119 |
| deque_mutate.test | RUN | 0.158041 | 0.382454 | 0.468518 | 0.001250 | 0.001193 | 0.001027 |
| deque_nest.test | RUN | 0.494294 | 1.787747 | 2.011988 | 0.001282 | 0.001277 | 0.000981 |
| deque_tie.test | RUN | 0.169133 | 0.420597 | 0.501558 | 0.001260 | 0.001238 | 0.001097 |
| deque_value_at.test | RUN | 0.158327 | 0.383975 | 0.474039 | 0.000887 | 0.001199 | 0.001062 |
| front_extended_deque.test | RUN | 0.236877 | 0.576457 | 0.714673 | 0.001094 | 0.001215 | 0.001060 |
| back_extended_deque.test | RUN | 0.236359 | 0.581972 | 0.723820 | 0.001112 | 0.001217 | 0.001082 |
| make_list.test | RUN | 0.180315 | 0.494798 | 0.590630 | 0.001121 | 0.001189 | 0.001195 |
| make_vector.test | RUN | 0.179201 | 0.468295 | 0.540168 | 0.001056 | 0.001244 | 0.001012 |
| map.test | RUN | 0.245624 | 0.747153 | 0.799634 | 0.001395 | 0.001297 | 0.001079 |
| map_comparison.test | RUN | 0.174312 | 0.454898 | 0.547559 | 0.001200 | 0.001200 | 0.001104 |
| map_construction.test | RUN | 0.181906 | 0.440850 | 0.536664 | 0.001175 | 0.001157 | 0.000989 |
| map_copy.test | RUN | 0.215841 | 0.569938 | 0.670821 | 0.001046 | 0.001195 | 0.001039 |
| map_misc.test | RUN | 0.226897 | 0.573668 | 0.668470 | 0.001037 | 0.001070 | 0.001108 |
| map_move.test | RUN | 0.181735 | 0.487065 | 0.531144 | 0.001131 | 0.001138 | 0.000949 |
| map_mutate.test | RUN | 0.160727 | 0.389145 | 0.464203 | 0.001120 | 0.001162 | 0.001050 |
| map_tie.test | RUN | 0.164588 | 0.386793 | 0.469531 | 0.001065 | 0.001187 | 0.001070 |
| nil.test | RUN | 0.113384 | 0.282594 | 0.327537 | 0.001311 | 0.001159 | 0.001062 |
| nview.test | RUN | 0.228180 | 0.569496 | 0.685329 | 0.001156 | 0.001315 | 0.001011 |
| reverse_view.test | RUN | 0.295345 | 0.936863 | 1.038324 | 0.001160 | 0.001266 | 0.001117 |
| segmented_iterator_range.test | RUN | 0.349739 | 1.104381 | 1.292180 | 0.001102 | 0.001216 | 0.001102 |
| set.test | RUN | 0.221745 | 0.653566 | 0.709512 | 0.001092 | 0.001291 | 0.001031 |
| single_view.test | RUN | 0.205001 | 0.572745 | 0.647280 | 0.001253 | 0.001249 | 0.001049 |
| std_pair.test | RUN | 0.262603 | 0.723616 | 0.855304 | 0.001183 | 0.001209 | 0.001097 |
| boost_array.test | RUN | 0.218207 | 0.501333 | 0.605527 | 0.001064 | 0.001303 | 0.001122 |
| array.test | RUN | 0.213407 | 0.506478 | 0.623829 | 0.001068 | 0.001207 | 0.000948 |
| std_array.test | RUN | 0.214443 | 0.513044 | 0.596107 | 0.001173 | 0.001152 | 0.000978 |
| tuple_comparison.test | RUN | 0.187786 | 0.480560 | 0.577108 | 0.001068 | 0.001208 | 0.001117 |
| tuple_construction.test | RUN | 0.195241 | 0.466046 | 0.574746 | 0.001098 | 0.001199 | 0.001053 |
| tuple_conversion.test | RUN | 0.435683 | 1.491801 | 1.864456 | 0.001015 | 0.001338 | 0.001058 |
| tuple_copy.test | RUN | 0.277410 | 0.858135 | 0.997317 | 0.001029 | 0.001174 | 0.001123 |
| tuple_element.test | RUN | 0.178165 | 0.434915 | 0.514877 | 0.001301 | 0.001219 | 0.001055 |
| tuple_make.test | RUN | 0.187916 | 0.500808 | 0.572603 | 0.001128 | 0.001091 | 0.001021 |
| tuple_misc.test | RUN | 0.242312 | 0.612764 | 0.760931 | 0.001287 | 0.001118 | 0.001013 |
| tuple_mutate.test | RUN | 0.171425 | 0.397113 | 0.496829 | 0.001204 | 0.001224 | 0.001152 |
| tuple_nest.test | RUN | 0.726559 | 3.021762 | 3.568411 | 0.001140 | 0.001276 | 0.001119 |
| tuple_hash.test | RUN | 0.250407 | 0.901066 | 0.739486 | 0.001155 | 0.001259 | 0.001098 |
| tuple_tie.test | RUN | 0.183516 | 0.460821 | 0.559567 | 0.001352 | 0.001138 | 0.001073 |
| tuple_traits__maybe_variadic.test | RUN | 0.194266 | 0.563605 | 0.578662 | 0.001135 | 0.001153 | 0.001019 |
| tuple_traits__no_variadic.test | RUN | 0.223784 | 0.572103 | 0.641499 | 0.001120 | 0.001213 | 0.001204 |
| transform_view.test | RUN | 0.295964 | 0.945108 | 1.009287 | 0.001375 | 0.001218 | 0.001083 |
| identity_view.test | RUN | 0.283166 | 0.868741 | 0.943062 | 0.001337 | 0.001166 | 0.001021 |
| vector_comparison.test | RUN | 0.174815 | 0.470821 | 0.596003 | 0.001112 | 0.001130 | 0.001082 |
| vector_construction.test | RUN | 0.174679 | 0.433959 | 0.517877 | 0.001030 | 0.001250 | 0.001008 |
| vector_conversion.test | RUN | 0.517665 | 1.995720 | 2.362036 | 0.001270 | 0.001291 | 0.001085 |
| vector_copy.test | RUN | 0.273594 | 0.829453 | 1.003882 | 0.001092 | 0.001297 | 0.001055 |
| vector_iterator.test | RUN | 0.169141 | 0.458135 | 0.515681 | 0.001193 | 0.001116 | 0.001052 |
| vector_make.test | RUN | 0.181908 | 0.480602 | 0.559005 | 0.001165 | 0.001182 | 0.001134 |
| vector_misc.test | RUN | 0.227386 | 0.576995 | 0.716208 | 0.001066 | 0.001381 | 0.001053 |
| vector_move.test | RUN | 0.184406 | 0.492464 | 0.531631 | 0.001053 | 0.001246 | 0.001119 |
| vector_mutate.test | RUN | 0.161431 | 0.381540 | 0.465260 | 0.001091 | 0.001165 | 0.001043 |
| vector_n.test | RUN | 0.200504 | 0.492616 | 0.618538 | 0.001295 | 0.001233 | 0.001304 |
| vector_nest.test | RUN | 0.741117 | 3.233482 | 3.531964 | 0.001153 | 0.001161 | 0.001163 |
| vector_hash.test | RUN | 0.233287 | 0.881466 | 0.738904 | 0.001196 | 0.001151 | 0.001036 |
| vector_tie.test | RUN | 0.166225 | 0.407782 | 0.503192 | 0.001261 | 0.001114 | 0.001030 |
| vector_traits__maybe_variadic.test | RUN | 0.189021 | 0.528695 | 0.533642 | 0.001129 | 0.001182 | 0.001036 |
| vector_traits__no_variadic.test | RUN | 0.195040 | 0.542339 | 0.554539 | 0.001164 | 0.001306 | 0.001102 |
| vector_value_at.test | RUN | 0.162866 | 0.404576 | 0.497086 | 0.001045 | 0.001160 | 0.001092 |
| zip_view.test | RUN | 0.344889 | 0.957363 | 1.212267 | 0.001270 | 0.001288 | 0.001070 |
| zip_view2.test | RUN | 0.271716 | 0.740364 | 0.970735 | 0.001000 | 0.001180 | 0.001073 |
| zip_view_ignore.test | RUN | 0.257154 | 0.667543 | 0.841535 | 0.001200 | 0.001296 | 0.001091 |
| repetitive_view.test | RUN | 0.441123 | 1.237603 | 1.613248 | 0.001248 | 0.001237 | 0.001027 |
| deduce_sequence.test | RUN | 0.206934 | 0.532995 | 0.627599 | 0.001102 | 0.001277 | 0.001199 |
| adapt_adt_named.test | RUN | 0.258818 | 0.758449 | 0.812600 | 0.001045 | 0.001143 | 0.001086 |
| adapt_adt_named_empty.test | RUN | 0.217839 | 0.623749 | 0.687388 | 0.001283 | 0.001200 | 0.001217 |
| adapt_adt.test | RUN | 0.283925 | 0.980611 | 0.984435 | 0.001316 | 0.001272 | 0.001018 |
| adapt_adt_empty.test | RUN | 0.218612 | 0.610743 | 0.673133 | 0.001266 | 0.001312 | 0.001130 |
| adapt_assoc_adt_named.test | RUN | 0.282327 | 0.776072 | 0.887828 | 0.001040 | 0.001158 | 0.001057 |
| adapt_assoc_adt_named_empty.test | RUN | 0.219379 | 0.612191 | 0.662983 | 0.001231 | 0.001335 | 0.001045 |
| adapt_assoc_adt.test | RUN | 0.289834 | 0.820639 | 0.934745 | 0.001226 | 0.000937 | 0.001011 |
| adapt_assoc_adt_empty.test | RUN | 0.218623 | 0.624199 | 0.681490 | 0.001417 | 0.001130 | 0.001086 |
| adapt_assoc_struct_named.test | RUN | 0.273170 | 0.778062 | 0.869781 | 0.001023 | 0.001075 | 0.001118 |
| adapt_assoc_struct_named_empty.test | RUN | 0.215006 | 0.605539 | 0.672774 | 0.001089 | 0.001069 | 0.001138 |
| adapt_assoc_struct.test | RUN | 0.248989 | 0.727712 | 0.817174 | 0.001157 | 0.001099 | 0.001079 |
| adapt_assoc_struct_empty.test | RUN | 0.214804 | 0.610366 | 0.673392 | 0.001425 | 0.001274 | 0.001072 |
| adapt_assoc_tpl_adt.test | RUN | 0.296236 | 0.833437 | 0.940632 | 0.001123 | 0.001130 | 0.001147 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.220110 | 0.613604 | 0.677039 | 0.001160 | 0.001140 | 0.001120 |
| adapt_assoc_tpl_struct.test | RUN | 0.242186 | 0.709752 | 0.794519 | 0.000839 | 0.001250 | 0.001057 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.217115 | 0.610415 | 0.668447 | 0.001222 | 0.001360 | 0.001029 |
| adapt_struct_named.test | RUN | 0.242834 | 0.741120 | 0.812436 | 0.001149 | 0.001135 | 0.001072 |
| adapt_struct_named_empty.test | RUN | 0.220727 | 0.605909 | 0.673363 | 0.001037 | 0.001254 | 0.001111 |
| adapt_struct.test | RUN | 0.273746 | 0.841522 | 0.889486 | 0.001240 | 0.001240 | 0.001023 |
| adapt_struct_empty.test | RUN | 0.215858 | 0.613994 | 0.681139 | 0.001333 | 0.001321 | 0.001065 |
| adapt_tpl_adt.test | RUN | 0.279937 | 0.959553 | 0.961141 | 0.001123 | 0.001233 | 0.001054 |
| adapt_tpl_adt_empty.test | RUN | 0.219523 | 0.613162 | 0.674085 | 0.001215 | 0.001185 | 0.001053 |
| adapt_tpl_struct.test | RUN | 0.228979 | 0.676029 | 0.733251 | 0.001332 | 0.001253 | 0.001063 |
| adapt_tpl_struct_empty.test | RUN | 0.218711 | 0.624693 | 0.682976 | 0.001223 | 0.001225 | 0.001033 |
| adt_attribute_proxy.test | RUN | 0.240599 | 0.584325 | 0.703731 | 0.001000 | 0.001280 | 0.000952 |
| define_struct.test | RUN | 0.303200 | 0.821962 | 0.954941 | 0.001090 | 0.001310 | 0.001061 |
| define_struct_empty.test | RUN | 0.248653 | 0.678332 | 0.796094 | 0.001109 | 0.001230 | 0.001073 |
| define_struct_move.test | RUN | 0.163117 | 0.376682 | 0.448476 | 0.001232 | 0.001210 | 0.001132 |
| define_struct_inline.test | RUN | 0.321823 | 0.987359 | 1.054010 | 0.001112 | 0.001192 | 0.001080 |
| define_struct_inline_empty.test | RUN | 0.259731 | 0.684319 | 0.781984 | 0.001086 | 0.001117 | 0.001136 |
| define_struct_inline_move.test | RUN | 0.171752 | 0.386074 | 0.472124 | 0.001043 | 0.001340 | 0.001107 |
| define_assoc_struct.test | RUN | 0.291594 | 0.786698 | 0.904038 | 0.001100 | 0.001285 | 0.001046 |
| define_assoc_struct_empty.test | RUN | 0.265054 | 0.688137 | 0.803092 | 0.001102 | 0.001144 | 0.001176 |
| define_assoc_struct_move.test | RUN | 0.165548 | 0.375965 | 0.453497 | 0.001100 | 0.001183 | 0.001015 |
| define_tpl_struct.test | RUN | 0.289245 | 0.809074 | 0.886247 | 0.001133 | 0.001172 | 0.000919 |
| define_tpl_struct_empty.test | RUN | 0.257683 | 0.672404 | 0.790204 | 0.001200 | 0.001150 | 0.001025 |
| define_tpl_struct_move.test | RUN | 0.177129 | 0.391140 | 0.466445 | 0.001079 | 0.001237 | 0.000945 |
| define_tpl_struct_inline.test | RUN | 0.301589 | 0.934555 | 1.004226 | 0.001206 | 0.001129 | 0.001079 |
| define_tpl_struct_inline_empty.test | RUN | 0.265031 | 0.704320 | 0.785760 | 0.001351 | 0.001296 | 0.001024 |
| define_tpl_struct_inline_move.test | RUN | 0.164853 | 0.373021 | 0.480110 | 0.001111 | 0.001220 | 0.001057 |
| define_assoc_tpl_struct.test | RUN | 0.293246 | 0.787952 | 0.942740 | 0.001065 | 0.001191 | 0.001080 |
| define_assoc_tpl_struct_empty.test | RUN | 0.260460 | 0.680805 | 0.791868 | 0.001172 | 0.001170 | 0.001084 |
| define_assoc_tpl_struct_move.test | RUN | 0.168078 | 0.380467 | 0.477537 | 0.001238 | 0.001451 | 0.001066 |
| std_tuple.test | RUN | 0.177052 | 0.425680 | 0.517484 | 0.001041 | 0.001183 | 0.000938 |
| std_tuple_iterator.test | RUN | 0.175778 | 0.455780 | 0.520967 | 0.001091 | 0.001220 | 0.001102 |
| ref_vector.test | RUN | 0.191258 | 0.455421 | 0.566209 | 0.001138 | 0.001268 | 0.001081 |
| flatten_view.test | RUN | 0.211070 | 0.571181 | 0.656859 | 0.001097 | 0.001096 | 0.001062 |
| github-159.test | COMPILE | 0.092620 | 0.206691 | 0.242260 | — | — | — |
| github-176.test | RUN | 0.192253 | 0.510300 | 0.564400 | 0.001116 | 0.001314 | 0.001008 |
| size.test | COMPILE | 0.161547 | 0.360145 | 0.427710 | — | — | — |
| fused.test | RUN | 0.240038 | 0.540441 | 0.651409 | 0.001171 | 0.001319 | 0.001070 |
| fused_function_object.test | RUN | 0.169031 | 0.408844 | 0.483624 | 0.001053 | 0.001119 | 0.001050 |
| fused_procedure.test | RUN | 0.220535 | 0.515654 | 0.629871 | 0.001098 | 0.001126 | 0.000990 |
| unfused.test | RUN | 0.182384 | 0.421294 | 0.504078 | 0.001122 | 0.001126 | 0.001070 |
| unfused_typed.test | RUN | 0.184319 | 0.457475 | 0.522890 | 0.001210 | 0.001292 | 0.001058 |
| make_fused.test | RUN | 0.225511 | 0.542053 | 0.641878 | 0.001148 | 0.001104 | 0.000995 |
| make_fused_function_object.test | RUN | 0.166272 | 0.402223 | 0.500155 | 0.001030 | 0.001187 | 0.000974 |
| make_fused_procedure.test | RUN | 0.223822 | 0.523986 | 0.614023 | 0.001160 | 0.001201 | 0.001054 |
| make_unfused.test | RUN | 0.176704 | 0.411923 | 0.505571 | 0.001242 | 0.001152 | 0.001030 |
| invoke.test | RUN | 0.448226 | 1.503473 | 1.735552 | 0.001023 | 0.001137 | 0.001035 |
| invoke_function_object.test | RUN | 0.209456 | 0.545324 | 0.642354 | 0.001096 | 0.001179 | 0.001063 |
| invoke_procedure.test | RUN | 0.356560 | 1.133879 | 1.325159 | 0.001099 | 0.001225 | 0.001033 |
| swap.test | RUN | 0.264797 | 0.661560 | 0.790041 | 0.001090 | 0.001188 | 0.001021 |
| is_sequence.test | COMPILE | 0.045407 | 0.095104 | 0.099442 | — | — | — |
| is_view.test | COMPILE | 0.044971 | 0.094812 | 0.098163 | — | — | — |
| pair_deque.test | COMPILE | 0.094184 | 0.212606 | 0.244744 | — | — | — |
| pair_list.test | COMPILE | 0.094129 | 0.206476 | 0.237642 | — | — | — |
| pair_map.test | COMPILE | 0.095958 | 0.221536 | 0.251592 | — | — | — |
| pair_set.test | COMPILE | 0.097782 | 0.222058 | 0.248068 | — | — | — |
| pair_vector.test | COMPILE | 0.096046 | 0.215614 | 0.243258 | — | — | — |
| pair_nest.test | COMPILE | 0.039084 | 0.082277 | 0.091889 | — | — | — |
| index_sequence.test | COMPILE | 0.032571 | 0.059348 | 0.068219 | — | — | — |
| and.test | COMPILE | 0.025202 | 0.043833 | 0.047588 | — | — | — |
| tag_of.test | COMPILE | 0.035457 | 0.090007 | 0.094371 | — | — | — |
| unused.test | COMPILE | 0.015272 | 0.056167 | 0.057609 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.039911 | 0.089468 | 0.094591 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.036774 | 0.070111 | 0.087742 | — | — | — |
| quick.test | RUN | 0.130833 | 0.294777 | 0.314927 | 0.000373 | 0.000803 | 0.000708 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 1.002×, 1.005× | 1.000× |
| clang | 0.996× | 0.996×, 0.996× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000845s | 0.000842s | 0.000822s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000842s | 0.000862s | 0.000832s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000861s | 0.000843s | 0.000812s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000834s | 0.000841s | 0.000821s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000829s | 0.000856s | 0.000810s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000802s | 0.000820s | 0.000836s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000835s | 0.000836s | 0.000831s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000840s | 0.000843s | 0.000832s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000848s | 0.000821s | 0.000828s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000819s | 0.000827s | 0.000833s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000841s | 0.000825s | 0.000830s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000812s | 0.000831s | 0.000830s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000849s | 0.000851s | 0.000829s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000838s | 0.000852s | 0.000810s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000850s | 0.000849s | 0.000838s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000829s | 0.000836s | 0.000812s | byte equality observed |
| adapt_struct.test | 10 | 0.000848s | 0.000827s | 0.000839s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000849s | 0.000824s | 0.000809s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000843s | 0.000843s | 0.000830s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000852s | 0.000854s | 0.000846s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000829s | 0.000842s | 0.000827s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000834s | 0.000824s | 0.000833s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000837s | 0.000827s | 0.000831s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000828s | 0.000819s | 0.000821s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000820s | 0.000810s | 0.000821s | byte equality observed |
| all.test | 10 | 0.000807s | 0.000812s | 0.000804s | byte equality observed |
| any.test | 10 | 0.000834s | 0.000827s | 0.000808s | byte equality observed |
| array.test | 10 | 0.000825s | 0.000842s | 0.000816s | byte equality observed |
| as_deque.test | 10 | 0.000826s | 0.000852s | 0.000804s | byte equality observed |
| as_list.test | 10 | 0.000838s | 0.000869s | 0.000835s | byte equality observed |
| as_map.test | 10 | 0.000854s | 0.000799s | 0.000806s | byte equality observed |
| as_map_assoc.test | 10 | 0.000846s | 0.000843s | 0.000849s | byte equality observed |
| as_set.test | 10 | 0.000849s | 0.000852s | 0.000812s | byte equality observed |
| as_vector.test | 10 | 0.000849s | 0.000863s | 0.000822s | byte equality observed |
| back_extended_deque.test | 10 | 0.000813s | 0.000827s | 0.000812s | byte equality observed |
| boost_array.test | 10 | 0.000801s | 0.000806s | 0.000796s | byte equality observed |
| boost_tuple.test | 10 | 0.000828s | 0.000828s | 0.000812s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000820s | 0.000806s | 0.000798s | byte equality observed |
| clear.test | 10 | 0.000826s | 0.000827s | 0.000811s | byte equality observed |
| cons.test | 10 | 0.000824s | 0.000838s | 0.000858s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000830s | 0.000803s | 0.000799s | byte equality observed |
| convert_deque.test | 10 | 0.000814s | 0.000852s | 0.000831s | byte equality observed |
| convert_list.test | 10 | 0.000834s | 0.000826s | 0.000828s | byte equality observed |
| convert_std_pair.test | 10 | 0.000839s | 0.000818s | 0.000820s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000802s | 0.000814s | 0.000790s | byte equality observed |
| convert_vector.test | 10 | 0.000803s | 0.000798s | 0.000825s | byte equality observed |
| copy.test | 10 | 0.000811s | 0.000839s | 0.000832s | byte equality observed |
| count.test | 10 | 0.000821s | 0.000816s | 0.000819s | byte equality observed |
| count_if.test | 10 | 0.000808s | 0.000832s | 0.000804s | byte equality observed |
| deduce_sequence.test | 10 | 0.000822s | 0.000854s | 0.000840s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000818s | 0.000857s | 0.000865s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000822s | 0.000842s | 0.000823s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000825s | 0.000804s | 0.000833s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000820s | 0.000832s | 0.000837s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000829s | 0.000819s | 0.000845s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000816s | 0.000828s | 0.000839s | byte equality observed |
| define_struct.test | 10 | 0.000824s | 0.000807s | 0.000840s | byte equality observed |
| define_struct_empty.test | 10 | 0.000826s | 0.000801s | 0.000852s | byte equality observed |
| define_struct_inline.test | 10 | 0.000832s | 0.000833s | 0.000836s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000818s | 0.000818s | 0.000829s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000811s | 0.000804s | 0.000828s | byte equality observed |
| define_struct_move.test | 10 | 0.000819s | 0.000794s | 0.000816s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000844s | 0.000815s | 0.000836s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000857s | 0.000827s | 0.000822s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000849s | 0.000839s | 0.000835s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000826s | 0.000836s | 0.000865s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000806s | 0.000779s | 0.000836s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000803s | 0.000802s | 0.000809s | byte equality observed |
| deque_comparison.test | 10 | 0.000817s | 0.000812s | 0.000830s | byte equality observed |
| deque_construction.test | 10 | 0.000822s | 0.000788s | 0.000828s | byte equality observed |
| deque_copy.test | 10 | 0.000827s | 0.000792s | 0.000828s | byte equality observed |
| deque_hash.test | 10 | 0.000824s | 0.000809s | 0.000789s | byte equality observed |
| deque_iterator.test | 10 | 0.000809s | 0.000811s | 0.000820s | byte equality observed |
| deque_make.test | 10 | 0.000819s | 0.000844s | 0.000826s | byte equality observed |
| deque_misc.test | 10 | 0.000821s | 0.000822s | 0.000824s | byte equality observed |
| deque_move.test | 10 | 0.000842s | 0.000806s | 0.000800s | byte equality observed |
| deque_mutate.test | 10 | 0.000832s | 0.000801s | 0.000816s | byte equality observed |
| deque_nest.test | 10 | 0.000821s | 0.000797s | 0.000839s | byte equality observed |
| deque_tie.test | 10 | 0.000833s | 0.000815s | 0.000799s | byte equality observed |
| deque_value_at.test | 10 | 0.000838s | 0.000834s | 0.000835s | byte equality observed |
| erase.test | 10 | 0.000824s | 0.000842s | 0.000850s | byte equality observed |
| erase_key.test | 10 | 0.000834s | 0.000862s | 0.000829s | byte equality observed |
| filter.test | 10 | 0.000810s | 0.000836s | 0.000818s | byte equality observed |
| filter_if.test | 10 | 0.000833s | 0.000845s | 0.000848s | byte equality observed |
| filter_view.test | 10 | 0.000837s | 0.000843s | 0.000845s | byte equality observed |
| find.test | 10 | 0.000838s | 0.000831s | 0.000868s | byte equality observed |
| find_if.test | 10 | 0.000831s | 0.000810s | 0.000845s | byte equality observed |
| flatten.test | 10 | 0.000851s | 0.000823s | 0.000837s | byte equality observed |
| flatten_view.test | 10 | 0.000831s | 0.000821s | 0.000831s | byte equality observed |
| fold.test | 10 | 0.000852s | 0.000865s | 0.000823s | byte equality observed |
| for_each.test | 10 | 0.000834s | 0.000881s | 0.000833s | byte equality observed |
| front_extended_deque.test | 10 | 0.000827s | 0.000845s | 0.000818s | byte equality observed |
| fused.test | 10 | 0.000832s | 0.000822s | 0.000822s | byte equality observed |
| fused_function_object.test | 10 | 0.000811s | 0.000857s | 0.000810s | byte equality observed |
| fused_procedure.test | 10 | 0.000798s | 0.000811s | 0.000817s | byte equality observed |
| github-176.test | 10 | 0.000829s | 0.000837s | 0.000812s | byte equality observed |
| hash.test | 10 | 0.000827s | 0.000858s | 0.000793s | byte equality observed |
| identity_view.test | 7 | 0.000822s | 0.000847s | 0.000844s | byte equality observed |
| insert.test | 10 | 0.000840s | 0.000864s | 0.000833s | byte equality observed |
| insert_range.test | 10 | 0.000864s | 0.000872s | 0.000851s | byte equality observed |
| invoke.test | 10 | 0.000848s | 0.000835s | 0.000847s | byte equality observed |
| invoke_function_object.test | 10 | 0.000834s | 0.000819s | 0.000812s | byte equality observed |
| invoke_procedure.test | 10 | 0.000819s | 0.000800s | 0.000817s | byte equality observed |
| io.test | 10 | 0.000919s | 0.000915s | 0.000919s | byte equality observed |
| iter_fold.test | 10 | 0.000835s | 0.000829s | 0.000796s | byte equality observed |
| iterator_range.test | 10 | 0.000850s | 0.000816s | 0.000830s | byte equality observed |
| join.test | 10 | 0.000804s | 0.000799s | 0.000786s | byte equality observed |
| joint_view.test | 10 | 0.000845s | 0.000851s | 0.000839s | byte equality observed |
| list_comparison.test | 10 | 0.000809s | 0.000798s | 0.000803s | byte equality observed |
| list_construction.test | 10 | 0.000804s | 0.000796s | 0.000810s | byte equality observed |
| list_copy.test | 10 | 0.000833s | 0.000865s | 0.000824s | byte equality observed |
| list_hash.test | 10 | 0.000840s | 0.000811s | 0.000830s | byte equality observed |
| list_iterator.test | 10 | 0.000831s | 0.000833s | 0.000809s | byte equality observed |
| list_make.test | 10 | 0.000838s | 0.000839s | 0.000834s | byte equality observed |
| list_misc.test | 10 | 0.000868s | 0.000866s | 0.000831s | byte equality observed |
| list_mutate.test | 10 | 0.000810s | 0.000848s | 0.000823s | byte equality observed |
| list_nest.test | 10 | 0.000798s | 0.000847s | 0.000821s | byte equality observed |
| list_tie.test | 10 | 0.000823s | 0.000828s | 0.000810s | byte equality observed |
| list_value_at.test | 10 | 0.000835s | 0.000813s | 0.000823s | byte equality observed |
| make_fused.test | 10 | 0.000812s | 0.000844s | 0.000817s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000834s | 0.000819s | 0.000806s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000818s | 0.000847s | 0.000842s | byte equality observed |
| make_list.test | 10 | 0.000825s | 0.000829s | 0.000805s | byte equality observed |
| make_unfused.test | 10 | 0.000829s | 0.000819s | 0.000808s | byte equality observed |
| make_vector.test | 10 | 0.000843s | 0.000826s | 0.000803s | byte equality observed |
| map.test | 10 | 0.000839s | 0.000819s | 0.000800s | byte equality observed |
| map_comparison.test | 10 | 0.000832s | 0.000807s | 0.000816s | byte equality observed |
| map_construction.test | 10 | 0.000799s | 0.000786s | 0.000835s | byte equality observed |
| map_copy.test | 10 | 0.000827s | 0.000817s | 0.000812s | byte equality observed |
| map_misc.test | 10 | 0.000805s | 0.000793s | 0.000826s | byte equality observed |
| map_move.test | 10 | 0.000815s | 0.000824s | 0.000810s | byte equality observed |
| map_mutate.test | 10 | 0.000804s | 0.000787s | 0.000805s | byte equality observed |
| map_tie.test | 10 | 0.000809s | 0.000806s | 0.000833s | byte equality observed |
| move.test | 10 | 0.000813s | 0.000815s | 0.000800s | byte equality observed |
| nil.test | 10 | 0.000813s | 0.000818s | 0.000804s | byte equality observed |
| none.test | 10 | 0.000803s | 0.000815s | 0.000785s | byte equality observed |
| nview.test | 10 | 0.000816s | 0.000824s | 0.000825s | byte equality observed |
| pop_back.test | 10 | 0.000835s | 0.000861s | 0.000841s | byte equality observed |
| pop_front.test | 10 | 0.000834s | 0.000833s | 0.000830s | byte equality observed |
| push_back.test | 10 | 0.000846s | 0.000836s | 0.000866s | byte equality observed |
| push_front.test | 10 | 0.000837s | 0.000831s | 0.000849s | byte equality observed |
| quick.test | 10 | 0.000369s | 0.000798s | 0.000805s | byte equality observed |
| ref_vector.test | 10 | 0.000824s | 0.000813s | 0.000839s | byte equality observed |
| remove.test | 10 | 0.000844s | 0.000842s | 0.000848s | byte equality observed |
| remove_if.test | 10 | 0.000836s | 0.000836s | 0.000882s | byte equality observed |
| repetitive_view.test | 10 | 0.000817s | 0.000821s | 0.000835s | byte equality observed |
| replace.test | 10 | 0.000834s | 0.000844s | 0.000814s | byte equality observed |
| replace_if.test | 10 | 0.000845s | 0.000849s | 0.000832s | byte equality observed |
| reverse.test | 10 | 0.000862s | 0.000860s | 0.000831s | byte equality observed |
| reverse_fold.test | 10 | 0.000839s | 0.000837s | 0.000820s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000847s | 0.000805s | 0.000827s | byte equality observed |
| reverse_view.test | 10 | 0.000837s | 0.000843s | 0.000833s | byte equality observed |
| segmented_find.test | 10 | 0.000807s | 0.000815s | 0.000834s | byte equality observed |
| segmented_find_if.test | 10 | 0.000795s | 0.000793s | 0.000841s | byte equality observed |
| segmented_fold.test | 10 | 0.000845s | 0.000875s | 0.000861s | byte equality observed |
| segmented_for_each.test | 10 | 0.000847s | 0.000845s | 0.000854s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000836s | 0.000833s | 0.000846s | byte equality observed |
| set.test | 10 | 0.000833s | 0.000849s | 0.000847s | byte equality observed |
| single_view.test | 10 | 0.000842s | 0.000815s | 0.000827s | byte equality observed |
| std_array.test | 10 | 0.000827s | 0.000813s | 0.000833s | byte equality observed |
| std_pair.test | 10 | 0.000837s | 0.000813s | 0.000843s | byte equality observed |
| std_tuple.test | 10 | 0.000841s | 0.000852s | 0.000820s | byte equality observed |
| std_tuple_iterator.test | 8 | 0.000838s | 0.000864s | 0.000815s | byte equality observed |
| swap.test | 10 | 0.000855s | 0.000831s | 0.000822s | byte equality observed |
| transform.test | 10 | 0.000829s | 0.000834s | 0.000835s | byte equality observed |
| transform_view.test | 10 | 0.000841s | 0.000882s | 0.000880s | byte equality observed |
| tuple_comparison.test | 10 | 0.000833s | 0.000791s | 0.000798s | byte equality observed |
| tuple_construction.test | 10 | 0.000810s | 0.000801s | 0.000809s | byte equality observed |
| tuple_conversion.test | 10 | 0.000825s | 0.000819s | 0.000841s | byte equality observed |
| tuple_copy.test | 10 | 0.000801s | 0.000856s | 0.000845s | byte equality observed |
| tuple_element.test | 10 | 0.000821s | 0.000833s | 0.000784s | byte equality observed |
| tuple_hash.test | 10 | 0.000821s | 0.000825s | 0.000804s | byte equality observed |
| tuple_make.test | 10 | 0.000819s | 0.000833s | 0.000789s | byte equality observed |
| tuple_misc.test | 10 | 0.000842s | 0.000804s | 0.000803s | byte equality observed |
| tuple_mutate.test | 10 | 0.000813s | 0.000815s | 0.000785s | byte equality observed |
| tuple_nest.test | 10 | 0.000843s | 0.000791s | 0.000823s | byte equality observed |
| tuple_tie.test | 10 | 0.000813s | 0.000817s | 0.000816s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000812s | 0.000819s | 0.000799s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000807s | 0.000802s | 0.000803s | byte equality observed |
| unfused.test | 10 | 0.000844s | 0.000840s | 0.000827s | byte equality observed |
| unfused_typed.test | 10 | 0.000810s | 0.000840s | 0.000800s | byte equality observed |
| vector_comparison.test | 10 | 0.000819s | 0.000835s | 0.000818s | byte equality observed |
| vector_construction.test | 10 | 0.000829s | 0.000844s | 0.000839s | byte equality observed |
| vector_conversion.test | 10 | 0.000821s | 0.000814s | 0.000785s | byte equality observed |
| vector_copy.test | 10 | 0.000839s | 0.000835s | 0.000801s | byte equality observed |
| vector_hash.test | 10 | 0.000858s | 0.000808s | 0.000814s | byte equality observed |
| vector_iterator.test | 10 | 0.000806s | 0.000811s | 0.000807s | byte equality observed |
| vector_make.test | 10 | 0.000809s | 0.000830s | 0.000840s | byte equality observed |
| vector_misc.test | 10 | 0.000797s | 0.000806s | 0.000825s | byte equality observed |
| vector_move.test | 10 | 0.000818s | 0.000832s | 0.000829s | byte equality observed |
| vector_mutate.test | 10 | 0.000828s | 0.000858s | 0.000834s | byte equality observed |
| vector_n.test | 10 | 0.000825s | 0.000829s | 0.000852s | byte equality observed |
| vector_nest.test | 10 | 0.000806s | 0.000824s | 0.000811s | byte equality observed |
| vector_tie.test | 10 | 0.000817s | 0.000813s | 0.000803s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000799s | 0.000825s | 0.000818s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000825s | 0.000790s | 0.000821s | byte equality observed |
| vector_value_at.test | 10 | 0.000820s | 0.000820s | 0.000791s | byte equality observed |
| zip.test | 10 | 0.000817s | 0.000835s | 0.000828s | byte equality observed |
| zip2.test | 10 | 0.000796s | 0.000794s | 0.000846s | byte equality observed |
| zip_ignore.test | 10 | 0.000819s | 0.000816s | 0.000805s | byte equality observed |
| zip_view.test | 10 | 0.000814s | 0.000813s | 0.000802s | byte equality observed |
| zip_view2.test | 10 | 0.000819s | 0.000809s | 0.000823s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000797s | 0.000807s | 0.000808s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
