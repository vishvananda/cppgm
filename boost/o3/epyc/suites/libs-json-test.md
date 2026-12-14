# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 1.269242 | 6.467368 | 6.814675 | 0.003202 | 0.002982 | 0.003639 |
| basic_parser.test | RUN | 6.838862 | 140.861132 | 102.929766 | 0.841768 | 0.272138 | 1.109019 |
| conversion.test | RUN | 0.927207 | 2.493770 | 3.646984 | 0.001990 | 0.001972 | 0.002224 |
| doc_background.test | RUN | 0.902200 | 2.503671 | 3.589345 | 0.002104 | 0.001802 | 0.002082 |
| doc_forward_conversion.test | RUN | 0.925086 | 2.910329 | 3.980357 | 0.001890 | 0.001794 | 0.002198 |
| doc_parsing.test | RUN | 0.896940 | 2.601464 | 3.540383 | 0.002102 | 0.001968 | 0.002204 |
| doc_quick_look.test | RUN | 1.158961 | 3.245120 | 4.920806 | 0.001837 | 0.002024 | 0.001782 |
| doc_serializing.test | RUN | 0.840519 | 2.355706 | 3.397009 | 0.002011 | 0.001594 | 0.001792 |
| doc_storage_ptr.test | RUN | 0.850466 | 2.380979 | 3.496811 | 0.002016 | 0.002236 | 0.002194 |
| doc_uses_allocator.test | RUN | 0.848011 | 2.465875 | 3.414628 | 0.002116 | 0.001936 | 0.002088 |
| doc_using_numbers.test | RUN | 0.905753 | 2.424562 | 3.751067 | 0.002043 | 0.002126 | 0.002143 |
| double.test | RUN | 1.003067 | 3.954579 | 4.524951 | 1.962569 | 1.971370 | 2.106964 |
| error.test | RUN | 0.708580 | 2.417633 | 2.761997 | 0.001884 | 0.001964 | 0.001860 |
| fwd.test | RUN | 0.816303 | 2.475345 | 3.160196 | 0.001924 | 0.001890 | 0.001686 |
| json.test | RUN | 0.861508 | 2.771078 | 3.914051 | 0.001918 | 0.001950 | 0.002026 |
| kind.test | RUN | 0.590759 | 2.129397 | 2.746939 | 0.001904 | 0.002248 | 0.002244 |
| memory_resource.test | RUN | 0.947757 | 2.836766 | 3.622094 | 0.002124 | 0.002044 | 0.002230 |
| monotonic_resource.test | RUN | 0.855256 | 2.702972 | 3.331705 | 0.003204 | 0.002863 | 0.003033 |
| natvis.test | RUN | 0.859998 | 2.529362 | 3.255905 | 0.002178 | 0.002208 | 0.001950 |
| null_resource.test | RUN | 0.728417 | 2.236372 | 2.834304 | 0.002088 | 0.002034 | 0.002250 |
| object.test | RUN | 1.442074 | 7.554954 | 7.322023 | 0.008851 | 0.007518 | 0.007606 |
| parse.test | RUN | 0.953493 | 3.853741 | 4.139140 | 0.002722 | 0.003103 | 0.002980 |
| parser.test | RUN | 0.899467 | 3.292292 | 3.859022 | 0.002269 | 0.002224 | 0.002134 |
| pilfer.test | RUN | 0.473905 | 1.501289 | 1.860382 | 0.002373 | 0.002005 | 0.002143 |
| pointer.test | RUN | 1.045053 | 4.494261 | 4.645723 | 0.002502 | 0.002488 | 0.002602 |
| result_for.test | RUN | 0.879376 | 2.653422 | 3.368910 | 0.001949 | 0.002092 | 0.002186 |
| serialize.test | RUN | 0.873812 | 2.785086 | 3.325070 | 0.002074 | 0.002248 | 0.002211 |
| serializer.test | RUN | 1.347965 | 7.707141 | 7.838705 | 0.003045 | 0.003060 | 0.003521 |
| snippets.test | RUN | 2.141846 | 11.082734 | 10.827613 | 0.002374 | 0.002392 | 0.002442 |
| static_resource.test | RUN | 0.871427 | 2.556396 | 3.310203 | 0.002206 | 0.002219 | 0.002190 |
| storage_ptr.test | RUN | 0.886584 | 2.598381 | 3.131423 | 0.002273 | 0.002049 | 0.001964 |
| stream_parser.test | RUN | 1.055411 | 4.764008 | 4.485008 | 0.127867 | 0.174292 | 0.126783 |
| string.test | RUN | 1.851060 | 10.798368 | 10.223858 | 0.003654 | 0.002728 | 0.003309 |
| string_view.test | RUN | 0.532456 | 1.645794 | 2.095852 | 0.001988 | 0.001962 | 0.002229 |
| value.test | RUN | 1.814635 | 12.910227 | 10.586580 | 0.004695 | 0.004118 | 0.005438 |
| value_from.test | RUN | 1.645629 | 7.211516 | 8.455185 | 0.002350 | 0.002458 | 0.002452 |
| value_stack.test | RUN | 0.848069 | 2.277298 | 3.176896 | 0.001974 | 0.002077 | 0.002268 |
| value_to.test | RUN | 3.782394 | 22.555615 | 20.757047 | 0.003866 | 0.003469 | 0.003831 |
| value_ref.test | RUN | 0.954066 | 3.524178 | 4.378241 | 0.002060 | 0.001967 | 0.002310 |
| utf8.test | RUN | 0.720805 | 2.269342 | 2.881530 | 0.001996 | 0.001996 | 0.002104 |
| visit.test | RUN | 0.959727 | 3.596192 | 4.040255 | 0.001876 | 0.002278 | 0.002158 |
| d2s_intrinsics_test.test | RUN | 0.718509 | 2.168962 | 2.587633 | 0.002082 | 0.001961 | 0.002071 |
| d2s_table_test.test | RUN | 0.721433 | 2.376112 | 2.967419 | 0.001988 | 0.002016 | 0.002201 |
| d2s_test.test | RUN | 0.756341 | 2.830255 | 3.285910 | 0.002262 | 0.001980 | 0.002157 |
| parse_into.test | RUN | 22.099800 | 181.084316 | 121.003779 | 0.003268 | 0.003114 | 0.002973 |
| limits.test | RUN | 2.951740 | 16.083247 | 14.235079 | 0.002531 | 0.002208 | 0.002120 |
| header_only.test | RUN | 1.822711 | 11.852188 | 10.170623 | 0.001701 | 0.001864 | 0.001790 |
| no_exceptions.test | RUN | 2.681151 | 14.211436 | 13.103072 | 0.002073 | 0.002154 | 0.002152 |
| intrusive_macros.test | RUN | 2.227031 | 13.831698 | 11.694505 | 0.001830 | 0.001881 | 0.001985 |
| _gdb-printers.test | RUN | 0.411019 | 0.970487 | 1.582959 | 0.229504 | 0.396631 | 0.265455 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.906× | 0.903×, 0.910× | 1.003× |
| clang | 1.076× | 1.074×, 1.077× | 1.016× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 8 | 0.002128s | 0.001942s | 0.002086s | native test oracle; output varies |
| basic_parser.test | 1 | 0.482264s | 0.304084s | 0.647984s | native test oracle; output varies |
| conversion.test | 10 | 0.001134s | 0.001132s | 0.001128s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.001120s | 0.001109s | 0.001126s | byte equality observed |
| d2s_table_test.test | 10 | 0.001143s | 0.001143s | 0.001155s | byte equality observed |
| d2s_test.test | 10 | 0.001211s | 0.001202s | 0.001216s | byte equality observed |
| doc_background.test | 10 | 0.001162s | 0.001113s | 0.001135s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.001199s | 0.001182s | 0.001183s | byte equality observed |
| doc_parsing.test | 10 | 0.001205s | 0.001201s | 0.001183s | byte equality observed |
| doc_quick_look.test | 10 | 0.001184s | 0.001152s | 0.001155s | byte equality observed |
| doc_serializing.test | 10 | 0.001174s | 0.001147s | 0.001132s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.001180s | 0.001166s | 0.001152s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.001185s | 0.001140s | 0.001142s | byte equality observed |
| doc_using_numbers.test | 10 | 0.001176s | 0.001129s | 0.001136s | byte equality observed |
| double.test | 1 | 1.167950s | 1.171004s | 1.172368s | native test oracle; output varies |
| error.test | 10 | 0.001223s | 0.001269s | 0.001241s | byte equality observed |
| fwd.test | 10 | 0.001148s | 0.001145s | 0.001137s | byte equality observed |
| header_only.test | 10 | 0.001141s | 0.001172s | 0.001127s | byte equality observed |
| intrusive_macros.test | 10 | 0.001194s | 0.001187s | 0.001192s | byte equality observed |
| json.test | 10 | 0.001176s | 0.001160s | 0.001164s | byte equality observed |
| kind.test | 10 | 0.001194s | 0.001196s | 0.001184s | byte equality observed |
| limits.test | 10 | 0.001417s | 0.001378s | 0.001374s | byte equality observed |
| memory_resource.test | 10 | 0.001187s | 0.001191s | 0.001175s | byte equality observed |
| monotonic_resource.test | 9 | 0.001729s | 0.001578s | 0.001648s | native test oracle; output varies |
| natvis.test | 10 | 0.001193s | 0.001232s | 0.001176s | byte equality observed |
| no_exceptions.test | 10 | 0.001193s | 0.001200s | 0.001176s | byte equality observed |
| null_resource.test | 10 | 0.001213s | 0.001216s | 0.001186s | byte equality observed |
| object.test | 4 | 0.004968s | 0.004037s | 0.004785s | native test oracle; output varies |
| parse.test | 8 | 0.001660s | 0.001658s | 0.001623s | byte equality observed |
| parse_into.test | 7 | 0.002690s | 0.002581s | 0.002434s | native test oracle; output varies |
| parser.test | 10 | 0.001342s | 0.001313s | 0.001315s | byte equality observed |
| pilfer.test | 10 | 0.001141s | 0.001160s | 0.001143s | byte equality observed |
| pointer.test | 10 | 0.001361s | 0.001371s | 0.001339s | byte equality observed |
| result_for.test | 10 | 0.001161s | 0.001174s | 0.001127s | byte equality observed |
| serialize.test | 10 | 0.001207s | 0.001213s | 0.001173s | byte equality observed |
| serializer.test | 10 | 0.001972s | 0.001954s | 0.001911s | native test oracle; output varies |
| snippets.test | 10 | 0.001381s | 0.001369s | 0.001369s | byte equality observed |
| static_resource.test | 10 | 0.001247s | 0.001240s | 0.001222s | byte equality observed |
| storage_ptr.test | 10 | 0.001203s | 0.001239s | 0.001179s | byte equality observed |
| stream_parser.test | 1 | 0.080400s | 0.078041s | 0.056620s | native test oracle; output varies |
| string.test | 8 | 0.002023s | 0.001759s | 0.001956s | native test oracle; output varies |
| string_view.test | 10 | 0.001170s | 0.001153s | 0.001154s | byte equality observed |
| utf8.test | 10 | 0.001164s | 0.001167s | 0.001136s | byte equality observed |
| value.test | 7 | 0.002596s | 0.002346s | 0.002890s | native test oracle; output varies |
| value_from.test | 10 | 0.001357s | 0.001354s | 0.001343s | byte equality observed |
| value_ref.test | 10 | 0.001226s | 0.001223s | 0.001217s | byte equality observed |
| value_stack.test | 10 | 0.001204s | 0.001223s | 0.001202s | byte equality observed |
| value_to.test | 8 | 0.002144s | 0.002098s | 0.002098s | native test oracle; output varies |
| visit.test | 10 | 0.001210s | 0.001208s | 0.001191s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
