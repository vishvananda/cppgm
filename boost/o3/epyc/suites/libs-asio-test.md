# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.844022 | 5.112708 | 5.223218 | 0.002892 | 0.002940 | 0.002674 |
| any_completion_executor_select.test | RUN | 0.849992 | 5.052114 | 5.709588 | 0.002745 | 0.002598 | 0.002917 |
| any_completion_handler.test | RUN | 0.986386 | 4.451494 | 4.815201 | 0.002278 | 0.002305 | 0.002088 |
| any_completion_handler_select.test | RUN | 0.997577 | 4.570537 | 4.993435 | 0.002421 | 0.002328 | 0.002106 |
| any_io_executor.test | RUN | 0.899601 | 5.366151 | 5.582923 | 0.002634 | 0.002564 | 0.002924 |
| any_io_executor_select.test | RUN | 0.908357 | 5.265479 | 5.917708 | 0.002408 | 0.002744 | 0.002806 |
| append.test | RUN | 0.813766 | 4.124744 | 4.192488 | 0.002148 | 0.002081 | 0.002100 |
| append_select.test | RUN | 0.824856 | 4.251086 | 4.246916 | 0.002135 | 0.002192 | 0.001957 |
| as_tuple.test | RUN | 1.019305 | 5.022872 | 6.022721 | 0.002086 | 0.002334 | 0.002229 |
| as_tuple_select.test | RUN | 1.061963 | 4.992938 | 5.908061 | 0.002090 | 0.002020 | 0.002233 |
| associated_allocator.test | LINK | 0.249777 | 0.484187 | 0.658363 | — | — | — |
| associated_allocator_select.test | LINK | 0.237923 | 0.489083 | 0.676841 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.250899 | 0.523416 | 0.730327 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.250664 | 0.527110 | 0.722020 | — | — | — |
| associated_executor.test | LINK | 0.364001 | 0.878570 | 1.218641 | — | — | — |
| associated_executor_select.test | LINK | 0.366552 | 0.872092 | 1.225594 | — | — | — |
| associated_immediate_executor.test | LINK | 0.330628 | 0.794969 | 1.125097 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.337962 | 0.796779 | 1.121104 | — | — | — |
| associator.test | LINK | 0.191696 | 0.377405 | 0.575255 | — | — | — |
| associator_select.test | LINK | 0.191070 | 0.378473 | 0.583426 | — | — | — |
| awaitable.test | LINK | 0.187294 | 0.384986 | 0.574018 | — | — | — |
| awaitable_select.test | LINK | 0.185326 | 0.393532 | 0.573431 | — | — | — |
| basic_datagram_socket.test | LINK | 0.567134 | 1.204675 | 2.297412 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.569755 | 1.245526 | 2.396734 | — | — | — |
| basic_deadline_timer.test | LINK | 0.675633 | 1.398161 | 2.574874 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.683417 | 1.435914 | 2.616570 | — | — | — |
| basic_file.test | LINK | 0.187309 | 0.381898 | 0.590023 | — | — | — |
| basic_file_select.test | LINK | 0.193320 | 0.380126 | 0.563880 | — | — | — |
| basic_random_access_file.test | LINK | 0.189748 | 0.389108 | 0.561488 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.192398 | 0.398068 | 0.545026 | — | — | — |
| basic_raw_socket.test | LINK | 0.559165 | 1.203294 | 2.277136 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.593711 | 1.252829 | 2.297982 | — | — | — |
| basic_readable_pipe.test | LINK | 0.544282 | 1.148099 | 1.920852 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.586907 | 1.221916 | 2.470102 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.572463 | 1.194002 | 2.193281 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.580549 | 1.249072 | 2.357905 | — | — | — |
| basic_signal_set.test | LINK | 0.525180 | 1.099836 | 1.741875 | — | — | — |
| basic_signal_set_select.test | LINK | 0.566193 | 1.195955 | 2.157687 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.563736 | 1.223286 | 2.317066 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.582721 | 1.274682 | 2.300532 | — | — | — |
| basic_stream_file.test | LINK | 0.183732 | 0.381961 | 0.558262 | — | — | — |
| basic_stream_file_select.test | LINK | 0.187765 | 0.389496 | 0.553967 | — | — | — |
| basic_stream_socket.test | LINK | 0.560660 | 1.213969 | 2.290734 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.564665 | 1.269283 | 2.315766 | — | — | — |
| basic_streambuf.test | LINK | 0.276610 | 0.547965 | 0.875418 | — | — | — |
| basic_streambuf_select.test | LINK | 0.297895 | 0.562446 | 0.864046 | — | — | — |
| basic_waitable_timer.test | LINK | 0.528160 | 1.136939 | 2.103113 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.526208 | 1.166251 | 2.202912 | — | — | — |
| basic_writable_pipe.test | LINK | 0.559033 | 1.193852 | 1.894478 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.574499 | 1.253574 | 2.390939 | — | — | — |
| bind_allocator.test | RUN | 0.878871 | 4.291083 | 4.824287 | 0.002328 | 0.002518 | 0.002262 |
| bind_allocator_select.test | RUN | 0.886475 | 4.377662 | 4.730462 | 0.002186 | 0.002232 | 0.002410 |
| bind_cancellation_slot.test | RUN | 0.882009 | 4.334603 | 4.780729 | 0.001647 | 0.001662 | 0.001591 |
| bind_cancellation_slot_select.test | RUN | 0.890823 | 4.357094 | 4.534933 | 0.001639 | 0.001632 | 0.001587 |
| bind_executor.test | RUN | 0.561653 | 2.959724 | 2.747363 | 0.002189 | 0.002914 | 0.002640 |
| bind_executor_select.test | RUN | 0.583685 | 3.168273 | 3.063020 | 0.002071 | 0.002745 | 0.002616 |
| bind_immediate_executor.test | RUN | 0.424383 | 2.598046 | 1.829717 | 0.001644 | 0.001622 | 0.001466 |
| bind_immediate_executor_select.test | RUN | 0.431803 | 2.525038 | 2.244289 | 0.001491 | 0.001455 | 0.001538 |
| buffer.test | RUN | 0.260787 | 1.002951 | 1.124538 | 0.001547 | 0.001480 | 0.001545 |
| buffer_select.test | RUN | 0.257555 | 0.997652 | 1.142067 | 0.001402 | 0.001375 | 0.001501 |
| buffer_registration.test | LINK | 0.210112 | 0.512481 | 0.668576 | — | — | — |
| buffer_registration_select.test | LINK | 0.210847 | 0.513345 | 0.670972 | — | — | — |
| buffered_read_stream.test | RUN | 0.916003 | 6.665065 | 7.092128 | 0.002021 | 0.002656 | 0.002742 |
| buffered_read_stream_select.test | RUN | 0.927039 | 6.953503 | 7.559417 | 0.001954 | 0.002672 | 0.002611 |
| buffered_stream.test | RUN | 1.708299 | 10.185573 | 11.227901 | 0.002478 | 0.002748 | 0.002710 |
| buffered_stream_select.test | RUN | 1.793800 | 10.180250 | 11.050094 | 0.002462 | 0.002560 | 0.002721 |
| buffered_write_stream.test | RUN | 1.646681 | 8.756805 | 9.801061 | 0.002592 | 0.002676 | 0.002665 |
| buffered_write_stream_select.test | RUN | 1.645046 | 8.835593 | 9.309970 | 0.002458 | 0.002583 | 0.002856 |
| buffers_iterator.test | RUN | 0.515820 | 0.889962 | 1.670222 | 0.002030 | 0.001972 | 0.002077 |
| buffers_iterator_select.test | RUN | 0.522503 | 0.886385 | 1.656083 | 0.002044 | 0.001968 | 0.002010 |
| cancel_after.test | RUN | 1.328227 | 6.879075 | 7.266728 | 0.004210 | 0.004096 | 0.004045 |
| cancel_after_select.test | RUN | 1.358429 | 6.816038 | 7.127239 | 0.004225 | 0.003708 | 0.004354 |
| cancel_at.test | RUN | 1.249560 | 5.809660 | 6.213891 | 0.003680 | 0.003576 | 0.003521 |
| cancel_at_select.test | RUN | 1.206683 | 5.636165 | 6.072451 | 0.003852 | 0.003408 | 0.003554 |
| cancellation_signal.test | LINK | 0.151804 | 0.309633 | 0.427985 | — | — | — |
| cancellation_signal_select.test | LINK | 0.156356 | 0.323633 | 0.438151 | — | — | — |
| cancellation_state.test | LINK | 0.232325 | 0.327443 | 0.429195 | — | — | — |
| cancellation_state_select.test | LINK | 0.247945 | 0.311499 | 0.421372 | — | — | — |
| cancellation_type.test | LINK | 0.188278 | 0.251541 | 0.340006 | — | — | — |
| cancellation_type_select.test | LINK | 0.190031 | 0.250655 | 0.351970 | — | — | — |
| co_composed.test | RUN | 0.187948 | 0.250228 | 0.384552 | 0.001935 | 0.001529 | 0.002014 |
| co_composed_select.test | RUN | 0.186760 | 0.247423 | 0.550673 | 0.001711 | 0.001459 | 0.002002 |
| co_spawn.test | LINK | 0.185722 | 0.253269 | 0.571530 | — | — | — |
| co_spawn_select.test | LINK | 0.185830 | 0.249291 | 0.559102 | — | — | — |
| completion_condition.test | LINK | 0.242409 | 0.490476 | 0.796818 | — | — | — |
| completion_condition_select.test | LINK | 0.239775 | 0.577133 | 0.817136 | — | — | — |
| compose.test | RUN | 1.077020 | 5.332603 | 5.868120 | 0.002529 | 0.001901 | 0.002344 |
| compose_select.test | RUN | 1.072709 | 5.280512 | 5.924647 | 0.002515 | 0.002301 | 0.002605 |
| composed.test | RUN | 1.025408 | 5.268042 | 5.856205 | 0.002292 | 0.002102 | 0.002180 |
| composed_select.test | RUN | 0.987061 | 5.117647 | 5.636123 | 0.001990 | 0.002237 | 0.002055 |
| config.test | RUN | 0.489218 | 3.394273 | 2.537517 | 0.002151 | 0.002089 | 0.002234 |
| config_select.test | RUN | 0.539281 | 3.632638 | 3.054190 | 0.002121 | 0.002138 | 0.002176 |
| connect.test | LINK | 1.685332 | 11.341901 | 12.037599 | — | — | — |
| connect_select.test | LINK | 1.665724 | 11.360472 | 12.207062 | — | — | — |
| connect_pipe.test | RUN | 0.936148 | 4.255053 | 4.557807 | 0.002023 | 0.002127 | 0.002156 |
| connect_pipe_select.test | RUN | 0.967457 | 4.436847 | 5.004261 | 0.001973 | 0.002146 | 0.002225 |
| consign.test | RUN | 0.805452 | 4.116977 | 4.224295 | 0.002020 | 0.002094 | 0.002091 |
| consign_select.test | RUN | 0.821131 | 4.208374 | 4.236135 | 0.002170 | 0.002232 | 0.002096 |
| coroutine.test | LINK | 0.193549 | 0.450796 | 0.645248 | — | — | — |
| coroutine_select.test | LINK | 0.210641 | 0.442947 | 0.589012 | — | — | — |
| deadline_timer.test | RUN | 1.157311 | 5.466383 | 6.056688 | 0.003462 | 0.003627 | 0.003078 |
| deadline_timer_select.test | RUN | 1.197227 | 5.406138 | 5.955997 | 0.003762 | 0.003545 | 0.003578 |
| deferred.test | RUN | 0.223265 | 0.407245 | 0.624272 | 0.001947 | 0.002058 | 0.001912 |
| deferred_select.test | RUN | 0.224261 | 0.414861 | 0.626706 | 0.002042 | 0.002051 | 0.001937 |
| detached.test | LINK | 0.231546 | 0.443772 | 0.717707 | — | — | — |
| detached_select.test | LINK | 0.231245 | 0.454607 | 0.709439 | — | — | — |
| disposition.test | RUN | 0.203109 | 1.054757 | 1.245837 | 0.001522 | 0.001982 | 0.001962 |
| disposition_select.test | RUN | 0.206021 | 1.060145 | 1.240258 | 0.001582 | 0.002188 | 0.002218 |
| error.test | RUN | 0.184770 | 1.032352 | 1.120712 | 0.001480 | 0.001910 | 0.001974 |
| error_select.test | RUN | 0.187098 | 1.032136 | 1.119183 | 0.001567 | 0.002136 | 0.002122 |
| file_base.test | LINK | 0.234112 | 0.857040 | 1.235866 | — | — | — |
| file_base_select.test | LINK | 0.231404 | 0.876099 | 1.181923 | — | — | — |
| fwd_first.test | LINK | 0.533994 | 1.338871 | 2.094614 | — | — | — |
| fwd_last.test | LINK | 0.520608 | 1.181727 | 2.043596 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.205334 | 0.482832 | 0.742236 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.203218 | 0.489941 | 0.754275 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.798152 | 4.082581 | 3.842626 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.789218 | 4.216657 | 3.859970 | — | — | — |
| generic_raw_protocol.test | LINK | 0.797310 | 4.106959 | 3.937782 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.788317 | 4.247685 | 3.894565 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.707901 | 3.514900 | 3.325256 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.706630 | 3.591495 | 3.352164 | — | — | — |
| generic_stream_protocol.test | LINK | 0.745508 | 3.856004 | 3.612448 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.736082 | 3.992534 | 3.594570 | — | — | — |
| high_resolution_timer.test | LINK | 0.343572 | 0.749789 | 1.159895 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.338122 | 0.770504 | 1.224675 | — | — | — |
| immediate.test | LINK | 0.230436 | 0.563147 | 0.736792 | — | — | — |
| immediate_select.test | LINK | 0.235045 | 0.561439 | 0.718606 | — | — | — |
| inline_executor.test | RUN | 0.310130 | 0.853748 | 1.068702 | 0.001376 | 0.001577 | 0.001501 |
| inline_executor_select.test | RUN | 0.286026 | 0.857747 | 1.061218 | 0.001413 | 0.001558 | 0.001521 |
| inline_or_executor.test | RUN | 0.447496 | 2.477725 | 1.997456 | 0.001565 | 0.001641 | 0.001478 |
| inline_or_executor_select.test | RUN | 0.464003 | 2.551547 | 2.190646 | 0.001419 | 0.001519 | 0.001518 |
| io_context.test | RUN | 0.639029 | 3.779952 | 3.472554 | 0.002598 | 0.002639 | 0.002721 |
| io_context_select.test | RUN | 0.645090 | 3.700210 | 3.441245 | 0.002358 | 0.002520 | 0.002424 |
| io_context_strand.test | RUN | 0.616181 | 4.218881 | 4.004964 | 0.002585 | 0.002889 | 0.002986 |
| io_context_strand_select.test | RUN | 0.627403 | 4.525956 | 3.876614 | 0.002266 | 0.003054 | 0.003196 |
| ip_address.test | LINK | 0.234990 | 1.208277 | 1.702393 | — | — | — |
| ip_address_select.test | LINK | 0.236630 | 1.205277 | 1.690226 | — | — | — |
| ip_address_v4.test | LINK | 0.239858 | 1.297399 | 1.271766 | — | — | — |
| ip_address_v4_select.test | LINK | 0.243568 | 1.264975 | 1.125291 | — | — | — |
| ip_address_v6.test | LINK | 0.277728 | 1.391431 | 1.273299 | — | — | — |
| ip_address_v6_select.test | LINK | 0.276654 | 1.147537 | 1.272907 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.209379 | 0.524129 | 0.801277 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.211877 | 0.521344 | 0.792887 | — | — | — |
| ip_basic_resolver.test | LINK | 0.339177 | 0.747725 | 1.210533 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.348997 | 0.767278 | 1.229897 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.119001 | 0.245225 | 0.350673 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.120753 | 0.251470 | 0.349277 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.214745 | 0.513382 | 0.806592 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.211573 | 0.506176 | 0.781636 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.203132 | 0.494632 | 0.770871 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.201599 | 0.493916 | 0.761210 | — | — | — |
| ip_host_name.test | RUN | 0.212268 | 0.653385 | 0.873342 | 0.001560 | 0.001553 | 0.001784 |
| ip_host_name_select.test | RUN | 0.214275 | 0.652007 | 0.882327 | 0.001480 | 0.001544 | 0.001662 |
| ip_icmp.test | RUN | 0.985008 | 7.562386 | 8.508337 | 0.001648 | 0.001875 | 0.002094 |
| ip_icmp_select.test | RUN | 0.985152 | 7.833288 | 8.234971 | 0.001538 | 0.001777 | 0.002234 |
| ip_multicast.test | RUN | 0.563529 | 4.518983 | 5.077133 | 0.001751 | 0.002234 | 0.001874 |
| ip_multicast_select.test | RUN | 0.581955 | 4.562055 | 5.022859 | 0.001681 | 0.002004 | 0.002010 |
| ip_resolver_query_base.test | LINK | 0.146135 | 0.420002 | 0.636248 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.144099 | 0.426589 | 0.628538 | — | — | — |
| ip_tcp.test | RUN | 1.446887 | 12.899728 | 13.210995 | 0.002356 | 0.003058 | 0.003313 |
| ip_tcp_select.test | RUN | 1.431563 | 13.551088 | 12.831187 | 0.002208 | 0.002694 | 0.002701 |
| ip_udp.test | RUN | 1.045903 | 9.225687 | 9.069982 | 0.001754 | 0.002192 | 0.002372 |
| ip_udp_select.test | RUN | 1.035255 | 9.489420 | 8.786085 | 0.001936 | 0.002170 | 0.002094 |
| ip_unicast.test | RUN | 0.813430 | 4.015287 | 4.419610 | 0.002000 | 0.001954 | 0.001964 |
| ip_unicast_select.test | RUN | 0.847297 | 4.142160 | 4.369053 | 0.002038 | 0.002252 | 0.001950 |
| ip_v6_only.test | RUN | 0.859060 | 4.283640 | 4.645007 | 0.001817 | 0.002210 | 0.002198 |
| ip_v6_only_select.test | RUN | 0.880290 | 4.388198 | 4.640474 | 0.002166 | 0.002056 | 0.002286 |
| is_read_buffered.test | RUN | 0.622859 | 1.365126 | 2.606769 | 0.001952 | 0.002053 | 0.002050 |
| is_read_buffered_select.test | RUN | 0.635685 | 1.404240 | 2.725253 | 0.001972 | 0.002063 | 0.002141 |
| is_write_buffered.test | RUN | 0.614270 | 1.366789 | 2.612262 | 0.001799 | 0.002048 | 0.002126 |
| is_write_buffered_select.test | RUN | 0.629306 | 1.429682 | 2.667436 | 0.001956 | 0.002128 | 0.002171 |
| local_basic_endpoint.test | LINK | 0.323280 | 0.767777 | 1.425305 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.318103 | 0.775554 | 1.389471 | — | — | — |
| local_connect_pair.test | LINK | 0.802380 | 4.287851 | 4.273049 | — | — | — |
| local_connect_pair_select.test | LINK | 0.824909 | 4.244586 | 4.298634 | — | — | — |
| local_datagram_protocol.test | LINK | 1.061658 | 5.546885 | 5.801665 | — | — | — |
| local_datagram_protocol_select.test | LINK | 1.065187 | 5.609163 | 5.656085 | — | — | — |
| local_seq_packet_protocol.test | LINK | 1.056368 | 5.385380 | 5.712185 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 1.082554 | 5.458904 | 5.781819 | — | — | — |
| local_stream_protocol.test | LINK | 0.987748 | 5.108194 | 5.522034 | — | — | — |
| local_stream_protocol_select.test | LINK | 1.022191 | 5.196800 | 5.553640 | — | — | — |
| placeholders.test | LINK | 0.208384 | 0.434419 | 0.591856 | — | — | — |
| placeholders_select.test | LINK | 0.206740 | 0.431760 | 0.615219 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.541859 | 1.147387 | 1.958537 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.562666 | 1.211411 | 2.443191 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.544780 | 1.178188 | 1.929353 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.569317 | 1.253281 | 2.421685 | — | — | — |
| posix_descriptor_base.test | LINK | 0.231598 | 0.436584 | 0.669593 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.226915 | 0.444420 | 0.641297 | — | — | — |
| posix_stream_descriptor.test | LINK | 1.058365 | 5.148290 | 5.343273 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 1.091804 | 5.283716 | 5.582136 | — | — | — |
| prepend.test | RUN | 0.824774 | 4.260103 | 4.374167 | 0.001815 | 0.002064 | 0.001916 |
| prepend_select.test | RUN | 0.855070 | 4.343890 | 4.373310 | 0.002054 | 0.001952 | 0.001878 |
| random_access_file.test | LINK | 0.492665 | 1.046839 | 1.514057 | — | — | — |
| random_access_file_select.test | LINK | 0.523398 | 1.133129 | 2.093576 | — | — | — |
| read.test | RUN | 2.514040 | 26.505565 | 24.216298 | 0.002730 | 0.002739 | 0.002988 |
| read_select.test | RUN | 2.519449 | 26.364563 | 24.382865 | 0.002850 | 0.002969 | 0.002944 |
| read_at.test | RUN | 2.516812 | 36.720597 | 33.681553 | 0.003265 | 0.003410 | 0.003478 |
| read_at_select.test | RUN | 2.534838 | 36.289389 | 33.709657 | 0.003444 | 0.003256 | 0.003157 |
| read_until.test | RUN | 1.330961 | 10.142348 | 8.627567 | 0.002384 | 0.002228 | 0.002070 |
| read_until_select.test | RUN | 1.338203 | 10.176289 | 8.988248 | 0.002174 | 0.002338 | 0.002362 |
| readable_pipe.test | LINK | 0.854800 | 4.254919 | 4.136619 | — | — | — |
| readable_pipe_select.test | LINK | 0.880305 | 4.499806 | 4.678187 | — | — | — |
| recycling_allocator.test | RUN | 0.277082 | 0.643959 | 0.869258 | 0.001953 | 0.001947 | 0.002014 |
| recycling_allocator_select.test | RUN | 0.270638 | 0.652991 | 0.923306 | 0.001893 | 0.001946 | 0.002026 |
| redirect_disposition.test | LINK | 1.076839 | 5.858109 | 6.595971 | — | — | — |
| redirect_disposition_select.test | LINK | 1.086826 | 5.856044 | 6.456826 | — | — | — |
| redirect_error.test | LINK | 0.985704 | 5.014586 | 5.735781 | — | — | — |
| redirect_error_select.test | LINK | 0.997073 | 5.039945 | 5.739957 | — | — | — |
| registered_buffer.test | LINK | 0.264355 | 0.545484 | 0.828168 | — | — | — |
| registered_buffer_select.test | LINK | 0.269205 | 0.555671 | 0.814057 | — | — | — |
| signal_set.test | RUN | 0.799617 | 4.158228 | 3.904089 | 0.002082 | 0.002217 | 0.002008 |
| signal_set_select.test | RUN | 0.849563 | 4.329845 | 4.444687 | 0.002096 | 0.001963 | 0.002072 |
| signal_set_base.test | LINK | 0.217024 | 0.436107 | 0.639063 | — | — | — |
| signal_set_base_select.test | LINK | 0.231500 | 0.420912 | 0.637164 | — | — | — |
| socket_base.test | RUN | 0.994828 | 6.195248 | 6.171823 | 0.002354 | 0.002322 | 0.002204 |
| socket_base_select.test | RUN | 1.007507 | 6.025398 | 6.125590 | 0.002290 | 0.002119 | 0.002278 |
| spawn.test | RUN | 1.662659 | 9.821987 | 9.755638 | 0.002314 | 0.002283 | 0.002520 |
| spawn_select.test | RUN | 1.682056 | 9.817995 | 9.598700 | 0.002416 | 0.002312 | 0.002462 |
| static_thread_pool.test | RUN | 0.477882 | 0.998624 | 1.512024 | 0.001807 | 0.001854 | 0.002052 |
| static_thread_pool_select.test | RUN | 0.505698 | 1.089935 | 1.992377 | 0.001848 | 0.001931 | 0.002047 |
| steady_timer.test | LINK | 0.533583 | 1.139457 | 2.098426 | — | — | — |
| steady_timer_select.test | LINK | 0.540792 | 1.205080 | 2.200831 | — | — | — |
| strand.test | RUN | 1.078161 | 5.690595 | 6.236968 | 0.002645 | 0.002924 | 0.003036 |
| strand_select.test | RUN | 1.070737 | 5.637489 | 6.229007 | 0.002868 | 0.002314 | 0.002934 |
| stream_file.test | LINK | 0.506442 | 1.058929 | 1.469364 | — | — | — |
| stream_file_select.test | LINK | 0.532843 | 1.117338 | 1.958985 | — | — | — |
| streambuf.test | RUN | 0.257175 | 0.862476 | 1.084695 | 0.001489 | 0.001808 | 0.002144 |
| streambuf_select.test | RUN | 0.231642 | 0.834196 | 1.059345 | 0.001524 | 0.001908 | 0.001919 |
| system_timer.test | LINK | 0.649753 | 3.581519 | 3.842468 | — | — | — |
| system_timer_select.test | LINK | 0.654459 | 3.470653 | 3.343760 | — | — | — |
| system_context.test | LINK | 0.298502 | 0.640795 | 0.854351 | — | — | — |
| system_context_select.test | LINK | 0.312855 | 0.685530 | 1.083997 | — | — | — |
| system_executor.test | LINK | 0.390181 | 2.016461 | 1.559777 | — | — | — |
| system_executor_select.test | LINK | 0.420831 | 1.993542 | 1.789221 | — | — | — |
| this_coro.test | LINK | 0.119902 | 0.245470 | 0.337318 | — | — | — |
| this_coro_select.test | LINK | 0.117873 | 0.247509 | 0.341378 | — | — | — |
| thread_pool.test | RUN | 0.459244 | 3.400797 | 2.342030 | 0.003133 | 0.003767 | 0.003744 |
| thread_pool_select.test | RUN | 0.475197 | 3.420922 | 2.703599 | 0.003199 | 0.003309 | 0.003705 |
| time_traits.test | LINK | 0.264040 | 0.833435 | 1.183035 | — | — | — |
| time_traits_select.test | LINK | 0.277953 | 0.833293 | 1.169189 | — | — | — |
| ts_buffer.test | LINK | 0.252495 | 0.886927 | 1.283425 | — | — | — |
| ts_buffer_select.test | LINK | 0.258136 | 0.889702 | 1.285136 | — | — | — |
| ts_executor.test | LINK | 0.365809 | 1.225007 | 1.966444 | — | — | — |
| ts_executor_select.test | LINK | 0.370993 | 1.313710 | 2.507958 | — | — | — |
| ts_internet.test | LINK | 0.390163 | 1.392436 | 2.592339 | — | — | — |
| ts_internet_select.test | LINK | 0.405633 | 1.414396 | 2.657658 | — | — | — |
| ts_io_context.test | LINK | 0.310943 | 1.070557 | 1.456720 | — | — | — |
| ts_io_context_select.test | LINK | 0.323976 | 1.137683 | 2.018965 | — | — | — |
| ts_net.test | LINK | 0.450768 | 1.613580 | 3.073635 | — | — | — |
| ts_net_select.test | LINK | 0.469441 | 1.648223 | 3.252197 | — | — | — |
| ts_netfwd.test | LINK | 0.453594 | 1.689460 | 3.069310 | — | — | — |
| ts_netfwd_select.test | LINK | 0.469223 | 1.694710 | 3.209663 | — | — | — |
| ts_socket.test | LINK | 0.381628 | 1.289747 | 2.445694 | — | — | — |
| ts_socket_select.test | LINK | 0.383224 | 1.333150 | 2.515429 | — | — | — |
| ts_timer.test | LINK | 0.339240 | 1.150446 | 2.151916 | — | — | — |
| ts_timer_select.test | LINK | 0.338458 | 1.208819 | 2.107570 | — | — | — |
| use_awaitable.test | LINK | 0.117714 | 0.389583 | 0.595085 | — | — | — |
| use_awaitable_select.test | LINK | 0.142646 | 0.395213 | 0.592746 | — | — | — |
| wait_traits.test | LINK | 0.156186 | 0.392274 | 0.614788 | — | — | — |
| wait_traits_select.test | LINK | 0.190199 | 0.383956 | 0.587066 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.190291 | 0.403710 | 0.578233 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.189180 | 0.397228 | 0.580497 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.182970 | 0.397255 | 0.577895 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.187268 | 0.392790 | 0.590515 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.187980 | 0.407280 | 0.600223 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.186368 | 0.386468 | 0.567959 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.184538 | 0.387000 | 0.577526 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.189939 | 0.402022 | 0.602697 | — | — | — |
| windows_object_handle.test | LINK | 0.482826 | 1.064077 | 1.526466 | — | — | — |
| windows_object_handle_select.test | LINK | 0.513507 | 1.137323 | 1.979890 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.510548 | 1.115761 | 1.716558 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.541710 | 1.192947 | 2.135793 | — | — | — |
| windows_random_access_handle.test | LINK | 0.500328 | 1.050106 | 1.541553 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.534899 | 1.124466 | 2.002310 | — | — | — |
| windows_stream_handle.test | LINK | 0.496143 | 1.035994 | 1.556511 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.528065 | 1.101601 | 2.053317 | — | — | — |
| writable_pipe.test | LINK | 0.881422 | 4.285652 | 4.486245 | — | — | — |
| writable_pipe_select.test | LINK | 0.895103 | 4.470112 | 4.823207 | — | — | — |
| write.test | RUN | 2.499468 | 21.466691 | 23.314959 | 0.002774 | 0.002875 | 0.002586 |
| write_select.test | RUN | 2.513911 | 21.492573 | 23.926047 | 0.002794 | 0.003099 | 0.002568 |
| write_at.test | RUN | 2.595814 | 30.377567 | 30.958739 | 0.002876 | 0.003044 | 0.003145 |
| write_at_select.test | RUN | 2.628860 | 30.260672 | 30.854332 | 0.003217 | 0.003301 | 0.003321 |
| any_executor.test | RUN | 1.096692 | 10.331511 | 9.027587 | 0.002744 | 0.002757 | 0.002662 |
| blocking.test | RUN | 2.826287 | 12.379828 | 19.577618 | 0.008760 | 0.008468 | 0.008876 |
| blocking_adaptation.test | RUN | 1.380987 | 5.567854 | 9.072488 | 0.004248 | 0.004792 | 0.004881 |
| context_as.test | RUN | 0.702656 | 3.849039 | 3.156601 | 0.002100 | 0.002355 | 0.002200 |
| executor.test | RUN | 0.205539 | 0.391442 | 0.637849 | 0.002370 | 0.002100 | 0.002066 |
| inline_exception_handling.test | RUN | 2.721558 | 11.896595 | 19.885243 | 0.007113 | 0.005672 | 0.005706 |
| invocable_archetype.test | RUN | 0.191722 | 0.411624 | 0.584291 | 0.001676 | 0.002126 | 0.002098 |
| mapping.test | RUN | 2.377089 | 11.368927 | 18.607830 | 0.005723 | 0.005892 | 0.005829 |
| outstanding_work.test | RUN | 1.288954 | 5.056729 | 9.035114 | 0.004526 | 0.004305 | 0.005085 |
| prefer_only.test | RUN | 0.392524 | 2.108848 | 2.099834 | 0.001928 | 0.002042 | 0.002097 |
| relationship.test | RUN | 1.121887 | 5.157428 | 8.362732 | 0.003268 | 0.004638 | 0.004697 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.991× | 0.991×, 0.991× | 1.016× |
| clang | 1.002× | 1.003×, 1.002× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001911s | 0.001970s | 0.001969s | byte equality observed |
| any_completion_executor_select.test | 4 | 0.001901s | 0.001911s | 0.001949s | byte equality observed |
| any_completion_handler.test | 8 | 0.001502s | 0.001507s | 0.001435s | byte equality observed |
| any_completion_handler_select.test | 6 | 0.001510s | 0.001503s | 0.001512s | byte equality observed |
| any_io_executor.test | 3 | 0.001898s | 0.001909s | 0.001948s | byte equality observed |
| any_io_executor_select.test | 5 | 0.001906s | 0.001921s | 0.001970s | byte equality observed |
| append.test | 9 | 0.001441s | 0.001435s | 0.001427s | byte equality observed |
| append_select.test | 7 | 0.001406s | 0.001407s | 0.001403s | byte equality observed |
| as_tuple.test | 6 | 0.001524s | 0.001538s | 0.001564s | byte equality observed |
| as_tuple_select.test | 6 | 0.001462s | 0.001450s | 0.001470s | byte equality observed |
| bind_allocator.test | 1 | 0.001850s | 0.001886s | 0.001825s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001630s | 0.001615s | 0.001589s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.001301s | 0.001302s | 0.001308s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.001228s | 0.001217s | 0.001228s | byte equality observed |
| bind_executor.test | 1 | 0.001819s | 0.001857s | 0.001785s | byte equality observed |
| bind_executor_select.test | 1 | 0.002087s | 0.002053s | 0.001979s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.001254s | 0.001262s | 0.001252s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.001296s | 0.001303s | 0.001284s | byte equality observed |
| buffer.test | 10 | 0.001246s | 0.001282s | 0.001218s | byte equality observed |
| buffer_select.test | 10 | 0.001235s | 0.001284s | 0.001206s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001628s | 0.001636s | 0.001576s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001566s | 0.001561s | 0.001602s | byte equality observed |
| buffered_stream.test | 10 | 0.001600s | 0.001629s | 0.001568s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001570s | 0.001592s | 0.001560s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001630s | 0.001625s | 0.001589s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001566s | 0.001638s | 0.001551s | byte equality observed |
| buffers_iterator.test | 10 | 0.001230s | 0.001192s | 0.001272s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.001200s | 0.001156s | 0.001191s | byte equality observed |
| cancel_after.test | 1 | 0.003302s | 0.003595s | 0.003239s | byte equality observed |
| cancel_after_select.test | 1 | 0.002906s | 0.003033s | 0.002786s | byte equality observed |
| cancel_at.test | 1 | 0.003513s | 0.003821s | 0.003347s | byte equality observed |
| cancel_at_select.test | 1 | 0.003348s | 0.003606s | 0.003239s | byte equality observed |
| co_composed.test | 8 | 0.001183s | 0.001210s | 0.001211s | byte equality observed |
| co_composed_select.test | 7 | 0.001159s | 0.001171s | 0.001236s | byte equality observed |
| compose.test | 1 | 0.001820s | 0.001870s | 0.001867s | byte equality observed |
| compose_select.test | 1 | 0.001583s | 0.001560s | 0.001522s | byte equality observed |
| composed.test | 1 | 0.002113s | 0.002116s | 0.002034s | byte equality observed |
| composed_select.test | 1 | 0.001705s | 0.001597s | 0.001626s | byte equality observed |
| config.test | 10 | 0.001283s | 0.001327s | 0.001251s | byte equality observed |
| config_select.test | 10 | 0.001334s | 0.001309s | 0.001243s | byte equality observed |
| connect_pipe.test | 10 | 0.001354s | 0.001354s | 0.001345s | byte equality observed |
| connect_pipe_select.test | 10 | 0.001314s | 0.001332s | 0.001298s | byte equality observed |
| consign.test | 10 | 0.001339s | 0.001281s | 0.001291s | byte equality observed |
| consign_select.test | 10 | 0.001223s | 0.001261s | 0.001263s | byte equality observed |
| deadline_timer.test | 1 | 0.002579s | 0.002730s | 0.002581s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002318s | 0.002319s | 0.002280s | byte equality observed |
| deferred.test | 10 | 0.001133s | 0.001136s | 0.001120s | byte equality observed |
| deferred_select.test | 10 | 0.001092s | 0.001099s | 0.001084s | byte equality observed |
| disposition.test | 10 | 0.001158s | 0.001174s | 0.001155s | byte equality observed |
| disposition_select.test | 10 | 0.001153s | 0.001161s | 0.001153s | byte equality observed |
| error.test | 10 | 0.001121s | 0.001140s | 0.001126s | byte equality observed |
| error_select.test | 10 | 0.001136s | 0.001140s | 0.001124s | byte equality observed |
| inline_executor.test | 10 | 0.001142s | 0.001146s | 0.001129s | byte equality observed |
| inline_executor_select.test | 10 | 0.001145s | 0.001146s | 0.001133s | byte equality observed |
| inline_or_executor.test | 10 | 0.001147s | 0.001165s | 0.001134s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.001158s | 0.001165s | 0.001135s | byte equality observed |
| io_context.test | 1 | 0.002110s | 0.002085s | 0.002270s | byte equality observed |
| io_context_select.test | 1 | 0.002440s | 0.002463s | 0.002396s | byte equality observed |
| io_context_strand.test | 1 | 0.002408s | 0.002461s | 0.002407s | byte equality observed |
| io_context_strand_select.test | 1 | 0.002189s | 0.002144s | 0.002130s | byte equality observed |
| ip_host_name.test | 10 | 0.001158s | 0.001157s | 0.001144s | byte equality observed |
| ip_host_name_select.test | 10 | 0.001116s | 0.001110s | 0.001106s | byte equality observed |
| ip_icmp.test | 10 | 0.001155s | 0.001150s | 0.001126s | byte equality observed |
| ip_icmp_select.test | 10 | 0.001155s | 0.001151s | 0.001124s | byte equality observed |
| ip_multicast.test | 10 | 0.001238s | 0.001235s | 0.001219s | byte equality observed |
| ip_multicast_select.test | 10 | 0.001208s | 0.001217s | 0.001192s | byte equality observed |
| ip_tcp.test | 10 | 0.001730s | 0.001722s | 0.001706s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001657s | 0.001665s | 0.001622s | byte equality observed |
| ip_udp.test | 10 | 0.001256s | 0.001273s | 0.001240s | byte equality observed |
| ip_udp_select.test | 10 | 0.001237s | 0.001309s | 0.001225s | byte equality observed |
| ip_unicast.test | 10 | 0.001194s | 0.001373s | 0.001190s | byte equality observed |
| ip_unicast_select.test | 10 | 0.001181s | 0.001296s | 0.001167s | byte equality observed |
| ip_v6_only.test | 10 | 0.001197s | 0.001330s | 0.001189s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.001172s | 0.001314s | 0.001174s | byte equality observed |
| is_read_buffered.test | 10 | 0.001093s | 0.001241s | 0.001092s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.001126s | 0.001265s | 0.001161s | byte equality observed |
| is_write_buffered.test | 10 | 0.001273s | 0.001249s | 0.001222s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.001286s | 0.001249s | 0.001230s | byte equality observed |
| prepend.test | 10 | 0.001331s | 0.001316s | 0.001285s | byte equality observed |
| prepend_select.test | 10 | 0.001283s | 0.001309s | 0.001231s | byte equality observed |
| read.test | 10 | 0.001772s | 0.001756s | 0.001692s | byte equality observed |
| read_at.test | 9 | 0.002169s | 0.002199s | 0.002113s | byte equality observed |
| read_at_select.test | 9 | 0.002187s | 0.002253s | 0.002123s | byte equality observed |
| read_select.test | 10 | 0.001762s | 0.001744s | 0.001684s | byte equality observed |
| read_until.test | 10 | 0.001473s | 0.001438s | 0.001438s | byte equality observed |
| read_until_select.test | 10 | 0.001487s | 0.001424s | 0.001432s | byte equality observed |
| recycling_allocator.test | 10 | 0.001263s | 0.001204s | 0.001218s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.001244s | 0.001229s | 0.001226s | byte equality observed |
| signal_set.test | 10 | 0.001274s | 0.001273s | 0.001281s | byte equality observed |
| signal_set_select.test | 10 | 0.001223s | 0.001265s | 0.001248s | byte equality observed |
| socket_base.test | 10 | 0.001422s | 0.001365s | 0.001324s | byte equality observed |
| socket_base_select.test | 10 | 0.001365s | 0.001346s | 0.001314s | byte equality observed |
| spawn.test | 10 | 0.001507s | 0.001485s | 0.001442s | byte equality observed |
| spawn_select.test | 10 | 0.001479s | 0.001465s | 0.001461s | byte equality observed |
| static_thread_pool.test | 10 | 0.001253s | 0.001201s | 0.001232s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.001179s | 0.001187s | 0.001191s | byte equality observed |
| strand.test | 1 | 0.002227s | 0.002280s | 0.002183s | byte equality observed |
| strand_select.test | 1 | 0.001870s | 0.001872s | 0.001887s | byte equality observed |
| streambuf.test | 10 | 0.001235s | 0.001235s | 0.001201s | byte equality observed |
| streambuf_select.test | 10 | 0.001233s | 0.001229s | 0.001231s | byte equality observed |
| thread_pool.test | 8 | 0.002850s | 0.002891s | 0.002903s | byte equality observed |
| thread_pool_select.test | 7 | 0.002848s | 0.002853s | 0.002841s | byte equality observed |
| write.test | 10 | 0.001772s | 0.001774s | 0.001830s | byte equality observed |
| write_at.test | 10 | 0.001926s | 0.001956s | 0.001892s | byte equality observed |
| write_at_select.test | 10 | 0.001959s | 0.001950s | 0.001886s | byte equality observed |
| write_select.test | 10 | 0.001752s | 0.001843s | 0.001671s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
