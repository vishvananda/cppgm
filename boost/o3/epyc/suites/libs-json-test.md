# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.730015 | 3.823865 | 3.304878 | 0.002667 | 0.002368 | 0.002279 |
| basic_parser.test | RUN | 4.214086 | 101.969876 | 55.062770 | 0.366546 | 0.143474 | 0.473296 |
| conversion.test | RUN | 0.575928 | 1.452297 | 1.564266 | 0.001739 | 0.001780 | 0.001387 |
| doc_background.test | RUN | 0.601994 | 1.526399 | 1.570646 | 0.001852 | 0.001614 | 0.001754 |
| doc_forward_conversion.test | RUN | 0.572042 | 1.812868 | 1.820271 | 0.001630 | 0.001818 | 0.001596 |
| doc_parsing.test | RUN | 0.556823 | 1.653240 | 1.597610 | 0.001976 | 0.001631 | 0.001778 |
| doc_quick_look.test | RUN | 0.718573 | 1.882038 | 2.173560 | 0.001540 | 0.001833 | 0.001531 |
| doc_serializing.test | RUN | 0.515875 | 1.392049 | 1.456532 | 0.001840 | 0.001492 | 0.001695 |
| doc_storage_ptr.test | RUN | 0.506333 | 1.476179 | 1.474589 | 0.001608 | 0.001548 | 0.001668 |
| doc_uses_allocator.test | RUN | 0.516960 | 1.355425 | 1.433139 | 0.001818 | 0.001865 | 0.003758 |
| doc_using_numbers.test | RUN | 0.561934 | 1.442276 | 1.671780 | 0.001693 | 0.001848 | 0.001780 |
| double.test | RUN | 0.611119 | 2.523341 | 1.773618 | 1.000070 | 0.944152 | 1.042584 |
| error.test | RUN | 0.428045 | 1.438978 | 1.278569 | 0.001790 | 0.001736 | 0.001775 |
| fwd.test | RUN | 0.499682 | 1.382134 | 1.619083 | 0.001734 | 0.001884 | 0.001712 |
| json.test | RUN | 0.515771 | 1.635162 | 1.669635 | 0.001798 | 0.002008 | 0.001408 |
| kind.test | RUN | 0.410820 | 1.351246 | 1.234147 | 0.001673 | 0.002016 | 0.001674 |
| memory_resource.test | RUN | 0.551013 | 1.704127 | 1.581838 | 0.001799 | 0.002004 | 0.001788 |
| monotonic_resource.test | RUN | 0.509380 | 1.575926 | 1.467008 | 0.002401 | 0.002379 | 0.002400 |
| natvis.test | RUN | 0.504634 | 1.556003 | 1.478177 | 0.001916 | 0.001821 | 0.001864 |
| null_resource.test | RUN | 0.419262 | 1.347975 | 1.178799 | 0.001869 | 0.001862 | 0.001704 |
| object.test | RUN | 0.843979 | 4.504587 | 3.680216 | 0.005271 | 0.004796 | 0.004891 |
| parse.test | RUN | 0.561429 | 2.195276 | 1.811805 | 0.002163 | 0.002321 | 0.002284 |
| parser.test | RUN | 0.538051 | 1.925753 | 1.720116 | 0.001816 | 0.001916 | 0.001902 |
| pilfer.test | RUN | 0.280266 | 0.883555 | 0.851032 | 0.001830 | 0.001435 | 0.001803 |
| pointer.test | RUN | 0.627584 | 2.551869 | 2.143486 | 0.001891 | 0.002240 | 0.001930 |
| result_for.test | RUN | 0.526277 | 1.569771 | 1.515123 | 0.001870 | 0.001826 | 0.001678 |
| serialize.test | RUN | 0.539537 | 1.656606 | 1.583736 | 0.001973 | 0.001919 | 0.001837 |
| serializer.test | RUN | 0.851116 | 4.546223 | 3.702480 | 0.002581 | 0.002790 | 0.002289 |
| snippets.test | RUN | 1.304243 | 6.321642 | 5.653192 | 0.002046 | 0.002093 | 0.002088 |
| static_resource.test | RUN | 0.514833 | 1.430525 | 1.475299 | 0.001892 | 0.001984 | 0.001831 |
| storage_ptr.test | RUN | 0.531724 | 1.597060 | 1.519129 | 0.001754 | 0.001918 | 0.001818 |
| stream_parser.test | RUN | 0.642256 | 2.956879 | 2.185925 | 0.058915 | 0.065404 | 0.061511 |
| string.test | RUN | 1.107957 | 7.222291 | 6.101770 | 0.002830 | 0.002616 | 0.002674 |
| string_view.test | RUN | 0.316112 | 0.967518 | 0.968509 | 0.001731 | 0.001822 | 0.001794 |
| value.test | RUN | 1.045468 | 7.743477 | 4.570025 | 0.003261 | 0.002770 | 0.003456 |
| value_from.test | RUN | 1.009791 | 4.334224 | 4.457787 | 0.002008 | 0.001962 | 0.001891 |
| value_stack.test | RUN | 0.495792 | 1.387821 | 1.452380 | 0.001873 | 0.001612 | 0.001932 |
| value_to.test | RUN | 2.333721 | 14.007761 | 10.806602 | 0.002980 | 0.002864 | 0.002550 |
| value_ref.test | RUN | 0.597471 | 1.852501 | 1.930759 | 0.002044 | 0.001956 | 0.001768 |
| utf8.test | RUN | 0.507244 | 1.249253 | 1.348017 | 0.001825 | 0.001769 | 0.001710 |
| visit.test | RUN | 0.539839 | 2.045004 | 1.865797 | 0.001864 | 0.001878 | 0.001647 |
| d2s_intrinsics_test.test | RUN | 0.425049 | 1.202244 | 1.244728 | 0.001786 | 0.001730 | 0.001816 |
| d2s_table_test.test | RUN | 0.445724 | 1.346303 | 1.300808 | 0.001869 | 0.001966 | 0.001800 |
| d2s_test.test | RUN | 0.451896 | 1.652010 | 1.410213 | 0.001982 | 0.001897 | 0.001728 |
| parse_into.test | RUN | 14.406111 | 120.661473 | 69.492907 | 0.003232 | 0.003083 | 0.002751 |
| limits.test | RUN | 1.724936 | 9.922455 | 7.139692 | 0.002045 | 0.001952 | 0.002080 |
| header_only.test | RUN | 1.132753 | 7.814989 | 4.734599 | 0.001701 | 0.001700 | 0.001603 |
| no_exceptions.test | RUN | 1.682353 | 9.184430 | 6.735753 | 0.002013 | 0.001939 | 0.001801 |
| intrusive_macros.test | RUN | 1.426069 | 8.748895 | 5.457331 | 0.001476 | 0.001834 | 0.001841 |
| _gdb-printers.test | RUN | 0.246739 | 0.657471 | 0.657910 | 0.157548 | 0.239761 | 0.167549 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.883×† | 0.910×, 0.855× | 1.011× |
| clang | 1.071× | 1.049×, 1.094× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001549s | 0.001363s | 0.001591s | byte equality observed |
| basic_parser.test | 1 | 0.243648s | 0.171260s | 0.347283s | native test oracle; output varies |
| conversion.test | 10 | 0.000987s | 0.000894s | 0.001012s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000963s | 0.000925s | 0.000986s | byte equality observed |
| d2s_table_test.test | 10 | 0.000976s | 0.000944s | 0.001001s | byte equality observed |
| d2s_test.test | 10 | 0.001032s | 0.000971s | 0.001065s | byte equality observed |
| doc_background.test | 10 | 0.000980s | 0.000889s | 0.001015s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.001008s | 0.001015s | 0.001085s | byte equality observed |
| doc_parsing.test | 10 | 0.001020s | 0.001105s | 0.001069s | byte equality observed |
| doc_quick_look.test | 10 | 0.001007s | 0.001095s | 0.001024s | byte equality observed |
| doc_serializing.test | 10 | 0.000984s | 0.000911s | 0.000986s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.001014s | 0.001204s | 0.001020s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.001029s | 0.001250s | 0.000981s | byte equality observed |
| doc_using_numbers.test | 10 | 0.001022s | 0.001168s | 0.000976s | byte equality observed |
| double.test | 1 | 0.712442s | 0.656115s | 0.720124s | native test oracle; output varies |
| error.test | 10 | 0.001189s | 0.000981s | 0.001226s | byte equality observed |
| fwd.test | 10 | 0.000979s | 0.000926s | 0.001021s | byte equality observed |
| header_only.test | 10 | 0.000949s | 0.000889s | 0.000969s | byte equality observed |
| intrusive_macros.test | 10 | 0.001023s | 0.000953s | 0.001025s | byte equality observed |
| json.test | 10 | 0.001005s | 0.000929s | 0.001036s | byte equality observed |
| kind.test | 10 | 0.001018s | 0.000938s | 0.001039s | byte equality observed |
| limits.test | 10 | 0.001179s | 0.001111s | 0.001200s | byte equality observed |
| memory_resource.test | 10 | 0.000978s | 0.000974s | 0.001075s | byte equality observed |
| monotonic_resource.test | 10 | 0.001374s | 0.001203s | 0.001401s | byte equality observed |
| natvis.test | 10 | 0.001011s | 0.000964s | 0.001062s | byte equality observed |
| no_exceptions.test | 10 | 0.000993s | 0.000952s | 0.001037s | byte equality observed |
| null_resource.test | 10 | 0.001040s | 0.000995s | 0.001068s | byte equality observed |
| object.test | 7 | 0.003252s | 0.002590s | 0.003222s | native test oracle; output varies |
| parse.test | 10 | 0.001482s | 0.001328s | 0.001510s | byte equality observed |
| parse_into.test | 6 | 0.002655s | 0.002341s | 0.002743s | native test oracle; output varies |
| parser.test | 10 | 0.001141s | 0.001066s | 0.001263s | byte equality observed |
| pilfer.test | 10 | 0.000967s | 0.000936s | 0.001032s | byte equality observed |
| pointer.test | 10 | 0.001146s | 0.001104s | 0.001224s | byte equality observed |
| result_for.test | 10 | 0.000993s | 0.000922s | 0.000995s | byte equality observed |
| serialize.test | 10 | 0.001047s | 0.001004s | 0.001080s | byte equality observed |
| serializer.test | 10 | 0.001549s | 0.001505s | 0.001708s | byte equality observed |
| snippets.test | 10 | 0.001182s | 0.001138s | 0.001248s | byte equality observed |
| static_resource.test | 10 | 0.001060s | 0.001030s | 0.001114s | byte equality observed |
| storage_ptr.test | 10 | 0.001042s | 0.001006s | 0.001062s | byte equality observed |
| stream_parser.test | 1 | 0.043686s | 0.046183s | 0.040078s | native test oracle; output varies |
| string.test | 9 | 0.001645s | 0.001363s | 0.001838s | byte equality observed |
| string_view.test | 6 | 0.000987s | 0.000927s | 0.001047s | byte equality observed |
| utf8.test | 10 | 0.000986s | 0.000955s | 0.000997s | byte equality observed |
| value.test | 8 | 0.001877s | 0.001761s | 0.002109s | native test oracle; output varies |
| value_from.test | 10 | 0.001155s | 0.001104s | 0.001203s | native test oracle; output varies |
| value_ref.test | 10 | 0.001021s | 0.001043s | 0.001108s | byte equality observed |
| value_stack.test | 10 | 0.001006s | 0.001012s | 0.001054s | byte equality observed |
| value_to.test | 10 | 0.001634s | 0.001619s | 0.001778s | native test oracle; output varies |
| visit.test | 10 | 0.001042s | 0.001006s | 0.001078s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
