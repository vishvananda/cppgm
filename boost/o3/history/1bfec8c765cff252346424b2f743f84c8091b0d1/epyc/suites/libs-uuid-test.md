# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.325552 | 0.726134 | 1.050181 | 0.000722 | 0.000703 | 0.001887 |
| test_uuid.test | RUN | 0.209607 | 0.623907 | 0.768768 | 0.001752 | 0.001913 | 0.002002 |
| test_uuid_no_simd.test | RUN | 0.194119 | 0.587156 | 0.677370 | 0.001773 | 0.001387 | 0.001697 |
| test_uuid_2.test | RUN | 0.146588 | 0.471689 | 0.513862 | 0.001560 | 0.001748 | 0.001700 |
| test_uuid_3.test | RUN | 0.120986 | 0.339564 | 0.394166 | 0.001749 | 0.001844 | 0.001610 |
| test_alignment.test | RUN | 0.110795 | 0.266448 | 0.357713 | 0.001442 | 0.001575 | 0.001962 |
| test_alignment_2.test | RUN | 0.115778 | 0.261832 | 0.375288 | 0.001394 | 0.001475 | 0.001774 |
| test_attribute_packed.test | RUN | 0.116011 | 0.274490 | 0.362909 | 0.001704 | 0.001614 | 0.001447 |
| test_pragma_pack.test | RUN | 0.119897 | 0.272357 | 0.362063 | 0.001675 | 0.001727 | 0.001768 |
| test_data.test | RUN | 0.139802 | 0.487751 | 0.511050 | 0.001373 | 0.001603 | 0.001931 |
| test_comparison.test | RUN | 0.189475 | 0.578766 | 0.720862 | 0.001588 | 0.001888 | 0.001656 |
| test_comparison_no_simd.test | RUN | 0.189443 | 0.675379 | 0.661301 | 0.001590 | 0.001429 | 0.001816 |
| test_io.test | RUN | 0.241861 | 1.139303 | 1.140089 | 0.002168 | 0.001943 | 0.002015 |
| test_io_no_simd.test | RUN | 0.236297 | 1.073994 | 1.035803 | 0.001438 | 0.001724 | 0.001920 |
| test_io_2.test | RUN | 0.190337 | 1.088726 | 0.769084 | 0.002056 | 0.001680 | 0.001912 |
| test_io_2_no_simd.test | RUN | 0.179445 | 1.021753 | 0.706892 | 0.001625 | 0.001686 | 0.001716 |
| test_to_chars.test | RUN | 0.178564 | 0.686045 | 0.713338 | 0.001720 | 0.001848 | 0.002110 |
| test_to_chars_no_simd.test | RUN | 0.164506 | 0.691836 | 0.697576 | 0.001686 | 0.001572 | 0.001974 |
| test_to_chars_2.test | RUN | 0.200939 | 1.273019 | 0.870252 | 0.001838 | 0.001656 | 0.001524 |
| test_to_chars_2_no_simd.test | RUN | 0.206256 | 1.344072 | 0.792711 | 0.001700 | 0.001558 | 0.001859 |
| test_to_chars_3.test | RUN | 0.139316 | 0.461703 | 0.494977 | 0.001356 | 0.001570 | 0.001641 |
| test_from_chars.test | RUN | 0.158619 | 0.652293 | 0.570677 | 0.001574 | 0.001413 | 0.001874 |
| test_from_chars_no_simd.test | RUN | 0.127569 | 0.524373 | 0.490561 | 0.001502 | 0.001407 | 0.001518 |
| test_from_chars_2.test | RUN | 0.149363 | 0.608963 | 0.564090 | 0.001479 | 0.001598 | 0.001762 |
| test_from_chars_2_no_simd.test | RUN | 0.121217 | 0.462151 | 0.443034 | 0.001251 | 0.001715 | 0.001632 |
| test_uuid_from_string.test | RUN | 0.177464 | 0.727060 | 0.657193 | 0.001571 | 0.001479 | 0.001439 |
| test_uuid_from_string_2.test | RUN | 0.152423 | 0.659886 | 0.560440 | 0.001611 | 0.001960 | 0.001780 |
| test_uuid_from_string_3.test | RUN | 0.157024 | 0.632392 | 0.589206 | 0.001435 | 0.001644 | 0.001951 |
| test_uuid_clock.test | RUN | 0.101283 | 0.257329 | 0.345243 | 0.001360 | 0.001684 | 0.001664 |
| test_nil_generator.test | RUN | 0.119146 | 0.303847 | 0.390352 | 0.001485 | 0.001773 | 0.001728 |
| test_string_generator.test | RUN | 0.151455 | 0.501024 | 0.535864 | 0.001895 | 0.001905 | 0.002014 |
| test_string_generator_2.test | RUN | 0.187417 | 0.735204 | 0.662515 | 0.001472 | 0.001548 | 0.001843 |
| test_random_generator.test | RUN | 0.261106 | 1.376325 | 0.958644 | 0.059184 | 0.058473 | 0.059233 |
| test_random_generator_2.test | RUN | 0.185155 | 0.562190 | 0.606620 | 0.001330 | 0.001719 | 0.001982 |
| test_name_generator.test | RUN | 0.165062 | 1.761544 | 0.666368 | 0.001437 | 0.001898 | 0.001856 |
| test_namespaces.test | RUN | 0.134755 | 0.373357 | 0.399736 | 0.001420 | 0.001465 | 0.001453 |
| test_name_generator_md5.test | RUN | 0.174714 | 0.829104 | 0.638690 | 0.001638 | 0.001778 | 0.001825 |
| test_name_generator_sha1.test | RUN | 0.163593 | 2.496751 | 0.637499 | 0.001521 | 0.001617 | 0.001748 |
| test_time_generator.test | RUN | 0.185138 | 0.540119 | 0.593682 | 0.001582 | 0.001895 | 0.001510 |
| test_time_generator_v1.test | RUN | 0.200586 | 0.590741 | 0.679286 | 0.001578 | 0.002254 | 0.002384 |
| test_time_generator_v1_2.test | RUN | 0.192557 | 0.554748 | 0.658366 | 0.001597 | 0.002076 | 0.002082 |
| test_time_generator_v1_3.test | RUN | 0.217848 | 0.578418 | 0.743591 | 0.003988 | 0.003384 | 0.003543 |
| test_time_generator_v6.test | RUN | 0.203835 | 0.586934 | 0.708452 | 0.001588 | 0.002154 | 0.002254 |
| test_time_generator_v6_2.test | RUN | 0.193769 | 0.537896 | 0.656185 | 0.001756 | 0.002045 | 0.002026 |
| test_time_generator_v6_3.test | RUN | 0.224856 | 0.594862 | 0.705961 | 0.004243 | 0.004477 | 0.006642 |
| test_time_generator_v7.test | RUN | 0.201725 | 0.582325 | 0.685951 | 0.001646 | 0.002008 | 0.002106 |
| test_time_generator_v7_2.test | RUN | 0.183780 | 0.516585 | 0.601116 | 0.001496 | 0.001898 | 0.002048 |
| test_time_generator_v7_3.test | RUN | 0.185143 | 0.649262 | 0.654326 | 0.030556 | 0.030368 | 0.030657 |
| test_serialization.test | RUN | 0.342532 | 0.996840 | 1.109152 | 0.001884 | 0.001738 | 0.002827 |
| test_tagging.test | RUN | 0.185897 | 0.630741 | 0.600597 | 0.001625 | 0.001586 | 0.001874 |
| test_uuid_class.test | RUN | 0.186821 | 0.542725 | 0.640437 | 0.001345 | 0.001802 | 0.001767 |
| test_uuid_in_map.test | RUN | 0.217920 | 0.630431 | 0.677021 | 0.001709 | 0.001678 | 0.001778 |
| test_hash.test | RUN | 0.211418 | 0.548142 | 0.622170 | 0.001818 | 0.001814 | 0.001816 |
| test_hash_value.test | RUN | 0.152146 | 0.383249 | 0.487795 | 0.004120 | 0.003981 | 0.004174 |
| test_std_unordered.test | RUN | 0.196156 | 0.623039 | 0.662355 | 0.001487 | 0.001894 | 0.001907 |
| test_boost_unordered.test | RUN | 0.279345 | 0.835214 | 0.827478 | 0.001539 | 0.001762 | 0.001532 |
| test_detail_md5.test | RUN | 0.130394 | 0.423791 | 0.459168 | 0.001629 | 0.001313 | 0.001908 |
| test_detail_sha1.test | RUN | 0.123839 | 0.515631 | 0.432955 | 0.007092 | 0.007227 | 0.006845 |
| test_detail_endian.test | RUN | 0.096433 | 0.295103 | 0.312704 | 0.001319 | 0.001546 | 0.001765 |
| test_detail_chacha20.test | RUN | 0.106824 | 0.351867 | 0.343623 | 0.001400 | 0.001662 | 0.001548 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.094071 | 0.194119 | 0.259722 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.092362 | 0.208687 | 0.267444 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.161620 | 0.411432 | 0.467713 | 0.001750 | 0.001869 | 0.001727 |
| test_bench_random.test | RUN | 0.170429 | 0.559725 | 0.632223 | 0.309600 | 0.311891 | 0.315029 |
| test_entropy_error.test | RUN | 0.086341 | 0.270948 | 0.292023 | 0.001460 | 0.001701 | 0.001839 |
| test_detail_random_provider.test | RUN | 0.158509 | 0.421048 | 0.539311 | 0.002910 | 0.003008 | 0.003088 |
| test_constants.test | RUN | 0.129571 | 0.404352 | 0.395402 | 0.001447 | 0.001563 | 0.001458 |
| test_uuid_cx.test | COMPILE | 0.076442 | 0.191018 | 0.214759 | — | — | — |
| test_uuid_cx2.test | RUN | 0.131318 | 0.432528 | 0.482024 | 0.001552 | 0.001487 | 0.001459 |
| test_uuid_cx3.test | RUN | 0.119527 | 0.342806 | 0.438389 | 0.001479 | 0.001494 | 0.001233 |
| test_uuid_cx3_no_simd.test | RUN | 0.111836 | 0.314681 | 0.384758 | 0.001582 | 0.001445 | 0.001728 |
| test_hash_value_cx.test | RUN | 0.117955 | 0.299719 | 0.389678 | 0.001728 | 0.001470 | 0.001198 |
| test_string_generator_cx.test | RUN | 0.134246 | 0.433610 | 0.497579 | 0.001714 | 0.001641 | 0.001582 |
| test_string_generator_cx2.test | RUN | 0.162418 | 0.516654 | 0.552229 | 0.001285 | 0.001659 | 0.001499 |
| test_constants_cx.test | RUN | 0.114473 | 0.326493 | 0.403814 | 0.001424 | 0.001881 | 0.001461 |
| test_from_chars_cx.test | RUN | 0.140700 | 0.565884 | 0.535180 | 0.001675 | 0.001871 | 0.001709 |
| test_from_chars_cx2.test | RUN | 0.141303 | 0.629611 | 0.530594 | 0.001670 | 0.001493 | 0.001658 |
| test_to_chars_cx.test | RUN | 0.144839 | 0.582940 | 0.584869 | 0.001329 | 0.001821 | 0.001448 |
| test_uuid_from_string_cx.test | RUN | 0.146477 | 0.596336 | 0.565898 | 0.001405 | 0.001300 | 0.001292 |
| quick.test | RUN | 0.152902 | 0.474624 | 0.543886 | 0.001149 | 0.001282 | 0.001292 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.938×† | 0.888×, 0.987× | 0.865× |
| clang | 0.941×† | 1.000×, 0.882× | 1.129× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.001073s | 0.000937s | 0.001041s | byte equality observed |
| test_alignment.test | 10 | 0.001081s | 0.000938s | 0.001057s | byte equality observed |
| test_alignment_2.test | 10 | 0.001073s | 0.000944s | 0.001073s | byte equality observed |
| test_attribute_packed.test | 10 | 0.001057s | 0.000881s | 0.001069s | byte equality observed |
| test_bench_random.test | 1 | 0.390298s | 0.323566s | 0.388397s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.001564s | 0.001452s | 0.001622s | byte equality observed |
| test_comparison.test | 10 | 0.001066s | 0.000908s | 0.001086s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.001104s | 0.000911s | 0.001091s | byte equality observed |
| test_constants.test | 10 | 0.001057s | 0.000889s | 0.001061s | byte equality observed |
| test_constants_cx.test | 10 | 0.001040s | 0.000856s | 0.001065s | byte equality observed |
| test_data.test | 10 | 0.001063s | 0.000902s | 0.001078s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.001044s | 0.000888s | 0.001077s | byte equality observed |
| test_detail_endian.test | 10 | 0.001044s | 0.000881s | 0.001066s | byte equality observed |
| test_detail_md5.test | 10 | 0.001082s | 0.000910s | 0.001130s | byte equality observed |
| test_detail_random_provider.test | 8 | 0.002675s | 0.002485s | 0.002682s | byte equality observed |
| test_detail_sha1.test | 4 | 0.006173s | 0.005606s | 0.005718s | byte equality observed |
| test_entropy_error.test | 10 | 0.001086s | 0.000935s | 0.001111s | byte equality observed |
| test_from_chars.test | 10 | 0.001079s | 0.000904s | 0.001085s | byte equality observed |
| test_from_chars_2.test | 10 | 0.001069s | 0.000909s | 0.001100s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.001090s | 0.000912s | 0.001117s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.001065s | 0.000909s | 0.001069s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.001069s | 0.000910s | 0.001059s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.001083s | 0.000917s | 0.001084s | byte equality observed |
| test_hash.test | 10 | 0.001640s | 0.001476s | 0.001629s | byte equality observed |
| test_hash_value.test | 7 | 0.003440s | 0.002975s | 0.003407s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.001071s | 0.000996s | 0.001067s | byte equality observed |
| test_include1.test | 10 | 0.000488s | 0.000454s | 0.001063s | byte equality observed |
| test_io.test | 10 | 0.001148s | 0.001093s | 0.001158s | byte equality observed |
| test_io_2.test | 10 | 0.001192s | 0.001095s | 0.001205s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.001196s | 0.001106s | 0.001201s | byte equality observed |
| test_io_no_simd.test | 10 | 0.001150s | 0.001093s | 0.001166s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.001085s | 0.001037s | 0.001069s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.001114s | 0.001048s | 0.001111s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.001088s | 0.001005s | 0.001106s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.001114s | 0.001051s | 0.001123s | byte equality observed |
| test_namespaces.test | 10 | 0.001076s | 0.001011s | 0.001069s | byte equality observed |
| test_nil_generator.test | 10 | 0.001058s | 0.001004s | 0.001077s | byte equality observed |
| test_pragma_pack.test | 10 | 0.001062s | 0.000977s | 0.001072s | byte equality observed |
| test_random_generator.test | 1 | 0.128020s | 0.062647s | 0.129900s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.001072s | 0.000954s | 0.001092s | byte equality observed |
| test_serialization.test | 10 | 0.001185s | 0.001052s | 0.001185s | byte equality observed |
| test_std_unordered.test | 10 | 0.001795s | 0.001575s | 0.001951s | byte equality observed |
| test_string_generator.test | 10 | 0.001166s | 0.001063s | 0.001193s | byte equality observed |
| test_string_generator_2.test | 10 | 0.001093s | 0.001023s | 0.001112s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.001078s | 0.001010s | 0.001079s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.001091s | 0.001008s | 0.001090s | byte equality observed |
| test_tagging.test | 10 | 0.002716s | 0.001357s | 0.002845s | byte equality observed |
| test_time_generator.test | 10 | 0.002362s | 0.001235s | 0.002360s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001576s | 0.001435s | 0.001712s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001294s | 0.001244s | 0.001361s | byte equality observed |
| test_time_generator_v1_3.test | 7 | 0.003337s | 0.003116s | 0.003290s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001510s | 0.001461s | 0.001588s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001344s | 0.001283s | 0.001398s | byte equality observed |
| test_time_generator_v6_3.test | 6 | 0.003274s | 0.003138s | 0.003418s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001616s | 0.001430s | 0.001629s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.001500s | 0.001325s | 0.001498s | byte equality observed |
| test_time_generator_v7_3.test | 1 | 0.032761s | 0.032243s | 0.032885s | byte equality observed |
| test_to_chars.test | 10 | 0.001136s | 0.001035s | 0.001132s | byte equality observed |
| test_to_chars_2.test | 10 | 0.001117s | 0.000998s | 0.001100s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.001112s | 0.001032s | 0.001120s | byte equality observed |
| test_to_chars_3.test | 10 | 0.001107s | 0.000986s | 0.001097s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.001107s | 0.001012s | 0.001125s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.001167s | 0.001027s | 0.001145s | byte equality observed |
| test_uuid.test | 10 | 0.001082s | 0.000994s | 0.001125s | byte equality observed |
| test_uuid_2.test | 10 | 0.001104s | 0.001004s | 0.001102s | byte equality observed |
| test_uuid_3.test | 10 | 0.001098s | 0.000967s | 0.001096s | byte equality observed |
| test_uuid_class.test | 10 | 0.001105s | 0.001017s | 0.001136s | byte equality observed |
| test_uuid_clock.test | 10 | 0.001100s | 0.001006s | 0.001087s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.001093s | 0.001004s | 0.001097s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.001073s | 0.001030s | 0.001095s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.001085s | 0.001029s | 0.001093s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.001105s | 0.001032s | 0.001113s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.001338s | 0.001259s | 0.001365s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.001173s | 0.001138s | 0.001193s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.001120s | 0.001039s | 0.001103s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.001128s | 0.001062s | 0.001110s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.001100s | 0.001047s | 0.001085s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
