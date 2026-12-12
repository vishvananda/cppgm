# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029128 | 0.089890 | 0.140915 | — | — | — |
| complex_h.test | COMPILE | 0.118374 | 0.376295 | 0.554491 | — | — | — |
| mp_size.test | RUN | 0.144708 | 1.123562 | 0.709291 | 0.001222 | 0.002494 | 0.003261 |
| mp_size_2.test | RUN | 0.012823 | 0.046565 | 0.075899 | 0.000459 | 0.000865 | 0.003199 |
| mp_empty.test | RUN | 0.135069 | 0.711576 | 0.685600 | 0.001128 | 0.002686 | 0.003744 |
| mp_empty_2.test | RUN | 0.012240 | 0.045424 | 0.118292 | 0.000475 | 0.001403 | 0.005444 |
| mp_assign.test | RUN | 0.154634 | 1.524169 | 0.886273 | 0.001244 | 0.002411 | 0.003165 |
| mp_assign_2.test | RUN | 0.012889 | 0.046864 | 0.098311 | 0.000487 | 0.001557 | 0.002799 |
| mp_clear.test | RUN | 0.134274 | 0.678380 | 0.708745 | 0.001138 | 0.003092 | 0.005591 |
| mp_clear_2.test | RUN | 0.012743 | 0.047661 | 0.099219 | 0.000452 | 0.001206 | 0.004286 |
| mp_front.test | RUN | 0.147007 | 1.053262 | 0.853694 | 0.001106 | 0.003463 | 0.003180 |
| mp_front_2.test | RUN | 0.011446 | 0.044325 | 0.103651 | 0.000494 | 0.001272 | 0.004185 |
| mp_pop_front.test | RUN | 0.138947 | 1.086202 | 0.857610 | 0.001068 | 0.002652 | 0.004258 |
| mp_pop_front_2.test | RUN | 0.012295 | 0.046075 | 0.121909 | 0.000421 | 0.001409 | 0.002325 |
| mp_second.test | RUN | 0.143503 | 0.686453 | 0.816215 | 0.001194 | 0.002571 | 0.002790 |
| mp_second_2.test | RUN | 0.012685 | 0.047980 | 0.119700 | 0.000455 | 0.000930 | 0.003248 |
| mp_third.test | RUN | 0.139931 | 0.664702 | 0.799137 | 0.001206 | 0.003262 | 0.002538 |
| mp_third_2.test | RUN | 0.012562 | 0.044954 | 0.128095 | 0.000446 | 0.001146 | 0.005440 |
| mp_push_front.test | RUN | 0.186468 | 2.231575 | 1.373708 | 0.001184 | 0.003276 | 0.004249 |
| mp_push_front_2.test | RUN | 0.013136 | 0.043602 | 0.102955 | 0.000440 | 0.001222 | 0.004833 |
| mp_push_back.test | RUN | 0.186172 | 2.186553 | 1.380405 | 0.001017 | 0.002174 | 0.006124 |
| mp_push_back_2.test | RUN | 0.011584 | 0.047124 | 0.131673 | 0.000510 | 0.001222 | 0.003924 |
| mp_rename.test | RUN | 0.169531 | 2.014821 | 1.227836 | 0.001049 | 0.002572 | 0.003832 |
| mp_rename_2.test | RUN | 0.013538 | 0.046307 | 0.152909 | 0.000477 | 0.000935 | 0.003744 |
| mp_append.test | RUN | 0.182802 | 2.326836 | 1.207673 | 0.001158 | 0.003511 | 0.003538 |
| mp_append_2.test | RUN | 0.419307 | 5.220407 | 1.637097 | 0.001184 | 0.002588 | 0.003524 |
| mp_append_3.test | RUN | 0.011709 | 0.049869 | 0.101028 | 0.000533 | 0.000944 | 0.002988 |
| mp_append_sf.test | RUN | 0.137187 | 0.572968 | 0.675026 | 0.001339 | 0.002418 | 0.002551 |
| mp_replace_front.test | RUN | 0.165696 | 1.629926 | 1.012148 | 0.001270 | 0.002811 | 0.004264 |
| mp_replace_front_2.test | RUN | 0.012957 | 0.042345 | 0.119981 | 0.000487 | 0.001143 | 0.005002 |
| mp_replace_second.test | RUN | 0.161297 | 1.039732 | 1.002395 | 0.001103 | 0.003010 | 0.003990 |
| mp_replace_second_2.test | RUN | 0.013774 | 0.044213 | 0.124676 | 0.000476 | 0.001256 | 0.003664 |
| mp_replace_third.test | RUN | 0.151307 | 0.890941 | 0.842560 | 0.001249 | 0.003499 | 0.004570 |
| mp_replace_third_2.test | RUN | 0.012222 | 0.045970 | 0.120354 | 0.000518 | 0.001008 | 0.003426 |
| mp_apply_q.test | RUN | 0.170035 | 1.947897 | 1.057033 | 0.001162 | 0.002666 | 0.003691 |
| mp_apply_q_sf.test | RUN | 0.132925 | 0.573648 | 0.700117 | 0.001088 | 0.002626 | 0.003000 |
| mp_is_list.test | RUN | 0.135996 | 0.679280 | 0.702298 | 0.001202 | 0.003309 | 0.003747 |
| mp_list_c.test | RUN | 0.144994 | 0.849256 | 0.785839 | 0.001252 | 0.002785 | 0.002335 |
| mp_transform_front.test | RUN | 0.156589 | 1.637650 | 0.944694 | 0.001119 | 0.002750 | 0.004626 |
| mp_transform_front_2.test | RUN | 0.012881 | 0.042977 | 0.106318 | 0.000505 | 0.001286 | 0.002894 |
| mp_transform_second.test | RUN | 0.151604 | 1.415205 | 0.849119 | 0.001333 | 0.002994 | 0.003794 |
| mp_transform_second_2.test | RUN | 0.012930 | 0.042916 | 0.093293 | 0.000471 | 0.001180 | 0.004257 |
| mp_transform_third.test | RUN | 0.144736 | 1.097709 | 0.850732 | 0.001265 | 0.003700 | 0.002522 |
| mp_transform_third_2.test | RUN | 0.011806 | 0.046419 | 0.114313 | 0.000486 | 0.000888 | 0.003296 |
| mp_list_v.test | RUN | 0.012534 | 0.043004 | 0.129435 | 0.000466 | 0.000810 | 0.002504 |
| mp_rename_v.test | RUN | 0.012549 | 0.044197 | 0.121419 | 0.000479 | 0.000944 | 0.004340 |
| mp_is_value_list.test | RUN | 0.130346 | 0.481782 | 0.745054 | 0.001332 | 0.003085 | 0.004172 |
| mp_transform.test | RUN | 0.338272 | 3.500476 | 2.051506 | 0.001366 | 0.001810 | 0.003264 |
| mp_transform_2.test | RUN | 0.122201 | 0.429629 | 0.674157 | 0.001061 | 0.002884 | 0.002586 |
| mp_transform_q.test | RUN | 0.325621 | 3.322131 | 1.951896 | 0.001254 | 0.003938 | 0.003025 |
| mp_transform_q_2.test | RUN | 0.332092 | 1.114376 | 2.798600 | 0.001288 | 0.002445 | 0.004606 |
| mp_transform_sf.test | RUN | 0.143190 | 0.594979 | 0.724644 | 0.001126 | 0.003190 | 0.002982 |
| mp_transform_if.test | RUN | 0.176815 | 1.599876 | 1.022373 | 0.001112 | 0.002510 | 0.003588 |
| mp_transform_if_q.test | RUN | 0.177819 | 1.644210 | 1.014227 | 0.001228 | 0.002634 | 0.002580 |
| mp_filter.test | RUN | 0.157461 | 0.995125 | 0.803742 | 0.001187 | 0.003882 | 0.003376 |
| mp_fill.test | RUN | 0.147098 | 0.767941 | 0.795621 | 0.001348 | 0.003496 | 0.005063 |
| mp_fill_2.test | RUN | 0.022236 | 0.071413 | 0.162358 | 0.000496 | 0.001788 | 0.002212 |
| mp_count.test | RUN | 0.289700 | 1.938477 | 1.266047 | 0.001320 | 0.002673 | 0.003249 |
| mp_count_if.test | RUN | 0.296575 | 2.015777 | 1.374646 | 0.001122 | 0.003027 | 0.002838 |
| mp_count_if_q.test | RUN | 0.152279 | 1.183169 | 0.751254 | 0.001413 | 0.001927 | 0.003093 |
| mp_contains.test | RUN | 0.151332 | 0.721969 | 0.764247 | 0.001127 | 0.002370 | 0.002860 |
| mp_starts_with.test | RUN | 0.140910 | 0.714120 | 0.713947 | 0.001351 | 0.002732 | 0.002548 |
| mp_starts_with_sf.test | RUN | 0.139248 | 0.585876 | 0.698741 | 0.001146 | 0.002072 | 0.003704 |
| mp_repeat.test | RUN | 0.222355 | 2.857438 | 1.394598 | 0.001528 | 0.002492 | 0.002112 |
| mp_repeat_2.test | RUN | 0.021915 | 0.066343 | 0.139668 | 0.000524 | 0.000789 | 0.004040 |
| mp_repeat_3.test | RUN | 0.183051 | 0.391439 | 0.701533 | 0.001284 | 0.003584 | 0.002448 |
| mp_product.test | RUN | 0.172950 | 1.740095 | 0.945976 | 0.001222 | 0.002774 | 0.002916 |
| mp_drop.test | RUN | 0.181106 | 2.130356 | 1.146797 | 0.001215 | 0.002487 | 0.004505 |
| mp_drop_2.test | RUN | 0.022695 | 0.066492 | 0.155963 | 0.000488 | 0.000971 | 0.003399 |
| mp_iota.test | RUN | 0.161250 | 1.837493 | 1.010079 | 0.001358 | 0.002895 | 0.004703 |
| mp_iota_2.test | RUN | 0.188695 | 2.216992 | 1.123238 | 0.001164 | 0.003303 | 0.002976 |
| mp_at.test | RUN | 0.153348 | 0.966152 | 0.857155 | 0.001128 | 0.003238 | 0.003012 |
| mp_at_2.test | RUN | 0.022993 | 0.065246 | 0.165458 | 0.000494 | 0.001146 | 0.002737 |
| mp_at_sf.test | RUN | 0.140097 | 0.632891 | 0.773216 | 0.001236 | 0.002440 | 0.002246 |
| mp_take.test | RUN | 0.244115 | 2.797002 | 1.266691 | 0.001218 | 0.002761 | 0.003622 |
| mp_take_2.test | RUN | 0.022349 | 0.064138 | 0.127331 | 0.000513 | 0.001352 | 0.004068 |
| mp_slice.test | RUN | 0.294696 | 2.940316 | 1.637601 | 0.001249 | 0.002666 | 0.003675 |
| mp_slice_2.test | RUN | 0.021700 | 0.064962 | 0.147831 | 0.000470 | 0.001116 | 0.002598 |
| mp_replace.test | RUN | 0.183232 | 1.454501 | 1.010944 | 0.001306 | 0.003336 | 0.002160 |
| mp_replace_if.test | RUN | 0.172901 | 1.262033 | 0.988426 | 0.001198 | 0.002694 | 0.003674 |
| mp_replace_if_q.test | RUN | 0.172600 | 1.282988 | 1.036762 | 0.001094 | 0.002819 | 0.004709 |
| mp_copy_if.test | RUN | 0.175705 | 1.747283 | 0.998043 | 0.001155 | 0.002997 | 0.003893 |
| mp_copy_if_q.test | RUN | 0.179426 | 1.753079 | 0.990284 | 0.001198 | 0.002257 | 0.003264 |
| mp_remove.test | RUN | 0.170790 | 1.221882 | 0.996841 | 0.001182 | 0.002912 | 0.007154 |
| mp_remove_if.test | RUN | 0.178501 | 1.929665 | 1.106764 | 0.001198 | 0.003165 | 0.005520 |
| mp_remove_if_q.test | RUN | 0.184311 | 1.904368 | 1.282825 | 0.001133 | 0.002652 | 0.003849 |
| mp_partition.test | RUN | 0.182675 | 1.767755 | 1.310632 | 0.001211 | 0.002946 | 0.003358 |
| mp_partition_q.test | RUN | 0.180952 | 1.787448 | 1.297515 | 0.001104 | 0.002822 | 0.004768 |
| mp_sort.test | RUN | 0.166662 | 1.316474 | 1.096404 | 0.001075 | 0.003078 | 0.003820 |
| mp_sort_q.test | RUN | 0.171580 | 1.287485 | 1.021620 | 0.001178 | 0.002715 | 0.004022 |
| mp_find.test | RUN | 0.166942 | 1.371664 | 0.886501 | 0.001262 | 0.002593 | 0.004105 |
| mp_find_if.test | RUN | 0.157917 | 1.246269 | 0.841735 | 0.001199 | 0.002015 | 0.003661 |
| mp_find_if_q.test | RUN | 0.169995 | 1.414127 | 1.034997 | 0.001119 | 0.003436 | 0.004626 |
| mp_reverse.test | RUN | 0.346276 | 3.833281 | 1.930399 | 0.001329 | 0.001966 | 0.003085 |
| mp_fold.test | RUN | 0.630673 | 3.215714 | 5.627095 | 0.001228 | 0.002857 | 0.003838 |
| mp_fold_q.test | RUN | 0.164637 | 1.289644 | 0.944700 | 0.001078 | 0.002867 | 0.004424 |
| mp_fold_q_sf.test | RUN | 0.143521 | 0.624681 | 0.760696 | 0.001184 | 0.002662 | 0.005286 |
| mp_reverse_fold.test | RUN | 0.293669 | 2.904649 | 1.357697 | 0.001073 | 0.002526 | 0.004058 |
| mp_reverse_fold_q.test | RUN | 0.166286 | 1.536004 | 0.983216 | 0.001128 | 0.002386 | 0.004352 |
| mp_unique.test | RUN | 0.164786 | 1.402705 | 0.967088 | 0.001103 | 0.003340 | 0.004413 |
| mp_unique_if.test | RUN | 0.295494 | 3.034602 | 1.656629 | 0.001320 | 0.002421 | 0.003688 |
| mp_unique_if_q.test | RUN | 0.263708 | 2.895939 | 1.399264 | 0.001245 | 0.002608 | 0.003789 |
| mp_all_of.test | RUN | 0.398171 | 1.885582 | 1.932812 | 0.001455 | 0.002380 | 0.006630 |
| mp_all_of_q.test | RUN | 0.140569 | 0.669922 | 0.808219 | 0.001293 | 0.002550 | 0.005187 |
| mp_any_of.test | RUN | 0.397016 | 2.135884 | 2.098641 | 0.001165 | 0.003790 | 0.003814 |
| mp_any_of_q.test | RUN | 0.149499 | 0.662123 | 0.908369 | 0.001408 | 0.002679 | 0.006580 |
| mp_none_of.test | RUN | 0.393514 | 2.269055 | 2.047892 | 0.001177 | 0.002510 | 0.004048 |
| mp_none_of_q.test | RUN | 0.145080 | 0.705602 | 0.890665 | 0.001236 | 0.002943 | 0.005398 |
| mp_replace_at.test | RUN | 0.179711 | 1.519191 | 1.180028 | 0.001268 | 0.003244 | 0.004177 |
| mp_replace_at_c.test | RUN | 0.186916 | 1.498236 | 1.101007 | 0.001137 | 0.002248 | 0.004622 |
| mp_for_each.test | RUN | 0.162735 | 1.058500 | 1.440173 | 0.001352 | 0.002432 | 0.003517 |
| mp_insert.test | RUN | 0.277450 | 2.919617 | 1.702298 | 0.001264 | 0.003772 | 0.004005 |
| mp_insert_2.test | RUN | 0.021652 | 0.077649 | 0.154596 | 0.000508 | 0.000585 | 0.003840 |
| mp_erase.test | RUN | 0.309010 | 3.101696 | 1.918639 | 0.001287 | 0.003201 | 0.003489 |
| mp_erase_2.test | RUN | 0.021537 | 0.071017 | 0.164982 | 0.000531 | 0.001330 | 0.006785 |
| mp_with_index.test | RUN | 0.399033 | 6.539741 | 3.964377 | 0.001722 | 0.004033 | 0.004710 |
| mp_with_index_cx.test | RUN | 0.003330 | 0.026585 | 0.066873 | 0.000525 | 0.001400 | 0.002911 |
| mp_from_sequence.test | RUN | 0.175684 | 1.597038 | 0.951435 | 0.001203 | 0.002798 | 0.002692 |
| mp_from_sequence_2.test | RUN | 0.196614 | 1.908667 | 0.997064 | 0.001436 | 0.003016 | 0.003220 |
| mp_from_sequence_3.test | RUN | 0.156845 | 0.886233 | 0.858202 | 0.001462 | 0.003468 | 0.005086 |
| mp_min_element.test | RUN | 0.151137 | 0.801847 | 0.811963 | 0.001286 | 0.004064 | 0.004014 |
| mp_min_element_2.test | RUN | 0.022250 | 0.073612 | 0.146649 | 0.000453 | 0.000852 | 0.002792 |
| mp_min_element_q.test | RUN | 0.153397 | 0.830941 | 0.915706 | 0.001267 | 0.003583 | 0.004521 |
| mp_min_element_q_2.test | RUN | 0.023963 | 0.071582 | 0.163817 | 0.000552 | 0.000945 | 0.005730 |
| mp_max_element.test | RUN | 0.152635 | 0.784165 | 0.924563 | 0.001249 | 0.002512 | 0.004240 |
| mp_max_element_2.test | RUN | 0.024052 | 0.070920 | 0.172730 | 0.000504 | 0.001188 | 0.004493 |
| mp_max_element_q.test | RUN | 0.152292 | 0.795669 | 0.809786 | 0.001298 | 0.003273 | 0.003046 |
| mp_max_element_q_2.test | RUN | 0.022651 | 0.064234 | 0.146534 | 0.000513 | 0.000672 | 0.002140 |
| mp_nth_element.test | RUN | 0.164914 | 1.105356 | 0.895111 | 0.001295 | 0.002689 | 0.003036 |
| mp_nth_element_q.test | RUN | 0.169725 | 1.086914 | 0.844023 | 0.001216 | 0.002366 | 0.003590 |
| mp_back.test | RUN | 0.163828 | 0.931815 | 0.764372 | 0.001276 | 0.003069 | 0.004216 |
| mp_back_2.test | RUN | 0.021825 | 0.069821 | 0.116303 | 0.000465 | 0.000754 | 0.003302 |
| mp_pop_back.test | RUN | 0.478360 | 5.961351 | 1.772910 | 0.001264 | 0.002698 | 0.003980 |
| mp_pop_back_2.test | RUN | 0.023631 | 0.066125 | 0.162042 | 0.000524 | 0.001077 | 0.004034 |
| mp_flatten.test | RUN | 0.192175 | 2.063220 | 1.150591 | 0.001197 | 0.002815 | 0.002745 |
| mp_rotate_left.test | RUN | 0.188004 | 2.141280 | 1.119632 | 0.001821 | 0.002347 | 0.002770 |
| mp_rotate_right.test | RUN | 0.195219 | 2.137986 | 1.134280 | 0.001238 | 0.002488 | 0.003169 |
| mp_power_set.test | RUN | 0.192455 | 2.132873 | 1.172911 | 0.001976 | 0.003013 | 0.004158 |
| mp_partial_sum.test | RUN | 0.260636 | 2.758267 | 1.335630 | 0.001618 | 0.003514 | 0.005436 |
| mp_iterate.test | RUN | 0.164952 | 0.861176 | 0.902190 | 0.001764 | 0.003202 | 0.003039 |
| mp_pairwise_fold.test | RUN | 0.197741 | 1.943793 | 1.183102 | 0.001186 | 0.003258 | 0.004513 |
| mp_pairwise_fold_q.test | RUN | 0.161520 | 0.579354 | 0.798098 | 0.001417 | 0.002710 | 0.004093 |
| mp_sliding_fold.test | RUN | 0.375276 | 4.206676 | 2.452203 | 0.001368 | 0.003369 | 0.004523 |
| mp_sliding_fold_q.test | RUN | 0.381160 | 4.234586 | 2.437556 | 0.001281 | 0.003484 | 0.002940 |
| mp_intersperse.test | RUN | 0.175413 | 1.407850 | 1.104769 | 0.001314 | 0.002745 | 0.004168 |
| mp_split.test | RUN | 0.264566 | 3.024027 | 1.499098 | 0.001231 | 0.002685 | 0.002953 |
| mp_join.test | RUN | 0.203834 | 2.900743 | 1.386526 | 0.001289 | 0.002224 | 0.003409 |
| integral.test | RUN | 0.152340 | 1.051724 | 0.840601 | 0.001082 | 0.002510 | 0.005515 |
| mp_value.test | RUN | 0.009686 | 0.041255 | 0.100434 | 0.000580 | 0.001012 | 0.003109 |
| mp_identity.test | RUN | 0.151912 | 0.935759 | 0.781835 | 0.001320 | 0.003152 | 0.003394 |
| mp_inherit.test | RUN | 0.139830 | 0.665045 | 0.727050 | 0.001651 | 0.003198 | 0.005080 |
| mp_if.test | RUN | 0.141528 | 0.763834 | 0.731837 | 0.001382 | 0.002797 | 0.004491 |
| mp_if_sf.test | RUN | 0.140658 | 0.575538 | 0.736093 | 0.001095 | 0.003013 | 0.002410 |
| mp_eval_if.test | RUN | 0.146311 | 0.835620 | 0.798043 | 0.001228 | 0.002333 | 0.002310 |
| mp_eval_if_sf.test | RUN | 0.135704 | 0.613591 | 0.672139 | 0.001200 | 0.003384 | 0.002288 |
| mp_valid.test | RUN | 0.131585 | 0.638832 | 0.662540 | 0.001413 | 0.004743 | 0.002481 |
| mp_defer.test | RUN | 0.149996 | 1.047134 | 0.764906 | 0.001140 | 0.003250 | 0.004753 |
| mp_quote.test | RUN | 0.150471 | 1.050075 | 0.764859 | 0.001263 | 0.004022 | 0.003186 |
| mp_invoke_q.test | RUN | 0.168373 | 1.373638 | 0.910643 | 0.001141 | 0.003096 | 0.006850 |
| mp_invoke_q_sf.test | RUN | 0.134343 | 0.603631 | 0.667230 | 0.001105 | 0.001462 | 0.004181 |
| mp_quote_trait.test | RUN | 0.152097 | 1.158375 | 0.835801 | 0.001158 | 0.002776 | 0.003585 |
| mp_cond.test | RUN | 0.140425 | 0.679471 | 0.748332 | 0.001192 | 0.001960 | 0.002629 |
| mp_cond_sf.test | RUN | 0.138094 | 0.601271 | 0.741612 | 0.001149 | 0.002206 | 0.003949 |
| mp_not_fn.test | RUN | 0.135937 | 0.603673 | 0.728173 | 0.001161 | 0.003783 | 0.003918 |
| mp_eval_if_not.test | RUN | 0.150933 | 0.825669 | 0.728602 | 0.001197 | 0.003024 | 0.003373 |
| mp_eval_or.test | RUN | 0.143550 | 0.487324 | 0.691957 | 0.001167 | 0.002779 | 0.002931 |
| mp_compose.test | RUN | 0.154751 | 1.371298 | 0.894548 | 0.001179 | 0.002496 | 0.003910 |
| mp_valid_and_true.test | RUN | 0.138934 | 0.712751 | 0.732660 | 0.001132 | 0.002460 | 0.003294 |
| mp_compose_sf.test | COMPILE | 0.033156 | 0.090196 | 0.221287 | — | — | — |
| integer_sequence.test | RUN | 0.169901 | 1.405810 | 0.977130 | 0.001067 | 0.003391 | 0.004060 |
| tuple_for_each.test | RUN | 0.139535 | 0.544813 | 0.751910 | 0.001258 | 0.002068 | 0.002941 |
| tuple_for_each_cx.test | COMPILE | 0.024959 | 0.076944 | 0.140843 | — | — | — |
| tuple_apply.test | RUN | 0.141299 | 0.528493 | 0.744832 | 0.001155 | 0.002832 | 0.002953 |
| tuple_apply_cx.test | COMPILE | 0.037852 | 0.115421 | 0.209601 | — | — | — |
| construct_from_tuple.test | RUN | 0.142626 | 0.581069 | 0.838434 | 0.001197 | 0.003430 | 0.002480 |
| construct_from_tuple_cx.test | COMPILE | 0.039487 | 0.115463 | 0.212350 | — | — | — |
| tuple_transform.test | RUN | 0.225874 | 1.173530 | 1.485799 | 0.001309 | 0.003250 | 0.003046 |
| tuple_transform_2.test | RUN | 0.197765 | 0.871294 | 1.353828 | 0.001290 | 0.002414 | 0.001973 |
| tuple_transform_cx.test | COMPILE | 0.032963 | 0.103679 | 0.208939 | — | — | — |
| mp_set_contains.test | RUN | 0.146776 | 0.690911 | 0.667630 | 0.001152 | 0.002720 | 0.003679 |
| mp_set_push_back.test | RUN | 0.194004 | 2.059590 | 1.087428 | 0.001949 | 0.003145 | 0.003868 |
| mp_set_push_front.test | RUN | 0.253072 | 2.554802 | 1.247794 | 0.001382 | 0.002941 | 0.004064 |
| mp_is_set.test | RUN | 0.151492 | 0.677080 | 0.682558 | 0.001246 | 0.002709 | 0.003189 |
| mp_set_union.test | RUN | 0.187458 | 1.817314 | 1.075376 | 0.001134 | 0.003097 | 0.002443 |
| mp_set_union_sf.test | RUN | 0.140688 | 0.574776 | 0.631836 | 0.001210 | 0.003016 | 0.002630 |
| mp_set_difference.test | RUN | 0.168560 | 1.454674 | 0.923087 | 0.001170 | 0.003075 | 0.003300 |
| mp_set_difference_sf.test | RUN | 0.136437 | 0.584579 | 0.610478 | 0.001250 | 0.003471 | 0.002476 |
| mp_set_intersection.test | RUN | 0.165962 | 1.447877 | 0.888546 | 0.001168 | 0.003409 | 0.003741 |
| mp_set_intersection_sf.test | RUN | 0.140952 | 0.572693 | 0.656485 | 0.001134 | 0.002959 | 0.002495 |
| mp_all.test | RUN | 0.143586 | 0.708716 | 0.641605 | 0.001342 | 0.003100 | 0.002306 |
| mp_all_2.test | RUN | 0.404578 | 1.916294 | 1.392341 | 0.001281 | 0.003042 | 0.001593 |
| mp_and.test | RUN | 0.144838 | 0.750843 | 0.539005 | 0.001340 | 0.003036 | 0.003135 |
| mp_any.test | RUN | 0.139925 | 0.760517 | 0.581390 | 0.001285 | 0.003340 | 0.001799 |
| mp_any_2.test | RUN | 0.402275 | 1.928006 | 1.231499 | 0.001517 | 0.003235 | 0.001598 |
| mp_or.test | RUN | 0.143834 | 0.734658 | 0.523463 | 0.001341 | 0.002261 | 0.001853 |
| mp_same.test | RUN | 0.279694 | 1.414823 | 0.782268 | 0.001512 | 0.002487 | 0.001318 |
| mp_plus.test | RUN | 0.147618 | 0.836031 | 0.595919 | 0.001680 | 0.003169 | 0.001428 |
| mp_less.test | RUN | 0.163992 | 0.693156 | 0.526047 | 0.001194 | 0.002340 | 0.001592 |
| mp_min.test | RUN | 0.152953 | 0.695011 | 0.505595 | 0.001392 | 0.002358 | 0.001742 |
| mp_max.test | RUN | 0.145119 | 0.718363 | 0.518627 | 0.001249 | 0.003228 | 0.001614 |
| mp_similar.test | RUN | 0.136473 | 0.694306 | 0.514371 | 0.001285 | 0.002791 | 0.001870 |
| mp_map_find.test | RUN | 0.170204 | 1.324867 | 0.709657 | 0.001179 | 0.002478 | 0.002516 |
| mp_map_find_2.test | RUN | 0.150554 | 0.567160 | 0.667822 | 0.001644 | 0.002718 | 0.002566 |
| mp_map_find_3.test | RUN | 0.147702 | 0.536720 | 0.705380 | 0.001868 | 0.002556 | 0.003271 |
| mp_map_find_4.test | RUN | 0.145316 | 0.508636 | 0.658528 | 0.001752 | 0.002563 | 0.001571 |
| mp_map_contains.test | RUN | 0.191803 | 0.753264 | 0.632448 | 0.001274 | 0.015575 | 0.002406 |
| mp_map_insert.test | RUN | 0.206106 | 2.902584 | 1.061039 | 0.002136 | 0.002265 | 0.003106 |
| mp_map_replace.test | RUN | 0.276666 | 3.400031 | 1.225641 | 0.001193 | 0.004122 | 0.002233 |
| mp_map_erase.test | RUN | 0.192421 | 2.463174 | 1.002083 | 0.001116 | 0.002607 | 0.002638 |
| mp_map_update.test | RUN | 0.171532 | 1.395350 | 0.805352 | 0.001246 | 0.002808 | 0.001898 |
| mp_map_update_q.test | RUN | 0.176567 | 1.368227 | 0.788429 | 0.001300 | 0.003429 | 0.002516 |
| mp_map_keys.test | RUN | 0.167927 | 1.208405 | 0.746877 | 0.001237 | 0.002943 | 0.001860 |
| mp_is_map.test | RUN | 0.154431 | 0.744040 | 0.598655 | 0.001258 | 0.002335 | 0.002302 |
| mp_bind.test | RUN | 0.188852 | 2.141740 | 0.897361 | 0.001331 | 0.001626 | 0.002402 |
| mp_bind_q.test | RUN | 0.167513 | 1.300520 | 0.745733 | 0.001278 | 0.002592 | 0.004450 |
| mp_bind_front.test | RUN | 0.170359 | 1.408962 | 0.723513 | 0.001249 | 0.001960 | 0.002240 |
| mp_bind_back.test | RUN | 0.161674 | 1.438908 | 0.720055 | 0.002072 | 0.002898 | 0.002610 |
| mp_lambda.test | RUN | 0.391542 | 4.742242 | 1.963467 | 0.001213 | 0.002303 | 0.001939 |
| mpl.test | RUN | 0.328564 | 1.195040 | 1.535512 | 0.001256 | 0.003509 | 0.001744 |
| mpl_list.test | RUN | 0.179972 | 0.842192 | 0.728400 | 0.001655 | 0.002569 | 0.002955 |
| mpl_tuple.test | RUN | 0.179082 | 0.856847 | 0.695037 | 0.001199 | 0.002551 | 0.001833 |
| version.test | RUN | 0.093252 | 0.329190 | 0.331464 | 0.001381 | 0.002868 | 0.001547 |
| mp11_version.test | RUN | 0.116121 | 0.369760 | 0.376421 | 0.001229 | 0.003015 | 0.001504 |
| list_version.test | RUN | 0.096845 | 0.344548 | 0.341519 | 0.001262 | 0.003394 | 0.001388 |
| algorithm_version.test | RUN | 0.105938 | 0.384961 | 0.352684 | 0.001064 | 0.002552 | 0.001765 |
| integral_version.test | RUN | 0.088339 | 0.337805 | 0.313773 | 0.001886 | 0.002910 | 0.002010 |
| utility_version.test | RUN | 0.095484 | 0.320407 | 0.315784 | 0.001294 | 0.002872 | 0.001890 |
| function_version.test | RUN | 0.095545 | 0.345190 | 0.370471 | 0.001090 | 0.002829 | 0.002127 |
| map_version.test | RUN | 0.103090 | 0.356379 | 0.378111 | 0.001189 | 0.003902 | 0.001424 |
| set_version.test | RUN | 0.098485 | 0.349908 | 0.358523 | 0.001514 | 0.003111 | 0.001645 |
| bind_version.test | RUN | 0.103284 | 0.442921 | 0.372645 | 0.000973 | 0.002769 | 0.001276 |
| integer_sequence_version.test | RUN | 0.088165 | 0.380769 | 0.282411 | 0.001238 | 0.003474 | 0.001326 |
| tuple_version.test | RUN | 0.108936 | 0.410978 | 0.272231 | 0.000950 | 0.002826 | 0.001279 |
| mpl_version.test | RUN | 0.077667 | 0.327811 | 0.331837 | 0.000929 | 0.002420 | 0.001131 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.041× | 1.022×, 1.060× | 1.006× |
| clang | 1.145×† | 1.186×, 1.105× | 0.989× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000785s | 0.000795s | 0.000782s | byte equality observed |
| bind_version.test | 10 | 0.000789s | 0.000803s | 0.000794s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000769s | 0.000797s | 0.000778s | byte equality observed |
| function_version.test | 10 | 0.000801s | 0.000812s | 0.000785s | byte equality observed |
| integer_sequence.test | 10 | 0.000787s | 0.000819s | 0.000800s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000781s | 0.000794s | 0.000810s | byte equality observed |
| integral.test | 10 | 0.000791s | 0.000818s | 0.000777s | byte equality observed |
| integral_version.test | 10 | 0.000786s | 0.000822s | 0.000779s | byte equality observed |
| list_version.test | 10 | 0.000779s | 0.000794s | 0.000793s | byte equality observed |
| map_version.test | 10 | 0.000774s | 0.000818s | 0.000827s | byte equality observed |
| mp11_version.test | 10 | 0.000775s | 0.000827s | 0.000832s | byte equality observed |
| mp_all.test | 10 | 0.000784s | 0.000830s | 0.000824s | byte equality observed |
| mp_all_2.test | 10 | 0.000775s | 0.000814s | 0.000840s | byte equality observed |
| mp_all_of.test | 10 | 0.000764s | 0.000829s | 0.000849s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000771s | 0.000842s | 0.000855s | byte equality observed |
| mp_and.test | 10 | 0.000785s | 0.000811s | 0.000838s | byte equality observed |
| mp_any.test | 10 | 0.000760s | 0.000814s | 0.000843s | byte equality observed |
| mp_any_2.test | 10 | 0.000765s | 0.000813s | 0.000853s | byte equality observed |
| mp_any_of.test | 10 | 0.000775s | 0.000822s | 0.000868s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000788s | 0.000825s | 0.000868s | byte equality observed |
| mp_append.test | 10 | 0.000795s | 0.000851s | 0.000855s | byte equality observed |
| mp_append_2.test | 10 | 0.000864s | 0.000840s | 0.000863s | byte equality observed |
| mp_append_3.test | 10 | 0.000385s | 0.000403s | 0.000835s | byte equality observed |
| mp_append_sf.test | 10 | 0.000839s | 0.000866s | 0.000828s | byte equality observed |
| mp_apply_q.test | 10 | 0.000892s | 0.000878s | 0.000854s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000868s | 0.000823s | 0.000895s | byte equality observed |
| mp_assign.test | 10 | 0.000866s | 0.000863s | 0.000866s | byte equality observed |
| mp_assign_2.test | 10 | 0.000392s | 0.000449s | 0.000842s | byte equality observed |
| mp_at.test | 10 | 0.000829s | 0.000980s | 0.000845s | byte equality observed |
| mp_at_2.test | 10 | 0.000376s | 0.000452s | 0.000863s | byte equality observed |
| mp_at_sf.test | 10 | 0.000836s | 0.000951s | 0.000852s | byte equality observed |
| mp_back.test | 10 | 0.000840s | 0.000944s | 0.000836s | byte equality observed |
| mp_back_2.test | 10 | 0.000390s | 0.000425s | 0.000814s | byte equality observed |
| mp_bind.test | 10 | 0.000840s | 0.000911s | 0.000812s | byte equality observed |
| mp_bind_back.test | 10 | 0.000853s | 0.000890s | 0.000832s | byte equality observed |
| mp_bind_front.test | 10 | 0.000845s | 0.000903s | 0.000829s | byte equality observed |
| mp_bind_q.test | 10 | 0.000849s | 0.000900s | 0.000808s | byte equality observed |
| mp_clear.test | 10 | 0.000844s | 0.000899s | 0.000807s | byte equality observed |
| mp_clear_2.test | 10 | 0.000389s | 0.000416s | 0.000801s | byte equality observed |
| mp_compose.test | 10 | 0.000843s | 0.000896s | 0.000833s | byte equality observed |
| mp_cond.test | 10 | 0.000820s | 0.000905s | 0.000834s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000835s | 0.000882s | 0.000856s | byte equality observed |
| mp_contains.test | 10 | 0.000850s | 0.000881s | 0.000843s | byte equality observed |
| mp_copy_if.test | 10 | 0.000841s | 0.000894s | 0.000824s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000859s | 0.000909s | 0.000836s | byte equality observed |
| mp_count.test | 10 | 0.000864s | 0.000910s | 0.000861s | byte equality observed |
| mp_count_if.test | 10 | 0.000873s | 0.000875s | 0.000836s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000840s | 0.000915s | 0.000834s | byte equality observed |
| mp_defer.test | 10 | 0.000839s | 0.000904s | 0.000848s | byte equality observed |
| mp_drop.test | 10 | 0.000840s | 0.000902s | 0.000845s | byte equality observed |
| mp_drop_2.test | 10 | 0.000381s | 0.000406s | 0.000785s | byte equality observed |
| mp_empty.test | 10 | 0.000851s | 0.000914s | 0.000795s | byte equality observed |
| mp_empty_2.test | 10 | 0.000377s | 0.000426s | 0.000791s | byte equality observed |
| mp_erase.test | 10 | 0.000846s | 0.000862s | 0.000810s | byte equality observed |
| mp_erase_2.test | 10 | 0.000388s | 0.000421s | 0.000804s | byte equality observed |
| mp_eval_if.test | 10 | 0.000842s | 0.000900s | 0.000839s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000843s | 0.000892s | 0.000832s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000865s | 0.000881s | 0.000814s | byte equality observed |
| mp_eval_or.test | 10 | 0.000858s | 0.000870s | 0.000851s | byte equality observed |
| mp_fill.test | 10 | 0.000849s | 0.000901s | 0.000862s | byte equality observed |
| mp_fill_2.test | 10 | 0.000397s | 0.000426s | 0.000823s | byte equality observed |
| mp_filter.test | 10 | 0.000852s | 0.000893s | 0.000816s | byte equality observed |
| mp_find.test | 10 | 0.000837s | 0.000914s | 0.000840s | byte equality observed |
| mp_find_if.test | 10 | 0.000866s | 0.000891s | 0.000794s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000846s | 0.000868s | 0.000837s | byte equality observed |
| mp_flatten.test | 10 | 0.000860s | 0.000899s | 0.000852s | byte equality observed |
| mp_fold.test | 10 | 0.000881s | 0.000932s | 0.000834s | byte equality observed |
| mp_fold_q.test | 10 | 0.000850s | 0.000919s | 0.000845s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000837s | 0.000935s | 0.000863s | byte equality observed |
| mp_for_each.test | 10 | 0.000847s | 0.000880s | 0.000853s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000845s | 0.000896s | 0.000835s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000872s | 0.000905s | 0.000850s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000866s | 0.000912s | 0.000842s | byte equality observed |
| mp_front.test | 10 | 0.000826s | 0.000928s | 0.000830s | byte equality observed |
| mp_front_2.test | 10 | 0.000387s | 0.000421s | 0.000818s | byte equality observed |
| mp_identity.test | 10 | 0.000874s | 0.000936s | 0.000817s | byte equality observed |
| mp_if.test | 10 | 0.000860s | 0.000929s | 0.000837s | byte equality observed |
| mp_if_sf.test | 10 | 0.000840s | 0.000935s | 0.000833s | byte equality observed |
| mp_inherit.test | 10 | 0.000850s | 0.000944s | 0.000855s | byte equality observed |
| mp_insert.test | 10 | 0.000865s | 0.000929s | 0.000820s | byte equality observed |
| mp_insert_2.test | 10 | 0.000399s | 0.000441s | 0.000801s | byte equality observed |
| mp_intersperse.test | 10 | 0.000857s | 0.000909s | 0.000823s | byte equality observed |
| mp_invoke_q.test | 10 | 0.000860s | 0.000928s | 0.000839s | byte equality observed |
| mp_invoke_q_sf.test | 5 | 0.000869s | 0.000876s | 0.000856s | byte equality observed |
| mp_iota.test | 10 | 0.000887s | 0.000907s | 0.000845s | byte equality observed |
| mp_iota_2.test | 10 | 0.000843s | 0.000946s | 0.000862s | byte equality observed |
| mp_is_list.test | 10 | 0.000857s | 0.000920s | 0.000805s | byte equality observed |
| mp_is_map.test | 10 | 0.000850s | 0.000903s | 0.000807s | byte equality observed |
| mp_is_set.test | 10 | 0.000848s | 0.000887s | 0.000800s | byte equality observed |
| mp_is_value_list.test | 10 | 0.000852s | 0.000920s | 0.000809s | byte equality observed |
| mp_iterate.test | 10 | 0.000870s | 0.000904s | 0.000834s | byte equality observed |
| mp_join.test | 10 | 0.000883s | 0.000910s | 0.000839s | byte equality observed |
| mp_lambda.test | 10 | 0.000885s | 0.000920s | 0.000822s | byte equality observed |
| mp_less.test | 10 | 0.000869s | 0.000887s | 0.000830s | byte equality observed |
| mp_list_c.test | 10 | 0.000856s | 0.000906s | 0.000801s | byte equality observed |
| mp_list_v.test | 10 | 0.000397s | 0.000431s | 0.000789s | byte equality observed |
| mp_map_contains.test | 10 | 0.000883s | 0.000904s | 0.000796s | byte equality observed |
| mp_map_erase.test | 10 | 0.000868s | 0.000924s | 0.000821s | byte equality observed |
| mp_map_find.test | 10 | 0.000854s | 0.000918s | 0.000818s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000850s | 0.000890s | 0.000803s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000840s | 0.000856s | 0.000792s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000845s | 0.000875s | 0.000821s | byte equality observed |
| mp_map_insert.test | 10 | 0.000883s | 0.000935s | 0.000799s | byte equality observed |
| mp_map_keys.test | 10 | 0.000855s | 0.000921s | 0.000831s | byte equality observed |
| mp_map_replace.test | 10 | 0.000867s | 0.000931s | 0.000846s | byte equality observed |
| mp_map_update.test | 10 | 0.000876s | 0.000928s | 0.000842s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000868s | 0.000914s | 0.000817s | byte equality observed |
| mp_max.test | 10 | 0.000872s | 0.000928s | 0.000807s | byte equality observed |
| mp_max_element.test | 10 | 0.000861s | 0.000925s | 0.000841s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000392s | 0.000441s | 0.000846s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000836s | 0.000964s | 0.000818s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000395s | 0.000431s | 0.000802s | byte equality observed |
| mp_min.test | 10 | 0.000843s | 0.000900s | 0.000846s | byte equality observed |
| mp_min_element.test | 10 | 0.000852s | 0.000910s | 0.000854s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000391s | 0.000406s | 0.000850s | byte equality observed |
| mp_min_element_q.test | 10 | 0.000852s | 0.000907s | 0.000829s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000387s | 0.000434s | 0.000821s | byte equality observed |
| mp_none_of.test | 10 | 0.000855s | 0.000882s | 0.000828s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000860s | 0.000890s | 0.000834s | byte equality observed |
| mp_not_fn.test | 10 | 0.000861s | 0.000919s | 0.000811s | byte equality observed |
| mp_nth_element.test | 10 | 0.000862s | 0.000910s | 0.000839s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000840s | 0.000877s | 0.000860s | byte equality observed |
| mp_or.test | 10 | 0.000841s | 0.000885s | 0.000866s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000859s | 0.000923s | 0.000874s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000874s | 0.000909s | 0.000861s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000884s | 0.000957s | 0.000829s | byte equality observed |
| mp_partition.test | 10 | 0.000874s | 0.000932s | 0.000828s | byte equality observed |
| mp_partition_q.test | 10 | 0.000867s | 0.000952s | 0.000851s | byte equality observed |
| mp_plus.test | 10 | 0.000873s | 0.000897s | 0.000845s | byte equality observed |
| mp_pop_back.test | 10 | 0.000869s | 0.000974s | 0.000842s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000391s | 0.000436s | 0.000825s | byte equality observed |
| mp_pop_front.test | 10 | 0.000858s | 0.000941s | 0.000823s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000392s | 0.000434s | 0.000812s | byte equality observed |
| mp_power_set.test | 10 | 0.000856s | 0.000909s | 0.000825s | byte equality observed |
| mp_product.test | 10 | 0.000843s | 0.000922s | 0.000808s | byte equality observed |
| mp_push_back.test | 10 | 0.000829s | 0.000916s | 0.000801s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000376s | 0.000444s | 0.000813s | byte equality observed |
| mp_push_front.test | 10 | 0.000849s | 0.000959s | 0.000830s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000387s | 0.000452s | 0.000843s | byte equality observed |
| mp_quote.test | 10 | 0.000861s | 0.000913s | 0.000822s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000846s | 0.000921s | 0.000797s | byte equality observed |
| mp_remove.test | 10 | 0.000851s | 0.000912s | 0.000834s | byte equality observed |
| mp_remove_if.test | 10 | 0.000844s | 0.000922s | 0.000798s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000848s | 0.000909s | 0.000821s | byte equality observed |
| mp_rename.test | 10 | 0.000836s | 0.000928s | 0.000834s | byte equality observed |
| mp_rename_2.test | 10 | 0.000390s | 0.000427s | 0.000817s | byte equality observed |
| mp_rename_v.test | 10 | 0.000390s | 0.000434s | 0.000773s | byte equality observed |
| mp_repeat.test | 10 | 0.000869s | 0.000960s | 0.000817s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000389s | 0.000432s | 0.000800s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000835s | 0.000932s | 0.000831s | byte equality observed |
| mp_replace.test | 10 | 0.000828s | 0.000978s | 0.000826s | byte equality observed |
| mp_replace_at.test | 10 | 0.000844s | 0.000902s | 0.000828s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000840s | 0.000924s | 0.000832s | byte equality observed |
| mp_replace_front.test | 10 | 0.000840s | 0.000916s | 0.000829s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000387s | 0.000443s | 0.000827s | byte equality observed |
| mp_replace_if.test | 10 | 0.000838s | 0.000906s | 0.000865s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000822s | 0.000890s | 0.000847s | byte equality observed |
| mp_replace_second.test | 10 | 0.000869s | 0.000956s | 0.000820s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000400s | 0.000440s | 0.000804s | byte equality observed |
| mp_replace_third.test | 10 | 0.000843s | 0.000936s | 0.000848s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000393s | 0.000436s | 0.000819s | byte equality observed |
| mp_reverse.test | 10 | 0.000868s | 0.000922s | 0.000824s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000858s | 0.000956s | 0.000827s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000859s | 0.000889s | 0.000838s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000844s | 0.000936s | 0.000848s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000861s | 0.000924s | 0.000864s | byte equality observed |
| mp_same.test | 10 | 0.000859s | 0.000911s | 0.000830s | byte equality observed |
| mp_second.test | 10 | 0.000834s | 0.000890s | 0.000827s | byte equality observed |
| mp_second_2.test | 10 | 0.000397s | 0.000428s | 0.000789s | byte equality observed |
| mp_set_contains.test | 10 | 0.000863s | 0.000899s | 0.000836s | byte equality observed |
| mp_set_difference.test | 10 | 0.000852s | 0.000942s | 0.000868s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000832s | 0.000921s | 0.000848s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000840s | 0.000923s | 0.000862s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000838s | 0.000896s | 0.000838s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000844s | 0.000921s | 0.000843s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000831s | 0.000885s | 0.000832s | byte equality observed |
| mp_set_union.test | 10 | 0.000845s | 0.000937s | 0.000839s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000829s | 0.000910s | 0.000808s | byte equality observed |
| mp_similar.test | 10 | 0.000840s | 0.000904s | 0.000853s | byte equality observed |
| mp_size.test | 10 | 0.000845s | 0.000875s | 0.000802s | byte equality observed |
| mp_size_2.test | 10 | 0.000390s | 0.000396s | 0.000825s | byte equality observed |
| mp_slice.test | 10 | 0.000851s | 0.000891s | 0.000823s | byte equality observed |
| mp_slice_2.test | 10 | 0.000393s | 0.000418s | 0.000796s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000865s | 0.000925s | 0.000803s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.000876s | 0.000885s | 0.000821s | byte equality observed |
| mp_sort.test | 10 | 0.000862s | 0.000882s | 0.000818s | byte equality observed |
| mp_sort_q.test | 10 | 0.000858s | 0.000891s | 0.000831s | byte equality observed |
| mp_split.test | 10 | 0.000845s | 0.000897s | 0.000832s | byte equality observed |
| mp_starts_with.test | 10 | 0.000836s | 0.000887s | 0.000821s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000855s | 0.000896s | 0.000836s | byte equality observed |
| mp_take.test | 10 | 0.000871s | 0.000897s | 0.000817s | byte equality observed |
| mp_take_2.test | 10 | 0.000402s | 0.000402s | 0.000790s | byte equality observed |
| mp_third.test | 10 | 0.000845s | 0.000916s | 0.000803s | byte equality observed |
| mp_third_2.test | 10 | 0.000390s | 0.000423s | 0.000783s | byte equality observed |
| mp_transform.test | 10 | 0.000848s | 0.000936s | 0.000795s | byte equality observed |
| mp_transform_2.test | 10 | 0.000824s | 0.000904s | 0.000795s | byte equality observed |
| mp_transform_front.test | 10 | 0.000850s | 0.000918s | 0.000804s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000388s | 0.000430s | 0.000814s | byte equality observed |
| mp_transform_if.test | 10 | 0.000864s | 0.000913s | 0.000841s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000842s | 0.000924s | 0.000879s | byte equality observed |
| mp_transform_q.test | 10 | 0.000852s | 0.000914s | 0.000867s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000850s | 0.000898s | 0.000837s | byte equality observed |
| mp_transform_second.test | 10 | 0.000863s | 0.000910s | 0.000847s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000394s | 0.000430s | 0.000825s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000846s | 0.000888s | 0.000837s | byte equality observed |
| mp_transform_third.test | 10 | 0.000825s | 0.000921s | 0.000834s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000390s | 0.000430s | 0.000805s | byte equality observed |
| mp_unique.test | 10 | 0.000846s | 0.000910s | 0.000840s | byte equality observed |
| mp_unique_if.test | 10 | 0.000882s | 0.000941s | 0.000847s | byte equality observed |
| mp_unique_if_q.test | 10 | 0.000849s | 0.000937s | 0.000848s | byte equality observed |
| mp_valid.test | 10 | 0.000838s | 0.000968s | 0.000857s | byte equality observed |
| mp_valid_and_true.test | 10 | 0.000839s | 0.000904s | 0.000872s | byte equality observed |
| mp_value.test | 10 | 0.000384s | 0.000424s | 0.000816s | byte equality observed |
| mp_with_index.test | 10 | 0.001175s | 0.001257s | 0.001052s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000404s | 0.000426s | 0.000808s | byte equality observed |
| mpl.test | 10 | 0.000845s | 0.000923s | 0.000834s | byte equality observed |
| mpl_list.test | 10 | 0.000861s | 0.000936s | 0.000868s | byte equality observed |
| mpl_tuple.test | 10 | 0.000862s | 0.000933s | 0.000837s | byte equality observed |
| mpl_version.test | 10 | 0.000853s | 0.000926s | 0.000838s | byte equality observed |
| set_version.test | 10 | 0.000865s | 0.000914s | 0.000821s | byte equality observed |
| tuple_apply.test | 10 | 0.000848s | 0.000910s | 0.000816s | byte equality observed |
| tuple_for_each.test | 10 | 0.000821s | 0.000900s | 0.000853s | byte equality observed |
| tuple_transform.test | 10 | 0.000860s | 0.000927s | 0.000837s | byte equality observed |
| tuple_transform_2.test | 10 | 0.000857s | 0.000911s | 0.000835s | byte equality observed |
| tuple_version.test | 10 | 0.000874s | 0.000895s | 0.000871s | byte equality observed |
| utility_version.test | 10 | 0.000856s | 0.000893s | 0.000831s | byte equality observed |
| version.test | 10 | 0.000836s | 0.000887s | 0.000810s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
