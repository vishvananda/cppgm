# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.040054 | 0.068239 | 0.087393 | — | — | — |
| complex_h.test | COMPILE | 0.155828 | 0.296716 | 0.355697 | — | — | — |
| mp_size.test | RUN | 0.178913 | 0.922569 | 0.453113 | 0.001854 | 0.001890 | 0.001885 |
| mp_size_2.test | RUN | 0.016654 | 0.035945 | 0.041760 | 0.000841 | 0.000892 | 0.001739 |
| mp_empty.test | RUN | 0.174770 | 0.582883 | 0.439589 | 0.002068 | 0.001734 | 0.001852 |
| mp_empty_2.test | RUN | 0.017958 | 0.036636 | 0.050767 | 0.000777 | 0.000830 | 0.001380 |
| mp_assign.test | RUN | 0.194128 | 1.243013 | 0.577031 | 0.001795 | 0.001672 | 0.001418 |
| mp_assign_2.test | RUN | 0.018471 | 0.036247 | 0.044638 | 0.000723 | 0.000885 | 0.001595 |
| mp_clear.test | RUN | 0.172205 | 0.563367 | 0.430722 | 0.001723 | 0.002102 | 0.001925 |
| mp_clear_2.test | RUN | 0.017926 | 0.034141 | 0.051314 | 0.000849 | 0.000860 | 0.001801 |
| mp_front.test | RUN | 0.190126 | 0.859697 | 0.498459 | 0.002241 | 0.002018 | 0.001755 |
| mp_front_2.test | RUN | 0.017311 | 0.038971 | 0.046107 | 0.000687 | 0.000887 | 0.001543 |
| mp_pop_front.test | RUN | 0.184154 | 0.887514 | 0.516812 | 0.001719 | 0.001940 | 0.001712 |
| mp_pop_front_2.test | RUN | 0.018001 | 0.036599 | 0.048715 | 0.000696 | 0.000831 | 0.001836 |
| mp_second.test | RUN | 0.184536 | 0.545352 | 0.497171 | 0.001757 | 0.002108 | 0.001733 |
| mp_second_2.test | RUN | 0.018225 | 0.034540 | 0.050245 | 0.000777 | 0.000946 | 0.001744 |
| mp_third.test | RUN | 0.180247 | 0.520330 | 0.476450 | 0.001882 | 0.001893 | 0.001800 |
| mp_third_2.test | RUN | 0.017838 | 0.035532 | 0.046343 | 0.000914 | 0.000840 | 0.001284 |
| mp_push_front.test | RUN | 0.224048 | 1.862773 | 0.824903 | 0.001758 | 0.001906 | 0.001516 |
| mp_push_front_2.test | RUN | 0.017839 | 0.036159 | 0.046353 | 0.000760 | 0.000937 | 0.001693 |
| mp_push_back.test | RUN | 0.224998 | 1.844920 | 0.848388 | 0.002038 | 0.002081 | 0.001880 |
| mp_push_back_2.test | RUN | 0.017057 | 0.037807 | 0.048643 | 0.000831 | 0.000920 | 0.001764 |
| mp_rename.test | RUN | 0.209713 | 1.722592 | 0.750887 | 0.001704 | 0.001700 | 0.001769 |
| mp_rename_2.test | RUN | 0.018021 | 0.036863 | 0.052513 | 0.000624 | 0.000930 | 0.001502 |
| mp_append.test | RUN | 0.214710 | 2.000068 | 0.771580 | 0.001921 | 0.002046 | 0.001729 |
| mp_append_2.test | RUN | 0.418500 | 4.419641 | 1.046941 | 0.002000 | 0.002076 | 0.001437 |
| mp_append_3.test | RUN | 0.018027 | 0.037727 | 0.052500 | 0.000861 | 0.000825 | 0.001497 |
| mp_append_sf.test | RUN | 0.172504 | 0.502807 | 0.423438 | 0.001702 | 0.002076 | 0.001609 |
| mp_replace_front.test | RUN | 0.203057 | 1.427038 | 0.659058 | 0.001762 | 0.001624 | 0.001747 |
| mp_replace_front_2.test | RUN | 0.016741 | 0.039056 | 0.049202 | 0.000916 | 0.000913 | 0.001631 |
| mp_replace_second.test | RUN | 0.201248 | 0.916794 | 0.550788 | 0.002147 | 0.001984 | 0.001584 |
| mp_replace_second_2.test | RUN | 0.017436 | 0.038316 | 0.051496 | 0.000739 | 0.000920 | 0.001710 |
| mp_replace_third.test | RUN | 0.193008 | 0.760563 | 0.510219 | 0.002155 | 0.002081 | 0.001802 |
| mp_replace_third_2.test | RUN | 0.017685 | 0.035157 | 0.048047 | 0.000787 | 0.000690 | 0.001677 |
| mp_apply_q.test | RUN | 0.210043 | 1.701474 | 0.720429 | 0.001808 | 0.001988 | 0.001873 |
| mp_apply_q_sf.test | RUN | 0.168012 | 0.515563 | 0.402538 | 0.002068 | 0.002064 | 0.001848 |
| mp_is_list.test | RUN | 0.171231 | 0.614020 | 0.457507 | 0.001845 | 0.002078 | 0.001557 |
| mp_list_c.test | RUN | 0.181338 | 0.710196 | 0.485006 | 0.001902 | 0.001914 | 0.001740 |
| mp_transform_front.test | RUN | 0.196323 | 1.377394 | 0.603372 | 0.001864 | 0.001997 | 0.001684 |
| mp_transform_front_2.test | RUN | 0.017884 | 0.035863 | 0.044994 | 0.000742 | 0.000890 | 0.001736 |
| mp_transform_second.test | RUN | 0.198799 | 1.180454 | 0.586758 | 0.001744 | 0.002081 | 0.001703 |
| mp_transform_second_2.test | RUN | 0.018114 | 0.038448 | 0.049827 | 0.000963 | 0.000867 | 0.001680 |
| mp_transform_third.test | RUN | 0.184283 | 0.914973 | 0.523871 | 0.001784 | 0.002039 | 0.001697 |
| mp_transform_third_2.test | RUN | 0.017214 | 0.038110 | 0.046182 | 0.000707 | 0.001056 | 0.001587 |
| mp_list_v.test | RUN | 0.018039 | 0.033829 | 0.049969 | 0.000801 | 0.000683 | 0.001375 |
| mp_rename_v.test | RUN | 0.017688 | 0.037089 | 0.049213 | 0.000649 | 0.000883 | 0.001475 |
| mp_is_value_list.test | RUN | 0.167626 | 0.371155 | 0.408800 | 0.001978 | 0.001783 | 0.001822 |
| mp_transform.test | RUN | 0.381394 | 2.847814 | 1.322955 | 0.002171 | 0.001906 | 0.001890 |
| mp_transform_2.test | RUN | 0.158232 | 0.320741 | 0.391462 | 0.001953 | 0.001900 | 0.001729 |
| mp_transform_q.test | RUN | 0.368638 | 2.740065 | 1.281201 | 0.001866 | 0.001908 | 0.001712 |
| mp_transform_q_2.test | RUN | 0.390350 | 0.875811 | 1.721687 | 0.002126 | 0.001712 | 0.001384 |
| mp_transform_sf.test | RUN | 0.184300 | 0.505585 | 0.471564 | 0.002093 | 0.001944 | 0.001720 |
| mp_transform_if.test | RUN | 0.219477 | 1.384057 | 0.689764 | 0.002082 | 0.001507 | 0.001662 |
| mp_transform_if_q.test | RUN | 0.221625 | 1.372730 | 0.678858 | 0.001708 | 0.001866 | 0.001647 |
| mp_filter.test | RUN | 0.199338 | 0.822259 | 0.524226 | 0.001928 | 0.002090 | 0.001519 |
| mp_fill.test | RUN | 0.185555 | 0.614280 | 0.481112 | 0.001886 | 0.001952 | 0.001779 |
| mp_fill_2.test | RUN | 0.030832 | 0.055192 | 0.077350 | 0.000559 | 0.000885 | 0.001690 |
| mp_count.test | RUN | 0.351013 | 1.487178 | 0.756378 | 0.001998 | 0.001692 | 0.001444 |
| mp_count_if.test | RUN | 0.354484 | 1.527082 | 0.825384 | 0.002178 | 0.001974 | 0.001758 |
| mp_count_if_q.test | RUN | 0.191446 | 0.984617 | 0.484963 | 0.001681 | 0.001596 | 0.001710 |
| mp_contains.test | RUN | 0.181513 | 0.607231 | 0.458047 | 0.001840 | 0.001782 | 0.001780 |
| mp_starts_with.test | RUN | 0.190584 | 0.606194 | 0.477050 | 0.001784 | 0.001798 | 0.001395 |
| mp_starts_with_sf.test | RUN | 0.185779 | 0.520039 | 0.427149 | 0.001764 | 0.001529 | 0.001543 |
| mp_repeat.test | RUN | 0.259797 | 2.421643 | 0.871641 | 0.001668 | 0.001480 | 0.001722 |
| mp_repeat_2.test | RUN | 0.030691 | 0.053220 | 0.074323 | 0.000737 | 0.000909 | 0.001433 |
| mp_repeat_3.test | RUN | 0.229474 | 0.329457 | 0.444139 | 0.001759 | 0.002004 | 0.001638 |
| mp_product.test | RUN | 0.206218 | 1.488742 | 0.618104 | 0.002087 | 0.002112 | 0.001233 |
| mp_drop.test | RUN | 0.218401 | 1.828365 | 0.712305 | 0.001695 | 0.001998 | 0.001807 |
| mp_drop_2.test | RUN | 0.032776 | 0.054902 | 0.077269 | 0.000917 | 0.000931 | 0.001540 |
| mp_iota.test | RUN | 0.215756 | 1.570444 | 0.647162 | 0.002016 | 0.001757 | 0.001872 |
| mp_iota_2.test | RUN | 0.231407 | 1.858172 | 0.748168 | 0.001743 | 0.002060 | 0.001745 |
| mp_at.test | RUN | 0.190119 | 0.810934 | 0.491602 | 0.002085 | 0.001866 | 0.001796 |
| mp_at_2.test | RUN | 0.028181 | 0.049910 | 0.074407 | 0.000928 | 0.000821 | 0.001699 |
| mp_at_sf.test | RUN | 0.179620 | 0.509842 | 0.439867 | 0.002090 | 0.002070 | 0.001612 |
| mp_take.test | RUN | 0.283200 | 2.432253 | 0.891040 | 0.001656 | 0.001973 | 0.001760 |
| mp_take_2.test | RUN | 0.030030 | 0.059115 | 0.081452 | 0.000908 | 0.000868 | 0.001771 |
| mp_slice.test | RUN | 0.327004 | 2.481816 | 1.167143 | 0.001919 | 0.002076 | 0.001543 |
| mp_slice_2.test | RUN | 0.031816 | 0.057008 | 0.071353 | 0.000726 | 0.000773 | 0.001783 |
| mp_replace.test | RUN | 0.223025 | 1.248186 | 0.692192 | 0.002122 | 0.001905 | 0.001788 |
| mp_replace_if.test | RUN | 0.211184 | 1.118244 | 0.691807 | 0.001840 | 0.001731 | 0.001726 |
| mp_replace_if_q.test | RUN | 0.211899 | 1.092453 | 0.670140 | 0.001589 | 0.002054 | 0.001772 |
| mp_copy_if.test | RUN | 0.214645 | 1.523579 | 0.647869 | 0.001838 | 0.002156 | 0.001946 |
| mp_copy_if_q.test | RUN | 0.210697 | 1.524368 | 0.638704 | 0.002060 | 0.001733 | 0.001744 |
| mp_remove.test | RUN | 0.205910 | 1.047115 | 0.664684 | 0.002046 | 0.002028 | 0.001820 |
| mp_remove_if.test | RUN | 0.219536 | 1.690293 | 0.673633 | 0.001745 | 0.002058 | 0.001802 |
| mp_remove_if_q.test | RUN | 0.218215 | 1.644623 | 0.675821 | 0.001742 | 0.001725 | 0.001712 |
| mp_partition.test | RUN | 0.219231 | 1.537528 | 0.717770 | 0.002097 | 0.002092 | 0.001622 |
| mp_partition_q.test | RUN | 0.223822 | 1.527812 | 0.724964 | 0.001904 | 0.002120 | 0.001709 |
| mp_sort.test | RUN | 0.204680 | 1.116870 | 0.609329 | 0.001777 | 0.002162 | 0.001820 |
| mp_sort_q.test | RUN | 0.213329 | 1.081659 | 0.625100 | 0.001995 | 0.002016 | 0.001618 |
| mp_find.test | RUN | 0.206376 | 1.199227 | 0.532002 | 0.002164 | 0.002208 | 0.001360 |
| mp_find_if.test | RUN | 0.195912 | 1.099254 | 0.502774 | 0.002008 | 0.001954 | 0.001791 |
| mp_find_if_q.test | RUN | 0.209296 | 1.243870 | 0.596227 | 0.001880 | 0.002124 | 0.001584 |
| mp_reverse.test | RUN | 0.373693 | 3.318572 | 1.180015 | 0.001989 | 0.002092 | 0.001700 |
| mp_fold.test | RUN | 0.660319 | 2.641353 | 3.165484 | 0.002082 | 0.002022 | 0.001450 |
| mp_fold_q.test | RUN | 0.197078 | 1.117960 | 0.578862 | 0.001705 | 0.002058 | 0.001695 |
| mp_fold_q_sf.test | RUN | 0.182257 | 0.525019 | 0.450298 | 0.001618 | 0.002266 | 0.001536 |
| mp_reverse_fold.test | RUN | 0.329542 | 2.456140 | 0.821658 | 0.001636 | 0.002084 | 0.001139 |
| mp_reverse_fold_q.test | RUN | 0.198958 | 1.360729 | 0.602699 | 0.001826 | 0.001899 | 0.001608 |
| mp_unique.test | RUN | 0.206031 | 1.215009 | 0.585291 | 0.001672 | 0.002056 | 0.001813 |
| mp_unique_if.test | RUN | 0.347455 | 2.592945 | 0.986162 | 0.002088 | 0.001894 | 0.001701 |
| mp_unique_if_q.test | RUN | 0.288660 | 2.542013 | 0.765794 | 0.002016 | 0.001885 | 0.001748 |
| mp_all_of.test | RUN | 0.507955 | 1.378781 | 1.009886 | 0.002185 | 0.002115 | 0.001722 |
| mp_all_of_q.test | RUN | 0.188452 | 0.588276 | 0.456802 | 0.001766 | 0.002582 | 0.001689 |
| mp_any_of.test | RUN | 0.489858 | 1.405516 | 0.990612 | 0.002067 | 0.002063 | 0.001668 |
| mp_any_of_q.test | RUN | 0.181883 | 0.590283 | 0.438908 | 0.002122 | 0.002107 | 0.001761 |
| mp_none_of.test | RUN | 0.502373 | 1.405360 | 0.981805 | 0.002417 | 0.002005 | 0.001762 |
| mp_none_of_q.test | RUN | 0.186009 | 0.599827 | 0.432436 | 0.001797 | 0.001980 | 0.001269 |
| mp_replace_at.test | RUN | 0.218553 | 1.200980 | 0.697379 | 0.002114 | 0.001954 | 0.001795 |
| mp_replace_at_c.test | RUN | 0.215339 | 1.164809 | 0.683778 | 0.001894 | 0.001658 | 0.001347 |
| mp_for_each.test | RUN | 0.217793 | 0.828524 | 0.759953 | 0.001809 | 0.001909 | 0.001700 |
| mp_insert.test | RUN | 0.308044 | 2.545035 | 1.035230 | 0.002048 | 0.002098 | 0.001709 |
| mp_insert_2.test | RUN | 0.030852 | 0.052397 | 0.079231 | 0.000749 | 0.000861 | 0.001390 |
| mp_erase.test | RUN | 0.330083 | 2.723434 | 1.194714 | 0.001958 | 0.002320 | 0.001635 |
| mp_erase_2.test | RUN | 0.030066 | 0.053518 | 0.067969 | 0.000766 | 0.000938 | 0.001730 |
| mp_with_index.test | RUN | 0.442498 | 5.510692 | 2.458868 | 0.002703 | 0.002773 | 0.001920 |
| mp_with_index_cx.test | RUN | 0.004855 | 0.020037 | 0.028085 | 0.000872 | 0.000884 | 0.001819 |
| mp_from_sequence.test | RUN | 0.221379 | 1.477980 | 0.666052 | 0.002053 | 0.002364 | 0.001710 |
| mp_from_sequence_2.test | RUN | 0.232253 | 1.754349 | 0.721508 | 0.002060 | 0.002220 | 0.001826 |
| mp_from_sequence_3.test | RUN | 0.192692 | 0.737593 | 0.516159 | 0.001782 | 0.002250 | 0.001900 |
| mp_min_element.test | RUN | 0.190440 | 0.693248 | 0.481479 | 0.001982 | 0.001934 | 0.001640 |
| mp_min_element_2.test | RUN | 0.030573 | 0.061603 | 0.070630 | 0.000725 | 0.000858 | 0.001663 |
| mp_min_element_q.test | RUN | 0.189410 | 0.682624 | 0.482331 | 0.002048 | 0.001839 | 0.001688 |
| mp_min_element_q_2.test | RUN | 0.029917 | 0.058351 | 0.075466 | 0.000761 | 0.000906 | 0.001581 |
| mp_max_element.test | RUN | 0.187703 | 0.687246 | 0.454014 | 0.001824 | 0.001833 | 0.001861 |
| mp_max_element_2.test | RUN | 0.031481 | 0.061114 | 0.074842 | 0.000630 | 0.000987 | 0.001770 |
| mp_max_element_q.test | RUN | 0.188610 | 0.677542 | 0.459192 | 0.002255 | 0.002018 | 0.001698 |
| mp_max_element_q_2.test | RUN | 0.031242 | 0.057386 | 0.070235 | 0.000866 | 0.000890 | 0.001653 |
| mp_nth_element.test | RUN | 0.205390 | 0.944441 | 0.573896 | 0.001845 | 0.001828 | 0.001459 |
| mp_nth_element_q.test | RUN | 0.205003 | 0.942547 | 0.546499 | 0.001728 | 0.002146 | 0.001661 |
| mp_back.test | RUN | 0.199814 | 0.792774 | 0.528102 | 0.002089 | 0.002028 | 0.001842 |
| mp_back_2.test | RUN | 0.029796 | 0.057246 | 0.073045 | 0.000642 | 0.000917 | 0.001339 |
| mp_pop_back.test | RUN | 0.495440 | 5.208518 | 1.158126 | 0.001774 | 0.001842 | 0.001312 |
| mp_pop_back_2.test | RUN | 0.030819 | 0.055823 | 0.068123 | 0.000726 | 0.000944 | 0.001682 |
| mp_flatten.test | RUN | 0.226807 | 1.785084 | 0.754246 | 0.002238 | 0.002181 | 0.001667 |
| mp_rotate_left.test | RUN | 0.245847 | 1.931096 | 0.769187 | 0.002098 | 0.002240 | 0.001442 |
| mp_rotate_right.test | RUN | 0.230715 | 1.948000 | 0.750423 | 0.001822 | 0.002142 | 0.001507 |
| mp_power_set.test | RUN | 0.224961 | 1.906021 | 0.759868 | 0.002215 | 0.002254 | 0.001776 |
| mp_partial_sum.test | RUN | 0.297784 | 2.544992 | 0.870286 | 0.001749 | 0.002026 | 0.001406 |
| mp_iterate.test | RUN | 0.201631 | 0.778781 | 0.588937 | 0.002148 | 0.002160 | 0.001485 |
| mp_pairwise_fold.test | RUN | 0.234351 | 1.749553 | 0.748928 | 0.001904 | 0.002154 | 0.001634 |
| mp_pairwise_fold_q.test | RUN | 0.183074 | 0.543220 | 0.419439 | 0.002077 | 0.001944 | 0.001827 |
| mp_sliding_fold.test | RUN | 0.396922 | 3.262219 | 1.454383 | 0.001877 | 0.001940 | 0.001640 |
| mp_sliding_fold_q.test | RUN | 0.400113 | 3.290336 | 1.453315 | 0.001656 | 0.001896 | 0.001392 |
| mp_intersperse.test | RUN | 0.218898 | 1.235740 | 0.647586 | 0.001816 | 0.002146 | 0.001758 |
| mp_split.test | RUN | 0.292010 | 2.330098 | 0.906403 | 0.002029 | 0.001575 | 0.001490 |
| mp_join.test | RUN | 0.234750 | 1.936758 | 0.838414 | 0.002071 | 0.002169 | 0.001735 |
| integral.test | RUN | 0.185845 | 0.885428 | 0.495823 | 0.001991 | 0.001934 | 0.001672 |
| mp_value.test | RUN | 0.012502 | 0.033874 | 0.036894 | 0.000856 | 0.000661 | 0.001751 |
| mp_identity.test | RUN | 0.182380 | 0.820395 | 0.487505 | 0.001851 | 0.001940 | 0.001585 |
| mp_inherit.test | RUN | 0.174209 | 0.593979 | 0.453111 | 0.001912 | 0.002036 | 0.001645 |
| mp_if.test | RUN | 0.179148 | 0.675307 | 0.433422 | 0.001822 | 0.001790 | 0.001680 |
| mp_if_sf.test | RUN | 0.170814 | 0.502692 | 0.391414 | 0.001740 | 0.002010 | 0.001702 |
| mp_eval_if.test | RUN | 0.177248 | 0.684542 | 0.461465 | 0.002010 | 0.001650 | 0.001756 |
| mp_eval_if_sf.test | RUN | 0.167905 | 0.486323 | 0.413103 | 0.002152 | 0.001942 | 0.001401 |
| mp_valid.test | RUN | 0.171041 | 0.497736 | 0.399376 | 0.001948 | 0.001664 | 0.001699 |
| mp_defer.test | RUN | 0.184343 | 0.842427 | 0.501147 | 0.001742 | 0.002074 | 0.001727 |
| mp_quote.test | RUN | 0.192063 | 0.843834 | 0.513380 | 0.002109 | 0.002232 | 0.001487 |
| mp_invoke_q.test | RUN | 0.203577 | 1.093960 | 0.576566 | 0.002108 | 0.002090 | 0.001317 |
| mp_invoke_q_sf.test | RUN | 0.175565 | 0.505022 | 0.380573 | 0.001860 | 0.002056 | 0.001695 |
| mp_quote_trait.test | RUN | 0.190333 | 0.917389 | 0.488529 | 0.001921 | 0.002028 | 0.001636 |
| mp_cond.test | RUN | 0.173749 | 0.555130 | 0.415353 | 0.001858 | 0.002050 | 0.001791 |
| mp_cond_sf.test | RUN | 0.171416 | 0.525548 | 0.397935 | 0.002166 | 0.001716 | 0.001306 |
| mp_not_fn.test | RUN | 0.169026 | 0.505550 | 0.390045 | 0.001844 | 0.002089 | 0.001346 |
| mp_eval_if_not.test | RUN | 0.174661 | 0.713970 | 0.456238 | 0.002022 | 0.002134 | 0.001677 |
| mp_eval_or.test | RUN | 0.174638 | 0.387687 | 0.430857 | 0.002102 | 0.002092 | 0.001510 |
| mp_compose.test | RUN | 0.192372 | 1.182989 | 0.523623 | 0.002091 | 0.002110 | 0.001553 |
| mp_valid_and_true.test | RUN | 0.172098 | 0.614848 | 0.432704 | 0.001834 | 0.002154 | 0.001435 |
| mp_compose_sf.test | COMPILE | 0.042318 | 0.078144 | 0.101374 | — | — | — |
| integer_sequence.test | RUN | 0.199548 | 1.181661 | 0.615452 | 0.002133 | 0.002132 | 0.001401 |
| tuple_for_each.test | RUN | 0.173743 | 0.465993 | 0.410604 | 0.001756 | 0.001960 | 0.001642 |
| tuple_for_each_cx.test | COMPILE | 0.032947 | 0.067398 | 0.078596 | — | — | — |
| tuple_apply.test | RUN | 0.173932 | 0.443784 | 0.456207 | 0.002076 | 0.001611 | 0.001751 |
| tuple_apply_cx.test | COMPILE | 0.046582 | 0.094176 | 0.104759 | — | — | — |
| construct_from_tuple.test | RUN | 0.170465 | 0.486255 | 0.416835 | 0.001854 | 0.002135 | 0.001599 |
| construct_from_tuple_cx.test | COMPILE | 0.047944 | 0.095909 | 0.094459 | — | — | — |
| tuple_transform.test | RUN | 0.274237 | 0.922893 | 0.865705 | 0.001872 | 0.001808 | 0.001641 |
| tuple_transform_2.test | RUN | 0.236427 | 0.671284 | 0.776927 | 0.002208 | 0.001832 | 0.001473 |
| tuple_transform_cx.test | COMPILE | 0.044711 | 0.087246 | 0.112717 | — | — | — |
| mp_set_contains.test | RUN | 0.173952 | 0.585515 | 0.435789 | 0.001821 | 0.002117 | 0.001634 |
| mp_set_push_back.test | RUN | 0.226396 | 1.855930 | 0.738975 | 0.002117 | 0.002146 | 0.001704 |
| mp_set_push_front.test | RUN | 0.285827 | 2.253970 | 0.854382 | 0.001846 | 0.001906 | 0.001691 |
| mp_is_set.test | RUN | 0.182543 | 0.613023 | 0.450847 | 0.002003 | 0.002291 | 0.001515 |
| mp_set_union.test | RUN | 0.221245 | 1.618295 | 0.712067 | 0.002184 | 0.002258 | 0.001738 |
| mp_set_union_sf.test | RUN | 0.172666 | 0.501247 | 0.426245 | 0.001738 | 0.002266 | 0.001534 |
| mp_set_difference.test | RUN | 0.196748 | 1.269601 | 0.590912 | 0.001644 | 0.002252 | 0.001586 |
| mp_set_difference_sf.test | RUN | 0.169879 | 0.505307 | 0.401760 | 0.002074 | 0.002011 | 0.001687 |
| mp_set_intersection.test | RUN | 0.193478 | 1.261007 | 0.594604 | 0.001978 | 0.002130 | 0.001734 |
| mp_set_intersection_sf.test | RUN | 0.175655 | 0.510135 | 0.398339 | 0.001967 | 0.002108 | 0.001550 |
| mp_all.test | RUN | 0.175706 | 0.643871 | 0.415014 | 0.002120 | 0.002046 | 0.001656 |
| mp_all_2.test | RUN | 0.477205 | 1.366787 | 0.977883 | 0.001849 | 0.002499 | 0.001741 |
| mp_and.test | RUN | 0.181934 | 0.619631 | 0.413147 | 0.002036 | 0.002150 | 0.001597 |
| mp_any.test | RUN | 0.184066 | 0.635371 | 0.427195 | 0.001528 | 0.001960 | 0.001664 |
| mp_any_2.test | RUN | 0.478792 | 1.363990 | 0.969530 | 0.001879 | 0.002067 | 0.001337 |
| mp_or.test | RUN | 0.176090 | 0.621779 | 0.421767 | 0.001996 | 0.002232 | 0.001632 |
| mp_same.test | RUN | 0.337482 | 1.032796 | 0.646236 | 0.001994 | 0.002105 | 0.001609 |
| mp_plus.test | RUN | 0.184054 | 0.735595 | 0.485991 | 0.001648 | 0.002234 | 0.001738 |
| mp_less.test | RUN | 0.176864 | 0.616847 | 0.436720 | 0.002142 | 0.002045 | 0.001695 |
| mp_min.test | RUN | 0.170565 | 0.566080 | 0.429837 | 0.001833 | 0.002190 | 0.001552 |
| mp_max.test | RUN | 0.174919 | 0.618824 | 0.438211 | 0.001825 | 0.002167 | 0.001259 |
| mp_similar.test | RUN | 0.176743 | 0.617860 | 0.425198 | 0.002091 | 0.002052 | 0.001666 |
| mp_map_find.test | RUN | 0.204132 | 1.114589 | 0.569031 | 0.002035 | 0.001702 | 0.001655 |
| mp_map_find_2.test | RUN | 0.198295 | 0.434074 | 0.485436 | 0.001764 | 0.002060 | 0.001693 |
| mp_map_find_3.test | RUN | 0.194733 | 0.432000 | 0.487381 | 0.001792 | 0.001817 | 0.001359 |
| mp_map_find_4.test | RUN | 0.188823 | 0.427836 | 0.420659 | 0.001701 | 0.001928 | 0.001633 |
| mp_map_contains.test | RUN | 0.182128 | 0.628939 | 0.436433 | 0.002203 | 0.002280 | 0.001570 |
| mp_map_insert.test | RUN | 0.238395 | 2.072389 | 0.783308 | 0.001932 | 0.002234 | 0.001396 |
| mp_map_replace.test | RUN | 0.295746 | 2.374573 | 0.906961 | 0.002108 | 0.002281 | 0.001462 |
| mp_map_erase.test | RUN | 0.229466 | 1.727201 | 0.759589 | 0.001723 | 0.002092 | 0.001401 |
| mp_map_update.test | RUN | 0.207835 | 1.136186 | 0.594999 | 0.002048 | 0.002103 | 0.001565 |
| mp_map_update_q.test | RUN | 0.203163 | 1.154297 | 0.597854 | 0.002104 | 0.001778 | 0.001346 |
| mp_map_keys.test | RUN | 0.203029 | 1.046036 | 0.574211 | 0.002070 | 0.002094 | 0.001268 |
| mp_is_map.test | RUN | 0.186848 | 0.611185 | 0.461324 | 0.002010 | 0.002123 | 0.001396 |
| mp_bind.test | RUN | 0.220869 | 1.821596 | 0.703029 | 0.002094 | 0.001665 | 0.001682 |
| mp_bind_q.test | RUN | 0.204921 | 1.160362 | 0.565067 | 0.001947 | 0.001834 | 0.001316 |
| mp_bind_front.test | RUN | 0.198003 | 1.269313 | 0.546727 | 0.002056 | 0.001861 | 0.001624 |
| mp_bind_back.test | RUN | 0.200698 | 1.291769 | 0.526350 | 0.001858 | 0.002098 | 0.001368 |
| mp_lambda.test | RUN | 0.427672 | 3.915595 | 1.468311 | 0.002180 | 0.001558 | 0.001356 |
| mpl.test | RUN | 0.398795 | 0.985811 | 1.153731 | 0.001835 | 0.001990 | 0.001479 |
| mpl_list.test | RUN | 0.222497 | 0.733412 | 0.511325 | 0.002078 | 0.001884 | 0.001742 |
| mpl_tuple.test | RUN | 0.223187 | 0.744976 | 0.535673 | 0.001841 | 0.001986 | 0.001409 |
| version.test | RUN | 0.118747 | 0.277779 | 0.280035 | 0.002016 | 0.002107 | 0.001531 |
| mp11_version.test | RUN | 0.145284 | 0.340900 | 0.342725 | 0.001946 | 0.002124 | 0.001511 |
| list_version.test | RUN | 0.124071 | 0.286792 | 0.283702 | 0.002054 | 0.001940 | 0.001632 |
| algorithm_version.test | RUN | 0.138482 | 0.310128 | 0.301459 | 0.001693 | 0.002122 | 0.001410 |
| integral_version.test | RUN | 0.121845 | 0.299155 | 0.272858 | 0.001902 | 0.002116 | 0.001608 |
| utility_version.test | RUN | 0.124403 | 0.279519 | 0.266550 | 0.001946 | 0.001856 | 0.001373 |
| function_version.test | RUN | 0.125732 | 0.309123 | 0.291314 | 0.001640 | 0.001837 | 0.001517 |
| map_version.test | RUN | 0.138277 | 0.295585 | 0.305894 | 0.001897 | 0.002032 | 0.001358 |
| set_version.test | RUN | 0.127328 | 0.281980 | 0.275215 | 0.001962 | 0.001738 | 0.001420 |
| bind_version.test | RUN | 0.138055 | 0.306341 | 0.298683 | 0.001894 | 0.001812 | 0.001354 |
| integer_sequence_version.test | RUN | 0.120480 | 0.292151 | 0.278048 | 0.002146 | 0.002157 | 0.001265 |
| tuple_version.test | RUN | 0.132980 | 0.301374 | 0.292968 | 0.001657 | 0.001918 | 0.001284 |
| mpl_version.test | RUN | 0.101998 | 0.246419 | 0.200382 | 0.001638 | 0.001610 | 0.001266 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.006× | 1.006×, 1.006× | 1.003× |
| clang | 1.070× | 1.080×, 1.061× | 1.025× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000881s | 0.000860s | 0.000894s | byte equality observed |
| bind_version.test | 10 | 0.000873s | 0.000849s | 0.000891s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000877s | 0.000861s | 0.000903s | byte equality observed |
| function_version.test | 10 | 0.000868s | 0.000870s | 0.000919s | byte equality observed |
| integer_sequence.test | 10 | 0.000865s | 0.000886s | 0.000925s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000882s | 0.000871s | 0.000900s | byte equality observed |
| integral.test | 10 | 0.000891s | 0.000895s | 0.000888s | byte equality observed |
| integral_version.test | 10 | 0.000875s | 0.000895s | 0.000898s | byte equality observed |
| list_version.test | 10 | 0.000868s | 0.000899s | 0.000883s | byte equality observed |
| map_version.test | 10 | 0.000899s | 0.000922s | 0.000896s | byte equality observed |
| mp11_version.test | 10 | 0.000902s | 0.000894s | 0.000893s | byte equality observed |
| mp_all.test | 10 | 0.000911s | 0.000881s | 0.000917s | byte equality observed |
| mp_all_2.test | 10 | 0.000904s | 0.000906s | 0.000879s | byte equality observed |
| mp_all_of.test | 10 | 0.000894s | 0.000902s | 0.000911s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000897s | 0.000905s | 0.000883s | byte equality observed |
| mp_and.test | 10 | 0.000889s | 0.000912s | 0.000891s | byte equality observed |
| mp_any.test | 10 | 0.000916s | 0.000894s | 0.000897s | byte equality observed |
| mp_any_2.test | 10 | 0.000892s | 0.000905s | 0.000914s | byte equality observed |
| mp_any_of.test | 10 | 0.000887s | 0.000905s | 0.000892s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000896s | 0.000894s | 0.000917s | byte equality observed |
| mp_append.test | 10 | 0.000882s | 0.000940s | 0.000886s | byte equality observed |
| mp_append_2.test | 10 | 0.000910s | 0.000927s | 0.000886s | byte equality observed |
| mp_append_3.test | 10 | 0.000431s | 0.000418s | 0.000889s | byte equality observed |
| mp_append_sf.test | 10 | 0.000909s | 0.000922s | 0.000902s | byte equality observed |
| mp_apply_q.test | 10 | 0.000913s | 0.000908s | 0.000898s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000906s | 0.000918s | 0.000915s | byte equality observed |
| mp_assign.test | 10 | 0.000917s | 0.000929s | 0.000886s | byte equality observed |
| mp_assign_2.test | 10 | 0.000426s | 0.000432s | 0.000857s | byte equality observed |
| mp_at.test | 10 | 0.000905s | 0.000922s | 0.000891s | byte equality observed |
| mp_at_2.test | 10 | 0.000418s | 0.000427s | 0.000876s | byte equality observed |
| mp_at_sf.test | 10 | 0.000885s | 0.000908s | 0.000894s | byte equality observed |
| mp_back.test | 10 | 0.000898s | 0.000904s | 0.000885s | byte equality observed |
| mp_back_2.test | 10 | 0.000423s | 0.000435s | 0.000875s | byte equality observed |
| mp_bind.test | 10 | 0.000912s | 0.000922s | 0.000908s | byte equality observed |
| mp_bind_back.test | 10 | 0.000886s | 0.000894s | 0.000899s | byte equality observed |
| mp_bind_front.test | 9 | 0.000885s | 0.000915s | 0.000892s | byte equality observed |
| mp_bind_q.test | 10 | 0.000897s | 0.000921s | 0.000899s | byte equality observed |
| mp_clear.test | 10 | 0.000911s | 0.000922s | 0.000879s | byte equality observed |
| mp_clear_2.test | 10 | 0.000433s | 0.000430s | 0.000892s | byte equality observed |
| mp_compose.test | 10 | 0.000884s | 0.000910s | 0.000890s | byte equality observed |
| mp_cond.test | 10 | 0.000896s | 0.000913s | 0.000911s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000901s | 0.000923s | 0.000914s | byte equality observed |
| mp_contains.test | 10 | 0.000909s | 0.000924s | 0.000899s | byte equality observed |
| mp_copy_if.test | 10 | 0.000905s | 0.000906s | 0.000893s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000907s | 0.000904s | 0.000892s | byte equality observed |
| mp_count.test | 10 | 0.000893s | 0.000924s | 0.000916s | byte equality observed |
| mp_count_if.test | 10 | 0.000892s | 0.000914s | 0.000882s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000897s | 0.000919s | 0.000897s | byte equality observed |
| mp_defer.test | 10 | 0.000888s | 0.000885s | 0.000881s | byte equality observed |
| mp_drop.test | 10 | 0.000905s | 0.000936s | 0.000895s | byte equality observed |
| mp_drop_2.test | 10 | 0.000433s | 0.000426s | 0.000885s | byte equality observed |
| mp_empty.test | 10 | 0.000904s | 0.000915s | 0.000878s | byte equality observed |
| mp_empty_2.test | 10 | 0.000434s | 0.000426s | 0.000887s | byte equality observed |
| mp_erase.test | 10 | 0.000927s | 0.000940s | 0.000887s | byte equality observed |
| mp_erase_2.test | 10 | 0.000433s | 0.000415s | 0.000872s | byte equality observed |
| mp_eval_if.test | 10 | 0.000912s | 0.000918s | 0.000884s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000904s | 0.000897s | 0.000889s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000894s | 0.000902s | 0.000881s | byte equality observed |
| mp_eval_or.test | 10 | 0.000911s | 0.000924s | 0.000883s | byte equality observed |
| mp_fill.test | 10 | 0.000921s | 0.000918s | 0.000883s | byte equality observed |
| mp_fill_2.test | 10 | 0.000435s | 0.000418s | 0.000868s | byte equality observed |
| mp_filter.test | 10 | 0.000880s | 0.000911s | 0.000893s | byte equality observed |
| mp_find.test | 10 | 0.000910s | 0.000907s | 0.000879s | byte equality observed |
| mp_find_if.test | 10 | 0.000889s | 0.000904s | 0.000915s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000902s | 0.000913s | 0.000896s | byte equality observed |
| mp_flatten.test | 10 | 0.000917s | 0.000896s | 0.000889s | byte equality observed |
| mp_fold.test | 10 | 0.000928s | 0.000903s | 0.000901s | byte equality observed |
| mp_fold_q.test | 10 | 0.000886s | 0.000937s | 0.000905s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000899s | 0.000895s | 0.000918s | byte equality observed |
| mp_for_each.test | 10 | 0.000889s | 0.000887s | 0.000888s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000902s | 0.000912s | 0.000914s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000879s | 0.000916s | 0.000924s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000890s | 0.000884s | 0.000895s | byte equality observed |
| mp_front.test | 10 | 0.000888s | 0.000933s | 0.000889s | byte equality observed |
| mp_front_2.test | 10 | 0.000426s | 0.000427s | 0.000874s | byte equality observed |
| mp_identity.test | 10 | 0.000898s | 0.000899s | 0.000870s | byte equality observed |
| mp_if.test | 10 | 0.000892s | 0.000933s | 0.000877s | byte equality observed |
| mp_if_sf.test | 10 | 0.000882s | 0.000906s | 0.000890s | byte equality observed |
| mp_inherit.test | 10 | 0.000887s | 0.000892s | 0.000903s | byte equality observed |
| mp_insert.test | 10 | 0.000911s | 0.000935s | 0.000882s | byte equality observed |
| mp_insert_2.test | 10 | 0.000427s | 0.000427s | 0.000879s | byte equality observed |
| mp_intersperse.test | 10 | 0.000872s | 0.000910s | 0.000880s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000906s | 0.000923s | 0.000896s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.000907s | 0.000913s | 0.000891s | byte equality observed |
| mp_iota.test | 10 | 0.000895s | 0.000897s | 0.000880s | byte equality observed |
| mp_iota_2.test | 10 | 0.000901s | 0.000912s | 0.000894s | byte equality observed |
| mp_is_list.test | 10 | 0.000899s | 0.000892s | 0.000902s | byte equality observed |
| mp_is_map.test | 10 | 0.000913s | 0.000889s | 0.000907s | byte equality observed |
| mp_is_set.test | 10 | 0.000919s | 0.000906s | 0.000890s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000892s | 0.000893s | 0.000885s | byte equality observed |
| mp_iterate.test | 10 | 0.000888s | 0.000903s | 0.000887s | byte equality observed |
| mp_join.test | 10 | 0.000886s | 0.000891s | 0.000883s | byte equality observed |
| mp_lambda.test | 10 | 0.000908s | 0.000907s | 0.000881s | byte equality observed |
| mp_less.test | 10 | 0.000888s | 0.000892s | 0.000891s | byte equality observed |
| mp_list_c.test | 10 | 0.000895s | 0.000898s | 0.000904s | byte equality observed |
| mp_list_v.test | 10 | 0.000433s | 0.000419s | 0.000846s | byte equality observed |
| mp_map_contains.test | 10 | 0.000911s | 0.000914s | 0.000890s | byte equality observed |
| mp_map_erase.test | 10 | 0.000888s | 0.000901s | 0.000882s | byte equality observed |
| mp_map_find.test | 10 | 0.000902s | 0.000910s | 0.000877s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000898s | 0.000890s | 0.000876s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000897s | 0.000909s | 0.000876s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000902s | 0.000887s | 0.000871s | byte equality observed |
| mp_map_insert.test | 10 | 0.000894s | 0.000932s | 0.000891s | byte equality observed |
| mp_map_keys.test | 10 | 0.000891s | 0.000913s | 0.000893s | byte equality observed |
| mp_map_replace.test | 10 | 0.000941s | 0.000903s | 0.000904s | byte equality observed |
| mp_map_update.test | 10 | 0.000912s | 0.000885s | 0.000883s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000906s | 0.000912s | 0.000880s | byte equality observed |
| mp_max.test | 10 | 0.000898s | 0.000911s | 0.000869s | byte equality observed |
| mp_max_element.test | 10 | 0.000914s | 0.000909s | 0.000878s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000427s | 0.000427s | 0.000874s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000900s | 0.000925s | 0.000877s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000421s | 0.000418s | 0.000858s | byte equality observed |
| mp_min.test | 10 | 0.000884s | 0.000886s | 0.000873s | byte equality observed |
| mp_min_element.test | 10 | 0.000884s | 0.000887s | 0.000886s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000430s | 0.000422s | 0.000861s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000913s | 0.000917s | 0.000877s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000427s | 0.000432s | 0.000857s | byte equality observed |
| mp_none_of.test | 10 | 0.000894s | 0.000886s | 0.000864s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000907s | 0.000905s | 0.000879s | byte equality observed |
| mp_not_fn.test | 10 | 0.000900s | 0.000885s | 0.000894s | byte equality observed |
| mp_nth_element.test | 10 | 0.000904s | 0.000912s | 0.000878s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000897s | 0.000901s | 0.000895s | byte equality observed |
| mp_or.test | 10 | 0.000902s | 0.000892s | 0.000887s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000913s | 0.000919s | 0.000909s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000899s | 0.000891s | 0.000921s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000926s | 0.000916s | 0.000908s | byte equality observed |
| mp_partition.test | 10 | 0.000918s | 0.000904s | 0.000903s | byte equality observed |
| mp_partition_q.test | 10 | 0.000898s | 0.000906s | 0.000923s | byte equality observed |
| mp_plus.test | 10 | 0.000891s | 0.000914s | 0.000912s | byte equality observed |
| mp_pop_back.test | 10 | 0.000951s | 0.000904s | 0.000898s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000431s | 0.000426s | 0.000877s | byte equality observed |
| mp_pop_front.test | 10 | 0.000910s | 0.000908s | 0.000889s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000423s | 0.000423s | 0.000864s | byte equality observed |
| mp_power_set.test | 10 | 0.000888s | 0.000898s | 0.000889s | byte equality observed |
| mp_product.test | 10 | 0.000897s | 0.000933s | 0.000919s | byte equality observed |
| mp_push_back.test | 10 | 0.000934s | 0.000925s | 0.000883s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000431s | 0.000420s | 0.000837s | byte equality observed |
| mp_push_front.test | 10 | 0.000915s | 0.000913s | 0.000866s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000427s | 0.000428s | 0.000847s | byte equality observed |
| mp_quote.test | 10 | 0.000907s | 0.000899s | 0.000886s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000882s | 0.000902s | 0.000883s | byte equality observed |
| mp_remove.test | 10 | 0.000911s | 0.000942s | 0.000890s | byte equality observed |
| mp_remove_if.test | 10 | 0.000898s | 0.000959s | 0.000905s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000899s | 0.000888s | 0.000881s | byte equality observed |
| mp_rename.test | 10 | 0.000924s | 0.000918s | 0.000897s | byte equality observed |
| mp_rename_2.test | 10 | 0.000429s | 0.000430s | 0.000861s | byte equality observed |
| mp_rename_v.test | 10 | 0.000426s | 0.000420s | 0.000848s | byte equality observed |
| mp_repeat.test | 10 | 0.000950s | 0.000943s | 0.000870s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000425s | 0.000433s | 0.000867s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000883s | 0.000878s | 0.000882s | byte equality observed |
| mp_replace.test | 10 | 0.000893s | 0.000898s | 0.000890s | byte equality observed |
| mp_replace_at.test | 10 | 0.000911s | 0.000898s | 0.000883s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000917s | 0.000905s | 0.000879s | byte equality observed |
| mp_replace_front.test | 10 | 0.000902s | 0.000910s | 0.000876s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000427s | 0.000417s | 0.000869s | byte equality observed |
| mp_replace_if.test | 10 | 0.000895s | 0.000902s | 0.000892s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000910s | 0.000899s | 0.000881s | byte equality observed |
| mp_replace_second.test | 10 | 0.000912s | 0.000918s | 0.000890s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000437s | 0.000418s | 0.000849s | byte equality observed |
| mp_replace_third.test | 10 | 0.000914s | 0.000913s | 0.000875s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000418s | 0.000433s | 0.000871s | byte equality observed |
| mp_reverse.test | 10 | 0.000920s | 0.000899s | 0.000893s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000936s | 0.000900s | 0.000892s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000891s | 0.000898s | 0.000897s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000885s | 0.000898s | 0.000881s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000923s | 0.000889s | 0.000877s | byte equality observed |
| mp_same.test | 10 | 0.000896s | 0.000904s | 0.000914s | byte equality observed |
| mp_second.test | 10 | 0.000922s | 0.000921s | 0.000892s | byte equality observed |
| mp_second_2.test | 10 | 0.000430s | 0.000417s | 0.000856s | byte equality observed |
| mp_set_contains.test | 10 | 0.000914s | 0.000910s | 0.000894s | byte equality observed |
| mp_set_difference.test | 10 | 0.000892s | 0.000889s | 0.000879s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000900s | 0.000899s | 0.000893s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000885s | 0.000899s | 0.000877s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000910s | 0.000903s | 0.000892s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000901s | 0.000899s | 0.000892s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000910s | 0.000911s | 0.000890s | byte equality observed |
| mp_set_union.test | 10 | 0.000898s | 0.000925s | 0.000884s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000889s | 0.000901s | 0.000892s | byte equality observed |
| mp_similar.test | 10 | 0.000892s | 0.000896s | 0.000886s | byte equality observed |
| mp_size.test | 10 | 0.000907s | 0.000924s | 0.000885s | byte equality observed |
| mp_size_2.test | 10 | 0.000411s | 0.000431s | 0.000871s | byte equality observed |
| mp_slice.test | 10 | 0.000942s | 0.000931s | 0.000901s | byte equality observed |
| mp_slice_2.test | 10 | 0.000428s | 0.000421s | 0.000859s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000923s | 0.000914s | 0.000904s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000927s | 0.000911s | 0.000875s | byte equality observed |
| mp_sort.test | 10 | 0.000898s | 0.000889s | 0.000893s | byte equality observed |
| mp_sort_q.test | 10 | 0.000899s | 0.000903s | 0.000917s | byte equality observed |
| mp_split.test | 10 | 0.000934s | 0.000910s | 0.000928s | byte equality observed |
| mp_starts_with.test | 10 | 0.000901s | 0.000885s | 0.000890s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000903s | 0.000892s | 0.000889s | byte equality observed |
| mp_take.test | 10 | 0.000933s | 0.000925s | 0.000893s | byte equality observed |
| mp_take_2.test | 10 | 0.000428s | 0.000438s | 0.000863s | byte equality observed |
| mp_third.test | 10 | 0.000923s | 0.000957s | 0.000886s | byte equality observed |
| mp_third_2.test | 10 | 0.000422s | 0.000437s | 0.000885s | byte equality observed |
| mp_transform.test | 10 | 0.000912s | 0.000934s | 0.000888s | byte equality observed |
| mp_transform_2.test | 10 | 0.000866s | 0.000881s | 0.000891s | byte equality observed |
| mp_transform_front.test | 10 | 0.000904s | 0.000927s | 0.000888s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000424s | 0.000436s | 0.000863s | byte equality observed |
| mp_transform_if.test | 10 | 0.000906s | 0.000931s | 0.000892s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000906s | 0.000926s | 0.000904s | byte equality observed |
| mp_transform_q.test | 10 | 0.000914s | 0.000931s | 0.000892s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000900s | 0.000893s | 0.000891s | byte equality observed |
| mp_transform_second.test | 10 | 0.000905s | 0.000930s | 0.000895s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000423s | 0.000429s | 0.000867s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000887s | 0.000908s | 0.000886s | byte equality observed |
| mp_transform_third.test | 10 | 0.000891s | 0.000920s | 0.000884s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000422s | 0.000430s | 0.000851s | byte equality observed |
| mp_unique.test | 10 | 0.000896s | 0.000925s | 0.000868s | byte equality observed |
| mp_unique_if.test | 10 | 0.000926s | 0.000929s | 0.000896s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000902s | 0.000911s | 0.000886s | byte equality observed |
| mp_valid.test | 10 | 0.000892s | 0.000914s | 0.000898s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000900s | 0.000915s | 0.000875s | byte equality observed |
| mp_value.test | 10 | 0.000425s | 0.000435s | 0.000885s | byte equality observed |
| mp_with_index.test | 10 | 0.001345s | 0.001325s | 0.001216s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000428s | 0.000432s | 0.000857s | byte equality observed |
| mpl.test | 10 | 0.000930s | 0.000903s | 0.000895s | byte equality observed |
| mpl_list.test | 10 | 0.000894s | 0.000928s | 0.000898s | byte equality observed |
| mpl_tuple.test | 10 | 0.000897s | 0.000925s | 0.000867s | byte equality observed |
| mpl_version.test | 10 | 0.000891s | 0.000899s | 0.000878s | byte equality observed |
| set_version.test | 10 | 0.000893s | 0.000903s | 0.000863s | byte equality observed |
| tuple_apply.test | 10 | 0.000897s | 0.000887s | 0.000862s | byte equality observed |
| tuple_for_each.test | 10 | 0.000898s | 0.000893s | 0.000861s | byte equality observed |
| tuple_transform.test | 10 | 0.000888s | 0.000908s | 0.000861s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000907s | 0.000898s | 0.000906s | byte equality observed |
| tuple_version.test | 10 | 0.000908s | 0.000895s | 0.000888s | byte equality observed |
| utility_version.test | 10 | 0.000898s | 0.000881s | 0.000877s | byte equality observed |
| version.test | 10 | 0.000905s | 0.000900s | 0.000869s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
