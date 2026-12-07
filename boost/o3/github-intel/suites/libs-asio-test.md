# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.546812 | 3.464344 | 2.959923 | 0.001498 | 0.001808 | 0.001757 |
| any_completion_executor_select.test | RUN | 0.548461 | 3.521854 | 3.089710 | 0.001563 | 0.001714 | 0.002004 |
| any_completion_handler.test | RUN | 0.595951 | 3.155498 | 2.755175 | 0.001425 | 0.001603 | 0.001634 |
| any_completion_handler_select.test | RUN | 0.615152 | 3.259367 | 2.874706 | 0.001702 | 0.001623 | 0.001588 |
| any_io_executor.test | RUN | 0.567391 | 3.734528 | 3.268915 | 0.001622 | 0.001756 | 0.002052 |
| any_io_executor_select.test | RUN | 0.571438 | 3.661431 | 3.364507 | 0.001529 | 0.002053 | 0.001878 |
| append.test | RUN | 0.520398 | 3.012230 | 2.421743 | 0.001342 | 0.001416 | 0.001313 |
| append_select.test | RUN | 0.522707 | 3.058718 | 2.391649 | 0.001301 | 0.001461 | 0.001242 |
| as_tuple.test | RUN | 0.677710 | 3.598578 | 3.428941 | 0.001544 | 0.001502 | 0.001556 |
| as_tuple_select.test | RUN | 0.682396 | 3.571769 | 3.374441 | 0.001329 | 0.001500 | 0.001500 |
| associated_allocator.test | LINK | 0.133964 | 0.282345 | 0.360012 | — | — | — |
| associated_allocator_select.test | LINK | 0.131887 | 0.284304 | 0.353133 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.150627 | 0.311101 | 0.389460 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.139117 | 0.309026 | 0.391419 | — | — | — |
| associated_executor.test | LINK | 0.211523 | 0.549679 | 0.676638 | — | — | — |
| associated_executor_select.test | LINK | 0.209949 | 0.551379 | 0.663218 | — | — | — |
| associated_immediate_executor.test | LINK | 0.190654 | 0.513632 | 0.585233 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.193848 | 0.516993 | 0.587888 | — | — | — |
| associator.test | LINK | 0.107567 | 0.242834 | 0.296167 | — | — | — |
| associator_select.test | LINK | 0.106344 | 0.245258 | 0.288825 | — | — | — |
| awaitable.test | LINK | 0.105062 | 0.240252 | 0.290270 | — | — | — |
| awaitable_select.test | LINK | 0.110321 | 0.242167 | 0.294802 | — | — | — |
| basic_datagram_socket.test | LINK | 0.328332 | 0.778901 | 1.114286 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.332881 | 0.792041 | 1.140762 | — | — | — |
| basic_deadline_timer.test | LINK | 0.394824 | 0.925954 | 1.267151 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.406104 | 0.936063 | 1.305420 | — | — | — |
| basic_file.test | LINK | 0.112121 | 0.245681 | 0.293591 | — | — | — |
| basic_file_select.test | LINK | 0.104873 | 0.241883 | 0.283893 | — | — | — |
| basic_random_access_file.test | LINK | 0.110317 | 0.244432 | 0.288959 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.107160 | 0.243958 | 0.295836 | — | — | — |
| basic_raw_socket.test | LINK | 0.328597 | 0.778843 | 1.109901 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.332725 | 0.800750 | 1.141381 | — | — | — |
| basic_readable_pipe.test | LINK | 0.322229 | 0.747549 | 0.962715 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.331852 | 0.794999 | 1.182903 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.329219 | 0.782037 | 1.121092 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.336094 | 0.812820 | 1.141527 | — | — | — |
| basic_signal_set.test | LINK | 0.307082 | 0.726820 | 0.874146 | — | — | — |
| basic_signal_set_select.test | LINK | 0.324622 | 0.778336 | 1.088066 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.340353 | 0.777252 | 1.124878 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.344942 | 0.798932 | 1.142530 | — | — | — |
| basic_stream_file.test | LINK | 0.105219 | 0.250492 | 0.294096 | — | — | — |
| basic_stream_file_select.test | LINK | 0.103879 | 0.252072 | 0.296822 | — | — | — |
| basic_stream_socket.test | LINK | 0.333160 | 0.771412 | 1.121000 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.341168 | 0.795773 | 1.146390 | — | — | — |
| basic_streambuf.test | LINK | 0.160098 | 0.354006 | 0.427710 | — | — | — |
| basic_streambuf_select.test | LINK | 0.159644 | 0.358284 | 0.429206 | — | — | — |
| basic_waitable_timer.test | LINK | 0.310284 | 0.739190 | 1.039525 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.314505 | 0.754095 | 1.073368 | — | — | — |
| basic_writable_pipe.test | LINK | 0.316530 | 0.742793 | 0.968350 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.329016 | 0.786867 | 1.174863 | — | — | — |
| bind_allocator.test | RUN | 0.562820 | 3.058904 | 2.630283 | 0.001780 | 0.001815 | 0.001801 |
| bind_allocator_select.test | RUN | 0.571814 | 3.074204 | 2.613513 | 0.001263 | 0.002051 | 0.001760 |
| bind_cancellation_slot.test | RUN | 0.573254 | 3.047699 | 2.713277 | 0.001123 | 0.001059 | 0.001045 |
| bind_cancellation_slot_select.test | RUN | 0.586358 | 3.059644 | 2.542521 | 0.000960 | 0.001057 | 0.001023 |
| bind_executor.test | RUN | 0.385387 | 2.100944 | 1.687184 | 0.001792 | 0.001756 | 0.001604 |
| bind_executor_select.test | RUN | 0.398140 | 2.121413 | 1.671380 | 0.001598 | 0.001582 | 0.001513 |
| bind_immediate_executor.test | RUN | 0.289898 | 1.720505 | 1.075230 | 0.000973 | 0.001091 | 0.000996 |
| bind_immediate_executor_select.test | RUN | 0.295374 | 1.677500 | 1.171109 | 0.001021 | 0.001009 | 0.000971 |
| buffer.test | RUN | 0.172373 | 0.709605 | 0.634299 | 0.000948 | 0.000993 | 0.000907 |
| buffer_select.test | RUN | 0.172858 | 0.703470 | 0.625061 | 0.000914 | 0.000954 | 0.000949 |
| buffer_registration.test | LINK | 0.134817 | 0.352224 | 0.367504 | — | — | — |
| buffer_registration_select.test | LINK | 0.133818 | 0.350494 | 0.365199 | — | — | — |
| buffered_read_stream.test | RUN | 0.672903 | 4.640618 | 3.675701 | 0.001326 | 0.001724 | 0.001774 |
| buffered_read_stream_select.test | RUN | 0.679681 | 4.679871 | 3.820235 | 0.001181 | 0.001646 | 0.001838 |
| buffered_stream.test | RUN | 0.959222 | 7.233879 | 6.729704 | 0.001885 | 0.001793 | 0.001851 |
| buffered_stream_select.test | RUN | 1.004236 | 7.298009 | 6.554558 | 0.001876 | 0.001879 | 0.001689 |
| buffered_write_stream.test | RUN | 1.141073 | 6.330175 | 5.786749 | 0.001959 | 0.001792 | 0.001653 |
| buffered_write_stream_select.test | RUN | 1.148226 | 6.375393 | 5.597795 | 0.001578 | 0.001644 | 0.001707 |
| buffers_iterator.test | RUN | 0.325347 | 0.558732 | 0.888823 | 0.001378 | 0.001646 | 0.001198 |
| buffers_iterator_select.test | RUN | 0.315377 | 0.561275 | 0.889292 | 0.001213 | 0.001397 | 0.001203 |
| cancel_after.test | RUN | 0.932499 | 4.925533 | 4.125515 | 0.004032 | 0.003268 | 0.003805 |
| cancel_after_select.test | RUN | 0.948762 | 4.868249 | 4.083977 | 0.003385 | 0.003312 | 0.003383 |
| cancel_at.test | RUN | 0.861963 | 4.462042 | 4.081365 | 0.003138 | 0.003325 | 0.003244 |
| cancel_at_select.test | RUN | 0.846676 | 4.388939 | 4.012053 | 0.003077 | 0.003169 | 0.002981 |
| cancellation_signal.test | LINK | 0.093277 | 0.207326 | 0.256935 | — | — | — |
| cancellation_signal_select.test | LINK | 0.096285 | 0.206252 | 0.302336 | — | — | — |
| cancellation_state.test | LINK | 0.112378 | 0.204183 | 0.357482 | — | — | — |
| cancellation_state_select.test | LINK | 0.119582 | 0.204088 | 0.374484 | — | — | — |
| cancellation_type.test | LINK | 0.107472 | 0.161573 | 0.286133 | — | — | — |
| cancellation_type_select.test | LINK | 0.104787 | 0.161406 | 0.289379 | — | — | — |
| co_composed.test | RUN | 0.112211 | 0.160975 | 0.292095 | 0.001349 | 0.000973 | 0.001142 |
| co_composed_select.test | RUN | 0.106786 | 0.162675 | 0.288297 | 0.001182 | 0.001252 | 0.001149 |
| co_spawn.test | LINK | 0.112083 | 0.181810 | 0.290973 | — | — | — |
| co_spawn_select.test | LINK | 0.111613 | 0.225870 | 0.288592 | — | — | — |
| completion_condition.test | LINK | 0.138089 | 0.372462 | 0.392412 | — | — | — |
| completion_condition_select.test | LINK | 0.137526 | 0.370732 | 0.399873 | — | — | — |
| compose.test | RUN | 0.699132 | 3.862508 | 3.350084 | 0.001868 | 0.002240 | 0.001879 |
| compose_select.test | RUN | 0.707560 | 3.778696 | 3.328710 | 0.001926 | 0.002046 | 0.001700 |
| composed.test | RUN | 0.662438 | 3.754705 | 3.256582 | 0.001580 | 0.001676 | 0.001555 |
| composed_select.test | RUN | 0.682779 | 3.700870 | 3.230946 | 0.001504 | 0.001510 | 0.001452 |
| config.test | RUN | 0.319903 | 2.375494 | 1.406005 | 0.001448 | 0.001639 | 0.001283 |
| config_select.test | RUN | 0.376970 | 2.541829 | 1.656038 | 0.001373 | 0.001555 | 0.001234 |
| connect.test | LINK | 1.125132 | 8.123197 | 6.982036 | — | — | — |
| connect_select.test | LINK | 1.131434 | 8.129828 | 7.022828 | — | — | — |
| connect_pipe.test | RUN | 0.593145 | 3.075669 | 2.576415 | 0.001558 | 0.001722 | 0.001320 |
| connect_pipe_select.test | RUN | 0.611202 | 3.183497 | 2.784398 | 0.001652 | 0.001688 | 0.001261 |
| consign.test | RUN | 0.519931 | 3.007424 | 2.375967 | 0.001504 | 0.001820 | 0.001352 |
| consign_select.test | RUN | 0.533371 | 3.052190 | 2.355610 | 0.001571 | 0.001456 | 0.001087 |
| coroutine.test | LINK | 0.114511 | 0.283983 | 0.330903 | — | — | — |
| coroutine_select.test | LINK | 0.110508 | 0.288225 | 0.331123 | — | — | — |
| deadline_timer.test | RUN | 0.770051 | 3.938669 | 3.359895 | 0.003016 | 0.003123 | 0.003177 |
| deadline_timer_select.test | RUN | 0.779210 | 3.874103 | 3.345413 | 0.002280 | 0.003543 | 0.002337 |
| deferred.test | RUN | 0.119970 | 0.260800 | 0.321888 | 0.001509 | 0.001272 | 0.001286 |
| deferred_select.test | RUN | 0.119227 | 0.264820 | 0.312019 | 0.001196 | 0.001522 | 0.001253 |
| detached.test | LINK | 0.132089 | 0.289816 | 0.353530 | — | — | — |
| detached_select.test | LINK | 0.136205 | 0.290779 | 0.357396 | — | — | — |
| disposition.test | RUN | 0.151267 | 0.709604 | 0.661192 | 0.001060 | 0.001439 | 0.001396 |
| disposition_select.test | RUN | 0.129151 | 0.705291 | 0.656476 | 0.000987 | 0.001547 | 0.001410 |
| error.test | RUN | 0.117876 | 0.682981 | 0.580407 | 0.000952 | 0.001386 | 0.001285 |
| error_select.test | RUN | 0.117564 | 0.683036 | 0.580266 | 0.000982 | 0.001415 | 0.001405 |
| file_base.test | LINK | 0.143907 | 0.560362 | 0.640546 | — | — | — |
| file_base_select.test | LINK | 0.144078 | 0.561357 | 0.538941 | — | — | — |
| fwd_first.test | LINK | 0.339131 | 0.991084 | 1.150793 | — | — | — |
| fwd_last.test | LINK | 0.339668 | 0.852633 | 1.189912 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.125993 | 0.324196 | 0.407433 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.123633 | 0.324639 | 0.409446 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.570019 | 3.047285 | 2.427598 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.563741 | 3.137035 | 2.410114 | — | — | — |
| generic_raw_protocol.test | LINK | 0.567258 | 3.064426 | 2.424258 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.559010 | 3.166188 | 2.393005 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.490776 | 2.577921 | 2.078657 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.485222 | 2.608320 | 2.054514 | — | — | — |
| generic_stream_protocol.test | LINK | 0.519615 | 2.773361 | 2.226651 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.517184 | 2.825031 | 2.214074 | — | — | — |
| high_resolution_timer.test | LINK | 0.213853 | 0.482882 | 0.642992 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.218670 | 0.497081 | 0.657958 | — | — | — |
| immediate.test | LINK | 0.146394 | 0.371214 | 0.402294 | — | — | — |
| immediate_select.test | LINK | 0.153857 | 0.375405 | 0.399714 | — | — | — |
| inline_executor.test | RUN | 0.181380 | 0.593402 | 0.600124 | 0.001025 | 0.001079 | 0.001034 |
| inline_executor_select.test | RUN | 0.181640 | 0.597704 | 0.603660 | 0.001011 | 0.001045 | 0.000993 |
| inline_or_executor.test | RUN | 0.300833 | 1.792522 | 1.208037 | 0.001022 | 0.001038 | 0.000957 |
| inline_or_executor_select.test | RUN | 0.310690 | 1.833458 | 1.307804 | 0.000987 | 0.001034 | 0.000965 |
| io_context.test | RUN | 0.448043 | 2.744317 | 2.108523 | 0.002091 | 0.002117 | 0.002013 |
| io_context_select.test | RUN | 0.452051 | 2.699220 | 2.088837 | 0.001945 | 0.002022 | 0.001856 |
| io_context_strand.test | RUN | 0.427210 | 2.320344 | 1.841537 | 0.001949 | 0.001983 | 0.001912 |
| io_context_strand_select.test | RUN | 0.435454 | 2.303145 | 1.829121 | 0.002062 | 0.001940 | 0.001668 |
| ip_address.test | LINK | 0.150216 | 0.521775 | 0.512786 | — | — | — |
| ip_address_select.test | LINK | 0.155164 | 0.515877 | 0.542276 | — | — | — |
| ip_address_v4.test | LINK | 0.153116 | 0.550986 | 0.849333 | — | — | — |
| ip_address_v4_select.test | LINK | 0.155240 | 0.546087 | 0.902985 | — | — | — |
| ip_address_v6.test | LINK | 0.175480 | 0.730193 | 1.100184 | — | — | — |
| ip_address_v6_select.test | LINK | 0.177721 | 0.727530 | 1.097792 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.131548 | 0.342316 | 0.716388 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.132170 | 0.342546 | 0.699291 | — | — | — |
| ip_basic_resolver.test | LINK | 0.216720 | 0.499851 | 1.070363 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.221954 | 0.511663 | 1.087347 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.072378 | 0.167150 | 0.297954 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.073873 | 0.180003 | 0.295109 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.130796 | 0.496593 | 0.696780 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.132582 | 0.505069 | 0.684113 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.124475 | 0.397123 | 0.666262 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.125753 | 0.487691 | 0.664923 | — | — | — |
| ip_host_name.test | RUN | 0.133922 | 0.652587 | 0.760778 | 0.000971 | 0.001435 | 0.001354 |
| ip_host_name_select.test | RUN | 0.142764 | 0.666910 | 0.754835 | 0.000944 | 0.001280 | 0.001260 |
| ip_icmp.test | RUN | 0.712865 | 6.428163 | 5.208585 | 0.001069 | 0.001472 | 0.001314 |
| ip_icmp_select.test | RUN | 0.708994 | 6.600173 | 5.039438 | 0.001019 | 0.001394 | 0.001446 |
| ip_multicast.test | RUN | 0.391531 | 3.183750 | 2.874984 | 0.001116 | 0.001500 | 0.001636 |
| ip_multicast_select.test | RUN | 0.395927 | 3.129597 | 2.835537 | 0.001076 | 0.001320 | 0.001699 |
| ip_resolver_query_base.test | LINK | 0.084057 | 0.264851 | 0.309895 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.083221 | 0.265067 | 0.314846 | — | — | — |
| ip_tcp.test | RUN | 1.058182 | 9.552797 | 7.769617 | 0.001426 | 0.001820 | 0.001954 |
| ip_tcp_select.test | RUN | 1.064401 | 9.951385 | 7.559006 | 0.001394 | 0.002001 | 0.001760 |
| ip_udp.test | RUN | 0.758283 | 6.824501 | 5.359559 | 0.001166 | 0.001615 | 0.001444 |
| ip_udp_select.test | RUN | 0.756388 | 6.977763 | 5.216407 | 0.001176 | 0.001558 | 0.001623 |
| ip_unicast.test | RUN | 0.364347 | 2.921414 | 2.446757 | 0.001084 | 0.001548 | 0.001299 |
| ip_unicast_select.test | RUN | 0.363995 | 2.921012 | 2.432428 | 0.001069 | 0.001532 | 0.001321 |
| ip_v6_only.test | RUN | 0.376594 | 2.959681 | 2.529438 | 0.001101 | 0.001546 | 0.001332 |
| ip_v6_only_select.test | RUN | 0.380435 | 3.109403 | 2.500054 | 0.001057 | 0.001637 | 0.001219 |
| is_read_buffered.test | RUN | 0.254094 | 0.885187 | 1.292652 | 0.000990 | 0.001431 | 0.001137 |
| is_read_buffered_select.test | RUN | 0.255451 | 0.903016 | 1.312630 | 0.000969 | 0.001373 | 0.001129 |
| is_write_buffered.test | RUN | 0.253051 | 0.891013 | 1.287169 | 0.001021 | 0.001412 | 0.001334 |
| is_write_buffered_select.test | RUN | 0.257847 | 0.905165 | 1.319783 | 0.000995 | 0.001384 | 0.001270 |
| local_basic_endpoint.test | LINK | 0.129119 | 0.488893 | 0.673102 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.127202 | 0.485206 | 0.668293 | — | — | — |
| local_connect_pair.test | LINK | 0.349818 | 2.964054 | 2.350265 | — | — | — |
| local_connect_pair_select.test | LINK | 0.352636 | 2.929095 | 2.308089 | — | — | — |
| local_datagram_protocol.test | LINK | 0.479309 | 3.891322 | 3.335415 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.490174 | 3.944276 | 3.294866 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.487125 | 3.829726 | 3.356221 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.489039 | 3.862101 | 3.320064 | — | — | — |
| local_stream_protocol.test | LINK | 0.448702 | 3.633472 | 3.153637 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.462981 | 3.662637 | 3.158795 | — | — | — |
| placeholders.test | LINK | 0.079777 | 0.269619 | 0.335283 | — | — | — |
| placeholders_select.test | LINK | 0.080496 | 0.263845 | 0.340595 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.219431 | 0.744260 | 0.985465 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.231234 | 0.788792 | 1.201181 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.219387 | 0.746649 | 0.970435 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.229795 | 0.796484 | 1.189980 | — | — | — |
| posix_descriptor_base.test | LINK | 0.086648 | 0.273709 | 0.327502 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.087005 | 0.277583 | 0.325026 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.480908 | 3.645103 | 3.091897 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.568748 | 3.739815 | 3.139390 | — | — | — |
| prepend.test | RUN | 0.518477 | 2.952905 | 2.424913 | 0.001727 | 0.001795 | 0.001450 |
| prepend_select.test | RUN | 0.520610 | 3.038078 | 2.400359 | 0.001208 | 0.001527 | 0.001310 |
| random_access_file.test | LINK | 0.296401 | 0.661206 | 0.778219 | — | — | — |
| random_access_file_select.test | LINK | 0.311802 | 0.707439 | 0.991128 | — | — | — |
| read.test | RUN | 1.726752 | 18.684151 | 14.156266 | 0.001982 | 0.001944 | 0.001896 |
| read_select.test | RUN | 1.734776 | 18.755916 | 14.219725 | 0.001776 | 0.002144 | 0.001965 |
| read_at.test | RUN | 1.711445 | 25.468501 | 18.970977 | 0.002176 | 0.002519 | 0.002186 |
| read_at_select.test | RUN | 1.716381 | 25.376256 | 19.119057 | 0.002164 | 0.002646 | 0.002080 |
| read_until.test | RUN | 0.892090 | 7.321981 | 5.233349 | 0.001547 | 0.001880 | 0.001413 |
| read_until_select.test | RUN | 0.907459 | 7.399673 | 5.413444 | 0.001655 | 0.001674 | 0.001502 |
| readable_pipe.test | LINK | 0.550396 | 3.024577 | 2.427806 | — | — | — |
| readable_pipe_select.test | LINK | 0.571959 | 3.159619 | 2.564299 | — | — | — |
| recycling_allocator.test | RUN | 0.161916 | 0.423737 | 0.469056 | 0.001150 | 0.001629 | 0.001196 |
| recycling_allocator_select.test | RUN | 0.163005 | 0.424469 | 0.468083 | 0.001307 | 0.001480 | 0.001170 |
| redirect_disposition.test | LINK | 0.716495 | 4.263099 | 3.702586 | — | — | — |
| redirect_disposition_select.test | LINK | 0.722191 | 4.269819 | 3.683389 | — | — | — |
| redirect_error.test | LINK | 0.633808 | 3.501550 | 3.242846 | — | — | — |
| redirect_error_select.test | LINK | 0.648545 | 3.513663 | 3.230976 | — | — | — |
| registered_buffer.test | LINK | 0.153485 | 0.340237 | 0.434678 | — | — | — |
| registered_buffer_select.test | LINK | 0.155727 | 0.342631 | 0.423181 | — | — | — |
| signal_set.test | RUN | 0.526374 | 2.966617 | 2.276540 | 0.001695 | 0.001688 | 0.001343 |
| signal_set_select.test | RUN | 0.547761 | 3.092892 | 2.488100 | 0.001375 | 0.001624 | 0.001436 |
| signal_set_base.test | LINK | 0.123537 | 0.261660 | 0.316123 | — | — | — |
| signal_set_base_select.test | LINK | 0.125380 | 0.264284 | 0.311292 | — | — | — |
| socket_base.test | RUN | 0.641478 | 4.430483 | 3.448356 | 0.001364 | 0.001758 | 0.001476 |
| socket_base_select.test | RUN | 0.652973 | 4.300770 | 3.468169 | 0.001468 | 0.001738 | 0.001390 |
| spawn.test | RUN | 1.134587 | 7.308836 | 6.005299 | 0.001865 | 0.002018 | 0.001594 |
| spawn_select.test | RUN | 1.153059 | 7.303560 | 5.975603 | 0.001581 | 0.001908 | 0.001692 |
| static_thread_pool.test | RUN | 0.284591 | 0.654210 | 0.771496 | 0.001300 | 0.001428 | 0.001326 |
| static_thread_pool_select.test | RUN | 0.299498 | 0.706841 | 0.997507 | 0.001298 | 0.001565 | 0.001200 |
| steady_timer.test | LINK | 0.320112 | 0.751187 | 1.090785 | — | — | — |
| steady_timer_select.test | LINK | 0.327535 | 0.777079 | 1.109022 | — | — | — |
| strand.test | RUN | 0.701338 | 4.115115 | 3.554975 | 0.001995 | 0.002299 | 0.002036 |
| strand_select.test | RUN | 0.715177 | 4.049355 | 3.493648 | 0.001540 | 0.002224 | 0.002118 |
| stream_file.test | LINK | 0.300034 | 0.688413 | 0.818493 | — | — | — |
| stream_file_select.test | LINK | 0.312453 | 0.735600 | 1.004878 | — | — | — |
| streambuf.test | RUN | 0.186996 | 0.575225 | 0.554887 | 0.000943 | 0.001518 | 0.001128 |
| streambuf_select.test | RUN | 0.181854 | 0.400590 | 0.469750 | 0.000946 | 0.001103 | 0.001226 |
| system_timer.test | LINK | 0.455931 | 2.614183 | 2.149010 | — | — | — |
| system_timer_select.test | LINK | 0.462461 | 2.556528 | 2.041335 | — | — | — |
| system_context.test | LINK | 0.194251 | 0.437572 | 0.472988 | — | — | — |
| system_context_select.test | LINK | 0.204001 | 0.471989 | 0.597854 | — | — | — |
| system_executor.test | LINK | 0.264417 | 1.474806 | 0.970676 | — | — | — |
| system_executor_select.test | LINK | 0.274787 | 1.442459 | 1.069106 | — | — | — |
| this_coro.test | LINK | 0.072667 | 0.164137 | 0.186085 | — | — | — |
| this_coro_select.test | LINK | 0.073909 | 0.162080 | 0.187231 | — | — | — |
| thread_pool.test | RUN | 0.319210 | 1.888346 | 1.265879 | 0.001714 | 0.001900 | 0.001688 |
| thread_pool_select.test | RUN | 0.327872 | 1.915829 | 1.368774 | 0.001655 | 0.001773 | 0.001565 |
| time_traits.test | LINK | 0.163464 | 0.345564 | 0.381556 | — | — | — |
| time_traits_select.test | LINK | 0.165987 | 0.348224 | 0.383840 | — | — | — |
| ts_buffer.test | LINK | 0.159518 | 0.531866 | 0.403839 | — | — | — |
| ts_buffer_select.test | LINK | 0.159097 | 0.578641 | 0.404501 | — | — | — |
| ts_executor.test | LINK | 0.226046 | 0.807522 | 0.646189 | — | — | — |
| ts_executor_select.test | LINK | 0.234202 | 0.858067 | 0.782120 | — | — | — |
| ts_internet.test | LINK | 0.246595 | 0.879279 | 1.017079 | — | — | — |
| ts_internet_select.test | LINK | 0.251775 | 0.914123 | 1.267720 | — | — | — |
| ts_io_context.test | LINK | 0.199518 | 0.668962 | 0.649496 | — | — | — |
| ts_io_context_select.test | LINK | 0.207435 | 0.726530 | 0.979445 | — | — | — |
| ts_net.test | LINK | 0.309480 | 1.051613 | 1.570391 | — | — | — |
| ts_net_select.test | LINK | 0.344375 | 1.083994 | 1.611660 | — | — | — |
| ts_netfwd.test | LINK | 0.292727 | 1.048942 | 1.576558 | — | — | — |
| ts_netfwd_select.test | LINK | 0.300423 | 1.091928 | 1.598862 | — | — | — |
| ts_socket.test | LINK | 0.242195 | 0.824165 | 1.191103 | — | — | — |
| ts_socket_select.test | LINK | 0.245593 | 0.853795 | 1.220717 | — | — | — |
| ts_timer.test | LINK | 0.214539 | 0.732480 | 1.034626 | — | — | — |
| ts_timer_select.test | LINK | 0.218240 | 0.762222 | 1.069000 | — | — | — |
| use_awaitable.test | LINK | 0.072263 | 0.236293 | 0.289370 | — | — | — |
| use_awaitable_select.test | LINK | 0.070475 | 0.243163 | 0.290348 | — | — | — |
| wait_traits.test | LINK | 0.071328 | 0.244378 | 0.289632 | — | — | — |
| wait_traits_select.test | LINK | 0.071349 | 0.244733 | 0.287045 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.071023 | 0.242049 | 0.289843 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.073423 | 0.241345 | 0.289648 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.071673 | 0.243184 | 0.287408 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.071712 | 0.243910 | 0.290081 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.071924 | 0.242730 | 0.291717 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.072866 | 0.247280 | 0.291353 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.072220 | 0.243325 | 0.293024 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.072093 | 0.240865 | 0.291200 | — | — | — |
| windows_object_handle.test | LINK | 0.200811 | 0.679248 | 0.798542 | — | — | — |
| windows_object_handle_select.test | LINK | 0.208284 | 0.715590 | 0.971674 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.207976 | 0.714356 | 0.873837 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.217826 | 0.759642 | 1.059358 | — | — | — |
| windows_random_access_handle.test | LINK | 0.200430 | 0.677374 | 0.787824 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.208861 | 0.711813 | 0.998739 | — | — | — |
| windows_stream_handle.test | LINK | 0.199968 | 0.673332 | 0.784815 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.208781 | 0.717494 | 0.994178 | — | — | — |
| writable_pipe.test | LINK | 0.381866 | 3.032466 | 2.560019 | — | — | — |
| writable_pipe_select.test | LINK | 0.461621 | 3.148505 | 2.660270 | — | — | — |
| write.test | RUN | 1.700808 | 15.716967 | 13.982560 | 0.001863 | 0.002012 | 0.002168 |
| write_select.test | RUN | 1.718726 | 15.773247 | 14.097301 | 0.001736 | 0.001990 | 0.001854 |
| write_at.test | RUN | 1.741142 | 21.346101 | 17.945473 | 0.001844 | 0.001638 | 0.001946 |
| write_at_select.test | RUN | 1.759541 | 21.382989 | 18.063831 | 0.002071 | 0.002214 | 0.002271 |
| any_executor.test | RUN | 0.684651 | 7.160497 | 5.758018 | 0.002268 | 0.001926 | 0.001740 |
| blocking.test | RUN | 1.481656 | 9.106192 | 11.592580 | 0.003502 | 0.003288 | 0.003433 |
| blocking_adaptation.test | RUN | 0.746444 | 3.847646 | 5.210018 | 0.002119 | 0.001879 | 0.002212 |
| context_as.test | RUN | 0.435772 | 2.666711 | 1.774315 | 0.001456 | 0.001756 | 0.001540 |
| executor.test | RUN | 0.109840 | 0.243965 | 0.322555 | 0.001293 | 0.001416 | 0.001340 |
| inline_exception_handling.test | RUN | 1.367006 | 8.308080 | 11.484225 | 0.002431 | 0.002392 | 0.002466 |
| invocable_archetype.test | RUN | 0.109824 | 0.248704 | 0.300183 | 0.001476 | 0.001452 | 0.001449 |
| mapping.test | RUN | 1.489101 | 8.594429 | 11.508912 | 0.002434 | 0.002416 | 0.002485 |
| outstanding_work.test | RUN | 0.686068 | 3.738255 | 4.943174 | 0.002106 | 0.002278 | 0.002120 |
| prefer_only.test | RUN | 0.224102 | 1.467888 | 1.106086 | 0.001314 | 0.001406 | 0.001448 |
| relationship.test | RUN | 0.572039 | 3.205210 | 4.387818 | 0.001573 | 0.001678 | 0.001566 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.000×, 1.003× | 0.999× |
| clang | 0.992× | 0.992×, 0.993× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 3 | 0.001237s | 0.001283s | 0.001294s | byte equality observed |
| any_completion_executor_select.test | 4 | 0.001262s | 0.001295s | 0.001228s | byte equality observed |
| any_completion_handler.test | 10 | 0.001056s | 0.001049s | 0.001043s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001039s | 0.001048s | 0.001045s | byte equality observed |
| any_io_executor.test | 8 | 0.001224s | 0.001232s | 0.001231s | byte equality observed |
| any_io_executor_select.test | 6 | 0.001246s | 0.001250s | 0.001223s | byte equality observed |
| append.test | 10 | 0.001008s | 0.001008s | 0.000999s | byte equality observed |
| append_select.test | 8 | 0.000995s | 0.000985s | 0.000992s | byte equality observed |
| as_tuple.test | 9 | 0.001060s | 0.001060s | 0.001068s | byte equality observed |
| as_tuple_select.test | 10 | 0.000993s | 0.000998s | 0.000991s | byte equality observed |
| bind_allocator.test | 1 | 0.001533s | 0.001511s | 0.001497s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001188s | 0.001237s | 0.001246s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000929s | 0.000910s | 0.000915s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000823s | 0.000825s | 0.000829s | byte equality observed |
| bind_executor.test | 1 | 0.001583s | 0.001553s | 0.001582s | byte equality observed |
| bind_executor_select.test | 1 | 0.001808s | 0.001802s | 0.001769s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000908s | 0.000935s | 0.000923s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000879s | 0.000903s | 0.000887s | byte equality observed |
| buffer.test | 10 | 0.000835s | 0.000835s | 0.000818s | byte equality observed |
| buffer_select.test | 10 | 0.000843s | 0.000819s | 0.000829s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001040s | 0.001024s | 0.001028s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001033s | 0.001044s | 0.001024s | byte equality observed |
| buffered_stream.test | 10 | 0.001045s | 0.001045s | 0.001040s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001017s | 0.001046s | 0.001052s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001029s | 0.001033s | 0.001028s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.000996s | 0.001011s | 0.001029s | byte equality observed |
| buffers_iterator.test | 10 | 0.000827s | 0.000821s | 0.000810s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000777s | 0.000776s | 0.000789s | byte equality observed |
| cancel_after.test | 1 | 0.003502s | 0.003397s | 0.003394s | byte equality observed |
| cancel_after_select.test | 1 | 0.002985s | 0.002804s | 0.002836s | byte equality observed |
| cancel_at.test | 1 | 0.003580s | 0.003704s | 0.003673s | byte equality observed |
| cancel_at_select.test | 1 | 0.003593s | 0.003600s | 0.003477s | byte equality observed |
| co_composed.test | 10 | 0.000880s | 0.000875s | 0.000892s | byte equality observed |
| co_composed_select.test | 10 | 0.000808s | 0.000791s | 0.000798s | byte equality observed |
| compose.test | 1 | 0.001595s | 0.001505s | 0.001550s | byte equality observed |
| compose_select.test | 1 | 0.001305s | 0.001240s | 0.001247s | byte equality observed |
| composed.test | 1 | 0.001934s | 0.001853s | 0.001936s | byte equality observed |
| composed_select.test | 1 | 0.001411s | 0.001390s | 0.001362s | byte equality observed |
| config.test | 10 | 0.000937s | 0.000938s | 0.000928s | byte equality observed |
| config_select.test | 10 | 0.000900s | 0.000902s | 0.000926s | byte equality observed |
| connect_pipe.test | 10 | 0.000911s | 0.000899s | 0.000916s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000892s | 0.000880s | 0.000906s | byte equality observed |
| consign.test | 10 | 0.000893s | 0.000870s | 0.000907s | byte equality observed |
| consign_select.test | 10 | 0.000838s | 0.000839s | 0.000850s | byte equality observed |
| deadline_timer.test | 1 | 0.002264s | 0.002263s | 0.002298s | byte equality observed |
| deadline_timer_select.test | 1 | 0.001969s | 0.002026s | 0.002024s | byte equality observed |
| deferred.test | 10 | 0.000834s | 0.000822s | 0.000818s | byte equality observed |
| deferred_select.test | 10 | 0.000743s | 0.000754s | 0.000760s | byte equality observed |
| disposition.test | 10 | 0.000795s | 0.000801s | 0.000793s | byte equality observed |
| disposition_select.test | 10 | 0.000789s | 0.000814s | 0.000811s | byte equality observed |
| error.test | 10 | 0.000766s | 0.000769s | 0.000782s | byte equality observed |
| error_select.test | 10 | 0.000773s | 0.000775s | 0.000772s | byte equality observed |
| inline_executor.test | 10 | 0.000789s | 0.000775s | 0.000775s | byte equality observed |
| inline_executor_select.test | 10 | 0.000785s | 0.000785s | 0.000772s | byte equality observed |
| inline_or_executor.test | 10 | 0.000789s | 0.000794s | 0.000793s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000798s | 0.000801s | 0.000775s | byte equality observed |
| io_context.test | 1 | 0.001833s | 0.001762s | 0.001826s | byte equality observed |
| io_context_select.test | 1 | 0.002168s | 0.002191s | 0.002197s | byte equality observed |
| io_context_strand.test | 1 | 0.002129s | 0.002137s | 0.002208s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001821s | 0.001798s | 0.001837s | byte equality observed |
| ip_host_name.test | 10 | 0.000857s | 0.000861s | 0.000851s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000773s | 0.000775s | 0.000766s | byte equality observed |
| ip_icmp.test | 10 | 0.000797s | 0.000794s | 0.000775s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000791s | 0.000820s | 0.000780s | byte equality observed |
| ip_multicast.test | 10 | 0.000860s | 0.000856s | 0.000853s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000840s | 0.000836s | 0.000831s | byte equality observed |
| ip_tcp.test | 10 | 0.001060s | 0.001055s | 0.001055s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001031s | 0.001021s | 0.001015s | byte equality observed |
| ip_udp.test | 10 | 0.000872s | 0.000857s | 0.000857s | byte equality observed |
| ip_udp_select.test | 10 | 0.000863s | 0.000867s | 0.000846s | byte equality observed |
| ip_unicast.test | 10 | 0.000842s | 0.000810s | 0.000824s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000823s | 0.000811s | 0.000812s | byte equality observed |
| ip_v6_only.test | 10 | 0.000829s | 0.000821s | 0.000831s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000822s | 0.000817s | 0.000806s | byte equality observed |
| is_read_buffered.test | 10 | 0.000773s | 0.000737s | 0.000766s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000773s | 0.000738s | 0.000759s | byte equality observed |
| is_write_buffered.test | 10 | 0.000764s | 0.000739s | 0.000751s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000765s | 0.000750s | 0.000759s | byte equality observed |
| prepend.test | 10 | 0.000823s | 0.000840s | 0.000813s | byte equality observed |
| prepend_select.test | 10 | 0.000803s | 0.000830s | 0.000799s | byte equality observed |
| read.test | 10 | 0.001114s | 0.001166s | 0.001073s | byte equality observed |
| read_at.test | 10 | 0.001325s | 0.001446s | 0.001333s | byte equality observed |
| read_at_select.test | 10 | 0.001334s | 0.001457s | 0.001322s | byte equality observed |
| read_select.test | 10 | 0.001118s | 0.001201s | 0.001085s | byte equality observed |
| read_until.test | 10 | 0.000928s | 0.000973s | 0.000901s | byte equality observed |
| read_until_select.test | 10 | 0.000937s | 0.000968s | 0.000896s | byte equality observed |
| recycling_allocator.test | 10 | 0.000832s | 0.000862s | 0.000787s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000824s | 0.000830s | 0.000811s | byte equality observed |
| signal_set.test | 10 | 0.000839s | 0.000841s | 0.000840s | byte equality observed |
| signal_set_select.test | 10 | 0.000863s | 0.000843s | 0.000839s | byte equality observed |
| socket_base.test | 10 | 0.000933s | 0.000922s | 0.000938s | byte equality observed |
| socket_base_select.test | 10 | 0.000906s | 0.000934s | 0.000915s | byte equality observed |
| spawn.test | 10 | 0.000997s | 0.001002s | 0.000991s | byte equality observed |
| spawn_select.test | 10 | 0.000994s | 0.000997s | 0.000991s | byte equality observed |
| static_thread_pool.test | 10 | 0.000815s | 0.000816s | 0.000825s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000815s | 0.000790s | 0.000795s | byte equality observed |
| strand.test | 1 | 0.001748s | 0.001805s | 0.001785s | byte equality observed |
| strand_select.test | 1 | 0.001464s | 0.001473s | 0.001639s | byte equality observed |
| streambuf.test | 10 | 0.000888s | 0.000911s | 0.000864s | byte equality observed |
| streambuf_select.test | 10 | 0.000876s | 0.000867s | 0.000867s | byte equality observed |
| thread_pool.test | 10 | 0.001596s | 0.001614s | 0.001548s | byte equality observed |
| thread_pool_select.test | 10 | 0.001610s | 0.001599s | 0.001558s | byte equality observed |
| write.test | 10 | 0.001209s | 0.001188s | 0.001210s | byte equality observed |
| write_at.test | 10 | 0.001362s | 0.001326s | 0.001332s | byte equality observed |
| write_at_select.test | 10 | 0.001317s | 0.001304s | 0.001286s | byte equality observed |
| write_select.test | 10 | 0.001194s | 0.001174s | 0.001201s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
