# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.488419 | 1.031327 | 1.256528 | 0.000779 | 0.001021 | 0.001910 |
| test_uuid.test | RUN | 0.302747 | 0.831000 | 0.894109 | 0.002570 | 0.002594 | 0.001650 |
| test_uuid_no_simd.test | RUN | 0.285237 | 0.817721 | 0.802454 | 0.002408 | 0.002172 | 0.001775 |
| test_uuid_2.test | RUN | 0.190134 | 0.601960 | 0.589585 | 0.002063 | 0.002067 | 0.001249 |
| test_uuid_3.test | RUN | 0.174165 | 0.457972 | 0.466568 | 0.001955 | 0.002896 | 0.001506 |
| test_alignment.test | RUN | 0.148901 | 0.429017 | 0.420842 | 0.002444 | 0.001848 | 0.002300 |
| test_alignment_2.test | RUN | 0.144655 | 0.399213 | 0.420734 | 0.001892 | 0.001762 | 0.001496 |
| test_attribute_packed.test | RUN | 0.156498 | 0.393938 | 0.414901 | 0.001532 | 0.002409 | 0.001260 |
| test_pragma_pack.test | RUN | 0.150773 | 0.383361 | 0.413653 | 0.001450 | 0.002076 | 0.001181 |
| test_data.test | RUN | 0.162606 | 0.668367 | 0.583590 | 0.001600 | 0.002130 | 0.002358 |
| test_comparison.test | RUN | 0.234632 | 0.772574 | 0.837955 | 0.002113 | 0.002704 | 0.001802 |
| test_comparison_no_simd.test | RUN | 0.231711 | 0.879955 | 0.750960 | 0.002002 | 0.002826 | 0.002275 |
| test_io.test | RUN | 0.322232 | 1.557525 | 1.288346 | 0.001810 | 0.003232 | 0.002040 |
| test_io_no_simd.test | RUN | 0.289127 | 1.530288 | 1.210067 | 0.001372 | 0.002931 | 0.001486 |
| test_io_2.test | RUN | 0.237137 | 1.537686 | 0.905367 | 0.001414 | 0.002243 | 0.002714 |
| test_io_2_no_simd.test | RUN | 0.212241 | 1.467767 | 0.813787 | 0.001635 | 0.002216 | 0.001860 |
| test_to_chars.test | RUN | 0.207573 | 1.061817 | 0.789213 | 0.001504 | 0.002398 | 0.001522 |
| test_to_chars_no_simd.test | RUN | 0.194606 | 0.986307 | 0.756834 | 0.001851 | 0.002380 | 0.002136 |
| test_to_chars_2.test | RUN | 0.241850 | 1.813739 | 0.935452 | 0.002072 | 0.002468 | 0.001333 |
| test_to_chars_2_no_simd.test | RUN | 0.256612 | 1.891421 | 0.846927 | 0.001629 | 0.003566 | 0.002438 |
| test_to_chars_3.test | RUN | 0.165467 | 0.654942 | 0.579084 | 0.001885 | 0.002370 | 0.002232 |
| test_from_chars.test | RUN | 0.196956 | 0.939594 | 0.679872 | 0.001511 | 0.002222 | 0.002198 |
| test_from_chars_no_simd.test | RUN | 0.152530 | 0.741097 | 0.551486 | 0.001538 | 0.002598 | 0.001543 |
| test_from_chars_2.test | RUN | 0.187535 | 0.861931 | 0.658989 | 0.001266 | 0.002201 | 0.001443 |
| test_from_chars_2_no_simd.test | RUN | 0.155378 | 0.666032 | 0.531509 | 0.001359 | 0.002350 | 0.001546 |
| test_uuid_from_string.test | RUN | 0.200370 | 1.002373 | 0.826307 | 0.001370 | 0.002583 | 0.001757 |
| test_uuid_from_string_2.test | RUN | 0.175311 | 0.881980 | 0.682515 | 0.001262 | 0.002163 | 0.001758 |
| test_uuid_from_string_3.test | RUN | 0.179168 | 0.874610 | 0.696387 | 0.001272 | 0.002035 | 0.001560 |
| test_uuid_clock.test | RUN | 0.110759 | 0.371324 | 0.429381 | 0.001318 | 0.002346 | 0.001562 |
| test_nil_generator.test | RUN | 0.139860 | 0.415561 | 0.465084 | 0.002170 | 0.002370 | 0.001474 |
| test_string_generator.test | RUN | 0.182865 | 0.691087 | 0.627785 | 0.001971 | 0.001813 | 0.001649 |
| test_string_generator_2.test | RUN | 0.220520 | 0.952931 | 0.706463 | 0.001621 | 0.001829 | 0.001476 |
| test_random_generator.test | RUN | 0.313904 | 1.804643 | 1.051858 | 0.004500 | 0.005645 | 0.004321 |
| test_random_generator_2.test | RUN | 0.239288 | 0.698161 | 0.801053 | 0.001670 | 0.002274 | 0.002821 |
| test_name_generator.test | RUN | 0.206919 | 3.143794 | 0.962857 | 0.001320 | 0.002074 | 0.002164 |
| test_namespaces.test | RUN | 0.176262 | 0.498375 | 0.787558 | 0.001256 | 0.002296 | 0.001228 |
| test_name_generator_md5.test | RUN | 0.203134 | 1.267487 | 1.308837 | 0.003180 | 0.011822 | 0.001335 |
| test_name_generator_sha1.test | RUN | 0.193273 | 4.086233 | 0.730736 | 0.002049 | 0.001693 | 0.001240 |
| test_time_generator.test | RUN | 0.233518 | 1.414310 | 0.686992 | 0.001563 | 0.002616 | 0.001109 |
| test_time_generator_v1.test | RUN | 0.286436 | 0.839232 | 0.772367 | 0.002144 | 0.003076 | 0.001804 |
| test_time_generator_v1_2.test | RUN | 0.267041 | 0.782260 | 0.743492 | 0.002130 | 0.002774 | 0.001722 |
| test_time_generator_v1_3.test | RUN | 0.288471 | 0.815312 | 0.787647 | 0.004976 | 0.004582 | 0.003831 |
| test_time_generator_v6.test | RUN | 0.259213 | 0.808977 | 0.757062 | 0.003090 | 0.002838 | 0.001908 |
| test_time_generator_v6_2.test | RUN | 0.260387 | 0.759278 | 0.718240 | 0.002731 | 0.002944 | 0.001533 |
| test_time_generator_v6_3.test | RUN | 0.308354 | 0.851218 | 0.807709 | 0.004191 | 0.005237 | 0.004960 |
| test_time_generator_v7.test | RUN | 0.265154 | 0.842113 | 0.732212 | 0.001754 | 0.002776 | 0.001623 |
| test_time_generator_v7_2.test | RUN | 0.237013 | 0.720156 | 0.675756 | 0.001556 | 0.002572 | 0.001552 |
| test_time_generator_v7_3.test | RUN | 0.229720 | 0.918070 | 0.688499 | 0.003853 | 0.003852 | 0.002911 |
| test_serialization.test | RUN | 0.434991 | 1.364107 | 1.276484 | 0.002974 | 0.002898 | 0.001462 |
| test_tagging.test | RUN | 0.262891 | 0.865291 | 0.697214 | 0.001950 | 0.001693 | 0.001445 |
| test_uuid_class.test | RUN | 0.269656 | 0.787182 | 0.720364 | 0.002230 | 0.001847 | 0.001405 |
| test_uuid_in_map.test | RUN | 0.308863 | 0.938290 | 0.803748 | 0.001669 | 0.002426 | 0.001691 |
| test_hash.test | RUN | 0.311388 | 0.851071 | 0.748312 | 0.002260 | 0.003079 | 0.001474 |
| test_hash_value.test | RUN | 0.229403 | 0.599473 | 0.551083 | 0.005713 | 0.005643 | 0.004687 |
| test_std_unordered.test | RUN | 0.298663 | 0.932730 | 0.763501 | 0.001914 | 0.002730 | 0.001592 |
| test_boost_unordered.test | RUN | 0.426138 | 1.207855 | 1.003473 | 0.001518 | 0.002335 | 0.001734 |
| test_detail_md5.test | RUN | 0.180551 | 0.573680 | 0.552166 | 0.002100 | 0.003090 | 0.001645 |
| test_detail_sha1.test | RUN | 0.168854 | 0.736188 | 0.515529 | 0.010012 | 0.010018 | 0.006598 |
| test_detail_endian.test | RUN | 0.132403 | 0.430519 | 0.400320 | 0.001956 | 0.002583 | 0.001591 |
| test_detail_chacha20.test | RUN | 0.149868 | 0.566239 | 0.398936 | 0.001762 | 0.002696 | 0.001983 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.128823 | 0.349374 | 0.306797 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.124677 | 0.316566 | 0.312231 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.216324 | 0.637109 | 0.598871 | 0.002130 | 0.003280 | 0.002574 |
| test_bench_random.test | RUN | 0.253066 | 0.811071 | 0.796860 | 0.017676 | 0.018610 | 0.016563 |
| test_entropy_error.test | RUN | 0.121889 | 0.362926 | 0.378193 | 0.001731 | 0.002737 | 0.001134 |
| test_detail_random_provider.test | RUN | 0.241344 | 0.634513 | 0.683920 | 0.001889 | 0.002848 | 0.001670 |
| test_constants.test | RUN | 0.190310 | 0.569695 | 0.528491 | 0.001379 | 0.003980 | 0.001810 |
| test_uuid_cx.test | COMPILE | 0.108775 | 0.266267 | 0.257335 | — | — | — |
| test_uuid_cx2.test | RUN | 0.195143 | 0.651489 | 0.555955 | 0.001976 | 0.002368 | 0.001420 |
| test_uuid_cx3.test | RUN | 0.155649 | 0.509654 | 0.498338 | 0.001651 | 0.002240 | 0.001283 |
| test_uuid_cx3_no_simd.test | RUN | 0.147193 | 0.456620 | 0.433739 | 0.001751 | 0.002076 | 0.001545 |
| test_hash_value_cx.test | RUN | 0.154683 | 0.438802 | 0.438866 | 0.001453 | 0.002634 | 0.001444 |
| test_string_generator_cx.test | RUN | 0.175361 | 0.542374 | 0.512622 | 0.001934 | 0.001868 | 0.001451 |
| test_string_generator_cx2.test | RUN | 0.231427 | 0.653613 | 0.576549 | 0.001508 | 0.001772 | 0.001244 |
| test_constants_cx.test | RUN | 0.168938 | 0.368201 | 0.405293 | 0.002130 | 0.002344 | 0.001149 |
| test_from_chars_cx.test | RUN | 0.197629 | 0.692009 | 0.550924 | 0.001207 | 0.002953 | 0.001562 |
| test_from_chars_cx2.test | RUN | 0.182208 | 0.838956 | 0.598517 | 0.002684 | 0.001994 | 0.001884 |
| test_to_chars_cx.test | RUN | 0.201225 | 0.792120 | 0.656235 | 0.001914 | 0.002029 | 0.001425 |
| test_uuid_from_string_cx.test | RUN | 0.202297 | 0.786678 | 0.642890 | 0.001448 | 0.001425 | 0.001272 |
| quick.test | RUN | 0.232123 | 0.641534 | 0.623404 | 0.001258 | 0.001123 | 0.000932 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.035× | 1.025×, 1.046× | 1.024× |
| clang | 0.991× | 0.978×, 1.005× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000868s | 0.000901s | 0.000815s | byte equality observed |
| test_alignment.test | 10 | 0.000866s | 0.000908s | 0.000836s | byte equality observed |
| test_alignment_2.test | 10 | 0.000840s | 0.000949s | 0.000842s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000785s | 0.000866s | 0.000771s | byte equality observed |
| test_bench_random.test | 2 | 0.016146s | 0.016301s | 0.016000s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000860s | 0.000882s | 0.000806s | byte equality observed |
| test_comparison.test | 10 | 0.000804s | 0.000849s | 0.000761s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000884s | 0.000988s | 0.000836s | byte equality observed |
| test_constants.test | 10 | 0.000877s | 0.000972s | 0.000797s | byte equality observed |
| test_constants_cx.test | 10 | 0.000813s | 0.000875s | 0.000814s | byte equality observed |
| test_data.test | 10 | 0.000844s | 0.000926s | 0.000847s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000867s | 0.000914s | 0.000851s | byte equality observed |
| test_detail_endian.test | 10 | 0.000838s | 0.000906s | 0.000840s | byte equality observed |
| test_detail_md5.test | 10 | 0.000880s | 0.000914s | 0.000846s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000901s | 0.000921s | 0.000850s | byte equality observed |
| test_detail_sha1.test | 3 | 0.005903s | 0.007170s | 0.005871s | byte equality observed |
| test_entropy_error.test | 10 | 0.000790s | 0.000842s | 0.000757s | byte equality observed |
| test_from_chars.test | 10 | 0.000820s | 0.000861s | 0.000783s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000870s | 0.000946s | 0.000816s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000849s | 0.000950s | 0.000817s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000823s | 0.000932s | 0.000825s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000858s | 0.000921s | 0.000847s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000847s | 0.000933s | 0.000841s | byte equality observed |
| test_hash.test | 10 | 0.000826s | 0.000882s | 0.000828s | byte equality observed |
| test_hash_value.test | 6 | 0.003262s | 0.003374s | 0.003189s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000781s | 0.000860s | 0.000777s | byte equality observed |
| test_include1.test | 10 | 0.000368s | 0.000412s | 0.000782s | byte equality observed |
| test_io.test | 10 | 0.000904s | 0.000989s | 0.000883s | byte equality observed |
| test_io_2.test | 10 | 0.000944s | 0.001032s | 0.000892s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000949s | 0.000987s | 0.000912s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000902s | 0.000963s | 0.000886s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000841s | 0.000894s | 0.000821s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000874s | 0.000933s | 0.000807s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000893s | 0.000945s | 0.000848s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000902s | 0.000899s | 0.000851s | byte equality observed |
| test_namespaces.test | 10 | 0.000877s | 0.000886s | 0.000809s | byte equality observed |
| test_nil_generator.test | 10 | 0.000875s | 0.000900s | 0.000801s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000788s | 0.000827s | 0.000787s | byte equality observed |
| test_random_generator.test | 5 | 0.003872s | 0.003944s | 0.003750s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000783s | 0.000845s | 0.000772s | byte equality observed |
| test_serialization.test | 10 | 0.000910s | 0.001000s | 0.000881s | byte equality observed |
| test_std_unordered.test | 10 | 0.000904s | 0.000994s | 0.000857s | byte equality observed |
| test_string_generator.test | 10 | 0.000901s | 0.000984s | 0.000874s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000879s | 0.000924s | 0.000855s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000856s | 0.000915s | 0.000852s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000872s | 0.000919s | 0.000819s | byte equality observed |
| test_tagging.test | 10 | 0.000876s | 0.000919s | 0.000839s | byte equality observed |
| test_time_generator.test | 10 | 0.000885s | 0.000914s | 0.000840s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001170s | 0.001336s | 0.001261s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001046s | 0.001134s | 0.001036s | byte equality observed |
| test_time_generator_v1_3.test | 4 | 0.004483s | 0.004343s | 0.005046s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001240s | 0.001401s | 0.001281s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001112s | 0.001238s | 0.001068s | byte equality observed |
| test_time_generator_v6_3.test | 5 | 0.004613s | 0.004339s | 0.004572s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001072s | 0.001201s | 0.001083s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000922s | 0.000974s | 0.000861s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002369s | 0.002480s | 0.002351s | byte equality observed |
| test_to_chars.test | 10 | 0.000859s | 0.000937s | 0.000825s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000825s | 0.000913s | 0.000823s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000869s | 0.000925s | 0.000869s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000853s | 0.000937s | 0.000861s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000867s | 0.000918s | 0.000838s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000910s | 0.000973s | 0.000876s | byte equality observed |
| test_uuid.test | 10 | 0.000856s | 0.000900s | 0.000865s | byte equality observed |
| test_uuid_2.test | 10 | 0.000860s | 0.000924s | 0.000829s | byte equality observed |
| test_uuid_3.test | 10 | 0.000834s | 0.000891s | 0.000821s | byte equality observed |
| test_uuid_class.test | 10 | 0.000856s | 0.000914s | 0.000824s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000835s | 0.000896s | 0.000811s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000856s | 0.000900s | 0.000840s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000852s | 0.000879s | 0.000825s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000855s | 0.000914s | 0.000803s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000876s | 0.000936s | 0.000857s | byte equality observed |
| test_uuid_from_string_2.test | 9 | 0.001039s | 0.001099s | 0.001010s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000901s | 0.001023s | 0.000873s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000870s | 0.000959s | 0.000799s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000884s | 0.000971s | 0.000819s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000871s | 0.000985s | 0.000786s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
