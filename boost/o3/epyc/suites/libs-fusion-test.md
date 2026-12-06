# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.291221 | 0.568936 | 0.702102 | 0.001450 | 0.001424 | 0.001287 |
| any.test | RUN | 0.280080 | 0.527332 | 0.674580 | 0.001700 | 0.001518 | 0.001340 |
| clear.test | RUN | 0.204009 | 0.494012 | 0.559403 | 0.001617 | 0.001591 | 0.001493 |
| copy.test | RUN | 0.175615 | 0.363297 | 0.439936 | 0.001612 | 0.001740 | 0.001536 |
| count.test | RUN | 0.193219 | 0.412806 | 0.533825 | 0.001831 | 0.001770 | 0.001452 |
| count_if.test | RUN | 0.185209 | 0.382528 | 0.487808 | 0.001578 | 0.001840 | 0.001531 |
| erase.test | RUN | 0.259144 | 0.689584 | 0.781660 | 0.001722 | 0.001771 | 0.001339 |
| erase_key.test | RUN | 0.257257 | 0.678481 | 0.749333 | 0.001431 | 0.001609 | 0.001529 |
| filter.test | RUN | 0.216359 | 0.577945 | 0.640002 | 0.001515 | 0.001846 | 0.001632 |
| filter_if.test | RUN | 0.244315 | 0.664370 | 0.746955 | 0.001600 | 0.001601 | 0.001715 |
| find.test | RUN | 0.206178 | 0.457578 | 0.564656 | 0.001353 | 0.001474 | 0.001324 |
| find_if.test | RUN | 0.195658 | 0.432635 | 0.527260 | 0.001686 | 0.001514 | 0.001468 |
| fold.test | RUN | 0.222882 | 0.527528 | 0.635801 | 0.001593 | 0.001658 | 0.001638 |
| for_each.test | RUN | 0.197959 | 0.487062 | 0.559595 | 0.001564 | 0.001770 | 0.001752 |
| insert.test | RUN | 0.289175 | 0.816061 | 0.917713 | 0.001636 | 0.001613 | 0.001454 |
| insert_range.test | RUN | 0.289868 | 0.818463 | 0.924352 | 0.001870 | 0.001553 | 0.001317 |
| iter_fold.test | RUN | 0.364015 | 0.789558 | 1.057139 | 0.001659 | 0.001858 | 0.001630 |
| move.test | RUN | 0.174671 | 0.390557 | 0.456330 | 0.001759 | 0.001744 | 0.001530 |
| none.test | RUN | 0.285923 | 0.564043 | 0.670899 | 0.001875 | 0.001750 | 0.001819 |
| pop_back.test | RUN | 0.292048 | 0.743374 | 0.816994 | 0.001915 | 0.001550 | 0.001344 |
| pop_front.test | RUN | 0.233704 | 0.597836 | 0.666921 | 0.001810 | 0.001744 | 0.001480 |
| push_back.test | RUN | 0.297416 | 0.857810 | 0.877178 | 0.001804 | 0.001742 | 0.001723 |
| push_front.test | RUN | 0.266606 | 0.685703 | 0.757144 | 0.001533 | 0.001749 | 0.001719 |
| remove.test | RUN | 0.293090 | 0.804191 | 0.879830 | 0.001687 | 0.001810 | 0.001625 |
| remove_if.test | RUN | 0.267905 | 0.665551 | 0.743562 | 0.001885 | 0.001693 | 0.001652 |
| replace.test | RUN | 0.256222 | 0.636861 | 0.692003 | 0.001836 | 0.001743 | 0.001584 |
| replace_if.test | RUN | 0.250656 | 0.619193 | 0.691814 | 0.001747 | 0.001758 | 0.001402 |
| reverse_fold.test | RUN | 0.378695 | 0.921492 | 1.134295 | 0.001784 | 0.001742 | 0.001576 |
| reverse_iter_fold.test | RUN | 0.386095 | 0.954239 | 1.195032 | 0.001632 | 0.001604 | 0.001623 |
| reverse.test | RUN | 0.228390 | 0.674763 | 0.687679 | 0.001541 | 0.001774 | 0.001492 |
| segmented_for_each.test | RUN | 0.412681 | 1.217229 | 1.369863 | 0.001426 | 0.001749 | 0.001464 |
| segmented_find.test | RUN | 0.260246 | 0.622299 | 0.757426 | 0.001693 | 0.001739 | 0.001488 |
| segmented_find_if.test | RUN | 0.254694 | 0.659098 | 0.782356 | 0.001706 | 0.001434 | 0.001727 |
| segmented_fold.test | RUN | 0.324756 | 0.829504 | 1.011787 | 0.001709 | 0.001740 | 0.001773 |
| transform.test | RUN | 0.251092 | 0.695868 | 0.726909 | 0.001542 | 0.001691 | 0.001585 |
| join.test | RUN | 0.192970 | 0.429379 | 0.507330 | 0.001807 | 0.001558 | 0.001544 |
| zip.test | RUN | 0.341366 | 0.772708 | 0.978182 | 0.001920 | 0.001694 | 0.001614 |
| zip2.test | RUN | 0.342567 | 0.750253 | 0.920686 | 0.001532 | 0.001620 | 0.001622 |
| zip_ignore.test | RUN | 0.258039 | 0.518854 | 0.630374 | 0.001484 | 0.001519 | 0.001664 |
| flatten.test | RUN | 0.237886 | 0.579796 | 0.655707 | 0.001628 | 0.001736 | 0.001547 |
| ticket-5490.test | COMPILE | 0.123602 | 0.250979 | 0.288677 | — | — | — |
| as_deque.test | RUN | 0.240475 | 0.542900 | 0.680533 | 0.001805 | 0.001722 | 0.001604 |
| as_list.test | RUN | 0.263495 | 0.675082 | 0.746075 | 0.001343 | 0.001466 | 0.001534 |
| as_map.test | RUN | 0.261840 | 0.658783 | 0.746456 | 0.001596 | 0.001525 | 0.001617 |
| as_map_assoc.test | RUN | 0.259836 | 0.626962 | 0.690265 | 0.001241 | 0.001648 | 0.001290 |
| as_set.test | RUN | 0.289691 | 0.783582 | 0.906319 | 0.001574 | 0.001333 | 0.001607 |
| as_vector.test | RUN | 0.259963 | 0.722110 | 0.796255 | 0.001534 | 0.001482 | 0.001365 |
| boost_tuple.test | RUN | 0.256274 | 0.670399 | 0.760465 | 0.001251 | 0.001640 | 0.001568 |
| boost_tuple_iterator.test | RUN | 0.180220 | 0.394753 | 0.458991 | 0.001734 | 0.001801 | 0.001735 |
| cons.test | RUN | 0.322125 | 0.749970 | 0.864230 | 0.001824 | 0.004050 | 0.001490 |
| convert_boost_tuple.test | RUN | 0.205037 | 0.568536 | 0.576338 | 0.001728 | 0.001376 | 0.001300 |
| convert_deque.test | RUN | 0.204872 | 0.575894 | 0.571758 | 0.001282 | 0.002526 | 0.001651 |
| convert_list.test | RUN | 0.203692 | 0.595008 | 0.577510 | 0.001487 | 0.001359 | 0.001217 |
| convert_std_pair.test | RUN | 0.220998 | 0.662520 | 0.602139 | 0.001526 | 0.001726 | 0.001484 |
| convert_std_tuple.test | RUN | 0.212021 | 0.592987 | 0.582868 | 0.001782 | 0.001576 | 0.001678 |
| convert_vector.test | RUN | 0.211678 | 0.593561 | 0.593138 | 0.001573 | 0.001673 | 0.001483 |
| filter_view.test | RUN | 0.256198 | 0.629813 | 0.702165 | 0.001908 | 0.002890 | 0.001583 |
| hash.test | RUN | 0.248692 | 0.591431 | 0.660408 | 0.001553 | 0.001655 | 0.001450 |
| io.test | RUN | 0.262870 | 0.808833 | 0.823877 | 0.001614 | 0.002078 | 0.001745 |
| iterator_range.test | RUN | 0.247273 | 0.605948 | 0.661768 | 0.001670 | 0.001683 | 0.001510 |
| joint_view.test | RUN | 0.328092 | 0.970780 | 1.009808 | 0.001858 | 0.001596 | 0.001572 |
| list_comparison.test | RUN | 0.181303 | 0.417603 | 0.460234 | 0.001356 | 0.001552 | 0.001288 |
| list_construction.test | RUN | 0.180937 | 0.409510 | 0.463838 | 0.001512 | 0.001722 | 0.001600 |
| list_copy.test | RUN | 0.267571 | 0.728820 | 0.790067 | 0.001448 | 0.001606 | 0.001496 |
| list_iterator.test | RUN | 0.173777 | 0.413682 | 0.419867 | 0.001728 | 0.001489 | 0.001561 |
| list_hash.test | RUN | 0.241957 | 0.774785 | 0.654216 | 0.001574 | 0.001732 | 0.001296 |
| list_make.test | RUN | 0.184377 | 0.447161 | 0.487737 | 0.001768 | 0.001501 | 0.001455 |
| list_misc.test | RUN | 0.249021 | 0.522973 | 0.607538 | 0.001624 | 0.001552 | 0.001513 |
| list_mutate.test | RUN | 0.174428 | 0.357697 | 0.401143 | 0.001564 | 0.001536 | 0.001619 |
| list_nest.test | RUN | 0.381427 | 0.984039 | 1.133249 | 0.001826 | 0.001652 | 0.001500 |
| list_tie.test | RUN | 0.220073 | 0.405839 | 0.442443 | 0.002116 | 0.001587 | 0.001605 |
| list_value_at.test | RUN | 0.238962 | 0.365666 | 0.462125 | 0.001554 | 0.001891 | 0.001650 |
| deque_comparison.test | RUN | 0.248972 | 0.417891 | 0.479690 | 0.001493 | 0.001406 | 0.001467 |
| deque_construction.test | RUN | 0.186668 | 0.406110 | 0.486843 | 0.001790 | 0.001774 | 0.001445 |
| deque_copy.test | RUN | 0.263296 | 0.684596 | 0.744999 | 0.001902 | 0.001624 | 0.001584 |
| deque_iterator.test | RUN | 0.184927 | 0.425962 | 0.451975 | 0.001666 | 0.001706 | 0.001266 |
| deque_hash.test | RUN | 0.255447 | 0.760962 | 0.671554 | 0.001584 | 0.001676 | 0.001536 |
| deque_is_constructible.test | COMPILE | 0.099965 | 0.179966 | 0.218300 | — | — | — |
| deque_make.test | RUN | 0.189364 | 0.404033 | 0.490958 | 0.001807 | 0.001696 | 0.001536 |
| deque_misc.test | RUN | 0.240516 | 0.512617 | 0.583143 | 0.001472 | 0.001744 | 0.001517 |
| deque_move.test | RUN | 0.188292 | 0.440337 | 0.449197 | 0.001526 | 0.001468 | 0.001564 |
| deque_mutate.test | RUN | 0.175298 | 0.337363 | 0.396929 | 0.001477 | 0.001747 | 0.001544 |
| deque_nest.test | RUN | 0.484763 | 1.584918 | 1.816484 | 0.001792 | 0.001608 | 0.001464 |
| deque_tie.test | RUN | 0.169624 | 0.358765 | 0.427993 | 0.001521 | 0.001663 | 0.001626 |
| deque_value_at.test | RUN | 0.167127 | 0.365128 | 0.436173 | 0.001516 | 0.001671 | 0.001709 |
| front_extended_deque.test | RUN | 0.246277 | 0.518775 | 0.643713 | 0.001780 | 0.001944 | 0.001708 |
| back_extended_deque.test | RUN | 0.234903 | 0.559849 | 0.629689 | 0.001495 | 0.001599 | 0.001411 |
| make_list.test | RUN | 0.185106 | 0.438598 | 0.514054 | 0.001495 | 0.001829 | 0.001575 |
| make_vector.test | RUN | 0.190420 | 0.436919 | 0.480750 | 0.001825 | 0.004142 | 0.001482 |
| map.test | RUN | 0.257054 | 0.711152 | 0.705058 | 0.001802 | 0.001891 | 0.001390 |
| map_comparison.test | RUN | 0.193411 | 0.455993 | 0.469792 | 0.001831 | 0.001693 | 0.001615 |
| map_construction.test | RUN | 0.193118 | 0.416108 | 0.464101 | 0.001593 | 0.001733 | 0.001475 |
| map_copy.test | RUN | 0.231245 | 0.543900 | 0.586754 | 0.001847 | 0.001834 | 0.001514 |
| map_misc.test | RUN | 0.248526 | 0.526025 | 0.572952 | 0.001901 | 0.001768 | 0.001301 |
| map_move.test | RUN | 0.195680 | 0.461753 | 0.459631 | 0.001898 | 0.001620 | 0.001545 |
| map_mutate.test | RUN | 0.181201 | 0.378426 | 0.398301 | 0.001489 | 0.001460 | 0.001260 |
| map_tie.test | RUN | 0.193643 | 0.367770 | 0.416780 | 0.001883 | 0.001755 | 0.001660 |
| nil.test | RUN | 0.125616 | 0.257460 | 0.295443 | 0.001834 | 0.001776 | 0.001625 |
| nview.test | RUN | 0.240388 | 0.530723 | 0.605185 | 0.001746 | 0.001775 | 0.001698 |
| reverse_view.test | RUN | 0.304946 | 0.844302 | 0.936214 | 0.001674 | 0.001836 | 0.001422 |
| segmented_iterator_range.test | RUN | 0.369428 | 1.047213 | 1.174128 | 0.001938 | 0.001767 | 0.001668 |
| set.test | RUN | 0.237148 | 0.602748 | 0.654690 | 0.001448 | 0.001853 | 0.001603 |
| single_view.test | RUN | 0.210226 | 0.551198 | 0.586805 | 0.001830 | 0.001731 | 0.001544 |
| std_pair.test | RUN | 0.265128 | 0.713430 | 0.775768 | 0.001848 | 0.001654 | 0.001654 |
| boost_array.test | RUN | 0.218301 | 0.493189 | 0.580289 | 0.001678 | 0.001828 | 0.001520 |
| array.test | RUN | 0.214209 | 0.502888 | 0.556682 | 0.001520 | 0.001608 | 0.001687 |
| std_array.test | RUN | 0.214068 | 0.487818 | 0.533577 | 0.001576 | 0.001800 | 0.001617 |
| tuple_comparison.test | RUN | 0.197533 | 0.459713 | 0.510423 | 0.001782 | 0.001793 | 0.001768 |
| tuple_construction.test | RUN | 0.199384 | 0.452074 | 0.507328 | 0.001738 | 0.001813 | 0.001764 |
| tuple_conversion.test | RUN | 0.425077 | 1.365780 | 1.733078 | 0.001635 | 0.001940 | 0.001527 |
| tuple_copy.test | RUN | 0.284669 | 0.786936 | 0.903526 | 0.001771 | 0.001552 | 0.001244 |
| tuple_element.test | RUN | 0.184614 | 0.419691 | 0.498758 | 0.001340 | 0.001658 | 0.001561 |
| tuple_make.test | RUN | 0.204718 | 0.477564 | 0.552846 | 0.001705 | 0.001623 | 0.001724 |
| tuple_misc.test | RUN | 0.257006 | 0.561617 | 0.660517 | 0.001548 | 0.001626 | 0.001575 |
| tuple_mutate.test | RUN | 0.183828 | 0.370631 | 0.493948 | 0.001680 | 0.001402 | 0.001573 |
| tuple_nest.test | RUN | 0.721712 | 2.756440 | 3.340924 | 0.001600 | 0.001545 | 0.001665 |
| tuple_hash.test | RUN | 0.267237 | 0.748601 | 0.713723 | 0.001860 | 0.001574 | 0.001462 |
| tuple_tie.test | RUN | 0.198535 | 0.417203 | 0.490088 | 0.001509 | 0.001606 | 0.001592 |
| tuple_traits__maybe_variadic.test | RUN | 0.207790 | 0.476774 | 0.521552 | 0.001822 | 0.001589 | 0.001670 |
| tuple_traits__no_variadic.test | RUN | 0.239458 | 0.503936 | 0.590823 | 0.001877 | 0.001773 | 0.001692 |
| transform_view.test | RUN | 0.313055 | 0.829622 | 0.943585 | 0.001443 | 0.001798 | 0.001554 |
| identity_view.test | RUN | 0.300553 | 0.784159 | 0.882032 | 0.001780 | 0.001690 | 0.001718 |
| vector_comparison.test | RUN | 0.191360 | 0.417837 | 0.535413 | 0.001602 | 0.001700 | 0.001713 |
| vector_construction.test | RUN | 0.195039 | 0.414111 | 0.513111 | 0.001654 | 0.001583 | 0.001803 |
| vector_conversion.test | RUN | 0.503951 | 1.763090 | 2.199320 | 0.001772 | 0.001579 | 0.001622 |
| vector_copy.test | RUN | 0.268779 | 0.767385 | 0.888803 | 0.001585 | 0.001527 | 0.001536 |
| vector_iterator.test | RUN | 0.180956 | 0.399279 | 0.464876 | 0.001434 | 0.001596 | 0.001555 |
| vector_make.test | RUN | 0.191379 | 0.426459 | 0.495233 | 0.001666 | 0.001567 | 0.001631 |
| vector_misc.test | RUN | 0.233450 | 0.506909 | 0.609258 | 0.001509 | 0.001742 | 0.001496 |
| vector_move.test | RUN | 0.180478 | 0.448780 | 0.507738 | 0.001767 | 0.001749 | 0.001486 |
| vector_mutate.test | RUN | 0.168362 | 0.344025 | 0.416441 | 0.001397 | 0.001463 | 0.001233 |
| vector_n.test | RUN | 0.197934 | 0.464967 | 0.540900 | 0.001742 | 0.001660 | 0.001517 |
| vector_nest.test | RUN | 0.695462 | 2.900302 | 3.241151 | 0.001521 | 0.001563 | 0.001383 |
| vector_hash.test | RUN | 0.239567 | 0.738132 | 0.649577 | 0.001436 | 0.001729 | 0.001636 |
| vector_tie.test | RUN | 0.178687 | 0.392427 | 0.429607 | 0.001596 | 0.001647 | 0.001544 |
| vector_traits__maybe_variadic.test | RUN | 0.189597 | 0.444683 | 0.470886 | 0.001715 | 0.001772 | 0.001521 |
| vector_traits__no_variadic.test | RUN | 0.199123 | 0.475644 | 0.531971 | 0.001744 | 0.001526 | 0.001493 |
| vector_value_at.test | RUN | 0.169140 | 0.356389 | 0.425517 | 0.001654 | 0.001528 | 0.001736 |
| zip_view.test | RUN | 0.348912 | 0.826751 | 1.110143 | 0.001753 | 0.001542 | 0.001692 |
| zip_view2.test | RUN | 0.272417 | 0.668610 | 0.839677 | 0.001514 | 0.001427 | 0.001490 |
| zip_view_ignore.test | RUN | 0.256470 | 0.644079 | 0.723177 | 0.001552 | 0.001426 | 0.001646 |
| repetitive_view.test | RUN | 0.449719 | 1.154927 | 1.517298 | 0.001686 | 0.001760 | 0.001752 |
| deduce_sequence.test | RUN | 0.206128 | 0.507554 | 0.645872 | 0.001482 | 0.001392 | 0.001402 |
| adapt_adt_named.test | RUN | 0.251124 | 0.703452 | 0.762525 | 0.001563 | 0.001644 | 0.001702 |
| adapt_adt_named_empty.test | RUN | 0.218488 | 0.555785 | 0.635946 | 0.001721 | 0.001646 | 0.001468 |
| adapt_adt.test | RUN | 0.288768 | 0.923961 | 0.897037 | 0.001602 | 0.001822 | 0.001437 |
| adapt_adt_empty.test | RUN | 0.220160 | 0.563756 | 0.614697 | 0.001747 | 0.001751 | 0.001570 |
| adapt_assoc_adt_named.test | RUN | 0.283861 | 0.723861 | 0.826295 | 0.001532 | 0.001390 | 0.001678 |
| adapt_assoc_adt_named_empty.test | RUN | 0.221934 | 0.588159 | 0.621628 | 0.001768 | 0.001454 | 0.001776 |
| adapt_assoc_adt.test | RUN | 0.291921 | 0.782831 | 0.902891 | 0.001496 | 0.001649 | 0.001774 |
| adapt_assoc_adt_empty.test | RUN | 0.224814 | 0.566236 | 0.621174 | 0.001750 | 0.001551 | 0.001713 |
| adapt_assoc_struct_named.test | RUN | 0.287203 | 0.705558 | 0.819678 | 0.001509 | 0.001648 | 0.001679 |
| adapt_assoc_struct_named_empty.test | RUN | 0.218501 | 0.558474 | 0.632352 | 0.001726 | 0.001514 | 0.001607 |
| adapt_assoc_struct.test | RUN | 0.249496 | 0.649906 | 0.754246 | 0.001843 | 0.001433 | 0.001838 |
| adapt_assoc_struct_empty.test | RUN | 0.214407 | 0.545066 | 0.618921 | 0.001633 | 0.001663 | 0.001399 |
| adapt_assoc_tpl_adt.test | RUN | 0.304441 | 0.755725 | 0.860315 | 0.001806 | 0.001666 | 0.001803 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.227389 | 0.557995 | 0.610917 | 0.001829 | 0.001576 | 0.001756 |
| adapt_assoc_tpl_struct.test | RUN | 0.290147 | 0.638557 | 0.721450 | 0.001538 | 0.001510 | 0.001519 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.256587 | 0.545717 | 0.622662 | 0.001771 | 0.001396 | 0.001362 |
| adapt_struct_named.test | RUN | 0.249286 | 0.651007 | 0.754042 | 0.001806 | 0.001486 | 0.001742 |
| adapt_struct_named_empty.test | RUN | 0.217671 | 0.539230 | 0.633020 | 0.001449 | 0.001658 | 0.001848 |
| adapt_struct.test | RUN | 0.269814 | 0.761139 | 0.856807 | 0.001505 | 0.001654 | 0.001720 |
| adapt_struct_empty.test | RUN | 0.219477 | 0.559080 | 0.641472 | 0.001575 | 0.001576 | 0.001653 |
| adapt_tpl_adt.test | RUN | 0.278313 | 0.885628 | 0.880960 | 0.001508 | 0.001872 | 0.001477 |
| adapt_tpl_adt_empty.test | RUN | 0.222201 | 0.561795 | 0.624283 | 0.001624 | 0.001781 | 0.001578 |
| adapt_tpl_struct.test | RUN | 0.231691 | 0.595425 | 0.728985 | 0.001744 | 0.001712 | 0.001820 |
| adapt_tpl_struct_empty.test | RUN | 0.219230 | 0.560818 | 0.650546 | 0.001283 | 0.001604 | 0.001668 |
| adt_attribute_proxy.test | RUN | 0.241892 | 0.547896 | 0.659573 | 0.001770 | 0.001782 | 0.001361 |
| define_struct.test | RUN | 0.293090 | 0.778380 | 0.865971 | 0.001698 | 0.001757 | 0.001394 |
| define_struct_empty.test | RUN | 0.256480 | 0.639654 | 0.707853 | 0.001448 | 0.001494 | 0.001629 |
| define_struct_move.test | RUN | 0.167207 | 0.366382 | 0.418962 | 0.001652 | 0.001700 | 0.001590 |
| define_struct_inline.test | RUN | 0.315432 | 0.925777 | 1.010735 | 0.001778 | 0.001723 | 0.001645 |
| define_struct_inline_empty.test | RUN | 0.259869 | 0.628847 | 0.751906 | 0.001275 | 0.001284 | 0.001525 |
| define_struct_inline_move.test | RUN | 0.171306 | 0.365407 | 0.463575 | 0.001546 | 0.001652 | 0.001772 |
| define_assoc_struct.test | RUN | 0.294701 | 0.747524 | 0.831798 | 0.001759 | 0.001820 | 0.001665 |
| define_assoc_struct_empty.test | RUN | 0.260344 | 0.628650 | 0.715772 | 0.001575 | 0.001812 | 0.001733 |
| define_assoc_struct_move.test | RUN | 0.166594 | 0.350052 | 0.427211 | 0.001558 | 0.001746 | 0.001625 |
| define_tpl_struct.test | RUN | 0.284646 | 0.747721 | 0.815901 | 0.001578 | 0.001880 | 0.001368 |
| define_tpl_struct_empty.test | RUN | 0.270464 | 0.641903 | 0.704712 | 0.001742 | 0.001554 | 0.001520 |
| define_tpl_struct_move.test | RUN | 0.171779 | 0.365482 | 0.431527 | 0.001808 | 0.001793 | 0.001106 |
| define_tpl_struct_inline.test | RUN | 0.302103 | 0.884886 | 0.951879 | 0.001504 | 0.001514 | 0.001770 |
| define_tpl_struct_inline_empty.test | RUN | 0.265498 | 0.651259 | 0.730915 | 0.001641 | 0.001742 | 0.001615 |
| define_tpl_struct_inline_move.test | RUN | 0.175997 | 0.372230 | 0.452821 | 0.001559 | 0.001508 | 0.001785 |
| define_assoc_tpl_struct.test | RUN | 0.298220 | 0.782709 | 0.830273 | 0.001745 | 0.001840 | 0.001696 |
| define_assoc_tpl_struct_empty.test | RUN | 0.260341 | 0.659175 | 0.719207 | 0.001630 | 0.001840 | 0.001519 |
| define_assoc_tpl_struct_move.test | RUN | 0.171774 | 0.376278 | 0.422580 | 0.001346 | 0.001662 | 0.001818 |
| std_tuple.test | RUN | 0.178262 | 0.420649 | 0.484887 | 0.001623 | 0.001602 | 0.001240 |
| std_tuple_iterator.test | RUN | 0.176066 | 0.443217 | 0.461655 | 0.001492 | 0.001831 | 0.001703 |
| ref_vector.test | RUN | 0.196422 | 0.439013 | 0.512396 | 0.001778 | 0.001695 | 0.001777 |
| flatten_view.test | RUN | 0.218409 | 0.534202 | 0.623932 | 0.001623 | 0.001716 | 0.001478 |
| github-159.test | COMPILE | 0.096210 | 0.196447 | 0.235102 | — | — | — |
| github-176.test | RUN | 0.193182 | 0.487092 | 0.507132 | 0.001764 | 0.001785 | 0.001303 |
| size.test | COMPILE | 0.170213 | 0.321288 | 0.413949 | — | — | — |
| fused.test | RUN | 0.231319 | 0.517403 | 0.586082 | 0.001577 | 0.001515 | 0.001572 |
| fused_function_object.test | RUN | 0.174651 | 0.412236 | 0.447075 | 0.001661 | 0.001512 | 0.001644 |
| fused_procedure.test | RUN | 0.222868 | 0.517854 | 0.561739 | 0.001840 | 0.001676 | 0.001410 |
| unfused.test | RUN | 0.181786 | 0.395290 | 0.464122 | 0.001772 | 0.001744 | 0.001347 |
| unfused_typed.test | RUN | 0.186677 | 0.421869 | 0.490549 | 0.001678 | 0.001708 | 0.001690 |
| make_fused.test | RUN | 0.230099 | 0.504497 | 0.595987 | 0.001596 | 0.001564 | 0.001606 |
| make_fused_function_object.test | RUN | 0.176075 | 0.389152 | 0.456101 | 0.001456 | 0.001432 | 0.001692 |
| make_fused_procedure.test | RUN | 0.224934 | 0.483304 | 0.570725 | 0.001812 | 0.001772 | 0.001465 |
| make_unfused.test | RUN | 0.177671 | 0.395836 | 0.451481 | 0.001752 | 0.001796 | 0.001650 |
| invoke.test | RUN | 0.444232 | 1.337952 | 1.586753 | 0.001673 | 0.001419 | 0.001557 |
| invoke_function_object.test | RUN | 0.214470 | 0.494184 | 0.582633 | 0.001850 | 0.001715 | 0.001642 |
| invoke_procedure.test | RUN | 0.350514 | 1.003435 | 1.193585 | 0.002080 | 0.001566 | 0.001710 |
| swap.test | RUN | 0.269661 | 0.600939 | 0.716121 | 0.001321 | 0.001732 | 0.001770 |
| is_sequence.test | COMPILE | 0.047408 | 0.093632 | 0.099937 | — | — | — |
| is_view.test | COMPILE | 0.047085 | 0.092677 | 0.099063 | — | — | — |
| pair_deque.test | COMPILE | 0.097712 | 0.194011 | 0.224811 | — | — | — |
| pair_list.test | COMPILE | 0.097331 | 0.194990 | 0.219900 | — | — | — |
| pair_map.test | COMPILE | 0.099506 | 0.211553 | 0.229323 | — | — | — |
| pair_set.test | COMPILE | 0.103140 | 0.203600 | 0.231008 | — | — | — |
| pair_vector.test | COMPILE | 0.098636 | 0.200700 | 0.229958 | — | — | — |
| pair_nest.test | COMPILE | 0.043108 | 0.083791 | 0.091305 | — | — | — |
| index_sequence.test | COMPILE | 0.035586 | 0.059868 | 0.071495 | — | — | — |
| and.test | COMPILE | 0.027894 | 0.045194 | 0.054307 | — | — | — |
| tag_of.test | COMPILE | 0.047067 | 0.093478 | 0.096169 | — | — | — |
| unused.test | COMPILE | 0.027259 | 0.062883 | 0.059922 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.042663 | 0.079368 | 0.077928 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.039520 | 0.072267 | 0.084573 | — | — | — |
| quick.test | RUN | 0.128038 | 0.281894 | 0.286032 | 0.000533 | 0.001219 | 0.001186 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.976× | 0.962×, 0.991× | 0.989× |
| clang | 0.996× | 0.993×, 1.000× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.001005s | 0.000940s | 0.001015s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000977s | 0.000927s | 0.001013s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000992s | 0.000943s | 0.001001s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000996s | 0.000936s | 0.000985s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000996s | 0.000945s | 0.001009s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000988s | 0.000941s | 0.001033s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000978s | 0.000936s | 0.001020s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000968s | 0.000935s | 0.001043s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.001021s | 0.000927s | 0.001008s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000987s | 0.000939s | 0.001067s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000996s | 0.000942s | 0.001047s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000991s | 0.000921s | 0.001033s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.001003s | 0.000924s | 0.001003s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.001002s | 0.000917s | 0.001021s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.001038s | 0.000949s | 0.001045s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000997s | 0.000939s | 0.001074s | byte equality observed |
| adapt_struct.test | 10 | 0.001014s | 0.000954s | 0.001141s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.001013s | 0.000923s | 0.001090s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000995s | 0.000950s | 0.001031s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.001012s | 0.000938s | 0.001019s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.001007s | 0.000928s | 0.001085s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.001025s | 0.000920s | 0.001222s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.001015s | 0.000919s | 0.001170s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.001013s | 0.000917s | 0.001032s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000992s | 0.000914s | 0.001066s | byte equality observed |
| all.test | 10 | 0.000969s | 0.000965s | 0.001029s | byte equality observed |
| any.test | 10 | 0.000992s | 0.000954s | 0.001030s | byte equality observed |
| array.test | 10 | 0.000987s | 0.000937s | 0.001007s | byte equality observed |
| as_deque.test | 10 | 0.001000s | 0.000938s | 0.000998s | byte equality observed |
| as_list.test | 10 | 0.001035s | 0.000965s | 0.001054s | byte equality observed |
| as_map.test | 10 | 0.001021s | 0.000947s | 0.001025s | byte equality observed |
| as_map_assoc.test | 10 | 0.001012s | 0.000935s | 0.001030s | byte equality observed |
| as_set.test | 10 | 0.001035s | 0.000957s | 0.001018s | byte equality observed |
| as_vector.test | 10 | 0.001049s | 0.000952s | 0.001026s | byte equality observed |
| back_extended_deque.test | 10 | 0.000979s | 0.000949s | 0.000999s | byte equality observed |
| boost_array.test | 10 | 0.000986s | 0.000948s | 0.000991s | byte equality observed |
| boost_tuple.test | 10 | 0.001017s | 0.000953s | 0.001036s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000995s | 0.000923s | 0.000982s | byte equality observed |
| clear.test | 10 | 0.001024s | 0.000952s | 0.001001s | byte equality observed |
| cons.test | 10 | 0.001042s | 0.000965s | 0.001025s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.001011s | 0.000930s | 0.000990s | byte equality observed |
| convert_deque.test | 10 | 0.001000s | 0.000922s | 0.000992s | byte equality observed |
| convert_list.test | 10 | 0.000997s | 0.000951s | 0.000986s | byte equality observed |
| convert_std_pair.test | 10 | 0.000998s | 0.000963s | 0.001018s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000987s | 0.000922s | 0.001019s | byte equality observed |
| convert_vector.test | 10 | 0.000981s | 0.000926s | 0.001003s | byte equality observed |
| copy.test | 10 | 0.000974s | 0.000928s | 0.000986s | byte equality observed |
| count.test | 10 | 0.000983s | 0.000949s | 0.001003s | byte equality observed |
| count_if.test | 10 | 0.000987s | 0.000940s | 0.000973s | byte equality observed |
| deduce_sequence.test | 10 | 0.000970s | 0.000940s | 0.000973s | byte equality observed |
| define_assoc_struct.test | 10 | 0.001017s | 0.000977s | 0.001000s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.001005s | 0.000971s | 0.001004s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000987s | 0.000946s | 0.000989s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.001008s | 0.000970s | 0.001002s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.001006s | 0.000964s | 0.000995s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000972s | 0.000964s | 0.000991s | byte equality observed |
| define_struct.test | 10 | 0.001047s | 0.000977s | 0.000996s | byte equality observed |
| define_struct_empty.test | 10 | 0.001036s | 0.000967s | 0.000995s | byte equality observed |
| define_struct_inline.test | 10 | 0.001020s | 0.000958s | 0.001009s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.001010s | 0.000977s | 0.000998s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000969s | 0.000945s | 0.000976s | byte equality observed |
| define_struct_move.test | 10 | 0.001007s | 0.000959s | 0.000979s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000988s | 0.000985s | 0.001017s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000987s | 0.000968s | 0.000993s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.001007s | 0.000959s | 0.001021s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.001011s | 0.000955s | 0.001010s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000979s | 0.000940s | 0.000997s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000983s | 0.000936s | 0.000978s | byte equality observed |
| deque_comparison.test | 10 | 0.000965s | 0.000953s | 0.000986s | byte equality observed |
| deque_construction.test | 10 | 0.000971s | 0.000940s | 0.001024s | byte equality observed |
| deque_copy.test | 10 | 0.000974s | 0.000939s | 0.000968s | byte equality observed |
| deque_hash.test | 10 | 0.001002s | 0.000936s | 0.000985s | byte equality observed |
| deque_iterator.test | 10 | 0.000986s | 0.000955s | 0.000986s | byte equality observed |
| deque_make.test | 10 | 0.000986s | 0.000924s | 0.000983s | byte equality observed |
| deque_misc.test | 10 | 0.000989s | 0.000936s | 0.000979s | byte equality observed |
| deque_move.test | 10 | 0.000987s | 0.000967s | 0.001003s | byte equality observed |
| deque_mutate.test | 10 | 0.000974s | 0.000942s | 0.000984s | byte equality observed |
| deque_nest.test | 10 | 0.000966s | 0.000957s | 0.000973s | byte equality observed |
| deque_tie.test | 10 | 0.000968s | 0.000942s | 0.000980s | byte equality observed |
| deque_value_at.test | 10 | 0.000983s | 0.000941s | 0.000988s | byte equality observed |
| erase.test | 10 | 0.001018s | 0.001001s | 0.001016s | byte equality observed |
| erase_key.test | 10 | 0.001028s | 0.000993s | 0.001035s | byte equality observed |
| filter.test | 10 | 0.000994s | 0.000975s | 0.000995s | byte equality observed |
| filter_if.test | 10 | 0.000987s | 0.000965s | 0.001021s | byte equality observed |
| filter_view.test | 10 | 0.000983s | 0.000985s | 0.001019s | byte equality observed |
| find.test | 10 | 0.000992s | 0.000979s | 0.001000s | byte equality observed |
| find_if.test | 10 | 0.000970s | 0.000982s | 0.001014s | byte equality observed |
| flatten.test | 10 | 0.000998s | 0.000941s | 0.001000s | byte equality observed |
| flatten_view.test | 10 | 0.000968s | 0.000935s | 0.001003s | byte equality observed |
| fold.test | 10 | 0.000971s | 0.000955s | 0.001001s | byte equality observed |
| for_each.test | 10 | 0.001012s | 0.000966s | 0.001018s | byte equality observed |
| front_extended_deque.test | 10 | 0.000947s | 0.000937s | 0.000985s | byte equality observed |
| fused.test | 10 | 0.000980s | 0.000940s | 0.000981s | byte equality observed |
| fused_function_object.test | 10 | 0.001004s | 0.000935s | 0.000977s | byte equality observed |
| fused_procedure.test | 10 | 0.000974s | 0.000923s | 0.000982s | byte equality observed |
| github-176.test | 10 | 0.000974s | 0.000946s | 0.000974s | byte equality observed |
| hash.test | 10 | 0.000991s | 0.000932s | 0.001008s | byte equality observed |
| identity_view.test | 10 | 0.001002s | 0.000957s | 0.000999s | byte equality observed |
| insert.test | 10 | 0.001000s | 0.000974s | 0.001022s | byte equality observed |
| insert_range.test | 10 | 0.001038s | 0.000994s | 0.001038s | byte equality observed |
| invoke.test | 10 | 0.000988s | 0.000930s | 0.000988s | byte equality observed |
| invoke_function_object.test | 10 | 0.000971s | 0.000936s | 0.000994s | byte equality observed |
| invoke_procedure.test | 10 | 0.000983s | 0.000932s | 0.000999s | byte equality observed |
| io.test | 10 | 0.001130s | 0.001060s | 0.001142s | byte equality observed |
| iter_fold.test | 10 | 0.000965s | 0.000960s | 0.001004s | byte equality observed |
| iterator_range.test | 10 | 0.001013s | 0.000974s | 0.001043s | byte equality observed |
| join.test | 10 | 0.000981s | 0.000934s | 0.001016s | byte equality observed |
| joint_view.test | 10 | 0.001029s | 0.001002s | 0.001043s | byte equality observed |
| list_comparison.test | 10 | 0.000957s | 0.000924s | 0.000990s | byte equality observed |
| list_construction.test | 10 | 0.000969s | 0.000935s | 0.001000s | byte equality observed |
| list_copy.test | 10 | 0.000980s | 0.000929s | 0.000995s | byte equality observed |
| list_hash.test | 10 | 0.000978s | 0.000946s | 0.000996s | byte equality observed |
| list_iterator.test | 10 | 0.000953s | 0.000908s | 0.000996s | byte equality observed |
| list_make.test | 10 | 0.000965s | 0.000924s | 0.000984s | byte equality observed |
| list_misc.test | 10 | 0.000971s | 0.000921s | 0.000980s | byte equality observed |
| list_mutate.test | 10 | 0.000975s | 0.000918s | 0.000972s | byte equality observed |
| list_nest.test | 10 | 0.000970s | 0.000925s | 0.000971s | byte equality observed |
| list_tie.test | 10 | 0.000971s | 0.000920s | 0.000983s | byte equality observed |
| list_value_at.test | 10 | 0.000950s | 0.000959s | 0.000989s | byte equality observed |
| make_fused.test | 10 | 0.000970s | 0.000924s | 0.000985s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000986s | 0.000956s | 0.000986s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000988s | 0.000925s | 0.000985s | byte equality observed |
| make_list.test | 10 | 0.000982s | 0.000920s | 0.000984s | byte equality observed |
| make_unfused.test | 10 | 0.000959s | 0.000928s | 0.000968s | byte equality observed |
| make_vector.test | 10 | 0.000978s | 0.000921s | 0.000981s | byte equality observed |
| map.test | 10 | 0.001000s | 0.000945s | 0.001010s | byte equality observed |
| map_comparison.test | 10 | 0.000973s | 0.000922s | 0.000996s | byte equality observed |
| map_construction.test | 10 | 0.000982s | 0.000926s | 0.000981s | byte equality observed |
| map_copy.test | 10 | 0.000987s | 0.000919s | 0.000982s | byte equality observed |
| map_misc.test | 10 | 0.000976s | 0.000930s | 0.000978s | byte equality observed |
| map_move.test | 10 | 0.000989s | 0.000954s | 0.001008s | byte equality observed |
| map_mutate.test | 10 | 0.000977s | 0.000955s | 0.000989s | byte equality observed |
| map_tie.test | 10 | 0.000986s | 0.000937s | 0.000988s | byte equality observed |
| move.test | 10 | 0.000986s | 0.000929s | 0.001007s | byte equality observed |
| nil.test | 10 | 0.000965s | 0.000947s | 0.000997s | byte equality observed |
| none.test | 10 | 0.000972s | 0.000963s | 0.000998s | byte equality observed |
| nview.test | 10 | 0.000983s | 0.000955s | 0.000988s | byte equality observed |
| pop_back.test | 10 | 0.001018s | 0.000980s | 0.001025s | byte equality observed |
| pop_front.test | 10 | 0.000990s | 0.000974s | 0.001017s | byte equality observed |
| push_back.test | 10 | 0.001007s | 0.000964s | 0.001064s | byte equality observed |
| push_front.test | 10 | 0.001010s | 0.000960s | 0.001019s | byte equality observed |
| quick.test | 10 | 0.000459s | 0.000899s | 0.000951s | byte equality observed |
| ref_vector.test | 10 | 0.000983s | 0.000943s | 0.000996s | byte equality observed |
| remove.test | 10 | 0.001032s | 0.000978s | 0.001008s | byte equality observed |
| remove_if.test | 10 | 0.001006s | 0.000977s | 0.001038s | byte equality observed |
| repetitive_view.test | 10 | 0.000974s | 0.000916s | 0.000977s | byte equality observed |
| replace.test | 10 | 0.001000s | 0.000950s | 0.001025s | byte equality observed |
| replace_if.test | 10 | 0.000997s | 0.000934s | 0.001018s | byte equality observed |
| reverse.test | 10 | 0.001017s | 0.000937s | 0.001019s | byte equality observed |
| reverse_fold.test | 10 | 0.001012s | 0.000925s | 0.001012s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000997s | 0.000946s | 0.000989s | byte equality observed |
| reverse_view.test | 10 | 0.000999s | 0.000942s | 0.001043s | byte equality observed |
| segmented_find.test | 10 | 0.000963s | 0.000928s | 0.000998s | byte equality observed |
| segmented_find_if.test | 10 | 0.000968s | 0.000917s | 0.001004s | byte equality observed |
| segmented_fold.test | 10 | 0.001022s | 0.000945s | 0.001040s | byte equality observed |
| segmented_for_each.test | 10 | 0.001006s | 0.000949s | 0.001045s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.001008s | 0.000967s | 0.001081s | byte equality observed |
| set.test | 10 | 0.001012s | 0.000927s | 0.001033s | byte equality observed |
| single_view.test | 10 | 0.000994s | 0.000948s | 0.001026s | byte equality observed |
| std_array.test | 10 | 0.000975s | 0.000904s | 0.000997s | byte equality observed |
| std_pair.test | 10 | 0.000997s | 0.000938s | 0.001013s | byte equality observed |
| std_tuple.test | 10 | 0.000975s | 0.000936s | 0.000981s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000962s | 0.000919s | 0.001005s | byte equality observed |
| swap.test | 10 | 0.000963s | 0.000953s | 0.000979s | byte equality observed |
| transform.test | 10 | 0.000985s | 0.000942s | 0.001011s | byte equality observed |
| transform_view.test | 10 | 0.001010s | 0.000965s | 0.001009s | byte equality observed |
| tuple_comparison.test | 10 | 0.000972s | 0.000917s | 0.001002s | byte equality observed |
| tuple_construction.test | 10 | 0.000975s | 0.000908s | 0.001000s | byte equality observed |
| tuple_conversion.test | 10 | 0.000950s | 0.000908s | 0.001015s | byte equality observed |
| tuple_copy.test | 10 | 0.000974s | 0.000907s | 0.000993s | byte equality observed |
| tuple_element.test | 10 | 0.000960s | 0.000901s | 0.000989s | byte equality observed |
| tuple_hash.test | 10 | 0.000969s | 0.000927s | 0.001015s | byte equality observed |
| tuple_make.test | 10 | 0.000964s | 0.000890s | 0.000984s | byte equality observed |
| tuple_misc.test | 10 | 0.000987s | 0.000912s | 0.000979s | byte equality observed |
| tuple_mutate.test | 10 | 0.000971s | 0.000905s | 0.000969s | byte equality observed |
| tuple_nest.test | 10 | 0.000977s | 0.000914s | 0.000980s | byte equality observed |
| tuple_tie.test | 10 | 0.000964s | 0.000935s | 0.000974s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000961s | 0.000941s | 0.001022s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000965s | 0.000895s | 0.001003s | byte equality observed |
| unfused.test | 10 | 0.000974s | 0.000918s | 0.001006s | byte equality observed |
| unfused_typed.test | 10 | 0.000967s | 0.000924s | 0.000974s | byte equality observed |
| vector_comparison.test | 10 | 0.000955s | 0.000915s | 0.001010s | byte equality observed |
| vector_construction.test | 10 | 0.000973s | 0.000913s | 0.001000s | byte equality observed |
| vector_conversion.test | 10 | 0.000958s | 0.000910s | 0.000974s | byte equality observed |
| vector_copy.test | 10 | 0.000985s | 0.000904s | 0.000987s | byte equality observed |
| vector_hash.test | 10 | 0.000980s | 0.000910s | 0.000984s | byte equality observed |
| vector_iterator.test | 10 | 0.001004s | 0.000917s | 0.000991s | byte equality observed |
| vector_make.test | 10 | 0.000981s | 0.000930s | 0.000987s | byte equality observed |
| vector_misc.test | 10 | 0.000987s | 0.000918s | 0.000987s | byte equality observed |
| vector_move.test | 10 | 0.000990s | 0.000937s | 0.001013s | byte equality observed |
| vector_mutate.test | 10 | 0.000979s | 0.000899s | 0.000968s | byte equality observed |
| vector_n.test | 10 | 0.001000s | 0.000948s | 0.001029s | byte equality observed |
| vector_nest.test | 10 | 0.000955s | 0.000906s | 0.000968s | byte equality observed |
| vector_tie.test | 10 | 0.000988s | 0.000926s | 0.000982s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000974s | 0.000900s | 0.000999s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.001005s | 0.000919s | 0.000992s | byte equality observed |
| vector_value_at.test | 10 | 0.000987s | 0.000909s | 0.001010s | byte equality observed |
| zip.test | 10 | 0.000964s | 0.000910s | 0.000987s | byte equality observed |
| zip2.test | 10 | 0.000968s | 0.000907s | 0.000989s | byte equality observed |
| zip_ignore.test | 10 | 0.000965s | 0.000945s | 0.000976s | byte equality observed |
| zip_view.test | 10 | 0.000958s | 0.000904s | 0.000985s | byte equality observed |
| zip_view2.test | 10 | 0.000953s | 0.000922s | 0.001003s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000957s | 0.000919s | 0.000970s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
