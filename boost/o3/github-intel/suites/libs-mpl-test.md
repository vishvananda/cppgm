# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.301447 | 0.857024 | 0.819523 | — | — | — |
| largest_int.test | COMPILE | 0.103288 | 0.234892 | 0.281539 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011607 | 0.029708 | 0.035183 | — | — | — |
| template_arity.test | COMPILE | 0.094252 | 0.236816 | 0.280969 | — | — | — |
| is_seq.test | COMPILE | 0.004275 | 0.010833 | 0.022830 | — | — | — |
| token_equal.test | COMPILE | 0.004131 | 0.011019 | 0.023481 | — | — | — |
| advance.test | COMPILE | 0.111243 | 0.273997 | 0.329898 | — | — | — |
| always.test | COMPILE | 0.113430 | 0.274475 | 0.337540 | — | — | — |
| apply.test | COMPILE | 0.119206 | 0.284727 | 0.345436 | — | — | — |
| apply_wrap.test | COMPILE | 0.103096 | 0.246731 | 0.301199 | — | — | — |
| arithmetic.test | COMPILE | 0.113904 | 0.278202 | 0.338192 | — | — | — |
| as_sequence.test | COMPILE | 0.119793 | 0.299165 | 0.339407 | — | — | — |
| assert.test | COMPILE | 0.027816 | 0.056263 | 0.066858 | — | — | — |
| at.test | COMPILE | 0.118838 | 0.286973 | 0.355789 | — | — | — |
| back.test | COMPILE | 0.112961 | 0.286463 | 0.333799 | — | — | — |
| bind.test | COMPILE | 0.110914 | 0.265274 | 0.330464 | — | — | — |
| bitwise.test | COMPILE | 0.110679 | 0.273518 | 0.332569 | — | — | — |
| bool.test | RUN | 0.102537 | 0.248883 | 0.301459 | 0.001187 | 0.001200 | 0.001362 |
| comparison.test | COMPILE | 0.107705 | 0.278360 | 0.328066 | — | — | — |
| contains.test | COMPILE | 0.130711 | 0.328730 | 0.399599 | — | — | — |
| copy.test | COMPILE | 0.167784 | 0.402706 | 0.476745 | — | — | — |
| copy_if.test | COMPILE | 0.144068 | 0.361051 | 0.429668 | — | — | — |
| count.test | COMPILE | 0.136718 | 0.330566 | 0.407700 | — | — | — |
| count_if.test | COMPILE | 0.141770 | 0.339690 | 0.424554 | — | — | — |
| deque.test | COMPILE | 0.133922 | 0.339183 | 0.408725 | — | — | — |
| distance.test | COMPILE | 0.126154 | 0.311703 | 0.371789 | — | — | — |
| empty.test | COMPILE | 0.107193 | 0.269814 | 0.323014 | — | — | — |
| equal.test | COMPILE | 0.129848 | 0.316161 | 0.383039 | — | — | — |
| erase.test | COMPILE | 0.146223 | 0.365598 | 0.449318 | — | — | — |
| erase_range.test | COMPILE | 0.142518 | 0.349182 | 0.416516 | — | — | — |
| eval_if.test | COMPILE | 0.103672 | 0.250908 | 0.307575 | — | — | — |
| filter_view.test | COMPILE | 0.141638 | 0.346973 | 0.419123 | — | — | — |
| find.test | COMPILE | 0.136088 | 0.338600 | 0.407560 | — | — | — |
| find_if.test | COMPILE | 0.140799 | 0.348706 | 0.418854 | — | — | — |
| fold.test | COMPILE | 0.144348 | 0.360664 | 0.438146 | — | — | — |
| for_each.test | RUN | 0.213754 | 0.528312 | 0.687137 | 0.001232 | 0.001339 | 0.001418 |
| front.test | COMPILE | 0.116280 | 0.279341 | 0.338005 | — | — | — |
| get_tag_def.test | COMPILE | 0.101117 | 0.247843 | 0.298044 | — | — | — |
| has_xxx.test | COMPILE | 0.111227 | 0.257105 | 0.346141 | — | — | — |
| identity.test | COMPILE | 0.116585 | 0.277831 | 0.338041 | — | — | — |
| if.test | COMPILE | 0.104833 | 0.245362 | 0.304840 | — | — | — |
| index_of.test | COMPILE | 0.132777 | 0.314717 | 0.377351 | — | — | — |
| inherit.test | COMPILE | 0.108275 | 0.255459 | 0.307274 | — | — | — |
| insert.test | COMPILE | 0.150871 | 0.383563 | 0.455225 | — | — | — |
| insert_range.test | COMPILE | 0.204606 | 0.506090 | 0.660013 | — | — | — |
| int.test | RUN | 0.107850 | 0.271903 | 0.327763 | 0.001393 | 0.001204 | 0.001177 |
| char.test | RUN | 0.110891 | 0.276563 | 0.335037 | 0.001106 | 0.001107 | 0.001292 |
| char_unsigned.test | RUN | 0.108616 | 0.276680 | 0.327785 | 0.001125 | 0.001476 | 0.001501 |
| integral_c.test | RUN | 0.122894 | 0.351496 | 0.410420 | 0.001163 | 0.001359 | 0.001297 |
| integral_c_unsigned.test | RUN | 0.127690 | 0.348731 | 0.398781 | 0.001317 | 0.001178 | 0.001254 |
| is_placeholder.test | COMPILE | 0.103920 | 0.249509 | 0.306969 | — | — | — |
| is_sequence.test | COMPILE | 0.125781 | 0.304492 | 0.359706 | — | — | — |
| iterator_tags.test | COMPILE | 0.106522 | 0.254087 | 0.308088 | — | — | — |
| joint_view.test | COMPILE | 0.141684 | 0.333997 | 0.410130 | — | — | — |
| lambda.test | COMPILE | 0.130408 | 0.319311 | 0.389804 | — | — | — |
| lambda_args.test | COMPILE | 0.120170 | 0.304418 | 0.384943 | — | — | — |
| list.test | COMPILE | 0.125376 | 0.320290 | 0.375818 | — | — | — |
| list_c.test | COMPILE | 0.126738 | 0.310109 | 0.380174 | — | — | — |
| logical.test | COMPILE | 0.103703 | 0.253858 | 0.303301 | — | — | — |
| lower_bound.test | COMPILE | 0.131205 | 0.317563 | 0.384020 | — | — | — |
| map.test | COMPILE | 0.157730 | 0.399004 | 0.487129 | — | — | — |
| max_element.test | COMPILE | 0.125459 | 0.299778 | 0.368311 | — | — | — |
| min_max.test | COMPILE | 0.106961 | 0.255594 | 0.318739 | — | — | — |
| multiset.test | COMPILE | 0.135349 | 0.337711 | 0.408019 | — | — | — |
| next.test | COMPILE | 0.100582 | 0.249562 | 0.298871 | — | — | — |
| no_has_xxx.test | COMPILE | 0.109734 | 0.264865 | 0.336083 | — | — | — |
| numeric_ops.test | COMPILE | 0.117133 | 0.294832 | 0.363818 | — | — | — |
| pair_view.test | COMPILE | 0.143079 | 0.340484 | 0.403562 | — | — | — |
| partition.test | COMPILE | 0.152152 | 0.368814 | 0.452535 | — | — | — |
| pop_front.test | COMPILE | 0.123428 | 0.305721 | 0.366749 | — | — | — |
| push_back.test | COMPILE | 0.107731 | 0.257195 | 0.313177 | — | — | — |
| push_front.test | COMPILE | 0.127545 | 0.301856 | 0.367622 | — | — | — |
| quote.test | COMPILE | 0.104417 | 0.240529 | 0.307028 | — | — | — |
| range_c.test | COMPILE | 0.129783 | 0.326842 | 0.383020 | — | — | — |
| remove.test | COMPILE | 0.139245 | 0.341345 | 0.401024 | — | — | — |
| remove_if.test | COMPILE | 0.142008 | 0.350590 | 0.421699 | — | — | — |
| replace.test | COMPILE | 0.152673 | 0.384004 | 0.457887 | — | — | — |
| replace_if.test | COMPILE | 0.153308 | 0.394493 | 0.456086 | — | — | — |
| reverse.test | COMPILE | 0.144648 | 0.369860 | 0.432942 | — | — | — |
| same_as.test | COMPILE | 0.112949 | 0.268548 | 0.326119 | — | — | — |
| set.test | COMPILE | 0.195206 | 0.509373 | 0.653928 | — | — | — |
| set_c.test | COMPILE | 0.142484 | 0.350882 | 0.426851 | — | — | — |
| single_view.test | COMPILE | 0.130278 | 0.336392 | 0.382116 | — | — | — |
| size.test | COMPILE | 0.124545 | 0.302002 | 0.359985 | — | — | — |
| size_t.test | RUN | 0.109986 | 0.282903 | 0.332546 | 0.001286 | 0.001383 | 0.001468 |
| sizeof.test | COMPILE | 0.100847 | 0.245365 | 0.294281 | — | — | — |
| sort.test | COMPILE | 0.163907 | 0.405428 | 0.479548 | — | — | — |
| stable_partition.test | COMPILE | 0.151333 | 0.379064 | 0.452089 | — | — | — |
| transform.test | COMPILE | 0.162875 | 0.409829 | 0.489268 | — | — | — |
| transform_view.test | COMPILE | 0.131302 | 0.330861 | 0.390304 | — | — | — |
| unique.test | COMPILE | 0.139020 | 0.345041 | 0.413949 | — | — | — |
| unpack_args.test | COMPILE | 0.128561 | 0.319374 | 0.372844 | — | — | — |
| upper_bound.test | COMPILE | 0.133979 | 0.325989 | 0.387264 | — | — | — |
| vector.test | COMPILE | 0.150907 | 0.383396 | 0.454347 | — | — | — |
| vector_c.test | COMPILE | 0.133751 | 0.322321 | 0.398464 | — | — | — |
| zip_view.test | COMPILE | 0.183582 | 0.487850 | 0.575056 | — | — | — |
| string.test | RUN | 0.304448 | 0.964018 | 0.876072 | 0.000971 | 0.000965 | 0.000940 |
| issue_69.test | RUN | 0.013299 | 0.036382 | 0.039816 | 0.000372 | 0.000529 | 0.001281 |
| issue_84.test | RUN | 0.022941 | 0.069848 | 0.071132 | 0.000406 | 0.000515 | 0.001025 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 0.983×, 1.023× | 0.982× |
| clang | 1.097× | 1.100×, 1.094× | 0.976× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000818s | 0.000809s | 0.000812s | byte equality observed |
| char.test | 10 | 0.000821s | 0.000832s | 0.000793s | byte equality observed |
| char_unsigned.test | 10 | 0.000811s | 0.000832s | 0.000809s | byte equality observed |
| for_each.test | 10 | 0.000834s | 0.000814s | 0.000794s | byte equality observed |
| int.test | 10 | 0.000805s | 0.000803s | 0.000808s | byte equality observed |
| integral_c.test | 10 | 0.000803s | 0.000815s | 0.000803s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000809s | 0.000825s | 0.000800s | byte equality observed |
| issue_69.test | 10 | 0.000373s | 0.000378s | 0.000778s | byte equality observed |
| issue_84.test | 10 | 0.000369s | 0.000380s | 0.000807s | byte equality observed |
| size_t.test | 10 | 0.000808s | 0.000816s | 0.000810s | byte equality observed |
| string.test | 10 | 0.000835s | 0.000809s | 0.000819s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
