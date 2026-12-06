# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.539338 | 3.150949 | 2.532027 | 0.002736 | 0.002686 | 0.002064 |
| any_completion_executor_select.test | RUN | 0.545179 | 3.234646 | 2.663633 | 0.002072 | 0.002197 | 0.001693 |
| any_completion_handler.test | RUN | 0.586797 | 2.942355 | 2.345600 | 0.001766 | 0.001805 | 0.001895 |
| any_completion_handler_select.test | RUN | 0.610128 | 3.021587 | 2.452017 | 0.001852 | 0.002148 | 0.001800 |
| any_io_executor.test | RUN | 0.561809 | 3.516482 | 2.758941 | 0.001978 | 0.002254 | 0.002185 |
| any_io_executor_select.test | RUN | 0.560938 | 3.418174 | 2.827892 | 0.002134 | 0.002481 | 0.001861 |
| append.test | RUN | 0.511770 | 2.782447 | 2.084062 | 0.001647 | 0.001966 | 0.001580 |
| append_select.test | RUN | 0.491730 | 2.852858 | 2.094444 | 0.001874 | 0.001950 | 0.001369 |
| as_tuple.test | RUN | 0.624083 | 3.266215 | 2.950383 | 0.001901 | 0.002125 | 0.001638 |
| as_tuple_select.test | RUN | 0.619699 | 3.217442 | 2.958293 | 0.001505 | 0.001666 | 0.001590 |
| associated_allocator.test | LINK | 0.139587 | 0.300227 | 0.304829 | — | — | — |
| associated_allocator_select.test | LINK | 0.140907 | 0.273899 | 0.305837 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.148676 | 0.302436 | 0.325980 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.145514 | 0.318105 | 0.335903 | — | — | — |
| associated_executor.test | LINK | 0.208980 | 0.535779 | 0.547021 | — | — | — |
| associated_executor_select.test | LINK | 0.206224 | 0.539220 | 0.558020 | — | — | — |
| associated_immediate_executor.test | LINK | 0.194899 | 0.475878 | 0.495004 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.203009 | 0.491318 | 0.475612 | — | — | — |
| associator.test | LINK | 0.110687 | 0.232463 | 0.262905 | — | — | — |
| associator_select.test | LINK | 0.109894 | 0.241596 | 0.263997 | — | — | — |
| awaitable.test | LINK | 0.114360 | 0.225419 | 0.268012 | — | — | — |
| awaitable_select.test | LINK | 0.115533 | 0.229089 | 0.251077 | — | — | — |
| basic_datagram_socket.test | LINK | 0.335979 | 0.721921 | 0.974223 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.340097 | 0.746046 | 0.990181 | — | — | — |
| basic_deadline_timer.test | LINK | 0.401383 | 0.826786 | 1.088880 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.411125 | 0.883380 | 1.142378 | — | — | — |
| basic_file.test | LINK | 0.108174 | 0.271289 | 0.261700 | — | — | — |
| basic_file_select.test | LINK | 0.108479 | 0.254591 | 0.250432 | — | — | — |
| basic_random_access_file.test | LINK | 0.108808 | 0.229758 | 0.257079 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.113051 | 0.234759 | 0.253077 | — | — | — |
| basic_raw_socket.test | LINK | 0.336941 | 0.768510 | 0.956696 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.348930 | 0.802970 | 0.991105 | — | — | — |
| basic_readable_pipe.test | LINK | 0.339158 | 0.742524 | 0.847226 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.336790 | 0.802490 | 1.047827 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.320578 | 0.737664 | 0.983013 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.329823 | 0.778209 | 0.989158 | — | — | — |
| basic_signal_set.test | LINK | 0.300073 | 0.692563 | 0.767773 | — | — | — |
| basic_signal_set_select.test | LINK | 0.325799 | 0.775527 | 0.939850 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.335924 | 0.798444 | 0.958032 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.345080 | 0.825344 | 0.960235 | — | — | — |
| basic_stream_file.test | LINK | 0.115026 | 0.248909 | 0.238326 | — | — | — |
| basic_stream_file_select.test | LINK | 0.118520 | 0.244459 | 0.235042 | — | — | — |
| basic_stream_socket.test | LINK | 0.335377 | 0.731462 | 0.930711 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.343229 | 0.752810 | 0.950867 | — | — | — |
| basic_streambuf.test | LINK | 0.171338 | 0.337208 | 0.354878 | — | — | — |
| basic_streambuf_select.test | LINK | 0.168586 | 0.347061 | 0.362045 | — | — | — |
| basic_waitable_timer.test | LINK | 0.316513 | 0.713758 | 0.863192 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.326387 | 0.733970 | 0.897134 | — | — | — |
| basic_writable_pipe.test | LINK | 0.326387 | 0.731725 | 0.811212 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.353226 | 0.792618 | 0.957117 | — | — | — |
| bind_allocator.test | RUN | 0.532623 | 2.889256 | 2.227759 | 0.002294 | 0.002339 | 0.001945 |
| bind_allocator_select.test | RUN | 0.531928 | 2.932328 | 2.212361 | 0.001882 | 0.002078 | 0.001708 |
| bind_cancellation_slot.test | RUN | 0.533982 | 2.960150 | 2.271117 | 0.001579 | 0.001792 | 0.001326 |
| bind_cancellation_slot_select.test | RUN | 0.539212 | 2.973020 | 2.185958 | 0.001519 | 0.001650 | 0.001217 |
| bind_executor.test | RUN | 0.386506 | 2.102077 | 1.425176 | 0.002345 | 0.002402 | 0.002000 |
| bind_executor_select.test | RUN | 0.397892 | 2.173013 | 1.432798 | 0.002122 | 0.002235 | 0.001752 |
| bind_immediate_executor.test | RUN | 0.292789 | 1.716656 | 0.863930 | 0.001364 | 0.001598 | 0.001221 |
| bind_immediate_executor_select.test | RUN | 0.298483 | 1.690587 | 0.996447 | 0.001330 | 0.001615 | 0.001248 |
| buffer.test | RUN | 0.172937 | 0.727883 | 0.520041 | 0.001388 | 0.001512 | 0.001204 |
| buffer_select.test | RUN | 0.177883 | 0.715647 | 0.517902 | 0.001302 | 0.001555 | 0.001205 |
| buffer_registration.test | LINK | 0.140747 | 0.369590 | 0.302974 | — | — | — |
| buffer_registration_select.test | LINK | 0.140245 | 0.364576 | 0.309049 | — | — | — |
| buffered_read_stream.test | RUN | 0.627370 | 4.430309 | 2.916850 | 0.001714 | 0.002650 | 0.002190 |
| buffered_read_stream_select.test | RUN | 0.622530 | 4.635430 | 2.978428 | 0.001641 | 0.002558 | 0.002025 |
| buffered_stream.test | RUN | 0.807641 | 7.372350 | 5.714369 | 0.002306 | 0.002456 | 0.002229 |
| buffered_stream_select.test | RUN | 0.844264 | 7.359636 | 5.509332 | 0.002144 | 0.002545 | 0.001972 |
| buffered_write_stream.test | RUN | 1.015935 | 6.311707 | 4.920427 | 0.002344 | 0.002419 | 0.002142 |
| buffered_write_stream_select.test | RUN | 1.024663 | 6.392376 | 4.695376 | 0.002427 | 0.002772 | 0.002072 |
| buffers_iterator.test | RUN | 0.299511 | 0.560230 | 0.763085 | 0.001647 | 0.002002 | 0.001626 |
| buffers_iterator_select.test | RUN | 0.316359 | 0.560367 | 0.771848 | 0.001583 | 0.001878 | 0.001573 |
| cancel_after.test | RUN | 0.809372 | 4.916705 | 3.473928 | 0.003739 | 0.004452 | 0.002743 |
| cancel_after_select.test | RUN | 0.853382 | 4.815530 | 3.490454 | 0.003388 | 0.004689 | 0.002728 |
| cancel_at.test | RUN | 0.771880 | 4.445450 | 3.477976 | 0.003408 | 0.004233 | 0.002390 |
| cancel_at_select.test | RUN | 0.713218 | 4.352174 | 3.456117 | 0.003211 | 0.003841 | 0.002169 |
| cancellation_signal.test | LINK | 0.100674 | 0.211889 | 0.221791 | — | — | — |
| cancellation_signal_select.test | LINK | 0.107804 | 0.218791 | 0.326564 | — | — | — |
| cancellation_state.test | LINK | 0.103533 | 0.215373 | 0.326687 | — | — | — |
| cancellation_state_select.test | LINK | 0.152328 | 0.220431 | 0.316202 | — | — | — |
| cancellation_type.test | LINK | 0.111740 | 0.170014 | 0.260998 | — | — | — |
| cancellation_type_select.test | LINK | 0.122867 | 0.167272 | 0.256920 | — | — | — |
| co_composed.test | RUN | 0.120466 | 0.166439 | 0.256010 | 0.001483 | 0.001816 | 0.001346 |
| co_composed_select.test | RUN | 0.118035 | 0.238646 | 0.255612 | 0.001359 | 0.001702 | 0.001406 |
| co_spawn.test | LINK | 0.113548 | 0.211777 | 0.262931 | — | — | — |
| co_spawn_select.test | LINK | 0.114106 | 0.245248 | 0.259272 | — | — | — |
| completion_condition.test | LINK | 0.142255 | 0.386829 | 0.326036 | — | — | — |
| completion_condition_select.test | LINK | 0.141473 | 0.381123 | 0.334722 | — | — | — |
| compose.test | RUN | 0.661035 | 3.576258 | 2.870211 | 0.002217 | 0.001914 | 0.002325 |
| compose_select.test | RUN | 0.661290 | 3.537617 | 2.848226 | 0.002026 | 0.002599 | 0.001654 |
| composed.test | RUN | 0.669576 | 3.586009 | 2.827926 | 0.001866 | 0.002328 | 0.001672 |
| composed_select.test | RUN | 0.638266 | 3.484237 | 2.791211 | 0.001774 | 0.002206 | 0.001705 |
| config.test | RUN | 0.347925 | 2.400377 | 1.154591 | 0.001934 | 0.002258 | 0.001707 |
| config_select.test | RUN | 0.348648 | 2.556088 | 1.430082 | 0.001635 | 0.001747 | 0.001744 |
| connect.test | LINK | 1.008856 | 7.880138 | 6.021363 | — | — | — |
| connect_select.test | LINK | 1.002781 | 7.873888 | 5.961164 | — | — | — |
| connect_pipe.test | RUN | 0.581986 | 2.942979 | 2.230954 | 0.001565 | 0.002075 | 0.001774 |
| connect_pipe_select.test | RUN | 0.593746 | 3.033628 | 2.352135 | 0.001541 | 0.002152 | 0.001901 |
| consign.test | RUN | 0.486242 | 2.830093 | 2.141789 | 0.001903 | 0.001668 | 0.001971 |
| consign_select.test | RUN | 0.485174 | 2.913185 | 2.099601 | 0.001700 | 0.001940 | 0.001603 |
| coroutine.test | LINK | 0.113747 | 0.292473 | 0.281596 | — | — | — |
| coroutine_select.test | LINK | 0.115468 | 0.298421 | 0.296123 | — | — | — |
| deadline_timer.test | RUN | 0.742554 | 3.733157 | 2.918494 | 0.003124 | 0.003127 | 0.002906 |
| deadline_timer_select.test | RUN | 0.763144 | 3.683187 | 2.902477 | 0.002730 | 0.003249 | 0.002823 |
| deferred.test | RUN | 0.129736 | 0.259084 | 0.286113 | 0.001652 | 0.001896 | 0.001606 |
| deferred_select.test | RUN | 0.130173 | 0.259298 | 0.277123 | 0.001391 | 0.001976 | 0.001515 |
| detached.test | LINK | 0.137186 | 0.281034 | 0.301709 | — | — | — |
| detached_select.test | LINK | 0.138341 | 0.292680 | 0.323934 | — | — | — |
| disposition.test | RUN | 0.127758 | 0.695978 | 0.585591 | 0.001340 | 0.002210 | 0.001826 |
| disposition_select.test | RUN | 0.127174 | 0.709182 | 0.605741 | 0.001249 | 0.002007 | 0.001790 |
| error.test | RUN | 0.126876 | 0.671510 | 0.527997 | 0.001373 | 0.001939 | 0.001622 |
| error_select.test | RUN | 0.129829 | 0.658351 | 0.520019 | 0.001255 | 0.001972 | 0.001561 |
| file_base.test | LINK | 0.150083 | 0.574511 | 0.476459 | — | — | — |
| file_base_select.test | LINK | 0.150974 | 0.569919 | 0.366752 | — | — | — |
| fwd_first.test | LINK | 0.344233 | 0.914797 | 0.994234 | — | — | — |
| fwd_last.test | LINK | 0.344388 | 0.871218 | 0.978260 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.142149 | 0.359069 | 0.357544 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.141130 | 0.361481 | 0.351432 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.510634 | 3.130111 | 2.086801 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.505132 | 3.289271 | 2.067419 | — | — | — |
| generic_raw_protocol.test | LINK | 0.518876 | 3.036812 | 2.096917 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.507744 | 3.113191 | 2.021779 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.475711 | 2.536919 | 1.684668 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.457713 | 2.508193 | 1.689412 | — | — | — |
| generic_stream_protocol.test | LINK | 0.481703 | 2.696348 | 1.818587 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.472037 | 2.768797 | 1.857080 | — | — | — |
| high_resolution_timer.test | LINK | 0.214508 | 0.475617 | 0.553384 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.225526 | 0.498114 | 0.572645 | — | — | — |
| immediate.test | LINK | 0.156153 | 0.370170 | 0.344613 | — | — | — |
| immediate_select.test | LINK | 0.158253 | 0.345900 | 0.343776 | — | — | — |
| inline_executor.test | RUN | 0.183623 | 0.560905 | 0.511030 | 0.001422 | 0.001557 | 0.001213 |
| inline_executor_select.test | RUN | 0.186780 | 0.567568 | 0.513746 | 0.001253 | 0.001542 | 0.001205 |
| inline_or_executor.test | RUN | 0.289344 | 1.751462 | 1.015529 | 0.001298 | 0.001634 | 0.001202 |
| inline_or_executor_select.test | RUN | 0.291976 | 1.828224 | 1.092936 | 0.001341 | 0.001560 | 0.001182 |
| io_context.test | RUN | 0.422502 | 2.664130 | 1.711747 | 0.002189 | 0.002434 | 0.001961 |
| io_context_select.test | RUN | 0.424598 | 2.634629 | 1.700090 | 0.001867 | 0.002594 | 0.001928 |
| io_context_strand.test | RUN | 0.408138 | 2.322988 | 1.541206 | 0.002346 | 0.002534 | 0.001971 |
| io_context_strand_select.test | RUN | 0.410909 | 2.246163 | 1.558976 | 0.002042 | 0.002436 | 0.001774 |
| ip_address.test | LINK | 0.156230 | 0.525966 | 0.443638 | — | — | — |
| ip_address_select.test | LINK | 0.153840 | 0.528133 | 0.472848 | — | — | — |
| ip_address_v4.test | LINK | 0.156832 | 0.558583 | 0.551587 | — | — | — |
| ip_address_v4_select.test | LINK | 0.156383 | 0.559761 | 0.508020 | — | — | — |
| ip_address_v6.test | LINK | 0.174745 | 0.754658 | 0.578394 | — | — | — |
| ip_address_v6_select.test | LINK | 0.177434 | 0.730545 | 0.574304 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.136803 | 0.385918 | 0.560453 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.133493 | 0.365714 | 0.588267 | — | — | — |
| ip_basic_resolver.test | LINK | 0.240572 | 0.561751 | 0.908754 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.250654 | 0.550625 | 0.897982 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.081004 | 0.177009 | 0.262872 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.080979 | 0.182791 | 0.264615 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.145623 | 0.429603 | 0.584687 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.145437 | 0.512409 | 0.575136 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.138092 | 0.514545 | 0.562442 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.138842 | 0.546981 | 0.567691 | — | — | — |
| ip_host_name.test | RUN | 0.135979 | 0.700579 | 0.658745 | 0.001366 | 0.002146 | 0.001712 |
| ip_host_name_select.test | RUN | 0.135246 | 0.660393 | 0.658240 | 0.001364 | 0.002152 | 0.001478 |
| ip_icmp.test | RUN | 0.701121 | 6.582330 | 4.416093 | 0.001317 | 0.002289 | 0.001576 |
| ip_icmp_select.test | RUN | 0.688302 | 6.883577 | 4.315588 | 0.001400 | 0.002088 | 0.001526 |
| ip_multicast.test | RUN | 0.375998 | 3.386089 | 2.426995 | 0.001394 | 0.002198 | 0.001809 |
| ip_multicast_select.test | RUN | 0.386165 | 3.361962 | 2.432868 | 0.001358 | 0.002056 | 0.001682 |
| ip_resolver_query_base.test | LINK | 0.089797 | 0.303226 | 0.306968 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.090006 | 0.290971 | 0.310378 | — | — | — |
| ip_tcp.test | RUN | 0.952479 | 9.594791 | 6.615462 | 0.002042 | 0.002596 | 0.002459 |
| ip_tcp_select.test | RUN | 0.988819 | 9.796465 | 6.461794 | 0.001803 | 0.002782 | 0.002389 |
| ip_udp.test | RUN | 0.666740 | 6.889079 | 4.499928 | 0.001546 | 0.002336 | 0.001481 |
| ip_udp_select.test | RUN | 0.657165 | 6.972115 | 4.364501 | 0.001531 | 0.002086 | 0.001928 |
| ip_unicast.test | RUN | 0.342530 | 2.757414 | 2.110627 | 0.001404 | 0.002078 | 0.001777 |
| ip_unicast_select.test | RUN | 0.344015 | 2.740565 | 2.066045 | 0.001287 | 0.002026 | 0.001452 |
| ip_v6_only.test | RUN | 0.354801 | 2.812128 | 2.159440 | 0.001533 | 0.001880 | 0.001710 |
| ip_v6_only_select.test | RUN | 0.351561 | 2.877792 | 2.141078 | 0.001188 | 0.001754 | 0.001652 |
| is_read_buffered.test | RUN | 0.266019 | 0.877437 | 1.121725 | 0.001440 | 0.001576 | 0.001483 |
| is_read_buffered_select.test | RUN | 0.271667 | 0.809972 | 1.127727 | 0.001385 | 0.001772 | 0.001266 |
| is_write_buffered.test | RUN | 0.260181 | 0.764028 | 1.171635 | 0.001258 | 0.001824 | 0.001408 |
| is_write_buffered_select.test | RUN | 0.257660 | 0.820278 | 1.196786 | 0.001275 | 0.001766 | 0.001454 |
| local_basic_endpoint.test | LINK | 0.132431 | 0.442734 | 0.592792 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.131037 | 0.446031 | 0.580810 | — | — | — |
| local_connect_pair.test | LINK | 0.324483 | 2.604714 | 2.056641 | — | — | — |
| local_connect_pair_select.test | LINK | 0.328685 | 2.611503 | 1.983614 | — | — | — |
| local_datagram_protocol.test | LINK | 0.463110 | 3.562954 | 2.848245 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.469098 | 3.588673 | 2.769093 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.442563 | 3.456572 | 2.823776 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.444357 | 3.502729 | 2.808452 | — | — | — |
| local_stream_protocol.test | LINK | 0.422680 | 3.233256 | 2.682634 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.428919 | 3.260757 | 2.625188 | — | — | — |
| placeholders.test | LINK | 0.086759 | 0.244458 | 0.292466 | — | — | — |
| placeholders_select.test | LINK | 0.083910 | 0.241983 | 0.290018 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.226947 | 0.669677 | 0.841278 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.239834 | 0.708781 | 1.004677 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.226634 | 0.716525 | 0.817040 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.230044 | 0.748577 | 1.010378 | — | — | — |
| posix_descriptor_base.test | LINK | 0.095484 | 0.258782 | 0.275736 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.093229 | 0.275715 | 0.276449 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.419469 | 3.400123 | 2.693741 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.440081 | 3.398526 | 2.726687 | — | — | — |
| prepend.test | RUN | 0.484384 | 2.728629 | 2.104319 | 0.001930 | 0.002020 | 0.001647 |
| prepend_select.test | RUN | 0.489322 | 2.836933 | 2.117376 | 0.001466 | 0.001803 | 0.001726 |
| random_access_file.test | LINK | 0.294508 | 0.611367 | 0.685237 | — | — | — |
| random_access_file_select.test | LINK | 0.304914 | 0.641266 | 0.844280 | — | — | — |
| read.test | RUN | 1.457996 | 16.547633 | 11.927248 | 0.002074 | 0.002214 | 0.002174 |
| read_select.test | RUN | 1.459379 | 16.317584 | 11.980603 | 0.001871 | 0.002121 | 0.002320 |
| read_at.test | RUN | 1.433682 | 23.619508 | 16.476624 | 0.002564 | 0.002907 | 0.002568 |
| read_at_select.test | RUN | 1.453562 | 23.450390 | 16.489312 | 0.002327 | 0.002745 | 0.002568 |
| read_until.test | RUN | 0.754458 | 6.277604 | 4.419349 | 0.001706 | 0.001794 | 0.001972 |
| read_until_select.test | RUN | 0.770191 | 6.315025 | 4.586568 | 0.002132 | 0.001634 | 0.001950 |
| readable_pipe.test | LINK | 0.506624 | 2.662418 | 2.117485 | — | — | — |
| readable_pipe_select.test | LINK | 0.517107 | 2.767665 | 2.249392 | — | — | — |
| recycling_allocator.test | RUN | 0.165400 | 0.404110 | 0.416523 | 0.001674 | 0.001621 | 0.001686 |
| recycling_allocator_select.test | RUN | 0.156779 | 0.403794 | 0.425105 | 0.001477 | 0.001527 | 0.001690 |
| redirect_disposition.test | LINK | 0.621291 | 3.659810 | 3.250460 | — | — | — |
| redirect_disposition_select.test | LINK | 0.635763 | 3.618370 | 3.188602 | — | — | — |
| redirect_error.test | LINK | 0.576359 | 3.135421 | 2.790769 | — | — | — |
| redirect_error_select.test | LINK | 0.584572 | 3.079907 | 2.760747 | — | — | — |
| registered_buffer.test | LINK | 0.148265 | 0.324296 | 0.380847 | — | — | — |
| registered_buffer_select.test | LINK | 0.148515 | 0.322665 | 0.369914 | — | — | — |
| signal_set.test | RUN | 0.495349 | 2.594600 | 1.942394 | 0.001783 | 0.001857 | 0.001704 |
| signal_set_select.test | RUN | 0.517267 | 2.678521 | 2.108958 | 0.001882 | 0.001825 | 0.001764 |
| signal_set_base.test | LINK | 0.135043 | 0.246422 | 0.286432 | — | — | — |
| signal_set_base_select.test | LINK | 0.136294 | 0.251851 | 0.271667 | — | — | — |
| socket_base.test | RUN | 0.607904 | 3.990192 | 2.941419 | 0.001819 | 0.001852 | 0.001876 |
| socket_base_select.test | RUN | 0.644851 | 3.879816 | 2.919282 | 0.001912 | 0.001787 | 0.001721 |
| spawn.test | RUN | 1.106069 | 6.504380 | 5.187616 | 0.001920 | 0.002202 | 0.001774 |
| spawn_select.test | RUN | 1.114698 | 6.562698 | 5.091252 | 0.001810 | 0.001852 | 0.002022 |
| static_thread_pool.test | RUN | 0.290907 | 0.585038 | 0.660681 | 0.001665 | 0.001731 | 0.001584 |
| static_thread_pool_select.test | RUN | 0.313643 | 0.633195 | 0.830979 | 0.001724 | 0.001548 | 0.001645 |
| steady_timer.test | LINK | 0.311291 | 0.667259 | 0.919005 | — | — | — |
| steady_timer_select.test | LINK | 0.319524 | 0.702492 | 0.986984 | — | — | — |
| strand.test | RUN | 0.659342 | 3.608972 | 3.001474 | 0.002716 | 0.002582 | 0.002217 |
| strand_select.test | RUN | 0.664333 | 3.610601 | 2.882517 | 0.002696 | 0.002199 | 0.002075 |
| stream_file.test | LINK | 0.306908 | 0.638356 | 0.674018 | — | — | — |
| stream_file_select.test | LINK | 0.321882 | 0.651648 | 0.871740 | — | — | — |
| streambuf.test | RUN | 0.204266 | 0.351562 | 0.453741 | 0.001373 | 0.001261 | 0.001507 |
| streambuf_select.test | RUN | 0.148661 | 0.333316 | 0.406827 | 0.001430 | 0.001433 | 0.001180 |
| system_timer.test | LINK | 0.474828 | 2.325993 | 1.740205 | — | — | — |
| system_timer_select.test | LINK | 0.482651 | 2.334219 | 1.704422 | — | — | — |
| system_context.test | LINK | 0.212528 | 0.417439 | 0.398843 | — | — | — |
| system_context_select.test | LINK | 0.219109 | 0.421842 | 0.497714 | — | — | — |
| system_executor.test | LINK | 0.276717 | 1.300938 | 0.799455 | — | — | — |
| system_executor_select.test | LINK | 0.284180 | 1.315349 | 0.899100 | — | — | — |
| this_coro.test | LINK | 0.087352 | 0.157122 | 0.164712 | — | — | — |
| this_coro_select.test | LINK | 0.084808 | 0.151897 | 0.164696 | — | — | — |
| thread_pool.test | RUN | 0.317709 | 1.706710 | 1.029616 | 0.002425 | 0.002584 | 0.002248 |
| thread_pool_select.test | RUN | 0.335034 | 1.754851 | 1.116019 | 0.002576 | 0.002628 | 0.002241 |
| time_traits.test | LINK | 0.182992 | 0.346458 | 0.319954 | — | — | — |
| time_traits_select.test | LINK | 0.188500 | 0.349694 | 0.324133 | — | — | — |
| ts_buffer.test | LINK | 0.174341 | 0.418694 | 0.339556 | — | — | — |
| ts_buffer_select.test | LINK | 0.184606 | 0.501302 | 0.362558 | — | — | — |
| ts_executor.test | LINK | 0.264070 | 0.838886 | 0.566609 | — | — | — |
| ts_executor_select.test | LINK | 0.271638 | 0.897609 | 0.688470 | — | — | — |
| ts_internet.test | LINK | 0.279031 | 0.897467 | 0.681077 | — | — | — |
| ts_internet_select.test | LINK | 0.278652 | 0.925943 | 0.687008 | — | — | — |
| ts_io_context.test | LINK | 0.229722 | 0.667263 | 0.431067 | — | — | — |
| ts_io_context_select.test | LINK | 0.236980 | 0.730276 | 0.844021 | — | — | — |
| ts_net.test | LINK | 0.319052 | 1.059471 | 1.347798 | — | — | — |
| ts_net_select.test | LINK | 0.320623 | 1.115461 | 1.252537 | — | — | — |
| ts_netfwd.test | LINK | 0.306834 | 1.034379 | 1.355035 | — | — | — |
| ts_netfwd_select.test | LINK | 0.326642 | 1.057101 | 1.350814 | — | — | — |
| ts_socket.test | LINK | 0.276289 | 0.767605 | 0.985577 | — | — | — |
| ts_socket_select.test | LINK | 0.283264 | 0.802660 | 1.011480 | — | — | — |
| ts_timer.test | LINK | 0.238522 | 0.705999 | 0.863052 | — | — | — |
| ts_timer_select.test | LINK | 0.246630 | 0.731185 | 0.929150 | — | — | — |
| use_awaitable.test | LINK | 0.091703 | 0.229160 | 0.239923 | — | — | — |
| use_awaitable_select.test | LINK | 0.093168 | 0.249484 | 0.262630 | — | — | — |
| wait_traits.test | LINK | 0.085500 | 0.251387 | 0.264182 | — | — | — |
| wait_traits_select.test | LINK | 0.086170 | 0.243825 | 0.287056 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.085560 | 0.215754 | 0.249436 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.088650 | 0.210330 | 0.246793 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.086032 | 0.206568 | 0.251344 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.085847 | 0.214426 | 0.249245 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.086976 | 0.231570 | 0.233787 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.086680 | 0.230392 | 0.257011 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.087173 | 0.227037 | 0.247981 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.088826 | 0.235423 | 0.268997 | — | — | — |
| windows_object_handle.test | LINK | 0.227762 | 0.657876 | 0.662761 | — | — | — |
| windows_object_handle_select.test | LINK | 0.231979 | 0.693612 | 0.830570 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.233896 | 0.689590 | 0.748361 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.248577 | 0.757533 | 0.932544 | — | — | — |
| windows_random_access_handle.test | LINK | 0.240808 | 0.681859 | 0.693859 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.323860 | 0.734918 | 0.874330 | — | — | — |
| windows_stream_handle.test | LINK | 0.317572 | 0.685892 | 0.713053 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.335148 | 0.756094 | 0.870313 | — | — | — |
| writable_pipe.test | LINK | 0.554958 | 2.710004 | 2.150024 | — | — | — |
| writable_pipe_select.test | LINK | 0.570618 | 2.795680 | 2.252877 | — | — | — |
| write.test | RUN | 1.539746 | 14.878928 | 11.894068 | 0.002572 | 0.002450 | 0.002325 |
| write_select.test | RUN | 1.538803 | 14.918491 | 11.966921 | 0.002626 | 0.002430 | 0.002372 |
| write_at.test | RUN | 1.603813 | 22.402112 | 15.188481 | 0.002685 | 0.002768 | 0.002032 |
| write_at_select.test | RUN | 1.599665 | 22.262325 | 15.321427 | 0.002751 | 0.002620 | 0.002354 |
| any_executor.test | RUN | 0.683289 | 7.325011 | 4.710232 | 0.002635 | 0.002380 | 0.002216 |
| blocking.test | RUN | 1.428957 | 8.098274 | 9.590465 | 0.006545 | 0.006659 | 0.006304 |
| blocking_adaptation.test | RUN | 0.729881 | 3.471459 | 4.260564 | 0.003690 | 0.003944 | 0.003591 |
| context_as.test | RUN | 0.459529 | 2.457473 | 1.503804 | 0.001722 | 0.001649 | 0.001756 |
| executor.test | RUN | 0.126826 | 0.243191 | 0.267239 | 0.001902 | 0.001842 | 0.001662 |
| inline_exception_handling.test | RUN | 1.383658 | 7.327919 | 8.973837 | 0.004731 | 0.004821 | 0.004460 |
| invocable_archetype.test | RUN | 0.120340 | 0.246364 | 0.272266 | 0.001945 | 0.001821 | 0.001505 |
| mapping.test | RUN | 1.347326 | 7.418808 | 9.574588 | 0.004993 | 0.004771 | 0.004645 |
| outstanding_work.test | RUN | 0.649322 | 3.313674 | 4.171045 | 0.003721 | 0.003471 | 0.003652 |
| prefer_only.test | RUN | 0.233685 | 1.403930 | 0.934778 | 0.001867 | 0.001870 | 0.001721 |
| relationship.test | RUN | 0.627831 | 2.834543 | 4.162066 | 0.002703 | 0.002793 | 0.003524 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 0.964×, 0.993× | 1.049× |
| clang | 0.971× | 0.955×, 0.987× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001676s | 0.001537s | 0.001622s | byte equality observed |
| any_completion_executor_select.test | 9 | 0.001602s | 0.001472s | 0.001687s | byte equality observed |
| any_completion_handler.test | 8 | 0.001289s | 0.001227s | 0.001305s | byte equality observed |
| any_completion_handler_select.test | 6 | 0.001279s | 0.001196s | 0.001274s | byte equality observed |
| any_io_executor.test | 7 | 0.001566s | 0.001463s | 0.001614s | byte equality observed |
| any_io_executor_select.test | 5 | 0.001584s | 0.001472s | 0.001645s | byte equality observed |
| append.test | 9 | 0.001256s | 0.001174s | 0.001280s | byte equality observed |
| append_select.test | 10 | 0.001194s | 0.001140s | 0.001221s | byte equality observed |
| as_tuple.test | 8 | 0.001307s | 0.001241s | 0.001334s | byte equality observed |
| as_tuple_select.test | 10 | 0.001216s | 0.001169s | 0.001212s | byte equality observed |
| bind_allocator.test | 1 | 0.001695s | 0.001587s | 0.001748s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001481s | 0.001294s | 0.001462s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.001237s | 0.001086s | 0.001402s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.001084s | 0.000982s | 0.001133s | byte equality observed |
| bind_executor.test | 1 | 0.001685s | 0.001580s | 0.001795s | byte equality observed |
| bind_executor_select.test | 1 | 0.002059s | 0.001889s | 0.002176s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.001046s | 0.001010s | 0.001112s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.001023s | 0.001020s | 0.001060s | byte equality observed |
| buffer.test | 10 | 0.000989s | 0.000972s | 0.001013s | byte equality observed |
| buffer_select.test | 10 | 0.001004s | 0.000952s | 0.001007s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001294s | 0.001249s | 0.001297s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001240s | 0.001211s | 0.001291s | byte equality observed |
| buffered_stream.test | 10 | 0.001255s | 0.001234s | 0.001300s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001259s | 0.001203s | 0.001287s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001279s | 0.001240s | 0.001314s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001247s | 0.001225s | 0.001287s | byte equality observed |
| buffers_iterator.test | 10 | 0.000963s | 0.000958s | 0.001022s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000925s | 0.000893s | 0.000961s | byte equality observed |
| cancel_after.test | 1 | 0.003521s | 0.003103s | 0.003710s | byte equality observed |
| cancel_after_select.test | 1 | 0.002960s | 0.002523s | 0.003503s | byte equality observed |
| cancel_at.test | 1 | 0.003936s | 0.003217s | 0.004095s | byte equality observed |
| cancel_at_select.test | 1 | 0.003825s | 0.002983s | 0.004141s | byte equality observed |
| co_composed.test | 10 | 0.000975s | 0.000968s | 0.001070s | byte equality observed |
| co_composed_select.test | 10 | 0.000940s | 0.000916s | 0.000978s | byte equality observed |
| compose.test | 1 | 0.001672s | 0.001565s | 0.001754s | byte equality observed |
| compose_select.test | 1 | 0.001352s | 0.001285s | 0.001569s | byte equality observed |
| composed.test | 1 | 0.002151s | 0.001977s | 0.002187s | byte equality observed |
| composed_select.test | 1 | 0.001643s | 0.001459s | 0.001893s | byte equality observed |
| config.test | 4 | 0.001148s | 0.001075s | 0.001130s | byte equality observed |
| config_select.test | 5 | 0.001024s | 0.000983s | 0.001060s | byte equality observed |
| connect_pipe.test | 7 | 0.001087s | 0.001064s | 0.001095s | byte equality observed |
| connect_pipe_select.test | 6 | 0.001058s | 0.001049s | 0.001052s | byte equality observed |
| consign.test | 8 | 0.001050s | 0.001043s | 0.001061s | byte equality observed |
| consign_select.test | 8 | 0.001049s | 0.001032s | 0.001020s | byte equality observed |
| deadline_timer.test | 1 | 0.002520s | 0.002224s | 0.002504s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002274s | 0.001976s | 0.002286s | byte equality observed |
| deferred.test | 10 | 0.000991s | 0.000911s | 0.000997s | byte equality observed |
| deferred_select.test | 10 | 0.000927s | 0.000872s | 0.000950s | byte equality observed |
| disposition.test | 10 | 0.000984s | 0.000956s | 0.001015s | byte equality observed |
| disposition_select.test | 10 | 0.001002s | 0.000950s | 0.000988s | byte equality observed |
| error.test | 10 | 0.000956s | 0.000924s | 0.000972s | byte equality observed |
| error_select.test | 10 | 0.000979s | 0.000911s | 0.000967s | byte equality observed |
| inline_executor.test | 10 | 0.000992s | 0.000920s | 0.000977s | byte equality observed |
| inline_executor_select.test | 10 | 0.000995s | 0.000911s | 0.001000s | byte equality observed |
| inline_or_executor.test | 10 | 0.000991s | 0.000916s | 0.001014s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000977s | 0.000907s | 0.001000s | byte equality observed |
| io_context.test | 1 | 0.001923s | 0.001775s | 0.002047s | byte equality observed |
| io_context_select.test | 1 | 0.002253s | 0.002133s | 0.002368s | byte equality observed |
| io_context_strand.test | 1 | 0.002349s | 0.002214s | 0.002422s | byte equality observed |
| io_context_strand_select.test | 1 | 0.002107s | 0.001927s | 0.002138s | byte equality observed |
| ip_host_name.test | 10 | 0.000963s | 0.000955s | 0.000989s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000927s | 0.000897s | 0.000975s | byte equality observed |
| ip_icmp.test | 10 | 0.000971s | 0.000929s | 0.001018s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000982s | 0.000944s | 0.000992s | byte equality observed |
| ip_multicast.test | 10 | 0.001066s | 0.001029s | 0.001106s | byte equality observed |
| ip_multicast_select.test | 10 | 0.001013s | 0.001005s | 0.001058s | byte equality observed |
| ip_tcp.test | 10 | 0.001412s | 0.001395s | 0.001559s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001428s | 0.001330s | 0.001505s | byte equality observed |
| ip_udp.test | 10 | 0.001102s | 0.001032s | 0.001175s | byte equality observed |
| ip_udp_select.test | 10 | 0.001058s | 0.001021s | 0.001112s | byte equality observed |
| ip_unicast.test | 10 | 0.001025s | 0.001010s | 0.001067s | byte equality observed |
| ip_unicast_select.test | 10 | 0.001011s | 0.000971s | 0.001065s | byte equality observed |
| ip_v6_only.test | 10 | 0.001029s | 0.001011s | 0.001064s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.001050s | 0.001053s | 0.001062s | byte equality observed |
| is_read_buffered.test | 10 | 0.000976s | 0.000948s | 0.000987s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.001015s | 0.000966s | 0.000983s | byte equality observed |
| is_write_buffered.test | 10 | 0.001002s | 0.000995s | 0.000992s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000972s | 0.000949s | 0.000999s | byte equality observed |
| prepend.test | 10 | 0.001068s | 0.001026s | 0.001084s | byte equality observed |
| prepend_select.test | 10 | 0.001070s | 0.000997s | 0.001056s | byte equality observed |
| read.test | 10 | 0.001467s | 0.001369s | 0.001442s | byte equality observed |
| read_at.test | 10 | 0.001673s | 0.001662s | 0.001553s | byte equality observed |
| read_at_select.test | 10 | 0.001643s | 0.001592s | 0.001597s | byte equality observed |
| read_select.test | 10 | 0.001431s | 0.001365s | 0.001433s | byte equality observed |
| read_until.test | 10 | 0.001199s | 0.001138s | 0.001200s | byte equality observed |
| read_until_select.test | 10 | 0.001239s | 0.001126s | 0.001209s | byte equality observed |
| recycling_allocator.test | 10 | 0.001014s | 0.000967s | 0.000998s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.001017s | 0.000978s | 0.001015s | byte equality observed |
| signal_set.test | 10 | 0.001033s | 0.000984s | 0.001011s | byte equality observed |
| signal_set_select.test | 10 | 0.001046s | 0.000998s | 0.000990s | byte equality observed |
| socket_base.test | 10 | 0.001141s | 0.001092s | 0.001143s | byte equality observed |
| socket_base_select.test | 10 | 0.001111s | 0.001061s | 0.001111s | byte equality observed |
| spawn.test | 10 | 0.001226s | 0.001145s | 0.001237s | byte equality observed |
| spawn_select.test | 10 | 0.001197s | 0.001171s | 0.001238s | byte equality observed |
| static_thread_pool.test | 10 | 0.000991s | 0.000934s | 0.000989s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000977s | 0.000940s | 0.000968s | byte equality observed |
| strand.test | 1 | 0.001991s | 0.001838s | 0.001997s | byte equality observed |
| strand_select.test | 1 | 0.001612s | 0.001571s | 0.001726s | byte equality observed |
| streambuf.test | 10 | 0.001020s | 0.000963s | 0.001033s | byte equality observed |
| streambuf_select.test | 10 | 0.001009s | 0.000968s | 0.001021s | byte equality observed |
| thread_pool.test | 10 | 0.002072s | 0.001970s | 0.002086s | byte equality observed |
| thread_pool_select.test | 10 | 0.002083s | 0.001960s | 0.002056s | byte equality observed |
| write.test | 10 | 0.001501s | 0.001380s | 0.001483s | byte equality observed |
| write_at.test | 10 | 0.001559s | 0.001462s | 0.001565s | byte equality observed |
| write_at_select.test | 10 | 0.001527s | 0.001456s | 0.001592s | byte equality observed |
| write_select.test | 10 | 0.001448s | 0.001342s | 0.001537s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
