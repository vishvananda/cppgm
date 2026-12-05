# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.771106 | 4.151752 | 3.563570 | 0.001955 | 0.001926 | 0.001973 |
| basic_parser.test | RUN | 4.895197 | 99.669770 | 57.977706 | 0.406104 | 0.180881 | 0.589484 |
| conversion.test | RUN | 0.510207 | 1.542182 | 1.734461 | 0.001189 | 0.001332 | 0.001073 |
| doc_background.test | RUN | 0.516470 | 1.516150 | 1.706749 | 0.001164 | 0.001253 | 0.001091 |
| doc_forward_conversion.test | RUN | 0.532103 | 1.815204 | 1.937942 | 0.001214 | 0.001234 | 0.001124 |
| doc_parsing.test | RUN | 0.555709 | 1.683073 | 1.773798 | 0.001309 | 0.001238 | 0.001081 |
| doc_quick_look.test | RUN | 0.722390 | 2.041095 | 2.405771 | 0.001242 | 0.001305 | 0.001119 |
| doc_serializing.test | RUN | 0.477796 | 1.499365 | 1.652209 | 0.001338 | 0.001187 | 0.001148 |
| doc_storage_ptr.test | RUN | 0.496822 | 1.537375 | 1.675676 | 0.001206 | 0.001206 | 0.001185 |
| doc_uses_allocator.test | RUN | 0.512641 | 1.522270 | 1.645651 | 0.001197 | 0.001253 | 0.001128 |
| doc_using_numbers.test | RUN | 0.550188 | 1.549138 | 1.826303 | 0.001214 | 0.001226 | 0.001221 |
| double.test | RUN | 0.597534 | 2.685148 | 2.165118 | 1.229686 | 1.209731 | 1.316179 |
| error.test | RUN | 0.432270 | 1.529168 | 1.402143 | 0.001105 | 0.001257 | 0.001156 |
| fwd.test | RUN | 0.458879 | 1.529145 | 1.592958 | 0.001105 | 0.001308 | 0.001135 |
| json.test | RUN | 0.509556 | 1.653551 | 1.879869 | 0.001095 | 0.001377 | 0.001122 |
| kind.test | RUN | 0.374232 | 1.366877 | 1.335942 | 0.001140 | 0.001411 | 0.001221 |
| memory_resource.test | RUN | 0.539400 | 1.818719 | 1.829172 | 0.001227 | 0.001381 | 0.001134 |
| monotonic_resource.test | RUN | 0.471286 | 1.669888 | 1.695110 | 0.001687 | 0.001778 | 0.001665 |
| natvis.test | RUN | 0.493263 | 1.660529 | 1.709951 | 0.001216 | 0.001275 | 0.001072 |
| null_resource.test | RUN | 0.405917 | 1.376495 | 1.389982 | 0.001238 | 0.001486 | 0.001170 |
| object.test | RUN | 0.893548 | 5.005401 | 4.100729 | 0.005272 | 0.004372 | 0.004567 |
| parse.test | RUN | 0.550544 | 2.523504 | 2.023925 | 0.001679 | 0.001794 | 0.001707 |
| parser.test | RUN | 0.526465 | 2.115155 | 1.879819 | 0.001356 | 0.001483 | 0.001260 |
| pilfer.test | RUN | 0.283433 | 0.948083 | 0.921799 | 0.001275 | 0.001296 | 0.001117 |
| pointer.test | RUN | 0.614416 | 2.885770 | 2.408940 | 0.001496 | 0.001476 | 0.001398 |
| result_for.test | RUN | 0.497195 | 1.694041 | 1.762510 | 0.001246 | 0.001320 | 0.001080 |
| serialize.test | RUN | 0.507946 | 1.769112 | 1.775150 | 0.001353 | 0.001340 | 0.001167 |
| serializer.test | RUN | 0.856503 | 5.164250 | 4.101248 | 0.002429 | 0.002158 | 0.002137 |
| snippets.test | RUN | 1.361337 | 7.134728 | 6.052695 | 0.001618 | 0.001666 | 0.001441 |
| static_resource.test | RUN | 0.491079 | 1.618587 | 1.607532 | 0.001223 | 0.001509 | 0.001157 |
| storage_ptr.test | RUN | 0.513695 | 1.688753 | 1.806467 | 0.001529 | 0.001388 | 0.001154 |
| stream_parser.test | RUN | 0.641381 | 3.495259 | 2.587234 | 0.070604 | 0.073850 | 0.066037 |
| string.test | RUN | 1.256066 | 8.136009 | 6.172625 | 0.002358 | 0.001908 | 0.002080 |
| string_view.test | RUN | 0.301630 | 1.022529 | 1.048067 | 0.001138 | 0.001238 | 0.001148 |
| value.test | RUN | 1.144380 | 8.273299 | 5.484713 | 0.002734 | 0.002655 | 0.003019 |
| value_from.test | RUN | 1.068955 | 5.231586 | 4.574653 | 0.001345 | 0.001494 | 0.001496 |
| value_stack.test | RUN | 0.500680 | 1.533122 | 1.626979 | 0.001266 | 0.001477 | 0.001156 |
| value_to.test | RUN | 2.525721 | 16.896774 | 11.785851 | 0.002352 | 0.002674 | 0.002221 |
| value_ref.test | RUN | 0.561662 | 2.256716 | 2.073347 | 0.001281 | 0.001274 | 0.001256 |
| utf8.test | RUN | 0.410604 | 1.441246 | 1.439062 | 0.001164 | 0.001341 | 0.001222 |
| visit.test | RUN | 0.559086 | 2.324553 | 2.010188 | 0.001238 | 0.001468 | 0.001145 |
| d2s_intrinsics_test.test | RUN | 0.411450 | 1.361822 | 1.413844 | 0.001149 | 0.001204 | 0.001292 |
| d2s_table_test.test | RUN | 0.411445 | 1.505245 | 1.461366 | 0.001188 | 0.001359 | 0.001319 |
| d2s_test.test | RUN | 0.444348 | 1.830122 | 1.663901 | 0.001246 | 0.001464 | 0.001256 |
| parse_into.test | RUN | 17.180149 | 131.009367 | 76.841299 | 0.002385 | 0.001965 | 0.001837 |
| limits.test | RUN | 1.843745 | 11.712973 | 7.855069 | 0.001560 | 0.001596 | 0.001424 |
| header_only.test | RUN | 1.248851 | 8.808003 | 5.858555 | 0.001132 | 0.001247 | 0.001204 |
| no_exceptions.test | RUN | 1.751743 | 10.088869 | 7.556092 | 0.001249 | 0.001259 | 0.001166 |
| intrusive_macros.test | RUN | 1.479787 | 9.657516 | 6.386529 | 0.001132 | 0.001375 | 0.001260 |
| _gdb-printers.test | RUN | 0.223031 | 0.651626 | 0.789714 | 0.158798 | 0.172903 | 0.164356 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.904× | 0.905×, 0.903× | 0.993× |
| clang | 1.133× | 1.133×, 1.133× | 1.009× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001373s | 0.001216s | 0.001358s | byte equality observed |
| basic_parser.test | 1 | 0.285209s | 0.187765s | 0.427435s | native test oracle; output varies |
| conversion.test | 10 | 0.000756s | 0.000753s | 0.000758s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000744s | 0.000743s | 0.000733s | byte equality observed |
| d2s_table_test.test | 10 | 0.000771s | 0.000764s | 0.000770s | byte equality observed |
| d2s_test.test | 10 | 0.000800s | 0.000804s | 0.000787s | byte equality observed |
| doc_background.test | 10 | 0.000771s | 0.000751s | 0.000753s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000789s | 0.000783s | 0.000761s | byte equality observed |
| doc_parsing.test | 10 | 0.000794s | 0.000805s | 0.000777s | byte equality observed |
| doc_quick_look.test | 10 | 0.000770s | 0.000784s | 0.000763s | byte equality observed |
| doc_serializing.test | 10 | 0.000762s | 0.000743s | 0.000746s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000767s | 0.000778s | 0.000773s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000777s | 0.000762s | 0.000756s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000768s | 0.000763s | 0.000754s | byte equality observed |
| double.test | 1 | 0.822487s | 0.806388s | 0.855139s | native test oracle; output varies |
| error.test | 10 | 0.000792s | 0.000797s | 0.000789s | byte equality observed |
| fwd.test | 10 | 0.000765s | 0.000765s | 0.000753s | byte equality observed |
| header_only.test | 10 | 0.000746s | 0.000754s | 0.000740s | byte equality observed |
| intrusive_macros.test | 10 | 0.000784s | 0.000790s | 0.000768s | byte equality observed |
| json.test | 10 | 0.000773s | 0.000783s | 0.000771s | byte equality observed |
| kind.test | 10 | 0.000791s | 0.000799s | 0.000781s | byte equality observed |
| limits.test | 10 | 0.000936s | 0.000918s | 0.000922s | byte equality observed |
| memory_resource.test | 10 | 0.000786s | 0.000792s | 0.000783s | byte equality observed |
| monotonic_resource.test | 10 | 0.001158s | 0.001166s | 0.001135s | byte equality observed |
| natvis.test | 10 | 0.000793s | 0.000794s | 0.000801s | byte equality observed |
| no_exceptions.test | 10 | 0.000782s | 0.000791s | 0.000779s | byte equality observed |
| null_resource.test | 10 | 0.000798s | 0.000817s | 0.000790s | byte equality observed |
| object.test | 6 | 0.003351s | 0.002809s | 0.003289s | native test oracle; output varies |
| parse.test | 10 | 0.001091s | 0.001090s | 0.001089s | byte equality observed |
| parse_into.test | 9 | 0.001846s | 0.001800s | 0.001698s | native test oracle; output varies |
| parser.test | 10 | 0.000888s | 0.000873s | 0.000884s | byte equality observed |
| pilfer.test | 10 | 0.000747s | 0.000752s | 0.000742s | byte equality observed |
| pointer.test | 10 | 0.000912s | 0.000915s | 0.000924s | byte equality observed |
| result_for.test | 10 | 0.000748s | 0.000770s | 0.000767s | byte equality observed |
| serialize.test | 10 | 0.000789s | 0.000800s | 0.000813s | byte equality observed |
| serializer.test | 10 | 0.001361s | 0.001378s | 0.001356s | byte equality observed |
| snippets.test | 10 | 0.000922s | 0.000913s | 0.000913s | byte equality observed |
| static_resource.test | 10 | 0.000820s | 0.000827s | 0.000812s | byte equality observed |
| storage_ptr.test | 10 | 0.000805s | 0.000803s | 0.000800s | byte equality observed |
| stream_parser.test | 1 | 0.042704s | 0.039909s | 0.042924s | native test oracle; output varies |
| string.test | 10 | 0.001335s | 0.001160s | 0.001334s | byte equality observed |
| string_view.test | 10 | 0.000760s | 0.000756s | 0.000751s | byte equality observed |
| utf8.test | 10 | 0.000761s | 0.000784s | 0.000771s | byte equality observed |
| value.test | 10 | 0.001706s | 0.001594s | 0.001981s | native test oracle; output varies |
| value_from.test | 10 | 0.000903s | 0.000910s | 0.000894s | byte equality observed |
| value_ref.test | 10 | 0.000812s | 0.000818s | 0.000805s | byte equality observed |
| value_stack.test | 10 | 0.000809s | 0.000791s | 0.000793s | byte equality observed |
| value_to.test | 10 | 0.001435s | 0.001443s | 0.001435s | native test oracle; output varies |
| visit.test | 10 | 0.000799s | 0.000776s | 0.000783s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
