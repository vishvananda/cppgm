# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.778416 | 4.365035 | 3.675506 | 0.002152 | 0.001977 | 0.002012 |
| basic_parser.test | RUN | 4.957480 | 107.006908 | 62.063266 | 0.411133 | 0.182770 | 0.601027 |
| conversion.test | RUN | 0.529845 | 1.590536 | 1.845210 | 0.001296 | 0.001333 | 0.001276 |
| doc_background.test | RUN | 0.531785 | 1.622776 | 1.805742 | 0.001290 | 0.001340 | 0.001126 |
| doc_forward_conversion.test | RUN | 0.579780 | 1.878417 | 2.034837 | 0.001422 | 0.001403 | 0.001115 |
| doc_parsing.test | RUN | 0.553166 | 1.757535 | 1.847568 | 0.001225 | 0.001357 | 0.001154 |
| doc_quick_look.test | RUN | 0.728439 | 2.120278 | 2.505369 | 0.001373 | 0.001491 | 0.001205 |
| doc_serializing.test | RUN | 0.507834 | 1.536171 | 1.674504 | 0.001148 | 0.001348 | 0.001398 |
| doc_storage_ptr.test | RUN | 0.503181 | 1.603338 | 1.742950 | 0.001260 | 0.001284 | 0.001324 |
| doc_uses_allocator.test | RUN | 0.516824 | 1.561527 | 1.730435 | 0.001292 | 0.001327 | 0.001212 |
| doc_using_numbers.test | RUN | 0.569816 | 1.611612 | 1.889610 | 0.001335 | 0.001300 | 0.001137 |
| double.test | RUN | 0.612387 | 2.767724 | 2.150964 | 1.229005 | 1.212369 | 1.307431 |
| error.test | RUN | 0.438999 | 1.553420 | 1.437886 | 0.001288 | 0.001250 | 0.001299 |
| fwd.test | RUN | 0.474874 | 1.519869 | 1.640351 | 0.001537 | 0.001163 | 0.001229 |
| json.test | RUN | 0.507543 | 1.782228 | 1.983248 | 0.001308 | 0.001376 | 0.001306 |
| kind.test | RUN | 0.375236 | 1.378820 | 1.390227 | 0.001292 | 0.001502 | 0.001335 |
| memory_resource.test | RUN | 0.547799 | 1.879675 | 1.875223 | 0.001150 | 0.001354 | 0.001279 |
| monotonic_resource.test | RUN | 0.491185 | 1.766230 | 1.812006 | 0.001924 | 0.001858 | 0.001743 |
| natvis.test | RUN | 0.519911 | 1.617689 | 1.749599 | 0.001404 | 0.001261 | 0.001284 |
| null_resource.test | RUN | 0.426746 | 1.438786 | 1.428863 | 0.001431 | 0.001446 | 0.001459 |
| object.test | RUN | 0.933435 | 5.130839 | 4.504048 | 0.005372 | 0.004411 | 0.004918 |
| parse.test | RUN | 0.563025 | 2.556435 | 1.990938 | 0.001670 | 0.001791 | 0.001771 |
| parser.test | RUN | 0.548354 | 2.164467 | 1.901415 | 0.001433 | 0.001649 | 0.001535 |
| pilfer.test | RUN | 0.289274 | 0.976087 | 0.971218 | 0.001224 | 0.001312 | 0.001257 |
| pointer.test | RUN | 0.650243 | 2.911903 | 2.482189 | 0.001680 | 0.001464 | 0.001494 |
| result_for.test | RUN | 0.525127 | 1.717866 | 1.892714 | 0.001290 | 0.001452 | 0.001203 |
| serialize.test | RUN | 0.529474 | 1.807393 | 1.827201 | 0.001354 | 0.001524 | 0.001339 |
| serializer.test | RUN | 0.870433 | 5.216840 | 4.215685 | 0.002305 | 0.002276 | 0.002152 |
| snippets.test | RUN | 1.413619 | 7.285526 | 6.239867 | 0.001728 | 0.001541 | 0.001548 |
| static_resource.test | RUN | 0.510322 | 1.684657 | 1.734173 | 0.001467 | 0.001538 | 0.001550 |
| storage_ptr.test | RUN | 0.531985 | 1.736633 | 1.852255 | 0.001338 | 0.001466 | 0.001426 |
| stream_parser.test | RUN | 0.664870 | 3.608161 | 2.605690 | 0.074276 | 0.074563 | 0.066676 |
| string.test | RUN | 1.280607 | 8.326983 | 6.647670 | 0.002132 | 0.002144 | 0.002146 |
| string_view.test | RUN | 0.312033 | 1.052519 | 1.069210 | 0.001227 | 0.001244 | 0.001318 |
| value.test | RUN | 1.191841 | 9.065964 | 5.674122 | 0.002597 | 0.002576 | 0.002976 |
| value_from.test | RUN | 1.086471 | 5.242446 | 4.818723 | 0.001614 | 0.001452 | 0.001502 |
| value_stack.test | RUN | 0.509940 | 1.583308 | 1.695662 | 0.001427 | 0.001392 | 0.001313 |
| value_to.test | RUN | 2.634661 | 16.465598 | 12.344484 | 0.002682 | 0.002350 | 0.002158 |
| value_ref.test | RUN | 0.587668 | 2.234501 | 2.119088 | 0.001507 | 0.001421 | 0.001362 |
| utf8.test | RUN | 0.430426 | 1.700628 | 1.461435 | 0.001276 | 0.001699 | 0.001390 |
| visit.test | RUN | 0.580735 | 2.331535 | 2.042707 | 0.001471 | 0.001450 | 0.001333 |
| d2s_intrinsics_test.test | RUN | 0.428447 | 1.331769 | 1.424885 | 0.001312 | 0.001349 | 0.001225 |
| d2s_table_test.test | RUN | 0.446655 | 1.602965 | 1.530618 | 0.001526 | 0.001523 | 0.001406 |
| d2s_test.test | RUN | 0.469011 | 1.917358 | 1.704494 | 0.001499 | 0.001368 | 0.001376 |
| parse_into.test | RUN | 17.752307 | 138.475788 | 80.890739 | 0.002697 | 0.002565 | 0.002080 |
| limits.test | RUN | 1.912496 | 12.382433 | 8.233371 | 0.001614 | 0.001582 | 0.001498 |
| header_only.test | RUN | 1.317612 | 8.955783 | 5.929395 | 0.001288 | 0.001325 | 0.001117 |
| no_exceptions.test | RUN | 1.795322 | 10.083361 | 7.672166 | 0.001300 | 0.001373 | 0.001298 |
| intrusive_macros.test | RUN | 1.528630 | 9.979325 | 6.803845 | 0.001244 | 0.001350 | 0.001219 |
| _gdb-printers.test | RUN | 0.234359 | 0.704789 | 0.778656 | 0.156577 | 0.261693 | 0.170502 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.905× | 0.901×, 0.909× | 0.992× |
| clang | 1.152× | 1.153×, 1.151× | 1.006× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001342s | 0.001214s | 0.001331s | native test oracle; output varies |
| basic_parser.test | 1 | 0.286061s | 0.189008s | 0.429497s | native test oracle; output varies |
| conversion.test | 10 | 0.000732s | 0.000742s | 0.000748s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000730s | 0.000745s | 0.000741s | byte equality observed |
| d2s_table_test.test | 10 | 0.000754s | 0.000751s | 0.000771s | byte equality observed |
| d2s_test.test | 10 | 0.000784s | 0.000788s | 0.000781s | byte equality observed |
| doc_background.test | 10 | 0.000747s | 0.000726s | 0.000747s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000771s | 0.000777s | 0.000770s | byte equality observed |
| doc_parsing.test | 10 | 0.000786s | 0.000797s | 0.000781s | byte equality observed |
| doc_quick_look.test | 10 | 0.000765s | 0.000773s | 0.000769s | byte equality observed |
| doc_serializing.test | 10 | 0.000762s | 0.000751s | 0.000751s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000762s | 0.000759s | 0.000765s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000749s | 0.000751s | 0.000757s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000768s | 0.000741s | 0.000735s | byte equality observed |
| double.test | 1 | 0.828995s | 0.815808s | 0.867311s | native test oracle; output varies |
| error.test | 10 | 0.000867s | 0.000855s | 0.000851s | byte equality observed |
| fwd.test | 10 | 0.000753s | 0.000755s | 0.000748s | byte equality observed |
| header_only.test | 10 | 0.000753s | 0.000754s | 0.000729s | byte equality observed |
| intrusive_macros.test | 10 | 0.000790s | 0.000780s | 0.000756s | byte equality observed |
| json.test | 10 | 0.000774s | 0.000773s | 0.000740s | byte equality observed |
| kind.test | 10 | 0.000787s | 0.000791s | 0.000756s | byte equality observed |
| limits.test | 10 | 0.000932s | 0.000914s | 0.000898s | byte equality observed |
| memory_resource.test | 10 | 0.000782s | 0.000781s | 0.000753s | byte equality observed |
| monotonic_resource.test | 10 | 0.001158s | 0.001182s | 0.001140s | native test oracle; output varies |
| natvis.test | 10 | 0.000789s | 0.000796s | 0.000783s | byte equality observed |
| no_exceptions.test | 10 | 0.000774s | 0.000781s | 0.000770s | byte equality observed |
| null_resource.test | 10 | 0.000807s | 0.000804s | 0.000786s | byte equality observed |
| object.test | 6 | 0.003371s | 0.002847s | 0.003300s | native test oracle; output varies |
| parse.test | 10 | 0.001109s | 0.001100s | 0.001088s | byte equality observed |
| parse_into.test | 9 | 0.001800s | 0.001798s | 0.001719s | native test oracle; output varies |
| parser.test | 10 | 0.000885s | 0.000856s | 0.000866s | byte equality observed |
| pilfer.test | 10 | 0.000742s | 0.000745s | 0.000740s | byte equality observed |
| pointer.test | 10 | 0.000911s | 0.000901s | 0.000902s | byte equality observed |
| result_for.test | 10 | 0.000767s | 0.000730s | 0.000741s | byte equality observed |
| serialize.test | 10 | 0.000803s | 0.000797s | 0.000783s | byte equality observed |
| serializer.test | 10 | 0.001359s | 0.001369s | 0.001345s | byte equality observed |
| snippets.test | 10 | 0.000927s | 0.000893s | 0.000901s | byte equality observed |
| static_resource.test | 10 | 0.000820s | 0.000816s | 0.000805s | byte equality observed |
| storage_ptr.test | 10 | 0.000803s | 0.000797s | 0.000788s | byte equality observed |
| stream_parser.test | 1 | 0.042910s | 0.040484s | 0.043216s | native test oracle; output varies |
| string.test | 10 | 0.001360s | 0.001166s | 0.001334s | byte equality observed |
| string_view.test | 10 | 0.000758s | 0.000733s | 0.000752s | byte equality observed |
| utf8.test | 10 | 0.000769s | 0.000736s | 0.000743s | byte equality observed |
| value.test | 10 | 0.001706s | 0.001583s | 0.001966s | native test oracle; output varies |
| value_from.test | 10 | 0.000901s | 0.000878s | 0.000884s | byte equality observed |
| value_ref.test | 10 | 0.000806s | 0.000797s | 0.000793s | byte equality observed |
| value_stack.test | 10 | 0.000789s | 0.000779s | 0.000782s | byte equality observed |
| value_to.test | 10 | 0.001439s | 0.001434s | 0.001428s | byte equality observed |
| visit.test | 10 | 0.000785s | 0.000767s | 0.000771s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
