# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.523724 | 3.514912 | 2.864421 | 0.001843 | 0.001783 | 0.001633 |
| any_completion_executor_select.test | RUN | 0.529256 | 3.489019 | 3.031925 | 0.001627 | 0.002064 | 0.001563 |
| any_completion_handler.test | RUN | 0.594261 | 3.224967 | 2.621370 | 0.001338 | 0.001861 | 0.001272 |
| any_completion_handler_select.test | RUN | 0.593402 | 3.292742 | 2.833701 | 0.001384 | 0.001543 | 0.001381 |
| any_io_executor.test | RUN | 0.546633 | 3.731773 | 3.188678 | 0.001959 | 0.002171 | 0.001897 |
| any_io_executor_select.test | RUN | 0.560250 | 3.720396 | 3.274040 | 0.001626 | 0.001720 | 0.001630 |
| append.test | RUN | 0.505510 | 2.967045 | 2.356897 | 0.001225 | 0.001541 | 0.001360 |
| append_select.test | RUN | 0.517043 | 3.045713 | 2.380103 | 0.001308 | 0.001692 | 0.001422 |
| as_tuple.test | RUN | 0.658439 | 3.615905 | 3.336582 | 0.001516 | 0.001725 | 0.001424 |
| as_tuple_select.test | RUN | 0.667104 | 3.549153 | 3.323035 | 0.001272 | 0.001520 | 0.001298 |
| associated_allocator.test | LINK | 0.124431 | 0.295154 | 0.350218 | — | — | — |
| associated_allocator_select.test | LINK | 0.128487 | 0.293122 | 0.356388 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.140672 | 0.314419 | 0.389670 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.141958 | 0.315015 | 0.384359 | — | — | — |
| associated_executor.test | LINK | 0.203108 | 0.551487 | 0.658727 | — | — | — |
| associated_executor_select.test | LINK | 0.203242 | 0.546835 | 0.660505 | — | — | — |
| associated_immediate_executor.test | LINK | 0.187055 | 0.512219 | 0.578618 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.184963 | 0.509721 | 0.576171 | — | — | — |
| associator.test | LINK | 0.103819 | 0.241074 | 0.287331 | — | — | — |
| associator_select.test | LINK | 0.103696 | 0.243727 | 0.287041 | — | — | — |
| awaitable.test | LINK | 0.103504 | 0.242549 | 0.289418 | — | — | — |
| awaitable_select.test | LINK | 0.104543 | 0.240649 | 0.281718 | — | — | — |
| basic_datagram_socket.test | LINK | 0.325130 | 0.768259 | 1.081615 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.331143 | 0.802237 | 1.117475 | — | — | — |
| basic_deadline_timer.test | LINK | 0.386550 | 0.912008 | 1.238816 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.396105 | 0.927971 | 1.271991 | — | — | — |
| basic_file.test | LINK | 0.108353 | 0.238769 | 0.285811 | — | — | — |
| basic_file_select.test | LINK | 0.105410 | 0.242725 | 0.286732 | — | — | — |
| basic_random_access_file.test | LINK | 0.109122 | 0.245652 | 0.284245 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.107322 | 0.245498 | 0.285791 | — | — | — |
| basic_raw_socket.test | LINK | 0.329827 | 0.781195 | 1.095697 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.337145 | 0.802971 | 1.113554 | — | — | — |
| basic_readable_pipe.test | LINK | 0.318051 | 0.747754 | 0.937803 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.332148 | 0.804761 | 1.146980 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.331930 | 0.777234 | 1.098041 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.337815 | 0.784832 | 1.112593 | — | — | — |
| basic_signal_set.test | LINK | 0.304713 | 0.720142 | 0.853413 | — | — | — |
| basic_signal_set_select.test | LINK | 0.322014 | 0.767373 | 1.073444 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.325156 | 0.778861 | 1.093436 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.341747 | 0.800344 | 1.125431 | — | — | — |
| basic_stream_file.test | LINK | 0.102310 | 0.242444 | 0.296433 | — | — | — |
| basic_stream_file_select.test | LINK | 0.104695 | 0.244130 | 0.291958 | — | — | — |
| basic_stream_socket.test | LINK | 0.330433 | 0.774265 | 1.092939 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.339546 | 0.798940 | 1.124752 | — | — | — |
| basic_streambuf.test | LINK | 0.159809 | 0.349566 | 0.421806 | — | — | — |
| basic_streambuf_select.test | LINK | 0.160255 | 0.351683 | 0.424458 | — | — | — |
| basic_waitable_timer.test | LINK | 0.307690 | 0.727603 | 1.025589 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.311406 | 0.746506 | 1.044110 | — | — | — |
| basic_writable_pipe.test | LINK | 0.315312 | 0.737342 | 0.950958 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.329024 | 0.787003 | 1.164887 | — | — | — |
| bind_allocator.test | RUN | 0.561237 | 2.983266 | 2.561476 | 0.002180 | 0.001957 | 0.001793 |
| bind_allocator_select.test | RUN | 0.568720 | 3.055733 | 2.560787 | 0.001317 | 0.001351 | 0.001404 |
| bind_cancellation_slot.test | RUN | 0.571895 | 3.066124 | 2.649870 | 0.001048 | 0.001082 | 0.000930 |
| bind_cancellation_slot_select.test | RUN | 0.589431 | 3.056765 | 2.517271 | 0.001022 | 0.001088 | 0.000972 |
| bind_executor.test | RUN | 0.392408 | 2.091226 | 1.664365 | 0.001748 | 0.001679 | 0.001594 |
| bind_executor_select.test | RUN | 0.396779 | 2.121362 | 1.620397 | 0.001536 | 0.001696 | 0.001473 |
| bind_immediate_executor.test | RUN | 0.291194 | 1.741040 | 1.033172 | 0.001032 | 0.000986 | 0.000925 |
| bind_immediate_executor_select.test | RUN | 0.298899 | 1.686078 | 1.128636 | 0.000948 | 0.001011 | 0.000898 |
| buffer.test | RUN | 0.173746 | 0.713494 | 0.610483 | 0.001012 | 0.000978 | 0.000866 |
| buffer_select.test | RUN | 0.171864 | 0.699782 | 0.600697 | 0.000963 | 0.000955 | 0.000871 |
| buffer_registration.test | LINK | 0.131979 | 0.349100 | 0.355435 | — | — | — |
| buffer_registration_select.test | LINK | 0.131089 | 0.346887 | 0.351744 | — | — | — |
| buffered_read_stream.test | RUN | 0.672542 | 4.702430 | 3.546442 | 0.001267 | 0.001903 | 0.001585 |
| buffered_read_stream_select.test | RUN | 0.682243 | 4.704917 | 3.642595 | 0.001222 | 0.001762 | 0.001523 |
| buffered_stream.test | RUN | 0.935996 | 7.453572 | 6.514273 | 0.001687 | 0.001702 | 0.001644 |
| buffered_stream_select.test | RUN | 0.986144 | 7.470842 | 6.328117 | 0.001819 | 0.001797 | 0.001583 |
| buffered_write_stream.test | RUN | 1.112640 | 6.448207 | 5.579249 | 0.001942 | 0.001946 | 0.001454 |
| buffered_write_stream_select.test | RUN | 1.127193 | 6.512620 | 5.374401 | 0.001634 | 0.001781 | 0.001377 |
| buffers_iterator.test | RUN | 0.329868 | 0.565628 | 0.881688 | 0.001284 | 0.001421 | 0.001232 |
| buffers_iterator_select.test | RUN | 0.325268 | 0.552087 | 0.883022 | 0.001180 | 0.001271 | 0.001179 |
| cancel_after.test | RUN | 0.920291 | 5.003180 | 3.990601 | 0.003690 | 0.003991 | 0.002863 |
| cancel_after_select.test | RUN | 0.935059 | 4.933360 | 3.969924 | 0.003588 | 0.003677 | 0.002685 |
| cancel_at.test | RUN | 0.812078 | 4.403762 | 3.965946 | 0.003112 | 0.003260 | 0.002290 |
| cancel_at_select.test | RUN | 0.821106 | 4.410720 | 3.922577 | 0.003343 | 0.003338 | 0.002237 |
| cancellation_signal.test | LINK | 0.092852 | 0.203752 | 0.304530 | — | — | — |
| cancellation_signal_select.test | LINK | 0.093213 | 0.206133 | 0.360637 | — | — | — |
| cancellation_state.test | LINK | 0.099808 | 0.204168 | 0.367852 | — | — | — |
| cancellation_state_select.test | LINK | 0.140091 | 0.204682 | 0.364353 | — | — | — |
| cancellation_type.test | LINK | 0.104501 | 0.161425 | 0.282199 | — | — | — |
| cancellation_type_select.test | LINK | 0.104673 | 0.164243 | 0.289757 | — | — | — |
| co_composed.test | RUN | 0.108377 | 0.162609 | 0.279575 | 0.001203 | 0.001031 | 0.001149 |
| co_composed_select.test | RUN | 0.103410 | 0.163281 | 0.288300 | 0.001208 | 0.001476 | 0.001088 |
| co_spawn.test | LINK | 0.104945 | 0.213023 | 0.281488 | — | — | — |
| co_spawn_select.test | LINK | 0.105557 | 0.245881 | 0.289561 | — | — | — |
| completion_condition.test | LINK | 0.139321 | 0.373778 | 0.379049 | — | — | — |
| completion_condition_select.test | LINK | 0.136927 | 0.372647 | 0.380121 | — | — | — |
| compose.test | RUN | 0.692803 | 3.847755 | 3.256894 | 0.001897 | 0.002420 | 0.001705 |
| compose_select.test | RUN | 0.692810 | 3.773013 | 3.185647 | 0.001695 | 0.001544 | 0.001296 |
| composed.test | RUN | 0.676734 | 3.801942 | 3.180292 | 0.001505 | 0.001628 | 0.001307 |
| composed_select.test | RUN | 0.653933 | 3.749262 | 3.177959 | 0.001551 | 0.001638 | 0.001211 |
| config.test | RUN | 0.335932 | 2.469668 | 1.440819 | 0.001545 | 0.001510 | 0.001258 |
| config_select.test | RUN | 0.354115 | 2.540973 | 1.684995 | 0.001429 | 0.001308 | 0.001171 |
| connect.test | LINK | 1.116666 | 8.089454 | 6.824105 | — | — | — |
| connect_select.test | LINK | 1.123045 | 8.089299 | 6.790485 | — | — | — |
| connect_pipe.test | RUN | 0.588193 | 3.000839 | 2.510229 | 0.001442 | 0.001647 | 0.001168 |
| connect_pipe_select.test | RUN | 0.610441 | 3.142387 | 2.673899 | 0.001250 | 0.001466 | 0.001366 |
| consign.test | RUN | 0.505777 | 2.942392 | 2.330884 | 0.001373 | 0.001504 | 0.001348 |
| consign_select.test | RUN | 0.515129 | 3.009856 | 2.316184 | 0.001405 | 0.001468 | 0.001166 |
| coroutine.test | LINK | 0.107682 | 0.281036 | 0.318333 | — | — | — |
| coroutine_select.test | LINK | 0.113139 | 0.283956 | 0.325428 | — | — | — |
| deadline_timer.test | RUN | 0.758685 | 3.832415 | 3.348007 | 0.002761 | 0.003063 | 0.002609 |
| deadline_timer_select.test | RUN | 0.764604 | 3.822463 | 3.315999 | 0.002697 | 0.003040 | 0.002469 |
| deferred.test | RUN | 0.117206 | 0.257634 | 0.318137 | 0.001213 | 0.001294 | 0.001191 |
| deferred_select.test | RUN | 0.114822 | 0.260966 | 0.311713 | 0.001128 | 0.001471 | 0.001187 |
| detached.test | LINK | 0.129854 | 0.287166 | 0.347323 | — | — | — |
| detached_select.test | LINK | 0.135323 | 0.284241 | 0.344741 | — | — | — |
| disposition.test | RUN | 0.133999 | 0.709173 | 0.653477 | 0.000987 | 0.001467 | 0.001226 |
| disposition_select.test | RUN | 0.129102 | 0.700708 | 0.648579 | 0.000923 | 0.001376 | 0.001271 |
| error.test | RUN | 0.114840 | 0.676614 | 0.600684 | 0.001003 | 0.001507 | 0.001291 |
| error_select.test | RUN | 0.114625 | 0.673557 | 0.584658 | 0.000947 | 0.001451 | 0.001116 |
| file_base.test | LINK | 0.145787 | 0.559278 | 0.631768 | — | — | — |
| file_base_select.test | LINK | 0.143041 | 0.552900 | 0.559764 | — | — | — |
| fwd_first.test | LINK | 0.333943 | 0.932158 | 1.118733 | — | — | — |
| fwd_last.test | LINK | 0.333365 | 0.844751 | 1.111431 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.124974 | 0.322096 | 0.403036 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.122715 | 0.322747 | 0.402554 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.564850 | 3.008315 | 2.349758 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.560059 | 3.113259 | 2.321091 | — | — | — |
| generic_raw_protocol.test | LINK | 0.567932 | 3.027405 | 2.371666 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.567632 | 3.127642 | 2.326926 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.494799 | 2.561229 | 2.017769 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.493200 | 2.603454 | 1.987257 | — | — | — |
| generic_stream_protocol.test | LINK | 0.519071 | 2.764168 | 2.140951 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.517006 | 2.823892 | 2.126973 | — | — | — |
| high_resolution_timer.test | LINK | 0.223520 | 0.483433 | 0.618728 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.217772 | 0.497271 | 0.623965 | — | — | — |
| immediate.test | LINK | 0.145819 | 0.372542 | 0.383377 | — | — | — |
| immediate_select.test | LINK | 0.147353 | 0.372018 | 0.377674 | — | — | — |
| inline_executor.test | RUN | 0.180914 | 0.586797 | 0.571840 | 0.000963 | 0.001043 | 0.000845 |
| inline_executor_select.test | RUN | 0.180783 | 0.588395 | 0.574045 | 0.000959 | 0.001032 | 0.000852 |
| inline_or_executor.test | RUN | 0.299806 | 1.783276 | 1.151842 | 0.000980 | 0.001075 | 0.000886 |
| inline_or_executor_select.test | RUN | 0.306528 | 1.832516 | 1.258457 | 0.000985 | 0.001055 | 0.000857 |
| io_context.test | RUN | 0.445755 | 2.749566 | 2.033767 | 0.002617 | 0.002064 | 0.001697 |
| io_context_select.test | RUN | 0.449853 | 2.684409 | 2.010575 | 0.001733 | 0.001950 | 0.001516 |
| io_context_strand.test | RUN | 0.428506 | 2.311550 | 1.797757 | 0.001786 | 0.001699 | 0.001831 |
| io_context_strand_select.test | RUN | 0.434600 | 2.270701 | 1.769332 | 0.001682 | 0.001693 | 0.001671 |
| ip_address.test | LINK | 0.153087 | 0.521600 | 0.793902 | — | — | — |
| ip_address_select.test | LINK | 0.151877 | 0.514032 | 0.806585 | — | — | — |
| ip_address_v4.test | LINK | 0.154639 | 0.544490 | 0.907965 | — | — | — |
| ip_address_v4_select.test | LINK | 0.153490 | 0.544690 | 0.910355 | — | — | — |
| ip_address_v6.test | LINK | 0.177927 | 0.717494 | 1.077846 | — | — | — |
| ip_address_v6_select.test | LINK | 0.177323 | 0.719635 | 1.074702 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.132002 | 0.346127 | 0.690434 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.130307 | 0.337892 | 0.689167 | — | — | — |
| ip_basic_resolver.test | LINK | 0.215280 | 0.494263 | 1.028669 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.219831 | 0.503016 | 1.059255 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.072836 | 0.182762 | 0.292941 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.072160 | 0.188609 | 0.291308 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.130152 | 0.464359 | 0.675931 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.129940 | 0.497140 | 0.667465 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.124931 | 0.460638 | 0.657359 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.125172 | 0.487592 | 0.645996 | — | — | — |
| ip_host_name.test | RUN | 0.134450 | 0.647347 | 0.739894 | 0.000973 | 0.001327 | 0.001200 |
| ip_host_name_select.test | RUN | 0.134457 | 0.653420 | 0.731865 | 0.000922 | 0.001473 | 0.001270 |
| ip_icmp.test | RUN | 0.715819 | 6.396772 | 4.976124 | 0.000950 | 0.001340 | 0.001188 |
| ip_icmp_select.test | RUN | 0.712260 | 6.557295 | 4.865338 | 0.001015 | 0.001370 | 0.001194 |
| ip_multicast.test | RUN | 0.389727 | 3.171527 | 2.772013 | 0.001157 | 0.001425 | 0.001408 |
| ip_multicast_select.test | RUN | 0.395492 | 3.128239 | 2.742447 | 0.001137 | 0.001472 | 0.001398 |
| ip_resolver_query_base.test | LINK | 0.084272 | 0.265468 | 0.312397 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.082295 | 0.265104 | 0.309907 | — | — | — |
| ip_tcp.test | RUN | 1.062103 | 9.507703 | 7.707554 | 0.001397 | 0.001934 | 0.001756 |
| ip_tcp_select.test | RUN | 1.070028 | 9.881252 | 7.436285 | 0.001288 | 0.002104 | 0.001678 |
| ip_udp.test | RUN | 0.771873 | 6.709358 | 5.244456 | 0.001074 | 0.001546 | 0.001519 |
| ip_udp_select.test | RUN | 0.768080 | 6.879049 | 5.146737 | 0.001190 | 0.001757 | 0.001362 |
| ip_unicast.test | RUN | 0.365172 | 2.888062 | 2.432458 | 0.001064 | 0.001601 | 0.001305 |
| ip_unicast_select.test | RUN | 0.370563 | 2.891061 | 2.387981 | 0.000977 | 0.001446 | 0.001140 |
| ip_v6_only.test | RUN | 0.378455 | 2.997823 | 2.544938 | 0.001104 | 0.001491 | 0.001445 |
| ip_v6_only_select.test | RUN | 0.385509 | 3.078297 | 2.505973 | 0.001261 | 0.001584 | 0.001446 |
| is_read_buffered.test | RUN | 0.252440 | 0.881260 | 1.311936 | 0.001015 | 0.001385 | 0.001178 |
| is_read_buffered_select.test | RUN | 0.256743 | 0.888027 | 1.314891 | 0.000973 | 0.001370 | 0.001333 |
| is_write_buffered.test | RUN | 0.255835 | 0.880592 | 1.267182 | 0.000961 | 0.001462 | 0.001194 |
| is_write_buffered_select.test | RUN | 0.258848 | 0.892346 | 1.291613 | 0.001102 | 0.001378 | 0.001164 |
| local_basic_endpoint.test | LINK | 0.125532 | 0.492402 | 0.652558 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.124920 | 0.480914 | 0.653226 | — | — | — |
| local_connect_pair.test | LINK | 0.350882 | 2.928114 | 2.280876 | — | — | — |
| local_connect_pair_select.test | LINK | 0.356908 | 2.881665 | 2.249834 | — | — | — |
| local_datagram_protocol.test | LINK | 0.481543 | 3.859963 | 3.228757 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.495079 | 3.895922 | 3.154666 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.494384 | 3.779816 | 3.183746 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.498211 | 3.814923 | 3.194623 | — | — | — |
| local_stream_protocol.test | LINK | 0.454526 | 3.617564 | 3.019108 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.469620 | 3.643215 | 2.970700 | — | — | — |
| placeholders.test | LINK | 0.079975 | 0.265172 | 0.314160 | — | — | — |
| placeholders_select.test | LINK | 0.080195 | 0.266576 | 0.312285 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.221178 | 0.752375 | 0.957580 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.230226 | 0.787879 | 1.163600 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.220783 | 0.746380 | 0.968733 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.230249 | 0.786069 | 1.170675 | — | — | — |
| posix_descriptor_base.test | LINK | 0.086330 | 0.276351 | 0.303612 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.086536 | 0.274326 | 0.314847 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.538601 | 3.678241 | 3.016956 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.556566 | 3.710801 | 3.058741 | — | — | — |
| prepend.test | RUN | 0.529197 | 2.944226 | 2.382806 | 0.001544 | 0.001387 | 0.001171 |
| prepend_select.test | RUN | 0.538927 | 3.021743 | 2.337304 | 0.001476 | 0.001507 | 0.001146 |
| random_access_file.test | LINK | 0.296397 | 0.664899 | 0.767084 | — | — | — |
| random_access_file_select.test | LINK | 0.313207 | 0.711765 | 0.958810 | — | — | — |
| read.test | RUN | 1.731902 | 18.625862 | 13.658498 | 0.001972 | 0.002002 | 0.001851 |
| read_select.test | RUN | 1.739669 | 18.536121 | 13.868424 | 0.001783 | 0.002225 | 0.002038 |
| read_at.test | RUN | 1.723560 | 24.599324 | 18.403368 | 0.002221 | 0.002512 | 0.002019 |
| read_at_select.test | RUN | 1.732285 | 24.453895 | 18.481916 | 0.002154 | 0.002318 | 0.002107 |
| read_until.test | RUN | 0.894521 | 7.250891 | 5.107921 | 0.001502 | 0.001815 | 0.001607 |
| read_until_select.test | RUN | 0.898166 | 7.398469 | 5.270420 | 0.001716 | 0.001724 | 0.001381 |
| readable_pipe.test | LINK | 0.552957 | 3.037084 | 2.374293 | — | — | — |
| readable_pipe_select.test | LINK | 0.572835 | 3.226040 | 2.525912 | — | — | — |
| recycling_allocator.test | RUN | 0.157436 | 0.423410 | 0.467677 | 0.000931 | 0.001547 | 0.001254 |
| recycling_allocator_select.test | RUN | 0.158096 | 0.424872 | 0.466016 | 0.001214 | 0.001443 | 0.001164 |
| redirect_disposition.test | LINK | 0.720491 | 4.231572 | 3.595058 | — | — | — |
| redirect_disposition_select.test | LINK | 0.739988 | 4.200690 | 3.588567 | — | — | — |
| redirect_error.test | LINK | 0.651738 | 3.542804 | 3.115068 | — | — | — |
| redirect_error_select.test | LINK | 0.666461 | 3.531179 | 3.109517 | — | — | — |
| registered_buffer.test | LINK | 0.157237 | 0.351019 | 0.419120 | — | — | — |
| registered_buffer_select.test | LINK | 0.152389 | 0.346676 | 0.420905 | — | — | — |
| signal_set.test | RUN | 0.532379 | 2.995102 | 2.248373 | 0.001491 | 0.001617 | 0.001216 |
| signal_set_select.test | RUN | 0.561439 | 3.081068 | 2.466399 | 0.001227 | 0.001443 | 0.001280 |
| signal_set_base.test | LINK | 0.123545 | 0.264736 | 0.301309 | — | — | — |
| signal_set_base_select.test | LINK | 0.124637 | 0.266191 | 0.301806 | — | — | — |
| socket_base.test | RUN | 0.648897 | 4.372162 | 3.372616 | 0.001606 | 0.001771 | 0.001714 |
| socket_base_select.test | RUN | 0.656806 | 4.256381 | 3.349164 | 0.001376 | 0.001476 | 0.001444 |
| spawn.test | RUN | 1.146583 | 7.261181 | 5.783357 | 0.001827 | 0.001699 | 0.001627 |
| spawn_select.test | RUN | 1.157965 | 7.232343 | 5.812607 | 0.001608 | 0.001721 | 0.001535 |
| static_thread_pool.test | RUN | 0.285372 | 0.658442 | 0.759476 | 0.001234 | 0.001525 | 0.001383 |
| static_thread_pool_select.test | RUN | 0.293382 | 0.712718 | 0.962932 | 0.001205 | 0.001448 | 0.001326 |
| steady_timer.test | LINK | 0.315061 | 0.726220 | 1.030925 | — | — | — |
| steady_timer_select.test | LINK | 0.317840 | 0.765431 | 1.063679 | — | — | — |
| strand.test | RUN | 0.707325 | 4.044461 | 3.460608 | 0.002193 | 0.002279 | 0.002030 |
| strand_select.test | RUN | 0.726667 | 4.007109 | 3.405420 | 0.002128 | 0.002181 | 0.001590 |
| stream_file.test | LINK | 0.297507 | 0.643628 | 0.759798 | — | — | — |
| stream_file_select.test | LINK | 0.305622 | 0.664528 | 0.971914 | — | — | — |
| streambuf.test | RUN | 0.158770 | 0.379381 | 0.534184 | 0.000993 | 0.001031 | 0.001149 |
| streambuf_select.test | RUN | 0.175580 | 0.375452 | 0.548162 | 0.000897 | 0.001057 | 0.000929 |
| system_timer.test | LINK | 0.454855 | 2.581797 | 2.211954 | — | — | — |
| system_timer_select.test | LINK | 0.462352 | 2.550233 | 2.029194 | — | — | — |
| system_context.test | LINK | 0.197234 | 0.431597 | 0.458938 | — | — | — |
| system_context_select.test | LINK | 0.203954 | 0.461585 | 0.581761 | — | — | — |
| system_executor.test | LINK | 0.269251 | 1.460821 | 0.939959 | — | — | — |
| system_executor_select.test | LINK | 0.277647 | 1.429598 | 1.050534 | — | — | — |
| this_coro.test | LINK | 0.075462 | 0.166904 | 0.182905 | — | — | — |
| this_coro_select.test | LINK | 0.074598 | 0.164822 | 0.183136 | — | — | — |
| thread_pool.test | RUN | 0.321874 | 1.890413 | 1.230540 | 0.001730 | 0.001700 | 0.001605 |
| thread_pool_select.test | RUN | 0.331360 | 1.908665 | 1.325802 | 0.001854 | 0.002245 | 0.001542 |
| time_traits.test | LINK | 0.167866 | 0.379313 | 0.377472 | — | — | — |
| time_traits_select.test | LINK | 0.166228 | 0.506390 | 0.373996 | — | — | — |
| ts_buffer.test | LINK | 0.160213 | 0.564714 | 0.398998 | — | — | — |
| ts_buffer_select.test | LINK | 0.158317 | 0.574790 | 0.399217 | — | — | — |
| ts_executor.test | LINK | 0.229347 | 0.797931 | 0.630191 | — | — | — |
| ts_executor_select.test | LINK | 0.239183 | 0.846682 | 0.758105 | — | — | — |
| ts_internet.test | LINK | 0.252507 | 0.877841 | 0.801302 | — | — | — |
| ts_internet_select.test | LINK | 0.252281 | 0.901213 | 1.077534 | — | — | — |
| ts_io_context.test | LINK | 0.200673 | 0.663644 | 0.766242 | — | — | — |
| ts_io_context_select.test | LINK | 0.210189 | 0.707644 | 0.972672 | — | — | — |
| ts_net.test | LINK | 0.295413 | 1.041586 | 1.541904 | — | — | — |
| ts_net_select.test | LINK | 0.301442 | 1.082463 | 1.580194 | — | — | — |
| ts_netfwd.test | LINK | 0.301888 | 1.052437 | 1.542751 | — | — | — |
| ts_netfwd_select.test | LINK | 0.316915 | 1.085327 | 1.582915 | — | — | — |
| ts_socket.test | LINK | 0.241981 | 0.820958 | 1.187866 | — | — | — |
| ts_socket_select.test | LINK | 0.248901 | 0.851569 | 1.229732 | — | — | — |
| ts_timer.test | LINK | 0.216592 | 0.748129 | 1.035417 | — | — | — |
| ts_timer_select.test | LINK | 0.222460 | 0.762995 | 1.067780 | — | — | — |
| use_awaitable.test | LINK | 0.072855 | 0.245773 | 0.294714 | — | — | — |
| use_awaitable_select.test | LINK | 0.074114 | 0.249003 | 0.293336 | — | — | — |
| wait_traits.test | LINK | 0.073663 | 0.249300 | 0.298532 | — | — | — |
| wait_traits_select.test | LINK | 0.073189 | 0.245684 | 0.288115 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.074338 | 0.247891 | 0.292558 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.074971 | 0.243189 | 0.291766 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.074933 | 0.243331 | 0.290100 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.073604 | 0.249435 | 0.285846 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.074223 | 0.243408 | 0.286195 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.073723 | 0.247928 | 0.289824 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.073663 | 0.243872 | 0.289284 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.073732 | 0.246934 | 0.283201 | — | — | — |
| windows_object_handle.test | LINK | 0.202905 | 0.678422 | 0.779614 | — | — | — |
| windows_object_handle_select.test | LINK | 0.213048 | 0.710871 | 0.973708 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.212030 | 0.706914 | 0.854070 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.223067 | 0.763609 | 1.055829 | — | — | — |
| windows_random_access_handle.test | LINK | 0.203013 | 0.682537 | 0.782891 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.214423 | 0.719353 | 0.979015 | — | — | — |
| windows_stream_handle.test | LINK | 0.202577 | 0.671012 | 0.777294 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.214041 | 0.725833 | 0.977223 | — | — | — |
| writable_pipe.test | LINK | 0.430811 | 3.009221 | 2.500153 | — | — | — |
| writable_pipe_select.test | LINK | 0.530551 | 3.151588 | 2.609962 | — | — | — |
| write.test | RUN | 1.728989 | 15.572177 | 13.830880 | 0.002078 | 0.001807 | 0.001945 |
| write_select.test | RUN | 1.734119 | 15.604321 | 13.939109 | 0.001834 | 0.001936 | 0.001787 |
| write_at.test | RUN | 1.762938 | 21.364585 | 17.589955 | 0.002258 | 0.002293 | 0.001974 |
| write_at_select.test | RUN | 1.763635 | 21.101497 | 17.610713 | 0.002106 | 0.002334 | 0.001958 |
| any_executor.test | RUN | 0.695708 | 7.020092 | 5.675666 | 0.001844 | 0.002282 | 0.001858 |
| blocking.test | RUN | 1.448896 | 9.160690 | 11.373536 | 0.003540 | 0.003342 | 0.003370 |
| blocking_adaptation.test | RUN | 0.756490 | 3.867797 | 5.073014 | 0.002146 | 0.002346 | 0.002340 |
| context_as.test | RUN | 0.436116 | 2.740236 | 1.759874 | 0.001546 | 0.001731 | 0.001349 |
| executor.test | RUN | 0.111689 | 0.254222 | 0.302053 | 0.001310 | 0.001332 | 0.001369 |
| inline_exception_handling.test | RUN | 1.428546 | 8.443256 | 10.815028 | 0.002470 | 0.002432 | 0.002425 |
| invocable_archetype.test | RUN | 0.108425 | 0.245630 | 0.306830 | 0.001454 | 0.001400 | 0.001287 |
| mapping.test | RUN | 1.519701 | 8.611163 | 11.457076 | 0.002556 | 0.002394 | 0.002526 |
| outstanding_work.test | RUN | 0.693904 | 3.738161 | 4.927933 | 0.002364 | 0.002174 | 0.002016 |
| prefer_only.test | RUN | 0.223703 | 1.481649 | 1.096259 | 0.001111 | 0.001590 | 0.001240 |
| relationship.test | RUN | 0.660675 | 3.164418 | 4.804623 | 0.001588 | 0.001577 | 0.001522 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.994× | 0.989×, 0.999× | 0.993× |
| clang | 1.001× | 0.997×, 1.004× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 10 | 0.001227s | 0.001253s | 0.001270s | byte equality observed |
| any_completion_executor_select.test | 8 | 0.001223s | 0.001253s | 0.001244s | byte equality observed |
| any_completion_handler.test | 10 | 0.001038s | 0.001043s | 0.001038s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001047s | 0.001047s | 0.001045s | byte equality observed |
| any_io_executor.test | 7 | 0.001210s | 0.001259s | 0.001248s | byte equality observed |
| any_io_executor_select.test | 3 | 0.001239s | 0.001241s | 0.001268s | byte equality observed |
| append.test | 10 | 0.001001s | 0.000993s | 0.001014s | byte equality observed |
| append_select.test | 10 | 0.000999s | 0.000983s | 0.000978s | byte equality observed |
| as_tuple.test | 10 | 0.001039s | 0.001054s | 0.001056s | byte equality observed |
| as_tuple_select.test | 10 | 0.000992s | 0.000986s | 0.000994s | byte equality observed |
| bind_allocator.test | 1 | 0.001494s | 0.001515s | 0.001523s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001152s | 0.001163s | 0.001240s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000919s | 0.000910s | 0.000923s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000808s | 0.000824s | 0.000825s | byte equality observed |
| bind_executor.test | 1 | 0.001533s | 0.001503s | 0.001566s | byte equality observed |
| bind_executor_select.test | 1 | 0.001807s | 0.001727s | 0.001691s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000923s | 0.000914s | 0.000915s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000892s | 0.000850s | 0.000862s | byte equality observed |
| buffer.test | 10 | 0.000857s | 0.000875s | 0.000856s | byte equality observed |
| buffer_select.test | 10 | 0.000838s | 0.000842s | 0.000841s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001049s | 0.001033s | 0.001066s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001025s | 0.001016s | 0.001015s | byte equality observed |
| buffered_stream.test | 10 | 0.001019s | 0.001034s | 0.001033s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001013s | 0.001024s | 0.000989s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001005s | 0.001034s | 0.001032s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001014s | 0.000985s | 0.000993s | byte equality observed |
| buffers_iterator.test | 10 | 0.000815s | 0.000845s | 0.000822s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000802s | 0.000769s | 0.000827s | byte equality observed |
| cancel_after.test | 1 | 0.003372s | 0.003074s | 0.003587s | byte equality observed |
| cancel_after_select.test | 1 | 0.002866s | 0.002629s | 0.002911s | byte equality observed |
| cancel_at.test | 1 | 0.003376s | 0.003342s | 0.003592s | byte equality observed |
| cancel_at_select.test | 1 | 0.003525s | 0.003132s | 0.003435s | byte equality observed |
| co_composed.test | 10 | 0.000864s | 0.000870s | 0.000889s | byte equality observed |
| co_composed_select.test | 10 | 0.000811s | 0.000782s | 0.000825s | byte equality observed |
| compose.test | 1 | 0.001550s | 0.001504s | 0.001590s | byte equality observed |
| compose_select.test | 1 | 0.001250s | 0.001224s | 0.001253s | byte equality observed |
| composed.test | 1 | 0.001804s | 0.001774s | 0.001912s | byte equality observed |
| composed_select.test | 1 | 0.001422s | 0.001341s | 0.001499s | byte equality observed |
| config.test | 10 | 0.000927s | 0.000937s | 0.000926s | byte equality observed |
| config_select.test | 10 | 0.000881s | 0.000869s | 0.000886s | byte equality observed |
| connect_pipe.test | 10 | 0.000902s | 0.000884s | 0.000888s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000905s | 0.000918s | 0.000889s | byte equality observed |
| consign.test | 10 | 0.000896s | 0.000902s | 0.000901s | byte equality observed |
| consign_select.test | 10 | 0.000851s | 0.000828s | 0.000859s | byte equality observed |
| deadline_timer.test | 1 | 0.002352s | 0.002209s | 0.002439s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002056s | 0.001986s | 0.002099s | byte equality observed |
| deferred.test | 10 | 0.000841s | 0.000829s | 0.000864s | byte equality observed |
| deferred_select.test | 10 | 0.000763s | 0.000740s | 0.000782s | byte equality observed |
| disposition.test | 10 | 0.000806s | 0.000786s | 0.000820s | byte equality observed |
| disposition_select.test | 10 | 0.000795s | 0.000788s | 0.000802s | byte equality observed |
| error.test | 10 | 0.000782s | 0.000776s | 0.000786s | byte equality observed |
| error_select.test | 10 | 0.000779s | 0.000765s | 0.000788s | byte equality observed |
| inline_executor.test | 10 | 0.000786s | 0.000781s | 0.000775s | byte equality observed |
| inline_executor_select.test | 10 | 0.000786s | 0.000780s | 0.000789s | byte equality observed |
| inline_or_executor.test | 10 | 0.000786s | 0.000797s | 0.000792s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000797s | 0.000791s | 0.000795s | byte equality observed |
| io_context.test | 1 | 0.001828s | 0.001775s | 0.001890s | byte equality observed |
| io_context_select.test | 1 | 0.002148s | 0.002162s | 0.002205s | byte equality observed |
| io_context_strand.test | 1 | 0.002193s | 0.002074s | 0.002182s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001785s | 0.001753s | 0.001847s | byte equality observed |
| ip_host_name.test | 10 | 0.000868s | 0.000856s | 0.000870s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000761s | 0.000775s | 0.000775s | byte equality observed |
| ip_icmp.test | 10 | 0.000789s | 0.000789s | 0.000781s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000787s | 0.000794s | 0.000771s | byte equality observed |
| ip_multicast.test | 10 | 0.000863s | 0.000858s | 0.000857s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000839s | 0.000846s | 0.000832s | byte equality observed |
| ip_tcp.test | 10 | 0.001062s | 0.001054s | 0.001057s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001022s | 0.001017s | 0.001034s | byte equality observed |
| ip_udp.test | 10 | 0.000865s | 0.000866s | 0.000867s | byte equality observed |
| ip_udp_select.test | 10 | 0.000859s | 0.000854s | 0.000862s | byte equality observed |
| ip_unicast.test | 10 | 0.000829s | 0.000814s | 0.000829s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000819s | 0.000802s | 0.000827s | byte equality observed |
| ip_v6_only.test | 10 | 0.000830s | 0.000823s | 0.000828s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000821s | 0.000823s | 0.000817s | byte equality observed |
| is_read_buffered.test | 10 | 0.000751s | 0.000755s | 0.000760s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000770s | 0.000756s | 0.000783s | byte equality observed |
| is_write_buffered.test | 10 | 0.000766s | 0.000746s | 0.000758s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000761s | 0.000750s | 0.000766s | byte equality observed |
| prepend.test | 10 | 0.000818s | 0.000813s | 0.000814s | byte equality observed |
| prepend_select.test | 10 | 0.000800s | 0.000804s | 0.000799s | byte equality observed |
| read.test | 10 | 0.001109s | 0.001140s | 0.001099s | byte equality observed |
| read_at.test | 10 | 0.001326s | 0.001457s | 0.001325s | byte equality observed |
| read_at_select.test | 10 | 0.001323s | 0.001458s | 0.001324s | byte equality observed |
| read_select.test | 10 | 0.001124s | 0.001180s | 0.001090s | byte equality observed |
| read_until.test | 10 | 0.000941s | 0.000965s | 0.000898s | byte equality observed |
| read_until_select.test | 10 | 0.000997s | 0.000970s | 0.000935s | byte equality observed |
| recycling_allocator.test | 10 | 0.000832s | 0.000822s | 0.000849s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000839s | 0.000791s | 0.000882s | byte equality observed |
| signal_set.test | 10 | 0.000853s | 0.000849s | 0.000878s | byte equality observed |
| signal_set_select.test | 10 | 0.000893s | 0.000803s | 0.000845s | byte equality observed |
| socket_base.test | 10 | 0.000916s | 0.000889s | 0.000929s | byte equality observed |
| socket_base_select.test | 10 | 0.000905s | 0.000886s | 0.000921s | byte equality observed |
| spawn.test | 10 | 0.000988s | 0.000992s | 0.001012s | byte equality observed |
| spawn_select.test | 10 | 0.001004s | 0.000984s | 0.001001s | byte equality observed |
| static_thread_pool.test | 10 | 0.000820s | 0.000829s | 0.000809s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000779s | 0.000780s | 0.000792s | byte equality observed |
| strand.test | 1 | 0.001807s | 0.001703s | 0.001742s | byte equality observed |
| strand_select.test | 1 | 0.001446s | 0.001465s | 0.001511s | byte equality observed |
| streambuf.test | 10 | 0.000888s | 0.000924s | 0.000903s | byte equality observed |
| streambuf_select.test | 10 | 0.000869s | 0.000849s | 0.000871s | byte equality observed |
| thread_pool.test | 10 | 0.001588s | 0.001551s | 0.001548s | byte equality observed |
| thread_pool_select.test | 10 | 0.001538s | 0.001532s | 0.001572s | byte equality observed |
| write.test | 10 | 0.001231s | 0.001181s | 0.001199s | byte equality observed |
| write_at.test | 10 | 0.001314s | 0.001319s | 0.001306s | byte equality observed |
| write_at_select.test | 10 | 0.001319s | 0.001283s | 0.001273s | byte equality observed |
| write_select.test | 10 | 0.001196s | 0.001167s | 0.001174s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
