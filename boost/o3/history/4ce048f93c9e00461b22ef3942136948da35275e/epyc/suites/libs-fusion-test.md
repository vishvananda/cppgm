# libs/fusion/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| all.test | RUN | 0.337385 | 0.738432 | 0.791829 | 0.001737 | 0.001714 | 0.001570 |
| any.test | RUN | 0.329092 | 0.689718 | 0.753194 | 0.002036 | 0.001706 | 0.001660 |
| clear.test | RUN | 0.241253 | 0.650499 | 0.629437 | 0.001794 | 0.001852 | 0.001628 |
| copy.test | RUN | 0.204683 | 0.479845 | 0.505958 | 0.001673 | 0.001820 | 0.001779 |
| count.test | RUN | 0.238499 | 0.504683 | 0.575148 | 0.001863 | 0.002008 | 0.001696 |
| count_if.test | RUN | 0.226166 | 0.470227 | 0.533977 | 0.001824 | 0.002143 | 0.001782 |
| erase.test | RUN | 0.306948 | 0.859251 | 0.872342 | 0.002050 | 0.002031 | 0.001533 |
| erase_key.test | RUN | 0.304875 | 0.847620 | 0.819598 | 0.001810 | 0.001852 | 0.001833 |
| filter.test | RUN | 0.280405 | 0.717746 | 0.731980 | 0.002161 | 0.002194 | 0.001862 |
| filter_if.test | RUN | 0.314945 | 0.862210 | 0.865972 | 0.001672 | 0.001736 | 0.001658 |
| find.test | RUN | 0.272385 | 0.612244 | 0.672392 | 0.001661 | 0.001726 | 0.001838 |
| find_if.test | RUN | 0.254562 | 0.541950 | 0.603826 | 0.001879 | 0.001994 | 0.001846 |
| fold.test | RUN | 0.274285 | 0.673396 | 0.739170 | 0.001902 | 0.002078 | 0.001584 |
| for_each.test | RUN | 0.248945 | 0.611553 | 0.639818 | 0.001854 | 0.002000 | 0.001677 |
| insert.test | RUN | 0.355789 | 1.066779 | 1.030890 | 0.002030 | 0.001940 | 0.001671 |
| insert_range.test | RUN | 0.351275 | 1.081489 | 1.057297 | 0.001503 | 0.001840 | 0.001772 |
| iter_fold.test | RUN | 0.428356 | 0.975967 | 1.237927 | 0.001844 | 0.002076 | 0.001951 |
| move.test | RUN | 0.217961 | 0.475403 | 0.535615 | 0.001868 | 0.001931 | 0.001844 |
| none.test | RUN | 0.340480 | 0.683159 | 0.812146 | 0.001925 | 0.002126 | 0.001732 |
| pop_back.test | RUN | 0.335903 | 0.926721 | 0.942064 | 0.002076 | 0.002045 | 0.001858 |
| pop_front.test | RUN | 0.282562 | 0.766257 | 0.764318 | 0.002148 | 0.002023 | 0.001718 |
| push_back.test | RUN | 0.351472 | 1.104847 | 1.038649 | 0.001890 | 0.002180 | 0.001829 |
| push_front.test | RUN | 0.317475 | 0.930062 | 0.862318 | 0.001950 | 0.001745 | 0.001926 |
| remove.test | RUN | 0.356964 | 1.088633 | 1.035342 | 0.001886 | 0.002077 | 0.001880 |
| remove_if.test | RUN | 0.318974 | 0.890377 | 0.885140 | 0.002016 | 0.001926 | 0.001942 |
| replace.test | RUN | 0.300408 | 0.825700 | 0.829020 | 0.001957 | 0.002182 | 0.001472 |
| replace_if.test | RUN | 0.291846 | 0.828760 | 0.817221 | 0.001860 | 0.002220 | 0.001930 |
| reverse_fold.test | RUN | 0.477090 | 1.179208 | 1.390525 | 0.002003 | 0.002104 | 0.001491 |
| reverse_iter_fold.test | RUN | 0.488389 | 1.236375 | 1.455578 | 0.002024 | 0.001916 | 0.001658 |
| reverse.test | RUN | 0.302827 | 0.868100 | 0.828212 | 0.002266 | 0.001760 | 0.001449 |
| segmented_for_each.test | RUN | 0.502963 | 1.591301 | 1.689779 | 0.002112 | 0.001946 | 0.001707 |
| segmented_find.test | RUN | 0.314972 | 0.855708 | 0.943134 | 0.002595 | 0.001560 | 0.001571 |
| segmented_find_if.test | RUN | 0.320949 | 0.808726 | 0.928903 | 0.001758 | 0.001989 | 0.001403 |
| segmented_fold.test | RUN | 0.393116 | 1.052441 | 1.216660 | 0.002194 | 0.002050 | 0.001848 |
| transform.test | RUN | 0.315550 | 0.845472 | 0.879825 | 0.002208 | 0.001931 | 0.001760 |
| join.test | RUN | 0.234097 | 0.525367 | 0.600113 | 0.001699 | 0.001933 | 0.001803 |
| zip.test | RUN | 0.411585 | 0.956096 | 1.156285 | 0.002101 | 0.002308 | 0.001747 |
| zip2.test | RUN | 0.415328 | 0.958836 | 1.112516 | 0.001988 | 0.001666 | 0.001689 |
| zip_ignore.test | RUN | 0.309184 | 0.686349 | 0.722716 | 0.001706 | 0.001956 | 0.001553 |
| flatten.test | RUN | 0.278574 | 0.722690 | 0.745755 | 0.001778 | 0.001937 | 0.001729 |
| ticket-5490.test | COMPILE | 0.145469 | 0.304552 | 0.330437 | — | — | — |
| as_deque.test | RUN | 0.282840 | 0.697376 | 0.773232 | 0.001541 | 0.002078 | 0.001818 |
| as_list.test | RUN | 0.311929 | 0.872282 | 0.859659 | 0.001823 | 0.001700 | 0.001528 |
| as_map.test | RUN | 0.308214 | 0.842095 | 0.866749 | 0.001786 | 0.001850 | 0.001748 |
| as_map_assoc.test | RUN | 0.304015 | 0.811551 | 0.816055 | 0.001657 | 0.002093 | 0.001512 |
| as_set.test | RUN | 0.354647 | 1.015409 | 0.995876 | 0.001744 | 0.001958 | 0.001756 |
| as_vector.test | RUN | 0.323396 | 0.897529 | 0.893383 | 0.001632 | 0.001982 | 0.001554 |
| boost_tuple.test | RUN | 0.313851 | 0.887697 | 0.893793 | 0.001746 | 0.001854 | 0.001812 |
| boost_tuple_iterator.test | RUN | 0.218013 | 0.531611 | 0.524444 | 0.001806 | 0.001710 | 0.001814 |
| cons.test | RUN | 0.401238 | 1.003036 | 1.038051 | 0.002107 | 0.001927 | 0.001313 |
| convert_boost_tuple.test | RUN | 0.254350 | 0.759211 | 0.693076 | 0.001709 | 0.001865 | 0.001515 |
| convert_deque.test | RUN | 0.254265 | 0.745532 | 0.694806 | 0.001785 | 0.001890 | 0.001351 |
| convert_list.test | RUN | 0.250620 | 0.760355 | 0.697120 | 0.001590 | 0.001734 | 0.001725 |
| convert_std_pair.test | RUN | 0.261103 | 0.775285 | 0.705961 | 0.001781 | 0.001984 | 0.001576 |
| convert_std_tuple.test | RUN | 0.246915 | 0.750944 | 0.692555 | 0.001615 | 0.001840 | 0.001449 |
| convert_vector.test | RUN | 0.248923 | 0.755774 | 0.695287 | 0.001612 | 0.001659 | 0.001603 |
| filter_view.test | RUN | 0.305044 | 0.812409 | 0.826242 | 0.002032 | 0.002172 | 0.001885 |
| hash.test | RUN | 0.305029 | 0.721914 | 0.769488 | 0.001713 | 0.002024 | 0.001710 |
| io.test | RUN | 0.315615 | 1.038771 | 0.949347 | 0.001604 | 0.002337 | 0.001746 |
| iterator_range.test | RUN | 0.286098 | 0.784794 | 0.791923 | 0.001952 | 0.002082 | 0.001807 |
| joint_view.test | RUN | 0.385028 | 1.287176 | 1.195889 | 0.002055 | 0.001502 | 0.001939 |
| list_comparison.test | RUN | 0.218739 | 0.560359 | 0.569379 | 0.001865 | 0.001842 | 0.001576 |
| list_construction.test | RUN | 0.213016 | 0.500217 | 0.563357 | 0.001843 | 0.001894 | 0.001810 |
| list_copy.test | RUN | 0.320951 | 0.924880 | 0.984239 | 0.002028 | 0.001535 | 0.001760 |
| list_iterator.test | RUN | 0.224017 | 0.499773 | 0.550950 | 0.002065 | 0.001704 | 0.001745 |
| list_hash.test | RUN | 0.308578 | 0.997747 | 0.791157 | 0.001839 | 0.002132 | 0.001509 |
| list_make.test | RUN | 0.236091 | 0.566696 | 0.610895 | 0.002104 | 0.001917 | 0.001654 |
| list_misc.test | RUN | 0.291497 | 0.674205 | 0.731063 | 0.001828 | 0.002109 | 0.001760 |
| list_mutate.test | RUN | 0.212149 | 0.454010 | 0.498900 | 0.001804 | 0.002102 | 0.001732 |
| list_nest.test | RUN | 0.413519 | 1.251597 | 1.369556 | 0.001672 | 0.002109 | 0.001861 |
| list_tie.test | RUN | 0.220376 | 0.514655 | 0.569505 | 0.001754 | 0.002143 | 0.001745 |
| list_value_at.test | RUN | 0.209436 | 0.481403 | 0.510787 | 0.002057 | 0.001920 | 0.001831 |
| deque_comparison.test | RUN | 0.230872 | 0.560948 | 0.545608 | 0.001718 | 0.002092 | 0.001862 |
| deque_construction.test | RUN | 0.223614 | 0.516600 | 0.604312 | 0.001836 | 0.001938 | 0.001565 |
| deque_copy.test | RUN | 0.311978 | 0.875861 | 0.871129 | 0.001943 | 0.002048 | 0.001772 |
| deque_iterator.test | RUN | 0.223576 | 0.551313 | 0.546030 | 0.001904 | 0.002102 | 0.001772 |
| deque_hash.test | RUN | 0.304692 | 0.952459 | 0.792026 | 0.001732 | 0.001904 | 0.001858 |
| deque_is_constructible.test | COMPILE | 0.115482 | 0.236070 | 0.265968 | — | — | — |
| deque_make.test | RUN | 0.226240 | 0.539358 | 0.571897 | 0.001969 | 0.002110 | 0.001852 |
| deque_misc.test | RUN | 0.285052 | 0.683554 | 0.722076 | 0.001718 | 0.001728 | 0.001602 |
| deque_move.test | RUN | 0.226555 | 0.567934 | 0.563926 | 0.001796 | 0.001918 | 0.001678 |
| deque_mutate.test | RUN | 0.205447 | 0.458188 | 0.485074 | 0.002024 | 0.002134 | 0.001878 |
| deque_nest.test | RUN | 0.602319 | 2.040086 | 2.141285 | 0.002061 | 0.001667 | 0.001628 |
| deque_tie.test | RUN | 0.207685 | 0.486512 | 0.537376 | 0.002018 | 0.001941 | 0.001556 |
| deque_value_at.test | RUN | 0.208440 | 0.477907 | 0.495891 | 0.001834 | 0.001697 | 0.001634 |
| front_extended_deque.test | RUN | 0.292335 | 0.702008 | 0.746712 | 0.002005 | 0.002124 | 0.001816 |
| back_extended_deque.test | RUN | 0.297696 | 0.702367 | 0.754418 | 0.001662 | 0.001928 | 0.001909 |
| make_list.test | RUN | 0.235885 | 0.578112 | 0.587384 | 0.002048 | 0.001973 | 0.001732 |
| make_vector.test | RUN | 0.240025 | 0.582101 | 0.607694 | 0.001765 | 0.001997 | 0.001833 |
| map.test | RUN | 0.308329 | 0.864486 | 0.851924 | 0.002196 | 0.002174 | 0.001922 |
| map_comparison.test | RUN | 0.227971 | 0.558042 | 0.569333 | 0.002018 | 0.001922 | 0.001641 |
| map_construction.test | RUN | 0.225746 | 0.535036 | 0.556009 | 0.001669 | 0.002175 | 0.001842 |
| map_copy.test | RUN | 0.269548 | 0.688323 | 0.702223 | 0.002172 | 0.002068 | 0.001813 |
| map_misc.test | RUN | 0.291309 | 0.674676 | 0.703263 | 0.001887 | 0.002010 | 0.001522 |
| map_move.test | RUN | 0.231468 | 0.579752 | 0.566414 | 0.001812 | 0.001724 | 0.001650 |
| map_mutate.test | RUN | 0.207913 | 0.446044 | 0.493275 | 0.001758 | 0.001808 | 0.001995 |
| map_tie.test | RUN | 0.214204 | 0.460704 | 0.504954 | 0.001950 | 0.002072 | 0.001923 |
| nil.test | RUN | 0.149598 | 0.321584 | 0.361377 | 0.001988 | 0.002125 | 0.001734 |
| nview.test | RUN | 0.279065 | 0.661543 | 0.737859 | 0.001988 | 0.002114 | 0.001816 |
| reverse_view.test | RUN | 0.373928 | 1.122734 | 1.123015 | 0.002526 | 0.001692 | 0.001844 |
| segmented_iterator_range.test | RUN | 0.431337 | 1.335212 | 1.414790 | 0.001990 | 0.001908 | 0.001583 |
| set.test | RUN | 0.279972 | 0.726590 | 0.764305 | 0.001954 | 0.001756 | 0.001504 |
| single_view.test | RUN | 0.253502 | 0.677948 | 0.727810 | 0.001830 | 0.001656 | 0.001627 |
| std_pair.test | RUN | 0.336630 | 0.816262 | 0.879443 | 0.002019 | 0.002002 | 0.001733 |
| boost_array.test | RUN | 0.274961 | 0.558817 | 0.673544 | 0.002066 | 0.001995 | 0.001746 |
| array.test | RUN | 0.266162 | 0.590471 | 0.654451 | 0.002038 | 0.002062 | 0.001707 |
| std_array.test | RUN | 0.269359 | 0.577443 | 0.657514 | 0.001650 | 0.002026 | 0.001458 |
| tuple_comparison.test | RUN | 0.244232 | 0.564671 | 0.610873 | 0.001974 | 0.002067 | 0.001756 |
| tuple_construction.test | RUN | 0.247894 | 0.561839 | 0.610078 | 0.002155 | 0.002004 | 0.001710 |
| tuple_conversion.test | RUN | 0.536341 | 1.737734 | 2.015356 | 0.001766 | 0.002079 | 0.001310 |
| tuple_copy.test | RUN | 0.350732 | 1.006169 | 1.063489 | 0.001878 | 0.001848 | 0.001704 |
| tuple_element.test | RUN | 0.235496 | 0.499501 | 0.547134 | 0.001673 | 0.002167 | 0.001762 |
| tuple_make.test | RUN | 0.253623 | 0.605497 | 0.599714 | 0.001616 | 0.002029 | 0.001692 |
| tuple_misc.test | RUN | 0.309634 | 0.757059 | 0.759749 | 0.002037 | 0.002084 | 0.001758 |
| tuple_mutate.test | RUN | 0.223080 | 0.480847 | 0.581528 | 0.001968 | 0.001785 | 0.001744 |
| tuple_nest.test | RUN | 0.902867 | 3.599414 | 3.818806 | 0.001969 | 0.001544 | 0.001754 |
| tuple_hash.test | RUN | 0.328598 | 0.987992 | 0.832468 | 0.002044 | 0.001720 | 0.001899 |
| tuple_tie.test | RUN | 0.231691 | 0.521802 | 0.576774 | 0.002114 | 0.001942 | 0.001857 |
| tuple_traits__maybe_variadic.test | RUN | 0.255394 | 0.646696 | 0.614315 | 0.001832 | 0.002170 | 0.001481 |
| tuple_traits__no_variadic.test | RUN | 0.289375 | 0.680352 | 0.685230 | 0.002114 | 0.002104 | 0.001754 |
| transform_view.test | RUN | 0.381050 | 1.108364 | 1.097844 | 0.002198 | 0.001980 | 0.001970 |
| identity_view.test | RUN | 0.358866 | 1.058465 | 1.027603 | 0.001824 | 0.001640 | 0.001661 |
| vector_comparison.test | RUN | 0.229152 | 0.550908 | 0.599461 | 0.001773 | 0.001636 | 0.001727 |
| vector_construction.test | RUN | 0.238194 | 0.502317 | 0.599878 | 0.001639 | 0.001872 | 0.001804 |
| vector_conversion.test | RUN | 0.639011 | 2.173411 | 2.582511 | 0.002110 | 0.001974 | 0.001802 |
| vector_copy.test | RUN | 0.342670 | 0.962643 | 1.041747 | 0.001980 | 0.001990 | 0.001454 |
| vector_iterator.test | RUN | 0.223708 | 0.505216 | 0.520536 | 0.002004 | 0.002028 | 0.001759 |
| vector_make.test | RUN | 0.238556 | 0.520440 | 0.571945 | 0.001608 | 0.001908 | 0.001665 |
| vector_misc.test | RUN | 0.298771 | 0.705932 | 0.721403 | 0.001792 | 0.001596 | 0.001652 |
| vector_move.test | RUN | 0.233321 | 0.538413 | 0.576278 | 0.001605 | 0.001766 | 0.001750 |
| vector_mutate.test | RUN | 0.210924 | 0.428682 | 0.536633 | 0.001765 | 0.001701 | 0.001427 |
| vector_n.test | RUN | 0.258015 | 0.559758 | 0.643122 | 0.002200 | 0.001943 | 0.001912 |
| vector_nest.test | RUN | 0.889288 | 3.630839 | 3.782072 | 0.001829 | 0.001706 | 0.001336 |
| vector_hash.test | RUN | 0.308230 | 0.931835 | 0.783620 | 0.002146 | 0.002108 | 0.001646 |
| vector_tie.test | RUN | 0.220174 | 0.496330 | 0.531255 | 0.002074 | 0.001832 | 0.001514 |
| vector_traits__maybe_variadic.test | RUN | 0.234037 | 0.594270 | 0.541006 | 0.002180 | 0.001762 | 0.001865 |
| vector_traits__no_variadic.test | RUN | 0.253406 | 0.591899 | 0.615313 | 0.001932 | 0.001799 | 0.001824 |
| vector_value_at.test | RUN | 0.222813 | 0.454382 | 0.499306 | 0.001795 | 0.001898 | 0.001840 |
| zip_view.test | RUN | 0.447964 | 1.076929 | 1.283825 | 0.002050 | 0.001880 | 0.001473 |
| zip_view2.test | RUN | 0.355673 | 0.842127 | 0.973225 | 0.001835 | 0.001854 | 0.001506 |
| zip_view_ignore.test | RUN | 0.331453 | 0.821720 | 0.860209 | 0.001762 | 0.001745 | 0.001647 |
| repetitive_view.test | RUN | 0.566219 | 1.395666 | 1.623701 | 0.002058 | 0.002012 | 0.001708 |
| deduce_sequence.test | RUN | 0.276097 | 0.601906 | 0.694116 | 0.002067 | 0.001919 | 0.001367 |
| adapt_adt_named.test | RUN | 0.325288 | 0.860661 | 0.832934 | 0.001719 | 0.001894 | 0.001754 |
| adapt_adt_named_empty.test | RUN | 0.278926 | 0.674887 | 0.694526 | 0.001930 | 0.001934 | 0.001619 |
| adapt_adt.test | RUN | 0.361089 | 1.055400 | 1.023921 | 0.002182 | 0.002082 | 0.001722 |
| adapt_adt_empty.test | RUN | 0.284939 | 0.661811 | 0.708131 | 0.001836 | 0.001941 | 0.001808 |
| adapt_assoc_adt_named.test | RUN | 0.365833 | 0.877975 | 0.916583 | 0.001928 | 0.001751 | 0.001768 |
| adapt_assoc_adt_named_empty.test | RUN | 0.285184 | 0.666244 | 0.692762 | 0.002016 | 0.001938 | 0.001799 |
| adapt_assoc_adt.test | RUN | 0.383489 | 0.916774 | 0.962433 | 0.001864 | 0.001732 | 0.001741 |
| adapt_assoc_adt_empty.test | RUN | 0.280697 | 0.681149 | 0.712327 | 0.002218 | 0.001925 | 0.001759 |
| adapt_assoc_struct_named.test | RUN | 0.368783 | 0.856814 | 0.930927 | 0.002224 | 0.001903 | 0.001913 |
| adapt_assoc_struct_named_empty.test | RUN | 0.281442 | 0.660122 | 0.708713 | 0.002021 | 0.002078 | 0.001654 |
| adapt_assoc_struct.test | RUN | 0.327850 | 0.792888 | 0.847244 | 0.002318 | 0.001798 | 0.001473 |
| adapt_assoc_struct_empty.test | RUN | 0.285757 | 0.671778 | 0.707256 | 0.001822 | 0.002032 | 0.001605 |
| adapt_assoc_tpl_adt.test | RUN | 0.378630 | 0.912954 | 0.983290 | 0.001852 | 0.001827 | 0.001576 |
| adapt_assoc_tpl_adt_empty.test | RUN | 0.283329 | 0.655625 | 0.702930 | 0.002203 | 0.001958 | 0.001910 |
| adapt_assoc_tpl_struct.test | RUN | 0.312499 | 0.778572 | 0.845128 | 0.001865 | 0.001954 | 0.001799 |
| adapt_assoc_tpl_struct_empty.test | RUN | 0.274131 | 0.662105 | 0.725125 | 0.001796 | 0.001936 | 0.001841 |
| adapt_struct_named.test | RUN | 0.301742 | 0.802447 | 0.846334 | 0.002080 | 0.001792 | 0.001828 |
| adapt_struct_named_empty.test | RUN | 0.276964 | 0.654167 | 0.724372 | 0.001561 | 0.002031 | 0.001982 |
| adapt_struct.test | RUN | 0.329090 | 0.960876 | 0.948360 | 0.001812 | 0.002016 | 0.001812 |
| adapt_struct_empty.test | RUN | 0.266945 | 0.686523 | 0.720799 | 0.002083 | 0.002048 | 0.001787 |
| adapt_tpl_adt.test | RUN | 0.347610 | 1.070546 | 1.017316 | 0.001950 | 0.001791 | 0.001810 |
| adapt_tpl_adt_empty.test | RUN | 0.274703 | 0.698060 | 0.727906 | 0.002030 | 0.002056 | 0.001878 |
| adapt_tpl_struct.test | RUN | 0.288021 | 0.757412 | 0.812008 | 0.001923 | 0.001601 | 0.001574 |
| adapt_tpl_struct_empty.test | RUN | 0.270212 | 0.697204 | 0.748434 | 0.001711 | 0.001874 | 0.001706 |
| adt_attribute_proxy.test | RUN | 0.312749 | 0.664256 | 0.782924 | 0.002140 | 0.002028 | 0.001520 |
| define_struct.test | RUN | 0.384686 | 0.901770 | 1.025059 | 0.002044 | 0.001975 | 0.001890 |
| define_struct_empty.test | RUN | 0.323953 | 0.734310 | 0.851169 | 0.002028 | 0.001800 | 0.001810 |
| define_struct_move.test | RUN | 0.212166 | 0.426244 | 0.511426 | 0.002038 | 0.001537 | 0.001741 |
| define_struct_inline.test | RUN | 0.398612 | 1.049123 | 1.135955 | 0.001717 | 0.001766 | 0.002004 |
| define_struct_inline_empty.test | RUN | 0.333829 | 0.720063 | 0.831847 | 0.001790 | 0.001957 | 0.001738 |
| define_struct_inline_move.test | RUN | 0.221826 | 0.410832 | 0.494582 | 0.002015 | 0.002064 | 0.001629 |
| define_assoc_struct.test | RUN | 0.368196 | 0.868906 | 0.963188 | 0.002081 | 0.001848 | 0.001859 |
| define_assoc_struct_empty.test | RUN | 0.334341 | 0.723105 | 0.842691 | 0.001710 | 0.001902 | 0.001853 |
| define_assoc_struct_move.test | RUN | 0.217506 | 0.409906 | 0.482221 | 0.002050 | 0.001930 | 0.001668 |
| define_tpl_struct.test | RUN | 0.372770 | 0.859261 | 0.944395 | 0.002022 | 0.001731 | 0.001489 |
| define_tpl_struct_empty.test | RUN | 0.334328 | 0.735944 | 0.818565 | 0.002102 | 0.001921 | 0.001638 |
| define_tpl_struct_move.test | RUN | 0.219915 | 0.421671 | 0.501999 | 0.001794 | 0.001747 | 0.001598 |
| define_tpl_struct_inline.test | RUN | 0.380987 | 1.018770 | 1.074218 | 0.002196 | 0.001914 | 0.001960 |
| define_tpl_struct_inline_empty.test | RUN | 0.334782 | 0.742509 | 0.855995 | 0.002008 | 0.001872 | 0.001976 |
| define_tpl_struct_inline_move.test | RUN | 0.219392 | 0.433758 | 0.510918 | 0.002174 | 0.001852 | 0.002086 |
| define_assoc_tpl_struct.test | RUN | 0.367287 | 0.924928 | 1.002260 | 0.002166 | 0.001778 | 0.001944 |
| define_assoc_tpl_struct_empty.test | RUN | 0.337439 | 0.776096 | 0.862444 | 0.001888 | 0.002080 | 0.001933 |
| define_assoc_tpl_struct_move.test | RUN | 0.220363 | 0.434174 | 0.510251 | 0.002004 | 0.001727 | 0.001749 |
| std_tuple.test | RUN | 0.228908 | 0.494700 | 0.558531 | 0.001762 | 0.001698 | 0.001612 |
| std_tuple_iterator.test | RUN | 0.229339 | 0.517841 | 0.567385 | 0.002044 | 0.001722 | 0.001904 |
| ref_vector.test | RUN | 0.249426 | 0.525322 | 0.601765 | 0.002104 | 0.002197 | 0.001829 |
| flatten_view.test | RUN | 0.275412 | 0.684243 | 0.730725 | 0.001856 | 0.002126 | 0.001604 |
| github-159.test | COMPILE | 0.123849 | 0.252584 | 0.271113 | — | — | — |
| github-176.test | RUN | 0.258327 | 0.598347 | 0.605506 | 0.002124 | 0.002000 | 0.001879 |
| size.test | COMPILE | 0.213361 | 0.423444 | 0.466764 | — | — | — |
| fused.test | RUN | 0.293583 | 0.623222 | 0.697099 | 0.001840 | 0.001786 | 0.001867 |
| fused_function_object.test | RUN | 0.230628 | 0.482303 | 0.517972 | 0.001735 | 0.002176 | 0.001806 |
| fused_procedure.test | RUN | 0.294319 | 0.608682 | 0.668689 | 0.002034 | 0.002042 | 0.001780 |
| unfused.test | RUN | 0.234745 | 0.496756 | 0.563514 | 0.002133 | 0.002014 | 0.001650 |
| unfused_typed.test | RUN | 0.240001 | 0.546663 | 0.549874 | 0.002129 | 0.002084 | 0.001844 |
| make_fused.test | RUN | 0.291312 | 0.643007 | 0.675435 | 0.001758 | 0.002020 | 0.001634 |
| make_fused_function_object.test | RUN | 0.227012 | 0.474952 | 0.516576 | 0.001829 | 0.001977 | 0.001652 |
| make_fused_procedure.test | RUN | 0.294252 | 0.602059 | 0.660147 | 0.002006 | 0.001933 | 0.001865 |
| make_unfused.test | RUN | 0.232035 | 0.468316 | 0.554177 | 0.002108 | 0.001964 | 0.001886 |
| invoke.test | RUN | 0.566136 | 1.619717 | 1.860929 | 0.001621 | 0.001779 | 0.001483 |
| invoke_function_object.test | RUN | 0.276481 | 0.585069 | 0.672552 | 0.002024 | 0.001927 | 0.001668 |
| invoke_procedure.test | RUN | 0.447412 | 1.202757 | 1.400790 | 0.001972 | 0.001745 | 0.001842 |
| swap.test | RUN | 0.350035 | 0.737491 | 0.845515 | 0.001768 | 0.002025 | 0.001884 |
| is_sequence.test | COMPILE | 0.058023 | 0.110343 | 0.116308 | — | — | — |
| is_view.test | COMPILE | 0.057196 | 0.111780 | 0.117556 | — | — | — |
| pair_deque.test | COMPILE | 0.118312 | 0.234630 | 0.260287 | — | — | — |
| pair_list.test | COMPILE | 0.123294 | 0.228356 | 0.255413 | — | — | — |
| pair_map.test | COMPILE | 0.126119 | 0.243075 | 0.277725 | — | — | — |
| pair_set.test | COMPILE | 0.130525 | 0.245781 | 0.277027 | — | — | — |
| pair_vector.test | COMPILE | 0.123698 | 0.245641 | 0.265509 | — | — | — |
| pair_nest.test | COMPILE | 0.053666 | 0.106118 | 0.108120 | — | — | — |
| index_sequence.test | COMPILE | 0.046565 | 0.073691 | 0.085866 | — | — | — |
| and.test | COMPILE | 0.035599 | 0.057746 | 0.063973 | — | — | — |
| tag_of.test | COMPILE | 0.057619 | 0.105617 | 0.113554 | — | — | — |
| unused.test | COMPILE | 0.033183 | 0.069071 | 0.069339 | — | — | — |
| tag_of_fallback.test | COMPILE | 0.057049 | 0.104830 | 0.113224 | — | — | — |
| make_pair_r-value.test | COMPILE | 0.054463 | 0.080132 | 0.075050 | — | — | — |
| quick.test | RUN | 0.174492 | 0.329730 | 0.335211 | 0.000690 | 0.001497 | 0.001297 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.983×, 1.006× | 0.993× |
| clang | 1.003× | 1.017×, 0.988× | 1.032× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| adapt_adt.test | 10 | 0.000923s | 0.000942s | 0.000905s | byte equality observed |
| adapt_adt_empty.test | 10 | 0.000912s | 0.000910s | 0.000911s | byte equality observed |
| adapt_adt_named.test | 10 | 0.000926s | 0.000931s | 0.000898s | byte equality observed |
| adapt_adt_named_empty.test | 10 | 0.000920s | 0.000932s | 0.000885s | byte equality observed |
| adapt_assoc_adt.test | 10 | 0.000936s | 0.000916s | 0.000929s | byte equality observed |
| adapt_assoc_adt_empty.test | 10 | 0.000930s | 0.000898s | 0.000910s | byte equality observed |
| adapt_assoc_adt_named.test | 10 | 0.000920s | 0.000904s | 0.000912s | byte equality observed |
| adapt_assoc_adt_named_empty.test | 10 | 0.000919s | 0.000918s | 0.000891s | byte equality observed |
| adapt_assoc_struct.test | 10 | 0.000918s | 0.000939s | 0.000909s | byte equality observed |
| adapt_assoc_struct_empty.test | 10 | 0.000908s | 0.000909s | 0.000883s | byte equality observed |
| adapt_assoc_struct_named.test | 10 | 0.000909s | 0.000900s | 0.000905s | byte equality observed |
| adapt_assoc_struct_named_empty.test | 10 | 0.000928s | 0.000905s | 0.000893s | byte equality observed |
| adapt_assoc_tpl_adt.test | 10 | 0.000899s | 0.000945s | 0.000914s | byte equality observed |
| adapt_assoc_tpl_adt_empty.test | 10 | 0.000914s | 0.000917s | 0.000936s | byte equality observed |
| adapt_assoc_tpl_struct.test | 10 | 0.000925s | 0.000946s | 0.000941s | byte equality observed |
| adapt_assoc_tpl_struct_empty.test | 10 | 0.000921s | 0.000919s | 0.000905s | byte equality observed |
| adapt_struct.test | 10 | 0.000940s | 0.000930s | 0.000911s | byte equality observed |
| adapt_struct_empty.test | 10 | 0.000901s | 0.000925s | 0.000902s | byte equality observed |
| adapt_struct_named.test | 10 | 0.000911s | 0.000915s | 0.000898s | byte equality observed |
| adapt_struct_named_empty.test | 10 | 0.000923s | 0.000898s | 0.000894s | byte equality observed |
| adapt_tpl_adt.test | 10 | 0.000907s | 0.000917s | 0.000909s | byte equality observed |
| adapt_tpl_adt_empty.test | 10 | 0.000926s | 0.000901s | 0.000923s | byte equality observed |
| adapt_tpl_struct.test | 10 | 0.000917s | 0.000911s | 0.000916s | byte equality observed |
| adapt_tpl_struct_empty.test | 10 | 0.000906s | 0.000953s | 0.000912s | byte equality observed |
| adt_attribute_proxy.test | 10 | 0.000883s | 0.000938s | 0.000894s | byte equality observed |
| all.test | 10 | 0.000897s | 0.000901s | 0.000920s | byte equality observed |
| any.test | 10 | 0.000872s | 0.000898s | 0.000924s | byte equality observed |
| array.test | 10 | 0.000892s | 0.000886s | 0.000896s | byte equality observed |
| as_deque.test | 10 | 0.000881s | 0.000899s | 0.000896s | byte equality observed |
| as_list.test | 10 | 0.000925s | 0.000917s | 0.000920s | byte equality observed |
| as_map.test | 10 | 0.000923s | 0.000925s | 0.000911s | byte equality observed |
| as_map_assoc.test | 10 | 0.000942s | 0.000915s | 0.000918s | byte equality observed |
| as_set.test | 10 | 0.000916s | 0.000939s | 0.000927s | byte equality observed |
| as_vector.test | 10 | 0.000926s | 0.000935s | 0.000935s | byte equality observed |
| back_extended_deque.test | 10 | 0.000893s | 0.000888s | 0.000911s | byte equality observed |
| boost_array.test | 10 | 0.000906s | 0.000876s | 0.000894s | byte equality observed |
| boost_tuple.test | 10 | 0.000915s | 0.000917s | 0.000908s | byte equality observed |
| boost_tuple_iterator.test | 10 | 0.000892s | 0.000888s | 0.000896s | byte equality observed |
| clear.test | 10 | 0.000916s | 0.000912s | 0.000917s | byte equality observed |
| cons.test | 10 | 0.000927s | 0.000929s | 0.000922s | byte equality observed |
| convert_boost_tuple.test | 10 | 0.000921s | 0.000891s | 0.000882s | byte equality observed |
| convert_deque.test | 10 | 0.000898s | 0.000904s | 0.000924s | byte equality observed |
| convert_list.test | 10 | 0.000884s | 0.000891s | 0.000892s | byte equality observed |
| convert_std_pair.test | 10 | 0.000914s | 0.000919s | 0.000911s | byte equality observed |
| convert_std_tuple.test | 10 | 0.000905s | 0.000885s | 0.000906s | byte equality observed |
| convert_vector.test | 10 | 0.000895s | 0.000916s | 0.000911s | byte equality observed |
| copy.test | 10 | 0.000886s | 0.000921s | 0.000897s | byte equality observed |
| count.test | 10 | 0.000903s | 0.000886s | 0.000917s | byte equality observed |
| count_if.test | 10 | 0.000911s | 0.000899s | 0.000909s | byte equality observed |
| deduce_sequence.test | 10 | 0.000898s | 0.000897s | 0.000922s | byte equality observed |
| define_assoc_struct.test | 10 | 0.000922s | 0.000910s | 0.000906s | byte equality observed |
| define_assoc_struct_empty.test | 10 | 0.000898s | 0.000900s | 0.000918s | byte equality observed |
| define_assoc_struct_move.test | 10 | 0.000901s | 0.000889s | 0.000899s | byte equality observed |
| define_assoc_tpl_struct.test | 10 | 0.000926s | 0.000912s | 0.000910s | byte equality observed |
| define_assoc_tpl_struct_empty.test | 10 | 0.000912s | 0.000917s | 0.000912s | byte equality observed |
| define_assoc_tpl_struct_move.test | 10 | 0.000906s | 0.000891s | 0.000913s | byte equality observed |
| define_struct.test | 10 | 0.000948s | 0.000896s | 0.000930s | byte equality observed |
| define_struct_empty.test | 10 | 0.000935s | 0.000941s | 0.000927s | byte equality observed |
| define_struct_inline.test | 10 | 0.000925s | 0.000902s | 0.000915s | byte equality observed |
| define_struct_inline_empty.test | 10 | 0.000894s | 0.000912s | 0.000909s | byte equality observed |
| define_struct_inline_move.test | 10 | 0.000912s | 0.000870s | 0.000898s | byte equality observed |
| define_struct_move.test | 10 | 0.000910s | 0.000889s | 0.000895s | byte equality observed |
| define_tpl_struct.test | 10 | 0.000921s | 0.000891s | 0.000915s | byte equality observed |
| define_tpl_struct_empty.test | 10 | 0.000919s | 0.000877s | 0.000908s | byte equality observed |
| define_tpl_struct_inline.test | 10 | 0.000910s | 0.000907s | 0.000916s | byte equality observed |
| define_tpl_struct_inline_empty.test | 10 | 0.000903s | 0.000886s | 0.000914s | byte equality observed |
| define_tpl_struct_inline_move.test | 10 | 0.000878s | 0.000856s | 0.000877s | byte equality observed |
| define_tpl_struct_move.test | 10 | 0.000905s | 0.000888s | 0.000894s | byte equality observed |
| deque_comparison.test | 10 | 0.000894s | 0.000875s | 0.000901s | byte equality observed |
| deque_construction.test | 10 | 0.000921s | 0.000880s | 0.000895s | byte equality observed |
| deque_copy.test | 10 | 0.000894s | 0.000917s | 0.000904s | byte equality observed |
| deque_hash.test | 10 | 0.000894s | 0.000894s | 0.000905s | byte equality observed |
| deque_iterator.test | 10 | 0.000894s | 0.000907s | 0.000912s | byte equality observed |
| deque_make.test | 10 | 0.000909s | 0.000871s | 0.000912s | byte equality observed |
| deque_misc.test | 10 | 0.000899s | 0.000894s | 0.000880s | byte equality observed |
| deque_move.test | 10 | 0.000919s | 0.000896s | 0.000942s | byte equality observed |
| deque_mutate.test | 10 | 0.000904s | 0.000875s | 0.000927s | byte equality observed |
| deque_nest.test | 10 | 0.000906s | 0.000896s | 0.000916s | byte equality observed |
| deque_tie.test | 10 | 0.000906s | 0.000869s | 0.000894s | byte equality observed |
| deque_value_at.test | 10 | 0.000896s | 0.000868s | 0.000879s | byte equality observed |
| erase.test | 10 | 0.000922s | 0.000899s | 0.000906s | byte equality observed |
| erase_key.test | 10 | 0.000930s | 0.000897s | 0.000935s | byte equality observed |
| filter.test | 10 | 0.000902s | 0.000889s | 0.000910s | byte equality observed |
| filter_if.test | 10 | 0.000948s | 0.000909s | 0.000922s | byte equality observed |
| filter_view.test | 10 | 0.000946s | 0.000902s | 0.000936s | byte equality observed |
| find.test | 10 | 0.000928s | 0.000911s | 0.000927s | byte equality observed |
| find_if.test | 10 | 0.000925s | 0.000885s | 0.000916s | byte equality observed |
| flatten.test | 10 | 0.000916s | 0.000879s | 0.000907s | byte equality observed |
| flatten_view.test | 10 | 0.000927s | 0.000878s | 0.000911s | byte equality observed |
| fold.test | 10 | 0.000912s | 0.000902s | 0.000912s | byte equality observed |
| for_each.test | 10 | 0.000939s | 0.000919s | 0.000948s | byte equality observed |
| front_extended_deque.test | 10 | 0.000912s | 0.000886s | 0.000906s | byte equality observed |
| fused.test | 10 | 0.000905s | 0.000891s | 0.000898s | byte equality observed |
| fused_function_object.test | 10 | 0.000887s | 0.000881s | 0.000909s | byte equality observed |
| fused_procedure.test | 10 | 0.000906s | 0.000878s | 0.000914s | byte equality observed |
| github-176.test | 10 | 0.000890s | 0.000907s | 0.000914s | byte equality observed |
| hash.test | 10 | 0.000897s | 0.000885s | 0.000902s | byte equality observed |
| identity_view.test | 10 | 0.000915s | 0.000921s | 0.000944s | byte equality observed |
| insert.test | 10 | 0.000934s | 0.000914s | 0.000932s | byte equality observed |
| insert_range.test | 10 | 0.000933s | 0.000930s | 0.000935s | byte equality observed |
| invoke.test | 10 | 0.000919s | 0.000888s | 0.000920s | byte equality observed |
| invoke_function_object.test | 10 | 0.000909s | 0.000859s | 0.000887s | byte equality observed |
| invoke_procedure.test | 10 | 0.000905s | 0.000899s | 0.000889s | byte equality observed |
| io.test | 8 | 0.001044s | 0.001023s | 0.001034s | byte equality observed |
| iter_fold.test | 10 | 0.000904s | 0.000894s | 0.000924s | byte equality observed |
| iterator_range.test | 10 | 0.000931s | 0.000914s | 0.000930s | byte equality observed |
| join.test | 10 | 0.000892s | 0.000884s | 0.000902s | byte equality observed |
| joint_view.test | 10 | 0.000953s | 0.000938s | 0.000956s | byte equality observed |
| list_comparison.test | 10 | 0.000889s | 0.000871s | 0.000902s | byte equality observed |
| list_construction.test | 10 | 0.000888s | 0.000895s | 0.000906s | byte equality observed |
| list_copy.test | 10 | 0.000898s | 0.000887s | 0.000901s | byte equality observed |
| list_hash.test | 10 | 0.000903s | 0.000894s | 0.000929s | byte equality observed |
| list_iterator.test | 10 | 0.000902s | 0.000890s | 0.000913s | byte equality observed |
| list_make.test | 10 | 0.000897s | 0.000891s | 0.000909s | byte equality observed |
| list_misc.test | 10 | 0.000904s | 0.000876s | 0.000902s | byte equality observed |
| list_mutate.test | 10 | 0.000893s | 0.000866s | 0.000898s | byte equality observed |
| list_nest.test | 10 | 0.000886s | 0.000883s | 0.000901s | byte equality observed |
| list_tie.test | 10 | 0.000896s | 0.000893s | 0.000906s | byte equality observed |
| list_value_at.test | 10 | 0.000887s | 0.000868s | 0.000908s | byte equality observed |
| make_fused.test | 10 | 0.000875s | 0.000881s | 0.000896s | byte equality observed |
| make_fused_function_object.test | 10 | 0.000881s | 0.000894s | 0.000908s | byte equality observed |
| make_fused_procedure.test | 10 | 0.000882s | 0.000911s | 0.000885s | byte equality observed |
| make_list.test | 10 | 0.000897s | 0.000856s | 0.000908s | byte equality observed |
| make_unfused.test | 10 | 0.000879s | 0.000879s | 0.000921s | byte equality observed |
| make_vector.test | 10 | 0.000881s | 0.000874s | 0.000912s | byte equality observed |
| map.test | 10 | 0.000925s | 0.000914s | 0.000925s | byte equality observed |
| map_comparison.test | 10 | 0.000898s | 0.000888s | 0.000910s | byte equality observed |
| map_construction.test | 10 | 0.000905s | 0.000898s | 0.000870s | byte equality observed |
| map_copy.test | 10 | 0.000885s | 0.000916s | 0.000869s | byte equality observed |
| map_misc.test | 10 | 0.000904s | 0.000891s | 0.000891s | byte equality observed |
| map_move.test | 10 | 0.000901s | 0.000909s | 0.000923s | byte equality observed |
| map_mutate.test | 10 | 0.000897s | 0.000888s | 0.000902s | byte equality observed |
| map_tie.test | 10 | 0.000888s | 0.000883s | 0.000881s | byte equality observed |
| move.test | 10 | 0.000874s | 0.000892s | 0.000916s | byte equality observed |
| nil.test | 10 | 0.000891s | 0.000879s | 0.000915s | byte equality observed |
| none.test | 10 | 0.000890s | 0.000912s | 0.000903s | byte equality observed |
| nview.test | 10 | 0.000897s | 0.000907s | 0.000895s | byte equality observed |
| pop_back.test | 10 | 0.000955s | 0.000933s | 0.000938s | byte equality observed |
| pop_front.test | 10 | 0.000940s | 0.000905s | 0.000912s | byte equality observed |
| push_back.test | 10 | 0.000923s | 0.000928s | 0.000918s | byte equality observed |
| push_front.test | 10 | 0.000943s | 0.000922s | 0.000922s | byte equality observed |
| quick.test | 10 | 0.000428s | 0.000872s | 0.000866s | byte equality observed |
| ref_vector.test | 10 | 0.000908s | 0.000899s | 0.000898s | byte equality observed |
| remove.test | 10 | 0.000934s | 0.000916s | 0.000922s | byte equality observed |
| remove_if.test | 10 | 0.000935s | 0.000912s | 0.000913s | byte equality observed |
| repetitive_view.test | 10 | 0.000897s | 0.000905s | 0.000902s | byte equality observed |
| replace.test | 10 | 0.000923s | 0.000918s | 0.000909s | byte equality observed |
| replace_if.test | 10 | 0.000918s | 0.000910s | 0.000929s | byte equality observed |
| reverse.test | 10 | 0.000916s | 0.000915s | 0.000915s | byte equality observed |
| reverse_fold.test | 10 | 0.000910s | 0.000916s | 0.000917s | byte equality observed |
| reverse_iter_fold.test | 10 | 0.000911s | 0.000915s | 0.000899s | byte equality observed |
| reverse_view.test | 10 | 0.000913s | 0.000927s | 0.000916s | byte equality observed |
| segmented_find.test | 10 | 0.000899s | 0.000902s | 0.000893s | byte equality observed |
| segmented_find_if.test | 10 | 0.000886s | 0.000886s | 0.000871s | byte equality observed |
| segmented_fold.test | 10 | 0.000928s | 0.000935s | 0.000908s | byte equality observed |
| segmented_for_each.test | 10 | 0.000917s | 0.000922s | 0.000921s | byte equality observed |
| segmented_iterator_range.test | 10 | 0.000939s | 0.000941s | 0.000915s | byte equality observed |
| set.test | 10 | 0.000921s | 0.000928s | 0.000901s | byte equality observed |
| single_view.test | 10 | 0.000918s | 0.000924s | 0.000936s | byte equality observed |
| std_array.test | 10 | 0.000892s | 0.000895s | 0.000889s | byte equality observed |
| std_pair.test | 10 | 0.000910s | 0.000897s | 0.000907s | byte equality observed |
| std_tuple.test | 10 | 0.000909s | 0.000911s | 0.000874s | byte equality observed |
| std_tuple_iterator.test | 10 | 0.000899s | 0.000869s | 0.000885s | byte equality observed |
| swap.test | 10 | 0.000898s | 0.000893s | 0.000883s | byte equality observed |
| transform.test | 10 | 0.000928s | 0.000915s | 0.000923s | byte equality observed |
| transform_view.test | 10 | 0.000943s | 0.000948s | 0.000929s | byte equality observed |
| tuple_comparison.test | 10 | 0.000905s | 0.000872s | 0.000885s | byte equality observed |
| tuple_construction.test | 10 | 0.000886s | 0.000875s | 0.000878s | byte equality observed |
| tuple_conversion.test | 10 | 0.000882s | 0.000868s | 0.000894s | byte equality observed |
| tuple_copy.test | 10 | 0.000893s | 0.000876s | 0.000897s | byte equality observed |
| tuple_element.test | 10 | 0.000890s | 0.000881s | 0.000879s | byte equality observed |
| tuple_hash.test | 10 | 0.000901s | 0.000886s | 0.000878s | byte equality observed |
| tuple_make.test | 10 | 0.000886s | 0.000883s | 0.000897s | byte equality observed |
| tuple_misc.test | 10 | 0.000897s | 0.000893s | 0.000874s | byte equality observed |
| tuple_mutate.test | 10 | 0.000910s | 0.000887s | 0.000881s | byte equality observed |
| tuple_nest.test | 10 | 0.000890s | 0.000917s | 0.000874s | byte equality observed |
| tuple_tie.test | 10 | 0.000900s | 0.000905s | 0.000874s | byte equality observed |
| tuple_traits__maybe_variadic.test | 10 | 0.000914s | 0.000908s | 0.000865s | byte equality observed |
| tuple_traits__no_variadic.test | 10 | 0.000899s | 0.000883s | 0.000888s | byte equality observed |
| unfused.test | 10 | 0.000929s | 0.000895s | 0.000884s | byte equality observed |
| unfused_typed.test | 10 | 0.000894s | 0.000896s | 0.000884s | byte equality observed |
| vector_comparison.test | 10 | 0.000898s | 0.000898s | 0.000905s | byte equality observed |
| vector_construction.test | 10 | 0.000874s | 0.000900s | 0.000877s | byte equality observed |
| vector_conversion.test | 10 | 0.000893s | 0.000883s | 0.000881s | byte equality observed |
| vector_copy.test | 10 | 0.000901s | 0.000906s | 0.000866s | byte equality observed |
| vector_hash.test | 10 | 0.000894s | 0.000891s | 0.000889s | byte equality observed |
| vector_iterator.test | 10 | 0.000905s | 0.000875s | 0.000892s | byte equality observed |
| vector_make.test | 10 | 0.000908s | 0.000894s | 0.000899s | byte equality observed |
| vector_misc.test | 10 | 0.000901s | 0.000898s | 0.000893s | byte equality observed |
| vector_move.test | 10 | 0.000913s | 0.000903s | 0.000900s | byte equality observed |
| vector_mutate.test | 10 | 0.000885s | 0.000873s | 0.000873s | byte equality observed |
| vector_n.test | 10 | 0.000915s | 0.000926s | 0.000906s | byte equality observed |
| vector_nest.test | 10 | 0.000888s | 0.000886s | 0.000862s | byte equality observed |
| vector_tie.test | 10 | 0.000887s | 0.000892s | 0.000868s | byte equality observed |
| vector_traits__maybe_variadic.test | 10 | 0.000886s | 0.000903s | 0.000886s | byte equality observed |
| vector_traits__no_variadic.test | 10 | 0.000900s | 0.000894s | 0.000900s | byte equality observed |
| vector_value_at.test | 10 | 0.000889s | 0.000916s | 0.000888s | byte equality observed |
| zip.test | 10 | 0.000898s | 0.000899s | 0.000892s | byte equality observed |
| zip2.test | 10 | 0.000893s | 0.000872s | 0.000881s | byte equality observed |
| zip_ignore.test | 10 | 0.000906s | 0.000910s | 0.000906s | byte equality observed |
| zip_view.test | 10 | 0.000893s | 0.000883s | 0.000894s | byte equality observed |
| zip_view2.test | 10 | 0.000878s | 0.000888s | 0.000912s | byte equality observed |
| zip_view_ignore.test | 10 | 0.000909s | 0.000887s | 0.000904s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
