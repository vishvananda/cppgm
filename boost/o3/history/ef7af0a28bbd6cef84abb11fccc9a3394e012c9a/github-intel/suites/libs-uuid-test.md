# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.344846 | 0.804233 | 1.095148 | 0.000553 | 0.000612 | 0.001226 |
| test_uuid.test | RUN | 0.209114 | 0.670182 | 0.790010 | 0.001250 | 0.001402 | 0.001472 |
| test_uuid_no_simd.test | RUN | 0.215578 | 0.652729 | 0.705582 | 0.001346 | 0.001164 | 0.001230 |
| test_uuid_2.test | RUN | 0.154164 | 0.485824 | 0.524082 | 0.001262 | 0.001674 | 0.001282 |
| test_uuid_3.test | RUN | 0.126658 | 0.338846 | 0.420427 | 0.001236 | 0.001441 | 0.001101 |
| test_alignment.test | RUN | 0.117424 | 0.269121 | 0.362738 | 0.001151 | 0.001148 | 0.001232 |
| test_alignment_2.test | RUN | 0.116312 | 0.301603 | 0.380781 | 0.001198 | 0.001362 | 0.001245 |
| test_attribute_packed.test | RUN | 0.120112 | 0.295258 | 0.366554 | 0.001155 | 0.001407 | 0.001223 |
| test_pragma_pack.test | RUN | 0.117914 | 0.303962 | 0.373472 | 0.001397 | 0.001223 | 0.001116 |
| test_data.test | RUN | 0.139462 | 0.501118 | 0.538731 | 0.001298 | 0.001155 | 0.001437 |
| test_comparison.test | RUN | 0.198230 | 0.657180 | 0.736266 | 0.001416 | 0.001566 | 0.001421 |
| test_comparison_no_simd.test | RUN | 0.198321 | 0.745631 | 0.667441 | 0.001288 | 0.001347 | 0.001381 |
| test_io.test | RUN | 0.262853 | 1.277844 | 1.106411 | 0.001338 | 0.001619 | 0.001587 |
| test_io_no_simd.test | RUN | 0.255245 | 1.257811 | 1.064865 | 0.001264 | 0.001730 | 0.001348 |
| test_io_2.test | RUN | 0.207446 | 1.292000 | 0.781491 | 0.001490 | 0.001356 | 0.001303 |
| test_io_2_no_simd.test | RUN | 0.185805 | 1.241210 | 0.715732 | 0.001506 | 0.001369 | 0.001490 |
| test_to_chars.test | RUN | 0.185925 | 0.833552 | 0.733879 | 0.001511 | 0.001574 | 0.001296 |
| test_to_chars_no_simd.test | RUN | 0.182095 | 0.828287 | 0.698616 | 0.001459 | 0.001578 | 0.001580 |
| test_to_chars_2.test | RUN | 0.225619 | 1.517863 | 0.866355 | 0.001456 | 0.001464 | 0.001294 |
| test_to_chars_2_no_simd.test | RUN | 0.240581 | 1.608794 | 0.789086 | 0.001265 | 0.001322 | 0.001389 |
| test_to_chars_3.test | RUN | 0.151016 | 0.532815 | 0.520662 | 0.001226 | 0.001520 | 0.001280 |
| test_from_chars.test | RUN | 0.165040 | 0.764159 | 0.598682 | 0.001280 | 0.001402 | 0.001291 |
| test_from_chars_no_simd.test | RUN | 0.137070 | 0.607322 | 0.492915 | 0.001276 | 0.001332 | 0.001442 |
| test_from_chars_2.test | RUN | 0.164222 | 0.713775 | 0.582767 | 0.001232 | 0.001451 | 0.001219 |
| test_from_chars_2_no_simd.test | RUN | 0.131551 | 0.538886 | 0.475845 | 0.001200 | 0.001424 | 0.001146 |
| test_uuid_from_string.test | RUN | 0.195119 | 0.792589 | 0.709725 | 0.001704 | 0.001391 | 0.001168 |
| test_uuid_from_string_2.test | RUN | 0.172732 | 0.717273 | 0.604519 | 0.001676 | 0.001398 | 0.001700 |
| test_uuid_from_string_3.test | RUN | 0.171534 | 0.717841 | 0.621930 | 0.001323 | 0.001609 | 0.001411 |
| test_uuid_clock.test | RUN | 0.106247 | 0.288511 | 0.364766 | 0.001340 | 0.001464 | 0.001259 |
| test_nil_generator.test | RUN | 0.126736 | 0.332147 | 0.427382 | 0.001461 | 0.001198 | 0.001297 |
| test_string_generator.test | RUN | 0.167773 | 0.560073 | 0.602851 | 0.001507 | 0.001519 | 0.001556 |
| test_string_generator_2.test | RUN | 0.210898 | 0.802042 | 0.667819 | 0.001162 | 0.001248 | 0.001356 |
| test_random_generator.test | RUN | 0.284275 | 1.543703 | 1.015476 | 0.004396 | 0.004346 | 0.004464 |
| test_random_generator_2.test | RUN | 0.199462 | 0.591126 | 0.676337 | 0.001293 | 0.001282 | 0.001163 |
| test_name_generator.test | RUN | 0.178231 | 2.018390 | 0.735493 | 0.001220 | 0.001426 | 0.001308 |
| test_namespaces.test | RUN | 0.150547 | 0.419105 | 0.487153 | 0.001142 | 0.001348 | 0.001329 |
| test_name_generator_md5.test | RUN | 0.184718 | 0.947171 | 0.718049 | 0.001287 | 0.001486 | 0.001326 |
| test_name_generator_sha1.test | RUN | 0.176549 | 2.973284 | 0.696571 | 0.001396 | 0.001658 | 0.001399 |
| test_time_generator.test | RUN | 0.183561 | 0.589128 | 0.660018 | 0.001279 | 0.001468 | 0.001192 |
| test_time_generator_v1.test | RUN | 0.205512 | 0.655485 | 0.738940 | 0.001588 | 0.002031 | 0.002000 |
| test_time_generator_v1_2.test | RUN | 0.203397 | 0.606915 | 0.695810 | 0.001531 | 0.001839 | 0.001682 |
| test_time_generator_v1_3.test | RUN | 0.222001 | 0.647022 | 0.775328 | 0.003370 | 0.003618 | 0.003820 |
| test_time_generator_v6.test | RUN | 0.210407 | 0.650534 | 0.741940 | 0.001749 | 0.002044 | 0.001789 |
| test_time_generator_v6_2.test | RUN | 0.200557 | 0.616060 | 0.711682 | 0.001362 | 0.001716 | 0.001659 |
| test_time_generator_v6_3.test | RUN | 0.226384 | 0.650747 | 0.786187 | 0.004318 | 0.004245 | 0.003976 |
| test_time_generator_v7.test | RUN | 0.198317 | 0.652495 | 0.720585 | 0.001412 | 0.001614 | 0.001574 |
| test_time_generator_v7_2.test | RUN | 0.183889 | 0.572961 | 0.651103 | 0.001297 | 0.001380 | 0.001525 |
| test_time_generator_v7_3.test | RUN | 0.185925 | 0.725540 | 0.674386 | 0.002581 | 0.003145 | 0.002968 |
| test_serialization.test | RUN | 0.337740 | 1.115025 | 1.228824 | 0.001512 | 0.001406 | 0.001470 |
| test_tagging.test | RUN | 0.192911 | 0.685136 | 0.671994 | 0.001309 | 0.001340 | 0.001243 |
| test_uuid_class.test | RUN | 0.196900 | 0.606080 | 0.704073 | 0.001306 | 0.001275 | 0.001254 |
| test_uuid_in_map.test | RUN | 0.217694 | 0.701003 | 0.771152 | 0.001234 | 0.001346 | 0.001375 |
| test_hash.test | RUN | 0.217401 | 0.629461 | 0.714510 | 0.001398 | 0.001359 | 0.001346 |
| test_hash_value.test | RUN | 0.163080 | 0.435028 | 0.518511 | 0.004234 | 0.004112 | 0.004425 |
| test_std_unordered.test | RUN | 0.205026 | 0.716196 | 0.738673 | 0.001423 | 0.001503 | 0.001513 |
| test_boost_unordered.test | RUN | 0.283418 | 0.916532 | 0.951773 | 0.001388 | 0.001517 | 0.001366 |
| test_detail_md5.test | RUN | 0.140672 | 0.439707 | 0.514540 | 0.001198 | 0.001225 | 0.001511 |
| test_detail_sha1.test | RUN | 0.131658 | 0.567340 | 0.474814 | 0.008790 | 0.007956 | 0.006960 |
| test_detail_endian.test | RUN | 0.097591 | 0.328881 | 0.348800 | 0.001159 | 0.001291 | 0.001413 |
| test_detail_chacha20.test | RUN | 0.108477 | 0.396673 | 0.358784 | 0.001196 | 0.001292 | 0.001232 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.094257 | 0.222112 | 0.280357 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.095382 | 0.221118 | 0.282680 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.164250 | 0.443746 | 0.517805 | 0.001330 | 0.001260 | 0.001202 |
| test_bench_random.test | RUN | 0.184540 | 0.587656 | 0.687029 | 0.016700 | 0.016834 | 0.016350 |
| test_entropy_error.test | RUN | 0.091399 | 0.266474 | 0.316560 | 0.001313 | 0.001405 | 0.001249 |
| test_detail_random_provider.test | RUN | 0.176135 | 0.451575 | 0.601132 | 0.001261 | 0.001427 | 0.001562 |
| test_constants.test | RUN | 0.139652 | 0.424178 | 0.485347 | 0.001151 | 0.001497 | 0.001181 |
| test_uuid_cx.test | COMPILE | 0.081158 | 0.194714 | 0.250427 | — | — | — |
| test_uuid_cx2.test | RUN | 0.152722 | 0.488742 | 0.536601 | 0.001293 | 0.001455 | 0.001391 |
| test_uuid_cx3.test | RUN | 0.128555 | 0.373784 | 0.463421 | 0.001241 | 0.001269 | 0.001183 |
| test_uuid_cx3_no_simd.test | RUN | 0.125524 | 0.354701 | 0.418963 | 0.001160 | 0.001136 | 0.001453 |
| test_hash_value_cx.test | RUN | 0.125640 | 0.334988 | 0.417032 | 0.001112 | 0.001503 | 0.001112 |
| test_string_generator_cx.test | RUN | 0.145532 | 0.429081 | 0.483918 | 0.001284 | 0.001202 | 0.001295 |
| test_string_generator_cx2.test | RUN | 0.183609 | 0.518481 | 0.560520 | 0.001238 | 0.001417 | 0.001167 |
| test_constants_cx.test | RUN | 0.115560 | 0.293276 | 0.384536 | 0.001108 | 0.001449 | 0.001164 |
| test_from_chars_cx.test | RUN | 0.150583 | 0.565389 | 0.521032 | 0.001144 | 0.001616 | 0.001050 |
| test_from_chars_cx2.test | RUN | 0.157732 | 0.702095 | 0.583774 | 0.001256 | 0.001424 | 0.001209 |
| test_to_chars_cx.test | RUN | 0.159127 | 0.651199 | 0.616308 | 0.001412 | 0.001460 | 0.000967 |
| test_uuid_from_string_cx.test | RUN | 0.164768 | 0.665940 | 0.609781 | 0.000870 | 0.001004 | 0.000930 |
| quick.test | RUN | 0.184098 | 0.504965 | 0.602382 | 0.000861 | 0.000993 | 0.000842 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 1.011×, 1.003× | 0.999× |
| clang | 1.001× | 1.009×, 0.994× | 0.994× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000809s | 0.000827s | 0.000796s | byte equality observed |
| test_alignment.test | 10 | 0.000815s | 0.000788s | 0.000823s | byte equality observed |
| test_alignment_2.test | 10 | 0.000828s | 0.000807s | 0.000809s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000744s | 0.000767s | 0.000754s | byte equality observed |
| test_bench_random.test | 2 | 0.016011s | 0.016024s | 0.015990s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000805s | 0.000799s | 0.000806s | byte equality observed |
| test_comparison.test | 10 | 0.000766s | 0.000764s | 0.000755s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000826s | 0.000818s | 0.000829s | byte equality observed |
| test_constants.test | 10 | 0.000817s | 0.000829s | 0.000849s | byte equality observed |
| test_constants_cx.test | 10 | 0.000802s | 0.000790s | 0.000773s | byte equality observed |
| test_data.test | 10 | 0.000808s | 0.000792s | 0.000806s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000825s | 0.000846s | 0.000794s | byte equality observed |
| test_detail_endian.test | 10 | 0.000812s | 0.000859s | 0.000815s | byte equality observed |
| test_detail_md5.test | 10 | 0.000854s | 0.000857s | 0.000825s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000822s | 0.000820s | 0.000841s | byte equality observed |
| test_detail_sha1.test | 3 | 0.005672s | 0.006369s | 0.005673s | byte equality observed |
| test_entropy_error.test | 10 | 0.000759s | 0.000785s | 0.000746s | byte equality observed |
| test_from_chars.test | 10 | 0.000787s | 0.000781s | 0.000773s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000824s | 0.000807s | 0.000812s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000835s | 0.000823s | 0.000835s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000823s | 0.000794s | 0.000828s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000835s | 0.000836s | 0.000804s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000830s | 0.000814s | 0.000834s | byte equality observed |
| test_hash.test | 10 | 0.000816s | 0.000796s | 0.000815s | byte equality observed |
| test_hash_value.test | 6 | 0.003238s | 0.003197s | 0.003192s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000764s | 0.000767s | 0.000775s | byte equality observed |
| test_include1.test | 10 | 0.000359s | 0.000359s | 0.000760s | byte equality observed |
| test_io.test | 10 | 0.000882s | 0.000872s | 0.000886s | byte equality observed |
| test_io_2.test | 10 | 0.000892s | 0.000893s | 0.000896s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000902s | 0.000926s | 0.000892s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000854s | 0.000877s | 0.000887s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000810s | 0.000825s | 0.000840s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000831s | 0.000860s | 0.000817s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000848s | 0.000846s | 0.000812s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000842s | 0.000884s | 0.000830s | byte equality observed |
| test_namespaces.test | 10 | 0.000812s | 0.000822s | 0.000795s | byte equality observed |
| test_nil_generator.test | 10 | 0.000814s | 0.000828s | 0.000811s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000784s | 0.000758s | 0.000789s | byte equality observed |
| test_random_generator.test | 5 | 0.003787s | 0.003791s | 0.003765s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000778s | 0.000750s | 0.000756s | byte equality observed |
| test_serialization.test | 10 | 0.000920s | 0.000868s | 0.000894s | byte equality observed |
| test_std_unordered.test | 10 | 0.000903s | 0.000883s | 0.000901s | byte equality observed |
| test_string_generator.test | 10 | 0.000892s | 0.000894s | 0.000890s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000857s | 0.000825s | 0.000817s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000829s | 0.000832s | 0.000825s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000826s | 0.000828s | 0.000818s | byte equality observed |
| test_tagging.test | 10 | 0.000841s | 0.000835s | 0.000854s | byte equality observed |
| test_time_generator.test | 10 | 0.000866s | 0.000846s | 0.000856s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001142s | 0.001237s | 0.001253s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001015s | 0.001037s | 0.001056s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004367s | 0.004310s | 0.004573s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001177s | 0.001245s | 0.001267s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001032s | 0.001066s | 0.001080s | byte equality observed |
| test_time_generator_v6_3.test | 5 | 0.004728s | 0.004712s | 0.004695s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001007s | 0.001071s | 0.001057s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000877s | 0.000885s | 0.000862s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002330s | 0.002332s | 0.002337s | byte equality observed |
| test_to_chars.test | 10 | 0.000838s | 0.000826s | 0.000828s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000823s | 0.000816s | 0.000801s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000864s | 0.000863s | 0.000824s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000839s | 0.000821s | 0.000801s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000828s | 0.000858s | 0.000818s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000873s | 0.000881s | 0.000839s | byte equality observed |
| test_uuid.test | 10 | 0.000808s | 0.000839s | 0.000810s | byte equality observed |
| test_uuid_2.test | 10 | 0.000825s | 0.000809s | 0.000804s | byte equality observed |
| test_uuid_3.test | 10 | 0.000802s | 0.000838s | 0.000804s | byte equality observed |
| test_uuid_class.test | 10 | 0.000831s | 0.000865s | 0.000829s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000823s | 0.000806s | 0.000808s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000819s | 0.000826s | 0.000869s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000840s | 0.000792s | 0.000870s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000818s | 0.000813s | 0.000809s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000827s | 0.000826s | 0.000823s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000979s | 0.000960s | 0.001016s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000895s | 0.000873s | 0.000884s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000832s | 0.000808s | 0.000818s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000852s | 0.000817s | 0.000799s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000815s | 0.000806s | 0.000803s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
