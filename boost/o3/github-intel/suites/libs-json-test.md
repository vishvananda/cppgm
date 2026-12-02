# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.787891 | 4.311755 | 3.631892 | 0.002252 | 0.001982 | 0.001734 |
| basic_parser.test | RUN | 4.961283 | 106.225674 | 58.681908 | 0.407644 | 0.186927 | 0.594774 |
| conversion.test | RUN | 0.515446 | 1.595071 | 1.790337 | 0.001534 | 0.001480 | 0.001099 |
| doc_background.test | RUN | 0.526039 | 1.598272 | 1.762738 | 0.001158 | 0.001390 | 0.001100 |
| doc_forward_conversion.test | RUN | 0.547675 | 1.823646 | 1.978374 | 0.001471 | 0.001590 | 0.001264 |
| doc_parsing.test | RUN | 0.584973 | 1.735300 | 1.807424 | 0.001362 | 0.001380 | 0.001176 |
| doc_quick_look.test | RUN | 0.731081 | 2.115105 | 2.453096 | 0.001294 | 0.001365 | 0.001200 |
| doc_serializing.test | RUN | 0.500047 | 1.539837 | 1.647330 | 0.001225 | 0.001337 | 0.001151 |
| doc_storage_ptr.test | RUN | 0.498840 | 1.608909 | 1.710666 | 0.001310 | 0.001332 | 0.001129 |
| doc_uses_allocator.test | RUN | 0.518984 | 1.530608 | 1.687419 | 0.001359 | 0.001422 | 0.001254 |
| doc_using_numbers.test | RUN | 0.570896 | 1.608037 | 1.857795 | 0.001257 | 0.001431 | 0.001356 |
| double.test | RUN | 0.595474 | 2.732935 | 2.128939 | 1.233014 | 1.213140 | 1.303660 |
| error.test | RUN | 0.442532 | 1.539350 | 1.400973 | 0.001360 | 0.001364 | 0.001154 |
| fwd.test | RUN | 0.472002 | 1.551385 | 1.611297 | 0.001343 | 0.001463 | 0.001207 |
| json.test | RUN | 0.508260 | 1.715883 | 1.930182 | 0.001268 | 0.001537 | 0.001209 |
| kind.test | RUN | 0.371585 | 1.423242 | 1.396387 | 0.001305 | 0.001446 | 0.001376 |
| memory_resource.test | RUN | 0.538497 | 1.829609 | 1.852140 | 0.001207 | 0.001692 | 0.001217 |
| monotonic_resource.test | RUN | 0.503036 | 1.765687 | 1.724088 | 0.001964 | 0.001946 | 0.001802 |
| natvis.test | RUN | 0.510598 | 1.680079 | 1.751441 | 0.001511 | 0.001392 | 0.001331 |
| null_resource.test | RUN | 0.423752 | 1.370521 | 1.381113 | 0.001384 | 0.001386 | 0.001280 |
| object.test | RUN | 0.910308 | 5.131368 | 4.340923 | 0.005381 | 0.004488 | 0.004997 |
| parse.test | RUN | 0.563926 | 2.566500 | 1.952839 | 0.001736 | 0.001976 | 0.001710 |
| parser.test | RUN | 0.544618 | 2.161976 | 1.893145 | 0.001517 | 0.001716 | 0.001482 |
| pilfer.test | RUN | 0.293029 | 0.973936 | 0.900138 | 0.001307 | 0.001356 | 0.001330 |
| pointer.test | RUN | 0.636784 | 2.929315 | 2.454206 | 0.001572 | 0.001795 | 0.001427 |
| result_for.test | RUN | 0.519207 | 1.751304 | 1.791578 | 0.001187 | 0.001431 | 0.001374 |
| serialize.test | RUN | 0.519051 | 1.785288 | 1.778691 | 0.001442 | 0.001410 | 0.001247 |
| serializer.test | RUN | 0.863651 | 5.229121 | 4.049874 | 0.002328 | 0.002226 | 0.002194 |
| snippets.test | RUN | 1.392039 | 7.511005 | 6.064119 | 0.001693 | 0.001749 | 0.001499 |
| static_resource.test | RUN | 0.500070 | 1.580377 | 1.641304 | 0.001336 | 0.001607 | 0.001435 |
| storage_ptr.test | RUN | 0.529395 | 1.742042 | 1.819187 | 0.001338 | 0.001581 | 0.001425 |
| stream_parser.test | RUN | 0.659620 | 3.520241 | 2.548857 | 0.070452 | 0.074477 | 0.069617 |
| string.test | RUN | 1.283442 | 8.316275 | 6.609803 | 0.002359 | 0.002194 | 0.001976 |
| string_view.test | RUN | 0.310800 | 1.081563 | 0.968594 | 0.001382 | 0.001394 | 0.001295 |
| value.test | RUN | 1.185679 | 8.403182 | 5.382731 | 0.002555 | 0.002671 | 0.002995 |
| value_from.test | RUN | 1.104562 | 5.512836 | 4.645945 | 0.001538 | 0.001606 | 0.001530 |
| value_stack.test | RUN | 0.514770 | 1.550607 | 1.708663 | 0.001558 | 0.001288 | 0.001213 |
| value_to.test | RUN | 2.612559 | 17.254897 | 11.574770 | 0.002642 | 0.002409 | 0.002161 |
| value_ref.test | RUN | 0.581957 | 2.299216 | 2.151438 | 0.001371 | 0.001533 | 0.001326 |
| utf8.test | RUN | 0.425018 | 1.479508 | 1.451141 | 0.001342 | 0.001528 | 0.001275 |
| visit.test | RUN | 0.579298 | 2.368868 | 2.043546 | 0.001448 | 0.001575 | 0.001326 |
| d2s_intrinsics_test.test | RUN | 0.423264 | 1.387749 | 1.391315 | 0.001384 | 0.001376 | 0.001221 |
| d2s_table_test.test | RUN | 0.440577 | 1.523673 | 1.448606 | 0.001487 | 0.001382 | 0.001185 |
| d2s_test.test | RUN | 0.463969 | 1.861456 | 1.631633 | 0.001486 | 0.001547 | 0.001181 |
| parse_into.test | RUN | 17.598541 | 137.643025 | 78.469750 | 0.002499 | 0.002548 | 0.002278 |
| limits.test | RUN | 1.910727 | 11.979783 | 7.845166 | 0.001662 | 0.001662 | 0.001416 |
| header_only.test | RUN | 1.261027 | 9.212613 | 5.795864 | 0.001200 | 0.001318 | 0.001097 |
| no_exceptions.test | RUN | 1.759353 | 10.177556 | 7.223080 | 0.001377 | 0.001492 | 0.001138 |
| intrusive_macros.test | RUN | 1.519136 | 9.819173 | 6.558443 | 0.001397 | 0.001344 | 0.001196 |
| _gdb-printers.test | RUN | 0.234518 | 0.662580 | 0.757159 | 0.153556 | 0.250034 | 0.163764 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.897× | 0.896×, 0.897× | 1.001× |
| clang | 1.143× | 1.144×, 1.142× | 1.010× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001369s | 0.001249s | 0.001345s | byte equality observed |
| basic_parser.test | 1 | 0.286641s | 0.188682s | 0.432821s | native test oracle; output varies |
| conversion.test | 10 | 0.000740s | 0.000752s | 0.000773s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000733s | 0.000735s | 0.000753s | byte equality observed |
| d2s_table_test.test | 10 | 0.000771s | 0.000752s | 0.000773s | byte equality observed |
| d2s_test.test | 10 | 0.000803s | 0.000812s | 0.000807s | byte equality observed |
| doc_background.test | 10 | 0.000765s | 0.000744s | 0.000757s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000785s | 0.000775s | 0.000783s | byte equality observed |
| doc_parsing.test | 10 | 0.000801s | 0.000788s | 0.000781s | byte equality observed |
| doc_quick_look.test | 10 | 0.000767s | 0.000790s | 0.000767s | byte equality observed |
| doc_serializing.test | 10 | 0.000768s | 0.000764s | 0.000752s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000764s | 0.000752s | 0.000768s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000774s | 0.000772s | 0.000741s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000761s | 0.000752s | 0.000753s | byte equality observed |
| double.test | 1 | 0.833910s | 0.808656s | 0.863535s | native test oracle; output varies |
| error.test | 10 | 0.000889s | 0.000832s | 0.000911s | byte equality observed |
| fwd.test | 10 | 0.000776s | 0.000778s | 0.000777s | byte equality observed |
| header_only.test | 10 | 0.000745s | 0.000760s | 0.000771s | byte equality observed |
| intrusive_macros.test | 10 | 0.000800s | 0.000779s | 0.000796s | byte equality observed |
| json.test | 10 | 0.000781s | 0.000783s | 0.000785s | byte equality observed |
| kind.test | 10 | 0.000787s | 0.000792s | 0.000802s | byte equality observed |
| limits.test | 10 | 0.000944s | 0.000928s | 0.000943s | byte equality observed |
| memory_resource.test | 10 | 0.000800s | 0.000791s | 0.000787s | byte equality observed |
| monotonic_resource.test | 10 | 0.001185s | 0.001157s | 0.001149s | byte equality observed |
| natvis.test | 10 | 0.000806s | 0.000793s | 0.000807s | byte equality observed |
| no_exceptions.test | 10 | 0.000796s | 0.000790s | 0.000797s | byte equality observed |
| null_resource.test | 10 | 0.000807s | 0.000813s | 0.000816s | byte equality observed |
| object.test | 6 | 0.003394s | 0.002831s | 0.003344s | native test oracle; output varies |
| parse.test | 10 | 0.001112s | 0.001105s | 0.001125s | byte equality observed |
| parse_into.test | 9 | 0.001800s | 0.001743s | 0.001732s | native test oracle; output varies |
| parser.test | 10 | 0.000893s | 0.000870s | 0.000887s | byte equality observed |
| pilfer.test | 10 | 0.000767s | 0.000764s | 0.000767s | byte equality observed |
| pointer.test | 10 | 0.000929s | 0.000915s | 0.000938s | byte equality observed |
| result_for.test | 10 | 0.000773s | 0.000774s | 0.000769s | byte equality observed |
| serialize.test | 10 | 0.000799s | 0.000810s | 0.000800s | byte equality observed |
| serializer.test | 10 | 0.001372s | 0.001385s | 0.001390s | byte equality observed |
| snippets.test | 10 | 0.000932s | 0.000908s | 0.000959s | byte equality observed |
| static_resource.test | 10 | 0.000830s | 0.000820s | 0.000834s | byte equality observed |
| storage_ptr.test | 10 | 0.000804s | 0.000809s | 0.000809s | byte equality observed |
| stream_parser.test | 1 | 0.042911s | 0.040085s | 0.043577s | native test oracle; output varies |
| string.test | 10 | 0.001359s | 0.001193s | 0.001416s | byte equality observed |
| string_view.test | 10 | 0.000749s | 0.000773s | 0.000794s | byte equality observed |
| utf8.test | 10 | 0.000753s | 0.000767s | 0.000789s | byte equality observed |
| value.test | 10 | 0.001720s | 0.001600s | 0.002007s | native test oracle; output varies |
| value_from.test | 10 | 0.000902s | 0.000906s | 0.000910s | byte equality observed |
| value_ref.test | 10 | 0.000813s | 0.000822s | 0.000815s | byte equality observed |
| value_stack.test | 10 | 0.000804s | 0.000799s | 0.000803s | byte equality observed |
| value_to.test | 10 | 0.001447s | 0.001448s | 0.001463s | byte equality observed |
| visit.test | 10 | 0.000788s | 0.000798s | 0.000800s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
