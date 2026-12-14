# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.478964 | 1.028423 | 1.627236 | 0.001634 | 0.001797 | 0.001955 |
| any.test | RUN | 0.458711 | 0.960065 | 1.504563 | 0.001770 | 0.001939 | 0.001888 |
| clear.test | RUN | 0.335566 | 0.864037 | 1.231498 | 0.001856 | 0.001961 | 0.001988 |
| copy.test | RUN | 0.287178 | 0.648696 | 1.010331 | 0.001810 | 0.002086 | 0.002120 |
| count.test | RUN | 0.325459 | 0.733591 | 1.119918 | 0.002034 | 0.002050 | 0.002089 |
| count_if.test | RUN | 0.306935 | 0.697889 | 1.006655 | 0.001876 | 0.002062 | 0.002011 |
| erase.test | RUN | 0.430291 | 1.166074 | 1.598029 | 0.001724 | 0.002071 | 0.002063 |
| erase_key.test | RUN | 0.416925 | 1.150130 | 1.527712 | 0.001948 | 0.001920 | 0.002004 |
| filter.test | RUN | 0.377133 | 0.981779 | 1.384689 | 0.002140 | 0.002107 | 0.002022 |
| filter_if.test | RUN | 0.416568 | 1.180577 | 1.658384 | 0.002096 | 0.001733 | 0.002076 |
| find.test | RUN | 0.384035 | 0.811917 | 1.241977 | 0.001961 | 0.001935 | 0.001893 |
| find_if.test | RUN | 0.354854 | 0.777093 | 1.169128 | 0.001966 | 0.001892 | 0.001968 |
| fold.test | RUN | 0.381669 | 0.922754 | 1.407370 | 0.001880 | 0.002116 | 0.001884 |
| for_each.test | RUN | 0.344116 | 0.832439 | 1.220130 | 0.001699 | 0.002184 | 0.002138 |
| insert.test | RUN | 0.501338 | 1.469698 | 1.935972 | 0.001930 | 0.001964 | 0.001875 |
| insert_range.test | RUN | 0.509490 | 1.487015 | 1.939359 | 0.002032 | 0.001970 | 0.001746 |
| iter_fold.test | RUN | 0.599381 | 1.444985 | 2.291969 | 0.002082 | 0.002189 | 0.002152 |
| move.test | RUN | 0.294321 | 0.688081 | 0.983510 | 0.002166 | 0.002158 | 0.001982 |
| none.test | RUN | 0.485673 | 0.965476 | 1.589272 | 0.001964 | 0.001969 | 0.001330 |
| pop_back.test | RUN | 0.477362 | 1.267404 | 1.754227 | 0.001841 | 0.001801 | 0.002086 |
| pop_front.test | RUN | 0.394500 | 1.068520 | 1.440922 | 0.001920 | 0.001919 | 0.001601 |
| push_back.test | RUN | 0.492874 | 1.491355 | 1.848139 | 0.002019 | 0.002160 | 0.002112 |
| push_front.test | RUN | 0.430295 | 1.221093 | 1.641860 | 0.001952 | 0.002133 | 0.001743 |
| remove.test | RUN | 0.490897 | 1.396898 | 1.947105 | 0.001679 | 0.002102 | 0.001969 |
| remove_if.test | RUN | 0.436407 | 1.187346 | 1.629760 | 0.001768 | 0.002150 | 0.001771 |
| replace.test | RUN | 0.418796 | 1.134466 | 1.519044 | 0.001893 | 0.002093 | 0.001893 |
| replace_if.test | RUN | 0.407974 | 1.102825 | 1.532923 | 0.002138 | 0.001945 | 0.002068 |
| reverse_fold.test | RUN | 0.643130 | 1.623476 | 2.575160 | 0.001978 | 0.001822 | 0.002092 |
| reverse_iter_fold.test | RUN | 0.661899 | 1.673008 | 2.653135 | 0.001876 | 0.001948 | 0.001887 |
| reverse.test | RUN | 0.423025 | 1.155438 | 1.580616 | 0.001959 | 0.002130 | 0.001717 |
| segmented_for_each.test | RUN | 0.714212 | 2.191812 | 3.081218 | 0.001868 | 0.001956 | 0.001814 |
| segmented_find.test | RUN | 0.448989 | 1.170755 | 1.810676 | 0.001911 | 0.001900 | 0.002038 |
| segmented_find_if.test | RUN | 0.455246 | 1.205756 | 1.762694 | 0.001832 | 0.002050 | 0.001626 |
| segmented_fold.test | RUN | 0.573907 | 1.540719 | 2.186806 | 0.002077 | 0.001952 | 0.001902 |
| transform.test | RUN | 0.427020 | 1.203368 | 1.620009 | 0.002377 | 0.001976 | 0.002072 |
| join.test | RUN | 0.330069 | 0.780905 | 1.129443 | 0.001876 | 0.002096 | 0.002029 |
| zip.test | RUN | 0.578996 | 1.414831 | 2.160785 | 0.001993 | 0.002092 | 0.002017 |
| zip2.test | RUN | 0.544921 | 1.400018 | 2.066412 | 0.001970 | 0.002076 | 0.001939 |
| zip_ignore.test | RUN | 0.427655 | 0.944454 | 1.452269 | 0.001786 | 0.001860 | 0.002109 |
| flatten.test | RUN | 0.398076 | 1.049699 | 1.394955 | 0.001775 | 0.001895 | 0.002080 |
| ticket-5490.test | COMPILE | 0.217526 | 0.453602 | 0.605248 | — | — | — |
| as_deque.test | RUN | 0.390670 | 0.987844 | 1.519176 | 0.002037 | 0.001976 | 0.002079 |
| as_list.test | RUN | 0.432953 | 1.209190 | 1.606492 | 0.001789 | 0.001859 | 0.001840 |
| as_map.test | RUN | 0.429047 | 1.174237 | 1.631161 | 0.001821 | 0.001820 | 0.001744 |
| as_map_assoc.test | RUN | 0.420714 | 1.138701 | 1.534773 | 0.001723 | 0.001908 | 0.002102 |
| as_set.test | RUN | 0.484998 | 1.364133 | 1.877647 | 0.001804 | 0.001557 | 0.001878 |
| as_vector.test | RUN | 0.438899 | 1.211472 | 1.680025 | 0.001774 | 0.001891 | 0.001948 |
| boost_tuple.test | RUN | 0.443267 | 1.244561 | 1.618628 | 0.001565 | 0.001814 | 0.001466 |
| boost_tuple_iterator.test | RUN | 0.302514 | 0.752619 | 1.042836 | 0.001769 | 0.001740 | 0.002090 |
| cons.test | RUN | 0.543825 | 1.356293 | 1.981987 | 0.002005 | 0.001756 | 0.002118 |
| convert_boost_tuple.test | RUN | 0.343829 | 1.045439 | 1.315818 | 0.001774 | 0.001880 | 0.002044 |
| convert_deque.test | RUN | 0.348748 | 1.049194 | 1.267131 | 0.001783 | 0.001728 | 0.001478 |
| convert_list.test | RUN | 0.351560 | 1.066411 | 1.270297 | 0.001685 | 0.001757 | 0.001614 |
| convert_std_pair.test | RUN | 0.367638 | 1.053023 | 1.317951 | 0.001860 | 0.001968 | 0.001943 |
| convert_std_tuple.test | RUN | 0.349120 | 1.036209 | 1.266810 | 0.001618 | 0.001906 | 0.001716 |
| convert_vector.test | RUN | 0.355981 | 1.041454 | 1.289883 | 0.001888 | 0.001805 | 0.001542 |
| filter_view.test | RUN | 0.417637 | 1.095035 | 1.541887 | 0.001957 | 0.001846 | 0.002036 |
| hash.test | RUN | 0.418310 | 0.980953 | 1.497049 | 0.001897 | 0.001951 | 0.001617 |
| io.test | RUN | 0.427947 | 1.374928 | 1.746074 | 0.001894 | 0.002181 | 0.002341 |
| iterator_range.test | RUN | 0.389886 | 1.059621 | 1.464855 | 0.001873 | 0.001994 | 0.001976 |
| joint_view.test | RUN | 0.530810 | 1.743203 | 2.186352 | 0.002150 | 0.001973 | 0.001880 |
| list_comparison.test | RUN | 0.314339 | 0.764730 | 1.088580 | 0.001777 | 0.001869 | 0.001611 |
| list_construction.test | RUN | 0.307465 | 0.690555 | 0.997320 | 0.001700 | 0.001846 | 0.001649 |
| list_copy.test | RUN | 0.456102 | 1.296216 | 1.774237 | 0.001881 | 0.001554 | 0.002072 |
| list_iterator.test | RUN | 0.306668 | 0.753065 | 1.003187 | 0.001830 | 0.001947 | 0.001863 |
| list_hash.test | RUN | 0.422432 | 1.341966 | 1.484646 | 0.001749 | 0.002091 | 0.002160 |
| list_make.test | RUN | 0.322243 | 0.795100 | 1.119852 | 0.002022 | 0.001803 | 0.002099 |
| list_misc.test | RUN | 0.404890 | 0.959642 | 1.333315 | 0.001718 | 0.001849 | 0.002084 |
| list_mutate.test | RUN | 0.295085 | 0.614323 | 0.953387 | 0.001810 | 0.001908 | 0.001948 |
| list_nest.test | RUN | 0.580711 | 1.761362 | 2.495491 | 0.001698 | 0.001670 | 0.001571 |
| list_tie.test | RUN | 0.304547 | 0.720624 | 1.008480 | 0.001898 | 0.001732 | 0.002140 |
| list_value_at.test | RUN | 0.292940 | 0.654453 | 0.950160 | 0.001795 | 0.001862 | 0.001821 |
| deque_comparison.test | RUN | 0.321571 | 0.782122 | 1.104817 | 0.001690 | 0.001703 | 0.002016 |
| deque_construction.test | RUN | 0.314897 | 0.701158 | 1.028121 | 0.001816 | 0.002039 | 0.002010 |
| deque_copy.test | RUN | 0.445297 | 1.230307 | 1.646538 | 0.001650 | 0.001876 | 0.001931 |
| deque_iterator.test | RUN | 0.313309 | 0.737298 | 1.017453 | 0.001979 | 0.001926 | 0.002000 |
| deque_hash.test | RUN | 0.425930 | 1.311028 | 1.541675 | 0.001598 | 0.001940 | 0.002048 |
| deque_is_constructible.test | COMPILE | 0.165396 | 0.348260 | 0.472911 | — | — | — |
| deque_make.test | RUN | 0.312376 | 0.742605 | 1.024809 | 0.001768 | 0.001946 | 0.001942 |
| deque_misc.test | RUN | 0.402165 | 0.926333 | 1.324414 | 0.001790 | 0.001886 | 0.002007 |
| deque_move.test | RUN | 0.308352 | 0.819753 | 1.033336 | 0.001741 | 0.002066 | 0.001522 |
| deque_mutate.test | RUN | 0.290209 | 0.626950 | 0.925056 | 0.001706 | 0.002132 | 0.001949 |
| deque_nest.test | RUN | 0.848320 | 2.739577 | 3.856840 | 0.001891 | 0.001676 | 0.002081 |
| deque_tie.test | RUN | 0.288182 | 0.650987 | 1.017199 | 0.001974 | 0.002001 | 0.001862 |
| deque_value_at.test | RUN | 0.290527 | 0.688659 | 0.962065 | 0.001882 | 0.001932 | 0.001989 |
| front_extended_deque.test | RUN | 0.428792 | 0.953384 | 1.426823 | 0.001946 | 0.002070 | 0.001952 |
| back_extended_deque.test | RUN | 0.421693 | 0.972827 | 1.410021 | 0.001673 | 0.001946 | 0.002092 |
| make_list.test | RUN | 0.327881 | 0.821354 | 1.154419 | 0.001804 | 0.002072 | 0.001886 |
| make_vector.test | RUN | 0.314012 | 0.776030 | 1.068287 | 0.001880 | 0.001804 | 0.001527 |
| map.test | RUN | 0.416735 | 1.181642 | 1.537046 | 0.002095 | 0.002025 | 0.002034 |
| map_comparison.test | RUN | 0.316142 | 0.779589 | 1.073687 | 0.001864 | 0.002115 | 0.002102 |
| map_construction.test | RUN | 0.319548 | 0.724165 | 1.066177 | 0.001736 | 0.001810 | 0.001647 |
| map_copy.test | RUN | 0.378552 | 0.912246 | 1.305118 | 0.001978 | 0.002096 | 0.001893 |
| map_misc.test | RUN | 0.405022 | 0.939743 | 1.297009 | 0.001762 | 0.002052 | 0.001750 |
| map_move.test | RUN | 0.321147 | 0.780439 | 1.068492 | 0.001693 | 0.001711 | 0.001741 |
| map_mutate.test | RUN | 0.296890 | 0.641892 | 0.954723 | 0.001722 | 0.001702 | 0.001986 |
| map_tie.test | RUN | 0.297403 | 0.644766 | 0.969557 | 0.001894 | 0.001911 | 0.002070 |
| nil.test | RUN | 0.201222 | 0.436008 | 0.680611 | 0.002524 | 0.002114 | 0.001840 |
| nview.test | RUN | 0.388779 | 0.957297 | 1.381435 | 0.001909 | 0.002010 | 0.001892 |
| reverse_view.test | RUN | 0.514856 | 1.470927 | 1.947717 | 0.001884 | 0.002038 | 0.002112 |
| segmented_iterator_range.test | RUN | 0.608236 | 1.743893 | 2.459554 | 0.001777 | 0.001972 | 0.001948 |
| set.test | RUN | 0.393496 | 1.041122 | 1.390175 | 0.001974 | 0.002113 | 0.001856 |
| single_view.test | RUN | 0.346858 | 0.917952 | 1.276438 | 0.002042 | 0.002144 | 0.001831 |
| std_pair.test | RUN | 0.448211 | 1.166352 | 1.614270 | 0.001954 | 0.002106 | 0.001900 |
| boost_array.test | RUN | 0.377620 | 0.826398 | 1.233933 | 0.001840 | 0.001971 | 0.001930 |
| array.test | RUN | 0.378520 | 0.838912 | 1.207748 | 0.002002 | 0.001746 | 0.001988 |
| std_array.test | RUN | 0.373358 | 0.856738 | 1.170912 | 0.001988 | 0.001925 | 0.001808 |
| tuple_comparison.test | RUN | 0.337742 | 0.786569 | 1.112628 | 0.001954 | 0.002106 | 0.001898 |
| tuple_construction.test | RUN | 0.352169 | 0.809713 | 1.107112 | 0.001986 | 0.002101 | 0.001780 |
| tuple_conversion.test | RUN | 0.749467 | 2.345418 | 3.601536 | 0.001570 | 0.002110 | 0.001998 |
| tuple_copy.test | RUN | 0.488577 | 1.426046 | 1.910429 | 0.001907 | 0.001916 | 0.001575 |
| tuple_element.test | RUN | 0.331791 | 0.739436 | 1.099654 | 0.001742 | 0.001745 | 0.001920 |
| tuple_make.test | RUN | 0.335524 | 0.861351 | 1.171102 | 0.001694 | 0.002058 | 0.001845 |
| tuple_misc.test | RUN | 0.428772 | 0.987493 | 1.503662 | 0.002076 | 0.001848 | 0.001918 |
| tuple_mutate.test | RUN | 0.300410 | 0.670489 | 1.008189 | 0.002534 | 0.001844 | 0.001914 |
| tuple_nest.test | RUN | 1.237827 | 4.620750 | 6.642920 | 0.001900 | 0.002144 | 0.002112 |
| tuple_hash.test | RUN | 0.450881 | 1.410043 | 1.485396 | 0.001924 | 0.001854 | 0.001894 |
| tuple_tie.test | RUN | 0.323397 | 0.730261 | 1.144437 | 0.001888 | 0.002034 | 0.001469 |
| tuple_traits__maybe_variadic.test | RUN | 0.365228 | 0.902251 | 1.178300 | 0.002013 | 0.001936 | 0.002072 |
| tuple_traits__no_variadic.test | RUN | 0.397774 | 0.940257 | 1.331935 | 0.001803 | 0.002066 | 0.001976 |
| transform_view.test | RUN | 0.518677 | 1.519041 | 1.977656 | 0.001777 | 0.002028 | 0.001994 |
| identity_view.test | RUN | 0.482235 | 1.373914 | 1.847698 | 0.001962 | 0.001858 | 0.001856 |
| vector_comparison.test | RUN | 0.321700 | 0.765355 | 1.164776 | 0.001917 | 0.001824 | 0.002076 |
| vector_construction.test | RUN | 0.320694 | 0.686738 | 1.078832 | 0.001840 | 0.001974 | 0.002156 |
| vector_conversion.test | RUN | 0.898448 | 3.106701 | 4.571801 | 0.001937 | 0.001825 | 0.001874 |
| vector_copy.test | RUN | 0.470109 | 1.367781 | 1.914913 | 0.001728 | 0.001694 | 0.001683 |
| vector_iterator.test | RUN | 0.327195 | 0.781966 | 1.082574 | 0.001616 | 0.001826 | 0.002055 |
| vector_make.test | RUN | 0.321413 | 0.803748 | 1.130304 | 0.001971 | 0.001848 | 0.001714 |
| vector_misc.test | RUN | 0.420750 | 0.944931 | 1.423850 | 0.001719 | 0.001850 | 0.001928 |
| vector_move.test | RUN | 0.314130 | 0.834810 | 1.067972 | 0.001828 | 0.001783 | 0.001892 |
| vector_mutate.test | RUN | 0.285233 | 0.649356 | 0.950612 | 0.001694 | 0.001722 | 0.001602 |
| vector_n.test | RUN | 0.343590 | 0.810700 | 1.280765 | 0.002060 | 0.002149 | 0.002130 |
| vector_nest.test | RUN | 1.230789 | 4.799339 | 6.614883 | 0.002043 | 0.002077 | 0.002040 |
| vector_hash.test | RUN | 0.415367 | 1.330868 | 1.464172 | 0.001950 | 0.002121 | 0.001956 |
| vector_tie.test | RUN | 0.311872 | 0.724828 | 1.066942 | 0.001800 | 0.002020 | 0.001871 |
| vector_traits__maybe_variadic.test | RUN | 0.323799 | 0.878425 | 1.130799 | 0.001871 | 0.002007 | 0.002088 |
| vector_traits__no_variadic.test | RUN | 0.365532 | 0.873407 | 1.139909 | 0.001790 | 0.001853 | 0.002071 |
| vector_value_at.test | RUN | 0.298114 | 0.684057 | 0.992131 | 0.001835 | 0.001636 | 0.001700 |
| zip_view.test | RUN | 0.620180 | 1.641603 | 2.365659 | 0.001746 | 0.002077 | 0.002074 |
| zip_view2.test | RUN | 0.508125 | 1.198753 | 1.816606 | 0.002023 | 0.001682 | 0.001628 |
| zip_view_ignore.test | RUN | 0.469479 | 1.092538 | 1.704858 | 0.001708 | 0.001742 | 0.001902 |
| repetitive_view.test | RUN | 0.761964 | 2.000621 | 3.103924 | 0.001916 | 0.001989 | 0.002052 |
| deduce_sequence.test | RUN | 0.366886 | 0.858845 | 1.349649 | 0.001882 | 0.001904 | 0.002098 |
| adapt_adt_named.test | RUN | 0.442850 | 1.189566 | 1.477393 | 0.001837 | 0.001917 | 0.002060 |
| adapt_adt_named_empty.test | RUN | 0.383659 | 0.981632 | 1.336330 | 0.001836 | 0.001976 | 0.001985 |
| adapt_adt.test | RUN | 0.488317 | 1.589071 | 1.824858 | 0.001964 | 0.002180 | 0.002112 |
| adapt_adt_empty.test | RUN | 0.377817 | 0.958663 | 1.310322 | 0.002048 | 0.002007 | 0.001677 |
| adapt_assoc_adt_named.test | RUN | 0.492737 | 1.250507 | 1.750210 | 0.001814 | 0.002101 | 0.002028 |
| adapt_assoc_adt_named_empty.test | RUN | 0.382110 | 0.950289 | 1.333136 | 0.001939 | 0.002020 | 0.001904 |
| adapt_assoc_adt.test | RUN | 0.497537 | 1.296502 | 1.783913 | 0.001716 | 0.002037 | 0.002042 |
| adapt_assoc_adt_empty.test | RUN | 0.377408 | 0.972635 | 1.328253 | 0.001886 | 0.002080 | 0.002035 |
| adapt_assoc_struct_named.test | RUN | 0.477324 | 1.231688 | 1.682627 | 0.001726 | 0.001964 | 0.002152 |
| adapt_assoc_struct_named_empty.test | RUN | 0.374358 | 0.946468 | 1.327784 | 0.001812 | 0.002160 | 0.001846 |
| adapt_assoc_struct.test | RUN | 0.431472 | 1.152287 | 1.569600 | 0.001789 | 0.001763 | 0.001834 |
| adapt_assoc_struct_empty.test | RUN | 0.371668 | 0.960320 | 1.326315 | 0.001866 | 0.001825 | 0.001615 |
| adapt_assoc_tpl_adt.test | RUN | 0.507617 | 1.354746 | 1.827561 | 0.001708 | 0.002136 | 0.001940 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.374493 | 0.994355 | 1.338937 | 0.001812 | 0.002082 | 0.002088 |
| adapt_assoc_tpl_struct.test | RUN | 0.435464 | 1.115877 | 1.539177 | 0.001749 | 0.001803 | 0.002262 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.375760 | 0.971264 | 1.338540 | 0.001962 | 0.001766 | 0.001788 |
| adapt_struct_named.test | RUN | 0.440919 | 1.190171 | 1.536243 | 0.001840 | 0.002027 | 0.001792 |
| adapt_struct_named_empty.test | RUN | 0.388119 | 1.003648 | 1.323483 | 0.001694 | 0.001944 | 0.001750 |
| adapt_struct.test | RUN | 0.460220 | 1.313553 | 1.716564 | 0.001781 | 0.002074 | 0.002078 |
| adapt_struct_empty.test | RUN | 0.372802 | 0.965593 | 1.323586 | 0.001886 | 0.002018 | 0.001678 |
| adapt_tpl_adt.test | RUN | 0.473607 | 1.533522 | 1.803832 | 0.001800 | 0.001787 | 0.002021 |
| adapt_tpl_adt_empty.test | RUN | 0.376051 | 0.950530 | 1.335176 | 0.001961 | 0.002118 | 0.001942 |
| adapt_tpl_struct.test | RUN | 0.406320 | 1.099061 | 1.446957 | 0.001883 | 0.001670 | 0.001755 |
| adapt_tpl_struct_empty.test | RUN | 0.370575 | 0.968651 | 1.317908 | 0.001775 | 0.001799 | 0.001614 |
| adt_attribute_proxy.test | RUN | 0.440308 | 0.959649 | 1.376084 | 0.001978 | 0.002094 | 0.001896 |
| define_struct.test | RUN | 0.519924 | 1.338004 | 1.806494 | 0.002021 | 0.002196 | 0.002082 |
| define_struct_empty.test | RUN | 0.446326 | 1.082038 | 1.491087 | 0.001830 | 0.002040 | 0.002031 |
| define_struct_move.test | RUN | 0.302530 | 0.621445 | 0.935221 | 0.001914 | 0.002068 | 0.001796 |
| define_struct_inline.test | RUN | 0.543582 | 1.608614 | 2.067928 | 0.001864 | 0.002050 | 0.002111 |
| define_struct_inline_empty.test | RUN | 0.449615 | 1.070833 | 1.514912 | 0.001933 | 0.001601 | 0.001665 |
| define_struct_inline_move.test | RUN | 0.302031 | 0.649362 | 0.937040 | 0.001728 | 0.001875 | 0.001836 |
| define_assoc_struct.test | RUN | 0.508235 | 1.277574 | 1.787768 | 0.001967 | 0.001944 | 0.002123 |
| define_assoc_struct_empty.test | RUN | 0.443446 | 1.089838 | 1.503095 | 0.001766 | 0.002084 | 0.002067 |
| define_assoc_struct_move.test | RUN | 0.286879 | 0.617213 | 0.942779 | 0.001938 | 0.002146 | 0.002092 |
| define_tpl_struct.test | RUN | 0.485000 | 1.235783 | 1.732746 | 0.001678 | 0.001779 | 0.002000 |
| define_tpl_struct_empty.test | RUN | 0.451426 | 1.149746 | 1.506502 | 0.001840 | 0.002116 | 0.002135 |
| define_tpl_struct_move.test | RUN | 0.296060 | 0.629513 | 0.913902 | 0.001843 | 0.001734 | 0.002106 |
| define_tpl_struct_inline.test | RUN | 0.521088 | 1.488323 | 1.875331 | 0.001906 | 0.002056 | 0.002210 |
| define_tpl_struct_inline_empty.test | RUN | 0.453258 | 1.094014 | 1.511774 | 0.001705 | 0.002088 | 0.002066 |
| define_tpl_struct_inline_move.test | RUN | 0.293343 | 0.622621 | 0.937886 | 0.002046 | 0.002046 | 0.001765 |
| define_assoc_tpl_struct.test | RUN | 0.499576 | 1.272235 | 1.768588 | 0.001908 | 0.002209 | 0.001952 |
| define_assoc_tpl_struct_empty.test | RUN | 0.448398 | 1.087853 | 1.518068 | 0.001643 | 0.001809 | 0.001956 |
| define_assoc_tpl_struct_move.test | RUN | 0.290610 | 0.649273 | 0.941816 | 0.001766 | 0.001822 | 0.002073 |
| std_tuple.test | RUN | 0.310246 | 0.715367 | 0.991470 | 0.001792 | 0.001681 | 0.001634 |
| std_tuple_iterator.test | RUN | 0.306829 | 0.744110 | 1.032953 | 0.001763 | 0.001975 | 0.001894 |
| ref_vector.test | RUN | 0.341276 | 0.744288 | 1.086490 | 0.001789 | 0.002092 | 0.001999 |
| flatten_view.test | RUN | 0.374042 | 0.952546 | 1.310379 | 0.001892 | 0.002109 | 0.002072 |
| github-159.test | COMPILE | 0.168314 | 0.343671 | 0.511342 | — | — | — |
| github-176.test | RUN | 0.351289 | 0.827072 | 1.070690 | 0.001908 | 0.001882 | 0.002103 |
| size.test | COMPILE | 0.289556 | 0.619426 | 0.886271 | — | — | — |
| fused.test | RUN | 0.415846 | 0.881531 | 1.336913 | 0.001736 | 0.001896 | 0.001996 |
| fused_function_object.test | RUN | 0.311911 | 0.700345 | 0.978837 | 0.001636 | 0.002357 | 0.001834 |
| fused_procedure.test | RUN | 0.385550 | 0.839337 | 1.276328 | 0.001744 | 0.001954 | 0.001898 |
| unfused.test | RUN | 0.311012 | 0.687982 | 1.036705 | 0.001962 | 0.001827 | 0.001797 |
| unfused_typed.test | RUN | 0.316762 | 0.756108 | 1.003991 | 0.001777 | 0.002058 | 0.002014 |
| make_fused.test | RUN | 0.410937 | 0.884135 | 1.312325 | 0.001845 | 0.002158 | 0.001712 |
| make_fused_function_object.test | RUN | 0.302546 | 0.693829 | 1.015243 | 0.001826 | 0.002088 | 0.001711 |
| make_fused_procedure.test | RUN | 0.392796 | 0.857408 | 1.264731 | 0.001807 | 0.002072 | 0.001992 |
| make_unfused.test | RUN | 0.314784 | 0.709301 | 1.002130 | 0.002036 | 0.001842 | 0.001890 |
| invoke.test | RUN | 0.803629 | 2.421022 | 3.389072 | 0.001647 | 0.001902 | 0.002164 |
| invoke_function_object.test | RUN | 0.388677 | 0.891177 | 1.340602 | 0.001962 | 0.002102 | 0.001979 |
| invoke_procedure.test | RUN | 0.652520 | 1.805964 | 2.449721 | 0.001686 | 0.001930 | 0.002094 |
| swap.test | RUN | 0.455703 | 1.151138 | 1.689804 | 0.001638 | 0.002042 | 0.001996 |
| is_sequence.test | COMPILE | 0.080496 | 0.166978 | 0.202369 | — | — | — |
| is_view.test | COMPILE | 0.081055 | 0.165203 | 0.202630 | — | — | — |
| pair_deque.test | COMPILE | 0.171528 | 0.379855 | 0.513581 | — | — | — |
| pair_list.test | COMPILE | 0.171094 | 0.342125 | 0.505784 | — | — | — |
| pair_map.test | COMPILE | 0.177148 | 0.365614 | 0.494961 | — | — | — |
| pair_set.test | COMPILE | 0.179270 | 0.375467 | 0.493040 | — | — | — |
| pair_vector.test | COMPILE | 0.172461 | 0.360068 | 0.469609 | — | — | — |
| pair_nest.test | COMPILE | 0.071991 | 0.157883 | 0.192506 | — | — | — |
| index_sequence.test | COMPILE | 0.061461 | 0.103845 | 0.142386 | — | — | — |
| and.test | COMPILE | 0.044908 | 0.080236 | 0.090739 | — | — | — |
| tag_of.test | COMPILE | 0.075965 | 0.155514 | 0.191432 | — | — | — |
| unused.test | COMPILE | 0.043147 | 0.098541 | 0.119816 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.067467 | 0.157779 | 0.178033 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.060009 | 0.122954 | 0.185085 | — | — | — |
| quick.test | RUN | 0.213390 | 0.446649 | 0.570979 | 0.000722 | 0.001302 | 0.001371 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.000×, 1.001× | 0.999× |
| clang | 0.994× | 0.995×, 0.993× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.001275s | 0.001253s | 0.001273s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.001286s | 0.001243s | 0.001280s | byte equality observed |
| adapt_adt_named.test | 10 | 0.001237s | 0.001288s | 0.001247s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.001255s | 0.001256s | 0.001276s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.001254s | 0.001266s | 0.001232s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.001281s | 0.001220s | 0.001285s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.001247s | 0.001193s | 0.001260s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.001258s | 0.001209s | 0.001277s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.001239s | 0.001240s | 0.001239s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.001244s | 0.001269s | 0.001261s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.001248s | 0.001280s | 0.001268s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.001278s | 0.001330s | 0.001280s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.001283s | 0.001287s | 0.001200s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.001276s | 0.001274s | 0.001236s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.001269s | 0.001273s | 0.001209s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.001259s | 0.001301s | 0.001198s | byte equality observed |
| adapt_struct.test | 10 | 0.001291s | 0.001304s | 0.001294s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.001279s | 0.001263s | 0.001228s | byte equality observed |
| adapt_struct_named.test | 10 | 0.001261s | 0.001275s | 0.001244s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.001262s | 0.001216s | 0.001288s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.001232s | 0.001261s | 0.001235s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.001190s | 0.001300s | 0.001209s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.001230s | 0.001253s | 0.001220s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.001252s | 0.001314s | 0.001280s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.001205s | 0.001212s | 0.001236s | byte equality observed |
| all.test | 10 | 0.001257s | 0.001206s | 0.001231s | byte equality observed |
| any.test | 9 | 0.001222s | 0.001196s | 0.001213s | byte equality observed |
| array.test | 10 | 0.001207s | 0.001176s | 0.001192s | byte equality observed |
| as_deque.test | 10 | 0.001235s | 0.001223s | 0.001174s | byte equality observed |
| as_list.test | 10 | 0.001279s | 0.001223s | 0.001236s | byte equality observed |
| as_map.test | 10 | 0.001258s | 0.001177s | 0.001230s | byte equality observed |
| as_map_assoc.test | 10 | 0.001272s | 0.001171s | 0.001241s | byte equality observed |
| as_set.test | 10 | 0.001270s | 0.001239s | 0.001256s | byte equality observed |
| as_vector.test | 10 | 0.001305s | 0.001248s | 0.001298s | byte equality observed |
| back_extended_deque.test | 10 | 0.001190s | 0.001214s | 0.001205s | byte equality observed |
| boost_array.test | 10 | 0.001218s | 0.001214s | 0.001229s | byte equality observed |
| boost_tuple.test | 10 | 0.001251s | 0.001250s | 0.001226s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.001230s | 0.001202s | 0.001255s | byte equality observed |
| clear.test | 10 | 0.001230s | 0.001229s | 0.001272s | byte equality observed |
| cons.test | 10 | 0.001300s | 0.001303s | 0.001274s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.001203s | 0.001215s | 0.001255s | byte equality observed |
| convert_deque.test | 10 | 0.001240s | 0.001245s | 0.001234s | byte equality observed |
| convert_list.test | 10 | 0.001227s | 0.001178s | 0.001206s | byte equality observed |
| convert_std_pair.test | 10 | 0.001217s | 0.001197s | 0.001207s | byte equality observed |
| convert_std_tuple.test | 10 | 0.001214s | 0.001228s | 0.001253s | byte equality observed |
| convert_vector.test | 10 | 0.001261s | 0.001202s | 0.001218s | byte equality observed |
| copy.test | 10 | 0.001171s | 0.001238s | 0.001215s | byte equality observed |
| count.test | 10 | 0.001220s | 0.001215s | 0.001199s | byte equality observed |
| count_if.test | 10 | 0.001206s | 0.001169s | 0.001222s | byte equality observed |
| deduce_sequence.test | 10 | 0.001197s | 0.001196s | 0.001212s | byte equality observed |
| define_assoc_struct.test | 10 | 0.001285s | 0.001210s | 0.001285s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.001235s | 0.001240s | 0.001236s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.001230s | 0.001167s | 0.001262s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.001230s | 0.001217s | 0.001244s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.001232s | 0.001268s | 0.001198s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.001246s | 0.001236s | 0.001222s | byte equality observed |
| define_struct.test | 10 | 0.001252s | 0.001283s | 0.001262s | byte equality observed |
| define_struct_empty.test | 10 | 0.001265s | 0.001298s | 0.001267s | byte equality observed |
| define_struct_inline.test | 10 | 0.001300s | 0.001259s | 0.001267s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.001271s | 0.001258s | 0.001275s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.001203s | 0.001202s | 0.001223s | byte equality observed |
| define_struct_move.test | 10 | 0.001201s | 0.001168s | 0.001201s | byte equality observed |
| define_tpl_struct.test | 10 | 0.001224s | 0.001240s | 0.001238s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.001209s | 0.001236s | 0.001259s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.001265s | 0.001312s | 0.001263s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.001229s | 0.001234s | 0.001243s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.001231s | 0.001195s | 0.001240s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.001210s | 0.001183s | 0.001188s | byte equality observed |
| deque_comparison.test | 10 | 0.001211s | 0.001220s | 0.001207s | byte equality observed |
| deque_construction.test | 10 | 0.001270s | 0.001246s | 0.001228s | byte equality observed |
| deque_copy.test | 10 | 0.001285s | 0.001231s | 0.001246s | byte equality observed |
| deque_hash.test | 10 | 0.001207s | 0.001261s | 0.001206s | byte equality observed |
| deque_iterator.test | 10 | 0.001199s | 0.001230s | 0.001218s | byte equality observed |
| deque_make.test | 10 | 0.001195s | 0.001208s | 0.001222s | byte equality observed |
| deque_misc.test | 10 | 0.001254s | 0.001236s | 0.001241s | byte equality observed |
| deque_move.test | 10 | 0.001216s | 0.001240s | 0.001213s | byte equality observed |
| deque_mutate.test | 10 | 0.001260s | 0.001192s | 0.001218s | byte equality observed |
| deque_nest.test | 10 | 0.001216s | 0.001214s | 0.001206s | byte equality observed |
| deque_tie.test | 10 | 0.001203s | 0.001240s | 0.001228s | byte equality observed |
| deque_value_at.test | 10 | 0.001223s | 0.001257s | 0.001239s | byte equality observed |
| erase.test | 10 | 0.001221s | 0.001258s | 0.001268s | byte equality observed |
| erase_key.test | 10 | 0.001269s | 0.001302s | 0.001232s | byte equality observed |
| filter.test | 10 | 0.001272s | 0.001242s | 0.001217s | byte equality observed |
| filter_if.test | 10 | 0.001282s | 0.001233s | 0.001263s | byte equality observed |
| filter_view.test | 10 | 0.001247s | 0.001273s | 0.001296s | byte equality observed |
| find.test | 10 | 0.001301s | 0.001322s | 0.001279s | byte equality observed |
| find_if.test | 10 | 0.001290s | 0.001251s | 0.001220s | byte equality observed |
| flatten.test | 10 | 0.001282s | 0.001254s | 0.001276s | byte equality observed |
| flatten_view.test | 10 | 0.001285s | 0.001257s | 0.001231s | byte equality observed |
| fold.test | 10 | 0.001280s | 0.001216s | 0.001256s | byte equality observed |
| for_each.test | 10 | 0.001261s | 0.001214s | 0.001208s | byte equality observed |
| front_extended_deque.test | 10 | 0.001211s | 0.001215s | 0.001261s | byte equality observed |
| fused.test | 10 | 0.001182s | 0.001229s | 0.001213s | byte equality observed |
| fused_function_object.test | 10 | 0.001204s | 0.001199s | 0.001236s | byte equality observed |
| fused_procedure.test | 10 | 0.001217s | 0.001223s | 0.001202s | byte equality observed |
| github-176.test | 10 | 0.001197s | 0.001228s | 0.001177s | byte equality observed |
| hash.test | 10 | 0.001188s | 0.001244s | 0.001190s | byte equality observed |
| identity_view.test | 10 | 0.001234s | 0.001250s | 0.001263s | byte equality observed |
| insert.test | 10 | 0.001263s | 0.001213s | 0.001282s | byte equality observed |
| insert_range.test | 10 | 0.001240s | 0.001210s | 0.001257s | byte equality observed |
| invoke.test | 8 | 0.001229s | 0.001210s | 0.001212s | byte equality observed |
| invoke_function_object.test | 10 | 0.001206s | 0.001209s | 0.001206s | byte equality observed |
| invoke_procedure.test | 10 | 0.001222s | 0.001172s | 0.001208s | byte equality observed |
| io.test | 10 | 0.001392s | 0.001384s | 0.001418s | byte equality observed |
| iter_fold.test | 10 | 0.001250s | 0.001274s | 0.001264s | byte equality observed |
| iterator_range.test | 10 | 0.001259s | 0.001262s | 0.001249s | byte equality observed |
| join.test | 10 | 0.001239s | 0.001224s | 0.001179s | byte equality observed |
| joint_view.test | 10 | 0.001272s | 0.001285s | 0.001265s | byte equality observed |
| list_comparison.test | 10 | 0.001224s | 0.001194s | 0.001235s | byte equality observed |
| list_construction.test | 8 | 0.001244s | 0.001268s | 0.001206s | byte equality observed |
| list_copy.test | 10 | 0.001228s | 0.001229s | 0.001231s | byte equality observed |
| list_hash.test | 10 | 0.001218s | 0.001207s | 0.001194s | byte equality observed |
| list_iterator.test | 10 | 0.001218s | 0.001210s | 0.001189s | byte equality observed |
| list_make.test | 10 | 0.001244s | 0.001236s | 0.001200s | byte equality observed |
| list_misc.test | 10 | 0.001196s | 0.001241s | 0.001209s | byte equality observed |
| list_mutate.test | 10 | 0.001263s | 0.001249s | 0.001236s | byte equality observed |
| list_nest.test | 10 | 0.001219s | 0.001200s | 0.001254s | byte equality observed |
| list_tie.test | 10 | 0.001254s | 0.001192s | 0.001208s | byte equality observed |
| list_value_at.test | 10 | 0.001206s | 0.001196s | 0.001208s | byte equality observed |
| make_fused.test | 10 | 0.001233s | 0.001213s | 0.001208s | byte equality observed |
| make_fused_function_object.test | 10 | 0.001249s | 0.001222s | 0.001175s | byte equality observed |
| make_fused_procedure.test | 10 | 0.001187s | 0.001245s | 0.001213s | byte equality observed |
| make_list.test | 10 | 0.001214s | 0.001219s | 0.001232s | byte equality observed |
| make_unfused.test | 10 | 0.001231s | 0.001248s | 0.001279s | byte equality observed |
| make_vector.test | 10 | 0.001241s | 0.001227s | 0.001250s | byte equality observed |
| map.test | 10 | 0.001251s | 0.001275s | 0.001221s | byte equality observed |
| map_comparison.test | 10 | 0.001216s | 0.001191s | 0.001233s | byte equality observed |
| map_construction.test | 9 | 0.001220s | 0.001232s | 0.001206s | byte equality observed |
| map_copy.test | 8 | 0.001211s | 0.001201s | 0.001220s | byte equality observed |
| map_misc.test | 8 | 0.001277s | 0.001219s | 0.001196s | byte equality observed |
| map_move.test | 10 | 0.001233s | 0.001257s | 0.001221s | byte equality observed |
| map_mutate.test | 10 | 0.001267s | 0.001211s | 0.001255s | byte equality observed |
| map_tie.test | 10 | 0.001218s | 0.001245s | 0.001163s | byte equality observed |
| move.test | 10 | 0.001213s | 0.001222s | 0.001146s | byte equality observed |
| nil.test | 10 | 0.001223s | 0.001266s | 0.001174s | byte equality observed |
| none.test | 10 | 0.001231s | 0.001210s | 0.001176s | byte equality observed |
| nview.test | 9 | 0.001222s | 0.001172s | 0.001223s | byte equality observed |
| pop_back.test | 10 | 0.001307s | 0.001303s | 0.001247s | byte equality observed |
| pop_front.test | 10 | 0.001294s | 0.001277s | 0.001304s | byte equality observed |
| push_back.test | 10 | 0.001280s | 0.001281s | 0.001260s | byte equality observed |
| push_front.test | 10 | 0.001286s | 0.001263s | 0.001242s | byte equality observed |
| quick.test | 10 | 0.000582s | 0.001177s | 0.001168s | byte equality observed |
| ref_vector.test | 10 | 0.001227s | 0.001182s | 0.001168s | byte equality observed |
| remove.test | 10 | 0.001244s | 0.001253s | 0.001261s | byte equality observed |
| remove_if.test | 10 | 0.001252s | 0.001284s | 0.001224s | byte equality observed |
| repetitive_view.test | 10 | 0.001299s | 0.001259s | 0.001201s | byte equality observed |
| replace.test | 10 | 0.001254s | 0.001231s | 0.001195s | byte equality observed |
| replace_if.test | 10 | 0.001313s | 0.001293s | 0.001278s | byte equality observed |
| reverse.test | 10 | 0.001296s | 0.001246s | 0.001276s | byte equality observed |
| reverse_fold.test | 10 | 0.001229s | 0.001255s | 0.001282s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.001247s | 0.001296s | 0.001282s | byte equality observed |
| reverse_view.test | 10 | 0.001267s | 0.001258s | 0.001300s | byte equality observed |
| segmented_find.test | 10 | 0.001214s | 0.001290s | 0.001187s | byte equality observed |
| segmented_find_if.test | 10 | 0.001228s | 0.001187s | 0.001205s | byte equality observed |
| segmented_fold.test | 10 | 0.001219s | 0.001208s | 0.001233s | byte equality observed |
| segmented_for_each.test | 10 | 0.001227s | 0.001245s | 0.001239s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.001279s | 0.001270s | 0.001270s | byte equality observed |
| set.test | 10 | 0.001303s | 0.001229s | 0.001217s | byte equality observed |
| single_view.test | 10 | 0.001268s | 0.001216s | 0.001206s | byte equality observed |
| std_array.test | 10 | 0.001223s | 0.001183s | 0.001197s | byte equality observed |
| std_pair.test | 10 | 0.001222s | 0.001245s | 0.001237s | byte equality observed |
| std_tuple.test | 10 | 0.001196s | 0.001264s | 0.001218s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.001217s | 0.001256s | 0.001228s | byte equality observed |
| swap.test | 10 | 0.001228s | 0.001211s | 0.001209s | byte equality observed |
| transform.test | 10 | 0.001250s | 0.001264s | 0.001214s | byte equality observed |
| transform_view.test | 10 | 0.001271s | 0.001313s | 0.001255s | byte equality observed |
| tuple_comparison.test | 10 | 0.001238s | 0.001197s | 0.001218s | byte equality observed |
| tuple_construction.test | 10 | 0.001204s | 0.001224s | 0.001224s | byte equality observed |
| tuple_conversion.test | 10 | 0.001210s | 0.001238s | 0.001263s | byte equality observed |
| tuple_copy.test | 8 | 0.001212s | 0.001201s | 0.001208s | byte equality observed |
| tuple_element.test | 10 | 0.001212s | 0.001225s | 0.001223s | byte equality observed |
| tuple_hash.test | 10 | 0.001240s | 0.001219s | 0.001239s | byte equality observed |
| tuple_make.test | 10 | 0.001226s | 0.001222s | 0.001221s | byte equality observed |
| tuple_misc.test | 10 | 0.001245s | 0.001298s | 0.001213s | byte equality observed |
| tuple_mutate.test | 10 | 0.001244s | 0.001215s | 0.001195s | byte equality observed |
| tuple_nest.test | 10 | 0.001217s | 0.001219s | 0.001227s | byte equality observed |
| tuple_tie.test | 10 | 0.001200s | 0.001219s | 0.001198s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.001228s | 0.001248s | 0.001240s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.001213s | 0.001207s | 0.001262s | byte equality observed |
| unfused.test | 10 | 0.001205s | 0.001224s | 0.001232s | byte equality observed |
| unfused_typed.test | 10 | 0.001203s | 0.001191s | 0.001259s | byte equality observed |
| vector_comparison.test | 9 | 0.001251s | 0.001182s | 0.001223s | byte equality observed |
| vector_construction.test | 10 | 0.001217s | 0.001208s | 0.001219s | byte equality observed |
| vector_conversion.test | 10 | 0.001209s | 0.001249s | 0.001153s | byte equality observed |
| vector_copy.test | 8 | 0.001246s | 0.001211s | 0.001213s | byte equality observed |
| vector_hash.test | 10 | 0.001206s | 0.001240s | 0.001221s | byte equality observed |
| vector_iterator.test | 10 | 0.001213s | 0.001196s | 0.001241s | byte equality observed |
| vector_make.test | 10 | 0.001262s | 0.001205s | 0.001222s | byte equality observed |
| vector_misc.test | 10 | 0.001231s | 0.001218s | 0.001192s | byte equality observed |
| vector_move.test | 9 | 0.001218s | 0.001235s | 0.001244s | byte equality observed |
| vector_mutate.test | 10 | 0.001203s | 0.001194s | 0.001183s | byte equality observed |
| vector_n.test | 6 | 0.001255s | 0.001296s | 0.001205s | byte equality observed |
| vector_nest.test | 10 | 0.001246s | 0.001202s | 0.001239s | byte equality observed |
| vector_tie.test | 10 | 0.001189s | 0.001223s | 0.001181s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.001229s | 0.001240s | 0.001193s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.001237s | 0.001238s | 0.001186s | byte equality observed |
| vector_value_at.test | 9 | 0.001223s | 0.001213s | 0.001223s | byte equality observed |
| zip.test | 10 | 0.001200s | 0.001198s | 0.001212s | byte equality observed |
| zip2.test | 10 | 0.001223s | 0.001198s | 0.001189s | byte equality observed |
| zip_ignore.test | 10 | 0.001267s | 0.001221s | 0.001184s | byte equality observed |
| zip_view.test | 10 | 0.001248s | 0.001246s | 0.001193s | byte equality observed |
| zip_view2.test | 8 | 0.001222s | 0.001249s | 0.001201s | byte equality observed |
| zip_view_ignore.test | 10 | 0.001172s | 0.001182s | 0.001173s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
