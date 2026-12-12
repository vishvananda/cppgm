# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.129235 | 0.280754 | 0.294287 | 0.002782 | 0.001119 | 0.002069 |
| variant_size.test | RUN | 0.213904 | 0.653125 | 0.587385 | 0.002042 | 0.002054 | 0.001507 |
| variant_alternative.test | RUN | 0.281914 | 2.107638 | 1.025747 | 0.002442 | 0.003669 | 0.001492 |
| variant_holds_alternative.test | RUN | 0.206856 | 0.491072 | 0.577746 | 0.002122 | 0.003094 | 0.002467 |
| variant_holds_alternative_cx.test | COMPILE | 0.137801 | 0.308389 | 0.306903 | — | — | — |
| variant_get_by_index.test | RUN | 0.322593 | 2.343558 | 1.237569 | 0.002080 | 0.001706 | 0.001612 |
| variant_get_by_index_cx.test | COMPILE | 0.135892 | 0.318723 | 0.324587 | — | — | — |
| variant_get_by_type.test | RUN | 0.335712 | 2.415906 | 1.301493 | 0.001942 | 0.002164 | 0.001552 |
| variant_get_by_type_cx.test | COMPILE | 0.120789 | 0.283275 | 0.270844 | — | — | — |
| variant_default_construct.test | RUN | 0.325149 | 1.776884 | 1.052797 | 0.002413 | 0.002105 | 0.001663 |
| variant_default_construct_cx.test | COMPILE | 0.144517 | 0.267646 | 0.324599 | — | — | — |
| variant_copy_construct.test | RUN | 0.553971 | 3.077885 | 1.992493 | 0.002439 | 0.002986 | 0.001441 |
| variant_copy_construct_cx.test | COMPILE | 0.169508 | 0.331482 | 0.436501 | — | — | — |
| variant_move_construct.test | RUN | 0.524859 | 2.566519 | 1.765714 | 0.002212 | 0.002456 | 0.001404 |
| variant_move_construct_cx.test | COMPILE | 0.141514 | 0.269079 | 0.273209 | — | — | — |
| variant_value_construct.test | RUN | 0.281727 | 0.643754 | 0.738650 | 0.002360 | 0.002607 | 0.001477 |
| variant_value_construct_cx.test | COMPILE | 0.193425 | 0.303935 | 0.379923 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.294296 | 0.675180 | 0.729995 | 0.002124 | 0.002566 | 0.001206 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.163275 | 0.324401 | 0.325132 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.287386 | 0.673410 | 0.728962 | 0.001809 | 0.002126 | 0.001316 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.156571 | 0.296062 | 0.347753 | — | — | — |
| variant_copy_assign.test | RUN | 0.372179 | 2.099808 | 1.160283 | 0.003412 | 0.001854 | 0.001284 |
| variant_copy_assign_cx.test | COMPILE | 0.141432 | 0.261386 | 0.263654 | — | — | — |
| variant_move_assign.test | RUN | 0.360995 | 2.087435 | 1.140875 | 0.002710 | 0.002423 | 0.001401 |
| variant_move_assign_cx.test | COMPILE | 0.128562 | 0.288255 | 0.269893 | — | — | — |
| variant_value_assign.test | RUN | 0.304400 | 0.735355 | 0.785321 | 0.002182 | 0.002540 | 0.001307 |
| variant_value_assign_cx.test | COMPILE | 0.127752 | 0.260128 | 0.280035 | — | — | — |
| variant_emplace_index.test | RUN | 0.331573 | 0.886698 | 0.869295 | 0.002090 | 0.002264 | 0.001459 |
| variant_emplace_index_cx.test | COMPILE | 0.141811 | 0.259312 | 0.272592 | — | — | — |
| variant_emplace_type.test | RUN | 0.277617 | 0.750543 | 0.761161 | 0.001554 | 0.001705 | 0.002666 |
| variant_emplace_type_cx.test | COMPILE | 0.123436 | 0.274294 | 0.273567 | — | — | — |
| variant_swap.test | RUN | 0.280636 | 0.913405 | 0.859555 | 0.001715 | 0.002375 | 0.001209 |
| variant_eq_ne.test | RUN | 0.226747 | 0.558879 | 0.613623 | 0.002161 | 0.001855 | 0.001487 |
| variant_eq_ne_cx.test | COMPILE | 0.117073 | 0.259946 | 0.295649 | — | — | — |
| variant_lt_gt.test | RUN | 0.208345 | 0.648338 | 0.628590 | 0.001772 | 0.002306 | 0.001392 |
| variant_lt_gt_cx.test | COMPILE | 0.111830 | 0.274498 | 0.276959 | — | — | — |
| variant_destroy.test | RUN | 0.206834 | 0.635443 | 0.642020 | 0.001558 | 0.002677 | 0.001416 |
| variant_visit.test | RUN | 1.310344 | 6.143011 | 11.264648 | 0.001618 | 0.002931 | 0.001324 |
| variant_convert_construct.test | RUN | 0.266444 | 0.843913 | 0.895611 | 0.001745 | 0.002429 | 0.001338 |
| variant_subset.test | RUN | 0.267439 | 0.912821 | 1.005696 | 0.001770 | 0.002314 | 0.001848 |
| variant_valueless.test | RUN | 0.192579 | 0.586366 | 0.667280 | 0.001978 | 0.002036 | 0.001364 |
| variant_copy_construct_throw.test | RUN | 0.160564 | 0.851135 | 0.451105 | 0.002240 | 0.002275 | 0.001361 |
| variant_move_construct_throw.test | RUN | 0.163687 | 0.977785 | 0.444851 | 0.001805 | 0.003893 | 0.002220 |
| variant_convert_construct_throw.test | RUN | 0.156323 | 0.953402 | 0.478536 | 0.001705 | 0.002407 | 0.002182 |
| variant_copy_assign_throw.test | RUN | 0.155657 | 0.392511 | 0.468255 | 0.002854 | 0.002740 | 0.001211 |
| variant_move_assign_throw.test | RUN | 0.168860 | 0.405802 | 0.445854 | 0.001896 | 0.002636 | 0.001285 |
| variant_get_by_index_nx.test | RUN | 0.385955 | 1.922635 | 1.135618 | 0.001883 | 0.002078 | 0.001420 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.121903 | 0.296724 | 0.325478 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.366921 | 2.156030 | 1.229282 | 0.002034 | 0.002574 | 0.001364 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.101148 | 0.267436 | 0.266351 | — | — | — |
| variant_subset_nx.test | RUN | 0.283120 | 0.875320 | 0.957181 | 0.001910 | 0.002446 | 0.001242 |
| variant_hash.test | RUN | 0.298643 | 1.005214 | 0.866568 | 0.001787 | 0.002272 | 0.001629 |
| variant_trivial.test | RUN | 1.888292 | 6.200164 | 6.650436 | 0.001923 | 0.002783 | 0.001426 |
| variant_special.test | RUN | 1.858204 | 6.756027 | 7.078066 | 0.002466 | 0.003730 | 0.001265 |
| variant_visit_derived.test | RUN | 0.198552 | 0.548392 | 0.637987 | 0.002034 | 0.002750 | 0.001422 |
| variant_many_types.test | RUN | 2.112503 | 8.506573 | 9.542227 | 0.001358 | 0.002620 | 0.001556 |
| variant_visit_r.test | RUN | 0.785466 | 2.530117 | 3.758220 | 0.002557 | 0.001931 | 0.001599 |
| variant_derived_construct.test | COMPILE | 0.140468 | 0.264498 | 0.288763 | — | — | — |
| variant_visit_by_index.test | RUN | 0.256121 | 0.699958 | 0.861501 | 0.003302 | 0.001963 | 0.001661 |
| variant_ostream_insert.test | RUN | 0.182209 | 0.563692 | 0.559035 | 0.002532 | 0.002539 | 0.001539 |
| is_output_streamable.test | RUN | 0.285019 | 1.138129 | 0.791366 | 0.001686 | 0.002722 | 0.002533 |
| variant_json_value_from.test | RUN | 0.340542 | 0.969993 | 1.040784 | 0.001814 | 0.002351 | 0.001726 |
| variant_json_value_to.test | RUN | 0.430160 | 1.308199 | 1.368061 | 0.002032 | 0.002760 | 0.001324 |
| variant_uses_double_storage.test | COMPILE | 0.120444 | 0.286898 | 0.324454 | — | — | — |
| variant_derived_construct2.test | RUN | 0.174905 | 0.446424 | 0.480824 | 0.001464 | 0.002202 | 0.001133 |
| variant_visit_cx.test | COMPILE | 0.111761 | 0.260375 | 0.264595 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.103640 | 0.258226 | 0.280153 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.102641 | 0.248026 | 0.285102 | — | — | — |
| variant_index_type_126.test | RUN | 1.248383 | 2.786528 | 4.129311 | 0.002016 | 0.002154 | 0.002126 |
| variant_index_type_127.test | RUN | 1.254348 | 2.812261 | 4.277419 | 0.001878 | 0.002523 | 0.001326 |
| variant_index_type_128.test | RUN | 1.313787 | 2.891613 | 4.316787 | 0.001733 | 0.002311 | 0.001350 |
| variant_index_type_129.test | RUN | 1.323385 | 2.876200 | 4.301312 | 0.002752 | 0.002719 | 0.001320 |
| variant_index_type_254.test | RUN | 4.661172 | 10.379077 | 13.227405 | 0.002337 | 0.002335 | 0.001442 |
| variant_index_type_255.test | RUN | 4.683351 | 10.985719 | 13.780704 | 0.002509 | 0.002874 | 0.001447 |
| variant_index_type_256.test | RUN | 4.762754 | 10.941300 | 13.844952 | 0.002729 | 0.001867 | 0.001384 |
| variant_index_type_257.test | RUN | 4.779196 | 11.011625 | 13.783630 | 0.002694 | 0.001545 | 0.001271 |
| variant_default_construct_cx_2.test | COMPILE | 0.123993 | 0.246809 | 0.306112 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.107849 | 0.245328 | 0.302561 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.126104 | 0.262845 | 0.255963 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.125676 | 0.267485 | 0.262382 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.120522 | 0.270972 | 0.264837 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.082725 | 0.273683 | 0.253904 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.103415 | 0.253746 | 0.245113 | — | — | — |
| variant_issue_55.test | RUN | 0.168424 | 0.417792 | 0.429289 | 0.001068 | 0.001036 | 0.000876 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.075×† | 1.106×, 1.043× | 1.034× |
| clang | 0.997×† | 1.003×, 0.990× | 1.107× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000847s | 0.001000s | 0.000811s | byte equality observed |
| quick.test | 10 | 0.000823s | 0.000436s | 0.000802s | byte equality observed |
| variant_alternative.test | 10 | 0.000857s | 0.000978s | 0.000786s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000875s | 0.000999s | 0.000804s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000867s | 0.001017s | 0.000848s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000868s | 0.000968s | 0.000836s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000881s | 0.001004s | 0.000815s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000890s | 0.000977s | 0.000824s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000852s | 0.000972s | 0.000856s | byte equality observed |
| variant_default_construct.test | 10 | 0.000848s | 0.000963s | 0.000834s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000873s | 0.000951s | 0.000822s | byte equality observed |
| variant_destroy.test | 10 | 0.000880s | 0.000956s | 0.000828s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000866s | 0.000964s | 0.000823s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000849s | 0.000942s | 0.000840s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000849s | 0.000966s | 0.000824s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000921s | 0.001037s | 0.000870s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000863s | 0.000963s | 0.000827s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000893s | 0.001051s | 0.000818s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000870s | 0.000981s | 0.000809s | byte equality observed |
| variant_hash.test | 10 | 0.000865s | 0.000990s | 0.000809s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000864s | 0.001013s | 0.000816s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000859s | 0.001002s | 0.000805s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000876s | 0.000959s | 0.000839s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000850s | 0.000948s | 0.000806s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000852s | 0.000934s | 0.000801s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000860s | 0.000951s | 0.000816s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000839s | 0.000946s | 0.000822s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000867s | 0.000939s | 0.000855s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000854s | 0.000945s | 0.000831s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000855s | 0.000930s | 0.000836s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000854s | 0.000938s | 0.000819s | byte equality observed |
| variant_issue_55.test | 10 | 0.000839s | 0.000945s | 0.000812s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000894s | 0.000979s | 0.000845s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000879s | 0.001020s | 0.000847s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000822s | 0.000955s | 0.000808s | byte equality observed |
| variant_many_types.test | 10 | 0.000848s | 0.000977s | 0.000829s | byte equality observed |
| variant_move_assign.test | 10 | 0.000836s | 0.000967s | 0.000840s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000860s | 0.000974s | 0.000837s | byte equality observed |
| variant_move_construct.test | 10 | 0.000864s | 0.000963s | 0.000841s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000867s | 0.000972s | 0.000857s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000883s | 0.000996s | 0.000867s | byte equality observed |
| variant_size.test | 10 | 0.000803s | 0.001004s | 0.000827s | byte equality observed |
| variant_special.test | 10 | 0.000899s | 0.001066s | 0.000888s | byte equality observed |
| variant_subset.test | 10 | 0.000868s | 0.000978s | 0.000869s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000864s | 0.000981s | 0.000816s | byte equality observed |
| variant_swap.test | 10 | 0.000870s | 0.000972s | 0.000831s | byte equality observed |
| variant_trivial.test | 10 | 0.000911s | 0.001050s | 0.000851s | byte equality observed |
| variant_value_assign.test | 10 | 0.000861s | 0.000988s | 0.000835s | byte equality observed |
| variant_value_construct.test | 10 | 0.000841s | 0.000963s | 0.000810s | byte equality observed |
| variant_valueless.test | 10 | 0.000884s | 0.000996s | 0.000840s | byte equality observed |
| variant_visit.test | 10 | 0.000857s | 0.001010s | 0.000826s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000842s | 0.001028s | 0.000824s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000837s | 0.000959s | 0.000818s | byte equality observed |
| variant_visit_r.test | 10 | 0.000823s | 0.001026s | 0.000799s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
