# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 1.256150 | 6.581755 | 6.834965 | 0.003342 | 0.002979 | 0.003582 |
| basic_parser.test | RUN | 7.043858 | 142.551436 | 103.267027 | 0.834359 | 0.272111 | 1.058170 |
| conversion.test | RUN | 0.860532 | 2.535236 | 3.462162 | 0.002000 | 0.001972 | 0.002226 |
| doc_background.test | RUN | 0.888880 | 2.516416 | 3.546989 | 0.002082 | 0.001877 | 0.002217 |
| doc_forward_conversion.test | RUN | 0.910957 | 2.940706 | 3.987040 | 0.001858 | 0.001932 | 0.002189 |
| doc_parsing.test | RUN | 0.900003 | 2.634505 | 3.737857 | 0.002080 | 0.001873 | 0.002274 |
| doc_quick_look.test | RUN | 1.192407 | 3.252259 | 4.924996 | 0.002148 | 0.001978 | 0.002154 |
| doc_serializing.test | RUN | 0.841639 | 2.383097 | 3.307462 | 0.001989 | 0.001925 | 0.002044 |
| doc_storage_ptr.test | RUN | 0.829638 | 2.403735 | 3.322487 | 0.001965 | 0.001955 | 0.002174 |
| doc_uses_allocator.test | RUN | 0.845259 | 2.329012 | 3.337549 | 0.002042 | 0.001940 | 0.002102 |
| doc_using_numbers.test | RUN | 0.937543 | 2.514908 | 3.704733 | 0.001869 | 0.002148 | 0.002099 |
| double.test | RUN | 0.971465 | 3.945724 | 4.424655 | 1.901548 | 1.764659 | 2.036505 |
| error.test | RUN | 0.701983 | 2.374113 | 2.869548 | 0.002145 | 0.002142 | 0.001894 |
| fwd.test | RUN | 0.862795 | 2.495434 | 3.291149 | 0.002043 | 0.002057 | 0.001844 |
| json.test | RUN | 0.888372 | 2.819576 | 3.950123 | 0.001940 | 0.002035 | 0.002091 |
| kind.test | RUN | 0.633982 | 2.107658 | 2.682566 | 0.002168 | 0.002114 | 0.002308 |
| memory_resource.test | RUN | 0.855671 | 2.816438 | 3.575766 | 0.002072 | 0.002224 | 0.002090 |
| monotonic_resource.test | RUN | 0.848073 | 2.587329 | 3.485550 | 0.003021 | 0.002898 | 0.003050 |
| natvis.test | RUN | 0.864561 | 2.479919 | 3.137430 | 0.002082 | 0.002065 | 0.002109 |
| null_resource.test | RUN | 0.720346 | 2.192243 | 2.873016 | 0.001978 | 0.002146 | 0.002266 |
| object.test | RUN | 1.426071 | 7.436145 | 7.450286 | 0.008904 | 0.007275 | 0.009671 |
| parse.test | RUN | 0.938228 | 3.841567 | 4.150562 | 0.002556 | 0.002779 | 0.002702 |
| parser.test | RUN | 0.891930 | 3.281014 | 3.464942 | 0.002238 | 0.002096 | 0.001864 |
| pilfer.test | RUN | 0.471417 | 1.482910 | 1.477460 | 0.001751 | 0.002146 | 0.001734 |
| pointer.test | RUN | 1.036775 | 4.452438 | 4.883346 | 0.002403 | 0.002362 | 0.002518 |
| result_for.test | RUN | 0.875503 | 2.642324 | 3.254979 | 0.001802 | 0.001965 | 0.002106 |
| serialize.test | RUN | 0.857664 | 2.772768 | 3.253870 | 0.002662 | 0.002252 | 0.001948 |
| serializer.test | RUN | 1.361524 | 7.738805 | 8.025226 | 0.003259 | 0.003087 | 0.003633 |
| snippets.test | RUN | 2.115192 | 11.091074 | 10.321660 | 0.002395 | 0.002310 | 0.002170 |
| static_resource.test | RUN | 0.853685 | 2.569746 | 2.993510 | 0.002230 | 0.002122 | 0.002359 |
| storage_ptr.test | RUN | 0.874870 | 2.537934 | 3.567883 | 0.002036 | 0.001965 | 0.001884 |
| stream_parser.test | RUN | 1.063692 | 4.724443 | 5.078270 | 0.125226 | 0.169731 | 0.128109 |
| string.test | RUN | 1.847619 | 11.687114 | 10.786633 | 0.003882 | 0.002853 | 0.003441 |
| string_view.test | RUN | 0.540004 | 1.615758 | 1.996178 | 0.002013 | 0.001988 | 0.002088 |
| value.test | RUN | 1.815316 | 11.797668 | 9.471877 | 0.004538 | 0.004409 | 0.004329 |
| value_from.test | RUN | 1.678498 | 7.597987 | 8.836233 | 0.002240 | 0.002078 | 0.002493 |
| value_stack.test | RUN | 0.822547 | 2.276143 | 3.134051 | 0.002088 | 0.002027 | 0.002076 |
| value_to.test | RUN | 3.808183 | 23.468010 | 20.148821 | 0.003700 | 0.003650 | 0.003462 |
| value_ref.test | RUN | 0.972267 | 3.411324 | 4.360602 | 0.002157 | 0.002248 | 0.002105 |
| utf8.test | RUN | 0.734709 | 2.204189 | 2.775401 | 0.002056 | 0.002116 | 0.001809 |
| visit.test | RUN | 0.948590 | 3.304992 | 4.035368 | 0.002183 | 0.001949 | 0.002030 |
| d2s_intrinsics_test.test | RUN | 0.696363 | 1.947979 | 2.645576 | 0.001960 | 0.001892 | 0.002282 |
| d2s_table_test.test | RUN | 0.710590 | 2.194190 | 2.886775 | 0.002020 | 0.001995 | 0.002036 |
| d2s_test.test | RUN | 0.746899 | 2.619909 | 3.230128 | 0.002156 | 0.002080 | 0.002224 |
| parse_into.test | RUN | 22.298495 | 182.143650 | 124.977049 | 0.003355 | 0.003123 | 0.003192 |
| limits.test | RUN | 2.919619 | 16.800093 | 13.705083 | 0.002473 | 0.002148 | 0.002185 |
| header_only.test | RUN | 1.815731 | 12.496861 | 10.559563 | 0.001943 | 0.001534 | 0.001718 |
| no_exceptions.test | RUN | 2.658973 | 14.422611 | 13.374110 | 0.002059 | 0.002168 | 0.002097 |
| intrusive_macros.test | RUN | 2.243319 | 13.827293 | 10.998366 | 0.001610 | 0.002082 | 0.002117 |
| _gdb-printers.test | RUN | 0.382246 | 1.077554 | 1.613469 | 0.236849 | 0.374459 | 0.272515 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.913× | 0.920×, 0.906× | 0.976× |
| clang | 1.086× | 1.087×, 1.084× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 8 | 0.001966s | 0.001788s | 0.001900s | native test oracle; output varies |
| basic_parser.test | 1 | 0.484499s | 0.302314s | 0.649228s | native test oracle; output varies |
| conversion.test | 10 | 0.001124s | 0.001143s | 0.001105s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.001115s | 0.001134s | 0.001104s | byte equality observed |
| d2s_table_test.test | 10 | 0.001148s | 0.001160s | 0.001146s | byte equality observed |
| d2s_test.test | 10 | 0.001190s | 0.001226s | 0.001181s | byte equality observed |
| doc_background.test | 10 | 0.001138s | 0.001162s | 0.001115s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.001164s | 0.001194s | 0.001154s | byte equality observed |
| doc_parsing.test | 10 | 0.001185s | 0.001206s | 0.001179s | byte equality observed |
| doc_quick_look.test | 10 | 0.001152s | 0.001173s | 0.001159s | byte equality observed |
| doc_serializing.test | 10 | 0.001155s | 0.001146s | 0.001111s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.001169s | 0.001173s | 0.001141s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.001176s | 0.001126s | 0.001112s | byte equality observed |
| doc_using_numbers.test | 10 | 0.001168s | 0.001130s | 0.001110s | byte equality observed |
| double.test | 1 | 1.161598s | 1.180233s | 1.165213s | native test oracle; output varies |
| error.test | 10 | 0.001229s | 0.001213s | 0.001228s | byte equality observed |
| fwd.test | 10 | 0.001140s | 0.001163s | 0.001142s | byte equality observed |
| header_only.test | 10 | 0.001117s | 0.001136s | 0.001130s | byte equality observed |
| intrusive_macros.test | 10 | 0.001196s | 0.001198s | 0.001206s | byte equality observed |
| json.test | 10 | 0.001157s | 0.001172s | 0.001164s | byte equality observed |
| kind.test | 10 | 0.001172s | 0.001188s | 0.001206s | byte equality observed |
| limits.test | 10 | 0.001381s | 0.001345s | 0.001348s | byte equality observed |
| memory_resource.test | 10 | 0.001173s | 0.001178s | 0.001177s | byte equality observed |
| monotonic_resource.test | 8 | 0.001718s | 0.001544s | 0.001697s | native test oracle; output varies |
| natvis.test | 10 | 0.001205s | 0.001183s | 0.001167s | byte equality observed |
| no_exceptions.test | 10 | 0.001187s | 0.001183s | 0.001178s | byte equality observed |
| null_resource.test | 10 | 0.001203s | 0.001198s | 0.001183s | byte equality observed |
| object.test | 4 | 0.004945s | 0.003986s | 0.004799s | native test oracle; output varies |
| parse.test | 10 | 0.001635s | 0.001620s | 0.001645s | byte equality observed |
| parse_into.test | 6 | 0.002672s | 0.002547s | 0.002412s | native test oracle; output varies |
| parser.test | 10 | 0.001328s | 0.001296s | 0.001309s | byte equality observed |
| pilfer.test | 10 | 0.001149s | 0.001113s | 0.001139s | byte equality observed |
| pointer.test | 10 | 0.001379s | 0.001384s | 0.001355s | byte equality observed |
| result_for.test | 10 | 0.001128s | 0.001165s | 0.001145s | byte equality observed |
| serialize.test | 10 | 0.001184s | 0.001229s | 0.001180s | byte equality observed |
| serializer.test | 9 | 0.001972s | 0.001949s | 0.001928s | native test oracle; output varies |
| snippets.test | 10 | 0.001378s | 0.001361s | 0.001365s | byte equality observed |
| static_resource.test | 10 | 0.001220s | 0.001223s | 0.001217s | byte equality observed |
| storage_ptr.test | 10 | 0.001197s | 0.001214s | 0.001200s | byte equality observed |
| stream_parser.test | 1 | 0.080296s | 0.078449s | 0.056484s | native test oracle; output varies |
| string.test | 8 | 0.001949s | 0.001700s | 0.001900s | byte equality observed |
| string_view.test | 10 | 0.001130s | 0.001146s | 0.001113s | byte equality observed |
| utf8.test | 10 | 0.001141s | 0.001142s | 0.001126s | byte equality observed |
| value.test | 7 | 0.002577s | 0.002328s | 0.002906s | native test oracle; output varies |
| value_from.test | 10 | 0.001346s | 0.001338s | 0.001338s | byte equality observed |
| value_ref.test | 10 | 0.001208s | 0.001208s | 0.001189s | byte equality observed |
| value_stack.test | 10 | 0.001197s | 0.001200s | 0.001173s | byte equality observed |
| value_to.test | 9 | 0.002123s | 0.002087s | 0.002157s | native test oracle; output varies |
| visit.test | 10 | 0.001190s | 0.001181s | 0.001184s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
