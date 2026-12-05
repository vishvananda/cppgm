# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.299480 | 0.819258 | 0.790945 | — | — | — |
| largest_int.test | COMPILE | 0.096691 | 0.242212 | 0.273920 | — | — | — |
| msvc_is_class.test | COMPILE | 0.010892 | 0.028207 | 0.030418 | — | — | — |
| template_arity.test | COMPILE | 0.096869 | 0.238581 | 0.267663 | — | — | — |
| is_seq.test | COMPILE | 0.003564 | 0.009404 | 0.016057 | — | — | — |
| token_equal.test | COMPILE | 0.003889 | 0.009746 | 0.017040 | — | — | — |
| advance.test | COMPILE | 0.102349 | 0.262583 | 0.303661 | — | — | — |
| always.test | COMPILE | 0.107709 | 0.261056 | 0.315602 | — | — | — |
| apply.test | COMPILE | 0.110496 | 0.281317 | 0.331092 | — | — | — |
| apply_wrap.test | COMPILE | 0.096911 | 0.228810 | 0.280307 | — | — | — |
| arithmetic.test | COMPILE | 0.103751 | 0.268250 | 0.315698 | — | — | — |
| as_sequence.test | COMPILE | 0.113266 | 0.288230 | 0.332661 | — | — | — |
| assert.test | COMPILE | 0.026835 | 0.054468 | 0.058467 | — | — | — |
| at.test | COMPILE | 0.110515 | 0.283917 | 0.338671 | — | — | — |
| back.test | COMPILE | 0.106819 | 0.275719 | 0.317623 | — | — | — |
| bind.test | COMPILE | 0.106580 | 0.267150 | 0.306991 | — | — | — |
| bitwise.test | COMPILE | 0.105323 | 0.264749 | 0.324313 | — | — | — |
| bool.test | RUN | 0.094754 | 0.236570 | 0.285799 | 0.001079 | 0.001172 | 0.001143 |
| comparison.test | COMPILE | 0.103503 | 0.268436 | 0.306310 | — | — | — |
| contains.test | COMPILE | 0.119629 | 0.320544 | 0.373649 | — | — | — |
| copy.test | COMPILE | 0.147517 | 0.384843 | 0.453025 | — | — | — |
| copy_if.test | COMPILE | 0.133520 | 0.339326 | 0.404570 | — | — | — |
| count.test | COMPILE | 0.130386 | 0.319623 | 0.386551 | — | — | — |
| count_if.test | COMPILE | 0.133871 | 0.324841 | 0.401323 | — | — | — |
| deque.test | COMPILE | 0.129582 | 0.317519 | 0.383089 | — | — | — |
| distance.test | COMPILE | 0.119965 | 0.298093 | 0.347222 | — | — | — |
| empty.test | COMPILE | 0.107165 | 0.260564 | 0.310472 | — | — | — |
| equal.test | COMPILE | 0.121142 | 0.308297 | 0.355290 | — | — | — |
| erase.test | COMPILE | 0.137732 | 0.356113 | 0.418878 | — | — | — |
| erase_range.test | COMPILE | 0.136100 | 0.342814 | 0.403128 | — | — | — |
| eval_if.test | COMPILE | 0.098669 | 0.237536 | 0.280797 | — | — | — |
| filter_view.test | COMPILE | 0.130335 | 0.338460 | 0.386781 | — | — | — |
| find.test | COMPILE | 0.132497 | 0.325265 | 0.381513 | — | — | — |
| find_if.test | COMPILE | 0.132911 | 0.332744 | 0.391315 | — | — | — |
| fold.test | COMPILE | 0.139930 | 0.350383 | 0.420240 | — | — | — |
| for_each.test | RUN | 0.199995 | 0.511863 | 0.641422 | 0.001166 | 0.001246 | 0.001066 |
| front.test | COMPILE | 0.110644 | 0.278189 | 0.321880 | — | — | — |
| get_tag_def.test | COMPILE | 0.096438 | 0.240201 | 0.285772 | — | — | — |
| has_xxx.test | COMPILE | 0.105896 | 0.253683 | 0.316607 | — | — | — |
| identity.test | COMPILE | 0.107219 | 0.271955 | 0.318098 | — | — | — |
| if.test | COMPILE | 0.098172 | 0.229003 | 0.279465 | — | — | — |
| index_of.test | COMPILE | 0.121519 | 0.305606 | 0.366897 | — | — | — |
| inherit.test | COMPILE | 0.098384 | 0.242635 | 0.282623 | — | — | — |
| insert.test | COMPILE | 0.138573 | 0.370888 | 0.430917 | — | — | — |
| insert_range.test | COMPILE | 0.193161 | 0.493338 | 0.612997 | — | — | — |
| int.test | RUN | 0.095188 | 0.263713 | 0.309929 | 0.001064 | 0.001241 | 0.001065 |
| char.test | RUN | 0.105159 | 0.276208 | 0.322372 | 0.001068 | 0.001077 | 0.000968 |
| char_unsigned.test | RUN | 0.104011 | 0.271108 | 0.304905 | 0.001278 | 0.001192 | 0.001034 |
| integral_c.test | RUN | 0.119757 | 0.342343 | 0.396528 | 0.001033 | 0.001215 | 0.001049 |
| integral_c_unsigned.test | RUN | 0.110780 | 0.344072 | 0.379050 | 0.001161 | 0.001125 | 0.000794 |
| is_placeholder.test | COMPILE | 0.096505 | 0.234935 | 0.291715 | — | — | — |
| is_sequence.test | COMPILE | 0.113924 | 0.294787 | 0.335622 | — | — | — |
| iterator_tags.test | COMPILE | 0.097865 | 0.247706 | 0.290447 | — | — | — |
| joint_view.test | COMPILE | 0.130794 | 0.336844 | 0.392128 | — | — | — |
| lambda.test | COMPILE | 0.123072 | 0.310868 | 0.363857 | — | — | — |
| lambda_args.test | COMPILE | 0.113739 | 0.285762 | 0.364200 | — | — | — |
| list.test | COMPILE | 0.118944 | 0.308821 | 0.361940 | — | — | — |
| list_c.test | COMPILE | 0.117658 | 0.306683 | 0.365052 | — | — | — |
| logical.test | COMPILE | 0.096459 | 0.244800 | 0.285208 | — | — | — |
| lower_bound.test | COMPILE | 0.122189 | 0.305453 | 0.363470 | — | — | — |
| map.test | COMPILE | 0.147860 | 0.389256 | 0.466631 | — | — | — |
| max_element.test | COMPILE | 0.117911 | 0.287762 | 0.354247 | — | — | — |
| min_max.test | COMPILE | 0.102528 | 0.252671 | 0.294414 | — | — | — |
| multiset.test | COMPILE | 0.129896 | 0.340030 | 0.382849 | — | — | — |
| next.test | COMPILE | 0.096641 | 0.237540 | 0.286620 | — | — | — |
| no_has_xxx.test | COMPILE | 0.104743 | 0.249667 | 0.306621 | — | — | — |
| numeric_ops.test | COMPILE | 0.113031 | 0.289461 | 0.343591 | — | — | — |
| pair_view.test | COMPILE | 0.135601 | 0.338062 | 0.384000 | — | — | — |
| partition.test | COMPILE | 0.146029 | 0.371339 | 0.435394 | — | — | — |
| pop_front.test | COMPILE | 0.120109 | 0.293032 | 0.345801 | — | — | — |
| push_back.test | COMPILE | 0.099543 | 0.250879 | 0.298030 | — | — | — |
| push_front.test | COMPILE | 0.120772 | 0.303975 | 0.344991 | — | — | — |
| quote.test | COMPILE | 0.100073 | 0.241366 | 0.286783 | — | — | — |
| range_c.test | COMPILE | 0.122635 | 0.322152 | 0.362386 | — | — | — |
| remove.test | COMPILE | 0.131335 | 0.335291 | 0.387543 | — | — | — |
| remove_if.test | COMPILE | 0.132223 | 0.349413 | 0.393722 | — | — | — |
| replace.test | COMPILE | 0.145271 | 0.379233 | 0.434791 | — | — | — |
| replace_if.test | COMPILE | 0.145803 | 0.373182 | 0.440569 | — | — | — |
| reverse.test | COMPILE | 0.137411 | 0.349861 | 0.410890 | — | — | — |
| same_as.test | COMPILE | 0.098747 | 0.255930 | 0.308379 | — | — | — |
| set.test | COMPILE | 0.179022 | 0.497306 | 0.610636 | — | — | — |
| set_c.test | COMPILE | 0.135673 | 0.343410 | 0.415543 | — | — | — |
| single_view.test | COMPILE | 0.122786 | 0.317253 | 0.358338 | — | — | — |
| size.test | COMPILE | 0.115623 | 0.291284 | 0.336007 | — | — | — |
| size_t.test | RUN | 0.103588 | 0.275733 | 0.317434 | 0.001185 | 0.001235 | 0.001077 |
| sizeof.test | COMPILE | 0.096173 | 0.240933 | 0.278968 | — | — | — |
| sort.test | COMPILE | 0.155329 | 0.388998 | 0.457633 | — | — | — |
| stable_partition.test | COMPILE | 0.145235 | 0.366534 | 0.421322 | — | — | — |
| transform.test | COMPILE | 0.155069 | 0.386961 | 0.464987 | — | — | — |
| transform_view.test | COMPILE | 0.125874 | 0.313694 | 0.369050 | — | — | — |
| unique.test | COMPILE | 0.134047 | 0.335497 | 0.389799 | — | — | — |
| unpack_args.test | COMPILE | 0.120729 | 0.309349 | 0.358081 | — | — | — |
| upper_bound.test | COMPILE | 0.124925 | 0.315282 | 0.354519 | — | — | — |
| vector.test | COMPILE | 0.145341 | 0.372285 | 0.440763 | — | — | — |
| vector_c.test | COMPILE | 0.126011 | 0.307434 | 0.381418 | — | — | — |
| zip_view.test | COMPILE | 0.176990 | 0.470705 | 0.543044 | — | — | — |
| string.test | RUN | 0.293142 | 0.928977 | 0.815533 | 0.000847 | 0.000837 | 0.000733 |
| issue_69.test | RUN | 0.011793 | 0.033756 | 0.032800 | 0.000375 | 0.000471 | 0.000995 |
| issue_84.test | RUN | 0.030557 | 0.070645 | 0.065954 | 0.000357 | 0.000374 | 0.000745 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 0.999×, 1.006× | 1.007× |
| clang | 1.108× | 1.100×, 1.115× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000810s | 0.000833s | 0.000817s | byte equality observed |
| char.test | 10 | 0.000831s | 0.000834s | 0.000834s | byte equality observed |
| char_unsigned.test | 10 | 0.000803s | 0.000816s | 0.000820s | byte equality observed |
| for_each.test | 10 | 0.000835s | 0.000838s | 0.000826s | byte equality observed |
| int.test | 10 | 0.000807s | 0.000799s | 0.000813s | byte equality observed |
| integral_c.test | 10 | 0.000813s | 0.000814s | 0.000807s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000812s | 0.000824s | 0.000825s | byte equality observed |
| issue_69.test | 10 | 0.000365s | 0.000367s | 0.000833s | byte equality observed |
| issue_84.test | 10 | 0.000364s | 0.000366s | 0.000797s | byte equality observed |
| size_t.test | 10 | 0.000816s | 0.000818s | 0.000796s | byte equality observed |
| string.test | 10 | 0.000825s | 0.000829s | 0.000791s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
