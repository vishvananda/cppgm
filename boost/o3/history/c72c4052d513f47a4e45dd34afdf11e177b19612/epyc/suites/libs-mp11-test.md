# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.050541 | 0.097879 | 0.189904 | — | — | — |
| complex_h.test | COMPILE | 0.210272 | 0.421172 | 0.770258 | — | — | — |
| mp_size.test | RUN | 0.235903 | 1.332615 | 0.848601 | 0.001814 | 0.001816 | 0.002076 |
| mp_size_2.test | RUN | 0.021118 | 0.046153 | 0.075689 | 0.000786 | 0.000949 | 0.002092 |
| mp_empty.test | RUN | 0.228928 | 0.816557 | 0.864311 | 0.001845 | 0.002076 | 0.001728 |
| mp_empty_2.test | RUN | 0.021312 | 0.051545 | 0.082043 | 0.000755 | 0.000893 | 0.002022 |
| mp_assign.test | RUN | 0.258867 | 1.705855 | 1.128932 | 0.001651 | 0.001926 | 0.001726 |
| mp_assign_2.test | RUN | 0.022856 | 0.051697 | 0.082891 | 0.000800 | 0.000838 | 0.001588 |
| mp_clear.test | RUN | 0.226988 | 0.737271 | 0.897887 | 0.002036 | 0.001694 | 0.002036 |
| mp_clear_2.test | RUN | 0.019996 | 0.050207 | 0.067909 | 0.000759 | 0.000826 | 0.002105 |
| mp_front.test | RUN | 0.238431 | 1.159454 | 0.958650 | 0.001942 | 0.002080 | 0.002017 |
| mp_front_2.test | RUN | 0.020165 | 0.046355 | 0.082837 | 0.000751 | 0.000869 | 0.002098 |
| mp_pop_front.test | RUN | 0.235410 | 1.234462 | 0.981922 | 0.001771 | 0.001895 | 0.001902 |
| mp_pop_front_2.test | RUN | 0.022063 | 0.046065 | 0.072447 | 0.000613 | 0.000870 | 0.001854 |
| mp_second.test | RUN | 0.240313 | 0.807289 | 0.870608 | 0.001678 | 0.001938 | 0.002063 |
| mp_second_2.test | RUN | 0.022122 | 0.049190 | 0.083214 | 0.000858 | 0.000904 | 0.001980 |
| mp_third.test | RUN | 0.229832 | 0.720716 | 0.867999 | 0.001542 | 0.001920 | 0.002098 |
| mp_third_2.test | RUN | 0.021904 | 0.050883 | 0.082544 | 0.000697 | 0.000705 | 0.001704 |
| mp_push_front.test | RUN | 0.295168 | 2.561347 | 1.557821 | 0.001624 | 0.001952 | 0.001725 |
| mp_push_front_2.test | RUN | 0.020594 | 0.049048 | 0.070994 | 0.000757 | 0.000768 | 0.002062 |
| mp_push_back.test | RUN | 0.300909 | 2.567644 | 1.525914 | 0.001767 | 0.001619 | 0.002150 |
| mp_push_back_2.test | RUN | 0.021831 | 0.045696 | 0.073232 | 0.000675 | 0.000767 | 0.001972 |
| mp_rename.test | RUN | 0.279914 | 2.364233 | 1.305594 | 0.001837 | 0.001909 | 0.001742 |
| mp_rename_2.test | RUN | 0.021959 | 0.050048 | 0.081964 | 0.000751 | 0.000906 | 0.002078 |
| mp_append.test | RUN | 0.295877 | 2.692490 | 1.436975 | 0.001958 | 0.002038 | 0.001866 |
| mp_append_2.test | RUN | 0.607329 | 5.965374 | 1.772077 | 0.001737 | 0.001986 | 0.001784 |
| mp_append_3.test | RUN | 0.022040 | 0.046513 | 0.082752 | 0.000817 | 0.000798 | 0.002088 |
| mp_append_sf.test | RUN | 0.222777 | 0.682641 | 0.801798 | 0.001819 | 0.001894 | 0.001678 |
| mp_replace_front.test | RUN | 0.276839 | 1.941561 | 1.191011 | 0.001870 | 0.001776 | 0.001660 |
| mp_replace_front_2.test | RUN | 0.021744 | 0.051000 | 0.081491 | 0.000796 | 0.000737 | 0.001990 |
| mp_replace_second.test | RUN | 0.258446 | 1.242603 | 1.137766 | 0.001767 | 0.001649 | 0.001897 |
| mp_replace_second_2.test | RUN | 0.020938 | 0.049923 | 0.077043 | 0.000720 | 0.000869 | 0.001923 |
| mp_replace_third.test | RUN | 0.256446 | 1.031219 | 1.030278 | 0.001900 | 0.001746 | 0.002109 |
| mp_replace_third_2.test | RUN | 0.021473 | 0.047701 | 0.072663 | 0.001049 | 0.000835 | 0.002126 |
| mp_apply_q.test | RUN | 0.274921 | 2.363610 | 1.307945 | 0.001772 | 0.001814 | 0.001690 |
| mp_apply_q_sf.test | RUN | 0.221390 | 0.698861 | 0.882086 | 0.001889 | 0.001946 | 0.001785 |
| mp_is_list.test | RUN | 0.224625 | 0.817661 | 0.855007 | 0.001707 | 0.001926 | 0.001636 |
| mp_list_c.test | RUN | 0.232706 | 1.019846 | 0.971058 | 0.001910 | 0.002044 | 0.001682 |
| mp_transform_front.test | RUN | 0.263458 | 1.947038 | 1.170785 | 0.002022 | 0.001688 | 0.002057 |
| mp_transform_front_2.test | RUN | 0.022658 | 0.049691 | 0.082224 | 0.000811 | 0.000861 | 0.001434 |
| mp_transform_second.test | RUN | 0.246238 | 1.652680 | 1.089271 | 0.001706 | 0.002034 | 0.001470 |
| mp_transform_second_2.test | RUN | 0.022113 | 0.050124 | 0.076865 | 0.000752 | 0.000877 | 0.001455 |
| mp_transform_third.test | RUN | 0.241734 | 1.284226 | 0.899911 | 0.001737 | 0.001730 | 0.002116 |
| mp_transform_third_2.test | RUN | 0.021198 | 0.049490 | 0.072137 | 0.000676 | 0.000869 | 0.002154 |
| mp_list_v.test | RUN | 0.020763 | 0.048628 | 0.082575 | 0.000860 | 0.000662 | 0.001950 |
| mp_rename_v.test | RUN | 0.021441 | 0.048667 | 0.077606 | 0.000713 | 0.000933 | 0.001199 |
| mp_is_value_list.test | RUN | 0.219342 | 0.523596 | 0.805709 | 0.001961 | 0.001752 | 0.001912 |
| mp_transform.test | RUN | 0.504924 | 4.041277 | 2.310447 | 0.001871 | 0.002002 | 0.001786 |
| mp_transform_2.test | RUN | 0.212990 | 0.470103 | 0.795576 | 0.001924 | 0.001972 | 0.001948 |
| mp_transform_q.test | RUN | 0.484869 | 3.774869 | 2.307770 | 0.001829 | 0.002034 | 0.002097 |
| mp_transform_q_2.test | RUN | 0.534545 | 1.269340 | 2.998627 | 0.001991 | 0.001889 | 0.001693 |
| mp_transform_sf.test | RUN | 0.230792 | 0.724928 | 0.891539 | 0.001908 | 0.002063 | 0.001948 |
| mp_transform_if.test | RUN | 0.279038 | 1.900357 | 1.253651 | 0.001636 | 0.001643 | 0.002051 |
| mp_transform_if_q.test | RUN | 0.288384 | 1.906125 | 1.315261 | 0.001805 | 0.001910 | 0.001695 |
| mp_filter.test | RUN | 0.253875 | 1.150683 | 1.043559 | 0.001920 | 0.002130 | 0.001936 |
| mp_fill.test | RUN | 0.247030 | 0.885360 | 0.929387 | 0.001654 | 0.001967 | 0.002082 |
| mp_fill_2.test | RUN | 0.038707 | 0.080034 | 0.129995 | 0.000762 | 0.000833 | 0.001999 |
| mp_count.test | RUN | 0.445949 | 2.039853 | 1.420864 | 0.001930 | 0.001929 | 0.001751 |
| mp_count_if.test | RUN | 0.446044 | 2.103626 | 1.605734 | 0.001934 | 0.002000 | 0.001738 |
| mp_count_if_q.test | RUN | 0.252164 | 1.403109 | 0.980142 | 0.001728 | 0.002030 | 0.002028 |
| mp_contains.test | RUN | 0.235624 | 0.861999 | 0.916848 | 0.001747 | 0.001962 | 0.002016 |
| mp_starts_with.test | RUN | 0.244309 | 0.854113 | 0.962142 | 0.001878 | 0.002118 | 0.001528 |
| mp_starts_with_sf.test | RUN | 0.230633 | 0.713866 | 0.909758 | 0.001658 | 0.002108 | 0.001822 |
| mp_repeat.test | RUN | 0.340203 | 3.407405 | 1.615344 | 0.001848 | 0.002126 | 0.001816 |
| mp_repeat_2.test | RUN | 0.037555 | 0.080946 | 0.147191 | 0.000819 | 0.000880 | 0.001994 |
| mp_repeat_3.test | RUN | 0.284415 | 0.457066 | 0.891614 | 0.001668 | 0.001892 | 0.001716 |
| mp_product.test | RUN | 0.278366 | 2.089583 | 1.219271 | 0.001881 | 0.002154 | 0.001768 |
| mp_drop.test | RUN | 0.302971 | 2.560043 | 1.377243 | 0.001751 | 0.001915 | 0.002118 |
| mp_drop_2.test | RUN | 0.036782 | 0.077431 | 0.126966 | 0.000791 | 0.000847 | 0.002062 |
| mp_iota.test | RUN | 0.284485 | 2.162722 | 1.238750 | 0.001722 | 0.002096 | 0.001982 |
| mp_iota_2.test | RUN | 0.302892 | 2.634886 | 1.394071 | 0.001670 | 0.002046 | 0.002086 |
| mp_at.test | RUN | 0.250490 | 1.149053 | 0.987787 | 0.001617 | 0.001930 | 0.002120 |
| mp_at_2.test | RUN | 0.037909 | 0.076956 | 0.145010 | 0.000859 | 0.000837 | 0.001982 |
| mp_at_sf.test | RUN | 0.233790 | 0.740921 | 0.851975 | 0.002032 | 0.001696 | 0.001874 |
| mp_take.test | RUN | 0.383704 | 3.358583 | 1.581346 | 0.001683 | 0.001913 | 0.002095 |
| mp_take_2.test | RUN | 0.037735 | 0.076460 | 0.127363 | 0.000888 | 0.000822 | 0.002012 |
| mp_slice.test | RUN | 0.451903 | 3.400062 | 2.056283 | 0.002026 | 0.002153 | 0.001550 |
| mp_slice_2.test | RUN | 0.039014 | 0.080101 | 0.146856 | 0.000845 | 0.000931 | 0.001799 |
| mp_replace.test | RUN | 0.284184 | 1.764361 | 1.372868 | 0.001934 | 0.002030 | 0.001928 |
| mp_replace_if.test | RUN | 0.283230 | 1.550944 | 1.242028 | 0.001936 | 0.002014 | 0.001771 |
| mp_replace_if_q.test | RUN | 0.280539 | 1.560619 | 1.294844 | 0.001738 | 0.002021 | 0.001930 |
| mp_copy_if.test | RUN | 0.280756 | 2.179636 | 1.179658 | 0.001856 | 0.002044 | 0.001990 |
| mp_copy_if_q.test | RUN | 0.276423 | 2.204047 | 1.240179 | 0.001922 | 0.001841 | 0.001874 |
| mp_remove.test | RUN | 0.278800 | 1.438583 | 1.262511 | 0.001891 | 0.001965 | 0.001925 |
| mp_remove_if.test | RUN | 0.297189 | 2.324260 | 1.270660 | 0.001873 | 0.002152 | 0.001926 |
| mp_remove_if_q.test | RUN | 0.296856 | 2.257507 | 1.251496 | 0.001966 | 0.001946 | 0.001996 |
| mp_partition.test | RUN | 0.295372 | 2.165916 | 1.365521 | 0.002070 | 0.001614 | 0.001771 |
| mp_partition_q.test | RUN | 0.289272 | 2.178976 | 1.379894 | 0.002015 | 0.002092 | 0.002048 |
| mp_sort.test | RUN | 0.271329 | 1.556758 | 1.203634 | 0.001755 | 0.002156 | 0.002022 |
| mp_sort_q.test | RUN | 0.270680 | 1.508442 | 1.203005 | 0.002100 | 0.001792 | 0.001834 |
| mp_find.test | RUN | 0.264163 | 1.624237 | 1.054362 | 0.001900 | 0.001858 | 0.001709 |
| mp_find_if.test | RUN | 0.259707 | 1.519279 | 1.031025 | 0.001865 | 0.002042 | 0.002062 |
| mp_find_if_q.test | RUN | 0.283037 | 1.756971 | 1.206646 | 0.001955 | 0.002034 | 0.001835 |
| mp_reverse.test | RUN | 0.507071 | 4.436211 | 2.247520 | 0.001994 | 0.001825 | 0.001861 |
| mp_fold.test | RUN | 0.918970 | 3.497224 | 5.524972 | 0.001853 | 0.002124 | 0.002104 |
| mp_fold_q.test | RUN | 0.272762 | 1.582305 | 1.178918 | 0.001479 | 0.002016 | 0.001940 |
| mp_fold_q_sf.test | RUN | 0.237828 | 0.743738 | 0.902534 | 0.001809 | 0.002138 | 0.001953 |
| mp_reverse_fold.test | RUN | 0.454187 | 3.337968 | 1.650945 | 0.002034 | 0.001786 | 0.001708 |
| mp_reverse_fold_q.test | RUN | 0.270605 | 1.851464 | 1.192657 | 0.001774 | 0.001914 | 0.001922 |
| mp_unique.test | RUN | 0.276946 | 1.657721 | 1.185908 | 0.001554 | 0.001923 | 0.002022 |
| mp_unique_if.test | RUN | 0.480169 | 3.489775 | 1.837158 | 0.001838 | 0.001920 | 0.001809 |
| mp_unique_if_q.test | RUN | 0.421492 | 3.492732 | 1.556544 | 0.001810 | 0.001916 | 0.001322 |
| mp_all_of.test | RUN | 0.632465 | 1.879299 | 1.990284 | 0.002392 | 0.001940 | 0.002067 |
| mp_all_of_q.test | RUN | 0.233758 | 0.825280 | 0.895603 | 0.001835 | 0.001873 | 0.001790 |
| mp_any_of.test | RUN | 0.633660 | 1.930395 | 2.000394 | 0.002014 | 0.001921 | 0.002014 |
| mp_any_of_q.test | RUN | 0.252872 | 0.806819 | 0.935004 | 0.001952 | 0.002068 | 0.002036 |
| mp_none_of.test | RUN | 0.646815 | 1.941384 | 1.989429 | 0.001851 | 0.001910 | 0.001809 |
| mp_none_of_q.test | RUN | 0.244228 | 0.817405 | 0.828071 | 0.002040 | 0.002017 | 0.001593 |
| mp_replace_at.test | RUN | 0.297781 | 1.703731 | 1.242628 | 0.001922 | 0.001690 | 0.001870 |
| mp_replace_at_c.test | RUN | 0.283233 | 1.712201 | 1.297924 | 0.001680 | 0.001726 | 0.002056 |
| mp_for_each.test | RUN | 0.285478 | 1.209700 | 1.559529 | 0.001719 | 0.002064 | 0.001977 |
| mp_insert.test | RUN | 0.421574 | 3.318390 | 1.787116 | 0.001856 | 0.001945 | 0.002012 |
| mp_insert_2.test | RUN | 0.038112 | 0.076776 | 0.145060 | 0.000672 | 0.000833 | 0.002030 |
| mp_erase.test | RUN | 0.460557 | 3.596052 | 2.156069 | 0.002048 | 0.002024 | 0.002122 |
| mp_erase_2.test | RUN | 0.039808 | 0.083431 | 0.144065 | 0.000754 | 0.000859 | 0.001728 |
| mp_with_index.test | RUN | 0.656209 | 7.363004 | 4.804646 | 0.002624 | 0.002372 | 0.002219 |
| mp_with_index_cx.test | RUN | 0.004262 | 0.021972 | 0.031013 | 0.000844 | 0.000935 | 0.001936 |
| mp_from_sequence.test | RUN | 0.284589 | 1.932742 | 1.250096 | 0.001874 | 0.001986 | 0.001964 |
| mp_from_sequence_2.test | RUN | 0.298253 | 2.275048 | 1.387416 | 0.001861 | 0.001830 | 0.002084 |
| mp_from_sequence_3.test | RUN | 0.249576 | 1.032901 | 1.009974 | 0.001786 | 0.002244 | 0.001822 |
| mp_min_element.test | RUN | 0.245565 | 0.920766 | 0.903311 | 0.001859 | 0.002134 | 0.001873 |
| mp_min_element_2.test | RUN | 0.038130 | 0.080656 | 0.142737 | 0.000689 | 0.000844 | 0.001900 |
| mp_min_element_q.test | RUN | 0.252106 | 0.902834 | 0.949003 | 0.001961 | 0.002069 | 0.002068 |
| mp_min_element_q_2.test | RUN | 0.039742 | 0.082092 | 0.134941 | 0.000796 | 0.000965 | 0.001918 |
| mp_max_element.test | RUN | 0.248688 | 0.939600 | 0.966644 | 0.001940 | 0.001953 | 0.001692 |
| mp_max_element_2.test | RUN | 0.038179 | 0.079423 | 0.126461 | 0.000719 | 0.000821 | 0.001796 |
| mp_max_element_q.test | RUN | 0.245915 | 0.944770 | 0.912874 | 0.001867 | 0.002050 | 0.001763 |
| mp_max_element_q_2.test | RUN | 0.035081 | 0.075831 | 0.115863 | 0.000787 | 0.000944 | 0.002018 |
| mp_nth_element.test | RUN | 0.276239 | 1.304996 | 1.185043 | 0.002018 | 0.001678 | 0.001812 |
| mp_nth_element_q.test | RUN | 0.279389 | 1.283326 | 1.181700 | 0.001776 | 0.002144 | 0.002036 |
| mp_back.test | RUN | 0.273485 | 1.049510 | 1.041420 | 0.001829 | 0.002012 | 0.001938 |
| mp_back_2.test | RUN | 0.036465 | 0.079117 | 0.141508 | 0.000665 | 0.000860 | 0.002002 |
| mp_pop_back.test | RUN | 0.691100 | 6.759573 | 2.136172 | 0.001765 | 0.001794 | 0.001708 |
| mp_pop_back_2.test | RUN | 0.038140 | 0.072390 | 0.133819 | 0.000870 | 0.000739 | 0.002000 |
| mp_flatten.test | RUN | 0.306803 | 2.416487 | 1.484288 | 0.001960 | 0.001942 | 0.002054 |
| mp_rotate_left.test | RUN | 0.307532 | 2.597915 | 1.486085 | 0.001864 | 0.001950 | 0.001802 |
| mp_rotate_right.test | RUN | 0.305653 | 2.593778 | 1.465148 | 0.001816 | 0.001749 | 0.001439 |
| mp_power_set.test | RUN | 0.298122 | 2.524678 | 1.482973 | 0.002102 | 0.001931 | 0.001756 |
| mp_partial_sum.test | RUN | 0.406279 | 3.349696 | 1.692091 | 0.002044 | 0.001914 | 0.001874 |
| mp_iterate.test | RUN | 0.276688 | 1.021797 | 1.200357 | 0.001728 | 0.001851 | 0.001895 |
| mp_pairwise_fold.test | RUN | 0.308707 | 2.279483 | 1.465976 | 0.001845 | 0.002136 | 0.001724 |
| mp_pairwise_fold_q.test | RUN | 0.242492 | 0.701998 | 0.878839 | 0.002013 | 0.001711 | 0.002121 |
| mp_sliding_fold.test | RUN | 0.563902 | 4.350790 | 2.685013 | 0.001714 | 0.002083 | 0.001954 |
| mp_sliding_fold_q.test | RUN | 0.573106 | 4.388466 | 2.751016 | 0.001768 | 0.001756 | 0.001765 |
| mp_intersperse.test | RUN | 0.299960 | 1.667940 | 1.342441 | 0.001816 | 0.002008 | 0.002008 |
| mp_split.test | RUN | 0.402105 | 3.164704 | 1.754241 | 0.001885 | 0.001938 | 0.001834 |
| mp_join.test | RUN | 0.322459 | 2.642447 | 1.654539 | 0.001933 | 0.002330 | 0.002184 |
| integral.test | RUN | 0.243057 | 1.206866 | 1.047289 | 0.001744 | 0.002088 | 0.001996 |
| mp_value.test | RUN | 0.017100 | 0.040320 | 0.053790 | 0.000851 | 0.000840 | 0.002020 |
| mp_identity.test | RUN | 0.233445 | 1.116465 | 0.917573 | 0.001900 | 0.001770 | 0.001776 |
| mp_inherit.test | RUN | 0.233879 | 0.798776 | 0.884188 | 0.001783 | 0.001988 | 0.001701 |
| mp_if.test | RUN | 0.236619 | 0.915134 | 0.945199 | 0.001918 | 0.001818 | 0.001934 |
| mp_if_sf.test | RUN | 0.219872 | 0.681008 | 0.858157 | 0.001930 | 0.001872 | 0.002014 |
| mp_eval_if.test | RUN | 0.230235 | 0.963024 | 0.895237 | 0.001801 | 0.001730 | 0.001625 |
| mp_eval_if_sf.test | RUN | 0.232129 | 0.704613 | 0.825058 | 0.001742 | 0.001740 | 0.001638 |
| mp_valid.test | RUN | 0.230269 | 0.710766 | 0.915944 | 0.001802 | 0.001806 | 0.002105 |
| mp_defer.test | RUN | 0.243138 | 1.166083 | 1.039629 | 0.001879 | 0.002044 | 0.001952 |
| mp_quote.test | RUN | 0.248910 | 1.188533 | 1.062335 | 0.001926 | 0.001968 | 0.002132 |
| mp_invoke_q.test | RUN | 0.275365 | 1.558613 | 1.091016 | 0.002100 | 0.001961 | 0.001916 |
| mp_invoke_q_sf.test | RUN | 0.220364 | 0.705639 | 0.803250 | 0.001791 | 0.002043 | 0.002142 |
| mp_quote_trait.test | RUN | 0.238440 | 1.280699 | 0.993808 | 0.001770 | 0.001784 | 0.001980 |
| mp_cond.test | RUN | 0.224969 | 0.824434 | 0.887500 | 0.001943 | 0.002090 | 0.002140 |
| mp_cond_sf.test | RUN | 0.219837 | 0.706518 | 0.840251 | 0.002026 | 0.002126 | 0.002018 |
| mp_not_fn.test | RUN | 0.225808 | 0.692736 | 0.835264 | 0.001767 | 0.002037 | 0.002042 |
| mp_eval_if_not.test | RUN | 0.234326 | 0.974288 | 0.909492 | 0.001876 | 0.001946 | 0.002025 |
| mp_eval_or.test | RUN | 0.222741 | 0.550185 | 0.864110 | 0.001821 | 0.001990 | 0.002096 |
| mp_compose.test | RUN | 0.257171 | 1.614810 | 1.073946 | 0.001937 | 0.001802 | 0.002022 |
| mp_valid_and_true.test | RUN | 0.222570 | 0.834406 | 0.852549 | 0.001696 | 0.002010 | 0.002085 |
| mp_compose_sf.test | COMPILE | 0.055114 | 0.109162 | 0.197461 | — | — | — |
| integer_sequence.test | RUN | 0.273942 | 1.531417 | 1.258263 | 0.001614 | 0.002102 | 0.002089 |
| tuple_for_each.test | RUN | 0.229725 | 0.618750 | 0.967414 | 0.001706 | 0.001898 | 0.002019 |
| tuple_for_each_cx.test | COMPILE | 0.043694 | 0.090837 | 0.139471 | — | — | — |
| tuple_apply.test | RUN | 0.228599 | 0.612319 | 0.933202 | 0.001786 | 0.001773 | 0.002012 |
| tuple_apply_cx.test | COMPILE | 0.059734 | 0.124464 | 0.235065 | — | — | — |
| construct_from_tuple.test | RUN | 0.238759 | 0.666681 | 0.895325 | 0.001925 | 0.001815 | 0.002132 |
| construct_from_tuple_cx.test | COMPILE | 0.064088 | 0.124574 | 0.186328 | — | — | — |
| tuple_transform.test | RUN | 0.374384 | 1.307250 | 1.773914 | 0.001763 | 0.001779 | 0.001726 |
| tuple_transform_2.test | RUN | 0.336787 | 0.998708 | 1.672516 | 0.001842 | 0.001890 | 0.001886 |
| tuple_transform_cx.test | COMPILE | 0.054208 | 0.115172 | 0.224188 | — | — | — |
| mp_set_contains.test | RUN | 0.236411 | 0.836096 | 0.934011 | 0.001841 | 0.001709 | 0.002015 |
| mp_set_push_back.test | RUN | 0.308200 | 2.517825 | 1.462446 | 0.001891 | 0.002108 | 0.001885 |
| mp_set_push_front.test | RUN | 0.397259 | 3.026572 | 1.660060 | 0.002036 | 0.001949 | 0.002086 |
| mp_is_set.test | RUN | 0.236174 | 0.845200 | 0.937482 | 0.001475 | 0.001953 | 0.001938 |
| mp_set_union.test | RUN | 0.292110 | 2.152416 | 1.419609 | 0.001688 | 0.001983 | 0.001942 |
| mp_set_union_sf.test | RUN | 0.229658 | 0.679951 | 0.863966 | 0.001901 | 0.002043 | 0.001778 |
| mp_set_difference.test | RUN | 0.270969 | 1.722684 | 1.194639 | 0.001732 | 0.002246 | 0.002193 |
| mp_set_difference_sf.test | RUN | 0.229327 | 0.696524 | 0.824612 | 0.001791 | 0.002028 | 0.002164 |
| mp_set_intersection.test | RUN | 0.267804 | 1.699039 | 1.198282 | 0.001570 | 0.001752 | 0.002072 |
| mp_set_intersection_sf.test | RUN | 0.232757 | 0.697107 | 0.845040 | 0.002016 | 0.002046 | 0.001796 |
| mp_all.test | RUN | 0.232196 | 0.858054 | 0.898157 | 0.001764 | 0.002088 | 0.001943 |
| mp_all_2.test | RUN | 0.636641 | 1.809979 | 1.968113 | 0.001857 | 0.001856 | 0.001812 |
| mp_and.test | RUN | 0.229365 | 0.848242 | 0.907926 | 0.001836 | 0.001890 | 0.001818 |
| mp_any.test | RUN | 0.233925 | 0.791873 | 0.918152 | 0.001888 | 0.002002 | 0.002122 |
| mp_any_2.test | RUN | 0.613125 | 1.813609 | 1.862275 | 0.001641 | 0.002110 | 0.002071 |
| mp_or.test | RUN | 0.238982 | 0.848637 | 0.936000 | 0.001872 | 0.002086 | 0.001827 |
| mp_same.test | RUN | 0.436101 | 1.426580 | 1.426295 | 0.001968 | 0.001838 | 0.002035 |
| mp_plus.test | RUN | 0.230772 | 0.984868 | 0.944578 | 0.001966 | 0.002019 | 0.001913 |
| mp_less.test | RUN | 0.234077 | 0.835593 | 0.822415 | 0.001935 | 0.001667 | 0.002140 |
| mp_min.test | RUN | 0.220885 | 0.787996 | 0.870495 | 0.001497 | 0.002136 | 0.001934 |
| mp_max.test | RUN | 0.225246 | 0.874725 | 0.903428 | 0.001696 | 0.001846 | 0.001996 |
| mp_similar.test | RUN | 0.237835 | 0.837635 | 0.871914 | 0.001659 | 0.001818 | 0.001994 |
| mp_map_find.test | RUN | 0.267406 | 1.520746 | 1.170179 | 0.002002 | 0.001904 | 0.002067 |
| mp_map_find_2.test | RUN | 0.251494 | 0.617468 | 1.011408 | 0.001876 | 0.001865 | 0.001958 |
| mp_map_find_3.test | RUN | 0.246882 | 0.596783 | 0.989162 | 0.001845 | 0.002114 | 0.001852 |
| mp_map_find_4.test | RUN | 0.242172 | 0.564039 | 0.882356 | 0.001826 | 0.001910 | 0.002126 |
| mp_map_contains.test | RUN | 0.244803 | 0.866560 | 0.931034 | 0.001986 | 0.002147 | 0.001880 |
| mp_map_insert.test | RUN | 0.317435 | 2.796193 | 1.586751 | 0.002136 | 0.002274 | 0.001928 |
| mp_map_replace.test | RUN | 0.415547 | 3.220216 | 1.845739 | 0.001876 | 0.002124 | 0.001854 |
| mp_map_erase.test | RUN | 0.312302 | 2.364918 | 1.556563 | 0.002033 | 0.002006 | 0.001841 |
| mp_map_update.test | RUN | 0.276347 | 1.575789 | 1.219135 | 0.002044 | 0.001964 | 0.002082 |
| mp_map_update_q.test | RUN | 0.274323 | 1.570488 | 1.190315 | 0.001923 | 0.002179 | 0.002023 |
| mp_map_keys.test | RUN | 0.265827 | 1.388063 | 1.160601 | 0.001704 | 0.001492 | 0.001756 |
| mp_is_map.test | RUN | 0.246855 | 0.868777 | 0.991776 | 0.001854 | 0.001713 | 0.001768 |
| mp_bind.test | RUN | 0.297671 | 2.488006 | 1.400045 | 0.001946 | 0.002058 | 0.001638 |
| mp_bind_q.test | RUN | 0.275164 | 1.545812 | 1.116672 | 0.001728 | 0.001855 | 0.002029 |
| mp_bind_front.test | RUN | 0.259936 | 1.694759 | 1.125699 | 0.001613 | 0.001686 | 0.001723 |
| mp_bind_back.test | RUN | 0.263456 | 1.697195 | 1.138063 | 0.001736 | 0.001824 | 0.001625 |
| mp_lambda.test | RUN | 0.573194 | 5.025866 | 2.792857 | 0.001902 | 0.001526 | 0.001908 |
| mpl.test | RUN | 0.524063 | 1.359344 | 2.268383 | 0.001943 | 0.002140 | 0.001731 |
| mpl_list.test | RUN | 0.296163 | 1.031130 | 1.097739 | 0.001713 | 0.002016 | 0.001740 |
| mpl_tuple.test | RUN | 0.301140 | 1.060260 | 1.116890 | 0.001788 | 0.001751 | 0.001910 |
| version.test | RUN | 0.155117 | 0.377449 | 0.581169 | 0.001843 | 0.002088 | 0.001677 |
| mp11_version.test | RUN | 0.183910 | 0.443359 | 0.686139 | 0.001871 | 0.001895 | 0.001992 |
| list_version.test | RUN | 0.161336 | 0.386955 | 0.589067 | 0.001580 | 0.001949 | 0.001792 |
| algorithm_version.test | RUN | 0.169876 | 0.404403 | 0.632445 | 0.001789 | 0.001958 | 0.001843 |
| integral_version.test | RUN | 0.153390 | 0.387665 | 0.587392 | 0.001912 | 0.002002 | 0.001696 |
| utility_version.test | RUN | 0.154675 | 0.382852 | 0.586014 | 0.001964 | 0.001904 | 0.001750 |
| function_version.test | RUN | 0.153940 | 0.393678 | 0.595289 | 0.001482 | 0.002124 | 0.001826 |
| map_version.test | RUN | 0.170890 | 0.422786 | 0.642885 | 0.001946 | 0.001907 | 0.001562 |
| set_version.test | RUN | 0.160934 | 0.411143 | 0.587680 | 0.001842 | 0.001935 | 0.001672 |
| bind_version.test | RUN | 0.177461 | 0.424246 | 0.626179 | 0.001235 | 0.002008 | 0.001998 |
| integer_sequence_version.test | RUN | 0.149731 | 0.384268 | 0.395892 | 0.001988 | 0.001930 | 0.001462 |
| tuple_version.test | RUN | 0.169843 | 0.422802 | 0.565094 | 0.001517 | 0.002180 | 0.001432 |
| mpl_version.test | RUN | 0.126620 | 0.297853 | 0.583585 | 0.001398 | 0.001526 | 0.001489 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.996× | 0.996×, 0.997× | 1.002× |
| clang | 1.090× | 1.089×, 1.090× | 0.991× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.001113s | 0.001091s | 0.001108s | byte equality observed |
| bind_version.test | 10 | 0.001095s | 0.001100s | 0.001108s | byte equality observed |
| construct_from_tuple.test | 10 | 0.001097s | 0.001109s | 0.001111s | byte equality observed |
| function_version.test | 10 | 0.001075s | 0.001106s | 0.001109s | byte equality observed |
| integer_sequence.test | 10 | 0.001120s | 0.001106s | 0.001139s | byte equality observed |
| integer_sequence_version.test | 10 | 0.001109s | 0.001097s | 0.001150s | byte equality observed |
| integral.test | 10 | 0.001110s | 0.001105s | 0.001160s | byte equality observed |
| integral_version.test | 10 | 0.001105s | 0.001097s | 0.001223s | byte equality observed |
| list_version.test | 10 | 0.001107s | 0.001097s | 0.001199s | byte equality observed |
| map_version.test | 10 | 0.001099s | 0.001105s | 0.001239s | byte equality observed |
| mp11_version.test | 10 | 0.001103s | 0.001106s | 0.001230s | byte equality observed |
| mp_all.test | 10 | 0.001115s | 0.001106s | 0.001240s | byte equality observed |
| mp_all_2.test | 10 | 0.001128s | 0.001103s | 0.001233s | byte equality observed |
| mp_all_of.test | 10 | 0.001179s | 0.001086s | 0.001213s | byte equality observed |
| mp_all_of_q.test | 10 | 0.001187s | 0.001086s | 0.001214s | byte equality observed |
| mp_and.test | 10 | 0.001189s | 0.001089s | 0.001228s | byte equality observed |
| mp_any.test | 10 | 0.001217s | 0.001090s | 0.001190s | byte equality observed |
| mp_any_2.test | 10 | 0.001197s | 0.001107s | 0.001172s | byte equality observed |
| mp_any_of.test | 10 | 0.001182s | 0.001090s | 0.001261s | byte equality observed |
| mp_any_of_q.test | 10 | 0.001244s | 0.001106s | 0.001217s | byte equality observed |
| mp_append.test | 10 | 0.001228s | 0.001104s | 0.001216s | byte equality observed |
| mp_append_2.test | 10 | 0.001238s | 0.001122s | 0.001274s | byte equality observed |
| mp_append_3.test | 10 | 0.000576s | 0.000550s | 0.001224s | byte equality observed |
| mp_append_sf.test | 10 | 0.001178s | 0.001105s | 0.001159s | byte equality observed |
| mp_apply_q.test | 10 | 0.001170s | 0.001138s | 0.001156s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.001171s | 0.001132s | 0.001199s | byte equality observed |
| mp_assign.test | 10 | 0.001215s | 0.001162s | 0.001176s | byte equality observed |
| mp_assign_2.test | 10 | 0.000576s | 0.000554s | 0.001164s | byte equality observed |
| mp_at.test | 10 | 0.001231s | 0.001231s | 0.001178s | byte equality observed |
| mp_at_2.test | 10 | 0.000565s | 0.000564s | 0.001199s | byte equality observed |
| mp_at_sf.test | 10 | 0.001186s | 0.001223s | 0.001167s | byte equality observed |
| mp_back.test | 10 | 0.001199s | 0.001246s | 0.001192s | byte equality observed |
| mp_back_2.test | 10 | 0.000564s | 0.000577s | 0.001207s | byte equality observed |
| mp_bind.test | 10 | 0.001206s | 0.001214s | 0.001148s | byte equality observed |
| mp_bind_back.test | 10 | 0.001177s | 0.001258s | 0.001169s | byte equality observed |
| mp_bind_front.test | 10 | 0.001184s | 0.001243s | 0.001223s | byte equality observed |
| mp_bind_q.test | 10 | 0.001204s | 0.001253s | 0.001191s | byte equality observed |
| mp_clear.test | 10 | 0.001200s | 0.001256s | 0.001169s | byte equality observed |
| mp_clear_2.test | 10 | 0.000551s | 0.000571s | 0.001191s | byte equality observed |
| mp_compose.test | 10 | 0.001202s | 0.001255s | 0.001184s | byte equality observed |
| mp_cond.test | 10 | 0.001207s | 0.001222s | 0.001232s | byte equality observed |
| mp_cond_sf.test | 10 | 0.001227s | 0.001224s | 0.001244s | byte equality observed |
| mp_contains.test | 10 | 0.001174s | 0.001238s | 0.001211s | byte equality observed |
| mp_copy_if.test | 10 | 0.001221s | 0.001263s | 0.001211s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.001219s | 0.001224s | 0.001247s | byte equality observed |
| mp_count.test | 10 | 0.001213s | 0.001256s | 0.001233s | byte equality observed |
| mp_count_if.test | 10 | 0.001214s | 0.001263s | 0.001270s | byte equality observed |
| mp_count_if_q.test | 10 | 0.001210s | 0.001226s | 0.001207s | byte equality observed |
| mp_defer.test | 10 | 0.001219s | 0.001236s | 0.001181s | byte equality observed |
| mp_drop.test | 10 | 0.001218s | 0.001236s | 0.001251s | byte equality observed |
| mp_drop_2.test | 10 | 0.000573s | 0.000573s | 0.001170s | byte equality observed |
| mp_empty.test | 10 | 0.001226s | 0.001266s | 0.001204s | byte equality observed |
| mp_empty_2.test | 10 | 0.000563s | 0.000563s | 0.001164s | byte equality observed |
| mp_erase.test | 10 | 0.001230s | 0.001263s | 0.001186s | byte equality observed |
| mp_erase_2.test | 10 | 0.000569s | 0.000568s | 0.001143s | byte equality observed |
| mp_eval_if.test | 10 | 0.001185s | 0.001201s | 0.001196s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.001204s | 0.001268s | 0.001219s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.001222s | 0.001227s | 0.001215s | byte equality observed |
| mp_eval_or.test | 10 | 0.001227s | 0.001196s | 0.001224s | byte equality observed |
| mp_fill.test | 10 | 0.001212s | 0.001256s | 0.001213s | byte equality observed |
| mp_fill_2.test | 10 | 0.000562s | 0.000572s | 0.001131s | byte equality observed |
| mp_filter.test | 10 | 0.001159s | 0.001234s | 0.001172s | byte equality observed |
| mp_find.test | 10 | 0.001192s | 0.001239s | 0.001156s | byte equality observed |
| mp_find_if.test | 10 | 0.001185s | 0.001185s | 0.001201s | byte equality observed |
| mp_find_if_q.test | 10 | 0.001184s | 0.001236s | 0.001203s | byte equality observed |
| mp_flatten.test | 10 | 0.001199s | 0.001220s | 0.001218s | byte equality observed |
| mp_fold.test | 10 | 0.001247s | 0.001179s | 0.001217s | byte equality observed |
| mp_fold_q.test | 10 | 0.001223s | 0.001252s | 0.001199s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.001211s | 0.001261s | 0.001181s | byte equality observed |
| mp_for_each.test | 10 | 0.001193s | 0.001266s | 0.001205s | byte equality observed |
| mp_from_sequence.test | 10 | 0.001209s | 0.001209s | 0.001176s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.001249s | 0.001241s | 0.001209s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.001221s | 0.001218s | 0.001245s | byte equality observed |
| mp_front.test | 10 | 0.001209s | 0.001242s | 0.001179s | byte equality observed |
| mp_front_2.test | 10 | 0.000577s | 0.000576s | 0.001180s | byte equality observed |
| mp_identity.test | 10 | 0.001221s | 0.001240s | 0.001261s | byte equality observed |
| mp_if.test | 10 | 0.001219s | 0.001206s | 0.001210s | byte equality observed |
| mp_if_sf.test | 10 | 0.001246s | 0.001207s | 0.001195s | byte equality observed |
| mp_inherit.test | 10 | 0.001197s | 0.001215s | 0.001185s | byte equality observed |
| mp_insert.test | 10 | 0.001247s | 0.001225s | 0.001180s | byte equality observed |
| mp_insert_2.test | 10 | 0.000579s | 0.000579s | 0.001200s | byte equality observed |
| mp_intersperse.test | 10 | 0.001226s | 0.001225s | 0.001204s | byte equality observed |
| mp_invoke_q.test | 10 | 0.001171s | 0.001258s | 0.001252s | byte equality observed |
| mp_invoke_q_sf.test | 10 | 0.001204s | 0.001187s | 0.001241s | byte equality observed |
| mp_iota.test | 10 | 0.001214s | 0.001261s | 0.001238s | byte equality observed |
| mp_iota_2.test | 10 | 0.001224s | 0.001271s | 0.001176s | byte equality observed |
| mp_is_list.test | 10 | 0.001235s | 0.001177s | 0.001221s | byte equality observed |
| mp_is_map.test | 10 | 0.001220s | 0.001199s | 0.001191s | byte equality observed |
| mp_is_set.test | 10 | 0.001188s | 0.001226s | 0.001240s | byte equality observed |
| mp_is_value_list.test | 10 | 0.001224s | 0.001160s | 0.001195s | byte equality observed |
| mp_iterate.test | 10 | 0.001173s | 0.001179s | 0.001214s | byte equality observed |
| mp_join.test | 10 | 0.001251s | 0.001215s | 0.001236s | byte equality observed |
| mp_lambda.test | 10 | 0.001240s | 0.001219s | 0.001205s | byte equality observed |
| mp_less.test | 10 | 0.001226s | 0.001225s | 0.001219s | byte equality observed |
| mp_list_c.test | 10 | 0.001224s | 0.001205s | 0.001231s | byte equality observed |
| mp_list_v.test | 10 | 0.000573s | 0.000567s | 0.001236s | byte equality observed |
| mp_map_contains.test | 10 | 0.001180s | 0.001253s | 0.001164s | byte equality observed |
| mp_map_erase.test | 10 | 0.001177s | 0.001182s | 0.001192s | byte equality observed |
| mp_map_find.test | 10 | 0.001228s | 0.001190s | 0.001226s | byte equality observed |
| mp_map_find_2.test | 10 | 0.001200s | 0.001246s | 0.001223s | byte equality observed |
| mp_map_find_3.test | 10 | 0.001218s | 0.001187s | 0.001242s | byte equality observed |
| mp_map_find_4.test | 10 | 0.001183s | 0.001182s | 0.001187s | byte equality observed |
| mp_map_insert.test | 10 | 0.001165s | 0.001215s | 0.001221s | byte equality observed |
| mp_map_keys.test | 10 | 0.001206s | 0.001208s | 0.001253s | byte equality observed |
| mp_map_replace.test | 10 | 0.001252s | 0.001206s | 0.001201s | byte equality observed |
| mp_map_update.test | 10 | 0.001230s | 0.001212s | 0.001186s | byte equality observed |
| mp_map_update_q.test | 10 | 0.001226s | 0.001201s | 0.001206s | byte equality observed |
| mp_max.test | 10 | 0.001196s | 0.001252s | 0.001255s | byte equality observed |
| mp_max_element.test | 10 | 0.001236s | 0.001238s | 0.001221s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000579s | 0.000569s | 0.001152s | byte equality observed |
| mp_max_element_q.test | 10 | 0.001208s | 0.001223s | 0.001177s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000577s | 0.000590s | 0.001156s | byte equality observed |
| mp_min.test | 10 | 0.001164s | 0.001194s | 0.001171s | byte equality observed |
| mp_min_element.test | 10 | 0.001223s | 0.001178s | 0.001186s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000568s | 0.000567s | 0.001192s | byte equality observed |
| mp_min_element_q.test | 10 | 0.001247s | 0.001214s | 0.001136s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000575s | 0.000576s | 0.001188s | byte equality observed |
| mp_none_of.test | 10 | 0.001177s | 0.001242s | 0.001183s | byte equality observed |
| mp_none_of_q.test | 10 | 0.001248s | 0.001191s | 0.001241s | byte equality observed |
| mp_not_fn.test | 10 | 0.001247s | 0.001182s | 0.001194s | byte equality observed |
| mp_nth_element.test | 10 | 0.001197s | 0.001198s | 0.001229s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.001198s | 0.001202s | 0.001166s | byte equality observed |
| mp_or.test | 10 | 0.001190s | 0.001267s | 0.001214s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.001197s | 0.001251s | 0.001178s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.001206s | 0.001161s | 0.001216s | byte equality observed |
| mp_partial_sum.test | 10 | 0.001244s | 0.001198s | 0.001183s | byte equality observed |
| mp_partition.test | 10 | 0.001180s | 0.001194s | 0.001188s | byte equality observed |
| mp_partition_q.test | 10 | 0.001229s | 0.001185s | 0.001206s | byte equality observed |
| mp_plus.test | 10 | 0.001190s | 0.001242s | 0.001216s | byte equality observed |
| mp_pop_back.test | 10 | 0.001224s | 0.001233s | 0.001169s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000566s | 0.000561s | 0.001225s | byte equality observed |
| mp_pop_front.test | 8 | 0.001215s | 0.001211s | 0.001158s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000570s | 0.000574s | 0.001285s | byte equality observed |
| mp_power_set.test | 10 | 0.001188s | 0.001220s | 0.001182s | byte equality observed |
| mp_product.test | 10 | 0.001160s | 0.001196s | 0.001259s | byte equality observed |
| mp_push_back.test | 10 | 0.001215s | 0.001248s | 0.001203s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000553s | 0.000564s | 0.001231s | byte equality observed |
| mp_push_front.test | 10 | 0.001227s | 0.001203s | 0.001172s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000580s | 0.000570s | 0.001158s | byte equality observed |
| mp_quote.test | 10 | 0.001179s | 0.001200s | 0.001161s | byte equality observed |
| mp_quote_trait.test | 10 | 0.001209s | 0.001219s | 0.001180s | byte equality observed |
| mp_remove.test | 10 | 0.001206s | 0.001211s | 0.001262s | byte equality observed |
| mp_remove_if.test | 10 | 0.001198s | 0.001257s | 0.001207s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.001226s | 0.001225s | 0.001225s | byte equality observed |
| mp_rename.test | 10 | 0.001240s | 0.001224s | 0.001270s | byte equality observed |
| mp_rename_2.test | 10 | 0.000587s | 0.000600s | 0.001167s | byte equality observed |
| mp_rename_v.test | 10 | 0.000590s | 0.000570s | 0.001180s | byte equality observed |
| mp_repeat.test | 10 | 0.001237s | 0.001243s | 0.001171s | byte equality observed |
| mp_repeat_2.test | 6 | 0.000559s | 0.000567s | 0.001163s | byte equality observed |
| mp_repeat_3.test | 10 | 0.001161s | 0.001268s | 0.001222s | byte equality observed |
| mp_replace.test | 10 | 0.001187s | 0.001259s | 0.001164s | byte equality observed |
| mp_replace_at.test | 10 | 0.001231s | 0.001239s | 0.001202s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.001219s | 0.001168s | 0.001190s | byte equality observed |
| mp_replace_front.test | 10 | 0.001194s | 0.001214s | 0.001207s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000569s | 0.000554s | 0.001157s | byte equality observed |
| mp_replace_if.test | 10 | 0.001204s | 0.001256s | 0.001160s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.001192s | 0.001267s | 0.001215s | byte equality observed |
| mp_replace_second.test | 10 | 0.001208s | 0.001217s | 0.001188s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000566s | 0.000576s | 0.001172s | byte equality observed |
| mp_replace_third.test | 10 | 0.001221s | 0.001229s | 0.001172s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000570s | 0.000575s | 0.001162s | byte equality observed |
| mp_reverse.test | 10 | 0.001225s | 0.001227s | 0.001175s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.001246s | 0.001221s | 0.001174s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.001230s | 0.001228s | 0.001180s | byte equality observed |
| mp_rotate_left.test | 10 | 0.001233s | 0.001177s | 0.001250s | byte equality observed |
| mp_rotate_right.test | 10 | 0.001212s | 0.001186s | 0.001213s | byte equality observed |
| mp_same.test | 10 | 0.001209s | 0.001183s | 0.001250s | byte equality observed |
| mp_second.test | 10 | 0.001226s | 0.001256s | 0.001195s | byte equality observed |
| mp_second_2.test | 10 | 0.000559s | 0.000553s | 0.001147s | byte equality observed |
| mp_set_contains.test | 10 | 0.001195s | 0.001269s | 0.001164s | byte equality observed |
| mp_set_difference.test | 10 | 0.001219s | 0.001225s | 0.001177s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.001261s | 0.001220s | 0.001194s | byte equality observed |
| mp_set_intersection.test | 10 | 0.001224s | 0.001219s | 0.001200s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.001204s | 0.001251s | 0.001189s | byte equality observed |
| mp_set_push_back.test | 10 | 0.001236s | 0.001239s | 0.001215s | byte equality observed |
| mp_set_push_front.test | 10 | 0.001192s | 0.001232s | 0.001211s | byte equality observed |
| mp_set_union.test | 10 | 0.001199s | 0.001210s | 0.001224s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.001226s | 0.001183s | 0.001202s | byte equality observed |
| mp_similar.test | 10 | 0.001215s | 0.001175s | 0.001221s | byte equality observed |
| mp_size.test | 10 | 0.001223s | 0.001216s | 0.001179s | byte equality observed |
| mp_size_2.test | 10 | 0.000571s | 0.000557s | 0.001204s | byte equality observed |
| mp_slice.test | 10 | 0.001233s | 0.001244s | 0.001157s | byte equality observed |
| mp_slice_2.test | 10 | 0.000564s | 0.000564s | 0.001186s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.001253s | 0.001197s | 0.001202s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.001236s | 0.001250s | 0.001196s | byte equality observed |
| mp_sort.test | 10 | 0.001220s | 0.001206s | 0.001198s | byte equality observed |
| mp_sort_q.test | 10 | 0.001215s | 0.001171s | 0.001203s | byte equality observed |
| mp_split.test | 10 | 0.001225s | 0.001215s | 0.001208s | byte equality observed |
| mp_starts_with.test | 10 | 0.001233s | 0.001201s | 0.001204s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.001225s | 0.001196s | 0.001204s | byte equality observed |
| mp_take.test | 10 | 0.001248s | 0.001249s | 0.001218s | byte equality observed |
| mp_take_2.test | 10 | 0.000565s | 0.000573s | 0.001167s | byte equality observed |
| mp_third.test | 10 | 0.001222s | 0.001226s | 0.001175s | byte equality observed |
| mp_third_2.test | 10 | 0.000573s | 0.000581s | 0.001151s | byte equality observed |
| mp_transform.test | 10 | 0.001212s | 0.001226s | 0.001173s | byte equality observed |
| mp_transform_2.test | 10 | 0.001149s | 0.001191s | 0.001138s | byte equality observed |
| mp_transform_front.test | 10 | 0.001249s | 0.001217s | 0.001169s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000568s | 0.000591s | 0.001149s | byte equality observed |
| mp_transform_if.test | 10 | 0.001235s | 0.001265s | 0.001205s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.001178s | 0.001248s | 0.001232s | byte equality observed |
| mp_transform_q.test | 10 | 0.001196s | 0.001281s | 0.001185s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.001249s | 0.001204s | 0.001221s | byte equality observed |
| mp_transform_second.test | 10 | 0.001209s | 0.001239s | 0.001175s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000571s | 0.000566s | 0.001217s | byte equality observed |
| mp_transform_sf.test | 10 | 0.001230s | 0.001212s | 0.001206s | byte equality observed |
| mp_transform_third.test | 10 | 0.001195s | 0.001231s | 0.001225s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000565s | 0.000583s | 0.001142s | byte equality observed |
| mp_unique.test | 10 | 0.001208s | 0.001181s | 0.001205s | byte equality observed |
| mp_unique_if.test | 10 | 0.001227s | 0.001180s | 0.001170s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.001225s | 0.001198s | 0.001177s | byte equality observed |
| mp_valid.test | 10 | 0.001207s | 0.001222s | 0.001219s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.001215s | 0.001224s | 0.001179s | byte equality observed |
| mp_value.test | 10 | 0.000570s | 0.000565s | 0.001211s | byte equality observed |
| mp_with_index.test | 10 | 0.001605s | 0.001598s | 0.001481s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000563s | 0.000578s | 0.001150s | byte equality observed |
| mpl.test | 10 | 0.001208s | 0.001209s | 0.001195s | byte equality observed |
| mpl_list.test | 10 | 0.001215s | 0.001204s | 0.001214s | byte equality observed |
| mpl_tuple.test | 10 | 0.001185s | 0.001211s | 0.001180s | byte equality observed |
| mpl_version.test | 10 | 0.001194s | 0.001178s | 0.001220s | byte equality observed |
| set_version.test | 10 | 0.001220s | 0.001188s | 0.001223s | byte equality observed |
| tuple_apply.test | 10 | 0.001218s | 0.001210s | 0.001194s | byte equality observed |
| tuple_for_each.test | 10 | 0.001189s | 0.001201s | 0.001183s | byte equality observed |
| tuple_transform.test | 10 | 0.001239s | 0.001259s | 0.001186s | byte equality observed |
| tuple_transform_2.test | 10 | 0.001243s | 0.001262s | 0.001291s | byte equality observed |
| tuple_version.test | 10 | 0.001232s | 0.001245s | 0.001207s | byte equality observed |
| utility_version.test | 10 | 0.001215s | 0.001291s | 0.001196s | byte equality observed |
| version.test | 10 | 0.001214s | 0.001197s | 0.001248s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
