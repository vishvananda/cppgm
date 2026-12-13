# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.278633 | 0.639079 | 0.799660 | 0.001075 | 0.001120 | 0.001218 |
| any.test | RUN | 0.265307 | 0.603053 | 0.753655 | 0.001006 | 0.001205 | 0.001247 |
| clear.test | RUN | 0.195670 | 0.572209 | 0.627463 | 0.001131 | 0.001374 | 0.001264 |
| copy.test | RUN | 0.166891 | 0.419731 | 0.506703 | 0.001212 | 0.001270 | 0.001110 |
| count.test | RUN | 0.184718 | 0.467639 | 0.566919 | 0.001185 | 0.001185 | 0.001243 |
| count_if.test | RUN | 0.175614 | 0.428939 | 0.517358 | 0.001154 | 0.001260 | 0.001165 |
| erase.test | RUN | 0.250970 | 0.768841 | 0.857589 | 0.001045 | 0.001565 | 0.001188 |
| erase_key.test | RUN | 0.241723 | 0.766394 | 0.806233 | 0.001161 | 0.001230 | 0.001156 |
| filter.test | RUN | 0.220306 | 0.646940 | 0.732296 | 0.001287 | 0.001443 | 0.001269 |
| filter_if.test | RUN | 0.246998 | 0.760565 | 0.861963 | 0.001254 | 0.001345 | 0.001113 |
| find.test | RUN | 0.209413 | 0.519272 | 0.650582 | 0.001015 | 0.001206 | 0.001150 |
| find_if.test | RUN | 0.197352 | 0.474443 | 0.606088 | 0.001138 | 0.001212 | 0.001126 |
| fold.test | RUN | 0.213117 | 0.593981 | 0.733268 | 0.001338 | 0.001250 | 0.001254 |
| for_each.test | RUN | 0.189831 | 0.537922 | 0.631331 | 0.001127 | 0.001416 | 0.001156 |
| insert.test | RUN | 0.294805 | 0.937944 | 1.029863 | 0.001092 | 0.001107 | 0.001098 |
| insert_range.test | RUN | 0.290668 | 0.941402 | 1.042736 | 0.001085 | 0.001475 | 0.001067 |
| iter_fold.test | RUN | 0.327286 | 0.890948 | 1.221046 | 0.001007 | 0.001256 | 0.001128 |
| move.test | RUN | 0.169488 | 0.429477 | 0.528728 | 0.001222 | 0.001160 | 0.001092 |
| none.test | RUN | 0.272074 | 0.608673 | 0.770485 | 0.001129 | 0.001375 | 0.001056 |
| pop_back.test | RUN | 0.279747 | 0.823468 | 0.934515 | 0.001109 | 0.001353 | 0.001172 |
| pop_front.test | RUN | 0.233589 | 0.680488 | 0.731693 | 0.001119 | 0.001179 | 0.001010 |
| push_back.test | RUN | 0.279574 | 0.964627 | 1.012882 | 0.001201 | 0.001350 | 0.001192 |
| push_front.test | RUN | 0.260433 | 0.801544 | 0.844490 | 0.001145 | 0.001377 | 0.001218 |
| remove.test | RUN | 0.278704 | 0.904716 | 1.008934 | 0.001183 | 0.001173 | 0.001103 |
| remove_if.test | RUN | 0.251285 | 0.746471 | 0.853388 | 0.001103 | 0.001421 | 0.001185 |
| replace.test | RUN | 0.236445 | 0.744256 | 0.795762 | 0.001126 | 0.001327 | 0.001101 |
| replace_if.test | RUN | 0.245262 | 0.740657 | 0.785706 | 0.001108 | 0.001472 | 0.001203 |
| reverse_fold.test | RUN | 0.358041 | 1.020356 | 1.330705 | 0.001119 | 0.001244 | 0.001319 |
| reverse_iter_fold.test | RUN | 0.374969 | 1.049181 | 1.418312 | 0.001114 | 0.001274 | 0.001038 |
| reverse.test | RUN | 0.244110 | 0.762729 | 0.809063 | 0.001148 | 0.001456 | 0.001118 |
| segmented_for_each.test | RUN | 0.414285 | 1.431018 | 1.674419 | 0.001151 | 0.001234 | 0.001250 |
| segmented_find.test | RUN | 0.250400 | 0.755131 | 0.927603 | 0.001165 | 0.001337 | 0.001180 |
| segmented_find_if.test | RUN | 0.250926 | 0.756519 | 0.906238 | 0.001034 | 0.001429 | 0.001077 |
| segmented_fold.test | RUN | 0.316178 | 0.978850 | 1.173284 | 0.001074 | 0.001515 | 0.001133 |
| transform.test | RUN | 0.254908 | 0.809156 | 0.867443 | 0.001230 | 0.001402 | 0.001046 |
| join.test | RUN | 0.189139 | 0.478435 | 0.591289 | 0.001186 | 0.001320 | 0.001194 |
| zip.test | RUN | 0.322960 | 0.902852 | 1.125954 | 0.001187 | 0.001546 | 0.001158 |
| zip2.test | RUN | 0.313212 | 0.875207 | 1.094316 | 0.001054 | 0.001288 | 0.001162 |
| zip_ignore.test | RUN | 0.242182 | 0.599265 | 0.735211 | 0.001119 | 0.001185 | 0.001094 |
| flatten.test | RUN | 0.221407 | 0.673132 | 0.753029 | 0.001014 | 0.001447 | 0.001198 |
| ticket-5490.test | COMPILE | 0.121280 | 0.279075 | 0.325750 | — | — | — |
| as_deque.test | RUN | 0.223911 | 0.631629 | 0.791094 | 0.001191 | 0.001234 | 0.001111 |
| as_list.test | RUN | 0.257773 | 0.786334 | 0.843168 | 0.001113 | 0.001349 | 0.001164 |
| as_map.test | RUN | 0.249438 | 0.773986 | 0.852377 | 0.001139 | 0.001270 | 0.001043 |
| as_map_assoc.test | RUN | 0.244320 | 0.713858 | 0.811696 | 0.000995 | 0.001416 | 0.001054 |
| as_set.test | RUN | 0.287037 | 0.905804 | 1.002552 | 0.001191 | 0.001382 | 0.001142 |
| as_vector.test | RUN | 0.259959 | 0.813515 | 0.864877 | 0.001134 | 0.001432 | 0.001165 |
| boost_tuple.test | RUN | 0.261529 | 0.811464 | 0.863605 | 0.001065 | 0.001281 | 0.001093 |
| boost_tuple_iterator.test | RUN | 0.168623 | 0.459650 | 0.521278 | 0.001144 | 0.001096 | 0.001242 |
| cons.test | RUN | 0.320819 | 0.908647 | 1.005349 | 0.001303 | 0.001300 | 0.001093 |
| convert_boost_tuple.test | RUN | 0.198062 | 0.685235 | 0.671010 | 0.001082 | 0.001206 | 0.001228 |
| convert_deque.test | RUN | 0.205802 | 0.677808 | 0.671317 | 0.000987 | 0.001182 | 0.001046 |
| convert_list.test | RUN | 0.204276 | 0.693228 | 0.676391 | 0.001014 | 0.001214 | 0.001024 |
| convert_std_pair.test | RUN | 0.212162 | 0.687363 | 0.685504 | 0.001284 | 0.001198 | 0.001089 |
| convert_std_tuple.test | RUN | 0.203268 | 0.671810 | 0.671166 | 0.001221 | 0.001282 | 0.001196 |
| convert_vector.test | RUN | 0.205569 | 0.676546 | 0.667728 | 0.001067 | 0.001294 | 0.001028 |
| filter_view.test | RUN | 0.245824 | 0.710591 | 0.782054 | 0.000803 | 0.001362 | 0.001051 |
| hash.test | RUN | 0.223958 | 0.646458 | 0.745569 | 0.001147 | 0.001440 | 0.001210 |
| io.test | RUN | 0.263490 | 0.915075 | 0.934199 | 0.001138 | 0.001604 | 0.001297 |
| iterator_range.test | RUN | 0.233751 | 0.698922 | 0.734530 | 0.001070 | 0.001457 | 0.001095 |
| joint_view.test | RUN | 0.311454 | 1.155876 | 1.155367 | 0.001115 | 0.001383 | 0.001160 |
| list_comparison.test | RUN | 0.182097 | 0.463722 | 0.541112 | 0.001299 | 0.001419 | 0.001027 |
| list_construction.test | RUN | 0.172765 | 0.453801 | 0.525934 | 0.001097 | 0.001242 | 0.000966 |
| list_copy.test | RUN | 0.272237 | 0.836230 | 0.948913 | 0.001036 | 0.001227 | 0.001139 |
| list_iterator.test | RUN | 0.173033 | 0.466938 | 0.505692 | 0.001082 | 0.001196 | 0.001048 |
| list_hash.test | RUN | 0.241165 | 0.931779 | 0.775379 | 0.001087 | 0.001378 | 0.001047 |
| list_make.test | RUN | 0.183721 | 0.500386 | 0.570102 | 0.000919 | 0.001197 | 0.001039 |
| list_misc.test | RUN | 0.238222 | 0.607102 | 0.710311 | 0.001114 | 0.001329 | 0.001067 |
| list_mutate.test | RUN | 0.165903 | 0.403988 | 0.470740 | 0.001051 | 0.001294 | 0.001139 |
| list_nest.test | RUN | 0.337310 | 1.169032 | 1.315394 | 0.001022 | 0.001360 | 0.001006 |
| list_tie.test | RUN | 0.174961 | 0.462945 | 0.525716 | 0.001239 | 0.001328 | 0.001073 |
| list_value_at.test | RUN | 0.168204 | 0.425057 | 0.521253 | 0.001159 | 0.001452 | 0.001118 |
| deque_comparison.test | RUN | 0.175464 | 0.479423 | 0.543228 | 0.001131 | 0.001442 | 0.001050 |
| deque_construction.test | RUN | 0.178535 | 0.453552 | 0.547178 | 0.001220 | 0.001479 | 0.001021 |
| deque_copy.test | RUN | 0.260487 | 0.784192 | 0.855792 | 0.001069 | 0.001184 | 0.001079 |
| deque_iterator.test | RUN | 0.173594 | 0.493021 | 0.529673 | 0.001101 | 0.001184 | 0.001105 |
| deque_hash.test | RUN | 0.240290 | 0.894743 | 0.748782 | 0.001056 | 0.001412 | 0.001015 |
| deque_is_constructible.test | COMPILE | 0.095853 | 0.205496 | 0.241684 | — | — | — |
| deque_make.test | RUN | 0.179861 | 0.487800 | 0.561524 | 0.001325 | 0.001193 | 0.001112 |
| deque_misc.test | RUN | 0.230378 | 0.572826 | 0.683351 | 0.001020 | 0.001148 | 0.001113 |
| deque_move.test | RUN | 0.176807 | 0.502234 | 0.540163 | 0.001320 | 0.001278 | 0.001117 |
| deque_mutate.test | RUN | 0.162283 | 0.393329 | 0.470092 | 0.001170 | 0.001369 | 0.000984 |
| deque_nest.test | RUN | 0.502281 | 1.856995 | 2.105345 | 0.001266 | 0.001271 | 0.001028 |
| deque_tie.test | RUN | 0.165410 | 0.420278 | 0.499455 | 0.001227 | 0.001175 | 0.001231 |
| deque_value_at.test | RUN | 0.160008 | 0.411175 | 0.499361 | 0.001123 | 0.001096 | 0.001096 |
| front_extended_deque.test | RUN | 0.240522 | 0.615936 | 0.724908 | 0.001028 | 0.001403 | 0.001172 |
| back_extended_deque.test | RUN | 0.234729 | 0.608821 | 0.772236 | 0.001126 | 0.001189 | 0.001132 |
| make_list.test | RUN | 0.185875 | 0.499007 | 0.573176 | 0.001231 | 0.001328 | 0.001150 |
| make_vector.test | RUN | 0.179427 | 0.496992 | 0.555896 | 0.001042 | 0.001151 | 0.001118 |
| map.test | RUN | 0.240035 | 0.765794 | 0.824669 | 0.001430 | 0.001375 | 0.001096 |
| map_comparison.test | RUN | 0.176597 | 0.484794 | 0.550674 | 0.001007 | 0.001510 | 0.001206 |
| map_construction.test | RUN | 0.181901 | 0.458349 | 0.545067 | 0.001087 | 0.001336 | 0.001198 |
| map_copy.test | RUN | 0.220522 | 0.600877 | 0.680349 | 0.001007 | 0.001221 | 0.001130 |
| map_misc.test | RUN | 0.228365 | 0.592233 | 0.680168 | 0.000999 | 0.001395 | 0.001115 |
| map_move.test | RUN | 0.180739 | 0.506941 | 0.547431 | 0.001299 | 0.001404 | 0.001012 |
| map_mutate.test | RUN | 0.161322 | 0.397189 | 0.471259 | 0.001094 | 0.001331 | 0.001229 |
| map_tie.test | RUN | 0.168397 | 0.391809 | 0.493798 | 0.001022 | 0.001262 | 0.001069 |
| nil.test | RUN | 0.112136 | 0.280775 | 0.335918 | 0.001192 | 0.001209 | 0.001103 |
| nview.test | RUN | 0.224547 | 0.583665 | 0.699091 | 0.001061 | 0.001414 | 0.001160 |
| reverse_view.test | RUN | 0.307623 | 0.979013 | 1.044090 | 0.001074 | 0.001346 | 0.001154 |
| segmented_iterator_range.test | RUN | 0.338750 | 1.154055 | 1.310036 | 0.001150 | 0.001255 | 0.001139 |
| set.test | RUN | 0.223224 | 0.666913 | 0.731245 | 0.001060 | 0.000937 | 0.001118 |
| single_view.test | RUN | 0.202027 | 0.606797 | 0.677257 | 0.001071 | 0.001665 | 0.001329 |
| std_pair.test | RUN | 0.258965 | 0.770424 | 0.873622 | 0.001185 | 0.001273 | 0.001194 |
| boost_array.test | RUN | 0.220019 | 0.538519 | 0.644132 | 0.001066 | 0.001351 | 0.001314 |
| array.test | RUN | 0.214839 | 0.527189 | 0.647133 | 0.001128 | 0.001336 | 0.001204 |
| std_array.test | RUN | 0.219363 | 0.514577 | 0.620272 | 0.001092 | 0.001185 | 0.001106 |
| tuple_comparison.test | RUN | 0.190888 | 0.489885 | 0.590604 | 0.001069 | 0.001292 | 0.001184 |
| tuple_construction.test | RUN | 0.194141 | 0.494309 | 0.592786 | 0.001042 | 0.001318 | 0.001128 |
| tuple_conversion.test | RUN | 0.429476 | 1.571002 | 1.979643 | 0.001071 | 0.001206 | 0.001185 |
| tuple_copy.test | RUN | 0.285362 | 0.891278 | 1.040113 | 0.001194 | 0.001299 | 0.001246 |
| tuple_element.test | RUN | 0.170053 | 0.447381 | 0.531632 | 0.001116 | 0.001149 | 0.001120 |
| tuple_make.test | RUN | 0.191696 | 0.520942 | 0.594552 | 0.001048 | 0.001192 | 0.001093 |
| tuple_misc.test | RUN | 0.247116 | 0.627837 | 0.739380 | 0.001289 | 0.001176 | 0.001266 |
| tuple_mutate.test | RUN | 0.171066 | 0.421219 | 0.512714 | 0.001293 | 0.001208 | 0.001310 |
| tuple_nest.test | RUN | 0.741843 | 3.252639 | 3.752274 | 0.001113 | 0.001559 | 0.001122 |
| tuple_hash.test | RUN | 0.249096 | 0.940756 | 0.793365 | 0.001184 | 0.001322 | 0.001226 |
| tuple_tie.test | RUN | 0.183397 | 0.459421 | 0.560555 | 0.001133 | 0.001092 | 0.001061 |
| tuple_traits__maybe_variadic.test | RUN | 0.196474 | 0.570245 | 0.587857 | 0.001126 | 0.001239 | 0.001084 |
| tuple_traits__no_variadic.test | RUN | 0.226447 | 0.599960 | 0.639797 | 0.001063 | 0.001493 | 0.001266 |
| transform_view.test | RUN | 0.301533 | 0.985104 | 1.040768 | 0.001222 | 0.001301 | 0.001246 |
| identity_view.test | RUN | 0.281509 | 0.907738 | 0.994261 | 0.001321 | 0.001411 | 0.001232 |
| vector_comparison.test | RUN | 0.182343 | 0.475681 | 0.558944 | 0.001064 | 0.001286 | 0.001156 |
| vector_construction.test | RUN | 0.181286 | 0.449958 | 0.534519 | 0.001015 | 0.001408 | 0.001218 |
| vector_conversion.test | RUN | 0.526381 | 2.102922 | 2.538016 | 0.001251 | 0.001378 | 0.001114 |
| vector_copy.test | RUN | 0.281911 | 0.895025 | 0.992400 | 0.001031 | 0.001268 | 0.001090 |
| vector_iterator.test | RUN | 0.171841 | 0.480366 | 0.545505 | 0.001263 | 0.001184 | 0.001217 |
| vector_make.test | RUN | 0.182040 | 0.485364 | 0.571876 | 0.001160 | 0.001342 | 0.001243 |
| vector_misc.test | RUN | 0.235944 | 0.620992 | 0.692980 | 0.001112 | 0.001456 | 0.001058 |
| vector_move.test | RUN | 0.177594 | 0.499546 | 0.538481 | 0.001453 | 0.001392 | 0.001165 |
| vector_mutate.test | RUN | 0.165361 | 0.396943 | 0.529692 | 0.001046 | 0.001522 | 0.000968 |
| vector_n.test | RUN | 0.197981 | 0.505448 | 0.629792 | 0.001301 | 0.001425 | 0.001081 |
| vector_nest.test | RUN | 0.742113 | 3.369087 | 3.663027 | 0.001233 | 0.001198 | 0.001117 |
| vector_hash.test | RUN | 0.234530 | 0.929406 | 0.725697 | 0.001162 | 0.001452 | 0.001159 |
| vector_tie.test | RUN | 0.168548 | 0.436591 | 0.520937 | 0.001288 | 0.001250 | 0.001158 |
| vector_traits__maybe_variadic.test | RUN | 0.190669 | 0.524826 | 0.549972 | 0.001116 | 0.001163 | 0.001068 |
| vector_traits__no_variadic.test | RUN | 0.199162 | 0.553076 | 0.565566 | 0.001113 | 0.001443 | 0.000979 |
| vector_value_at.test | RUN | 0.164456 | 0.399213 | 0.486303 | 0.001089 | 0.001427 | 0.001082 |
| zip_view.test | RUN | 0.354513 | 0.993197 | 1.298514 | 0.001180 | 0.001281 | 0.001100 |
| zip_view2.test | RUN | 0.278383 | 0.783407 | 0.952057 | 0.001248 | 0.001174 | 0.000983 |
| zip_view_ignore.test | RUN | 0.262235 | 0.704697 | 0.845419 | 0.001230 | 0.001334 | 0.001034 |
| repetitive_view.test | RUN | 0.442181 | 1.282278 | 1.663457 | 0.001261 | 0.001233 | 0.001078 |
| deduce_sequence.test | RUN | 0.209711 | 0.546047 | 0.643917 | 0.001140 | 0.001381 | 0.001134 |
| adapt_adt_named.test | RUN | 0.255750 | 0.774893 | 0.811310 | 0.001161 | 0.001300 | 0.001054 |
| adapt_adt_named_empty.test | RUN | 0.227557 | 0.624406 | 0.680698 | 0.001117 | 0.001259 | 0.001254 |
| adapt_adt.test | RUN | 0.292779 | 1.020172 | 0.995681 | 0.001427 | 0.001251 | 0.001099 |
| adapt_adt_empty.test | RUN | 0.217534 | 0.633617 | 0.695844 | 0.001151 | 0.001451 | 0.001108 |
| adapt_assoc_adt_named.test | RUN | 0.286890 | 0.808422 | 0.895970 | 0.001111 | 0.001166 | 0.001168 |
| adapt_assoc_adt_named_empty.test | RUN | 0.223035 | 0.641234 | 0.679715 | 0.001134 | 0.001306 | 0.001123 |
| adapt_assoc_adt.test | RUN | 0.293161 | 0.829061 | 0.951064 | 0.001238 | 0.001111 | 0.001062 |
| adapt_assoc_adt_empty.test | RUN | 0.224776 | 0.631576 | 0.694691 | 0.001323 | 0.001226 | 0.001054 |
| adapt_assoc_struct_named.test | RUN | 0.282284 | 0.791570 | 0.887881 | 0.001167 | 0.001226 | 0.001117 |
| adapt_assoc_struct_named_empty.test | RUN | 0.222871 | 0.631786 | 0.684836 | 0.001121 | 0.001471 | 0.001176 |
| adapt_assoc_struct.test | RUN | 0.258445 | 0.760204 | 0.817988 | 0.001111 | 0.001247 | 0.001083 |
| adapt_assoc_struct_empty.test | RUN | 0.221066 | 0.626912 | 0.679954 | 0.001324 | 0.001107 | 0.001135 |
| adapt_assoc_tpl_adt.test | RUN | 0.310345 | 0.870214 | 0.966327 | 0.001060 | 0.001288 | 0.000799 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.226510 | 0.634316 | 0.686693 | 0.001092 | 0.001320 | 0.001106 |
| adapt_assoc_tpl_struct.test | RUN | 0.247062 | 0.739027 | 0.794697 | 0.001218 | 0.001401 | 0.001045 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.222686 | 0.637620 | 0.682910 | 0.001144 | 0.001232 | 0.001212 |
| adapt_struct_named.test | RUN | 0.257191 | 0.766698 | 0.818061 | 0.001071 | 0.001369 | 0.001154 |
| adapt_struct_named_empty.test | RUN | 0.226966 | 0.621245 | 0.679126 | 0.001038 | 0.001256 | 0.001058 |
| adapt_struct.test | RUN | 0.277986 | 0.871470 | 0.904461 | 0.001246 | 0.001360 | 0.001086 |
| adapt_struct_empty.test | RUN | 0.218842 | 0.623708 | 0.672151 | 0.001283 | 0.001496 | 0.001087 |
| adapt_tpl_adt.test | RUN | 0.287847 | 1.018727 | 0.964500 | 0.001080 | 0.001326 | 0.001021 |
| adapt_tpl_adt_empty.test | RUN | 0.227388 | 0.636958 | 0.685708 | 0.001242 | 0.001244 | 0.001197 |
| adapt_tpl_struct.test | RUN | 0.236128 | 0.705079 | 0.759590 | 0.001270 | 0.001213 | 0.001020 |
| adapt_tpl_struct_empty.test | RUN | 0.220814 | 0.622861 | 0.684770 | 0.001160 | 0.001305 | 0.001198 |
| adt_attribute_proxy.test | RUN | 0.244990 | 0.617629 | 0.721948 | 0.001113 | 0.001270 | 0.001049 |
| define_struct.test | RUN | 0.306607 | 0.866384 | 0.974795 | 0.001173 | 0.001398 | 0.001120 |
| define_struct_empty.test | RUN | 0.267018 | 0.714520 | 0.787320 | 0.001101 | 0.001570 | 0.001067 |
| define_struct_move.test | RUN | 0.169118 | 0.386664 | 0.464090 | 0.001225 | 0.001403 | 0.001190 |
| define_struct_inline.test | RUN | 0.328951 | 1.042084 | 1.089259 | 0.001259 | 0.001252 | 0.001105 |
| define_struct_inline_empty.test | RUN | 0.269336 | 0.730366 | 0.805179 | 0.001410 | 0.001191 | 0.001085 |
| define_struct_inline_move.test | RUN | 0.176045 | 0.384810 | 0.476466 | 0.001131 | 0.001372 | 0.001189 |
| define_assoc_struct.test | RUN | 0.295324 | 0.816067 | 0.925539 | 0.001263 | 0.001227 | 0.001119 |
| define_assoc_struct_empty.test | RUN | 0.269617 | 0.697594 | 0.808149 | 0.001155 | 0.001386 | 0.001054 |
| define_assoc_struct_move.test | RUN | 0.170073 | 0.380387 | 0.466449 | 0.001287 | 0.001332 | 0.001044 |
| define_tpl_struct.test | RUN | 0.292744 | 0.830500 | 0.916165 | 0.001240 | 0.001384 | 0.001109 |
| define_tpl_struct_empty.test | RUN | 0.267833 | 0.712934 | 0.805767 | 0.001263 | 0.001342 | 0.001149 |
| define_tpl_struct_move.test | RUN | 0.174151 | 0.391638 | 0.477508 | 0.001178 | 0.001344 | 0.001129 |
| define_tpl_struct_inline.test | RUN | 0.313559 | 0.976900 | 1.001607 | 0.001092 | 0.001538 | 0.001169 |
| define_tpl_struct_inline_empty.test | RUN | 0.266073 | 0.732846 | 0.790960 | 0.001260 | 0.001372 | 0.001092 |
| define_tpl_struct_inline_move.test | RUN | 0.166976 | 0.384966 | 0.481140 | 0.001027 | 0.001440 | 0.001194 |
| define_assoc_tpl_struct.test | RUN | 0.296456 | 0.827372 | 0.943168 | 0.001178 | 0.001515 | 0.001265 |
| define_assoc_tpl_struct_empty.test | RUN | 0.270338 | 0.712874 | 0.807611 | 0.001339 | 0.001404 | 0.001002 |
| define_assoc_tpl_struct_move.test | RUN | 0.167271 | 0.397625 | 0.485422 | 0.001156 | 0.001308 | 0.001036 |
| std_tuple.test | RUN | 0.174203 | 0.457957 | 0.531305 | 0.001232 | 0.001211 | 0.001098 |
| std_tuple_iterator.test | RUN | 0.180482 | 0.465920 | 0.528292 | 0.001090 | 0.001310 | 0.001075 |
| ref_vector.test | RUN | 0.198073 | 0.467820 | 0.570113 | 0.001155 | 0.001476 | 0.001107 |
| flatten_view.test | RUN | 0.216250 | 0.593269 | 0.682591 | 0.001187 | 0.001388 | 0.001131 |
| github-159.test | COMPILE | 0.093174 | 0.211031 | 0.253782 | — | — | — |
| github-176.test | RUN | 0.202333 | 0.526270 | 0.582297 | 0.001056 | 0.001376 | 0.001173 |
| size.test | COMPILE | 0.164232 | 0.370673 | 0.439961 | — | — | — |
| fused.test | RUN | 0.235213 | 0.565209 | 0.671057 | 0.001256 | 0.001477 | 0.001143 |
| fused_function_object.test | RUN | 0.171203 | 0.429459 | 0.503517 | 0.001138 | 0.001281 | 0.001069 |
| fused_procedure.test | RUN | 0.221841 | 0.538347 | 0.641452 | 0.001073 | 0.001205 | 0.001059 |
| unfused.test | RUN | 0.177078 | 0.436506 | 0.527019 | 0.001058 | 0.001285 | 0.001091 |
| unfused_typed.test | RUN | 0.181469 | 0.472010 | 0.544505 | 0.001215 | 0.001297 | 0.001115 |
| make_fused.test | RUN | 0.232938 | 0.552364 | 0.662623 | 0.001101 | 0.001273 | 0.001213 |
| make_fused_function_object.test | RUN | 0.179464 | 0.427479 | 0.515269 | 0.001030 | 0.001317 | 0.001127 |
| make_fused_procedure.test | RUN | 0.228391 | 0.536165 | 0.654175 | 0.001280 | 0.001460 | 0.001124 |
| make_unfused.test | RUN | 0.182076 | 0.436291 | 0.523078 | 0.001180 | 0.001558 | 0.001160 |
| invoke.test | RUN | 0.459525 | 1.599732 | 1.801749 | 0.001208 | 0.001212 | 0.001164 |
| invoke_function_object.test | RUN | 0.215543 | 0.567269 | 0.663608 | 0.001246 | 0.001267 | 0.001222 |
| invoke_procedure.test | RUN | 0.359941 | 1.176667 | 1.340989 | 0.001131 | 0.001474 | 0.001298 |
| swap.test | RUN | 0.275073 | 0.698554 | 0.849780 | 0.001079 | 0.001422 | 0.001230 |
| is_sequence.test | COMPILE | 0.046395 | 0.100134 | 0.105890 | — | — | — |
| is_view.test | COMPILE | 0.047233 | 0.099241 | 0.105133 | — | — | — |
| pair_deque.test | COMPILE | 0.099168 | 0.220500 | 0.266784 | — | — | — |
| pair_list.test | COMPILE | 0.098995 | 0.219354 | 0.271006 | — | — | — |
| pair_map.test | COMPILE | 0.100982 | 0.228152 | 0.255654 | — | — | — |
| pair_set.test | COMPILE | 0.101099 | 0.227112 | 0.263111 | — | — | — |
| pair_vector.test | COMPILE | 0.099555 | 0.221988 | 0.254451 | — | — | — |
| pair_nest.test | COMPILE | 0.039714 | 0.093171 | 0.096536 | — | — | — |
| index_sequence.test | COMPILE | 0.034160 | 0.062805 | 0.072981 | — | — | — |
| and.test | COMPILE | 0.026237 | 0.047510 | 0.052364 | — | — | — |
| tag_of.test | COMPILE | 0.045580 | 0.093419 | 0.102057 | — | — | — |
| unused.test | COMPILE | 0.023782 | 0.059138 | 0.060186 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.041969 | 0.096049 | 0.097582 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.036375 | 0.088805 | 0.088627 | — | — | — |
| quick.test | RUN | 0.134700 | 0.308609 | 0.323130 | 0.000362 | 0.000908 | 0.000776 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.997×, 1.002× | 0.995× |
| clang | 0.996× | 0.993×, 0.999× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000822s | 0.000815s | 0.000816s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000819s | 0.000815s | 0.000821s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000835s | 0.000821s | 0.000818s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000826s | 0.000869s | 0.000834s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000824s | 0.000819s | 0.000805s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000818s | 0.000809s | 0.000800s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000832s | 0.000836s | 0.000812s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000826s | 0.000835s | 0.000824s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000824s | 0.000845s | 0.000822s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000823s | 0.000840s | 0.000808s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000823s | 0.000842s | 0.000820s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000834s | 0.000803s | 0.000815s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000833s | 0.000839s | 0.000814s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000819s | 0.000868s | 0.000818s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000845s | 0.000839s | 0.000822s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000816s | 0.000806s | 0.000792s | byte equality observed |
| adapt_struct.test | 10 | 0.000822s | 0.000828s | 0.000788s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000821s | 0.000812s | 0.000783s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000821s | 0.000822s | 0.000803s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000833s | 0.000826s | 0.000821s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000837s | 0.000819s | 0.000802s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000808s | 0.000835s | 0.000815s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000812s | 0.000823s | 0.000797s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000816s | 0.000822s | 0.000817s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000810s | 0.000801s | 0.000796s | byte equality observed |
| all.test | 10 | 0.000818s | 0.000772s | 0.000799s | byte equality observed |
| any.test | 10 | 0.000781s | 0.000780s | 0.000798s | byte equality observed |
| array.test | 10 | 0.000818s | 0.000777s | 0.000790s | byte equality observed |
| as_deque.test | 10 | 0.000793s | 0.000806s | 0.000793s | byte equality observed |
| as_list.test | 10 | 0.000825s | 0.000820s | 0.000816s | byte equality observed |
| as_map.test | 10 | 0.000812s | 0.000811s | 0.000847s | byte equality observed |
| as_map_assoc.test | 10 | 0.000816s | 0.000815s | 0.000838s | byte equality observed |
| as_set.test | 10 | 0.000823s | 0.000817s | 0.000820s | byte equality observed |
| as_vector.test | 10 | 0.000813s | 0.000828s | 0.000816s | byte equality observed |
| back_extended_deque.test | 10 | 0.000774s | 0.000786s | 0.000820s | byte equality observed |
| boost_array.test | 10 | 0.000801s | 0.000761s | 0.000799s | byte equality observed |
| boost_tuple.test | 10 | 0.000805s | 0.000804s | 0.000833s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000766s | 0.000796s | 0.000835s | byte equality observed |
| clear.test | 10 | 0.000823s | 0.000840s | 0.000817s | byte equality observed |
| cons.test | 10 | 0.000817s | 0.000830s | 0.000817s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000801s | 0.000788s | 0.000787s | byte equality observed |
| convert_deque.test | 10 | 0.000802s | 0.000786s | 0.000782s | byte equality observed |
| convert_list.test | 10 | 0.000806s | 0.000820s | 0.000784s | byte equality observed |
| convert_std_pair.test | 10 | 0.000796s | 0.000831s | 0.000777s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000822s | 0.000838s | 0.000797s | byte equality observed |
| convert_vector.test | 10 | 0.000829s | 0.000852s | 0.000790s | byte equality observed |
| copy.test | 10 | 0.000791s | 0.000811s | 0.000816s | byte equality observed |
| count.test | 10 | 0.000813s | 0.000828s | 0.000787s | byte equality observed |
| count_if.test | 10 | 0.000816s | 0.000841s | 0.000800s | byte equality observed |
| deduce_sequence.test | 10 | 0.000807s | 0.000820s | 0.000777s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000820s | 0.000795s | 0.000799s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000811s | 0.000808s | 0.000816s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000803s | 0.000819s | 0.000799s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000829s | 0.000853s | 0.000804s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000829s | 0.000805s | 0.000824s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000793s | 0.000795s | 0.000808s | byte equality observed |
| define_struct.test | 10 | 0.000821s | 0.000797s | 0.000796s | byte equality observed |
| define_struct_empty.test | 10 | 0.000790s | 0.000785s | 0.000801s | byte equality observed |
| define_struct_inline.test | 10 | 0.000835s | 0.000801s | 0.000820s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000825s | 0.000785s | 0.000816s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000811s | 0.000779s | 0.000788s | byte equality observed |
| define_struct_move.test | 10 | 0.000770s | 0.000829s | 0.000781s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000810s | 0.000872s | 0.000793s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000856s | 0.000861s | 0.000803s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000798s | 0.000852s | 0.000801s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000815s | 0.000824s | 0.000819s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000790s | 0.000790s | 0.000767s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000793s | 0.000798s | 0.000787s | byte equality observed |
| deque_comparison.test | 10 | 0.000809s | 0.000780s | 0.000801s | byte equality observed |
| deque_construction.test | 10 | 0.000800s | 0.000790s | 0.000798s | byte equality observed |
| deque_copy.test | 10 | 0.000788s | 0.000771s | 0.000794s | byte equality observed |
| deque_hash.test | 10 | 0.000818s | 0.000769s | 0.000787s | byte equality observed |
| deque_iterator.test | 10 | 0.000813s | 0.000760s | 0.000810s | byte equality observed |
| deque_make.test | 10 | 0.000817s | 0.000797s | 0.000806s | byte equality observed |
| deque_misc.test | 10 | 0.000802s | 0.000799s | 0.000776s | byte equality observed |
| deque_move.test | 10 | 0.000809s | 0.000823s | 0.000796s | byte equality observed |
| deque_mutate.test | 10 | 0.000815s | 0.000782s | 0.000776s | byte equality observed |
| deque_nest.test | 10 | 0.000784s | 0.000775s | 0.000791s | byte equality observed |
| deque_tie.test | 10 | 0.000820s | 0.000800s | 0.000795s | byte equality observed |
| deque_value_at.test | 10 | 0.000811s | 0.000784s | 0.000806s | byte equality observed |
| erase.test | 10 | 0.000829s | 0.000818s | 0.000817s | byte equality observed |
| erase_key.test | 10 | 0.000814s | 0.000834s | 0.000814s | byte equality observed |
| filter.test | 10 | 0.000827s | 0.000813s | 0.000802s | byte equality observed |
| filter_if.test | 10 | 0.000820s | 0.000818s | 0.000837s | byte equality observed |
| filter_view.test | 10 | 0.000835s | 0.000837s | 0.000842s | byte equality observed |
| find.test | 10 | 0.000829s | 0.000812s | 0.000841s | byte equality observed |
| find_if.test | 10 | 0.000809s | 0.000821s | 0.000833s | byte equality observed |
| flatten.test | 10 | 0.000813s | 0.000773s | 0.000807s | byte equality observed |
| flatten_view.test | 10 | 0.000829s | 0.000802s | 0.000804s | byte equality observed |
| fold.test | 10 | 0.000822s | 0.000785s | 0.000817s | byte equality observed |
| for_each.test | 10 | 0.000815s | 0.000809s | 0.000830s | byte equality observed |
| front_extended_deque.test | 10 | 0.000782s | 0.000794s | 0.000790s | byte equality observed |
| fused.test | 10 | 0.000797s | 0.000792s | 0.000827s | byte equality observed |
| fused_function_object.test | 10 | 0.000796s | 0.000788s | 0.000821s | byte equality observed |
| fused_procedure.test | 10 | 0.000798s | 0.000794s | 0.000797s | byte equality observed |
| github-176.test | 10 | 0.000781s | 0.000790s | 0.000792s | byte equality observed |
| hash.test | 10 | 0.000821s | 0.000834s | 0.000782s | byte equality observed |
| identity_view.test | 10 | 0.000836s | 0.000861s | 0.000828s | byte equality observed |
| insert.test | 10 | 0.000817s | 0.000840s | 0.000816s | byte equality observed |
| insert_range.test | 10 | 0.000844s | 0.000797s | 0.000802s | byte equality observed |
| invoke.test | 10 | 0.000808s | 0.000797s | 0.000804s | byte equality observed |
| invoke_function_object.test | 10 | 0.000791s | 0.000817s | 0.000795s | byte equality observed |
| invoke_procedure.test | 10 | 0.000798s | 0.000784s | 0.000801s | byte equality observed |
| io.test | 10 | 0.000906s | 0.000889s | 0.000886s | byte equality observed |
| iter_fold.test | 10 | 0.000801s | 0.000801s | 0.000814s | byte equality observed |
| iterator_range.test | 10 | 0.000825s | 0.000792s | 0.000809s | byte equality observed |
| join.test | 10 | 0.000831s | 0.000788s | 0.000779s | byte equality observed |
| joint_view.test | 10 | 0.000828s | 0.000814s | 0.000854s | byte equality observed |
| list_comparison.test | 10 | 0.000795s | 0.000792s | 0.000793s | byte equality observed |
| list_construction.test | 10 | 0.000796s | 0.000789s | 0.000776s | byte equality observed |
| list_copy.test | 10 | 0.000793s | 0.000794s | 0.000799s | byte equality observed |
| list_hash.test | 10 | 0.000777s | 0.000796s | 0.000809s | byte equality observed |
| list_iterator.test | 10 | 0.000796s | 0.000790s | 0.000813s | byte equality observed |
| list_make.test | 10 | 0.000807s | 0.000789s | 0.000824s | byte equality observed |
| list_misc.test | 10 | 0.000819s | 0.000790s | 0.000792s | byte equality observed |
| list_mutate.test | 10 | 0.000819s | 0.000818s | 0.000773s | byte equality observed |
| list_nest.test | 10 | 0.000816s | 0.000804s | 0.000798s | byte equality observed |
| list_tie.test | 10 | 0.000800s | 0.000815s | 0.000789s | byte equality observed |
| list_value_at.test | 10 | 0.000808s | 0.000766s | 0.000800s | byte equality observed |
| make_fused.test | 10 | 0.000804s | 0.000775s | 0.000801s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000800s | 0.000790s | 0.000780s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000802s | 0.000784s | 0.000770s | byte equality observed |
| make_list.test | 10 | 0.000808s | 0.000781s | 0.000813s | byte equality observed |
| make_unfused.test | 10 | 0.000790s | 0.000776s | 0.000817s | byte equality observed |
| make_vector.test | 10 | 0.000798s | 0.000794s | 0.000764s | byte equality observed |
| map.test | 10 | 0.000834s | 0.000810s | 0.000814s | byte equality observed |
| map_comparison.test | 10 | 0.000818s | 0.000791s | 0.000805s | byte equality observed |
| map_construction.test | 10 | 0.000783s | 0.000792s | 0.000810s | byte equality observed |
| map_copy.test | 10 | 0.000803s | 0.000804s | 0.000786s | byte equality observed |
| map_misc.test | 10 | 0.000780s | 0.000782s | 0.000790s | byte equality observed |
| map_move.test | 10 | 0.000807s | 0.000800s | 0.000821s | byte equality observed |
| map_mutate.test | 10 | 0.000793s | 0.000787s | 0.000814s | byte equality observed |
| map_tie.test | 10 | 0.000774s | 0.000786s | 0.000789s | byte equality observed |
| move.test | 10 | 0.000811s | 0.000779s | 0.000806s | byte equality observed |
| nil.test | 10 | 0.000816s | 0.000789s | 0.000783s | byte equality observed |
| none.test | 10 | 0.000804s | 0.000766s | 0.000783s | byte equality observed |
| nview.test | 10 | 0.000798s | 0.000837s | 0.000792s | byte equality observed |
| pop_back.test | 10 | 0.000825s | 0.000819s | 0.000831s | byte equality observed |
| pop_front.test | 10 | 0.000837s | 0.000810s | 0.000803s | byte equality observed |
| push_back.test | 10 | 0.000838s | 0.000805s | 0.000810s | byte equality observed |
| push_front.test | 10 | 0.000824s | 0.000808s | 0.000803s | byte equality observed |
| quick.test | 10 | 0.000367s | 0.000762s | 0.000759s | byte equality observed |
| ref_vector.test | 10 | 0.000804s | 0.000813s | 0.000797s | byte equality observed |
| remove.test | 10 | 0.000816s | 0.000831s | 0.000836s | byte equality observed |
| remove_if.test | 10 | 0.000821s | 0.000791s | 0.000828s | byte equality observed |
| repetitive_view.test | 10 | 0.000830s | 0.000800s | 0.000800s | byte equality observed |
| replace.test | 10 | 0.000814s | 0.000808s | 0.000808s | byte equality observed |
| replace_if.test | 10 | 0.000826s | 0.000806s | 0.000872s | byte equality observed |
| reverse.test | 10 | 0.000869s | 0.000810s | 0.000871s | byte equality observed |
| reverse_fold.test | 10 | 0.000841s | 0.000787s | 0.000813s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000826s | 0.000803s | 0.000836s | byte equality observed |
| reverse_view.test | 10 | 0.000827s | 0.000844s | 0.000817s | byte equality observed |
| segmented_find.test | 10 | 0.000810s | 0.000833s | 0.000782s | byte equality observed |
| segmented_find_if.test | 10 | 0.000781s | 0.000789s | 0.000781s | byte equality observed |
| segmented_fold.test | 10 | 0.000821s | 0.000819s | 0.000824s | byte equality observed |
| segmented_for_each.test | 10 | 0.000849s | 0.000839s | 0.000805s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000846s | 0.000835s | 0.000842s | byte equality observed |
| set.test | 10 | 0.000823s | 0.000811s | 0.000846s | byte equality observed |
| single_view.test | 10 | 0.000790s | 0.000799s | 0.000851s | byte equality observed |
| std_array.test | 10 | 0.000806s | 0.000763s | 0.000841s | byte equality observed |
| std_pair.test | 10 | 0.000819s | 0.000829s | 0.000823s | byte equality observed |
| std_tuple.test | 10 | 0.000788s | 0.000812s | 0.000789s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000810s | 0.000807s | 0.000812s | byte equality observed |
| swap.test | 10 | 0.000836s | 0.000825s | 0.000798s | byte equality observed |
| transform.test | 10 | 0.000815s | 0.000836s | 0.000811s | byte equality observed |
| transform_view.test | 10 | 0.000819s | 0.000828s | 0.000851s | byte equality observed |
| tuple_comparison.test | 10 | 0.000791s | 0.000812s | 0.000809s | byte equality observed |
| tuple_construction.test | 10 | 0.000813s | 0.000799s | 0.000813s | byte equality observed |
| tuple_conversion.test | 10 | 0.000795s | 0.000829s | 0.000818s | byte equality observed |
| tuple_copy.test | 10 | 0.000810s | 0.000839s | 0.000770s | byte equality observed |
| tuple_element.test | 10 | 0.000800s | 0.000812s | 0.000797s | byte equality observed |
| tuple_hash.test | 10 | 0.000838s | 0.000794s | 0.000805s | byte equality observed |
| tuple_make.test | 10 | 0.000820s | 0.000775s | 0.000822s | byte equality observed |
| tuple_misc.test | 10 | 0.000817s | 0.000812s | 0.000809s | byte equality observed |
| tuple_mutate.test | 10 | 0.000811s | 0.000825s | 0.000785s | byte equality observed |
| tuple_nest.test | 10 | 0.000801s | 0.000814s | 0.000811s | byte equality observed |
| tuple_tie.test | 10 | 0.000778s | 0.000815s | 0.000827s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000810s | 0.000803s | 0.000840s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000807s | 0.000793s | 0.000810s | byte equality observed |
| unfused.test | 10 | 0.000802s | 0.000797s | 0.000793s | byte equality observed |
| unfused_typed.test | 10 | 0.000817s | 0.000804s | 0.000783s | byte equality observed |
| vector_comparison.test | 10 | 0.000802s | 0.000793s | 0.000782s | byte equality observed |
| vector_construction.test | 10 | 0.000808s | 0.000780s | 0.000783s | byte equality observed |
| vector_conversion.test | 10 | 0.000783s | 0.000786s | 0.000811s | byte equality observed |
| vector_copy.test | 10 | 0.000821s | 0.000803s | 0.000819s | byte equality observed |
| vector_hash.test | 10 | 0.000821s | 0.000820s | 0.000814s | byte equality observed |
| vector_iterator.test | 10 | 0.000796s | 0.000832s | 0.000798s | byte equality observed |
| vector_make.test | 10 | 0.000818s | 0.000823s | 0.000801s | byte equality observed |
| vector_misc.test | 10 | 0.000814s | 0.000806s | 0.000797s | byte equality observed |
| vector_move.test | 10 | 0.000801s | 0.000829s | 0.000795s | byte equality observed |
| vector_mutate.test | 10 | 0.000791s | 0.000799s | 0.000783s | byte equality observed |
| vector_n.test | 10 | 0.000796s | 0.000807s | 0.000835s | byte equality observed |
| vector_nest.test | 10 | 0.000801s | 0.000799s | 0.000819s | byte equality observed |
| vector_tie.test | 10 | 0.000786s | 0.000798s | 0.000817s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000823s | 0.000845s | 0.000814s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000814s | 0.000834s | 0.000813s | byte equality observed |
| vector_value_at.test | 10 | 0.000775s | 0.000793s | 0.000764s | byte equality observed |
| zip.test | 10 | 0.000819s | 0.000794s | 0.000785s | byte equality observed |
| zip2.test | 10 | 0.000811s | 0.000795s | 0.000784s | byte equality observed |
| zip_ignore.test | 10 | 0.000798s | 0.000799s | 0.000802s | byte equality observed |
| zip_view.test | 10 | 0.000784s | 0.000786s | 0.000806s | byte equality observed |
| zip_view2.test | 10 | 0.000794s | 0.000812s | 0.000818s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000794s | 0.000781s | 0.000805s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
