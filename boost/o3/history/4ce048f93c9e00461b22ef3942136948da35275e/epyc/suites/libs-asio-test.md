# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.651909 | 3.973279 | 3.501905 | 0.003008 | 0.002609 | 0.002880 |
| any_completion_executor_select.test | RUN | 0.663737 | 3.956636 | 3.698773 | 0.003129 | 0.002829 | 0.003208 |
| any_completion_handler.test | RUN | 0.701582 | 3.561581 | 3.143263 | 0.001932 | 0.002203 | 0.002195 |
| any_completion_handler_select.test | RUN | 0.726839 | 3.720275 | 3.377475 | 0.002069 | 0.002340 | 0.002314 |
| any_io_executor.test | RUN | 0.681216 | 4.097159 | 3.935890 | 0.002770 | 0.002757 | 0.002986 |
| any_io_executor_select.test | RUN | 0.689868 | 3.976467 | 3.944282 | 0.002537 | 0.003086 | 0.002496 |
| append.test | RUN | 0.654331 | 3.218972 | 2.835737 | 0.001745 | 0.002336 | 0.002424 |
| append_select.test | RUN | 0.651258 | 3.350206 | 2.876437 | 0.002106 | 0.002175 | 0.002194 |
| as_tuple.test | RUN | 0.814504 | 3.919596 | 4.150962 | 0.002013 | 0.002308 | 0.002387 |
| as_tuple_select.test | RUN | 0.814323 | 3.936155 | 4.148895 | 0.001757 | 0.002130 | 0.001606 |
| associated_allocator.test | LINK | 0.181023 | 0.352200 | 0.420223 | — | — | — |
| associated_allocator_select.test | LINK | 0.176117 | 0.339536 | 0.423453 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.190686 | 0.375161 | 0.451596 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.187923 | 0.386932 | 0.462104 | — | — | — |
| associated_executor.test | LINK | 0.272581 | 0.639846 | 0.735386 | — | — | — |
| associated_executor_select.test | LINK | 0.272170 | 0.632610 | 0.746473 | — | — | — |
| associated_immediate_executor.test | LINK | 0.254354 | 0.584679 | 0.676296 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.263498 | 0.599991 | 0.654270 | — | — | — |
| associator.test | LINK | 0.145109 | 0.283515 | 0.354962 | — | — | — |
| associator_select.test | LINK | 0.143161 | 0.290227 | 0.336409 | — | — | — |
| awaitable.test | LINK | 0.142342 | 0.284335 | 0.351804 | — | — | — |
| awaitable_select.test | LINK | 0.146679 | 0.277415 | 0.346158 | — | — | — |
| basic_datagram_socket.test | LINK | 0.411533 | 0.876392 | 1.283814 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.415805 | 0.919744 | 1.316723 | — | — | — |
| basic_deadline_timer.test | LINK | 0.493628 | 1.051471 | 1.449839 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.517591 | 1.067527 | 1.485192 | — | — | — |
| basic_file.test | LINK | 0.144978 | 0.285221 | 0.344025 | — | — | — |
| basic_file_select.test | LINK | 0.144088 | 0.294639 | 0.348820 | — | — | — |
| basic_random_access_file.test | LINK | 0.149682 | 0.277873 | 0.347283 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.140474 | 0.280304 | 0.341499 | — | — | — |
| basic_raw_socket.test | LINK | 0.420891 | 0.857778 | 1.299110 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.431687 | 0.889746 | 1.296356 | — | — | — |
| basic_readable_pipe.test | LINK | 0.421938 | 0.823317 | 1.104096 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.426547 | 0.878126 | 1.389348 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.414594 | 0.855850 | 1.248089 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.410493 | 0.895102 | 1.276562 | — | — | — |
| basic_signal_set.test | LINK | 0.384709 | 0.810025 | 1.000931 | — | — | — |
| basic_signal_set_select.test | LINK | 0.405090 | 0.878092 | 1.235621 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.415933 | 0.903675 | 1.269574 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.414870 | 0.920476 | 1.262572 | — | — | — |
| basic_stream_file.test | LINK | 0.139324 | 0.271183 | 0.344715 | — | — | — |
| basic_stream_file_select.test | LINK | 0.145168 | 0.273048 | 0.337518 | — | — | — |
| basic_stream_socket.test | LINK | 0.411730 | 0.869739 | 1.248328 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.434251 | 0.914252 | 1.264998 | — | — | — |
| basic_streambuf.test | LINK | 0.211158 | 0.392901 | 0.483812 | — | — | — |
| basic_streambuf_select.test | LINK | 0.211902 | 0.397064 | 0.489210 | — | — | — |
| basic_waitable_timer.test | LINK | 0.389384 | 0.837236 | 1.169843 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.402179 | 0.870795 | 1.203985 | — | — | — |
| basic_writable_pipe.test | LINK | 0.409399 | 0.858764 | 1.104237 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.428100 | 0.938814 | 1.356811 | — | — | — |
| bind_allocator.test | RUN | 0.666483 | 3.381162 | 3.036274 | 0.002496 | 0.002641 | 0.002389 |
| bind_allocator_select.test | RUN | 0.685442 | 3.341076 | 3.003879 | 0.002075 | 0.002120 | 0.002378 |
| bind_cancellation_slot.test | RUN | 0.689351 | 3.353471 | 3.100941 | 0.001769 | 0.001818 | 0.001796 |
| bind_cancellation_slot_select.test | RUN | 0.703075 | 3.404059 | 2.941069 | 0.001762 | 0.001744 | 0.001702 |
| bind_executor.test | RUN | 0.495312 | 2.392665 | 1.939193 | 0.002545 | 0.002587 | 0.002550 |
| bind_executor_select.test | RUN | 0.496676 | 2.415969 | 1.922954 | 0.002304 | 0.002220 | 0.002349 |
| bind_immediate_executor.test | RUN | 0.337297 | 1.934060 | 1.237458 | 0.001636 | 0.001553 | 0.001632 |
| bind_immediate_executor_select.test | RUN | 0.341604 | 1.906627 | 1.353545 | 0.001418 | 0.001458 | 0.001682 |
| buffer.test | RUN | 0.200885 | 0.784267 | 0.701169 | 0.001592 | 0.001716 | 0.001578 |
| buffer_select.test | RUN | 0.199251 | 0.777354 | 0.695324 | 0.001420 | 0.001680 | 0.001680 |
| buffer_registration.test | LINK | 0.172001 | 0.386705 | 0.414461 | — | — | — |
| buffer_registration_select.test | LINK | 0.172804 | 0.389567 | 0.407440 | — | — | — |
| buffered_read_stream.test | RUN | 0.734694 | 4.874989 | 4.296240 | 0.002070 | 0.002730 | 0.002785 |
| buffered_read_stream_select.test | RUN | 0.747690 | 4.993137 | 4.490303 | 0.001934 | 0.002660 | 0.002667 |
| buffered_stream.test | RUN | 1.108507 | 7.826045 | 7.802615 | 0.002801 | 0.002577 | 0.002730 |
| buffered_stream_select.test | RUN | 1.174283 | 7.877805 | 7.563584 | 0.002574 | 0.002524 | 0.002646 |
| buffered_write_stream.test | RUN | 1.225821 | 6.685501 | 6.826851 | 0.002319 | 0.002868 | 0.002731 |
| buffered_write_stream_select.test | RUN | 1.254763 | 6.795186 | 6.459547 | 0.002700 | 0.002570 | 0.002530 |
| buffers_iterator.test | RUN | 0.376055 | 0.620310 | 1.010653 | 0.001609 | 0.001931 | 0.002072 |
| buffers_iterator_select.test | RUN | 0.380902 | 0.615793 | 1.002117 | 0.001525 | 0.001825 | 0.002037 |
| cancel_after.test | RUN | 1.084658 | 5.243864 | 4.962408 | 0.004427 | 0.004835 | 0.004964 |
| cancel_after_select.test | RUN | 1.074883 | 5.171729 | 4.860429 | 0.003696 | 0.004141 | 0.005109 |
| cancel_at.test | RUN | 1.069517 | 4.758584 | 4.709527 | 0.003836 | 0.004022 | 0.004540 |
| cancel_at_select.test | RUN | 1.080285 | 4.602041 | 4.655091 | 0.003700 | 0.003731 | 0.004608 |
| cancellation_signal.test | LINK | 0.141534 | 0.228544 | 0.274511 | — | — | — |
| cancellation_signal_select.test | LINK | 0.171662 | 0.234599 | 0.279281 | — | — | — |
| cancellation_state.test | LINK | 0.175095 | 0.235354 | 0.346419 | — | — | — |
| cancellation_state_select.test | LINK | 0.176863 | 0.241803 | 0.413458 | — | — | — |
| cancellation_type.test | LINK | 0.140289 | 0.189154 | 0.316796 | — | — | — |
| cancellation_type_select.test | LINK | 0.136004 | 0.183383 | 0.334800 | — | — | — |
| co_composed.test | RUN | 0.134709 | 0.188255 | 0.325634 | 0.001585 | 0.001530 | 0.002020 |
| co_composed_select.test | RUN | 0.137285 | 0.203907 | 0.342133 | 0.001580 | 0.001787 | 0.001662 |
| co_spawn.test | LINK | 0.138861 | 0.203134 | 0.337219 | — | — | — |
| co_spawn_select.test | LINK | 0.132400 | 0.271434 | 0.322907 | — | — | — |
| completion_condition.test | LINK | 0.171796 | 0.423914 | 0.433249 | — | — | — |
| completion_condition_select.test | LINK | 0.170884 | 0.416892 | 0.444872 | — | — | — |
| compose.test | RUN | 0.772942 | 4.143647 | 3.806913 | 0.002658 | 0.002658 | 0.002724 |
| compose_select.test | RUN | 0.792457 | 4.034607 | 3.805483 | 0.002276 | 0.002457 | 0.002766 |
| composed.test | RUN | 0.785728 | 4.018706 | 3.750983 | 0.002314 | 0.002194 | 0.002418 |
| composed_select.test | RUN | 0.775717 | 3.986908 | 3.657107 | 0.002152 | 0.002158 | 0.002277 |
| config.test | RUN | 0.398962 | 2.598129 | 1.614331 | 0.002178 | 0.002206 | 0.002136 |
| config_select.test | RUN | 0.446247 | 2.701321 | 1.819435 | 0.002259 | 0.002198 | 0.002176 |
| connect.test | LINK | 1.216931 | 8.698219 | 7.909589 | — | — | — |
| connect_select.test | LINK | 1.242523 | 8.709754 | 7.879401 | — | — | — |
| connect_pipe.test | RUN | 0.705213 | 3.339193 | 2.968629 | 0.002106 | 0.002696 | 0.002134 |
| connect_pipe_select.test | RUN | 0.715159 | 3.463820 | 3.139241 | 0.001679 | 0.002183 | 0.002256 |
| consign.test | RUN | 0.611685 | 3.148210 | 2.717094 | 0.002102 | 0.001939 | 0.002250 |
| consign_select.test | RUN | 0.615064 | 3.200081 | 2.751314 | 0.002043 | 0.002092 | 0.001600 |
| coroutine.test | LINK | 0.144195 | 0.322118 | 0.358933 | — | — | — |
| coroutine_select.test | LINK | 0.144267 | 0.322683 | 0.362449 | — | — | — |
| deadline_timer.test | RUN | 0.872731 | 4.080271 | 3.643763 | 0.003481 | 0.003943 | 0.003425 |
| deadline_timer_select.test | RUN | 0.875635 | 4.047843 | 3.593657 | 0.003553 | 0.003364 | 0.003586 |
| deferred.test | RUN | 0.167701 | 0.282439 | 0.361043 | 0.001955 | 0.001921 | 0.001964 |
| deferred_select.test | RUN | 0.166486 | 0.273785 | 0.352831 | 0.001698 | 0.001530 | 0.001891 |
| detached.test | LINK | 0.174114 | 0.308278 | 0.377128 | — | — | — |
| detached_select.test | LINK | 0.173905 | 0.334127 | 0.402725 | — | — | — |
| disposition.test | RUN | 0.166656 | 0.750372 | 0.716514 | 0.001571 | 0.002189 | 0.001990 |
| disposition_select.test | RUN | 0.166568 | 0.740055 | 0.747444 | 0.001373 | 0.002288 | 0.002258 |
| error.test | RUN | 0.147345 | 0.727540 | 0.650401 | 0.001547 | 0.002041 | 0.002065 |
| error_select.test | RUN | 0.147350 | 0.704596 | 0.646126 | 0.001264 | 0.002142 | 0.001827 |
| file_base.test | LINK | 0.188847 | 0.589957 | 0.623969 | — | — | — |
| file_base_select.test | LINK | 0.190473 | 0.595769 | 0.465145 | — | — | — |
| fwd_first.test | LINK | 0.430751 | 0.949860 | 1.274601 | — | — | — |
| fwd_last.test | LINK | 0.430886 | 0.877574 | 1.266409 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.171090 | 0.371649 | 0.463481 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.177552 | 0.365665 | 0.450977 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.650742 | 3.216289 | 2.655086 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.640588 | 3.293623 | 2.647537 | — | — | — |
| generic_raw_protocol.test | LINK | 0.649358 | 3.274128 | 2.675869 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.643866 | 3.443029 | 2.617031 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.576168 | 2.844520 | 2.348758 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.580059 | 2.930396 | 2.325914 | — | — | — |
| generic_stream_protocol.test | LINK | 0.596732 | 3.075299 | 2.522148 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.602749 | 3.172576 | 2.523839 | — | — | — |
| high_resolution_timer.test | LINK | 0.278192 | 0.554249 | 0.756753 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.276310 | 0.591972 | 0.761567 | — | — | — |
| immediate.test | LINK | 0.198867 | 0.430424 | 0.466501 | — | — | — |
| immediate_select.test | LINK | 0.195768 | 0.440283 | 0.454010 | — | — | — |
| inline_executor.test | RUN | 0.243942 | 0.674508 | 0.696414 | 0.001422 | 0.001633 | 0.001530 |
| inline_executor_select.test | RUN | 0.244626 | 0.685483 | 0.692240 | 0.001698 | 0.001682 | 0.001652 |
| inline_or_executor.test | RUN | 0.388717 | 1.972412 | 1.319992 | 0.001673 | 0.001676 | 0.001656 |
| inline_or_executor_select.test | RUN | 0.398798 | 2.031164 | 1.407830 | 0.001552 | 0.001687 | 0.001578 |
| io_context.test | RUN | 0.567001 | 2.996474 | 2.351317 | 0.002695 | 0.002828 | 0.002653 |
| io_context_select.test | RUN | 0.573259 | 2.927473 | 2.270952 | 0.002377 | 0.002588 | 0.002436 |
| io_context_strand.test | RUN | 0.493872 | 2.575223 | 2.017782 | 0.002384 | 0.002697 | 0.002773 |
| io_context_strand_select.test | RUN | 0.502985 | 2.578461 | 2.056646 | 0.002440 | 0.002648 | 0.002574 |
| ip_address.test | LINK | 0.188913 | 0.617299 | 0.564955 | — | — | — |
| ip_address_select.test | LINK | 0.189492 | 0.612233 | 0.565450 | — | — | — |
| ip_address_v4.test | LINK | 0.191881 | 0.635357 | 0.609252 | — | — | — |
| ip_address_v4_select.test | LINK | 0.193735 | 0.628618 | 0.607977 | — | — | — |
| ip_address_v6.test | LINK | 0.209676 | 0.813603 | 0.743040 | — | — | — |
| ip_address_v6_select.test | LINK | 0.216254 | 0.807999 | 0.745505 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.178806 | 0.385909 | 0.489001 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.180832 | 0.392480 | 0.489266 | — | — | — |
| ip_basic_resolver.test | LINK | 0.279743 | 0.570622 | 0.961632 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.284709 | 0.588928 | 1.031228 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.098297 | 0.187166 | 0.332328 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.098136 | 0.189073 | 0.333381 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.169107 | 0.392278 | 0.744184 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.167052 | 0.379073 | 0.734667 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.158518 | 0.377262 | 0.717992 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.157133 | 0.371437 | 0.696104 | — | — | — |
| ip_host_name.test | RUN | 0.172479 | 0.514352 | 0.811228 | 0.001563 | 0.001617 | 0.001780 |
| ip_host_name_select.test | RUN | 0.169738 | 0.504264 | 0.817365 | 0.001577 | 0.001403 | 0.001874 |
| ip_icmp.test | RUN | 0.768862 | 6.876710 | 5.639002 | 0.001460 | 0.002262 | 0.001886 |
| ip_icmp_select.test | RUN | 0.770115 | 6.891636 | 5.542729 | 0.001238 | 0.001848 | 0.001976 |
| ip_multicast.test | RUN | 0.431028 | 3.497727 | 3.001448 | 0.001510 | 0.002382 | 0.002278 |
| ip_multicast_select.test | RUN | 0.430053 | 3.530915 | 3.001248 | 0.001557 | 0.002332 | 0.002072 |
| ip_resolver_query_base.test | LINK | 0.110840 | 0.326719 | 0.347096 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.110878 | 0.315131 | 0.345335 | — | — | — |
| ip_tcp.test | RUN | 1.090951 | 10.373548 | 8.619236 | 0.001818 | 0.002810 | 0.002797 |
| ip_tcp_select.test | RUN | 1.080307 | 10.920440 | 8.408738 | 0.002106 | 0.003187 | 0.002449 |
| ip_udp.test | RUN | 0.791872 | 7.591644 | 5.901511 | 0.001214 | 0.002347 | 0.002344 |
| ip_udp_select.test | RUN | 0.784409 | 7.723202 | 5.737661 | 0.001518 | 0.002329 | 0.002348 |
| ip_unicast.test | RUN | 0.399970 | 3.219943 | 2.588138 | 0.001362 | 0.002308 | 0.002098 |
| ip_unicast_select.test | RUN | 0.402236 | 3.288449 | 2.562103 | 0.001660 | 0.002130 | 0.002124 |
| ip_v6_only.test | RUN | 0.417905 | 3.357362 | 2.718051 | 0.001530 | 0.001850 | 0.001802 |
| ip_v6_only_select.test | RUN | 0.432568 | 3.488022 | 2.682457 | 0.001423 | 0.002293 | 0.001572 |
| is_read_buffered.test | RUN | 0.286778 | 1.004563 | 1.399357 | 0.001428 | 0.001949 | 0.001641 |
| is_read_buffered_select.test | RUN | 0.291774 | 1.006845 | 1.434080 | 0.001374 | 0.001638 | 0.001504 |
| is_write_buffered.test | RUN | 0.296366 | 0.954362 | 1.355030 | 0.001398 | 0.002048 | 0.001853 |
| is_write_buffered_select.test | RUN | 0.299550 | 1.062534 | 1.398668 | 0.001319 | 0.001950 | 0.001939 |
| local_basic_endpoint.test | LINK | 0.159266 | 0.563342 | 0.716503 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.155217 | 0.576079 | 0.718692 | — | — | — |
| local_connect_pair.test | LINK | 0.394028 | 3.226631 | 2.526508 | — | — | — |
| local_connect_pair_select.test | LINK | 0.402001 | 3.111249 | 2.525302 | — | — | — |
| local_datagram_protocol.test | LINK | 0.678628 | 4.193905 | 3.644513 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.690307 | 4.188025 | 3.571185 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.762868 | 4.083401 | 3.628913 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.771795 | 4.119654 | 3.585916 | — | — | — |
| local_stream_protocol.test | LINK | 0.700441 | 3.891831 | 3.344345 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.722550 | 3.909866 | 3.337848 | — | — | — |
| placeholders.test | LINK | 0.149068 | 0.307306 | 0.362947 | — | — | — |
| placeholders_select.test | LINK | 0.145700 | 0.298857 | 0.350713 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.387052 | 0.827096 | 1.051437 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.397107 | 0.880377 | 1.277842 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.392818 | 0.839920 | 1.006433 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.405207 | 0.882355 | 1.222017 | — | — | — |
| posix_descriptor_base.test | LINK | 0.159903 | 0.312974 | 0.349086 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.161361 | 0.330138 | 0.351585 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.745867 | 3.953218 | 3.342672 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.766466 | 3.961204 | 3.443233 | — | — | — |
| prepend.test | RUN | 0.595544 | 3.213367 | 2.609890 | 0.001782 | 0.002179 | 0.002050 |
| prepend_select.test | RUN | 0.602326 | 3.219127 | 2.587433 | 0.001650 | 0.001523 | 0.002234 |
| random_access_file.test | LINK | 0.342335 | 0.757084 | 0.885988 | — | — | — |
| random_access_file_select.test | LINK | 0.356249 | 0.756906 | 1.090386 | — | — | — |
| read.test | RUN | 1.704459 | 20.182913 | 15.635716 | 0.002690 | 0.002503 | 0.002702 |
| read_select.test | RUN | 1.713535 | 20.119582 | 15.862286 | 0.002441 | 0.002710 | 0.002767 |
| read_at.test | RUN | 1.716645 | 29.989688 | 21.845433 | 0.003130 | 0.003181 | 0.003031 |
| read_at_select.test | RUN | 1.734544 | 29.468787 | 22.028320 | 0.002898 | 0.003060 | 0.002799 |
| read_until.test | RUN | 0.925796 | 7.246696 | 5.458321 | 0.002332 | 0.002342 | 0.002217 |
| read_until_select.test | RUN | 0.955217 | 7.279220 | 5.638122 | 0.001914 | 0.002252 | 0.002302 |
| readable_pipe.test | LINK | 0.620358 | 3.139640 | 2.711335 | — | — | — |
| readable_pipe_select.test | LINK | 0.647108 | 3.256752 | 2.900370 | — | — | — |
| recycling_allocator.test | RUN | 0.198085 | 0.444156 | 0.494810 | 0.001968 | 0.002150 | 0.002073 |
| recycling_allocator_select.test | RUN | 0.195557 | 0.454976 | 0.504635 | 0.001717 | 0.002110 | 0.002064 |
| redirect_disposition.test | LINK | 0.799295 | 4.383698 | 4.174121 | — | — | — |
| redirect_disposition_select.test | LINK | 0.814445 | 4.373872 | 4.149579 | — | — | — |
| redirect_error.test | LINK | 0.734293 | 3.650551 | 3.646743 | — | — | — |
| redirect_error_select.test | LINK | 0.763739 | 3.670404 | 3.731040 | — | — | — |
| registered_buffer.test | LINK | 0.201398 | 0.378928 | 0.465593 | — | — | — |
| registered_buffer_select.test | LINK | 0.193441 | 0.379486 | 0.489580 | — | — | — |
| signal_set.test | RUN | 0.589368 | 3.048302 | 2.595568 | 0.001878 | 0.002036 | 0.002090 |
| signal_set_select.test | RUN | 0.618377 | 3.170661 | 2.891510 | 0.001922 | 0.002038 | 0.002086 |
| signal_set_base.test | LINK | 0.167609 | 0.299067 | 0.368813 | — | — | — |
| signal_set_base_select.test | LINK | 0.175069 | 0.301745 | 0.363423 | — | — | — |
| socket_base.test | RUN | 0.711833 | 4.798989 | 3.956021 | 0.002356 | 0.002346 | 0.002179 |
| socket_base_select.test | RUN | 0.719589 | 4.632184 | 3.901412 | 0.002395 | 0.002338 | 0.002244 |
| spawn.test | RUN | 1.233166 | 7.519530 | 6.709794 | 0.002309 | 0.002481 | 0.002398 |
| spawn_select.test | RUN | 1.248432 | 7.559769 | 6.701108 | 0.002315 | 0.002353 | 0.002419 |
| static_thread_pool.test | RUN | 0.355028 | 0.722447 | 0.858036 | 0.001844 | 0.001711 | 0.001938 |
| static_thread_pool_select.test | RUN | 0.372398 | 0.774485 | 1.065347 | 0.001792 | 0.001862 | 0.002149 |
| steady_timer.test | LINK | 0.381213 | 0.834970 | 1.265953 | — | — | — |
| steady_timer_select.test | LINK | 0.383409 | 0.854564 | 1.222326 | — | — | — |
| strand.test | RUN | 0.769709 | 4.322078 | 4.069239 | 0.002668 | 0.003083 | 0.003057 |
| strand_select.test | RUN | 0.792029 | 4.250483 | 3.995039 | 0.002208 | 0.003180 | 0.003111 |
| stream_file.test | LINK | 0.367539 | 0.722799 | 0.895169 | — | — | — |
| stream_file_select.test | LINK | 0.375946 | 0.779844 | 1.146694 | — | — | — |
| streambuf.test | RUN | 0.172226 | 0.477618 | 0.617716 | 0.001533 | 0.001563 | 0.001792 |
| streambuf_select.test | RUN | 0.164590 | 0.434057 | 0.591021 | 0.001417 | 0.001598 | 0.001627 |
| system_timer.test | LINK | 0.518323 | 2.916485 | 2.455948 | — | — | — |
| system_timer_select.test | LINK | 0.539845 | 2.886755 | 2.197296 | — | — | — |
| system_context.test | LINK | 0.247774 | 0.508980 | 0.530091 | — | — | — |
| system_context_select.test | LINK | 0.263465 | 0.546361 | 0.651116 | — | — | — |
| system_executor.test | LINK | 0.321895 | 1.595910 | 1.063239 | — | — | — |
| system_executor_select.test | LINK | 0.332697 | 1.570955 | 1.191141 | — | — | — |
| this_coro.test | LINK | 0.097802 | 0.183171 | 0.212427 | — | — | — |
| this_coro_select.test | LINK | 0.097583 | 0.182095 | 0.212310 | — | — | — |
| thread_pool.test | RUN | 0.371529 | 2.247730 | 1.390995 | 0.002922 | 0.003093 | 0.002665 |
| thread_pool_select.test | RUN | 0.387432 | 2.350240 | 1.471593 | 0.002893 | 0.002940 | 0.002778 |
| time_traits.test | LINK | 0.217843 | 0.572598 | 0.408679 | — | — | — |
| time_traits_select.test | LINK | 0.217663 | 0.573949 | 0.402293 | — | — | — |
| ts_buffer.test | LINK | 0.204529 | 0.618438 | 0.435102 | — | — | — |
| ts_buffer_select.test | LINK | 0.203026 | 0.616742 | 0.442123 | — | — | — |
| ts_executor.test | LINK | 0.275634 | 0.890608 | 0.806581 | — | — | — |
| ts_executor_select.test | LINK | 0.288751 | 0.931282 | 1.040830 | — | — | — |
| ts_internet.test | LINK | 0.302313 | 0.968739 | 1.349448 | — | — | — |
| ts_internet_select.test | LINK | 0.317443 | 0.984722 | 1.388559 | — | — | — |
| ts_io_context.test | LINK | 0.250316 | 0.736659 | 0.838266 | — | — | — |
| ts_io_context_select.test | LINK | 0.271434 | 0.795113 | 1.024585 | — | — | — |
| ts_net.test | LINK | 0.370581 | 1.159628 | 1.687682 | — | — | — |
| ts_net_select.test | LINK | 0.368942 | 1.195090 | 1.722011 | — | — | — |
| ts_netfwd.test | LINK | 0.362497 | 1.149888 | 1.682629 | — | — | — |
| ts_netfwd_select.test | LINK | 0.368851 | 1.196641 | 1.716143 | — | — | — |
| ts_socket.test | LINK | 0.301002 | 0.932492 | 1.236716 | — | — | — |
| ts_socket_select.test | LINK | 0.311987 | 0.961441 | 1.271612 | — | — | — |
| ts_timer.test | LINK | 0.277190 | 0.815633 | 1.058987 | — | — | — |
| ts_timer_select.test | LINK | 0.290729 | 0.868620 | 1.096334 | — | — | — |
| use_awaitable.test | LINK | 0.103897 | 0.278949 | 0.305108 | — | — | — |
| use_awaitable_select.test | LINK | 0.102138 | 0.285227 | 0.303906 | — | — | — |
| wait_traits.test | LINK | 0.099528 | 0.282040 | 0.299244 | — | — | — |
| wait_traits_select.test | LINK | 0.103802 | 0.295907 | 0.302390 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.099707 | 0.282535 | 0.308083 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.109092 | 0.286715 | 0.295759 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.106968 | 0.289060 | 0.290677 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.104717 | 0.286641 | 0.307581 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.102668 | 0.275783 | 0.314510 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.105156 | 0.281137 | 0.297651 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.104925 | 0.283922 | 0.300582 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.145201 | 0.285276 | 0.309253 | — | — | — |
| windows_object_handle.test | LINK | 0.377511 | 0.754732 | 0.829588 | — | — | — |
| windows_object_handle_select.test | LINK | 0.396496 | 0.799774 | 1.028555 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.396759 | 0.795050 | 0.885544 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.416424 | 0.856492 | 1.121651 | — | — | — |
| windows_random_access_handle.test | LINK | 0.365792 | 0.741213 | 0.798804 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.369785 | 0.773774 | 1.031556 | — | — | — |
| windows_stream_handle.test | LINK | 0.362129 | 0.735219 | 0.832826 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.395023 | 0.806688 | 1.010073 | — | — | — |
| writable_pipe.test | LINK | 0.656802 | 3.177214 | 2.619216 | — | — | — |
| writable_pipe_select.test | LINK | 0.681056 | 3.311872 | 2.747497 | — | — | — |
| write.test | RUN | 1.835543 | 17.586674 | 14.481526 | 0.002827 | 0.002728 | 0.002563 |
| write_select.test | RUN | 1.883740 | 17.421272 | 14.527043 | 0.002872 | 0.002877 | 0.002522 |
| write_at.test | RUN | 1.858092 | 27.429003 | 18.919798 | 0.002708 | 0.002989 | 0.002730 |
| write_at_select.test | RUN | 1.893644 | 26.995145 | 19.068727 | 0.002877 | 0.002754 | 0.002734 |
| any_executor.test | RUN | 0.787766 | 8.750850 | 5.831990 | 0.002700 | 0.003047 | 0.002604 |
| blocking.test | RUN | 1.653323 | 9.519745 | 11.508387 | 0.007850 | 0.006441 | 0.007941 |
| blocking_adaptation.test | RUN | 0.821945 | 3.951011 | 5.426504 | 0.004308 | 0.004369 | 0.004286 |
| context_as.test | RUN | 0.495883 | 2.815007 | 1.890385 | 0.002006 | 0.002024 | 0.002148 |
| executor.test | RUN | 0.148189 | 0.283134 | 0.336102 | 0.001726 | 0.002018 | 0.001966 |
| inline_exception_handling.test | RUN | 1.526428 | 8.393161 | 10.777595 | 0.005556 | 0.005392 | 0.005320 |
| invocable_archetype.test | RUN | 0.135022 | 0.277751 | 0.329392 | 0.001934 | 0.002108 | 0.002008 |
| mapping.test | RUN | 1.617005 | 8.655225 | 11.515402 | 0.005497 | 0.005462 | 0.005587 |
| outstanding_work.test | RUN | 0.780744 | 3.757140 | 5.150990 | 0.004324 | 0.003793 | 0.003598 |
| prefer_only.test | RUN | 0.285070 | 1.668246 | 1.138670 | 0.002170 | 0.001971 | 0.001982 |
| relationship.test | RUN | 0.676908 | 3.332075 | 5.118265 | 0.003045 | 0.003235 | 0.003168 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.013× | 1.009×, 1.017× | 0.999× |
| clang | 1.012× | 1.000×, 1.024× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 3 | 0.001458s | 0.001496s | 0.001473s | byte equality observed |
| any_completion_executor_select.test | 3 | 0.001430s | 0.001458s | 0.001464s | byte equality observed |
| any_completion_handler.test | 8 | 0.001165s | 0.001168s | 0.001149s | byte equality observed |
| any_completion_handler_select.test | 9 | 0.001156s | 0.001154s | 0.001153s | byte equality observed |
| any_io_executor.test | 6 | 0.001435s | 0.001456s | 0.001457s | byte equality observed |
| any_io_executor_select.test | 5 | 0.001426s | 0.001430s | 0.001464s | byte equality observed |
| append.test | 8 | 0.001109s | 0.001110s | 0.001109s | byte equality observed |
| append_select.test | 9 | 0.001086s | 0.001081s | 0.001078s | byte equality observed |
| as_tuple.test | 9 | 0.001180s | 0.001183s | 0.001182s | byte equality observed |
| as_tuple_select.test | 8 | 0.001115s | 0.001110s | 0.001100s | byte equality observed |
| bind_allocator.test | 1 | 0.001625s | 0.001587s | 0.001567s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001334s | 0.001394s | 0.001295s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.001071s | 0.001094s | 0.001072s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000946s | 0.000956s | 0.000947s | byte equality observed |
| bind_executor.test | 1 | 0.001615s | 0.001652s | 0.001625s | byte equality observed |
| bind_executor_select.test | 1 | 0.001927s | 0.001932s | 0.001978s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000958s | 0.000998s | 0.000937s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000988s | 0.001004s | 0.000923s | byte equality observed |
| buffer.test | 10 | 0.000929s | 0.000936s | 0.000936s | byte equality observed |
| buffer_select.test | 10 | 0.000952s | 0.000941s | 0.000913s | byte equality observed |
| buffered_read_stream.test | 7 | 0.001232s | 0.001226s | 0.001190s | byte equality observed |
| buffered_read_stream_select.test | 8 | 0.001172s | 0.001203s | 0.001199s | byte equality observed |
| buffered_stream.test | 10 | 0.001205s | 0.001189s | 0.001179s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001173s | 0.001194s | 0.001158s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001203s | 0.001185s | 0.001175s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001171s | 0.001185s | 0.001179s | byte equality observed |
| buffers_iterator.test | 10 | 0.000909s | 0.000926s | 0.000904s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000874s | 0.000901s | 0.000842s | byte equality observed |
| cancel_after.test | 1 | 0.003380s | 0.003529s | 0.003398s | byte equality observed |
| cancel_after_select.test | 1 | 0.002840s | 0.002760s | 0.002873s | byte equality observed |
| cancel_at.test | 1 | 0.003658s | 0.003987s | 0.003706s | byte equality observed |
| cancel_at_select.test | 1 | 0.003675s | 0.003721s | 0.003984s | byte equality observed |
| co_composed.test | 10 | 0.000964s | 0.000985s | 0.000904s | byte equality observed |
| co_composed_select.test | 10 | 0.000887s | 0.000911s | 0.000865s | byte equality observed |
| compose.test | 1 | 0.001665s | 0.001685s | 0.001665s | byte equality observed |
| compose_select.test | 1 | 0.001397s | 0.001367s | 0.001389s | byte equality observed |
| composed.test | 1 | 0.002020s | 0.002092s | 0.001946s | byte equality observed |
| composed_select.test | 1 | 0.001698s | 0.001704s | 0.001692s | byte equality observed |
| config.test | 10 | 0.000965s | 0.001053s | 0.000933s | byte equality observed |
| config_select.test | 10 | 0.000942s | 0.001005s | 0.000932s | byte equality observed |
| connect_pipe.test | 10 | 0.001005s | 0.001012s | 0.000985s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000971s | 0.001007s | 0.000965s | byte equality observed |
| consign.test | 10 | 0.000952s | 0.000971s | 0.000966s | byte equality observed |
| consign_select.test | 10 | 0.000932s | 0.000947s | 0.000904s | byte equality observed |
| deadline_timer.test | 1 | 0.002267s | 0.002320s | 0.002329s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002077s | 0.002144s | 0.002050s | byte equality observed |
| deferred.test | 10 | 0.000872s | 0.000905s | 0.000860s | byte equality observed |
| deferred_select.test | 10 | 0.000820s | 0.000872s | 0.000813s | byte equality observed |
| disposition.test | 10 | 0.000883s | 0.000914s | 0.000862s | byte equality observed |
| disposition_select.test | 10 | 0.000869s | 0.000897s | 0.000863s | byte equality observed |
| error.test | 10 | 0.000840s | 0.000885s | 0.000819s | byte equality observed |
| error_select.test | 10 | 0.000847s | 0.000878s | 0.000831s | byte equality observed |
| inline_executor.test | 10 | 0.000881s | 0.000888s | 0.000840s | byte equality observed |
| inline_executor_select.test | 10 | 0.000886s | 0.000894s | 0.000834s | byte equality observed |
| inline_or_executor.test | 10 | 0.000869s | 0.000910s | 0.000855s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000857s | 0.000912s | 0.000871s | byte equality observed |
| io_context.test | 1 | 0.001817s | 0.001941s | 0.001831s | byte equality observed |
| io_context_select.test | 1 | 0.002122s | 0.002117s | 0.002142s | byte equality observed |
| io_context_strand.test | 1 | 0.002221s | 0.002314s | 0.002244s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001854s | 0.001913s | 0.001924s | byte equality observed |
| ip_host_name.test | 10 | 0.000882s | 0.000907s | 0.000927s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000842s | 0.000877s | 0.000878s | byte equality observed |
| ip_icmp.test | 10 | 0.000870s | 0.000892s | 0.000887s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000876s | 0.000892s | 0.000880s | byte equality observed |
| ip_multicast.test | 10 | 0.000969s | 0.000956s | 0.000967s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000936s | 0.000925s | 0.000938s | byte equality observed |
| ip_tcp.test | 10 | 0.001311s | 0.001305s | 0.001326s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001244s | 0.001259s | 0.001263s | byte equality observed |
| ip_udp.test | 10 | 0.000959s | 0.000971s | 0.000995s | byte equality observed |
| ip_udp_select.test | 10 | 0.000937s | 0.000969s | 0.000969s | byte equality observed |
| ip_unicast.test | 10 | 0.000903s | 0.000916s | 0.000936s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000880s | 0.000905s | 0.000903s | byte equality observed |
| ip_v6_only.test | 10 | 0.000895s | 0.000925s | 0.000922s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000881s | 0.000897s | 0.000908s | byte equality observed |
| is_read_buffered.test | 10 | 0.000826s | 0.000837s | 0.000867s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000827s | 0.000876s | 0.000865s | byte equality observed |
| is_write_buffered.test | 10 | 0.000831s | 0.000907s | 0.000875s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000831s | 0.000903s | 0.000891s | byte equality observed |
| prepend.test | 10 | 0.000936s | 0.000971s | 0.001000s | byte equality observed |
| prepend_select.test | 10 | 0.000928s | 0.000941s | 0.000970s | byte equality observed |
| read.test | 10 | 0.001279s | 0.001300s | 0.001285s | byte equality observed |
| read_at.test | 10 | 0.001505s | 0.001585s | 0.001460s | byte equality observed |
| read_at_select.test | 10 | 0.001498s | 0.001544s | 0.001439s | byte equality observed |
| read_select.test | 10 | 0.001276s | 0.001319s | 0.001287s | byte equality observed |
| read_until.test | 10 | 0.001048s | 0.001066s | 0.001076s | byte equality observed |
| read_until_select.test | 10 | 0.001060s | 0.001088s | 0.001078s | byte equality observed |
| recycling_allocator.test | 10 | 0.000914s | 0.000896s | 0.000911s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000913s | 0.000895s | 0.000909s | byte equality observed |
| signal_set.test | 10 | 0.000932s | 0.000920s | 0.000920s | byte equality observed |
| signal_set_select.test | 10 | 0.000929s | 0.000921s | 0.000921s | byte equality observed |
| socket_base.test | 10 | 0.001015s | 0.001031s | 0.001026s | byte equality observed |
| socket_base_select.test | 10 | 0.001005s | 0.001009s | 0.001012s | byte equality observed |
| spawn.test | 10 | 0.001116s | 0.001103s | 0.001111s | byte equality observed |
| spawn_select.test | 10 | 0.001089s | 0.001101s | 0.001091s | byte equality observed |
| static_thread_pool.test | 10 | 0.000906s | 0.000872s | 0.000913s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000868s | 0.000832s | 0.000912s | byte equality observed |
| strand.test | 1 | 0.001852s | 0.001841s | 0.001932s | byte equality observed |
| strand_select.test | 1 | 0.001533s | 0.001505s | 0.001517s | byte equality observed |
| streambuf.test | 10 | 0.000960s | 0.000975s | 0.000979s | byte equality observed |
| streambuf_select.test | 10 | 0.000945s | 0.000954s | 0.000934s | byte equality observed |
| thread_pool.test | 10 | 0.001953s | 0.001978s | 0.001947s | byte equality observed |
| thread_pool_select.test | 10 | 0.001949s | 0.001957s | 0.001927s | byte equality observed |
| write.test | 10 | 0.001357s | 0.001357s | 0.001320s | byte equality observed |
| write_at.test | 10 | 0.001452s | 0.001503s | 0.001419s | byte equality observed |
| write_at_select.test | 10 | 0.001467s | 0.001474s | 0.001377s | byte equality observed |
| write_select.test | 10 | 0.001334s | 0.001339s | 0.001285s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
