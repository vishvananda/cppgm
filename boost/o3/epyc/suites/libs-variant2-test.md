# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.124454 | 0.247684 | 0.248225 | 0.001946 | 0.000867 | 0.001565 |
| variant_size.test | RUN | 0.192461 | 0.605136 | 0.477257 | 0.002070 | 0.002046 | 0.001567 |
| variant_alternative.test | RUN | 0.267901 | 1.913814 | 0.826711 | 0.001896 | 0.002036 | 0.001633 |
| variant_holds_alternative.test | RUN | 0.192545 | 0.468560 | 0.446490 | 0.001726 | 0.002045 | 0.001540 |
| variant_holds_alternative_cx.test | COMPILE | 0.125014 | 0.255039 | 0.254371 | — | — | — |
| variant_get_by_index.test | RUN | 0.306823 | 2.029949 | 0.983701 | 0.002030 | 0.002040 | 0.001678 |
| variant_get_by_index_cx.test | COMPILE | 0.131151 | 0.271104 | 0.278821 | — | — | — |
| variant_get_by_type.test | RUN | 0.301656 | 2.156285 | 1.047021 | 0.001770 | 0.001892 | 0.001605 |
| variant_get_by_type_cx.test | COMPILE | 0.112768 | 0.244717 | 0.237060 | — | — | — |
| variant_default_construct.test | RUN | 0.301146 | 1.551878 | 0.844007 | 0.001956 | 0.002080 | 0.001650 |
| variant_default_construct_cx.test | COMPILE | 0.129480 | 0.254099 | 0.266978 | — | — | — |
| variant_copy_construct.test | RUN | 0.433358 | 2.725466 | 1.596102 | 0.001764 | 0.001685 | 0.001635 |
| variant_copy_construct_cx.test | COMPILE | 0.141841 | 0.291669 | 0.336604 | — | — | — |
| variant_move_construct.test | RUN | 0.415820 | 2.368655 | 1.434438 | 0.001590 | 0.001970 | 0.001580 |
| variant_move_construct_cx.test | COMPILE | 0.120810 | 0.236281 | 0.227498 | — | — | — |
| variant_value_construct.test | RUN | 0.230740 | 0.606665 | 0.596219 | 0.001857 | 0.002104 | 0.001585 |
| variant_value_construct_cx.test | COMPILE | 0.127356 | 0.276371 | 0.291795 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.234198 | 0.629066 | 0.597127 | 0.002116 | 0.001701 | 0.001378 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.133895 | 0.268663 | 0.271474 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.234787 | 0.587640 | 0.593346 | 0.001846 | 0.002006 | 0.001655 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.137597 | 0.275814 | 0.271998 | — | — | — |
| variant_copy_assign.test | RUN | 0.313842 | 1.873719 | 1.009127 | 0.002052 | 0.002004 | 0.001483 |
| variant_copy_assign_cx.test | COMPILE | 0.112888 | 0.228999 | 0.238937 | — | — | — |
| variant_move_assign.test | RUN | 0.304793 | 1.826387 | 0.973059 | 0.001992 | 0.002010 | 0.001424 |
| variant_move_assign_cx.test | COMPILE | 0.113293 | 0.236708 | 0.240075 | — | — | — |
| variant_value_assign.test | RUN | 0.238477 | 0.681012 | 0.688767 | 0.001659 | 0.001907 | 0.001291 |
| variant_value_assign_cx.test | COMPILE | 0.118987 | 0.228978 | 0.246667 | — | — | — |
| variant_emplace_index.test | RUN | 0.257818 | 0.756244 | 0.757155 | 0.001834 | 0.002022 | 0.001662 |
| variant_emplace_index_cx.test | COMPILE | 0.115787 | 0.226583 | 0.235498 | — | — | — |
| variant_emplace_type.test | RUN | 0.241458 | 0.657243 | 0.648926 | 0.002023 | 0.002094 | 0.001679 |
| variant_emplace_type_cx.test | COMPILE | 0.112763 | 0.222381 | 0.234384 | — | — | — |
| variant_swap.test | RUN | 0.248466 | 0.812070 | 0.718603 | 0.002025 | 0.001982 | 0.001692 |
| variant_eq_ne.test | RUN | 0.204876 | 0.492365 | 0.527208 | 0.001678 | 0.002085 | 0.001632 |
| variant_eq_ne_cx.test | COMPILE | 0.117803 | 0.244058 | 0.227760 | — | — | — |
| variant_lt_gt.test | RUN | 0.217350 | 0.570155 | 0.538266 | 0.002135 | 0.002126 | 0.001649 |
| variant_lt_gt_cx.test | COMPILE | 0.117328 | 0.233713 | 0.236330 | — | — | — |
| variant_destroy.test | RUN | 0.217086 | 0.561623 | 0.565529 | 0.001887 | 0.002094 | 0.001334 |
| variant_visit.test | RUN | 1.218448 | 4.319426 | 9.395596 | 0.001838 | 0.001950 | 0.001636 |
| variant_convert_construct.test | RUN | 0.279903 | 0.738809 | 0.760331 | 0.002090 | 0.002180 | 0.001609 |
| variant_subset.test | RUN | 0.268525 | 0.801755 | 0.803436 | 0.001841 | 0.001955 | 0.001406 |
| variant_valueless.test | RUN | 0.206617 | 0.522693 | 0.526098 | 0.001872 | 0.001928 | 0.001696 |
| variant_copy_construct_throw.test | RUN | 0.164379 | 0.367512 | 0.362264 | 0.002067 | 0.002248 | 0.001716 |
| variant_move_construct_throw.test | RUN | 0.163670 | 0.392212 | 0.382096 | 0.001966 | 0.001930 | 0.001603 |
| variant_convert_construct_throw.test | RUN | 0.172842 | 0.426284 | 0.399412 | 0.001844 | 0.001928 | 0.001374 |
| variant_copy_assign_throw.test | RUN | 0.158101 | 0.376006 | 0.369333 | 0.001576 | 0.002211 | 0.001611 |
| variant_move_assign_throw.test | RUN | 0.164272 | 0.361530 | 0.382357 | 0.002038 | 0.002056 | 0.001696 |
| variant_get_by_index_nx.test | RUN | 0.360706 | 1.810873 | 0.983263 | 0.001881 | 0.002102 | 0.001608 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.128037 | 0.254928 | 0.287537 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.359145 | 1.999412 | 1.057714 | 0.001900 | 0.002190 | 0.001584 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.111602 | 0.235337 | 0.236533 | — | — | — |
| variant_subset_nx.test | RUN | 0.289852 | 0.833931 | 0.807666 | 0.002038 | 0.002034 | 0.001602 |
| variant_hash.test | RUN | 0.276646 | 0.895711 | 0.749783 | 0.002124 | 0.002135 | 0.001664 |
| variant_trivial.test | RUN | 1.422287 | 5.037116 | 5.732959 | 0.001770 | 0.002195 | 0.001324 |
| variant_special.test | RUN | 1.362461 | 5.167151 | 6.160543 | 0.002034 | 0.002207 | 0.001711 |
| variant_visit_derived.test | RUN | 0.197465 | 0.467391 | 0.578936 | 0.002138 | 0.002045 | 0.001778 |
| variant_many_types.test | RUN | 1.557625 | 6.905031 | 8.196762 | 0.001944 | 0.002046 | 0.001320 |
| variant_visit_r.test | RUN | 0.645297 | 2.105132 | 3.105001 | 0.001746 | 0.001846 | 0.001666 |
| variant_derived_construct.test | COMPILE | 0.115645 | 0.226334 | 0.257214 | — | — | — |
| variant_visit_by_index.test | RUN | 0.248567 | 0.576575 | 0.776573 | 0.001689 | 0.001780 | 0.001353 |
| variant_ostream_insert.test | RUN | 0.185527 | 0.467888 | 0.509237 | 0.001844 | 0.001870 | 0.001698 |
| is_output_streamable.test | RUN | 0.227872 | 0.978080 | 0.660774 | 0.001952 | 0.002118 | 0.001642 |
| variant_json_value_from.test | RUN | 0.362339 | 0.819889 | 0.829688 | 0.001892 | 0.001996 | 0.001697 |
| variant_json_value_to.test | RUN | 0.444061 | 1.085210 | 1.132191 | 0.002072 | 0.002104 | 0.001620 |
| variant_uses_double_storage.test | COMPILE | 0.123132 | 0.243030 | 0.280694 | — | — | — |
| variant_derived_construct2.test | RUN | 0.170006 | 0.392026 | 0.416956 | 0.001672 | 0.001951 | 0.001557 |
| variant_visit_cx.test | COMPILE | 0.120509 | 0.241402 | 0.225785 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.117554 | 0.236163 | 0.221285 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.114826 | 0.220950 | 0.220114 | — | — | — |
| variant_index_type_126.test | RUN | 0.994835 | 2.203236 | 3.568326 | 0.001902 | 0.001907 | 0.001552 |
| variant_index_type_127.test | RUN | 1.003139 | 2.215332 | 3.575668 | 0.001792 | 0.001812 | 0.001534 |
| variant_index_type_128.test | RUN | 1.012970 | 2.257027 | 3.661998 | 0.001818 | 0.001862 | 0.001642 |
| variant_index_type_129.test | RUN | 1.004127 | 2.238422 | 3.621430 | 0.002112 | 0.001936 | 0.001574 |
| variant_index_type_254.test | RUN | 3.397531 | 8.373814 | 11.441631 | 0.002176 | 0.001824 | 0.001638 |
| variant_index_type_255.test | RUN | 3.423253 | 8.380177 | 11.628841 | 0.001664 | 0.001778 | 0.001556 |
| variant_index_type_256.test | RUN | 3.445524 | 8.505087 | 11.642025 | 0.001916 | 0.002020 | 0.001635 |
| variant_index_type_257.test | RUN | 3.505712 | 8.723763 | 11.696221 | 0.001996 | 0.001557 | 0.001763 |
| variant_default_construct_cx_2.test | COMPILE | 0.114441 | 0.250644 | 0.213673 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.111376 | 0.229111 | 0.235761 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.111054 | 0.223521 | 0.242008 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.111296 | 0.245796 | 0.221574 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.113711 | 0.230730 | 0.237962 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.112644 | 0.231431 | 0.202453 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.110324 | 0.224529 | 0.194939 | — | — | — |
| variant_issue_55.test | RUN | 0.178534 | 0.444472 | 0.415534 | 0.001578 | 0.001476 | 0.001229 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.983×† | 0.968×, 0.998× | 0.937× |
| clang | 1.032×† | 1.015×, 1.049× | 1.135× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000924s | 0.000921s | 0.000922s | byte equality observed |
| quick.test | 10 | 0.000899s | 0.000433s | 0.000881s | byte equality observed |
| variant_alternative.test | 10 | 0.000917s | 0.000934s | 0.000938s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000922s | 0.000916s | 0.000944s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000932s | 0.000913s | 0.000972s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000920s | 0.000936s | 0.000932s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000975s | 0.000938s | 0.000967s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000922s | 0.000977s | 0.000928s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000939s | 0.001016s | 0.000970s | byte equality observed |
| variant_default_construct.test | 10 | 0.000951s | 0.000993s | 0.000968s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000987s | 0.000959s | 0.000960s | byte equality observed |
| variant_destroy.test | 10 | 0.000981s | 0.000993s | 0.000942s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000975s | 0.000976s | 0.000975s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000992s | 0.000986s | 0.000989s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000963s | 0.000994s | 0.000974s | byte equality observed |
| variant_get_by_index.test | 10 | 0.001030s | 0.001066s | 0.001022s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000973s | 0.000987s | 0.000994s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000994s | 0.001064s | 0.001029s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000979s | 0.001004s | 0.001005s | byte equality observed |
| variant_hash.test | 10 | 0.000967s | 0.001015s | 0.000987s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000977s | 0.000984s | 0.001007s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000985s | 0.000992s | 0.001019s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000990s | 0.001001s | 0.000994s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000968s | 0.001010s | 0.000990s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000993s | 0.000985s | 0.001014s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000991s | 0.000989s | 0.000995s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000978s | 0.000996s | 0.001002s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000988s | 0.000974s | 0.001012s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000995s | 0.000980s | 0.001025s | byte equality observed |
| variant_index_type_256.test | 10 | 0.001005s | 0.001003s | 0.001000s | byte equality observed |
| variant_index_type_257.test | 10 | 0.001003s | 0.000991s | 0.001018s | byte equality observed |
| variant_issue_55.test | 10 | 0.000991s | 0.000996s | 0.001037s | byte equality observed |
| variant_json_value_from.test | 10 | 0.001038s | 0.001015s | 0.001056s | byte equality observed |
| variant_json_value_to.test | 10 | 0.001049s | 0.001023s | 0.001043s | byte equality observed |
| variant_lt_gt.test | 10 | 0.001005s | 0.000972s | 0.000993s | byte equality observed |
| variant_many_types.test | 10 | 0.001053s | 0.001012s | 0.001063s | byte equality observed |
| variant_move_assign.test | 10 | 0.001010s | 0.001010s | 0.001022s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.001037s | 0.001004s | 0.001055s | byte equality observed |
| variant_move_construct.test | 10 | 0.001006s | 0.001006s | 0.001005s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.001013s | 0.001044s | 0.001032s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.001035s | 0.001019s | 0.001013s | byte equality observed |
| variant_size.test | 10 | 0.000999s | 0.001009s | 0.001011s | byte equality observed |
| variant_special.test | 10 | 0.001134s | 0.001120s | 0.001067s | byte equality observed |
| variant_subset.test | 10 | 0.001035s | 0.001023s | 0.001035s | byte equality observed |
| variant_subset_nx.test | 10 | 0.001001s | 0.001007s | 0.001007s | byte equality observed |
| variant_swap.test | 10 | 0.001022s | 0.000992s | 0.001030s | byte equality observed |
| variant_trivial.test | 10 | 0.001094s | 0.001087s | 0.001039s | byte equality observed |
| variant_value_assign.test | 10 | 0.001014s | 0.001002s | 0.001009s | byte equality observed |
| variant_value_construct.test | 10 | 0.001028s | 0.000986s | 0.001002s | byte equality observed |
| variant_valueless.test | 10 | 0.001041s | 0.001037s | 0.001036s | byte equality observed |
| variant_visit.test | 10 | 0.001032s | 0.001020s | 0.001019s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.001007s | 0.000984s | 0.000981s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000989s | 0.000969s | 0.001002s | byte equality observed |
| variant_visit_r.test | 10 | 0.001054s | 0.000976s | 0.001025s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
