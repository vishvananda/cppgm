# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.434890 | 0.911369 | 0.977226 | 0.000903 | 0.000905 | 0.001722 |
| test_uuid.test | RUN | 0.258896 | 0.734892 | 0.707986 | 0.002181 | 0.002192 | 0.001660 |
| test_uuid_no_simd.test | RUN | 0.261412 | 0.723989 | 0.630181 | 0.002005 | 0.002016 | 0.001628 |
| test_uuid_2.test | RUN | 0.185118 | 0.562498 | 0.476525 | 0.001703 | 0.001854 | 0.001525 |
| test_uuid_3.test | RUN | 0.160605 | 0.372603 | 0.388807 | 0.001850 | 0.002112 | 0.001464 |
| test_alignment.test | RUN | 0.142244 | 0.331874 | 0.328092 | 0.001985 | 0.002040 | 0.001633 |
| test_alignment_2.test | RUN | 0.141600 | 0.335256 | 0.337994 | 0.001664 | 0.001622 | 0.001537 |
| test_attribute_packed.test | RUN | 0.144548 | 0.333963 | 0.329055 | 0.002022 | 0.002090 | 0.001187 |
| test_pragma_pack.test | RUN | 0.143893 | 0.330219 | 0.341938 | 0.002086 | 0.001730 | 0.001582 |
| test_data.test | RUN | 0.162953 | 0.594590 | 0.473116 | 0.001777 | 0.001740 | 0.001628 |
| test_comparison.test | RUN | 0.244400 | 0.699843 | 0.660453 | 0.002069 | 0.002162 | 0.001489 |
| test_comparison_no_simd.test | RUN | 0.240100 | 0.784894 | 0.602577 | 0.001589 | 0.001924 | 0.001718 |
| test_io.test | RUN | 0.300177 | 1.382496 | 1.004334 | 0.002212 | 0.002248 | 0.001461 |
| test_io_no_simd.test | RUN | 0.293914 | 1.353687 | 0.943331 | 0.001718 | 0.002104 | 0.001716 |
| test_io_2.test | RUN | 0.231216 | 1.383905 | 0.680500 | 0.002012 | 0.002155 | 0.001632 |
| test_io_2_no_simd.test | RUN | 0.215957 | 1.311960 | 0.651116 | 0.001938 | 0.002303 | 0.001597 |
| test_to_chars.test | RUN | 0.216434 | 0.898230 | 0.652854 | 0.002018 | 0.002174 | 0.001650 |
| test_to_chars_no_simd.test | RUN | 0.207500 | 0.910075 | 0.613559 | 0.001786 | 0.002032 | 0.001713 |
| test_to_chars_2.test | RUN | 0.255439 | 1.629359 | 0.769683 | 0.001823 | 0.001970 | 0.001699 |
| test_to_chars_2_no_simd.test | RUN | 0.259340 | 1.742182 | 0.686776 | 0.001840 | 0.001665 | 0.001382 |
| test_to_chars_3.test | RUN | 0.180032 | 0.603036 | 0.467055 | 0.002035 | 0.002166 | 0.001546 |
| test_from_chars.test | RUN | 0.196298 | 0.852861 | 0.506588 | 0.001667 | 0.002092 | 0.001631 |
| test_from_chars_no_simd.test | RUN | 0.158461 | 0.665983 | 0.429980 | 0.001855 | 0.001768 | 0.001444 |
| test_from_chars_2.test | RUN | 0.186067 | 0.785884 | 0.497090 | 0.001654 | 0.001948 | 0.001477 |
| test_from_chars_2_no_simd.test | RUN | 0.159254 | 0.599256 | 0.405311 | 0.001830 | 0.002098 | 0.001510 |
| test_uuid_from_string.test | RUN | 0.221373 | 0.882052 | 0.599719 | 0.001556 | 0.002190 | 0.001230 |
| test_uuid_from_string_2.test | RUN | 0.195070 | 0.798341 | 0.521381 | 0.002242 | 0.002137 | 0.001459 |
| test_uuid_from_string_3.test | RUN | 0.192944 | 0.770892 | 0.547553 | 0.001542 | 0.002064 | 0.001638 |
| test_uuid_clock.test | RUN | 0.127382 | 0.324427 | 0.330077 | 0.001408 | 0.002004 | 0.001463 |
| test_nil_generator.test | RUN | 0.146374 | 0.383726 | 0.347770 | 0.001844 | 0.001978 | 0.001658 |
| test_string_generator.test | RUN | 0.187820 | 0.647639 | 0.510443 | 0.001883 | 0.002258 | 0.001471 |
| test_string_generator_2.test | RUN | 0.231470 | 0.877014 | 0.572602 | 0.001794 | 0.002120 | 0.001612 |
| test_random_generator.test | RUN | 0.316518 | 1.717280 | 0.856871 | 0.066804 | 0.058828 | 0.059446 |
| test_random_generator_2.test | RUN | 0.233742 | 0.660566 | 0.574902 | 0.001859 | 0.002283 | 0.001467 |
| test_name_generator.test | RUN | 0.204963 | 2.148233 | 0.632109 | 0.001762 | 0.002067 | 0.001420 |
| test_namespaces.test | RUN | 0.172011 | 0.474535 | 0.384596 | 0.001706 | 0.002036 | 0.001368 |
| test_name_generator_md5.test | RUN | 0.206443 | 1.038792 | 0.606553 | 0.001686 | 0.002113 | 0.001665 |
| test_name_generator_sha1.test | RUN | 0.200814 | 3.097961 | 0.594890 | 0.002074 | 0.002160 | 0.001728 |
| test_time_generator.test | RUN | 0.222622 | 0.643233 | 0.575436 | 0.001641 | 0.002060 | 0.001488 |
| test_time_generator_v1.test | RUN | 0.242035 | 0.710228 | 0.640339 | 0.002125 | 0.002578 | 0.001930 |
| test_time_generator_v1_2.test | RUN | 0.246352 | 0.675055 | 0.598068 | 0.001994 | 0.002293 | 0.001862 |
| test_time_generator_v1_3.test | RUN | 0.270975 | 0.703472 | 0.660043 | 0.004590 | 0.005147 | 0.003597 |
| test_time_generator_v6.test | RUN | 0.254225 | 0.699517 | 0.636440 | 0.002204 | 0.002688 | 0.001848 |
| test_time_generator_v6_2.test | RUN | 0.247332 | 0.661832 | 0.614251 | 0.002055 | 0.002521 | 0.001650 |
| test_time_generator_v6_3.test | RUN | 0.270411 | 0.714023 | 0.658883 | 0.004839 | 0.004782 | 0.004164 |
| test_time_generator_v7.test | RUN | 0.237575 | 0.691366 | 0.614649 | 0.002066 | 0.002302 | 0.001858 |
| test_time_generator_v7_2.test | RUN | 0.221872 | 0.606465 | 0.546067 | 0.002034 | 0.002070 | 0.001570 |
| test_time_generator_v7_3.test | RUN | 0.223307 | 0.791498 | 0.579708 | 0.028634 | 0.030842 | 0.030633 |
| test_serialization.test | RUN | 0.413456 | 1.222736 | 1.084115 | 0.002037 | 0.001866 | 0.001820 |
| test_tagging.test | RUN | 0.223329 | 0.766811 | 0.602158 | 0.001938 | 0.001878 | 0.001537 |
| test_uuid_class.test | RUN | 0.233544 | 0.660077 | 0.629189 | 0.001671 | 0.001736 | 0.001629 |
| test_uuid_in_map.test | RUN | 0.259082 | 0.779627 | 0.689507 | 0.001577 | 0.001929 | 0.001638 |
| test_hash.test | RUN | 0.258946 | 0.683605 | 0.634066 | 0.001976 | 0.002078 | 0.001655 |
| test_hash_value.test | RUN | 0.188434 | 0.479155 | 0.479557 | 0.004953 | 0.004675 | 0.004161 |
| test_std_unordered.test | RUN | 0.246161 | 0.766753 | 0.638238 | 0.001844 | 0.002124 | 0.001740 |
| test_boost_unordered.test | RUN | 0.344049 | 1.015478 | 0.842192 | 0.001786 | 0.001757 | 0.001579 |
| test_detail_md5.test | RUN | 0.166755 | 0.484911 | 0.473989 | 0.001755 | 0.001990 | 0.001458 |
| test_detail_sha1.test | RUN | 0.156275 | 0.619564 | 0.427902 | 0.006998 | 0.008402 | 0.006323 |
| test_detail_endian.test | RUN | 0.120627 | 0.362674 | 0.320665 | 0.001697 | 0.002032 | 0.001664 |
| test_detail_chacha20.test | RUN | 0.134041 | 0.434296 | 0.337701 | 0.001654 | 0.001971 | 0.001662 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.121623 | 0.242167 | 0.256099 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.121122 | 0.246378 | 0.252114 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.205333 | 0.468436 | 0.459339 | 0.002092 | 0.001916 | 0.001626 |
| test_bench_random.test | RUN | 0.222808 | 0.630527 | 0.604835 | 0.309075 | 0.308412 | 0.311399 |
| test_entropy_error.test | RUN | 0.112667 | 0.285488 | 0.273544 | 0.001737 | 0.001930 | 0.001600 |
| test_detail_random_provider.test | RUN | 0.216931 | 0.494456 | 0.493640 | 0.003610 | 0.003457 | 0.002651 |
| test_constants.test | RUN | 0.168740 | 0.444149 | 0.356173 | 0.001814 | 0.001908 | 0.001468 |
| test_uuid_cx.test | COMPILE | 0.102176 | 0.190461 | 0.196152 | — | — | — |
| test_uuid_cx2.test | RUN | 0.182761 | 0.518239 | 0.468595 | 0.001626 | 0.001506 | 0.001408 |
| test_uuid_cx3.test | RUN | 0.150900 | 0.400591 | 0.427444 | 0.001883 | 0.001636 | 0.001150 |
| test_uuid_cx3_no_simd.test | RUN | 0.150827 | 0.389520 | 0.380219 | 0.001678 | 0.001580 | 0.001685 |
| test_hash_value_cx.test | RUN | 0.156202 | 0.375374 | 0.380782 | 0.001888 | 0.001820 | 0.001330 |
| test_string_generator_cx.test | RUN | 0.173247 | 0.446043 | 0.435140 | 0.001938 | 0.001548 | 0.001097 |
| test_string_generator_cx2.test | RUN | 0.211305 | 0.548791 | 0.495228 | 0.001740 | 0.001852 | 0.001234 |
| test_constants_cx.test | RUN | 0.148077 | 0.308686 | 0.354119 | 0.001905 | 0.001782 | 0.001292 |
| test_from_chars_cx.test | RUN | 0.184710 | 0.603850 | 0.460483 | 0.001758 | 0.001940 | 0.001504 |
| test_from_chars_cx2.test | RUN | 0.186939 | 0.726957 | 0.498580 | 0.002032 | 0.001718 | 0.001323 |
| test_to_chars_cx.test | RUN | 0.191279 | 0.685232 | 0.545612 | 0.001646 | 0.001446 | 0.001283 |
| test_uuid_from_string_cx.test | RUN | 0.196493 | 0.696353 | 0.523020 | 0.001552 | 0.001507 | 0.001186 |
| quick.test | RUN | 0.229210 | 0.556076 | 0.520802 | 0.001564 | 0.001540 | 0.001158 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.002× | 1.000×, 1.005× | 0.989× |
| clang | 1.001× | 0.990×, 1.012× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000887s | 0.000892s | 0.000880s | byte equality observed |
| test_alignment.test | 10 | 0.000907s | 0.000884s | 0.000904s | byte equality observed |
| test_alignment_2.test | 10 | 0.000898s | 0.000888s | 0.000921s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000862s | 0.000842s | 0.000882s | byte equality observed |
| test_bench_random.test | 1 | 0.323212s | 0.323275s | 0.323222s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.001447s | 0.001434s | 0.001437s | byte equality observed |
| test_comparison.test | 10 | 0.000878s | 0.000874s | 0.000842s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000882s | 0.000859s | 0.000856s | byte equality observed |
| test_constants.test | 10 | 0.000845s | 0.000838s | 0.000842s | byte equality observed |
| test_constants_cx.test | 10 | 0.000823s | 0.000809s | 0.000802s | byte equality observed |
| test_data.test | 10 | 0.000843s | 0.000832s | 0.000821s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000857s | 0.000847s | 0.000819s | byte equality observed |
| test_detail_endian.test | 10 | 0.000866s | 0.000835s | 0.000858s | byte equality observed |
| test_detail_md5.test | 10 | 0.000892s | 0.000846s | 0.000847s | byte equality observed |
| test_detail_random_provider.test | 8 | 0.002468s | 0.002463s | 0.002425s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005166s | 0.005801s | 0.004214s | byte equality observed |
| test_entropy_error.test | 10 | 0.000968s | 0.001002s | 0.000942s | byte equality observed |
| test_from_chars.test | 10 | 0.000868s | 0.000876s | 0.000851s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000901s | 0.000870s | 0.000843s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000885s | 0.000871s | 0.000831s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000850s | 0.000857s | 0.000802s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000854s | 0.000905s | 0.000811s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000870s | 0.000889s | 0.000854s | byte equality observed |
| test_hash.test | 10 | 0.001431s | 0.001417s | 0.001393s | byte equality observed |
| test_hash_value.test | 7 | 0.002914s | 0.002884s | 0.002805s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000895s | 0.000875s | 0.000849s | byte equality observed |
| test_include1.test | 10 | 0.000422s | 0.000416s | 0.000854s | byte equality observed |
| test_io.test | 10 | 0.000973s | 0.000981s | 0.000936s | byte equality observed |
| test_io_2.test | 10 | 0.000990s | 0.000994s | 0.000977s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.001000s | 0.000987s | 0.000983s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000974s | 0.000968s | 0.000945s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000925s | 0.000901s | 0.000914s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000931s | 0.000932s | 0.000907s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000925s | 0.000918s | 0.000893s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000949s | 0.000973s | 0.000884s | byte equality observed |
| test_namespaces.test | 10 | 0.000923s | 0.000938s | 0.000859s | byte equality observed |
| test_nil_generator.test | 10 | 0.000913s | 0.000909s | 0.000885s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000890s | 0.000883s | 0.000866s | byte equality observed |
| test_random_generator.test | 1 | 0.061491s | 0.061469s | 0.061554s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000868s | 0.000867s | 0.000856s | byte equality observed |
| test_serialization.test | 10 | 0.000963s | 0.000948s | 0.000926s | byte equality observed |
| test_std_unordered.test | 10 | 0.001464s | 0.001448s | 0.001460s | byte equality observed |
| test_string_generator.test | 10 | 0.000982s | 0.000972s | 0.000955s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000932s | 0.000963s | 0.000892s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000920s | 0.000926s | 0.000900s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000914s | 0.000907s | 0.000892s | byte equality observed |
| test_tagging.test | 9 | 0.000919s | 0.000913s | 0.000922s | byte equality observed |
| test_time_generator.test | 10 | 0.000939s | 0.000919s | 0.000911s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001210s | 0.001313s | 0.001283s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001080s | 0.001152s | 0.001102s | byte equality observed |
| test_time_generator_v1_3.test | 7 | 0.003244s | 0.003145s | 0.003104s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001243s | 0.001344s | 0.001312s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001118s | 0.001158s | 0.001113s | byte equality observed |
| test_time_generator_v6_3.test | 7 | 0.003224s | 0.003250s | 0.003105s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001115s | 0.001183s | 0.001134s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.001135s | 0.001343s | 0.001340s | byte equality observed |
| test_time_generator_v7_3.test | 1 | 0.030735s | 0.031813s | 0.031843s | byte equality observed |
| test_to_chars.test | 10 | 0.000891s | 0.000955s | 0.000912s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000893s | 0.000938s | 0.000914s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000930s | 0.000957s | 0.000888s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000914s | 0.000939s | 0.000872s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000927s | 0.000907s | 0.000906s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000952s | 0.000934s | 0.000917s | byte equality observed |
| test_uuid.test | 10 | 0.000905s | 0.000885s | 0.000925s | byte equality observed |
| test_uuid_2.test | 10 | 0.000919s | 0.000903s | 0.000872s | byte equality observed |
| test_uuid_3.test | 10 | 0.000893s | 0.000893s | 0.000890s | byte equality observed |
| test_uuid_class.test | 10 | 0.000916s | 0.000937s | 0.000904s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000895s | 0.000938s | 0.000865s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000920s | 0.000932s | 0.000886s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000893s | 0.000911s | 0.000853s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000910s | 0.000894s | 0.000866s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000917s | 0.000925s | 0.000882s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.001044s | 0.001056s | 0.001054s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000948s | 0.000975s | 0.000974s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000911s | 0.000922s | 0.000912s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000930s | 0.000923s | 0.000949s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000907s | 0.000896s | 0.000914s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
