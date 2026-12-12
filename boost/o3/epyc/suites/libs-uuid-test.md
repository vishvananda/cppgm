# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.564851 | 1.333351 | 2.250385 | 0.000825 | 0.000906 | 0.001987 |
| test_uuid.test | RUN | 0.369896 | 1.050288 | 1.526379 | 0.002058 | 0.002050 | 0.001955 |
| test_uuid_no_simd.test | RUN | 0.343940 | 1.056359 | 1.390989 | 0.001958 | 0.001873 | 0.001952 |
| test_uuid_2.test | RUN | 0.255385 | 0.730535 | 1.025740 | 0.001928 | 0.001909 | 0.001837 |
| test_uuid_3.test | RUN | 0.207539 | 0.524149 | 0.784184 | 0.002055 | 0.002155 | 0.001878 |
| test_alignment.test | RUN | 0.189283 | 0.486061 | 0.733364 | 0.002016 | 0.002042 | 0.002031 |
| test_alignment_2.test | RUN | 0.202247 | 0.500445 | 0.767420 | 0.001922 | 0.002155 | 0.001738 |
| test_attribute_packed.test | RUN | 0.190522 | 0.489034 | 0.727378 | 0.001857 | 0.001885 | 0.001884 |
| test_pragma_pack.test | RUN | 0.189001 | 0.486662 | 0.735510 | 0.001867 | 0.001968 | 0.001988 |
| test_data.test | RUN | 0.234124 | 0.892670 | 1.044902 | 0.001928 | 0.002084 | 0.002057 |
| test_comparison.test | RUN | 0.341803 | 1.019443 | 1.453669 | 0.002102 | 0.001963 | 0.001929 |
| test_comparison_no_simd.test | RUN | 0.318820 | 1.160177 | 1.236302 | 0.001891 | 0.001699 | 0.001944 |
| test_io.test | RUN | 0.409749 | 1.896479 | 2.030392 | 0.002574 | 0.002061 | 0.002106 |
| test_io_no_simd.test | RUN | 0.395635 | 1.831808 | 1.935167 | 0.001894 | 0.001887 | 0.002186 |
| test_io_2.test | RUN | 0.315172 | 1.912589 | 1.467892 | 0.001844 | 0.002166 | 0.002052 |
| test_io_2_no_simd.test | RUN | 0.286625 | 1.838444 | 1.259698 | 0.001870 | 0.002020 | 0.002194 |
| test_to_chars.test | RUN | 0.291348 | 1.246566 | 1.308506 | 0.001996 | 0.002206 | 0.002069 |
| test_to_chars_no_simd.test | RUN | 0.286882 | 1.269669 | 1.272880 | 0.002103 | 0.001952 | 0.002157 |
| test_to_chars_2.test | RUN | 0.341951 | 2.217721 | 1.561296 | 0.001903 | 0.002035 | 0.001404 |
| test_to_chars_2_no_simd.test | RUN | 0.356355 | 2.370334 | 1.429602 | 0.001814 | 0.002120 | 0.002054 |
| test_to_chars_3.test | RUN | 0.240926 | 0.813249 | 0.964071 | 0.001652 | 0.001766 | 0.001927 |
| test_from_chars.test | RUN | 0.265445 | 1.172370 | 1.145274 | 0.001710 | 0.001884 | 0.001974 |
| test_from_chars_no_simd.test | RUN | 0.218539 | 0.943678 | 0.925657 | 0.001791 | 0.001764 | 0.001818 |
| test_from_chars_2.test | RUN | 0.254224 | 1.113520 | 1.057384 | 0.001848 | 0.001954 | 0.001543 |
| test_from_chars_2_no_simd.test | RUN | 0.211216 | 0.848457 | 0.898712 | 0.001691 | 0.001884 | 0.001724 |
| test_uuid_from_string.test | RUN | 0.303947 | 1.200699 | 1.322839 | 0.001562 | 0.002126 | 0.001776 |
| test_uuid_from_string_2.test | RUN | 0.268932 | 1.100807 | 1.127963 | 0.002194 | 0.002550 | 0.002020 |
| test_uuid_from_string_3.test | RUN | 0.270076 | 1.096852 | 1.166597 | 0.002072 | 0.002051 | 0.002142 |
| test_uuid_clock.test | RUN | 0.178134 | 0.450885 | 0.742413 | 0.001950 | 0.002148 | 0.001777 |
| test_nil_generator.test | RUN | 0.207215 | 0.536864 | 0.819442 | 0.001753 | 0.002034 | 0.001868 |
| test_string_generator.test | RUN | 0.262571 | 0.890534 | 1.112418 | 0.001637 | 0.002140 | 0.001998 |
| test_string_generator_2.test | RUN | 0.322968 | 1.215478 | 1.275854 | 0.001816 | 0.001890 | 0.001959 |
| test_random_generator.test | RUN | 0.440281 | 2.373159 | 1.928094 | 0.003222 | 0.003336 | 0.003512 |
| test_random_generator_2.test | RUN | 0.321481 | 0.914730 | 1.325178 | 0.001754 | 0.002168 | 0.001954 |
| test_name_generator.test | RUN | 0.281869 | 3.097513 | 1.374093 | 0.001773 | 0.001869 | 0.001747 |
| test_namespaces.test | RUN | 0.234397 | 0.662991 | 0.909374 | 0.001612 | 0.002020 | 0.001709 |
| test_name_generator_md5.test | RUN | 0.289742 | 1.433727 | 1.367419 | 0.001961 | 0.002094 | 0.002124 |
| test_name_generator_sha1.test | RUN | 0.278387 | 4.552900 | 1.291861 | 0.001982 | 0.001992 | 0.001992 |
| test_time_generator.test | RUN | 0.302166 | 0.911214 | 1.331661 | 0.001811 | 0.002079 | 0.001970 |
| test_time_generator_v1.test | RUN | 0.342181 | 0.968650 | 1.433545 | 0.002224 | 0.002494 | 0.002880 |
| test_time_generator_v1_2.test | RUN | 0.340024 | 0.938187 | 1.395211 | 0.002209 | 0.002404 | 0.002403 |
| test_time_generator_v1_3.test | RUN | 0.377821 | 0.982572 | 1.526013 | 0.005306 | 0.005102 | 0.004078 |
| test_time_generator_v6.test | RUN | 0.337834 | 1.011940 | 1.471361 | 0.002378 | 0.002627 | 0.002830 |
| test_time_generator_v6_2.test | RUN | 0.347543 | 0.954738 | 1.390721 | 0.002152 | 0.002617 | 0.002394 |
| test_time_generator_v6_3.test | RUN | 0.372892 | 0.997956 | 1.552075 | 0.004776 | 0.005280 | 0.005830 |
| test_time_generator_v7.test | RUN | 0.322317 | 1.004636 | 1.421338 | 0.002194 | 0.002248 | 0.002200 |
| test_time_generator_v7_2.test | RUN | 0.307863 | 0.898236 | 1.318608 | 0.002036 | 0.002107 | 0.002050 |
| test_time_generator_v7_3.test | RUN | 0.321843 | 1.146272 | 1.303314 | 0.002797 | 0.003111 | 0.002845 |
| test_serialization.test | RUN | 0.552660 | 1.671823 | 2.306417 | 0.002150 | 0.001775 | 0.002127 |
| test_tagging.test | RUN | 0.311458 | 1.092392 | 1.382618 | 0.001781 | 0.001934 | 0.001911 |
| test_uuid_class.test | RUN | 0.327712 | 0.960424 | 1.397027 | 0.001854 | 0.001840 | 0.001882 |
| test_uuid_in_map.test | RUN | 0.371247 | 1.106280 | 1.573273 | 0.001706 | 0.001883 | 0.001794 |
| test_hash.test | RUN | 0.378968 | 1.008976 | 1.439117 | 0.001873 | 0.001894 | 0.002125 |
| test_hash_value.test | RUN | 0.253398 | 0.704589 | 1.083457 | 0.005952 | 0.005810 | 0.006008 |
| test_std_unordered.test | RUN | 0.336401 | 1.135911 | 1.448963 | 0.001911 | 0.002132 | 0.002232 |
| test_boost_unordered.test | RUN | 0.463367 | 1.465902 | 1.839708 | 0.001714 | 0.001770 | 0.001781 |
| test_detail_md5.test | RUN | 0.216760 | 0.710975 | 1.056424 | 0.001879 | 0.002184 | 0.002086 |
| test_detail_sha1.test | RUN | 0.209058 | 0.918728 | 0.858262 | 0.013288 | 0.011229 | 0.011913 |
| test_detail_endian.test | RUN | 0.160092 | 0.510251 | 0.674948 | 0.001960 | 0.002030 | 0.002108 |
| test_detail_chacha20.test | RUN | 0.177039 | 0.627927 | 0.689596 | 0.001778 | 0.001704 | 0.002037 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.160855 | 0.361870 | 0.561834 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.167015 | 0.376864 | 0.579020 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.279033 | 0.728517 | 1.056248 | 0.001949 | 0.002172 | 0.001597 |
| test_bench_random.test | RUN | 0.303681 | 0.931252 | 1.350893 | 0.008557 | 0.008581 | 0.008368 |
| test_entropy_error.test | RUN | 0.157119 | 0.440959 | 0.625718 | 0.001848 | 0.001706 | 0.001653 |
| test_detail_random_provider.test | RUN | 0.302984 | 0.744061 | 1.241392 | 0.001660 | 0.002088 | 0.001634 |
| test_constants.test | RUN | 0.228909 | 0.686436 | 0.914737 | 0.001691 | 0.002250 | 0.001770 |
| test_uuid_cx.test | COMPILE | 0.132643 | 0.307295 | 0.474444 | — | — | — |
| test_uuid_cx2.test | RUN | 0.243435 | 0.773082 | 1.002916 | 0.001671 | 0.001871 | 0.001521 |
| test_uuid_cx3.test | RUN | 0.212662 | 0.596334 | 0.927537 | 0.001700 | 0.001940 | 0.001582 |
| test_uuid_cx3_no_simd.test | RUN | 0.200059 | 0.582568 | 0.825867 | 0.001642 | 0.001955 | 0.001699 |
| test_hash_value_cx.test | RUN | 0.208009 | 0.550528 | 0.779317 | 0.001734 | 0.001900 | 0.001400 |
| test_string_generator_cx.test | RUN | 0.235580 | 0.673442 | 0.895184 | 0.001948 | 0.001990 | 0.001966 |
| test_string_generator_cx2.test | RUN | 0.292772 | 0.821657 | 1.059595 | 0.001577 | 0.001908 | 0.001854 |
| test_constants_cx.test | RUN | 0.193120 | 0.469415 | 0.794547 | 0.001944 | 0.001582 | 0.001877 |
| test_from_chars_cx.test | RUN | 0.239956 | 0.910071 | 0.993210 | 0.001584 | 0.002134 | 0.001904 |
| test_from_chars_cx2.test | RUN | 0.251753 | 1.101339 | 1.103945 | 0.001980 | 0.001926 | 0.001833 |
| test_to_chars_cx.test | RUN | 0.260968 | 1.020925 | 1.125931 | 0.001728 | 0.001926 | 0.001987 |
| test_uuid_from_string_cx.test | RUN | 0.252945 | 1.036724 | 1.068872 | 0.001525 | 0.001495 | 0.001318 |
| quick.test | RUN | 0.293386 | 0.764279 | 1.147205 | 0.001376 | 0.001418 | 0.001266 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.983× | 0.985×, 0.981× | 1.009× |
| clang | 0.990× | 0.993×, 0.986× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.001429s | 0.001407s | 0.001424s | byte equality observed |
| test_alignment.test | 10 | 0.001434s | 0.001400s | 0.001412s | byte equality observed |
| test_alignment_2.test | 10 | 0.001379s | 0.001419s | 0.001380s | byte equality observed |
| test_attribute_packed.test | 10 | 0.001370s | 0.001423s | 0.001356s | byte equality observed |
| test_bench_random.test | 3 | 0.008195s | 0.008199s | 0.008189s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.001447s | 0.001426s | 0.001477s | byte equality observed |
| test_comparison.test | 10 | 0.001429s | 0.001439s | 0.001440s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.001449s | 0.001484s | 0.001461s | byte equality observed |
| test_constants.test | 10 | 0.001441s | 0.001440s | 0.001404s | byte equality observed |
| test_constants_cx.test | 10 | 0.001397s | 0.001445s | 0.001415s | byte equality observed |
| test_data.test | 10 | 0.001457s | 0.001428s | 0.001426s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.001454s | 0.001434s | 0.001428s | byte equality observed |
| test_detail_endian.test | 10 | 0.001423s | 0.001371s | 0.001419s | byte equality observed |
| test_detail_md5.test | 10 | 0.001503s | 0.001454s | 0.001449s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.001423s | 0.001418s | 0.001422s | byte equality observed |
| test_detail_sha1.test | 3 | 0.012154s | 0.010381s | 0.010308s | byte equality observed |
| test_entropy_error.test | 10 | 0.001397s | 0.001396s | 0.001396s | byte equality observed |
| test_from_chars.test | 10 | 0.001399s | 0.001340s | 0.001351s | byte equality observed |
| test_from_chars_2.test | 10 | 0.001409s | 0.001377s | 0.001376s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.001422s | 0.001436s | 0.001456s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.001407s | 0.001407s | 0.001409s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.001407s | 0.001444s | 0.001416s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.001439s | 0.001398s | 0.001435s | byte equality observed |
| test_hash.test | 10 | 0.001471s | 0.001447s | 0.001424s | byte equality observed |
| test_hash_value.test | 4 | 0.005403s | 0.005390s | 0.005258s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.001433s | 0.001405s | 0.001414s | byte equality observed |
| test_include1.test | 10 | 0.000632s | 0.000641s | 0.001393s | byte equality observed |
| test_io.test | 10 | 0.001509s | 0.001508s | 0.001497s | byte equality observed |
| test_io_2.test | 10 | 0.001600s | 0.001596s | 0.001588s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.001639s | 0.001643s | 0.001634s | byte equality observed |
| test_io_no_simd.test | 10 | 0.001549s | 0.001523s | 0.001511s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.001470s | 0.001439s | 0.001422s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.001500s | 0.001505s | 0.001449s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.001486s | 0.001474s | 0.001454s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.001499s | 0.001534s | 0.001473s | byte equality observed |
| test_namespaces.test | 10 | 0.001411s | 0.001423s | 0.001411s | byte equality observed |
| test_nil_generator.test | 10 | 0.001418s | 0.001425s | 0.001417s | byte equality observed |
| test_pragma_pack.test | 10 | 0.001399s | 0.001428s | 0.001377s | byte equality observed |
| test_random_generator.test | 8 | 0.002850s | 0.002820s | 0.002808s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.001438s | 0.001421s | 0.001420s | byte equality observed |
| test_serialization.test | 10 | 0.001577s | 0.001535s | 0.001520s | byte equality observed |
| test_std_unordered.test | 10 | 0.001527s | 0.001500s | 0.001517s | byte equality observed |
| test_string_generator.test | 10 | 0.001562s | 0.001559s | 0.001550s | byte equality observed |
| test_string_generator_2.test | 10 | 0.001470s | 0.001466s | 0.001439s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.001445s | 0.001424s | 0.001410s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.001438s | 0.001438s | 0.001438s | byte equality observed |
| test_tagging.test | 10 | 0.001435s | 0.001469s | 0.001445s | byte equality observed |
| test_time_generator.test | 10 | 0.001453s | 0.001468s | 0.001449s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.002006s | 0.002152s | 0.002105s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001760s | 0.001807s | 0.001815s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004584s | 0.004551s | 0.004536s | byte equality observed |
| test_time_generator_v6.test | 9 | 0.002013s | 0.002122s | 0.002088s | byte equality observed |
| test_time_generator_v6_2.test | 9 | 0.001768s | 0.001834s | 0.001809s | byte equality observed |
| test_time_generator_v6_3.test | 5 | 0.004626s | 0.004591s | 0.004603s | byte equality observed |
| test_time_generator_v7.test | 9 | 0.001737s | 0.001824s | 0.001754s | byte equality observed |
| test_time_generator_v7_2.test | 8 | 0.001515s | 0.001526s | 0.001509s | byte equality observed |
| test_time_generator_v7_3.test | 6 | 0.002468s | 0.002456s | 0.002478s | byte equality observed |
| test_to_chars.test | 10 | 0.001505s | 0.001526s | 0.001489s | byte equality observed |
| test_to_chars_2.test | 10 | 0.001487s | 0.001484s | 0.001428s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.001468s | 0.001470s | 0.001452s | byte equality observed |
| test_to_chars_3.test | 10 | 0.001436s | 0.001461s | 0.001468s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.001460s | 0.001471s | 0.001460s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.001532s | 0.001512s | 0.001522s | byte equality observed |
| test_uuid.test | 10 | 0.001456s | 0.001455s | 0.001410s | byte equality observed |
| test_uuid_2.test | 10 | 0.001459s | 0.001432s | 0.001401s | byte equality observed |
| test_uuid_3.test | 10 | 0.001419s | 0.001448s | 0.001426s | byte equality observed |
| test_uuid_class.test | 10 | 0.001460s | 0.001488s | 0.001456s | byte equality observed |
| test_uuid_clock.test | 10 | 0.001440s | 0.001423s | 0.001411s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.001462s | 0.001433s | 0.001431s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.001427s | 0.001378s | 0.001421s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.001446s | 0.001440s | 0.001449s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.001456s | 0.001437s | 0.001422s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.001836s | 0.001850s | 0.001876s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.001540s | 0.001520s | 0.001548s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.001445s | 0.001461s | 0.001391s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.001457s | 0.001489s | 0.001425s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.001429s | 0.001450s | 0.001420s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
