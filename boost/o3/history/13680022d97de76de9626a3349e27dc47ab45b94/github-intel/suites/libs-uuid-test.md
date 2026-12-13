# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.325350 | 0.774782 | 1.066226 | 0.000493 | 0.000508 | 0.001037 |
| test_uuid.test | RUN | 0.202675 | 0.650584 | 0.755543 | 0.001086 | 0.001224 | 0.001089 |
| test_uuid_no_simd.test | RUN | 0.201017 | 0.622623 | 0.683758 | 0.001065 | 0.001059 | 0.001087 |
| test_uuid_2.test | RUN | 0.138260 | 0.472213 | 0.513977 | 0.001055 | 0.001157 | 0.001081 |
| test_uuid_3.test | RUN | 0.115119 | 0.321118 | 0.405284 | 0.001016 | 0.001110 | 0.000959 |
| test_alignment.test | RUN | 0.104888 | 0.295576 | 0.356102 | 0.001063 | 0.001127 | 0.000973 |
| test_alignment_2.test | RUN | 0.105598 | 0.279416 | 0.359727 | 0.001044 | 0.000930 | 0.001046 |
| test_attribute_packed.test | RUN | 0.105106 | 0.291646 | 0.368651 | 0.001017 | 0.001249 | 0.001034 |
| test_pragma_pack.test | RUN | 0.102629 | 0.298529 | 0.365146 | 0.000976 | 0.001255 | 0.000933 |
| test_data.test | RUN | 0.129575 | 0.547393 | 0.519241 | 0.000979 | 0.001169 | 0.000998 |
| test_comparison.test | RUN | 0.177765 | 0.625202 | 0.700578 | 0.001030 | 0.001198 | 0.001094 |
| test_comparison_no_simd.test | RUN | 0.177073 | 0.698613 | 0.649865 | 0.001018 | 0.001183 | 0.001073 |
| test_io.test | RUN | 0.248479 | 1.235855 | 1.093671 | 0.001110 | 0.001408 | 0.001181 |
| test_io_no_simd.test | RUN | 0.239116 | 1.229823 | 1.035431 | 0.001090 | 0.001285 | 0.001123 |
| test_io_2.test | RUN | 0.190566 | 1.269768 | 0.762420 | 0.001129 | 0.001333 | 0.001247 |
| test_io_2_no_simd.test | RUN | 0.170956 | 1.195512 | 0.703879 | 0.001362 | 0.001301 | 0.001142 |
| test_to_chars.test | RUN | 0.175014 | 0.796476 | 0.703261 | 0.001191 | 0.001373 | 0.001086 |
| test_to_chars_no_simd.test | RUN | 0.169119 | 0.794844 | 0.672572 | 0.001172 | 0.001317 | 0.001195 |
| test_to_chars_2.test | RUN | 0.214658 | 1.466165 | 0.853926 | 0.001045 | 0.001308 | 0.001114 |
| test_to_chars_2_no_simd.test | RUN | 0.227751 | 1.571616 | 0.765552 | 0.001007 | 0.001237 | 0.001018 |
| test_to_chars_3.test | RUN | 0.138649 | 0.509453 | 0.510314 | 0.001167 | 0.001212 | 0.000993 |
| test_from_chars.test | RUN | 0.156825 | 0.742305 | 0.573202 | 0.000974 | 0.001105 | 0.001032 |
| test_from_chars_no_simd.test | RUN | 0.126537 | 0.579913 | 0.490059 | 0.001023 | 0.001308 | 0.000883 |
| test_from_chars_2.test | RUN | 0.151478 | 0.697533 | 0.569889 | 0.001010 | 0.001141 | 0.001003 |
| test_from_chars_2_no_simd.test | RUN | 0.122525 | 0.514681 | 0.450713 | 0.001052 | 0.001198 | 0.001012 |
| test_uuid_from_string.test | RUN | 0.176180 | 0.761887 | 0.693382 | 0.001013 | 0.001189 | 0.001060 |
| test_uuid_from_string_2.test | RUN | 0.154993 | 0.691884 | 0.589611 | 0.001323 | 0.001488 | 0.001305 |
| test_uuid_from_string_3.test | RUN | 0.161522 | 0.690881 | 0.605238 | 0.001121 | 0.001206 | 0.001143 |
| test_uuid_clock.test | RUN | 0.095771 | 0.277093 | 0.353771 | 0.000995 | 0.001163 | 0.001168 |
| test_nil_generator.test | RUN | 0.112779 | 0.324116 | 0.403889 | 0.000991 | 0.001177 | 0.001099 |
| test_string_generator.test | RUN | 0.153792 | 0.551879 | 0.575884 | 0.001133 | 0.001256 | 0.001052 |
| test_string_generator_2.test | RUN | 0.200619 | 0.779209 | 0.644445 | 0.001002 | 0.001127 | 0.001041 |
| test_random_generator.test | RUN | 0.257760 | 1.507337 | 0.965594 | 0.004006 | 0.004213 | 0.004008 |
| test_random_generator_2.test | RUN | 0.184511 | 0.564073 | 0.648411 | 0.001028 | 0.001129 | 0.000981 |
| test_name_generator.test | RUN | 0.166782 | 1.966703 | 0.705632 | 0.001109 | 0.001255 | 0.000972 |
| test_namespaces.test | RUN | 0.133601 | 0.409606 | 0.460986 | 0.001013 | 0.001137 | 0.001086 |
| test_name_generator_md5.test | RUN | 0.172980 | 0.917775 | 0.707557 | 0.001099 | 0.001181 | 0.001078 |
| test_name_generator_sha1.test | RUN | 0.164128 | 2.921272 | 0.687551 | 0.001092 | 0.001207 | 0.001119 |
| test_time_generator.test | RUN | 0.174889 | 0.566280 | 0.633580 | 0.001038 | 0.001261 | 0.001013 |
| test_time_generator_v1.test | RUN | 0.188239 | 0.620673 | 0.710097 | 0.001451 | 0.001598 | 0.001538 |
| test_time_generator_v1_2.test | RUN | 0.188803 | 0.591451 | 0.681752 | 0.001326 | 0.001552 | 0.001433 |
| test_time_generator_v1_3.test | RUN | 0.208669 | 0.604526 | 0.750367 | 0.003120 | 0.003480 | 0.004083 |
| test_time_generator_v6.test | RUN | 0.200898 | 0.625267 | 0.710835 | 0.001482 | 0.001641 | 0.001416 |
| test_time_generator_v6_2.test | RUN | 0.191855 | 0.596156 | 0.680168 | 0.001290 | 0.001492 | 0.001367 |
| test_time_generator_v6_3.test | RUN | 0.214953 | 0.616509 | 0.755753 | 0.003550 | 0.004166 | 0.004618 |
| test_time_generator_v7.test | RUN | 0.188752 | 0.618294 | 0.699939 | 0.001254 | 0.001354 | 0.001413 |
| test_time_generator_v7_2.test | RUN | 0.178393 | 0.543687 | 0.630230 | 0.001105 | 0.001256 | 0.001185 |
| test_time_generator_v7_3.test | RUN | 0.176824 | 0.707751 | 0.645161 | 0.002469 | 0.002704 | 0.002472 |
| test_serialization.test | RUN | 0.314079 | 1.075640 | 1.192887 | 0.001162 | 0.001160 | 0.001119 |
| test_tagging.test | RUN | 0.177102 | 0.665008 | 0.640697 | 0.001084 | 0.001222 | 0.001069 |
| test_uuid_class.test | RUN | 0.188697 | 0.589112 | 0.692112 | 0.001015 | 0.001119 | 0.001066 |
| test_uuid_in_map.test | RUN | 0.203551 | 0.680867 | 0.750062 | 0.001080 | 0.001103 | 0.001008 |
| test_hash.test | RUN | 0.202681 | 0.611256 | 0.674050 | 0.001084 | 0.001210 | 0.001067 |
| test_hash_value.test | RUN | 0.145650 | 0.426797 | 0.511053 | 0.003825 | 0.004043 | 0.003946 |
| test_std_unordered.test | RUN | 0.194836 | 0.691803 | 0.703573 | 0.001102 | 0.001316 | 0.001158 |
| test_boost_unordered.test | RUN | 0.266440 | 0.902407 | 0.888629 | 0.001094 | 0.001185 | 0.001062 |
| test_detail_md5.test | RUN | 0.128568 | 0.426660 | 0.504905 | 0.001137 | 0.001235 | 0.001053 |
| test_detail_sha1.test | RUN | 0.119196 | 0.557805 | 0.453275 | 0.007585 | 0.007977 | 0.006998 |
| test_detail_endian.test | RUN | 0.095837 | 0.307803 | 0.322507 | 0.001060 | 0.001218 | 0.000970 |
| test_detail_chacha20.test | RUN | 0.104444 | 0.387663 | 0.351889 | 0.001088 | 0.001150 | 0.001038 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.089776 | 0.215064 | 0.279893 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.087154 | 0.210958 | 0.273193 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.149947 | 0.427655 | 0.485207 | 0.001049 | 0.001210 | 0.001011 |
| test_bench_random.test | RUN | 0.170813 | 0.569142 | 0.668664 | 0.016049 | 0.016122 | 0.015973 |
| test_entropy_error.test | RUN | 0.084320 | 0.251844 | 0.303575 | 0.001016 | 0.001248 | 0.001040 |
| test_detail_random_provider.test | RUN | 0.162563 | 0.434261 | 0.583524 | 0.001074 | 0.001099 | 0.001056 |
| test_constants.test | RUN | 0.130408 | 0.412126 | 0.450523 | 0.000968 | 0.001203 | 0.001007 |
| test_uuid_cx.test | COMPILE | 0.074633 | 0.185307 | 0.225995 | — | — | — |
| test_uuid_cx2.test | RUN | 0.138442 | 0.468799 | 0.503530 | 0.000959 | 0.001150 | 0.001058 |
| test_uuid_cx3.test | RUN | 0.120829 | 0.362863 | 0.461102 | 0.001046 | 0.001203 | 0.001105 |
| test_uuid_cx3_no_simd.test | RUN | 0.112098 | 0.340334 | 0.393460 | 0.000988 | 0.001032 | 0.001055 |
| test_hash_value_cx.test | RUN | 0.114187 | 0.316776 | 0.414715 | 0.000930 | 0.001161 | 0.001006 |
| test_string_generator_cx.test | RUN | 0.129475 | 0.409299 | 0.464819 | 0.001086 | 0.001127 | 0.001027 |
| test_string_generator_cx2.test | RUN | 0.174452 | 0.506548 | 0.537659 | 0.000973 | 0.001074 | 0.001014 |
| test_constants_cx.test | RUN | 0.106378 | 0.276323 | 0.376218 | 0.001046 | 0.001206 | 0.000994 |
| test_from_chars_cx.test | RUN | 0.136328 | 0.544204 | 0.510179 | 0.001048 | 0.001140 | 0.001060 |
| test_from_chars_cx2.test | RUN | 0.142806 | 0.678321 | 0.553928 | 0.001079 | 0.000831 | 0.001071 |
| test_to_chars_cx.test | RUN | 0.146516 | 0.626876 | 0.603425 | 0.001154 | 0.001234 | 0.000792 |
| test_uuid_from_string_cx.test | RUN | 0.143420 | 0.635791 | 0.527971 | 0.001137 | 0.000857 | 0.000772 |
| quick.test | RUN | 0.152955 | 0.481330 | 0.560570 | 0.000741 | 0.000790 | 0.000719 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.002× | 1.002×, 1.002× | 0.997× |
| clang | 1.008× | 1.013×, 1.002× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000788s | 0.000774s | 0.000815s | byte equality observed |
| test_alignment.test | 10 | 0.000787s | 0.000780s | 0.000796s | byte equality observed |
| test_alignment_2.test | 10 | 0.000802s | 0.000789s | 0.000828s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000735s | 0.000750s | 0.000767s | byte equality observed |
| test_bench_random.test | 2 | 0.015686s | 0.015676s | 0.015681s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000781s | 0.000777s | 0.000800s | byte equality observed |
| test_comparison.test | 10 | 0.000760s | 0.000737s | 0.000754s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000799s | 0.000787s | 0.000794s | byte equality observed |
| test_constants.test | 10 | 0.000818s | 0.000796s | 0.000805s | byte equality observed |
| test_constants_cx.test | 10 | 0.000773s | 0.000784s | 0.000761s | byte equality observed |
| test_data.test | 10 | 0.000787s | 0.000784s | 0.000790s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000803s | 0.000796s | 0.000803s | byte equality observed |
| test_detail_endian.test | 10 | 0.000804s | 0.000802s | 0.000786s | byte equality observed |
| test_detail_md5.test | 10 | 0.000806s | 0.000802s | 0.000825s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000805s | 0.000801s | 0.000800s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005474s | 0.006480s | 0.005648s | byte equality observed |
| test_entropy_error.test | 10 | 0.000748s | 0.000718s | 0.000738s | byte equality observed |
| test_from_chars.test | 10 | 0.000758s | 0.000730s | 0.000735s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000815s | 0.000758s | 0.000849s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000799s | 0.000790s | 0.000847s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000819s | 0.000836s | 0.000799s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000826s | 0.000813s | 0.000808s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000818s | 0.000819s | 0.000809s | byte equality observed |
| test_hash.test | 10 | 0.000824s | 0.000798s | 0.000818s | byte equality observed |
| test_hash_value.test | 6 | 0.003205s | 0.003162s | 0.003087s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000745s | 0.000747s | 0.000761s | byte equality observed |
| test_include1.test | 10 | 0.000354s | 0.000358s | 0.000745s | byte equality observed |
| test_io.test | 10 | 0.000846s | 0.000850s | 0.000863s | byte equality observed |
| test_io_2.test | 10 | 0.000883s | 0.000890s | 0.000896s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000897s | 0.000903s | 0.000898s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000874s | 0.000862s | 0.000884s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000812s | 0.000813s | 0.000825s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000816s | 0.000817s | 0.000796s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000838s | 0.000836s | 0.000808s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000829s | 0.000857s | 0.000840s | byte equality observed |
| test_namespaces.test | 10 | 0.000817s | 0.000790s | 0.000805s | byte equality observed |
| test_nil_generator.test | 10 | 0.000810s | 0.000809s | 0.000793s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000774s | 0.000751s | 0.000748s | byte equality observed |
| test_random_generator.test | 5 | 0.003708s | 0.003688s | 0.003686s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000765s | 0.000760s | 0.000741s | byte equality observed |
| test_serialization.test | 10 | 0.000876s | 0.000882s | 0.000828s | byte equality observed |
| test_std_unordered.test | 10 | 0.000859s | 0.000855s | 0.000876s | byte equality observed |
| test_string_generator.test | 10 | 0.000867s | 0.000837s | 0.000893s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000809s | 0.000782s | 0.000844s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000815s | 0.000780s | 0.000798s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000816s | 0.000810s | 0.000794s | byte equality observed |
| test_tagging.test | 10 | 0.000826s | 0.000810s | 0.000805s | byte equality observed |
| test_time_generator.test | 10 | 0.000829s | 0.000834s | 0.000826s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001135s | 0.001189s | 0.001213s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.000984s | 0.001012s | 0.001031s | byte equality observed |
| test_time_generator_v1_3.test | 4 | 0.004740s | 0.004375s | 0.004594s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001133s | 0.001234s | 0.001251s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001006s | 0.001025s | 0.001056s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004337s | 0.004476s | 0.004324s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.000979s | 0.001056s | 0.001027s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000854s | 0.000846s | 0.000853s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002286s | 0.002299s | 0.002291s | byte equality observed |
| test_to_chars.test | 10 | 0.000815s | 0.000806s | 0.000795s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000792s | 0.000797s | 0.000767s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000822s | 0.000823s | 0.000829s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000831s | 0.000796s | 0.000796s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000830s | 0.000802s | 0.000811s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000849s | 0.000866s | 0.000844s | byte equality observed |
| test_uuid.test | 10 | 0.000814s | 0.000786s | 0.000789s | byte equality observed |
| test_uuid_2.test | 10 | 0.000830s | 0.000814s | 0.000824s | byte equality observed |
| test_uuid_3.test | 10 | 0.000804s | 0.000802s | 0.000793s | byte equality observed |
| test_uuid_class.test | 6 | 0.000786s | 0.000811s | 0.000805s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000788s | 0.000788s | 0.000822s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000797s | 0.000842s | 0.000787s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000799s | 0.000845s | 0.000822s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000807s | 0.000837s | 0.000822s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000816s | 0.000828s | 0.000810s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000945s | 0.000948s | 0.000987s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000856s | 0.000857s | 0.000873s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000804s | 0.000809s | 0.000809s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000828s | 0.000809s | 0.000816s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000801s | 0.000794s | 0.000796s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
