# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.295323 | 0.869127 | 0.790779 | — | — | — |
| largest_int.test | COMPILE | 0.102250 | 0.235605 | 0.279062 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011570 | 0.029357 | 0.032461 | — | — | — |
| template_arity.test | COMPILE | 0.099619 | 0.236015 | 0.275318 | — | — | — |
| is_seq.test | COMPILE | 0.004118 | 0.010621 | 0.019416 | — | — | — |
| token_equal.test | COMPILE | 0.004466 | 0.010930 | 0.019325 | — | — | — |
| advance.test | COMPILE | 0.110074 | 0.265965 | 0.317773 | — | — | — |
| always.test | COMPILE | 0.110629 | 0.279588 | 0.328325 | — | — | — |
| apply.test | COMPILE | 0.112396 | 0.290463 | 0.342469 | — | — | — |
| apply_wrap.test | COMPILE | 0.100701 | 0.250036 | 0.293106 | — | — | — |
| arithmetic.test | COMPILE | 0.109848 | 0.282539 | 0.327619 | — | — | — |
| as_sequence.test | COMPILE | 0.120107 | 0.304585 | 0.351113 | — | — | — |
| assert.test | COMPILE | 0.027563 | 0.049549 | 0.063872 | — | — | — |
| at.test | COMPILE | 0.117577 | 0.299012 | 0.355375 | — | — | — |
| back.test | COMPILE | 0.113778 | 0.287258 | 0.341420 | — | — | — |
| bind.test | COMPILE | 0.110667 | 0.271454 | 0.319300 | — | — | — |
| bitwise.test | COMPILE | 0.110918 | 0.279443 | 0.329841 | — | — | — |
| bool.test | RUN | 0.102494 | 0.250174 | 0.298977 | 0.001044 | 0.001434 | 0.001137 |
| comparison.test | COMPILE | 0.109355 | 0.279691 | 0.328157 | — | — | — |
| contains.test | COMPILE | 0.130675 | 0.339173 | 0.383552 | — | — | — |
| copy.test | COMPILE | 0.160443 | 0.409341 | 0.471165 | — | — | — |
| copy_if.test | COMPILE | 0.141448 | 0.360208 | 0.425819 | — | — | — |
| count.test | COMPILE | 0.135358 | 0.330926 | 0.403484 | — | — | — |
| count_if.test | COMPILE | 0.140343 | 0.351643 | 0.409050 | — | — | — |
| deque.test | COMPILE | 0.134667 | 0.341524 | 0.396061 | — | — | — |
| distance.test | COMPILE | 0.121578 | 0.310753 | 0.365701 | — | — | — |
| empty.test | COMPILE | 0.111928 | 0.270881 | 0.320108 | — | — | — |
| equal.test | COMPILE | 0.128079 | 0.321903 | 0.360987 | — | — | — |
| erase.test | COMPILE | 0.147191 | 0.371589 | 0.425967 | — | — | — |
| erase_range.test | COMPILE | 0.140910 | 0.352305 | 0.409442 | — | — | — |
| eval_if.test | COMPILE | 0.099863 | 0.256255 | 0.298343 | — | — | — |
| filter_view.test | COMPILE | 0.142216 | 0.356535 | 0.397912 | — | — | — |
| find.test | COMPILE | 0.133468 | 0.332069 | 0.392213 | — | — | — |
| find_if.test | COMPILE | 0.138254 | 0.352845 | 0.401490 | — | — | — |
| fold.test | COMPILE | 0.142818 | 0.358072 | 0.422970 | — | — | — |
| for_each.test | RUN | 0.213728 | 0.534830 | 0.645007 | 0.001291 | 0.001335 | 0.001147 |
| front.test | COMPILE | 0.108715 | 0.283443 | 0.334957 | — | — | — |
| get_tag_def.test | COMPILE | 0.101866 | 0.248558 | 0.288479 | — | — | — |
| has_xxx.test | COMPILE | 0.110264 | 0.267264 | 0.324996 | — | — | — |
| identity.test | COMPILE | 0.119409 | 0.276903 | 0.320596 | — | — | — |
| if.test | COMPILE | 0.100374 | 0.241527 | 0.286532 | — | — | — |
| index_of.test | COMPILE | 0.129916 | 0.319144 | 0.369212 | — | — | — |
| inherit.test | COMPILE | 0.107507 | 0.254555 | 0.292522 | — | — | — |
| insert.test | COMPILE | 0.150645 | 0.382448 | 0.448960 | — | — | — |
| insert_range.test | COMPILE | 0.206073 | 0.511679 | 0.622609 | — | — | — |
| int.test | RUN | 0.106002 | 0.276433 | 0.322389 | 0.001223 | 0.001220 | 0.001180 |
| char.test | RUN | 0.112833 | 0.283403 | 0.323794 | 0.001316 | 0.001089 | 0.001093 |
| char_unsigned.test | RUN | 0.109686 | 0.279097 | 0.323433 | 0.001314 | 0.001502 | 0.001113 |
| integral_c.test | RUN | 0.127780 | 0.352761 | 0.402981 | 0.001209 | 0.001228 | 0.001158 |
| integral_c_unsigned.test | RUN | 0.119220 | 0.355208 | 0.401094 | 0.000915 | 0.001152 | 0.001149 |
| is_placeholder.test | COMPILE | 0.105753 | 0.253666 | 0.291023 | — | — | — |
| is_sequence.test | COMPILE | 0.128355 | 0.312269 | 0.350039 | — | — | — |
| iterator_tags.test | COMPILE | 0.106294 | 0.256689 | 0.295986 | — | — | — |
| joint_view.test | COMPILE | 0.138476 | 0.344671 | 0.395367 | — | — | — |
| lambda.test | COMPILE | 0.128911 | 0.320075 | 0.379439 | — | — | — |
| lambda_args.test | COMPILE | 0.122447 | 0.299631 | 0.371624 | — | — | — |
| list.test | COMPILE | 0.127514 | 0.315397 | 0.365009 | — | — | — |
| list_c.test | COMPILE | 0.127335 | 0.307557 | 0.380557 | — | — | — |
| logical.test | COMPILE | 0.103405 | 0.248142 | 0.285277 | — | — | — |
| lower_bound.test | COMPILE | 0.130941 | 0.318196 | 0.374452 | — | — | — |
| map.test | COMPILE | 0.160827 | 0.399357 | 0.469361 | — | — | — |
| max_element.test | COMPILE | 0.126597 | 0.308318 | 0.360295 | — | — | — |
| min_max.test | COMPILE | 0.108465 | 0.267069 | 0.305715 | — | — | — |
| multiset.test | COMPILE | 0.137429 | 0.345039 | 0.396533 | — | — | — |
| next.test | COMPILE | 0.104248 | 0.249967 | 0.292826 | — | — | — |
| no_has_xxx.test | COMPILE | 0.114905 | 0.264105 | 0.319523 | — | — | — |
| numeric_ops.test | COMPILE | 0.121563 | 0.305788 | 0.347177 | — | — | — |
| pair_view.test | COMPILE | 0.139592 | 0.341885 | 0.404994 | — | — | — |
| partition.test | COMPILE | 0.154515 | 0.377217 | 0.436805 | — | — | — |
| pop_front.test | COMPILE | 0.125505 | 0.307132 | 0.362826 | — | — | — |
| push_back.test | COMPILE | 0.105941 | 0.259226 | 0.304331 | — | — | — |
| push_front.test | COMPILE | 0.125319 | 0.313821 | 0.366256 | — | — | — |
| quote.test | COMPILE | 0.103457 | 0.250846 | 0.295230 | — | — | — |
| range_c.test | COMPILE | 0.129251 | 0.326769 | 0.388752 | — | — | — |
| remove.test | COMPILE | 0.138618 | 0.347511 | 0.391518 | — | — | — |
| remove_if.test | COMPILE | 0.143868 | 0.361491 | 0.422775 | — | — | — |
| replace.test | COMPILE | 0.151692 | 0.391622 | 0.441357 | — | — | — |
| replace_if.test | COMPILE | 0.153164 | 0.397013 | 0.453501 | — | — | — |
| reverse.test | COMPILE | 0.146005 | 0.366296 | 0.422051 | — | — | — |
| same_as.test | COMPILE | 0.110835 | 0.264301 | 0.318632 | — | — | — |
| set.test | COMPILE | 0.196923 | 0.514040 | 0.628704 | — | — | — |
| set_c.test | COMPILE | 0.142575 | 0.348594 | 0.417417 | — | — | — |
| single_view.test | COMPILE | 0.128555 | 0.325085 | 0.385648 | — | — | — |
| size.test | COMPILE | 0.121631 | 0.289781 | 0.350207 | — | — | — |
| size_t.test | RUN | 0.109429 | 0.284245 | 0.322587 | 0.001260 | 0.001441 | 0.001159 |
| sizeof.test | COMPILE | 0.099067 | 0.249590 | 0.289924 | — | — | — |
| sort.test | COMPILE | 0.162481 | 0.391327 | 0.464652 | — | — | — |
| stable_partition.test | COMPILE | 0.155878 | 0.374311 | 0.437451 | — | — | — |
| transform.test | COMPILE | 0.145500 | 0.409063 | 0.481769 | — | — | — |
| transform_view.test | COMPILE | 0.132881 | 0.334235 | 0.375855 | — | — | — |
| unique.test | COMPILE | 0.136175 | 0.344897 | 0.393296 | — | — | — |
| unpack_args.test | COMPILE | 0.128996 | 0.320507 | 0.372026 | — | — | — |
| upper_bound.test | COMPILE | 0.135471 | 0.320021 | 0.372850 | — | — | — |
| vector.test | COMPILE | 0.152236 | 0.390970 | 0.446536 | — | — | — |
| vector_c.test | COMPILE | 0.131792 | 0.318699 | 0.388799 | — | — | — |
| zip_view.test | COMPILE | 0.186840 | 0.485470 | 0.564313 | — | — | — |
| string.test | RUN | 0.317480 | 0.949112 | 0.848196 | 0.000934 | 0.000890 | 0.000822 |
| issue_69.test | RUN | 0.009188 | 0.037947 | 0.036177 | 0.000383 | 0.000372 | 0.001184 |
| issue_84.test | RUN | 0.031762 | 0.070646 | 0.069089 | 0.000381 | 0.000404 | 0.000734 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.996×, 0.990× | 1.006× |
| clang | 1.100× | 1.102×, 1.098× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000834s | 0.000771s | 0.000812s | byte equality observed |
| char.test | 10 | 0.000827s | 0.000797s | 0.000836s | byte equality observed |
| char_unsigned.test | 10 | 0.000817s | 0.000828s | 0.000824s | byte equality observed |
| for_each.test | 10 | 0.000817s | 0.000831s | 0.000818s | byte equality observed |
| int.test | 10 | 0.000797s | 0.000814s | 0.000801s | byte equality observed |
| integral_c.test | 10 | 0.000817s | 0.000788s | 0.000808s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000815s | 0.000810s | 0.000799s | byte equality observed |
| issue_69.test | 10 | 0.000368s | 0.000380s | 0.000787s | byte equality observed |
| issue_84.test | 10 | 0.000366s | 0.000378s | 0.000789s | byte equality observed |
| size_t.test | 10 | 0.000804s | 0.000783s | 0.000791s | byte equality observed |
| string.test | 10 | 0.000806s | 0.000805s | 0.000797s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
