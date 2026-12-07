# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.285457 | 0.645123 | 0.802033 | 0.001122 | 0.001293 | 0.001143 |
| any.test | RUN | 0.273828 | 0.606776 | 0.759717 | 0.001219 | 0.001314 | 0.001317 |
| clear.test | RUN | 0.200949 | 0.575967 | 0.636587 | 0.001215 | 0.001208 | 0.001170 |
| copy.test | RUN | 0.170212 | 0.423353 | 0.506513 | 0.001290 | 0.001473 | 0.001181 |
| count.test | RUN | 0.193141 | 0.463461 | 0.574919 | 0.001274 | 0.001325 | 0.001419 |
| count_if.test | RUN | 0.180254 | 0.429429 | 0.516886 | 0.001219 | 0.001504 | 0.001105 |
| erase.test | RUN | 0.259165 | 0.778901 | 0.860585 | 0.001281 | 0.001311 | 0.001152 |
| erase_key.test | RUN | 0.250415 | 0.758799 | 0.806501 | 0.001114 | 0.001334 | 0.001199 |
| filter.test | RUN | 0.225404 | 0.645407 | 0.734392 | 0.001511 | 0.001346 | 0.001135 |
| filter_if.test | RUN | 0.252158 | 0.766020 | 0.851283 | 0.001248 | 0.001331 | 0.001210 |
| find.test | RUN | 0.213129 | 0.516004 | 0.639244 | 0.001279 | 0.001290 | 0.001188 |
| find_if.test | RUN | 0.201516 | 0.473183 | 0.587762 | 0.001071 | 0.001330 | 0.001162 |
| fold.test | RUN | 0.227281 | 0.591451 | 0.726208 | 0.001334 | 0.001474 | 0.001305 |
| for_each.test | RUN | 0.204184 | 0.533547 | 0.630183 | 0.001261 | 0.001544 | 0.001165 |
| insert.test | RUN | 0.299030 | 0.950260 | 1.042157 | 0.001297 | 0.001325 | 0.001293 |
| insert_range.test | RUN | 0.298273 | 0.962163 | 1.047568 | 0.001172 | 0.001326 | 0.000927 |
| iter_fold.test | RUN | 0.348849 | 0.893312 | 1.243761 | 0.001417 | 0.001558 | 0.001341 |
| move.test | RUN | 0.171518 | 0.430992 | 0.533900 | 0.001303 | 0.001360 | 0.001210 |
| none.test | RUN | 0.275985 | 0.606066 | 0.789700 | 0.001229 | 0.001440 | 0.001193 |
| pop_back.test | RUN | 0.271003 | 0.835397 | 0.917465 | 0.001331 | 0.001406 | 0.001153 |
| pop_front.test | RUN | 0.234957 | 0.681103 | 0.759599 | 0.001432 | 0.001242 | 0.001226 |
| push_back.test | RUN | 0.301465 | 0.967845 | 1.017691 | 0.001324 | 0.001473 | 0.001343 |
| push_front.test | RUN | 0.260080 | 0.802435 | 0.855135 | 0.001261 | 0.001478 | 0.001212 |
| remove.test | RUN | 0.284878 | 0.901997 | 1.016375 | 0.001202 | 0.001354 | 0.001167 |
| remove_if.test | RUN | 0.261239 | 0.750239 | 0.868248 | 0.001298 | 0.001506 | 0.001379 |
| replace.test | RUN | 0.251488 | 0.735875 | 0.804723 | 0.001368 | 0.001582 | 0.001360 |
| replace_if.test | RUN | 0.246543 | 0.733208 | 0.794884 | 0.001260 | 0.001368 | 0.001217 |
| reverse_fold.test | RUN | 0.378266 | 1.017233 | 1.338691 | 0.001200 | 0.001374 | 0.001193 |
| reverse_iter_fold.test | RUN | 0.381037 | 1.031920 | 1.407095 | 0.001190 | 0.001239 | 0.001214 |
| reverse.test | RUN | 0.247963 | 0.749113 | 0.810603 | 0.001336 | 0.001348 | 0.001283 |
| segmented_for_each.test | RUN | 0.426904 | 1.421821 | 1.651493 | 0.001148 | 0.001252 | 0.001111 |
| segmented_find.test | RUN | 0.259401 | 0.748867 | 0.899150 | 0.001430 | 0.001301 | 0.001216 |
| segmented_find_if.test | RUN | 0.261814 | 0.750188 | 0.911163 | 0.001132 | 0.001304 | 0.001250 |
| segmented_fold.test | RUN | 0.324913 | 0.972613 | 1.195860 | 0.001243 | 0.001458 | 0.001204 |
| transform.test | RUN | 0.258371 | 0.797161 | 0.882786 | 0.001251 | 0.001455 | 0.001194 |
| join.test | RUN | 0.191380 | 0.473795 | 0.586697 | 0.001420 | 0.001493 | 0.001322 |
| zip.test | RUN | 0.330258 | 0.909890 | 1.116466 | 0.001331 | 0.001570 | 0.001210 |
| zip2.test | RUN | 0.326137 | 0.869460 | 1.096148 | 0.001287 | 0.001498 | 0.001108 |
| zip_ignore.test | RUN | 0.248089 | 0.589747 | 0.731120 | 0.001167 | 0.001417 | 0.001221 |
| flatten.test | RUN | 0.242792 | 0.671240 | 0.754060 | 0.001222 | 0.001364 | 0.000882 |
| ticket-5490.test | COMPILE | 0.123025 | 0.277640 | 0.325554 | — | — | — |
| as_deque.test | RUN | 0.232590 | 0.635009 | 0.791310 | 0.001204 | 0.001278 | 0.001282 |
| as_list.test | RUN | 0.260795 | 0.792244 | 0.847412 | 0.001228 | 0.001390 | 0.001403 |
| as_map.test | RUN | 0.262149 | 0.793570 | 0.863111 | 0.001405 | 0.001526 | 0.001143 |
| as_map_assoc.test | RUN | 0.254890 | 0.723735 | 0.808248 | 0.001285 | 0.001430 | 0.001178 |
| as_set.test | RUN | 0.298775 | 0.908633 | 0.991275 | 0.001597 | 0.001322 | 0.001303 |
| as_vector.test | RUN | 0.266514 | 0.818892 | 0.882428 | 0.001462 | 0.001577 | 0.001244 |
| boost_tuple.test | RUN | 0.264816 | 0.782246 | 0.860198 | 0.001216 | 0.001359 | 0.001131 |
| boost_tuple_iterator.test | RUN | 0.178270 | 0.455025 | 0.525172 | 0.001133 | 0.001293 | 0.001239 |
| cons.test | RUN | 0.333034 | 0.887108 | 1.015747 | 0.001134 | 0.001278 | 0.001251 |
| convert_boost_tuple.test | RUN | 0.207406 | 0.685331 | 0.672358 | 0.001287 | 0.001239 | 0.001395 |
| convert_deque.test | RUN | 0.210488 | 0.668478 | 0.675852 | 0.001225 | 0.001368 | 0.001212 |
| convert_list.test | RUN | 0.211578 | 0.682017 | 0.677648 | 0.001388 | 0.001296 | 0.001206 |
| convert_std_pair.test | RUN | 0.220150 | 0.690095 | 0.704553 | 0.001277 | 0.001556 | 0.001315 |
| convert_std_tuple.test | RUN | 0.210837 | 0.673744 | 0.681134 | 0.001245 | 0.001571 | 0.001202 |
| convert_vector.test | RUN | 0.210754 | 0.673305 | 0.678499 | 0.001288 | 0.001319 | 0.001340 |
| filter_view.test | RUN | 0.245862 | 0.720055 | 0.824141 | 0.001270 | 0.001368 | 0.001369 |
| hash.test | RUN | 0.248907 | 0.644502 | 0.787205 | 0.001234 | 0.001529 | 0.001514 |
| io.test | RUN | 0.270461 | 0.916933 | 0.960362 | 0.001399 | 0.001476 | 0.001798 |
| iterator_range.test | RUN | 0.237756 | 0.680214 | 0.782200 | 0.001267 | 0.001419 | 0.001322 |
| joint_view.test | RUN | 0.328184 | 1.125122 | 1.207837 | 0.001373 | 0.001248 | 0.001318 |
| list_comparison.test | RUN | 0.184406 | 0.477277 | 0.569284 | 0.001304 | 0.001394 | 0.001207 |
| list_construction.test | RUN | 0.179437 | 0.446044 | 0.570775 | 0.001240 | 0.001405 | 0.001095 |
| list_copy.test | RUN | 0.274475 | 0.827303 | 0.952466 | 0.001306 | 0.001090 | 0.001296 |
| list_iterator.test | RUN | 0.180555 | 0.452311 | 0.517337 | 0.001324 | 0.001299 | 0.001176 |
| list_hash.test | RUN | 0.246615 | 0.928583 | 0.763187 | 0.001198 | 0.001537 | 0.001183 |
| list_make.test | RUN | 0.193091 | 0.498896 | 0.590627 | 0.001484 | 0.001501 | 0.001213 |
| list_misc.test | RUN | 0.240832 | 0.577522 | 0.714004 | 0.001149 | 0.001353 | 0.001168 |
| list_mutate.test | RUN | 0.167862 | 0.397759 | 0.474639 | 0.001191 | 0.001474 | 0.001168 |
| list_nest.test | RUN | 0.349093 | 1.153702 | 1.330533 | 0.001195 | 0.001308 | 0.001169 |
| list_tie.test | RUN | 0.179801 | 0.441001 | 0.541621 | 0.001310 | 0.001462 | 0.001223 |
| list_value_at.test | RUN | 0.175973 | 0.429945 | 0.499602 | 0.001283 | 0.001465 | 0.001257 |
| deque_comparison.test | RUN | 0.185400 | 0.469713 | 0.546373 | 0.001132 | 0.001441 | 0.001268 |
| deque_construction.test | RUN | 0.180546 | 0.448607 | 0.574221 | 0.001322 | 0.001402 | 0.001227 |
| deque_copy.test | RUN | 0.261468 | 0.782667 | 0.880188 | 0.001328 | 0.001407 | 0.001286 |
| deque_iterator.test | RUN | 0.185790 | 0.471002 | 0.522994 | 0.001202 | 0.001169 | 0.001200 |
| deque_hash.test | RUN | 0.258303 | 0.901782 | 0.781936 | 0.001172 | 0.001317 | 0.001353 |
| deque_is_constructible.test | COMPILE | 0.100006 | 0.202221 | 0.247601 | — | — | — |
| deque_make.test | RUN | 0.187228 | 0.484134 | 0.569137 | 0.001302 | 0.001474 | 0.001355 |
| deque_misc.test | RUN | 0.238313 | 0.577162 | 0.702257 | 0.001088 | 0.001452 | 0.001164 |
| deque_move.test | RUN | 0.183857 | 0.496565 | 0.551441 | 0.001457 | 0.001248 | 0.001397 |
| deque_mutate.test | RUN | 0.172351 | 0.390669 | 0.490362 | 0.001340 | 0.001337 | 0.001585 |
| deque_nest.test | RUN | 0.525430 | 1.842830 | 2.220704 | 0.001290 | 0.001233 | 0.001263 |
| deque_tie.test | RUN | 0.175761 | 0.418696 | 0.515101 | 0.001342 | 0.001583 | 0.001508 |
| deque_value_at.test | RUN | 0.167381 | 0.412706 | 0.511677 | 0.001181 | 0.001266 | 0.001504 |
| front_extended_deque.test | RUN | 0.245619 | 0.616986 | 0.754764 | 0.001194 | 0.001272 | 0.001566 |
| back_extended_deque.test | RUN | 0.253365 | 0.603009 | 0.778617 | 0.001156 | 0.001265 | 0.001567 |
| make_list.test | RUN | 0.186243 | 0.500969 | 0.601080 | 0.001242 | 0.001420 | 0.001474 |
| make_vector.test | RUN | 0.192052 | 0.497472 | 0.589602 | 0.001197 | 0.001544 | 0.001347 |
| map.test | RUN | 0.256510 | 0.765500 | 0.846443 | 0.001352 | 0.001253 | 0.001130 |
| map_comparison.test | RUN | 0.189955 | 0.488835 | 0.571030 | 0.001307 | 0.001312 | 0.001217 |
| map_construction.test | RUN | 0.180860 | 0.460419 | 0.558239 | 0.001191 | 0.001320 | 0.001120 |
| map_copy.test | RUN | 0.225045 | 0.596047 | 0.679993 | 0.001196 | 0.001410 | 0.001186 |
| map_misc.test | RUN | 0.237784 | 0.591327 | 0.690164 | 0.001297 | 0.001259 | 0.001120 |
| map_move.test | RUN | 0.190836 | 0.512434 | 0.553482 | 0.001470 | 0.001285 | 0.001288 |
| map_mutate.test | RUN | 0.167986 | 0.395012 | 0.485649 | 0.001297 | 0.001392 | 0.001093 |
| map_tie.test | RUN | 0.176505 | 0.404587 | 0.489713 | 0.001297 | 0.001294 | 0.001144 |
| nil.test | RUN | 0.117777 | 0.281578 | 0.337210 | 0.001512 | 0.001369 | 0.001125 |
| nview.test | RUN | 0.230663 | 0.581089 | 0.711675 | 0.001459 | 0.001427 | 0.001203 |
| reverse_view.test | RUN | 0.319448 | 0.983791 | 1.054539 | 0.001321 | 0.001411 | 0.001209 |
| segmented_iterator_range.test | RUN | 0.364799 | 1.179469 | 1.331077 | 0.001353 | 0.001283 | 0.001222 |
| set.test | RUN | 0.235158 | 0.653703 | 0.732173 | 0.001296 | 0.001346 | 0.001251 |
| single_view.test | RUN | 0.215779 | 0.593549 | 0.674604 | 0.001342 | 0.001305 | 0.001091 |
| std_pair.test | RUN | 0.274714 | 0.772424 | 0.870845 | 0.001299 | 0.001353 | 0.001407 |
| boost_array.test | RUN | 0.215523 | 0.522704 | 0.641191 | 0.001352 | 0.001340 | 0.001206 |
| array.test | RUN | 0.217968 | 0.522219 | 0.634885 | 0.001066 | 0.001437 | 0.001368 |
| std_array.test | RUN | 0.222412 | 0.535189 | 0.651255 | 0.001231 | 0.001273 | 0.001308 |
| tuple_comparison.test | RUN | 0.196096 | 0.493306 | 0.595316 | 0.001190 | 0.001559 | 0.001201 |
| tuple_construction.test | RUN | 0.208026 | 0.496837 | 0.605516 | 0.001231 | 0.001304 | 0.001524 |
| tuple_conversion.test | RUN | 0.445726 | 1.558601 | 2.029532 | 0.001290 | 0.001300 | 0.001093 |
| tuple_copy.test | RUN | 0.298026 | 0.906720 | 1.063806 | 0.001167 | 0.001233 | 0.001261 |
| tuple_element.test | RUN | 0.184452 | 0.433873 | 0.557282 | 0.001289 | 0.001366 | 0.001470 |
| tuple_make.test | RUN | 0.207245 | 0.520011 | 0.631104 | 0.001294 | 0.001377 | 0.001320 |
| tuple_misc.test | RUN | 0.254098 | 0.642452 | 0.802286 | 0.001521 | 0.001303 | 0.001318 |
| tuple_mutate.test | RUN | 0.181843 | 0.418331 | 0.522960 | 0.001546 | 0.001160 | 0.001393 |
| tuple_nest.test | RUN | 0.773114 | 3.252168 | 3.677971 | 0.001340 | 0.001292 | 0.001304 |
| tuple_hash.test | RUN | 0.259663 | 0.943679 | 0.796833 | 0.001373 | 0.001442 | 0.001129 |
| tuple_tie.test | RUN | 0.192705 | 0.465070 | 0.558200 | 0.001350 | 0.001388 | 0.001102 |
| tuple_traits__maybe_variadic.test | RUN | 0.202615 | 0.564134 | 0.595840 | 0.001234 | 0.001335 | 0.001213 |
| tuple_traits__no_variadic.test | RUN | 0.231682 | 0.600048 | 0.637380 | 0.001429 | 0.001517 | 0.001311 |
| transform_view.test | RUN | 0.306433 | 0.976674 | 1.047915 | 0.001280 | 0.001361 | 0.001294 |
| identity_view.test | RUN | 0.292862 | 0.890488 | 0.997985 | 0.001356 | 0.001373 | 0.001052 |
| vector_comparison.test | RUN | 0.186290 | 0.471516 | 0.565282 | 0.001160 | 0.001465 | 0.001246 |
| vector_construction.test | RUN | 0.182556 | 0.437078 | 0.590175 | 0.001194 | 0.001327 | 0.001253 |
| vector_conversion.test | RUN | 0.543343 | 2.065816 | 2.544958 | 0.001446 | 0.001366 | 0.001401 |
| vector_copy.test | RUN | 0.283409 | 0.878810 | 1.018891 | 0.001352 | 0.001416 | 0.001475 |
| vector_iterator.test | RUN | 0.179208 | 0.472545 | 0.530020 | 0.001320 | 0.001179 | 0.001308 |
| vector_make.test | RUN | 0.193557 | 0.492775 | 0.578476 | 0.001120 | 0.001508 | 0.001583 |
| vector_misc.test | RUN | 0.239575 | 0.605445 | 0.718748 | 0.001331 | 0.001361 | 0.001337 |
| vector_move.test | RUN | 0.183635 | 0.501839 | 0.581935 | 0.001541 | 0.001532 | 0.001287 |
| vector_mutate.test | RUN | 0.174285 | 0.405249 | 0.492235 | 0.001315 | 0.001362 | 0.001364 |
| vector_n.test | RUN | 0.211947 | 0.515628 | 0.661542 | 0.001398 | 0.001258 | 0.001620 |
| vector_nest.test | RUN | 0.780387 | 3.358513 | 3.772102 | 0.001219 | 0.001364 | 0.001147 |
| vector_hash.test | RUN | 0.251290 | 0.915039 | 0.770060 | 0.001214 | 0.001182 | 0.001366 |
| vector_tie.test | RUN | 0.178110 | 0.436657 | 0.546631 | 0.001434 | 0.001340 | 0.000866 |
| vector_traits__maybe_variadic.test | RUN | 0.192204 | 0.518931 | 0.556792 | 0.001304 | 0.001290 | 0.001063 |
| vector_traits__no_variadic.test | RUN | 0.205475 | 0.550797 | 0.573760 | 0.001371 | 0.001312 | 0.001047 |
| vector_value_at.test | RUN | 0.170242 | 0.393719 | 0.495439 | 0.001230 | 0.001373 | 0.001268 |
| zip_view.test | RUN | 0.351666 | 0.991158 | 1.297631 | 0.001420 | 0.001188 | 0.001214 |
| zip_view2.test | RUN | 0.285413 | 0.782927 | 0.967394 | 0.001230 | 0.001306 | 0.001230 |
| zip_view_ignore.test | RUN | 0.274814 | 0.701059 | 0.859859 | 0.001307 | 0.001185 | 0.001290 |
| repetitive_view.test | RUN | 0.462893 | 1.304015 | 1.661142 | 0.001228 | 0.001464 | 0.001368 |
| deduce_sequence.test | RUN | 0.217986 | 0.549402 | 0.667291 | 0.001304 | 0.001372 | 0.001359 |
| adapt_adt_named.test | RUN | 0.268419 | 0.796296 | 0.893484 | 0.001248 | 0.001435 | 0.001157 |
| adapt_adt_named_empty.test | RUN | 0.237768 | 0.623811 | 0.711797 | 0.001257 | 0.001302 | 0.001123 |
| adapt_adt.test | RUN | 0.302551 | 1.040807 | 1.013727 | 0.001281 | 0.001347 | 0.001406 |
| adapt_adt_empty.test | RUN | 0.227669 | 0.620612 | 0.689429 | 0.001472 | 0.001428 | 0.001304 |
| adapt_assoc_adt_named.test | RUN | 0.298635 | 0.800550 | 0.909886 | 0.001254 | 0.001498 | 0.000913 |
| adapt_assoc_adt_named_empty.test | RUN | 0.232495 | 0.628431 | 0.700056 | 0.001194 | 0.001329 | 0.001197 |
| adapt_assoc_adt.test | RUN | 0.305423 | 0.823121 | 0.958020 | 0.001302 | 0.001384 | 0.001203 |
| adapt_assoc_adt_empty.test | RUN | 0.228800 | 0.617500 | 0.705436 | 0.001317 | 0.001262 | 0.001246 |
| adapt_assoc_struct_named.test | RUN | 0.291346 | 0.795668 | 0.890833 | 0.001137 | 0.001480 | 0.001127 |
| adapt_assoc_struct_named_empty.test | RUN | 0.232701 | 0.625069 | 0.685722 | 0.001313 | 0.001335 | 0.001249 |
| adapt_assoc_struct.test | RUN | 0.261085 | 0.754305 | 0.835120 | 0.001132 | 0.001443 | 0.001185 |
| adapt_assoc_struct_empty.test | RUN | 0.225518 | 0.614033 | 0.695546 | 0.001284 | 0.001434 | 0.001047 |
| adapt_assoc_tpl_adt.test | RUN | 0.307311 | 0.862693 | 0.980458 | 0.001402 | 0.001503 | 0.001267 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.226110 | 0.617204 | 0.690416 | 0.001236 | 0.001554 | 0.001192 |
| adapt_assoc_tpl_struct.test | RUN | 0.254461 | 0.738183 | 0.814683 | 0.001418 | 0.001275 | 0.001282 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.225687 | 0.622189 | 0.692772 | 0.001248 | 0.001543 | 0.001174 |
| adapt_struct_named.test | RUN | 0.263706 | 0.758233 | 0.816285 | 0.001682 | 0.001417 | 0.001176 |
| adapt_struct_named_empty.test | RUN | 0.234696 | 0.618882 | 0.693845 | 0.001181 | 0.001290 | 0.001356 |
| adapt_struct.test | RUN | 0.285006 | 0.863242 | 0.950663 | 0.001332 | 0.001310 | 0.001205 |
| adapt_struct_empty.test | RUN | 0.224377 | 0.623970 | 0.681850 | 0.001409 | 0.001557 | 0.001326 |
| adapt_tpl_adt.test | RUN | 0.290551 | 1.016948 | 0.991544 | 0.001285 | 0.001365 | 0.001186 |
| adapt_tpl_adt_empty.test | RUN | 0.227352 | 0.625725 | 0.705402 | 0.001546 | 0.001354 | 0.001242 |
| adapt_tpl_struct.test | RUN | 0.241318 | 0.695880 | 0.773382 | 0.001581 | 0.001388 | 0.001149 |
| adapt_tpl_struct_empty.test | RUN | 0.226149 | 0.636974 | 0.712804 | 0.001309 | 0.001369 | 0.001267 |
| adt_attribute_proxy.test | RUN | 0.254339 | 0.608986 | 0.728892 | 0.001305 | 0.001450 | 0.001204 |
| define_struct.test | RUN | 0.309962 | 0.859769 | 0.972677 | 0.001383 | 0.001341 | 0.001240 |
| define_struct_empty.test | RUN | 0.273817 | 0.699229 | 0.789046 | 0.001190 | 0.001464 | 0.001175 |
| define_struct_move.test | RUN | 0.176038 | 0.399403 | 0.471443 | 0.001428 | 0.001297 | 0.001325 |
| define_struct_inline.test | RUN | 0.325151 | 1.038455 | 1.102826 | 0.001244 | 0.001163 | 0.001309 |
| define_struct_inline_empty.test | RUN | 0.266762 | 0.699020 | 0.804112 | 0.001227 | 0.001254 | 0.001170 |
| define_struct_inline_move.test | RUN | 0.171820 | 0.398961 | 0.485712 | 0.001299 | 0.001583 | 0.001293 |
| define_assoc_struct.test | RUN | 0.303784 | 0.823426 | 0.935233 | 0.001367 | 0.001504 | 0.001265 |
| define_assoc_struct_empty.test | RUN | 0.271955 | 0.702644 | 0.796427 | 0.001224 | 0.001406 | 0.001253 |
| define_assoc_struct_move.test | RUN | 0.169243 | 0.387622 | 0.478799 | 0.001220 | 0.001316 | 0.001224 |
| define_tpl_struct.test | RUN | 0.303109 | 0.839825 | 0.939915 | 0.001455 | 0.001314 | 0.001225 |
| define_tpl_struct_empty.test | RUN | 0.270753 | 0.705080 | 0.802488 | 0.001277 | 0.001416 | 0.001117 |
| define_tpl_struct_move.test | RUN | 0.173168 | 0.399067 | 0.482466 | 0.001375 | 0.001407 | 0.001127 |
| define_tpl_struct_inline.test | RUN | 0.322851 | 0.957175 | 1.042861 | 0.001306 | 0.001469 | 0.001176 |
| define_tpl_struct_inline_empty.test | RUN | 0.275840 | 0.702837 | 0.834400 | 0.001231 | 0.001275 | 0.001597 |
| define_tpl_struct_inline_move.test | RUN | 0.176772 | 0.396552 | 0.497439 | 0.001163 | 0.001252 | 0.001360 |
| define_assoc_tpl_struct.test | RUN | 0.308870 | 0.827556 | 0.968246 | 0.001436 | 0.001346 | 0.001498 |
| define_assoc_tpl_struct_empty.test | RUN | 0.269236 | 0.706474 | 0.835701 | 0.001364 | 0.001352 | 0.001395 |
| define_assoc_tpl_struct_move.test | RUN | 0.179217 | 0.401333 | 0.483495 | 0.001415 | 0.001225 | 0.001412 |
| std_tuple.test | RUN | 0.179138 | 0.441336 | 0.548496 | 0.001239 | 0.001382 | 0.001256 |
| std_tuple_iterator.test | RUN | 0.185996 | 0.471002 | 0.557133 | 0.001210 | 0.001492 | 0.001557 |
| ref_vector.test | RUN | 0.207243 | 0.477947 | 0.584808 | 0.001485 | 0.001394 | 0.001586 |
| flatten_view.test | RUN | 0.218943 | 0.603401 | 0.710192 | 0.001416 | 0.001426 | 0.001355 |
| github-159.test | COMPILE | 0.096087 | 0.221130 | 0.258393 | — | — | — |
| github-176.test | RUN | 0.205359 | 0.533675 | 0.596923 | 0.001274 | 0.001381 | 0.001178 |
| size.test | COMPILE | 0.172480 | 0.366295 | 0.462586 | — | — | — |
| fused.test | RUN | 0.242185 | 0.558572 | 0.680025 | 0.001241 | 0.001220 | 0.001190 |
| fused_function_object.test | RUN | 0.177698 | 0.430039 | 0.515102 | 0.001427 | 0.001162 | 0.001183 |
| fused_procedure.test | RUN | 0.225373 | 0.526740 | 0.639913 | 0.001288 | 0.001199 | 0.001285 |
| unfused.test | RUN | 0.188537 | 0.440512 | 0.524534 | 0.001251 | 0.001310 | 0.001261 |
| unfused_typed.test | RUN | 0.185935 | 0.472655 | 0.558132 | 0.001358 | 0.001386 | 0.001363 |
| make_fused.test | RUN | 0.242103 | 0.560253 | 0.671094 | 0.001217 | 0.001208 | 0.001284 |
| make_fused_function_object.test | RUN | 0.181007 | 0.419889 | 0.514557 | 0.001344 | 0.001255 | 0.001077 |
| make_fused_procedure.test | RUN | 0.234381 | 0.536507 | 0.640088 | 0.001513 | 0.001344 | 0.001207 |
| make_unfused.test | RUN | 0.188997 | 0.438818 | 0.530408 | 0.001299 | 0.001335 | 0.001387 |
| invoke.test | RUN | 0.481453 | 1.582696 | 1.795724 | 0.001471 | 0.001412 | 0.001176 |
| invoke_function_object.test | RUN | 0.223448 | 0.552012 | 0.664681 | 0.001482 | 0.001297 | 0.001340 |
| invoke_procedure.test | RUN | 0.371168 | 1.164673 | 1.322133 | 0.001372 | 0.001555 | 0.001232 |
| swap.test | RUN | 0.275601 | 0.695208 | 0.853742 | 0.001244 | 0.001312 | 0.001171 |
| is_sequence.test | COMPILE | 0.046940 | 0.100188 | 0.104158 | — | — | — |
| is_view.test | COMPILE | 0.047170 | 0.099261 | 0.105598 | — | — | — |
| pair_deque.test | COMPILE | 0.098597 | 0.223657 | 0.258650 | — | — | — |
| pair_list.test | COMPILE | 0.101659 | 0.221699 | 0.248144 | — | — | — |
| pair_map.test | COMPILE | 0.103080 | 0.227419 | 0.258387 | — | — | — |
| pair_set.test | COMPILE | 0.105168 | 0.226250 | 0.264308 | — | — | — |
| pair_vector.test | COMPILE | 0.101995 | 0.226229 | 0.256341 | — | — | — |
| pair_nest.test | COMPILE | 0.040367 | 0.089412 | 0.098902 | — | — | — |
| index_sequence.test | COMPILE | 0.034525 | 0.063583 | 0.074402 | — | — | — |
| and.test | COMPILE | 0.026427 | 0.049172 | 0.054483 | — | — | — |
| tag_of.test | COMPILE | 0.046047 | 0.094865 | 0.097309 | — | — | — |
| unused.test | COMPILE | 0.024401 | 0.061509 | 0.061790 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.045473 | 0.085876 | 0.086431 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.029812 | 0.088233 | 0.077886 | — | — | — |
| quick.test | RUN | 0.133701 | 0.304635 | 0.337076 | 0.000420 | 0.001010 | 0.000807 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.005×, 1.001× | 0.998× |
| clang | 1.002× | 0.999×, 1.005× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000830s | 0.000826s | 0.000816s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000830s | 0.000818s | 0.000825s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000853s | 0.000835s | 0.000821s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000862s | 0.000823s | 0.000821s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000821s | 0.000838s | 0.000818s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000817s | 0.000832s | 0.000845s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000818s | 0.000821s | 0.000817s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000834s | 0.000851s | 0.000851s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000832s | 0.000858s | 0.000856s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000845s | 0.000835s | 0.000862s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000834s | 0.000830s | 0.000862s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000798s | 0.000827s | 0.000845s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000829s | 0.000821s | 0.000857s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000843s | 0.000842s | 0.000804s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000847s | 0.000822s | 0.000831s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000855s | 0.000838s | 0.000823s | byte equality observed |
| adapt_struct.test | 10 | 0.000841s | 0.000827s | 0.000836s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000862s | 0.000842s | 0.000830s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000854s | 0.000855s | 0.000849s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000836s | 0.000841s | 0.000853s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000855s | 0.000832s | 0.000839s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000848s | 0.000820s | 0.000879s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000839s | 0.000824s | 0.000865s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000839s | 0.000803s | 0.000839s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000825s | 0.000829s | 0.000811s | byte equality observed |
| all.test | 10 | 0.000832s | 0.000830s | 0.000820s | byte equality observed |
| any.test | 10 | 0.000835s | 0.000806s | 0.000813s | byte equality observed |
| array.test | 10 | 0.000813s | 0.000796s | 0.000819s | byte equality observed |
| as_deque.test | 10 | 0.000818s | 0.000832s | 0.000800s | byte equality observed |
| as_list.test | 10 | 0.000825s | 0.000846s | 0.000852s | byte equality observed |
| as_map.test | 10 | 0.000827s | 0.000843s | 0.000842s | byte equality observed |
| as_map_assoc.test | 10 | 0.000820s | 0.000835s | 0.000823s | byte equality observed |
| as_set.test | 10 | 0.000824s | 0.000862s | 0.000822s | byte equality observed |
| as_vector.test | 10 | 0.000844s | 0.000852s | 0.000835s | byte equality observed |
| back_extended_deque.test | 10 | 0.000814s | 0.000819s | 0.000801s | byte equality observed |
| boost_array.test | 10 | 0.000810s | 0.000812s | 0.000837s | byte equality observed |
| boost_tuple.test | 10 | 0.000840s | 0.000836s | 0.000855s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000841s | 0.000823s | 0.000831s | byte equality observed |
| clear.test | 10 | 0.000836s | 0.000845s | 0.000822s | byte equality observed |
| cons.test | 10 | 0.000827s | 0.000824s | 0.000833s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000822s | 0.000829s | 0.000811s | byte equality observed |
| convert_deque.test | 10 | 0.000836s | 0.000851s | 0.000851s | byte equality observed |
| convert_list.test | 10 | 0.000825s | 0.000814s | 0.000797s | byte equality observed |
| convert_std_pair.test | 10 | 0.000819s | 0.000811s | 0.000824s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000810s | 0.000807s | 0.000830s | byte equality observed |
| convert_vector.test | 10 | 0.000819s | 0.000842s | 0.000845s | byte equality observed |
| copy.test | 10 | 0.000838s | 0.000793s | 0.000803s | byte equality observed |
| count.test | 10 | 0.000833s | 0.000806s | 0.000804s | byte equality observed |
| count_if.test | 10 | 0.000832s | 0.000810s | 0.000804s | byte equality observed |
| deduce_sequence.test | 10 | 0.000835s | 0.000807s | 0.000800s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000836s | 0.000834s | 0.000852s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000818s | 0.000811s | 0.000812s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000828s | 0.000800s | 0.000805s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000827s | 0.000814s | 0.000827s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000809s | 0.000802s | 0.000834s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000818s | 0.000809s | 0.000798s | byte equality observed |
| define_struct.test | 10 | 0.000831s | 0.000812s | 0.000833s | byte equality observed |
| define_struct_empty.test | 10 | 0.000826s | 0.000820s | 0.000817s | byte equality observed |
| define_struct_inline.test | 10 | 0.000830s | 0.000829s | 0.000819s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000839s | 0.000834s | 0.000840s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000805s | 0.000798s | 0.000814s | byte equality observed |
| define_struct_move.test | 10 | 0.000791s | 0.000826s | 0.000842s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000817s | 0.000855s | 0.000840s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000836s | 0.000828s | 0.000839s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000837s | 0.000856s | 0.000839s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000823s | 0.000837s | 0.000854s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000827s | 0.000810s | 0.000823s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000833s | 0.000817s | 0.000822s | byte equality observed |
| deque_comparison.test | 10 | 0.000815s | 0.000830s | 0.000829s | byte equality observed |
| deque_construction.test | 10 | 0.000829s | 0.000821s | 0.000784s | byte equality observed |
| deque_copy.test | 10 | 0.000821s | 0.000809s | 0.000810s | byte equality observed |
| deque_hash.test | 10 | 0.000826s | 0.000807s | 0.000811s | byte equality observed |
| deque_iterator.test | 10 | 0.000814s | 0.000821s | 0.000802s | byte equality observed |
| deque_make.test | 10 | 0.000820s | 0.000840s | 0.000801s | byte equality observed |
| deque_misc.test | 10 | 0.000834s | 0.000841s | 0.000811s | byte equality observed |
| deque_move.test | 10 | 0.000839s | 0.000841s | 0.000826s | byte equality observed |
| deque_mutate.test | 10 | 0.000835s | 0.000814s | 0.000828s | byte equality observed |
| deque_nest.test | 10 | 0.000806s | 0.000846s | 0.000803s | byte equality observed |
| deque_tie.test | 10 | 0.000818s | 0.000844s | 0.000794s | byte equality observed |
| deque_value_at.test | 10 | 0.000814s | 0.000818s | 0.000802s | byte equality observed |
| erase.test | 10 | 0.000835s | 0.000834s | 0.000844s | byte equality observed |
| erase_key.test | 10 | 0.000832s | 0.000893s | 0.000873s | byte equality observed |
| filter.test | 10 | 0.000838s | 0.000803s | 0.000810s | byte equality observed |
| filter_if.test | 10 | 0.000831s | 0.000830s | 0.000837s | byte equality observed |
| filter_view.test | 10 | 0.000821s | 0.000829s | 0.000855s | byte equality observed |
| find.test | 10 | 0.000824s | 0.000830s | 0.000881s | byte equality observed |
| find_if.test | 10 | 0.000830s | 0.000820s | 0.000829s | byte equality observed |
| flatten.test | 10 | 0.000833s | 0.000836s | 0.000824s | byte equality observed |
| flatten_view.test | 10 | 0.000823s | 0.000820s | 0.000805s | byte equality observed |
| fold.test | 10 | 0.000816s | 0.000852s | 0.000834s | byte equality observed |
| for_each.test | 10 | 0.000840s | 0.000824s | 0.000868s | byte equality observed |
| front_extended_deque.test | 10 | 0.000818s | 0.000829s | 0.000827s | byte equality observed |
| fused.test | 10 | 0.000824s | 0.000801s | 0.000802s | byte equality observed |
| fused_function_object.test | 10 | 0.000805s | 0.000798s | 0.000822s | byte equality observed |
| fused_procedure.test | 10 | 0.000808s | 0.000808s | 0.000808s | byte equality observed |
| github-176.test | 10 | 0.000803s | 0.000815s | 0.000815s | byte equality observed |
| hash.test | 10 | 0.000812s | 0.000808s | 0.000799s | byte equality observed |
| identity_view.test | 10 | 0.000832s | 0.000834s | 0.000824s | byte equality observed |
| insert.test | 10 | 0.000858s | 0.000851s | 0.000825s | byte equality observed |
| insert_range.test | 10 | 0.000857s | 0.000855s | 0.000820s | byte equality observed |
| invoke.test | 10 | 0.000823s | 0.000806s | 0.000819s | byte equality observed |
| invoke_function_object.test | 10 | 0.000808s | 0.000799s | 0.000812s | byte equality observed |
| invoke_procedure.test | 10 | 0.000827s | 0.000843s | 0.000805s | byte equality observed |
| io.test | 10 | 0.000919s | 0.000895s | 0.000926s | byte equality observed |
| iter_fold.test | 10 | 0.000821s | 0.000838s | 0.000826s | byte equality observed |
| iterator_range.test | 10 | 0.000853s | 0.000836s | 0.000841s | byte equality observed |
| join.test | 10 | 0.000791s | 0.000816s | 0.000804s | byte equality observed |
| joint_view.test | 10 | 0.000848s | 0.000862s | 0.000849s | byte equality observed |
| list_comparison.test | 10 | 0.000810s | 0.000843s | 0.000817s | byte equality observed |
| list_construction.test | 10 | 0.000814s | 0.000845s | 0.000817s | byte equality observed |
| list_copy.test | 10 | 0.000816s | 0.000844s | 0.000807s | byte equality observed |
| list_hash.test | 10 | 0.000825s | 0.000868s | 0.000826s | byte equality observed |
| list_iterator.test | 10 | 0.000810s | 0.000845s | 0.000822s | byte equality observed |
| list_make.test | 10 | 0.000816s | 0.000857s | 0.000815s | byte equality observed |
| list_misc.test | 10 | 0.000819s | 0.000821s | 0.000806s | byte equality observed |
| list_mutate.test | 10 | 0.000813s | 0.000828s | 0.000805s | byte equality observed |
| list_nest.test | 10 | 0.000820s | 0.000822s | 0.000816s | byte equality observed |
| list_tie.test | 10 | 0.000829s | 0.000815s | 0.000802s | byte equality observed |
| list_value_at.test | 10 | 0.000808s | 0.000822s | 0.000834s | byte equality observed |
| make_fused.test | 10 | 0.000838s | 0.000808s | 0.000842s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000837s | 0.000831s | 0.000844s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000816s | 0.000816s | 0.000846s | byte equality observed |
| make_list.test | 10 | 0.000817s | 0.000846s | 0.000827s | byte equality observed |
| make_unfused.test | 10 | 0.000800s | 0.000816s | 0.000860s | byte equality observed |
| make_vector.test | 10 | 0.000817s | 0.000804s | 0.000818s | byte equality observed |
| map.test | 10 | 0.000850s | 0.000842s | 0.000818s | byte equality observed |
| map_comparison.test | 10 | 0.000849s | 0.000802s | 0.000818s | byte equality observed |
| map_construction.test | 10 | 0.000826s | 0.000819s | 0.000856s | byte equality observed |
| map_copy.test | 10 | 0.000815s | 0.000833s | 0.000814s | byte equality observed |
| map_misc.test | 10 | 0.000812s | 0.000826s | 0.000824s | byte equality observed |
| map_move.test | 10 | 0.000818s | 0.000818s | 0.000803s | byte equality observed |
| map_mutate.test | 10 | 0.000816s | 0.000785s | 0.000800s | byte equality observed |
| map_tie.test | 10 | 0.000813s | 0.000849s | 0.000809s | byte equality observed |
| move.test | 10 | 0.000803s | 0.000813s | 0.000808s | byte equality observed |
| nil.test | 10 | 0.000813s | 0.000832s | 0.000831s | byte equality observed |
| none.test | 10 | 0.000817s | 0.000835s | 0.000830s | byte equality observed |
| nview.test | 10 | 0.000812s | 0.000848s | 0.000852s | byte equality observed |
| pop_back.test | 10 | 0.000839s | 0.000867s | 0.000860s | byte equality observed |
| pop_front.test | 10 | 0.000854s | 0.000857s | 0.000856s | byte equality observed |
| push_back.test | 10 | 0.000857s | 0.000824s | 0.000861s | byte equality observed |
| push_front.test | 10 | 0.000837s | 0.000841s | 0.000859s | byte equality observed |
| quick.test | 10 | 0.000374s | 0.000802s | 0.000825s | byte equality observed |
| ref_vector.test | 10 | 0.000824s | 0.000820s | 0.000858s | byte equality observed |
| remove.test | 10 | 0.000838s | 0.000831s | 0.000867s | byte equality observed |
| remove_if.test | 10 | 0.000845s | 0.000846s | 0.000817s | byte equality observed |
| repetitive_view.test | 10 | 0.000807s | 0.000852s | 0.000831s | byte equality observed |
| replace.test | 10 | 0.000821s | 0.000836s | 0.000807s | byte equality observed |
| replace_if.test | 10 | 0.000849s | 0.000827s | 0.000851s | byte equality observed |
| reverse.test | 10 | 0.000827s | 0.000820s | 0.000866s | byte equality observed |
| reverse_fold.test | 10 | 0.000823s | 0.000836s | 0.000845s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000819s | 0.000836s | 0.000842s | byte equality observed |
| reverse_view.test | 10 | 0.000825s | 0.000841s | 0.000841s | byte equality observed |
| segmented_find.test | 10 | 0.000826s | 0.000807s | 0.000802s | byte equality observed |
| segmented_find_if.test | 10 | 0.000818s | 0.000815s | 0.000812s | byte equality observed |
| segmented_fold.test | 10 | 0.000841s | 0.000842s | 0.000852s | byte equality observed |
| segmented_for_each.test | 10 | 0.000825s | 0.000859s | 0.000826s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000848s | 0.000868s | 0.000860s | byte equality observed |
| set.test | 10 | 0.000840s | 0.000853s | 0.000836s | byte equality observed |
| single_view.test | 10 | 0.000847s | 0.000855s | 0.000852s | byte equality observed |
| std_array.test | 10 | 0.000828s | 0.000827s | 0.000818s | byte equality observed |
| std_pair.test | 10 | 0.000830s | 0.000811s | 0.000823s | byte equality observed |
| std_tuple.test | 10 | 0.000831s | 0.000811s | 0.000806s | byte equality observed |
| std_tuple_iterator.test | 6 | 0.000804s | 0.000835s | 0.000826s | byte equality observed |
| swap.test | 10 | 0.000821s | 0.000820s | 0.000837s | byte equality observed |
| transform.test | 10 | 0.000826s | 0.000839s | 0.000845s | byte equality observed |
| transform_view.test | 10 | 0.000834s | 0.000853s | 0.000839s | byte equality observed |
| tuple_comparison.test | 10 | 0.000822s | 0.000801s | 0.000828s | byte equality observed |
| tuple_construction.test | 10 | 0.000800s | 0.000826s | 0.000810s | byte equality observed |
| tuple_conversion.test | 10 | 0.000817s | 0.000819s | 0.000821s | byte equality observed |
| tuple_copy.test | 10 | 0.000836s | 0.000818s | 0.000828s | byte equality observed |
| tuple_element.test | 10 | 0.000813s | 0.000818s | 0.000820s | byte equality observed |
| tuple_hash.test | 10 | 0.000839s | 0.000819s | 0.000827s | byte equality observed |
| tuple_make.test | 10 | 0.000812s | 0.000816s | 0.000821s | byte equality observed |
| tuple_misc.test | 10 | 0.000827s | 0.000803s | 0.000838s | byte equality observed |
| tuple_mutate.test | 10 | 0.000817s | 0.000813s | 0.000853s | byte equality observed |
| tuple_nest.test | 10 | 0.000814s | 0.000789s | 0.000798s | byte equality observed |
| tuple_tie.test | 10 | 0.000821s | 0.000812s | 0.000812s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000819s | 0.000811s | 0.000803s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000810s | 0.000815s | 0.000837s | byte equality observed |
| unfused.test | 10 | 0.000821s | 0.000799s | 0.000837s | byte equality observed |
| unfused_typed.test | 10 | 0.000819s | 0.000801s | 0.000832s | byte equality observed |
| vector_comparison.test | 10 | 0.000830s | 0.000796s | 0.000799s | byte equality observed |
| vector_construction.test | 10 | 0.000800s | 0.000813s | 0.000831s | byte equality observed |
| vector_conversion.test | 10 | 0.000827s | 0.000814s | 0.000836s | byte equality observed |
| vector_copy.test | 10 | 0.000846s | 0.000842s | 0.000835s | byte equality observed |
| vector_hash.test | 10 | 0.000826s | 0.000802s | 0.000824s | byte equality observed |
| vector_iterator.test | 10 | 0.000832s | 0.000803s | 0.000812s | byte equality observed |
| vector_make.test | 10 | 0.000811s | 0.000809s | 0.000832s | byte equality observed |
| vector_misc.test | 10 | 0.000813s | 0.000798s | 0.000800s | byte equality observed |
| vector_move.test | 10 | 0.000808s | 0.000821s | 0.000825s | byte equality observed |
| vector_mutate.test | 10 | 0.000814s | 0.000819s | 0.000806s | byte equality observed |
| vector_n.test | 10 | 0.000814s | 0.000874s | 0.000850s | byte equality observed |
| vector_nest.test | 10 | 0.000817s | 0.000848s | 0.000830s | byte equality observed |
| vector_tie.test | 10 | 0.000791s | 0.000805s | 0.000813s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000804s | 0.000815s | 0.000815s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000822s | 0.000809s | 0.000842s | byte equality observed |
| vector_value_at.test | 10 | 0.000833s | 0.000808s | 0.000829s | byte equality observed |
| zip.test | 10 | 0.000850s | 0.000816s | 0.000817s | byte equality observed |
| zip2.test | 10 | 0.000836s | 0.000823s | 0.000810s | byte equality observed |
| zip_ignore.test | 10 | 0.000811s | 0.000827s | 0.000821s | byte equality observed |
| zip_view.test | 10 | 0.000825s | 0.000812s | 0.000821s | byte equality observed |
| zip_view2.test | 10 | 0.000802s | 0.000827s | 0.000829s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000794s | 0.000814s | 0.000804s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
