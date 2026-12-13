# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.777060 | 4.308754 | 3.599145 | 0.001944 | 0.001826 | 0.001696 |
| basic_parser.test | RUN | 4.919602 | 101.245604 | 59.138066 | 0.411140 | 0.184679 | 0.591939 |
| conversion.test | RUN | 0.494060 | 1.527191 | 1.753403 | 0.001382 | 0.001187 | 0.001066 |
| doc_background.test | RUN | 0.510109 | 1.541522 | 1.721505 | 0.001069 | 0.001039 | 0.001007 |
| doc_forward_conversion.test | RUN | 0.527803 | 1.824625 | 1.942162 | 0.001366 | 0.001291 | 0.001072 |
| doc_parsing.test | RUN | 0.561089 | 1.697527 | 1.787012 | 0.001241 | 0.001203 | 0.001075 |
| doc_quick_look.test | RUN | 0.708959 | 2.051797 | 2.398648 | 0.001150 | 0.001228 | 0.001116 |
| doc_serializing.test | RUN | 0.463777 | 1.504037 | 1.660608 | 0.001288 | 0.001188 | 0.001198 |
| doc_storage_ptr.test | RUN | 0.478205 | 1.563728 | 1.677536 | 0.001403 | 0.001057 | 0.001098 |
| doc_uses_allocator.test | RUN | 0.507113 | 1.536811 | 1.669806 | 0.001386 | 0.001146 | 0.001039 |
| doc_using_numbers.test | RUN | 0.557796 | 1.577495 | 1.808046 | 0.001201 | 0.001219 | 0.001201 |
| double.test | RUN | 0.574815 | 2.691632 | 2.225299 | 1.237295 | 1.209698 | 1.293721 |
| error.test | RUN | 0.426247 | 1.536124 | 1.322848 | 0.001135 | 0.000951 | 0.001010 |
| fwd.test | RUN | 0.452641 | 1.496702 | 1.670254 | 0.001382 | 0.001072 | 0.001106 |
| json.test | RUN | 0.492776 | 1.729104 | 1.919521 | 0.001120 | 0.001192 | 0.001165 |
| kind.test | RUN | 0.353935 | 1.368584 | 1.387874 | 0.001120 | 0.001408 | 0.001251 |
| memory_resource.test | RUN | 0.548091 | 1.836226 | 1.832846 | 0.001258 | 0.001239 | 0.001153 |
| monotonic_resource.test | RUN | 0.463704 | 1.724729 | 1.748363 | 0.001741 | 0.001719 | 0.001646 |
| natvis.test | RUN | 0.488869 | 1.598928 | 1.728383 | 0.001101 | 0.001281 | 0.001186 |
| null_resource.test | RUN | 0.414258 | 1.387052 | 1.378497 | 0.001250 | 0.001284 | 0.001175 |
| object.test | RUN | 0.890604 | 5.066440 | 4.320796 | 0.004993 | 0.004358 | 0.004997 |
| parse.test | RUN | 0.544214 | 2.514160 | 1.937811 | 0.001729 | 0.001703 | 0.001720 |
| parser.test | RUN | 0.518835 | 2.132514 | 1.857580 | 0.001228 | 0.001474 | 0.001358 |
| pilfer.test | RUN | 0.273097 | 0.960779 | 0.920023 | 0.001025 | 0.001190 | 0.001060 |
| pointer.test | RUN | 0.611988 | 2.876882 | 2.390149 | 0.001366 | 0.001585 | 0.001368 |
| result_for.test | RUN | 0.488152 | 1.715147 | 1.825601 | 0.001216 | 0.001203 | 0.001141 |
| serialize.test | RUN | 0.500261 | 1.781463 | 1.800169 | 0.001252 | 0.001358 | 0.001092 |
| serializer.test | RUN | 0.841323 | 5.124158 | 4.149107 | 0.002013 | 0.002299 | 0.002058 |
| snippets.test | RUN | 1.355699 | 7.563991 | 5.856287 | 0.001222 | 0.001572 | 0.001383 |
| static_resource.test | RUN | 0.487159 | 1.574307 | 1.705629 | 0.001253 | 0.001429 | 0.001142 |
| storage_ptr.test | RUN | 0.498838 | 1.732626 | 1.780359 | 0.001202 | 0.001493 | 0.001159 |
| stream_parser.test | RUN | 0.630031 | 3.249903 | 2.623739 | 0.070398 | 0.070521 | 0.067100 |
| string.test | RUN | 1.229233 | 8.297547 | 6.324671 | 0.002007 | 0.001811 | 0.001941 |
| string_view.test | RUN | 0.300097 | 1.027182 | 1.027080 | 0.001062 | 0.001391 | 0.001234 |
| value.test | RUN | 1.148216 | 9.051479 | 5.530028 | 0.002502 | 0.002511 | 0.003141 |
| value_from.test | RUN | 1.051910 | 5.210424 | 4.618438 | 0.001340 | 0.001361 | 0.001403 |
| value_stack.test | RUN | 0.493879 | 1.581200 | 1.680003 | 0.001162 | 0.001480 | 0.001137 |
| value_to.test | RUN | 2.497440 | 17.035577 | 11.825508 | 0.002224 | 0.002368 | 0.002120 |
| value_ref.test | RUN | 0.559853 | 2.302502 | 2.099712 | 0.001239 | 0.001448 | 0.001247 |
| utf8.test | RUN | 0.408511 | 1.501620 | 1.445243 | 0.001094 | 0.001426 | 0.001135 |
| visit.test | RUN | 0.548538 | 2.395712 | 2.028842 | 0.001136 | 0.001355 | 0.001152 |
| d2s_intrinsics_test.test | RUN | 0.399251 | 1.375644 | 1.412380 | 0.001200 | 0.001305 | 0.001142 |
| d2s_table_test.test | RUN | 0.406200 | 1.521417 | 1.466264 | 0.001083 | 0.001336 | 0.001236 |
| d2s_test.test | RUN | 0.433756 | 1.846680 | 1.679269 | 0.001207 | 0.001432 | 0.001189 |
| parse_into.test | RUN | 17.057843 | 132.776590 | 79.686565 | 0.002059 | 0.001994 | 0.002064 |
| limits.test | RUN | 1.837518 | 11.738487 | 8.135515 | 0.001508 | 0.001474 | 0.001304 |
| header_only.test | RUN | 1.239234 | 9.076215 | 5.572334 | 0.001203 | 0.001350 | 0.001088 |
| no_exceptions.test | RUN | 1.722727 | 10.104262 | 7.517635 | 0.001178 | 0.001445 | 0.001131 |
| intrusive_macros.test | RUN | 1.466790 | 9.806580 | 6.528580 | 0.001248 | 0.001367 | 0.001206 |
| _gdb-printers.test | RUN | 0.221917 | 0.661313 | 0.812117 | 0.156765 | 0.173929 | 0.163754 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.902× | 0.905×, 0.900× | 1.012× |
| clang | 1.143× | 1.142×, 1.144× | 1.009× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001329s | 0.001207s | 0.001311s | byte equality observed |
| basic_parser.test | 1 | 0.285231s | 0.188842s | 0.428182s | native test oracle; output varies |
| conversion.test | 10 | 0.000721s | 0.000725s | 0.000734s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000720s | 0.000721s | 0.000728s | byte equality observed |
| d2s_table_test.test | 10 | 0.000751s | 0.000741s | 0.000749s | byte equality observed |
| d2s_test.test | 10 | 0.000769s | 0.000772s | 0.000767s | byte equality observed |
| doc_background.test | 10 | 0.000736s | 0.000731s | 0.000714s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000753s | 0.000767s | 0.000760s | byte equality observed |
| doc_parsing.test | 10 | 0.000772s | 0.000782s | 0.000768s | byte equality observed |
| doc_quick_look.test | 10 | 0.000745s | 0.000761s | 0.000746s | byte equality observed |
| doc_serializing.test | 10 | 0.000738s | 0.000733s | 0.000717s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000742s | 0.000747s | 0.000757s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000739s | 0.000742s | 0.000732s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000744s | 0.000748s | 0.000731s | byte equality observed |
| double.test | 1 | 0.826975s | 0.811107s | 0.859846s | native test oracle; output varies |
| error.test | 10 | 0.000809s | 0.000781s | 0.000818s | byte equality observed |
| fwd.test | 10 | 0.000755s | 0.000742s | 0.000746s | byte equality observed |
| header_only.test | 10 | 0.000740s | 0.000732s | 0.000727s | byte equality observed |
| intrusive_macros.test | 10 | 0.000775s | 0.000762s | 0.000772s | byte equality observed |
| json.test | 10 | 0.000751s | 0.000726s | 0.000762s | byte equality observed |
| kind.test | 10 | 0.000783s | 0.000759s | 0.000765s | byte equality observed |
| limits.test | 10 | 0.000924s | 0.000892s | 0.000889s | byte equality observed |
| memory_resource.test | 10 | 0.000779s | 0.000761s | 0.000769s | byte equality observed |
| monotonic_resource.test | 10 | 0.001145s | 0.001123s | 0.001131s | byte equality observed |
| natvis.test | 10 | 0.000776s | 0.000775s | 0.000780s | byte equality observed |
| no_exceptions.test | 10 | 0.000761s | 0.000769s | 0.000769s | byte equality observed |
| null_resource.test | 10 | 0.000784s | 0.000783s | 0.000783s | byte equality observed |
| object.test | 6 | 0.003355s | 0.002806s | 0.003285s | native test oracle; output varies |
| parse.test | 10 | 0.001084s | 0.001078s | 0.001089s | byte equality observed |
| parse_into.test | 8 | 0.001803s | 0.001745s | 0.001742s | native test oracle; output varies |
| parser.test | 10 | 0.000868s | 0.000848s | 0.000854s | byte equality observed |
| pilfer.test | 10 | 0.000724s | 0.000745s | 0.000745s | byte equality observed |
| pointer.test | 10 | 0.000904s | 0.000883s | 0.000898s | byte equality observed |
| result_for.test | 10 | 0.000740s | 0.000740s | 0.000738s | byte equality observed |
| serialize.test | 10 | 0.000781s | 0.000783s | 0.000783s | byte equality observed |
| serializer.test | 10 | 0.001340s | 0.001347s | 0.001341s | byte equality observed |
| snippets.test | 10 | 0.000908s | 0.000884s | 0.000892s | byte equality observed |
| static_resource.test | 10 | 0.000802s | 0.000797s | 0.000806s | byte equality observed |
| storage_ptr.test | 10 | 0.000782s | 0.000782s | 0.000787s | byte equality observed |
| stream_parser.test | 1 | 0.042598s | 0.040435s | 0.042803s | native test oracle; output varies |
| string.test | 10 | 0.001321s | 0.001141s | 0.001302s | byte equality observed |
| string_view.test | 10 | 0.000746s | 0.000753s | 0.000725s | byte equality observed |
| utf8.test | 10 | 0.000739s | 0.000742s | 0.000742s | byte equality observed |
| value.test | 9 | 0.001682s | 0.001578s | 0.001950s | native test oracle; output varies |
| value_from.test | 10 | 0.000879s | 0.000882s | 0.000861s | byte equality observed |
| value_ref.test | 10 | 0.000801s | 0.000795s | 0.000779s | byte equality observed |
| value_stack.test | 10 | 0.000777s | 0.000789s | 0.000763s | byte equality observed |
| value_to.test | 10 | 0.001413s | 0.001416s | 0.001406s | byte equality observed |
| visit.test | 10 | 0.000778s | 0.000762s | 0.000761s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
