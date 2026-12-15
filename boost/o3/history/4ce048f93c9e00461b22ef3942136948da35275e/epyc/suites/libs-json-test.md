# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.928272 | 4.710049 | 3.897406 | 0.003208 | 0.003027 | 0.002739 |
| basic_parser.test | RUN | 5.152579 | 140.894243 | 73.153705 | 0.445529 | 0.170774 | 0.378797 |
| conversion.test | RUN | 0.670456 | 1.801844 | 1.890969 | 0.002079 | 0.002073 | 0.001794 |
| doc_background.test | RUN | 0.670457 | 1.807793 | 1.859218 | 0.002178 | 0.002138 | 0.001722 |
| doc_forward_conversion.test | RUN | 0.688122 | 2.065039 | 2.108988 | 0.002012 | 0.002210 | 0.001386 |
| doc_parsing.test | RUN | 0.681647 | 1.930772 | 1.939858 | 0.002363 | 0.002126 | 0.001544 |
| doc_quick_look.test | RUN | 0.891643 | 2.350241 | 2.606975 | 0.002077 | 0.001984 | 0.001749 |
| doc_serializing.test | RUN | 0.644603 | 1.761695 | 1.763223 | 0.002136 | 0.001914 | 0.001883 |
| doc_storage_ptr.test | RUN | 0.641049 | 1.754889 | 1.785606 | 0.002117 | 0.002002 | 0.001543 |
| doc_uses_allocator.test | RUN | 0.630811 | 1.747095 | 1.819584 | 0.002214 | 0.002088 | 0.001998 |
| doc_using_numbers.test | RUN | 0.704056 | 1.769688 | 1.990259 | 0.001869 | 0.002219 | 0.001930 |
| double.test | RUN | 0.754835 | 3.058755 | 2.171725 | 1.207627 | 1.163329 | 1.201023 |
| error.test | RUN | 0.548993 | 1.723986 | 1.581361 | 0.002216 | 0.002140 | 0.002074 |
| fwd.test | RUN | 0.626061 | 1.687827 | 1.948121 | 0.001957 | 0.002010 | 0.001878 |
| json.test | RUN | 0.636400 | 2.018184 | 1.999409 | 0.002152 | 0.002056 | 0.001742 |
| kind.test | RUN | 0.508527 | 1.580248 | 1.501599 | 0.002192 | 0.002259 | 0.001845 |
| memory_resource.test | RUN | 0.694405 | 2.096532 | 1.927075 | 0.002134 | 0.002182 | 0.001920 |
| monotonic_resource.test | RUN | 0.642601 | 1.880697 | 1.922376 | 0.002715 | 0.002666 | 0.002516 |
| natvis.test | RUN | 0.641851 | 1.841491 | 1.748572 | 0.002147 | 0.002320 | 0.001849 |
| null_resource.test | RUN | 0.530523 | 1.615586 | 1.577716 | 0.002308 | 0.002066 | 0.002086 |
| object.test | RUN | 1.071922 | 5.600324 | 4.392962 | 0.006050 | 0.005119 | 0.006078 |
| parse.test | RUN | 0.720894 | 2.794222 | 2.246748 | 0.002452 | 0.002842 | 0.002685 |
| parser.test | RUN | 0.675280 | 2.395566 | 2.110984 | 0.002416 | 0.002372 | 0.002379 |
| pilfer.test | RUN | 0.353059 | 1.075087 | 1.058075 | 0.001975 | 0.002070 | 0.002178 |
| pointer.test | RUN | 0.772212 | 3.164472 | 2.720458 | 0.002399 | 0.002258 | 0.002158 |
| result_for.test | RUN | 0.645998 | 1.901595 | 1.824256 | 0.001693 | 0.002144 | 0.001992 |
| serialize.test | RUN | 0.651117 | 2.021194 | 1.784218 | 0.002220 | 0.002274 | 0.002097 |
| serializer.test | RUN | 1.006659 | 5.608533 | 4.443012 | 0.003103 | 0.002881 | 0.003055 |
| snippets.test | RUN | 1.581890 | 8.001150 | 6.792792 | 0.002367 | 0.002358 | 0.002153 |
| static_resource.test | RUN | 0.632311 | 1.839363 | 1.710226 | 0.002276 | 0.002136 | 0.002026 |
| storage_ptr.test | RUN | 0.668981 | 1.878333 | 1.809801 | 0.002155 | 0.002116 | 0.001964 |
| stream_parser.test | RUN | 0.789202 | 3.602765 | 2.648141 | 0.071406 | 0.089123 | 0.065133 |
| string.test | RUN | 1.385818 | 8.774585 | 6.764256 | 0.003217 | 0.003046 | 0.002937 |
| string_view.test | RUN | 0.409996 | 1.048704 | 1.138445 | 0.001911 | 0.002068 | 0.001960 |
| value.test | RUN | 1.339254 | 9.568696 | 6.031437 | 0.003883 | 0.003577 | 0.003816 |
| value_from.test | RUN | 1.309340 | 5.688998 | 4.912761 | 0.002413 | 0.002338 | 0.002338 |
| value_stack.test | RUN | 0.649311 | 1.686563 | 1.703480 | 0.002203 | 0.002172 | 0.002166 |
| value_to.test | RUN | 2.856652 | 18.836303 | 13.469903 | 0.003504 | 0.003045 | 0.003294 |
| value_ref.test | RUN | 0.706480 | 2.391474 | 2.303593 | 0.002148 | 0.002236 | 0.002144 |
| utf8.test | RUN | 0.531866 | 1.455055 | 1.555609 | 0.002116 | 0.002112 | 0.002002 |
| visit.test | RUN | 0.728454 | 2.594023 | 2.150138 | 0.002233 | 0.002122 | 0.002102 |
| d2s_intrinsics_test.test | RUN | 0.540395 | 1.435574 | 1.471040 | 0.002053 | 0.002140 | 0.001928 |
| d2s_table_test.test | RUN | 0.540593 | 1.645841 | 1.481671 | 0.002176 | 0.002202 | 0.002232 |
| d2s_test.test | RUN | 0.570294 | 1.976028 | 1.797203 | 0.002266 | 0.002184 | 0.002112 |
| parse_into.test | RUN | 17.898471 | 153.488478 | 82.397566 | 0.004002 | 0.003505 | 0.003124 |
| limits.test | RUN | 2.177167 | 12.799804 | 9.061547 | 0.002622 | 0.002634 | 0.002244 |
| header_only.test | RUN | 1.421492 | 9.678850 | 6.392666 | 0.001768 | 0.002246 | 0.001766 |
| no_exceptions.test | RUN | 2.084824 | 11.217443 | 8.324654 | 0.002175 | 0.002358 | 0.002012 |
| intrusive_macros.test | RUN | 1.732281 | 11.254183 | 6.677549 | 0.001996 | 0.002273 | 0.002042 |
| _gdb-printers.test | RUN | 0.308809 | 0.844679 | 0.920210 | 0.198999 | 0.302345 | 0.225895 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.895×† | 0.866×, 0.924× | 0.988× |
| clang | 1.119× | 1.128×, 1.110× | 1.041× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001462s | 0.001339s | 0.001447s | byte equality observed |
| basic_parser.test | 1 | 0.232962s | 0.154720s | 0.341382s | native test oracle; output varies |
| conversion.test | 10 | 0.000933s | 0.000871s | 0.000882s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000908s | 0.000866s | 0.000896s | byte equality observed |
| d2s_table_test.test | 10 | 0.000926s | 0.000908s | 0.000909s | byte equality observed |
| d2s_test.test | 10 | 0.000994s | 0.000942s | 0.000945s | byte equality observed |
| doc_background.test | 10 | 0.000921s | 0.000871s | 0.000889s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000953s | 0.000910s | 0.000937s | byte equality observed |
| doc_parsing.test | 10 | 0.000963s | 0.000907s | 0.000943s | byte equality observed |
| doc_quick_look.test | 10 | 0.000931s | 0.000908s | 0.000919s | byte equality observed |
| doc_serializing.test | 10 | 0.000929s | 0.000919s | 0.000880s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000921s | 0.000926s | 0.000917s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000932s | 0.000891s | 0.000898s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000931s | 0.000892s | 0.000883s | byte equality observed |
| double.test | 1 | 0.700485s | 0.665357s | 0.706600s | native test oracle; output varies |
| error.test | 10 | 0.001067s | 0.000901s | 0.001125s | byte equality observed |
| fwd.test | 10 | 0.000907s | 0.000858s | 0.000916s | byte equality observed |
| header_only.test | 10 | 0.000883s | 0.000852s | 0.000889s | byte equality observed |
| intrusive_macros.test | 10 | 0.000933s | 0.000897s | 0.000930s | byte equality observed |
| json.test | 10 | 0.000912s | 0.000873s | 0.000912s | byte equality observed |
| kind.test | 10 | 0.000923s | 0.000898s | 0.000926s | byte equality observed |
| limits.test | 10 | 0.001075s | 0.001043s | 0.001075s | byte equality observed |
| memory_resource.test | 10 | 0.000910s | 0.000897s | 0.000917s | byte equality observed |
| monotonic_resource.test | 10 | 0.001309s | 0.001187s | 0.001259s | byte equality observed |
| natvis.test | 10 | 0.000945s | 0.000938s | 0.000930s | byte equality observed |
| no_exceptions.test | 10 | 0.000943s | 0.000927s | 0.000940s | byte equality observed |
| null_resource.test | 10 | 0.000954s | 0.000929s | 0.000957s | byte equality observed |
| object.test | 7 | 0.003068s | 0.002602s | 0.003059s | native test oracle; output varies |
| parse.test | 10 | 0.001291s | 0.001284s | 0.001341s | byte equality observed |
| parse_into.test | 7 | 0.002466s | 0.002324s | 0.002290s | native test oracle; output varies |
| parser.test | 10 | 0.001041s | 0.001035s | 0.001049s | byte equality observed |
| pilfer.test | 10 | 0.000911s | 0.000902s | 0.000919s | byte equality observed |
| pointer.test | 10 | 0.001066s | 0.001074s | 0.001104s | byte equality observed |
| result_for.test | 10 | 0.000880s | 0.000898s | 0.000899s | byte equality observed |
| serialize.test | 10 | 0.000936s | 0.000962s | 0.000964s | byte equality observed |
| serializer.test | 10 | 0.001480s | 0.001491s | 0.001501s | byte equality observed |
| snippets.test | 10 | 0.001120s | 0.001106s | 0.001085s | byte equality observed |
| static_resource.test | 10 | 0.000967s | 0.000982s | 0.000976s | byte equality observed |
| storage_ptr.test | 10 | 0.000936s | 0.000963s | 0.000950s | byte equality observed |
| stream_parser.test | 1 | 0.042623s | 0.046725s | 0.039326s | native test oracle; output varies |
| string.test | 10 | 0.001564s | 0.001400s | 0.001535s | byte equality observed |
| string_view.test | 10 | 0.000899s | 0.000908s | 0.000915s | byte equality observed |
| utf8.test | 10 | 0.000909s | 0.000905s | 0.000908s | byte equality observed |
| value.test | 9 | 0.001776s | 0.001667s | 0.001941s | native test oracle; output varies |
| value_from.test | 10 | 0.001072s | 0.001083s | 0.001069s | byte equality observed |
| value_ref.test | 10 | 0.000962s | 0.000985s | 0.000954s | byte equality observed |
| value_stack.test | 10 | 0.000935s | 0.000953s | 0.000943s | byte equality observed |
| value_to.test | 10 | 0.001582s | 0.001572s | 0.001592s | byte equality observed |
| visit.test | 10 | 0.000951s | 0.000943s | 0.000972s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
