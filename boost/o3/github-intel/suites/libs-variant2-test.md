# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.090436 | 0.205018 | 0.269335 | 0.001070 | 0.000529 | 0.000995 |
| variant_size.test | RUN | 0.151496 | 0.513432 | 0.526412 | 0.001047 | 0.001301 | 0.001088 |
| variant_alternative.test | RUN | 0.207432 | 1.726527 | 0.921458 | 0.001165 | 0.001273 | 0.001028 |
| variant_holds_alternative.test | RUN | 0.137811 | 0.380353 | 0.514740 | 0.001088 | 0.001221 | 0.001018 |
| variant_holds_alternative_cx.test | COMPILE | 0.090281 | 0.216663 | 0.287216 | — | — | — |
| variant_get_by_index.test | RUN | 0.235702 | 1.891165 | 1.143476 | 0.001069 | 0.001229 | 0.001222 |
| variant_get_by_index_cx.test | COMPILE | 0.091007 | 0.230157 | 0.294352 | — | — | — |
| variant_get_by_type.test | RUN | 0.252211 | 1.993004 | 1.216124 | 0.001075 | 0.001228 | 0.001119 |
| variant_get_by_type_cx.test | COMPILE | 0.081631 | 0.200092 | 0.253343 | — | — | — |
| variant_default_construct.test | RUN | 0.226064 | 1.498013 | 0.967267 | 0.001071 | 0.001295 | 0.001038 |
| variant_default_construct_cx.test | COMPILE | 0.089925 | 0.222359 | 0.300531 | — | — | — |
| variant_copy_construct.test | RUN | 0.364429 | 2.467170 | 1.808168 | 0.001058 | 0.001040 | 0.001305 |
| variant_copy_construct_cx.test | COMPILE | 0.101327 | 0.246384 | 0.335917 | — | — | — |
| variant_move_construct.test | RUN | 0.333988 | 2.132121 | 1.591656 | 0.001088 | 0.001209 | 0.001055 |
| variant_move_construct_cx.test | COMPILE | 0.079187 | 0.204232 | 0.247086 | — | — | — |
| variant_value_construct.test | RUN | 0.181358 | 0.529924 | 0.657033 | 0.001092 | 0.001324 | 0.001164 |
| variant_value_construct_cx.test | COMPILE | 0.092439 | 0.233464 | 0.305824 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.176228 | 0.524616 | 0.683746 | 0.000998 | 0.001336 | 0.001092 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.093991 | 0.235015 | 0.311777 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.174145 | 0.520786 | 0.657440 | 0.001099 | 0.001160 | 0.001033 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.098211 | 0.231908 | 0.303177 | — | — | — |
| variant_copy_assign.test | RUN | 0.247408 | 1.681564 | 1.080719 | 0.001018 | 0.001287 | 0.001147 |
| variant_copy_assign_cx.test | COMPILE | 0.082363 | 0.202881 | 0.247288 | — | — | — |
| variant_move_assign.test | RUN | 0.240677 | 1.711754 | 1.067757 | 0.000973 | 0.001164 | 0.001105 |
| variant_move_assign_cx.test | COMPILE | 0.081896 | 0.201303 | 0.253547 | — | — | — |
| variant_value_assign.test | RUN | 0.182618 | 0.579468 | 0.731139 | 0.001055 | 0.001227 | 0.001032 |
| variant_value_assign_cx.test | COMPILE | 0.080637 | 0.196874 | 0.252552 | — | — | — |
| variant_emplace_index.test | RUN | 0.199071 | 0.681468 | 0.808202 | 0.001071 | 0.001231 | 0.001052 |
| variant_emplace_index_cx.test | COMPILE | 0.081705 | 0.191864 | 0.250141 | — | — | — |
| variant_emplace_type.test | RUN | 0.187067 | 0.576821 | 0.723370 | 0.001034 | 0.001177 | 0.001075 |
| variant_emplace_type_cx.test | COMPILE | 0.084201 | 0.205778 | 0.258351 | — | — | — |
| variant_swap.test | RUN | 0.196094 | 0.726349 | 0.778915 | 0.001109 | 0.001168 | 0.001036 |
| variant_eq_ne.test | RUN | 0.154161 | 0.418824 | 0.541301 | 0.001040 | 0.001150 | 0.001106 |
| variant_eq_ne_cx.test | COMPILE | 0.081440 | 0.197040 | 0.251441 | — | — | — |
| variant_lt_gt.test | RUN | 0.156630 | 0.496940 | 0.576751 | 0.001071 | 0.001241 | 0.001074 |
| variant_lt_gt_cx.test | COMPILE | 0.082204 | 0.190784 | 0.243268 | — | — | — |
| variant_destroy.test | RUN | 0.159953 | 0.500166 | 0.597569 | 0.001007 | 0.001293 | 0.001041 |
| variant_visit.test | RUN | 1.033216 | 3.760785 | 10.382062 | 0.001051 | 0.001333 | 0.001056 |
| variant_convert_construct.test | RUN | 0.207356 | 0.646936 | 0.833551 | 0.001016 | 0.001122 | 0.001025 |
| variant_subset.test | RUN | 0.214285 | 0.689644 | 0.894861 | 0.001191 | 0.001186 | 0.001130 |
| variant_valueless.test | RUN | 0.149220 | 0.463370 | 0.577493 | 0.001090 | 0.001205 | 0.001005 |
| variant_copy_construct_throw.test | RUN | 0.125077 | 0.329347 | 0.405242 | 0.001078 | 0.001309 | 0.001025 |
| variant_move_construct_throw.test | RUN | 0.118760 | 0.328365 | 0.417166 | 0.001034 | 0.001480 | 0.001136 |
| variant_convert_construct_throw.test | RUN | 0.123583 | 0.361642 | 0.431899 | 0.001047 | 0.001382 | 0.001112 |
| variant_copy_assign_throw.test | RUN | 0.119034 | 0.313292 | 0.400373 | 0.001062 | 0.001188 | 0.001043 |
| variant_move_assign_throw.test | RUN | 0.114991 | 0.309838 | 0.405550 | 0.001042 | 0.001284 | 0.001035 |
| variant_get_by_index_nx.test | RUN | 0.293644 | 1.595369 | 1.077060 | 0.001053 | 0.001202 | 0.001090 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.093738 | 0.220429 | 0.288772 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.296954 | 1.787606 | 1.170427 | 0.001150 | 0.001281 | 0.001031 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.082041 | 0.200697 | 0.248712 | — | — | — |
| variant_subset_nx.test | RUN | 0.221820 | 0.676511 | 0.890966 | 0.001178 | 0.001204 | 0.001028 |
| variant_hash.test | RUN | 0.211854 | 0.780126 | 0.801470 | 0.001073 | 0.001321 | 0.001131 |
| variant_trivial.test | RUN | 1.234401 | 4.525181 | 5.834358 | 0.001131 | 0.001133 | 0.001084 |
| variant_special.test | RUN | 1.203028 | 4.802000 | 6.281416 | 0.001172 | 0.001392 | 0.001108 |
| variant_visit_derived.test | RUN | 0.155470 | 0.414422 | 0.617159 | 0.001132 | 0.001312 | 0.001101 |
| variant_many_types.test | RUN | 1.369804 | 5.999743 | 8.513718 | 0.001053 | 0.001208 | 0.001138 |
| variant_visit_r.test | RUN | 0.579054 | 1.837334 | 3.397797 | 0.001256 | 0.001167 | 0.001106 |
| variant_derived_construct.test | COMPILE | 0.089168 | 0.204487 | 0.259259 | — | — | — |
| variant_visit_by_index.test | RUN | 0.190998 | 0.533339 | 0.793882 | 0.001294 | 0.001160 | 0.001096 |
| variant_ostream_insert.test | RUN | 0.138224 | 0.436746 | 0.487595 | 0.001290 | 0.001118 | 0.001120 |
| is_output_streamable.test | RUN | 0.183901 | 0.915442 | 0.725331 | 0.001004 | 0.001172 | 0.001078 |
| variant_json_value_from.test | RUN | 0.269521 | 0.725399 | 0.973408 | 0.001180 | 0.001292 | 0.001039 |
| variant_json_value_to.test | RUN | 0.341243 | 0.984146 | 1.244665 | 0.001106 | 0.001308 | 0.000983 |
| variant_uses_double_storage.test | COMPILE | 0.090091 | 0.212664 | 0.286296 | — | — | — |
| variant_derived_construct2.test | RUN | 0.122471 | 0.355256 | 0.443637 | 0.000988 | 0.001340 | 0.001084 |
| variant_visit_cx.test | COMPILE | 0.082566 | 0.197074 | 0.250116 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.085142 | 0.196548 | 0.244084 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.081216 | 0.195556 | 0.238861 | — | — | — |
| variant_index_type_126.test | RUN | 0.763993 | 1.910966 | 3.661444 | 0.001217 | 0.001280 | 0.001257 |
| variant_index_type_127.test | RUN | 0.777747 | 1.923008 | 3.683997 | 0.001134 | 0.001151 | 0.001164 |
| variant_index_type_128.test | RUN | 0.792677 | 1.942160 | 3.746689 | 0.000994 | 0.001219 | 0.001027 |
| variant_index_type_129.test | RUN | 0.791733 | 1.935341 | 3.753708 | 0.001095 | 0.001137 | 0.001057 |
| variant_index_type_254.test | RUN | 2.818029 | 7.471232 | 12.030478 | 0.001163 | 0.001370 | 0.001175 |
| variant_index_type_255.test | RUN | 2.801887 | 7.677815 | 11.920781 | 0.001089 | 0.001188 | 0.001077 |
| variant_index_type_256.test | RUN | 2.837463 | 7.743105 | 12.086882 | 0.001118 | 0.001380 | 0.001157 |
| variant_index_type_257.test | RUN | 2.875415 | 7.852141 | 12.364680 | 0.001168 | 0.001142 | 0.001025 |
| variant_default_construct_cx_2.test | COMPILE | 0.082098 | 0.213216 | 0.287869 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.084471 | 0.203963 | 0.231457 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.081341 | 0.195928 | 0.249300 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.084130 | 0.199211 | 0.233348 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.081385 | 0.194032 | 0.244650 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.073768 | 0.181955 | 0.206484 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.076078 | 0.181000 | 0.160858 | — | — | — |
| variant_issue_55.test | RUN | 0.137215 | 0.362447 | 0.413876 | 0.000784 | 0.000827 | 0.000771 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.993×, 0.992× | 0.999× |
| clang | 0.988× | 0.981×, 0.996× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000796s | 0.000791s | 0.000803s | byte equality observed |
| quick.test | 10 | 0.000783s | 0.000363s | 0.000780s | byte equality observed |
| variant_alternative.test | 10 | 0.000791s | 0.000805s | 0.000786s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000798s | 0.000790s | 0.000795s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000837s | 0.000806s | 0.000811s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000825s | 0.000805s | 0.000797s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000814s | 0.000801s | 0.000849s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000785s | 0.000831s | 0.000832s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000816s | 0.000812s | 0.000830s | byte equality observed |
| variant_default_construct.test | 10 | 0.000817s | 0.000819s | 0.000832s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000802s | 0.000813s | 0.000838s | byte equality observed |
| variant_destroy.test | 10 | 0.000795s | 0.000836s | 0.000810s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000824s | 0.000826s | 0.000826s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000839s | 0.000822s | 0.000848s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000784s | 0.000805s | 0.000797s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000829s | 0.000831s | 0.000839s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000796s | 0.000825s | 0.000793s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000833s | 0.000843s | 0.000824s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000813s | 0.000818s | 0.000793s | byte equality observed |
| variant_hash.test | 10 | 0.000799s | 0.000812s | 0.000796s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000806s | 0.000811s | 0.000797s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000822s | 0.000830s | 0.000811s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000839s | 0.000845s | 0.000814s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000817s | 0.000822s | 0.000765s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000820s | 0.000823s | 0.000784s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000815s | 0.000788s | 0.000789s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000796s | 0.000805s | 0.000807s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000804s | 0.000803s | 0.000830s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000810s | 0.000816s | 0.000809s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000795s | 0.000810s | 0.000813s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000800s | 0.000788s | 0.000803s | byte equality observed |
| variant_issue_55.test | 10 | 0.000820s | 0.000828s | 0.000799s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000848s | 0.000839s | 0.000805s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000850s | 0.000828s | 0.000823s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000788s | 0.000786s | 0.000793s | byte equality observed |
| variant_many_types.test | 10 | 0.000804s | 0.000834s | 0.000807s | byte equality observed |
| variant_move_assign.test | 10 | 0.000838s | 0.000804s | 0.000793s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000825s | 0.000826s | 0.000819s | byte equality observed |
| variant_move_construct.test | 10 | 0.000814s | 0.000778s | 0.000796s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000841s | 0.000813s | 0.000832s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000844s | 0.000825s | 0.000816s | byte equality observed |
| variant_size.test | 10 | 0.000793s | 0.000797s | 0.000811s | byte equality observed |
| variant_special.test | 10 | 0.000850s | 0.000856s | 0.000818s | byte equality observed |
| variant_subset.test | 10 | 0.000875s | 0.000822s | 0.000828s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000802s | 0.000794s | 0.000819s | byte equality observed |
| variant_swap.test | 10 | 0.000817s | 0.000792s | 0.000813s | byte equality observed |
| variant_trivial.test | 10 | 0.000854s | 0.000842s | 0.000812s | byte equality observed |
| variant_value_assign.test | 10 | 0.000824s | 0.000853s | 0.000802s | byte equality observed |
| variant_value_construct.test | 10 | 0.000833s | 0.000797s | 0.000839s | byte equality observed |
| variant_valueless.test | 10 | 0.000832s | 0.000822s | 0.000823s | byte equality observed |
| variant_visit.test | 10 | 0.000841s | 0.000809s | 0.000816s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000795s | 0.000829s | 0.000792s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000805s | 0.000792s | 0.000790s | byte equality observed |
| variant_visit_r.test | 10 | 0.000791s | 0.000804s | 0.000797s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
