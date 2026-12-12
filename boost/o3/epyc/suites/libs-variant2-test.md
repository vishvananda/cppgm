# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.172124 | 0.343745 | 0.573233 | 0.001924 | 0.000831 | 0.001919 |
| variant_size.test | RUN | 0.266135 | 0.856654 | 1.052181 | 0.002436 | 0.001935 | 0.001996 |
| variant_alternative.test | RUN | 0.369583 | 2.670258 | 1.662165 | 0.002052 | 0.001985 | 0.001914 |
| variant_holds_alternative.test | RUN | 0.257944 | 0.661885 | 1.077022 | 0.001887 | 0.002172 | 0.002004 |
| variant_holds_alternative_cx.test | COMPILE | 0.166428 | 0.381017 | 0.611897 | — | — | — |
| variant_get_by_index.test | RUN | 0.427199 | 2.851123 | 2.082722 | 0.001868 | 0.001966 | 0.002042 |
| variant_get_by_index_cx.test | COMPILE | 0.173128 | 0.393870 | 0.635278 | — | — | — |
| variant_get_by_type.test | RUN | 0.453012 | 3.022898 | 2.252507 | 0.002305 | 0.001845 | 0.001993 |
| variant_get_by_type_cx.test | COMPILE | 0.154721 | 0.350201 | 0.533074 | — | — | — |
| variant_default_construct.test | RUN | 0.397778 | 2.279407 | 1.825526 | 0.001953 | 0.001707 | 0.001857 |
| variant_default_construct_cx.test | COMPILE | 0.177083 | 0.336828 | 0.618134 | — | — | — |
| variant_copy_construct.test | RUN | 0.618408 | 3.781299 | 3.241761 | 0.001553 | 0.001932 | 0.001976 |
| variant_copy_construct_cx.test | COMPILE | 0.198941 | 0.422403 | 0.713433 | — | — | — |
| variant_move_construct.test | RUN | 0.591368 | 3.280228 | 3.006986 | 0.001950 | 0.001568 | 0.001960 |
| variant_move_construct_cx.test | COMPILE | 0.154914 | 0.357057 | 0.539028 | — | — | — |
| variant_value_construct.test | RUN | 0.311024 | 0.868809 | 1.301860 | 0.001926 | 0.001900 | 0.002048 |
| variant_value_construct_cx.test | COMPILE | 0.179503 | 0.387779 | 0.641496 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.325009 | 0.835418 | 1.260055 | 0.001864 | 0.001857 | 0.002050 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.177086 | 0.389040 | 0.608338 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.324399 | 0.872940 | 1.323953 | 0.001938 | 0.001966 | 0.002028 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.173614 | 0.400697 | 0.646238 | — | — | — |
| variant_copy_assign.test | RUN | 0.417059 | 2.642106 | 2.022478 | 0.001928 | 0.001894 | 0.001581 |
| variant_copy_assign_cx.test | COMPILE | 0.161859 | 0.344617 | 0.540862 | — | — | — |
| variant_move_assign.test | RUN | 0.417887 | 2.610193 | 1.983596 | 0.001868 | 0.002141 | 0.001806 |
| variant_move_assign_cx.test | COMPILE | 0.160849 | 0.347789 | 0.539752 | — | — | — |
| variant_value_assign.test | RUN | 0.322904 | 0.934670 | 1.430184 | 0.001963 | 0.001936 | 0.001618 |
| variant_value_assign_cx.test | COMPILE | 0.151279 | 0.330035 | 0.509621 | — | — | — |
| variant_emplace_index.test | RUN | 0.368404 | 1.116333 | 1.623656 | 0.001856 | 0.002090 | 0.002002 |
| variant_emplace_index_cx.test | COMPILE | 0.156004 | 0.358096 | 0.539439 | — | — | — |
| variant_emplace_type.test | RUN | 0.335819 | 0.939749 | 1.431363 | 0.001925 | 0.002068 | 0.001930 |
| variant_emplace_type_cx.test | COMPILE | 0.160603 | 0.341069 | 0.542895 | — | — | — |
| variant_swap.test | RUN | 0.350311 | 1.168945 | 1.509781 | 0.001875 | 0.002027 | 0.001659 |
| variant_eq_ne.test | RUN | 0.284113 | 0.710052 | 1.085517 | 0.001748 | 0.002154 | 0.001857 |
| variant_eq_ne_cx.test | COMPILE | 0.156403 | 0.355438 | 0.494589 | — | — | — |
| variant_lt_gt.test | RUN | 0.291579 | 0.824884 | 1.172408 | 0.001906 | 0.002074 | 0.001996 |
| variant_lt_gt_cx.test | COMPILE | 0.159291 | 0.350491 | 0.510146 | — | — | — |
| variant_destroy.test | RUN | 0.289299 | 0.821599 | 1.178094 | 0.002008 | 0.002046 | 0.001958 |
| variant_visit.test | RUN | 1.785495 | 6.131681 | 18.054832 | 0.002014 | 0.002056 | 0.002005 |
| variant_convert_construct.test | RUN | 0.365745 | 1.072923 | 1.645606 | 0.002022 | 0.002112 | 0.001924 |
| variant_subset.test | RUN | 0.377214 | 1.156883 | 1.684268 | 0.001821 | 0.001780 | 0.001622 |
| variant_valueless.test | RUN | 0.295869 | 0.762466 | 1.223146 | 0.001912 | 0.001879 | 0.001768 |
| variant_copy_construct_throw.test | RUN | 0.214565 | 0.557212 | 0.848636 | 0.002025 | 0.001812 | 0.002051 |
| variant_move_construct_throw.test | RUN | 0.218033 | 0.555258 | 0.848953 | 0.001892 | 0.001838 | 0.001746 |
| variant_convert_construct_throw.test | RUN | 0.223503 | 0.610352 | 0.900201 | 0.001887 | 0.002017 | 0.001758 |
| variant_copy_assign_throw.test | RUN | 0.210866 | 0.533922 | 0.877395 | 0.001935 | 0.002140 | 0.002054 |
| variant_move_assign_throw.test | RUN | 0.207815 | 0.524672 | 0.843827 | 0.002012 | 0.002116 | 0.001986 |
| variant_get_by_index_nx.test | RUN | 0.503984 | 2.489718 | 2.063367 | 0.001994 | 0.002112 | 0.001977 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.179263 | 0.418495 | 0.630064 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.487149 | 2.718493 | 2.176086 | 0.001976 | 0.001963 | 0.001932 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.150318 | 0.344141 | 0.550761 | — | — | — |
| variant_subset_nx.test | RUN | 0.399171 | 1.105881 | 1.750869 | 0.002048 | 0.001943 | 0.001765 |
| variant_hash.test | RUN | 0.386809 | 1.275447 | 1.698868 | 0.002050 | 0.002088 | 0.001982 |
| variant_trivial.test | RUN | 2.129712 | 6.854348 | 11.799090 | 0.002080 | 0.002145 | 0.002078 |
| variant_special.test | RUN | 2.190393 | 7.535122 | 11.893038 | 0.002100 | 0.002355 | 0.002080 |
| variant_visit_derived.test | RUN | 0.282715 | 0.669318 | 1.209699 | 0.002037 | 0.001989 | 0.001945 |
| variant_many_types.test | RUN | 2.316557 | 9.733511 | 16.447737 | 0.001982 | 0.002015 | 0.001842 |
| variant_visit_r.test | RUN | 1.005095 | 3.029993 | 6.044159 | 0.001972 | 0.002153 | 0.001634 |
| variant_derived_construct.test | COMPILE | 0.153949 | 0.317659 | 0.606536 | — | — | — |
| variant_visit_by_index.test | RUN | 0.358539 | 0.834253 | 1.548020 | 0.001636 | 0.001940 | 0.002128 |
| variant_ostream_insert.test | RUN | 0.243650 | 0.738017 | 1.098483 | 0.002010 | 0.001990 | 0.002062 |
| is_output_streamable.test | RUN | 0.307975 | 1.508697 | 1.416741 | 0.001837 | 0.002213 | 0.002086 |
| variant_json_value_from.test | RUN | 0.489453 | 1.148126 | 1.874991 | 0.002194 | 0.002194 | 0.001637 |
| variant_json_value_to.test | RUN | 0.583881 | 1.616819 | 2.354614 | 0.001930 | 0.001958 | 0.002002 |
| variant_uses_double_storage.test | COMPILE | 0.168243 | 0.357528 | 0.648904 | — | — | — |
| variant_derived_construct2.test | RUN | 0.221548 | 0.571283 | 0.922603 | 0.001811 | 0.002084 | 0.001977 |
| variant_visit_cx.test | COMPILE | 0.163072 | 0.351205 | 0.496373 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.157712 | 0.330778 | 0.530774 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.156680 | 0.330477 | 0.534587 | — | — | — |
| variant_index_type_126.test | RUN | 1.338413 | 3.273114 | 7.570122 | 0.001951 | 0.002040 | 0.001972 |
| variant_index_type_127.test | RUN | 1.366883 | 3.302678 | 7.730100 | 0.001837 | 0.001890 | 0.002206 |
| variant_index_type_128.test | RUN | 1.383468 | 3.385764 | 7.834711 | 0.001783 | 0.002054 | 0.001984 |
| variant_index_type_129.test | RUN | 1.381947 | 3.342478 | 7.788298 | 0.001928 | 0.001830 | 0.001908 |
| variant_index_type_254.test | RUN | 4.635875 | 11.888729 | 22.001763 | 0.001903 | 0.002077 | 0.002056 |
| variant_index_type_255.test | RUN | 4.583670 | 11.801149 | 22.121304 | 0.001944 | 0.002064 | 0.001877 |
| variant_index_type_256.test | RUN | 4.817516 | 11.927038 | 22.311117 | 0.001693 | 0.001810 | 0.001975 |
| variant_index_type_257.test | RUN | 4.719705 | 12.133705 | 22.910299 | 0.001732 | 0.001413 | 0.002070 |
| variant_default_construct_cx_2.test | COMPILE | 0.150425 | 0.343820 | 0.568782 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.153708 | 0.376046 | 0.529535 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.140611 | 0.328098 | 0.536792 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.155484 | 0.335940 | 0.533583 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.154618 | 0.341865 | 0.528107 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.151324 | 0.315718 | 0.490147 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.121372 | 0.292054 | 0.456839 | — | — | — |
| variant_issue_55.test | RUN | 0.197798 | 0.503547 | 0.783871 | 0.001309 | 0.001446 | 0.001441 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.983× | 0.990×, 0.977× | 1.001× |
| clang | 0.989× | 0.980×, 0.998× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.001430s | 0.001468s | 0.001435s | byte equality observed |
| quick.test | 10 | 0.001404s | 0.000655s | 0.001410s | byte equality observed |
| variant_alternative.test | 10 | 0.001431s | 0.001459s | 0.001416s | byte equality observed |
| variant_convert_construct.test | 10 | 0.001437s | 0.001473s | 0.001410s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.001489s | 0.001477s | 0.001452s | byte equality observed |
| variant_copy_assign.test | 9 | 0.001462s | 0.001450s | 0.001409s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.001458s | 0.001440s | 0.001447s | byte equality observed |
| variant_copy_construct.test | 10 | 0.001461s | 0.001525s | 0.001440s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.001466s | 0.001453s | 0.001445s | byte equality observed |
| variant_default_construct.test | 10 | 0.001446s | 0.001453s | 0.001417s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.001445s | 0.001391s | 0.001425s | byte equality observed |
| variant_destroy.test | 10 | 0.001436s | 0.001438s | 0.001417s | byte equality observed |
| variant_emplace_index.test | 10 | 0.001458s | 0.001449s | 0.001419s | byte equality observed |
| variant_emplace_type.test | 10 | 0.001428s | 0.001414s | 0.001422s | byte equality observed |
| variant_eq_ne.test | 10 | 0.001460s | 0.001439s | 0.001449s | byte equality observed |
| variant_get_by_index.test | 10 | 0.001519s | 0.001582s | 0.001461s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.001467s | 0.001401s | 0.001435s | byte equality observed |
| variant_get_by_type.test | 10 | 0.001509s | 0.001509s | 0.001485s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.001459s | 0.001460s | 0.001421s | byte equality observed |
| variant_hash.test | 10 | 0.001460s | 0.001496s | 0.001431s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.001451s | 0.001440s | 0.001398s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.001455s | 0.001449s | 0.001442s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.001477s | 0.001482s | 0.001454s | byte equality observed |
| variant_index_type_126.test | 10 | 0.001430s | 0.001403s | 0.001430s | byte equality observed |
| variant_index_type_127.test | 10 | 0.001429s | 0.001430s | 0.001421s | byte equality observed |
| variant_index_type_128.test | 10 | 0.001406s | 0.001442s | 0.001417s | byte equality observed |
| variant_index_type_129.test | 10 | 0.001435s | 0.001430s | 0.001427s | byte equality observed |
| variant_index_type_254.test | 10 | 0.001429s | 0.001406s | 0.001413s | byte equality observed |
| variant_index_type_255.test | 10 | 0.001447s | 0.001410s | 0.001418s | byte equality observed |
| variant_index_type_256.test | 10 | 0.001449s | 0.001414s | 0.001415s | byte equality observed |
| variant_index_type_257.test | 10 | 0.001445s | 0.001428s | 0.001425s | byte equality observed |
| variant_issue_55.test | 10 | 0.001464s | 0.001467s | 0.001427s | byte equality observed |
| variant_json_value_from.test | 10 | 0.001481s | 0.001501s | 0.001476s | byte equality observed |
| variant_json_value_to.test | 10 | 0.001494s | 0.001477s | 0.001428s | byte equality observed |
| variant_lt_gt.test | 10 | 0.001436s | 0.001433s | 0.001450s | byte equality observed |
| variant_many_types.test | 10 | 0.001465s | 0.001474s | 0.001455s | byte equality observed |
| variant_move_assign.test | 10 | 0.001442s | 0.001430s | 0.001434s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.001480s | 0.001465s | 0.001436s | byte equality observed |
| variant_move_construct.test | 10 | 0.001436s | 0.001434s | 0.001443s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.001465s | 0.001459s | 0.001473s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.001443s | 0.001427s | 0.001446s | byte equality observed |
| variant_size.test | 10 | 0.001447s | 0.001402s | 0.001410s | byte equality observed |
| variant_special.test | 10 | 0.001540s | 0.001481s | 0.001474s | byte equality observed |
| variant_subset.test | 10 | 0.001465s | 0.001456s | 0.001463s | byte equality observed |
| variant_subset_nx.test | 10 | 0.001432s | 0.001418s | 0.001421s | byte equality observed |
| variant_swap.test | 10 | 0.001473s | 0.001426s | 0.001425s | byte equality observed |
| variant_trivial.test | 10 | 0.001492s | 0.001487s | 0.001443s | byte equality observed |
| variant_value_assign.test | 10 | 0.001461s | 0.001439s | 0.001427s | byte equality observed |
| variant_value_construct.test | 10 | 0.001444s | 0.001451s | 0.001432s | byte equality observed |
| variant_valueless.test | 10 | 0.001499s | 0.001501s | 0.001480s | byte equality observed |
| variant_visit.test | 10 | 0.001457s | 0.001439s | 0.001440s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.001431s | 0.001439s | 0.001458s | byte equality observed |
| variant_visit_derived.test | 10 | 0.001393s | 0.001390s | 0.001427s | byte equality observed |
| variant_visit_r.test | 10 | 0.001453s | 0.001415s | 0.001432s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
