# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.050448 | 0.095657 | 0.194757 | — | — | — |
| complex_h.test | COMPILE | 0.210745 | 0.436570 | 0.746533 | — | — | — |
| mp_size.test | RUN | 0.240473 | 1.320241 | 0.891813 | 0.001865 | 0.001806 | 0.002050 |
| mp_size_2.test | RUN | 0.021127 | 0.045753 | 0.076596 | 0.000826 | 0.000896 | 0.001964 |
| mp_empty.test | RUN | 0.232698 | 0.802686 | 0.854869 | 0.001908 | 0.002088 | 0.001844 |
| mp_empty_2.test | RUN | 0.021820 | 0.048172 | 0.080670 | 0.000675 | 0.000814 | 0.002034 |
| mp_assign.test | RUN | 0.262148 | 1.672405 | 1.149461 | 0.001688 | 0.002112 | 0.001892 |
| mp_assign_2.test | RUN | 0.022686 | 0.051741 | 0.083841 | 0.000779 | 0.000824 | 0.001780 |
| mp_clear.test | RUN | 0.226201 | 0.742477 | 0.897968 | 0.001871 | 0.001933 | 0.001828 |
| mp_clear_2.test | RUN | 0.021980 | 0.048708 | 0.066243 | 0.000831 | 0.000787 | 0.001874 |
| mp_front.test | RUN | 0.246880 | 1.163675 | 0.916782 | 0.001869 | 0.001870 | 0.001920 |
| mp_front_2.test | RUN | 0.021161 | 0.045496 | 0.080957 | 0.000667 | 0.000834 | 0.001951 |
| mp_pop_front.test | RUN | 0.246776 | 1.225875 | 0.974038 | 0.001727 | 0.001821 | 0.001761 |
| mp_pop_front_2.test | RUN | 0.023184 | 0.049753 | 0.076415 | 0.000665 | 0.000825 | 0.001864 |
| mp_second.test | RUN | 0.235396 | 0.776333 | 0.901275 | 0.001824 | 0.001924 | 0.001924 |
| mp_second_2.test | RUN | 0.021884 | 0.050189 | 0.082165 | 0.000738 | 0.000909 | 0.002074 |
| mp_third.test | RUN | 0.228358 | 0.724807 | 0.885675 | 0.001912 | 0.002102 | 0.001832 |
| mp_third_2.test | RUN | 0.020392 | 0.049604 | 0.068260 | 0.000798 | 0.000805 | 0.001723 |
| mp_push_front.test | RUN | 0.297329 | 2.541764 | 1.439181 | 0.001676 | 0.001979 | 0.002088 |
| mp_push_front_2.test | RUN | 0.021909 | 0.047570 | 0.082610 | 0.000713 | 0.000875 | 0.002024 |
| mp_push_back.test | RUN | 0.303924 | 2.531167 | 1.532022 | 0.001819 | 0.001841 | 0.001756 |
| mp_push_back_2.test | RUN | 0.021854 | 0.051388 | 0.082096 | 0.000717 | 0.000785 | 0.001997 |
| mp_rename.test | RUN | 0.293436 | 2.302763 | 1.341635 | 0.002056 | 0.001832 | 0.001642 |
| mp_rename_2.test | RUN | 0.021349 | 0.051151 | 0.078838 | 0.000784 | 0.000873 | 0.001966 |
| mp_append.test | RUN | 0.299355 | 2.637392 | 1.454015 | 0.002042 | 0.002083 | 0.001966 |
| mp_append_2.test | RUN | 0.635778 | 5.828433 | 1.843563 | 0.001834 | 0.002020 | 0.001631 |
| mp_append_3.test | RUN | 0.022133 | 0.047034 | 0.072108 | 0.000807 | 0.000683 | 0.001970 |
| mp_append_sf.test | RUN | 0.232434 | 0.682250 | 0.825422 | 0.001749 | 0.001938 | 0.002025 |
| mp_replace_front.test | RUN | 0.275856 | 1.913239 | 1.215009 | 0.001813 | 0.001966 | 0.002094 |
| mp_replace_front_2.test | RUN | 0.021415 | 0.051050 | 0.081565 | 0.000687 | 0.000682 | 0.001918 |
| mp_replace_second.test | RUN | 0.265230 | 1.223046 | 1.081131 | 0.001842 | 0.001872 | 0.002076 |
| mp_replace_second_2.test | RUN | 0.021168 | 0.050107 | 0.078832 | 0.000703 | 0.000829 | 0.001736 |
| mp_replace_third.test | RUN | 0.250155 | 1.007502 | 1.038661 | 0.001880 | 0.001701 | 0.002043 |
| mp_replace_third_2.test | RUN | 0.021349 | 0.046823 | 0.084252 | 0.000768 | 0.000817 | 0.001892 |
| mp_apply_q.test | RUN | 0.277303 | 2.312090 | 1.303721 | 0.001960 | 0.001886 | 0.002129 |
| mp_apply_q_sf.test | RUN | 0.225848 | 0.706537 | 0.817132 | 0.001766 | 0.001868 | 0.001992 |
| mp_is_list.test | RUN | 0.228700 | 0.804901 | 0.926893 | 0.001920 | 0.001860 | 0.001848 |
| mp_list_c.test | RUN | 0.243929 | 0.975246 | 0.969302 | 0.001847 | 0.001936 | 0.002154 |
| mp_transform_front.test | RUN | 0.261849 | 1.901689 | 1.101229 | 0.001894 | 0.001832 | 0.002118 |
| mp_transform_front_2.test | RUN | 0.022226 | 0.049679 | 0.078697 | 0.000733 | 0.000692 | 0.001966 |
| mp_transform_second.test | RUN | 0.253791 | 1.628924 | 1.042245 | 0.001748 | 0.001789 | 0.001606 |
| mp_transform_second_2.test | RUN | 0.022260 | 0.048255 | 0.081918 | 0.000835 | 0.000837 | 0.001765 |
| mp_transform_third.test | RUN | 0.243155 | 1.239675 | 0.967338 | 0.001657 | 0.001960 | 0.001918 |
| mp_transform_third_2.test | RUN | 0.022099 | 0.048567 | 0.072639 | 0.000722 | 0.000803 | 0.001846 |
| mp_list_v.test | RUN | 0.021287 | 0.049837 | 0.080345 | 0.000743 | 0.000727 | 0.002038 |
| mp_rename_v.test | RUN | 0.021787 | 0.049367 | 0.079649 | 0.000684 | 0.000835 | 0.001571 |
| mp_is_value_list.test | RUN | 0.221637 | 0.519094 | 0.807833 | 0.001840 | 0.001745 | 0.002008 |
| mp_transform.test | RUN | 0.516735 | 3.899886 | 2.355813 | 0.001826 | 0.001954 | 0.002162 |
| mp_transform_2.test | RUN | 0.215147 | 0.476428 | 0.819882 | 0.001848 | 0.002076 | 0.001855 |
| mp_transform_q.test | RUN | 0.501475 | 3.699180 | 2.309499 | 0.001743 | 0.001984 | 0.001944 |
| mp_transform_q_2.test | RUN | 0.549004 | 1.239707 | 3.009739 | 0.001945 | 0.001892 | 0.001704 |
| mp_transform_sf.test | RUN | 0.245131 | 0.724230 | 0.917010 | 0.001848 | 0.001830 | 0.002031 |
| mp_transform_if.test | RUN | 0.284847 | 1.908453 | 1.308726 | 0.001932 | 0.001702 | 0.002150 |
| mp_transform_if_q.test | RUN | 0.296074 | 1.920753 | 1.328332 | 0.001794 | 0.001957 | 0.001643 |
| mp_filter.test | RUN | 0.259779 | 1.153106 | 1.014983 | 0.001884 | 0.001859 | 0.001668 |
| mp_fill.test | RUN | 0.246161 | 0.882552 | 0.948595 | 0.001659 | 0.002021 | 0.002104 |
| mp_fill_2.test | RUN | 0.036587 | 0.075677 | 0.136986 | 0.000847 | 0.000956 | 0.002012 |
| mp_count.test | RUN | 0.444643 | 1.993644 | 1.475351 | 0.001956 | 0.001818 | 0.001598 |
| mp_count_if.test | RUN | 0.452392 | 2.030624 | 1.603484 | 0.001748 | 0.002072 | 0.001999 |
| mp_count_if_q.test | RUN | 0.254116 | 1.377037 | 0.985270 | 0.001664 | 0.001830 | 0.002142 |
| mp_contains.test | RUN | 0.244630 | 0.850460 | 0.920970 | 0.001806 | 0.002110 | 0.001931 |
| mp_starts_with.test | RUN | 0.244703 | 0.826234 | 0.896630 | 0.001598 | 0.001882 | 0.002006 |
| mp_starts_with_sf.test | RUN | 0.235752 | 0.718375 | 0.856777 | 0.001662 | 0.002027 | 0.001932 |
| mp_repeat.test | RUN | 0.344800 | 3.353699 | 1.659303 | 0.001900 | 0.001731 | 0.001953 |
| mp_repeat_2.test | RUN | 0.038286 | 0.080162 | 0.141693 | 0.000738 | 0.000868 | 0.002050 |
| mp_repeat_3.test | RUN | 0.284219 | 0.460425 | 0.832774 | 0.001702 | 0.001965 | 0.002058 |
| mp_product.test | RUN | 0.276872 | 2.032761 | 1.224257 | 0.001904 | 0.002135 | 0.002133 |
| mp_drop.test | RUN | 0.293940 | 2.527873 | 1.277824 | 0.001693 | 0.001758 | 0.001865 |
| mp_drop_2.test | RUN | 0.037166 | 0.081270 | 0.143947 | 0.000838 | 0.000896 | 0.001871 |
| mp_iota.test | RUN | 0.284499 | 2.127746 | 1.240850 | 0.001736 | 0.002030 | 0.001950 |
| mp_iota_2.test | RUN | 0.305392 | 2.594290 | 1.347518 | 0.001655 | 0.001874 | 0.001858 |
| mp_at.test | RUN | 0.257860 | 1.166215 | 1.037556 | 0.001739 | 0.001866 | 0.002098 |
| mp_at_2.test | RUN | 0.039696 | 0.066574 | 0.143399 | 0.000842 | 0.000893 | 0.002060 |
| mp_at_sf.test | RUN | 0.235442 | 0.714607 | 0.884861 | 0.001881 | 0.002107 | 0.002206 |
| mp_take.test | RUN | 0.384541 | 3.378610 | 1.618900 | 0.001982 | 0.001831 | 0.001960 |
| mp_take_2.test | RUN | 0.037814 | 0.078070 | 0.143923 | 0.000862 | 0.000927 | 0.001946 |
| mp_slice.test | RUN | 0.448345 | 3.336436 | 2.041753 | 0.001907 | 0.001927 | 0.002096 |
| mp_slice_2.test | RUN | 0.039996 | 0.078411 | 0.142841 | 0.000841 | 0.000811 | 0.001998 |
| mp_replace.test | RUN | 0.296672 | 1.714422 | 1.349300 | 0.001854 | 0.001879 | 0.002107 |
| mp_replace_if.test | RUN | 0.273391 | 1.515376 | 1.267024 | 0.002052 | 0.001884 | 0.001944 |
| mp_replace_if_q.test | RUN | 0.285144 | 1.520396 | 1.242173 | 0.001828 | 0.002214 | 0.002068 |
| mp_copy_if.test | RUN | 0.294834 | 2.137005 | 1.235808 | 0.001870 | 0.001888 | 0.002043 |
| mp_copy_if_q.test | RUN | 0.280486 | 2.142269 | 1.210870 | 0.001820 | 0.001944 | 0.002154 |
| mp_remove.test | RUN | 0.275905 | 1.455350 | 1.231988 | 0.002019 | 0.002144 | 0.002036 |
| mp_remove_if.test | RUN | 0.291790 | 2.264812 | 1.269577 | 0.001800 | 0.002034 | 0.002092 |
| mp_remove_if_q.test | RUN | 0.298013 | 2.232379 | 1.290561 | 0.001889 | 0.001958 | 0.001680 |
| mp_partition.test | RUN | 0.288726 | 2.102745 | 1.360597 | 0.001940 | 0.001812 | 0.002068 |
| mp_partition_q.test | RUN | 0.289392 | 2.109709 | 1.358278 | 0.001907 | 0.002043 | 0.001936 |
| mp_sort.test | RUN | 0.275384 | 1.534903 | 1.211369 | 0.002028 | 0.001874 | 0.002023 |
| mp_sort_q.test | RUN | 0.285066 | 1.525076 | 1.160181 | 0.001997 | 0.001793 | 0.002063 |
| mp_find.test | RUN | 0.270469 | 1.652567 | 1.069422 | 0.001974 | 0.001834 | 0.001792 |
| mp_find_if.test | RUN | 0.262158 | 1.511101 | 1.045641 | 0.001746 | 0.001726 | 0.001612 |
| mp_find_if_q.test | RUN | 0.288623 | 1.722269 | 1.242641 | 0.001911 | 0.002038 | 0.002066 |
| mp_reverse.test | RUN | 0.522901 | 4.345394 | 2.255092 | 0.001942 | 0.001961 | 0.002106 |
| mp_fold.test | RUN | 0.922473 | 3.397698 | 5.567484 | 0.001786 | 0.001938 | 0.002092 |
| mp_fold_q.test | RUN | 0.267076 | 1.542731 | 1.189914 | 0.001667 | 0.001974 | 0.002066 |
| mp_fold_q_sf.test | RUN | 0.242549 | 0.718033 | 0.923336 | 0.001889 | 0.001944 | 0.002048 |
| mp_reverse_fold.test | RUN | 0.448524 | 3.281248 | 1.660195 | 0.001927 | 0.001935 | 0.002041 |
| mp_reverse_fold_q.test | RUN | 0.270975 | 1.818856 | 1.206148 | 0.001777 | 0.001807 | 0.001956 |
| mp_unique.test | RUN | 0.274588 | 1.680249 | 1.175064 | 0.001990 | 0.002020 | 0.001965 |
| mp_unique_if.test | RUN | 0.480685 | 3.349911 | 1.870524 | 0.001728 | 0.001852 | 0.001806 |
| mp_unique_if_q.test | RUN | 0.422136 | 3.390869 | 1.486911 | 0.001710 | 0.001814 | 0.001866 |
| mp_all_of.test | RUN | 0.622440 | 1.849547 | 2.043851 | 0.002062 | 0.001832 | 0.001918 |
| mp_all_of_q.test | RUN | 0.245625 | 0.827208 | 0.913036 | 0.001834 | 0.001905 | 0.002158 |
| mp_any_of.test | RUN | 0.634150 | 1.880457 | 2.007791 | 0.001736 | 0.002004 | 0.002134 |
| mp_any_of_q.test | RUN | 0.243646 | 0.833682 | 0.926380 | 0.001924 | 0.001874 | 0.001854 |
| mp_none_of.test | RUN | 0.647065 | 1.908654 | 1.957426 | 0.001748 | 0.001907 | 0.001867 |
| mp_none_of_q.test | RUN | 0.237519 | 0.837788 | 0.861059 | 0.001780 | 0.001919 | 0.001902 |
| mp_replace_at.test | RUN | 0.293758 | 1.592207 | 1.217065 | 0.001970 | 0.001976 | 0.002046 |
| mp_replace_at_c.test | RUN | 0.299896 | 1.691436 | 1.360416 | 0.002018 | 0.001908 | 0.002036 |
| mp_for_each.test | RUN | 0.286225 | 1.250839 | 1.523820 | 0.001955 | 0.001733 | 0.001762 |
| mp_insert.test | RUN | 0.427313 | 3.321576 | 1.915979 | 0.001878 | 0.001872 | 0.002003 |
| mp_insert_2.test | RUN | 0.040592 | 0.085028 | 0.144674 | 0.000743 | 0.000776 | 0.002001 |
| mp_erase.test | RUN | 0.460946 | 3.538498 | 2.194456 | 0.001578 | 0.001971 | 0.001991 |
| mp_erase_2.test | RUN | 0.037243 | 0.079831 | 0.125301 | 0.000880 | 0.000849 | 0.001832 |
| mp_with_index.test | RUN | 0.656592 | 7.262256 | 4.880494 | 0.002406 | 0.002368 | 0.002272 |
| mp_with_index_cx.test | RUN | 0.004511 | 0.021933 | 0.031020 | 0.000843 | 0.000866 | 0.002020 |
| mp_from_sequence.test | RUN | 0.289847 | 1.898132 | 1.350086 | 0.002023 | 0.001928 | 0.001772 |
| mp_from_sequence_2.test | RUN | 0.299007 | 2.248257 | 1.372400 | 0.001700 | 0.001857 | 0.002083 |
| mp_from_sequence_3.test | RUN | 0.248623 | 0.983894 | 0.987682 | 0.001818 | 0.002092 | 0.001625 |
| mp_min_element.test | RUN | 0.253450 | 0.900187 | 0.975462 | 0.001808 | 0.002165 | 0.001888 |
| mp_min_element_2.test | RUN | 0.039722 | 0.081433 | 0.141539 | 0.000709 | 0.000898 | 0.001696 |
| mp_min_element_q.test | RUN | 0.246238 | 0.898907 | 0.899663 | 0.001712 | 0.001862 | 0.002076 |
| mp_min_element_q_2.test | RUN | 0.040206 | 0.079546 | 0.145930 | 0.000825 | 0.000826 | 0.001964 |
| mp_max_element.test | RUN | 0.244500 | 0.919166 | 0.908710 | 0.001944 | 0.002142 | 0.001856 |
| mp_max_element_2.test | RUN | 0.038443 | 0.076386 | 0.145126 | 0.000746 | 0.000704 | 0.002012 |
| mp_max_element_q.test | RUN | 0.242809 | 0.929741 | 0.909741 | 0.001832 | 0.002122 | 0.001881 |
| mp_max_element_q_2.test | RUN | 0.038463 | 0.072157 | 0.141776 | 0.000784 | 0.000924 | 0.001980 |
| mp_nth_element.test | RUN | 0.267119 | 1.276850 | 1.084877 | 0.002050 | 0.002056 | 0.002102 |
| mp_nth_element_q.test | RUN | 0.261186 | 1.246045 | 1.156963 | 0.001775 | 0.001810 | 0.002030 |
| mp_back.test | RUN | 0.269430 | 1.047521 | 1.074822 | 0.001774 | 0.001944 | 0.001570 |
| mp_back_2.test | RUN | 0.040154 | 0.077369 | 0.142851 | 0.000823 | 0.000662 | 0.001982 |
| mp_pop_back.test | RUN | 0.691111 | 6.742456 | 2.117154 | 0.001870 | 0.001702 | 0.001626 |
| mp_pop_back_2.test | RUN | 0.038822 | 0.076019 | 0.144689 | 0.000879 | 0.000674 | 0.001710 |
| mp_flatten.test | RUN | 0.304580 | 2.435801 | 1.528451 | 0.002046 | 0.001918 | 0.001772 |
| mp_rotate_left.test | RUN | 0.306730 | 2.554509 | 1.512049 | 0.001849 | 0.001941 | 0.001685 |
| mp_rotate_right.test | RUN | 0.312112 | 2.552236 | 1.519008 | 0.001750 | 0.001927 | 0.001738 |
| mp_power_set.test | RUN | 0.307817 | 2.504657 | 1.500985 | 0.001904 | 0.001937 | 0.001869 |
| mp_partial_sum.test | RUN | 0.392767 | 3.338827 | 1.667725 | 0.001790 | 0.001792 | 0.002085 |
| mp_iterate.test | RUN | 0.272296 | 1.012771 | 1.197298 | 0.001680 | 0.001978 | 0.001976 |
| mp_pairwise_fold.test | RUN | 0.304050 | 2.254882 | 1.511373 | 0.001680 | 0.002002 | 0.002078 |
| mp_pairwise_fold_q.test | RUN | 0.239487 | 0.693501 | 0.884982 | 0.002098 | 0.001907 | 0.002052 |
| mp_sliding_fold.test | RUN | 0.561751 | 4.335157 | 2.746739 | 0.001892 | 0.001782 | 0.001823 |
| mp_sliding_fold_q.test | RUN | 0.569611 | 4.335532 | 2.777268 | 0.001584 | 0.002034 | 0.002032 |
| mp_intersperse.test | RUN | 0.292149 | 1.665797 | 1.326028 | 0.001971 | 0.001973 | 0.001974 |
| mp_split.test | RUN | 0.398391 | 3.167027 | 1.759618 | 0.001944 | 0.002007 | 0.001867 |
| mp_join.test | RUN | 0.313603 | 2.624460 | 1.644797 | 0.001645 | 0.001880 | 0.001910 |
| integral.test | RUN | 0.243833 | 1.194485 | 0.984665 | 0.001866 | 0.002092 | 0.002048 |
| mp_value.test | RUN | 0.015738 | 0.037780 | 0.058528 | 0.000828 | 0.000844 | 0.002066 |
| mp_identity.test | RUN | 0.246332 | 1.097679 | 0.976040 | 0.001821 | 0.001846 | 0.001828 |
| mp_inherit.test | RUN | 0.226167 | 0.796221 | 0.922237 | 0.001489 | 0.001909 | 0.002113 |
| mp_if.test | RUN | 0.241558 | 0.909254 | 0.888295 | 0.001764 | 0.001727 | 0.002118 |
| mp_if_sf.test | RUN | 0.229580 | 0.670215 | 0.872223 | 0.001918 | 0.001908 | 0.002016 |
| mp_eval_if.test | RUN | 0.244081 | 0.975659 | 0.959507 | 0.001822 | 0.001735 | 0.001978 |
| mp_eval_if_sf.test | RUN | 0.224622 | 0.688318 | 0.827589 | 0.001764 | 0.001834 | 0.001924 |
| mp_valid.test | RUN | 0.238783 | 0.696733 | 0.808662 | 0.001910 | 0.001745 | 0.002027 |
| mp_defer.test | RUN | 0.254242 | 1.147820 | 1.007881 | 0.001746 | 0.002077 | 0.001984 |
| mp_quote.test | RUN | 0.240943 | 1.169869 | 1.037109 | 0.001901 | 0.001950 | 0.002094 |
| mp_invoke_q.test | RUN | 0.262004 | 1.529599 | 1.125446 | 0.001864 | 0.001972 | 0.001750 |
| mp_invoke_q_sf.test | RUN | 0.235627 | 0.672795 | 0.861791 | 0.001896 | 0.002029 | 0.002068 |
| mp_quote_trait.test | RUN | 0.247113 | 1.279767 | 0.991615 | 0.001747 | 0.001904 | 0.001922 |
| mp_cond.test | RUN | 0.226185 | 0.797620 | 0.873006 | 0.001916 | 0.001866 | 0.002145 |
| mp_cond_sf.test | RUN | 0.224674 | 0.685601 | 0.850632 | 0.001821 | 0.002096 | 0.001682 |
| mp_not_fn.test | RUN | 0.221462 | 0.690615 | 0.856788 | 0.002020 | 0.001914 | 0.001846 |
| mp_eval_if_not.test | RUN | 0.243050 | 0.946990 | 0.941100 | 0.001936 | 0.001881 | 0.001964 |
| mp_eval_or.test | RUN | 0.229012 | 0.537244 | 0.886165 | 0.001884 | 0.001902 | 0.002080 |
| mp_compose.test | RUN | 0.257451 | 1.580569 | 1.104388 | 0.001802 | 0.001814 | 0.001859 |
| mp_valid_and_true.test | RUN | 0.234126 | 0.825104 | 0.898604 | 0.001800 | 0.002105 | 0.001730 |
| mp_compose_sf.test | COMPILE | 0.059141 | 0.098637 | 0.196838 | — | — | — |
| integer_sequence.test | RUN | 0.271480 | 1.544570 | 1.245764 | 0.001806 | 0.001686 | 0.001752 |
| tuple_for_each.test | RUN | 0.230146 | 0.621091 | 0.961148 | 0.001854 | 0.001758 | 0.001677 |
| tuple_for_each_cx.test | COMPILE | 0.043576 | 0.085290 | 0.142071 | — | — | — |
| tuple_apply.test | RUN | 0.232117 | 0.590826 | 0.936538 | 0.001923 | 0.001856 | 0.001865 |
| tuple_apply_cx.test | COMPILE | 0.065211 | 0.127266 | 0.233167 | — | — | — |
| construct_from_tuple.test | RUN | 0.234155 | 0.643899 | 0.914587 | 0.001706 | 0.002139 | 0.001727 |
| construct_from_tuple_cx.test | COMPILE | 0.067704 | 0.129645 | 0.197623 | — | — | — |
| tuple_transform.test | RUN | 0.376257 | 1.277158 | 1.816793 | 0.001982 | 0.001735 | 0.001788 |
| tuple_transform_2.test | RUN | 0.334794 | 0.957232 | 1.693152 | 0.001800 | 0.001808 | 0.001942 |
| tuple_transform_cx.test | COMPILE | 0.052750 | 0.114564 | 0.181068 | — | — | — |
| mp_set_contains.test | RUN | 0.233160 | 0.844788 | 0.934713 | 0.001678 | 0.001840 | 0.002098 |
| mp_set_push_back.test | RUN | 0.301182 | 2.517844 | 1.468821 | 0.001733 | 0.002006 | 0.001999 |
| mp_set_push_front.test | RUN | 0.390515 | 3.024640 | 1.671332 | 0.001740 | 0.001945 | 0.001898 |
| mp_is_set.test | RUN | 0.239590 | 0.854264 | 0.921571 | 0.001701 | 0.002168 | 0.002183 |
| mp_set_union.test | RUN | 0.294943 | 2.129907 | 1.412171 | 0.001706 | 0.002082 | 0.001990 |
| mp_set_union_sf.test | RUN | 0.228435 | 0.684536 | 0.886845 | 0.001716 | 0.002062 | 0.001942 |
| mp_set_difference.test | RUN | 0.269793 | 1.694576 | 1.227134 | 0.001730 | 0.002008 | 0.001843 |
| mp_set_difference_sf.test | RUN | 0.230524 | 0.685383 | 0.884316 | 0.001865 | 0.001952 | 0.001864 |
| mp_set_intersection.test | RUN | 0.269213 | 1.672531 | 1.192908 | 0.001612 | 0.002014 | 0.001884 |
| mp_set_intersection_sf.test | RUN | 0.232953 | 0.696170 | 0.894578 | 0.001728 | 0.002027 | 0.001789 |
| mp_all.test | RUN | 0.239498 | 0.846773 | 0.936686 | 0.001934 | 0.002221 | 0.001848 |
| mp_all_2.test | RUN | 0.637817 | 1.730472 | 1.982133 | 0.001802 | 0.001895 | 0.002092 |
| mp_and.test | RUN | 0.234063 | 0.842107 | 0.908926 | 0.001633 | 0.001962 | 0.002100 |
| mp_any.test | RUN | 0.231802 | 0.772826 | 0.978435 | 0.001724 | 0.002146 | 0.002091 |
| mp_any_2.test | RUN | 0.610969 | 1.739646 | 1.943003 | 0.001768 | 0.001865 | 0.001788 |
| mp_or.test | RUN | 0.228477 | 0.774028 | 0.864446 | 0.002002 | 0.002088 | 0.001990 |
| mp_same.test | RUN | 0.421470 | 1.355230 | 1.305130 | 0.001747 | 0.001768 | 0.001910 |
| mp_plus.test | RUN | 0.249285 | 0.944565 | 0.990293 | 0.001659 | 0.001850 | 0.001944 |
| mp_less.test | RUN | 0.237344 | 0.835896 | 0.936047 | 0.001701 | 0.001966 | 0.002002 |
| mp_min.test | RUN | 0.230367 | 0.753717 | 0.940307 | 0.001828 | 0.002182 | 0.002044 |
| mp_max.test | RUN | 0.240127 | 0.851758 | 0.881175 | 0.001760 | 0.001764 | 0.001916 |
| mp_similar.test | RUN | 0.237296 | 0.819849 | 0.909930 | 0.001742 | 0.001709 | 0.002112 |
| mp_map_find.test | RUN | 0.275259 | 1.514609 | 1.180806 | 0.001875 | 0.001824 | 0.002016 |
| mp_map_find_2.test | RUN | 0.262625 | 0.602442 | 0.995648 | 0.001776 | 0.002100 | 0.001783 |
| mp_map_find_3.test | RUN | 0.246399 | 0.590052 | 1.035875 | 0.001769 | 0.001916 | 0.001860 |
| mp_map_find_4.test | RUN | 0.249109 | 0.555983 | 0.909632 | 0.001850 | 0.001851 | 0.002095 |
| mp_map_contains.test | RUN | 0.247617 | 0.854745 | 0.938087 | 0.002031 | 0.002122 | 0.001971 |
| mp_map_insert.test | RUN | 0.322603 | 2.813777 | 1.593942 | 0.001794 | 0.002048 | 0.002034 |
| mp_map_replace.test | RUN | 0.424766 | 3.135628 | 1.832738 | 0.001791 | 0.002055 | 0.002022 |
| mp_map_erase.test | RUN | 0.303367 | 2.365879 | 1.566566 | 0.001534 | 0.001965 | 0.002016 |
| mp_map_update.test | RUN | 0.277415 | 1.538218 | 1.198188 | 0.001893 | 0.002024 | 0.001728 |
| mp_map_update_q.test | RUN | 0.273568 | 1.562999 | 1.235083 | 0.001736 | 0.001948 | 0.001773 |
| mp_map_keys.test | RUN | 0.271665 | 1.391979 | 1.189083 | 0.001852 | 0.002112 | 0.001582 |
| mp_is_map.test | RUN | 0.247465 | 0.854210 | 1.000013 | 0.001677 | 0.001703 | 0.001805 |
| mp_bind.test | RUN | 0.302609 | 2.473136 | 1.420665 | 0.001948 | 0.001943 | 0.002027 |
| mp_bind_q.test | RUN | 0.269996 | 1.526349 | 1.172968 | 0.001719 | 0.001792 | 0.001754 |
| mp_bind_front.test | RUN | 0.270183 | 1.706062 | 1.105577 | 0.001982 | 0.001775 | 0.001844 |
| mp_bind_back.test | RUN | 0.259452 | 1.683684 | 1.154743 | 0.001762 | 0.002011 | 0.001664 |
| mp_lambda.test | RUN | 0.577011 | 4.944422 | 2.792250 | 0.001847 | 0.001354 | 0.002007 |
| mpl.test | RUN | 0.521094 | 1.345970 | 2.266223 | 0.001736 | 0.002016 | 0.001897 |
| mpl_list.test | RUN | 0.299215 | 1.069869 | 1.136232 | 0.001705 | 0.001840 | 0.002035 |
| mpl_tuple.test | RUN | 0.307587 | 1.043757 | 1.121651 | 0.001684 | 0.001844 | 0.001683 |
| version.test | RUN | 0.150120 | 0.385721 | 0.586554 | 0.001842 | 0.001976 | 0.001798 |
| mp11_version.test | RUN | 0.193045 | 0.437093 | 0.665948 | 0.001756 | 0.001991 | 0.001763 |
| list_version.test | RUN | 0.161637 | 0.399234 | 0.595384 | 0.001996 | 0.001707 | 0.001630 |
| algorithm_version.test | RUN | 0.180257 | 0.406883 | 0.644744 | 0.001775 | 0.001747 | 0.001727 |
| integral_version.test | RUN | 0.157258 | 0.380665 | 0.586202 | 0.001829 | 0.001950 | 0.001670 |
| utility_version.test | RUN | 0.154179 | 0.383691 | 0.599231 | 0.001809 | 0.001759 | 0.001862 |
| function_version.test | RUN | 0.157234 | 0.380307 | 0.586153 | 0.001691 | 0.001728 | 0.001915 |
| map_version.test | RUN | 0.173423 | 0.416542 | 0.665568 | 0.001687 | 0.001774 | 0.001668 |
| set_version.test | RUN | 0.161719 | 0.393421 | 0.624246 | 0.001796 | 0.001700 | 0.001725 |
| bind_version.test | RUN | 0.180045 | 0.407310 | 0.612888 | 0.001645 | 0.001974 | 0.001874 |
| integer_sequence_version.test | RUN | 0.156296 | 0.377058 | 0.422901 | 0.001684 | 0.001894 | 0.002061 |
| tuple_version.test | RUN | 0.179071 | 0.415350 | 0.517212 | 0.001372 | 0.001980 | 0.001386 |
| mpl_version.test | RUN | 0.115169 | 0.287586 | 0.526993 | 0.001389 | 0.001440 | 0.001313 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 1.002×, 0.997× | 1.003× |
| clang | 1.079× | 1.080×, 1.079× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.001120s | 0.001120s | 0.001123s | byte equality observed |
| bind_version.test | 10 | 0.001114s | 0.001121s | 0.001131s | byte equality observed |
| construct_from_tuple.test | 10 | 0.001141s | 0.001127s | 0.001111s | byte equality observed |
| function_version.test | 10 | 0.001118s | 0.001116s | 0.001103s | byte equality observed |
| integer_sequence.test | 10 | 0.001121s | 0.001121s | 0.001144s | byte equality observed |
| integer_sequence_version.test | 10 | 0.001116s | 0.001117s | 0.001270s | byte equality observed |
| integral.test | 10 | 0.001111s | 0.001131s | 0.001194s | byte equality observed |
| integral_version.test | 10 | 0.001109s | 0.001109s | 0.001221s | byte equality observed |
| list_version.test | 10 | 0.001104s | 0.001123s | 0.001252s | byte equality observed |
| map_version.test | 10 | 0.001091s | 0.001122s | 0.001258s | byte equality observed |
| mp11_version.test | 10 | 0.001130s | 0.001122s | 0.001200s | byte equality observed |
| mp_all.test | 10 | 0.001215s | 0.001137s | 0.001217s | byte equality observed |
| mp_all_2.test | 10 | 0.001187s | 0.001131s | 0.001221s | byte equality observed |
| mp_all_of.test | 10 | 0.001204s | 0.001146s | 0.001264s | byte equality observed |
| mp_all_of_q.test | 10 | 0.001247s | 0.001142s | 0.001217s | byte equality observed |
| mp_and.test | 10 | 0.001206s | 0.001133s | 0.001215s | byte equality observed |
| mp_any.test | 10 | 0.001249s | 0.001129s | 0.001216s | byte equality observed |
| mp_any_2.test | 10 | 0.001225s | 0.001146s | 0.001183s | byte equality observed |
| mp_any_of.test | 10 | 0.001251s | 0.001136s | 0.001197s | byte equality observed |
| mp_any_of_q.test | 10 | 0.001233s | 0.001132s | 0.001246s | byte equality observed |
| mp_append.test | 10 | 0.001254s | 0.001138s | 0.001210s | byte equality observed |
| mp_append_2.test | 10 | 0.001264s | 0.001148s | 0.001196s | byte equality observed |
| mp_append_3.test | 10 | 0.000578s | 0.000549s | 0.001159s | byte equality observed |
| mp_append_sf.test | 10 | 0.001210s | 0.001119s | 0.001163s | byte equality observed |
| mp_apply_q.test | 10 | 0.001222s | 0.001172s | 0.001190s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.001211s | 0.001189s | 0.001169s | byte equality observed |
| mp_assign.test | 10 | 0.001237s | 0.001226s | 0.001202s | byte equality observed |
| mp_assign_2.test | 10 | 0.000561s | 0.000591s | 0.001147s | byte equality observed |
| mp_at.test | 10 | 0.001247s | 0.001251s | 0.001169s | byte equality observed |
| mp_at_2.test | 10 | 0.000573s | 0.000594s | 0.001196s | byte equality observed |
| mp_at_sf.test | 10 | 0.001207s | 0.001182s | 0.001181s | byte equality observed |
| mp_back.test | 10 | 0.001188s | 0.001196s | 0.001231s | byte equality observed |
| mp_back_2.test | 10 | 0.000572s | 0.000563s | 0.001208s | byte equality observed |
| mp_bind.test | 10 | 0.001228s | 0.001231s | 0.001189s | byte equality observed |
| mp_bind_back.test | 10 | 0.001211s | 0.001230s | 0.001232s | byte equality observed |
| mp_bind_front.test | 10 | 0.001207s | 0.001237s | 0.001240s | byte equality observed |
| mp_bind_q.test | 10 | 0.001206s | 0.001248s | 0.001245s | byte equality observed |
| mp_clear.test | 10 | 0.001268s | 0.001219s | 0.001216s | byte equality observed |
| mp_clear_2.test | 10 | 0.000574s | 0.000585s | 0.001163s | byte equality observed |
| mp_compose.test | 10 | 0.001285s | 0.001212s | 0.001192s | byte equality observed |
| mp_cond.test | 10 | 0.001205s | 0.001168s | 0.001215s | byte equality observed |
| mp_cond_sf.test | 10 | 0.001245s | 0.001193s | 0.001231s | byte equality observed |
| mp_contains.test | 10 | 0.001215s | 0.001183s | 0.001253s | byte equality observed |
| mp_copy_if.test | 10 | 0.001204s | 0.001215s | 0.001231s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.001220s | 0.001245s | 0.001215s | byte equality observed |
| mp_count.test | 10 | 0.001208s | 0.001271s | 0.001246s | byte equality observed |
| mp_count_if.test | 10 | 0.001216s | 0.001204s | 0.001225s | byte equality observed |
| mp_count_if_q.test | 10 | 0.001238s | 0.001248s | 0.001240s | byte equality observed |
| mp_defer.test | 10 | 0.001227s | 0.001234s | 0.001255s | byte equality observed |
| mp_drop.test | 10 | 0.001241s | 0.001244s | 0.001197s | byte equality observed |
| mp_drop_2.test | 10 | 0.000565s | 0.000587s | 0.001165s | byte equality observed |
| mp_empty.test | 10 | 0.001221s | 0.001206s | 0.001167s | byte equality observed |
| mp_empty_2.test | 10 | 0.000573s | 0.000593s | 0.001168s | byte equality observed |
| mp_erase.test | 10 | 0.001254s | 0.001237s | 0.001177s | byte equality observed |
| mp_erase_2.test | 10 | 0.000568s | 0.000571s | 0.001164s | byte equality observed |
| mp_eval_if.test | 10 | 0.001230s | 0.001198s | 0.001194s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.001198s | 0.001192s | 0.001215s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.001213s | 0.001196s | 0.001212s | byte equality observed |
| mp_eval_or.test | 10 | 0.001237s | 0.001230s | 0.001191s | byte equality observed |
| mp_fill.test | 10 | 0.001244s | 0.001222s | 0.001176s | byte equality observed |
| mp_fill_2.test | 10 | 0.000575s | 0.000560s | 0.001171s | byte equality observed |
| mp_filter.test | 10 | 0.001221s | 0.001284s | 0.001201s | byte equality observed |
| mp_find.test | 10 | 0.001191s | 0.001226s | 0.001191s | byte equality observed |
| mp_find_if.test | 10 | 0.001218s | 0.001239s | 0.001206s | byte equality observed |
| mp_find_if_q.test | 10 | 0.001240s | 0.001241s | 0.001205s | byte equality observed |
| mp_flatten.test | 10 | 0.001230s | 0.001269s | 0.001226s | byte equality observed |
| mp_fold.test | 10 | 0.001280s | 0.001272s | 0.001249s | byte equality observed |
| mp_fold_q.test | 10 | 0.001209s | 0.001226s | 0.001251s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.001192s | 0.001245s | 0.001211s | byte equality observed |
| mp_for_each.test | 10 | 0.001195s | 0.001218s | 0.001235s | byte equality observed |
| mp_from_sequence.test | 10 | 0.001268s | 0.001212s | 0.001240s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.001208s | 0.001231s | 0.001192s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.001224s | 0.001254s | 0.001193s | byte equality observed |
| mp_front.test | 10 | 0.001245s | 0.001224s | 0.001159s | byte equality observed |
| mp_front_2.test | 10 | 0.000576s | 0.000588s | 0.001184s | byte equality observed |
| mp_identity.test | 10 | 0.001207s | 0.001223s | 0.001187s | byte equality observed |
| mp_if.test | 10 | 0.001179s | 0.001244s | 0.001251s | byte equality observed |
| mp_if_sf.test | 10 | 0.001235s | 0.001241s | 0.001225s | byte equality observed |
| mp_inherit.test | 10 | 0.001227s | 0.001262s | 0.001210s | byte equality observed |
| mp_insert.test | 10 | 0.001243s | 0.001241s | 0.001180s | byte equality observed |
| mp_insert_2.test | 10 | 0.000571s | 0.000588s | 0.001192s | byte equality observed |
| mp_intersperse.test | 10 | 0.001193s | 0.001188s | 0.001187s | byte equality observed |
| mp_invoke_q.test | 10 | 0.001185s | 0.001202s | 0.001224s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.001231s | 0.001204s | 0.001201s | byte equality observed |
| mp_iota.test | 10 | 0.001236s | 0.001207s | 0.001172s | byte equality observed |
| mp_iota_2.test | 10 | 0.001235s | 0.001214s | 0.001228s | byte equality observed |
| mp_is_list.test | 10 | 0.001230s | 0.001225s | 0.001244s | byte equality observed |
| mp_is_map.test | 10 | 0.001208s | 0.001209s | 0.001234s | byte equality observed |
| mp_is_set.test | 10 | 0.001225s | 0.001168s | 0.001188s | byte equality observed |
| mp_is_value_list.test | 10 | 0.001232s | 0.001175s | 0.001235s | byte equality observed |
| mp_iterate.test | 10 | 0.001222s | 0.001186s | 0.001193s | byte equality observed |
| mp_join.test | 10 | 0.001259s | 0.001236s | 0.001217s | byte equality observed |
| mp_lambda.test | 10 | 0.001204s | 0.001214s | 0.001196s | byte equality observed |
| mp_less.test | 10 | 0.001193s | 0.001205s | 0.001213s | byte equality observed |
| mp_list_c.test | 10 | 0.001200s | 0.001218s | 0.001228s | byte equality observed |
| mp_list_v.test | 10 | 0.000586s | 0.000577s | 0.001249s | byte equality observed |
| mp_map_contains.test | 10 | 0.001207s | 0.001210s | 0.001198s | byte equality observed |
| mp_map_erase.test | 10 | 0.001239s | 0.001229s | 0.001211s | byte equality observed |
| mp_map_find.test | 10 | 0.001228s | 0.001251s | 0.001194s | byte equality observed |
| mp_map_find_2.test | 10 | 0.001205s | 0.001249s | 0.001223s | byte equality observed |
| mp_map_find_3.test | 10 | 0.001243s | 0.001247s | 0.001234s | byte equality observed |
| mp_map_find_4.test | 10 | 0.001196s | 0.001210s | 0.001200s | byte equality observed |
| mp_map_insert.test | 10 | 0.001230s | 0.001238s | 0.001234s | byte equality observed |
| mp_map_keys.test | 10 | 0.001229s | 0.001272s | 0.001268s | byte equality observed |
| mp_map_replace.test | 10 | 0.001248s | 0.001243s | 0.001203s | byte equality observed |
| mp_map_update.test | 10 | 0.001238s | 0.001210s | 0.001217s | byte equality observed |
| mp_map_update_q.test | 10 | 0.001196s | 0.001219s | 0.001224s | byte equality observed |
| mp_max.test | 10 | 0.001211s | 0.001192s | 0.001219s | byte equality observed |
| mp_max_element.test | 10 | 0.001226s | 0.001257s | 0.001220s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000567s | 0.000584s | 0.001145s | byte equality observed |
| mp_max_element_q.test | 10 | 0.001244s | 0.001234s | 0.001195s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000561s | 0.000585s | 0.001205s | byte equality observed |
| mp_min.test | 10 | 0.001236s | 0.001216s | 0.001188s | byte equality observed |
| mp_min_element.test | 10 | 0.001221s | 0.001249s | 0.001198s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000569s | 0.000578s | 0.001164s | byte equality observed |
| mp_min_element_q.test | 10 | 0.001216s | 0.001257s | 0.001183s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000583s | 0.000567s | 0.001179s | byte equality observed |
| mp_none_of.test | 10 | 0.001229s | 0.001236s | 0.001183s | byte equality observed |
| mp_none_of_q.test | 10 | 0.001191s | 0.001187s | 0.001286s | byte equality observed |
| mp_not_fn.test | 10 | 0.001193s | 0.001186s | 0.001211s | byte equality observed |
| mp_nth_element.test | 10 | 0.001224s | 0.001234s | 0.001223s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.001242s | 0.001217s | 0.001204s | byte equality observed |
| mp_or.test | 10 | 0.001197s | 0.001203s | 0.001247s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.001199s | 0.001242s | 0.001300s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.001244s | 0.001245s | 0.001211s | byte equality observed |
| mp_partial_sum.test | 10 | 0.001219s | 0.001240s | 0.001218s | byte equality observed |
| mp_partition.test | 10 | 0.001245s | 0.001208s | 0.001220s | byte equality observed |
| mp_partition_q.test | 10 | 0.001215s | 0.001249s | 0.001228s | byte equality observed |
| mp_plus.test | 10 | 0.001276s | 0.001176s | 0.001254s | byte equality observed |
| mp_pop_back.test | 10 | 0.001223s | 0.001255s | 0.001214s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000577s | 0.000575s | 0.001169s | byte equality observed |
| mp_pop_front.test | 10 | 0.001212s | 0.001249s | 0.001177s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000592s | 0.000578s | 0.001205s | byte equality observed |
| mp_power_set.test | 10 | 0.001234s | 0.001212s | 0.001187s | byte equality observed |
| mp_product.test | 10 | 0.001206s | 0.001252s | 0.001262s | byte equality observed |
| mp_push_back.test | 10 | 0.001221s | 0.001223s | 0.001190s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000573s | 0.000578s | 0.001166s | byte equality observed |
| mp_push_front.test | 10 | 0.001225s | 0.001216s | 0.001182s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000574s | 0.000580s | 0.001141s | byte equality observed |
| mp_quote.test | 10 | 0.001227s | 0.001212s | 0.001172s | byte equality observed |
| mp_quote_trait.test | 10 | 0.001220s | 0.001224s | 0.001201s | byte equality observed |
| mp_remove.test | 10 | 0.001211s | 0.001226s | 0.001215s | byte equality observed |
| mp_remove_if.test | 10 | 0.001229s | 0.001267s | 0.001246s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.001231s | 0.001224s | 0.001193s | byte equality observed |
| mp_rename.test | 10 | 0.001223s | 0.001229s | 0.001181s | byte equality observed |
| mp_rename_2.test | 10 | 0.000588s | 0.000602s | 0.001144s | byte equality observed |
| mp_rename_v.test | 10 | 0.000579s | 0.000598s | 0.001234s | byte equality observed |
| mp_repeat.test | 10 | 0.001251s | 0.001245s | 0.001165s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000568s | 0.000578s | 0.001233s | byte equality observed |
| mp_repeat_3.test | 10 | 0.001206s | 0.001193s | 0.001207s | byte equality observed |
| mp_replace.test | 10 | 0.001278s | 0.001242s | 0.001237s | byte equality observed |
| mp_replace_at.test | 10 | 0.001241s | 0.001290s | 0.001243s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.001227s | 0.001232s | 0.001257s | byte equality observed |
| mp_replace_front.test | 10 | 0.001218s | 0.001248s | 0.001190s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000570s | 0.000578s | 0.001177s | byte equality observed |
| mp_replace_if.test | 10 | 0.001203s | 0.001196s | 0.001205s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.001267s | 0.001165s | 0.001211s | byte equality observed |
| mp_replace_second.test | 10 | 0.001229s | 0.001253s | 0.001186s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000583s | 0.000568s | 0.001231s | byte equality observed |
| mp_replace_third.test | 10 | 0.001241s | 0.001244s | 0.001184s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000579s | 0.000577s | 0.001189s | byte equality observed |
| mp_reverse.test | 10 | 0.001214s | 0.001230s | 0.001212s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.001205s | 0.001217s | 0.001229s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.001204s | 0.001226s | 0.001226s | byte equality observed |
| mp_rotate_left.test | 10 | 0.001243s | 0.001234s | 0.001238s | byte equality observed |
| mp_rotate_right.test | 10 | 0.001254s | 0.001275s | 0.001251s | byte equality observed |
| mp_same.test | 10 | 0.001249s | 0.001201s | 0.001218s | byte equality observed |
| mp_second.test | 10 | 0.001249s | 0.001217s | 0.001211s | byte equality observed |
| mp_second_2.test | 10 | 0.000571s | 0.000573s | 0.001164s | byte equality observed |
| mp_set_contains.test | 10 | 0.001183s | 0.001225s | 0.001290s | byte equality observed |
| mp_set_difference.test | 10 | 0.001216s | 0.001269s | 0.001214s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.001253s | 0.001260s | 0.001185s | byte equality observed |
| mp_set_intersection.test | 10 | 0.001192s | 0.001254s | 0.001238s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.001190s | 0.001231s | 0.001196s | byte equality observed |
| mp_set_push_back.test | 10 | 0.001198s | 0.001244s | 0.001172s | byte equality observed |
| mp_set_push_front.test | 10 | 0.001214s | 0.001255s | 0.001218s | byte equality observed |
| mp_set_union.test | 10 | 0.001250s | 0.001232s | 0.001247s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.001243s | 0.001267s | 0.001244s | byte equality observed |
| mp_similar.test | 10 | 0.001232s | 0.001232s | 0.001250s | byte equality observed |
| mp_size.test | 10 | 0.001270s | 0.001250s | 0.001196s | byte equality observed |
| mp_size_2.test | 10 | 0.000577s | 0.000556s | 0.001208s | byte equality observed |
| mp_slice.test | 10 | 0.001237s | 0.001247s | 0.001187s | byte equality observed |
| mp_slice_2.test | 10 | 0.000584s | 0.000575s | 0.001174s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.001229s | 0.001230s | 0.001201s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.001252s | 0.001222s | 0.001238s | byte equality observed |
| mp_sort.test | 10 | 0.001231s | 0.001214s | 0.001216s | byte equality observed |
| mp_sort_q.test | 10 | 0.001195s | 0.001281s | 0.001201s | byte equality observed |
| mp_split.test | 10 | 0.001238s | 0.001265s | 0.001202s | byte equality observed |
| mp_starts_with.test | 10 | 0.001278s | 0.001200s | 0.001266s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.001219s | 0.001187s | 0.001235s | byte equality observed |
| mp_take.test | 10 | 0.001260s | 0.001227s | 0.001240s | byte equality observed |
| mp_take_2.test | 10 | 0.000581s | 0.000571s | 0.001189s | byte equality observed |
| mp_third.test | 10 | 0.001236s | 0.001243s | 0.001181s | byte equality observed |
| mp_third_2.test | 10 | 0.000579s | 0.000584s | 0.001255s | byte equality observed |
| mp_transform.test | 10 | 0.001238s | 0.001244s | 0.001171s | byte equality observed |
| mp_transform_2.test | 10 | 0.001168s | 0.001148s | 0.001199s | byte equality observed |
| mp_transform_front.test | 10 | 0.001208s | 0.001231s | 0.001163s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000586s | 0.000584s | 0.001186s | byte equality observed |
| mp_transform_if.test | 10 | 0.001208s | 0.001260s | 0.001199s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.001243s | 0.001266s | 0.001230s | byte equality observed |
| mp_transform_q.test | 10 | 0.001240s | 0.001240s | 0.001248s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.001261s | 0.001208s | 0.001239s | byte equality observed |
| mp_transform_second.test | 10 | 0.001223s | 0.001218s | 0.001239s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000581s | 0.000576s | 0.001173s | byte equality observed |
| mp_transform_sf.test | 10 | 0.001205s | 0.001221s | 0.001200s | byte equality observed |
| mp_transform_third.test | 10 | 0.001229s | 0.001224s | 0.001179s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000582s | 0.000571s | 0.001212s | byte equality observed |
| mp_unique.test | 10 | 0.001224s | 0.001216s | 0.001179s | byte equality observed |
| mp_unique_if.test | 10 | 0.001263s | 0.001256s | 0.001160s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.001252s | 0.001201s | 0.001185s | byte equality observed |
| mp_valid.test | 10 | 0.001211s | 0.001225s | 0.001215s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.001250s | 0.001228s | 0.001222s | byte equality observed |
| mp_value.test | 10 | 0.000571s | 0.000583s | 0.001170s | byte equality observed |
| mp_with_index.test | 10 | 0.001644s | 0.001576s | 0.001504s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000567s | 0.000556s | 0.001178s | byte equality observed |
| mpl.test | 10 | 0.001203s | 0.001217s | 0.001193s | byte equality observed |
| mpl_list.test | 10 | 0.001238s | 0.001226s | 0.001200s | byte equality observed |
| mpl_tuple.test | 10 | 0.001200s | 0.001246s | 0.001244s | byte equality observed |
| mpl_version.test | 10 | 0.001204s | 0.001232s | 0.001233s | byte equality observed |
| set_version.test | 10 | 0.001230s | 0.001185s | 0.001214s | byte equality observed |
| tuple_apply.test | 10 | 0.001257s | 0.001218s | 0.001244s | byte equality observed |
| tuple_for_each.test | 10 | 0.001206s | 0.001207s | 0.001198s | byte equality observed |
| tuple_transform.test | 10 | 0.001211s | 0.001180s | 0.001238s | byte equality observed |
| tuple_transform_2.test | 10 | 0.001233s | 0.001212s | 0.001237s | byte equality observed |
| tuple_version.test | 10 | 0.001234s | 0.001208s | 0.001240s | byte equality observed |
| utility_version.test | 10 | 0.001227s | 0.001259s | 0.001193s | byte equality observed |
| version.test | 10 | 0.001237s | 0.001209s | 0.001235s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
