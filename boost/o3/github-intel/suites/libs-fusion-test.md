# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.285944 | 0.621388 | 0.780501 | 0.001122 | 0.001199 | 0.001098 |
| any.test | RUN | 0.274560 | 0.591066 | 0.741977 | 0.001122 | 0.001312 | 0.001105 |
| clear.test | RUN | 0.200216 | 0.553714 | 0.614569 | 0.001151 | 0.001335 | 0.001165 |
| copy.test | RUN | 0.168030 | 0.411831 | 0.500017 | 0.001233 | 0.001294 | 0.001181 |
| count.test | RUN | 0.190814 | 0.456638 | 0.550109 | 0.001423 | 0.001218 | 0.001288 |
| count_if.test | RUN | 0.181902 | 0.423384 | 0.507976 | 0.001214 | 0.001250 | 0.001096 |
| erase.test | RUN | 0.259211 | 0.756390 | 0.836591 | 0.001312 | 0.001307 | 0.001238 |
| erase_key.test | RUN | 0.255267 | 0.742471 | 0.792053 | 0.001187 | 0.001267 | 0.001185 |
| filter.test | RUN | 0.224118 | 0.624410 | 0.722149 | 0.001426 | 0.001427 | 0.001200 |
| filter_if.test | RUN | 0.249293 | 0.737187 | 0.844301 | 0.001365 | 0.001116 | 0.001187 |
| find.test | RUN | 0.216322 | 0.501224 | 0.641908 | 0.001178 | 0.001221 | 0.001147 |
| find_if.test | RUN | 0.205515 | 0.463280 | 0.590916 | 0.001132 | 0.001374 | 0.001163 |
| fold.test | RUN | 0.223961 | 0.572790 | 0.720925 | 0.001389 | 0.001332 | 0.001201 |
| for_each.test | RUN | 0.200030 | 0.526550 | 0.623253 | 0.001281 | 0.001337 | 0.001278 |
| insert.test | RUN | 0.300536 | 0.934650 | 1.017700 | 0.001349 | 0.001360 | 0.001257 |
| insert_range.test | RUN | 0.300472 | 0.933814 | 1.021225 | 0.001231 | 0.001380 | 0.001093 |
| iter_fold.test | RUN | 0.338456 | 0.868494 | 1.202311 | 0.001178 | 0.001237 | 0.001178 |
| move.test | RUN | 0.176149 | 0.420505 | 0.523119 | 0.001061 | 0.001270 | 0.001046 |
| none.test | RUN | 0.273585 | 0.596239 | 0.764150 | 0.001277 | 0.001269 | 0.001181 |
| pop_back.test | RUN | 0.269731 | 0.816502 | 0.917930 | 0.001310 | 0.001313 | 0.001106 |
| pop_front.test | RUN | 0.231820 | 0.667172 | 0.715900 | 0.001281 | 0.001360 | 0.001224 |
| push_back.test | RUN | 0.287134 | 0.945190 | 1.000081 | 0.001276 | 0.001290 | 0.001187 |
| push_front.test | RUN | 0.261649 | 0.793890 | 0.837988 | 0.001232 | 0.001310 | 0.001250 |
| remove.test | RUN | 0.283117 | 0.880017 | 0.983935 | 0.001429 | 0.001306 | 0.001132 |
| remove_if.test | RUN | 0.252572 | 0.734461 | 0.850475 | 0.001230 | 0.001455 | 0.001125 |
| replace.test | RUN | 0.246535 | 0.725269 | 0.785673 | 0.001212 | 0.001341 | 0.001310 |
| replace_if.test | RUN | 0.247030 | 0.732872 | 0.769166 | 0.001303 | 0.001401 | 0.001212 |
| reverse_fold.test | RUN | 0.368304 | 0.978627 | 1.327180 | 0.001433 | 0.001264 | 0.001235 |
| reverse_iter_fold.test | RUN | 0.378093 | 1.004466 | 1.376467 | 0.001324 | 0.001249 | 0.001146 |
| reverse.test | RUN | 0.239893 | 0.740289 | 0.805165 | 0.001248 | 0.001305 | 0.001174 |
| segmented_for_each.test | RUN | 0.414914 | 1.405137 | 1.638032 | 0.001205 | 0.001340 | 0.001349 |
| segmented_find.test | RUN | 0.256889 | 0.727183 | 0.910199 | 0.001397 | 0.001168 | 0.001296 |
| segmented_find_if.test | RUN | 0.255791 | 0.727914 | 0.908504 | 0.001086 | 0.001204 | 0.001126 |
| segmented_fold.test | RUN | 0.321856 | 0.999639 | 1.162146 | 0.001296 | 0.001391 | 0.001206 |
| transform.test | RUN | 0.252298 | 0.786084 | 0.841455 | 0.001312 | 0.001333 | 0.001154 |
| join.test | RUN | 0.191975 | 0.475717 | 0.579538 | 0.001359 | 0.001389 | 0.001290 |
| zip.test | RUN | 0.329053 | 0.888596 | 1.120158 | 0.001194 | 0.001465 | 0.001181 |
| zip2.test | RUN | 0.318468 | 0.868093 | 1.057651 | 0.001225 | 0.001241 | 0.001206 |
| zip_ignore.test | RUN | 0.249234 | 0.580737 | 0.696725 | 0.001209 | 0.001322 | 0.001114 |
| flatten.test | RUN | 0.228969 | 0.659827 | 0.718488 | 0.001180 | 0.001304 | 0.001118 |
| ticket-5490.test | COMPILE | 0.122252 | 0.274363 | 0.326980 | — | — | — |
| as_deque.test | RUN | 0.230268 | 0.625950 | 0.757566 | 0.001390 | 0.001367 | 0.001171 |
| as_list.test | RUN | 0.256940 | 0.782844 | 0.830781 | 0.001348 | 0.001294 | 0.001341 |
| as_map.test | RUN | 0.258150 | 0.754962 | 0.835122 | 0.001363 | 0.001262 | 0.001088 |
| as_map_assoc.test | RUN | 0.247292 | 0.703541 | 0.790684 | 0.001136 | 0.001265 | 0.001218 |
| as_set.test | RUN | 0.293892 | 0.894200 | 0.963972 | 0.001358 | 0.001327 | 0.001124 |
| as_vector.test | RUN | 0.263768 | 0.811221 | 0.862662 | 0.001331 | 0.001368 | 0.001335 |
| boost_tuple.test | RUN | 0.259988 | 0.773901 | 0.840743 | 0.001138 | 0.001184 | 0.001011 |
| boost_tuple_iterator.test | RUN | 0.172606 | 0.444342 | 0.510338 | 0.001145 | 0.001230 | 0.001287 |
| cons.test | RUN | 0.328418 | 0.880063 | 1.004235 | 0.001122 | 0.001236 | 0.001128 |
| convert_boost_tuple.test | RUN | 0.204948 | 0.681644 | 0.667234 | 0.001184 | 0.001275 | 0.001099 |
| convert_deque.test | RUN | 0.207784 | 0.655356 | 0.662941 | 0.001236 | 0.001177 | 0.001132 |
| convert_list.test | RUN | 0.205674 | 0.667244 | 0.662855 | 0.001235 | 0.001049 | 0.001045 |
| convert_std_pair.test | RUN | 0.213592 | 0.672755 | 0.682072 | 0.001195 | 0.001220 | 0.001009 |
| convert_std_tuple.test | RUN | 0.202661 | 0.662759 | 0.663770 | 0.001329 | 0.001215 | 0.001126 |
| convert_vector.test | RUN | 0.204484 | 0.660029 | 0.661259 | 0.001031 | 0.001346 | 0.001132 |
| filter_view.test | RUN | 0.248671 | 0.688501 | 0.788957 | 0.001103 | 0.001264 | 0.001344 |
| hash.test | RUN | 0.239947 | 0.631780 | 0.753986 | 0.001518 | 0.001235 | 0.001187 |
| io.test | RUN | 0.264083 | 0.901908 | 0.909865 | 0.001142 | 0.001598 | 0.001333 |
| iterator_range.test | RUN | 0.229586 | 0.679674 | 0.741553 | 0.001086 | 0.001456 | 0.001217 |
| joint_view.test | RUN | 0.314931 | 1.119761 | 1.123979 | 0.001416 | 0.001278 | 0.001060 |
| list_comparison.test | RUN | 0.182698 | 0.465553 | 0.533859 | 0.001394 | 0.001253 | 0.000964 |
| list_construction.test | RUN | 0.173749 | 0.447558 | 0.517665 | 0.001138 | 0.001186 | 0.001064 |
| list_copy.test | RUN | 0.266475 | 0.828015 | 0.931609 | 0.001086 | 0.001280 | 0.001162 |
| list_iterator.test | RUN | 0.173025 | 0.439061 | 0.524521 | 0.001184 | 0.001403 | 0.001129 |
| list_hash.test | RUN | 0.243801 | 0.931686 | 0.767840 | 0.001231 | 0.001461 | 0.001310 |
| list_make.test | RUN | 0.186659 | 0.495165 | 0.578743 | 0.001396 | 0.001166 | 0.001125 |
| list_misc.test | RUN | 0.245189 | 0.587258 | 0.697578 | 0.001215 | 0.001174 | 0.001177 |
| list_mutate.test | RUN | 0.167060 | 0.397657 | 0.470940 | 0.001204 | 0.001230 | 0.001314 |
| list_nest.test | RUN | 0.340454 | 1.135193 | 1.315327 | 0.001080 | 0.001258 | 0.001075 |
| list_tie.test | RUN | 0.179173 | 0.450439 | 0.528268 | 0.001277 | 0.001481 | 0.001326 |
| list_value_at.test | RUN | 0.175092 | 0.410014 | 0.491891 | 0.001334 | 0.001090 | 0.001133 |
| deque_comparison.test | RUN | 0.176400 | 0.466013 | 0.574895 | 0.001189 | 0.001308 | 0.001257 |
| deque_construction.test | RUN | 0.182617 | 0.445979 | 0.536369 | 0.001217 | 0.001350 | 0.001073 |
| deque_copy.test | RUN | 0.258395 | 0.759878 | 0.850548 | 0.001129 | 0.001235 | 0.001088 |
| deque_iterator.test | RUN | 0.180303 | 0.472506 | 0.520859 | 0.001413 | 0.001255 | 0.001126 |
| deque_hash.test | RUN | 0.242115 | 0.873141 | 0.735404 | 0.001280 | 0.001242 | 0.001114 |
| deque_is_constructible.test | COMPILE | 0.095476 | 0.202034 | 0.241182 | — | — | — |
| deque_make.test | RUN | 0.181668 | 0.475742 | 0.560132 | 0.001378 | 0.001351 | 0.001148 |
| deque_misc.test | RUN | 0.232655 | 0.579393 | 0.680629 | 0.001133 | 0.001223 | 0.001122 |
| deque_move.test | RUN | 0.184115 | 0.486065 | 0.534257 | 0.001198 | 0.001317 | 0.001138 |
| deque_mutate.test | RUN | 0.161702 | 0.382977 | 0.463248 | 0.001378 | 0.001251 | 0.001068 |
| deque_nest.test | RUN | 0.509550 | 1.809688 | 2.049248 | 0.001213 | 0.001389 | 0.001188 |
| deque_tie.test | RUN | 0.168747 | 0.409360 | 0.497909 | 0.001247 | 0.001392 | 0.001278 |
| deque_value_at.test | RUN | 0.168831 | 0.411003 | 0.484474 | 0.001207 | 0.001294 | 0.000978 |
| front_extended_deque.test | RUN | 0.244197 | 0.597645 | 0.730154 | 0.001127 | 0.001308 | 0.001330 |
| back_extended_deque.test | RUN | 0.238911 | 0.611014 | 0.741523 | 0.001316 | 0.001262 | 0.001299 |
| make_list.test | RUN | 0.183642 | 0.493582 | 0.575422 | 0.001091 | 0.001303 | 0.001278 |
| make_vector.test | RUN | 0.182539 | 0.478170 | 0.557927 | 0.001099 | 0.001300 | 0.001145 |
| map.test | RUN | 0.246827 | 0.754506 | 0.815693 | 0.001272 | 0.001320 | 0.001112 |
| map_comparison.test | RUN | 0.183017 | 0.473226 | 0.556391 | 0.001118 | 0.001289 | 0.001239 |
| map_construction.test | RUN | 0.183260 | 0.452318 | 0.546897 | 0.001104 | 0.001302 | 0.001049 |
| map_copy.test | RUN | 0.213354 | 0.580322 | 0.665568 | 0.001209 | 0.001438 | 0.001103 |
| map_misc.test | RUN | 0.231281 | 0.595086 | 0.677161 | 0.001223 | 0.001240 | 0.001034 |
| map_move.test | RUN | 0.179990 | 0.490400 | 0.538917 | 0.001207 | 0.001466 | 0.001106 |
| map_mutate.test | RUN | 0.163071 | 0.400824 | 0.464838 | 0.001094 | 0.001191 | 0.001066 |
| map_tie.test | RUN | 0.166554 | 0.392151 | 0.474324 | 0.001036 | 0.001231 | 0.001088 |
| nil.test | RUN | 0.115536 | 0.284425 | 0.325180 | 0.001197 | 0.001158 | 0.001091 |
| nview.test | RUN | 0.210964 | 0.577675 | 0.687155 | 0.001246 | 0.001316 | 0.001144 |
| reverse_view.test | RUN | 0.308300 | 0.959125 | 1.017608 | 0.001282 | 0.001245 | 0.001256 |
| segmented_iterator_range.test | RUN | 0.348478 | 1.124144 | 1.278095 | 0.001201 | 0.001269 | 0.001150 |
| set.test | RUN | 0.224433 | 0.650358 | 0.724030 | 0.001170 | 0.001281 | 0.001175 |
| single_view.test | RUN | 0.200538 | 0.588414 | 0.673070 | 0.001151 | 0.001276 | 0.001106 |
| std_pair.test | RUN | 0.264803 | 0.748343 | 0.830742 | 0.001360 | 0.001242 | 0.001142 |
| boost_array.test | RUN | 0.220101 | 0.511657 | 0.632417 | 0.001213 | 0.001312 | 0.001288 |
| array.test | RUN | 0.217364 | 0.516672 | 0.621976 | 0.001183 | 0.001284 | 0.001237 |
| std_array.test | RUN | 0.214303 | 0.507668 | 0.626700 | 0.001250 | 0.001315 | 0.001127 |
| tuple_comparison.test | RUN | 0.200509 | 0.491684 | 0.581463 | 0.001318 | 0.001375 | 0.001077 |
| tuple_construction.test | RUN | 0.199568 | 0.484489 | 0.581634 | 0.001324 | 0.001353 | 0.000989 |
| tuple_conversion.test | RUN | 0.434423 | 1.508054 | 1.918195 | 0.001166 | 0.001229 | 0.001179 |
| tuple_copy.test | RUN | 0.288265 | 0.874771 | 1.008931 | 0.001326 | 0.001191 | 0.001142 |
| tuple_element.test | RUN | 0.178865 | 0.439030 | 0.519692 | 0.001115 | 0.001314 | 0.001076 |
| tuple_make.test | RUN | 0.200988 | 0.504005 | 0.568148 | 0.001100 | 0.001311 | 0.001091 |
| tuple_misc.test | RUN | 0.250721 | 0.631361 | 0.729284 | 0.001340 | 0.001236 | 0.001095 |
| tuple_mutate.test | RUN | 0.176407 | 0.408142 | 0.552017 | 0.001206 | 0.001339 | 0.001240 |
| tuple_nest.test | RUN | 0.750868 | 3.126554 | 3.569223 | 0.001167 | 0.001376 | 0.001194 |
| tuple_hash.test | RUN | 0.253984 | 0.929750 | 0.759208 | 0.001240 | 0.001211 | 0.001061 |
| tuple_tie.test | RUN | 0.186383 | 0.455425 | 0.561056 | 0.001279 | 0.001373 | 0.001264 |
| tuple_traits__maybe_variadic.test | RUN | 0.201319 | 0.552139 | 0.580039 | 0.001215 | 0.001198 | 0.001131 |
| tuple_traits__no_variadic.test | RUN | 0.228823 | 0.590037 | 0.643397 | 0.001068 | 0.001235 | 0.001177 |
| transform_view.test | RUN | 0.304001 | 0.955171 | 1.021341 | 0.001274 | 0.001074 | 0.001268 |
| identity_view.test | RUN | 0.285466 | 0.883096 | 0.962094 | 0.001327 | 0.001241 | 0.001114 |
| vector_comparison.test | RUN | 0.185288 | 0.469122 | 0.601824 | 0.001060 | 0.001225 | 0.001242 |
| vector_construction.test | RUN | 0.183529 | 0.442908 | 0.532689 | 0.001078 | 0.001512 | 0.001286 |
| vector_conversion.test | RUN | 0.535585 | 2.020436 | 2.421201 | 0.001301 | 0.001329 | 0.001089 |
| vector_copy.test | RUN | 0.274538 | 0.854189 | 0.998648 | 0.001156 | 0.001386 | 0.001112 |
| vector_iterator.test | RUN | 0.178996 | 0.473565 | 0.530163 | 0.001175 | 0.001410 | 0.001266 |
| vector_make.test | RUN | 0.186550 | 0.475150 | 0.570539 | 0.001081 | 0.001227 | 0.001209 |
| vector_misc.test | RUN | 0.241892 | 0.610173 | 0.729760 | 0.001216 | 0.001207 | 0.001113 |
| vector_move.test | RUN | 0.180584 | 0.480422 | 0.539237 | 0.001175 | 0.001342 | 0.001265 |
| vector_mutate.test | RUN | 0.161396 | 0.388896 | 0.467797 | 0.001114 | 0.001151 | 0.001089 |
| vector_n.test | RUN | 0.205664 | 0.501266 | 0.632607 | 0.001405 | 0.001364 | 0.001191 |
| vector_nest.test | RUN | 0.759580 | 3.368097 | 3.611060 | 0.001164 | 0.001521 | 0.001162 |
| vector_hash.test | RUN | 0.243359 | 0.902157 | 0.719600 | 0.001139 | 0.001302 | 0.001251 |
| vector_tie.test | RUN | 0.175355 | 0.445259 | 0.518126 | 0.001158 | 0.001191 | 0.001223 |
| vector_traits__maybe_variadic.test | RUN | 0.187869 | 0.496557 | 0.547874 | 0.001395 | 0.001368 | 0.001259 |
| vector_traits__no_variadic.test | RUN | 0.207192 | 0.548385 | 0.563553 | 0.001188 | 0.001282 | 0.001103 |
| vector_value_at.test | RUN | 0.166298 | 0.397240 | 0.484889 | 0.001457 | 0.001331 | 0.001103 |
| zip_view.test | RUN | 0.342366 | 0.985873 | 1.266754 | 0.001334 | 0.001194 | 0.001307 |
| zip_view2.test | RUN | 0.281164 | 0.772283 | 0.965123 | 0.001297 | 0.001327 | 0.001089 |
| zip_view_ignore.test | RUN | 0.259633 | 0.703150 | 0.839311 | 0.001236 | 0.001230 | 0.001273 |
| repetitive_view.test | RUN | 0.448286 | 1.283048 | 1.617297 | 0.001438 | 0.001293 | 0.001132 |
| deduce_sequence.test | RUN | 0.210278 | 0.547339 | 0.637114 | 0.001131 | 0.001585 | 0.001328 |
| adapt_adt_named.test | RUN | 0.257298 | 0.773883 | 0.859519 | 0.000978 | 0.001331 | 0.001242 |
| adapt_adt_named_empty.test | RUN | 0.231665 | 0.612246 | 0.695568 | 0.001125 | 0.001210 | 0.001227 |
| adapt_adt.test | RUN | 0.290971 | 1.015487 | 0.989811 | 0.001349 | 0.001296 | 0.001160 |
| adapt_adt_empty.test | RUN | 0.220967 | 0.627605 | 0.692172 | 0.001417 | 0.001258 | 0.001266 |
| adapt_assoc_adt_named.test | RUN | 0.284901 | 0.801085 | 0.910941 | 0.001222 | 0.001260 | 0.001304 |
| adapt_assoc_adt_named_empty.test | RUN | 0.219389 | 0.633141 | 0.691773 | 0.001323 | 0.000967 | 0.001218 |
| adapt_assoc_adt.test | RUN | 0.293059 | 0.824706 | 0.934900 | 0.001244 | 0.001337 | 0.001198 |
| adapt_assoc_adt_empty.test | RUN | 0.220661 | 0.628081 | 0.685092 | 0.001195 | 0.001323 | 0.001162 |
| adapt_assoc_struct_named.test | RUN | 0.276544 | 0.799371 | 0.873333 | 0.001058 | 0.001315 | 0.000979 |
| adapt_assoc_struct_named_empty.test | RUN | 0.220073 | 0.620870 | 0.680394 | 0.001080 | 0.001354 | 0.001068 |
| adapt_assoc_struct.test | RUN | 0.254812 | 0.749079 | 0.829195 | 0.001119 | 0.001246 | 0.001220 |
| adapt_assoc_struct_empty.test | RUN | 0.224218 | 0.614220 | 0.680806 | 0.001126 | 0.001281 | 0.001107 |
| adapt_assoc_tpl_adt.test | RUN | 0.301296 | 0.845111 | 0.954466 | 0.001077 | 0.001203 | 0.001248 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.222930 | 0.617901 | 0.676882 | 0.001071 | 0.001436 | 0.001201 |
| adapt_assoc_tpl_struct.test | RUN | 0.248417 | 0.705298 | 0.787785 | 0.001348 | 0.001269 | 0.001188 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.216984 | 0.610543 | 0.682278 | 0.001316 | 0.001248 | 0.001257 |
| adapt_struct_named.test | RUN | 0.252324 | 0.747657 | 0.805629 | 0.001127 | 0.001353 | 0.001166 |
| adapt_struct_named_empty.test | RUN | 0.227040 | 0.611021 | 0.688754 | 0.001141 | 0.001328 | 0.001204 |
| adapt_struct.test | RUN | 0.277037 | 0.849112 | 0.928261 | 0.001208 | 0.001437 | 0.001238 |
| adapt_struct_empty.test | RUN | 0.222211 | 0.606809 | 0.677180 | 0.001175 | 0.001432 | 0.001130 |
| adapt_tpl_adt.test | RUN | 0.283876 | 0.998767 | 0.958303 | 0.001172 | 0.001258 | 0.001087 |
| adapt_tpl_adt_empty.test | RUN | 0.221816 | 0.612048 | 0.685076 | 0.001153 | 0.001386 | 0.001247 |
| adapt_tpl_struct.test | RUN | 0.236383 | 0.676264 | 0.759158 | 0.001253 | 0.001308 | 0.001184 |
| adapt_tpl_struct_empty.test | RUN | 0.218644 | 0.621748 | 0.687043 | 0.001276 | 0.001283 | 0.001075 |
| adt_attribute_proxy.test | RUN | 0.249811 | 0.603892 | 0.721716 | 0.001103 | 0.001481 | 0.001166 |
| define_struct.test | RUN | 0.303228 | 0.850340 | 0.952698 | 0.001136 | 0.001297 | 0.001168 |
| define_struct_empty.test | RUN | 0.263190 | 0.691837 | 0.783308 | 0.001268 | 0.001190 | 0.001270 |
| define_struct_move.test | RUN | 0.168811 | 0.391431 | 0.465596 | 0.001262 | 0.001294 | 0.001128 |
| define_struct_inline.test | RUN | 0.325372 | 1.018425 | 1.101803 | 0.001282 | 0.001192 | 0.001222 |
| define_struct_inline_empty.test | RUN | 0.263636 | 0.686600 | 0.783262 | 0.001171 | 0.001222 | 0.001280 |
| define_struct_inline_move.test | RUN | 0.174126 | 0.400622 | 0.481907 | 0.001177 | 0.001392 | 0.001339 |
| define_assoc_struct.test | RUN | 0.291416 | 0.805606 | 0.920071 | 0.001380 | 0.001300 | 0.001264 |
| define_assoc_struct_empty.test | RUN | 0.264217 | 0.699228 | 0.791036 | 0.001258 | 0.001373 | 0.001176 |
| define_assoc_struct_move.test | RUN | 0.171464 | 0.387678 | 0.475794 | 0.001315 | 0.001434 | 0.001194 |
| define_tpl_struct.test | RUN | 0.294585 | 0.809809 | 0.916048 | 0.001199 | 0.001306 | 0.001149 |
| define_tpl_struct_empty.test | RUN | 0.262421 | 0.705748 | 0.796184 | 0.001209 | 0.001220 | 0.001018 |
| define_tpl_struct_move.test | RUN | 0.167367 | 0.391113 | 0.470744 | 0.001261 | 0.001350 | 0.001174 |
| define_tpl_struct_inline.test | RUN | 0.316366 | 0.964998 | 0.994417 | 0.001180 | 0.001243 | 0.001229 |
| define_tpl_struct_inline_empty.test | RUN | 0.263363 | 0.692178 | 0.804194 | 0.001344 | 0.001498 | 0.001359 |
| define_tpl_struct_inline_move.test | RUN | 0.171248 | 0.400786 | 0.489019 | 0.001192 | 0.001351 | 0.001259 |
| define_assoc_tpl_struct.test | RUN | 0.292721 | 0.819586 | 0.919102 | 0.001310 | 0.001328 | 0.001307 |
| define_assoc_tpl_struct_empty.test | RUN | 0.271077 | 0.697360 | 0.798935 | 0.001244 | 0.001229 | 0.001146 |
| define_assoc_tpl_struct_move.test | RUN | 0.169391 | 0.392876 | 0.467166 | 0.001346 | 0.001336 | 0.001163 |
| std_tuple.test | RUN | 0.176328 | 0.446149 | 0.529424 | 0.001244 | 0.001483 | 0.001336 |
| std_tuple_iterator.test | RUN | 0.183403 | 0.460624 | 0.530225 | 0.001270 | 0.001277 | 0.001105 |
| ref_vector.test | RUN | 0.199627 | 0.480471 | 0.561760 | 0.001172 | 0.001327 | 0.001099 |
| flatten_view.test | RUN | 0.216407 | 0.595638 | 0.661777 | 0.001269 | 0.001271 | 0.001189 |
| github-159.test | COMPILE | 0.093748 | 0.212876 | 0.242110 | — | — | — |
| github-176.test | RUN | 0.199944 | 0.524013 | 0.559372 | 0.001128 | 0.001242 | 0.001164 |
| size.test | COMPILE | 0.165634 | 0.365984 | 0.444103 | — | — | — |
| fused.test | RUN | 0.232060 | 0.544337 | 0.650926 | 0.001258 | 0.001108 | 0.001207 |
| fused_function_object.test | RUN | 0.170177 | 0.426819 | 0.492406 | 0.001148 | 0.001266 | 0.001166 |
| fused_procedure.test | RUN | 0.222494 | 0.520627 | 0.625820 | 0.001136 | 0.001284 | 0.001104 |
| unfused.test | RUN | 0.179609 | 0.438672 | 0.513351 | 0.001142 | 0.001338 | 0.001190 |
| unfused_typed.test | RUN | 0.181815 | 0.464394 | 0.534194 | 0.001346 | 0.001348 | 0.001323 |
| make_fused.test | RUN | 0.237749 | 0.555491 | 0.664674 | 0.001111 | 0.001329 | 0.001165 |
| make_fused_function_object.test | RUN | 0.172368 | 0.416528 | 0.501879 | 0.001208 | 0.001308 | 0.001200 |
| make_fused_procedure.test | RUN | 0.221993 | 0.534587 | 0.631427 | 0.001276 | 0.001399 | 0.001063 |
| make_unfused.test | RUN | 0.181283 | 0.420759 | 0.510782 | 0.001174 | 0.001453 | 0.001116 |
| invoke.test | RUN | 0.454377 | 1.574278 | 1.775775 | 0.001189 | 0.001218 | 0.001262 |
| invoke_function_object.test | RUN | 0.214054 | 0.545725 | 0.658925 | 0.001293 | 0.001303 | 0.001191 |
| invoke_procedure.test | RUN | 0.369115 | 1.150125 | 1.310508 | 0.001070 | 0.001274 | 0.001096 |
| swap.test | RUN | 0.274318 | 0.691334 | 0.835609 | 0.001110 | 0.001388 | 0.001273 |
| is_sequence.test | COMPILE | 0.045998 | 0.099269 | 0.105245 | — | — | — |
| is_view.test | COMPILE | 0.044996 | 0.098705 | 0.104529 | — | — | — |
| pair_deque.test | COMPILE | 0.101140 | 0.219744 | 0.262063 | — | — | — |
| pair_list.test | COMPILE | 0.096078 | 0.218664 | 0.270775 | — | — | — |
| pair_map.test | COMPILE | 0.100093 | 0.225561 | 0.260445 | — | — | — |
| pair_set.test | COMPILE | 0.099564 | 0.228396 | 0.252137 | — | — | — |
| pair_vector.test | COMPILE | 0.099328 | 0.219741 | 0.249127 | — | — | — |
| pair_nest.test | COMPILE | 0.039367 | 0.089213 | 0.098537 | — | — | — |
| index_sequence.test | COMPILE | 0.034039 | 0.063569 | 0.071334 | — | — | — |
| and.test | COMPILE | 0.026114 | 0.045863 | 0.051649 | — | — | — |
| tag_of.test | COMPILE | 0.043969 | 0.095829 | 0.101849 | — | — | — |
| unused.test | COMPILE | 0.023024 | 0.061468 | 0.059312 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.044408 | 0.093802 | 0.097078 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.028645 | 0.088846 | 0.095619 | — | — | — |
| quick.test | RUN | 0.131176 | 0.303583 | 0.319547 | 0.000373 | 0.000916 | 0.000846 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.013×, 0.993× | 0.998× |
| clang | 1.003× | 1.006×, 1.001× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000835s | 0.000838s | 0.000859s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000849s | 0.000814s | 0.000823s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000849s | 0.000818s | 0.000843s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000820s | 0.000829s | 0.000847s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000838s | 0.000831s | 0.000854s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000820s | 0.000826s | 0.000831s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000829s | 0.000820s | 0.000845s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000845s | 0.000828s | 0.000856s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000832s | 0.000839s | 0.000833s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000831s | 0.000825s | 0.000829s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000814s | 0.000851s | 0.000832s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000829s | 0.000822s | 0.000831s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000836s | 0.000834s | 0.000830s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000819s | 0.000845s | 0.000851s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000851s | 0.000862s | 0.000875s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000809s | 0.000832s | 0.000826s | byte equality observed |
| adapt_struct.test | 10 | 0.000839s | 0.000822s | 0.000820s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000854s | 0.000818s | 0.000828s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000859s | 0.000822s | 0.000827s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000846s | 0.000825s | 0.000810s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000843s | 0.000837s | 0.000829s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000832s | 0.000821s | 0.000848s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000833s | 0.000836s | 0.000832s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000805s | 0.000811s | 0.000820s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000829s | 0.000824s | 0.000811s | byte equality observed |
| all.test | 10 | 0.000812s | 0.000817s | 0.000828s | byte equality observed |
| any.test | 10 | 0.000833s | 0.000806s | 0.000803s | byte equality observed |
| array.test | 10 | 0.000820s | 0.000812s | 0.000807s | byte equality observed |
| as_deque.test | 10 | 0.000823s | 0.000799s | 0.000821s | byte equality observed |
| as_list.test | 10 | 0.000863s | 0.000836s | 0.000846s | byte equality observed |
| as_map.test | 10 | 0.000851s | 0.000861s | 0.000825s | byte equality observed |
| as_map_assoc.test | 10 | 0.000842s | 0.000848s | 0.000841s | byte equality observed |
| as_set.test | 10 | 0.000853s | 0.000853s | 0.000835s | byte equality observed |
| as_vector.test | 10 | 0.000846s | 0.000869s | 0.000850s | byte equality observed |
| back_extended_deque.test | 10 | 0.000808s | 0.000831s | 0.000807s | byte equality observed |
| boost_array.test | 10 | 0.000836s | 0.000832s | 0.000819s | byte equality observed |
| boost_tuple.test | 10 | 0.000816s | 0.000843s | 0.000843s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000811s | 0.000821s | 0.000830s | byte equality observed |
| clear.test | 10 | 0.000838s | 0.000823s | 0.000857s | byte equality observed |
| cons.test | 10 | 0.000857s | 0.000866s | 0.000882s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000824s | 0.000840s | 0.000831s | byte equality observed |
| convert_deque.test | 10 | 0.000823s | 0.000823s | 0.000821s | byte equality observed |
| convert_list.test | 10 | 0.000822s | 0.000830s | 0.000818s | byte equality observed |
| convert_std_pair.test | 10 | 0.000828s | 0.000800s | 0.000812s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000812s | 0.000819s | 0.000813s | byte equality observed |
| convert_vector.test | 10 | 0.000844s | 0.000827s | 0.000797s | byte equality observed |
| copy.test | 10 | 0.000808s | 0.000828s | 0.000815s | byte equality observed |
| count.test | 10 | 0.000818s | 0.000812s | 0.000820s | byte equality observed |
| count_if.test | 10 | 0.000807s | 0.000796s | 0.000830s | byte equality observed |
| deduce_sequence.test | 10 | 0.000814s | 0.000800s | 0.000814s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000816s | 0.000814s | 0.000853s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000840s | 0.000818s | 0.000846s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000822s | 0.000829s | 0.000822s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000820s | 0.000864s | 0.000843s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000829s | 0.000858s | 0.000824s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000812s | 0.000827s | 0.000824s | byte equality observed |
| define_struct.test | 10 | 0.000834s | 0.000847s | 0.000832s | byte equality observed |
| define_struct_empty.test | 10 | 0.000832s | 0.000858s | 0.000837s | byte equality observed |
| define_struct_inline.test | 10 | 0.000854s | 0.000830s | 0.000855s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000843s | 0.000833s | 0.000833s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000834s | 0.000849s | 0.000857s | byte equality observed |
| define_struct_move.test | 10 | 0.000839s | 0.000844s | 0.000838s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000855s | 0.000858s | 0.000828s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000835s | 0.000827s | 0.000839s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000852s | 0.000814s | 0.000817s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000847s | 0.000862s | 0.000848s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000824s | 0.000807s | 0.000821s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000807s | 0.000826s | 0.000815s | byte equality observed |
| deque_comparison.test | 10 | 0.000837s | 0.000821s | 0.000806s | byte equality observed |
| deque_construction.test | 10 | 0.000831s | 0.000788s | 0.000798s | byte equality observed |
| deque_copy.test | 10 | 0.000844s | 0.000836s | 0.000812s | byte equality observed |
| deque_hash.test | 10 | 0.000855s | 0.000834s | 0.000819s | byte equality observed |
| deque_iterator.test | 10 | 0.000828s | 0.000860s | 0.000814s | byte equality observed |
| deque_make.test | 10 | 0.000811s | 0.000829s | 0.000815s | byte equality observed |
| deque_misc.test | 10 | 0.000829s | 0.000831s | 0.000825s | byte equality observed |
| deque_move.test | 10 | 0.000816s | 0.000824s | 0.000817s | byte equality observed |
| deque_mutate.test | 10 | 0.000823s | 0.000849s | 0.000814s | byte equality observed |
| deque_nest.test | 10 | 0.000813s | 0.000817s | 0.000825s | byte equality observed |
| deque_tie.test | 10 | 0.000806s | 0.000847s | 0.000806s | byte equality observed |
| deque_value_at.test | 10 | 0.000814s | 0.000825s | 0.000800s | byte equality observed |
| erase.test | 10 | 0.000828s | 0.000853s | 0.000842s | byte equality observed |
| erase_key.test | 10 | 0.000871s | 0.000867s | 0.000832s | byte equality observed |
| filter.test | 10 | 0.000808s | 0.000846s | 0.000839s | byte equality observed |
| filter_if.test | 10 | 0.000836s | 0.000846s | 0.000838s | byte equality observed |
| filter_view.test | 10 | 0.000846s | 0.000834s | 0.000836s | byte equality observed |
| find.test | 10 | 0.000850s | 0.000840s | 0.000862s | byte equality observed |
| find_if.test | 10 | 0.000825s | 0.000846s | 0.000833s | byte equality observed |
| flatten.test | 10 | 0.000808s | 0.000823s | 0.000837s | byte equality observed |
| flatten_view.test | 10 | 0.000820s | 0.000848s | 0.000822s | byte equality observed |
| fold.test | 10 | 0.000825s | 0.000861s | 0.000847s | byte equality observed |
| for_each.test | 10 | 0.000834s | 0.000819s | 0.000840s | byte equality observed |
| front_extended_deque.test | 10 | 0.000829s | 0.000811s | 0.000838s | byte equality observed |
| fused.test | 10 | 0.000822s | 0.000801s | 0.000826s | byte equality observed |
| fused_function_object.test | 10 | 0.000822s | 0.000805s | 0.000836s | byte equality observed |
| fused_procedure.test | 10 | 0.000811s | 0.000819s | 0.000825s | byte equality observed |
| github-176.test | 10 | 0.000815s | 0.000819s | 0.000806s | byte equality observed |
| hash.test | 10 | 0.000836s | 0.000826s | 0.000811s | byte equality observed |
| identity_view.test | 10 | 0.000843s | 0.000842s | 0.000828s | byte equality observed |
| insert.test | 10 | 0.000861s | 0.000835s | 0.000844s | byte equality observed |
| insert_range.test | 10 | 0.000837s | 0.000831s | 0.000855s | byte equality observed |
| invoke.test | 10 | 0.000821s | 0.000816s | 0.000836s | byte equality observed |
| invoke_function_object.test | 10 | 0.000826s | 0.000803s | 0.000801s | byte equality observed |
| invoke_procedure.test | 10 | 0.000816s | 0.000806s | 0.000817s | byte equality observed |
| io.test | 10 | 0.000903s | 0.000911s | 0.000890s | byte equality observed |
| iter_fold.test | 10 | 0.000828s | 0.000819s | 0.000847s | byte equality observed |
| iterator_range.test | 10 | 0.000830s | 0.000875s | 0.000836s | byte equality observed |
| join.test | 10 | 0.000814s | 0.000813s | 0.000837s | byte equality observed |
| joint_view.test | 10 | 0.000865s | 0.000830s | 0.000843s | byte equality observed |
| list_comparison.test | 10 | 0.000819s | 0.000809s | 0.000786s | byte equality observed |
| list_construction.test | 10 | 0.000837s | 0.000823s | 0.000809s | byte equality observed |
| list_copy.test | 10 | 0.000832s | 0.000844s | 0.000820s | byte equality observed |
| list_hash.test | 10 | 0.000818s | 0.000843s | 0.000820s | byte equality observed |
| list_iterator.test | 10 | 0.000811s | 0.000836s | 0.000821s | byte equality observed |
| list_make.test | 10 | 0.000837s | 0.000840s | 0.000796s | byte equality observed |
| list_misc.test | 10 | 0.000817s | 0.000812s | 0.000830s | byte equality observed |
| list_mutate.test | 10 | 0.000818s | 0.000824s | 0.000817s | byte equality observed |
| list_nest.test | 10 | 0.000836s | 0.000808s | 0.000824s | byte equality observed |
| list_tie.test | 10 | 0.000788s | 0.000848s | 0.000817s | byte equality observed |
| list_value_at.test | 10 | 0.000804s | 0.000825s | 0.000814s | byte equality observed |
| make_fused.test | 10 | 0.000803s | 0.000809s | 0.000811s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000804s | 0.000826s | 0.000849s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000817s | 0.000811s | 0.000826s | byte equality observed |
| make_list.test | 10 | 0.000813s | 0.000855s | 0.000814s | byte equality observed |
| make_unfused.test | 10 | 0.000810s | 0.000822s | 0.000799s | byte equality observed |
| make_vector.test | 10 | 0.000825s | 0.000815s | 0.000832s | byte equality observed |
| map.test | 10 | 0.000850s | 0.000824s | 0.000819s | byte equality observed |
| map_comparison.test | 10 | 0.000813s | 0.000808s | 0.000815s | byte equality observed |
| map_construction.test | 10 | 0.000816s | 0.000834s | 0.000808s | byte equality observed |
| map_copy.test | 10 | 0.000805s | 0.000797s | 0.000842s | byte equality observed |
| map_misc.test | 10 | 0.000794s | 0.000825s | 0.000835s | byte equality observed |
| map_move.test | 10 | 0.000825s | 0.000847s | 0.000815s | byte equality observed |
| map_mutate.test | 10 | 0.000813s | 0.000832s | 0.000807s | byte equality observed |
| map_tie.test | 10 | 0.000802s | 0.000812s | 0.000826s | byte equality observed |
| move.test | 10 | 0.000799s | 0.000789s | 0.000857s | byte equality observed |
| nil.test | 10 | 0.000816s | 0.000780s | 0.000824s | byte equality observed |
| none.test | 10 | 0.000824s | 0.000800s | 0.000806s | byte equality observed |
| nview.test | 10 | 0.000839s | 0.000801s | 0.000813s | byte equality observed |
| pop_back.test | 10 | 0.000825s | 0.000849s | 0.000849s | byte equality observed |
| pop_front.test | 10 | 0.000834s | 0.000829s | 0.000846s | byte equality observed |
| push_back.test | 10 | 0.000866s | 0.000843s | 0.000858s | byte equality observed |
| push_front.test | 10 | 0.000861s | 0.000828s | 0.000842s | byte equality observed |
| quick.test | 10 | 0.000369s | 0.000812s | 0.000787s | byte equality observed |
| ref_vector.test | 10 | 0.000820s | 0.000791s | 0.000821s | byte equality observed |
| remove.test | 10 | 0.000844s | 0.000828s | 0.000843s | byte equality observed |
| remove_if.test | 10 | 0.000825s | 0.000874s | 0.000862s | byte equality observed |
| repetitive_view.test | 10 | 0.000819s | 0.000834s | 0.000797s | byte equality observed |
| replace.test | 10 | 0.000828s | 0.000830s | 0.000829s | byte equality observed |
| replace_if.test | 10 | 0.000829s | 0.000834s | 0.000839s | byte equality observed |
| reverse.test | 10 | 0.000843s | 0.000830s | 0.000831s | byte equality observed |
| reverse_fold.test | 10 | 0.000828s | 0.000822s | 0.000846s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000813s | 0.000820s | 0.000828s | byte equality observed |
| reverse_view.test | 10 | 0.000845s | 0.000844s | 0.000833s | byte equality observed |
| segmented_find.test | 10 | 0.000850s | 0.000816s | 0.000817s | byte equality observed |
| segmented_find_if.test | 10 | 0.000809s | 0.000813s | 0.000806s | byte equality observed |
| segmented_fold.test | 10 | 0.000830s | 0.000828s | 0.000838s | byte equality observed |
| segmented_for_each.test | 10 | 0.000836s | 0.000852s | 0.000814s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000853s | 0.000859s | 0.000860s | byte equality observed |
| set.test | 10 | 0.000824s | 0.000876s | 0.000806s | byte equality observed |
| single_view.test | 10 | 0.000837s | 0.000863s | 0.000821s | byte equality observed |
| std_array.test | 10 | 0.000818s | 0.000812s | 0.000836s | byte equality observed |
| std_pair.test | 10 | 0.000826s | 0.000835s | 0.000818s | byte equality observed |
| std_tuple.test | 10 | 0.000798s | 0.000824s | 0.000826s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000797s | 0.000787s | 0.000801s | byte equality observed |
| swap.test | 10 | 0.000828s | 0.000831s | 0.000837s | byte equality observed |
| transform.test | 10 | 0.000855s | 0.000834s | 0.000807s | byte equality observed |
| transform_view.test | 10 | 0.000848s | 0.000834s | 0.000852s | byte equality observed |
| tuple_comparison.test | 10 | 0.000816s | 0.000807s | 0.000818s | byte equality observed |
| tuple_construction.test | 10 | 0.000812s | 0.000814s | 0.000832s | byte equality observed |
| tuple_conversion.test | 10 | 0.000797s | 0.000824s | 0.000833s | byte equality observed |
| tuple_copy.test | 10 | 0.000825s | 0.000832s | 0.000807s | byte equality observed |
| tuple_element.test | 10 | 0.000808s | 0.000791s | 0.000820s | byte equality observed |
| tuple_hash.test | 10 | 0.000841s | 0.000806s | 0.000812s | byte equality observed |
| tuple_make.test | 10 | 0.000844s | 0.000789s | 0.000806s | byte equality observed |
| tuple_misc.test | 10 | 0.000845s | 0.000804s | 0.000808s | byte equality observed |
| tuple_mutate.test | 10 | 0.000827s | 0.000816s | 0.000839s | byte equality observed |
| tuple_nest.test | 10 | 0.000806s | 0.000833s | 0.000806s | byte equality observed |
| tuple_tie.test | 10 | 0.000829s | 0.000845s | 0.000832s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000830s | 0.000842s | 0.000818s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000820s | 0.000824s | 0.000803s | byte equality observed |
| unfused.test | 10 | 0.000815s | 0.000815s | 0.000812s | byte equality observed |
| unfused_typed.test | 10 | 0.000821s | 0.000823s | 0.000818s | byte equality observed |
| vector_comparison.test | 10 | 0.000827s | 0.000780s | 0.000795s | byte equality observed |
| vector_construction.test | 10 | 0.000824s | 0.000809s | 0.000812s | byte equality observed |
| vector_conversion.test | 10 | 0.000817s | 0.000811s | 0.000843s | byte equality observed |
| vector_copy.test | 10 | 0.000831s | 0.000805s | 0.000844s | byte equality observed |
| vector_hash.test | 10 | 0.000842s | 0.000816s | 0.000835s | byte equality observed |
| vector_iterator.test | 10 | 0.000789s | 0.000794s | 0.000809s | byte equality observed |
| vector_make.test | 10 | 0.000809s | 0.000804s | 0.000820s | byte equality observed |
| vector_misc.test | 10 | 0.000816s | 0.000829s | 0.000807s | byte equality observed |
| vector_move.test | 10 | 0.000810s | 0.000814s | 0.000810s | byte equality observed |
| vector_mutate.test | 10 | 0.000808s | 0.000795s | 0.000816s | byte equality observed |
| vector_n.test | 10 | 0.000825s | 0.000855s | 0.000801s | byte equality observed |
| vector_nest.test | 10 | 0.000823s | 0.000821s | 0.000814s | byte equality observed |
| vector_tie.test | 10 | 0.000809s | 0.000802s | 0.000824s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000816s | 0.000802s | 0.000842s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000825s | 0.000835s | 0.000841s | byte equality observed |
| vector_value_at.test | 10 | 0.000805s | 0.000839s | 0.000848s | byte equality observed |
| zip.test | 10 | 0.000815s | 0.000823s | 0.000832s | byte equality observed |
| zip2.test | 10 | 0.000805s | 0.000809s | 0.000820s | byte equality observed |
| zip_ignore.test | 10 | 0.000808s | 0.000827s | 0.000838s | byte equality observed |
| zip_view.test | 10 | 0.000800s | 0.000799s | 0.000812s | byte equality observed |
| zip_view2.test | 10 | 0.000806s | 0.000819s | 0.000834s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000793s | 0.000787s | 0.000808s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
