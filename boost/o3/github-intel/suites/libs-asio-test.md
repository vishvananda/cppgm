# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.538528 | 3.450861 | 3.007324 | 0.002003 | 0.002178 | 0.002245 |
| any_completion_executor_select.test | RUN | 0.547616 | 3.498326 | 3.203530 | 0.002067 | 0.001883 | 0.001938 |
| any_completion_handler.test | RUN | 0.594126 | 3.157945 | 2.833114 | 0.001383 | 0.001484 | 0.001662 |
| any_completion_handler_select.test | RUN | 0.616601 | 3.282195 | 2.908406 | 0.001627 | 0.001826 | 0.001536 |
| any_io_executor.test | RUN | 0.570203 | 3.737075 | 3.354390 | 0.001773 | 0.002167 | 0.002044 |
| any_io_executor_select.test | RUN | 0.575094 | 3.722234 | 3.379574 | 0.002022 | 0.002030 | 0.001815 |
| append.test | RUN | 0.518862 | 3.016113 | 2.517361 | 0.001224 | 0.001674 | 0.001311 |
| append_select.test | RUN | 0.524074 | 3.071697 | 2.443198 | 0.001499 | 0.001515 | 0.001487 |
| as_tuple.test | RUN | 0.666358 | 3.638911 | 3.458287 | 0.001397 | 0.001519 | 0.001744 |
| as_tuple_select.test | RUN | 0.681782 | 3.572118 | 3.456561 | 0.001253 | 0.001524 | 0.001493 |
| associated_allocator.test | LINK | 0.128024 | 0.290146 | 0.354820 | — | — | — |
| associated_allocator_select.test | LINK | 0.131296 | 0.284270 | 0.360559 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.142156 | 0.312204 | 0.389596 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.141648 | 0.309679 | 0.387979 | — | — | — |
| associated_executor.test | LINK | 0.210783 | 0.549937 | 0.646063 | — | — | — |
| associated_executor_select.test | LINK | 0.208817 | 0.562358 | 0.647665 | — | — | — |
| associated_immediate_executor.test | LINK | 0.194071 | 0.524382 | 0.588332 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.187726 | 0.520912 | 0.586170 | — | — | — |
| associator.test | LINK | 0.108681 | 0.243638 | 0.303980 | — | — | — |
| associator_select.test | LINK | 0.105182 | 0.243305 | 0.300923 | — | — | — |
| awaitable.test | LINK | 0.105644 | 0.243344 | 0.298559 | — | — | — |
| awaitable_select.test | LINK | 0.108389 | 0.245257 | 0.292456 | — | — | — |
| basic_datagram_socket.test | LINK | 0.334560 | 0.782122 | 1.125201 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.333751 | 0.789822 | 1.156174 | — | — | — |
| basic_deadline_timer.test | LINK | 0.398659 | 0.915077 | 1.281959 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.415422 | 0.930602 | 1.325922 | — | — | — |
| basic_file.test | LINK | 0.107995 | 0.242089 | 0.299973 | — | — | — |
| basic_file_select.test | LINK | 0.102380 | 0.245206 | 0.298096 | — | — | — |
| basic_random_access_file.test | LINK | 0.108361 | 0.241180 | 0.294640 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.110339 | 0.243027 | 0.305249 | — | — | — |
| basic_raw_socket.test | LINK | 0.327020 | 0.781693 | 1.131516 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.337949 | 0.797521 | 1.152875 | — | — | — |
| basic_readable_pipe.test | LINK | 0.321431 | 0.752983 | 0.978937 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.338937 | 0.800606 | 1.190508 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.338399 | 0.784737 | 1.130409 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.336801 | 0.796086 | 1.159214 | — | — | — |
| basic_signal_set.test | LINK | 0.310037 | 0.732538 | 0.888933 | — | — | — |
| basic_signal_set_select.test | LINK | 0.325600 | 0.771066 | 1.105120 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.335990 | 0.773127 | 1.129023 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.339009 | 0.796268 | 1.166373 | — | — | — |
| basic_stream_file.test | LINK | 0.104480 | 0.248379 | 0.301489 | — | — | — |
| basic_stream_file_select.test | LINK | 0.104785 | 0.246699 | 0.295478 | — | — | — |
| basic_stream_socket.test | LINK | 0.332687 | 0.784095 | 1.122166 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.339767 | 0.795088 | 1.161541 | — | — | — |
| basic_streambuf.test | LINK | 0.161062 | 0.355230 | 0.434106 | — | — | — |
| basic_streambuf_select.test | LINK | 0.160325 | 0.349898 | 0.437353 | — | — | — |
| basic_waitable_timer.test | LINK | 0.312847 | 0.726657 | 1.052185 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.312385 | 0.756095 | 1.080131 | — | — | — |
| basic_writable_pipe.test | LINK | 0.315736 | 0.739352 | 0.988750 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.332706 | 0.794019 | 1.200353 | — | — | — |
| bind_allocator.test | RUN | 0.560905 | 3.007482 | 2.689183 | 0.002002 | 0.002082 | 0.001686 |
| bind_allocator_select.test | RUN | 0.576024 | 3.089152 | 2.706659 | 0.001367 | 0.001542 | 0.001724 |
| bind_cancellation_slot.test | RUN | 0.576768 | 3.083682 | 2.711558 | 0.001010 | 0.001101 | 0.001167 |
| bind_cancellation_slot_select.test | RUN | 0.588693 | 3.074168 | 2.627163 | 0.001021 | 0.001113 | 0.001061 |
| bind_executor.test | RUN | 0.385837 | 2.115402 | 1.732494 | 0.001780 | 0.001861 | 0.001716 |
| bind_executor_select.test | RUN | 0.396434 | 2.149729 | 1.724431 | 0.001502 | 0.001813 | 0.001715 |
| bind_immediate_executor.test | RUN | 0.286877 | 1.742342 | 1.091814 | 0.000967 | 0.001113 | 0.001034 |
| bind_immediate_executor_select.test | RUN | 0.298653 | 1.698169 | 1.199223 | 0.000978 | 0.001114 | 0.001033 |
| buffer.test | RUN | 0.173459 | 0.727278 | 0.637116 | 0.000966 | 0.001076 | 0.001019 |
| buffer_select.test | RUN | 0.171775 | 0.716674 | 0.636369 | 0.000968 | 0.001058 | 0.001005 |
| buffer_registration.test | LINK | 0.133696 | 0.354832 | 0.372576 | — | — | — |
| buffer_registration_select.test | LINK | 0.132880 | 0.352887 | 0.373756 | — | — | — |
| buffered_read_stream.test | RUN | 0.666199 | 4.767984 | 3.977934 | 0.001218 | 0.001800 | 0.001734 |
| buffered_read_stream_select.test | RUN | 0.678927 | 4.727216 | 3.861239 | 0.001231 | 0.001880 | 0.001895 |
| buffered_stream.test | RUN | 0.912406 | 7.473590 | 6.996136 | 0.001752 | 0.002002 | 0.001872 |
| buffered_stream_select.test | RUN | 0.965037 | 7.516121 | 6.830978 | 0.001681 | 0.001822 | 0.001836 |
| buffered_write_stream.test | RUN | 1.119903 | 6.455414 | 6.010031 | 0.001716 | 0.001668 | 0.002010 |
| buffered_write_stream_select.test | RUN | 1.135904 | 6.487429 | 5.791402 | 0.001593 | 0.001881 | 0.001836 |
| buffers_iterator.test | RUN | 0.321018 | 0.574734 | 0.906744 | 0.001182 | 0.001458 | 0.001610 |
| buffers_iterator_select.test | RUN | 0.309757 | 0.552876 | 0.914463 | 0.001138 | 0.001334 | 0.001426 |
| cancel_after.test | RUN | 0.916323 | 4.990894 | 4.303824 | 0.003483 | 0.004036 | 0.004468 |
| cancel_after_select.test | RUN | 0.924431 | 4.950319 | 4.294256 | 0.002776 | 0.003967 | 0.004609 |
| cancel_at.test | RUN | 0.824532 | 4.518739 | 4.216034 | 0.002982 | 0.003548 | 0.003883 |
| cancel_at_select.test | RUN | 0.786034 | 4.421594 | 4.156771 | 0.003014 | 0.003534 | 0.003392 |
| cancellation_signal.test | LINK | 0.092167 | 0.206158 | 0.241956 | — | — | — |
| cancellation_signal_select.test | LINK | 0.094118 | 0.205511 | 0.333414 | — | — | — |
| cancellation_state.test | LINK | 0.091084 | 0.208225 | 0.380619 | — | — | — |
| cancellation_state_select.test | LINK | 0.106021 | 0.209657 | 0.372447 | — | — | — |
| cancellation_type.test | LINK | 0.102602 | 0.161412 | 0.301893 | — | — | — |
| cancellation_type_select.test | LINK | 0.103384 | 0.163485 | 0.301467 | — | — | — |
| co_composed.test | RUN | 0.105007 | 0.162200 | 0.296962 | 0.001282 | 0.001023 | 0.001187 |
| co_composed_select.test | RUN | 0.105311 | 0.164631 | 0.292182 | 0.001174 | 0.001298 | 0.001228 |
| co_spawn.test | LINK | 0.102159 | 0.211822 | 0.293592 | — | — | — |
| co_spawn_select.test | LINK | 0.102401 | 0.242818 | 0.302029 | — | — | — |
| completion_condition.test | LINK | 0.136090 | 0.372792 | 0.402729 | — | — | — |
| completion_condition_select.test | LINK | 0.129759 | 0.371633 | 0.398240 | — | — | — |
| compose.test | RUN | 0.681303 | 3.803964 | 3.512521 | 0.001718 | 0.002256 | 0.002080 |
| compose_select.test | RUN | 0.691774 | 3.731227 | 3.420462 | 0.001725 | 0.001547 | 0.002135 |
| composed.test | RUN | 0.665233 | 3.756778 | 3.347292 | 0.001317 | 0.001805 | 0.001633 |
| composed_select.test | RUN | 0.683038 | 3.730929 | 3.324938 | 0.001314 | 0.001616 | 0.001450 |
| config.test | RUN | 0.336908 | 2.454966 | 1.463495 | 0.001397 | 0.001615 | 0.001696 |
| config_select.test | RUN | 0.373352 | 2.516357 | 1.742710 | 0.001223 | 0.001621 | 0.001514 |
| connect.test | LINK | 1.109092 | 8.083713 | 7.212057 | — | — | — |
| connect_select.test | LINK | 1.121993 | 8.141188 | 7.319431 | — | — | — |
| connect_pipe.test | RUN | 0.579292 | 3.072577 | 2.649727 | 0.001231 | 0.001753 | 0.001623 |
| connect_pipe_select.test | RUN | 0.602847 | 3.157454 | 2.853213 | 0.001277 | 0.001498 | 0.001682 |
| consign.test | RUN | 0.514454 | 3.013850 | 2.446392 | 0.001436 | 0.001417 | 0.001497 |
| consign_select.test | RUN | 0.519647 | 3.010037 | 2.444711 | 0.001356 | 0.001638 | 0.001388 |
| coroutine.test | LINK | 0.108753 | 0.287905 | 0.336278 | — | — | — |
| coroutine_select.test | LINK | 0.106451 | 0.283958 | 0.337544 | — | — | — |
| deadline_timer.test | RUN | 0.768037 | 3.920262 | 3.488272 | 0.002728 | 0.003524 | 0.003300 |
| deadline_timer_select.test | RUN | 0.764295 | 3.910118 | 3.475005 | 0.002443 | 0.003036 | 0.003066 |
| deferred.test | RUN | 0.120836 | 0.262094 | 0.324052 | 0.001350 | 0.001532 | 0.001381 |
| deferred_select.test | RUN | 0.119412 | 0.265848 | 0.324533 | 0.001289 | 0.001418 | 0.001359 |
| detached.test | LINK | 0.130558 | 0.293120 | 0.359806 | — | — | — |
| detached_select.test | LINK | 0.137764 | 0.295000 | 0.360804 | — | — | — |
| disposition.test | RUN | 0.128607 | 0.717932 | 0.674393 | 0.000989 | 0.001512 | 0.001461 |
| disposition_select.test | RUN | 0.129830 | 0.707551 | 0.669759 | 0.000975 | 0.001553 | 0.001560 |
| error.test | RUN | 0.116212 | 0.681328 | 0.597191 | 0.000947 | 0.001573 | 0.001454 |
| error_select.test | RUN | 0.115904 | 0.681046 | 0.594545 | 0.000988 | 0.001489 | 0.001488 |
| file_base.test | LINK | 0.143508 | 0.555587 | 0.660503 | — | — | — |
| file_base_select.test | LINK | 0.150519 | 0.559723 | 0.565993 | — | — | — |
| fwd_first.test | LINK | 0.334641 | 0.943885 | 1.216603 | — | — | — |
| fwd_last.test | LINK | 0.332839 | 0.883439 | 1.200573 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.125741 | 0.325834 | 0.426644 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.125147 | 0.324825 | 0.422291 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.564237 | 3.047469 | 2.566504 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.559547 | 3.171764 | 2.509096 | — | — | — |
| generic_raw_protocol.test | LINK | 0.558593 | 3.063971 | 2.547429 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.554848 | 3.170291 | 2.495528 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.481256 | 2.604320 | 2.180375 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.485523 | 2.649770 | 2.139645 | — | — | — |
| generic_stream_protocol.test | LINK | 0.518415 | 2.794147 | 2.317903 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.515580 | 2.868201 | 2.296078 | — | — | — |
| high_resolution_timer.test | LINK | 0.213196 | 0.484944 | 0.663300 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.214897 | 0.500870 | 0.671528 | — | — | — |
| immediate.test | LINK | 0.142424 | 0.374001 | 0.411897 | — | — | — |
| immediate_select.test | LINK | 0.142467 | 0.375244 | 0.406793 | — | — | — |
| inline_executor.test | RUN | 0.179683 | 0.591865 | 0.621963 | 0.001005 | 0.001115 | 0.001048 |
| inline_executor_select.test | RUN | 0.178390 | 0.596061 | 0.617666 | 0.000945 | 0.001141 | 0.000943 |
| inline_or_executor.test | RUN | 0.297669 | 1.804333 | 1.249637 | 0.000988 | 0.001055 | 0.001075 |
| inline_or_executor_select.test | RUN | 0.304485 | 1.860655 | 1.338494 | 0.000946 | 0.001558 | 0.001089 |
| io_context.test | RUN | 0.439803 | 2.781455 | 2.215492 | 0.002019 | 0.002293 | 0.002551 |
| io_context_select.test | RUN | 0.448918 | 2.746721 | 2.213682 | 0.001702 | 0.002098 | 0.002050 |
| io_context_strand.test | RUN | 0.425323 | 2.324526 | 1.935464 | 0.001969 | 0.001820 | 0.001795 |
| io_context_strand_select.test | RUN | 0.424221 | 2.302604 | 1.924017 | 0.001745 | 0.001839 | 0.002042 |
| ip_address.test | LINK | 0.151143 | 0.519808 | 0.521054 | — | — | — |
| ip_address_select.test | LINK | 0.151484 | 0.521080 | 0.528587 | — | — | — |
| ip_address_v4.test | LINK | 0.152586 | 0.550235 | 0.572132 | — | — | — |
| ip_address_v4_select.test | LINK | 0.150588 | 0.549200 | 0.567694 | — | — | — |
| ip_address_v6.test | LINK | 0.175786 | 0.722154 | 1.080916 | — | — | — |
| ip_address_v6_select.test | LINK | 0.173857 | 0.724561 | 1.124845 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.128678 | 0.343776 | 0.712835 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.127544 | 0.343921 | 0.715985 | — | — | — |
| ip_basic_resolver.test | LINK | 0.215002 | 0.495436 | 1.065414 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.219260 | 0.504634 | 1.116492 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.073118 | 0.163345 | 0.301862 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.072615 | 0.159838 | 0.302787 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.130748 | 0.474742 | 0.692237 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.129934 | 0.385315 | 0.697755 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.124969 | 0.414340 | 0.669398 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.124916 | 0.483483 | 0.667475 | — | — | — |
| ip_host_name.test | RUN | 0.133514 | 0.653720 | 0.757971 | 0.000946 | 0.001671 | 0.001459 |
| ip_host_name_select.test | RUN | 0.131477 | 0.657801 | 0.770439 | 0.000887 | 0.001303 | 0.001488 |
| ip_icmp.test | RUN | 0.707813 | 6.426014 | 5.216476 | 0.000964 | 0.001497 | 0.001470 |
| ip_icmp_select.test | RUN | 0.704354 | 6.599313 | 5.130602 | 0.000952 | 0.001588 | 0.001315 |
| ip_multicast.test | RUN | 0.389873 | 3.169509 | 2.864029 | 0.001216 | 0.001380 | 0.001533 |
| ip_multicast_select.test | RUN | 0.399421 | 3.132457 | 2.874129 | 0.001056 | 0.001427 | 0.001667 |
| ip_resolver_query_base.test | LINK | 0.084648 | 0.265521 | 0.322602 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.084025 | 0.266353 | 0.311631 | — | — | — |
| ip_tcp.test | RUN | 1.061344 | 9.462954 | 8.145621 | 0.001335 | 0.002195 | 0.001946 |
| ip_tcp_select.test | RUN | 1.063184 | 9.871701 | 7.924239 | 0.001312 | 0.002529 | 0.001966 |
| ip_udp.test | RUN | 0.748558 | 6.808672 | 5.518869 | 0.001089 | 0.001670 | 0.001642 |
| ip_udp_select.test | RUN | 0.743614 | 6.922939 | 5.357860 | 0.001126 | 0.001501 | 0.001626 |
| ip_unicast.test | RUN | 0.357600 | 2.932777 | 2.522002 | 0.001040 | 0.001702 | 0.001570 |
| ip_unicast_select.test | RUN | 0.362853 | 2.964307 | 2.521100 | 0.001055 | 0.001675 | 0.001582 |
| ip_v6_only.test | RUN | 0.375011 | 2.971148 | 2.667028 | 0.001082 | 0.001541 | 0.001579 |
| ip_v6_only_select.test | RUN | 0.380445 | 3.084609 | 2.644121 | 0.001022 | 0.001709 | 0.001529 |
| is_read_buffered.test | RUN | 0.248782 | 0.884691 | 1.350384 | 0.000966 | 0.001455 | 0.001150 |
| is_read_buffered_select.test | RUN | 0.255432 | 0.902076 | 1.387021 | 0.000913 | 0.001417 | 0.001465 |
| is_write_buffered.test | RUN | 0.249446 | 0.881319 | 1.328347 | 0.000973 | 0.001236 | 0.001504 |
| is_write_buffered_select.test | RUN | 0.253451 | 0.902410 | 1.328753 | 0.000933 | 0.001620 | 0.001455 |
| local_basic_endpoint.test | LINK | 0.123775 | 0.499668 | 0.670983 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.122954 | 0.490205 | 0.672228 | — | — | — |
| local_connect_pair.test | LINK | 0.345148 | 2.899007 | 2.399359 | — | — | — |
| local_connect_pair_select.test | LINK | 0.355334 | 2.870372 | 2.355309 | — | — | — |
| local_datagram_protocol.test | LINK | 0.471978 | 3.833035 | 3.356910 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.482820 | 3.886386 | 3.291171 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.485156 | 3.792191 | 3.366137 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.482372 | 3.874265 | 3.344422 | — | — | — |
| local_stream_protocol.test | LINK | 0.449060 | 3.643007 | 3.170234 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.456584 | 3.649141 | 3.127618 | — | — | — |
| placeholders.test | LINK | 0.082478 | 0.266838 | 0.327242 | — | — | — |
| placeholders_select.test | LINK | 0.078424 | 0.261906 | 0.329597 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.219800 | 0.739479 | 1.017372 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.225530 | 0.785908 | 1.220814 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.219246 | 0.741599 | 1.023850 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.222355 | 0.785744 | 1.231728 | — | — | — |
| posix_descriptor_base.test | LINK | 0.087164 | 0.271847 | 0.327343 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.084699 | 0.276464 | 0.325656 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.473142 | 3.664316 | 3.246195 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.481292 | 3.762958 | 3.295757 | — | — | — |
| prepend.test | RUN | 0.512891 | 2.959875 | 2.488389 | 0.001268 | 0.001740 | 0.001635 |
| prepend_select.test | RUN | 0.520550 | 3.047555 | 2.492278 | 0.001304 | 0.001670 | 0.001645 |
| random_access_file.test | LINK | 0.289592 | 0.677321 | 0.816203 | — | — | — |
| random_access_file_select.test | LINK | 0.305385 | 0.709802 | 1.015039 | — | — | — |
| read.test | RUN | 1.688896 | 18.917972 | 14.982770 | 0.001816 | 0.002056 | 0.002222 |
| read_select.test | RUN | 1.710087 | 19.140849 | 15.245142 | 0.001763 | 0.002164 | 0.002088 |
| read_at.test | RUN | 1.689245 | 26.140208 | 20.934140 | 0.002140 | 0.002493 | 0.002186 |
| read_at_select.test | RUN | 1.707367 | 25.567557 | 20.783666 | 0.002116 | 0.002457 | 0.002524 |
| read_until.test | RUN | 0.888865 | 7.271046 | 5.487106 | 0.001504 | 0.001854 | 0.001808 |
| read_until_select.test | RUN | 0.889798 | 7.415545 | 5.676674 | 0.001552 | 0.001524 | 0.001556 |
| readable_pipe.test | LINK | 0.544153 | 2.974554 | 2.541467 | — | — | — |
| readable_pipe_select.test | LINK | 0.557015 | 3.135902 | 2.706477 | — | — | — |
| recycling_allocator.test | RUN | 0.159380 | 0.418487 | 0.495261 | 0.001280 | 0.001330 | 0.001477 |
| recycling_allocator_select.test | RUN | 0.155846 | 0.421960 | 0.516638 | 0.001176 | 0.001575 | 0.001591 |
| redirect_disposition.test | LINK | 0.707970 | 4.242592 | 3.904698 | — | — | — |
| redirect_disposition_select.test | LINK | 0.711382 | 4.245534 | 3.749291 | — | — | — |
| redirect_error.test | LINK | 0.628694 | 3.482087 | 3.285703 | — | — | — |
| redirect_error_select.test | LINK | 0.637774 | 3.437182 | 3.481663 | — | — | — |
| registered_buffer.test | LINK | 0.153577 | 0.347276 | 0.470950 | — | — | — |
| registered_buffer_select.test | LINK | 0.151447 | 0.337078 | 0.424161 | — | — | — |
| signal_set.test | RUN | 0.519046 | 2.958227 | 2.393050 | 0.001252 | 0.001482 | 0.001581 |
| signal_set_select.test | RUN | 0.545695 | 3.064897 | 2.597230 | 0.001366 | 0.001580 | 0.001421 |
| signal_set_base.test | LINK | 0.121922 | 0.262341 | 0.317505 | — | — | — |
| signal_set_base_select.test | LINK | 0.120271 | 0.262984 | 0.317382 | — | — | — |
| socket_base.test | RUN | 0.636090 | 4.337489 | 3.652159 | 0.001593 | 0.001419 | 0.001576 |
| socket_base_select.test | RUN | 0.645540 | 4.206667 | 3.586919 | 0.001422 | 0.001567 | 0.001537 |
| spawn.test | RUN | 1.114864 | 7.121304 | 6.320614 | 0.001689 | 0.001866 | 0.001749 |
| spawn_select.test | RUN | 1.129819 | 7.166005 | 6.287205 | 0.001446 | 0.001796 | 0.001698 |
| static_thread_pool.test | RUN | 0.277328 | 0.643593 | 0.792181 | 0.001416 | 0.001502 | 0.001396 |
| static_thread_pool_select.test | RUN | 0.285432 | 0.695128 | 1.003230 | 0.001226 | 0.001317 | 0.001531 |
| steady_timer.test | LINK | 0.307385 | 0.730008 | 1.132166 | — | — | — |
| steady_timer_select.test | LINK | 0.313215 | 0.753895 | 1.142617 | — | — | — |
| strand.test | RUN | 0.688811 | 3.977978 | 3.766689 | 0.001896 | 0.002166 | 0.002400 |
| strand_select.test | RUN | 0.699941 | 3.928506 | 3.653617 | 0.002024 | 0.002173 | 0.002434 |
| stream_file.test | LINK | 0.284704 | 0.671425 | 0.866647 | — | — | — |
| stream_file_select.test | LINK | 0.301916 | 0.714641 | 1.058932 | — | — | — |
| streambuf.test | RUN | 0.172073 | 0.561036 | 0.571247 | 0.000892 | 0.001036 | 0.001495 |
| streambuf_select.test | RUN | 0.167643 | 0.374899 | 0.582842 | 0.000879 | 0.001048 | 0.001041 |
| system_timer.test | LINK | 0.450651 | 2.591520 | 2.314819 | — | — | — |
| system_timer_select.test | LINK | 0.454024 | 2.581828 | 2.147544 | — | — | — |
| system_context.test | LINK | 0.192715 | 0.437692 | 0.500851 | — | — | — |
| system_context_select.test | LINK | 0.198064 | 0.472784 | 0.618769 | — | — | — |
| system_executor.test | LINK | 0.260288 | 1.471143 | 1.014980 | — | — | — |
| system_executor_select.test | LINK | 0.268215 | 1.445048 | 1.125442 | — | — | — |
| this_coro.test | LINK | 0.072036 | 0.161365 | 0.192232 | — | — | — |
| this_coro_select.test | LINK | 0.070855 | 0.168214 | 0.195389 | — | — | — |
| thread_pool.test | RUN | 0.313170 | 1.885433 | 1.363014 | 0.001639 | 0.001872 | 0.001861 |
| thread_pool_select.test | RUN | 0.321311 | 1.923476 | 1.432256 | 0.001625 | 0.001844 | 0.001864 |
| time_traits.test | LINK | 0.159779 | 0.341882 | 0.397107 | — | — | — |
| time_traits_select.test | LINK | 0.158935 | 0.342870 | 0.398018 | — | — | — |
| ts_buffer.test | LINK | 0.157528 | 0.563703 | 0.420496 | — | — | — |
| ts_buffer_select.test | LINK | 0.154929 | 0.572099 | 0.423161 | — | — | — |
| ts_executor.test | LINK | 0.224535 | 0.803266 | 0.673191 | — | — | — |
| ts_executor_select.test | LINK | 0.229889 | 0.855470 | 0.836514 | — | — | — |
| ts_internet.test | LINK | 0.258663 | 0.871234 | 1.214529 | — | — | — |
| ts_internet_select.test | LINK | 0.251550 | 0.899606 | 1.343497 | — | — | — |
| ts_io_context.test | LINK | 0.196476 | 0.668220 | 0.796312 | — | — | — |
| ts_io_context_select.test | LINK | 0.202851 | 0.718795 | 1.010696 | — | — | — |
| ts_net.test | LINK | 0.287894 | 1.049138 | 1.607924 | — | — | — |
| ts_net_select.test | LINK | 0.292494 | 1.081216 | 1.645160 | — | — | — |
| ts_netfwd.test | LINK | 0.286821 | 1.059460 | 1.598886 | — | — | — |
| ts_netfwd_select.test | LINK | 0.292179 | 1.096398 | 1.667103 | — | — | — |
| ts_socket.test | LINK | 0.238752 | 0.826935 | 1.235784 | — | — | — |
| ts_socket_select.test | LINK | 0.240287 | 0.844955 | 1.247601 | — | — | — |
| ts_timer.test | LINK | 0.212659 | 0.734714 | 1.064122 | — | — | — |
| ts_timer_select.test | LINK | 0.216000 | 0.777744 | 1.110771 | — | — | — |
| use_awaitable.test | LINK | 0.070817 | 0.244768 | 0.302341 | — | — | — |
| use_awaitable_select.test | LINK | 0.070159 | 0.245848 | 0.306309 | — | — | — |
| wait_traits.test | LINK | 0.071288 | 0.249920 | 0.303814 | — | — | — |
| wait_traits_select.test | LINK | 0.069862 | 0.242938 | 0.301919 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.071313 | 0.244310 | 0.301658 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.071228 | 0.244718 | 0.303974 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.071113 | 0.241510 | 0.303789 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.070925 | 0.242123 | 0.299791 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.070154 | 0.241900 | 0.311365 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.069733 | 0.244139 | 0.301479 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.069351 | 0.247948 | 0.307168 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.070113 | 0.242083 | 0.299733 | — | — | — |
| windows_object_handle.test | LINK | 0.196858 | 0.679176 | 0.821812 | — | — | — |
| windows_object_handle_select.test | LINK | 0.205096 | 0.718791 | 1.008965 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.205806 | 0.723324 | 0.900906 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.212919 | 0.755827 | 1.093994 | — | — | — |
| windows_random_access_handle.test | LINK | 0.198474 | 0.676945 | 0.821700 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.204579 | 0.724528 | 1.039593 | — | — | — |
| windows_stream_handle.test | LINK | 0.197829 | 0.689762 | 0.810235 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.206151 | 0.715969 | 1.025631 | — | — | — |
| writable_pipe.test | LINK | 0.379581 | 2.989305 | 2.675393 | — | — | — |
| writable_pipe_select.test | LINK | 0.398962 | 3.141231 | 2.773249 | — | — | — |
| write.test | RUN | 1.683239 | 15.908653 | 14.829036 | 0.002105 | 0.001901 | 0.002030 |
| write_select.test | RUN | 1.688919 | 15.838049 | 14.798577 | 0.001764 | 0.001880 | 0.001923 |
| write_at.test | RUN | 1.741435 | 22.320673 | 19.014886 | 0.001898 | 0.002026 | 0.002430 |
| write_at_select.test | RUN | 1.743642 | 21.928058 | 19.081673 | 0.001861 | 0.002252 | 0.002326 |
| any_executor.test | RUN | 0.690692 | 7.226643 | 6.094144 | 0.001833 | 0.001940 | 0.002222 |
| blocking.test | RUN | 1.475093 | 9.031745 | 11.709832 | 0.003384 | 0.003330 | 0.003530 |
| blocking_adaptation.test | RUN | 0.752165 | 3.868344 | 5.377277 | 0.002212 | 0.002322 | 0.002493 |
| context_as.test | RUN | 0.434396 | 2.715593 | 1.847267 | 0.001471 | 0.001767 | 0.001854 |
| executor.test | RUN | 0.111486 | 0.251442 | 0.333704 | 0.001279 | 0.001488 | 0.001510 |
| inline_exception_handling.test | RUN | 1.469208 | 8.567269 | 11.827375 | 0.003519 | 0.002500 | 0.002562 |
| invocable_archetype.test | RUN | 0.106489 | 0.246060 | 0.304791 | 0.001312 | 0.001413 | 0.001430 |
| mapping.test | RUN | 1.488535 | 8.690516 | 11.434621 | 0.002509 | 0.002493 | 0.002632 |
| outstanding_work.test | RUN | 0.682610 | 3.730371 | 5.063184 | 0.002216 | 0.002446 | 0.002486 |
| prefer_only.test | RUN | 0.219209 | 1.444370 | 1.138918 | 0.001334 | 0.001580 | 0.001515 |
| relationship.test | RUN | 0.479474 | 3.043954 | 5.194856 | 0.001506 | 0.001644 | 0.002484 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.996× | 1.012×, 0.980× | 1.010× |
| clang | 0.987× | 0.999×, 0.976× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001275s | 0.001264s | 0.001266s | byte equality observed |
| any_completion_executor_select.test | 4 | 0.001231s | 0.001282s | 0.001271s | byte equality observed |
| any_completion_handler.test | 10 | 0.001054s | 0.001030s | 0.001037s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001049s | 0.001025s | 0.001038s | byte equality observed |
| any_io_executor.test | 4 | 0.001258s | 0.001238s | 0.001258s | byte equality observed |
| any_io_executor_select.test | 5 | 0.001233s | 0.001211s | 0.001241s | byte equality observed |
| append.test | 10 | 0.001008s | 0.001003s | 0.001017s | byte equality observed |
| append_select.test | 10 | 0.000998s | 0.000995s | 0.000976s | byte equality observed |
| as_tuple.test | 9 | 0.001063s | 0.001069s | 0.001066s | byte equality observed |
| as_tuple_select.test | 10 | 0.000995s | 0.000995s | 0.000939s | byte equality observed |
| bind_allocator.test | 1 | 0.001530s | 0.001470s | 0.001535s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001196s | 0.001147s | 0.001144s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000930s | 0.000935s | 0.000925s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000818s | 0.000831s | 0.000821s | byte equality observed |
| bind_executor.test | 1 | 0.001488s | 0.001493s | 0.001506s | byte equality observed |
| bind_executor_select.test | 1 | 0.001767s | 0.001802s | 0.001797s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000931s | 0.000930s | 0.000928s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000890s | 0.000898s | 0.000903s | byte equality observed |
| buffer.test | 10 | 0.000852s | 0.000855s | 0.000861s | byte equality observed |
| buffer_select.test | 10 | 0.000844s | 0.000870s | 0.000837s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001057s | 0.001078s | 0.001066s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001044s | 0.001025s | 0.001037s | byte equality observed |
| buffered_stream.test | 10 | 0.001030s | 0.001051s | 0.001020s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001020s | 0.001026s | 0.001029s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001032s | 0.001032s | 0.000993s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001054s | 0.001031s | 0.001006s | byte equality observed |
| buffers_iterator.test | 10 | 0.000863s | 0.000833s | 0.000820s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000780s | 0.000796s | 0.000779s | byte equality observed |
| cancel_after.test | 1 | 0.003343s | 0.003396s | 0.003335s | byte equality observed |
| cancel_after_select.test | 1 | 0.002747s | 0.002673s | 0.002786s | byte equality observed |
| cancel_at.test | 1 | 0.003511s | 0.003614s | 0.003330s | byte equality observed |
| cancel_at_select.test | 1 | 0.003549s | 0.003376s | 0.003544s | byte equality observed |
| co_composed.test | 10 | 0.000858s | 0.000889s | 0.000866s | byte equality observed |
| co_composed_select.test | 10 | 0.000811s | 0.000813s | 0.000799s | byte equality observed |
| compose.test | 1 | 0.001601s | 0.001616s | 0.001529s | byte equality observed |
| compose_select.test | 1 | 0.001303s | 0.001244s | 0.001223s | byte equality observed |
| composed.test | 1 | 0.001860s | 0.001801s | 0.001832s | byte equality observed |
| composed_select.test | 1 | 0.001436s | 0.001503s | 0.001329s | byte equality observed |
| config.test | 10 | 0.000949s | 0.000928s | 0.000934s | byte equality observed |
| config_select.test | 10 | 0.000922s | 0.000872s | 0.000888s | byte equality observed |
| connect_pipe.test | 10 | 0.000935s | 0.000920s | 0.000902s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000917s | 0.000881s | 0.000878s | byte equality observed |
| consign.test | 10 | 0.000894s | 0.000902s | 0.000894s | byte equality observed |
| consign_select.test | 10 | 0.000841s | 0.000855s | 0.000841s | byte equality observed |
| deadline_timer.test | 1 | 0.002334s | 0.002270s | 0.002380s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002024s | 0.002001s | 0.002031s | byte equality observed |
| deferred.test | 10 | 0.000849s | 0.000834s | 0.000824s | byte equality observed |
| deferred_select.test | 10 | 0.000767s | 0.000770s | 0.000751s | byte equality observed |
| disposition.test | 10 | 0.000824s | 0.000802s | 0.000800s | byte equality observed |
| disposition_select.test | 10 | 0.000810s | 0.000796s | 0.000799s | byte equality observed |
| error.test | 10 | 0.000780s | 0.000777s | 0.000770s | byte equality observed |
| error_select.test | 10 | 0.000787s | 0.000792s | 0.000766s | byte equality observed |
| inline_executor.test | 10 | 0.000796s | 0.000791s | 0.000769s | byte equality observed |
| inline_executor_select.test | 10 | 0.000802s | 0.000796s | 0.000780s | byte equality observed |
| inline_or_executor.test | 10 | 0.000810s | 0.000813s | 0.000779s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000808s | 0.000804s | 0.000767s | byte equality observed |
| io_context.test | 1 | 0.001834s | 0.001790s | 0.001792s | byte equality observed |
| io_context_select.test | 1 | 0.002159s | 0.002208s | 0.002189s | byte equality observed |
| io_context_strand.test | 1 | 0.002134s | 0.002119s | 0.002126s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001808s | 0.001784s | 0.001829s | byte equality observed |
| ip_host_name.test | 10 | 0.000870s | 0.000868s | 0.000848s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000782s | 0.000772s | 0.000752s | byte equality observed |
| ip_icmp.test | 10 | 0.000803s | 0.000811s | 0.000761s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000803s | 0.000802s | 0.000765s | byte equality observed |
| ip_multicast.test | 10 | 0.000873s | 0.000858s | 0.000858s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000854s | 0.000848s | 0.000840s | byte equality observed |
| ip_tcp.test | 10 | 0.001071s | 0.001083s | 0.001057s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001039s | 0.001011s | 0.001016s | byte equality observed |
| ip_udp.test | 10 | 0.000882s | 0.000884s | 0.000859s | byte equality observed |
| ip_udp_select.test | 10 | 0.000877s | 0.000861s | 0.000866s | byte equality observed |
| ip_unicast.test | 10 | 0.000842s | 0.000828s | 0.000819s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000828s | 0.000817s | 0.000814s | byte equality observed |
| ip_v6_only.test | 10 | 0.000837s | 0.000831s | 0.000829s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000831s | 0.000815s | 0.000815s | byte equality observed |
| is_read_buffered.test | 10 | 0.000779s | 0.000763s | 0.000765s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000772s | 0.000764s | 0.000763s | byte equality observed |
| is_write_buffered.test | 10 | 0.000774s | 0.000745s | 0.000757s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000768s | 0.000759s | 0.000761s | byte equality observed |
| prepend.test | 10 | 0.000825s | 0.000832s | 0.000824s | byte equality observed |
| prepend_select.test | 10 | 0.000805s | 0.000838s | 0.000800s | byte equality observed |
| read.test | 10 | 0.001113s | 0.001181s | 0.001085s | byte equality observed |
| read_at.test | 10 | 0.001329s | 0.001457s | 0.001327s | byte equality observed |
| read_at_select.test | 10 | 0.001339s | 0.001470s | 0.001330s | byte equality observed |
| read_select.test | 10 | 0.001118s | 0.001177s | 0.001100s | byte equality observed |
| read_until.test | 10 | 0.000967s | 0.000985s | 0.000905s | byte equality observed |
| read_until_select.test | 10 | 0.001006s | 0.000971s | 0.000901s | byte equality observed |
| recycling_allocator.test | 10 | 0.000848s | 0.000851s | 0.000773s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000861s | 0.000840s | 0.000776s | byte equality observed |
| signal_set.test | 10 | 0.000862s | 0.000841s | 0.000869s | byte equality observed |
| signal_set_select.test | 10 | 0.000857s | 0.000874s | 0.000817s | byte equality observed |
| socket_base.test | 10 | 0.000926s | 0.000938s | 0.000935s | byte equality observed |
| socket_base_select.test | 10 | 0.000923s | 0.000931s | 0.000917s | byte equality observed |
| spawn.test | 10 | 0.001018s | 0.001028s | 0.001006s | byte equality observed |
| spawn_select.test | 10 | 0.001008s | 0.001001s | 0.001003s | byte equality observed |
| static_thread_pool.test | 10 | 0.000831s | 0.000836s | 0.000837s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000791s | 0.000788s | 0.000809s | byte equality observed |
| strand.test | 1 | 0.001722s | 0.001763s | 0.001744s | byte equality observed |
| strand_select.test | 1 | 0.001458s | 0.001484s | 0.001442s | byte equality observed |
| streambuf.test | 10 | 0.000891s | 0.000924s | 0.000907s | byte equality observed |
| streambuf_select.test | 10 | 0.000868s | 0.000870s | 0.000882s | byte equality observed |
| thread_pool.test | 10 | 0.001621s | 0.001565s | 0.001568s | byte equality observed |
| thread_pool_select.test | 10 | 0.001590s | 0.001585s | 0.001551s | byte equality observed |
| write.test | 10 | 0.001236s | 0.001190s | 0.001219s | byte equality observed |
| write_at.test | 10 | 0.001329s | 0.001343s | 0.001296s | byte equality observed |
| write_at_select.test | 10 | 0.001327s | 0.001312s | 0.001280s | byte equality observed |
| write_select.test | 10 | 0.001226s | 0.001192s | 0.001173s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
