# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.291659 | 0.839016 | 0.786996 | — | — | — |
| largest_int.test | COMPILE | 0.093337 | 0.235291 | 0.290317 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011409 | 0.028556 | 0.032654 | — | — | — |
| template_arity.test | COMPILE | 0.095275 | 0.233949 | 0.286552 | — | — | — |
| is_seq.test | COMPILE | 0.003932 | 0.010006 | 0.018508 | — | — | — |
| token_equal.test | COMPILE | 0.003992 | 0.009954 | 0.017292 | — | — | — |
| advance.test | COMPILE | 0.104081 | 0.269317 | 0.305961 | — | — | — |
| always.test | COMPILE | 0.104250 | 0.272408 | 0.320153 | — | — | — |
| apply.test | COMPILE | 0.112208 | 0.279083 | 0.341139 | — | — | — |
| apply_wrap.test | COMPILE | 0.094165 | 0.242063 | 0.285740 | — | — | — |
| arithmetic.test | COMPILE | 0.105730 | 0.268579 | 0.319405 | — | — | — |
| as_sequence.test | COMPILE | 0.114398 | 0.298550 | 0.340435 | — | — | — |
| assert.test | COMPILE | 0.027041 | 0.054864 | 0.060351 | — | — | — |
| at.test | COMPILE | 0.115380 | 0.288956 | 0.343079 | — | — | — |
| back.test | COMPILE | 0.106649 | 0.279473 | 0.326519 | — | — | — |
| bind.test | COMPILE | 0.104678 | 0.267221 | 0.311514 | — | — | — |
| bitwise.test | COMPILE | 0.105873 | 0.273058 | 0.320224 | — | — | — |
| bool.test | RUN | 0.093934 | 0.239993 | 0.292780 | 0.001051 | 0.001185 | 0.001080 |
| comparison.test | COMPILE | 0.104765 | 0.273121 | 0.323518 | — | — | — |
| contains.test | COMPILE | 0.128430 | 0.330221 | 0.378031 | — | — | — |
| copy.test | COMPILE | 0.149730 | 0.391774 | 0.457048 | — | — | — |
| copy_if.test | COMPILE | 0.135912 | 0.348532 | 0.413693 | — | — | — |
| count.test | COMPILE | 0.122376 | 0.325932 | 0.391768 | — | — | — |
| count_if.test | COMPILE | 0.136532 | 0.344287 | 0.397413 | — | — | — |
| deque.test | COMPILE | 0.129785 | 0.330372 | 0.386716 | — | — | — |
| distance.test | COMPILE | 0.120537 | 0.298618 | 0.361435 | — | — | — |
| empty.test | COMPILE | 0.104198 | 0.271506 | 0.322149 | — | — | — |
| equal.test | COMPILE | 0.120373 | 0.315370 | 0.357072 | — | — | — |
| erase.test | COMPILE | 0.140960 | 0.362188 | 0.420803 | — | — | — |
| erase_range.test | COMPILE | 0.128873 | 0.346753 | 0.401954 | — | — | — |
| eval_if.test | COMPILE | 0.097749 | 0.247610 | 0.292814 | — | — | — |
| filter_view.test | COMPILE | 0.128862 | 0.350424 | 0.389554 | — | — | — |
| find.test | COMPILE | 0.123451 | 0.327459 | 0.382768 | — | — | — |
| find_if.test | COMPILE | 0.125417 | 0.340253 | 0.399705 | — | — | — |
| fold.test | COMPILE | 0.138222 | 0.351182 | 0.424330 | — | — | — |
| for_each.test | RUN | 0.195333 | 0.525708 | 0.644630 | 0.001067 | 0.001181 | 0.001105 |
| front.test | COMPILE | 0.108952 | 0.276494 | 0.332917 | — | — | — |
| get_tag_def.test | COMPILE | 0.091225 | 0.241854 | 0.285963 | — | — | — |
| has_xxx.test | COMPILE | 0.103155 | 0.262988 | 0.322959 | — | — | — |
| identity.test | COMPILE | 0.098145 | 0.271870 | 0.318111 | — | — | — |
| if.test | COMPILE | 0.094864 | 0.241718 | 0.284685 | — | — | — |
| index_of.test | COMPILE | 0.120380 | 0.312998 | 0.363194 | — | — | — |
| inherit.test | COMPILE | 0.096165 | 0.250151 | 0.289511 | — | — | — |
| insert.test | COMPILE | 0.140419 | 0.368384 | 0.438343 | — | — | — |
| insert_range.test | COMPILE | 0.189364 | 0.495912 | 0.623075 | — | — | — |
| int.test | RUN | 0.101153 | 0.268229 | 0.324610 | 0.001013 | 0.001274 | 0.001066 |
| char.test | RUN | 0.101854 | 0.272429 | 0.314429 | 0.001020 | 0.001053 | 0.001125 |
| char_unsigned.test | RUN | 0.098913 | 0.271287 | 0.316601 | 0.001060 | 0.001202 | 0.001002 |
| integral_c.test | RUN | 0.115559 | 0.347599 | 0.401729 | 0.001015 | 0.001169 | 0.001051 |
| integral_c_unsigned.test | RUN | 0.099995 | 0.343367 | 0.399384 | 0.001002 | 0.001235 | 0.000925 |
| is_placeholder.test | COMPILE | 0.096024 | 0.240967 | 0.283014 | — | — | — |
| is_sequence.test | COMPILE | 0.111151 | 0.301600 | 0.346726 | — | — | — |
| iterator_tags.test | COMPILE | 0.097295 | 0.253191 | 0.299566 | — | — | — |
| joint_view.test | COMPILE | 0.123546 | 0.339271 | 0.396505 | — | — | — |
| lambda.test | COMPILE | 0.124221 | 0.313888 | 0.373379 | — | — | — |
| lambda_args.test | COMPILE | 0.109983 | 0.294347 | 0.363650 | — | — | — |
| list.test | COMPILE | 0.120759 | 0.312507 | 0.361978 | — | — | — |
| list_c.test | COMPILE | 0.118964 | 0.303356 | 0.377589 | — | — | — |
| logical.test | COMPILE | 0.095249 | 0.240422 | 0.297168 | — | — | — |
| lower_bound.test | COMPILE | 0.122381 | 0.316847 | 0.369858 | — | — | — |
| map.test | COMPILE | 0.139028 | 0.390119 | 0.459961 | — | — | — |
| max_element.test | COMPILE | 0.115698 | 0.301055 | 0.361609 | — | — | — |
| min_max.test | COMPILE | 0.100098 | 0.248704 | 0.309986 | — | — | — |
| multiset.test | COMPILE | 0.127109 | 0.333172 | 0.390170 | — | — | — |
| next.test | COMPILE | 0.090183 | 0.242024 | 0.291675 | — | — | — |
| no_has_xxx.test | COMPILE | 0.102074 | 0.260143 | 0.321658 | — | — | — |
| numeric_ops.test | COMPILE | 0.107844 | 0.285621 | 0.352363 | — | — | — |
| pair_view.test | COMPILE | 0.135192 | 0.336893 | 0.392505 | — | — | — |
| partition.test | COMPILE | 0.127790 | 0.364905 | 0.433207 | — | — | — |
| pop_front.test | COMPILE | 0.121160 | 0.301337 | 0.354970 | — | — | — |
| push_back.test | COMPILE | 0.094651 | 0.246201 | 0.300364 | — | — | — |
| push_front.test | COMPILE | 0.117808 | 0.291996 | 0.360755 | — | — | — |
| quote.test | COMPILE | 0.093135 | 0.226940 | 0.292567 | — | — | — |
| range_c.test | COMPILE | 0.122716 | 0.321939 | 0.357042 | — | — | — |
| remove.test | COMPILE | 0.128955 | 0.336921 | 0.371729 | — | — | — |
| remove_if.test | COMPILE | 0.129849 | 0.349766 | 0.417242 | — | — | — |
| replace.test | COMPILE | 0.140956 | 0.379538 | 0.430831 | — | — | — |
| replace_if.test | COMPILE | 0.142365 | 0.387660 | 0.444775 | — | — | — |
| reverse.test | COMPILE | 0.137927 | 0.356654 | 0.420045 | — | — | — |
| same_as.test | COMPILE | 0.103892 | 0.257082 | 0.316908 | — | — | — |
| set.test | COMPILE | 0.165891 | 0.503016 | 0.609316 | — | — | — |
| set_c.test | COMPILE | 0.133145 | 0.339335 | 0.420503 | — | — | — |
| single_view.test | COMPILE | 0.119454 | 0.317532 | 0.365725 | — | — | — |
| size.test | COMPILE | 0.115696 | 0.292629 | 0.347885 | — | — | — |
| size_t.test | RUN | 0.098878 | 0.277494 | 0.325699 | 0.001039 | 0.001209 | 0.001059 |
| sizeof.test | COMPILE | 0.092604 | 0.241540 | 0.278895 | — | — | — |
| sort.test | COMPILE | 0.147057 | 0.393634 | 0.459815 | — | — | — |
| stable_partition.test | COMPILE | 0.145475 | 0.366120 | 0.435330 | — | — | — |
| transform.test | COMPILE | 0.152832 | 0.398896 | 0.474569 | — | — | — |
| transform_view.test | COMPILE | 0.122471 | 0.320377 | 0.375425 | — | — | — |
| unique.test | COMPILE | 0.130903 | 0.332427 | 0.390913 | — | — | — |
| unpack_args.test | COMPILE | 0.122409 | 0.311278 | 0.363405 | — | — | — |
| upper_bound.test | COMPILE | 0.125570 | 0.310178 | 0.371194 | — | — | — |
| vector.test | COMPILE | 0.144298 | 0.376548 | 0.436676 | — | — | — |
| vector_c.test | COMPILE | 0.121262 | 0.317572 | 0.382835 | — | — | — |
| zip_view.test | COMPILE | 0.169992 | 0.479257 | 0.535556 | — | — | — |
| string.test | RUN | 0.275654 | 0.923728 | 0.847403 | 0.000786 | 0.000865 | 0.000808 |
| issue_69.test | RUN | 0.011893 | 0.034540 | 0.035037 | 0.000363 | 0.000434 | 0.001013 |
| issue_84.test | RUN | 0.031245 | 0.068213 | 0.065865 | 0.000343 | 0.000385 | 0.000764 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.986×, 1.001× | 0.999× |
| clang | 1.109×† | 1.142×, 1.077× | 0.979× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000791s | 0.000830s | 0.000846s | byte equality observed |
| char.test | 10 | 0.000800s | 0.000813s | 0.000848s | byte equality observed |
| char_unsigned.test | 10 | 0.000798s | 0.000800s | 0.000835s | byte equality observed |
| for_each.test | 10 | 0.000814s | 0.000793s | 0.000829s | byte equality observed |
| int.test | 10 | 0.000815s | 0.000769s | 0.000811s | byte equality observed |
| integral_c.test | 10 | 0.000806s | 0.000774s | 0.000782s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000815s | 0.000778s | 0.000793s | byte equality observed |
| issue_69.test | 10 | 0.000360s | 0.000368s | 0.000758s | byte equality observed |
| issue_84.test | 10 | 0.000361s | 0.000359s | 0.000791s | byte equality observed |
| size_t.test | 10 | 0.000791s | 0.000787s | 0.000798s | byte equality observed |
| string.test | 10 | 0.000802s | 0.000784s | 0.000798s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
