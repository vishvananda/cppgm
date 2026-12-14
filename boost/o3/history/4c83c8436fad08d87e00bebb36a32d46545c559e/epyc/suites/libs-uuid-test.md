# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.603752 | 1.323972 | 2.285008 | 0.000760 | 0.000988 | 0.002044 |
| test_uuid.test | RUN | 0.351337 | 1.055221 | 1.548402 | 0.001932 | 0.001799 | 0.002114 |
| test_uuid_no_simd.test | RUN | 0.366352 | 1.015156 | 1.398861 | 0.001900 | 0.001784 | 0.001686 |
| test_uuid_2.test | RUN | 0.255171 | 0.758955 | 0.983459 | 0.001842 | 0.001876 | 0.002004 |
| test_uuid_3.test | RUN | 0.210074 | 0.530613 | 0.875459 | 0.001944 | 0.002118 | 0.001669 |
| test_alignment.test | RUN | 0.207991 | 0.508998 | 0.742890 | 0.001791 | 0.001599 | 0.002083 |
| test_alignment_2.test | RUN | 0.198059 | 0.463391 | 0.760612 | 0.001808 | 0.001904 | 0.001738 |
| test_attribute_packed.test | RUN | 0.197203 | 0.492401 | 0.742291 | 0.001925 | 0.002144 | 0.001597 |
| test_pragma_pack.test | RUN | 0.207901 | 0.486612 | 0.771750 | 0.002034 | 0.002069 | 0.001735 |
| test_data.test | RUN | 0.237171 | 0.878291 | 1.042627 | 0.002000 | 0.001810 | 0.002118 |
| test_comparison.test | RUN | 0.337270 | 1.002943 | 1.413408 | 0.002240 | 0.002116 | 0.001561 |
| test_comparison_no_simd.test | RUN | 0.324076 | 1.154781 | 1.335382 | 0.002005 | 0.002051 | 0.002070 |
| test_io.test | RUN | 0.432836 | 1.894379 | 2.118419 | 0.002348 | 0.002028 | 0.002220 |
| test_io_no_simd.test | RUN | 0.401613 | 1.819983 | 1.942696 | 0.001922 | 0.001854 | 0.002051 |
| test_io_2.test | RUN | 0.317522 | 1.919940 | 1.467508 | 0.002004 | 0.001901 | 0.001906 |
| test_io_2_no_simd.test | RUN | 0.290849 | 1.811059 | 1.346438 | 0.002248 | 0.001928 | 0.001996 |
| test_to_chars.test | RUN | 0.296903 | 1.222763 | 1.338182 | 0.002134 | 0.002136 | 0.002178 |
| test_to_chars_no_simd.test | RUN | 0.287002 | 1.245319 | 1.325415 | 0.002000 | 0.001886 | 0.002130 |
| test_to_chars_2.test | RUN | 0.354436 | 2.177751 | 1.588608 | 0.001816 | 0.002009 | 0.001938 |
| test_to_chars_2_no_simd.test | RUN | 0.362723 | 2.354369 | 1.434705 | 0.001878 | 0.001790 | 0.001952 |
| test_to_chars_3.test | RUN | 0.246882 | 0.788972 | 1.015680 | 0.001964 | 0.001924 | 0.002114 |
| test_from_chars.test | RUN | 0.269871 | 1.149475 | 1.134137 | 0.001906 | 0.001741 | 0.001919 |
| test_from_chars_no_simd.test | RUN | 0.224809 | 0.921756 | 0.924361 | 0.001783 | 0.001730 | 0.001968 |
| test_from_chars_2.test | RUN | 0.266759 | 1.106414 | 1.118168 | 0.001762 | 0.001819 | 0.002048 |
| test_from_chars_2_no_simd.test | RUN | 0.220335 | 0.828296 | 0.901796 | 0.001722 | 0.001929 | 0.002046 |
| test_uuid_from_string.test | RUN | 0.308664 | 1.195992 | 1.345178 | 0.001739 | 0.002090 | 0.001880 |
| test_uuid_from_string_2.test | RUN | 0.273210 | 1.076499 | 1.126922 | 0.002388 | 0.002620 | 0.002092 |
| test_uuid_from_string_3.test | RUN | 0.274928 | 1.079096 | 1.190360 | 0.001982 | 0.002014 | 0.002238 |
| test_uuid_clock.test | RUN | 0.184342 | 0.449668 | 0.740850 | 0.001974 | 0.002122 | 0.001943 |
| test_nil_generator.test | RUN | 0.214626 | 0.558539 | 0.834113 | 0.002030 | 0.001902 | 0.002060 |
| test_string_generator.test | RUN | 0.272383 | 0.874535 | 1.142796 | 0.002072 | 0.002178 | 0.002192 |
| test_string_generator_2.test | RUN | 0.338217 | 1.237018 | 1.294814 | 0.001858 | 0.001770 | 0.002074 |
| test_random_generator.test | RUN | 0.449046 | 2.355889 | 1.951457 | 0.003261 | 0.003340 | 0.003464 |
| test_random_generator_2.test | RUN | 0.329773 | 0.910384 | 1.341363 | 0.001907 | 0.002108 | 0.002102 |
| test_name_generator.test | RUN | 0.290665 | 3.017431 | 1.369467 | 0.001955 | 0.002019 | 0.001465 |
| test_namespaces.test | RUN | 0.236440 | 0.651764 | 0.937256 | 0.001660 | 0.002106 | 0.001961 |
| test_name_generator_md5.test | RUN | 0.295758 | 1.452822 | 1.325313 | 0.001976 | 0.002160 | 0.001958 |
| test_name_generator_sha1.test | RUN | 0.287977 | 4.440913 | 1.317317 | 0.001970 | 0.002103 | 0.002132 |
| test_time_generator.test | RUN | 0.309482 | 0.912026 | 1.290682 | 0.002022 | 0.002109 | 0.002086 |
| test_time_generator_v1.test | RUN | 0.342919 | 1.013601 | 1.450234 | 0.002385 | 0.002886 | 0.002772 |
| test_time_generator_v1_2.test | RUN | 0.337294 | 0.962906 | 1.412756 | 0.002516 | 0.002512 | 0.002384 |
| test_time_generator_v1_3.test | RUN | 0.374342 | 0.998912 | 1.499946 | 0.005300 | 0.004876 | 0.005206 |
| test_time_generator_v6.test | RUN | 0.361359 | 1.010318 | 1.516157 | 0.002388 | 0.002648 | 0.002886 |
| test_time_generator_v6_2.test | RUN | 0.350603 | 0.963104 | 1.434065 | 0.002022 | 0.002370 | 0.002518 |
| test_time_generator_v6_3.test | RUN | 0.382690 | 1.020627 | 1.525047 | 0.005997 | 0.005726 | 0.006444 |
| test_time_generator_v7.test | RUN | 0.344819 | 1.015655 | 1.397845 | 0.002325 | 0.002166 | 0.002437 |
| test_time_generator_v7_2.test | RUN | 0.318551 | 0.877780 | 1.306051 | 0.001815 | 0.002166 | 0.002223 |
| test_time_generator_v7_3.test | RUN | 0.318439 | 1.132376 | 1.347483 | 0.002932 | 0.003238 | 0.003082 |
| test_serialization.test | RUN | 0.566858 | 1.716178 | 2.245822 | 0.002195 | 0.001820 | 0.002364 |
| test_tagging.test | RUN | 0.319446 | 1.094406 | 1.331971 | 0.001758 | 0.001560 | 0.002067 |
| test_uuid_class.test | RUN | 0.344192 | 0.949427 | 1.462222 | 0.001734 | 0.001783 | 0.002152 |
| test_uuid_in_map.test | RUN | 0.372844 | 1.104101 | 1.582072 | 0.001998 | 0.002138 | 0.002070 |
| test_hash.test | RUN | 0.375294 | 1.003405 | 1.441565 | 0.002010 | 0.001944 | 0.002060 |
| test_hash_value.test | RUN | 0.260077 | 0.688192 | 0.980575 | 0.006148 | 0.005937 | 0.006042 |
| test_std_unordered.test | RUN | 0.350327 | 1.116802 | 1.436974 | 0.002038 | 0.002202 | 0.002014 |
| test_boost_unordered.test | RUN | 0.477710 | 1.446912 | 1.835811 | 0.002071 | 0.001893 | 0.001752 |
| test_detail_md5.test | RUN | 0.237228 | 0.689490 | 0.999579 | 0.001833 | 0.001958 | 0.001723 |
| test_detail_sha1.test | RUN | 0.217502 | 0.897373 | 0.963226 | 0.013713 | 0.011304 | 0.011172 |
| test_detail_endian.test | RUN | 0.170509 | 0.516818 | 0.714220 | 0.001878 | 0.002086 | 0.001770 |
| test_detail_chacha20.test | RUN | 0.186189 | 0.625953 | 0.738194 | 0.001502 | 0.001890 | 0.001591 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.161985 | 0.361263 | 0.617387 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.169872 | 0.374649 | 0.611622 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.281574 | 0.706983 | 1.084958 | 0.001955 | 0.002172 | 0.002122 |
| test_bench_random.test | RUN | 0.320702 | 0.931799 | 1.376844 | 0.008711 | 0.008390 | 0.008688 |
| test_entropy_error.test | RUN | 0.160356 | 0.432248 | 0.619815 | 0.001851 | 0.001842 | 0.001973 |
| test_detail_random_provider.test | RUN | 0.299977 | 0.736003 | 1.212036 | 0.001820 | 0.001755 | 0.002074 |
| test_constants.test | RUN | 0.238750 | 0.673562 | 0.924769 | 0.001748 | 0.001872 | 0.001768 |
| test_uuid_cx.test | COMPILE | 0.133586 | 0.308137 | 0.524105 | — | — | — |
| test_uuid_cx2.test | RUN | 0.247529 | 0.764527 | 1.009878 | 0.002070 | 0.001765 | 0.002096 |
| test_uuid_cx3.test | RUN | 0.218667 | 0.595422 | 0.936780 | 0.001780 | 0.001804 | 0.001784 |
| test_uuid_cx3_no_simd.test | RUN | 0.205067 | 0.554490 | 0.786634 | 0.001805 | 0.001854 | 0.001561 |
| test_hash_value_cx.test | RUN | 0.212548 | 0.549249 | 0.867760 | 0.001622 | 0.001842 | 0.002062 |
| test_string_generator_cx.test | RUN | 0.240818 | 0.663701 | 0.946830 | 0.001935 | 0.001822 | 0.002024 |
| test_string_generator_cx2.test | RUN | 0.293109 | 0.814130 | 1.083268 | 0.001722 | 0.002030 | 0.001728 |
| test_constants_cx.test | RUN | 0.202199 | 0.481946 | 0.830597 | 0.001772 | 0.001634 | 0.001796 |
| test_from_chars_cx.test | RUN | 0.243670 | 0.896944 | 1.024124 | 0.001706 | 0.002054 | 0.002020 |
| test_from_chars_cx2.test | RUN | 0.252942 | 1.087944 | 1.116777 | 0.001910 | 0.001451 | 0.002086 |
| test_to_chars_cx.test | RUN | 0.268926 | 1.000414 | 1.199240 | 0.001564 | 0.001790 | 0.001939 |
| test_uuid_from_string_cx.test | RUN | 0.259195 | 0.989449 | 1.082423 | 0.001371 | 0.001436 | 0.001504 |
| quick.test | RUN | 0.283550 | 0.790611 | 1.110537 | 0.001246 | 0.001358 | 0.001296 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.982× | 0.981×, 0.983× | 1.002× |
| clang | 0.990× | 0.989×, 0.991× | 0.988× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.001417s | 0.001454s | 0.001434s | byte equality observed |
| test_alignment.test | 10 | 0.001431s | 0.001407s | 0.001445s | byte equality observed |
| test_alignment_2.test | 10 | 0.001427s | 0.001417s | 0.001413s | byte equality observed |
| test_attribute_packed.test | 10 | 0.001411s | 0.001417s | 0.001388s | byte equality observed |
| test_bench_random.test | 3 | 0.008123s | 0.008087s | 0.008133s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.001473s | 0.001459s | 0.001462s | byte equality observed |
| test_comparison.test | 10 | 0.001457s | 0.001485s | 0.001458s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.001491s | 0.001508s | 0.001452s | byte equality observed |
| test_constants.test | 10 | 0.001445s | 0.001451s | 0.001452s | byte equality observed |
| test_constants_cx.test | 10 | 0.001397s | 0.001440s | 0.001401s | byte equality observed |
| test_data.test | 10 | 0.001444s | 0.001450s | 0.001442s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.001450s | 0.001465s | 0.001435s | byte equality observed |
| test_detail_endian.test | 10 | 0.001447s | 0.001445s | 0.001446s | byte equality observed |
| test_detail_md5.test | 10 | 0.001479s | 0.001500s | 0.001445s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.001428s | 0.001459s | 0.001447s | byte equality observed |
| test_detail_sha1.test | 3 | 0.012285s | 0.010247s | 0.010317s | byte equality observed |
| test_entropy_error.test | 10 | 0.001397s | 0.001392s | 0.001422s | byte equality observed |
| test_from_chars.test | 10 | 0.001401s | 0.001399s | 0.001408s | byte equality observed |
| test_from_chars_2.test | 10 | 0.001417s | 0.001397s | 0.001413s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.001444s | 0.001440s | 0.001432s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.001440s | 0.001442s | 0.001429s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.001438s | 0.001417s | 0.001461s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.001430s | 0.001418s | 0.001428s | byte equality observed |
| test_hash.test | 9 | 0.001494s | 0.001484s | 0.001442s | byte equality observed |
| test_hash_value.test | 5 | 0.005529s | 0.005401s | 0.005308s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.001444s | 0.001424s | 0.001421s | byte equality observed |
| test_include1.test | 10 | 0.000630s | 0.000641s | 0.001381s | byte equality observed |
| test_io.test | 10 | 0.001516s | 0.001474s | 0.001544s | byte equality observed |
| test_io_2.test | 10 | 0.001626s | 0.001630s | 0.001583s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.001632s | 0.001651s | 0.001629s | byte equality observed |
| test_io_no_simd.test | 10 | 0.001520s | 0.001509s | 0.001545s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.001470s | 0.001418s | 0.001436s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.001516s | 0.001466s | 0.001442s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.001484s | 0.001447s | 0.001485s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.001490s | 0.001514s | 0.001506s | byte equality observed |
| test_namespaces.test | 10 | 0.001429s | 0.001432s | 0.001462s | byte equality observed |
| test_nil_generator.test | 10 | 0.001442s | 0.001437s | 0.001428s | byte equality observed |
| test_pragma_pack.test | 10 | 0.001443s | 0.001430s | 0.001395s | byte equality observed |
| test_random_generator.test | 8 | 0.002850s | 0.002842s | 0.002831s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.001471s | 0.001450s | 0.001412s | byte equality observed |
| test_serialization.test | 10 | 0.001596s | 0.001520s | 0.001544s | byte equality observed |
| test_std_unordered.test | 10 | 0.001520s | 0.001536s | 0.001530s | byte equality observed |
| test_string_generator.test | 10 | 0.001596s | 0.001583s | 0.001562s | byte equality observed |
| test_string_generator_2.test | 10 | 0.001505s | 0.001442s | 0.001497s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.001452s | 0.001450s | 0.001417s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.001461s | 0.001443s | 0.001442s | byte equality observed |
| test_tagging.test | 10 | 0.001454s | 0.001446s | 0.001466s | byte equality observed |
| test_time_generator.test | 10 | 0.001474s | 0.001467s | 0.001460s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.002012s | 0.002113s | 0.002169s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001775s | 0.001833s | 0.001837s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004560s | 0.004343s | 0.004481s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.002023s | 0.002083s | 0.002150s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001763s | 0.001805s | 0.001825s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004667s | 0.004540s | 0.004529s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001747s | 0.001778s | 0.001819s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.001533s | 0.001553s | 0.001491s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002480s | 0.002481s | 0.002420s | byte equality observed |
| test_to_chars.test | 10 | 0.001520s | 0.001534s | 0.001539s | byte equality observed |
| test_to_chars_2.test | 10 | 0.001481s | 0.001467s | 0.001461s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.001475s | 0.001485s | 0.001478s | byte equality observed |
| test_to_chars_3.test | 10 | 0.001441s | 0.001426s | 0.001467s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.001465s | 0.001470s | 0.001474s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.001518s | 0.001535s | 0.001535s | byte equality observed |
| test_uuid.test | 10 | 0.001481s | 0.001460s | 0.001471s | byte equality observed |
| test_uuid_2.test | 10 | 0.001469s | 0.001442s | 0.001442s | byte equality observed |
| test_uuid_3.test | 10 | 0.001449s | 0.001442s | 0.001476s | byte equality observed |
| test_uuid_class.test | 10 | 0.001449s | 0.001489s | 0.001451s | byte equality observed |
| test_uuid_clock.test | 10 | 0.001433s | 0.001430s | 0.001430s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.001469s | 0.001468s | 0.001484s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.001436s | 0.001430s | 0.001428s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.001452s | 0.001447s | 0.001434s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.001450s | 0.001450s | 0.001419s | byte equality observed |
| test_uuid_from_string_2.test | 8 | 0.001890s | 0.001805s | 0.001881s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.001579s | 0.001530s | 0.001566s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.001429s | 0.001445s | 0.001448s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.001462s | 0.001493s | 0.001468s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.001450s | 0.001459s | 0.001427s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
