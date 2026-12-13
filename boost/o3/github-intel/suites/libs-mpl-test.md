# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.300266 | 0.866727 | 0.815425 | — | — | — |
| largest_int.test | COMPILE | 0.101700 | 0.244579 | 0.309249 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011772 | 0.031232 | 0.034556 | — | — | — |
| template_arity.test | COMPILE | 0.093007 | 0.248017 | 0.304039 | — | — | — |
| is_seq.test | COMPILE | 0.003678 | 0.010888 | 0.022443 | — | — | — |
| token_equal.test | COMPILE | 0.003988 | 0.011330 | 0.022570 | — | — | — |
| advance.test | COMPILE | 0.106036 | 0.278702 | 0.323651 | — | — | — |
| always.test | COMPILE | 0.111944 | 0.280520 | 0.338550 | — | — | — |
| apply.test | COMPILE | 0.119218 | 0.301632 | 0.349406 | — | — | — |
| apply_wrap.test | COMPILE | 0.101824 | 0.253312 | 0.304839 | — | — | — |
| arithmetic.test | COMPILE | 0.112443 | 0.279588 | 0.346708 | — | — | — |
| as_sequence.test | COMPILE | 0.121896 | 0.303431 | 0.364529 | — | — | — |
| assert.test | COMPILE | 0.026523 | 0.059592 | 0.067606 | — | — | — |
| at.test | COMPILE | 0.119715 | 0.304690 | 0.365037 | — | — | — |
| back.test | COMPILE | 0.114152 | 0.290859 | 0.346633 | — | — | — |
| bind.test | COMPILE | 0.112200 | 0.274359 | 0.331297 | — | — | — |
| bitwise.test | COMPILE | 0.113712 | 0.285956 | 0.343129 | — | — | — |
| bool.test | RUN | 0.104646 | 0.245493 | 0.311506 | 0.001096 | 0.001291 | 0.001445 |
| comparison.test | COMPILE | 0.111091 | 0.280589 | 0.339540 | — | — | — |
| contains.test | COMPILE | 0.136340 | 0.344457 | 0.399879 | — | — | — |
| copy.test | COMPILE | 0.165590 | 0.405995 | 0.495169 | — | — | — |
| copy_if.test | COMPILE | 0.131987 | 0.366949 | 0.435893 | — | — | — |
| count.test | COMPILE | 0.123699 | 0.336178 | 0.418559 | — | — | — |
| count_if.test | COMPILE | 0.143016 | 0.359116 | 0.425057 | — | — | — |
| deque.test | COMPILE | 0.135636 | 0.339806 | 0.409669 | — | — | — |
| distance.test | COMPILE | 0.126170 | 0.311275 | 0.379517 | — | — | — |
| empty.test | COMPILE | 0.111616 | 0.282445 | 0.335688 | — | — | — |
| equal.test | COMPILE | 0.129329 | 0.319913 | 0.379587 | — | — | — |
| erase.test | COMPILE | 0.147748 | 0.372678 | 0.449533 | — | — | — |
| erase_range.test | COMPILE | 0.141440 | 0.363616 | 0.425796 | — | — | — |
| eval_if.test | COMPILE | 0.104937 | 0.251022 | 0.312088 | — | — | — |
| filter_view.test | COMPILE | 0.142101 | 0.361656 | 0.418483 | — | — | — |
| find.test | COMPILE | 0.137977 | 0.340867 | 0.408863 | — | — | — |
| find_if.test | COMPILE | 0.140858 | 0.354708 | 0.422084 | — | — | — |
| fold.test | COMPILE | 0.150284 | 0.368630 | 0.446174 | — | — | — |
| for_each.test | RUN | 0.213424 | 0.542046 | 0.688959 | 0.001212 | 0.001485 | 0.001530 |
| front.test | COMPILE | 0.113644 | 0.288499 | 0.351020 | — | — | — |
| get_tag_def.test | COMPILE | 0.101147 | 0.253460 | 0.302631 | — | — | — |
| has_xxx.test | COMPILE | 0.110108 | 0.266877 | 0.338210 | — | — | — |
| identity.test | COMPILE | 0.114355 | 0.281803 | 0.334459 | — | — | — |
| if.test | COMPILE | 0.106646 | 0.250183 | 0.302338 | — | — | — |
| index_of.test | COMPILE | 0.132462 | 0.323930 | 0.375919 | — | — | — |
| inherit.test | COMPILE | 0.107101 | 0.256504 | 0.310131 | — | — | — |
| insert.test | COMPILE | 0.150505 | 0.385465 | 0.465922 | — | — | — |
| insert_range.test | COMPILE | 0.210118 | 0.522353 | 0.665752 | — | — | — |
| int.test | RUN | 0.107873 | 0.281289 | 0.335380 | 0.001173 | 0.001192 | 0.001308 |
| char.test | RUN | 0.109971 | 0.283811 | 0.337094 | 0.001397 | 0.001238 | 0.001336 |
| char_unsigned.test | RUN | 0.108820 | 0.283815 | 0.335206 | 0.001282 | 0.001489 | 0.001408 |
| integral_c.test | RUN | 0.122540 | 0.357668 | 0.415678 | 0.001280 | 0.001188 | 0.001346 |
| integral_c_unsigned.test | RUN | 0.121933 | 0.358630 | 0.407250 | 0.001217 | 0.001414 | 0.001328 |
| is_placeholder.test | COMPILE | 0.106137 | 0.258427 | 0.307064 | — | — | — |
| is_sequence.test | COMPILE | 0.126442 | 0.313563 | 0.367049 | — | — | — |
| iterator_tags.test | COMPILE | 0.104450 | 0.261139 | 0.308024 | — | — | — |
| joint_view.test | COMPILE | 0.138616 | 0.354435 | 0.413563 | — | — | — |
| lambda.test | COMPILE | 0.129632 | 0.326356 | 0.390402 | — | — | — |
| lambda_args.test | COMPILE | 0.125228 | 0.308314 | 0.391447 | — | — | — |
| list.test | COMPILE | 0.128884 | 0.322547 | 0.383924 | — | — | — |
| list_c.test | COMPILE | 0.126501 | 0.314831 | 0.390140 | — | — | — |
| logical.test | COMPILE | 0.105750 | 0.256920 | 0.306884 | — | — | — |
| lower_bound.test | COMPILE | 0.134049 | 0.332746 | 0.389183 | — | — | — |
| map.test | COMPILE | 0.154770 | 0.411715 | 0.490403 | — | — | — |
| max_element.test | COMPILE | 0.124020 | 0.307772 | 0.377444 | — | — | — |
| min_max.test | COMPILE | 0.105485 | 0.271607 | 0.316970 | — | — | — |
| multiset.test | COMPILE | 0.133903 | 0.353562 | 0.412407 | — | — | — |
| next.test | COMPILE | 0.103609 | 0.250500 | 0.305299 | — | — | — |
| no_has_xxx.test | COMPILE | 0.108502 | 0.264845 | 0.336726 | — | — | — |
| numeric_ops.test | COMPILE | 0.119234 | 0.309719 | 0.365822 | — | — | — |
| pair_view.test | COMPILE | 0.138768 | 0.348180 | 0.415166 | — | — | — |
| partition.test | COMPILE | 0.151717 | 0.387088 | 0.462603 | — | — | — |
| pop_front.test | COMPILE | 0.123977 | 0.312472 | 0.372077 | — | — | — |
| push_back.test | COMPILE | 0.103231 | 0.270846 | 0.320436 | — | — | — |
| push_front.test | COMPILE | 0.127376 | 0.316451 | 0.378095 | — | — | — |
| quote.test | COMPILE | 0.103634 | 0.259328 | 0.312084 | — | — | — |
| range_c.test | COMPILE | 0.133159 | 0.331804 | 0.392651 | — | — | — |
| remove.test | COMPILE | 0.137831 | 0.346882 | 0.413544 | — | — | — |
| remove_if.test | COMPILE | 0.144344 | 0.365256 | 0.435358 | — | — | — |
| replace.test | COMPILE | 0.150020 | 0.400981 | 0.465398 | — | — | — |
| replace_if.test | COMPILE | 0.153255 | 0.403030 | 0.464222 | — | — | — |
| reverse.test | COMPILE | 0.145441 | 0.365112 | 0.436750 | — | — | — |
| same_as.test | COMPILE | 0.110714 | 0.271740 | 0.329945 | — | — | — |
| set.test | COMPILE | 0.186881 | 0.522092 | 0.669428 | — | — | — |
| set_c.test | COMPILE | 0.141537 | 0.353771 | 0.435188 | — | — | — |
| single_view.test | COMPILE | 0.127329 | 0.336434 | 0.388578 | — | — | — |
| size.test | COMPILE | 0.124077 | 0.309823 | 0.367312 | — | — | — |
| size_t.test | RUN | 0.109154 | 0.281617 | 0.349361 | 0.001179 | 0.001483 | 0.001351 |
| sizeof.test | COMPILE | 0.101337 | 0.246662 | 0.310011 | — | — | — |
| sort.test | COMPILE | 0.161971 | 0.405517 | 0.489998 | — | — | — |
| stable_partition.test | COMPILE | 0.152321 | 0.390860 | 0.458902 | — | — | — |
| transform.test | COMPILE | 0.161258 | 0.416888 | 0.495234 | — | — | — |
| transform_view.test | COMPILE | 0.130072 | 0.332309 | 0.400592 | — | — | — |
| unique.test | COMPILE | 0.139274 | 0.354339 | 0.411220 | — | — | — |
| unpack_args.test | COMPILE | 0.128888 | 0.324735 | 0.382362 | — | — | — |
| upper_bound.test | COMPILE | 0.132348 | 0.327272 | 0.393940 | — | — | — |
| vector.test | COMPILE | 0.146545 | 0.399604 | 0.479165 | — | — | — |
| vector_c.test | COMPILE | 0.132342 | 0.329614 | 0.398935 | — | — | — |
| zip_view.test | COMPILE | 0.188648 | 0.483067 | 0.580053 | — | — | — |
| string.test | RUN | 0.303715 | 0.981192 | 0.877109 | 0.000928 | 0.000940 | 0.000983 |
| issue_69.test | RUN | 0.012366 | 0.036445 | 0.040248 | 0.000505 | 0.000521 | 0.001179 |
| issue_84.test | RUN | 0.028914 | 0.072170 | 0.073038 | 0.000389 | 0.000443 | 0.000992 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.990×, 0.999× | 1.013× |
| clang | 1.099× | 1.117×, 1.082× | 0.977× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000807s | 0.000781s | 0.000846s | byte equality observed |
| char.test | 10 | 0.000784s | 0.000772s | 0.000835s | byte equality observed |
| char_unsigned.test | 10 | 0.000788s | 0.000788s | 0.000806s | byte equality observed |
| for_each.test | 10 | 0.000816s | 0.000828s | 0.000784s | byte equality observed |
| int.test | 10 | 0.000790s | 0.000793s | 0.000793s | byte equality observed |
| integral_c.test | 10 | 0.000796s | 0.000777s | 0.000770s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000805s | 0.000782s | 0.000775s | byte equality observed |
| issue_69.test | 10 | 0.000371s | 0.000373s | 0.000783s | byte equality observed |
| issue_84.test | 10 | 0.000364s | 0.000365s | 0.000803s | byte equality observed |
| size_t.test | 10 | 0.000812s | 0.000779s | 0.000805s | byte equality observed |
| string.test | 10 | 0.000797s | 0.000833s | 0.000786s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
