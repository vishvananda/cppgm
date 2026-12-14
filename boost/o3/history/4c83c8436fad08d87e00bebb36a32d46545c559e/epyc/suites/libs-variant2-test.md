# libs/variant2/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| quick.test | RUN | 0.162719 | 0.348027 | 0.567073 | 0.001856 | 0.000882 | 0.002036 |
| variant_size.test | RUN | 0.273765 | 0.840580 | 1.031050 | 0.002062 | 0.002068 | 0.002040 |
| variant_alternative.test | RUN | 0.374185 | 2.614568 | 1.736873 | 0.002153 | 0.002084 | 0.002024 |
| variant_holds_alternative.test | RUN | 0.263669 | 0.651429 | 1.054025 | 0.001794 | 0.002078 | 0.001631 |
| variant_holds_alternative_cx.test | COMPILE | 0.175119 | 0.405061 | 0.641651 | — | — | — |
| variant_get_by_index.test | RUN | 0.399639 | 2.864207 | 2.172740 | 0.002082 | 0.002090 | 0.002204 |
| variant_get_by_index_cx.test | COMPILE | 0.182442 | 0.410401 | 0.645376 | — | — | — |
| variant_get_by_type.test | RUN | 0.419743 | 3.046844 | 2.322350 | 0.002168 | 0.002000 | 0.002087 |
| variant_get_by_type_cx.test | COMPILE | 0.163539 | 0.344276 | 0.562769 | — | — | — |
| variant_default_construct.test | RUN | 0.399752 | 2.227725 | 1.851433 | 0.001923 | 0.001790 | 0.001792 |
| variant_default_construct_cx.test | COMPILE | 0.184278 | 0.374033 | 0.643408 | — | — | — |
| variant_copy_construct.test | RUN | 0.634904 | 3.786424 | 3.326080 | 0.001797 | 0.002128 | 0.002078 |
| variant_copy_construct_cx.test | COMPILE | 0.190521 | 0.421449 | 0.740520 | — | — | — |
| variant_move_construct.test | RUN | 0.595464 | 3.277363 | 3.019474 | 0.001812 | 0.001831 | 0.002105 |
| variant_move_construct_cx.test | COMPILE | 0.155461 | 0.354116 | 0.558391 | — | — | — |
| variant_value_construct.test | RUN | 0.310491 | 0.872648 | 1.375505 | 0.001670 | 0.002057 | 0.002044 |
| variant_value_construct_cx.test | COMPILE | 0.182814 | 0.389311 | 0.632300 | — | — | — |
| variant_in_place_index_construct.test | RUN | 0.323579 | 0.842053 | 1.345451 | 0.001803 | 0.001881 | 0.002070 |
| variant_in_place_index_construct_cx.test | COMPILE | 0.180627 | 0.392248 | 0.612075 | — | — | — |
| variant_in_place_type_construct.test | RUN | 0.317652 | 0.866830 | 1.358672 | 0.002010 | 0.001981 | 0.002047 |
| variant_in_place_type_construct_cx.test | COMPILE | 0.183453 | 0.402972 | 0.641269 | — | — | — |
| variant_copy_assign.test | RUN | 0.438672 | 2.654540 | 2.110521 | 0.001945 | 0.002134 | 0.002016 |
| variant_copy_assign_cx.test | COMPILE | 0.166341 | 0.355368 | 0.510932 | — | — | — |
| variant_move_assign.test | RUN | 0.421770 | 2.594386 | 2.078164 | 0.001865 | 0.001776 | 0.001714 |
| variant_move_assign_cx.test | COMPILE | 0.158300 | 0.352346 | 0.547472 | — | — | — |
| variant_value_assign.test | RUN | 0.332457 | 0.934943 | 1.481781 | 0.001953 | 0.001962 | 0.002131 |
| variant_value_assign_cx.test | COMPILE | 0.166301 | 0.331626 | 0.555592 | — | — | — |
| variant_emplace_index.test | RUN | 0.365692 | 1.094529 | 1.605811 | 0.001734 | 0.001912 | 0.002068 |
| variant_emplace_index_cx.test | COMPILE | 0.164264 | 0.361402 | 0.477281 | — | — | — |
| variant_emplace_type.test | RUN | 0.337191 | 0.952553 | 1.448945 | 0.001934 | 0.002116 | 0.002235 |
| variant_emplace_type_cx.test | COMPILE | 0.165519 | 0.357329 | 0.544664 | — | — | — |
| variant_swap.test | RUN | 0.339990 | 1.177319 | 1.595482 | 0.002032 | 0.002096 | 0.001941 |
| variant_eq_ne.test | RUN | 0.290706 | 0.721437 | 1.158160 | 0.001955 | 0.001735 | 0.002080 |
| variant_eq_ne_cx.test | COMPILE | 0.157733 | 0.350072 | 0.476973 | — | — | — |
| variant_lt_gt.test | RUN | 0.288269 | 0.821997 | 1.165393 | 0.001994 | 0.002070 | 0.002115 |
| variant_lt_gt_cx.test | COMPILE | 0.159630 | 0.342978 | 0.546307 | — | — | — |
| variant_destroy.test | RUN | 0.293590 | 0.824334 | 1.228705 | 0.001910 | 0.002219 | 0.002046 |
| variant_visit.test | RUN | 1.828783 | 6.065119 | 18.098466 | 0.001652 | 0.002128 | 0.002068 |
| variant_convert_construct.test | RUN | 0.367703 | 1.057442 | 1.739796 | 0.002132 | 0.001974 | 0.002084 |
| variant_subset.test | RUN | 0.391961 | 1.134053 | 1.773087 | 0.002174 | 0.001941 | 0.002116 |
| variant_valueless.test | RUN | 0.284487 | 0.782014 | 1.223276 | 0.002060 | 0.002003 | 0.002084 |
| variant_copy_construct_throw.test | RUN | 0.232039 | 0.542950 | 0.869643 | 0.002044 | 0.002018 | 0.002093 |
| variant_move_construct_throw.test | RUN | 0.222730 | 0.560772 | 0.835135 | 0.001920 | 0.001971 | 0.002104 |
| variant_convert_construct_throw.test | RUN | 0.234879 | 0.553838 | 0.925486 | 0.001940 | 0.001992 | 0.002090 |
| variant_copy_assign_throw.test | RUN | 0.225971 | 0.531175 | 0.831231 | 0.001959 | 0.002152 | 0.002060 |
| variant_move_assign_throw.test | RUN | 0.216986 | 0.528457 | 0.822262 | 0.002032 | 0.002166 | 0.002162 |
| variant_get_by_index_nx.test | RUN | 0.501693 | 2.491841 | 2.179462 | 0.001970 | 0.002084 | 0.002025 |
| variant_get_by_index_cx_nx.test | COMPILE | 0.180962 | 0.425038 | 0.616309 | — | — | — |
| variant_get_by_type_nx.test | RUN | 0.497788 | 2.722422 | 2.290598 | 0.002062 | 0.002064 | 0.001547 |
| variant_get_by_type_cx_nx.test | COMPILE | 0.157210 | 0.339010 | 0.560968 | — | — | — |
| variant_subset_nx.test | RUN | 0.393070 | 1.108290 | 1.737862 | 0.002076 | 0.001900 | 0.002072 |
| variant_hash.test | RUN | 0.387264 | 1.263837 | 1.691022 | 0.002170 | 0.002108 | 0.002020 |
| variant_trivial.test | RUN | 2.187228 | 6.823731 | 12.187470 | 0.002070 | 0.002220 | 0.002040 |
| variant_special.test | RUN | 2.197872 | 7.306657 | 12.661621 | 0.002005 | 0.002234 | 0.002182 |
| variant_visit_derived.test | RUN | 0.289829 | 0.690724 | 1.162937 | 0.002138 | 0.002148 | 0.001998 |
| variant_many_types.test | RUN | 2.304521 | 9.601126 | 16.427723 | 0.002018 | 0.002084 | 0.002131 |
| variant_visit_r.test | RUN | 1.050956 | 3.016806 | 6.231345 | 0.001964 | 0.002088 | 0.001960 |
| variant_derived_construct.test | COMPILE | 0.156340 | 0.349463 | 0.570839 | — | — | — |
| variant_visit_by_index.test | RUN | 0.353581 | 0.921998 | 1.502878 | 0.001753 | 0.001970 | 0.001885 |
| variant_ostream_insert.test | RUN | 0.249912 | 0.733971 | 1.090113 | 0.001895 | 0.001978 | 0.002076 |
| is_output_streamable.test | RUN | 0.316125 | 1.507347 | 1.477546 | 0.001844 | 0.002129 | 0.002029 |
| variant_json_value_from.test | RUN | 0.478839 | 1.161553 | 1.884965 | 0.002150 | 0.002111 | 0.002150 |
| variant_json_value_to.test | RUN | 0.581232 | 1.606158 | 2.495148 | 0.001860 | 0.001941 | 0.002144 |
| variant_uses_double_storage.test | COMPILE | 0.176518 | 0.357952 | 0.659345 | — | — | — |
| variant_derived_construct2.test | RUN | 0.223006 | 0.578901 | 0.890444 | 0.001852 | 0.001904 | 0.002069 |
| variant_visit_cx.test | COMPILE | 0.149358 | 0.355185 | 0.559988 | — | — | — |
| variant_visit_cx_2.test | COMPILE | 0.157579 | 0.333734 | 0.563641 | — | — | — |
| variant_visit_r_cx.test | COMPILE | 0.149771 | 0.344904 | 0.503582 | — | — | — |
| variant_index_type_126.test | RUN | 1.377414 | 3.318530 | 7.761739 | 0.001793 | 0.002100 | 0.001992 |
| variant_index_type_127.test | RUN | 1.379355 | 3.423860 | 7.767303 | 0.002062 | 0.002059 | 0.002016 |
| variant_index_type_128.test | RUN | 1.398250 | 3.395724 | 7.956281 | 0.001865 | 0.002019 | 0.001932 |
| variant_index_type_129.test | RUN | 1.409596 | 3.429923 | 7.929387 | 0.001909 | 0.001808 | 0.002076 |
| variant_index_type_254.test | RUN | 4.631370 | 11.805359 | 22.081688 | 0.001792 | 0.002186 | 0.002092 |
| variant_index_type_255.test | RUN | 4.674764 | 11.973279 | 22.686298 | 0.002068 | 0.002062 | 0.001737 |
| variant_index_type_256.test | RUN | 4.677129 | 12.246713 | 22.679090 | 0.001900 | 0.001677 | 0.002109 |
| variant_index_type_257.test | RUN | 4.732140 | 11.994258 | 22.808772 | 0.001808 | 0.002056 | 0.001919 |
| variant_default_construct_cx_2.test | COMPILE | 0.157732 | 0.381115 | 0.582234 | — | — | — |
| variant_default_construct_cx_3.test | COMPILE | 0.154285 | 0.381381 | 0.584594 | — | — | — |
| variant_default_construct_cx_4.test | COMPILE | 0.142575 | 0.332135 | 0.465751 | — | — | — |
| variant_default_construct_cx_5.test | COMPILE | 0.157252 | 0.325753 | 0.529984 | — | — | — |
| variant_value_construct_cx_2.test | COMPILE | 0.154543 | 0.334889 | 0.466816 | — | — | — |
| variant_value_construct_cx_3.test | COMPILE | 0.156215 | 0.344144 | 0.515933 | — | — | — |
| variant_value_construct_cx_4.test | COMPILE | 0.123051 | 0.252125 | 0.337223 | — | — | — |
| variant_issue_55.test | RUN | 0.214282 | 0.518455 | 0.709099 | 0.001421 | 0.001514 | 0.001402 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 1.002×, 0.989× | 0.997× |
| clang | 0.992× | 0.999×, 0.986× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| is_output_streamable.test | 10 | 0.001466s | 0.001473s | 0.001433s | byte equality observed |
| quick.test | 10 | 0.001388s | 0.000640s | 0.001454s | byte equality observed |
| variant_alternative.test | 10 | 0.001445s | 0.001515s | 0.001462s | byte equality observed |
| variant_convert_construct.test | 10 | 0.001452s | 0.001473s | 0.001472s | byte equality observed |
| variant_convert_construct_throw.test | 10 | 0.001475s | 0.001500s | 0.001478s | byte equality observed |
| variant_copy_assign.test | 10 | 0.001453s | 0.001478s | 0.001445s | byte equality observed |
| variant_copy_assign_throw.test | 10 | 0.001456s | 0.001523s | 0.001484s | byte equality observed |
| variant_copy_construct.test | 10 | 0.001456s | 0.001465s | 0.001439s | byte equality observed |
| variant_copy_construct_throw.test | 10 | 0.001506s | 0.001486s | 0.001490s | byte equality observed |
| variant_default_construct.test | 9 | 0.001440s | 0.001486s | 0.001413s | byte equality observed |
| variant_derived_construct2.test | 10 | 0.001461s | 0.001448s | 0.001440s | byte equality observed |
| variant_destroy.test | 8 | 0.001470s | 0.001439s | 0.001474s | byte equality observed |
| variant_emplace_index.test | 10 | 0.001460s | 0.001456s | 0.001433s | byte equality observed |
| variant_emplace_type.test | 10 | 0.001453s | 0.001466s | 0.001463s | byte equality observed |
| variant_eq_ne.test | 10 | 0.001461s | 0.001439s | 0.001455s | byte equality observed |
| variant_get_by_index.test | 10 | 0.001523s | 0.001582s | 0.001546s | byte equality observed |
| variant_get_by_index_nx.test | 10 | 0.001450s | 0.001473s | 0.001456s | byte equality observed |
| variant_get_by_type.test | 10 | 0.001515s | 0.001541s | 0.001523s | byte equality observed |
| variant_get_by_type_nx.test | 10 | 0.001450s | 0.001461s | 0.001436s | byte equality observed |
| variant_hash.test | 10 | 0.001468s | 0.001455s | 0.001442s | byte equality observed |
| variant_holds_alternative.test | 10 | 0.001444s | 0.001479s | 0.001465s | byte equality observed |
| variant_in_place_index_construct.test | 10 | 0.001450s | 0.001474s | 0.001425s | byte equality observed |
| variant_in_place_type_construct.test | 10 | 0.001457s | 0.001468s | 0.001424s | byte equality observed |
| variant_index_type_126.test | 10 | 0.001451s | 0.001441s | 0.001448s | byte equality observed |
| variant_index_type_127.test | 10 | 0.001473s | 0.001457s | 0.001470s | byte equality observed |
| variant_index_type_128.test | 9 | 0.001409s | 0.001426s | 0.001442s | byte equality observed |
| variant_index_type_129.test | 10 | 0.001440s | 0.001404s | 0.001454s | byte equality observed |
| variant_index_type_254.test | 10 | 0.001451s | 0.001433s | 0.001442s | byte equality observed |
| variant_index_type_255.test | 10 | 0.001471s | 0.001448s | 0.001419s | byte equality observed |
| variant_index_type_256.test | 10 | 0.001457s | 0.001436s | 0.001469s | byte equality observed |
| variant_index_type_257.test | 10 | 0.001458s | 0.001426s | 0.001442s | byte equality observed |
| variant_issue_55.test | 10 | 0.001485s | 0.001458s | 0.001474s | byte equality observed |
| variant_json_value_from.test | 10 | 0.001496s | 0.001491s | 0.001490s | byte equality observed |
| variant_json_value_to.test | 10 | 0.001502s | 0.001507s | 0.001471s | byte equality observed |
| variant_lt_gt.test | 10 | 0.001453s | 0.001468s | 0.001428s | byte equality observed |
| variant_many_types.test | 10 | 0.001499s | 0.001480s | 0.001465s | byte equality observed |
| variant_move_assign.test | 10 | 0.001452s | 0.001465s | 0.001469s | byte equality observed |
| variant_move_assign_throw.test | 10 | 0.001482s | 0.001487s | 0.001504s | byte equality observed |
| variant_move_construct.test | 10 | 0.001460s | 0.001517s | 0.001485s | byte equality observed |
| variant_move_construct_throw.test | 10 | 0.001450s | 0.001489s | 0.001484s | byte equality observed |
| variant_ostream_insert.test | 10 | 0.001493s | 0.001458s | 0.001492s | byte equality observed |
| variant_size.test | 10 | 0.001455s | 0.001484s | 0.001452s | byte equality observed |
| variant_special.test | 10 | 0.001514s | 0.001522s | 0.001507s | byte equality observed |
| variant_subset.test | 10 | 0.001450s | 0.001488s | 0.001464s | byte equality observed |
| variant_subset_nx.test | 10 | 0.001470s | 0.001455s | 0.001449s | byte equality observed |
| variant_swap.test | 10 | 0.001484s | 0.001444s | 0.001467s | byte equality observed |
| variant_trivial.test | 10 | 0.001525s | 0.001488s | 0.001472s | byte equality observed |
| variant_value_assign.test | 10 | 0.001457s | 0.001472s | 0.001478s | byte equality observed |
| variant_value_construct.test | 10 | 0.001472s | 0.001464s | 0.001464s | byte equality observed |
| variant_valueless.test | 10 | 0.001492s | 0.001517s | 0.001525s | byte equality observed |
| variant_visit.test | 10 | 0.001466s | 0.001498s | 0.001469s | byte equality observed |
| variant_visit_by_index.test | 10 | 0.001431s | 0.001413s | 0.001397s | byte equality observed |
| variant_visit_derived.test | 10 | 0.001464s | 0.001434s | 0.001411s | byte equality observed |
| variant_visit_r.test | 10 | 0.001437s | 0.001449s | 0.001470s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
