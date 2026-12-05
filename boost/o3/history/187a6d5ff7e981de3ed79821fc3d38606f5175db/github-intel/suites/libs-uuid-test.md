# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.331276 | 0.765354 | 1.044947 | 0.000488 | 0.000456 | 0.001070 |
| test_uuid.test | RUN | 0.203233 | 0.650088 | 0.758190 | 0.001145 | 0.001209 | 0.001122 |
| test_uuid_no_simd.test | RUN | 0.205276 | 0.619295 | 0.673670 | 0.001177 | 0.001121 | 0.001065 |
| test_uuid_2.test | RUN | 0.148665 | 0.469960 | 0.502141 | 0.001149 | 0.001246 | 0.001031 |
| test_uuid_3.test | RUN | 0.117422 | 0.328369 | 0.395287 | 0.001110 | 0.001232 | 0.001030 |
| test_alignment.test | RUN | 0.109053 | 0.287794 | 0.351489 | 0.001199 | 0.001256 | 0.001060 |
| test_alignment_2.test | RUN | 0.112949 | 0.277161 | 0.358990 | 0.001160 | 0.001171 | 0.001015 |
| test_attribute_packed.test | RUN | 0.111379 | 0.286751 | 0.357281 | 0.001134 | 0.001177 | 0.001013 |
| test_pragma_pack.test | RUN | 0.108404 | 0.288081 | 0.357386 | 0.001145 | 0.001167 | 0.001008 |
| test_data.test | RUN | 0.135865 | 0.550612 | 0.508846 | 0.001083 | 0.001250 | 0.001034 |
| test_comparison.test | RUN | 0.193698 | 0.617877 | 0.718654 | 0.001177 | 0.001294 | 0.001118 |
| test_comparison_no_simd.test | RUN | 0.194213 | 0.720075 | 0.628327 | 0.001153 | 0.001306 | 0.001040 |
| test_io.test | RUN | 0.253947 | 1.209970 | 1.101481 | 0.001264 | 0.001256 | 0.001159 |
| test_io_no_simd.test | RUN | 0.245495 | 1.229546 | 1.009397 | 0.001280 | 0.001318 | 0.001093 |
| test_io_2.test | RUN | 0.192407 | 1.263729 | 0.754826 | 0.001427 | 0.001244 | 0.001212 |
| test_io_2_no_simd.test | RUN | 0.178998 | 1.191713 | 0.694903 | 0.001440 | 0.001367 | 0.001163 |
| test_to_chars.test | RUN | 0.182673 | 0.788530 | 0.703726 | 0.001241 | 0.001326 | 0.001111 |
| test_to_chars_no_simd.test | RUN | 0.174978 | 0.808708 | 0.680226 | 0.001302 | 0.001393 | 0.001117 |
| test_to_chars_2.test | RUN | 0.215676 | 1.475685 | 0.833379 | 0.001243 | 0.001278 | 0.001036 |
| test_to_chars_2_no_simd.test | RUN | 0.236250 | 1.540854 | 0.760091 | 0.000942 | 0.001104 | 0.000933 |
| test_to_chars_3.test | RUN | 0.139774 | 0.503800 | 0.497415 | 0.001148 | 0.001198 | 0.001004 |
| test_from_chars.test | RUN | 0.164599 | 0.738661 | 0.578303 | 0.001260 | 0.001201 | 0.001055 |
| test_from_chars_no_simd.test | RUN | 0.128468 | 0.578692 | 0.476078 | 0.001069 | 0.001207 | 0.001089 |
| test_from_chars_2.test | RUN | 0.156490 | 0.688999 | 0.553726 | 0.001113 | 0.001206 | 0.001015 |
| test_from_chars_2_no_simd.test | RUN | 0.122511 | 0.517394 | 0.460777 | 0.001120 | 0.001219 | 0.001071 |
| test_uuid_from_string.test | RUN | 0.187140 | 0.753896 | 0.691533 | 0.001160 | 0.001228 | 0.001078 |
| test_uuid_from_string_2.test | RUN | 0.164762 | 0.700657 | 0.587627 | 0.001260 | 0.001295 | 0.001412 |
| test_uuid_from_string_3.test | RUN | 0.164056 | 0.680268 | 0.590649 | 0.001146 | 0.001266 | 0.001122 |
| test_uuid_clock.test | RUN | 0.102613 | 0.282484 | 0.347321 | 0.001057 | 0.001173 | 0.001126 |
| test_nil_generator.test | RUN | 0.121243 | 0.321707 | 0.406494 | 0.001234 | 0.001119 | 0.001043 |
| test_string_generator.test | RUN | 0.160002 | 0.554845 | 0.589677 | 0.001369 | 0.001369 | 0.001138 |
| test_string_generator_2.test | RUN | 0.200542 | 0.763712 | 0.652120 | 0.001184 | 0.001020 | 0.001069 |
| test_random_generator.test | RUN | 0.269794 | 1.499321 | 0.953498 | 0.003995 | 0.004084 | 0.003934 |
| test_random_generator_2.test | RUN | 0.191532 | 0.573693 | 0.654942 | 0.001163 | 0.001217 | 0.001145 |
| test_name_generator.test | RUN | 0.175819 | 1.944429 | 0.715345 | 0.001127 | 0.001291 | 0.001024 |
| test_namespaces.test | RUN | 0.133783 | 0.414716 | 0.455947 | 0.001134 | 0.001202 | 0.001063 |
| test_name_generator_md5.test | RUN | 0.178792 | 0.922301 | 0.681673 | 0.001270 | 0.001308 | 0.001041 |
| test_name_generator_sha1.test | RUN | 0.167366 | 2.858751 | 0.687764 | 0.001240 | 0.001403 | 0.001196 |
| test_time_generator.test | RUN | 0.182182 | 0.565128 | 0.620824 | 0.001258 | 0.001237 | 0.001251 |
| test_time_generator_v1.test | RUN | 0.202785 | 0.625884 | 0.710603 | 0.001602 | 0.001726 | 0.001590 |
| test_time_generator_v1_2.test | RUN | 0.195878 | 0.594573 | 0.652609 | 0.001421 | 0.001522 | 0.001328 |
| test_time_generator_v1_3.test | RUN | 0.215356 | 0.609664 | 0.749315 | 0.003536 | 0.004174 | 0.003519 |
| test_time_generator_v6.test | RUN | 0.197192 | 0.621503 | 0.720420 | 0.001728 | 0.001759 | 0.001586 |
| test_time_generator_v6_2.test | RUN | 0.199281 | 0.595538 | 0.666249 | 0.001397 | 0.001515 | 0.001392 |
| test_time_generator_v6_3.test | RUN | 0.216160 | 0.629727 | 0.747598 | 0.004603 | 0.003300 | 0.004985 |
| test_time_generator_v7.test | RUN | 0.193440 | 0.628563 | 0.695375 | 0.001346 | 0.001540 | 0.001375 |
| test_time_generator_v7_2.test | RUN | 0.178614 | 0.533825 | 0.620756 | 0.001289 | 0.001203 | 0.001095 |
| test_time_generator_v7_3.test | RUN | 0.180732 | 0.709108 | 0.647261 | 0.002545 | 0.002780 | 0.002568 |
| test_serialization.test | RUN | 0.328395 | 1.056394 | 1.185188 | 0.001331 | 0.001189 | 0.001110 |
| test_tagging.test | RUN | 0.181106 | 0.655786 | 0.646750 | 0.001356 | 0.001136 | 0.001063 |
| test_uuid_class.test | RUN | 0.190876 | 0.587623 | 0.676199 | 0.001198 | 0.001156 | 0.001056 |
| test_uuid_in_map.test | RUN | 0.206299 | 0.679194 | 0.750000 | 0.001229 | 0.001071 | 0.001053 |
| test_hash.test | RUN | 0.206327 | 0.611303 | 0.672704 | 0.001197 | 0.001210 | 0.001031 |
| test_hash_value.test | RUN | 0.147093 | 0.415130 | 0.505922 | 0.004159 | 0.004184 | 0.003897 |
| test_std_unordered.test | RUN | 0.195725 | 0.694463 | 0.693533 | 0.001180 | 0.001324 | 0.001057 |
| test_boost_unordered.test | RUN | 0.276199 | 0.880359 | 0.900933 | 0.001179 | 0.001170 | 0.001091 |
| test_detail_md5.test | RUN | 0.129152 | 0.433331 | 0.490164 | 0.001330 | 0.001126 | 0.001067 |
| test_detail_sha1.test | RUN | 0.124618 | 0.555826 | 0.464882 | 0.007892 | 0.008228 | 0.006399 |
| test_detail_endian.test | RUN | 0.096276 | 0.313474 | 0.321626 | 0.001237 | 0.001259 | 0.000981 |
| test_detail_chacha20.test | RUN | 0.108023 | 0.384631 | 0.335641 | 0.001185 | 0.001122 | 0.001050 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.091172 | 0.211017 | 0.274513 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.090657 | 0.212911 | 0.275676 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.156216 | 0.428455 | 0.481570 | 0.001079 | 0.001150 | 0.001040 |
| test_bench_random.test | RUN | 0.175597 | 0.557582 | 0.654470 | 0.015931 | 0.016159 | 0.015881 |
| test_entropy_error.test | RUN | 0.086682 | 0.264606 | 0.303490 | 0.001088 | 0.001257 | 0.001047 |
| test_detail_random_provider.test | RUN | 0.168333 | 0.436247 | 0.575351 | 0.001109 | 0.001186 | 0.001120 |
| test_constants.test | RUN | 0.137347 | 0.406141 | 0.450374 | 0.001086 | 0.001284 | 0.001059 |
| test_uuid_cx.test | COMPILE | 0.075436 | 0.180671 | 0.228537 | — | — | — |
| test_uuid_cx2.test | RUN | 0.145233 | 0.466214 | 0.495039 | 0.001207 | 0.001213 | 0.001049 |
| test_uuid_cx3.test | RUN | 0.124919 | 0.360128 | 0.455992 | 0.001134 | 0.001190 | 0.001045 |
| test_uuid_cx3_no_simd.test | RUN | 0.118380 | 0.338980 | 0.403824 | 0.001007 | 0.001118 | 0.001183 |
| test_hash_value_cx.test | RUN | 0.121357 | 0.324752 | 0.388565 | 0.001065 | 0.001213 | 0.001063 |
| test_string_generator_cx.test | RUN | 0.134373 | 0.410803 | 0.458544 | 0.001312 | 0.001175 | 0.001025 |
| test_string_generator_cx2.test | RUN | 0.177341 | 0.500178 | 0.528115 | 0.000893 | 0.001129 | 0.001018 |
| test_constants_cx.test | RUN | 0.116137 | 0.279350 | 0.378227 | 0.001194 | 0.001200 | 0.001005 |
| test_from_chars_cx.test | RUN | 0.140202 | 0.545482 | 0.511994 | 0.001136 | 0.001252 | 0.001010 |
| test_from_chars_cx2.test | RUN | 0.146101 | 0.684178 | 0.556400 | 0.001351 | 0.000991 | 0.001075 |
| test_to_chars_cx.test | RUN | 0.154145 | 0.625935 | 0.585720 | 0.000901 | 0.001252 | 0.001059 |
| test_uuid_from_string_cx.test | RUN | 0.155744 | 0.635371 | 0.543350 | 0.001073 | 0.000871 | 0.000781 |
| quick.test | RUN | 0.175446 | 0.465053 | 0.554928 | 0.000818 | 0.000828 | 0.000723 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 1.005×, 1.008× | 0.994× |
| clang | 1.000× | 0.994×, 1.006× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000794s | 0.000806s | 0.000801s | byte equality observed |
| test_alignment.test | 10 | 0.000809s | 0.000826s | 0.000797s | byte equality observed |
| test_alignment_2.test | 10 | 0.000827s | 0.000831s | 0.000834s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000762s | 0.000762s | 0.000804s | byte equality observed |
| test_bench_random.test | 2 | 0.015578s | 0.015581s | 0.015548s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000806s | 0.000808s | 0.000778s | byte equality observed |
| test_comparison.test | 10 | 0.000751s | 0.000756s | 0.000775s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000820s | 0.000826s | 0.000788s | byte equality observed |
| test_constants.test | 10 | 0.000812s | 0.000848s | 0.000798s | byte equality observed |
| test_constants_cx.test | 10 | 0.000831s | 0.000784s | 0.000808s | byte equality observed |
| test_data.test | 10 | 0.000815s | 0.000819s | 0.000821s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000847s | 0.000805s | 0.000785s | byte equality observed |
| test_detail_endian.test | 10 | 0.000813s | 0.000798s | 0.000797s | byte equality observed |
| test_detail_md5.test | 10 | 0.000850s | 0.000828s | 0.000832s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000835s | 0.000824s | 0.000790s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005478s | 0.006461s | 0.005677s | byte equality observed |
| test_entropy_error.test | 10 | 0.000761s | 0.000738s | 0.000744s | byte equality observed |
| test_from_chars.test | 10 | 0.000770s | 0.000746s | 0.000776s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000832s | 0.000770s | 0.000842s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000809s | 0.000798s | 0.000807s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000832s | 0.000835s | 0.000811s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000855s | 0.000813s | 0.000802s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000835s | 0.000818s | 0.000808s | byte equality observed |
| test_hash.test | 10 | 0.000842s | 0.000801s | 0.000799s | byte equality observed |
| test_hash_value.test | 6 | 0.003230s | 0.003184s | 0.003146s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000767s | 0.000765s | 0.000775s | byte equality observed |
| test_include1.test | 10 | 0.000362s | 0.000356s | 0.000772s | byte equality observed |
| test_io.test | 10 | 0.000873s | 0.000871s | 0.000883s | byte equality observed |
| test_io_2.test | 10 | 0.000909s | 0.000895s | 0.000927s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000915s | 0.000896s | 0.000916s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000859s | 0.000855s | 0.000871s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000825s | 0.000804s | 0.000804s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000843s | 0.000831s | 0.000837s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000854s | 0.000826s | 0.000821s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000838s | 0.000830s | 0.000844s | byte equality observed |
| test_namespaces.test | 10 | 0.000822s | 0.000838s | 0.000808s | byte equality observed |
| test_nil_generator.test | 10 | 0.000791s | 0.000818s | 0.000794s | byte equality observed |
| test_pragma_pack.test | 8 | 0.000787s | 0.000773s | 0.000780s | byte equality observed |
| test_random_generator.test | 6 | 0.003687s | 0.003677s | 0.003692s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000780s | 0.000747s | 0.000766s | byte equality observed |
| test_serialization.test | 10 | 0.000862s | 0.000860s | 0.000852s | byte equality observed |
| test_std_unordered.test | 10 | 0.000872s | 0.000905s | 0.000865s | byte equality observed |
| test_string_generator.test | 10 | 0.000885s | 0.000889s | 0.000908s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000816s | 0.000837s | 0.000851s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000824s | 0.000831s | 0.000829s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000827s | 0.000821s | 0.000826s | byte equality observed |
| test_tagging.test | 10 | 0.000840s | 0.000863s | 0.000855s | byte equality observed |
| test_time_generator.test | 10 | 0.000849s | 0.000832s | 0.000846s | byte equality observed |
| test_time_generator_v1.test | 8 | 0.001167s | 0.001243s | 0.001249s | byte equality observed |
| test_time_generator_v1_2.test | 9 | 0.001014s | 0.001031s | 0.001067s | byte equality observed |
| test_time_generator_v1_3.test | 4 | 0.004505s | 0.004349s | 0.004335s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001147s | 0.001228s | 0.001260s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001032s | 0.001058s | 0.001041s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004525s | 0.004526s | 0.004331s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001010s | 0.001046s | 0.001046s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000860s | 0.000862s | 0.000859s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002310s | 0.002317s | 0.002289s | byte equality observed |
| test_to_chars.test | 10 | 0.000831s | 0.000821s | 0.000818s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000839s | 0.000820s | 0.000812s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000842s | 0.000811s | 0.000828s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000857s | 0.000830s | 0.000814s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000834s | 0.000816s | 0.000834s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000858s | 0.000864s | 0.000869s | byte equality observed |
| test_uuid.test | 10 | 0.000832s | 0.000841s | 0.000809s | byte equality observed |
| test_uuid_2.test | 10 | 0.000841s | 0.000859s | 0.000829s | byte equality observed |
| test_uuid_3.test | 10 | 0.000809s | 0.000842s | 0.000832s | byte equality observed |
| test_uuid_class.test | 10 | 0.000850s | 0.000841s | 0.000832s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000813s | 0.000831s | 0.000790s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000835s | 0.000862s | 0.000815s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000829s | 0.000842s | 0.000809s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000811s | 0.000828s | 0.000828s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000827s | 0.000832s | 0.000842s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000982s | 0.000986s | 0.001024s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000889s | 0.000893s | 0.000884s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000818s | 0.000817s | 0.000825s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000822s | 0.000831s | 0.000811s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000827s | 0.000827s | 0.000803s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
