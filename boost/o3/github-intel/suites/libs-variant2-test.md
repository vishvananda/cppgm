# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.094679 | 0.215396 | 0.281333 | 0.001234 | 0.000640 | 0.001311 |
| variant_size.test | RUN | 0.163398 | 0.535526 | 0.544873 | 0.001278 | 0.001560 | 0.001342 |
| variant_alternative.test | RUN | 0.218893 | 1.788215 | 0.951528 | 0.001172 | 0.001420 | 0.001411 |
| variant_holds_alternative.test | RUN | 0.151570 | 0.405717 | 0.545013 | 0.001148 | 0.001627 | 0.001452 |
| variant_holds_alternative_cx.test | COMPILE | 0.098799 | 0.230721 | 0.298452 | — | — | — |
| variant_get_by_index.test | RUN | 0.248173 | 1.956271 | 1.171910 | 0.001382 | 0.001549 | 0.001477 |
| variant_get_by_index_cx.test | COMPILE | 0.101081 | 0.240198 | 0.313982 | — | — | — |
| variant_get_by_type.test | RUN | 0.267988 | 2.075107 | 1.261335 | 0.001347 | 0.001469 | 0.001311 |
| variant_get_by_type_cx.test | COMPILE | 0.087447 | 0.207157 | 0.270322 | — | — | — |
| variant_default_construct.test | RUN | 0.241989 | 1.534127 | 1.017015 | 0.001137 | 0.001182 | 0.001330 |
| variant_default_construct_cx.test | COMPILE | 0.098051 | 0.236240 | 0.314286 | — | — | — |
| variant_copy_construct.test | RUN | 0.378495 | 2.585977 | 1.845510 | 0.001230 | 0.001550 | 0.001324 |
| variant_copy_construct_cx.test | COMPILE | 0.113232 | 0.261828 | 0.376441 | — | — | — |
| variant_move_construct.test | RUN | 0.353430 | 2.197196 | 1.678789 | 0.001393 | 0.001364 | 0.001279 |
| variant_move_construct_cx.test | COMPILE | 0.088309 | 0.211944 | 0.274003 | — | — | — |
| variant_value_construct.test | RUN | 0.187859 | 0.540023 | 0.702431 | 0.001360 | 0.001474 | 0.001344 |
| variant_value_construct_cx.test | COMPILE | 0.104959 | 0.243822 | 0.329439 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.196197 | 0.552016 | 0.706550 | 0.001369 | 0.001155 | 0.001226 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.102944 | 0.237822 | 0.323086 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.190202 | 0.542589 | 0.677644 | 0.001253 | 0.001584 | 0.001428 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.101556 | 0.241861 | 0.325523 | — | — | — |
| variant_copy_assign.test | RUN | 0.266443 | 1.775243 | 1.122219 | 0.001142 | 0.001427 | 0.001340 |
| variant_copy_assign_cx.test | COMPILE | 0.090887 | 0.204862 | 0.266266 | — | — | — |
| variant_move_assign.test | RUN | 0.261301 | 1.774259 | 1.097216 | 0.001343 | 0.001406 | 0.001159 |
| variant_move_assign_cx.test | COMPILE | 0.092374 | 0.204546 | 0.263251 | — | — | — |
| variant_value_assign.test | RUN | 0.192737 | 0.608101 | 0.763334 | 0.001251 | 0.001447 | 0.001316 |
| variant_value_assign_cx.test | COMPILE | 0.089035 | 0.208831 | 0.267113 | — | — | — |
| variant_emplace_index.test | RUN | 0.220947 | 0.716257 | 0.841206 | 0.001393 | 0.001486 | 0.001320 |
| variant_emplace_index_cx.test | COMPILE | 0.091045 | 0.202918 | 0.252240 | — | — | — |
| variant_emplace_type.test | RUN | 0.202732 | 0.602063 | 0.754646 | 0.001202 | 0.001419 | 0.001474 |
| variant_emplace_type_cx.test | COMPILE | 0.090878 | 0.203817 | 0.255652 | — | — | — |
| variant_swap.test | RUN | 0.203752 | 0.746364 | 0.801096 | 0.001202 | 0.001241 | 0.001478 |
| variant_eq_ne.test | RUN | 0.169290 | 0.450810 | 0.571050 | 0.001190 | 0.001486 | 0.001177 |
| variant_eq_ne_cx.test | COMPILE | 0.091491 | 0.206621 | 0.270526 | — | — | — |
| variant_lt_gt.test | RUN | 0.169549 | 0.515166 | 0.600569 | 0.001353 | 0.001361 | 0.001337 |
| variant_lt_gt_cx.test | COMPILE | 0.090257 | 0.206141 | 0.259967 | — | — | — |
| variant_destroy.test | RUN | 0.175396 | 0.507723 | 0.623971 | 0.001335 | 0.001475 | 0.001432 |
| variant_visit.test | RUN | 1.095249 | 3.973984 | 10.686915 | 0.001259 | 0.001650 | 0.001235 |
| variant_convert_construct.test | RUN | 0.222094 | 0.685043 | 0.881194 | 0.001326 | 0.001567 | 0.001472 |
| variant_subset.test | RUN | 0.226310 | 0.725470 | 0.938143 | 0.001436 | 0.001470 | 0.001371 |
| variant_valueless.test | RUN | 0.165615 | 0.467112 | 0.596332 | 0.001282 | 0.001362 | 0.001286 |
| variant_copy_construct_throw.test | RUN | 0.134162 | 0.338406 | 0.436760 | 0.001304 | 0.001615 | 0.001509 |
| variant_move_construct_throw.test | RUN | 0.128498 | 0.345174 | 0.427687 | 0.001289 | 0.001547 | 0.001301 |
| variant_convert_construct_throw.test | RUN | 0.136040 | 0.369549 | 0.455309 | 0.001288 | 0.001291 | 0.001378 |
| variant_copy_assign_throw.test | RUN | 0.132924 | 0.322389 | 0.424199 | 0.001332 | 0.001454 | 0.001388 |
| variant_move_assign_throw.test | RUN | 0.129254 | 0.324318 | 0.427989 | 0.001440 | 0.001350 | 0.001240 |
| variant_get_by_index_nx.test | RUN | 0.317480 | 1.616055 | 1.112801 | 0.001102 | 0.001503 | 0.001352 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.099785 | 0.232131 | 0.311751 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.318379 | 1.844425 | 1.186123 | 0.001493 | 0.001500 | 0.001294 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.092203 | 0.210387 | 0.270406 | — | — | — |
| variant_subset_nx.test | RUN | 0.234714 | 0.709614 | 0.931070 | 0.001072 | 0.001459 | 0.001294 |
| variant_hash.test | RUN | 0.228919 | 0.813440 | 0.840208 | 0.001266 | 0.001377 | 0.001314 |
| variant_trivial.test | RUN | 1.289729 | 4.604145 | 6.306927 | 0.001380 | 0.001440 | 0.001537 |
| variant_special.test | RUN | 1.275820 | 4.980122 | 6.733190 | 0.001672 | 0.001696 | 0.001452 |
| variant_visit_derived.test | RUN | 0.160807 | 0.415320 | 0.622163 | 0.001534 | 0.001606 | 0.001277 |
| variant_many_types.test | RUN | 1.436736 | 6.279041 | 8.941960 | 0.001371 | 0.001181 | 0.001384 |
| variant_visit_r.test | RUN | 0.600124 | 1.968313 | 3.471939 | 0.001367 | 0.001247 | 0.001237 |
| variant_derived_construct.test | COMPILE | 0.092897 | 0.208010 | 0.271215 | — | — | — |
| variant_visit_by_index.test | RUN | 0.214674 | 0.531959 | 0.819325 | 0.001352 | 0.001392 | 0.001494 |
| variant_ostream_insert.test | RUN | 0.153944 | 0.471464 | 0.546548 | 0.001299 | 0.001537 | 0.001604 |
| is_output_streamable.test | RUN | 0.188835 | 0.928551 | 0.756625 | 0.001257 | 0.001500 | 0.001400 |
| variant_json_value_from.test | RUN | 0.290434 | 0.758669 | 0.952545 | 0.001340 | 0.001582 | 0.001495 |
| variant_json_value_to.test | RUN | 0.366842 | 1.038542 | 1.291251 | 0.001508 | 0.001513 | 0.001338 |
| variant_uses_double_storage.test | COMPILE | 0.098076 | 0.217818 | 0.306903 | — | — | — |
| variant_derived_construct2.test | RUN | 0.136274 | 0.357131 | 0.455100 | 0.001332 | 0.001388 | 0.001506 |
| variant_visit_cx.test | COMPILE | 0.090894 | 0.208908 | 0.245607 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.091234 | 0.205155 | 0.261698 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.089524 | 0.207480 | 0.259793 | — | — | — |
| variant_index_type_126.test | RUN | 0.834315 | 1.997607 | 3.864697 | 0.001322 | 0.001253 | 0.001333 |
| variant_index_type_127.test | RUN | 0.846600 | 2.015884 | 3.965964 | 0.001412 | 0.001478 | 0.001249 |
| variant_index_type_128.test | RUN | 0.858110 | 2.058817 | 3.997743 | 0.001290 | 0.001340 | 0.001210 |
| variant_index_type_129.test | RUN | 0.851540 | 2.063330 | 4.015133 | 0.001589 | 0.001384 | 0.001268 |
| variant_index_type_254.test | RUN | 2.986509 | 7.824130 | 12.536250 | 0.001190 | 0.001548 | 0.001563 |
| variant_index_type_255.test | RUN | 3.009209 | 7.981294 | 12.822790 | 0.001582 | 0.001598 | 0.001532 |
| variant_index_type_256.test | RUN | 3.016699 | 8.179051 | 12.949485 | 0.001255 | 0.001468 | 0.001297 |
| variant_index_type_257.test | RUN | 3.052632 | 8.117465 | 12.965893 | 0.001172 | 0.001388 | 0.001192 |
| variant_default_construct_cx_2.test | COMPILE | 0.089949 | 0.216894 | 0.270512 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.089966 | 0.215357 | 0.258096 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.090537 | 0.209292 | 0.257834 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.092894 | 0.208041 | 0.256495 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.090361 | 0.207507 | 0.269051 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.090400 | 0.204487 | 0.263693 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.090023 | 0.202209 | 0.254822 | — | — | — |
| variant_issue_55.test | RUN | 0.133424 | 0.357905 | 0.430597 | 0.001004 | 0.001114 | 0.000871 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.986× | 0.985×, 0.987× | 1.003× |
| clang | 0.995× | 0.989×, 1.000× | 0.983× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.000820s | 0.000822s | 0.000793s | byte equality observed |
| quick.test | 10 | 0.000772s | 0.000369s | 0.000792s | byte equality observed |
| variant_alternative.test | 10 | 0.000798s | 0.000844s | 0.000816s | byte equality observed |
| variant_convert_construct.test | 10 | 0.000840s | 0.000852s | 0.000842s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.000868s | 0.000854s | 0.000831s | byte equality observed |
| variant_copy_assign.test | 10 | 0.000835s | 0.000828s | 0.000828s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.000849s | 0.000851s | 0.000826s | byte equality observed |
| variant_copy_construct.test | 10 | 0.000830s | 0.000833s | 0.000837s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.000835s | 0.000832s | 0.000873s | byte equality observed |
| variant_default_construct.test | 10 | 0.000824s | 0.000833s | 0.000847s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.000818s | 0.000808s | 0.000845s | byte equality observed |
| variant_destroy.test | 10 | 0.000817s | 0.000826s | 0.000812s | byte equality observed |
| variant_emplace_index.test | 10 | 0.000832s | 0.000838s | 0.000809s | byte equality observed |
| variant_emplace_type.test | 10 | 0.000845s | 0.000796s | 0.000839s | byte equality observed |
| variant_eq_ne.test | 10 | 0.000797s | 0.000811s | 0.000829s | byte equality observed |
| variant_get_by_index.test | 10 | 0.000848s | 0.000882s | 0.000870s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.000817s | 0.000833s | 0.000807s | byte equality observed |
| variant_get_by_type.test | 10 | 0.000837s | 0.000853s | 0.000851s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.000811s | 0.000826s | 0.000821s | byte equality observed |
| variant_hash.test | 10 | 0.000829s | 0.000810s | 0.000805s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.000825s | 0.000798s | 0.000808s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.000815s | 0.000818s | 0.000822s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.000836s | 0.000812s | 0.000837s | byte equality observed |
| variant_index_type_126.test | 10 | 0.000823s | 0.000836s | 0.000864s | byte equality observed |
| variant_index_type_127.test | 10 | 0.000821s | 0.000835s | 0.000834s | byte equality observed |
| variant_index_type_128.test | 10 | 0.000848s | 0.000824s | 0.000828s | byte equality observed |
| variant_index_type_129.test | 10 | 0.000837s | 0.000815s | 0.000833s | byte equality observed |
| variant_index_type_254.test | 10 | 0.000829s | 0.000834s | 0.000827s | byte equality observed |
| variant_index_type_255.test | 10 | 0.000840s | 0.000836s | 0.000816s | byte equality observed |
| variant_index_type_256.test | 10 | 0.000833s | 0.000846s | 0.000804s | byte equality observed |
| variant_index_type_257.test | 10 | 0.000837s | 0.000824s | 0.000820s | byte equality observed |
| variant_issue_55.test | 10 | 0.000851s | 0.000836s | 0.000826s | byte equality observed |
| variant_json_value_from.test | 10 | 0.000883s | 0.000830s | 0.000833s | byte equality observed |
| variant_json_value_to.test | 10 | 0.000873s | 0.000844s | 0.000838s | byte equality observed |
| variant_lt_gt.test | 10 | 0.000816s | 0.000821s | 0.000830s | byte equality observed |
| variant_many_types.test | 10 | 0.000846s | 0.000828s | 0.000840s | byte equality observed |
| variant_move_assign.test | 10 | 0.000838s | 0.000800s | 0.000872s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.000842s | 0.000825s | 0.000853s | byte equality observed |
| variant_move_construct.test | 10 | 0.000793s | 0.000797s | 0.000838s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.000842s | 0.000832s | 0.000852s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.000847s | 0.000830s | 0.000843s | byte equality observed |
| variant_size.test | 10 | 0.000801s | 0.000803s | 0.000813s | byte equality observed |
| variant_special.test | 10 | 0.000897s | 0.000884s | 0.000858s | byte equality observed |
| variant_subset.test | 10 | 0.000870s | 0.000826s | 0.000851s | byte equality observed |
| variant_subset_nx.test | 10 | 0.000825s | 0.000855s | 0.000834s | byte equality observed |
| variant_swap.test | 10 | 0.000853s | 0.000830s | 0.000827s | byte equality observed |
| variant_trivial.test | 10 | 0.000840s | 0.000866s | 0.000813s | byte equality observed |
| variant_value_assign.test | 10 | 0.000838s | 0.000802s | 0.000819s | byte equality observed |
| variant_value_construct.test | 10 | 0.000834s | 0.000835s | 0.000791s | byte equality observed |
| variant_valueless.test | 10 | 0.000842s | 0.000867s | 0.000839s | byte equality observed |
| variant_visit.test | 10 | 0.000833s | 0.000830s | 0.000847s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.000821s | 0.000793s | 0.000797s | byte equality observed |
| variant_visit_derived.test | 10 | 0.000855s | 0.000814s | 0.000809s | byte equality observed |
| variant_visit_r.test | 10 | 0.000830s | 0.000801s | 0.000792s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
