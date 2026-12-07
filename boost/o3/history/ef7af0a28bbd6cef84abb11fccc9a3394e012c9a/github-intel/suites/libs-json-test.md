# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.794627 | 4.405333 | 3.732937 | 0.001979 | 0.002299 | 0.002136 |
| basic_parser.test | RUN | 4.965845 | 106.238523 | 65.104760 | 0.402881 | 0.182770 | 0.544992 |
| conversion.test | RUN | 0.531249 | 1.604064 | 1.835778 | 0.001316 | 0.001301 | 0.001325 |
| doc_background.test | RUN | 0.533526 | 1.615613 | 1.832800 | 0.001211 | 0.001454 | 0.001264 |
| doc_forward_conversion.test | RUN | 0.559329 | 1.899146 | 2.099144 | 0.001535 | 0.001445 | 0.001418 |
| doc_parsing.test | RUN | 0.591439 | 1.771703 | 1.903846 | 0.001551 | 0.001436 | 0.001243 |
| doc_quick_look.test | RUN | 0.753126 | 2.127411 | 2.517094 | 0.001248 | 0.001536 | 0.001340 |
| doc_serializing.test | RUN | 0.498283 | 1.547024 | 1.686648 | 0.001390 | 0.001286 | 0.001164 |
| doc_storage_ptr.test | RUN | 0.509994 | 1.623197 | 1.756056 | 0.001402 | 0.001326 | 0.001419 |
| doc_uses_allocator.test | RUN | 0.527232 | 1.538886 | 1.728237 | 0.001436 | 0.001563 | 0.001274 |
| doc_using_numbers.test | RUN | 0.565437 | 1.623700 | 1.882281 | 0.001273 | 0.001610 | 0.001318 |
| double.test | RUN | 0.627003 | 2.785860 | 2.353791 | 1.226853 | 1.221898 | 1.291051 |
| error.test | RUN | 0.436815 | 1.549875 | 1.332685 | 0.001405 | 0.001387 | 0.001358 |
| fwd.test | RUN | 0.486126 | 1.549960 | 1.763448 | 0.001522 | 0.001502 | 0.001429 |
| json.test | RUN | 0.510099 | 1.726707 | 1.988754 | 0.001350 | 0.001395 | 0.001431 |
| kind.test | RUN | 0.374943 | 1.421017 | 1.430388 | 0.001399 | 0.001548 | 0.001356 |
| memory_resource.test | RUN | 0.546961 | 1.838596 | 1.912677 | 0.001369 | 0.001501 | 0.001324 |
| monotonic_resource.test | RUN | 0.494242 | 1.791475 | 1.768474 | 0.002076 | 0.001948 | 0.002010 |
| natvis.test | RUN | 0.535725 | 1.706759 | 1.799640 | 0.001516 | 0.001622 | 0.001326 |
| null_resource.test | RUN | 0.424193 | 1.387385 | 1.406165 | 0.001514 | 0.001397 | 0.001429 |
| object.test | RUN | 0.931026 | 5.188446 | 4.264095 | 0.005317 | 0.004172 | 0.005311 |
| parse.test | RUN | 0.579916 | 2.574458 | 2.134835 | 0.002038 | 0.001852 | 0.001860 |
| parser.test | RUN | 0.551345 | 2.180967 | 1.974565 | 0.001780 | 0.001573 | 0.001590 |
| pilfer.test | RUN | 0.295843 | 0.980175 | 0.970490 | 0.001546 | 0.001431 | 0.001338 |
| pointer.test | RUN | 0.653714 | 2.985776 | 2.515926 | 0.001689 | 0.001752 | 0.001554 |
| result_for.test | RUN | 0.525607 | 1.755392 | 1.865917 | 0.001370 | 0.001450 | 0.001244 |
| serialize.test | RUN | 0.541024 | 1.842429 | 1.810335 | 0.001565 | 0.001540 | 0.001481 |
| serializer.test | RUN | 0.889665 | 5.295035 | 4.331085 | 0.002299 | 0.002346 | 0.002437 |
| snippets.test | RUN | 1.427568 | 7.697428 | 6.255217 | 0.001696 | 0.001886 | 0.001896 |
| static_resource.test | RUN | 0.510786 | 1.609066 | 1.780686 | 0.001505 | 0.001442 | 0.001456 |
| storage_ptr.test | RUN | 0.538868 | 1.753019 | 1.866258 | 0.001462 | 0.001472 | 0.001363 |
| stream_parser.test | RUN | 0.665526 | 3.310966 | 2.759287 | 0.073910 | 0.070775 | 0.063346 |
| string.test | RUN | 1.305191 | 8.346747 | 6.795816 | 0.002354 | 0.002097 | 0.002104 |
| string_view.test | RUN | 0.315416 | 1.113957 | 1.030370 | 0.001259 | 0.001329 | 0.001486 |
| value.test | RUN | 1.191693 | 8.421364 | 5.654409 | 0.002894 | 0.002584 | 0.003337 |
| value_from.test | RUN | 1.088894 | 5.579833 | 4.860028 | 0.001776 | 0.001673 | 0.001744 |
| value_stack.test | RUN | 0.510964 | 1.576969 | 1.737233 | 0.001556 | 0.001558 | 0.001588 |
| value_to.test | RUN | 2.617703 | 16.502249 | 12.718911 | 0.002521 | 0.002284 | 0.002622 |
| value_ref.test | RUN | 0.576972 | 2.277899 | 2.211096 | 0.001377 | 0.001420 | 0.001431 |
| utf8.test | RUN | 0.437164 | 1.480473 | 1.377835 | 0.001300 | 0.001777 | 0.001354 |
| visit.test | RUN | 0.581631 | 2.535245 | 2.036628 | 0.001369 | 0.001376 | 0.001538 |
| d2s_intrinsics_test.test | RUN | 0.425260 | 1.327174 | 1.412776 | 0.001495 | 0.001260 | 0.001305 |
| d2s_table_test.test | RUN | 0.433946 | 1.491222 | 1.437115 | 0.001271 | 0.001298 | 0.001340 |
| d2s_test.test | RUN | 0.461182 | 1.953320 | 1.700950 | 0.001467 | 0.001439 | 0.001644 |
| parse_into.test | RUN | 17.685609 | 137.415160 | 84.377466 | 0.002801 | 0.002515 | 0.002578 |
| limits.test | RUN | 1.890420 | 12.215566 | 8.200366 | 0.001647 | 0.001829 | 0.001597 |
| header_only.test | RUN | 1.302010 | 9.025378 | 6.097433 | 0.001355 | 0.001369 | 0.001278 |
| no_exceptions.test | RUN | 1.777657 | 10.057603 | 7.416218 | 0.001602 | 0.001450 | 0.001348 |
| intrusive_macros.test | RUN | 1.530902 | 10.015767 | 6.895818 | 0.001631 | 0.001293 | 0.001493 |
| _gdb-printers.test | RUN | 0.235275 | 0.661455 | 0.838979 | 0.152173 | 0.205897 | 0.169413 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.898× | 0.898×, 0.898× | 1.005× |
| clang | 1.151× | 1.164×, 1.137× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001355s | 0.001223s | 0.001330s | byte equality observed |
| basic_parser.test | 1 | 0.288010s | 0.191092s | 0.431957s | native test oracle; output varies |
| conversion.test | 10 | 0.000741s | 0.000739s | 0.000752s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000737s | 0.000728s | 0.000743s | byte equality observed |
| d2s_table_test.test | 10 | 0.000757s | 0.000761s | 0.000765s | byte equality observed |
| d2s_test.test | 10 | 0.000792s | 0.000793s | 0.000804s | byte equality observed |
| doc_background.test | 10 | 0.000765s | 0.000747s | 0.000761s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000782s | 0.000777s | 0.000773s | byte equality observed |
| doc_parsing.test | 10 | 0.000796s | 0.000795s | 0.000800s | byte equality observed |
| doc_quick_look.test | 10 | 0.000775s | 0.000777s | 0.000761s | byte equality observed |
| doc_serializing.test | 10 | 0.000759s | 0.000755s | 0.000741s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000762s | 0.000760s | 0.000750s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000777s | 0.000765s | 0.000740s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000766s | 0.000766s | 0.000758s | byte equality observed |
| double.test | 1 | 0.826797s | 0.806034s | 0.866780s | native test oracle; output varies |
| error.test | 10 | 0.000883s | 0.000850s | 0.000884s | byte equality observed |
| fwd.test | 10 | 0.000770s | 0.000778s | 0.000789s | byte equality observed |
| header_only.test | 10 | 0.000769s | 0.000751s | 0.000761s | byte equality observed |
| intrusive_macros.test | 10 | 0.000802s | 0.000800s | 0.000790s | byte equality observed |
| json.test | 10 | 0.000779s | 0.000781s | 0.000777s | byte equality observed |
| kind.test | 10 | 0.000801s | 0.000799s | 0.000790s | byte equality observed |
| limits.test | 10 | 0.000946s | 0.000940s | 0.000948s | byte equality observed |
| memory_resource.test | 10 | 0.000791s | 0.000800s | 0.000790s | byte equality observed |
| monotonic_resource.test | 10 | 0.001171s | 0.001181s | 0.001162s | byte equality observed |
| natvis.test | 10 | 0.000802s | 0.000810s | 0.000805s | byte equality observed |
| no_exceptions.test | 10 | 0.000786s | 0.000800s | 0.000788s | byte equality observed |
| null_resource.test | 10 | 0.000813s | 0.000823s | 0.000795s | byte equality observed |
| object.test | 6 | 0.003396s | 0.002839s | 0.003332s | native test oracle; output varies |
| parse.test | 10 | 0.001125s | 0.001118s | 0.001108s | byte equality observed |
| parse_into.test | 8 | 0.001903s | 0.001786s | 0.001773s | native test oracle; output varies |
| parser.test | 10 | 0.000892s | 0.000877s | 0.000861s | byte equality observed |
| pilfer.test | 10 | 0.000780s | 0.000766s | 0.000772s | byte equality observed |
| pointer.test | 10 | 0.000932s | 0.000920s | 0.000923s | byte equality observed |
| result_for.test | 10 | 0.000774s | 0.000781s | 0.000765s | byte equality observed |
| serialize.test | 10 | 0.000809s | 0.000812s | 0.000801s | byte equality observed |
| serializer.test | 10 | 0.001384s | 0.001387s | 0.001365s | byte equality observed |
| snippets.test | 10 | 0.000944s | 0.000926s | 0.000932s | byte equality observed |
| static_resource.test | 10 | 0.000839s | 0.000816s | 0.000820s | byte equality observed |
| storage_ptr.test | 10 | 0.000820s | 0.000814s | 0.000797s | byte equality observed |
| stream_parser.test | 1 | 0.043134s | 0.040287s | 0.043378s | native test oracle; output varies |
| string.test | 10 | 0.001389s | 0.001198s | 0.001360s | byte equality observed |
| string_view.test | 10 | 0.000776s | 0.000769s | 0.000755s | byte equality observed |
| utf8.test | 10 | 0.000779s | 0.000780s | 0.000772s | byte equality observed |
| value.test | 10 | 0.001720s | 0.001630s | 0.001999s | native test oracle; output varies |
| value_from.test | 10 | 0.000917s | 0.000908s | 0.000899s | byte equality observed |
| value_ref.test | 10 | 0.000828s | 0.000826s | 0.000808s | byte equality observed |
| value_stack.test | 10 | 0.000801s | 0.000803s | 0.000792s | byte equality observed |
| value_to.test | 10 | 0.001466s | 0.001460s | 0.001441s | byte equality observed |
| visit.test | 10 | 0.000807s | 0.000800s | 0.000786s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
