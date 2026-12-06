# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.776018 | 4.463266 | 3.732343 | 0.002278 | 0.002207 | 0.002365 |
| basic_parser.test | RUN | 4.990985 | 115.219233 | 67.165349 | 0.409472 | 0.180241 | 0.420725 |
| conversion.test | RUN | 0.520973 | 1.572603 | 1.853507 | 0.001301 | 0.001314 | 0.001148 |
| doc_background.test | RUN | 0.532673 | 1.562506 | 1.844832 | 0.001277 | 0.001583 | 0.001153 |
| doc_forward_conversion.test | RUN | 0.578571 | 1.862094 | 2.056715 | 0.001403 | 0.001356 | 0.001413 |
| doc_parsing.test | RUN | 0.554012 | 1.726062 | 1.863674 | 0.001385 | 0.001600 | 0.001229 |
| doc_quick_look.test | RUN | 0.732019 | 2.095972 | 2.531132 | 0.001384 | 0.001542 | 0.001410 |
| doc_serializing.test | RUN | 0.511085 | 1.545124 | 1.694958 | 0.001317 | 0.001210 | 0.001428 |
| doc_storage_ptr.test | RUN | 0.504440 | 1.570490 | 1.766953 | 0.001178 | 0.001307 | 0.001251 |
| doc_uses_allocator.test | RUN | 0.524148 | 1.545338 | 1.756787 | 0.001308 | 0.001334 | 0.001352 |
| doc_using_numbers.test | RUN | 0.572203 | 1.602161 | 1.928060 | 0.001349 | 0.001488 | 0.001545 |
| double.test | RUN | 0.602340 | 2.764152 | 2.188877 | 1.239279 | 1.206271 | 1.272507 |
| error.test | RUN | 0.425651 | 1.554326 | 1.453128 | 0.001280 | 0.001416 | 0.001494 |
| fwd.test | RUN | 0.469816 | 1.534348 | 1.684894 | 0.001517 | 0.001362 | 0.001368 |
| json.test | RUN | 0.506115 | 1.743180 | 2.042525 | 0.001258 | 0.001571 | 0.001524 |
| kind.test | RUN | 0.371431 | 1.445410 | 1.396724 | 0.001390 | 0.001583 | 0.001474 |
| memory_resource.test | RUN | 0.541384 | 1.842192 | 1.900357 | 0.001175 | 0.001482 | 0.001428 |
| monotonic_resource.test | RUN | 0.504057 | 1.763821 | 1.821945 | 0.001933 | 0.002058 | 0.002082 |
| natvis.test | RUN | 0.505199 | 1.691651 | 1.761671 | 0.001315 | 0.001597 | 0.001323 |
| null_resource.test | RUN | 0.417037 | 1.456687 | 1.426481 | 0.001443 | 0.001641 | 0.001401 |
| object.test | RUN | 0.915012 | 5.122693 | 4.683524 | 0.005336 | 0.004592 | 0.005142 |
| parse.test | RUN | 0.557355 | 2.588377 | 2.025200 | 0.001737 | 0.002112 | 0.002117 |
| parser.test | RUN | 0.531016 | 2.235540 | 1.942600 | 0.001298 | 0.001819 | 0.001608 |
| pilfer.test | RUN | 0.283480 | 0.994870 | 0.913810 | 0.001208 | 0.001564 | 0.001384 |
| pointer.test | RUN | 0.635029 | 3.004114 | 2.544768 | 0.001576 | 0.001762 | 0.001807 |
| result_for.test | RUN | 0.508983 | 1.764722 | 1.884181 | 0.001183 | 0.001452 | 0.001330 |
| serialize.test | RUN | 0.516193 | 1.851101 | 1.873136 | 0.001288 | 0.001614 | 0.001672 |
| serializer.test | RUN | 0.859727 | 5.319204 | 4.165595 | 0.002164 | 0.002567 | 0.002324 |
| snippets.test | RUN | 1.380329 | 7.490620 | 6.497859 | 0.001622 | 0.001596 | 0.001653 |
| static_resource.test | RUN | 0.494127 | 1.680595 | 1.745716 | 0.001326 | 0.001615 | 0.001756 |
| storage_ptr.test | RUN | 0.526980 | 1.775744 | 1.909117 | 0.001406 | 0.001650 | 0.001432 |
| stream_parser.test | RUN | 0.647622 | 3.367883 | 2.704165 | 0.074486 | 0.071507 | 0.070016 |
| string.test | RUN | 1.268725 | 8.489221 | 6.977110 | 0.002250 | 0.002169 | 0.002230 |
| string_view.test | RUN | 0.308397 | 1.124183 | 0.964927 | 0.001324 | 0.001631 | 0.001443 |
| value.test | RUN | 1.182869 | 8.706822 | 5.723116 | 0.002917 | 0.002605 | 0.003314 |
| value_from.test | RUN | 1.092117 | 5.311734 | 4.858497 | 0.001562 | 0.001657 | 0.001595 |
| value_stack.test | RUN | 0.502446 | 1.718137 | 1.720996 | 0.001488 | 0.001550 | 0.001606 |
| value_to.test | RUN | 2.562931 | 16.750073 | 13.006031 | 0.002342 | 0.002682 | 0.002596 |
| value_ref.test | RUN | 0.579693 | 2.360434 | 2.139241 | 0.001272 | 0.001764 | 0.001593 |
| utf8.test | RUN | 0.423043 | 1.467954 | 1.493937 | 0.001368 | 0.001664 | 0.001396 |
| visit.test | RUN | 0.569686 | 2.353053 | 1.984086 | 0.001378 | 0.001771 | 0.001485 |
| d2s_intrinsics_test.test | RUN | 0.417165 | 1.354208 | 1.424875 | 0.001248 | 0.001318 | 0.001432 |
| d2s_table_test.test | RUN | 0.425400 | 1.509721 | 1.472555 | 0.001402 | 0.001542 | 0.001376 |
| d2s_test.test | RUN | 0.454506 | 1.864257 | 1.593089 | 0.001308 | 0.001431 | 0.001640 |
| parse_into.test | RUN | 17.589863 | 139.512069 | 84.449609 | 0.002575 | 0.002525 | 0.002325 |
| limits.test | RUN | 1.900194 | 12.157241 | 8.123291 | 0.001652 | 0.001856 | 0.001618 |
| header_only.test | RUN | 1.243413 | 9.474434 | 6.202323 | 0.001318 | 0.001886 | 0.001299 |
| no_exceptions.test | RUN | 1.744225 | 10.457660 | 7.418215 | 0.001267 | 0.001663 | 0.001241 |
| intrusive_macros.test | RUN | 1.502141 | 10.207634 | 6.947391 | 0.001444 | 0.001885 | 0.001424 |
| _gdb-printers.test | RUN | 0.230067 | 0.690131 | 0.788098 | 0.163074 | 0.259583 | 0.218916 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.897× | 0.896×, 0.898× | 0.978× |
| clang | 1.140× | 1.139×, 1.141× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001400s | 0.001235s | 0.001361s | byte equality observed |
| basic_parser.test | 1 | 0.286463s | 0.189385s | 0.431643s | native test oracle; output varies |
| conversion.test | 10 | 0.000758s | 0.000749s | 0.000754s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000752s | 0.000754s | 0.000750s | byte equality observed |
| d2s_table_test.test | 10 | 0.000770s | 0.000765s | 0.000774s | byte equality observed |
| d2s_test.test | 10 | 0.000809s | 0.000816s | 0.000784s | byte equality observed |
| doc_background.test | 10 | 0.000769s | 0.000744s | 0.000752s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000809s | 0.000789s | 0.000792s | byte equality observed |
| doc_parsing.test | 10 | 0.000816s | 0.000806s | 0.000797s | byte equality observed |
| doc_quick_look.test | 10 | 0.000790s | 0.000784s | 0.000754s | byte equality observed |
| doc_serializing.test | 10 | 0.000800s | 0.000776s | 0.000738s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000790s | 0.000781s | 0.000757s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000790s | 0.000761s | 0.000752s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000792s | 0.000761s | 0.000756s | byte equality observed |
| double.test | 1 | 0.835841s | 0.811876s | 0.865903s | native test oracle; output varies |
| error.test | 10 | 0.000869s | 0.000869s | 0.000880s | byte equality observed |
| fwd.test | 10 | 0.000780s | 0.000789s | 0.000794s | byte equality observed |
| header_only.test | 10 | 0.000768s | 0.000760s | 0.000772s | byte equality observed |
| intrusive_macros.test | 10 | 0.000796s | 0.000810s | 0.000787s | byte equality observed |
| json.test | 10 | 0.000786s | 0.000796s | 0.000795s | byte equality observed |
| kind.test | 10 | 0.000820s | 0.000809s | 0.000799s | byte equality observed |
| limits.test | 10 | 0.000958s | 0.000943s | 0.000929s | byte equality observed |
| memory_resource.test | 10 | 0.000804s | 0.000797s | 0.000804s | byte equality observed |
| monotonic_resource.test | 10 | 0.001173s | 0.001166s | 0.001158s | byte equality observed |
| natvis.test | 10 | 0.000806s | 0.000799s | 0.000806s | byte equality observed |
| no_exceptions.test | 10 | 0.000794s | 0.000785s | 0.000796s | byte equality observed |
| null_resource.test | 10 | 0.000823s | 0.000805s | 0.000807s | byte equality observed |
| object.test | 6 | 0.003391s | 0.002839s | 0.003325s | native test oracle; output varies |
| parse.test | 10 | 0.001118s | 0.001125s | 0.001105s | byte equality observed |
| parse_into.test | 8 | 0.001900s | 0.001825s | 0.001705s | native test oracle; output varies |
| parser.test | 10 | 0.000894s | 0.000890s | 0.000890s | byte equality observed |
| pilfer.test | 10 | 0.000768s | 0.000765s | 0.000774s | byte equality observed |
| pointer.test | 10 | 0.000930s | 0.000944s | 0.000930s | byte equality observed |
| result_for.test | 10 | 0.000768s | 0.000793s | 0.000781s | byte equality observed |
| serialize.test | 10 | 0.000803s | 0.000832s | 0.000805s | byte equality observed |
| serializer.test | 10 | 0.001372s | 0.001403s | 0.001368s | byte equality observed |
| snippets.test | 10 | 0.000937s | 0.000951s | 0.000922s | byte equality observed |
| static_resource.test | 10 | 0.000840s | 0.000849s | 0.000844s | byte equality observed |
| storage_ptr.test | 10 | 0.000811s | 0.000826s | 0.000818s | byte equality observed |
| stream_parser.test | 1 | 0.043189s | 0.040365s | 0.043332s | native test oracle; output varies |
| string.test | 10 | 0.001365s | 0.001229s | 0.001365s | byte equality observed |
| string_view.test | 10 | 0.000774s | 0.000785s | 0.000785s | byte equality observed |
| utf8.test | 10 | 0.000773s | 0.000801s | 0.000782s | byte equality observed |
| value.test | 9 | 0.001733s | 0.001629s | 0.002004s | native test oracle; output varies |
| value_from.test | 10 | 0.000901s | 0.000921s | 0.000912s | byte equality observed |
| value_ref.test | 10 | 0.000823s | 0.000835s | 0.000816s | byte equality observed |
| value_stack.test | 10 | 0.000814s | 0.000823s | 0.000805s | byte equality observed |
| value_to.test | 8 | 0.001460s | 0.001468s | 0.001458s | byte equality observed |
| visit.test | 10 | 0.000791s | 0.000794s | 0.000804s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
