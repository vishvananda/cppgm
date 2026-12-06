# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.287034 | 0.630382 | 0.829681 | 0.001146 | 0.001148 | 0.001297 |
| any.test | RUN | 0.277563 | 0.594192 | 0.783354 | 0.001189 | 0.001132 | 0.001369 |
| clear.test | RUN | 0.201779 | 0.554285 | 0.649593 | 0.001219 | 0.001252 | 0.001377 |
| copy.test | RUN | 0.172658 | 0.415636 | 0.525494 | 0.001285 | 0.001622 | 0.001409 |
| count.test | RUN | 0.191328 | 0.460813 | 0.586061 | 0.001307 | 0.001483 | 0.001424 |
| count_if.test | RUN | 0.181889 | 0.432273 | 0.530997 | 0.001173 | 0.001341 | 0.001443 |
| erase.test | RUN | 0.260964 | 0.774214 | 0.891159 | 0.001204 | 0.001402 | 0.001244 |
| erase_key.test | RUN | 0.250024 | 0.767914 | 0.818203 | 0.001188 | 0.001415 | 0.001515 |
| filter.test | RUN | 0.225044 | 0.644492 | 0.762606 | 0.001542 | 0.001470 | 0.001368 |
| filter_if.test | RUN | 0.252583 | 0.754264 | 0.885702 | 0.001352 | 0.001401 | 0.001554 |
| find.test | RUN | 0.211902 | 0.514196 | 0.677126 | 0.001180 | 0.001306 | 0.001322 |
| find_if.test | RUN | 0.201518 | 0.468008 | 0.618054 | 0.001329 | 0.000974 | 0.001325 |
| fold.test | RUN | 0.229695 | 0.590890 | 0.760255 | 0.001288 | 0.001268 | 0.001579 |
| for_each.test | RUN | 0.202013 | 0.542259 | 0.653250 | 0.001388 | 0.001277 | 0.001417 |
| insert.test | RUN | 0.306849 | 0.938318 | 1.080926 | 0.001385 | 0.001327 | 0.001428 |
| insert_range.test | RUN | 0.302982 | 0.947006 | 1.068263 | 0.001250 | 0.001265 | 0.001381 |
| iter_fold.test | RUN | 0.348893 | 0.893360 | 1.288380 | 0.001529 | 0.001453 | 0.001526 |
| move.test | RUN | 0.177150 | 0.424635 | 0.551913 | 0.001330 | 0.001250 | 0.001296 |
| none.test | RUN | 0.281812 | 0.610785 | 0.798104 | 0.001113 | 0.001430 | 0.001601 |
| pop_back.test | RUN | 0.279910 | 0.835937 | 0.979568 | 0.001284 | 0.001369 | 0.001478 |
| pop_front.test | RUN | 0.233602 | 0.670961 | 0.758971 | 0.001254 | 0.001380 | 0.001417 |
| push_back.test | RUN | 0.289552 | 0.978968 | 1.059551 | 0.001372 | 0.001593 | 0.001633 |
| push_front.test | RUN | 0.259968 | 0.790005 | 0.879953 | 0.001105 | 0.001375 | 0.001326 |
| remove.test | RUN | 0.291767 | 0.904138 | 1.053811 | 0.001245 | 0.001460 | 0.001375 |
| remove_if.test | RUN | 0.255856 | 0.746445 | 0.892110 | 0.001270 | 0.001699 | 0.001547 |
| replace.test | RUN | 0.252684 | 0.736974 | 0.822683 | 0.001284 | 0.001450 | 0.001324 |
| replace_if.test | RUN | 0.244177 | 0.734492 | 0.811120 | 0.001462 | 0.001426 | 0.001378 |
| reverse_fold.test | RUN | 0.384730 | 1.013162 | 1.412408 | 0.001262 | 0.001312 | 0.001338 |
| reverse_iter_fold.test | RUN | 0.384908 | 1.035890 | 1.494830 | 0.001244 | 0.001374 | 0.001494 |
| reverse.test | RUN | 0.249156 | 0.754988 | 0.830914 | 0.001310 | 0.001437 | 0.001442 |
| segmented_for_each.test | RUN | 0.413828 | 1.446026 | 1.707646 | 0.001279 | 0.001353 | 0.001443 |
| segmented_find.test | RUN | 0.254073 | 0.748885 | 0.940870 | 0.001095 | 0.001429 | 0.001375 |
| segmented_find_if.test | RUN | 0.254661 | 0.754529 | 0.971562 | 0.001054 | 0.001209 | 0.001320 |
| segmented_fold.test | RUN | 0.326148 | 0.998053 | 1.217638 | 0.001285 | 0.001597 | 0.001486 |
| transform.test | RUN | 0.256137 | 0.800631 | 0.899634 | 0.001344 | 0.001466 | 0.001341 |
| join.test | RUN | 0.187664 | 0.481816 | 0.603347 | 0.001441 | 0.001402 | 0.001479 |
| zip.test | RUN | 0.325843 | 0.897649 | 1.178651 | 0.001277 | 0.001412 | 0.001359 |
| zip2.test | RUN | 0.328749 | 0.862490 | 1.140478 | 0.001359 | 0.001403 | 0.001444 |
| zip_ignore.test | RUN | 0.242824 | 0.587115 | 0.747372 | 0.001314 | 0.001331 | 0.001404 |
| flatten.test | RUN | 0.224537 | 0.665522 | 0.776386 | 0.001165 | 0.001502 | 0.001382 |
| ticket-5490.test | COMPILE | 0.125848 | 0.275081 | 0.343405 | — | — | — |
| as_deque.test | RUN | 0.232084 | 0.623299 | 0.805865 | 0.001130 | 0.001437 | 0.001621 |
| as_list.test | RUN | 0.259881 | 0.783888 | 0.880203 | 0.001337 | 0.001434 | 0.001320 |
| as_map.test | RUN | 0.254525 | 0.770324 | 0.879644 | 0.001182 | 0.001238 | 0.001444 |
| as_map_assoc.test | RUN | 0.255145 | 0.715687 | 0.844331 | 0.001154 | 0.001574 | 0.001475 |
| as_set.test | RUN | 0.292779 | 0.897226 | 1.044639 | 0.001265 | 0.001352 | 0.001422 |
| as_vector.test | RUN | 0.260748 | 0.790270 | 0.913748 | 0.001260 | 0.001281 | 0.001145 |
| boost_tuple.test | RUN | 0.259470 | 0.768942 | 0.896345 | 0.001155 | 0.001352 | 0.001389 |
| boost_tuple_iterator.test | RUN | 0.177932 | 0.451640 | 0.542113 | 0.001321 | 0.001321 | 0.001579 |
| cons.test | RUN | 0.332450 | 0.892183 | 1.042911 | 0.001215 | 0.001340 | 0.001287 |
| convert_boost_tuple.test | RUN | 0.206686 | 0.675064 | 0.687019 | 0.001222 | 0.001423 | 0.001295 |
| convert_deque.test | RUN | 0.208276 | 0.671902 | 0.685150 | 0.001398 | 0.001372 | 0.001210 |
| convert_list.test | RUN | 0.212358 | 0.680094 | 0.697069 | 0.001311 | 0.001396 | 0.001396 |
| convert_std_pair.test | RUN | 0.218654 | 0.679565 | 0.701228 | 0.001381 | 0.001318 | 0.001310 |
| convert_std_tuple.test | RUN | 0.205838 | 0.668575 | 0.676240 | 0.001312 | 0.001344 | 0.001333 |
| convert_vector.test | RUN | 0.208824 | 0.668398 | 0.688883 | 0.001149 | 0.001202 | 0.001339 |
| filter_view.test | RUN | 0.256938 | 0.703794 | 0.827517 | 0.001289 | 0.001470 | 0.001302 |
| hash.test | RUN | 0.247890 | 0.635338 | 0.790285 | 0.001398 | 0.001331 | 0.001417 |
| io.test | RUN | 0.264759 | 0.905688 | 0.945592 | 0.001410 | 0.001675 | 0.001392 |
| iterator_range.test | RUN | 0.235534 | 0.673020 | 0.781649 | 0.001132 | 0.001345 | 0.001262 |
| joint_view.test | RUN | 0.329031 | 1.129634 | 1.187212 | 0.001514 | 0.001456 | 0.001492 |
| list_comparison.test | RUN | 0.188307 | 0.473839 | 0.589114 | 0.001101 | 0.001168 | 0.001271 |
| list_construction.test | RUN | 0.175564 | 0.437195 | 0.532803 | 0.001034 | 0.001289 | 0.001269 |
| list_copy.test | RUN | 0.269076 | 0.834243 | 0.949566 | 0.001279 | 0.001385 | 0.001309 |
| list_iterator.test | RUN | 0.180703 | 0.447333 | 0.527894 | 0.001226 | 0.001273 | 0.001320 |
| list_hash.test | RUN | 0.245243 | 0.928654 | 0.799596 | 0.001340 | 0.001317 | 0.001411 |
| list_make.test | RUN | 0.187493 | 0.498480 | 0.594794 | 0.001427 | 0.001380 | 0.001421 |
| list_misc.test | RUN | 0.238455 | 0.589148 | 0.717210 | 0.001214 | 0.001353 | 0.001191 |
| list_mutate.test | RUN | 0.165424 | 0.391066 | 0.484553 | 0.001134 | 0.001297 | 0.001462 |
| list_nest.test | RUN | 0.347244 | 1.139757 | 1.366078 | 0.001327 | 0.001219 | 0.001357 |
| list_tie.test | RUN | 0.182992 | 0.442356 | 0.554136 | 0.001262 | 0.001502 | 0.001362 |
| list_value_at.test | RUN | 0.171687 | 0.425752 | 0.508144 | 0.001377 | 0.001233 | 0.001395 |
| deque_comparison.test | RUN | 0.183527 | 0.467293 | 0.549230 | 0.001111 | 0.001232 | 0.001411 |
| deque_construction.test | RUN | 0.184532 | 0.443153 | 0.599008 | 0.001351 | 0.001420 | 0.001254 |
| deque_copy.test | RUN | 0.258005 | 0.778598 | 0.875354 | 0.001381 | 0.001282 | 0.001289 |
| deque_iterator.test | RUN | 0.178562 | 0.464763 | 0.547562 | 0.001290 | 0.001273 | 0.001400 |
| deque_hash.test | RUN | 0.247552 | 0.895772 | 0.783304 | 0.001189 | 0.001444 | 0.001458 |
| deque_is_constructible.test | COMPILE | 0.096996 | 0.198591 | 0.249879 | — | — | — |
| deque_make.test | RUN | 0.182923 | 0.474543 | 0.570385 | 0.001262 | 0.001374 | 0.001414 |
| deque_misc.test | RUN | 0.239521 | 0.584832 | 0.708509 | 0.001164 | 0.001362 | 0.001405 |
| deque_move.test | RUN | 0.182383 | 0.493968 | 0.561538 | 0.001297 | 0.001212 | 0.001354 |
| deque_mutate.test | RUN | 0.164098 | 0.392452 | 0.484109 | 0.001185 | 0.001468 | 0.001302 |
| deque_nest.test | RUN | 0.518093 | 1.859612 | 2.181122 | 0.001330 | 0.001289 | 0.001441 |
| deque_tie.test | RUN | 0.168922 | 0.418864 | 0.513211 | 0.001384 | 0.001332 | 0.001386 |
| deque_value_at.test | RUN | 0.165403 | 0.405098 | 0.508996 | 0.001324 | 0.001175 | 0.001414 |
| front_extended_deque.test | RUN | 0.247749 | 0.619600 | 0.756313 | 0.001212 | 0.001384 | 0.001314 |
| back_extended_deque.test | RUN | 0.238100 | 0.601990 | 0.735043 | 0.001272 | 0.001402 | 0.001356 |
| make_list.test | RUN | 0.186716 | 0.499659 | 0.587028 | 0.001257 | 0.001381 | 0.001161 |
| make_vector.test | RUN | 0.192668 | 0.493642 | 0.621511 | 0.001241 | 0.001175 | 0.001500 |
| map.test | RUN | 0.257060 | 0.761050 | 0.839722 | 0.001246 | 0.001447 | 0.001296 |
| map_comparison.test | RUN | 0.183810 | 0.477347 | 0.565574 | 0.001572 | 0.001541 | 0.001289 |
| map_construction.test | RUN | 0.187494 | 0.461587 | 0.559661 | 0.001130 | 0.001438 | 0.001311 |
| map_copy.test | RUN | 0.223779 | 0.601230 | 0.731658 | 0.001317 | 0.001471 | 0.001318 |
| map_misc.test | RUN | 0.236904 | 0.587207 | 0.694629 | 0.001305 | 0.001225 | 0.001362 |
| map_move.test | RUN | 0.187818 | 0.507277 | 0.564028 | 0.001443 | 0.001512 | 0.001340 |
| map_mutate.test | RUN | 0.167213 | 0.400637 | 0.489413 | 0.001107 | 0.001219 | 0.001299 |
| map_tie.test | RUN | 0.172347 | 0.393229 | 0.499198 | 0.001100 | 0.001416 | 0.001272 |
| nil.test | RUN | 0.116661 | 0.278603 | 0.338526 | 0.001191 | 0.001338 | 0.001170 |
| nview.test | RUN | 0.228918 | 0.580282 | 0.720836 | 0.001362 | 0.001501 | 0.001415 |
| reverse_view.test | RUN | 0.305993 | 0.972653 | 1.065131 | 0.001193 | 0.001341 | 0.001468 |
| segmented_iterator_range.test | RUN | 0.364405 | 1.159807 | 1.337662 | 0.001306 | 0.001283 | 0.001399 |
| set.test | RUN | 0.220084 | 0.669388 | 0.749174 | 0.001233 | 0.001251 | 0.001220 |
| single_view.test | RUN | 0.210808 | 0.609244 | 0.685705 | 0.001184 | 0.001318 | 0.001145 |
| std_pair.test | RUN | 0.265320 | 0.762736 | 0.863071 | 0.001346 | 0.001351 | 0.001430 |
| boost_array.test | RUN | 0.218458 | 0.532652 | 0.643897 | 0.001211 | 0.001368 | 0.001312 |
| array.test | RUN | 0.221546 | 0.522526 | 0.642125 | 0.001122 | 0.001441 | 0.001189 |
| std_array.test | RUN | 0.217329 | 0.525101 | 0.633776 | 0.001268 | 0.001270 | 0.001267 |
| tuple_comparison.test | RUN | 0.196128 | 0.495367 | 0.591050 | 0.001221 | 0.001473 | 0.001342 |
| tuple_construction.test | RUN | 0.200568 | 0.494755 | 0.604672 | 0.001242 | 0.001288 | 0.001374 |
| tuple_conversion.test | RUN | 0.444843 | 1.581097 | 2.020542 | 0.001063 | 0.001273 | 0.001332 |
| tuple_copy.test | RUN | 0.282917 | 0.898019 | 1.042081 | 0.001204 | 0.001481 | 0.001173 |
| tuple_element.test | RUN | 0.180032 | 0.435028 | 0.531982 | 0.001160 | 0.001509 | 0.001405 |
| tuple_make.test | RUN | 0.200044 | 0.509341 | 0.597333 | 0.001214 | 0.001385 | 0.001148 |
| tuple_misc.test | RUN | 0.252271 | 0.616503 | 0.749430 | 0.001400 | 0.001240 | 0.001295 |
| tuple_mutate.test | RUN | 0.172753 | 0.422294 | 0.568519 | 0.001343 | 0.001277 | 0.001427 |
| tuple_nest.test | RUN | 0.746512 | 3.207412 | 3.746732 | 0.001182 | 0.001459 | 0.001464 |
| tuple_hash.test | RUN | 0.252563 | 0.924028 | 0.794722 | 0.001222 | 0.001351 | 0.001196 |
| tuple_tie.test | RUN | 0.185351 | 0.468593 | 0.564738 | 0.001200 | 0.001449 | 0.001220 |
| tuple_traits__maybe_variadic.test | RUN | 0.199223 | 0.568896 | 0.614990 | 0.001262 | 0.001213 | 0.001337 |
| tuple_traits__no_variadic.test | RUN | 0.227100 | 0.571882 | 0.647134 | 0.001211 | 0.001488 | 0.001450 |
| transform_view.test | RUN | 0.306832 | 0.978394 | 1.058519 | 0.001451 | 0.001413 | 0.001419 |
| identity_view.test | RUN | 0.285727 | 0.900706 | 1.019469 | 0.001137 | 0.001352 | 0.001258 |
| vector_comparison.test | RUN | 0.180309 | 0.482105 | 0.572546 | 0.001263 | 0.001300 | 0.001303 |
| vector_construction.test | RUN | 0.182446 | 0.446281 | 0.595094 | 0.001169 | 0.001452 | 0.001428 |
| vector_conversion.test | RUN | 0.526838 | 2.055968 | 2.565769 | 0.001256 | 0.001468 | 0.001272 |
| vector_copy.test | RUN | 0.277616 | 0.874295 | 1.025557 | 0.001160 | 0.001004 | 0.001330 |
| vector_iterator.test | RUN | 0.172113 | 0.480868 | 0.522798 | 0.001114 | 0.001394 | 0.001193 |
| vector_make.test | RUN | 0.186579 | 0.487893 | 0.563609 | 0.001394 | 0.001497 | 0.001333 |
| vector_misc.test | RUN | 0.240285 | 0.605094 | 0.706713 | 0.001044 | 0.001356 | 0.001266 |
| vector_move.test | RUN | 0.182202 | 0.494013 | 0.581276 | 0.001171 | 0.001396 | 0.001468 |
| vector_mutate.test | RUN | 0.164461 | 0.401302 | 0.473137 | 0.001104 | 0.001329 | 0.001179 |
| vector_n.test | RUN | 0.207216 | 0.506560 | 0.659825 | 0.001238 | 0.001581 | 0.001306 |
| vector_nest.test | RUN | 0.751198 | 3.449455 | 3.817862 | 0.001219 | 0.001394 | 0.001463 |
| vector_hash.test | RUN | 0.242262 | 0.916630 | 0.755238 | 0.001202 | 0.001401 | 0.001387 |
| vector_tie.test | RUN | 0.174697 | 0.445572 | 0.533653 | 0.001287 | 0.001467 | 0.001242 |
| vector_traits__maybe_variadic.test | RUN | 0.190995 | 0.508718 | 0.547793 | 0.001168 | 0.001481 | 0.001398 |
| vector_traits__no_variadic.test | RUN | 0.200848 | 0.560179 | 0.591408 | 0.001275 | 0.001422 | 0.001200 |
| vector_value_at.test | RUN | 0.168515 | 0.410297 | 0.499187 | 0.001176 | 0.001483 | 0.001201 |
| zip_view.test | RUN | 0.340642 | 1.008497 | 1.313766 | 0.001605 | 0.001483 | 0.001227 |
| zip_view2.test | RUN | 0.279499 | 0.789112 | 0.967183 | 0.001240 | 0.001547 | 0.001142 |
| zip_view_ignore.test | RUN | 0.267641 | 0.707624 | 0.865583 | 0.001215 | 0.001163 | 0.001171 |
| repetitive_view.test | RUN | 0.464094 | 1.315079 | 1.692189 | 0.001255 | 0.001336 | 0.001095 |
| deduce_sequence.test | RUN | 0.217765 | 0.552602 | 0.651527 | 0.001228 | 0.001542 | 0.001475 |
| adapt_adt_named.test | RUN | 0.261363 | 0.775016 | 0.894646 | 0.001166 | 0.001456 | 0.001323 |
| adapt_adt_named_empty.test | RUN | 0.237247 | 0.624139 | 0.711796 | 0.001298 | 0.001595 | 0.001451 |
| adapt_adt.test | RUN | 0.294939 | 1.033494 | 1.033422 | 0.001464 | 0.001640 | 0.001408 |
| adapt_adt_empty.test | RUN | 0.226067 | 0.612999 | 0.701556 | 0.001239 | 0.001464 | 0.001416 |
| adapt_assoc_adt_named.test | RUN | 0.295405 | 0.808285 | 0.913485 | 0.001229 | 0.001459 | 0.001407 |
| adapt_assoc_adt_named_empty.test | RUN | 0.225420 | 0.635035 | 0.713547 | 0.001322 | 0.001388 | 0.001357 |
| adapt_assoc_adt.test | RUN | 0.299174 | 0.847079 | 0.961300 | 0.001363 | 0.001509 | 0.001416 |
| adapt_assoc_adt_empty.test | RUN | 0.226683 | 0.612907 | 0.703595 | 0.001367 | 0.001593 | 0.001290 |
| adapt_assoc_struct_named.test | RUN | 0.282194 | 0.797845 | 0.905218 | 0.001257 | 0.001412 | 0.001289 |
| adapt_assoc_struct_named_empty.test | RUN | 0.227685 | 0.621767 | 0.703914 | 0.001129 | 0.001392 | 0.001276 |
| adapt_assoc_struct.test | RUN | 0.259784 | 0.748425 | 0.850778 | 0.001161 | 0.001413 | 0.001176 |
| adapt_assoc_struct_empty.test | RUN | 0.220651 | 0.612162 | 0.709308 | 0.001165 | 0.001482 | 0.001246 |
| adapt_assoc_tpl_adt.test | RUN | 0.304414 | 0.865884 | 1.002529 | 0.001206 | 0.001416 | 0.001458 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.222525 | 0.623766 | 0.715582 | 0.001162 | 0.001444 | 0.001515 |
| adapt_assoc_tpl_struct.test | RUN | 0.251770 | 0.733356 | 0.835240 | 0.001207 | 0.001421 | 0.001457 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.225620 | 0.621918 | 0.702145 | 0.001300 | 0.001310 | 0.001258 |
| adapt_struct_named.test | RUN | 0.257903 | 0.766458 | 0.845005 | 0.001190 | 0.001428 | 0.001318 |
| adapt_struct_named_empty.test | RUN | 0.224283 | 0.616961 | 0.695295 | 0.001182 | 0.001436 | 0.001426 |
| adapt_struct.test | RUN | 0.282141 | 0.858989 | 0.944744 | 0.001356 | 0.001558 | 0.001324 |
| adapt_struct_empty.test | RUN | 0.224999 | 0.613183 | 0.707550 | 0.001442 | 0.001409 | 0.001279 |
| adapt_tpl_adt.test | RUN | 0.297948 | 1.003982 | 1.004750 | 0.001261 | 0.001453 | 0.001493 |
| adapt_tpl_adt_empty.test | RUN | 0.232253 | 0.616433 | 0.694392 | 0.001165 | 0.001378 | 0.001463 |
| adapt_tpl_struct.test | RUN | 0.243948 | 0.682084 | 0.785715 | 0.001214 | 0.001368 | 0.001174 |
| adapt_tpl_struct_empty.test | RUN | 0.224916 | 0.625541 | 0.699774 | 0.001208 | 0.001413 | 0.001215 |
| adt_attribute_proxy.test | RUN | 0.251376 | 0.603266 | 0.737044 | 0.001268 | 0.001532 | 0.001262 |
| define_struct.test | RUN | 0.314436 | 0.866873 | 1.005022 | 0.001128 | 0.001296 | 0.001332 |
| define_struct_empty.test | RUN | 0.266109 | 0.687806 | 0.818602 | 0.001228 | 0.001329 | 0.001224 |
| define_struct_move.test | RUN | 0.173823 | 0.396435 | 0.470533 | 0.001203 | 0.001515 | 0.001153 |
| define_struct_inline.test | RUN | 0.331983 | 1.040144 | 1.114175 | 0.001319 | 0.001360 | 0.001335 |
| define_struct_inline_empty.test | RUN | 0.267365 | 0.706343 | 0.815950 | 0.001309 | 0.001523 | 0.001321 |
| define_struct_inline_move.test | RUN | 0.168988 | 0.385366 | 0.492182 | 0.001243 | 0.001365 | 0.001385 |
| define_assoc_struct.test | RUN | 0.300295 | 0.811199 | 0.947622 | 0.001338 | 0.001510 | 0.001274 |
| define_assoc_struct_empty.test | RUN | 0.271273 | 0.705803 | 0.806932 | 0.001189 | 0.001598 | 0.001476 |
| define_assoc_struct_move.test | RUN | 0.168472 | 0.387475 | 0.487218 | 0.001367 | 0.001420 | 0.001180 |
| define_tpl_struct.test | RUN | 0.301874 | 0.815081 | 0.935499 | 0.001276 | 0.001482 | 0.001341 |
| define_tpl_struct_empty.test | RUN | 0.266214 | 0.697200 | 0.817712 | 0.001220 | 0.001459 | 0.001320 |
| define_tpl_struct_move.test | RUN | 0.174520 | 0.398075 | 0.478298 | 0.001146 | 0.001441 | 0.001103 |
| define_tpl_struct_inline.test | RUN | 0.309127 | 0.975583 | 1.031172 | 0.001137 | 0.001337 | 0.001320 |
| define_tpl_struct_inline_empty.test | RUN | 0.269653 | 0.694101 | 0.810537 | 0.001322 | 0.001599 | 0.001422 |
| define_tpl_struct_inline_move.test | RUN | 0.173414 | 0.401474 | 0.484221 | 0.001115 | 0.001432 | 0.001416 |
| define_assoc_tpl_struct.test | RUN | 0.298904 | 0.822246 | 0.964059 | 0.001342 | 0.001536 | 0.000959 |
| define_assoc_tpl_struct_empty.test | RUN | 0.273386 | 0.701863 | 0.813356 | 0.001122 | 0.001307 | 0.001382 |
| define_assoc_tpl_struct_move.test | RUN | 0.168429 | 0.399996 | 0.483077 | 0.001304 | 0.001237 | 0.001435 |
| std_tuple.test | RUN | 0.176679 | 0.452698 | 0.545192 | 0.001127 | 0.001280 | 0.001276 |
| std_tuple_iterator.test | RUN | 0.179039 | 0.468595 | 0.545170 | 0.001247 | 0.001239 | 0.001224 |
| ref_vector.test | RUN | 0.199377 | 0.477895 | 0.580140 | 0.001437 | 0.001519 | 0.001288 |
| flatten_view.test | RUN | 0.211942 | 0.602679 | 0.697679 | 0.001272 | 0.001329 | 0.001456 |
| github-159.test | COMPILE | 0.099811 | 0.211163 | 0.258607 | — | — | — |
| github-176.test | RUN | 0.197560 | 0.522063 | 0.577254 | 0.001290 | 0.001390 | 0.001297 |
| size.test | COMPILE | 0.166737 | 0.367485 | 0.464959 | — | — | — |
| fused.test | RUN | 0.239511 | 0.551006 | 0.678392 | 0.001219 | 0.001246 | 0.001485 |
| fused_function_object.test | RUN | 0.176154 | 0.430662 | 0.514889 | 0.001433 | 0.001271 | 0.001264 |
| fused_procedure.test | RUN | 0.226948 | 0.529069 | 0.639548 | 0.001231 | 0.001465 | 0.001252 |
| unfused.test | RUN | 0.184078 | 0.439443 | 0.542092 | 0.001217 | 0.001318 | 0.001228 |
| unfused_typed.test | RUN | 0.182785 | 0.469525 | 0.553279 | 0.001526 | 0.001484 | 0.001350 |
| make_fused.test | RUN | 0.237159 | 0.564341 | 0.676365 | 0.000946 | 0.001178 | 0.001356 |
| make_fused_function_object.test | RUN | 0.174950 | 0.413783 | 0.514889 | 0.001233 | 0.001304 | 0.001186 |
| make_fused_procedure.test | RUN | 0.232623 | 0.537762 | 0.653288 | 0.001290 | 0.001330 | 0.001313 |
| make_unfused.test | RUN | 0.163401 | 0.429107 | 0.528527 | 0.001385 | 0.001342 | 0.001272 |
| invoke.test | RUN | 0.463649 | 1.572370 | 1.833153 | 0.001200 | 0.001152 | 0.001413 |
| invoke_function_object.test | RUN | 0.218372 | 0.555462 | 0.672195 | 0.001388 | 0.001498 | 0.001384 |
| invoke_procedure.test | RUN | 0.376964 | 1.171422 | 1.370278 | 0.001102 | 0.001314 | 0.001435 |
| swap.test | RUN | 0.272653 | 0.706434 | 0.838889 | 0.001120 | 0.001374 | 0.001277 |
| is_sequence.test | COMPILE | 0.045885 | 0.099401 | 0.104997 | — | — | — |
| is_view.test | COMPILE | 0.044848 | 0.098943 | 0.105870 | — | — | — |
| pair_deque.test | COMPILE | 0.097987 | 0.224929 | 0.258038 | — | — | — |
| pair_list.test | COMPILE | 0.096835 | 0.215878 | 0.257814 | — | — | — |
| pair_map.test | COMPILE | 0.100298 | 0.226727 | 0.267120 | — | — | — |
| pair_set.test | COMPILE | 0.102814 | 0.227293 | 0.261697 | — | — | — |
| pair_vector.test | COMPILE | 0.100335 | 0.218204 | 0.257891 | — | — | — |
| pair_nest.test | COMPILE | 0.039606 | 0.089763 | 0.109042 | — | — | — |
| index_sequence.test | COMPILE | 0.033893 | 0.063272 | 0.070706 | — | — | — |
| and.test | COMPILE | 0.026212 | 0.047917 | 0.052928 | — | — | — |
| tag_of.test | COMPILE | 0.045262 | 0.091473 | 0.105542 | — | — | — |
| unused.test | COMPILE | 0.022704 | 0.061249 | 0.060881 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.040785 | 0.095680 | 0.102677 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.031919 | 0.086505 | 0.089823 | — | — | — |
| quick.test | RUN | 0.138634 | 0.318927 | 0.329647 | 0.000378 | 0.000960 | 0.000966 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.006× | 0.996×, 1.016× | 1.004× |
| clang | 0.999× | 1.010×, 0.987× | 1.007× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000859s | 0.000836s | 0.000834s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000858s | 0.000826s | 0.000850s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000856s | 0.000863s | 0.000883s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000867s | 0.000811s | 0.000889s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000858s | 0.000857s | 0.000870s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000844s | 0.000842s | 0.000854s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000854s | 0.000849s | 0.000851s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000872s | 0.000870s | 0.000857s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000855s | 0.000863s | 0.000817s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000841s | 0.000857s | 0.000848s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000842s | 0.000831s | 0.000861s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000828s | 0.000838s | 0.000850s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000838s | 0.000847s | 0.000861s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000845s | 0.000858s | 0.000868s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000870s | 0.000869s | 0.000867s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000842s | 0.000867s | 0.000815s | byte equality observed |
| adapt_struct.test | 10 | 0.000847s | 0.000872s | 0.000838s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000853s | 0.000857s | 0.000839s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000848s | 0.000849s | 0.000836s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000830s | 0.000868s | 0.000838s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000849s | 0.000866s | 0.000860s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000856s | 0.000849s | 0.000843s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000860s | 0.000837s | 0.000874s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000864s | 0.000844s | 0.000852s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000842s | 0.000841s | 0.000815s | byte equality observed |
| all.test | 10 | 0.000855s | 0.000854s | 0.000820s | byte equality observed |
| any.test | 10 | 0.000814s | 0.000856s | 0.000840s | byte equality observed |
| array.test | 10 | 0.000836s | 0.000836s | 0.000843s | byte equality observed |
| as_deque.test | 10 | 0.000852s | 0.000824s | 0.000826s | byte equality observed |
| as_list.test | 10 | 0.000884s | 0.000880s | 0.000846s | byte equality observed |
| as_map.test | 10 | 0.000847s | 0.000875s | 0.000862s | byte equality observed |
| as_map_assoc.test | 10 | 0.000862s | 0.000838s | 0.000846s | byte equality observed |
| as_set.test | 10 | 0.000854s | 0.000867s | 0.000860s | byte equality observed |
| as_vector.test | 10 | 0.000872s | 0.000886s | 0.000838s | byte equality observed |
| back_extended_deque.test | 10 | 0.000833s | 0.000801s | 0.000812s | byte equality observed |
| boost_array.test | 10 | 0.000829s | 0.000824s | 0.000809s | byte equality observed |
| boost_tuple.test | 10 | 0.000854s | 0.000839s | 0.000832s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000820s | 0.000843s | 0.000834s | byte equality observed |
| clear.test | 10 | 0.000831s | 0.000873s | 0.000841s | byte equality observed |
| cons.test | 10 | 0.000846s | 0.000845s | 0.000864s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000828s | 0.000834s | 0.000845s | byte equality observed |
| convert_deque.test | 10 | 0.000851s | 0.000801s | 0.000829s | byte equality observed |
| convert_list.test | 10 | 0.000822s | 0.000843s | 0.000836s | byte equality observed |
| convert_std_pair.test | 10 | 0.000821s | 0.000855s | 0.000830s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000844s | 0.000836s | 0.000843s | byte equality observed |
| convert_vector.test | 10 | 0.000838s | 0.000860s | 0.000828s | byte equality observed |
| copy.test | 10 | 0.000819s | 0.000817s | 0.000818s | byte equality observed |
| count.test | 10 | 0.000847s | 0.000827s | 0.000834s | byte equality observed |
| count_if.test | 10 | 0.000824s | 0.000847s | 0.000812s | byte equality observed |
| deduce_sequence.test | 10 | 0.000831s | 0.000822s | 0.000817s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000847s | 0.000860s | 0.000836s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000851s | 0.000824s | 0.000831s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000856s | 0.000814s | 0.000819s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000871s | 0.000852s | 0.000836s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000819s | 0.000880s | 0.000838s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000847s | 0.000835s | 0.000848s | byte equality observed |
| define_struct.test | 10 | 0.000823s | 0.000839s | 0.000853s | byte equality observed |
| define_struct_empty.test | 10 | 0.000860s | 0.000842s | 0.000829s | byte equality observed |
| define_struct_inline.test | 10 | 0.000838s | 0.000831s | 0.000850s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000829s | 0.000868s | 0.000811s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000824s | 0.000831s | 0.000817s | byte equality observed |
| define_struct_move.test | 10 | 0.000808s | 0.000841s | 0.000828s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000836s | 0.000869s | 0.000842s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000838s | 0.000875s | 0.000847s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000819s | 0.000859s | 0.000856s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000840s | 0.000850s | 0.000859s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000809s | 0.000813s | 0.000819s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000826s | 0.000819s | 0.000828s | byte equality observed |
| deque_comparison.test | 10 | 0.000831s | 0.000822s | 0.000861s | byte equality observed |
| deque_construction.test | 10 | 0.000840s | 0.000828s | 0.000842s | byte equality observed |
| deque_copy.test | 10 | 0.000824s | 0.000832s | 0.000829s | byte equality observed |
| deque_hash.test | 10 | 0.000854s | 0.000818s | 0.000813s | byte equality observed |
| deque_iterator.test | 10 | 0.000816s | 0.000805s | 0.000832s | byte equality observed |
| deque_make.test | 10 | 0.000826s | 0.000822s | 0.000815s | byte equality observed |
| deque_misc.test | 10 | 0.000811s | 0.000821s | 0.000831s | byte equality observed |
| deque_move.test | 10 | 0.000839s | 0.000842s | 0.000842s | byte equality observed |
| deque_mutate.test | 10 | 0.000829s | 0.000864s | 0.000834s | byte equality observed |
| deque_nest.test | 10 | 0.000814s | 0.000821s | 0.000820s | byte equality observed |
| deque_tie.test | 10 | 0.000823s | 0.000807s | 0.000832s | byte equality observed |
| deque_value_at.test | 10 | 0.000843s | 0.000815s | 0.000849s | byte equality observed |
| erase.test | 10 | 0.000867s | 0.000843s | 0.000814s | byte equality observed |
| erase_key.test | 10 | 0.000878s | 0.000867s | 0.000869s | byte equality observed |
| filter.test | 10 | 0.000855s | 0.000870s | 0.000813s | byte equality observed |
| filter_if.test | 10 | 0.000865s | 0.000860s | 0.000856s | byte equality observed |
| filter_view.test | 10 | 0.000844s | 0.000850s | 0.000874s | byte equality observed |
| find.test | 10 | 0.000861s | 0.000825s | 0.000870s | byte equality observed |
| find_if.test | 10 | 0.000863s | 0.000882s | 0.000843s | byte equality observed |
| flatten.test | 10 | 0.000835s | 0.000829s | 0.000838s | byte equality observed |
| flatten_view.test | 10 | 0.000843s | 0.000835s | 0.000837s | byte equality observed |
| fold.test | 10 | 0.000839s | 0.000855s | 0.000837s | byte equality observed |
| for_each.test | 10 | 0.000856s | 0.000850s | 0.000854s | byte equality observed |
| front_extended_deque.test | 10 | 0.000817s | 0.000826s | 0.000798s | byte equality observed |
| fused.test | 10 | 0.000821s | 0.000815s | 0.000819s | byte equality observed |
| fused_function_object.test | 10 | 0.000823s | 0.000815s | 0.000860s | byte equality observed |
| fused_procedure.test | 10 | 0.000838s | 0.000809s | 0.000833s | byte equality observed |
| github-176.test | 10 | 0.000830s | 0.000842s | 0.000814s | byte equality observed |
| hash.test | 10 | 0.000825s | 0.000844s | 0.000823s | byte equality observed |
| identity_view.test | 10 | 0.000863s | 0.000878s | 0.000844s | byte equality observed |
| insert.test | 10 | 0.000872s | 0.000876s | 0.000843s | byte equality observed |
| insert_range.test | 10 | 0.000865s | 0.000892s | 0.000851s | byte equality observed |
| invoke.test | 10 | 0.000824s | 0.000850s | 0.000858s | byte equality observed |
| invoke_function_object.test | 10 | 0.000832s | 0.000836s | 0.000832s | byte equality observed |
| invoke_procedure.test | 10 | 0.000799s | 0.000832s | 0.000820s | byte equality observed |
| io.test | 10 | 0.000929s | 0.000924s | 0.000936s | byte equality observed |
| iter_fold.test | 10 | 0.000826s | 0.000821s | 0.000819s | byte equality observed |
| iterator_range.test | 10 | 0.000841s | 0.000826s | 0.000849s | byte equality observed |
| join.test | 10 | 0.000825s | 0.000821s | 0.000804s | byte equality observed |
| joint_view.test | 10 | 0.000845s | 0.000859s | 0.000848s | byte equality observed |
| list_comparison.test | 10 | 0.000830s | 0.000824s | 0.000828s | byte equality observed |
| list_construction.test | 10 | 0.000823s | 0.000806s | 0.000839s | byte equality observed |
| list_copy.test | 10 | 0.000833s | 0.000833s | 0.000839s | byte equality observed |
| list_hash.test | 10 | 0.000845s | 0.000844s | 0.000828s | byte equality observed |
| list_iterator.test | 10 | 0.000828s | 0.000849s | 0.000808s | byte equality observed |
| list_make.test | 10 | 0.000830s | 0.000834s | 0.000817s | byte equality observed |
| list_misc.test | 10 | 0.000838s | 0.000828s | 0.000828s | byte equality observed |
| list_mutate.test | 10 | 0.000822s | 0.000833s | 0.000813s | byte equality observed |
| list_nest.test | 10 | 0.000823s | 0.000809s | 0.000821s | byte equality observed |
| list_tie.test | 10 | 0.000836s | 0.000828s | 0.000851s | byte equality observed |
| list_value_at.test | 10 | 0.000811s | 0.000829s | 0.000821s | byte equality observed |
| make_fused.test | 10 | 0.000822s | 0.000832s | 0.000818s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000832s | 0.000837s | 0.000836s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000831s | 0.000845s | 0.000818s | byte equality observed |
| make_list.test | 10 | 0.000820s | 0.000858s | 0.000832s | byte equality observed |
| make_unfused.test | 10 | 0.000822s | 0.000824s | 0.000846s | byte equality observed |
| make_vector.test | 10 | 0.000849s | 0.000840s | 0.000842s | byte equality observed |
| map.test | 10 | 0.000853s | 0.000860s | 0.000835s | byte equality observed |
| map_comparison.test | 10 | 0.000829s | 0.000842s | 0.000840s | byte equality observed |
| map_construction.test | 10 | 0.000831s | 0.000837s | 0.000830s | byte equality observed |
| map_copy.test | 10 | 0.000811s | 0.000876s | 0.000811s | byte equality observed |
| map_misc.test | 10 | 0.000837s | 0.000836s | 0.000823s | byte equality observed |
| map_move.test | 10 | 0.000834s | 0.000812s | 0.000879s | byte equality observed |
| map_mutate.test | 10 | 0.000839s | 0.000799s | 0.000800s | byte equality observed |
| map_tie.test | 10 | 0.000825s | 0.000824s | 0.000823s | byte equality observed |
| move.test | 10 | 0.000845s | 0.000841s | 0.000813s | byte equality observed |
| nil.test | 10 | 0.000827s | 0.000840s | 0.000838s | byte equality observed |
| none.test | 10 | 0.000806s | 0.000836s | 0.000844s | byte equality observed |
| nview.test | 10 | 0.000845s | 0.000819s | 0.000834s | byte equality observed |
| pop_back.test | 10 | 0.000891s | 0.000862s | 0.000868s | byte equality observed |
| pop_front.test | 10 | 0.000875s | 0.000848s | 0.000883s | byte equality observed |
| push_back.test | 10 | 0.000868s | 0.000860s | 0.000862s | byte equality observed |
| push_front.test | 10 | 0.000852s | 0.000879s | 0.000845s | byte equality observed |
| quick.test | 10 | 0.000374s | 0.000778s | 0.000807s | byte equality observed |
| ref_vector.test | 10 | 0.000834s | 0.000819s | 0.000836s | byte equality observed |
| remove.test | 10 | 0.000871s | 0.000857s | 0.000864s | byte equality observed |
| remove_if.test | 10 | 0.000864s | 0.000873s | 0.000837s | byte equality observed |
| repetitive_view.test | 10 | 0.000856s | 0.000822s | 0.000844s | byte equality observed |
| replace.test | 10 | 0.000844s | 0.000834s | 0.000830s | byte equality observed |
| replace_if.test | 10 | 0.000856s | 0.000871s | 0.000858s | byte equality observed |
| reverse.test | 10 | 0.000847s | 0.000858s | 0.000851s | byte equality observed |
| reverse_fold.test | 10 | 0.000845s | 0.000862s | 0.000822s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000855s | 0.000841s | 0.000815s | byte equality observed |
| reverse_view.test | 10 | 0.000850s | 0.000843s | 0.000841s | byte equality observed |
| segmented_find.test | 10 | 0.000838s | 0.000851s | 0.000845s | byte equality observed |
| segmented_find_if.test | 10 | 0.000830s | 0.000837s | 0.000826s | byte equality observed |
| segmented_fold.test | 10 | 0.000850s | 0.000881s | 0.000829s | byte equality observed |
| segmented_for_each.test | 10 | 0.000851s | 0.000856s | 0.000860s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000858s | 0.000869s | 0.000885s | byte equality observed |
| set.test | 10 | 0.000853s | 0.000871s | 0.000834s | byte equality observed |
| single_view.test | 10 | 0.000838s | 0.000849s | 0.000845s | byte equality observed |
| std_array.test | 10 | 0.000813s | 0.000824s | 0.000838s | byte equality observed |
| std_pair.test | 10 | 0.000831s | 0.000855s | 0.000850s | byte equality observed |
| std_tuple.test | 10 | 0.000836s | 0.000868s | 0.000795s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000822s | 0.000843s | 0.000819s | byte equality observed |
| swap.test | 10 | 0.000852s | 0.000826s | 0.000789s | byte equality observed |
| transform.test | 10 | 0.000859s | 0.000833s | 0.000828s | byte equality observed |
| transform_view.test | 10 | 0.000863s | 0.000874s | 0.000868s | byte equality observed |
| tuple_comparison.test | 10 | 0.000843s | 0.000840s | 0.000807s | byte equality observed |
| tuple_construction.test | 10 | 0.000820s | 0.000845s | 0.000826s | byte equality observed |
| tuple_conversion.test | 10 | 0.000838s | 0.000856s | 0.000854s | byte equality observed |
| tuple_copy.test | 10 | 0.000832s | 0.000857s | 0.000824s | byte equality observed |
| tuple_element.test | 10 | 0.000824s | 0.000825s | 0.000815s | byte equality observed |
| tuple_hash.test | 10 | 0.000838s | 0.000834s | 0.000825s | byte equality observed |
| tuple_make.test | 10 | 0.000836s | 0.000844s | 0.000840s | byte equality observed |
| tuple_misc.test | 10 | 0.000853s | 0.000811s | 0.000833s | byte equality observed |
| tuple_mutate.test | 10 | 0.000836s | 0.000831s | 0.000839s | byte equality observed |
| tuple_nest.test | 10 | 0.000840s | 0.000806s | 0.000837s | byte equality observed |
| tuple_tie.test | 10 | 0.000855s | 0.000816s | 0.000837s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000853s | 0.000822s | 0.000825s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000829s | 0.000822s | 0.000830s | byte equality observed |
| unfused.test | 10 | 0.000822s | 0.000839s | 0.000798s | byte equality observed |
| unfused_typed.test | 10 | 0.000815s | 0.000802s | 0.000825s | byte equality observed |
| vector_comparison.test | 10 | 0.000821s | 0.000851s | 0.000805s | byte equality observed |
| vector_construction.test | 10 | 0.000805s | 0.000850s | 0.000843s | byte equality observed |
| vector_conversion.test | 10 | 0.000820s | 0.000852s | 0.000812s | byte equality observed |
| vector_copy.test | 10 | 0.000834s | 0.000842s | 0.000827s | byte equality observed |
| vector_hash.test | 10 | 0.000832s | 0.000843s | 0.000817s | byte equality observed |
| vector_iterator.test | 10 | 0.000839s | 0.000845s | 0.000847s | byte equality observed |
| vector_make.test | 10 | 0.000839s | 0.000865s | 0.000836s | byte equality observed |
| vector_misc.test | 10 | 0.000826s | 0.000816s | 0.000839s | byte equality observed |
| vector_move.test | 10 | 0.000845s | 0.000860s | 0.000880s | byte equality observed |
| vector_mutate.test | 10 | 0.000827s | 0.000844s | 0.000856s | byte equality observed |
| vector_n.test | 10 | 0.000821s | 0.000845s | 0.000854s | byte equality observed |
| vector_nest.test | 10 | 0.000837s | 0.000848s | 0.000814s | byte equality observed |
| vector_tie.test | 10 | 0.000834s | 0.000819s | 0.000821s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000828s | 0.000839s | 0.000825s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000840s | 0.000850s | 0.000826s | byte equality observed |
| vector_value_at.test | 10 | 0.000830s | 0.000817s | 0.000823s | byte equality observed |
| zip.test | 10 | 0.000841s | 0.000864s | 0.000820s | byte equality observed |
| zip2.test | 10 | 0.000825s | 0.000856s | 0.000855s | byte equality observed |
| zip_ignore.test | 10 | 0.000832s | 0.000860s | 0.000829s | byte equality observed |
| zip_view.test | 10 | 0.000843s | 0.000874s | 0.000860s | byte equality observed |
| zip_view2.test | 10 | 0.000822s | 0.000823s | 0.000847s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000815s | 0.000806s | 0.000836s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
