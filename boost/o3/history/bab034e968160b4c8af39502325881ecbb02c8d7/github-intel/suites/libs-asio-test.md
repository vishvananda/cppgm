# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.532506 | 3.571025 | 3.621885 | 0.001755 | 0.001782 | 0.003066 |
| any_completion_executor_select.test | RUN | 0.537470 | 3.608822 | 4.146375 | 0.001663 | 0.001856 | 0.003129 |
| any_completion_handler.test | RUN | 0.608136 | 3.253648 | 3.839314 | 0.001364 | 0.001139 | 0.004121 |
| any_completion_handler_select.test | RUN | 0.607414 | 3.329652 | 4.144025 | 0.001410 | 0.001719 | 0.001949 |
| any_io_executor.test | RUN | 0.555970 | 3.885208 | 4.434235 | 0.001888 | 0.001660 | 0.002939 |
| any_io_executor_select.test | RUN | 0.571496 | 3.763202 | 3.914297 | 0.001601 | 0.002013 | 0.002968 |
| append.test | RUN | 0.514125 | 3.017837 | 2.792997 | 0.001265 | 0.002024 | 0.003045 |
| append_select.test | RUN | 0.524073 | 3.115135 | 2.785082 | 0.001378 | 0.001585 | 0.003142 |
| as_tuple.test | RUN | 0.668001 | 3.713709 | 4.142269 | 0.001381 | 0.001303 | 0.001832 |
| as_tuple_select.test | RUN | 0.681618 | 3.621672 | 4.053805 | 0.001401 | 0.001516 | 0.002338 |
| associated_allocator.test | LINK | 0.128049 | 0.301699 | 0.408283 | — | — | — |
| associated_allocator_select.test | LINK | 0.129158 | 0.297664 | 0.427345 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.145913 | 0.326427 | 0.436121 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.148966 | 0.318455 | 0.502863 | — | — | — |
| associated_executor.test | LINK | 0.209589 | 0.560353 | 0.783403 | — | — | — |
| associated_executor_select.test | LINK | 0.203749 | 0.556045 | 0.724540 | — | — | — |
| associated_immediate_executor.test | LINK | 0.187582 | 0.521392 | 0.671042 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.186364 | 0.521042 | 0.665683 | — | — | — |
| associator.test | LINK | 0.102835 | 0.250392 | 0.328974 | — | — | — |
| associator_select.test | LINK | 0.102262 | 0.250112 | 0.341266 | — | — | — |
| awaitable.test | LINK | 0.103354 | 0.248637 | 0.402815 | — | — | — |
| awaitable_select.test | LINK | 0.102402 | 0.248236 | 0.373630 | — | — | — |
| basic_datagram_socket.test | LINK | 0.326249 | 0.799590 | 1.378685 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.333044 | 0.834184 | 1.417777 | — | — | — |
| basic_deadline_timer.test | LINK | 0.384945 | 0.938344 | 1.530076 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.392917 | 0.951416 | 1.546696 | — | — | — |
| basic_file.test | LINK | 0.104845 | 0.241567 | 0.351437 | — | — | — |
| basic_file_select.test | LINK | 0.105485 | 0.248449 | 0.349641 | — | — | — |
| basic_random_access_file.test | LINK | 0.105387 | 0.255267 | 0.425122 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.104678 | 0.255429 | 0.407497 | — | — | — |
| basic_raw_socket.test | LINK | 0.325606 | 0.812831 | 1.546789 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.327751 | 0.830134 | 1.630218 | — | — | — |
| basic_readable_pipe.test | LINK | 0.311858 | 0.772086 | 1.406131 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.327066 | 0.818088 | 1.683109 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.328369 | 0.787281 | 1.617096 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.330471 | 0.812437 | 1.654904 | — | — | — |
| basic_signal_set.test | LINK | 0.299808 | 0.736205 | 1.280516 | — | — | — |
| basic_signal_set_select.test | LINK | 0.313483 | 0.789232 | 1.579751 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.328950 | 0.807518 | 1.619491 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.330700 | 0.837736 | 1.658321 | — | — | — |
| basic_stream_file.test | LINK | 0.103060 | 0.251353 | 0.406114 | — | — | — |
| basic_stream_file_select.test | LINK | 0.102119 | 0.256059 | 0.394232 | — | — | — |
| basic_stream_socket.test | LINK | 0.327587 | 1.439991 | 1.666224 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.329247 | 2.048351 | 1.794398 | — | — | — |
| basic_streambuf.test | LINK | 0.156762 | 0.825965 | 0.657562 | — | — | — |
| basic_streambuf_select.test | LINK | 0.155460 | 1.049544 | 0.653680 | — | — | — |
| basic_waitable_timer.test | LINK | 0.310347 | 0.895243 | 1.627013 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.309437 | 0.823431 | 1.644408 | — | — | — |
| basic_writable_pipe.test | LINK | 0.311580 | 0.803725 | 1.530323 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.324686 | 0.807237 | 1.938234 | — | — | — |
| bind_allocator.test | RUN | 0.554386 | 3.040140 | 3.796810 | 0.001773 | 0.001810 | 0.005553 |
| bind_allocator_select.test | RUN | 0.564492 | 3.104965 | 3.822607 | 0.001701 | 0.001488 | 0.003870 |
| bind_cancellation_slot.test | RUN | 0.572141 | 3.135736 | 3.857727 | 0.000965 | 0.001079 | 0.002256 |
| bind_cancellation_slot_select.test | RUN | 0.582302 | 3.093110 | 3.701744 | 0.000922 | 0.001139 | 0.002716 |
| bind_executor.test | RUN | 0.382853 | 2.139310 | 2.395152 | 0.001649 | 0.002164 | 0.003452 |
| bind_executor_select.test | RUN | 0.390222 | 2.163633 | 2.423683 | 0.001418 | 0.002826 | 0.003970 |
| bind_immediate_executor.test | RUN | 0.287859 | 2.101073 | 1.451093 | 0.000958 | 0.001232 | 0.002153 |
| bind_immediate_executor_select.test | RUN | 0.294153 | 1.983708 | 1.599351 | 0.000941 | 0.001214 | 0.002271 |
| buffer.test | RUN | 0.172156 | 0.716029 | 0.795398 | 0.000964 | 0.000961 | 0.002250 |
| buffer_select.test | RUN | 0.170070 | 0.716206 | 0.796686 | 0.000932 | 0.000967 | 0.002457 |
| buffer_registration.test | LINK | 0.131422 | 0.347590 | 0.475374 | — | — | — |
| buffer_registration_select.test | LINK | 0.132637 | 0.347338 | 0.464248 | — | — | — |
| buffered_read_stream.test | RUN | 0.674298 | 4.958422 | 5.511035 | 0.001230 | 0.001709 | 0.003717 |
| buffered_read_stream_select.test | RUN | 0.684790 | 5.078839 | 5.212010 | 0.001180 | 0.001784 | 0.005137 |
| buffered_stream.test | RUN | 0.961957 | 7.536465 | 9.340908 | 0.001772 | 0.001777 | 0.004296 |
| buffered_stream_select.test | RUN | 1.010887 | 7.573697 | 8.897513 | 0.001729 | 0.001758 | 0.003015 |
| buffered_write_stream.test | RUN | 1.334164 | 6.478159 | 8.094726 | 0.013364 | 0.002141 | 0.004222 |
| buffered_write_stream_select.test | RUN | 1.420601 | 6.514166 | 7.749466 | 0.010238 | 0.001746 | 0.003061 |
| buffers_iterator.test | RUN | 0.325979 | 0.556586 | 1.103414 | 0.009552 | 0.001218 | 0.003544 |
| buffers_iterator_select.test | RUN | 0.322965 | 0.560107 | 1.110415 | 0.006851 | 0.001286 | 0.002300 |
| cancel_after.test | RUN | 2.034978 | 5.126708 | 6.128534 | 0.003456 | 0.012364 | 0.010228 |
| cancel_after_select.test | RUN | 1.674784 | 5.064752 | 6.103058 | 0.003252 | 0.009328 | 0.011107 |
| cancel_at.test | RUN | 1.073682 | 4.280316 | 5.840989 | 0.002956 | 0.008308 | 0.008691 |
| cancel_at_select.test | RUN | 1.071457 | 4.234879 | 5.760317 | 0.002757 | 0.007990 | 0.009866 |
| cancellation_signal.test | LINK | 0.098914 | 0.253535 | 0.320573 | — | — | — |
| cancellation_signal_select.test | LINK | 0.126887 | 0.209768 | 0.310309 | — | — | — |
| cancellation_state.test | LINK | 0.138208 | 0.208100 | 0.311562 | — | — | — |
| cancellation_state_select.test | LINK | 0.142618 | 0.210277 | 0.311629 | — | — | — |
| cancellation_type.test | LINK | 0.106461 | 0.163898 | 0.358102 | — | — | — |
| cancellation_type_select.test | LINK | 0.107719 | 0.175475 | 0.395207 | — | — | — |
| co_composed.test | RUN | 0.106048 | 0.162548 | 0.417923 | 0.001198 | 0.000962 | 0.002695 |
| co_composed_select.test | RUN | 0.106582 | 0.163828 | 0.418010 | 0.001258 | 0.000943 | 0.002520 |
| co_spawn.test | LINK | 0.104537 | 0.162536 | 0.442989 | — | — | — |
| co_spawn_select.test | LINK | 0.104985 | 0.161717 | 0.418090 | — | — | — |
| completion_condition.test | LINK | 0.134975 | 0.347463 | 0.579008 | — | — | — |
| completion_condition_select.test | LINK | 0.138812 | 0.380561 | 0.574269 | — | — | — |
| compose.test | RUN | 0.697799 | 3.849245 | 4.644560 | 0.001986 | 0.002118 | 0.003173 |
| compose_select.test | RUN | 0.701197 | 3.821748 | 4.596763 | 0.001794 | 0.002112 | 0.003954 |
| composed.test | RUN | 0.675017 | 3.807821 | 4.561184 | 0.001489 | 0.001655 | 0.003322 |
| composed_select.test | RUN | 0.661104 | 3.735715 | 4.603330 | 0.001400 | 0.001771 | 0.002952 |
| config.test | RUN | 0.318427 | 2.473199 | 1.953855 | 0.001456 | 0.001657 | 0.002962 |
| config_select.test | RUN | 0.380029 | 2.640354 | 2.236879 | 0.001486 | 0.001425 | 0.004338 |
| connect.test | LINK | 1.107321 | 8.302568 | 10.195803 | — | — | — |
| connect_select.test | LINK | 1.128678 | 8.338545 | 10.107638 | — | — | — |
| connect_pipe.test | RUN | 0.587533 | 3.136711 | 3.571641 | 0.001353 | 0.001765 | 0.004420 |
| connect_pipe_select.test | RUN | 0.611552 | 3.243338 | 3.881280 | 0.001489 | 0.001708 | 0.004760 |
| consign.test | RUN | 0.512500 | 3.028818 | 3.563505 | 0.001374 | 0.002632 | 0.003490 |
| consign_select.test | RUN | 0.524104 | 3.108647 | 3.495890 | 0.001278 | 0.001705 | 0.004156 |
| coroutine.test | LINK | 0.110463 | 0.286287 | 0.487354 | — | — | — |
| coroutine_select.test | LINK | 0.107351 | 0.288238 | 0.477596 | — | — | — |
| deadline_timer.test | RUN | 0.760982 | 4.056804 | 4.906619 | 0.002498 | 0.003232 | 0.010635 |
| deadline_timer_select.test | RUN | 0.745111 | 3.978619 | 4.885769 | 0.002119 | 0.003194 | 0.007194 |
| deferred.test | RUN | 0.117470 | 0.265166 | 0.479070 | 0.001239 | 0.001285 | 0.004034 |
| deferred_select.test | RUN | 0.113040 | 0.284582 | 0.508299 | 0.001257 | 0.001389 | 0.003309 |
| detached.test | LINK | 0.131878 | 0.305770 | 0.583950 | — | — | — |
| detached_select.test | LINK | 0.137797 | 0.316664 | 0.530915 | — | — | — |
| disposition.test | RUN | 0.137896 | 0.748491 | 0.889790 | 0.001019 | 0.001585 | 0.003610 |
| disposition_select.test | RUN | 0.127832 | 0.737333 | 0.919339 | 0.000953 | 0.001580 | 0.003276 |
| error.test | RUN | 0.117681 | 0.700949 | 0.825824 | 0.000979 | 0.001441 | 0.003709 |
| error_select.test | RUN | 0.117577 | 0.699759 | 0.813225 | 0.000934 | 0.001540 | 0.002961 |
| file_base.test | LINK | 0.143685 | 0.568579 | 0.912043 | — | — | — |
| file_base_select.test | LINK | 0.144580 | 0.552637 | 0.612637 | — | — | — |
| fwd_first.test | LINK | 0.330326 | 0.991879 | 1.661395 | — | — | — |
| fwd_last.test | LINK | 0.330878 | 0.810604 | 2.202701 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.124517 | 0.329166 | 1.200303 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.124572 | 0.328567 | 0.588902 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.558541 | 3.086841 | 3.439619 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.556447 | 3.164058 | 3.405355 | — | — | — |
| generic_raw_protocol.test | LINK | 0.557753 | 3.112289 | 3.615700 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.556859 | 3.199469 | 3.642937 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.479708 | 2.605600 | 2.816187 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.480878 | 2.624848 | 2.662119 | — | — | — |
| generic_stream_protocol.test | LINK | 0.521206 | 2.810199 | 3.027287 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.514045 | 2.874610 | 2.993544 | — | — | — |
| high_resolution_timer.test | LINK | 0.210980 | 0.491603 | 0.907204 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.214310 | 0.502971 | 0.957882 | — | — | — |
| immediate.test | LINK | 0.144262 | 0.373065 | 0.590541 | — | — | — |
| immediate_select.test | LINK | 0.146507 | 0.379871 | 0.606371 | — | — | — |
| inline_executor.test | RUN | 0.178854 | 0.596839 | 0.851605 | 0.001014 | 0.001052 | 0.002388 |
| inline_executor_select.test | RUN | 0.181206 | 0.594385 | 0.863913 | 0.000917 | 0.001114 | 0.003610 |
| inline_or_executor.test | RUN | 0.297928 | 1.804369 | 1.673110 | 0.000987 | 0.001034 | 0.005005 |
| inline_or_executor_select.test | RUN | 0.306937 | 1.851367 | 1.795130 | 0.000897 | 0.001027 | 0.002480 |
| io_context.test | RUN | 0.446353 | 2.778371 | 2.972085 | 0.001971 | 0.002057 | 0.006798 |
| io_context_select.test | RUN | 0.447531 | 2.745288 | 3.061289 | 0.001826 | 0.002116 | 0.005192 |
| io_context_strand.test | RUN | 0.438443 | 2.333711 | 4.432252 | 0.001810 | 0.001940 | 0.006637 |
| io_context_strand_select.test | RUN | 0.432123 | 2.303719 | 4.917903 | 0.001718 | 0.001960 | 0.008952 |
| ip_address.test | LINK | 0.149804 | 0.551728 | 1.199389 | — | — | — |
| ip_address_select.test | LINK | 0.173555 | 0.539561 | 1.192326 | — | — | — |
| ip_address_v4.test | LINK | 0.157653 | 0.558280 | 1.333322 | — | — | — |
| ip_address_v4_select.test | LINK | 0.155611 | 0.555193 | 1.323678 | — | — | — |
| ip_address_v6.test | LINK | 0.179196 | 0.739403 | 1.720877 | — | — | — |
| ip_address_v6_select.test | LINK | 0.179793 | 0.734509 | 1.367533 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.134546 | 0.346127 | 0.773498 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.130992 | 0.342625 | 0.762032 | — | — | — |
| ip_basic_resolver.test | LINK | 0.216769 | 0.498147 | 1.109771 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.221626 | 0.510620 | 1.140520 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.071311 | 0.162573 | 0.291895 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.073296 | 0.164077 | 0.286010 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.128531 | 0.356190 | 0.661311 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.132981 | 0.513909 | 0.714409 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.124997 | 0.510185 | 0.703416 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.126710 | 0.495006 | 0.682284 | — | — | — |
| ip_host_name.test | RUN | 0.134203 | 0.678417 | 0.721333 | 0.000947 | 0.001427 | 0.002874 |
| ip_host_name_select.test | RUN | 0.136961 | 0.664348 | 0.716948 | 0.000924 | 0.001493 | 0.002522 |
| ip_icmp.test | RUN | 0.705197 | 6.598271 | 8.139208 | 0.000967 | 0.001432 | 0.001834 |
| ip_icmp_select.test | RUN | 0.706430 | 6.710308 | 7.723683 | 0.001084 | 0.001409 | 0.002420 |
| ip_multicast.test | RUN | 0.389417 | 3.219027 | 4.510092 | 0.001096 | 0.001672 | 0.004393 |
| ip_multicast_select.test | RUN | 0.395923 | 3.225735 | 4.768138 | 0.001035 | 0.001683 | 0.004993 |
| ip_resolver_query_base.test | LINK | 0.084225 | 0.268128 | 0.601167 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.082279 | 0.270189 | 0.511141 | — | — | — |
| ip_tcp.test | RUN | 1.048444 | 10.121781 | 12.103794 | 0.001320 | 0.001916 | 0.004102 |
| ip_tcp_select.test | RUN | 1.053487 | 10.417731 | 11.872733 | 0.001278 | 0.002028 | 0.004074 |
| ip_udp.test | RUN | 0.746471 | 7.219777 | 8.173585 | 0.001157 | 0.001568 | 0.004332 |
| ip_udp_select.test | RUN | 0.742876 | 7.468643 | 7.895665 | 0.001102 | 0.001444 | 0.003178 |
| ip_unicast.test | RUN | 0.360821 | 2.922204 | 3.549648 | 0.001057 | 0.001641 | 0.005670 |
| ip_unicast_select.test | RUN | 0.363340 | 2.905823 | 3.567322 | 0.001086 | 0.001224 | 0.002821 |
| ip_v6_only.test | RUN | 0.374705 | 3.006394 | 3.676350 | 0.001051 | 0.001750 | 0.003908 |
| ip_v6_only_select.test | RUN | 0.379881 | 3.109310 | 3.607171 | 0.001099 | 0.001436 | 0.003734 |
| is_read_buffered.test | RUN | 0.251847 | 0.894942 | 1.898293 | 0.000949 | 0.001319 | 0.004717 |
| is_read_buffered_select.test | RUN | 0.256004 | 0.910360 | 1.973744 | 0.000937 | 0.001434 | 0.003646 |
| is_write_buffered.test | RUN | 0.250712 | 0.893520 | 1.979949 | 0.000945 | 0.001326 | 0.002133 |
| is_write_buffered_select.test | RUN | 0.254469 | 0.921398 | 2.047220 | 0.000947 | 0.001216 | 0.004096 |
| local_basic_endpoint.test | LINK | 0.125198 | 0.493176 | 0.949922 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.125980 | 0.509091 | 0.945463 | — | — | — |
| local_connect_pair.test | LINK | 0.351547 | 3.003842 | 4.098450 | — | — | — |
| local_connect_pair_select.test | LINK | 0.355379 | 2.938756 | 4.044239 | — | — | — |
| local_datagram_protocol.test | LINK | 0.481971 | 3.964017 | 5.727895 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.489565 | 3.982181 | 5.543292 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.487351 | 3.939039 | 4.859158 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.490558 | 3.998237 | 4.812064 | — | — | — |
| local_stream_protocol.test | LINK | 0.454116 | 3.714860 | 4.731921 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.465902 | 3.729351 | 4.624622 | — | — | — |
| placeholders.test | LINK | 0.079687 | 0.271571 | 0.492376 | — | — | — |
| placeholders_select.test | LINK | 0.080055 | 0.267216 | 0.481896 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.225433 | 0.761692 | 1.399857 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.230955 | 0.801450 | 1.692140 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.220153 | 0.765355 | 1.513241 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.231511 | 0.807802 | 1.870688 | — | — | — |
| posix_descriptor_base.test | LINK | 0.085788 | 0.273863 | 0.540257 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.092700 | 0.281218 | 0.531248 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.476720 | 3.764838 | 4.658433 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.533736 | 3.773590 | 4.693203 | — | — | — |
| prepend.test | RUN | 0.516520 | 3.045110 | 3.591985 | 0.001590 | 0.001557 | 0.003409 |
| prepend_select.test | RUN | 0.534394 | 3.080942 | 3.552596 | 0.001356 | 0.001377 | 0.003021 |
| random_access_file.test | LINK | 0.298070 | 0.689260 | 1.182086 | — | — | — |
| random_access_file_select.test | LINK | 0.309240 | 0.719097 | 1.451038 | — | — | — |
| read.test | RUN | 1.702336 | 20.266921 | 22.074424 | 0.001742 | 0.001984 | 0.004237 |
| read_select.test | RUN | 1.731494 | 19.963900 | 22.696815 | 0.001726 | 0.001952 | 0.006414 |
| read_at.test | RUN | 1.716491 | 27.519694 | 34.326465 | 0.002130 | 0.002527 | 0.003893 |
| read_at_select.test | RUN | 1.730821 | 27.234620 | 34.534508 | 0.001928 | 0.002412 | 0.005520 |
| read_until.test | RUN | 0.885406 | 7.684941 | 8.196847 | 0.001377 | 0.001327 | 0.003912 |
| read_until_select.test | RUN | 0.903846 | 7.692318 | 8.435744 | 0.001389 | 0.001349 | 0.004308 |
| readable_pipe.test | LINK | 0.545271 | 3.106755 | 3.420566 | — | — | — |
| readable_pipe_select.test | LINK | 0.561162 | 3.260815 | 3.660335 | — | — | — |
| recycling_allocator.test | RUN | 0.162446 | 0.437878 | 0.708910 | 0.001390 | 0.001651 | 0.002580 |
| recycling_allocator_select.test | RUN | 0.157848 | 0.433056 | 0.687282 | 0.001251 | 0.002226 | 0.002958 |
| redirect_disposition.test | LINK | 0.713910 | 4.343192 | 5.606859 | — | — | — |
| redirect_disposition_select.test | LINK | 0.731830 | 4.321420 | 5.518767 | — | — | — |
| redirect_error.test | LINK | 0.632772 | 3.636452 | 4.704701 | — | — | — |
| redirect_error_select.test | LINK | 0.650903 | 3.593487 | 4.733988 | — | — | — |
| registered_buffer.test | LINK | 0.158501 | 0.350573 | 0.597343 | — | — | — |
| registered_buffer_select.test | LINK | 0.157004 | 0.344319 | 0.571406 | — | — | — |
| signal_set.test | RUN | 0.519346 | 3.024304 | 3.112148 | 0.001478 | 0.001672 | 0.003397 |
| signal_set_select.test | RUN | 0.557541 | 3.128563 | 3.380997 | 0.001350 | 0.001656 | 0.004741 |
| signal_set_base.test | LINK | 0.123659 | 0.270863 | 0.431461 | — | — | — |
| signal_set_base_select.test | LINK | 0.123656 | 0.272954 | 0.415470 | — | — | — |
| socket_base.test | RUN | 0.655005 | 4.502477 | 4.599138 | 0.001744 | 0.001487 | 0.003468 |
| socket_base_select.test | RUN | 0.664994 | 4.375604 | 4.618894 | 0.001922 | 0.001455 | 0.003214 |
| spawn.test | RUN | 1.151998 | 7.415724 | 9.143002 | 0.001574 | 0.001614 | 0.003756 |
| spawn_select.test | RUN | 1.162908 | 7.369437 | 9.013649 | 0.001704 | 0.001761 | 0.002964 |
| static_thread_pool.test | RUN | 0.293698 | 0.656868 | 1.119770 | 0.001476 | 0.001335 | 0.004189 |
| static_thread_pool_select.test | RUN | 0.298242 | 0.704530 | 1.411437 | 0.001683 | 0.002093 | 0.004060 |
| steady_timer.test | LINK | 0.318674 | 0.750345 | 2.046362 | — | — | — |
| steady_timer_select.test | LINK | 0.335585 | 0.766920 | 2.059802 | — | — | — |
| strand.test | RUN | 0.712448 | 4.123772 | 5.093443 | 0.002148 | 0.002160 | 0.007801 |
| strand_select.test | RUN | 0.719010 | 4.118626 | 5.128287 | 0.001665 | 0.002306 | 0.005037 |
| stream_file.test | LINK | 0.297985 | 0.718243 | 1.085904 | — | — | — |
| stream_file_select.test | LINK | 0.309648 | 0.751854 | 1.422447 | — | — | — |
| streambuf.test | RUN | 0.185752 | 0.579759 | 0.863441 | 0.001486 | 0.001441 | 0.004282 |
| streambuf_select.test | RUN | 0.171230 | 0.571679 | 0.731887 | 0.000912 | 0.000926 | 0.002680 |
| system_timer.test | LINK | 0.460977 | 2.614051 | 3.168188 | — | — | — |
| system_timer_select.test | LINK | 0.461043 | 2.579207 | 3.101547 | — | — | — |
| system_context.test | LINK | 0.196617 | 0.440933 | 0.683452 | — | — | — |
| system_context_select.test | LINK | 0.203749 | 0.465092 | 0.858913 | — | — | — |
| system_executor.test | LINK | 0.265729 | 1.473371 | 1.331448 | — | — | — |
| system_executor_select.test | LINK | 0.281955 | 1.426803 | 1.581178 | — | — | — |
| this_coro.test | LINK | 0.071805 | 0.169239 | 0.297339 | — | — | — |
| this_coro_select.test | LINK | 0.072934 | 0.167913 | 0.335989 | — | — | — |
| thread_pool.test | RUN | 0.321749 | 1.954689 | 2.483747 | 0.001650 | 0.002032 | 0.005365 |
| thread_pool_select.test | RUN | 0.328644 | 1.971167 | 2.997898 | 0.001752 | 0.002384 | 0.004522 |
| time_traits.test | LINK | 0.166991 | 0.395614 | 1.038594 | — | — | — |
| time_traits_select.test | LINK | 0.164247 | 0.381576 | 1.073419 | — | — | — |
| ts_buffer.test | LINK | 0.158037 | 0.557748 | 1.063988 | — | — | — |
| ts_buffer_select.test | LINK | 0.157572 | 0.572217 | 1.084662 | — | — | — |
| ts_executor.test | LINK | 0.228378 | 0.869041 | 1.756371 | — | — | — |
| ts_executor_select.test | LINK | 0.236711 | 0.934765 | 2.050580 | — | — | — |
| ts_internet.test | LINK | 0.250009 | 0.975071 | 2.027997 | — | — | — |
| ts_internet_select.test | LINK | 0.253337 | 0.992619 | 2.073652 | — | — | — |
| ts_io_context.test | LINK | 0.200097 | 0.727783 | 1.223175 | — | — | — |
| ts_io_context_select.test | LINK | 0.210607 | 0.786677 | 1.530104 | — | — | — |
| ts_net.test | LINK | 0.296599 | 1.172366 | 2.429600 | — | — | — |
| ts_net_select.test | LINK | 0.301905 | 1.197669 | 2.450943 | — | — | — |
| ts_netfwd.test | LINK | 0.298914 | 1.170650 | 2.446025 | — | — | — |
| ts_netfwd_select.test | LINK | 0.305681 | 1.154276 | 2.523839 | — | — | — |
| ts_socket.test | LINK | 0.248178 | 0.864569 | 1.762775 | — | — | — |
| ts_socket_select.test | LINK | 0.248994 | 0.880561 | 1.755155 | — | — | — |
| ts_timer.test | LINK | 0.218825 | 0.774454 | 1.519308 | — | — | — |
| ts_timer_select.test | LINK | 0.222182 | 0.801572 | 1.628477 | — | — | — |
| use_awaitable.test | LINK | 0.072490 | 0.293588 | 0.410499 | — | — | — |
| use_awaitable_select.test | LINK | 0.073314 | 0.291696 | 0.406242 | — | — | — |
| wait_traits.test | LINK | 0.071730 | 0.284606 | 0.391630 | — | — | — |
| wait_traits_select.test | LINK | 0.073051 | 0.254288 | 0.474509 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.072529 | 0.258265 | 0.485127 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.073005 | 0.250952 | 0.465296 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.072402 | 0.277641 | 0.516808 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.073106 | 0.266463 | 0.497442 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.073958 | 0.248489 | 0.508196 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.074837 | 0.248682 | 0.513417 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.073354 | 0.249624 | 0.474224 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.075482 | 0.250199 | 0.475491 | — | — | — |
| windows_object_handle.test | LINK | 0.205465 | 0.798797 | 1.157577 | — | — | — |
| windows_object_handle_select.test | LINK | 0.213735 | 0.841033 | 1.442620 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.216997 | 0.871260 | 1.305169 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.221122 | 0.916851 | 1.578308 | — | — | — |
| windows_random_access_handle.test | LINK | 0.205585 | 0.784998 | 1.201481 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.210742 | 0.823894 | 1.463015 | — | — | — |
| windows_stream_handle.test | LINK | 0.204352 | 0.773880 | 1.196401 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.214005 | 0.799839 | 1.478087 | — | — | — |
| writable_pipe.test | LINK | 0.397207 | 3.384114 | 3.592700 | — | — | — |
| writable_pipe_select.test | LINK | 0.520188 | 3.536443 | 3.615445 | — | — | — |
| write.test | RUN | 1.727841 | 18.849394 | 21.400687 | 0.001812 | 0.003402 | 0.006281 |
| write_select.test | RUN | 1.740713 | 19.120227 | 21.584364 | 0.001869 | 0.003219 | 0.003952 |
| write_at.test | RUN | 1.763247 | 27.767824 | 27.284252 | 0.002008 | 0.002614 | 0.004020 |
| write_at_select.test | RUN | 1.781840 | 27.534050 | 26.979552 | 0.002382 | 0.002398 | 0.004154 |
| any_executor.test | RUN | 0.703625 | 9.179209 | 7.982745 | 0.001937 | 0.002723 | 0.002940 |
| blocking.test | RUN | 1.515941 | 11.028382 | 14.944956 | 0.003413 | 0.003603 | 0.005043 |
| blocking_adaptation.test | RUN | 0.769656 | 4.236637 | 6.564381 | 0.002255 | 0.002470 | 0.003624 |
| context_as.test | RUN | 0.441975 | 2.994954 | 2.361429 | 0.001340 | 0.002140 | 0.002555 |
| executor.test | RUN | 0.111788 | 0.276683 | 0.448377 | 0.001198 | 0.002524 | 0.003378 |
| inline_exception_handling.test | RUN | 1.495131 | 9.338729 | 13.007937 | 0.002314 | 0.004193 | 0.002592 |
| invocable_archetype.test | RUN | 0.115603 | 0.282631 | 0.365756 | 0.001445 | 0.001713 | 0.003181 |
| mapping.test | RUN | 1.464737 | 9.479656 | 13.145142 | 0.002478 | 0.002520 | 0.002574 |
| outstanding_work.test | RUN | 0.686146 | 4.108323 | 5.645885 | 0.002262 | 0.003319 | 0.003430 |
| prefer_only.test | RUN | 0.224259 | 1.668697 | 1.296954 | 0.001245 | 0.002912 | 0.002570 |
| relationship.test | RUN | 0.572006 | 3.283557 | 5.339098 | 0.001609 | 0.001788 | 0.002652 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.963×† | 0.976×, 0.950× | 0.925× |
| clang | 0.943×† | 1.014×, 0.873× | 0.952× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 3 | 0.001412s | 0.001566s | 0.001266s | byte equality observed |
| any_completion_executor_select.test | 5 | 0.001413s | 0.001451s | 0.001243s | byte equality observed |
| any_completion_handler.test | 9 | 0.001111s | 0.001206s | 0.001026s | byte equality observed |
| any_completion_handler_select.test | 8 | 0.001110s | 0.001179s | 0.001041s | byte equality observed |
| any_io_executor.test | 3 | 0.001342s | 0.001430s | 0.001266s | byte equality observed |
| any_io_executor_select.test | 6 | 0.001382s | 0.001447s | 0.001295s | byte equality observed |
| append.test | 6 | 0.001050s | 0.001108s | 0.001036s | byte equality observed |
| append_select.test | 6 | 0.001004s | 0.001071s | 0.001010s | byte equality observed |
| as_tuple.test | 4 | 0.001166s | 0.001197s | 0.001119s | byte equality observed |
| as_tuple_select.test | 6 | 0.001044s | 0.001087s | 0.001008s | byte equality observed |
| bind_allocator.test | 1 | 0.002747s | 0.003029s | 0.002097s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001801s | 0.001690s | 0.001610s | byte equality observed |
| bind_cancellation_slot.test | 6 | 0.001270s | 0.001437s | 0.001388s | byte equality observed |
| bind_cancellation_slot_select.test | 6 | 0.000932s | 0.001022s | 0.000922s | byte equality observed |
| bind_executor.test | 1 | 0.003148s | 0.003131s | 0.002186s | byte equality observed |
| bind_executor_select.test | 1 | 0.004190s | 0.004535s | 0.002999s | byte equality observed |
| bind_immediate_executor.test | 6 | 0.001335s | 0.001564s | 0.000946s | byte equality observed |
| bind_immediate_executor_select.test | 5 | 0.001097s | 0.001255s | 0.000904s | byte equality observed |
| buffer.test | 10 | 0.000938s | 0.000985s | 0.000876s | byte equality observed |
| buffer_select.test | 9 | 0.000924s | 0.000970s | 0.000836s | byte equality observed |
| buffered_read_stream.test | 9 | 0.001209s | 0.001276s | 0.001084s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001165s | 0.001240s | 0.001024s | byte equality observed |
| buffered_stream.test | 9 | 0.001167s | 0.001179s | 0.001057s | byte equality observed |
| buffered_stream_select.test | 8 | 0.001181s | 0.001135s | 0.001087s | byte equality observed |
| buffered_write_stream.test | 8 | 0.001178s | 0.001175s | 0.001046s | byte equality observed |
| buffered_write_stream_select.test | 9 | 0.001126s | 0.001163s | 0.001010s | byte equality observed |
| buffers_iterator.test | 10 | 0.000899s | 0.000933s | 0.000814s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000908s | 0.000922s | 0.000812s | byte equality observed |
| cancel_after.test | 1 | 0.009008s | 0.008851s | 0.004131s | byte equality observed |
| cancel_after_select.test | 1 | 0.006087s | 0.006404s | 0.003240s | byte equality observed |
| cancel_at.test | 1 | 0.008775s | 0.008921s | 0.005218s | byte equality observed |
| cancel_at_select.test | 1 | 0.008092s | 0.008658s | 0.005235s | byte equality observed |
| co_composed.test | 6 | 0.001204s | 0.001238s | 0.001078s | byte equality observed |
| co_composed_select.test | 5 | 0.001123s | 0.001222s | 0.000935s | byte equality observed |
| compose.test | 1 | 0.002890s | 0.002828s | 0.002298s | byte equality observed |
| compose_select.test | 1 | 0.002261s | 0.002212s | 0.001621s | byte equality observed |
| composed.test | 1 | 0.003993s | 0.004434s | 0.002593s | byte equality observed |
| composed_select.test | 1 | 0.003418s | 0.003670s | 0.002013s | byte equality observed |
| config.test | 4 | 0.001415s | 0.001555s | 0.001087s | byte equality observed |
| config_select.test | 5 | 0.001330s | 0.001433s | 0.000965s | byte equality observed |
| connect_pipe.test | 8 | 0.001076s | 0.001083s | 0.000939s | byte equality observed |
| connect_pipe_select.test | 8 | 0.001038s | 0.001031s | 0.000882s | byte equality observed |
| consign.test | 9 | 0.001012s | 0.001012s | 0.000900s | byte equality observed |
| consign_select.test | 9 | 0.000993s | 0.000989s | 0.000847s | byte equality observed |
| deadline_timer.test | 1 | 0.004407s | 0.004917s | 0.003330s | byte equality observed |
| deadline_timer_select.test | 1 | 0.003907s | 0.004341s | 0.002668s | byte equality observed |
| deferred.test | 7 | 0.001223s | 0.001356s | 0.000902s | byte equality observed |
| deferred_select.test | 10 | 0.000954s | 0.000994s | 0.000849s | byte equality observed |
| disposition.test | 10 | 0.000892s | 0.001003s | 0.000889s | byte equality observed |
| disposition_select.test | 10 | 0.000924s | 0.000893s | 0.000814s | byte equality observed |
| error.test | 10 | 0.000896s | 0.000892s | 0.000798s | byte equality observed |
| error_select.test | 10 | 0.000883s | 0.000962s | 0.000796s | byte equality observed |
| inline_executor.test | 10 | 0.000875s | 0.000916s | 0.000810s | byte equality observed |
| inline_executor_select.test | 10 | 0.000868s | 0.000906s | 0.000806s | byte equality observed |
| inline_or_executor.test | 10 | 0.000901s | 0.000942s | 0.000830s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000863s | 0.000919s | 0.000803s | byte equality observed |
| io_context.test | 1 | 0.003232s | 0.003542s | 0.002729s | byte equality observed |
| io_context_select.test | 1 | 0.003919s | 0.004432s | 0.003099s | byte equality observed |
| io_context_strand.test | 1 | 0.003547s | 0.004917s | 0.002906s | byte equality observed |
| io_context_strand_select.test | 1 | 0.002925s | 0.004041s | 0.002417s | byte equality observed |
| ip_host_name.test | 6 | 0.001086s | 0.001267s | 0.000907s | byte equality observed |
| ip_host_name_select.test | 8 | 0.000886s | 0.000921s | 0.000856s | byte equality observed |
| ip_icmp.test | 10 | 0.000871s | 0.000970s | 0.000859s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000881s | 0.000955s | 0.000812s | byte equality observed |
| ip_multicast.test | 10 | 0.000968s | 0.001013s | 0.000862s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000885s | 0.000978s | 0.000850s | byte equality observed |
| ip_tcp.test | 8 | 0.001214s | 0.001336s | 0.001082s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001143s | 0.001201s | 0.001032s | byte equality observed |
| ip_udp.test | 10 | 0.000953s | 0.000969s | 0.000883s | byte equality observed |
| ip_udp_select.test | 10 | 0.000942s | 0.000981s | 0.000900s | byte equality observed |
| ip_unicast.test | 10 | 0.000902s | 0.000949s | 0.000839s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000866s | 0.000972s | 0.000832s | byte equality observed |
| ip_v6_only.test | 10 | 0.000888s | 0.000941s | 0.000843s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000876s | 0.000966s | 0.000866s | byte equality observed |
| is_read_buffered.test | 10 | 0.000818s | 0.000879s | 0.000792s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000813s | 0.000912s | 0.000795s | byte equality observed |
| is_write_buffered.test | 10 | 0.000833s | 0.000882s | 0.000777s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000820s | 0.000926s | 0.000766s | byte equality observed |
| prepend.test | 10 | 0.000902s | 0.001032s | 0.000833s | byte equality observed |
| prepend_select.test | 10 | 0.000880s | 0.000980s | 0.000838s | byte equality observed |
| read.test | 8 | 0.001216s | 0.001317s | 0.001211s | byte equality observed |
| read_at.test | 7 | 0.001499s | 0.001668s | 0.001426s | byte equality observed |
| read_at_select.test | 8 | 0.001471s | 0.001635s | 0.001408s | byte equality observed |
| read_select.test | 9 | 0.001236s | 0.001326s | 0.001155s | byte equality observed |
| read_until.test | 10 | 0.001022s | 0.001116s | 0.000946s | byte equality observed |
| read_until_select.test | 10 | 0.001040s | 0.001100s | 0.000935s | byte equality observed |
| recycling_allocator.test | 10 | 0.000858s | 0.000902s | 0.000873s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000881s | 0.000929s | 0.000895s | byte equality observed |
| signal_set.test | 10 | 0.000893s | 0.000932s | 0.000847s | byte equality observed |
| signal_set_select.test | 10 | 0.000894s | 0.000974s | 0.000886s | byte equality observed |
| socket_base.test | 10 | 0.000989s | 0.001050s | 0.001017s | byte equality observed |
| socket_base_select.test | 10 | 0.000963s | 0.001027s | 0.000991s | byte equality observed |
| spawn.test | 10 | 0.001077s | 0.001142s | 0.001041s | byte equality observed |
| spawn_select.test | 10 | 0.001036s | 0.001121s | 0.001004s | byte equality observed |
| static_thread_pool.test | 10 | 0.000876s | 0.000934s | 0.000859s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000833s | 0.000897s | 0.000855s | byte equality observed |
| strand.test | 1 | 0.002882s | 0.003342s | 0.002403s | byte equality observed |
| strand_select.test | 1 | 0.002221s | 0.002581s | 0.001907s | byte equality observed |
| streambuf.test | 5 | 0.001162s | 0.001413s | 0.001112s | byte equality observed |
| streambuf_select.test | 7 | 0.000983s | 0.001109s | 0.000963s | byte equality observed |
| thread_pool.test | 5 | 0.001968s | 0.002052s | 0.001791s | byte equality observed |
| thread_pool_select.test | 6 | 0.001880s | 0.001961s | 0.001783s | byte equality observed |
| write.test | 7 | 0.001356s | 0.001377s | 0.001301s | byte equality observed |
| write_at.test | 7 | 0.001486s | 0.001569s | 0.001425s | byte equality observed |
| write_at_select.test | 8 | 0.001453s | 0.001480s | 0.001432s | byte equality observed |
| write_select.test | 9 | 0.001303s | 0.001329s | 0.001247s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
