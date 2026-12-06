# libs/mp11/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| mp11.test | COMPILE | 0.029302 | 0.056372 | 0.078003 | — | — | — |
| complex_h.test | COMPILE | 0.120464 | 0.246179 | 0.317745 | — | — | — |
| mp_size.test | RUN | 0.138188 | 0.776599 | 0.417667 | 0.003898 | 0.001642 | 0.001425 |
| mp_size_2.test | RUN | 0.013174 | 0.030021 | 0.037800 | 0.000624 | 0.000745 | 0.001483 |
| mp_empty.test | RUN | 0.149355 | 0.490334 | 0.379444 | 0.001686 | 0.001788 | 0.001486 |
| mp_empty_2.test | RUN | 0.017325 | 0.031234 | 0.043047 | 0.000614 | 0.000665 | 0.001432 |
| mp_assign.test | RUN | 0.217346 | 1.005274 | 0.526156 | 0.001460 | 0.001647 | 0.001417 |
| mp_assign_2.test | RUN | 0.014112 | 0.030844 | 0.038839 | 0.000641 | 0.000793 | 0.001207 |
| mp_clear.test | RUN | 0.137213 | 0.447955 | 0.403223 | 0.001617 | 0.001602 | 0.001422 |
| mp_clear_2.test | RUN | 0.013508 | 0.032126 | 0.041649 | 0.000543 | 0.000737 | 0.001577 |
| mp_front.test | RUN | 0.149686 | 0.689172 | 0.425686 | 0.001774 | 0.001770 | 0.001512 |
| mp_front_2.test | RUN | 0.014339 | 0.030530 | 0.044127 | 0.000770 | 0.000771 | 0.001358 |
| mp_pop_front.test | RUN | 0.149810 | 0.737423 | 0.433448 | 0.001780 | 0.001483 | 0.001368 |
| mp_pop_front_2.test | RUN | 0.013654 | 0.030862 | 0.041487 | 0.000738 | 0.000827 | 0.001565 |
| mp_second.test | RUN | 0.142845 | 0.480312 | 0.421833 | 0.001294 | 0.001604 | 0.001416 |
| mp_second_2.test | RUN | 0.013641 | 0.030787 | 0.043218 | 0.000725 | 0.000568 | 0.001513 |
| mp_third.test | RUN | 0.133703 | 0.435078 | 0.396932 | 0.001446 | 0.001632 | 0.001465 |
| mp_third_2.test | RUN | 0.014571 | 0.031324 | 0.040464 | 0.000578 | 0.000758 | 0.001230 |
| mp_push_front.test | RUN | 0.173337 | 1.557403 | 0.726638 | 0.001512 | 0.001811 | 0.001516 |
| mp_push_front_2.test | RUN | 0.013524 | 0.030753 | 0.042952 | 0.000695 | 0.000702 | 0.001346 |
| mp_push_back.test | RUN | 0.181644 | 1.555076 | 0.694680 | 0.001466 | 0.001771 | 0.001435 |
| mp_push_back_2.test | RUN | 0.013948 | 0.032181 | 0.042135 | 0.000721 | 0.000797 | 0.001595 |
| mp_rename.test | RUN | 0.158660 | 1.437946 | 0.636428 | 0.001716 | 0.001808 | 0.001702 |
| mp_rename_2.test | RUN | 0.013886 | 0.031584 | 0.042710 | 0.000619 | 0.000802 | 0.001522 |
| mp_append.test | RUN | 0.168469 | 1.619372 | 0.676330 | 0.001633 | 0.001578 | 0.001497 |
| mp_append_2.test | RUN | 0.332958 | 3.651750 | 0.912157 | 0.001835 | 0.001842 | 0.002267 |
| mp_append_3.test | RUN | 0.013133 | 0.029383 | 0.042578 | 0.000643 | 0.000760 | 0.001469 |
| mp_append_sf.test | RUN | 0.141611 | 0.388915 | 0.372578 | 0.001622 | 0.001818 | 0.001340 |
| mp_replace_front.test | RUN | 0.170816 | 1.145154 | 0.568648 | 0.001619 | 0.001580 | 0.001356 |
| mp_replace_front_2.test | RUN | 0.014168 | 0.031320 | 0.038623 | 0.000769 | 0.000794 | 0.001418 |
| mp_replace_second.test | RUN | 0.155808 | 0.755416 | 0.527503 | 0.001678 | 0.001764 | 0.001602 |
| mp_replace_second_2.test | RUN | 0.014224 | 0.031184 | 0.048409 | 0.000581 | 0.000771 | 0.001449 |
| mp_replace_third.test | RUN | 0.155786 | 0.619225 | 0.468591 | 0.001571 | 0.001830 | 0.001612 |
| mp_replace_third_2.test | RUN | 0.014803 | 0.030676 | 0.039843 | 0.000554 | 0.000748 | 0.001475 |
| mp_apply_q.test | RUN | 0.163542 | 1.424485 | 0.594519 | 0.001671 | 0.001708 | 0.001600 |
| mp_apply_q_sf.test | RUN | 0.132153 | 0.422375 | 0.373581 | 0.001553 | 0.001794 | 0.001320 |
| mp_is_list.test | RUN | 0.136228 | 0.500091 | 0.410856 | 0.001499 | 0.001879 | 0.001509 |
| mp_list_c.test | RUN | 0.141510 | 0.601702 | 0.425673 | 0.001617 | 0.001792 | 0.001428 |
| mp_transform_front.test | RUN | 0.147716 | 1.149950 | 0.530921 | 0.001482 | 0.001458 | 0.001479 |
| mp_transform_front_2.test | RUN | 0.012806 | 0.030126 | 0.040403 | 0.000729 | 0.000800 | 0.001423 |
| mp_transform_second.test | RUN | 0.148347 | 0.992349 | 0.489973 | 0.001237 | 0.001624 | 0.001632 |
| mp_transform_second_2.test | RUN | 0.014133 | 0.030849 | 0.039195 | 0.000558 | 0.000750 | 0.001538 |
| mp_transform_third.test | RUN | 0.155106 | 0.755993 | 0.412749 | 0.001455 | 0.001853 | 0.001490 |
| mp_transform_third_2.test | RUN | 0.013378 | 0.030350 | 0.042030 | 0.000584 | 0.000719 | 0.001489 |
| mp_list_v.test | RUN | 0.014068 | 0.029613 | 0.038560 | 0.000529 | 0.000688 | 0.001187 |
| mp_rename_v.test | RUN | 0.013777 | 0.028835 | 0.041751 | 0.000518 | 0.000550 | 0.001375 |
| mp_is_value_list.test | RUN | 0.127611 | 0.304034 | 0.355745 | 0.001689 | 0.001591 | 0.001347 |
| mp_transform.test | RUN | 0.278726 | 2.378993 | 1.144133 | 0.001757 | 0.001768 | 0.001557 |
| mp_transform_2.test | RUN | 0.128406 | 0.263984 | 0.330334 | 0.001605 | 0.001800 | 0.001464 |
| mp_transform_q.test | RUN | 0.269808 | 2.288160 | 1.106328 | 0.001800 | 0.001865 | 0.001533 |
| mp_transform_q_2.test | RUN | 0.294789 | 0.712535 | 1.444054 | 0.001814 | 0.001568 | 0.001428 |
| mp_transform_sf.test | RUN | 0.136510 | 0.414578 | 0.404805 | 0.001878 | 0.001740 | 0.001455 |
| mp_transform_if.test | RUN | 0.173559 | 1.134845 | 0.582841 | 0.001776 | 0.001816 | 0.001421 |
| mp_transform_if_q.test | RUN | 0.177266 | 1.136412 | 0.601172 | 0.001472 | 0.001536 | 0.001397 |
| mp_filter.test | RUN | 0.153604 | 0.668848 | 0.443943 | 0.001583 | 0.001545 | 0.001398 |
| mp_fill.test | RUN | 0.150407 | 0.515127 | 0.426632 | 0.001436 | 0.001662 | 0.001577 |
| mp_fill_2.test | RUN | 0.023808 | 0.044426 | 0.059452 | 0.000653 | 0.000611 | 0.001500 |
| mp_count.test | RUN | 0.299543 | 1.231962 | 0.669757 | 0.001634 | 0.001466 | 0.001581 |
| mp_count_if.test | RUN | 0.295048 | 1.273603 | 0.712187 | 0.001486 | 0.001594 | 0.001529 |
| mp_count_if_q.test | RUN | 0.156286 | 0.810796 | 0.414073 | 0.001521 | 0.001612 | 0.001470 |
| mp_contains.test | RUN | 0.152246 | 0.499780 | 0.402315 | 0.001556 | 0.001796 | 0.001499 |
| mp_starts_with.test | RUN | 0.144606 | 0.501519 | 0.402063 | 0.001491 | 0.001812 | 0.001462 |
| mp_starts_with_sf.test | RUN | 0.137908 | 0.418534 | 0.390178 | 0.001430 | 0.001791 | 0.001439 |
| mp_repeat.test | RUN | 0.196714 | 2.046965 | 0.786625 | 0.001759 | 0.001764 | 0.001540 |
| mp_repeat_2.test | RUN | 0.023815 | 0.046172 | 0.065588 | 0.000729 | 0.000819 | 0.001304 |
| mp_repeat_3.test | RUN | 0.179207 | 0.273858 | 0.383647 | 0.001470 | 0.001808 | 0.001376 |
| mp_product.test | RUN | 0.160944 | 1.224434 | 0.570061 | 0.001453 | 0.001876 | 0.001412 |
| mp_drop.test | RUN | 0.180795 | 1.571302 | 0.635479 | 0.001377 | 0.001608 | 0.001634 |
| mp_drop_2.test | RUN | 0.024177 | 0.046998 | 0.063341 | 0.000721 | 0.000825 | 0.001236 |
| mp_iota.test | RUN | 0.165505 | 1.322018 | 0.593222 | 0.001545 | 0.001684 | 0.001375 |
| mp_iota_2.test | RUN | 0.176103 | 1.594891 | 0.652474 | 0.001363 | 0.001830 | 0.001567 |
| mp_at.test | RUN | 0.145215 | 0.702042 | 0.439560 | 0.001453 | 0.001573 | 0.001527 |
| mp_at_2.test | RUN | 0.022963 | 0.045503 | 0.065567 | 0.000678 | 0.000690 | 0.001592 |
| mp_at_sf.test | RUN | 0.137604 | 0.423980 | 0.390862 | 0.001542 | 0.001863 | 0.001518 |
| mp_take.test | RUN | 0.225299 | 2.011776 | 0.769485 | 0.001647 | 0.001723 | 0.001539 |
| mp_take_2.test | RUN | 0.022877 | 0.046553 | 0.061767 | 0.000798 | 0.000772 | 0.001378 |
| mp_slice.test | RUN | 0.258704 | 2.083285 | 0.985046 | 0.001509 | 0.001701 | 0.001552 |
| mp_slice_2.test | RUN | 0.024285 | 0.046866 | 0.065620 | 0.000803 | 0.000692 | 0.001520 |
| mp_replace.test | RUN | 0.172286 | 1.051570 | 0.635728 | 0.001798 | 0.001572 | 0.001541 |
| mp_replace_if.test | RUN | 0.165317 | 0.919477 | 0.560855 | 0.001698 | 0.001467 | 0.001633 |
| mp_replace_if_q.test | RUN | 0.160887 | 0.893604 | 0.575306 | 0.001518 | 0.001690 | 0.001584 |
| mp_copy_if.test | RUN | 0.164668 | 1.226508 | 0.543748 | 0.001567 | 0.001680 | 0.001565 |
| mp_copy_if_q.test | RUN | 0.170750 | 1.254755 | 0.533277 | 0.001893 | 0.001734 | 0.001492 |
| mp_remove.test | RUN | 0.168870 | 0.843019 | 0.552073 | 0.001698 | 0.001739 | 0.001549 |
| mp_remove_if.test | RUN | 0.180995 | 1.313510 | 0.583935 | 0.001612 | 0.001794 | 0.001501 |
| mp_remove_if_q.test | RUN | 0.181129 | 1.300186 | 0.578485 | 0.001512 | 0.001596 | 0.001495 |
| mp_partition.test | RUN | 0.181181 | 1.220326 | 0.618170 | 0.001870 | 0.001547 | 0.001576 |
| mp_partition_q.test | RUN | 0.179322 | 1.218409 | 0.630823 | 0.001831 | 0.001756 | 0.001570 |
| mp_sort.test | RUN | 0.172542 | 0.886455 | 0.554502 | 0.001591 | 0.001818 | 0.001515 |
| mp_sort_q.test | RUN | 0.175461 | 0.884434 | 0.526723 | 0.001393 | 0.001648 | 0.001670 |
| mp_find.test | RUN | 0.169584 | 0.948028 | 0.455336 | 0.001840 | 0.001633 | 0.001525 |
| mp_find_if.test | RUN | 0.160475 | 0.880598 | 0.442598 | 0.001868 | 0.001702 | 0.001588 |
| mp_find_if_q.test | RUN | 0.175190 | 0.982170 | 0.526682 | 0.001829 | 0.001761 | 0.001627 |
| mp_reverse.test | RUN | 0.296235 | 2.606483 | 1.094576 | 0.001639 | 0.001658 | 0.001544 |
| mp_fold.test | RUN | 0.535915 | 2.037469 | 2.858621 | 0.001792 | 0.001698 | 0.001430 |
| mp_fold_q.test | RUN | 0.165176 | 0.896177 | 0.515687 | 0.001833 | 0.001661 | 0.001519 |
| mp_fold_q_sf.test | RUN | 0.156649 | 0.417532 | 0.409679 | 0.001488 | 0.001613 | 0.001472 |
| mp_reverse_fold.test | RUN | 0.264786 | 1.918941 | 0.767984 | 0.001523 | 0.001525 | 0.001352 |
| mp_reverse_fold_q.test | RUN | 0.167698 | 1.044810 | 0.559159 | 0.001454 | 0.001596 | 0.001410 |
| mp_unique.test | RUN | 0.160759 | 0.958838 | 0.545822 | 0.001382 | 0.001645 | 0.001525 |
| mp_unique_if.test | RUN | 0.273306 | 1.980898 | 0.901106 | 0.001559 | 0.001658 | 0.001533 |
| mp_unique_if_q.test | RUN | 0.235725 | 1.930611 | 0.701620 | 0.001567 | 0.001798 | 0.001516 |
| mp_all_of.test | RUN | 0.385975 | 1.078252 | 0.940616 | 0.001919 | 0.001803 | 0.001343 |
| mp_all_of_q.test | RUN | 0.141321 | 0.472662 | 0.422596 | 0.001602 | 0.001760 | 0.001582 |
| mp_any_of.test | RUN | 0.392123 | 1.129969 | 0.916749 | 0.001846 | 0.001643 | 0.001394 |
| mp_any_of_q.test | RUN | 0.148611 | 0.478478 | 0.393152 | 0.001878 | 0.001669 | 0.001622 |
| mp_none_of.test | RUN | 0.403903 | 1.132835 | 0.878989 | 0.001556 | 0.001628 | 0.001570 |
| mp_none_of_q.test | RUN | 0.150807 | 0.475060 | 0.407371 | 0.001528 | 0.001721 | 0.001711 |
| mp_replace_at.test | RUN | 0.177552 | 0.962576 | 0.591953 | 0.001791 | 0.001528 | 0.003174 |
| mp_replace_at_c.test | RUN | 0.166112 | 0.931798 | 0.629412 | 0.001512 | 0.001452 | 0.001281 |
| mp_for_each.test | RUN | 0.162122 | 0.654645 | 0.669599 | 0.001244 | 0.001455 | 0.001355 |
| mp_insert.test | RUN | 0.232420 | 1.914283 | 0.911208 | 0.001794 | 0.001557 | 0.001403 |
| mp_insert_2.test | RUN | 0.023239 | 0.045177 | 0.067035 | 0.000529 | 0.000712 | 0.001426 |
| mp_erase.test | RUN | 0.269549 | 2.013646 | 1.033402 | 0.001778 | 0.001664 | 0.001557 |
| mp_erase_2.test | RUN | 0.021800 | 0.042702 | 0.058955 | 0.000543 | 0.000756 | 0.001471 |
| mp_with_index.test | RUN | 0.348623 | 4.114864 | 2.151297 | 0.002122 | 0.002199 | 0.001908 |
| mp_with_index_cx.test | RUN | 0.003434 | 0.015447 | 0.023176 | 0.000774 | 0.000677 | 0.001592 |
| mp_from_sequence.test | RUN | 0.162736 | 1.057744 | 0.587276 | 0.001650 | 0.001548 | 0.001332 |
| mp_from_sequence_2.test | RUN | 0.175850 | 1.238959 | 0.642072 | 0.001608 | 0.001690 | 0.001618 |
| mp_from_sequence_3.test | RUN | 0.155056 | 0.554162 | 0.456291 | 0.001696 | 0.001623 | 0.001411 |
| mp_min_element.test | RUN | 0.148627 | 0.490155 | 0.431436 | 0.001770 | 0.001531 | 0.001294 |
| mp_min_element_2.test | RUN | 0.023578 | 0.042863 | 0.061583 | 0.000717 | 0.000594 | 0.001547 |
| mp_min_element_q.test | RUN | 0.148329 | 0.505824 | 0.433937 | 0.001782 | 0.001586 | 0.001493 |
| mp_min_element_q_2.test | RUN | 0.022485 | 0.044024 | 0.062036 | 0.000637 | 0.000606 | 0.001602 |
| mp_max_element.test | RUN | 0.147259 | 0.501899 | 0.421639 | 0.001607 | 0.001660 | 0.001274 |
| mp_max_element_2.test | RUN | 0.023416 | 0.043109 | 0.058932 | 0.000591 | 0.000728 | 0.001548 |
| mp_max_element_q.test | RUN | 0.151651 | 0.541350 | 0.418304 | 0.001743 | 0.001767 | 0.001539 |
| mp_max_element_q_2.test | RUN | 0.024090 | 0.043700 | 0.066800 | 0.000642 | 0.000612 | 0.001667 |
| mp_nth_element.test | RUN | 0.159647 | 0.742080 | 0.558873 | 0.001684 | 0.001492 | 0.001484 |
| mp_nth_element_q.test | RUN | 0.161243 | 0.739910 | 0.525946 | 0.001858 | 0.001438 | 0.001135 |
| mp_back.test | RUN | 0.156993 | 0.584452 | 0.508490 | 0.001553 | 0.001545 | 0.001489 |
| mp_back_2.test | RUN | 0.022621 | 0.043811 | 0.066392 | 0.000641 | 0.000594 | 0.001286 |
| mp_pop_back.test | RUN | 0.407739 | 4.003719 | 1.051520 | 0.001582 | 0.001409 | 0.001218 |
| mp_pop_back_2.test | RUN | 0.024269 | 0.043644 | 0.072045 | 0.000769 | 0.000828 | 0.001449 |
| mp_flatten.test | RUN | 0.188276 | 1.393854 | 0.743156 | 0.001914 | 0.001740 | 0.001644 |
| mp_rotate_left.test | RUN | 0.197266 | 1.525150 | 0.666145 | 0.001474 | 0.001922 | 0.001133 |
| mp_rotate_right.test | RUN | 0.182750 | 1.528300 | 0.666992 | 0.001467 | 0.001662 | 0.001452 |
| mp_power_set.test | RUN | 0.177914 | 1.470739 | 0.675005 | 0.001812 | 0.001760 | 0.001443 |
| mp_partial_sum.test | RUN | 0.227258 | 1.950798 | 0.770990 | 0.001413 | 0.001574 | 0.001374 |
| mp_iterate.test | RUN | 0.159755 | 0.614367 | 0.525038 | 0.001522 | 0.001723 | 0.001234 |
| mp_pairwise_fold.test | RUN | 0.177047 | 1.296207 | 0.678337 | 0.001280 | 0.001812 | 0.001327 |
| mp_pairwise_fold_q.test | RUN | 0.142952 | 0.382467 | 0.386317 | 0.001456 | 0.001725 | 0.001595 |
| mp_sliding_fold.test | RUN | 0.339733 | 2.510693 | 1.281171 | 0.001844 | 0.001732 | 0.001610 |
| mp_sliding_fold_q.test | RUN | 0.334737 | 2.530025 | 1.271069 | 0.001560 | 0.001584 | 0.001303 |
| mp_intersperse.test | RUN | 0.170990 | 0.937665 | 0.604410 | 0.001710 | 0.001631 | 0.001541 |
| mp_split.test | RUN | 0.226963 | 1.790674 | 0.842365 | 0.001719 | 0.001647 | 0.001286 |
| mp_join.test | RUN | 0.194661 | 1.559217 | 0.733454 | 0.001401 | 0.001772 | 0.001578 |
| integral.test | RUN | 0.152171 | 0.734341 | 0.452355 | 0.001774 | 0.001754 | 0.001161 |
| mp_value.test | RUN | 0.010926 | 0.026148 | 0.033676 | 0.000585 | 0.001902 | 0.001523 |
| mp_identity.test | RUN | 0.140839 | 0.634149 | 0.429049 | 0.001677 | 0.001568 | 0.001556 |
| mp_inherit.test | RUN | 0.138652 | 0.452875 | 0.393236 | 0.001577 | 0.001564 | 0.001421 |
| mp_if.test | RUN | 0.137300 | 0.515192 | 0.371572 | 0.001625 | 0.001582 | 0.001298 |
| mp_if_sf.test | RUN | 0.132040 | 0.381506 | 0.366491 | 0.001823 | 0.001693 | 0.001459 |
| mp_eval_if.test | RUN | 0.146393 | 0.540950 | 0.398979 | 0.001784 | 0.001519 | 0.001543 |
| mp_eval_if_sf.test | RUN | 0.134408 | 0.383540 | 0.372636 | 0.001772 | 0.001687 | 0.001435 |
| mp_valid.test | RUN | 0.143903 | 0.394159 | 0.370003 | 0.001773 | 0.001512 | 0.001352 |
| mp_defer.test | RUN | 0.153119 | 0.649586 | 0.420747 | 0.001970 | 0.001751 | 0.001550 |
| mp_quote.test | RUN | 0.149928 | 0.660489 | 0.455569 | 0.001448 | 0.001735 | 0.001545 |
| mp_invoke_q.test | RUN | 0.163958 | 0.865764 | 0.506934 | 0.001476 | 0.001705 | 0.001603 |
| mp_invoke_q_sf.test | RUN | 0.144165 | 0.379605 | 0.355466 | 0.001440 | 0.001732 | 0.001477 |
| mp_quote_trait.test | RUN | 0.148582 | 0.728306 | 0.455484 | 0.001873 | 0.001771 | 0.001391 |
| mp_cond.test | RUN | 0.143418 | 0.439879 | 0.394576 | 0.001696 | 0.001635 | 0.001635 |
| mp_cond_sf.test | RUN | 0.136317 | 0.396322 | 0.360916 | 0.001511 | 0.001534 | 0.001426 |
| mp_not_fn.test | RUN | 0.134596 | 0.383254 | 0.358550 | 0.001355 | 0.001712 | 0.001518 |
| mp_eval_if_not.test | RUN | 0.140085 | 0.538474 | 0.416948 | 0.001871 | 0.001393 | 0.001455 |
| mp_eval_or.test | RUN | 0.133401 | 0.299070 | 0.384458 | 0.001531 | 0.001636 | 0.001542 |
| mp_compose.test | RUN | 0.147994 | 0.877861 | 0.487933 | 0.001532 | 0.001354 | 0.001304 |
| mp_valid_and_true.test | RUN | 0.142505 | 0.464502 | 0.361143 | 0.001292 | 0.001624 | 0.001389 |
| mp_compose_sf.test | COMPILE | 0.059569 | 0.050668 | 0.086281 | — | — | — |
| integer_sequence.test | RUN | 0.156117 | 0.884257 | 0.562250 | 0.001769 | 0.001399 | 0.001294 |
| tuple_for_each.test | RUN | 0.130863 | 0.322050 | 0.379369 | 0.001540 | 0.001506 | 0.001492 |
| tuple_for_each_cx.test | COMPILE | 0.025263 | 0.049128 | 0.069897 | — | — | — |
| tuple_apply.test | RUN | 0.133786 | 0.322983 | 0.407928 | 0.001640 | 0.001557 | 0.001355 |
| tuple_apply_cx.test | COMPILE | 0.035537 | 0.066055 | 0.096554 | — | — | — |
| construct_from_tuple.test | RUN | 0.150748 | 0.355017 | 0.389347 | 0.001646 | 0.001524 | 0.001292 |
| construct_from_tuple_cx.test | COMPILE | 0.040513 | 0.067775 | 0.097220 | — | — | — |
| tuple_transform.test | RUN | 0.222631 | 0.714029 | 0.747691 | 0.001674 | 0.001807 | 0.001315 |
| tuple_transform_2.test | RUN | 0.201725 | 0.529636 | 0.698492 | 0.001642 | 0.001506 | 0.001571 |
| tuple_transform_cx.test | COMPILE | 0.036124 | 0.061873 | 0.088199 | — | — | — |
| mp_set_contains.test | RUN | 0.143329 | 0.491388 | 0.391687 | 0.001714 | 0.001530 | 0.001501 |
| mp_set_push_back.test | RUN | 0.176562 | 1.466554 | 0.679461 | 0.001671 | 0.001493 | 0.001492 |
| mp_set_push_front.test | RUN | 0.220968 | 1.676343 | 0.786635 | 0.001703 | 0.001621 | 0.001410 |
| mp_is_set.test | RUN | 0.142183 | 0.461106 | 0.401027 | 0.001713 | 0.001668 | 0.001569 |
| mp_set_union.test | RUN | 0.171826 | 1.183269 | 0.655464 | 0.001528 | 0.001649 | 0.001319 |
| mp_set_union_sf.test | RUN | 0.135196 | 0.365598 | 0.382382 | 0.001718 | 0.001480 | 0.001522 |
| mp_set_difference.test | RUN | 0.156936 | 0.932871 | 0.545464 | 0.001786 | 0.001608 | 0.001442 |
| mp_set_difference_sf.test | RUN | 0.131770 | 0.377727 | 0.370797 | 0.001720 | 0.001578 | 0.001380 |
| mp_set_intersection.test | RUN | 0.151397 | 0.925579 | 0.523725 | 0.001832 | 0.001620 | 0.001562 |
| mp_set_intersection_sf.test | RUN | 0.132933 | 0.377717 | 0.363394 | 0.001599 | 0.001558 | 0.001492 |
| mp_all.test | RUN | 0.143236 | 0.446739 | 0.397696 | 0.001806 | 0.001834 | 0.001552 |
| mp_all_2.test | RUN | 0.428104 | 1.006468 | 0.899426 | 0.001826 | 0.001730 | 0.001543 |
| mp_and.test | RUN | 0.144451 | 0.473540 | 0.386196 | 0.001962 | 0.001731 | 0.001619 |
| mp_any.test | RUN | 0.145512 | 0.483794 | 0.376983 | 0.001658 | 0.001818 | 0.001614 |
| mp_any_2.test | RUN | 0.428680 | 1.007472 | 0.889094 | 0.001918 | 0.001551 | 0.001270 |
| mp_or.test | RUN | 0.148284 | 0.462794 | 0.410176 | 0.001842 | 0.001490 | 0.001604 |
| mp_same.test | RUN | 0.283252 | 0.788563 | 0.637334 | 0.001876 | 0.001555 | 0.001178 |
| mp_plus.test | RUN | 0.153017 | 0.538179 | 0.431210 | 0.001489 | 0.001306 | 0.001526 |
| mp_less.test | RUN | 0.152248 | 0.463108 | 0.371335 | 0.001848 | 0.001639 | 0.001574 |
| mp_min.test | RUN | 0.154517 | 0.432938 | 0.376041 | 0.001922 | 0.001588 | 0.001410 |
| mp_max.test | RUN | 0.155168 | 0.469057 | 0.402291 | 0.001592 | 0.001291 | 0.001215 |
| mp_similar.test | RUN | 0.153193 | 0.459943 | 0.390190 | 0.001763 | 0.001740 | 0.001453 |
| mp_map_find.test | RUN | 0.165766 | 0.852700 | 0.515137 | 0.001652 | 0.001198 | 0.001530 |
| mp_map_find_2.test | RUN | 0.157202 | 0.334001 | 0.450129 | 0.001796 | 0.001594 | 0.001334 |
| mp_map_find_3.test | RUN | 0.149305 | 0.322045 | 0.431648 | 0.001513 | 0.001306 | 0.001331 |
| mp_map_find_4.test | RUN | 0.143138 | 0.311819 | 0.413708 | 0.001484 | 0.001580 | 0.001332 |
| mp_map_contains.test | RUN | 0.142368 | 0.475311 | 0.414768 | 0.001819 | 0.001779 | 0.001465 |
| mp_map_insert.test | RUN | 0.182042 | 1.626980 | 0.749874 | 0.001720 | 0.001736 | 0.001464 |
| mp_map_replace.test | RUN | 0.237606 | 1.851808 | 0.888019 | 0.001512 | 0.001747 | 0.001335 |
| mp_map_erase.test | RUN | 0.173187 | 1.362978 | 0.732405 | 0.001424 | 0.001779 | 0.001334 |
| mp_map_update.test | RUN | 0.163659 | 0.896645 | 0.556976 | 0.001788 | 0.001654 | 0.001266 |
| mp_map_update_q.test | RUN | 0.157565 | 0.884559 | 0.551788 | 0.001701 | 0.001640 | 0.001422 |
| mp_map_keys.test | RUN | 0.154864 | 0.801084 | 0.542702 | 0.001616 | 0.001412 | 0.001290 |
| mp_is_map.test | RUN | 0.142320 | 0.496393 | 0.427352 | 0.002026 | 0.001652 | 0.001506 |
| mp_bind.test | RUN | 0.179172 | 1.423812 | 0.642047 | 0.001649 | 0.001487 | 0.001511 |
| mp_bind_q.test | RUN | 0.170831 | 0.883988 | 0.516992 | 0.001637 | 0.001609 | 0.001502 |
| mp_bind_front.test | RUN | 0.167790 | 0.937237 | 0.522141 | 0.001514 | 0.001734 | 0.001354 |
| mp_bind_back.test | RUN | 0.159843 | 0.940786 | 0.522266 | 0.001817 | 0.001263 | 0.001326 |
| mp_lambda.test | RUN | 0.337974 | 2.970127 | 1.349511 | 0.001623 | 0.001180 | 0.001373 |
| mpl.test | RUN | 0.301693 | 0.731064 | 1.043317 | 0.001642 | 0.001623 | 0.001342 |
| mpl_list.test | RUN | 0.177607 | 0.563402 | 0.480361 | 0.001772 | 0.001506 | 0.001692 |
| mpl_tuple.test | RUN | 0.185409 | 0.572934 | 0.497035 | 0.001612 | 0.001358 | 0.001428 |
| version.test | RUN | 0.094217 | 0.227509 | 0.244659 | 0.001632 | 0.001699 | 0.001431 |
| mp11_version.test | RUN | 0.116925 | 0.248126 | 0.292540 | 0.001558 | 0.001503 | 0.001418 |
| list_version.test | RUN | 0.096473 | 0.228707 | 0.253192 | 0.001489 | 0.001532 | 0.001467 |
| algorithm_version.test | RUN | 0.109641 | 0.231391 | 0.278426 | 0.001530 | 0.001502 | 0.001486 |
| integral_version.test | RUN | 0.095017 | 0.222855 | 0.255290 | 0.001769 | 0.001585 | 0.001186 |
| utility_version.test | RUN | 0.093265 | 0.213908 | 0.243666 | 0.001632 | 0.001564 | 0.001334 |
| function_version.test | RUN | 0.092426 | 0.228234 | 0.248605 | 0.001596 | 0.001445 | 0.001564 |
| map_version.test | RUN | 0.105221 | 0.228619 | 0.275546 | 0.001357 | 0.001466 | 0.001216 |
| set_version.test | RUN | 0.095616 | 0.224815 | 0.244055 | 0.001792 | 0.001596 | 0.001608 |
| bind_version.test | RUN | 0.103627 | 0.226613 | 0.274740 | 0.001252 | 0.001598 | 0.001327 |
| integer_sequence_version.test | RUN | 0.090668 | 0.207647 | 0.246326 | 0.001561 | 0.001341 | 0.001336 |
| tuple_version.test | RUN | 0.102705 | 0.234216 | 0.192265 | 0.001222 | 0.001777 | 0.001183 |
| mpl_version.test | RUN | 0.076800 | 0.171933 | 0.235066 | 0.001300 | 0.001241 | 0.001051 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.992× | 0.991×, 0.994× | 0.996× |
| clang | 1.071× | 1.065×, 1.077× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| algorithm_version.test | 10 | 0.000997s | 0.000932s | 0.000991s | byte equality observed |
| bind_version.test | 10 | 0.000936s | 0.000949s | 0.001008s | byte equality observed |
| construct_from_tuple.test | 10 | 0.000981s | 0.000939s | 0.000995s | byte equality observed |
| function_version.test | 10 | 0.000970s | 0.000943s | 0.000990s | byte equality observed |
| integer_sequence.test | 10 | 0.000969s | 0.000956s | 0.000999s | byte equality observed |
| integer_sequence_version.test | 10 | 0.000960s | 0.000928s | 0.000977s | byte equality observed |
| integral.test | 10 | 0.000974s | 0.000954s | 0.000999s | byte equality observed |
| integral_version.test | 10 | 0.000950s | 0.000955s | 0.001007s | byte equality observed |
| list_version.test | 10 | 0.000968s | 0.000984s | 0.001001s | byte equality observed |
| map_version.test | 10 | 0.000993s | 0.000943s | 0.000983s | byte equality observed |
| mp11_version.test | 10 | 0.000937s | 0.000957s | 0.001000s | byte equality observed |
| mp_all.test | 10 | 0.001017s | 0.000962s | 0.000998s | byte equality observed |
| mp_all_2.test | 10 | 0.000991s | 0.000931s | 0.000966s | byte equality observed |
| mp_all_of.test | 10 | 0.001002s | 0.000947s | 0.000987s | byte equality observed |
| mp_all_of_q.test | 10 | 0.000990s | 0.000927s | 0.001008s | byte equality observed |
| mp_and.test | 10 | 0.000973s | 0.000945s | 0.001007s | byte equality observed |
| mp_any.test | 10 | 0.000965s | 0.000938s | 0.001028s | byte equality observed |
| mp_any_2.test | 10 | 0.000985s | 0.000933s | 0.000965s | byte equality observed |
| mp_any_of.test | 10 | 0.000987s | 0.000956s | 0.001000s | byte equality observed |
| mp_any_of_q.test | 10 | 0.000977s | 0.000946s | 0.000990s | byte equality observed |
| mp_append.test | 10 | 0.000978s | 0.000952s | 0.000994s | byte equality observed |
| mp_append_2.test | 10 | 0.001020s | 0.000991s | 0.000973s | byte equality observed |
| mp_append_3.test | 10 | 0.000466s | 0.000464s | 0.000969s | byte equality observed |
| mp_append_sf.test | 10 | 0.000986s | 0.000939s | 0.000988s | byte equality observed |
| mp_apply_q.test | 10 | 0.000975s | 0.000968s | 0.001038s | byte equality observed |
| mp_apply_q_sf.test | 10 | 0.000984s | 0.000939s | 0.001004s | byte equality observed |
| mp_assign.test | 10 | 0.000984s | 0.000973s | 0.000991s | byte equality observed |
| mp_assign_2.test | 10 | 0.000456s | 0.000444s | 0.000969s | byte equality observed |
| mp_at.test | 10 | 0.001000s | 0.000981s | 0.000985s | byte equality observed |
| mp_at_2.test | 10 | 0.000447s | 0.000448s | 0.000973s | byte equality observed |
| mp_at_sf.test | 10 | 0.000993s | 0.000976s | 0.000974s | byte equality observed |
| mp_back.test | 10 | 0.000982s | 0.000948s | 0.000973s | byte equality observed |
| mp_back_2.test | 10 | 0.000460s | 0.000445s | 0.000953s | byte equality observed |
| mp_bind.test | 10 | 0.000983s | 0.000986s | 0.001007s | byte equality observed |
| mp_bind_back.test | 10 | 0.000995s | 0.000949s | 0.000972s | byte equality observed |
| mp_bind_front.test | 10 | 0.000971s | 0.000948s | 0.000985s | byte equality observed |
| mp_bind_q.test | 10 | 0.000981s | 0.000940s | 0.000987s | byte equality observed |
| mp_clear.test | 10 | 0.000985s | 0.000963s | 0.000991s | byte equality observed |
| mp_clear_2.test | 10 | 0.000460s | 0.000449s | 0.000978s | byte equality observed |
| mp_compose.test | 10 | 0.000977s | 0.000966s | 0.001011s | byte equality observed |
| mp_cond.test | 10 | 0.000971s | 0.000941s | 0.000977s | byte equality observed |
| mp_cond_sf.test | 10 | 0.000962s | 0.000973s | 0.001004s | byte equality observed |
| mp_contains.test | 10 | 0.000974s | 0.000954s | 0.001004s | byte equality observed |
| mp_copy_if.test | 10 | 0.000988s | 0.000964s | 0.000991s | byte equality observed |
| mp_copy_if_q.test | 10 | 0.000983s | 0.000963s | 0.000996s | byte equality observed |
| mp_count.test | 10 | 0.000989s | 0.000954s | 0.000998s | byte equality observed |
| mp_count_if.test | 10 | 0.000974s | 0.000945s | 0.001001s | byte equality observed |
| mp_count_if_q.test | 10 | 0.000952s | 0.000951s | 0.000961s | byte equality observed |
| mp_defer.test | 10 | 0.000975s | 0.000957s | 0.000971s | byte equality observed |
| mp_drop.test | 10 | 0.000969s | 0.000965s | 0.000981s | byte equality observed |
| mp_drop_2.test | 10 | 0.000453s | 0.000441s | 0.000948s | byte equality observed |
| mp_empty.test | 10 | 0.000978s | 0.000967s | 0.000953s | byte equality observed |
| mp_empty_2.test | 10 | 0.000450s | 0.000438s | 0.000970s | byte equality observed |
| mp_erase.test | 10 | 0.001013s | 0.000965s | 0.000986s | byte equality observed |
| mp_erase_2.test | 10 | 0.000447s | 0.000441s | 0.000975s | byte equality observed |
| mp_eval_if.test | 10 | 0.000983s | 0.000946s | 0.001007s | byte equality observed |
| mp_eval_if_not.test | 10 | 0.000965s | 0.000939s | 0.000994s | byte equality observed |
| mp_eval_if_sf.test | 10 | 0.000976s | 0.000943s | 0.000984s | byte equality observed |
| mp_eval_or.test | 10 | 0.000972s | 0.000949s | 0.000991s | byte equality observed |
| mp_fill.test | 9 | 0.000997s | 0.000962s | 0.000978s | byte equality observed |
| mp_fill_2.test | 10 | 0.000453s | 0.000456s | 0.000952s | byte equality observed |
| mp_filter.test | 10 | 0.000970s | 0.000967s | 0.000964s | byte equality observed |
| mp_find.test | 10 | 0.000973s | 0.000949s | 0.000975s | byte equality observed |
| mp_find_if.test | 10 | 0.000978s | 0.000951s | 0.000978s | byte equality observed |
| mp_find_if_q.test | 10 | 0.000977s | 0.000950s | 0.000951s | byte equality observed |
| mp_flatten.test | 10 | 0.000971s | 0.001002s | 0.000972s | byte equality observed |
| mp_fold.test | 10 | 0.001009s | 0.000955s | 0.001000s | byte equality observed |
| mp_fold_q.test | 10 | 0.000978s | 0.000955s | 0.000981s | byte equality observed |
| mp_fold_q_sf.test | 10 | 0.000978s | 0.000955s | 0.000979s | byte equality observed |
| mp_for_each.test | 10 | 0.000987s | 0.000949s | 0.000992s | byte equality observed |
| mp_from_sequence.test | 10 | 0.000965s | 0.000946s | 0.000973s | byte equality observed |
| mp_from_sequence_2.test | 10 | 0.000964s | 0.000947s | 0.000981s | byte equality observed |
| mp_from_sequence_3.test | 10 | 0.000964s | 0.000933s | 0.000970s | byte equality observed |
| mp_front.test | 10 | 0.000978s | 0.000964s | 0.001013s | byte equality observed |
| mp_front_2.test | 10 | 0.000445s | 0.000445s | 0.000957s | byte equality observed |
| mp_identity.test | 10 | 0.000954s | 0.000940s | 0.000970s | byte equality observed |
| mp_if.test | 10 | 0.000991s | 0.000942s | 0.000999s | byte equality observed |
| mp_if_sf.test | 10 | 0.000994s | 0.000942s | 0.000987s | byte equality observed |
| mp_inherit.test | 10 | 0.000990s | 0.000938s | 0.000967s | byte equality observed |
| mp_insert.test | 10 | 0.001005s | 0.000953s | 0.000966s | byte equality observed |
| mp_insert_2.test | 10 | 0.000454s | 0.000431s | 0.000955s | byte equality observed |
| mp_intersperse.test | 10 | 0.000986s | 0.000929s | 0.000965s | byte equality observed |
| mp_invoke_q.test | 9 | 0.000979s | 0.000924s | 0.000978s | byte equality observed |
| mp_invoke_q_sf.test | 9 | 0.000985s | 0.000947s | 0.000988s | byte equality observed |
| mp_iota.test | 10 | 0.000957s | 0.000944s | 0.000975s | byte equality observed |
| mp_iota_2.test | 10 | 0.000972s | 0.000947s | 0.000995s | byte equality observed |
| mp_is_list.test | 10 | 0.001000s | 0.000952s | 0.001016s | byte equality observed |
| mp_is_map.test | 9 | 0.000973s | 0.000945s | 0.000989s | byte equality observed |
| mp_is_set.test | 10 | 0.000969s | 0.000970s | 0.000964s | byte equality observed |
| mp_is_value_list.test | 8 | 0.000946s | 0.000945s | 0.000959s | byte equality observed |
| mp_iterate.test | 7 | 0.000969s | 0.000939s | 0.000970s | byte equality observed |
| mp_join.test | 10 | 0.000962s | 0.000959s | 0.000977s | byte equality observed |
| mp_lambda.test | 10 | 0.001005s | 0.000956s | 0.000969s | byte equality observed |
| mp_less.test | 10 | 0.000960s | 0.000944s | 0.001001s | byte equality observed |
| mp_list_c.test | 10 | 0.000982s | 0.000964s | 0.000991s | byte equality observed |
| mp_list_v.test | 10 | 0.000455s | 0.000444s | 0.001001s | byte equality observed |
| mp_map_contains.test | 10 | 0.000985s | 0.000949s | 0.001011s | byte equality observed |
| mp_map_erase.test | 10 | 0.000960s | 0.000959s | 0.000999s | byte equality observed |
| mp_map_find.test | 10 | 0.000967s | 0.000939s | 0.000981s | byte equality observed |
| mp_map_find_2.test | 10 | 0.000968s | 0.000917s | 0.000980s | byte equality observed |
| mp_map_find_3.test | 10 | 0.000984s | 0.000932s | 0.000986s | byte equality observed |
| mp_map_find_4.test | 10 | 0.000976s | 0.000955s | 0.000986s | byte equality observed |
| mp_map_insert.test | 10 | 0.001000s | 0.000958s | 0.000971s | byte equality observed |
| mp_map_keys.test | 10 | 0.000995s | 0.000957s | 0.000963s | byte equality observed |
| mp_map_replace.test | 10 | 0.000993s | 0.000964s | 0.000988s | byte equality observed |
| mp_map_update.test | 10 | 0.000977s | 0.000965s | 0.000969s | byte equality observed |
| mp_map_update_q.test | 10 | 0.000969s | 0.000957s | 0.000984s | byte equality observed |
| mp_max.test | 10 | 0.000961s | 0.000951s | 0.000983s | byte equality observed |
| mp_max_element.test | 10 | 0.000991s | 0.000960s | 0.000983s | byte equality observed |
| mp_max_element_2.test | 10 | 0.000458s | 0.000444s | 0.000948s | byte equality observed |
| mp_max_element_q.test | 10 | 0.000975s | 0.000937s | 0.000980s | byte equality observed |
| mp_max_element_q_2.test | 10 | 0.000454s | 0.000441s | 0.000966s | byte equality observed |
| mp_min.test | 10 | 0.000979s | 0.000933s | 0.000982s | byte equality observed |
| mp_min_element.test | 10 | 0.000980s | 0.000946s | 0.001015s | byte equality observed |
| mp_min_element_2.test | 10 | 0.000453s | 0.000436s | 0.000978s | byte equality observed |
| mp_min_element_q.test | 10 | 0.001011s | 0.000970s | 0.001004s | byte equality observed |
| mp_min_element_q_2.test | 10 | 0.000454s | 0.000434s | 0.000963s | byte equality observed |
| mp_none_of.test | 10 | 0.000988s | 0.000928s | 0.000986s | byte equality observed |
| mp_none_of_q.test | 10 | 0.000974s | 0.000929s | 0.000988s | byte equality observed |
| mp_not_fn.test | 10 | 0.000969s | 0.000929s | 0.000982s | byte equality observed |
| mp_nth_element.test | 10 | 0.000984s | 0.000931s | 0.000974s | byte equality observed |
| mp_nth_element_q.test | 10 | 0.000981s | 0.000938s | 0.000986s | byte equality observed |
| mp_or.test | 10 | 0.000974s | 0.000942s | 0.000995s | byte equality observed |
| mp_pairwise_fold.test | 10 | 0.000966s | 0.000946s | 0.000979s | byte equality observed |
| mp_pairwise_fold_q.test | 10 | 0.000989s | 0.000942s | 0.000981s | byte equality observed |
| mp_partial_sum.test | 10 | 0.000992s | 0.000956s | 0.000968s | byte equality observed |
| mp_partition.test | 10 | 0.000962s | 0.000942s | 0.000961s | byte equality observed |
| mp_partition_q.test | 10 | 0.000960s | 0.000950s | 0.000969s | byte equality observed |
| mp_plus.test | 10 | 0.000999s | 0.000942s | 0.000978s | byte equality observed |
| mp_pop_back.test | 10 | 0.000991s | 0.000957s | 0.000964s | byte equality observed |
| mp_pop_back_2.test | 10 | 0.000451s | 0.000428s | 0.000969s | byte equality observed |
| mp_pop_front.test | 10 | 0.000974s | 0.000961s | 0.000966s | byte equality observed |
| mp_pop_front_2.test | 10 | 0.000456s | 0.000437s | 0.000954s | byte equality observed |
| mp_power_set.test | 10 | 0.000979s | 0.000949s | 0.000997s | byte equality observed |
| mp_product.test | 10 | 0.000960s | 0.000950s | 0.000987s | byte equality observed |
| mp_push_back.test | 10 | 0.000970s | 0.000953s | 0.000973s | byte equality observed |
| mp_push_back_2.test | 10 | 0.000453s | 0.000433s | 0.000959s | byte equality observed |
| mp_push_front.test | 10 | 0.000978s | 0.000960s | 0.000997s | byte equality observed |
| mp_push_front_2.test | 10 | 0.000454s | 0.000433s | 0.000954s | byte equality observed |
| mp_quote.test | 10 | 0.000956s | 0.000965s | 0.000973s | byte equality observed |
| mp_quote_trait.test | 10 | 0.000956s | 0.000948s | 0.000955s | byte equality observed |
| mp_remove.test | 10 | 0.000951s | 0.000948s | 0.000967s | byte equality observed |
| mp_remove_if.test | 10 | 0.000966s | 0.000970s | 0.000980s | byte equality observed |
| mp_remove_if_q.test | 10 | 0.000959s | 0.000965s | 0.000974s | byte equality observed |
| mp_rename.test | 10 | 0.000985s | 0.000941s | 0.000996s | byte equality observed |
| mp_rename_2.test | 10 | 0.000455s | 0.000435s | 0.000958s | byte equality observed |
| mp_rename_v.test | 10 | 0.000458s | 0.000434s | 0.000978s | byte equality observed |
| mp_repeat.test | 10 | 0.001062s | 0.000942s | 0.001003s | byte equality observed |
| mp_repeat_2.test | 10 | 0.000451s | 0.000435s | 0.000974s | byte equality observed |
| mp_repeat_3.test | 10 | 0.000984s | 0.000933s | 0.000998s | byte equality observed |
| mp_replace.test | 10 | 0.000974s | 0.000936s | 0.000962s | byte equality observed |
| mp_replace_at.test | 10 | 0.000985s | 0.000943s | 0.000976s | byte equality observed |
| mp_replace_at_c.test | 10 | 0.000984s | 0.000927s | 0.000977s | byte equality observed |
| mp_replace_front.test | 10 | 0.000982s | 0.000957s | 0.000995s | byte equality observed |
| mp_replace_front_2.test | 10 | 0.000457s | 0.000435s | 0.000968s | byte equality observed |
| mp_replace_if.test | 10 | 0.000963s | 0.000946s | 0.000974s | byte equality observed |
| mp_replace_if_q.test | 10 | 0.000973s | 0.000942s | 0.000970s | byte equality observed |
| mp_replace_second.test | 10 | 0.000979s | 0.000983s | 0.000975s | byte equality observed |
| mp_replace_second_2.test | 10 | 0.000468s | 0.000433s | 0.000968s | byte equality observed |
| mp_replace_third.test | 10 | 0.000987s | 0.000953s | 0.000988s | byte equality observed |
| mp_replace_third_2.test | 10 | 0.000460s | 0.000439s | 0.000972s | byte equality observed |
| mp_reverse.test | 10 | 0.000981s | 0.000959s | 0.000965s | byte equality observed |
| mp_reverse_fold.test | 10 | 0.000996s | 0.000986s | 0.000988s | byte equality observed |
| mp_reverse_fold_q.test | 10 | 0.000989s | 0.000968s | 0.000971s | byte equality observed |
| mp_rotate_left.test | 10 | 0.000962s | 0.000964s | 0.000983s | byte equality observed |
| mp_rotate_right.test | 10 | 0.000955s | 0.000968s | 0.000973s | byte equality observed |
| mp_same.test | 10 | 0.000989s | 0.000974s | 0.000971s | byte equality observed |
| mp_second.test | 10 | 0.000984s | 0.000970s | 0.000989s | byte equality observed |
| mp_second_2.test | 10 | 0.000460s | 0.000448s | 0.000962s | byte equality observed |
| mp_set_contains.test | 10 | 0.000975s | 0.000951s | 0.000971s | byte equality observed |
| mp_set_difference.test | 10 | 0.000982s | 0.000972s | 0.001000s | byte equality observed |
| mp_set_difference_sf.test | 10 | 0.000965s | 0.000956s | 0.000982s | byte equality observed |
| mp_set_intersection.test | 10 | 0.000993s | 0.000954s | 0.000990s | byte equality observed |
| mp_set_intersection_sf.test | 10 | 0.000969s | 0.000948s | 0.000974s | byte equality observed |
| mp_set_push_back.test | 10 | 0.000960s | 0.000967s | 0.000998s | byte equality observed |
| mp_set_push_front.test | 10 | 0.000981s | 0.000967s | 0.000996s | byte equality observed |
| mp_set_union.test | 10 | 0.000976s | 0.000954s | 0.000976s | byte equality observed |
| mp_set_union_sf.test | 10 | 0.000974s | 0.000961s | 0.000994s | byte equality observed |
| mp_similar.test | 10 | 0.000976s | 0.000951s | 0.000979s | byte equality observed |
| mp_size.test | 10 | 0.000969s | 0.000962s | 0.000993s | byte equality observed |
| mp_size_2.test | 10 | 0.000458s | 0.000434s | 0.000970s | byte equality observed |
| mp_slice.test | 10 | 0.001003s | 0.000958s | 0.000988s | byte equality observed |
| mp_slice_2.test | 10 | 0.000451s | 0.000443s | 0.000979s | byte equality observed |
| mp_sliding_fold.test | 10 | 0.000968s | 0.000957s | 0.000992s | byte equality observed |
| mp_sliding_fold_q.test | 10 | 0.001002s | 0.000978s | 0.000969s | byte equality observed |
| mp_sort.test | 10 | 0.000964s | 0.000929s | 0.000972s | byte equality observed |
| mp_sort_q.test | 10 | 0.000976s | 0.000944s | 0.000981s | byte equality observed |
| mp_split.test | 10 | 0.001009s | 0.000939s | 0.000977s | byte equality observed |
| mp_starts_with.test | 10 | 0.000981s | 0.000929s | 0.000972s | byte equality observed |
| mp_starts_with_sf.test | 10 | 0.000958s | 0.000944s | 0.000998s | byte equality observed |
| mp_take.test | 10 | 0.000995s | 0.000949s | 0.000959s | byte equality observed |
| mp_take_2.test | 10 | 0.000457s | 0.000442s | 0.000952s | byte equality observed |
| mp_third.test | 10 | 0.000995s | 0.000948s | 0.000986s | byte equality observed |
| mp_third_2.test | 10 | 0.000454s | 0.000436s | 0.000963s | byte equality observed |
| mp_transform.test | 8 | 0.000996s | 0.000966s | 0.000971s | byte equality observed |
| mp_transform_2.test | 10 | 0.000935s | 0.000927s | 0.000950s | byte equality observed |
| mp_transform_front.test | 10 | 0.000983s | 0.000949s | 0.000969s | byte equality observed |
| mp_transform_front_2.test | 10 | 0.000445s | 0.000439s | 0.000944s | byte equality observed |
| mp_transform_if.test | 10 | 0.000971s | 0.000961s | 0.000996s | byte equality observed |
| mp_transform_if_q.test | 10 | 0.000984s | 0.000932s | 0.000956s | byte equality observed |
| mp_transform_q.test | 10 | 0.000992s | 0.000950s | 0.000964s | byte equality observed |
| mp_transform_q_2.test | 10 | 0.000985s | 0.000943s | 0.000991s | byte equality observed |
| mp_transform_second.test | 10 | 0.001005s | 0.000962s | 0.000989s | byte equality observed |
| mp_transform_second_2.test | 10 | 0.000445s | 0.000440s | 0.000965s | byte equality observed |
| mp_transform_sf.test | 10 | 0.000992s | 0.000937s | 0.000973s | byte equality observed |
| mp_transform_third.test | 10 | 0.000984s | 0.000948s | 0.000971s | byte equality observed |
| mp_transform_third_2.test | 10 | 0.000468s | 0.000435s | 0.000941s | byte equality observed |
| mp_unique.test | 10 | 0.000983s | 0.000939s | 0.000981s | byte equality observed |
| mp_unique_if.test | 10 | 0.001002s | 0.000954s | 0.000969s | byte equality observed |
| mp_unique_if_q.test | 6 | 0.000996s | 0.000978s | 0.000979s | byte equality observed |
| mp_valid.test | 10 | 0.000975s | 0.000930s | 0.000969s | byte equality observed |
| mp_valid_and_true.test | 9 | 0.000980s | 0.000963s | 0.000992s | byte equality observed |
| mp_value.test | 10 | 0.000448s | 0.000436s | 0.000964s | byte equality observed |
| mp_with_index.test | 10 | 0.001430s | 0.001330s | 0.001301s | byte equality observed |
| mp_with_index_cx.test | 10 | 0.000469s | 0.000448s | 0.000956s | byte equality observed |
| mpl.test | 9 | 0.001005s | 0.000943s | 0.000977s | byte equality observed |
| mpl_list.test | 10 | 0.000965s | 0.000949s | 0.000974s | byte equality observed |
| mpl_tuple.test | 9 | 0.000976s | 0.000976s | 0.000989s | byte equality observed |
| mpl_version.test | 10 | 0.000962s | 0.000942s | 0.000994s | byte equality observed |
| set_version.test | 10 | 0.000968s | 0.000928s | 0.000991s | byte equality observed |
| tuple_apply.test | 10 | 0.000985s | 0.000931s | 0.000981s | byte equality observed |
| tuple_for_each.test | 9 | 0.000984s | 0.000927s | 0.000975s | byte equality observed |
| tuple_transform.test | 6 | 0.000998s | 0.000944s | 0.000976s | byte equality observed |
| tuple_transform_2.test | 8 | 0.000976s | 0.000921s | 0.000985s | byte equality observed |
| tuple_version.test | 9 | 0.000981s | 0.000941s | 0.001000s | byte equality observed |
| utility_version.test | 9 | 0.000981s | 0.000945s | 0.001005s | byte equality observed |
| version.test | 10 | 0.000981s | 0.000917s | 0.000991s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
