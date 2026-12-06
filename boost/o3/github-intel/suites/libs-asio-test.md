# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.522938 | 3.421137 | 2.910291 | 0.001821 | 0.001782 | 0.001493 |
| any_completion_executor_select.test | RUN | 0.533206 | 3.392741 | 3.039058 | 0.001912 | 0.001733 | 0.001584 |
| any_completion_handler.test | RUN | 0.606084 | 3.123551 | 2.711811 | 0.001429 | 0.001433 | 0.001233 |
| any_completion_handler_select.test | RUN | 0.593871 | 3.222480 | 2.787614 | 0.001442 | 0.001384 | 0.001228 |
| any_io_executor.test | RUN | 0.551714 | 3.651436 | 3.218969 | 0.001759 | 0.001780 | 0.001588 |
| any_io_executor_select.test | RUN | 0.565072 | 3.550884 | 3.332315 | 0.001520 | 0.001900 | 0.001780 |
| append.test | RUN | 0.502401 | 2.897244 | 2.350717 | 0.001098 | 0.001615 | 0.001265 |
| append_select.test | RUN | 0.519757 | 3.006173 | 2.332656 | 0.001210 | 0.001390 | 0.001158 |
| as_tuple.test | RUN | 0.667718 | 3.553680 | 3.294099 | 0.001468 | 0.001541 | 0.001335 |
| as_tuple_select.test | RUN | 0.667523 | 3.485226 | 3.270831 | 0.001181 | 0.001466 | 0.001114 |
| associated_allocator.test | LINK | 0.124079 | 0.290269 | 0.347085 | — | — | — |
| associated_allocator_select.test | LINK | 0.130011 | 0.285461 | 0.340524 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.139781 | 0.310200 | 0.373598 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.143017 | 0.311629 | 0.371282 | — | — | — |
| associated_executor.test | LINK | 0.203296 | 0.540334 | 0.613870 | — | — | — |
| associated_executor_select.test | LINK | 0.207718 | 0.534519 | 0.617339 | — | — | — |
| associated_immediate_executor.test | LINK | 0.185933 | 0.507210 | 0.558294 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.190128 | 0.500176 | 0.560121 | — | — | — |
| associator.test | LINK | 0.101346 | 0.237929 | 0.286732 | — | — | — |
| associator_select.test | LINK | 0.102971 | 0.238442 | 0.286834 | — | — | — |
| awaitable.test | LINK | 0.101987 | 0.240371 | 0.284373 | — | — | — |
| awaitable_select.test | LINK | 0.102800 | 0.241428 | 0.287058 | — | — | — |
| basic_datagram_socket.test | LINK | 0.324043 | 0.748867 | 1.090188 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.329029 | 0.779605 | 1.109181 | — | — | — |
| basic_deadline_timer.test | LINK | 0.382837 | 0.897792 | 1.242161 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.390860 | 0.905417 | 1.279093 | — | — | — |
| basic_file.test | LINK | 0.106361 | 0.237997 | 0.288073 | — | — | — |
| basic_file_select.test | LINK | 0.106802 | 0.235635 | 0.289266 | — | — | — |
| basic_random_access_file.test | LINK | 0.103461 | 0.235057 | 0.291364 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.103629 | 0.235985 | 0.285779 | — | — | — |
| basic_raw_socket.test | LINK | 0.325643 | 0.760889 | 1.112063 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.329272 | 0.780848 | 1.131845 | — | — | — |
| basic_readable_pipe.test | LINK | 0.311060 | 0.721962 | 0.941901 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.329694 | 0.774844 | 1.156324 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.325325 | 0.760014 | 1.087923 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.333097 | 0.782109 | 1.115114 | — | — | — |
| basic_signal_set.test | LINK | 0.300763 | 0.697547 | 0.848235 | — | — | — |
| basic_signal_set_select.test | LINK | 0.309103 | 0.744027 | 1.062183 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.332627 | 0.758536 | 1.083481 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.341630 | 0.778922 | 1.112954 | — | — | — |
| basic_stream_file.test | LINK | 0.100683 | 0.239669 | 0.287700 | — | — | — |
| basic_stream_file_select.test | LINK | 0.101238 | 0.240841 | 0.292900 | — | — | — |
| basic_stream_socket.test | LINK | 0.326982 | 0.762023 | 1.097445 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.331604 | 0.777518 | 1.121761 | — | — | — |
| basic_streambuf.test | LINK | 0.157301 | 0.347798 | 0.415827 | — | — | — |
| basic_streambuf_select.test | LINK | 0.158047 | 0.350344 | 0.414459 | — | — | — |
| basic_waitable_timer.test | LINK | 0.308408 | 0.714596 | 1.014369 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.312049 | 0.737269 | 1.051049 | — | — | — |
| basic_writable_pipe.test | LINK | 0.312935 | 0.729944 | 0.934724 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.327369 | 0.777922 | 1.146029 | — | — | — |
| bind_allocator.test | RUN | 0.551630 | 2.928370 | 2.563020 | 0.001724 | 0.001734 | 0.001633 |
| bind_allocator_select.test | RUN | 0.559109 | 2.996749 | 2.609070 | 0.001579 | 0.001702 | 0.001215 |
| bind_cancellation_slot.test | RUN | 0.564140 | 2.997414 | 2.589585 | 0.000980 | 0.000930 | 0.000998 |
| bind_cancellation_slot_select.test | RUN | 0.573614 | 2.995870 | 2.500735 | 0.000950 | 0.000980 | 0.000890 |
| bind_executor.test | RUN | 0.381045 | 2.036127 | 1.625861 | 0.001667 | 0.001590 | 0.001508 |
| bind_executor_select.test | RUN | 0.393369 | 2.053424 | 1.624023 | 0.001493 | 0.001588 | 0.001384 |
| bind_immediate_executor.test | RUN | 0.284108 | 1.672515 | 1.044955 | 0.000930 | 0.000976 | 0.000927 |
| bind_immediate_executor_select.test | RUN | 0.291178 | 1.639341 | 1.156268 | 0.000946 | 0.000937 | 0.000919 |
| buffer.test | RUN | 0.168736 | 0.685400 | 0.613644 | 0.000926 | 0.000894 | 0.000884 |
| buffer_select.test | RUN | 0.166744 | 0.691018 | 0.613700 | 0.000873 | 0.000934 | 0.000871 |
| buffer_registration.test | LINK | 0.127759 | 0.341758 | 0.354551 | — | — | — |
| buffer_registration_select.test | LINK | 0.127979 | 0.340718 | 0.355754 | — | — | — |
| buffered_read_stream.test | RUN | 0.656594 | 4.521444 | 3.501756 | 0.001240 | 0.001791 | 0.001639 |
| buffered_read_stream_select.test | RUN | 0.662418 | 4.606046 | 3.821875 | 0.001147 | 0.001622 | 0.001649 |
| buffered_stream.test | RUN | 0.885431 | 7.208322 | 6.554308 | 0.001591 | 0.001765 | 0.001536 |
| buffered_stream_select.test | RUN | 0.944721 | 7.330235 | 6.462951 | 0.001666 | 0.001722 | 0.001623 |
| buffered_write_stream.test | RUN | 1.081700 | 6.249233 | 5.619334 | 0.001808 | 0.001722 | 0.001604 |
| buffered_write_stream_select.test | RUN | 1.104817 | 6.368221 | 5.496709 | 0.001560 | 0.001676 | 0.001607 |
| buffers_iterator.test | RUN | 0.323000 | 0.547797 | 0.873196 | 0.001192 | 0.001218 | 0.001134 |
| buffers_iterator_select.test | RUN | 0.323724 | 0.543201 | 0.877957 | 0.001146 | 0.001169 | 0.001079 |
| cancel_after.test | RUN | 0.903954 | 4.845384 | 4.028861 | 0.003294 | 0.003207 | 0.002685 |
| cancel_after_select.test | RUN | 0.913886 | 4.815165 | 4.086433 | 0.003121 | 0.002865 | 0.002174 |
| cancel_at.test | RUN | 0.787149 | 4.395835 | 3.964981 | 0.002863 | 0.002694 | 0.002799 |
| cancel_at_select.test | RUN | 0.795001 | 4.303658 | 3.976253 | 0.002715 | 0.002746 | 0.002245 |
| cancellation_signal.test | LINK | 0.095526 | 0.198693 | 0.255205 | — | — | — |
| cancellation_signal_select.test | LINK | 0.090935 | 0.197711 | 0.373593 | — | — | — |
| cancellation_state.test | LINK | 0.089802 | 0.200233 | 0.354550 | — | — | — |
| cancellation_state_select.test | LINK | 0.133739 | 0.199279 | 0.310607 | — | — | — |
| cancellation_type.test | LINK | 0.088557 | 0.157358 | 0.288643 | — | — | — |
| cancellation_type_select.test | LINK | 0.102429 | 0.157233 | 0.292212 | — | — | — |
| co_composed.test | RUN | 0.101202 | 0.157950 | 0.292515 | 0.001295 | 0.000916 | 0.001050 |
| co_composed_select.test | RUN | 0.106264 | 0.154819 | 0.283190 | 0.001275 | 0.001276 | 0.001119 |
| co_spawn.test | LINK | 0.107576 | 0.169867 | 0.287195 | — | — | — |
| co_spawn_select.test | LINK | 0.104730 | 0.219374 | 0.284303 | — | — | — |
| completion_condition.test | LINK | 0.135885 | 0.349608 | 0.379554 | — | — | — |
| completion_condition_select.test | LINK | 0.135801 | 0.363696 | 0.385740 | — | — | — |
| compose.test | RUN | 0.681590 | 3.753570 | 3.266046 | 0.001905 | 0.001814 | 0.001618 |
| compose_select.test | RUN | 0.697880 | 3.663614 | 3.261630 | 0.001553 | 0.001592 | 0.001411 |
| composed.test | RUN | 0.678634 | 3.669435 | 3.210882 | 0.001404 | 0.001290 | 0.001190 |
| composed_select.test | RUN | 0.659728 | 3.582405 | 3.190313 | 0.001353 | 0.001361 | 0.001143 |
| config.test | RUN | 0.346859 | 2.347721 | 1.460060 | 0.001348 | 0.001450 | 0.001197 |
| config_select.test | RUN | 0.390927 | 2.453258 | 1.690040 | 0.001305 | 0.001256 | 0.001301 |
| connect.test | LINK | 1.095977 | 7.845685 | 6.777849 | — | — | — |
| connect_select.test | LINK | 1.108957 | 7.903942 | 6.887048 | — | — | — |
| connect_pipe.test | RUN | 0.583813 | 2.998086 | 2.539160 | 0.001528 | 0.001480 | 0.001424 |
| connect_pipe_select.test | RUN | 0.601781 | 3.091775 | 2.708656 | 0.001445 | 0.001332 | 0.001168 |
| consign.test | RUN | 0.497506 | 2.944525 | 2.365111 | 0.001522 | 0.001355 | 0.001312 |
| consign_select.test | RUN | 0.508082 | 2.951560 | 2.312516 | 0.001281 | 0.001521 | 0.001220 |
| coroutine.test | LINK | 0.106382 | 0.278467 | 0.323237 | — | — | — |
| coroutine_select.test | LINK | 0.103582 | 0.279061 | 0.318811 | — | — | — |
| deadline_timer.test | RUN | 0.758594 | 3.771750 | 3.327233 | 0.002601 | 0.002995 | 0.002395 |
| deadline_timer_select.test | RUN | 0.760287 | 3.701468 | 3.319468 | 0.002443 | 0.002480 | 0.002274 |
| deferred.test | RUN | 0.116252 | 0.252023 | 0.308789 | 0.001384 | 0.001256 | 0.001200 |
| deferred_select.test | RUN | 0.116207 | 0.256352 | 0.306964 | 0.001114 | 0.001367 | 0.001097 |
| detached.test | LINK | 0.127500 | 0.282234 | 0.341400 | — | — | — |
| detached_select.test | LINK | 0.130184 | 0.278697 | 0.341620 | — | — | — |
| disposition.test | RUN | 0.130837 | 0.698818 | 0.644716 | 0.000937 | 0.001323 | 0.001318 |
| disposition_select.test | RUN | 0.124283 | 0.697341 | 0.642450 | 0.000927 | 0.001363 | 0.001171 |
| error.test | RUN | 0.112396 | 0.675021 | 0.574920 | 0.000952 | 0.001406 | 0.001240 |
| error_select.test | RUN | 0.114828 | 0.676195 | 0.566208 | 0.000962 | 0.001319 | 0.001150 |
| file_base.test | LINK | 0.141720 | 0.548419 | 0.626050 | — | — | — |
| file_base_select.test | LINK | 0.142231 | 0.551111 | 0.607630 | — | — | — |
| fwd_first.test | LINK | 0.330863 | 0.889663 | 1.109511 | — | — | — |
| fwd_last.test | LINK | 0.328788 | 0.816303 | 1.115991 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.125108 | 0.318844 | 0.397917 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.122497 | 0.311057 | 0.401154 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.553171 | 2.986119 | 2.363261 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.552788 | 3.030775 | 2.349229 | — | — | — |
| generic_raw_protocol.test | LINK | 0.552331 | 2.973227 | 2.353253 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.550553 | 3.029399 | 2.350388 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.477252 | 2.513629 | 2.016444 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.477835 | 2.525939 | 2.015573 | — | — | — |
| generic_stream_protocol.test | LINK | 0.505423 | 2.711174 | 2.150024 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.509345 | 2.748448 | 2.166018 | — | — | — |
| high_resolution_timer.test | LINK | 0.205744 | 0.474298 | 0.617566 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.208563 | 0.482357 | 0.639257 | — | — | — |
| immediate.test | LINK | 0.143537 | 0.365701 | 0.387513 | — | — | — |
| immediate_select.test | LINK | 0.142593 | 0.360587 | 0.387396 | — | — | — |
| inline_executor.test | RUN | 0.175350 | 0.574072 | 0.587528 | 0.001021 | 0.000989 | 0.000924 |
| inline_executor_select.test | RUN | 0.175393 | 0.563736 | 0.586684 | 0.000969 | 0.000989 | 0.000835 |
| inline_or_executor.test | RUN | 0.297509 | 1.749791 | 1.181017 | 0.000949 | 0.000988 | 0.000913 |
| inline_or_executor_select.test | RUN | 0.305514 | 1.763264 | 1.260138 | 0.001002 | 0.000984 | 0.000858 |
| io_context.test | RUN | 0.440176 | 2.667357 | 2.057051 | 0.001930 | 0.001830 | 0.001829 |
| io_context_select.test | RUN | 0.440384 | 2.600829 | 2.019186 | 0.001678 | 0.001853 | 0.001686 |
| io_context_strand.test | RUN | 0.413624 | 2.255507 | 1.787244 | 0.001624 | 0.001773 | 0.001913 |
| io_context_strand_select.test | RUN | 0.418577 | 2.240485 | 1.788233 | 0.001734 | 0.001738 | 0.001528 |
| ip_address.test | LINK | 0.145326 | 0.506407 | 0.765301 | — | — | — |
| ip_address_select.test | LINK | 0.145122 | 0.505204 | 0.771750 | — | — | — |
| ip_address_v4.test | LINK | 0.148307 | 0.531643 | 0.879505 | — | — | — |
| ip_address_v4_select.test | LINK | 0.148922 | 0.536149 | 0.883703 | — | — | — |
| ip_address_v6.test | LINK | 0.170586 | 0.697922 | 1.082940 | — | — | — |
| ip_address_v6_select.test | LINK | 0.171939 | 0.702188 | 1.064508 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.123794 | 0.331516 | 0.687652 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.123695 | 0.333566 | 0.698600 | — | — | — |
| ip_basic_resolver.test | LINK | 0.208200 | 0.485672 | 1.041114 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.212610 | 0.596660 | 1.049756 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.069497 | 0.241869 | 0.297955 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.067484 | 0.236816 | 0.292091 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.127143 | 0.493922 | 0.670064 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.125157 | 0.487339 | 0.668724 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.122546 | 0.473381 | 0.650798 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.122787 | 0.471350 | 0.648596 | — | — | — |
| ip_host_name.test | RUN | 0.131158 | 0.644074 | 0.736943 | 0.000915 | 0.001399 | 0.001103 |
| ip_host_name_select.test | RUN | 0.131117 | 0.650982 | 0.737234 | 0.000916 | 0.001244 | 0.001073 |
| ip_icmp.test | RUN | 0.693745 | 6.344080 | 4.962847 | 0.000925 | 0.001497 | 0.001212 |
| ip_icmp_select.test | RUN | 0.695610 | 6.394302 | 4.825983 | 0.000911 | 0.001396 | 0.001160 |
| ip_multicast.test | RUN | 0.380324 | 3.092079 | 2.757910 | 0.001079 | 0.001376 | 0.001281 |
| ip_multicast_select.test | RUN | 0.384316 | 3.090264 | 2.730768 | 0.000983 | 0.001360 | 0.001303 |
| ip_resolver_query_base.test | LINK | 0.079018 | 0.262260 | 0.310666 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.078435 | 0.259044 | 0.308788 | — | — | — |
| ip_tcp.test | RUN | 1.030928 | 9.335482 | 7.635465 | 0.001319 | 0.001828 | 0.001809 |
| ip_tcp_select.test | RUN | 1.037285 | 9.648996 | 7.328605 | 0.001216 | 0.001818 | 0.001752 |
| ip_udp.test | RUN | 0.743374 | 6.663702 | 5.172566 | 0.001057 | 0.001420 | 0.001578 |
| ip_udp_select.test | RUN | 0.734853 | 6.716894 | 5.126664 | 0.001063 | 0.001399 | 0.001282 |
| ip_unicast.test | RUN | 0.353889 | 2.854996 | 2.407519 | 0.001017 | 0.001377 | 0.001378 |
| ip_unicast_select.test | RUN | 0.360095 | 2.858451 | 2.411919 | 0.001125 | 0.001464 | 0.001222 |
| ip_v6_only.test | RUN | 0.366605 | 2.956621 | 2.503372 | 0.001009 | 0.001530 | 0.001291 |
| ip_v6_only_select.test | RUN | 0.369944 | 3.001684 | 2.520241 | 0.001190 | 0.001430 | 0.001190 |
| is_read_buffered.test | RUN | 0.243635 | 0.852242 | 1.306280 | 0.000908 | 0.001277 | 0.001086 |
| is_read_buffered_select.test | RUN | 0.250730 | 0.868089 | 1.301297 | 0.000866 | 0.001409 | 0.001050 |
| is_write_buffered.test | RUN | 0.242467 | 0.859223 | 1.246143 | 0.000938 | 0.001305 | 0.001109 |
| is_write_buffered_select.test | RUN | 0.246974 | 0.887267 | 1.283924 | 0.000912 | 0.001309 | 0.001096 |
| local_basic_endpoint.test | LINK | 0.120258 | 0.470828 | 0.653651 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.119207 | 0.473782 | 0.653758 | — | — | — |
| local_connect_pair.test | LINK | 0.338173 | 2.886381 | 2.272300 | — | — | — |
| local_connect_pair_select.test | LINK | 0.339398 | 2.854225 | 2.238425 | — | — | — |
| local_datagram_protocol.test | LINK | 0.465261 | 3.811858 | 3.230922 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.478346 | 3.798900 | 3.165582 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.477975 | 3.703594 | 3.240345 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.476156 | 3.764382 | 3.215218 | — | — | — |
| local_stream_protocol.test | LINK | 0.437107 | 3.510804 | 3.070839 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.451559 | 3.571986 | 3.064286 | — | — | — |
| placeholders.test | LINK | 0.076942 | 0.256618 | 0.328635 | — | — | — |
| placeholders_select.test | LINK | 0.076066 | 0.254928 | 0.309547 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.213949 | 0.714724 | 0.958289 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.221694 | 0.761935 | 1.137790 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.210817 | 0.718141 | 0.938197 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.220546 | 0.765613 | 1.165479 | — | — | — |
| posix_descriptor_base.test | LINK | 0.081675 | 0.271426 | 0.318217 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.082730 | 0.270797 | 0.306995 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.460990 | 3.611834 | 2.991056 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.470397 | 3.636473 | 3.074159 | — | — | — |
| prepend.test | RUN | 0.353334 | 2.870340 | 2.353713 | 0.001307 | 0.001498 | 0.001150 |
| prepend_select.test | RUN | 0.369411 | 2.991487 | 2.352407 | 0.001185 | 0.001453 | 0.001150 |
| random_access_file.test | LINK | 0.291507 | 0.652338 | 0.770542 | — | — | — |
| random_access_file_select.test | LINK | 0.301203 | 0.692323 | 0.975535 | — | — | — |
| read.test | RUN | 1.695982 | 18.200245 | 13.785466 | 0.001973 | 0.001788 | 0.001828 |
| read_select.test | RUN | 1.704594 | 18.424831 | 14.016081 | 0.001899 | 0.001994 | 0.001816 |
| read_at.test | RUN | 1.669740 | 23.781094 | 18.185289 | 0.002090 | 0.002357 | 0.002134 |
| read_at_select.test | RUN | 1.682115 | 23.985322 | 18.363144 | 0.002096 | 0.002456 | 0.002094 |
| read_until.test | RUN | 0.879375 | 7.119102 | 5.057071 | 0.001481 | 0.001439 | 0.001511 |
| read_until_select.test | RUN | 0.888262 | 7.178930 | 5.282728 | 0.001308 | 0.001590 | 0.001393 |
| readable_pipe.test | LINK | 0.529190 | 2.976407 | 2.386391 | — | — | — |
| readable_pipe_select.test | LINK | 0.554652 | 3.091461 | 2.523111 | — | — | — |
| recycling_allocator.test | RUN | 0.151702 | 0.410718 | 0.467439 | 0.001153 | 0.001242 | 0.001169 |
| recycling_allocator_select.test | RUN | 0.151241 | 0.406650 | 0.469851 | 0.001177 | 0.001279 | 0.001097 |
| redirect_disposition.test | LINK | 0.693444 | 4.146453 | 3.563693 | — | — | — |
| redirect_disposition_select.test | LINK | 0.696376 | 4.081539 | 3.569895 | — | — | — |
| redirect_error.test | LINK | 0.619084 | 3.435731 | 3.113210 | — | — | — |
| redirect_error_select.test | LINK | 0.620110 | 3.365699 | 3.093871 | — | — | — |
| registered_buffer.test | LINK | 0.140929 | 0.335710 | 0.414506 | — | — | — |
| registered_buffer_select.test | LINK | 0.147567 | 0.334613 | 0.420108 | — | — | — |
| signal_set.test | RUN | 0.513950 | 2.882387 | 2.242521 | 0.000948 | 0.001490 | 0.001149 |
| signal_set_select.test | RUN | 0.532234 | 2.989826 | 2.471500 | 0.001167 | 0.001391 | 0.001326 |
| signal_set_base.test | LINK | 0.120169 | 0.254673 | 0.298293 | — | — | — |
| signal_set_base_select.test | LINK | 0.119278 | 0.253673 | 0.301675 | — | — | — |
| socket_base.test | RUN | 0.627262 | 4.193890 | 3.308884 | 0.001576 | 0.001486 | 0.001404 |
| socket_base_select.test | RUN | 0.632903 | 4.037151 | 3.301061 | 0.001243 | 0.001291 | 0.001286 |
| spawn.test | RUN | 1.109485 | 6.945004 | 5.762792 | 0.001469 | 0.001652 | 0.001428 |
| spawn_select.test | RUN | 1.113805 | 6.940696 | 5.763918 | 0.001425 | 0.001442 | 0.001423 |
| static_thread_pool.test | RUN | 0.276731 | 0.639859 | 0.743338 | 0.001159 | 0.001400 | 0.001138 |
| static_thread_pool_select.test | RUN | 0.286323 | 0.684444 | 0.957996 | 0.001203 | 0.001202 | 0.001163 |
| steady_timer.test | LINK | 0.308864 | 0.711725 | 1.019743 | — | — | — |
| steady_timer_select.test | LINK | 0.311741 | 0.728013 | 1.044062 | — | — | — |
| strand.test | RUN | 0.674415 | 3.905204 | 3.455095 | 0.001857 | 0.002005 | 0.001842 |
| strand_select.test | RUN | 0.688954 | 3.915636 | 3.438437 | 0.001574 | 0.001966 | 0.001878 |
| stream_file.test | LINK | 0.288809 | 0.656509 | 0.774238 | — | — | — |
| stream_file_select.test | LINK | 0.299637 | 0.593683 | 0.978029 | — | — | — |
| streambuf.test | RUN | 0.179374 | 0.388895 | 0.543657 | 0.000923 | 0.000893 | 0.001230 |
| streambuf_select.test | RUN | 0.166196 | 0.366097 | 0.362815 | 0.000883 | 0.000923 | 0.000840 |
| system_timer.test | LINK | 0.443687 | 2.477653 | 2.121760 | — | — | — |
| system_timer_select.test | LINK | 0.444376 | 2.464069 | 1.995915 | — | — | — |
| system_context.test | LINK | 0.192439 | 0.416308 | 0.457970 | — | — | — |
| system_context_select.test | LINK | 0.195516 | 0.452270 | 0.585838 | — | — | — |
| system_executor.test | LINK | 0.262144 | 1.404204 | 0.934252 | — | — | — |
| system_executor_select.test | LINK | 0.270874 | 1.379713 | 1.049166 | — | — | — |
| this_coro.test | LINK | 0.072486 | 0.155393 | 0.179057 | — | — | — |
| this_coro_select.test | LINK | 0.070348 | 0.156853 | 0.178115 | — | — | — |
| thread_pool.test | RUN | 0.311274 | 1.825518 | 1.216160 | 0.001833 | 0.001830 | 0.001483 |
| thread_pool_select.test | RUN | 0.315712 | 1.825280 | 1.320162 | 0.001704 | 0.001598 | 0.001542 |
| time_traits.test | LINK | 0.157588 | 0.334210 | 0.367979 | — | — | — |
| time_traits_select.test | LINK | 0.161840 | 0.336680 | 0.372264 | — | — | — |
| ts_buffer.test | LINK | 0.150945 | 0.494820 | 0.391759 | — | — | — |
| ts_buffer_select.test | LINK | 0.150976 | 0.528694 | 0.396186 | — | — | — |
| ts_executor.test | LINK | 0.220371 | 0.778912 | 0.612908 | — | — | — |
| ts_executor_select.test | LINK | 0.226838 | 0.822682 | 0.737223 | — | — | — |
| ts_internet.test | LINK | 0.238707 | 0.859722 | 1.035753 | — | — | — |
| ts_internet_select.test | LINK | 0.239303 | 0.858219 | 0.924508 | — | — | — |
| ts_io_context.test | LINK | 0.194475 | 0.650337 | 0.753734 | — | — | — |
| ts_io_context_select.test | LINK | 0.199833 | 0.687377 | 0.970378 | — | — | — |
| ts_net.test | LINK | 0.287520 | 1.018639 | 1.528586 | — | — | — |
| ts_net_select.test | LINK | 0.290245 | 1.032387 | 1.575864 | — | — | — |
| ts_netfwd.test | LINK | 0.285299 | 1.027250 | 1.515779 | — | — | — |
| ts_netfwd_select.test | LINK | 0.290440 | 1.045649 | 1.597224 | — | — | — |
| ts_socket.test | LINK | 0.234245 | 0.793405 | 1.191056 | — | — | — |
| ts_socket_select.test | LINK | 0.237365 | 0.819451 | 1.181166 | — | — | — |
| ts_timer.test | LINK | 0.210143 | 0.709749 | 1.021483 | — | — | — |
| ts_timer_select.test | LINK | 0.212677 | 0.740615 | 1.056822 | — | — | — |
| use_awaitable.test | LINK | 0.068541 | 0.228952 | 0.287004 | — | — | — |
| use_awaitable_select.test | LINK | 0.068379 | 0.235782 | 0.288613 | — | — | — |
| wait_traits.test | LINK | 0.070102 | 0.236705 | 0.279667 | — | — | — |
| wait_traits_select.test | LINK | 0.068991 | 0.236936 | 0.280790 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.070265 | 0.232853 | 0.285506 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.069665 | 0.231468 | 0.285314 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.069274 | 0.236589 | 0.277797 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.068461 | 0.237325 | 0.282526 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.069007 | 0.232092 | 0.288557 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.067998 | 0.238654 | 0.278871 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.068565 | 0.234355 | 0.288658 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.069365 | 0.234087 | 0.285287 | — | — | — |
| windows_object_handle.test | LINK | 0.201748 | 0.660601 | 0.773107 | — | — | — |
| windows_object_handle_select.test | LINK | 0.201005 | 0.700311 | 0.965581 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.203421 | 0.683462 | 0.853215 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.206863 | 0.743652 | 1.036752 | — | — | — |
| windows_random_access_handle.test | LINK | 0.193380 | 0.656764 | 0.781831 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.203491 | 0.696670 | 0.963469 | — | — | — |
| windows_stream_handle.test | LINK | 0.197176 | 0.647707 | 0.780885 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.198770 | 0.698449 | 0.966805 | — | — | — |
| writable_pipe.test | LINK | 0.373510 | 2.916566 | 2.490804 | — | — | — |
| writable_pipe_select.test | LINK | 0.380365 | 3.025112 | 2.638104 | — | — | — |
| write.test | RUN | 1.614630 | 15.016622 | 13.509931 | 0.001791 | 0.001819 | 0.001698 |
| write_select.test | RUN | 1.639408 | 15.147964 | 13.634071 | 0.001844 | 0.001798 | 0.001771 |
| write_at.test | RUN | 1.718505 | 20.611426 | 17.173853 | 0.002032 | 0.001846 | 0.001783 |
| write_at_select.test | RUN | 1.740732 | 20.567949 | 17.404891 | 0.001862 | 0.001966 | 0.001919 |
| any_executor.test | RUN | 0.657194 | 6.573016 | 5.735091 | 0.001816 | 0.001998 | 0.001950 |
| blocking.test | RUN | 1.469021 | 8.986288 | 11.485671 | 0.003463 | 0.003231 | 0.003265 |
| blocking_adaptation.test | RUN | 0.735518 | 3.767729 | 5.111900 | 0.001824 | 0.002161 | 0.002132 |
| context_as.test | RUN | 0.420482 | 2.653331 | 1.731003 | 0.001472 | 0.001439 | 0.001311 |
| executor.test | RUN | 0.103114 | 0.245326 | 0.321314 | 0.001143 | 0.001352 | 0.001376 |
| inline_exception_handling.test | RUN | 1.440392 | 8.165139 | 11.283784 | 0.003483 | 0.002295 | 0.002298 |
| invocable_archetype.test | RUN | 0.107066 | 0.236783 | 0.289387 | 0.001238 | 0.001395 | 0.001231 |
| mapping.test | RUN | 1.378729 | 8.223705 | 10.922784 | 0.002421 | 0.002390 | 0.002398 |
| outstanding_work.test | RUN | 0.670657 | 3.698502 | 4.887813 | 0.002113 | 0.002260 | 0.002142 |
| prefer_only.test | RUN | 0.219724 | 1.447862 | 1.075994 | 0.001350 | 0.001285 | 0.001180 |
| relationship.test | RUN | 0.547111 | 3.094542 | 4.938454 | 0.001540 | 0.001542 | 0.002050 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.994×, 0.995× | 1.005× |
| clang | 0.984× | 0.977×, 0.991× | 0.991× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001262s | 0.001268s | 0.001312s | byte equality observed |
| any_completion_executor_select.test | 6 | 0.001268s | 0.001191s | 0.001219s | byte equality observed |
| any_completion_handler.test | 9 | 0.001054s | 0.001070s | 0.001030s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001047s | 0.001056s | 0.001026s | byte equality observed |
| any_io_executor.test | 6 | 0.001241s | 0.001242s | 0.001227s | byte equality observed |
| any_io_executor_select.test | 6 | 0.001234s | 0.001250s | 0.001211s | byte equality observed |
| append.test | 10 | 0.001014s | 0.001007s | 0.000980s | byte equality observed |
| append_select.test | 10 | 0.000989s | 0.000981s | 0.000977s | byte equality observed |
| as_tuple.test | 10 | 0.001070s | 0.001061s | 0.001041s | byte equality observed |
| as_tuple_select.test | 10 | 0.001001s | 0.001008s | 0.000930s | byte equality observed |
| bind_allocator.test | 1 | 0.001462s | 0.001397s | 0.001459s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001208s | 0.001172s | 0.001079s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000843s | 0.000871s | 0.000857s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000808s | 0.000815s | 0.000793s | byte equality observed |
| bind_executor.test | 1 | 0.001411s | 0.001364s | 0.001415s | byte equality observed |
| bind_executor_select.test | 1 | 0.001554s | 0.001419s | 0.001659s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000912s | 0.000942s | 0.000925s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000884s | 0.000876s | 0.000886s | byte equality observed |
| buffer.test | 10 | 0.000864s | 0.000832s | 0.000839s | byte equality observed |
| buffer_select.test | 10 | 0.000826s | 0.000839s | 0.000834s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001078s | 0.001045s | 0.001050s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001025s | 0.001010s | 0.001038s | byte equality observed |
| buffered_stream.test | 10 | 0.001064s | 0.001010s | 0.001027s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001035s | 0.001000s | 0.001017s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001044s | 0.001013s | 0.001013s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001043s | 0.001023s | 0.001007s | byte equality observed |
| buffers_iterator.test | 10 | 0.000841s | 0.000833s | 0.000822s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000797s | 0.000783s | 0.000804s | byte equality observed |
| cancel_after.test | 1 | 0.002627s | 0.002491s | 0.002837s | byte equality observed |
| cancel_after_select.test | 1 | 0.002329s | 0.002198s | 0.002385s | byte equality observed |
| cancel_at.test | 1 | 0.002910s | 0.002670s | 0.003057s | byte equality observed |
| cancel_at_select.test | 1 | 0.002732s | 0.002436s | 0.002969s | byte equality observed |
| co_composed.test | 10 | 0.000876s | 0.000853s | 0.000867s | byte equality observed |
| co_composed_select.test | 10 | 0.000782s | 0.000819s | 0.000820s | byte equality observed |
| compose.test | 1 | 0.001342s | 0.001306s | 0.001426s | byte equality observed |
| compose_select.test | 1 | 0.001179s | 0.001144s | 0.001177s | byte equality observed |
| composed.test | 1 | 0.001577s | 0.001517s | 0.001606s | byte equality observed |
| composed_select.test | 1 | 0.001264s | 0.001277s | 0.001316s | byte equality observed |
| config.test | 10 | 0.000920s | 0.000927s | 0.000934s | byte equality observed |
| config_select.test | 10 | 0.000903s | 0.000899s | 0.000901s | byte equality observed |
| connect_pipe.test | 10 | 0.000920s | 0.000884s | 0.000900s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000916s | 0.000876s | 0.000878s | byte equality observed |
| consign.test | 10 | 0.000921s | 0.000878s | 0.000889s | byte equality observed |
| consign_select.test | 10 | 0.000846s | 0.000826s | 0.000822s | byte equality observed |
| deadline_timer.test | 1 | 0.002271s | 0.002128s | 0.002184s | byte equality observed |
| deadline_timer_select.test | 1 | 0.001960s | 0.001829s | 0.001890s | byte equality observed |
| deferred.test | 10 | 0.000851s | 0.000846s | 0.000847s | byte equality observed |
| deferred_select.test | 10 | 0.000762s | 0.000766s | 0.000763s | byte equality observed |
| disposition.test | 10 | 0.000811s | 0.000816s | 0.000805s | byte equality observed |
| disposition_select.test | 10 | 0.000806s | 0.000799s | 0.000810s | byte equality observed |
| error.test | 10 | 0.000782s | 0.000780s | 0.000789s | byte equality observed |
| error_select.test | 10 | 0.000786s | 0.000777s | 0.000775s | byte equality observed |
| inline_executor.test | 10 | 0.000793s | 0.000778s | 0.000773s | byte equality observed |
| inline_executor_select.test | 10 | 0.000787s | 0.000783s | 0.000777s | byte equality observed |
| inline_or_executor.test | 10 | 0.000800s | 0.000794s | 0.000790s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000803s | 0.000794s | 0.000791s | byte equality observed |
| io_context.test | 1 | 0.001761s | 0.001704s | 0.001802s | byte equality observed |
| io_context_select.test | 1 | 0.001889s | 0.001687s | 0.002080s | byte equality observed |
| io_context_strand.test | 1 | 0.002063s | 0.001968s | 0.002091s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001716s | 0.001672s | 0.001769s | byte equality observed |
| ip_host_name.test | 10 | 0.000867s | 0.000869s | 0.000864s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000782s | 0.000779s | 0.000781s | byte equality observed |
| ip_icmp.test | 10 | 0.000811s | 0.000800s | 0.000784s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000799s | 0.000795s | 0.000793s | byte equality observed |
| ip_multicast.test | 10 | 0.000872s | 0.000863s | 0.000869s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000855s | 0.000845s | 0.000842s | byte equality observed |
| ip_tcp.test | 10 | 0.001074s | 0.001045s | 0.001061s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001034s | 0.001025s | 0.001027s | byte equality observed |
| ip_udp.test | 10 | 0.000882s | 0.000871s | 0.000869s | byte equality observed |
| ip_udp_select.test | 10 | 0.000873s | 0.000864s | 0.000864s | byte equality observed |
| ip_unicast.test | 10 | 0.000844s | 0.000826s | 0.000829s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000826s | 0.000815s | 0.000813s | byte equality observed |
| ip_v6_only.test | 10 | 0.000836s | 0.000827s | 0.000824s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000822s | 0.000817s | 0.000819s | byte equality observed |
| is_read_buffered.test | 10 | 0.000767s | 0.000759s | 0.000760s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000765s | 0.000761s | 0.000758s | byte equality observed |
| is_write_buffered.test | 10 | 0.000769s | 0.000761s | 0.000743s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000770s | 0.000768s | 0.000756s | byte equality observed |
| prepend.test | 10 | 0.000818s | 0.000831s | 0.000812s | byte equality observed |
| prepend_select.test | 10 | 0.000806s | 0.000830s | 0.000789s | byte equality observed |
| read.test | 10 | 0.001118s | 0.001160s | 0.001092s | byte equality observed |
| read_at.test | 10 | 0.001335s | 0.001472s | 0.001320s | byte equality observed |
| read_at_select.test | 10 | 0.001332s | 0.001511s | 0.001323s | byte equality observed |
| read_select.test | 10 | 0.001134s | 0.001163s | 0.001085s | byte equality observed |
| read_until.test | 10 | 0.000937s | 0.000966s | 0.000896s | byte equality observed |
| read_until_select.test | 10 | 0.000967s | 0.000948s | 0.000914s | byte equality observed |
| recycling_allocator.test | 10 | 0.000815s | 0.000848s | 0.000817s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000856s | 0.000818s | 0.000817s | byte equality observed |
| signal_set.test | 10 | 0.000857s | 0.000859s | 0.000849s | byte equality observed |
| signal_set_select.test | 10 | 0.000860s | 0.000852s | 0.000811s | byte equality observed |
| socket_base.test | 10 | 0.000933s | 0.000926s | 0.000908s | byte equality observed |
| socket_base_select.test | 10 | 0.000918s | 0.000904s | 0.000911s | byte equality observed |
| spawn.test | 10 | 0.001015s | 0.001015s | 0.001004s | byte equality observed |
| spawn_select.test | 10 | 0.001010s | 0.001001s | 0.001018s | byte equality observed |
| static_thread_pool.test | 10 | 0.000827s | 0.000819s | 0.000840s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000803s | 0.000815s | 0.000775s | byte equality observed |
| strand.test | 1 | 0.001648s | 0.001652s | 0.001705s | byte equality observed |
| strand_select.test | 1 | 0.001443s | 0.001458s | 0.001474s | byte equality observed |
| streambuf.test | 10 | 0.000898s | 0.000874s | 0.000884s | byte equality observed |
| streambuf_select.test | 10 | 0.000848s | 0.000873s | 0.000868s | byte equality observed |
| thread_pool.test | 10 | 0.001600s | 0.001530s | 0.001627s | byte equality observed |
| thread_pool_select.test | 10 | 0.001547s | 0.001581s | 0.001555s | byte equality observed |
| write.test | 10 | 0.001211s | 0.001191s | 0.001217s | byte equality observed |
| write_at.test | 10 | 0.001328s | 0.001336s | 0.001305s | byte equality observed |
| write_at_select.test | 10 | 0.001349s | 0.001302s | 0.001285s | byte equality observed |
| write_select.test | 10 | 0.001224s | 0.001160s | 0.001185s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
