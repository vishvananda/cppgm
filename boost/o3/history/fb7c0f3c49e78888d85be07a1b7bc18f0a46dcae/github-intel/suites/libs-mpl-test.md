# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.298539 | 0.821100 | 0.796092 | — | — | — |
| largest_int.test | COMPILE | 0.095091 | 0.233255 | 0.276044 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011554 | 0.028520 | 0.032979 | — | — | — |
| template_arity.test | COMPILE | 0.099236 | 0.231000 | 0.269214 | — | — | — |
| is_seq.test | COMPILE | 0.004022 | 0.009853 | 0.020614 | — | — | — |
| token_equal.test | COMPILE | 0.004224 | 0.009990 | 0.020116 | — | — | — |
| advance.test | COMPILE | 0.106363 | 0.261239 | 0.310479 | — | — | — |
| always.test | COMPILE | 0.110049 | 0.263844 | 0.321175 | — | — | — |
| apply.test | COMPILE | 0.114939 | 0.278467 | 0.333130 | — | — | — |
| apply_wrap.test | COMPILE | 0.101859 | 0.236633 | 0.288477 | — | — | — |
| arithmetic.test | COMPILE | 0.110889 | 0.269816 | 0.319076 | — | — | — |
| as_sequence.test | COMPILE | 0.120803 | 0.285211 | 0.332587 | — | — | — |
| assert.test | COMPILE | 0.026293 | 0.056479 | 0.062072 | — | — | — |
| at.test | COMPILE | 0.119428 | 0.288019 | 0.342978 | — | — | — |
| back.test | COMPILE | 0.112640 | 0.282574 | 0.323889 | — | — | — |
| bind.test | COMPILE | 0.110014 | 0.263754 | 0.315244 | — | — | — |
| bitwise.test | COMPILE | 0.111947 | 0.269435 | 0.319003 | — | — | — |
| bool.test | RUN | 0.102160 | 0.236893 | 0.287339 | 0.001099 | 0.001350 | 0.001168 |
| comparison.test | COMPILE | 0.109972 | 0.268193 | 0.315024 | — | — | — |
| contains.test | COMPILE | 0.130594 | 0.330143 | 0.382930 | — | — | — |
| copy.test | COMPILE | 0.163292 | 0.387440 | 0.453667 | — | — | — |
| copy_if.test | COMPILE | 0.144280 | 0.350562 | 0.410686 | — | — | — |
| count.test | COMPILE | 0.136831 | 0.324394 | 0.391720 | — | — | — |
| count_if.test | COMPILE | 0.140209 | 0.340213 | 0.400514 | — | — | — |
| deque.test | COMPILE | 0.134106 | 0.329837 | 0.393441 | — | — | — |
| distance.test | COMPILE | 0.124697 | 0.294126 | 0.350327 | — | — | — |
| empty.test | COMPILE | 0.108455 | 0.270175 | 0.307976 | — | — | — |
| equal.test | COMPILE | 0.128976 | 0.308708 | 0.364401 | — | — | — |
| erase.test | COMPILE | 0.144278 | 0.361804 | 0.427313 | — | — | — |
| erase_range.test | COMPILE | 0.139600 | 0.342829 | 0.397761 | — | — | — |
| eval_if.test | COMPILE | 0.102613 | 0.247563 | 0.296325 | — | — | — |
| filter_view.test | COMPILE | 0.139065 | 0.348070 | 0.402959 | — | — | — |
| find.test | COMPILE | 0.135859 | 0.323696 | 0.381846 | — | — | — |
| find_if.test | COMPILE | 0.139833 | 0.342575 | 0.394403 | — | — | — |
| fold.test | COMPILE | 0.144506 | 0.348520 | 0.420464 | — | — | — |
| for_each.test | RUN | 0.210041 | 0.518716 | 0.649535 | 0.001198 | 0.001168 | 0.001229 |
| front.test | COMPILE | 0.114546 | 0.274734 | 0.326512 | — | — | — |
| get_tag_def.test | COMPILE | 0.101453 | 0.240067 | 0.287609 | — | — | — |
| has_xxx.test | COMPILE | 0.112313 | 0.261972 | 0.317747 | — | — | — |
| identity.test | COMPILE | 0.118603 | 0.271550 | 0.317613 | — | — | — |
| if.test | COMPILE | 0.099008 | 0.246134 | 0.284093 | — | — | — |
| index_of.test | COMPILE | 0.129944 | 0.310194 | 0.361964 | — | — | — |
| inherit.test | COMPILE | 0.103340 | 0.246818 | 0.295239 | — | — | — |
| insert.test | COMPILE | 0.150711 | 0.365417 | 0.442163 | — | — | — |
| insert_range.test | COMPILE | 0.202742 | 0.502159 | 0.619110 | — | — | — |
| int.test | RUN | 0.107342 | 0.269978 | 0.319523 | 0.001320 | 0.001288 | 0.001099 |
| char.test | RUN | 0.106844 | 0.267355 | 0.317975 | 0.001375 | 0.001143 | 0.001188 |
| char_unsigned.test | RUN | 0.107800 | 0.266519 | 0.318383 | 0.001332 | 0.001234 | 0.001204 |
| integral_c.test | RUN | 0.122955 | 0.342076 | 0.390658 | 0.001307 | 0.001249 | 0.001113 |
| integral_c_unsigned.test | RUN | 0.127635 | 0.343476 | 0.392514 | 0.001139 | 0.001155 | 0.001111 |
| is_placeholder.test | COMPILE | 0.101400 | 0.242150 | 0.293454 | — | — | — |
| is_sequence.test | COMPILE | 0.125333 | 0.296542 | 0.343017 | — | — | — |
| iterator_tags.test | COMPILE | 0.104322 | 0.247308 | 0.296365 | — | — | — |
| joint_view.test | COMPILE | 0.139241 | 0.337769 | 0.399432 | — | — | — |
| lambda.test | COMPILE | 0.125741 | 0.302245 | 0.365196 | — | — | — |
| lambda_args.test | COMPILE | 0.118672 | 0.291077 | 0.361148 | — | — | — |
| list.test | COMPILE | 0.124347 | 0.309634 | 0.358288 | — | — | — |
| list_c.test | COMPILE | 0.127691 | 0.296163 | 0.366689 | — | — | — |
| logical.test | COMPILE | 0.101088 | 0.243144 | 0.289167 | — | — | — |
| lower_bound.test | COMPILE | 0.131420 | 0.317635 | 0.366418 | — | — | — |
| map.test | COMPILE | 0.155296 | 0.393535 | 0.468919 | — | — | — |
| max_element.test | COMPILE | 0.128017 | 0.293719 | 0.353189 | — | — | — |
| min_max.test | COMPILE | 0.106647 | 0.257653 | 0.303928 | — | — | — |
| multiset.test | COMPILE | 0.135456 | 0.345200 | 0.386029 | — | — | — |
| next.test | COMPILE | 0.102033 | 0.243242 | 0.296921 | — | — | — |
| no_has_xxx.test | COMPILE | 0.111951 | 0.257809 | 0.325824 | — | — | — |
| numeric_ops.test | COMPILE | 0.118578 | 0.298559 | 0.341238 | — | — | — |
| pair_view.test | COMPILE | 0.140900 | 0.335095 | 0.396309 | — | — | — |
| partition.test | COMPILE | 0.148385 | 0.369447 | 0.439684 | — | — | — |
| pop_front.test | COMPILE | 0.123055 | 0.297800 | 0.359899 | — | — | — |
| push_back.test | COMPILE | 0.104475 | 0.250651 | 0.297075 | — | — | — |
| push_front.test | COMPILE | 0.124429 | 0.291055 | 0.353689 | — | — | — |
| quote.test | COMPILE | 0.100765 | 0.230474 | 0.291995 | — | — | — |
| range_c.test | COMPILE | 0.130337 | 0.320759 | 0.371810 | — | — | — |
| remove.test | COMPILE | 0.136171 | 0.329476 | 0.387901 | — | — | — |
| remove_if.test | COMPILE | 0.142529 | 0.352506 | 0.407247 | — | — | — |
| replace.test | COMPILE | 0.151558 | 0.379890 | 0.435996 | — | — | — |
| replace_if.test | COMPILE | 0.153564 | 0.382242 | 0.444152 | — | — | — |
| reverse.test | COMPILE | 0.145035 | 0.360495 | 0.413711 | — | — | — |
| same_as.test | COMPILE | 0.106684 | 0.268561 | 0.311048 | — | — | — |
| set.test | COMPILE | 0.192749 | 0.504796 | 0.613132 | — | — | — |
| set_c.test | COMPILE | 0.139129 | 0.340853 | 0.410461 | — | — | — |
| single_view.test | COMPILE | 0.126925 | 0.322374 | 0.373653 | — | — | — |
| size.test | COMPILE | 0.122656 | 0.298460 | 0.344912 | — | — | — |
| size_t.test | RUN | 0.108122 | 0.277179 | 0.319931 | 0.001151 | 0.001066 | 0.001225 |
| sizeof.test | COMPILE | 0.099329 | 0.237704 | 0.279301 | — | — | — |
| sort.test | COMPILE | 0.161419 | 0.398898 | 0.463287 | — | — | — |
| stable_partition.test | COMPILE | 0.153297 | 0.372658 | 0.428849 | — | — | — |
| transform.test | COMPILE | 0.160357 | 0.407414 | 0.470641 | — | — | — |
| transform_view.test | COMPILE | 0.128644 | 0.328093 | 0.374788 | — | — | — |
| unique.test | COMPILE | 0.134602 | 0.338372 | 0.390285 | — | — | — |
| unpack_args.test | COMPILE | 0.127225 | 0.311502 | 0.361315 | — | — | — |
| upper_bound.test | COMPILE | 0.133290 | 0.310521 | 0.374050 | — | — | — |
| vector.test | COMPILE | 0.151398 | 0.390866 | 0.438035 | — | — | — |
| vector_c.test | COMPILE | 0.133060 | 0.316197 | 0.386879 | — | — | — |
| zip_view.test | COMPILE | 0.185610 | 0.476591 | 0.547453 | — | — | — |
| string.test | RUN | 0.304411 | 0.931305 | 0.840507 | 0.001035 | 0.001074 | 0.000841 |
| issue_69.test | RUN | 0.012981 | 0.035473 | 0.036613 | 0.000373 | 0.000478 | 0.001090 |
| issue_84.test | RUN | 0.030837 | 0.057396 | 0.070065 | 0.000421 | 0.000408 | 0.000771 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.998×, 1.002× | 0.994× |
| clang | 1.110× | 1.105×, 1.114× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000804s | 0.000820s | 0.000802s | byte equality observed |
| char.test | 10 | 0.000811s | 0.000848s | 0.000819s | byte equality observed |
| char_unsigned.test | 10 | 0.000806s | 0.000801s | 0.000824s | byte equality observed |
| for_each.test | 10 | 0.000837s | 0.000806s | 0.000832s | byte equality observed |
| int.test | 10 | 0.000810s | 0.000810s | 0.000817s | byte equality observed |
| integral_c.test | 10 | 0.000813s | 0.000811s | 0.000819s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000818s | 0.000821s | 0.000828s | byte equality observed |
| issue_69.test | 10 | 0.000373s | 0.000366s | 0.000800s | byte equality observed |
| issue_84.test | 10 | 0.000364s | 0.000373s | 0.000762s | byte equality observed |
| size_t.test | 10 | 0.000792s | 0.000800s | 0.000806s | byte equality observed |
| string.test | 10 | 0.000820s | 0.000828s | 0.000820s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
