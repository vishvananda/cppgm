# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.791339 | 5.896875 | 5.540409 | 0.002866 | 0.004138 | 0.005728 |
| basic_parser.test | RUN | 5.167406 | 231.428664 | 142.394087 | 0.411213 | 0.183008 | 0.424914 |
| conversion.test | RUN | 0.545425 | 2.195602 | 2.857205 | 0.001400 | 0.003382 | 0.004109 |
| doc_background.test | RUN | 0.551384 | 2.147380 | 2.994284 | 0.001218 | 0.002548 | 0.003924 |
| doc_forward_conversion.test | RUN | 0.589287 | 2.546018 | 3.327815 | 0.001366 | 0.003286 | 0.004202 |
| doc_parsing.test | RUN | 0.574517 | 2.455774 | 2.860352 | 0.001524 | 0.003830 | 0.003154 |
| doc_quick_look.test | RUN | 0.762848 | 2.971978 | 4.355772 | 0.001327 | 0.003411 | 0.004546 |
| doc_serializing.test | RUN | 0.521256 | 2.184202 | 2.903384 | 0.001389 | 0.002353 | 0.004843 |
| doc_storage_ptr.test | RUN | 0.519007 | 2.349254 | 3.148022 | 0.001460 | 0.003135 | 0.005492 |
| doc_uses_allocator.test | RUN | 0.540215 | 2.237388 | 3.026060 | 0.001509 | 0.002816 | 0.004832 |
| doc_using_numbers.test | RUN | 0.568761 | 2.341248 | 3.084393 | 0.001600 | 0.003265 | 0.003765 |
| double.test | RUN | 0.651432 | 3.737751 | 3.495750 | 1.238130 | 1.165356 | 1.200409 |
| error.test | RUN | 0.471160 | 2.095673 | 2.326980 | 0.001276 | 0.003283 | 0.004286 |
| fwd.test | RUN | 0.488403 | 2.140374 | 2.912996 | 0.001173 | 0.003016 | 0.005914 |
| json.test | RUN | 0.538678 | 2.590945 | 3.403206 | 0.001215 | 0.003102 | 0.005727 |
| kind.test | RUN | 0.400244 | 2.011499 | 2.295979 | 0.001281 | 0.003352 | 0.004596 |
| memory_resource.test | RUN | 0.561515 | 2.761378 | 3.089776 | 0.001158 | 0.003403 | 0.003654 |
| monotonic_resource.test | RUN | 0.498042 | 2.573457 | 3.170592 | 0.002156 | 0.003669 | 0.005148 |
| natvis.test | RUN | 0.532754 | 2.450823 | 3.151319 | 0.001500 | 0.002968 | 0.005462 |
| null_resource.test | RUN | 0.432708 | 1.862343 | 2.535716 | 0.001248 | 0.002756 | 0.004676 |
| object.test | RUN | 0.955749 | 7.238270 | 6.918218 | 0.005397 | 0.007216 | 0.009050 |
| parse.test | RUN | 0.573825 | 3.402497 | 3.124916 | 0.001807 | 0.004130 | 0.003457 |
| parser.test | RUN | 0.551920 | 3.003864 | 2.990591 | 0.001450 | 0.004130 | 0.003618 |
| pilfer.test | RUN | 0.292460 | 1.501654 | 1.545586 | 0.001334 | 0.004382 | 0.003822 |
| pointer.test | RUN | 0.657264 | 4.302418 | 4.005326 | 0.001626 | 0.002662 | 0.008105 |
| result_for.test | RUN | 0.544318 | 2.535300 | 3.304917 | 0.001190 | 0.012276 | 0.005020 |
| serialize.test | RUN | 0.534107 | 3.708366 | 4.289462 | 0.001384 | 0.003544 | 0.004588 |
| serializer.test | RUN | 0.888477 | 7.251451 | 7.431155 | 0.002341 | 0.003480 | 0.004138 |
| snippets.test | RUN | 1.413850 | 10.838112 | 10.776564 | 0.001598 | 0.003324 | 0.003121 |
| static_resource.test | RUN | 0.516780 | 2.235973 | 2.786825 | 0.001542 | 0.004182 | 0.003562 |
| storage_ptr.test | RUN | 0.540271 | 2.391286 | 2.765186 | 0.001388 | 0.003636 | 0.005418 |
| stream_parser.test | RUN | 0.664237 | 4.849925 | 4.058407 | 0.074616 | 0.068385 | 0.064753 |
| string.test | RUN | 1.312825 | 11.836233 | 10.069487 | 0.002235 | 0.004291 | 0.005645 |
| string_view.test | RUN | 0.316242 | 1.461206 | 1.499772 | 0.001331 | 0.003411 | 0.004178 |
| value.test | RUN | 1.195754 | 14.120704 | 9.155363 | 0.002728 | 0.005740 | 0.005209 |
| value_from.test | RUN | 1.090059 | 7.656584 | 8.048864 | 0.011314 | 0.003663 | 0.003739 |
| value_stack.test | RUN | 0.508795 | 2.288272 | 2.502827 | 0.012240 | 0.003822 | 0.003446 |
| value_to.test | RUN | 4.117815 | 25.226509 | 21.169494 | 0.002736 | 0.005565 | 0.006055 |
| value_ref.test | RUN | 1.355646 | 3.279210 | 3.104880 | 0.001279 | 0.002787 | 0.003256 |
| utf8.test | RUN | 0.442345 | 2.116288 | 2.032853 | 0.001345 | 0.002907 | 0.003070 |
| visit.test | RUN | 0.578127 | 3.444148 | 2.901162 | 0.001289 | 0.004392 | 0.004012 |
| d2s_intrinsics_test.test | RUN | 0.423426 | 1.997193 | 2.105184 | 0.001336 | 0.002752 | 0.002808 |
| d2s_table_test.test | RUN | 0.444360 | 2.202144 | 2.117107 | 0.001440 | 0.003363 | 0.003868 |
| d2s_test.test | RUN | 0.466473 | 2.835573 | 2.361677 | 0.001448 | 0.003376 | 0.003840 |
| parse_into.test | RUN | 18.007966 | 212.188877 | 158.956500 | 0.002610 | 0.005928 | 0.006172 |
| limits.test | RUN | 1.912250 | 17.333144 | 13.082289 | 0.001774 | 0.005064 | 0.003658 |
| header_only.test | RUN | 1.336252 | 13.715098 | 9.332784 | 0.001400 | 0.004116 | 0.003144 |
| no_exceptions.test | RUN | 1.866784 | 15.328529 | 11.679961 | 0.001646 | 0.002866 | 0.003768 |
| intrusive_macros.test | RUN | 1.641240 | 14.474722 | 9.739357 | 0.001442 | 0.003268 | 0.004202 |
| _gdb-printers.test | RUN | 0.256480 | 1.133661 | 1.257597 | 0.152846 | 0.415833 | 0.313813 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.907× | 0.915×, 0.899× | 0.991× |
| clang | 1.147× | 1.150×, 1.145× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 9 | 0.001498s | 0.001376s | 0.001428s | native test oracle; output varies |
| basic_parser.test | 1 | 0.287402s | 0.189227s | 0.432804s | native test oracle; output varies |
| conversion.test | 10 | 0.000814s | 0.000819s | 0.000772s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000802s | 0.000837s | 0.000783s | byte equality observed |
| d2s_table_test.test | 10 | 0.000832s | 0.000853s | 0.000793s | byte equality observed |
| d2s_test.test | 10 | 0.000870s | 0.000875s | 0.000862s | byte equality observed |
| doc_background.test | 10 | 0.000833s | 0.000824s | 0.000770s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000846s | 0.000918s | 0.000793s | byte equality observed |
| doc_parsing.test | 10 | 0.000862s | 0.000920s | 0.000794s | byte equality observed |
| doc_quick_look.test | 10 | 0.000846s | 0.000892s | 0.000756s | byte equality observed |
| doc_serializing.test | 10 | 0.000832s | 0.000836s | 0.000738s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000841s | 0.000871s | 0.000756s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000833s | 0.000830s | 0.000746s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000823s | 0.000836s | 0.000744s | byte equality observed |
| double.test | 1 | 0.833986s | 0.825342s | 0.865335s | native test oracle; output varies |
| error.test | 5 | 0.001181s | 0.001461s | 0.001159s | byte equality observed |
| fwd.test | 9 | 0.000889s | 0.001009s | 0.000835s | byte equality observed |
| header_only.test | 10 | 0.000810s | 0.000883s | 0.000770s | byte equality observed |
| intrusive_macros.test | 10 | 0.000848s | 0.000914s | 0.000800s | byte equality observed |
| json.test | 10 | 0.000819s | 0.000915s | 0.000787s | byte equality observed |
| kind.test | 10 | 0.000857s | 0.000914s | 0.000820s | byte equality observed |
| limits.test | 10 | 0.001020s | 0.001107s | 0.000946s | byte equality observed |
| memory_resource.test | 10 | 0.000823s | 0.000912s | 0.000811s | byte equality observed |
| monotonic_resource.test | 10 | 0.001249s | 0.001273s | 0.001221s | byte equality observed |
| natvis.test | 10 | 0.000859s | 0.000898s | 0.000840s | byte equality observed |
| no_exceptions.test | 10 | 0.000824s | 0.000899s | 0.000807s | byte equality observed |
| null_resource.test | 10 | 0.000864s | 0.000900s | 0.000819s | byte equality observed |
| object.test | 5 | 0.003497s | 0.003042s | 0.003447s | native test oracle; output varies |
| parse.test | 10 | 0.001266s | 0.001406s | 0.001135s | byte equality observed |
| parse_into.test | 4 | 0.002800s | 0.003334s | 0.002024s | native test oracle; output varies |
| parser.test | 10 | 0.000956s | 0.000984s | 0.000886s | byte equality observed |
| pilfer.test | 10 | 0.000798s | 0.000848s | 0.000821s | byte equality observed |
| pointer.test | 10 | 0.000989s | 0.001026s | 0.000972s | byte equality observed |
| result_for.test | 10 | 0.000824s | 0.000852s | 0.000794s | byte equality observed |
| serialize.test | 10 | 0.000861s | 0.000880s | 0.000841s | byte equality observed |
| serializer.test | 7 | 0.001495s | 0.001552s | 0.001461s | native test oracle; output varies |
| snippets.test | 10 | 0.001035s | 0.001080s | 0.000999s | byte equality observed |
| static_resource.test | 10 | 0.000913s | 0.000970s | 0.000870s | byte equality observed |
| storage_ptr.test | 10 | 0.000862s | 0.000966s | 0.000812s | byte equality observed |
| stream_parser.test | 1 | 0.043308s | 0.041187s | 0.043213s | native test oracle; output varies |
| string.test | 5 | 0.001912s | 0.001748s | 0.001574s | native test oracle; output varies |
| string_view.test | 10 | 0.000858s | 0.000912s | 0.000834s | byte equality observed |
| utf8.test | 10 | 0.000844s | 0.000881s | 0.000806s | byte equality observed |
| value.test | 7 | 0.001894s | 0.001791s | 0.002072s | native test oracle; output varies |
| value_from.test | 9 | 0.001025s | 0.001048s | 0.000997s | byte equality observed |
| value_ref.test | 10 | 0.000888s | 0.000915s | 0.000858s | byte equality observed |
| value_stack.test | 10 | 0.000862s | 0.000902s | 0.000818s | byte equality observed |
| value_to.test | 8 | 0.001591s | 0.001633s | 0.001528s | native test oracle; output varies |
| visit.test | 10 | 0.000841s | 0.000885s | 0.000810s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
