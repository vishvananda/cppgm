# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.294252 | 0.839569 | 0.807904 | — | — | — |
| largest_int.test | COMPILE | 0.094997 | 0.242074 | 0.272151 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011548 | 0.028972 | 0.033144 | — | — | — |
| template_arity.test | COMPILE | 0.092565 | 0.237189 | 0.267323 | — | — | — |
| is_seq.test | COMPILE | 0.003986 | 0.010120 | 0.020633 | — | — | — |
| token_equal.test | COMPILE | 0.004160 | 0.010900 | 0.019922 | — | — | — |
| advance.test | COMPILE | 0.105656 | 0.265293 | 0.316795 | — | — | — |
| always.test | COMPILE | 0.107515 | 0.266667 | 0.319718 | — | — | — |
| apply.test | COMPILE | 0.111075 | 0.284901 | 0.331690 | — | — | — |
| apply_wrap.test | COMPILE | 0.098495 | 0.240604 | 0.295440 | — | — | — |
| arithmetic.test | COMPILE | 0.107257 | 0.269570 | 0.325403 | — | — | — |
| as_sequence.test | COMPILE | 0.111093 | 0.294116 | 0.334164 | — | — | — |
| assert.test | COMPILE | 0.027097 | 0.054631 | 0.063987 | — | — | — |
| at.test | COMPILE | 0.115320 | 0.292276 | 0.345733 | — | — | — |
| back.test | COMPILE | 0.108529 | 0.279161 | 0.328107 | — | — | — |
| bind.test | COMPILE | 0.106236 | 0.265976 | 0.318141 | — | — | — |
| bitwise.test | COMPILE | 0.107041 | 0.272433 | 0.320385 | — | — | — |
| bool.test | RUN | 0.095292 | 0.242184 | 0.294064 | 0.001087 | 0.001332 | 0.001146 |
| comparison.test | COMPILE | 0.106526 | 0.273208 | 0.319484 | — | — | — |
| contains.test | COMPILE | 0.127240 | 0.328157 | 0.380817 | — | — | — |
| copy.test | COMPILE | 0.158629 | 0.398756 | 0.464290 | — | — | — |
| copy_if.test | COMPILE | 0.138369 | 0.350280 | 0.412807 | — | — | — |
| count.test | COMPILE | 0.131256 | 0.318742 | 0.388946 | — | — | — |
| count_if.test | COMPILE | 0.134339 | 0.342755 | 0.406845 | — | — | — |
| deque.test | COMPILE | 0.129433 | 0.333278 | 0.386063 | — | — | — |
| distance.test | COMPILE | 0.122269 | 0.300334 | 0.357514 | — | — | — |
| empty.test | COMPILE | 0.107035 | 0.268467 | 0.315359 | — | — | — |
| equal.test | COMPILE | 0.120416 | 0.313967 | 0.365952 | — | — | — |
| erase.test | COMPILE | 0.142103 | 0.364949 | 0.418341 | — | — | — |
| erase_range.test | COMPILE | 0.132394 | 0.346142 | 0.409227 | — | — | — |
| eval_if.test | COMPILE | 0.094267 | 0.254546 | 0.295791 | — | — | — |
| filter_view.test | COMPILE | 0.132575 | 0.351511 | 0.396098 | — | — | — |
| find.test | COMPILE | 0.130400 | 0.333118 | 0.388124 | — | — | — |
| find_if.test | COMPILE | 0.131475 | 0.343913 | 0.399157 | — | — | — |
| fold.test | COMPILE | 0.135221 | 0.352655 | 0.427073 | — | — | — |
| for_each.test | RUN | 0.201366 | 0.518119 | 0.646038 | 0.001097 | 0.001292 | 0.001132 |
| front.test | COMPILE | 0.111456 | 0.277801 | 0.328570 | — | — | — |
| get_tag_def.test | COMPILE | 0.097222 | 0.240644 | 0.287360 | — | — | — |
| has_xxx.test | COMPILE | 0.106786 | 0.260660 | 0.325303 | — | — | — |
| identity.test | COMPILE | 0.109083 | 0.275489 | 0.322939 | — | — | — |
| if.test | COMPILE | 0.098386 | 0.247554 | 0.282466 | — | — | — |
| index_of.test | COMPILE | 0.120362 | 0.318323 | 0.367743 | — | — | — |
| inherit.test | COMPILE | 0.095200 | 0.252798 | 0.294417 | — | — | — |
| insert.test | COMPILE | 0.142977 | 0.371962 | 0.439499 | — | — | — |
| insert_range.test | COMPILE | 0.196659 | 0.508339 | 0.626648 | — | — | — |
| int.test | RUN | 0.103471 | 0.269279 | 0.317173 | 0.001296 | 0.001357 | 0.001123 |
| char.test | RUN | 0.103072 | 0.268093 | 0.325806 | 0.001099 | 0.001114 | 0.001063 |
| char_unsigned.test | RUN | 0.104782 | 0.273021 | 0.318433 | 0.001068 | 0.001248 | 0.001144 |
| integral_c.test | RUN | 0.112706 | 0.351053 | 0.400089 | 0.001064 | 0.001370 | 0.001144 |
| integral_c_unsigned.test | RUN | 0.110879 | 0.352267 | 0.401769 | 0.001038 | 0.001201 | 0.001054 |
| is_placeholder.test | COMPILE | 0.096566 | 0.243850 | 0.280545 | — | — | — |
| is_sequence.test | COMPILE | 0.119435 | 0.299958 | 0.348579 | — | — | — |
| iterator_tags.test | COMPILE | 0.100516 | 0.256265 | 0.301305 | — | — | — |
| joint_view.test | COMPILE | 0.128901 | 0.340559 | 0.401692 | — | — | — |
| lambda.test | COMPILE | 0.124496 | 0.315350 | 0.376259 | — | — | — |
| lambda_args.test | COMPILE | 0.119230 | 0.295395 | 0.365915 | — | — | — |
| list.test | COMPILE | 0.124217 | 0.317205 | 0.368240 | — | — | — |
| list_c.test | COMPILE | 0.126018 | 0.306891 | 0.380811 | — | — | — |
| logical.test | COMPILE | 0.100279 | 0.249599 | 0.297379 | — | — | — |
| lower_bound.test | COMPILE | 0.129715 | 0.317030 | 0.365504 | — | — | — |
| map.test | COMPILE | 0.151745 | 0.399861 | 0.462606 | — | — | — |
| max_element.test | COMPILE | 0.123413 | 0.299842 | 0.366079 | — | — | — |
| min_max.test | COMPILE | 0.102019 | 0.257489 | 0.315705 | — | — | — |
| multiset.test | COMPILE | 0.127528 | 0.338349 | 0.388350 | — | — | — |
| next.test | COMPILE | 0.098618 | 0.249065 | 0.291120 | — | — | — |
| no_has_xxx.test | COMPILE | 0.107038 | 0.261146 | 0.329032 | — | — | — |
| numeric_ops.test | COMPILE | 0.114040 | 0.297022 | 0.355621 | — | — | — |
| pair_view.test | COMPILE | 0.133645 | 0.339052 | 0.395597 | — | — | — |
| partition.test | COMPILE | 0.140272 | 0.379261 | 0.440952 | — | — | — |
| pop_front.test | COMPILE | 0.120793 | 0.293598 | 0.361547 | — | — | — |
| push_back.test | COMPILE | 0.102607 | 0.248939 | 0.305254 | — | — | — |
| push_front.test | COMPILE | 0.119591 | 0.308307 | 0.361190 | — | — | — |
| quote.test | COMPILE | 0.097515 | 0.249488 | 0.295373 | — | — | — |
| range_c.test | COMPILE | 0.125154 | 0.321733 | 0.378601 | — | — | — |
| remove.test | COMPILE | 0.131889 | 0.337448 | 0.393348 | — | — | — |
| remove_if.test | COMPILE | 0.132348 | 0.361144 | 0.412671 | — | — | — |
| replace.test | COMPILE | 0.147006 | 0.384878 | 0.439097 | — | — | — |
| replace_if.test | COMPILE | 0.150460 | 0.388147 | 0.452489 | — | — | — |
| reverse.test | COMPILE | 0.134445 | 0.361053 | 0.418495 | — | — | — |
| same_as.test | COMPILE | 0.105074 | 0.263418 | 0.309193 | — | — | — |
| set.test | COMPILE | 0.189396 | 0.505321 | 0.621159 | — | — | — |
| set_c.test | COMPILE | 0.136585 | 0.346728 | 0.422236 | — | — | — |
| single_view.test | COMPILE | 0.127690 | 0.321367 | 0.371630 | — | — | — |
| size.test | COMPILE | 0.121545 | 0.303172 | 0.353761 | — | — | — |
| size_t.test | RUN | 0.105954 | 0.276082 | 0.328531 | 0.001078 | 0.001223 | 0.001209 |
| sizeof.test | COMPILE | 0.098164 | 0.241493 | 0.289374 | — | — | — |
| sort.test | COMPILE | 0.151333 | 0.396690 | 0.472468 | — | — | — |
| stable_partition.test | COMPILE | 0.147070 | 0.379694 | 0.445108 | — | — | — |
| transform.test | COMPILE | 0.154439 | 0.405269 | 0.480071 | — | — | — |
| transform_view.test | COMPILE | 0.128911 | 0.326049 | 0.373663 | — | — | — |
| unique.test | COMPILE | 0.135672 | 0.337016 | 0.398092 | — | — | — |
| unpack_args.test | COMPILE | 0.124781 | 0.318206 | 0.367518 | — | — | — |
| upper_bound.test | COMPILE | 0.128527 | 0.313738 | 0.371272 | — | — | — |
| vector.test | COMPILE | 0.140867 | 0.384662 | 0.444272 | — | — | — |
| vector_c.test | COMPILE | 0.125849 | 0.310594 | 0.383739 | — | — | — |
| zip_view.test | COMPILE | 0.183330 | 0.483388 | 0.568381 | — | — | — |
| string.test | RUN | 0.292493 | 0.935605 | 0.823417 | 0.000915 | 0.000864 | 0.000850 |
| issue_69.test | RUN | 0.012774 | 0.034881 | 0.035322 | 0.000381 | 0.000505 | 0.001065 |
| issue_84.test | RUN | 0.029554 | 0.071978 | 0.068085 | 0.000403 | 0.000407 | 0.000784 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.006×, 0.996× | 0.993× |
| clang | 1.097× | 1.088×, 1.105× | 1.016× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000819s | 0.000832s | 0.000843s | byte equality observed |
| char.test | 10 | 0.000822s | 0.000828s | 0.000803s | byte equality observed |
| char_unsigned.test | 10 | 0.000844s | 0.000803s | 0.000824s | byte equality observed |
| for_each.test | 10 | 0.000824s | 0.000834s | 0.000831s | byte equality observed |
| int.test | 10 | 0.000836s | 0.000824s | 0.000839s | byte equality observed |
| integral_c.test | 10 | 0.000841s | 0.000807s | 0.000844s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000829s | 0.000827s | 0.000820s | byte equality observed |
| issue_69.test | 10 | 0.000371s | 0.000369s | 0.000808s | byte equality observed |
| issue_84.test | 10 | 0.000372s | 0.000372s | 0.000796s | byte equality observed |
| size_t.test | 10 | 0.000826s | 0.000802s | 0.000805s | byte equality observed |
| string.test | 10 | 0.000832s | 0.000846s | 0.000823s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
