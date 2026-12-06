# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.279625 | 0.631252 | 0.798019 | 0.001110 | 0.001250 | 0.001089 |
| any.test | RUN | 0.270960 | 0.589914 | 0.756264 | 0.001113 | 0.001389 | 0.001199 |
| clear.test | RUN | 0.197986 | 0.554222 | 0.631741 | 0.001298 | 0.001155 | 0.001153 |
| copy.test | RUN | 0.167532 | 0.413501 | 0.520220 | 0.001170 | 0.001423 | 0.001221 |
| count.test | RUN | 0.188508 | 0.451868 | 0.558974 | 0.001346 | 0.001223 | 0.001236 |
| count_if.test | RUN | 0.177437 | 0.421560 | 0.510894 | 0.001088 | 0.001261 | 0.001182 |
| erase.test | RUN | 0.253729 | 0.753746 | 0.845683 | 0.001162 | 0.001420 | 0.001158 |
| erase_key.test | RUN | 0.248474 | 0.750193 | 0.803459 | 0.001261 | 0.001225 | 0.001179 |
| filter.test | RUN | 0.221033 | 0.631722 | 0.730711 | 0.001344 | 0.001241 | 0.001175 |
| filter_if.test | RUN | 0.251457 | 0.744446 | 0.850158 | 0.001202 | 0.001221 | 0.001302 |
| find.test | RUN | 0.213335 | 0.510147 | 0.652992 | 0.001317 | 0.001303 | 0.001099 |
| find_if.test | RUN | 0.203326 | 0.461884 | 0.593172 | 0.001302 | 0.001200 | 0.001218 |
| fold.test | RUN | 0.221823 | 0.569755 | 0.727396 | 0.001324 | 0.001290 | 0.001162 |
| for_each.test | RUN | 0.198499 | 0.525971 | 0.625447 | 0.001246 | 0.001325 | 0.001170 |
| insert.test | RUN | 0.294243 | 0.938266 | 1.022057 | 0.001335 | 0.001358 | 0.001251 |
| insert_range.test | RUN | 0.292332 | 0.938464 | 1.034144 | 0.001322 | 0.001187 | 0.001187 |
| iter_fold.test | RUN | 0.336398 | 0.876718 | 1.225228 | 0.001324 | 0.001329 | 0.001246 |
| move.test | RUN | 0.175958 | 0.421952 | 0.525707 | 0.001496 | 0.001106 | 0.000978 |
| none.test | RUN | 0.275919 | 0.603418 | 0.767963 | 0.001306 | 0.001254 | 0.001285 |
| pop_back.test | RUN | 0.271049 | 0.821468 | 0.933901 | 0.001357 | 0.001235 | 0.001144 |
| pop_front.test | RUN | 0.229301 | 0.657710 | 0.728582 | 0.001221 | 0.001257 | 0.001151 |
| push_back.test | RUN | 0.290431 | 0.937935 | 1.020649 | 0.001226 | 0.001349 | 0.001350 |
| push_front.test | RUN | 0.258951 | 0.779785 | 0.841584 | 0.001205 | 0.001292 | 0.001184 |
| remove.test | RUN | 0.286167 | 0.876955 | 0.988104 | 0.001293 | 0.001403 | 0.001322 |
| remove_if.test | RUN | 0.252982 | 0.737296 | 0.856004 | 0.001165 | 0.001344 | 0.001199 |
| replace.test | RUN | 0.247858 | 0.724527 | 0.804381 | 0.001231 | 0.001274 | 0.001295 |
| replace_if.test | RUN | 0.248779 | 0.708467 | 0.776573 | 0.001166 | 0.001422 | 0.001219 |
| reverse_fold.test | RUN | 0.364830 | 0.979272 | 1.344776 | 0.001408 | 0.001349 | 0.001247 |
| reverse_iter_fold.test | RUN | 0.383543 | 1.012604 | 1.394359 | 0.001193 | 0.001328 | 0.001118 |
| reverse.test | RUN | 0.240651 | 0.748671 | 0.809718 | 0.001251 | 0.001340 | 0.001202 |
| segmented_for_each.test | RUN | 0.415555 | 1.373397 | 1.646421 | 0.001184 | 0.001256 | 0.001225 |
| segmented_find.test | RUN | 0.255295 | 0.735581 | 0.909979 | 0.001206 | 0.001258 | 0.001022 |
| segmented_find_if.test | RUN | 0.259761 | 0.735642 | 0.914261 | 0.001200 | 0.001190 | 0.001026 |
| segmented_fold.test | RUN | 0.321086 | 0.978850 | 1.180046 | 0.001280 | 0.001324 | 0.001153 |
| transform.test | RUN | 0.255343 | 0.783869 | 0.880059 | 0.001320 | 0.001293 | 0.001114 |
| join.test | RUN | 0.190888 | 0.470042 | 0.579756 | 0.001211 | 0.001263 | 0.001110 |
| zip.test | RUN | 0.327766 | 0.885788 | 1.112491 | 0.001272 | 0.001348 | 0.001185 |
| zip2.test | RUN | 0.317512 | 0.845635 | 1.096810 | 0.001158 | 0.001314 | 0.001120 |
| zip_ignore.test | RUN | 0.246242 | 0.581581 | 0.716538 | 0.001162 | 0.001347 | 0.001114 |
| flatten.test | RUN | 0.232079 | 0.658193 | 0.753481 | 0.001178 | 0.001279 | 0.001167 |
| ticket-5490.test | COMPILE | 0.123736 | 0.269885 | 0.322230 | — | — | — |
| as_deque.test | RUN | 0.232495 | 0.610658 | 0.774219 | 0.001322 | 0.001443 | 0.001118 |
| as_list.test | RUN | 0.259601 | 0.762067 | 0.850203 | 0.001209 | 0.001285 | 0.001230 |
| as_map.test | RUN | 0.258074 | 0.749074 | 0.842930 | 0.001175 | 0.001182 | 0.001122 |
| as_map_assoc.test | RUN | 0.248006 | 0.690341 | 0.801613 | 0.001297 | 0.001186 | 0.001228 |
| as_set.test | RUN | 0.287714 | 0.881908 | 0.988679 | 0.001342 | 0.001259 | 0.001333 |
| as_vector.test | RUN | 0.260652 | 0.777251 | 0.863646 | 0.001200 | 0.001208 | 0.001121 |
| boost_tuple.test | RUN | 0.260409 | 0.782969 | 0.845604 | 0.000995 | 0.001175 | 0.001212 |
| boost_tuple_iterator.test | RUN | 0.176010 | 0.444415 | 0.515757 | 0.001145 | 0.001052 | 0.001208 |
| cons.test | RUN | 0.326954 | 0.869961 | 1.004209 | 0.001146 | 0.001202 | 0.001128 |
| convert_boost_tuple.test | RUN | 0.206922 | 0.667034 | 0.670327 | 0.001336 | 0.001246 | 0.001069 |
| convert_deque.test | RUN | 0.208167 | 0.662149 | 0.666611 | 0.001023 | 0.001219 | 0.001098 |
| convert_list.test | RUN | 0.205293 | 0.679450 | 0.671056 | 0.001083 | 0.001191 | 0.001067 |
| convert_std_pair.test | RUN | 0.218947 | 0.675933 | 0.686056 | 0.001505 | 0.001408 | 0.001041 |
| convert_std_tuple.test | RUN | 0.204459 | 0.657625 | 0.662129 | 0.001249 | 0.001133 | 0.001210 |
| convert_vector.test | RUN | 0.204675 | 0.664430 | 0.658198 | 0.001319 | 0.001301 | 0.001227 |
| filter_view.test | RUN | 0.248135 | 0.690506 | 0.768732 | 0.001115 | 0.001254 | 0.001211 |
| hash.test | RUN | 0.240977 | 0.631166 | 0.745102 | 0.001118 | 0.001286 | 0.001195 |
| io.test | RUN | 0.263225 | 0.889414 | 0.912322 | 0.001195 | 0.001606 | 0.001460 |
| iterator_range.test | RUN | 0.232572 | 0.674814 | 0.754673 | 0.001446 | 0.001310 | 0.001155 |
| joint_view.test | RUN | 0.318934 | 1.117807 | 1.157309 | 0.001126 | 0.001322 | 0.001305 |
| list_comparison.test | RUN | 0.177909 | 0.453222 | 0.532873 | 0.001534 | 0.001295 | 0.001076 |
| list_construction.test | RUN | 0.179070 | 0.444034 | 0.539922 | 0.001139 | 0.001256 | 0.001088 |
| list_copy.test | RUN | 0.270631 | 0.820630 | 0.931866 | 0.001219 | 0.001375 | 0.001173 |
| list_iterator.test | RUN | 0.172036 | 0.440048 | 0.511305 | 0.001147 | 0.001342 | 0.001134 |
| list_hash.test | RUN | 0.236553 | 0.926468 | 0.773055 | 0.001329 | 0.001386 | 0.001108 |
| list_make.test | RUN | 0.188098 | 0.489486 | 0.576117 | 0.001313 | 0.001150 | 0.001152 |
| list_misc.test | RUN | 0.242045 | 0.590352 | 0.711495 | 0.001151 | 0.001233 | 0.001177 |
| list_mutate.test | RUN | 0.168560 | 0.393592 | 0.470920 | 0.001093 | 0.001221 | 0.001258 |
| list_nest.test | RUN | 0.338445 | 1.127589 | 1.332361 | 0.001364 | 0.001285 | 0.001127 |
| list_tie.test | RUN | 0.180398 | 0.440711 | 0.521094 | 0.001376 | 0.001392 | 0.001118 |
| list_value_at.test | RUN | 0.169194 | 0.421066 | 0.495699 | 0.001141 | 0.001307 | 0.001309 |
| deque_comparison.test | RUN | 0.182829 | 0.462135 | 0.585169 | 0.001229 | 0.001229 | 0.001232 |
| deque_construction.test | RUN | 0.180364 | 0.440569 | 0.531790 | 0.001352 | 0.001241 | 0.001107 |
| deque_copy.test | RUN | 0.266898 | 0.765024 | 0.858296 | 0.001187 | 0.001255 | 0.001099 |
| deque_iterator.test | RUN | 0.174107 | 0.470504 | 0.525170 | 0.001322 | 0.001128 | 0.001246 |
| deque_hash.test | RUN | 0.240926 | 0.886431 | 0.762488 | 0.001117 | 0.001261 | 0.001234 |
| deque_is_constructible.test | COMPILE | 0.095066 | 0.198579 | 0.241834 | — | — | — |
| deque_make.test | RUN | 0.178550 | 0.454923 | 0.558724 | 0.001397 | 0.001123 | 0.001171 |
| deque_misc.test | RUN | 0.230734 | 0.579456 | 0.684703 | 0.001098 | 0.000950 | 0.001134 |
| deque_move.test | RUN | 0.180452 | 0.488550 | 0.542329 | 0.001324 | 0.001173 | 0.001089 |
| deque_mutate.test | RUN | 0.163720 | 0.387015 | 0.478628 | 0.001146 | 0.001312 | 0.001120 |
| deque_nest.test | RUN | 0.504445 | 1.826441 | 2.070236 | 0.001321 | 0.001377 | 0.001088 |
| deque_tie.test | RUN | 0.167637 | 0.406406 | 0.493327 | 0.001221 | 0.001210 | 0.001203 |
| deque_value_at.test | RUN | 0.165018 | 0.410188 | 0.496071 | 0.001132 | 0.001342 | 0.001161 |
| front_extended_deque.test | RUN | 0.242806 | 0.593328 | 0.727748 | 0.001127 | 0.001363 | 0.001195 |
| back_extended_deque.test | RUN | 0.239223 | 0.613229 | 0.756441 | 0.001089 | 0.001172 | 0.001122 |
| make_list.test | RUN | 0.185132 | 0.491225 | 0.574108 | 0.001283 | 0.001426 | 0.001184 |
| make_vector.test | RUN | 0.186079 | 0.471266 | 0.564228 | 0.001122 | 0.001252 | 0.001141 |
| map.test | RUN | 0.245423 | 0.754970 | 0.815399 | 0.001434 | 0.001342 | 0.001121 |
| map_comparison.test | RUN | 0.181563 | 0.469687 | 0.548271 | 0.001389 | 0.001338 | 0.001224 |
| map_construction.test | RUN | 0.184271 | 0.448972 | 0.554265 | 0.001118 | 0.001342 | 0.001250 |
| map_copy.test | RUN | 0.221868 | 0.573522 | 0.670767 | 0.001135 | 0.001335 | 0.001057 |
| map_misc.test | RUN | 0.233278 | 0.582853 | 0.673374 | 0.001228 | 0.001252 | 0.001303 |
| map_move.test | RUN | 0.188396 | 0.497305 | 0.544766 | 0.001147 | 0.001252 | 0.001157 |
| map_mutate.test | RUN | 0.163096 | 0.394275 | 0.472649 | 0.001178 | 0.001243 | 0.001064 |
| map_tie.test | RUN | 0.172778 | 0.388904 | 0.483042 | 0.001140 | 0.001314 | 0.001058 |
| nil.test | RUN | 0.113743 | 0.275135 | 0.332789 | 0.001125 | 0.001357 | 0.001222 |
| nview.test | RUN | 0.223900 | 0.569423 | 0.699099 | 0.001322 | 0.001357 | 0.001298 |
| reverse_view.test | RUN | 0.307732 | 0.975478 | 1.027305 | 0.001282 | 0.001344 | 0.001127 |
| segmented_iterator_range.test | RUN | 0.356410 | 1.141027 | 1.308692 | 0.001246 | 0.001310 | 0.001259 |
| set.test | RUN | 0.226229 | 0.639636 | 0.731514 | 0.001228 | 0.001211 | 0.001182 |
| single_view.test | RUN | 0.210573 | 0.587214 | 0.655832 | 0.001164 | 0.001386 | 0.001117 |
| std_pair.test | RUN | 0.264816 | 0.753182 | 0.840514 | 0.001200 | 0.001359 | 0.001098 |
| boost_array.test | RUN | 0.220465 | 0.515438 | 0.633245 | 0.001190 | 0.001371 | 0.001127 |
| array.test | RUN | 0.211785 | 0.512767 | 0.621882 | 0.001191 | 0.001359 | 0.001172 |
| std_array.test | RUN | 0.214524 | 0.518307 | 0.612482 | 0.001178 | 0.001205 | 0.001090 |
| tuple_comparison.test | RUN | 0.204147 | 0.489701 | 0.580993 | 0.001263 | 0.001298 | 0.001099 |
| tuple_construction.test | RUN | 0.194190 | 0.481542 | 0.579714 | 0.001280 | 0.001266 | 0.001133 |
| tuple_conversion.test | RUN | 0.432390 | 1.539633 | 1.912194 | 0.001072 | 0.001353 | 0.001255 |
| tuple_copy.test | RUN | 0.281029 | 0.873816 | 1.024580 | 0.001286 | 0.001288 | 0.001023 |
| tuple_element.test | RUN | 0.178478 | 0.440869 | 0.542937 | 0.001254 | 0.001461 | 0.001118 |
| tuple_make.test | RUN | 0.201276 | 0.508292 | 0.607234 | 0.001078 | 0.001223 | 0.001140 |
| tuple_misc.test | RUN | 0.249434 | 0.611630 | 0.743341 | 0.001324 | 0.001323 | 0.001144 |
| tuple_mutate.test | RUN | 0.176259 | 0.414761 | 0.551208 | 0.001327 | 0.001282 | 0.001186 |
| tuple_nest.test | RUN | 0.758270 | 3.158181 | 3.640220 | 0.001186 | 0.001306 | 0.001153 |
| tuple_hash.test | RUN | 0.251289 | 0.906790 | 0.758614 | 0.001382 | 0.001368 | 0.001132 |
| tuple_tie.test | RUN | 0.183959 | 0.464234 | 0.555080 | 0.001426 | 0.001246 | 0.001138 |
| tuple_traits__maybe_variadic.test | RUN | 0.200139 | 0.555532 | 0.602759 | 0.001219 | 0.001226 | 0.001188 |
| tuple_traits__no_variadic.test | RUN | 0.221335 | 0.583229 | 0.623647 | 0.001109 | 0.001443 | 0.001276 |
| transform_view.test | RUN | 0.300307 | 0.945681 | 1.035884 | 0.001304 | 0.001420 | 0.001287 |
| identity_view.test | RUN | 0.283515 | 0.879192 | 1.006059 | 0.001394 | 0.001203 | 0.001192 |
| vector_comparison.test | RUN | 0.183700 | 0.477281 | 0.549695 | 0.001162 | 0.001187 | 0.001222 |
| vector_construction.test | RUN | 0.182781 | 0.442388 | 0.554432 | 0.001121 | 0.001313 | 0.001147 |
| vector_conversion.test | RUN | 0.532350 | 2.025034 | 2.459455 | 0.001204 | 0.001268 | 0.001202 |
| vector_copy.test | RUN | 0.274501 | 0.892920 | 0.985344 | 0.001057 | 0.001369 | 0.001149 |
| vector_iterator.test | RUN | 0.178791 | 0.451901 | 0.527754 | 0.001285 | 0.001214 | 0.001109 |
| vector_make.test | RUN | 0.183917 | 0.478537 | 0.563402 | 0.001253 | 0.001275 | 0.001145 |
| vector_misc.test | RUN | 0.240371 | 0.604960 | 0.690784 | 0.001166 | 0.001237 | 0.001018 |
| vector_move.test | RUN | 0.183329 | 0.480591 | 0.570823 | 0.001132 | 0.001231 | 0.001490 |
| vector_mutate.test | RUN | 0.162762 | 0.390236 | 0.471009 | 0.001281 | 0.001274 | 0.001122 |
| vector_n.test | RUN | 0.203761 | 0.495008 | 0.638487 | 0.001289 | 0.001323 | 0.001195 |
| vector_nest.test | RUN | 0.752584 | 3.276767 | 3.718142 | 0.001259 | 0.001118 | 0.001149 |
| vector_hash.test | RUN | 0.241236 | 0.906703 | 0.727055 | 0.001279 | 0.001265 | 0.001247 |
| vector_tie.test | RUN | 0.178403 | 0.427449 | 0.521188 | 0.001206 | 0.001255 | 0.001009 |
| vector_traits__maybe_variadic.test | RUN | 0.183997 | 0.513962 | 0.552381 | 0.001193 | 0.001372 | 0.001197 |
| vector_traits__no_variadic.test | RUN | 0.206610 | 0.545580 | 0.565220 | 0.001080 | 0.001254 | 0.001146 |
| vector_value_at.test | RUN | 0.167367 | 0.389005 | 0.490006 | 0.000873 | 0.001381 | 0.001320 |
| zip_view.test | RUN | 0.345223 | 0.985332 | 1.316193 | 0.001467 | 0.001114 | 0.001193 |
| zip_view2.test | RUN | 0.278122 | 0.767110 | 0.946485 | 0.001283 | 0.001282 | 0.001171 |
| zip_view_ignore.test | RUN | 0.264117 | 0.694112 | 0.841899 | 0.001259 | 0.001211 | 0.001288 |
| repetitive_view.test | RUN | 0.454289 | 1.284824 | 1.625249 | 0.001300 | 0.001168 | 0.001065 |
| deduce_sequence.test | RUN | 0.209568 | 0.538846 | 0.634542 | 0.001258 | 0.001143 | 0.001306 |
| adapt_adt_named.test | RUN | 0.259693 | 0.783210 | 0.879218 | 0.001160 | 0.001332 | 0.001173 |
| adapt_adt_named_empty.test | RUN | 0.231028 | 0.623222 | 0.697757 | 0.001134 | 0.001290 | 0.001066 |
| adapt_adt.test | RUN | 0.295238 | 1.022566 | 1.011671 | 0.001394 | 0.001398 | 0.001076 |
| adapt_adt_empty.test | RUN | 0.221384 | 0.625006 | 0.696953 | 0.001211 | 0.001259 | 0.001088 |
| adapt_assoc_adt_named.test | RUN | 0.290997 | 0.801189 | 0.899934 | 0.001100 | 0.001428 | 0.001232 |
| adapt_assoc_adt_named_empty.test | RUN | 0.224954 | 0.605881 | 0.682713 | 0.001250 | 0.001171 | 0.001288 |
| adapt_assoc_adt.test | RUN | 0.291455 | 0.825149 | 0.943200 | 0.001215 | 0.001292 | 0.001207 |
| adapt_assoc_adt_empty.test | RUN | 0.224474 | 0.604480 | 0.694780 | 0.001203 | 0.001306 | 0.001117 |
| adapt_assoc_struct_named.test | RUN | 0.278428 | 0.789122 | 0.874281 | 0.001171 | 0.001268 | 0.001174 |
| adapt_assoc_struct_named_empty.test | RUN | 0.221747 | 0.608401 | 0.681895 | 0.001190 | 0.001309 | 0.001174 |
| adapt_assoc_struct.test | RUN | 0.255052 | 0.736159 | 0.837495 | 0.001206 | 0.001349 | 0.001209 |
| adapt_assoc_struct_empty.test | RUN | 0.220076 | 0.601562 | 0.684227 | 0.001025 | 0.001252 | 0.001261 |
| adapt_assoc_tpl_adt.test | RUN | 0.307601 | 0.846844 | 0.963325 | 0.001107 | 0.001192 | 0.001139 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.224059 | 0.616424 | 0.684816 | 0.001140 | 0.001560 | 0.001210 |
| adapt_assoc_tpl_struct.test | RUN | 0.246039 | 0.723268 | 0.810854 | 0.001319 | 0.001099 | 0.001183 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.222333 | 0.625092 | 0.694359 | 0.001265 | 0.001330 | 0.001142 |
| adapt_struct_named.test | RUN | 0.253770 | 0.758406 | 0.801043 | 0.001136 | 0.001301 | 0.001133 |
| adapt_struct_named_empty.test | RUN | 0.229206 | 0.620983 | 0.683943 | 0.001091 | 0.001344 | 0.001242 |
| adapt_struct.test | RUN | 0.278569 | 0.853295 | 0.932040 | 0.001108 | 0.001274 | 0.001229 |
| adapt_struct_empty.test | RUN | 0.223244 | 0.619994 | 0.698705 | 0.001329 | 0.001227 | 0.001259 |
| adapt_tpl_adt.test | RUN | 0.289031 | 0.982882 | 0.986961 | 0.001123 | 0.001218 | 0.001213 |
| adapt_tpl_adt_empty.test | RUN | 0.231697 | 0.625775 | 0.695832 | 0.001164 | 0.001217 | 0.001326 |
| adapt_tpl_struct.test | RUN | 0.238424 | 0.676443 | 0.767510 | 0.001205 | 0.001173 | 0.001165 |
| adapt_tpl_struct_empty.test | RUN | 0.224104 | 0.627715 | 0.708307 | 0.001226 | 0.001223 | 0.001183 |
| adt_attribute_proxy.test | RUN | 0.252857 | 0.592481 | 0.733518 | 0.001293 | 0.001256 | 0.001318 |
| define_struct.test | RUN | 0.310171 | 0.847542 | 0.973114 | 0.001197 | 0.001397 | 0.001196 |
| define_struct_empty.test | RUN | 0.267860 | 0.686939 | 0.794319 | 0.001126 | 0.001162 | 0.001108 |
| define_struct_move.test | RUN | 0.174104 | 0.390312 | 0.465093 | 0.001275 | 0.001164 | 0.001236 |
| define_struct_inline.test | RUN | 0.324466 | 1.009759 | 1.081861 | 0.001357 | 0.001261 | 0.001109 |
| define_struct_inline_empty.test | RUN | 0.269362 | 0.691424 | 0.797659 | 0.001300 | 0.001244 | 0.001181 |
| define_struct_inline_move.test | RUN | 0.176486 | 0.388285 | 0.471261 | 0.001047 | 0.001183 | 0.001163 |
| define_assoc_struct.test | RUN | 0.295202 | 0.811110 | 0.923736 | 0.001359 | 0.001468 | 0.001222 |
| define_assoc_struct_empty.test | RUN | 0.267726 | 0.680860 | 0.801661 | 0.001174 | 0.001245 | 0.001182 |
| define_assoc_struct_move.test | RUN | 0.167324 | 0.385903 | 0.470919 | 0.001179 | 0.001234 | 0.001182 |
| define_tpl_struct.test | RUN | 0.291018 | 0.812134 | 0.924736 | 0.001259 | 0.001291 | 0.001261 |
| define_tpl_struct_empty.test | RUN | 0.267358 | 0.692984 | 0.797775 | 0.001294 | 0.001250 | 0.001134 |
| define_tpl_struct_move.test | RUN | 0.172900 | 0.398151 | 0.480628 | 0.001263 | 0.001379 | 0.001111 |
| define_tpl_struct_inline.test | RUN | 0.317892 | 0.943428 | 1.013772 | 0.001215 | 0.001296 | 0.001146 |
| define_tpl_struct_inline_empty.test | RUN | 0.266869 | 0.702574 | 0.789976 | 0.001431 | 0.001243 | 0.001117 |
| define_tpl_struct_inline_move.test | RUN | 0.172478 | 0.384580 | 0.478980 | 0.001139 | 0.001344 | 0.001227 |
| define_assoc_tpl_struct.test | RUN | 0.302989 | 0.802550 | 0.945433 | 0.001212 | 0.001347 | 0.001175 |
| define_assoc_tpl_struct_empty.test | RUN | 0.273047 | 0.699846 | 0.803334 | 0.001206 | 0.001221 | 0.001123 |
| define_assoc_tpl_struct_move.test | RUN | 0.168799 | 0.391540 | 0.476646 | 0.001084 | 0.001198 | 0.001104 |
| std_tuple.test | RUN | 0.180400 | 0.440195 | 0.530154 | 0.001145 | 0.001183 | 0.001124 |
| std_tuple_iterator.test | RUN | 0.183330 | 0.467236 | 0.524446 | 0.001231 | 0.001254 | 0.001084 |
| ref_vector.test | RUN | 0.197611 | 0.464052 | 0.572395 | 0.001308 | 0.001448 | 0.001139 |
| flatten_view.test | RUN | 0.212174 | 0.583512 | 0.681385 | 0.001298 | 0.001298 | 0.001257 |
| github-159.test | COMPILE | 0.100455 | 0.211123 | 0.245176 | — | — | — |
| github-176.test | RUN | 0.203204 | 0.520007 | 0.561021 | 0.001097 | 0.001250 | 0.001122 |
| size.test | COMPILE | 0.170330 | 0.362116 | 0.455667 | — | — | — |
| fused.test | RUN | 0.234504 | 0.553224 | 0.673677 | 0.001289 | 0.001080 | 0.001211 |
| fused_function_object.test | RUN | 0.176501 | 0.414126 | 0.498765 | 0.001064 | 0.001285 | 0.001069 |
| fused_procedure.test | RUN | 0.224852 | 0.528661 | 0.626733 | 0.001148 | 0.001209 | 0.001134 |
| unfused.test | RUN | 0.183785 | 0.429774 | 0.520880 | 0.001088 | 0.001206 | 0.000990 |
| unfused_typed.test | RUN | 0.183051 | 0.459413 | 0.544457 | 0.001355 | 0.001275 | 0.001174 |
| make_fused.test | RUN | 0.234490 | 0.543397 | 0.664818 | 0.001338 | 0.001231 | 0.001170 |
| make_fused_function_object.test | RUN | 0.174622 | 0.421737 | 0.501208 | 0.001376 | 0.001223 | 0.001197 |
| make_fused_procedure.test | RUN | 0.233327 | 0.537477 | 0.633651 | 0.001223 | 0.001372 | 0.001141 |
| make_unfused.test | RUN | 0.176649 | 0.422409 | 0.520050 | 0.001435 | 0.001284 | 0.001314 |
| invoke.test | RUN | 0.469520 | 1.555527 | 1.791137 | 0.001368 | 0.001162 | 0.001041 |
| invoke_function_object.test | RUN | 0.220411 | 0.550922 | 0.655816 | 0.001252 | 0.001399 | 0.001186 |
| invoke_procedure.test | RUN | 0.375600 | 1.147252 | 1.317748 | 0.001188 | 0.001086 | 0.001095 |
| swap.test | RUN | 0.276153 | 0.679412 | 0.853573 | 0.001100 | 0.001191 | 0.001280 |
| is_sequence.test | COMPILE | 0.045439 | 0.097353 | 0.105423 | — | — | — |
| is_view.test | COMPILE | 0.046148 | 0.096964 | 0.104430 | — | — | — |
| pair_deque.test | COMPILE | 0.097814 | 0.218118 | 0.266625 | — | — | — |
| pair_list.test | COMPILE | 0.098305 | 0.211998 | 0.242911 | — | — | — |
| pair_map.test | COMPILE | 0.097526 | 0.222370 | 0.265944 | — | — | — |
| pair_set.test | COMPILE | 0.102450 | 0.222939 | 0.253047 | — | — | — |
| pair_vector.test | COMPILE | 0.099480 | 0.224706 | 0.250354 | — | — | — |
| pair_nest.test | COMPILE | 0.041311 | 0.090324 | 0.097989 | — | — | — |
| index_sequence.test | COMPILE | 0.034945 | 0.061569 | 0.072628 | — | — | — |
| and.test | COMPILE | 0.025837 | 0.046328 | 0.051013 | — | — | — |
| tag_of.test | COMPILE | 0.045474 | 0.092441 | 0.099102 | — | — | — |
| unused.test | COMPILE | 0.023539 | 0.059468 | 0.060239 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.043464 | 0.095194 | 0.095954 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.033945 | 0.073062 | 0.074984 | — | — | — |
| quick.test | RUN | 0.135068 | 0.303001 | 0.322241 | 0.000355 | 0.000848 | 0.000836 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.002× | 1.004×, 1.000× | 1.004× |
| clang | 0.999× | 0.999×, 0.998× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000855s | 0.000832s | 0.000855s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000834s | 0.000818s | 0.000839s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000859s | 0.000817s | 0.000869s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000850s | 0.000819s | 0.000812s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000838s | 0.000844s | 0.000847s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000855s | 0.000851s | 0.000857s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000843s | 0.000847s | 0.000852s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000833s | 0.000831s | 0.000831s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000855s | 0.000819s | 0.000852s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000843s | 0.000814s | 0.000845s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000836s | 0.000841s | 0.000838s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000848s | 0.000862s | 0.000878s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000841s | 0.000869s | 0.000848s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000834s | 0.000884s | 0.000809s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000857s | 0.000836s | 0.000842s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000846s | 0.000844s | 0.000848s | byte equality observed |
| adapt_struct.test | 10 | 0.000846s | 0.000851s | 0.000835s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000846s | 0.000830s | 0.000835s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000870s | 0.000841s | 0.000863s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000844s | 0.000858s | 0.000819s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000842s | 0.000826s | 0.000848s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000852s | 0.000855s | 0.000863s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000835s | 0.000885s | 0.000839s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000849s | 0.000858s | 0.000842s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000819s | 0.000820s | 0.000844s | byte equality observed |
| all.test | 10 | 0.000834s | 0.000819s | 0.000851s | byte equality observed |
| any.test | 10 | 0.000840s | 0.000808s | 0.000835s | byte equality observed |
| array.test | 10 | 0.000821s | 0.000832s | 0.000809s | byte equality observed |
| as_deque.test | 10 | 0.000817s | 0.000813s | 0.000830s | byte equality observed |
| as_list.test | 10 | 0.000855s | 0.000827s | 0.000847s | byte equality observed |
| as_map.test | 10 | 0.000832s | 0.000847s | 0.000844s | byte equality observed |
| as_map_assoc.test | 10 | 0.000853s | 0.000832s | 0.000807s | byte equality observed |
| as_set.test | 10 | 0.000880s | 0.000865s | 0.000827s | byte equality observed |
| as_vector.test | 10 | 0.000832s | 0.000841s | 0.000827s | byte equality observed |
| back_extended_deque.test | 10 | 0.000823s | 0.000811s | 0.000798s | byte equality observed |
| boost_array.test | 10 | 0.000843s | 0.000797s | 0.000800s | byte equality observed |
| boost_tuple.test | 10 | 0.000859s | 0.000848s | 0.000844s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000802s | 0.000842s | 0.000833s | byte equality observed |
| clear.test | 10 | 0.000834s | 0.000834s | 0.000816s | byte equality observed |
| cons.test | 10 | 0.000854s | 0.000853s | 0.000832s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000818s | 0.000825s | 0.000846s | byte equality observed |
| convert_deque.test | 10 | 0.000806s | 0.000825s | 0.000839s | byte equality observed |
| convert_list.test | 10 | 0.000810s | 0.000839s | 0.000828s | byte equality observed |
| convert_std_pair.test | 10 | 0.000817s | 0.000833s | 0.000831s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000832s | 0.000828s | 0.000812s | byte equality observed |
| convert_vector.test | 10 | 0.000822s | 0.000835s | 0.000815s | byte equality observed |
| copy.test | 10 | 0.000822s | 0.000820s | 0.000809s | byte equality observed |
| count.test | 10 | 0.000836s | 0.000840s | 0.000823s | byte equality observed |
| count_if.test | 10 | 0.000841s | 0.000815s | 0.000830s | byte equality observed |
| deduce_sequence.test | 10 | 0.000808s | 0.000833s | 0.000850s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000848s | 0.000849s | 0.000847s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000833s | 0.000846s | 0.000838s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000826s | 0.000858s | 0.000823s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000840s | 0.000835s | 0.000855s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000819s | 0.000853s | 0.000850s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000821s | 0.000835s | 0.000861s | byte equality observed |
| define_struct.test | 10 | 0.000858s | 0.000847s | 0.000857s | byte equality observed |
| define_struct_empty.test | 10 | 0.000840s | 0.000860s | 0.000861s | byte equality observed |
| define_struct_inline.test | 10 | 0.000851s | 0.000832s | 0.000876s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000848s | 0.000852s | 0.000827s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000821s | 0.000843s | 0.000819s | byte equality observed |
| define_struct_move.test | 10 | 0.000815s | 0.000811s | 0.000819s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000844s | 0.000846s | 0.000821s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000834s | 0.000875s | 0.000822s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000830s | 0.000880s | 0.000838s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000831s | 0.000850s | 0.000838s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000805s | 0.000830s | 0.000816s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000811s | 0.000827s | 0.000822s | byte equality observed |
| deque_comparison.test | 10 | 0.000817s | 0.000851s | 0.000853s | byte equality observed |
| deque_construction.test | 10 | 0.000825s | 0.000816s | 0.000851s | byte equality observed |
| deque_copy.test | 10 | 0.000813s | 0.000837s | 0.000814s | byte equality observed |
| deque_hash.test | 10 | 0.000828s | 0.000849s | 0.000807s | byte equality observed |
| deque_iterator.test | 10 | 0.000833s | 0.000825s | 0.000828s | byte equality observed |
| deque_make.test | 10 | 0.000815s | 0.000864s | 0.000843s | byte equality observed |
| deque_misc.test | 10 | 0.000827s | 0.000831s | 0.000837s | byte equality observed |
| deque_move.test | 10 | 0.000848s | 0.000845s | 0.000807s | byte equality observed |
| deque_mutate.test | 10 | 0.000827s | 0.000809s | 0.000824s | byte equality observed |
| deque_nest.test | 10 | 0.000821s | 0.000819s | 0.000818s | byte equality observed |
| deque_tie.test | 10 | 0.000810s | 0.000835s | 0.000817s | byte equality observed |
| deque_value_at.test | 10 | 0.000815s | 0.000831s | 0.000806s | byte equality observed |
| erase.test | 10 | 0.000834s | 0.000840s | 0.000800s | byte equality observed |
| erase_key.test | 10 | 0.000856s | 0.000842s | 0.000849s | byte equality observed |
| filter.test | 10 | 0.000809s | 0.000862s | 0.000831s | byte equality observed |
| filter_if.test | 10 | 0.000840s | 0.000874s | 0.000860s | byte equality observed |
| filter_view.test | 10 | 0.000836s | 0.000876s | 0.000865s | byte equality observed |
| find.test | 10 | 0.000843s | 0.000829s | 0.000843s | byte equality observed |
| find_if.test | 10 | 0.000849s | 0.000844s | 0.000875s | byte equality observed |
| flatten.test | 10 | 0.000815s | 0.000838s | 0.000865s | byte equality observed |
| flatten_view.test | 10 | 0.000842s | 0.000812s | 0.000813s | byte equality observed |
| fold.test | 10 | 0.000871s | 0.000839s | 0.000850s | byte equality observed |
| for_each.test | 10 | 0.000869s | 0.000851s | 0.000835s | byte equality observed |
| front_extended_deque.test | 10 | 0.000841s | 0.000815s | 0.000793s | byte equality observed |
| fused.test | 10 | 0.000827s | 0.000827s | 0.000814s | byte equality observed |
| fused_function_object.test | 10 | 0.000810s | 0.000822s | 0.000794s | byte equality observed |
| fused_procedure.test | 10 | 0.000809s | 0.000813s | 0.000799s | byte equality observed |
| github-176.test | 10 | 0.000810s | 0.000838s | 0.000820s | byte equality observed |
| hash.test | 10 | 0.000832s | 0.000814s | 0.000841s | byte equality observed |
| identity_view.test | 10 | 0.000844s | 0.000862s | 0.000857s | byte equality observed |
| insert.test | 10 | 0.000842s | 0.000866s | 0.000855s | byte equality observed |
| insert_range.test | 10 | 0.000867s | 0.000869s | 0.000863s | byte equality observed |
| invoke.test | 10 | 0.000829s | 0.000803s | 0.000852s | byte equality observed |
| invoke_function_object.test | 10 | 0.000817s | 0.000845s | 0.000835s | byte equality observed |
| invoke_procedure.test | 10 | 0.000821s | 0.000831s | 0.000827s | byte equality observed |
| io.test | 10 | 0.000923s | 0.000920s | 0.000902s | byte equality observed |
| iter_fold.test | 10 | 0.000816s | 0.000837s | 0.000832s | byte equality observed |
| iterator_range.test | 10 | 0.000829s | 0.000851s | 0.000857s | byte equality observed |
| join.test | 10 | 0.000819s | 0.000823s | 0.000821s | byte equality observed |
| joint_view.test | 10 | 0.000843s | 0.000844s | 0.000841s | byte equality observed |
| list_comparison.test | 10 | 0.000825s | 0.000813s | 0.000836s | byte equality observed |
| list_construction.test | 10 | 0.000831s | 0.000828s | 0.000825s | byte equality observed |
| list_copy.test | 10 | 0.000864s | 0.000824s | 0.000811s | byte equality observed |
| list_hash.test | 10 | 0.000861s | 0.000793s | 0.000841s | byte equality observed |
| list_iterator.test | 10 | 0.000814s | 0.000813s | 0.000854s | byte equality observed |
| list_make.test | 10 | 0.000825s | 0.000820s | 0.000795s | byte equality observed |
| list_misc.test | 10 | 0.000831s | 0.000816s | 0.000826s | byte equality observed |
| list_mutate.test | 10 | 0.000810s | 0.000813s | 0.000822s | byte equality observed |
| list_nest.test | 10 | 0.000825s | 0.000807s | 0.000827s | byte equality observed |
| list_tie.test | 10 | 0.000836s | 0.000832s | 0.000839s | byte equality observed |
| list_value_at.test | 10 | 0.000832s | 0.000827s | 0.000804s | byte equality observed |
| make_fused.test | 10 | 0.000811s | 0.000818s | 0.000802s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000837s | 0.000808s | 0.000829s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000842s | 0.000794s | 0.000818s | byte equality observed |
| make_list.test | 10 | 0.000830s | 0.000826s | 0.000839s | byte equality observed |
| make_unfused.test | 10 | 0.000847s | 0.000806s | 0.000815s | byte equality observed |
| make_vector.test | 10 | 0.000856s | 0.000821s | 0.000825s | byte equality observed |
| map.test | 10 | 0.000854s | 0.000863s | 0.000855s | byte equality observed |
| map_comparison.test | 10 | 0.000836s | 0.000834s | 0.000836s | byte equality observed |
| map_construction.test | 10 | 0.000821s | 0.000834s | 0.000819s | byte equality observed |
| map_copy.test | 10 | 0.000813s | 0.000855s | 0.000837s | byte equality observed |
| map_misc.test | 10 | 0.000817s | 0.000844s | 0.000848s | byte equality observed |
| map_move.test | 10 | 0.000844s | 0.000838s | 0.000832s | byte equality observed |
| map_mutate.test | 10 | 0.000839s | 0.000854s | 0.000835s | byte equality observed |
| map_tie.test | 10 | 0.000819s | 0.000837s | 0.000810s | byte equality observed |
| move.test | 10 | 0.000829s | 0.000819s | 0.000813s | byte equality observed |
| nil.test | 10 | 0.000844s | 0.000807s | 0.000826s | byte equality observed |
| none.test | 10 | 0.000847s | 0.000811s | 0.000850s | byte equality observed |
| nview.test | 10 | 0.000852s | 0.000815s | 0.000840s | byte equality observed |
| pop_back.test | 10 | 0.000839s | 0.000826s | 0.000840s | byte equality observed |
| pop_front.test | 10 | 0.000871s | 0.000840s | 0.000848s | byte equality observed |
| push_back.test | 10 | 0.000857s | 0.000852s | 0.000873s | byte equality observed |
| push_front.test | 10 | 0.000866s | 0.000826s | 0.000853s | byte equality observed |
| quick.test | 10 | 0.000376s | 0.000788s | 0.000782s | byte equality observed |
| ref_vector.test | 10 | 0.000831s | 0.000835s | 0.000833s | byte equality observed |
| remove.test | 10 | 0.000832s | 0.000861s | 0.000811s | byte equality observed |
| remove_if.test | 10 | 0.000853s | 0.000854s | 0.000825s | byte equality observed |
| repetitive_view.test | 10 | 0.000819s | 0.000829s | 0.000852s | byte equality observed |
| replace.test | 10 | 0.000844s | 0.000827s | 0.000818s | byte equality observed |
| replace_if.test | 10 | 0.000854s | 0.000850s | 0.000888s | byte equality observed |
| reverse.test | 10 | 0.000873s | 0.000846s | 0.000880s | byte equality observed |
| reverse_fold.test | 10 | 0.000839s | 0.000844s | 0.000863s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000824s | 0.000830s | 0.000845s | byte equality observed |
| reverse_view.test | 10 | 0.000846s | 0.000836s | 0.000821s | byte equality observed |
| segmented_find.test | 10 | 0.000831s | 0.000835s | 0.000816s | byte equality observed |
| segmented_find_if.test | 10 | 0.000833s | 0.000830s | 0.000824s | byte equality observed |
| segmented_fold.test | 10 | 0.000864s | 0.000877s | 0.000849s | byte equality observed |
| segmented_for_each.test | 10 | 0.000848s | 0.000869s | 0.000884s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000863s | 0.000894s | 0.000847s | byte equality observed |
| set.test | 10 | 0.000865s | 0.000880s | 0.000836s | byte equality observed |
| single_view.test | 10 | 0.000821s | 0.000825s | 0.000834s | byte equality observed |
| std_array.test | 10 | 0.000808s | 0.000809s | 0.000841s | byte equality observed |
| std_pair.test | 10 | 0.000842s | 0.000847s | 0.000830s | byte equality observed |
| std_tuple.test | 10 | 0.000828s | 0.000818s | 0.000827s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000808s | 0.000796s | 0.000820s | byte equality observed |
| swap.test | 10 | 0.000815s | 0.000821s | 0.000808s | byte equality observed |
| transform.test | 10 | 0.000850s | 0.000861s | 0.000827s | byte equality observed |
| transform_view.test | 10 | 0.000854s | 0.000875s | 0.000870s | byte equality observed |
| tuple_comparison.test | 10 | 0.000839s | 0.000820s | 0.000854s | byte equality observed |
| tuple_construction.test | 10 | 0.000813s | 0.000833s | 0.000826s | byte equality observed |
| tuple_conversion.test | 10 | 0.000827s | 0.000848s | 0.000799s | byte equality observed |
| tuple_copy.test | 10 | 0.000849s | 0.000827s | 0.000808s | byte equality observed |
| tuple_element.test | 10 | 0.000817s | 0.000797s | 0.000801s | byte equality observed |
| tuple_hash.test | 10 | 0.000833s | 0.000818s | 0.000838s | byte equality observed |
| tuple_make.test | 10 | 0.000843s | 0.000818s | 0.000788s | byte equality observed |
| tuple_misc.test | 10 | 0.000822s | 0.000812s | 0.000817s | byte equality observed |
| tuple_mutate.test | 10 | 0.000825s | 0.000836s | 0.000832s | byte equality observed |
| tuple_nest.test | 10 | 0.000826s | 0.000824s | 0.000808s | byte equality observed |
| tuple_tie.test | 10 | 0.000822s | 0.000843s | 0.000847s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000809s | 0.000832s | 0.000820s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000807s | 0.000832s | 0.000822s | byte equality observed |
| unfused.test | 10 | 0.000808s | 0.000833s | 0.000850s | byte equality observed |
| unfused_typed.test | 10 | 0.000813s | 0.000815s | 0.000839s | byte equality observed |
| vector_comparison.test | 10 | 0.000815s | 0.000810s | 0.000801s | byte equality observed |
| vector_construction.test | 10 | 0.000821s | 0.000814s | 0.000817s | byte equality observed |
| vector_conversion.test | 10 | 0.000838s | 0.000807s | 0.000822s | byte equality observed |
| vector_copy.test | 10 | 0.000846s | 0.000830s | 0.000821s | byte equality observed |
| vector_hash.test | 10 | 0.000844s | 0.000800s | 0.000834s | byte equality observed |
| vector_iterator.test | 10 | 0.000853s | 0.000810s | 0.000808s | byte equality observed |
| vector_make.test | 10 | 0.000860s | 0.000844s | 0.000825s | byte equality observed |
| vector_misc.test | 10 | 0.000834s | 0.000848s | 0.000836s | byte equality observed |
| vector_move.test | 10 | 0.000827s | 0.000816s | 0.000820s | byte equality observed |
| vector_mutate.test | 10 | 0.000829s | 0.000845s | 0.000846s | byte equality observed |
| vector_n.test | 10 | 0.000847s | 0.000811s | 0.000872s | byte equality observed |
| vector_nest.test | 10 | 0.000834s | 0.000822s | 0.000849s | byte equality observed |
| vector_tie.test | 10 | 0.000838s | 0.000796s | 0.000808s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000830s | 0.000803s | 0.000811s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000816s | 0.000783s | 0.000836s | byte equality observed |
| vector_value_at.test | 10 | 0.000842s | 0.000819s | 0.000830s | byte equality observed |
| zip.test | 10 | 0.000826s | 0.000818s | 0.000836s | byte equality observed |
| zip2.test | 10 | 0.000801s | 0.000812s | 0.000848s | byte equality observed |
| zip_ignore.test | 10 | 0.000816s | 0.000802s | 0.000829s | byte equality observed |
| zip_view.test | 10 | 0.000814s | 0.000827s | 0.000799s | byte equality observed |
| zip_view2.test | 10 | 0.000809s | 0.000870s | 0.000811s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000811s | 0.000821s | 0.000811s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
