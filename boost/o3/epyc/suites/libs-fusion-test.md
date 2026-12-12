# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.468731 | 0.995666 | 1.622225 | 0.001639 | 0.001713 | 0.001604 |
| any.test | RUN | 0.454364 | 0.944277 | 1.527267 | 0.001928 | 0.001612 | 0.001723 |
| clear.test | RUN | 0.332526 | 0.866732 | 1.157444 | 0.001670 | 0.001835 | 0.001934 |
| copy.test | RUN | 0.284973 | 0.658185 | 0.980139 | 0.001835 | 0.002048 | 0.001704 |
| count.test | RUN | 0.320912 | 0.728594 | 1.084891 | 0.001970 | 0.002001 | 0.001728 |
| count_if.test | RUN | 0.302963 | 0.672341 | 1.020997 | 0.001898 | 0.001868 | 0.001912 |
| erase.test | RUN | 0.429916 | 1.204157 | 1.571328 | 0.001718 | 0.002186 | 0.001766 |
| erase_key.test | RUN | 0.405568 | 1.191377 | 1.500237 | 0.001869 | 0.001992 | 0.001734 |
| filter.test | RUN | 0.378606 | 0.961939 | 1.374427 | 0.002037 | 0.002076 | 0.002044 |
| filter_if.test | RUN | 0.414361 | 1.156151 | 1.598451 | 0.001863 | 0.002056 | 0.001996 |
| find.test | RUN | 0.370325 | 0.812875 | 1.217075 | 0.001677 | 0.001803 | 0.001618 |
| find_if.test | RUN | 0.341731 | 0.735852 | 1.141093 | 0.001909 | 0.001874 | 0.001766 |
| fold.test | RUN | 0.378552 | 0.927862 | 1.389571 | 0.001970 | 0.002116 | 0.001749 |
| for_each.test | RUN | 0.329622 | 0.827942 | 1.226135 | 0.001867 | 0.002194 | 0.002076 |
| insert.test | RUN | 0.495783 | 1.494092 | 1.948336 | 0.002050 | 0.002073 | 0.002118 |
| insert_range.test | RUN | 0.497433 | 1.480574 | 1.942983 | 0.001863 | 0.001957 | 0.001701 |
| iter_fold.test | RUN | 0.594604 | 1.437551 | 2.324739 | 0.001976 | 0.002237 | 0.001945 |
| move.test | RUN | 0.294642 | 0.701915 | 1.059667 | 0.002028 | 0.001690 | 0.001918 |
| none.test | RUN | 0.464529 | 1.021126 | 1.600503 | 0.001918 | 0.002082 | 0.001794 |
| pop_back.test | RUN | 0.462278 | 1.283171 | 1.745091 | 0.001680 | 0.001924 | 0.002182 |
| pop_front.test | RUN | 0.379033 | 1.048881 | 1.433405 | 0.001927 | 0.002087 | 0.001686 |
| push_back.test | RUN | 0.473619 | 1.511942 | 1.908497 | 0.002045 | 0.002148 | 0.001688 |
| push_front.test | RUN | 0.428216 | 1.224053 | 1.597416 | 0.001971 | 0.001943 | 0.001648 |
| remove.test | RUN | 0.477667 | 1.400032 | 1.855344 | 0.001734 | 0.001862 | 0.002002 |
| remove_if.test | RUN | 0.429834 | 1.204139 | 1.607711 | 0.001909 | 0.001904 | 0.002049 |
| replace.test | RUN | 0.412944 | 1.106888 | 1.476825 | 0.002002 | 0.002129 | 0.001796 |
| replace_if.test | RUN | 0.404773 | 1.110195 | 1.449736 | 0.002051 | 0.001922 | 0.001944 |
| reverse_fold.test | RUN | 0.643320 | 1.609404 | 2.457855 | 0.001970 | 0.001950 | 0.002014 |
| reverse_iter_fold.test | RUN | 0.667120 | 1.681811 | 2.645806 | 0.001959 | 0.001869 | 0.002007 |
| reverse.test | RUN | 0.425023 | 1.175029 | 1.500209 | 0.002062 | 0.001879 | 0.001946 |
| segmented_for_each.test | RUN | 0.701750 | 2.157807 | 3.041392 | 0.002001 | 0.002044 | 0.001939 |
| segmented_find.test | RUN | 0.443175 | 1.188974 | 1.692819 | 0.001926 | 0.001832 | 0.001734 |
| segmented_find_if.test | RUN | 0.451613 | 1.149084 | 1.696638 | 0.001780 | 0.001892 | 0.001836 |
| segmented_fold.test | RUN | 0.556590 | 1.512180 | 2.103917 | 0.002012 | 0.001861 | 0.001946 |
| transform.test | RUN | 0.422385 | 1.227925 | 1.551261 | 0.001904 | 0.002069 | 0.001848 |
| join.test | RUN | 0.320453 | 0.766536 | 1.142083 | 0.001953 | 0.002099 | 0.002012 |
| zip.test | RUN | 0.563922 | 1.404299 | 2.085933 | 0.001877 | 0.002062 | 0.001943 |
| zip2.test | RUN | 0.546658 | 1.431931 | 1.967418 | 0.002017 | 0.002024 | 0.001978 |
| zip_ignore.test | RUN | 0.403521 | 0.964870 | 1.375456 | 0.001924 | 0.001872 | 0.001946 |
| flatten.test | RUN | 0.394039 | 1.014397 | 1.393910 | 0.001557 | 0.002012 | 0.001972 |
| ticket-5490.test | COMPILE | 0.213200 | 0.461912 | 0.607496 | — | — | — |
| as_deque.test | RUN | 0.377587 | 0.998790 | 1.515842 | 0.001858 | 0.001960 | 0.001947 |
| as_list.test | RUN | 0.436700 | 1.179262 | 1.588715 | 0.001990 | 0.002074 | 0.001500 |
| as_map.test | RUN | 0.425290 | 1.191771 | 1.584817 | 0.001998 | 0.001791 | 0.001900 |
| as_map_assoc.test | RUN | 0.419703 | 1.121644 | 1.514012 | 0.001668 | 0.001894 | 0.001761 |
| as_set.test | RUN | 0.479254 | 1.369760 | 1.853361 | 0.001756 | 0.001803 | 0.001939 |
| as_vector.test | RUN | 0.429517 | 1.228679 | 1.655706 | 0.001513 | 0.001830 | 0.001598 |
| boost_tuple.test | RUN | 0.434405 | 1.190254 | 1.581615 | 0.001655 | 0.001758 | 0.001836 |
| boost_tuple_iterator.test | RUN | 0.302406 | 0.734346 | 1.002228 | 0.001743 | 0.001738 | 0.002026 |
| cons.test | RUN | 0.550939 | 1.361949 | 1.936585 | 0.001963 | 0.001806 | 0.002002 |
| convert_boost_tuple.test | RUN | 0.350709 | 1.041458 | 1.274865 | 0.001784 | 0.001894 | 0.001601 |
| convert_deque.test | RUN | 0.348456 | 1.050239 | 1.226242 | 0.001790 | 0.001558 | 0.001706 |
| convert_list.test | RUN | 0.354958 | 1.056102 | 1.244183 | 0.001622 | 0.001808 | 0.001557 |
| convert_std_pair.test | RUN | 0.361379 | 1.048157 | 1.293064 | 0.001845 | 0.001842 | 0.001550 |
| convert_std_tuple.test | RUN | 0.348330 | 1.008876 | 1.239645 | 0.001802 | 0.001725 | 0.001791 |
| convert_vector.test | RUN | 0.355544 | 1.014988 | 1.234390 | 0.001740 | 0.001627 | 0.001852 |
| filter_view.test | RUN | 0.411073 | 1.098639 | 1.475712 | 0.001900 | 0.001932 | 0.001941 |
| hash.test | RUN | 0.411116 | 0.983908 | 1.461057 | 0.001723 | 0.001882 | 0.001874 |
| io.test | RUN | 0.433009 | 1.363428 | 1.676466 | 0.001976 | 0.002177 | 0.002018 |
| iterator_range.test | RUN | 0.396844 | 1.046644 | 1.417885 | 0.001694 | 0.002092 | 0.001504 |
| joint_view.test | RUN | 0.517004 | 1.722768 | 2.089863 | 0.001940 | 0.001566 | 0.001888 |
| list_comparison.test | RUN | 0.305828 | 0.735048 | 0.993062 | 0.001583 | 0.001734 | 0.001964 |
| list_construction.test | RUN | 0.301172 | 0.724502 | 1.052852 | 0.001995 | 0.001672 | 0.001918 |
| list_copy.test | RUN | 0.452708 | 1.254538 | 1.745556 | 0.001901 | 0.002080 | 0.001842 |
| list_iterator.test | RUN | 0.296243 | 0.699415 | 0.982974 | 0.001650 | 0.001656 | 0.001815 |
| list_hash.test | RUN | 0.416896 | 1.393873 | 1.460509 | 0.001589 | 0.002308 | 0.002007 |
| list_make.test | RUN | 0.319313 | 0.777547 | 1.096174 | 0.002022 | 0.001873 | 0.001754 |
| list_misc.test | RUN | 0.407885 | 0.923813 | 1.343763 | 0.001788 | 0.002026 | 0.001995 |
| list_mutate.test | RUN | 0.287168 | 0.621728 | 0.875247 | 0.002002 | 0.001892 | 0.001815 |
| list_nest.test | RUN | 0.577399 | 1.752451 | 2.396247 | 0.001706 | 0.001712 | 0.001732 |
| list_tie.test | RUN | 0.303945 | 0.699341 | 0.999596 | 0.001870 | 0.002020 | 0.001987 |
| list_value_at.test | RUN | 0.308231 | 0.713993 | 0.948112 | 0.001806 | 0.001947 | 0.001978 |
| deque_comparison.test | RUN | 0.305132 | 0.733907 | 1.102949 | 0.001410 | 0.001875 | 0.001736 |
| deque_construction.test | RUN | 0.306674 | 0.700688 | 0.999439 | 0.001981 | 0.001924 | 0.001976 |
| deque_copy.test | RUN | 0.434416 | 1.180925 | 1.613316 | 0.001655 | 0.001490 | 0.001798 |
| deque_iterator.test | RUN | 0.303619 | 0.753011 | 1.027801 | 0.001712 | 0.001754 | 0.001885 |
| deque_hash.test | RUN | 0.414179 | 1.346262 | 1.468389 | 0.001736 | 0.002080 | 0.002057 |
| deque_is_constructible.test | COMPILE | 0.166533 | 0.333437 | 0.480186 | — | — | — |
| deque_make.test | RUN | 0.307796 | 0.767599 | 1.059730 | 0.001851 | 0.001934 | 0.001817 |
| deque_misc.test | RUN | 0.393310 | 0.906905 | 1.276530 | 0.001703 | 0.001791 | 0.002005 |
| deque_move.test | RUN | 0.311099 | 0.805180 | 1.011281 | 0.001515 | 0.001521 | 0.002070 |
| deque_mutate.test | RUN | 0.280267 | 0.625490 | 0.895658 | 0.001888 | 0.001888 | 0.001978 |
| deque_nest.test | RUN | 0.852825 | 2.780299 | 3.711827 | 0.001982 | 0.002092 | 0.002093 |
| deque_tie.test | RUN | 0.286779 | 0.707092 | 0.949005 | 0.001779 | 0.001852 | 0.001835 |
| deque_value_at.test | RUN | 0.281445 | 0.636974 | 0.966823 | 0.001756 | 0.001928 | 0.001942 |
| front_extended_deque.test | RUN | 0.424333 | 0.964592 | 1.353658 | 0.002002 | 0.002096 | 0.002031 |
| back_extended_deque.test | RUN | 0.403850 | 0.968472 | 1.432776 | 0.001902 | 0.002085 | 0.001908 |
| make_list.test | RUN | 0.326908 | 0.834989 | 1.062832 | 0.001765 | 0.002146 | 0.001821 |
| make_vector.test | RUN | 0.311699 | 0.802109 | 1.059390 | 0.001962 | 0.002016 | 0.002100 |
| map.test | RUN | 0.416070 | 1.186349 | 1.511801 | 0.001868 | 0.001785 | 0.001753 |
| map_comparison.test | RUN | 0.318398 | 0.759313 | 1.052201 | 0.001678 | 0.002042 | 0.002048 |
| map_construction.test | RUN | 0.310608 | 0.748615 | 1.044389 | 0.001612 | 0.001681 | 0.001637 |
| map_copy.test | RUN | 0.371369 | 0.945103 | 1.252448 | 0.001935 | 0.002043 | 0.001982 |
| map_misc.test | RUN | 0.399889 | 0.959161 | 1.300484 | 0.001662 | 0.002069 | 0.001600 |
| map_move.test | RUN | 0.310392 | 0.780068 | 1.039023 | 0.001928 | 0.001782 | 0.001566 |
| map_mutate.test | RUN | 0.287613 | 0.642848 | 0.939034 | 0.001799 | 0.001654 | 0.001622 |
| map_tie.test | RUN | 0.295192 | 0.643242 | 0.917783 | 0.001743 | 0.001936 | 0.001979 |
| nil.test | RUN | 0.204160 | 0.438827 | 0.672684 | 0.001878 | 0.002100 | 0.001950 |
| nview.test | RUN | 0.388449 | 0.932522 | 1.366881 | 0.001972 | 0.002062 | 0.002022 |
| reverse_view.test | RUN | 0.499511 | 1.531528 | 1.907629 | 0.001940 | 0.002096 | 0.002066 |
| segmented_iterator_range.test | RUN | 0.593216 | 1.827594 | 2.382801 | 0.001888 | 0.001912 | 0.001515 |
| set.test | RUN | 0.385523 | 1.009751 | 1.343404 | 0.001958 | 0.001897 | 0.001996 |
| single_view.test | RUN | 0.340474 | 0.950871 | 1.258488 | 0.002056 | 0.002116 | 0.001700 |
| std_pair.test | RUN | 0.437214 | 1.146105 | 1.581774 | 0.001926 | 0.001883 | 0.001911 |
| boost_array.test | RUN | 0.371313 | 0.812674 | 1.195279 | 0.001890 | 0.002018 | 0.001603 |
| array.test | RUN | 0.366864 | 0.858988 | 1.161079 | 0.001727 | 0.001830 | 0.001354 |
| std_array.test | RUN | 0.359738 | 0.861420 | 1.182857 | 0.001926 | 0.001732 | 0.001964 |
| tuple_comparison.test | RUN | 0.336414 | 0.796348 | 1.071934 | 0.001962 | 0.001936 | 0.001998 |
| tuple_construction.test | RUN | 0.340354 | 0.817280 | 1.120334 | 0.001890 | 0.001872 | 0.001833 |
| tuple_conversion.test | RUN | 0.737619 | 2.390279 | 3.435811 | 0.002004 | 0.001798 | 0.002030 |
| tuple_copy.test | RUN | 0.498431 | 1.407141 | 1.884877 | 0.001940 | 0.002148 | 0.001682 |
| tuple_element.test | RUN | 0.310022 | 0.688134 | 1.080729 | 0.001840 | 0.002086 | 0.001800 |
| tuple_make.test | RUN | 0.338601 | 0.825352 | 1.150172 | 0.001737 | 0.001874 | 0.001826 |
| tuple_misc.test | RUN | 0.418597 | 1.002964 | 1.387661 | 0.001707 | 0.001828 | 0.001966 |
| tuple_mutate.test | RUN | 0.299154 | 0.694612 | 0.992092 | 0.001988 | 0.001740 | 0.001857 |
| tuple_nest.test | RUN | 1.213657 | 4.693258 | 6.479581 | 0.001763 | 0.001806 | 0.002012 |
| tuple_hash.test | RUN | 0.429124 | 1.349890 | 1.498702 | 0.001923 | 0.001780 | 0.001982 |
| tuple_tie.test | RUN | 0.315750 | 0.743875 | 1.101775 | 0.001845 | 0.001784 | 0.001870 |
| tuple_traits__maybe_variadic.test | RUN | 0.361734 | 0.956065 | 1.215485 | 0.001940 | 0.001955 | 0.001896 |
| tuple_traits__no_variadic.test | RUN | 0.372997 | 0.956110 | 1.221077 | 0.001910 | 0.002094 | 0.001710 |
| transform_view.test | RUN | 0.494657 | 1.510314 | 1.953324 | 0.001986 | 0.002016 | 0.001817 |
| identity_view.test | RUN | 0.471478 | 1.460158 | 1.821367 | 0.001894 | 0.001924 | 0.001648 |
| vector_comparison.test | RUN | 0.310973 | 0.757838 | 1.113536 | 0.001679 | 0.001906 | 0.001912 |
| vector_construction.test | RUN | 0.316740 | 0.711399 | 1.051724 | 0.001792 | 0.001708 | 0.001958 |
| vector_conversion.test | RUN | 0.884248 | 3.130063 | 4.491417 | 0.001933 | 0.002072 | 0.001790 |
| vector_copy.test | RUN | 0.465415 | 1.372964 | 1.906244 | 0.001668 | 0.001663 | 0.001731 |
| vector_iterator.test | RUN | 0.312054 | 0.739882 | 0.994976 | 0.001936 | 0.001758 | 0.001808 |
| vector_make.test | RUN | 0.316120 | 0.787424 | 1.061495 | 0.001637 | 0.001873 | 0.001884 |
| vector_misc.test | RUN | 0.410540 | 0.934147 | 1.377022 | 0.001728 | 0.001905 | 0.001980 |
| vector_move.test | RUN | 0.314102 | 0.842266 | 1.040973 | 0.001879 | 0.001862 | 0.001757 |
| vector_mutate.test | RUN | 0.288842 | 0.630253 | 0.916013 | 0.001663 | 0.001935 | 0.001674 |
| vector_n.test | RUN | 0.357804 | 0.808583 | 1.214693 | 0.002039 | 0.002158 | 0.001968 |
| vector_nest.test | RUN | 1.234281 | 4.863960 | 6.437055 | 0.001918 | 0.001968 | 0.001958 |
| vector_hash.test | RUN | 0.419687 | 1.359383 | 1.378547 | 0.002061 | 0.002076 | 0.001861 |
| vector_tie.test | RUN | 0.295738 | 0.706956 | 1.038935 | 0.001794 | 0.001997 | 0.001651 |
| vector_traits__maybe_variadic.test | RUN | 0.322932 | 0.845983 | 1.004901 | 0.001947 | 0.002002 | 0.001957 |
| vector_traits__no_variadic.test | RUN | 0.357074 | 0.872848 | 1.158889 | 0.001528 | 0.001806 | 0.001872 |
| vector_value_at.test | RUN | 0.306310 | 0.666288 | 0.918766 | 0.001822 | 0.001680 | 0.001961 |
| zip_view.test | RUN | 0.615233 | 1.579734 | 2.366143 | 0.001976 | 0.001969 | 0.001606 |
| zip_view2.test | RUN | 0.510920 | 1.285070 | 1.819664 | 0.001899 | 0.001721 | 0.001611 |
| zip_view_ignore.test | RUN | 0.447746 | 1.200840 | 1.654733 | 0.001844 | 0.001783 | 0.002022 |
| repetitive_view.test | RUN | 0.768954 | 2.023667 | 3.051231 | 0.001438 | 0.001970 | 0.001730 |
| deduce_sequence.test | RUN | 0.367368 | 0.876415 | 1.235365 | 0.001892 | 0.001856 | 0.001914 |
| adapt_adt_named.test | RUN | 0.427533 | 1.227346 | 1.536770 | 0.001750 | 0.002006 | 0.002068 |
| adapt_adt_named_empty.test | RUN | 0.380671 | 0.959918 | 1.336625 | 0.001800 | 0.002102 | 0.002004 |
| adapt_adt.test | RUN | 0.474799 | 1.559747 | 1.776563 | 0.001802 | 0.002083 | 0.002060 |
| adapt_adt_empty.test | RUN | 0.366897 | 0.941369 | 1.312380 | 0.001891 | 0.002022 | 0.002068 |
| adapt_assoc_adt_named.test | RUN | 0.473832 | 1.239186 | 1.678927 | 0.001700 | 0.001988 | 0.001814 |
| adapt_assoc_adt_named_empty.test | RUN | 0.380328 | 0.948256 | 1.253679 | 0.001815 | 0.001955 | 0.002028 |
| adapt_assoc_adt.test | RUN | 0.490303 | 1.285397 | 1.762915 | 0.001752 | 0.002108 | 0.002016 |
| adapt_assoc_adt_empty.test | RUN | 0.374429 | 0.929184 | 1.259345 | 0.001661 | 0.002058 | 0.002010 |
| adapt_assoc_struct_named.test | RUN | 0.472357 | 1.235170 | 1.607164 | 0.001772 | 0.002142 | 0.001966 |
| adapt_assoc_struct_named_empty.test | RUN | 0.371831 | 0.959390 | 1.250988 | 0.001812 | 0.002065 | 0.002134 |
| adapt_assoc_struct.test | RUN | 0.422301 | 1.153179 | 1.530719 | 0.001732 | 0.002050 | 0.001720 |
| adapt_assoc_struct_empty.test | RUN | 0.365316 | 0.942546 | 1.318188 | 0.001881 | 0.002084 | 0.001972 |
| adapt_assoc_tpl_adt.test | RUN | 0.503782 | 1.349736 | 1.822097 | 0.001930 | 0.001882 | 0.002087 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.373898 | 0.957038 | 1.261287 | 0.001993 | 0.002023 | 0.002004 |
| adapt_assoc_tpl_struct.test | RUN | 0.410750 | 1.148348 | 1.515570 | 0.002042 | 0.002076 | 0.001648 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.373932 | 0.945881 | 1.271651 | 0.001876 | 0.002144 | 0.001724 |
| adapt_struct_named.test | RUN | 0.423187 | 1.150628 | 1.537954 | 0.001919 | 0.001775 | 0.001758 |
| adapt_struct_named_empty.test | RUN | 0.385466 | 0.946644 | 1.277433 | 0.001739 | 0.002076 | 0.001638 |
| adapt_struct.test | RUN | 0.457134 | 1.341143 | 1.687925 | 0.001898 | 0.002101 | 0.001994 |
| adapt_struct_empty.test | RUN | 0.368468 | 0.969407 | 1.301919 | 0.001883 | 0.002101 | 0.001966 |
| adapt_tpl_adt.test | RUN | 0.471650 | 1.518053 | 1.743543 | 0.001765 | 0.001928 | 0.001729 |
| adapt_tpl_adt_empty.test | RUN | 0.385412 | 0.970433 | 1.312663 | 0.001831 | 0.002041 | 0.001886 |
| adapt_tpl_struct.test | RUN | 0.400561 | 1.135384 | 1.392470 | 0.002044 | 0.001907 | 0.001964 |
| adapt_tpl_struct_empty.test | RUN | 0.373703 | 1.001815 | 1.276593 | 0.001906 | 0.001857 | 0.001839 |
| adt_attribute_proxy.test | RUN | 0.438059 | 0.972341 | 1.369468 | 0.001801 | 0.002084 | 0.001791 |
| define_struct.test | RUN | 0.530558 | 1.313623 | 1.795173 | 0.001808 | 0.002017 | 0.001970 |
| define_struct_empty.test | RUN | 0.444064 | 1.076304 | 1.434444 | 0.001945 | 0.001513 | 0.002018 |
| define_struct_move.test | RUN | 0.288922 | 0.620568 | 0.910684 | 0.001864 | 0.002034 | 0.001660 |
| define_struct_inline.test | RUN | 0.548282 | 1.590458 | 2.001242 | 0.001882 | 0.001730 | 0.001972 |
| define_struct_inline_empty.test | RUN | 0.447397 | 1.070743 | 1.445490 | 0.001904 | 0.001844 | 0.001986 |
| define_struct_inline_move.test | RUN | 0.300468 | 0.651471 | 0.920913 | 0.001685 | 0.001891 | 0.001747 |
| define_assoc_struct.test | RUN | 0.500705 | 1.258625 | 1.716125 | 0.001998 | 0.002110 | 0.001964 |
| define_assoc_struct_empty.test | RUN | 0.455937 | 1.091641 | 1.431126 | 0.001914 | 0.002200 | 0.001930 |
| define_assoc_struct_move.test | RUN | 0.286386 | 0.601282 | 0.917254 | 0.002417 | 0.001943 | 0.001581 |
| define_tpl_struct.test | RUN | 0.495789 | 1.262790 | 1.702622 | 0.002024 | 0.002162 | 0.001866 |
| define_tpl_struct_empty.test | RUN | 0.464749 | 1.106667 | 1.465403 | 0.001952 | 0.001875 | 0.002134 |
| define_tpl_struct_move.test | RUN | 0.295406 | 0.647350 | 0.902377 | 0.001862 | 0.001778 | 0.001631 |
| define_tpl_struct_inline.test | RUN | 0.528015 | 1.522871 | 1.887887 | 0.001828 | 0.001990 | 0.001809 |
| define_tpl_struct_inline_empty.test | RUN | 0.460204 | 1.071164 | 1.508499 | 0.001826 | 0.001868 | 0.001740 |
| define_tpl_struct_inline_move.test | RUN | 0.303159 | 0.676564 | 0.940085 | 0.001931 | 0.001947 | 0.001711 |
| define_assoc_tpl_struct.test | RUN | 0.506765 | 1.297937 | 1.759966 | 0.002064 | 0.002142 | 0.002035 |
| define_assoc_tpl_struct_empty.test | RUN | 0.458602 | 1.081593 | 1.468559 | 0.001698 | 0.001706 | 0.001926 |
| define_assoc_tpl_struct_move.test | RUN | 0.292538 | 0.625582 | 0.926276 | 0.001938 | 0.002080 | 0.001795 |
| std_tuple.test | RUN | 0.316322 | 0.721651 | 1.001942 | 0.001790 | 0.001740 | 0.001594 |
| std_tuple_iterator.test | RUN | 0.307687 | 0.753455 | 1.030287 | 0.001943 | 0.001897 | 0.001823 |
| ref_vector.test | RUN | 0.348572 | 0.724013 | 1.090524 | 0.002054 | 0.002052 | 0.002004 |
| flatten_view.test | RUN | 0.373115 | 0.918169 | 1.264532 | 0.002176 | 0.001964 | 0.002008 |
| github-159.test | COMPILE | 0.165754 | 0.348331 | 0.496690 | — | — | — |
| github-176.test | RUN | 0.340790 | 0.818027 | 1.071165 | 0.001903 | 0.001830 | 0.001912 |
| size.test | COMPILE | 0.303770 | 0.583109 | 0.836723 | — | — | — |
| fused.test | RUN | 0.401078 | 0.868638 | 1.283469 | 0.001711 | 0.001983 | 0.001940 |
| fused_function_object.test | RUN | 0.299224 | 0.695018 | 0.919364 | 0.001641 | 0.001865 | 0.001746 |
| fused_procedure.test | RUN | 0.386769 | 0.845759 | 1.237600 | 0.001881 | 0.002061 | 0.001952 |
| unfused.test | RUN | 0.317369 | 0.715483 | 1.014442 | 0.001695 | 0.001879 | 0.001990 |
| unfused_typed.test | RUN | 0.313014 | 0.738748 | 0.998458 | 0.001968 | 0.002044 | 0.001968 |
| make_fused.test | RUN | 0.406665 | 0.878154 | 1.313878 | 0.001688 | 0.001663 | 0.001751 |
| make_fused_function_object.test | RUN | 0.301525 | 0.688020 | 0.995875 | 0.001694 | 0.001904 | 0.001824 |
| make_fused_procedure.test | RUN | 0.391120 | 0.873287 | 1.220880 | 0.001924 | 0.001789 | 0.001985 |
| make_unfused.test | RUN | 0.302225 | 0.692884 | 1.019095 | 0.001976 | 0.002092 | 0.001838 |
| invoke.test | RUN | 0.799418 | 2.403266 | 3.283662 | 0.001909 | 0.001856 | 0.001689 |
| invoke_function_object.test | RUN | 0.383435 | 0.875509 | 1.306030 | 0.001918 | 0.002058 | 0.001938 |
| invoke_procedure.test | RUN | 0.640860 | 1.816959 | 2.443048 | 0.001723 | 0.001746 | 0.001706 |
| swap.test | RUN | 0.480619 | 1.140804 | 1.647054 | 0.001823 | 0.001858 | 0.001954 |
| is_sequence.test | COMPILE | 0.081302 | 0.163956 | 0.202975 | — | — | — |
| is_view.test | COMPILE | 0.080693 | 0.160114 | 0.205504 | — | — | — |
| pair_deque.test | COMPILE | 0.170038 | 0.359354 | 0.496051 | — | — | — |
| pair_list.test | COMPILE | 0.169816 | 0.358813 | 0.464359 | — | — | — |
| pair_map.test | COMPILE | 0.173390 | 0.357966 | 0.506040 | — | — | — |
| pair_set.test | COMPILE | 0.177534 | 0.360833 | 0.493230 | — | — | — |
| pair_vector.test | COMPILE | 0.175149 | 0.361719 | 0.482878 | — | — | — |
| pair_nest.test | COMPILE | 0.070078 | 0.152569 | 0.193791 | — | — | — |
| index_sequence.test | COMPILE | 0.060462 | 0.103632 | 0.143479 | — | — | — |
| and.test | COMPILE | 0.046795 | 0.075140 | 0.095642 | — | — | — |
| tag_of.test | COMPILE | 0.078380 | 0.154113 | 0.173468 | — | — | — |
| unused.test | COMPILE | 0.042687 | 0.097753 | 0.115031 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.068470 | 0.155904 | 0.169039 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.060727 | 0.099223 | 0.130530 | — | — | — |
| quick.test | RUN | 0.224792 | 0.443886 | 0.571291 | 0.000817 | 0.001444 | 0.001253 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.006×, 1.000× | 1.012× |
| clang | 1.000× | 0.998×, 1.002× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.001275s | 0.001252s | 0.001238s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.001211s | 0.001301s | 0.001275s | byte equality observed |
| adapt_adt_named.test | 10 | 0.001255s | 0.001221s | 0.001276s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.001289s | 0.001242s | 0.001300s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.001260s | 0.001254s | 0.001271s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.001260s | 0.001260s | 0.001252s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.001241s | 0.001316s | 0.001293s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.001239s | 0.001248s | 0.001191s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.001232s | 0.001252s | 0.001240s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.001231s | 0.001238s | 0.001289s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.001249s | 0.001252s | 0.001242s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.001215s | 0.001286s | 0.001281s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.001237s | 0.001275s | 0.001228s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.001250s | 0.001272s | 0.001220s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.001263s | 0.001287s | 0.001263s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.001251s | 0.001289s | 0.001261s | byte equality observed |
| adapt_struct.test | 10 | 0.001252s | 0.001275s | 0.001258s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.001218s | 0.001226s | 0.001227s | byte equality observed |
| adapt_struct_named.test | 9 | 0.001276s | 0.001228s | 0.001182s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.001221s | 0.001309s | 0.001192s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.001242s | 0.001297s | 0.001281s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.001205s | 0.001259s | 0.001236s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.001216s | 0.001258s | 0.001261s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.001213s | 0.001231s | 0.001225s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.001236s | 0.001258s | 0.001240s | byte equality observed |
| all.test | 10 | 0.001195s | 0.001226s | 0.001208s | byte equality observed |
| any.test | 10 | 0.001227s | 0.001230s | 0.001226s | byte equality observed |
| array.test | 10 | 0.001221s | 0.001285s | 0.001254s | byte equality observed |
| as_deque.test | 10 | 0.001199s | 0.001222s | 0.001223s | byte equality observed |
| as_list.test | 10 | 0.001238s | 0.001263s | 0.001216s | byte equality observed |
| as_map.test | 10 | 0.001273s | 0.001259s | 0.001274s | byte equality observed |
| as_map_assoc.test | 10 | 0.001310s | 0.001307s | 0.001241s | byte equality observed |
| as_set.test | 10 | 0.001292s | 0.001275s | 0.001237s | byte equality observed |
| as_vector.test | 10 | 0.001236s | 0.001246s | 0.001243s | byte equality observed |
| back_extended_deque.test | 10 | 0.001201s | 0.001239s | 0.001217s | byte equality observed |
| boost_array.test | 10 | 0.001251s | 0.001202s | 0.001247s | byte equality observed |
| boost_tuple.test | 10 | 0.001244s | 0.001225s | 0.001240s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.001194s | 0.001169s | 0.001205s | byte equality observed |
| clear.test | 10 | 0.001223s | 0.001249s | 0.001247s | byte equality observed |
| cons.test | 10 | 0.001245s | 0.001275s | 0.001260s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.001236s | 0.001242s | 0.001192s | byte equality observed |
| convert_deque.test | 10 | 0.001215s | 0.001199s | 0.001264s | byte equality observed |
| convert_list.test | 10 | 0.001201s | 0.001236s | 0.001238s | byte equality observed |
| convert_std_pair.test | 10 | 0.001227s | 0.001271s | 0.001238s | byte equality observed |
| convert_std_tuple.test | 10 | 0.001232s | 0.001254s | 0.001228s | byte equality observed |
| convert_vector.test | 10 | 0.001251s | 0.001213s | 0.001227s | byte equality observed |
| copy.test | 10 | 0.001239s | 0.001208s | 0.001246s | byte equality observed |
| count.test | 10 | 0.001225s | 0.001247s | 0.001214s | byte equality observed |
| count_if.test | 10 | 0.001231s | 0.001180s | 0.001249s | byte equality observed |
| deduce_sequence.test | 10 | 0.001298s | 0.001242s | 0.001180s | byte equality observed |
| define_assoc_struct.test | 10 | 0.001218s | 0.001220s | 0.001202s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.001223s | 0.001253s | 0.001192s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.001211s | 0.001197s | 0.001218s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.001217s | 0.001247s | 0.001219s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.001236s | 0.001235s | 0.001221s | byte equality observed |
| define_assoc_tpl_struct_move.test | 9 | 0.001189s | 0.001295s | 0.001183s | byte equality observed |
| define_struct.test | 10 | 0.001232s | 0.001214s | 0.001254s | byte equality observed |
| define_struct_empty.test | 9 | 0.001228s | 0.001219s | 0.001201s | byte equality observed |
| define_struct_inline.test | 8 | 0.001201s | 0.001208s | 0.001217s | byte equality observed |
| define_struct_inline_empty.test | 9 | 0.001235s | 0.001232s | 0.001181s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.001223s | 0.001177s | 0.001245s | byte equality observed |
| define_struct_move.test | 10 | 0.001217s | 0.001183s | 0.001195s | byte equality observed |
| define_tpl_struct.test | 10 | 0.001213s | 0.001243s | 0.001233s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.001266s | 0.001238s | 0.001239s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.001259s | 0.001266s | 0.001291s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.001252s | 0.001271s | 0.001226s | byte equality observed |
| define_tpl_struct_inline_move.test | 7 | 0.001201s | 0.001229s | 0.001230s | byte equality observed |
| define_tpl_struct_move.test | 9 | 0.001211s | 0.001228s | 0.001212s | byte equality observed |
| deque_comparison.test | 10 | 0.001231s | 0.001222s | 0.001243s | byte equality observed |
| deque_construction.test | 10 | 0.001188s | 0.001260s | 0.001208s | byte equality observed |
| deque_copy.test | 10 | 0.001195s | 0.001202s | 0.001209s | byte equality observed |
| deque_hash.test | 10 | 0.001212s | 0.001191s | 0.001223s | byte equality observed |
| deque_iterator.test | 10 | 0.001198s | 0.001182s | 0.001224s | byte equality observed |
| deque_make.test | 10 | 0.001192s | 0.001242s | 0.001206s | byte equality observed |
| deque_misc.test | 10 | 0.001203s | 0.001239s | 0.001177s | byte equality observed |
| deque_move.test | 9 | 0.001214s | 0.001258s | 0.001205s | byte equality observed |
| deque_mutate.test | 10 | 0.001184s | 0.001211s | 0.001198s | byte equality observed |
| deque_nest.test | 10 | 0.001212s | 0.001271s | 0.001184s | byte equality observed |
| deque_tie.test | 10 | 0.001199s | 0.001209s | 0.001231s | byte equality observed |
| deque_value_at.test | 10 | 0.001182s | 0.001296s | 0.001195s | byte equality observed |
| erase.test | 9 | 0.001238s | 0.001248s | 0.001230s | byte equality observed |
| erase_key.test | 10 | 0.001231s | 0.001270s | 0.001302s | byte equality observed |
| filter.test | 10 | 0.001213s | 0.001215s | 0.001264s | byte equality observed |
| filter_if.test | 10 | 0.001257s | 0.001260s | 0.001228s | byte equality observed |
| filter_view.test | 10 | 0.001277s | 0.001245s | 0.001260s | byte equality observed |
| find.test | 10 | 0.001262s | 0.001259s | 0.001237s | byte equality observed |
| find_if.test | 10 | 0.001263s | 0.001311s | 0.001213s | byte equality observed |
| flatten.test | 10 | 0.001290s | 0.001191s | 0.001252s | byte equality observed |
| flatten_view.test | 10 | 0.001216s | 0.001235s | 0.001247s | byte equality observed |
| fold.test | 10 | 0.001217s | 0.001266s | 0.001208s | byte equality observed |
| for_each.test | 10 | 0.001254s | 0.001263s | 0.001230s | byte equality observed |
| front_extended_deque.test | 10 | 0.001227s | 0.001201s | 0.001163s | byte equality observed |
| fused.test | 10 | 0.001199s | 0.001200s | 0.001176s | byte equality observed |
| fused_function_object.test | 10 | 0.001230s | 0.001254s | 0.001158s | byte equality observed |
| fused_procedure.test | 10 | 0.001197s | 0.001191s | 0.001174s | byte equality observed |
| github-176.test | 10 | 0.001219s | 0.001224s | 0.001177s | byte equality observed |
| hash.test | 10 | 0.001194s | 0.001224s | 0.001239s | byte equality observed |
| identity_view.test | 10 | 0.001248s | 0.001235s | 0.001232s | byte equality observed |
| insert.test | 10 | 0.001273s | 0.001250s | 0.001316s | byte equality observed |
| insert_range.test | 10 | 0.001277s | 0.001242s | 0.001248s | byte equality observed |
| invoke.test | 10 | 0.001187s | 0.001257s | 0.001251s | byte equality observed |
| invoke_function_object.test | 10 | 0.001182s | 0.001247s | 0.001193s | byte equality observed |
| invoke_procedure.test | 10 | 0.001194s | 0.001223s | 0.001201s | byte equality observed |
| io.test | 10 | 0.001357s | 0.001405s | 0.001378s | byte equality observed |
| iter_fold.test | 10 | 0.001278s | 0.001227s | 0.001208s | byte equality observed |
| iterator_range.test | 10 | 0.001263s | 0.001235s | 0.001249s | byte equality observed |
| join.test | 10 | 0.001203s | 0.001232s | 0.001183s | byte equality observed |
| joint_view.test | 10 | 0.001260s | 0.001265s | 0.001237s | byte equality observed |
| list_comparison.test | 10 | 0.001181s | 0.001196s | 0.001267s | byte equality observed |
| list_construction.test | 10 | 0.001240s | 0.001220s | 0.001202s | byte equality observed |
| list_copy.test | 10 | 0.001226s | 0.001201s | 0.001194s | byte equality observed |
| list_hash.test | 10 | 0.001243s | 0.001248s | 0.001202s | byte equality observed |
| list_iterator.test | 10 | 0.001187s | 0.001236s | 0.001271s | byte equality observed |
| list_make.test | 10 | 0.001201s | 0.001212s | 0.001181s | byte equality observed |
| list_misc.test | 10 | 0.001254s | 0.001271s | 0.001216s | byte equality observed |
| list_mutate.test | 10 | 0.001220s | 0.001203s | 0.001161s | byte equality observed |
| list_nest.test | 10 | 0.001236s | 0.001238s | 0.001173s | byte equality observed |
| list_tie.test | 10 | 0.001174s | 0.001197s | 0.001166s | byte equality observed |
| list_value_at.test | 10 | 0.001178s | 0.001170s | 0.001227s | byte equality observed |
| make_fused.test | 10 | 0.001219s | 0.001185s | 0.001211s | byte equality observed |
| make_fused_function_object.test | 10 | 0.001220s | 0.001219s | 0.001187s | byte equality observed |
| make_fused_procedure.test | 10 | 0.001217s | 0.001193s | 0.001205s | byte equality observed |
| make_list.test | 10 | 0.001255s | 0.001265s | 0.001220s | byte equality observed |
| make_unfused.test | 10 | 0.001228s | 0.001272s | 0.001224s | byte equality observed |
| make_vector.test | 10 | 0.001191s | 0.001222s | 0.001181s | byte equality observed |
| map.test | 10 | 0.001250s | 0.001226s | 0.001200s | byte equality observed |
| map_comparison.test | 10 | 0.001171s | 0.001256s | 0.001182s | byte equality observed |
| map_construction.test | 10 | 0.001181s | 0.001188s | 0.001176s | byte equality observed |
| map_copy.test | 10 | 0.001255s | 0.001250s | 0.001210s | byte equality observed |
| map_misc.test | 10 | 0.001209s | 0.001258s | 0.001169s | byte equality observed |
| map_move.test | 10 | 0.001210s | 0.001219s | 0.001199s | byte equality observed |
| map_mutate.test | 10 | 0.001198s | 0.001242s | 0.001194s | byte equality observed |
| map_tie.test | 10 | 0.001236s | 0.001218s | 0.001197s | byte equality observed |
| move.test | 10 | 0.001228s | 0.001226s | 0.001267s | byte equality observed |
| nil.test | 10 | 0.001221s | 0.001232s | 0.001194s | byte equality observed |
| none.test | 10 | 0.001213s | 0.001235s | 0.001202s | byte equality observed |
| nview.test | 9 | 0.001236s | 0.001217s | 0.001275s | byte equality observed |
| pop_back.test | 10 | 0.001230s | 0.001273s | 0.001238s | byte equality observed |
| pop_front.test | 10 | 0.001229s | 0.001282s | 0.001258s | byte equality observed |
| push_back.test | 10 | 0.001242s | 0.001235s | 0.001243s | byte equality observed |
| push_front.test | 10 | 0.001246s | 0.001276s | 0.001213s | byte equality observed |
| quick.test | 10 | 0.000579s | 0.001190s | 0.001228s | byte equality observed |
| ref_vector.test | 10 | 0.001234s | 0.001192s | 0.001193s | byte equality observed |
| remove.test | 10 | 0.001266s | 0.001229s | 0.001232s | byte equality observed |
| remove_if.test | 10 | 0.001257s | 0.001260s | 0.001236s | byte equality observed |
| repetitive_view.test | 10 | 0.001280s | 0.001213s | 0.001214s | byte equality observed |
| replace.test | 10 | 0.001212s | 0.001219s | 0.001191s | byte equality observed |
| replace_if.test | 10 | 0.001272s | 0.001201s | 0.001215s | byte equality observed |
| reverse.test | 10 | 0.001267s | 0.001274s | 0.001229s | byte equality observed |
| reverse_fold.test | 10 | 0.001249s | 0.001292s | 0.001279s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.001238s | 0.001281s | 0.001219s | byte equality observed |
| reverse_view.test | 10 | 0.001266s | 0.001250s | 0.001262s | byte equality observed |
| segmented_find.test | 9 | 0.001185s | 0.001191s | 0.001176s | byte equality observed |
| segmented_find_if.test | 10 | 0.001206s | 0.001184s | 0.001214s | byte equality observed |
| segmented_fold.test | 10 | 0.001200s | 0.001249s | 0.001222s | byte equality observed |
| segmented_for_each.test | 10 | 0.001225s | 0.001209s | 0.001202s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.001271s | 0.001216s | 0.001263s | byte equality observed |
| set.test | 9 | 0.001235s | 0.001292s | 0.001226s | byte equality observed |
| single_view.test | 10 | 0.001242s | 0.001253s | 0.001210s | byte equality observed |
| std_array.test | 10 | 0.001249s | 0.001236s | 0.001216s | byte equality observed |
| std_pair.test | 9 | 0.001231s | 0.001264s | 0.001216s | byte equality observed |
| std_tuple.test | 10 | 0.001185s | 0.001255s | 0.001208s | byte equality observed |
| std_tuple_iterator.test | 7 | 0.001196s | 0.001217s | 0.001186s | byte equality observed |
| swap.test | 9 | 0.001240s | 0.001241s | 0.001176s | byte equality observed |
| transform.test | 10 | 0.001235s | 0.001249s | 0.001264s | byte equality observed |
| transform_view.test | 10 | 0.001260s | 0.001265s | 0.001243s | byte equality observed |
| tuple_comparison.test | 10 | 0.001180s | 0.001191s | 0.001203s | byte equality observed |
| tuple_construction.test | 10 | 0.001223s | 0.001224s | 0.001185s | byte equality observed |
| tuple_conversion.test | 10 | 0.001230s | 0.001216s | 0.001207s | byte equality observed |
| tuple_copy.test | 10 | 0.001239s | 0.001195s | 0.001213s | byte equality observed |
| tuple_element.test | 10 | 0.001201s | 0.001194s | 0.001210s | byte equality observed |
| tuple_hash.test | 10 | 0.001256s | 0.001209s | 0.001195s | byte equality observed |
| tuple_make.test | 10 | 0.001208s | 0.001192s | 0.001250s | byte equality observed |
| tuple_misc.test | 10 | 0.001205s | 0.001187s | 0.001182s | byte equality observed |
| tuple_mutate.test | 10 | 0.001202s | 0.001262s | 0.001187s | byte equality observed |
| tuple_nest.test | 10 | 0.001204s | 0.001207s | 0.001187s | byte equality observed |
| tuple_tie.test | 10 | 0.001210s | 0.001213s | 0.001200s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.001220s | 0.001179s | 0.001180s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.001200s | 0.001198s | 0.001233s | byte equality observed |
| unfused.test | 10 | 0.001185s | 0.001213s | 0.001210s | byte equality observed |
| unfused_typed.test | 10 | 0.001248s | 0.001215s | 0.001240s | byte equality observed |
| vector_comparison.test | 10 | 0.001246s | 0.001234s | 0.001227s | byte equality observed |
| vector_construction.test | 10 | 0.001207s | 0.001204s | 0.001209s | byte equality observed |
| vector_conversion.test | 10 | 0.001207s | 0.001215s | 0.001217s | byte equality observed |
| vector_copy.test | 10 | 0.001205s | 0.001267s | 0.001191s | byte equality observed |
| vector_hash.test | 10 | 0.001222s | 0.001290s | 0.001208s | byte equality observed |
| vector_iterator.test | 10 | 0.001206s | 0.001209s | 0.001245s | byte equality observed |
| vector_make.test | 10 | 0.001233s | 0.001158s | 0.001212s | byte equality observed |
| vector_misc.test | 10 | 0.001261s | 0.001234s | 0.001225s | byte equality observed |
| vector_move.test | 10 | 0.001230s | 0.001245s | 0.001221s | byte equality observed |
| vector_mutate.test | 10 | 0.001227s | 0.001214s | 0.001160s | byte equality observed |
| vector_n.test | 10 | 0.001252s | 0.001229s | 0.001217s | byte equality observed |
| vector_nest.test | 10 | 0.001191s | 0.001297s | 0.001191s | byte equality observed |
| vector_tie.test | 10 | 0.001189s | 0.001218s | 0.001200s | byte equality observed |
| vector_traits__maybe_variadic.test | 9 | 0.001224s | 0.001202s | 0.001184s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.001193s | 0.001214s | 0.001201s | byte equality observed |
| vector_value_at.test | 10 | 0.001214s | 0.001204s | 0.001185s | byte equality observed |
| zip.test | 10 | 0.001190s | 0.001205s | 0.001189s | byte equality observed |
| zip2.test | 10 | 0.001192s | 0.001221s | 0.001183s | byte equality observed |
| zip_ignore.test | 10 | 0.001231s | 0.001233s | 0.001205s | byte equality observed |
| zip_view.test | 10 | 0.001234s | 0.001198s | 0.001205s | byte equality observed |
| zip_view2.test | 9 | 0.001200s | 0.001190s | 0.001197s | byte equality observed |
| zip_view_ignore.test | 10 | 0.001208s | 0.001199s | 0.001201s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
