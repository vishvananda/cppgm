# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.532463 | 3.411996 | 3.024808 | 0.001683 | 0.001594 | 0.002053 |
| any_completion_executor_select.test | RUN | 0.545519 | 3.431622 | 3.172900 | 0.001737 | 0.001733 | 0.001920 |
| any_completion_handler.test | RUN | 0.612916 | 3.123784 | 2.812129 | 0.001276 | 0.001282 | 0.001249 |
| any_completion_handler_select.test | RUN | 0.608847 | 3.221997 | 2.971695 | 0.001573 | 0.001317 | 0.001588 |
| any_io_executor.test | RUN | 0.559616 | 3.670749 | 3.310998 | 0.001819 | 0.001873 | 0.002005 |
| any_io_executor_select.test | RUN | 0.577868 | 3.623844 | 3.468470 | 0.001384 | 0.002132 | 0.001997 |
| append.test | RUN | 0.516038 | 2.934436 | 2.480316 | 0.001107 | 0.001520 | 0.001345 |
| append_select.test | RUN | 0.532310 | 3.026541 | 2.467222 | 0.001203 | 0.001430 | 0.001397 |
| as_tuple.test | RUN | 0.687513 | 3.567947 | 3.523668 | 0.001420 | 0.001463 | 0.001469 |
| as_tuple_select.test | RUN | 0.694113 | 3.544572 | 3.472954 | 0.001391 | 0.001571 | 0.001520 |
| associated_allocator.test | LINK | 0.126966 | 0.293099 | 0.367411 | — | — | — |
| associated_allocator_select.test | LINK | 0.132131 | 0.288143 | 0.360550 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.142686 | 0.313750 | 0.400797 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.148747 | 0.316364 | 0.395796 | — | — | — |
| associated_executor.test | LINK | 0.206828 | 0.539963 | 0.693523 | — | — | — |
| associated_executor_select.test | LINK | 0.208707 | 0.542765 | 0.683410 | — | — | — |
| associated_immediate_executor.test | LINK | 0.190767 | 0.504997 | 0.598596 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.195302 | 0.505148 | 0.598130 | — | — | — |
| associator.test | LINK | 0.104311 | 0.232737 | 0.302625 | — | — | — |
| associator_select.test | LINK | 0.104942 | 0.239454 | 0.301306 | — | — | — |
| awaitable.test | LINK | 0.105038 | 0.240840 | 0.297311 | — | — | — |
| awaitable_select.test | LINK | 0.110346 | 0.241782 | 0.303151 | — | — | — |
| basic_datagram_socket.test | LINK | 0.330583 | 0.760809 | 1.144370 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.335753 | 0.784518 | 1.165120 | — | — | — |
| basic_deadline_timer.test | LINK | 0.390538 | 0.922757 | 1.310090 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.403055 | 0.918723 | 1.330161 | — | — | — |
| basic_file.test | LINK | 0.105490 | 0.238593 | 0.301566 | — | — | — |
| basic_file_select.test | LINK | 0.103717 | 0.244702 | 0.302415 | — | — | — |
| basic_random_access_file.test | LINK | 0.110911 | 0.243058 | 0.303469 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.109644 | 0.240187 | 0.302572 | — | — | — |
| basic_raw_socket.test | LINK | 0.335720 | 0.763537 | 1.141759 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.339240 | 0.786934 | 1.158226 | — | — | — |
| basic_readable_pipe.test | LINK | 0.318054 | 0.735023 | 0.988134 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.342640 | 0.776969 | 1.197719 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.333587 | 0.774869 | 1.128787 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.336648 | 0.784276 | 1.168106 | — | — | — |
| basic_signal_set.test | LINK | 0.307768 | 0.707580 | 0.892377 | — | — | — |
| basic_signal_set_select.test | LINK | 0.323306 | 0.753936 | 1.114101 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.341830 | 0.772828 | 1.141224 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.343719 | 0.783128 | 1.167137 | — | — | — |
| basic_stream_file.test | LINK | 0.104110 | 0.239037 | 0.300613 | — | — | — |
| basic_stream_file_select.test | LINK | 0.105366 | 0.238915 | 0.296922 | — | — | — |
| basic_stream_socket.test | LINK | 0.334540 | 0.762473 | 1.139455 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.340291 | 0.787115 | 1.164984 | — | — | — |
| basic_streambuf.test | LINK | 0.161541 | 0.345011 | 0.446688 | — | — | — |
| basic_streambuf_select.test | LINK | 0.162108 | 0.345162 | 0.441109 | — | — | — |
| basic_waitable_timer.test | LINK | 0.311704 | 0.718145 | 1.062023 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.318497 | 0.736459 | 1.090161 | — | — | — |
| basic_writable_pipe.test | LINK | 0.321406 | 0.723429 | 0.986778 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.330731 | 0.779217 | 1.194940 | — | — | — |
| bind_allocator.test | RUN | 0.564914 | 2.932656 | 2.734043 | 0.001922 | 0.001704 | 0.001706 |
| bind_allocator_select.test | RUN | 0.581021 | 3.001616 | 2.674072 | 0.001567 | 0.001631 | 0.001685 |
| bind_cancellation_slot.test | RUN | 0.578222 | 3.020696 | 2.749684 | 0.001424 | 0.000927 | 0.001029 |
| bind_cancellation_slot_select.test | RUN | 0.590467 | 3.001414 | 2.652597 | 0.001004 | 0.000959 | 0.001047 |
| bind_executor.test | RUN | 0.391591 | 2.057039 | 1.739213 | 0.001697 | 0.001582 | 0.001650 |
| bind_executor_select.test | RUN | 0.399722 | 2.057797 | 1.716201 | 0.001519 | 0.001331 | 0.001641 |
| bind_immediate_executor.test | RUN | 0.294935 | 1.685929 | 1.092771 | 0.001059 | 0.000920 | 0.000968 |
| bind_immediate_executor_select.test | RUN | 0.300998 | 1.630057 | 1.202628 | 0.001014 | 0.000956 | 0.001006 |
| buffer.test | RUN | 0.175500 | 0.689437 | 0.643131 | 0.000994 | 0.000890 | 0.000993 |
| buffer_select.test | RUN | 0.175008 | 0.687883 | 0.639884 | 0.000979 | 0.000952 | 0.001005 |
| buffer_registration.test | LINK | 0.138248 | 0.337864 | 0.379968 | — | — | — |
| buffer_registration_select.test | LINK | 0.138223 | 0.338899 | 0.374258 | — | — | — |
| buffered_read_stream.test | RUN | 0.682590 | 4.482109 | 3.967976 | 0.001266 | 0.001516 | 0.001570 |
| buffered_read_stream_select.test | RUN | 0.690028 | 4.624019 | 3.825319 | 0.001350 | 0.001490 | 0.001673 |
| buffered_stream.test | RUN | 0.977965 | 7.124025 | 6.962408 | 0.001936 | 0.001549 | 0.001819 |
| buffered_stream_select.test | RUN | 1.032598 | 7.205164 | 6.688628 | 0.001698 | 0.001707 | 0.001730 |
| buffered_write_stream.test | RUN | 1.130016 | 6.141833 | 5.900181 | 0.001916 | 0.001491 | 0.001884 |
| buffered_write_stream_select.test | RUN | 1.143858 | 6.197857 | 5.639101 | 0.001766 | 0.001629 | 0.001681 |
| buffers_iterator.test | RUN | 0.331883 | 0.545661 | 0.898082 | 0.001337 | 0.001254 | 0.001212 |
| buffers_iterator_select.test | RUN | 0.327801 | 0.552105 | 0.896378 | 0.001233 | 0.001292 | 0.001196 |
| cancel_after.test | RUN | 0.936842 | 4.853858 | 4.214956 | 0.004042 | 0.003205 | 0.003368 |
| cancel_after_select.test | RUN | 0.941864 | 4.771213 | 4.170511 | 0.003673 | 0.002604 | 0.003992 |
| cancel_at.test | RUN | 0.888528 | 4.365861 | 4.169719 | 0.003495 | 0.002701 | 0.003322 |
| cancel_at_select.test | RUN | 0.839391 | 4.284610 | 4.111068 | 0.003598 | 0.002589 | 0.003361 |
| cancellation_signal.test | LINK | 0.093828 | 0.200058 | 0.289394 | — | — | — |
| cancellation_signal_select.test | LINK | 0.095803 | 0.201972 | 0.256545 | — | — | — |
| cancellation_state.test | LINK | 0.120902 | 0.200898 | 0.380339 | — | — | — |
| cancellation_state_select.test | LINK | 0.142345 | 0.199719 | 0.378821 | — | — | — |
| cancellation_type.test | LINK | 0.106608 | 0.158373 | 0.291821 | — | — | — |
| cancellation_type_select.test | LINK | 0.107208 | 0.156802 | 0.299462 | — | — | — |
| co_composed.test | RUN | 0.110531 | 0.158843 | 0.294096 | 0.001241 | 0.000875 | 0.001315 |
| co_composed_select.test | RUN | 0.106842 | 0.162241 | 0.291953 | 0.001190 | 0.001348 | 0.001169 |
| co_spawn.test | LINK | 0.104038 | 0.220406 | 0.298601 | — | — | — |
| co_spawn_select.test | LINK | 0.108915 | 0.204390 | 0.289271 | — | — | — |
| completion_condition.test | LINK | 0.143211 | 0.367890 | 0.401055 | — | — | — |
| completion_condition_select.test | LINK | 0.136855 | 0.370712 | 0.400538 | — | — | — |
| compose.test | RUN | 0.697532 | 3.701362 | 3.419026 | 0.002044 | 0.001804 | 0.001878 |
| compose_select.test | RUN | 0.715649 | 3.687276 | 3.387717 | 0.001988 | 0.001285 | 0.001584 |
| composed.test | RUN | 0.684132 | 3.636710 | 3.307791 | 0.001465 | 0.001425 | 0.001636 |
| composed_select.test | RUN | 0.675494 | 3.612435 | 3.275892 | 0.001557 | 0.001338 | 0.001443 |
| config.test | RUN | 0.324784 | 2.375972 | 1.435451 | 0.001396 | 0.001225 | 0.001371 |
| config_select.test | RUN | 0.383441 | 2.468153 | 1.602998 | 0.001418 | 0.001179 | 0.001225 |
| connect.test | LINK | 1.138007 | 7.973287 | 6.982786 | — | — | — |
| connect_select.test | LINK | 1.152118 | 7.934434 | 7.048911 | — | — | — |
| connect_pipe.test | RUN | 0.599372 | 2.984498 | 2.573273 | 0.001451 | 0.001391 | 0.001457 |
| connect_pipe_select.test | RUN | 0.625434 | 3.085068 | 2.760743 | 0.001578 | 0.001243 | 0.001314 |
| consign.test | RUN | 0.522666 | 2.926225 | 2.401742 | 0.001494 | 0.001311 | 0.001295 |
| consign_select.test | RUN | 0.530415 | 2.970687 | 2.365236 | 0.001443 | 0.001276 | 0.001222 |
| coroutine.test | LINK | 0.114161 | 0.280326 | 0.333695 | — | — | — |
| coroutine_select.test | LINK | 0.115439 | 0.277258 | 0.329235 | — | — | — |
| deadline_timer.test | RUN | 0.767045 | 3.882508 | 3.404601 | 0.002804 | 0.002948 | 0.003030 |
| deadline_timer_select.test | RUN | 0.771654 | 3.833855 | 3.394385 | 0.002612 | 0.003208 | 0.002193 |
| deferred.test | RUN | 0.121930 | 0.255973 | 0.312678 | 0.001350 | 0.001387 | 0.001213 |
| deferred_select.test | RUN | 0.119256 | 0.261841 | 0.312708 | 0.001263 | 0.001227 | 0.001378 |
| detached.test | LINK | 0.136629 | 0.294121 | 0.350027 | — | — | — |
| detached_select.test | LINK | 0.136246 | 0.286808 | 0.353839 | — | — | — |
| disposition.test | RUN | 0.161058 | 0.705853 | 0.655778 | 0.000983 | 0.001352 | 0.001359 |
| disposition_select.test | RUN | 0.131975 | 0.695020 | 0.662001 | 0.000962 | 0.001407 | 0.001262 |
| error.test | RUN | 0.118065 | 0.674426 | 0.582903 | 0.000953 | 0.001299 | 0.001377 |
| error_select.test | RUN | 0.118784 | 0.668045 | 0.586844 | 0.000967 | 0.001339 | 0.001310 |
| file_base.test | LINK | 0.146213 | 0.554533 | 0.639691 | — | — | — |
| file_base_select.test | LINK | 0.146534 | 0.550188 | 0.563588 | — | — | — |
| fwd_first.test | LINK | 0.341028 | 0.962574 | 1.153048 | — | — | — |
| fwd_last.test | LINK | 0.337905 | 0.899914 | 1.153846 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.127481 | 0.323333 | 0.412044 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.125040 | 0.321255 | 0.408825 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.575938 | 3.021373 | 2.432298 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.569639 | 3.087415 | 2.392094 | — | — | — |
| generic_raw_protocol.test | LINK | 0.578565 | 2.997717 | 2.407780 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.569081 | 3.076983 | 2.367522 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.496138 | 2.544904 | 2.075476 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.492941 | 2.559461 | 2.067602 | — | — | — |
| generic_stream_protocol.test | LINK | 0.525761 | 2.724374 | 2.234525 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.518674 | 2.781354 | 2.212848 | — | — | — |
| high_resolution_timer.test | LINK | 0.214946 | 0.475794 | 0.643753 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.213613 | 0.487478 | 0.655472 | — | — | — |
| immediate.test | LINK | 0.144180 | 0.369485 | 0.396184 | — | — | — |
| immediate_select.test | LINK | 0.146439 | 0.368561 | 0.390675 | — | — | — |
| inline_executor.test | RUN | 0.186674 | 0.576822 | 0.596706 | 0.000972 | 0.000982 | 0.000989 |
| inline_executor_select.test | RUN | 0.184588 | 0.577355 | 0.590880 | 0.000966 | 0.000970 | 0.000857 |
| inline_or_executor.test | RUN | 0.309506 | 1.772561 | 1.189097 | 0.000972 | 0.000958 | 0.000953 |
| inline_or_executor_select.test | RUN | 0.314983 | 1.827024 | 1.286893 | 0.000935 | 0.001003 | 0.000918 |
| io_context.test | RUN | 0.444422 | 2.732390 | 2.091145 | 0.001802 | 0.001932 | 0.001926 |
| io_context_select.test | RUN | 0.449636 | 2.678011 | 2.087454 | 0.001689 | 0.001775 | 0.001832 |
| io_context_strand.test | RUN | 0.424818 | 2.264854 | 1.819920 | 0.001892 | 0.001827 | 0.001882 |
| io_context_strand_select.test | RUN | 0.429461 | 2.228687 | 1.824646 | 0.001555 | 0.001593 | 0.001631 |
| ip_address.test | LINK | 0.148028 | 0.516314 | 0.525580 | — | — | — |
| ip_address_select.test | LINK | 0.149968 | 0.512082 | 0.531776 | — | — | — |
| ip_address_v4.test | LINK | 0.153214 | 0.541224 | 0.872129 | — | — | — |
| ip_address_v4_select.test | LINK | 0.152306 | 0.541147 | 0.891424 | — | — | — |
| ip_address_v6.test | LINK | 0.174266 | 0.708920 | 1.090472 | — | — | — |
| ip_address_v6_select.test | LINK | 0.174871 | 0.707354 | 1.097964 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.130160 | 0.338353 | 0.705003 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.130107 | 0.338097 | 0.693428 | — | — | — |
| ip_basic_resolver.test | LINK | 0.215996 | 0.492339 | 1.057852 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.219020 | 0.549588 | 1.065649 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.072188 | 0.212533 | 0.301374 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.071562 | 0.223707 | 0.292491 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.130681 | 0.496819 | 0.681845 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.128440 | 0.500141 | 0.680951 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.129564 | 0.482043 | 0.652799 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.126230 | 0.483085 | 0.648137 | — | — | — |
| ip_host_name.test | RUN | 0.135293 | 0.650629 | 0.759499 | 0.000950 | 0.001383 | 0.001279 |
| ip_host_name_select.test | RUN | 0.133058 | 0.651259 | 0.746825 | 0.000902 | 0.001178 | 0.001206 |
| ip_icmp.test | RUN | 0.710605 | 6.323778 | 5.037908 | 0.000944 | 0.001318 | 0.001205 |
| ip_icmp_select.test | RUN | 0.707510 | 6.409051 | 4.901229 | 0.000897 | 0.001345 | 0.001263 |
| ip_multicast.test | RUN | 0.384598 | 3.129287 | 2.792147 | 0.001025 | 0.001410 | 0.001365 |
| ip_multicast_select.test | RUN | 0.394733 | 3.127707 | 2.768763 | 0.000956 | 0.001301 | 0.001354 |
| ip_resolver_query_base.test | LINK | 0.081181 | 0.258556 | 0.305093 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.080554 | 0.260727 | 0.311815 | — | — | — |
| ip_tcp.test | RUN | 1.043792 | 9.449431 | 7.753053 | 0.001313 | 0.001944 | 0.001554 |
| ip_tcp_select.test | RUN | 1.052339 | 9.787911 | 7.456810 | 0.001336 | 0.001866 | 0.001773 |
| ip_udp.test | RUN | 0.761203 | 6.657897 | 5.273127 | 0.001106 | 0.001592 | 0.001391 |
| ip_udp_select.test | RUN | 0.752208 | 6.860193 | 5.174132 | 0.001026 | 0.001532 | 0.001353 |
| ip_unicast.test | RUN | 0.355197 | 2.917877 | 2.471001 | 0.000989 | 0.001493 | 0.001222 |
| ip_unicast_select.test | RUN | 0.358556 | 2.930759 | 2.438469 | 0.000960 | 0.001479 | 0.001241 |
| ip_v6_only.test | RUN | 0.375819 | 2.999284 | 2.571596 | 0.001026 | 0.001758 | 0.001221 |
| ip_v6_only_select.test | RUN | 0.386958 | 3.108101 | 2.541549 | 0.000968 | 0.001632 | 0.001129 |
| is_read_buffered.test | RUN | 0.253022 | 0.889554 | 1.316754 | 0.000944 | 0.001350 | 0.001170 |
| is_read_buffered_select.test | RUN | 0.255727 | 0.919199 | 1.351495 | 0.000931 | 0.001516 | 0.000931 |
| is_write_buffered.test | RUN | 0.251384 | 0.893411 | 1.274343 | 0.000965 | 0.001175 | 0.001213 |
| is_write_buffered_select.test | RUN | 0.256113 | 0.923289 | 1.296436 | 0.000953 | 0.001404 | 0.001134 |
| local_basic_endpoint.test | LINK | 0.125155 | 0.501544 | 0.661324 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.124058 | 0.494906 | 0.666032 | — | — | — |
| local_connect_pair.test | LINK | 0.349939 | 2.932978 | 2.329523 | — | — | — |
| local_connect_pair_select.test | LINK | 0.351090 | 2.958528 | 2.296651 | — | — | — |
| local_datagram_protocol.test | LINK | 0.484488 | 3.870558 | 3.307904 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.491380 | 3.857485 | 3.259243 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.492014 | 3.792682 | 3.329433 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.485370 | 3.852423 | 3.282435 | — | — | — |
| local_stream_protocol.test | LINK | 0.447287 | 3.587639 | 3.122311 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.455067 | 3.593575 | 3.111721 | — | — | — |
| placeholders.test | LINK | 0.080046 | 0.262238 | 0.329730 | — | — | — |
| placeholders_select.test | LINK | 0.082219 | 0.260587 | 0.329899 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.218205 | 0.735812 | 0.976124 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.227657 | 0.779261 | 1.173018 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.221103 | 0.735914 | 0.953909 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.227331 | 0.780855 | 1.163891 | — | — | — |
| posix_descriptor_base.test | LINK | 0.087413 | 0.275668 | 0.324021 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.086892 | 0.273586 | 0.318945 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.479132 | 3.655090 | 3.104609 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.548136 | 3.689029 | 3.120693 | — | — | — |
| prepend.test | RUN | 0.500361 | 2.925740 | 2.400531 | 0.001250 | 0.001228 | 0.001408 |
| prepend_select.test | RUN | 0.526496 | 2.999230 | 2.425557 | 0.001351 | 0.001337 | 0.001286 |
| random_access_file.test | LINK | 0.293494 | 0.659981 | 0.790658 | — | — | — |
| random_access_file_select.test | LINK | 0.311840 | 0.710035 | 0.991250 | — | — | — |
| read.test | RUN | 1.703913 | 18.724343 | 14.180597 | 0.001726 | 0.001839 | 0.001888 |
| read_select.test | RUN | 1.719680 | 18.698382 | 14.348294 | 0.001708 | 0.002100 | 0.001702 |
| read_at.test | RUN | 1.712356 | 24.515526 | 18.787132 | 0.002132 | 0.002258 | 0.002028 |
| read_at_select.test | RUN | 1.720093 | 24.594343 | 18.896563 | 0.002142 | 0.002442 | 0.002228 |
| read_until.test | RUN | 0.889877 | 7.295005 | 5.344317 | 0.001465 | 0.001435 | 0.001487 |
| read_until_select.test | RUN | 0.902203 | 7.381569 | 5.526185 | 0.001624 | 0.001452 | 0.001397 |
| readable_pipe.test | LINK | 0.545796 | 2.998473 | 2.443829 | — | — | — |
| readable_pipe_select.test | LINK | 0.564069 | 3.138299 | 2.565856 | — | — | — |
| recycling_allocator.test | RUN | 0.157763 | 0.419795 | 0.478529 | 0.001145 | 0.001237 | 0.001182 |
| recycling_allocator_select.test | RUN | 0.154971 | 0.419727 | 0.476534 | 0.001188 | 0.001362 | 0.001317 |
| redirect_disposition.test | LINK | 0.705010 | 4.182930 | 3.756227 | — | — | — |
| redirect_disposition_select.test | LINK | 0.711199 | 4.124008 | 3.712022 | — | — | — |
| redirect_error.test | LINK | 0.629680 | 3.473121 | 3.263751 | — | — | — |
| redirect_error_select.test | LINK | 0.639686 | 3.437484 | 3.242803 | — | — | — |
| registered_buffer.test | LINK | 0.157272 | 0.339059 | 0.434850 | — | — | — |
| registered_buffer_select.test | LINK | 0.150477 | 0.337559 | 0.436012 | — | — | — |
| signal_set.test | RUN | 0.521791 | 2.942801 | 2.291659 | 0.001394 | 0.001328 | 0.001264 |
| signal_set_select.test | RUN | 0.551383 | 3.024492 | 2.500334 | 0.001191 | 0.001447 | 0.001198 |
| signal_set_base.test | LINK | 0.123329 | 0.271281 | 0.313234 | — | — | — |
| signal_set_base_select.test | LINK | 0.126818 | 0.267235 | 0.308737 | — | — | — |
| socket_base.test | RUN | 0.632661 | 4.296338 | 3.473165 | 0.001395 | 0.001498 | 0.001502 |
| socket_base_select.test | RUN | 0.645239 | 4.162125 | 3.444871 | 0.001270 | 0.001540 | 0.001516 |
| spawn.test | RUN | 1.116602 | 7.100661 | 6.043235 | 0.001594 | 0.001518 | 0.001498 |
| spawn_select.test | RUN | 1.128837 | 7.116689 | 5.974209 | 0.001535 | 0.001632 | 0.001412 |
| static_thread_pool.test | RUN | 0.279286 | 0.652166 | 0.777529 | 0.001444 | 0.001071 | 0.001405 |
| static_thread_pool_select.test | RUN | 0.293640 | 0.704134 | 0.998192 | 0.001197 | 0.001327 | 0.001119 |
| steady_timer.test | LINK | 0.315271 | 0.739242 | 1.073216 | — | — | — |
| steady_timer_select.test | LINK | 0.321234 | 0.756827 | 1.107551 | — | — | — |
| strand.test | RUN | 0.691578 | 4.002132 | 3.554526 | 0.002092 | 0.001831 | 0.002147 |
| strand_select.test | RUN | 0.715893 | 3.929775 | 3.544860 | 0.002123 | 0.002085 | 0.002026 |
| stream_file.test | LINK | 0.296750 | 0.657490 | 0.817754 | — | — | — |
| stream_file_select.test | LINK | 0.309345 | 0.603576 | 0.994664 | — | — | — |
| streambuf.test | RUN | 0.181335 | 0.372631 | 0.566294 | 0.000926 | 0.001014 | 0.001278 |
| streambuf_select.test | RUN | 0.160088 | 0.373559 | 0.429463 | 0.000892 | 0.000993 | 0.000912 |
| system_timer.test | LINK | 0.455241 | 2.565262 | 2.208132 | — | — | — |
| system_timer_select.test | LINK | 0.455628 | 2.508462 | 2.035679 | — | — | — |
| system_context.test | LINK | 0.195625 | 0.433058 | 0.470692 | — | — | — |
| system_context_select.test | LINK | 0.201235 | 0.457823 | 0.597830 | — | — | — |
| system_executor.test | LINK | 0.261826 | 1.447216 | 0.953717 | — | — | — |
| system_executor_select.test | LINK | 0.270290 | 1.407567 | 1.048688 | — | — | — |
| this_coro.test | LINK | 0.070849 | 0.160674 | 0.187537 | — | — | — |
| this_coro_select.test | LINK | 0.073358 | 0.162473 | 0.186705 | — | — | — |
| thread_pool.test | RUN | 0.315342 | 1.869011 | 1.256396 | 0.001708 | 0.001800 | 0.001606 |
| thread_pool_select.test | RUN | 0.325310 | 1.869992 | 1.353913 | 0.001682 | 0.001561 | 0.001665 |
| time_traits.test | LINK | 0.163905 | 0.331841 | 0.383959 | — | — | — |
| time_traits_select.test | LINK | 0.164066 | 0.428556 | 0.377417 | — | — | — |
| ts_buffer.test | LINK | 0.157297 | 0.567991 | 0.399112 | — | — | — |
| ts_buffer_select.test | LINK | 0.160819 | 0.555832 | 0.404650 | — | — | — |
| ts_executor.test | LINK | 0.230317 | 0.783984 | 0.637729 | — | — | — |
| ts_executor_select.test | LINK | 0.243323 | 0.824261 | 0.795963 | — | — | — |
| ts_internet.test | LINK | 0.253567 | 0.856117 | 1.053843 | — | — | — |
| ts_internet_select.test | LINK | 0.253340 | 0.879447 | 1.107818 | — | — | — |
| ts_io_context.test | LINK | 0.195030 | 0.656977 | 0.760027 | — | — | — |
| ts_io_context_select.test | LINK | 0.205135 | 0.697243 | 0.991001 | — | — | — |
| ts_net.test | LINK | 0.289933 | 1.031904 | 1.601406 | — | — | — |
| ts_net_select.test | LINK | 0.296411 | 1.051076 | 1.612516 | — | — | — |
| ts_netfwd.test | LINK | 0.289839 | 1.017527 | 1.550084 | — | — | — |
| ts_netfwd_select.test | LINK | 0.295287 | 1.067100 | 1.607868 | — | — | — |
| ts_socket.test | LINK | 0.237328 | 0.806549 | 1.195513 | — | — | — |
| ts_socket_select.test | LINK | 0.245513 | 0.834737 | 1.229169 | — | — | — |
| ts_timer.test | LINK | 0.217137 | 0.719345 | 1.035851 | — | — | — |
| ts_timer_select.test | LINK | 0.218506 | 0.746396 | 1.075393 | — | — | — |
| use_awaitable.test | LINK | 0.073796 | 0.245173 | 0.287054 | — | — | — |
| use_awaitable_select.test | LINK | 0.072461 | 0.237749 | 0.287827 | — | — | — |
| wait_traits.test | LINK | 0.074068 | 0.243690 | 0.295805 | — | — | — |
| wait_traits_select.test | LINK | 0.073302 | 0.243776 | 0.288502 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.072095 | 0.241858 | 0.297766 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.073098 | 0.241522 | 0.295807 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.073692 | 0.239324 | 0.291597 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.072308 | 0.243812 | 0.292408 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.072961 | 0.239530 | 0.292821 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.072644 | 0.243530 | 0.291072 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.073068 | 0.244841 | 0.286389 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.075477 | 0.237416 | 0.294267 | — | — | — |
| windows_object_handle.test | LINK | 0.199699 | 0.667925 | 0.785567 | — | — | — |
| windows_object_handle_select.test | LINK | 0.211169 | 0.717867 | 0.985543 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.207429 | 0.703567 | 0.857279 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.216461 | 0.753770 | 1.078536 | — | — | — |
| windows_random_access_handle.test | LINK | 0.203035 | 0.672467 | 0.784198 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.213704 | 0.708076 | 0.987946 | — | — | — |
| windows_stream_handle.test | LINK | 0.203023 | 0.677723 | 0.787718 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.210009 | 0.718915 | 0.997977 | — | — | — |
| writable_pipe.test | LINK | 0.396164 | 2.927525 | 2.499157 | — | — | — |
| writable_pipe_select.test | LINK | 0.468587 | 3.079159 | 2.622082 | — | — | — |
| write.test | RUN | 1.698922 | 15.454923 | 13.931470 | 0.001909 | 0.001968 | 0.001831 |
| write_select.test | RUN | 1.727677 | 15.608014 | 14.177786 | 0.001911 | 0.001812 | 0.001966 |
| write_at.test | RUN | 1.752188 | 20.837625 | 17.844456 | 0.001982 | 0.001955 | 0.001970 |
| write_at_select.test | RUN | 1.764626 | 20.820545 | 18.007836 | 0.001994 | 0.002167 | 0.002164 |
| any_executor.test | RUN | 0.693351 | 6.853333 | 5.798452 | 0.001667 | 0.001596 | 0.001800 |
| blocking.test | RUN | 1.482760 | 9.141711 | 11.667319 | 0.003429 | 0.003181 | 0.003436 |
| blocking_adaptation.test | RUN | 0.746548 | 3.862420 | 5.229554 | 0.002229 | 0.002285 | 0.002274 |
| context_as.test | RUN | 0.435286 | 2.716814 | 1.782511 | 0.001461 | 0.001592 | 0.001439 |
| executor.test | RUN | 0.110537 | 0.251933 | 0.310602 | 0.001267 | 0.001318 | 0.001273 |
| inline_exception_handling.test | RUN | 1.370466 | 8.604465 | 11.272487 | 0.002408 | 0.002374 | 0.002301 |
| invocable_archetype.test | RUN | 0.106593 | 0.244652 | 0.298186 | 0.001301 | 0.001242 | 0.001256 |
| mapping.test | RUN | 1.514219 | 8.148850 | 11.651154 | 0.002504 | 0.002367 | 0.002434 |
| outstanding_work.test | RUN | 0.682635 | 3.623022 | 5.011840 | 0.002174 | 0.002140 | 0.002160 |
| prefer_only.test | RUN | 0.222058 | 1.464264 | 1.112210 | 0.001237 | 0.001339 | 0.001267 |
| relationship.test | RUN | 0.582106 | 3.516955 | 4.566058 | 0.001608 | 0.002072 | 0.002115 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.021×† | 0.990×, 1.053× | 1.018× |
| clang | 1.001× | 1.000×, 1.002× | 1.014× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001264s | 0.001262s | 0.001258s | byte equality observed |
| any_completion_executor_select.test | 4 | 0.001215s | 0.001219s | 0.001194s | byte equality observed |
| any_completion_handler.test | 10 | 0.001013s | 0.001040s | 0.000938s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001020s | 0.001014s | 0.000926s | byte equality observed |
| any_io_executor.test | 6 | 0.001202s | 0.001205s | 0.001189s | byte equality observed |
| any_io_executor_select.test | 10 | 0.001226s | 0.001213s | 0.001139s | byte equality observed |
| append.test | 10 | 0.000964s | 0.000970s | 0.000962s | byte equality observed |
| append_select.test | 10 | 0.000948s | 0.000963s | 0.000933s | byte equality observed |
| as_tuple.test | 10 | 0.001031s | 0.001031s | 0.000996s | byte equality observed |
| as_tuple_select.test | 10 | 0.000980s | 0.000971s | 0.000886s | byte equality observed |
| bind_allocator.test | 1 | 0.001463s | 0.001471s | 0.001437s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001172s | 0.001189s | 0.001089s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000879s | 0.000898s | 0.000892s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000789s | 0.000807s | 0.000774s | byte equality observed |
| bind_executor.test | 1 | 0.001440s | 0.001429s | 0.001513s | byte equality observed |
| bind_executor_select.test | 1 | 0.001618s | 0.001675s | 0.001782s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000904s | 0.000913s | 0.000880s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000842s | 0.000892s | 0.000841s | byte equality observed |
| buffer.test | 10 | 0.000808s | 0.000860s | 0.000821s | byte equality observed |
| buffer_select.test | 10 | 0.000813s | 0.000822s | 0.000816s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001033s | 0.001021s | 0.001002s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001019s | 0.001023s | 0.001016s | byte equality observed |
| buffered_stream.test | 10 | 0.001031s | 0.001035s | 0.001001s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001002s | 0.000981s | 0.000987s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001000s | 0.000972s | 0.000999s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.000988s | 0.000974s | 0.001020s | byte equality observed |
| buffers_iterator.test | 10 | 0.000799s | 0.000796s | 0.000811s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000782s | 0.000735s | 0.000760s | byte equality observed |
| cancel_after.test | 1 | 0.003215s | 0.003184s | 0.003388s | byte equality observed |
| cancel_after_select.test | 1 | 0.002769s | 0.002632s | 0.002883s | byte equality observed |
| cancel_at.test | 1 | 0.003255s | 0.003378s | 0.003581s | byte equality observed |
| cancel_at_select.test | 1 | 0.003230s | 0.003130s | 0.003330s | byte equality observed |
| co_composed.test | 10 | 0.000842s | 0.000804s | 0.000818s | byte equality observed |
| co_composed_select.test | 10 | 0.000776s | 0.000758s | 0.000768s | byte equality observed |
| compose.test | 1 | 0.001488s | 0.001482s | 0.001516s | byte equality observed |
| compose_select.test | 1 | 0.001184s | 0.001161s | 0.001281s | byte equality observed |
| composed.test | 1 | 0.001761s | 0.001778s | 0.001837s | byte equality observed |
| composed_select.test | 1 | 0.001297s | 0.001354s | 0.001401s | byte equality observed |
| config.test | 10 | 0.000883s | 0.000888s | 0.000889s | byte equality observed |
| config_select.test | 10 | 0.000868s | 0.000882s | 0.000825s | byte equality observed |
| connect_pipe.test | 10 | 0.000867s | 0.000885s | 0.000874s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000858s | 0.000878s | 0.000868s | byte equality observed |
| consign.test | 10 | 0.000857s | 0.000877s | 0.000869s | byte equality observed |
| consign_select.test | 10 | 0.000835s | 0.000813s | 0.000797s | byte equality observed |
| deadline_timer.test | 1 | 0.002233s | 0.002249s | 0.002339s | byte equality observed |
| deadline_timer_select.test | 1 | 0.001935s | 0.001935s | 0.001986s | byte equality observed |
| deferred.test | 10 | 0.000814s | 0.000830s | 0.000799s | byte equality observed |
| deferred_select.test | 10 | 0.000741s | 0.000751s | 0.000741s | byte equality observed |
| disposition.test | 10 | 0.000775s | 0.000781s | 0.000785s | byte equality observed |
| disposition_select.test | 10 | 0.000769s | 0.000784s | 0.000784s | byte equality observed |
| error.test | 10 | 0.000747s | 0.000764s | 0.000776s | byte equality observed |
| error_select.test | 10 | 0.000762s | 0.000770s | 0.000769s | byte equality observed |
| inline_executor.test | 10 | 0.000759s | 0.000771s | 0.000753s | byte equality observed |
| inline_executor_select.test | 10 | 0.000767s | 0.000776s | 0.000772s | byte equality observed |
| inline_or_executor.test | 10 | 0.000771s | 0.000783s | 0.000762s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000771s | 0.000783s | 0.000773s | byte equality observed |
| io_context.test | 1 | 0.001750s | 0.001738s | 0.001852s | byte equality observed |
| io_context_select.test | 1 | 0.002022s | 0.002006s | 0.002208s | byte equality observed |
| io_context_strand.test | 1 | 0.002056s | 0.002030s | 0.002176s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001736s | 0.001688s | 0.001858s | byte equality observed |
| ip_host_name.test | 10 | 0.000829s | 0.000838s | 0.000851s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000753s | 0.000765s | 0.000764s | byte equality observed |
| ip_icmp.test | 10 | 0.000763s | 0.000788s | 0.000761s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000770s | 0.000781s | 0.000759s | byte equality observed |
| ip_multicast.test | 10 | 0.000841s | 0.000842s | 0.000845s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000825s | 0.000836s | 0.000823s | byte equality observed |
| ip_tcp.test | 10 | 0.001042s | 0.001054s | 0.001042s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001008s | 0.001006s | 0.001000s | byte equality observed |
| ip_udp.test | 10 | 0.000853s | 0.000856s | 0.000851s | byte equality observed |
| ip_udp_select.test | 10 | 0.000844s | 0.000847s | 0.000840s | byte equality observed |
| ip_unicast.test | 10 | 0.000816s | 0.000813s | 0.000805s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000801s | 0.000803s | 0.000791s | byte equality observed |
| ip_v6_only.test | 10 | 0.000812s | 0.000819s | 0.000801s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000804s | 0.000802s | 0.000806s | byte equality observed |
| is_read_buffered.test | 10 | 0.000750s | 0.000744s | 0.000742s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000745s | 0.000744s | 0.000743s | byte equality observed |
| is_write_buffered.test | 10 | 0.000756s | 0.000750s | 0.000717s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000755s | 0.000741s | 0.000731s | byte equality observed |
| prepend.test | 10 | 0.000811s | 0.000813s | 0.000799s | byte equality observed |
| prepend_select.test | 10 | 0.000785s | 0.000812s | 0.000778s | byte equality observed |
| read.test | 10 | 0.001091s | 0.001126s | 0.001059s | byte equality observed |
| read_at.test | 10 | 0.001306s | 0.001456s | 0.001311s | byte equality observed |
| read_at_select.test | 10 | 0.001307s | 0.001440s | 0.001302s | byte equality observed |
| read_select.test | 10 | 0.001096s | 0.001157s | 0.001066s | byte equality observed |
| read_until.test | 10 | 0.000906s | 0.000940s | 0.000873s | byte equality observed |
| read_until_select.test | 10 | 0.000947s | 0.000971s | 0.000897s | byte equality observed |
| recycling_allocator.test | 10 | 0.000791s | 0.000789s | 0.000832s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000812s | 0.000822s | 0.000840s | byte equality observed |
| signal_set.test | 10 | 0.000818s | 0.000835s | 0.000846s | byte equality observed |
| signal_set_select.test | 10 | 0.000833s | 0.000842s | 0.000842s | byte equality observed |
| socket_base.test | 10 | 0.000899s | 0.000881s | 0.000890s | byte equality observed |
| socket_base_select.test | 10 | 0.000909s | 0.000891s | 0.000883s | byte equality observed |
| spawn.test | 10 | 0.000982s | 0.000979s | 0.000951s | byte equality observed |
| spawn_select.test | 10 | 0.000972s | 0.000966s | 0.000971s | byte equality observed |
| static_thread_pool.test | 10 | 0.000807s | 0.000798s | 0.000805s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000784s | 0.000759s | 0.000782s | byte equality observed |
| strand.test | 1 | 0.001728s | 0.001792s | 0.001804s | byte equality observed |
| strand_select.test | 1 | 0.001416s | 0.001399s | 0.001462s | byte equality observed |
| streambuf.test | 10 | 0.000861s | 0.000868s | 0.000880s | byte equality observed |
| streambuf_select.test | 10 | 0.000830s | 0.000836s | 0.000838s | byte equality observed |
| thread_pool.test | 10 | 0.001577s | 0.001522s | 0.001553s | byte equality observed |
| thread_pool_select.test | 10 | 0.001567s | 0.001542s | 0.001557s | byte equality observed |
| write.test | 10 | 0.001192s | 0.001177s | 0.001167s | byte equality observed |
| write_at.test | 10 | 0.001313s | 0.001308s | 0.001267s | byte equality observed |
| write_at_select.test | 10 | 0.001298s | 0.001301s | 0.001269s | byte equality observed |
| write_select.test | 10 | 0.001181s | 0.001156s | 0.001141s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
