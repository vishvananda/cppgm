# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.509625 | 3.361563 | 2.887263 | 0.001696 | 0.001759 | 0.001778 |
| any_completion_executor_select.test | RUN | 0.518465 | 3.372471 | 3.013133 | 0.001579 | 0.001757 | 0.001646 |
| any_completion_handler.test | RUN | 0.575897 | 3.052508 | 2.587643 | 0.001260 | 0.001307 | 0.001241 |
| any_completion_handler_select.test | RUN | 0.582325 | 3.107123 | 2.790125 | 0.001226 | 0.001332 | 0.001177 |
| any_io_executor.test | RUN | 0.533747 | 3.579831 | 3.156271 | 0.001513 | 0.001721 | 0.001474 |
| any_io_executor_select.test | RUN | 0.546452 | 3.574145 | 3.256113 | 0.001544 | 0.001800 | 0.001705 |
| append.test | RUN | 0.493329 | 2.908224 | 2.353964 | 0.001093 | 0.001391 | 0.001124 |
| append_select.test | RUN | 0.510583 | 2.925884 | 2.317650 | 0.001190 | 0.001285 | 0.001155 |
| as_tuple.test | RUN | 0.641228 | 3.463392 | 3.235446 | 0.001251 | 0.001645 | 0.001171 |
| as_tuple_select.test | RUN | 0.654621 | 3.449160 | 3.231285 | 0.001232 | 0.001334 | 0.001206 |
| associated_allocator.test | LINK | 0.119578 | 0.281505 | 0.348562 | — | — | — |
| associated_allocator_select.test | LINK | 0.119911 | 0.282520 | 0.338624 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.134602 | 0.305203 | 0.370881 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.134206 | 0.305264 | 0.367401 | — | — | — |
| associated_executor.test | LINK | 0.188639 | 0.543517 | 0.613410 | — | — | — |
| associated_executor_select.test | LINK | 0.196731 | 0.533074 | 0.609657 | — | — | — |
| associated_immediate_executor.test | LINK | 0.182835 | 0.497098 | 0.555961 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.173419 | 0.498426 | 0.559388 | — | — | — |
| associator.test | LINK | 0.099326 | 0.235205 | 0.285854 | — | — | — |
| associator_select.test | LINK | 0.094850 | 0.235247 | 0.279058 | — | — | — |
| awaitable.test | LINK | 0.098688 | 0.231146 | 0.283776 | — | — | — |
| awaitable_select.test | LINK | 0.096397 | 0.234061 | 0.279111 | — | — | — |
| basic_datagram_socket.test | LINK | 0.311606 | 0.739932 | 1.081078 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.317212 | 0.757922 | 1.086511 | — | — | — |
| basic_deadline_timer.test | LINK | 0.373254 | 0.870552 | 1.233731 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.386118 | 0.895026 | 1.251227 | — | — | — |
| basic_file.test | LINK | 0.100968 | 0.234917 | 0.287848 | — | — | — |
| basic_file_select.test | LINK | 0.097305 | 0.234632 | 0.283014 | — | — | — |
| basic_random_access_file.test | LINK | 0.097972 | 0.235328 | 0.282945 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.098437 | 0.233145 | 0.289383 | — | — | — |
| basic_raw_socket.test | LINK | 0.313065 | 0.743478 | 1.080658 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.326236 | 0.766127 | 1.105772 | — | — | — |
| basic_readable_pipe.test | LINK | 0.304624 | 0.709980 | 0.927224 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.312703 | 0.760208 | 1.145831 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.315623 | 0.748326 | 1.068993 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.322883 | 0.757191 | 1.115329 | — | — | — |
| basic_signal_set.test | LINK | 0.289817 | 0.688219 | 0.836111 | — | — | — |
| basic_signal_set_select.test | LINK | 0.298895 | 0.734484 | 1.058796 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.313960 | 0.758696 | 1.077654 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.316744 | 0.774886 | 1.124099 | — | — | — |
| basic_stream_file.test | LINK | 0.094046 | 0.235709 | 0.288632 | — | — | — |
| basic_stream_file_select.test | LINK | 0.094747 | 0.236735 | 0.280128 | — | — | — |
| basic_stream_socket.test | LINK | 0.312125 | 0.746732 | 1.089405 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.320987 | 0.773983 | 1.103333 | — | — | — |
| basic_streambuf.test | LINK | 0.146940 | 0.344549 | 0.419830 | — | — | — |
| basic_streambuf_select.test | LINK | 0.148882 | 0.341772 | 0.420573 | — | — | — |
| basic_waitable_timer.test | LINK | 0.290315 | 0.710804 | 1.008134 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.294911 | 0.715804 | 1.026447 | — | — | — |
| basic_writable_pipe.test | LINK | 0.307105 | 0.721083 | 0.935828 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.319334 | 0.761421 | 1.133081 | — | — | — |
| bind_allocator.test | RUN | 0.543932 | 2.924360 | 2.548866 | 0.001613 | 0.001604 | 0.001117 |
| bind_allocator_select.test | RUN | 0.544736 | 2.960739 | 2.517217 | 0.001392 | 0.001380 | 0.001351 |
| bind_cancellation_slot.test | RUN | 0.551403 | 2.965180 | 2.613235 | 0.000885 | 0.000894 | 0.000850 |
| bind_cancellation_slot_select.test | RUN | 0.562188 | 2.944995 | 2.464132 | 0.000877 | 0.000912 | 0.000817 |
| bind_executor.test | RUN | 0.374459 | 2.020571 | 1.624412 | 0.001425 | 0.001548 | 0.001378 |
| bind_executor_select.test | RUN | 0.377418 | 2.016171 | 1.588583 | 0.001274 | 0.001254 | 0.001237 |
| bind_immediate_executor.test | RUN | 0.277673 | 1.653458 | 1.027182 | 0.000909 | 0.000890 | 0.000836 |
| bind_immediate_executor_select.test | RUN | 0.286199 | 1.629441 | 1.120757 | 0.000877 | 0.000918 | 0.000797 |
| buffer.test | RUN | 0.160557 | 0.679694 | 0.596348 | 0.000831 | 0.000890 | 0.000796 |
| buffer_select.test | RUN | 0.162177 | 0.688308 | 0.601259 | 0.000843 | 0.000851 | 0.000781 |
| buffer_registration.test | LINK | 0.125701 | 0.334473 | 0.346358 | — | — | — |
| buffer_registration_select.test | LINK | 0.120607 | 0.336460 | 0.350012 | — | — | — |
| buffered_read_stream.test | RUN | 0.644932 | 4.495456 | 3.586505 | 0.001140 | 0.001637 | 0.001555 |
| buffered_read_stream_select.test | RUN | 0.653969 | 4.546329 | 3.557250 | 0.001055 | 0.001472 | 0.001355 |
| buffered_stream.test | RUN | 0.861906 | 7.097820 | 6.454628 | 0.001470 | 0.001584 | 0.001496 |
| buffered_stream_select.test | RUN | 0.879571 | 7.210770 | 6.385205 | 0.001331 | 0.001636 | 0.001412 |
| buffered_write_stream.test | RUN | 1.076207 | 6.197672 | 5.544076 | 0.001582 | 0.001634 | 0.001316 |
| buffered_write_stream_select.test | RUN | 1.083886 | 6.196462 | 5.390254 | 0.001374 | 0.001509 | 0.001341 |
| buffers_iterator.test | RUN | 0.318217 | 0.544505 | 0.860191 | 0.001125 | 0.001162 | 0.001094 |
| buffers_iterator_select.test | RUN | 0.314538 | 0.538247 | 0.871198 | 0.001105 | 0.001300 | 0.000985 |
| cancel_after.test | RUN | 0.879802 | 4.800530 | 4.001629 | 0.002256 | 0.002778 | 0.002554 |
| cancel_after_select.test | RUN | 0.889726 | 4.784119 | 3.976965 | 0.002293 | 0.002494 | 0.002396 |
| cancel_at.test | RUN | 0.742389 | 4.316142 | 3.992498 | 0.002148 | 0.002196 | 0.002110 |
| cancel_at_select.test | RUN | 0.744211 | 4.197307 | 3.953040 | 0.001984 | 0.002159 | 0.002042 |
| cancellation_signal.test | LINK | 0.086512 | 0.192895 | 0.304252 | — | — | — |
| cancellation_signal_select.test | LINK | 0.086975 | 0.195093 | 0.371427 | — | — | — |
| cancellation_state.test | LINK | 0.083810 | 0.193391 | 0.369294 | — | — | — |
| cancellation_state_select.test | LINK | 0.084416 | 0.194721 | 0.360221 | — | — | — |
| cancellation_type.test | LINK | 0.094583 | 0.151051 | 0.279094 | — | — | — |
| cancellation_type_select.test | LINK | 0.095000 | 0.152095 | 0.286507 | — | — | — |
| co_composed.test | RUN | 0.097995 | 0.154887 | 0.284117 | 0.001079 | 0.000904 | 0.001049 |
| co_composed_select.test | RUN | 0.098489 | 0.151541 | 0.279585 | 0.000966 | 0.001187 | 0.001001 |
| co_spawn.test | LINK | 0.096164 | 0.170664 | 0.276457 | — | — | — |
| co_spawn_select.test | LINK | 0.097995 | 0.229699 | 0.284784 | — | — | — |
| completion_condition.test | LINK | 0.124997 | 0.355202 | 0.379301 | — | — | — |
| completion_condition_select.test | LINK | 0.127931 | 0.352536 | 0.378883 | — | — | — |
| compose.test | RUN | 0.671237 | 3.752938 | 3.240975 | 0.001522 | 0.001590 | 0.001389 |
| compose_select.test | RUN | 0.676423 | 3.601842 | 3.227667 | 0.001376 | 0.001446 | 0.001370 |
| composed.test | RUN | 0.667161 | 3.624120 | 3.196671 | 0.001164 | 0.001249 | 0.001110 |
| composed_select.test | RUN | 0.670123 | 3.576045 | 3.172026 | 0.001078 | 0.001286 | 0.001085 |
| config.test | RUN | 0.356038 | 2.390702 | 1.410911 | 0.001243 | 0.001281 | 0.001157 |
| config_select.test | RUN | 0.369487 | 2.467784 | 1.701337 | 0.001195 | 0.001226 | 0.001183 |
| connect.test | LINK | 1.085465 | 7.755837 | 6.725943 | — | — | — |
| connect_select.test | LINK | 1.085848 | 7.814757 | 6.764317 | — | — | — |
| connect_pipe.test | RUN | 0.566065 | 2.978196 | 2.573811 | 0.001427 | 0.001474 | 0.001249 |
| connect_pipe_select.test | RUN | 0.583550 | 3.037280 | 2.743684 | 0.001333 | 0.001254 | 0.001376 |
| consign.test | RUN | 0.494837 | 2.869357 | 2.401089 | 0.001282 | 0.001380 | 0.001319 |
| consign_select.test | RUN | 0.495760 | 2.951400 | 2.386088 | 0.001284 | 0.001276 | 0.001133 |
| coroutine.test | LINK | 0.099597 | 0.273672 | 0.322133 | — | — | — |
| coroutine_select.test | LINK | 0.099716 | 0.274486 | 0.323556 | — | — | — |
| deadline_timer.test | RUN | 0.732013 | 3.786692 | 3.355330 | 0.002304 | 0.002444 | 0.002711 |
| deadline_timer_select.test | RUN | 0.739723 | 3.766450 | 3.289190 | 0.002074 | 0.002374 | 0.002008 |
| deferred.test | RUN | 0.107779 | 0.255813 | 0.311417 | 0.001022 | 0.001149 | 0.001065 |
| deferred_select.test | RUN | 0.111748 | 0.256359 | 0.310143 | 0.001044 | 0.001259 | 0.001056 |
| detached.test | LINK | 0.122005 | 0.282339 | 0.346822 | — | — | — |
| detached_select.test | LINK | 0.121623 | 0.290088 | 0.342559 | — | — | — |
| disposition.test | RUN | 0.120267 | 0.684451 | 0.655613 | 0.000804 | 0.001330 | 0.001244 |
| disposition_select.test | RUN | 0.119067 | 0.679667 | 0.648164 | 0.000846 | 0.001258 | 0.001148 |
| error.test | RUN | 0.106396 | 0.661319 | 0.590788 | 0.000848 | 0.001303 | 0.001150 |
| error_select.test | RUN | 0.105500 | 0.659916 | 0.582040 | 0.000817 | 0.001184 | 0.001133 |
| file_base.test | LINK | 0.129444 | 0.536495 | 0.571971 | — | — | — |
| file_base_select.test | LINK | 0.131881 | 0.548130 | 0.595608 | — | — | — |
| fwd_first.test | LINK | 0.319984 | 0.854041 | 1.095620 | — | — | — |
| fwd_last.test | LINK | 0.309572 | 0.788483 | 1.104453 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.112581 | 0.309864 | 0.399058 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.113769 | 0.311351 | 0.398903 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.539394 | 2.918012 | 2.358628 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.539119 | 3.031110 | 2.317183 | — | — | — |
| generic_raw_protocol.test | LINK | 0.542123 | 2.929120 | 2.364491 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.540706 | 3.035280 | 2.306709 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.463774 | 2.457505 | 1.999796 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.471398 | 2.508106 | 2.004629 | — | — | — |
| generic_stream_protocol.test | LINK | 0.495423 | 2.643702 | 2.139319 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.497542 | 2.727565 | 2.146045 | — | — | — |
| high_resolution_timer.test | LINK | 0.196199 | 0.458755 | 0.615283 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.202120 | 0.478293 | 0.636217 | — | — | — |
| immediate.test | LINK | 0.136785 | 0.355073 | 0.387820 | — | — | — |
| immediate_select.test | LINK | 0.134505 | 0.353914 | 0.379179 | — | — | — |
| inline_executor.test | RUN | 0.169816 | 0.564902 | 0.591079 | 0.000902 | 0.000876 | 0.000832 |
| inline_executor_select.test | RUN | 0.170007 | 0.559987 | 0.571889 | 0.000900 | 0.000948 | 0.000827 |
| inline_or_executor.test | RUN | 0.282472 | 1.728871 | 1.166268 | 0.000879 | 0.000921 | 0.000887 |
| inline_or_executor_select.test | RUN | 0.300141 | 1.750815 | 1.281057 | 0.000903 | 0.000918 | 0.000853 |
| io_context.test | RUN | 0.426405 | 2.639375 | 2.034437 | 0.001604 | 0.001618 | 0.001752 |
| io_context_select.test | RUN | 0.427826 | 2.572512 | 2.042094 | 0.001411 | 0.001551 | 0.001631 |
| io_context_strand.test | RUN | 0.410241 | 2.209582 | 1.782186 | 0.001605 | 0.001480 | 0.001578 |
| io_context_strand_select.test | RUN | 0.409812 | 2.185762 | 1.758194 | 0.001407 | 0.001435 | 0.001435 |
| ip_address.test | LINK | 0.143511 | 0.506062 | 0.750320 | — | — | — |
| ip_address_select.test | LINK | 0.143779 | 0.498461 | 0.743320 | — | — | — |
| ip_address_v4.test | LINK | 0.142371 | 0.525948 | 0.873606 | — | — | — |
| ip_address_v4_select.test | LINK | 0.146215 | 0.525029 | 0.878433 | — | — | — |
| ip_address_v6.test | LINK | 0.162132 | 0.691219 | 1.079985 | — | — | — |
| ip_address_v6_select.test | LINK | 0.164336 | 0.692991 | 1.073870 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.117332 | 0.327487 | 0.688682 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.118065 | 0.328389 | 0.687597 | — | — | — |
| ip_basic_resolver.test | LINK | 0.199356 | 0.605759 | 1.026713 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.201319 | 0.728142 | 1.050313 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.066519 | 0.196282 | 0.292117 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.065780 | 0.232008 | 0.285625 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.118217 | 0.484327 | 0.657404 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.120803 | 0.483854 | 0.671553 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.113140 | 0.465413 | 0.645309 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.113800 | 0.467421 | 0.636091 | — | — | — |
| ip_host_name.test | RUN | 0.121897 | 0.637089 | 0.720862 | 0.000841 | 0.001241 | 0.001041 |
| ip_host_name_select.test | RUN | 0.123752 | 0.638167 | 0.719016 | 0.000821 | 0.001174 | 0.001043 |
| ip_icmp.test | RUN | 0.682575 | 6.271809 | 4.843200 | 0.000918 | 0.001297 | 0.001162 |
| ip_icmp_select.test | RUN | 0.681071 | 6.353826 | 4.767762 | 0.000941 | 0.001226 | 0.001163 |
| ip_multicast.test | RUN | 0.376202 | 3.094145 | 2.756181 | 0.000990 | 0.001429 | 0.001216 |
| ip_multicast_select.test | RUN | 0.378648 | 3.027120 | 2.702917 | 0.000980 | 0.001321 | 0.001212 |
| ip_resolver_query_base.test | LINK | 0.077887 | 0.254828 | 0.307041 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.079468 | 0.253806 | 0.308827 | — | — | — |
| ip_tcp.test | RUN | 1.012889 | 9.207836 | 7.519549 | 0.001226 | 0.001731 | 0.001424 |
| ip_tcp_select.test | RUN | 1.014083 | 9.467784 | 7.381179 | 0.001614 | 0.001826 | 0.001722 |
| ip_udp.test | RUN | 0.725884 | 6.592003 | 5.237606 | 0.001041 | 0.001524 | 0.001253 |
| ip_udp_select.test | RUN | 0.721715 | 6.659233 | 5.067349 | 0.000989 | 0.001407 | 0.001394 |
| ip_unicast.test | RUN | 0.342683 | 2.827934 | 2.426243 | 0.000929 | 0.001464 | 0.001309 |
| ip_unicast_select.test | RUN | 0.348938 | 2.853744 | 2.389577 | 0.000894 | 0.001446 | 0.001201 |
| ip_v6_only.test | RUN | 0.357280 | 2.888596 | 2.462388 | 0.000950 | 0.001265 | 0.001160 |
| ip_v6_only_select.test | RUN | 0.365335 | 2.952395 | 2.436689 | 0.000966 | 0.001453 | 0.001095 |
| is_read_buffered.test | RUN | 0.236031 | 0.848260 | 1.269005 | 0.000900 | 0.001238 | 0.001013 |
| is_read_buffered_select.test | RUN | 0.244195 | 0.869050 | 1.288699 | 0.000859 | 0.001214 | 0.001042 |
| is_write_buffered.test | RUN | 0.240184 | 0.837224 | 1.242900 | 0.000872 | 0.001248 | 0.001068 |
| is_write_buffered_select.test | RUN | 0.242638 | 0.866581 | 1.276397 | 0.000842 | 0.001145 | 0.000970 |
| local_basic_endpoint.test | LINK | 0.116525 | 0.469170 | 0.650098 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.114812 | 0.469118 | 0.643174 | — | — | — |
| local_connect_pair.test | LINK | 0.325948 | 2.824826 | 2.296411 | — | — | — |
| local_connect_pair_select.test | LINK | 0.332245 | 2.823578 | 2.270686 | — | — | — |
| local_datagram_protocol.test | LINK | 0.458329 | 3.696516 | 3.191819 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.460461 | 3.693850 | 3.117830 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.462959 | 3.607037 | 3.180673 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.469436 | 3.682141 | 3.166676 | — | — | — |
| local_stream_protocol.test | LINK | 0.425302 | 3.468697 | 2.949432 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.441961 | 3.450418 | 2.923494 | — | — | — |
| placeholders.test | LINK | 0.070949 | 0.246134 | 0.314080 | — | — | — |
| placeholders_select.test | LINK | 0.071944 | 0.241589 | 0.308951 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.200893 | 0.704181 | 0.958168 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.210473 | 0.752802 | 1.160247 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.206784 | 0.709826 | 0.947064 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.208312 | 0.746860 | 1.133834 | — | — | — |
| posix_descriptor_base.test | LINK | 0.078374 | 0.266680 | 0.311379 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.080624 | 0.266608 | 0.309343 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.448797 | 3.563857 | 2.993813 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.460136 | 3.574519 | 3.073164 | — | — | — |
| prepend.test | RUN | 0.340553 | 2.902946 | 2.368363 | 0.000915 | 0.001264 | 0.001201 |
| prepend_select.test | RUN | 0.342544 | 2.895363 | 2.362840 | 0.000881 | 0.001280 | 0.001123 |
| random_access_file.test | LINK | 0.191511 | 0.633816 | 0.784725 | — | — | — |
| random_access_file_select.test | LINK | 0.194598 | 0.687939 | 0.965304 | — | — | — |
| read.test | RUN | 1.595536 | 18.112281 | 13.741066 | 0.001578 | 0.001734 | 0.001620 |
| read_select.test | RUN | 1.649207 | 18.154450 | 13.703342 | 0.001575 | 0.001680 | 0.001632 |
| read_at.test | RUN | 1.651070 | 23.170524 | 18.142139 | 0.001918 | 0.002146 | 0.002014 |
| read_at_select.test | RUN | 1.674816 | 23.533111 | 18.482407 | 0.001862 | 0.002211 | 0.001954 |
| read_until.test | RUN | 0.852509 | 6.985566 | 5.093180 | 0.001259 | 0.001386 | 0.001241 |
| read_until_select.test | RUN | 0.869598 | 7.126036 | 5.218146 | 0.001419 | 0.001456 | 0.001137 |
| readable_pipe.test | LINK | 0.530763 | 2.904030 | 2.375218 | — | — | — |
| readable_pipe_select.test | LINK | 0.543574 | 3.067303 | 2.528424 | — | — | — |
| recycling_allocator.test | RUN | 0.144006 | 0.402481 | 0.470062 | 0.001252 | 0.001208 | 0.001149 |
| recycling_allocator_select.test | RUN | 0.145333 | 0.405950 | 0.461430 | 0.001022 | 0.001151 | 0.001121 |
| redirect_disposition.test | LINK | 0.663065 | 4.055302 | 3.620659 | — | — | — |
| redirect_disposition_select.test | LINK | 0.686933 | 4.054950 | 3.655790 | — | — | — |
| redirect_error.test | LINK | 0.608682 | 3.358165 | 3.158190 | — | — | — |
| redirect_error_select.test | LINK | 0.622308 | 3.368482 | 3.166850 | — | — | — |
| registered_buffer.test | LINK | 0.147479 | 0.325792 | 0.420920 | — | — | — |
| registered_buffer_select.test | LINK | 0.139787 | 0.326350 | 0.423034 | — | — | — |
| signal_set.test | RUN | 0.511474 | 2.848769 | 2.216243 | 0.001250 | 0.001246 | 0.001122 |
| signal_set_select.test | RUN | 0.518326 | 2.962997 | 2.472342 | 0.001101 | 0.001178 | 0.001181 |
| signal_set_base.test | LINK | 0.112339 | 0.264137 | 0.309974 | — | — | — |
| signal_set_base_select.test | LINK | 0.118036 | 0.265347 | 0.312462 | — | — | — |
| socket_base.test | RUN | 0.621207 | 4.127407 | 3.411783 | 0.001358 | 0.001452 | 0.001272 |
| socket_base_select.test | RUN | 0.613788 | 4.082454 | 3.364121 | 0.001239 | 0.001331 | 0.001312 |
| spawn.test | RUN | 1.088469 | 6.808588 | 5.781545 | 0.001333 | 0.001633 | 0.001630 |
| spawn_select.test | RUN | 1.084406 | 6.744039 | 5.862021 | 0.001310 | 0.001335 | 0.001408 |
| static_thread_pool.test | RUN | 0.267864 | 0.633168 | 0.756172 | 0.001086 | 0.001190 | 0.001149 |
| static_thread_pool_select.test | RUN | 0.276385 | 0.676447 | 0.985676 | 0.001087 | 0.001317 | 0.001022 |
| steady_timer.test | LINK | 0.292393 | 0.709321 | 1.077452 | — | — | — |
| steady_timer_select.test | LINK | 0.294670 | 0.726064 | 1.072397 | — | — | — |
| strand.test | RUN | 0.654497 | 3.872007 | 3.531048 | 0.001997 | 0.002004 | 0.001918 |
| strand_select.test | RUN | 0.670401 | 3.812931 | 3.464587 | 0.001685 | 0.001820 | 0.001866 |
| stream_file.test | LINK | 0.286198 | 0.641856 | 0.777080 | — | — | — |
| stream_file_select.test | LINK | 0.295514 | 0.677868 | 0.987329 | — | — | — |
| streambuf.test | RUN | 0.167053 | 0.359349 | 0.563973 | 0.000845 | 0.000852 | 0.001213 |
| streambuf_select.test | RUN | 0.159660 | 0.359276 | 0.546739 | 0.000797 | 0.000906 | 0.000826 |
| system_timer.test | LINK | 0.430536 | 2.451626 | 2.144138 | — | — | — |
| system_timer_select.test | LINK | 0.437775 | 2.412099 | 1.970578 | — | — | — |
| system_context.test | LINK | 0.180237 | 0.411198 | 0.468180 | — | — | — |
| system_context_select.test | LINK | 0.189715 | 0.438299 | 0.577246 | — | — | — |
| system_executor.test | LINK | 0.245127 | 1.397087 | 0.939230 | — | — | — |
| system_executor_select.test | LINK | 0.255653 | 1.358007 | 1.041941 | — | — | — |
| this_coro.test | LINK | 0.064676 | 0.154974 | 0.180371 | — | — | — |
| this_coro_select.test | LINK | 0.065038 | 0.153614 | 0.177766 | — | — | — |
| thread_pool.test | RUN | 0.296877 | 1.798161 | 1.228390 | 0.001452 | 0.001572 | 0.001554 |
| thread_pool_select.test | RUN | 0.314219 | 1.810059 | 1.319723 | 0.001462 | 0.001448 | 0.001504 |
| time_traits.test | LINK | 0.153836 | 0.321755 | 0.375301 | — | — | — |
| time_traits_select.test | LINK | 0.149287 | 0.317610 | 0.368212 | — | — | — |
| ts_buffer.test | LINK | 0.142553 | 0.513739 | 0.393865 | — | — | — |
| ts_buffer_select.test | LINK | 0.141365 | 0.426356 | 0.389182 | — | — | — |
| ts_executor.test | LINK | 0.212177 | 0.764180 | 0.621858 | — | — | — |
| ts_executor_select.test | LINK | 0.215403 | 0.817309 | 0.734605 | — | — | — |
| ts_internet.test | LINK | 0.232247 | 0.835709 | 0.783624 | — | — | — |
| ts_internet_select.test | LINK | 0.230249 | 0.857991 | 1.095035 | — | — | — |
| ts_io_context.test | LINK | 0.183694 | 0.641852 | 0.767050 | — | — | — |
| ts_io_context_select.test | LINK | 0.197526 | 0.679229 | 0.869245 | — | — | — |
| ts_net.test | LINK | 0.278217 | 0.995932 | 1.531951 | — | — | — |
| ts_net_select.test | LINK | 0.276551 | 1.028192 | 1.543729 | — | — | — |
| ts_netfwd.test | LINK | 0.278574 | 1.003756 | 1.533730 | — | — | — |
| ts_netfwd_select.test | LINK | 0.285919 | 1.027799 | 1.581180 | — | — | — |
| ts_socket.test | LINK | 0.225728 | 0.794467 | 1.168293 | — | — | — |
| ts_socket_select.test | LINK | 0.233587 | 0.809362 | 1.193840 | — | — | — |
| ts_timer.test | LINK | 0.205059 | 0.698164 | 1.031192 | — | — | — |
| ts_timer_select.test | LINK | 0.205243 | 0.725084 | 1.031038 | — | — | — |
| use_awaitable.test | LINK | 0.065241 | 0.228879 | 0.282073 | — | — | — |
| use_awaitable_select.test | LINK | 0.066961 | 0.236100 | 0.286663 | — | — | — |
| wait_traits.test | LINK | 0.068610 | 0.232676 | 0.292317 | — | — | — |
| wait_traits_select.test | LINK | 0.065006 | 0.230486 | 0.282580 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.064374 | 0.236442 | 0.289997 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.063864 | 0.232505 | 0.287380 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.063806 | 0.230626 | 0.283518 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.063742 | 0.233226 | 0.282581 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.064025 | 0.233016 | 0.290662 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.064296 | 0.234328 | 0.285412 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.064960 | 0.231015 | 0.289098 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.063969 | 0.236157 | 0.289486 | — | — | — |
| windows_object_handle.test | LINK | 0.188437 | 0.647512 | 0.764468 | — | — | — |
| windows_object_handle_select.test | LINK | 0.195644 | 0.684366 | 0.962556 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.193557 | 0.686538 | 0.838767 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.200367 | 0.728811 | 1.040068 | — | — | — |
| windows_random_access_handle.test | LINK | 0.184475 | 0.646464 | 0.770791 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.190778 | 0.687491 | 0.967129 | — | — | — |
| windows_stream_handle.test | LINK | 0.185368 | 0.648764 | 0.755083 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.191502 | 0.694988 | 0.967991 | — | — | — |
| writable_pipe.test | LINK | 0.361335 | 2.895196 | 2.470422 | — | — | — |
| writable_pipe_select.test | LINK | 0.369338 | 2.991293 | 2.608444 | — | — | — |
| write.test | RUN | 1.373911 | 14.916745 | 13.694554 | 0.001646 | 0.001666 | 0.001637 |
| write_select.test | RUN | 1.450204 | 15.002544 | 13.554917 | 0.001576 | 0.001676 | 0.001691 |
| write_at.test | RUN | 1.691928 | 20.475095 | 17.155050 | 0.001918 | 0.001866 | 0.001828 |
| write_at_select.test | RUN | 1.693755 | 20.410294 | 17.569163 | 0.001754 | 0.001888 | 0.001866 |
| any_executor.test | RUN | 0.659124 | 6.559088 | 5.605162 | 0.001850 | 0.001601 | 0.001555 |
| blocking.test | RUN | 1.396694 | 8.892002 | 11.394701 | 0.003042 | 0.003321 | 0.003122 |
| blocking_adaptation.test | RUN | 0.716025 | 3.753979 | 5.124427 | 0.002102 | 0.002138 | 0.002185 |
| context_as.test | RUN | 0.420922 | 2.608568 | 1.736349 | 0.001231 | 0.001361 | 0.001322 |
| executor.test | RUN | 0.104637 | 0.238073 | 0.320548 | 0.001148 | 0.001191 | 0.001219 |
| inline_exception_handling.test | RUN | 1.421176 | 7.754086 | 11.316281 | 0.003244 | 0.002252 | 0.002329 |
| invocable_archetype.test | RUN | 0.099242 | 0.239863 | 0.290516 | 0.001129 | 0.001227 | 0.001091 |
| mapping.test | RUN | 1.316150 | 8.416553 | 11.374590 | 0.002290 | 0.002296 | 0.002360 |
| outstanding_work.test | RUN | 0.647382 | 3.638237 | 4.843934 | 0.002064 | 0.002086 | 0.002080 |
| prefer_only.test | RUN | 0.212680 | 1.436768 | 1.098732 | 0.001392 | 0.001173 | 0.001275 |
| relationship.test | RUN | 0.552729 | 3.523205 | 4.352425 | 0.001429 | 0.002036 | 0.001516 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.017× | 1.017×, 1.017× | 0.992× |
| clang | 0.986× | 0.986×, 0.985× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001217s | 0.001218s | 0.001207s | byte equality observed |
| any_completion_executor_select.test | 3 | 0.001224s | 0.001199s | 0.001182s | byte equality observed |
| any_completion_handler.test | 10 | 0.001022s | 0.001020s | 0.000997s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001004s | 0.001021s | 0.001005s | byte equality observed |
| any_io_executor.test | 5 | 0.001218s | 0.001192s | 0.001170s | byte equality observed |
| any_io_executor_select.test | 6 | 0.001203s | 0.001207s | 0.001187s | byte equality observed |
| append.test | 10 | 0.000966s | 0.000975s | 0.000958s | byte equality observed |
| append_select.test | 10 | 0.000955s | 0.000951s | 0.000949s | byte equality observed |
| as_tuple.test | 10 | 0.001032s | 0.001020s | 0.001013s | byte equality observed |
| as_tuple_select.test | 10 | 0.000973s | 0.000947s | 0.000926s | byte equality observed |
| bind_allocator.test | 1 | 0.001371s | 0.001366s | 0.001387s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001110s | 0.001130s | 0.001111s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000847s | 0.000867s | 0.000842s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000797s | 0.000790s | 0.000783s | byte equality observed |
| bind_executor.test | 1 | 0.001409s | 0.001430s | 0.001328s | byte equality observed |
| bind_executor_select.test | 1 | 0.001635s | 0.001465s | 0.001555s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000897s | 0.000887s | 0.000920s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000870s | 0.000857s | 0.000894s | byte equality observed |
| buffer.test | 10 | 0.000819s | 0.000828s | 0.000852s | byte equality observed |
| buffer_select.test | 10 | 0.000816s | 0.000839s | 0.000801s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001013s | 0.001031s | 0.001016s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001011s | 0.001031s | 0.000998s | byte equality observed |
| buffered_stream.test | 10 | 0.001013s | 0.001021s | 0.000999s | byte equality observed |
| buffered_stream_select.test | 10 | 0.000990s | 0.001023s | 0.000988s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001013s | 0.001028s | 0.000983s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.000993s | 0.001001s | 0.000980s | byte equality observed |
| buffers_iterator.test | 10 | 0.000815s | 0.000814s | 0.000819s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000785s | 0.000731s | 0.000777s | byte equality observed |
| cancel_after.test | 1 | 0.002678s | 0.002806s | 0.002527s | byte equality observed |
| cancel_after_select.test | 1 | 0.002325s | 0.002365s | 0.002121s | byte equality observed |
| cancel_at.test | 1 | 0.002797s | 0.003101s | 0.002520s | byte equality observed |
| cancel_at_select.test | 1 | 0.002661s | 0.002901s | 0.002474s | byte equality observed |
| co_composed.test | 10 | 0.000839s | 0.000793s | 0.000836s | byte equality observed |
| co_composed_select.test | 10 | 0.000780s | 0.000771s | 0.000778s | byte equality observed |
| compose.test | 1 | 0.001312s | 0.001472s | 0.001177s | byte equality observed |
| compose_select.test | 1 | 0.001152s | 0.001141s | 0.001089s | byte equality observed |
| composed.test | 1 | 0.001565s | 0.001655s | 0.001209s | byte equality observed |
| composed_select.test | 1 | 0.001293s | 0.001320s | 0.001123s | byte equality observed |
| config.test | 10 | 0.000875s | 0.000892s | 0.000845s | byte equality observed |
| config_select.test | 10 | 0.000862s | 0.000869s | 0.000870s | byte equality observed |
| connect_pipe.test | 10 | 0.000884s | 0.000902s | 0.000891s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000862s | 0.000861s | 0.000858s | byte equality observed |
| consign.test | 10 | 0.000877s | 0.000871s | 0.000860s | byte equality observed |
| consign_select.test | 10 | 0.000814s | 0.000801s | 0.000799s | byte equality observed |
| deadline_timer.test | 1 | 0.002160s | 0.002142s | 0.002105s | byte equality observed |
| deadline_timer_select.test | 1 | 0.001837s | 0.001851s | 0.001821s | byte equality observed |
| deferred.test | 10 | 0.000806s | 0.000798s | 0.000788s | byte equality observed |
| deferred_select.test | 10 | 0.000741s | 0.000747s | 0.000729s | byte equality observed |
| disposition.test | 10 | 0.000769s | 0.000794s | 0.000781s | byte equality observed |
| disposition_select.test | 10 | 0.000767s | 0.000773s | 0.000774s | byte equality observed |
| error.test | 10 | 0.000740s | 0.000774s | 0.000755s | byte equality observed |
| error_select.test | 10 | 0.000745s | 0.000753s | 0.000745s | byte equality observed |
| inline_executor.test | 10 | 0.000750s | 0.000768s | 0.000746s | byte equality observed |
| inline_executor_select.test | 10 | 0.000749s | 0.000760s | 0.000748s | byte equality observed |
| inline_or_executor.test | 10 | 0.000765s | 0.000777s | 0.000763s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000765s | 0.000791s | 0.000763s | byte equality observed |
| io_context.test | 1 | 0.001726s | 0.001722s | 0.001724s | byte equality observed |
| io_context_select.test | 1 | 0.001821s | 0.001864s | 0.001841s | byte equality observed |
| io_context_strand.test | 1 | 0.002054s | 0.001988s | 0.002033s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001709s | 0.001623s | 0.001677s | byte equality observed |
| ip_host_name.test | 10 | 0.000828s | 0.000840s | 0.000833s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000736s | 0.000768s | 0.000755s | byte equality observed |
| ip_icmp.test | 10 | 0.000775s | 0.000782s | 0.000759s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000773s | 0.000783s | 0.000754s | byte equality observed |
| ip_multicast.test | 10 | 0.000843s | 0.000843s | 0.000825s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000813s | 0.000825s | 0.000808s | byte equality observed |
| ip_tcp.test | 10 | 0.001041s | 0.001045s | 0.001038s | byte equality observed |
| ip_tcp_select.test | 10 | 0.000999s | 0.001005s | 0.001000s | byte equality observed |
| ip_udp.test | 10 | 0.000859s | 0.000841s | 0.000829s | byte equality observed |
| ip_udp_select.test | 10 | 0.000847s | 0.000854s | 0.000821s | byte equality observed |
| ip_unicast.test | 10 | 0.000814s | 0.000805s | 0.000790s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000801s | 0.000797s | 0.000778s | byte equality observed |
| ip_v6_only.test | 10 | 0.000811s | 0.000808s | 0.000799s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000801s | 0.000797s | 0.000781s | byte equality observed |
| is_read_buffered.test | 10 | 0.000755s | 0.000726s | 0.000723s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000741s | 0.000721s | 0.000718s | byte equality observed |
| is_write_buffered.test | 10 | 0.000743s | 0.000724s | 0.000724s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000737s | 0.000743s | 0.000721s | byte equality observed |
| prepend.test | 10 | 0.000795s | 0.000828s | 0.000776s | byte equality observed |
| prepend_select.test | 10 | 0.000772s | 0.000820s | 0.000771s | byte equality observed |
| read.test | 10 | 0.001083s | 0.001152s | 0.001052s | byte equality observed |
| read_at.test | 10 | 0.001292s | 0.001501s | 0.001295s | byte equality observed |
| read_at_select.test | 10 | 0.001299s | 0.001420s | 0.001297s | byte equality observed |
| read_select.test | 10 | 0.001090s | 0.001152s | 0.001049s | byte equality observed |
| read_until.test | 10 | 0.000894s | 0.000947s | 0.000873s | byte equality observed |
| read_until_select.test | 10 | 0.000962s | 0.000960s | 0.000884s | byte equality observed |
| recycling_allocator.test | 10 | 0.000801s | 0.000810s | 0.000769s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000826s | 0.000824s | 0.000787s | byte equality observed |
| signal_set.test | 10 | 0.000824s | 0.000852s | 0.000805s | byte equality observed |
| signal_set_select.test | 10 | 0.000833s | 0.000850s | 0.000803s | byte equality observed |
| socket_base.test | 10 | 0.000880s | 0.000900s | 0.000882s | byte equality observed |
| socket_base_select.test | 10 | 0.000885s | 0.000909s | 0.000878s | byte equality observed |
| spawn.test | 10 | 0.000977s | 0.000941s | 0.000985s | byte equality observed |
| spawn_select.test | 10 | 0.000967s | 0.000974s | 0.000987s | byte equality observed |
| static_thread_pool.test | 10 | 0.000806s | 0.000800s | 0.000812s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000762s | 0.000757s | 0.000782s | byte equality observed |
| strand.test | 1 | 0.001665s | 0.001713s | 0.001654s | byte equality observed |
| strand_select.test | 1 | 0.001403s | 0.001464s | 0.001488s | byte equality observed |
| streambuf.test | 10 | 0.000868s | 0.000858s | 0.000892s | byte equality observed |
| streambuf_select.test | 10 | 0.000845s | 0.000848s | 0.000843s | byte equality observed |
| thread_pool.test | 10 | 0.001566s | 0.001526s | 0.001579s | byte equality observed |
| thread_pool_select.test | 10 | 0.001572s | 0.001546s | 0.001537s | byte equality observed |
| write.test | 10 | 0.001196s | 0.001155s | 0.001196s | byte equality observed |
| write_at.test | 10 | 0.001308s | 0.001295s | 0.001290s | byte equality observed |
| write_at_select.test | 10 | 0.001302s | 0.001291s | 0.001268s | byte equality observed |
| write_select.test | 10 | 0.001187s | 0.001153s | 0.001171s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
