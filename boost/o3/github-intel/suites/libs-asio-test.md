# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.551440 | 3.508521 | 2.963847 | 0.001875 | 0.001622 | 0.001917 |
| any_completion_executor_select.test | RUN | 0.559221 | 3.547884 | 3.096926 | 0.001570 | 0.001727 | 0.001505 |
| any_completion_handler.test | RUN | 0.601131 | 3.164019 | 2.761971 | 0.001513 | 0.001627 | 0.001396 |
| any_completion_handler_select.test | RUN | 0.613718 | 3.227850 | 2.871779 | 0.001620 | 0.001410 | 0.001273 |
| any_io_executor.test | RUN | 0.574917 | 3.760509 | 3.260451 | 0.001788 | 0.002039 | 0.001690 |
| any_io_executor_select.test | RUN | 0.572390 | 3.664893 | 3.344268 | 0.001428 | 0.001815 | 0.001548 |
| append.test | RUN | 0.515009 | 2.987069 | 2.487198 | 0.001250 | 0.001518 | 0.001268 |
| append_select.test | RUN | 0.534922 | 3.110290 | 2.417624 | 0.001465 | 0.001599 | 0.001240 |
| as_tuple.test | RUN | 0.683879 | 3.630867 | 3.420443 | 0.001654 | 0.001467 | 0.001420 |
| as_tuple_select.test | RUN | 0.704722 | 3.553038 | 3.357726 | 0.001260 | 0.001427 | 0.001149 |
| associated_allocator.test | LINK | 0.129581 | 0.299473 | 0.348771 | — | — | — |
| associated_allocator_select.test | LINK | 0.137087 | 0.293265 | 0.361987 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.147872 | 0.318187 | 0.384537 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.151049 | 0.321758 | 0.399368 | — | — | — |
| associated_executor.test | LINK | 0.218639 | 0.552742 | 0.634791 | — | — | — |
| associated_executor_select.test | LINK | 0.215637 | 0.551858 | 0.661682 | — | — | — |
| associated_immediate_executor.test | LINK | 0.194243 | 0.512425 | 0.604982 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.197537 | 0.511591 | 0.581181 | — | — | — |
| associator.test | LINK | 0.108382 | 0.242742 | 0.294277 | — | — | — |
| associator_select.test | LINK | 0.107255 | 0.238926 | 0.302012 | — | — | — |
| awaitable.test | LINK | 0.105682 | 0.243567 | 0.297047 | — | — | — |
| awaitable_select.test | LINK | 0.111110 | 0.243870 | 0.296320 | — | — | — |
| basic_datagram_socket.test | LINK | 0.337692 | 0.774435 | 1.112808 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.339692 | 0.798710 | 1.142782 | — | — | — |
| basic_deadline_timer.test | LINK | 0.403027 | 0.905584 | 1.274092 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.422647 | 0.936585 | 1.302923 | — | — | — |
| basic_file.test | LINK | 0.112996 | 0.242838 | 0.294413 | — | — | — |
| basic_file_select.test | LINK | 0.107988 | 0.245165 | 0.295970 | — | — | — |
| basic_random_access_file.test | LINK | 0.109347 | 0.245489 | 0.287988 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.112632 | 0.249588 | 0.299485 | — | — | — |
| basic_raw_socket.test | LINK | 0.340102 | 0.780667 | 1.127530 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.348266 | 0.790202 | 1.147125 | — | — | — |
| basic_readable_pipe.test | LINK | 0.321492 | 0.738011 | 0.964206 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.346590 | 0.779764 | 1.191472 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.338914 | 0.785747 | 1.131307 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.341383 | 0.797358 | 1.147784 | — | — | — |
| basic_signal_set.test | LINK | 0.312568 | 0.716550 | 0.883499 | — | — | — |
| basic_signal_set_select.test | LINK | 0.333335 | 0.766597 | 1.100995 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.337752 | 0.783621 | 1.126588 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.345813 | 0.800290 | 1.164415 | — | — | — |
| basic_stream_file.test | LINK | 0.112614 | 0.241744 | 0.297638 | — | — | — |
| basic_stream_file_select.test | LINK | 0.112168 | 0.240639 | 0.294592 | — | — | — |
| basic_stream_socket.test | LINK | 0.341069 | 0.774697 | 1.120267 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.356177 | 0.808024 | 1.171190 | — | — | — |
| basic_streambuf.test | LINK | 0.162699 | 0.352845 | 0.428570 | — | — | — |
| basic_streambuf_select.test | LINK | 0.162022 | 0.353941 | 0.437426 | — | — | — |
| basic_waitable_timer.test | LINK | 0.319724 | 0.728345 | 1.065457 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.326865 | 0.752009 | 1.085637 | — | — | — |
| basic_writable_pipe.test | LINK | 0.323266 | 0.736581 | 0.982552 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.342663 | 0.788599 | 1.199835 | — | — | — |
| bind_allocator.test | RUN | 0.568541 | 2.999543 | 2.656415 | 0.001804 | 0.001964 | 0.001799 |
| bind_allocator_select.test | RUN | 0.583245 | 3.075343 | 2.706424 | 0.001564 | 0.001637 | 0.001595 |
| bind_cancellation_slot.test | RUN | 0.584182 | 3.028316 | 2.715950 | 0.000984 | 0.001059 | 0.000974 |
| bind_cancellation_slot_select.test | RUN | 0.563019 | 3.060907 | 2.629893 | 0.001003 | 0.001040 | 0.000967 |
| bind_executor.test | RUN | 0.393668 | 2.098623 | 1.683813 | 0.001802 | 0.001714 | 0.001643 |
| bind_executor_select.test | RUN | 0.402226 | 2.140903 | 1.672326 | 0.001593 | 0.001646 | 0.001503 |
| bind_immediate_executor.test | RUN | 0.295463 | 1.742306 | 1.072865 | 0.000953 | 0.001054 | 0.000922 |
| bind_immediate_executor_select.test | RUN | 0.303423 | 1.701861 | 1.168338 | 0.000953 | 0.001015 | 0.000940 |
| buffer.test | RUN | 0.175735 | 0.711738 | 0.628090 | 0.000979 | 0.000936 | 0.000889 |
| buffer_select.test | RUN | 0.173749 | 0.706325 | 0.623621 | 0.000989 | 0.000948 | 0.000896 |
| buffer_registration.test | LINK | 0.136770 | 0.351283 | 0.366501 | — | — | — |
| buffer_registration_select.test | LINK | 0.134426 | 0.347899 | 0.362385 | — | — | — |
| buffered_read_stream.test | RUN | 0.672083 | 4.727720 | 3.780088 | 0.001251 | 0.001628 | 0.001642 |
| buffered_read_stream_select.test | RUN | 0.683330 | 4.741458 | 3.566297 | 0.001205 | 0.001764 | 0.001777 |
| buffered_stream.test | RUN | 0.936288 | 7.401239 | 6.654594 | 0.001781 | 0.001681 | 0.001434 |
| buffered_stream_select.test | RUN | 0.992847 | 7.521198 | 6.424038 | 0.001737 | 0.001818 | 0.001613 |
| buffered_write_stream.test | RUN | 1.135812 | 6.372153 | 5.655860 | 0.001765 | 0.001654 | 0.001545 |
| buffered_write_stream_select.test | RUN | 1.143167 | 6.498664 | 5.444715 | 0.001664 | 0.001736 | 0.001586 |
| buffers_iterator.test | RUN | 0.322027 | 0.575079 | 0.900503 | 0.001085 | 0.001380 | 0.001366 |
| buffers_iterator_select.test | RUN | 0.315313 | 0.568518 | 0.908770 | 0.001189 | 0.001452 | 0.001198 |
| cancel_after.test | RUN | 0.928635 | 4.964675 | 4.156966 | 0.003771 | 0.003988 | 0.003797 |
| cancel_after_select.test | RUN | 0.937621 | 4.964831 | 4.098513 | 0.003612 | 0.003786 | 0.003597 |
| cancel_at.test | RUN | 0.877062 | 4.425872 | 4.128674 | 0.003422 | 0.003300 | 0.003343 |
| cancel_at_select.test | RUN | 0.842482 | 4.371516 | 4.078485 | 0.003358 | 0.003176 | 0.003238 |
| cancellation_signal.test | LINK | 0.094173 | 0.207946 | 0.328874 | — | — | — |
| cancellation_signal_select.test | LINK | 0.094466 | 0.205877 | 0.345599 | — | — | — |
| cancellation_state.test | LINK | 0.095392 | 0.204246 | 0.383268 | — | — | — |
| cancellation_state_select.test | LINK | 0.121011 | 0.204679 | 0.376210 | — | — | — |
| cancellation_type.test | LINK | 0.105544 | 0.161563 | 0.297867 | — | — | — |
| cancellation_type_select.test | LINK | 0.105765 | 0.161919 | 0.296925 | — | — | — |
| co_composed.test | RUN | 0.106405 | 0.160659 | 0.293801 | 0.001260 | 0.000970 | 0.001407 |
| co_composed_select.test | RUN | 0.101695 | 0.168575 | 0.298282 | 0.001382 | 0.001208 | 0.001226 |
| co_spawn.test | LINK | 0.107550 | 0.180524 | 0.298062 | — | — | — |
| co_spawn_select.test | LINK | 0.107522 | 0.246127 | 0.293031 | — | — | — |
| completion_condition.test | LINK | 0.138880 | 0.369187 | 0.405922 | — | — | — |
| completion_condition_select.test | LINK | 0.137561 | 0.374174 | 0.405927 | — | — | — |
| compose.test | RUN | 0.704917 | 3.801010 | 3.370327 | 0.001913 | 0.001944 | 0.001921 |
| compose_select.test | RUN | 0.711975 | 3.761134 | 3.329496 | 0.001428 | 0.001643 | 0.001258 |
| composed.test | RUN | 0.701026 | 3.720129 | 3.326937 | 0.001532 | 0.001611 | 0.001612 |
| composed_select.test | RUN | 0.677730 | 3.694637 | 3.305773 | 0.001479 | 0.001347 | 0.001438 |
| config.test | RUN | 0.340802 | 2.420761 | 1.483399 | 0.001436 | 0.001511 | 0.001572 |
| config_select.test | RUN | 0.372540 | 2.579202 | 1.619035 | 0.001316 | 0.001344 | 0.001424 |
| connect.test | LINK | 1.120230 | 8.249673 | 7.137266 | — | — | — |
| connect_select.test | LINK | 1.138230 | 8.173504 | 7.070285 | — | — | — |
| connect_pipe.test | RUN | 0.587920 | 3.055627 | 2.629247 | 0.001219 | 0.001763 | 0.001371 |
| connect_pipe_select.test | RUN | 0.613704 | 3.238988 | 2.784671 | 0.001225 | 0.001660 | 0.001456 |
| consign.test | RUN | 0.517554 | 3.036554 | 2.420311 | 0.001543 | 0.001522 | 0.001306 |
| consign_select.test | RUN | 0.525442 | 3.112981 | 2.380437 | 0.001128 | 0.001305 | 0.001246 |
| coroutine.test | LINK | 0.116917 | 0.290406 | 0.332117 | — | — | — |
| coroutine_select.test | LINK | 0.117079 | 0.292440 | 0.332100 | — | — | — |
| deadline_timer.test | RUN | 0.766996 | 3.859347 | 3.446539 | 0.002776 | 0.002679 | 0.003027 |
| deadline_timer_select.test | RUN | 0.771710 | 3.827393 | 3.498714 | 0.002708 | 0.003534 | 0.002832 |
| deferred.test | RUN | 0.119260 | 0.268487 | 0.335663 | 0.001412 | 0.001359 | 0.001329 |
| deferred_select.test | RUN | 0.117487 | 0.262584 | 0.321861 | 0.001308 | 0.001420 | 0.001224 |
| detached.test | LINK | 0.131744 | 0.296842 | 0.358938 | — | — | — |
| detached_select.test | LINK | 0.131475 | 0.290562 | 0.356443 | — | — | — |
| disposition.test | RUN | 0.139977 | 0.722490 | 0.677664 | 0.000946 | 0.001471 | 0.001436 |
| disposition_select.test | RUN | 0.130721 | 0.718625 | 0.664834 | 0.000944 | 0.001625 | 0.001412 |
| error.test | RUN | 0.116360 | 0.691683 | 0.625779 | 0.000937 | 0.001409 | 0.001397 |
| error_select.test | RUN | 0.117299 | 0.692590 | 0.603073 | 0.000942 | 0.001609 | 0.001300 |
| file_base.test | LINK | 0.145726 | 0.569727 | 0.662171 | — | — | — |
| file_base_select.test | LINK | 0.147753 | 0.559500 | 0.592156 | — | — | — |
| fwd_first.test | LINK | 0.335697 | 0.930823 | 1.177551 | — | — | — |
| fwd_last.test | LINK | 0.333978 | 0.795805 | 1.169165 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.125354 | 0.325281 | 0.421145 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.124367 | 0.328572 | 0.418220 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.567000 | 3.098062 | 2.497773 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.565572 | 3.178481 | 2.445922 | — | — | — |
| generic_raw_protocol.test | LINK | 0.566881 | 3.081771 | 2.484834 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.562702 | 3.155451 | 2.437017 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.489579 | 2.586658 | 2.096345 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.488210 | 2.603856 | 2.067808 | — | — | — |
| generic_stream_protocol.test | LINK | 0.522064 | 2.778724 | 2.214042 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.523581 | 2.817687 | 2.194845 | — | — | — |
| high_resolution_timer.test | LINK | 0.213431 | 0.500839 | 0.651576 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.216041 | 0.504722 | 0.658533 | — | — | — |
| immediate.test | LINK | 0.145739 | 0.374734 | 0.398384 | — | — | — |
| immediate_select.test | LINK | 0.147118 | 0.374693 | 0.396520 | — | — | — |
| inline_executor.test | RUN | 0.181517 | 0.578873 | 0.602958 | 0.000995 | 0.000948 | 0.000874 |
| inline_executor_select.test | RUN | 0.180719 | 0.581516 | 0.602041 | 0.000989 | 0.000969 | 0.000883 |
| inline_or_executor.test | RUN | 0.302075 | 1.784987 | 1.216754 | 0.000938 | 0.001081 | 0.000964 |
| inline_or_executor_select.test | RUN | 0.309871 | 1.837953 | 1.310286 | 0.000926 | 0.000964 | 0.000927 |
| io_context.test | RUN | 0.445872 | 2.724342 | 2.161780 | 0.001922 | 0.002018 | 0.001938 |
| io_context_select.test | RUN | 0.450762 | 2.697840 | 2.130415 | 0.001614 | 0.001918 | 0.001842 |
| io_context_strand.test | RUN | 0.425625 | 2.295382 | 1.869088 | 0.001688 | 0.001686 | 0.001720 |
| io_context_strand_select.test | RUN | 0.432254 | 2.279632 | 1.843875 | 0.001610 | 0.001703 | 0.001656 |
| ip_address.test | LINK | 0.147718 | 0.520252 | 0.515869 | — | — | — |
| ip_address_select.test | LINK | 0.147423 | 0.513718 | 0.510001 | — | — | — |
| ip_address_v4.test | LINK | 0.151575 | 0.547757 | 0.835652 | — | — | — |
| ip_address_v4_select.test | LINK | 0.152014 | 0.546158 | 0.860178 | — | — | — |
| ip_address_v6.test | LINK | 0.173055 | 0.724295 | 1.104908 | — | — | — |
| ip_address_v6_select.test | LINK | 0.173422 | 0.722002 | 1.113632 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.128558 | 0.338520 | 0.719965 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.127569 | 0.341066 | 0.700681 | — | — | — |
| ip_basic_resolver.test | LINK | 0.213151 | 0.489765 | 1.055550 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.216441 | 0.499903 | 1.103671 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.071716 | 0.159411 | 0.299734 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.071879 | 0.157532 | 0.293946 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.128997 | 0.408910 | 0.696461 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.128754 | 0.478485 | 0.685764 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.124132 | 0.378136 | 0.666832 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.124351 | 0.474450 | 0.670323 | — | — | — |
| ip_host_name.test | RUN | 0.132751 | 0.644550 | 0.760999 | 0.000976 | 0.001226 | 0.001325 |
| ip_host_name_select.test | RUN | 0.132690 | 0.653393 | 0.750348 | 0.000907 | 0.001288 | 0.001175 |
| ip_icmp.test | RUN | 0.707885 | 6.510965 | 5.038615 | 0.000994 | 0.001487 | 0.001281 |
| ip_icmp_select.test | RUN | 0.708328 | 6.578508 | 4.984304 | 0.000968 | 0.001435 | 0.001247 |
| ip_multicast.test | RUN | 0.391974 | 3.198451 | 2.818383 | 0.001059 | 0.001406 | 0.001323 |
| ip_multicast_select.test | RUN | 0.396710 | 3.148822 | 2.772756 | 0.000979 | 0.001468 | 0.001228 |
| ip_resolver_query_base.test | LINK | 0.083019 | 0.267353 | 0.309589 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.082546 | 0.264360 | 0.302481 | — | — | — |
| ip_tcp.test | RUN | 1.063462 | 9.537901 | 7.691432 | 0.001248 | 0.001894 | 0.001738 |
| ip_tcp_select.test | RUN | 1.064670 | 10.006477 | 7.554948 | 0.001284 | 0.001978 | 0.001660 |
| ip_udp.test | RUN | 0.754101 | 6.863989 | 5.317674 | 0.001024 | 0.001720 | 0.001350 |
| ip_udp_select.test | RUN | 0.750544 | 6.928652 | 5.230189 | 0.001072 | 0.001570 | 0.001321 |
| ip_unicast.test | RUN | 0.358365 | 2.931240 | 2.439766 | 0.000993 | 0.001467 | 0.001405 |
| ip_unicast_select.test | RUN | 0.359252 | 2.911302 | 2.414274 | 0.001021 | 0.001359 | 0.001261 |
| ip_v6_only.test | RUN | 0.372922 | 2.961491 | 2.562725 | 0.001072 | 0.001398 | 0.001384 |
| ip_v6_only_select.test | RUN | 0.378509 | 3.118448 | 2.519194 | 0.000922 | 0.001300 | 0.001443 |
| is_read_buffered.test | RUN | 0.247173 | 0.885701 | 1.338157 | 0.000902 | 0.001196 | 0.001073 |
| is_read_buffered_select.test | RUN | 0.252724 | 0.890787 | 1.345666 | 0.000852 | 0.001329 | 0.001273 |
| is_write_buffered.test | RUN | 0.250345 | 0.879848 | 1.270676 | 0.000919 | 0.001240 | 0.001262 |
| is_write_buffered_select.test | RUN | 0.252731 | 0.898147 | 1.311826 | 0.000854 | 0.001379 | 0.001120 |
| local_basic_endpoint.test | LINK | 0.126133 | 0.494915 | 0.665518 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.124126 | 0.485297 | 0.662750 | — | — | — |
| local_connect_pair.test | LINK | 0.345393 | 2.955660 | 2.328915 | — | — | — |
| local_connect_pair_select.test | LINK | 0.350265 | 2.943437 | 2.337949 | — | — | — |
| local_datagram_protocol.test | LINK | 0.477000 | 3.893758 | 3.345296 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.486789 | 3.883502 | 3.249534 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.486244 | 3.818430 | 3.305295 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.485843 | 3.894406 | 3.316331 | — | — | — |
| local_stream_protocol.test | LINK | 0.447212 | 3.672014 | 3.176639 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.455862 | 3.667018 | 3.096795 | — | — | — |
| placeholders.test | LINK | 0.077561 | 0.265567 | 0.328631 | — | — | — |
| placeholders_select.test | LINK | 0.076764 | 0.266555 | 0.330025 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.218928 | 0.746423 | 0.975767 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.225143 | 0.787469 | 1.193756 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.217136 | 0.756348 | 0.972812 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.224138 | 0.799846 | 1.184566 | — | — | — |
| posix_descriptor_base.test | LINK | 0.084613 | 0.272825 | 0.323340 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.084049 | 0.275123 | 0.318997 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.478896 | 3.659810 | 3.073759 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.482542 | 3.755215 | 3.155807 | — | — | — |
| prepend.test | RUN | 0.490126 | 3.008693 | 2.452136 | 0.001266 | 0.001573 | 0.001326 |
| prepend_select.test | RUN | 0.518122 | 3.050154 | 2.439347 | 0.001290 | 0.001439 | 0.001284 |
| random_access_file.test | LINK | 0.287396 | 0.674773 | 0.785093 | — | — | — |
| random_access_file_select.test | LINK | 0.302109 | 0.720247 | 0.989580 | — | — | — |
| read.test | RUN | 1.687136 | 18.517262 | 13.850538 | 0.001810 | 0.002024 | 0.001770 |
| read_select.test | RUN | 1.722272 | 18.544141 | 14.025801 | 0.001717 | 0.001718 | 0.001788 |
| read_at.test | RUN | 1.694235 | 24.740737 | 18.834959 | 0.002113 | 0.002562 | 0.002018 |
| read_at_select.test | RUN | 1.715359 | 24.634493 | 18.759911 | 0.002091 | 0.002342 | 0.002024 |
| read_until.test | RUN | 0.884407 | 7.296926 | 5.143309 | 0.001392 | 0.001659 | 0.001416 |
| read_until_select.test | RUN | 0.892913 | 7.259342 | 5.335389 | 0.001419 | 0.001801 | 0.001330 |
| readable_pipe.test | LINK | 0.542613 | 3.026508 | 2.405589 | — | — | — |
| readable_pipe_select.test | LINK | 0.559541 | 3.162131 | 2.578180 | — | — | — |
| recycling_allocator.test | RUN | 0.157875 | 0.427056 | 0.475501 | 0.001079 | 0.001391 | 0.001110 |
| recycling_allocator_select.test | RUN | 0.159279 | 0.421583 | 0.466957 | 0.001192 | 0.001235 | 0.001109 |
| redirect_disposition.test | LINK | 0.711863 | 4.203027 | 3.727349 | — | — | — |
| redirect_disposition_select.test | LINK | 0.716699 | 4.125886 | 3.666824 | — | — | — |
| redirect_error.test | LINK | 0.635224 | 3.483035 | 3.210378 | — | — | — |
| redirect_error_select.test | LINK | 0.641304 | 3.523735 | 3.240947 | — | — | — |
| registered_buffer.test | LINK | 0.152621 | 0.343934 | 0.428525 | — | — | — |
| registered_buffer_select.test | LINK | 0.151826 | 0.344584 | 0.449697 | — | — | — |
| signal_set.test | RUN | 0.527359 | 2.973405 | 2.302515 | 0.001289 | 0.001373 | 0.001163 |
| signal_set_select.test | RUN | 0.545553 | 3.070032 | 2.488834 | 0.001307 | 0.001278 | 0.001338 |
| signal_set_base.test | LINK | 0.122244 | 0.266957 | 0.310325 | — | — | — |
| signal_set_base_select.test | LINK | 0.120786 | 0.268019 | 0.306163 | — | — | — |
| socket_base.test | RUN | 0.639149 | 4.290886 | 3.484295 | 0.001302 | 0.001489 | 0.001326 |
| socket_base_select.test | RUN | 0.643445 | 4.244900 | 3.423440 | 0.001357 | 0.001568 | 0.001209 |
| spawn.test | RUN | 1.130155 | 7.063843 | 6.009564 | 0.001469 | 0.001676 | 0.001582 |
| spawn_select.test | RUN | 1.135386 | 7.047387 | 5.947927 | 0.001516 | 0.001535 | 0.001514 |
| static_thread_pool.test | RUN | 0.278628 | 0.646674 | 0.777936 | 0.001335 | 0.001293 | 0.001244 |
| static_thread_pool_select.test | RUN | 0.286761 | 0.695475 | 0.983952 | 0.001150 | 0.001423 | 0.001253 |
| steady_timer.test | LINK | 0.313247 | 0.724755 | 1.097202 | — | — | — |
| steady_timer_select.test | LINK | 0.320984 | 0.741758 | 1.113427 | — | — | — |
| strand.test | RUN | 0.700723 | 3.982868 | 3.573099 | 0.002096 | 0.002066 | 0.001939 |
| strand_select.test | RUN | 0.703762 | 3.891945 | 3.517698 | 0.001524 | 0.002027 | 0.001640 |
| stream_file.test | LINK | 0.290730 | 0.676209 | 0.830188 | — | — | — |
| stream_file_select.test | LINK | 0.302060 | 0.700210 | 1.012639 | — | — | — |
| streambuf.test | RUN | 0.181215 | 0.425498 | 0.564484 | 0.000945 | 0.000952 | 0.001237 |
| streambuf_select.test | RUN | 0.180607 | 0.370508 | 0.557494 | 0.000938 | 0.000956 | 0.001215 |
| system_timer.test | LINK | 0.452208 | 2.520729 | 2.109495 | — | — | — |
| system_timer_select.test | LINK | 0.456210 | 2.487344 | 2.007277 | — | — | — |
| system_context.test | LINK | 0.193288 | 0.421655 | 0.474604 | — | — | — |
| system_context_select.test | LINK | 0.199615 | 0.455289 | 0.591230 | — | — | — |
| system_executor.test | LINK | 0.263816 | 1.424972 | 0.967491 | — | — | — |
| system_executor_select.test | LINK | 0.273123 | 1.404472 | 1.060319 | — | — | — |
| this_coro.test | LINK | 0.072063 | 0.159744 | 0.185536 | — | — | — |
| this_coro_select.test | LINK | 0.072655 | 0.161984 | 0.188308 | — | — | — |
| thread_pool.test | RUN | 0.316442 | 1.844918 | 1.243854 | 0.001716 | 0.001564 | 0.001572 |
| thread_pool_select.test | RUN | 0.324883 | 1.866435 | 1.356800 | 0.001606 | 0.001587 | 0.001468 |
| time_traits.test | LINK | 0.161505 | 0.330857 | 0.375646 | — | — | — |
| time_traits_select.test | LINK | 0.161183 | 0.383493 | 0.375595 | — | — | — |
| ts_buffer.test | LINK | 0.156032 | 0.470680 | 0.397873 | — | — | — |
| ts_buffer_select.test | LINK | 0.154619 | 0.525839 | 0.400843 | — | — | — |
| ts_executor.test | LINK | 0.222500 | 0.793440 | 0.625036 | — | — | — |
| ts_executor_select.test | LINK | 0.232688 | 0.821641 | 0.760378 | — | — | — |
| ts_internet.test | LINK | 0.243705 | 0.859178 | 0.874572 | — | — | — |
| ts_internet_select.test | LINK | 0.248664 | 0.873104 | 1.125185 | — | — | — |
| ts_io_context.test | LINK | 0.197415 | 0.650396 | 0.774442 | — | — | — |
| ts_io_context_select.test | LINK | 0.206407 | 0.700663 | 0.985454 | — | — | — |
| ts_net.test | LINK | 0.287293 | 1.025199 | 1.553861 | — | — | — |
| ts_net_select.test | LINK | 0.294236 | 1.055922 | 1.590195 | — | — | — |
| ts_netfwd.test | LINK | 0.288128 | 1.021883 | 1.561199 | — | — | — |
| ts_netfwd_select.test | LINK | 0.296511 | 1.054536 | 1.616842 | — | — | — |
| ts_socket.test | LINK | 0.237481 | 0.810263 | 1.193725 | — | — | — |
| ts_socket_select.test | LINK | 0.242973 | 0.822496 | 1.199777 | — | — | — |
| ts_timer.test | LINK | 0.211318 | 0.722082 | 1.038370 | — | — | — |
| ts_timer_select.test | LINK | 0.213955 | 0.750543 | 1.061711 | — | — | — |
| use_awaitable.test | LINK | 0.070378 | 0.246982 | 0.295644 | — | — | — |
| use_awaitable_select.test | LINK | 0.074885 | 0.237538 | 0.294858 | — | — | — |
| wait_traits.test | LINK | 0.071120 | 0.242449 | 0.293593 | — | — | — |
| wait_traits_select.test | LINK | 0.071638 | 0.245140 | 0.288087 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.070852 | 0.237396 | 0.296509 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.071276 | 0.240839 | 0.292460 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.071446 | 0.233466 | 0.289490 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.070808 | 0.243237 | 0.294679 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.071659 | 0.238867 | 0.294592 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.071371 | 0.243106 | 0.292250 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.072735 | 0.245435 | 0.292671 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.072568 | 0.236911 | 0.291566 | — | — | — |
| windows_object_handle.test | LINK | 0.199227 | 0.663465 | 0.796310 | — | — | — |
| windows_object_handle_select.test | LINK | 0.208079 | 0.708790 | 0.976868 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.207557 | 0.704067 | 0.862824 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.215890 | 0.748321 | 1.053884 | — | — | — |
| windows_random_access_handle.test | LINK | 0.200357 | 0.661682 | 0.791570 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.207912 | 0.708062 | 0.995194 | — | — | — |
| windows_stream_handle.test | LINK | 0.204381 | 0.674352 | 0.778059 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.210046 | 0.710426 | 0.985671 | — | — | — |
| writable_pipe.test | LINK | 0.383924 | 2.973815 | 2.564575 | — | — | — |
| writable_pipe_select.test | LINK | 0.412735 | 3.101244 | 2.623810 | — | — | — |
| write.test | RUN | 1.694659 | 15.481468 | 13.888116 | 0.001820 | 0.001820 | 0.001699 |
| write_select.test | RUN | 1.706914 | 15.439851 | 13.888812 | 0.001792 | 0.001837 | 0.001716 |
| write_at.test | RUN | 1.740171 | 21.050060 | 17.651563 | 0.001908 | 0.001998 | 0.001856 |
| write_at_select.test | RUN | 1.760882 | 20.856652 | 17.539882 | 0.001847 | 0.001911 | 0.001849 |
| any_executor.test | RUN | 0.688246 | 6.852087 | 5.619949 | 0.001479 | 0.001722 | 0.001478 |
| blocking.test | RUN | 1.489189 | 8.970098 | 11.539485 | 0.003483 | 0.003245 | 0.003382 |
| blocking_adaptation.test | RUN | 0.728418 | 3.813086 | 5.248722 | 0.002038 | 0.001958 | 0.002052 |
| context_as.test | RUN | 0.432441 | 2.704961 | 1.733724 | 0.001358 | 0.001394 | 0.001259 |
| executor.test | RUN | 0.111191 | 0.247250 | 0.306028 | 0.001196 | 0.001434 | 0.001123 |
| inline_exception_handling.test | RUN | 1.449960 | 8.526395 | 11.059961 | 0.002402 | 0.002284 | 0.002294 |
| invocable_archetype.test | RUN | 0.109303 | 0.240868 | 0.287040 | 0.001302 | 0.001151 | 0.001140 |
| mapping.test | RUN | 1.400664 | 8.207952 | 11.438014 | 0.002461 | 0.002420 | 0.002450 |
| outstanding_work.test | RUN | 0.675112 | 3.488552 | 4.870549 | 0.002031 | 0.001968 | 0.002174 |
| prefer_only.test | RUN | 0.221449 | 1.424389 | 1.098638 | 0.001300 | 0.001244 | 0.001218 |
| relationship.test | RUN | 0.525847 | 3.494142 | 4.980876 | 0.001526 | 0.002165 | 0.001498 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.985×, 1.001× | 1.019× |
| clang | 0.993× | 0.994×, 0.993× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001209s | 0.001208s | 0.001287s | byte equality observed |
| any_completion_executor_select.test | 7 | 0.001195s | 0.001208s | 0.001240s | byte equality observed |
| any_completion_handler.test | 10 | 0.001026s | 0.001022s | 0.000968s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001004s | 0.001015s | 0.000991s | byte equality observed |
| any_io_executor.test | 5 | 0.001225s | 0.001225s | 0.001197s | byte equality observed |
| any_io_executor_select.test | 10 | 0.001231s | 0.001230s | 0.001210s | byte equality observed |
| append.test | 10 | 0.000968s | 0.000973s | 0.000944s | byte equality observed |
| append_select.test | 8 | 0.000963s | 0.000954s | 0.000938s | byte equality observed |
| as_tuple.test | 10 | 0.001043s | 0.001035s | 0.001015s | byte equality observed |
| as_tuple_select.test | 10 | 0.000972s | 0.000965s | 0.000897s | byte equality observed |
| bind_allocator.test | 1 | 0.001501s | 0.001519s | 0.001471s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001190s | 0.001187s | 0.001105s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000905s | 0.000908s | 0.000870s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000805s | 0.000810s | 0.000794s | byte equality observed |
| bind_executor.test | 1 | 0.001526s | 0.001452s | 0.001433s | byte equality observed |
| bind_executor_select.test | 1 | 0.001757s | 0.001779s | 0.001728s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000910s | 0.000894s | 0.000894s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000864s | 0.000873s | 0.000850s | byte equality observed |
| buffer.test | 10 | 0.000816s | 0.000844s | 0.000803s | byte equality observed |
| buffer_select.test | 10 | 0.000833s | 0.000825s | 0.000826s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001031s | 0.001019s | 0.001024s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001013s | 0.001023s | 0.001016s | byte equality observed |
| buffered_stream.test | 10 | 0.001007s | 0.001024s | 0.001020s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001019s | 0.001010s | 0.001013s | byte equality observed |
| buffered_write_stream.test | 10 | 0.000999s | 0.001009s | 0.001004s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.000987s | 0.001013s | 0.000977s | byte equality observed |
| buffers_iterator.test | 10 | 0.000800s | 0.000816s | 0.000824s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000784s | 0.000775s | 0.000755s | byte equality observed |
| cancel_after.test | 1 | 0.003381s | 0.003312s | 0.003260s | byte equality observed |
| cancel_after_select.test | 1 | 0.002841s | 0.002790s | 0.002823s | byte equality observed |
| cancel_at.test | 1 | 0.003492s | 0.003494s | 0.003467s | byte equality observed |
| cancel_at_select.test | 1 | 0.003347s | 0.003569s | 0.003354s | byte equality observed |
| co_composed.test | 10 | 0.000865s | 0.000861s | 0.000838s | byte equality observed |
| co_composed_select.test | 10 | 0.000791s | 0.000764s | 0.000791s | byte equality observed |
| compose.test | 1 | 0.001558s | 0.001535s | 0.001622s | byte equality observed |
| compose_select.test | 1 | 0.001257s | 0.001229s | 0.001221s | byte equality observed |
| composed.test | 1 | 0.001838s | 0.001866s | 0.001792s | byte equality observed |
| composed_select.test | 1 | 0.001471s | 0.001453s | 0.001401s | byte equality observed |
| config.test | 10 | 0.000923s | 0.000924s | 0.000880s | byte equality observed |
| config_select.test | 10 | 0.000872s | 0.000868s | 0.000858s | byte equality observed |
| connect_pipe.test | 10 | 0.000890s | 0.000892s | 0.000911s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000872s | 0.000872s | 0.000890s | byte equality observed |
| consign.test | 10 | 0.000878s | 0.000873s | 0.000880s | byte equality observed |
| consign_select.test | 10 | 0.000844s | 0.000843s | 0.000817s | byte equality observed |
| deadline_timer.test | 1 | 0.002395s | 0.002358s | 0.002255s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002044s | 0.002048s | 0.002014s | byte equality observed |
| deferred.test | 10 | 0.000833s | 0.000829s | 0.000829s | byte equality observed |
| deferred_select.test | 10 | 0.000744s | 0.000728s | 0.000753s | byte equality observed |
| disposition.test | 10 | 0.000780s | 0.000771s | 0.000767s | byte equality observed |
| disposition_select.test | 10 | 0.000781s | 0.000773s | 0.000777s | byte equality observed |
| error.test | 10 | 0.000760s | 0.000755s | 0.000754s | byte equality observed |
| error_select.test | 10 | 0.000772s | 0.000743s | 0.000766s | byte equality observed |
| inline_executor.test | 10 | 0.000770s | 0.000754s | 0.000757s | byte equality observed |
| inline_executor_select.test | 10 | 0.000768s | 0.000766s | 0.000767s | byte equality observed |
| inline_or_executor.test | 10 | 0.000786s | 0.000771s | 0.000770s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000775s | 0.000760s | 0.000770s | byte equality observed |
| io_context.test | 1 | 0.001856s | 0.001793s | 0.001867s | byte equality observed |
| io_context_select.test | 1 | 0.002187s | 0.002131s | 0.002163s | byte equality observed |
| io_context_strand.test | 1 | 0.002145s | 0.002056s | 0.002182s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001803s | 0.001758s | 0.001826s | byte equality observed |
| ip_host_name.test | 10 | 0.000836s | 0.000823s | 0.000833s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000754s | 0.000766s | 0.000759s | byte equality observed |
| ip_icmp.test | 10 | 0.000778s | 0.000772s | 0.000761s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000778s | 0.000786s | 0.000757s | byte equality observed |
| ip_multicast.test | 10 | 0.000855s | 0.000837s | 0.000832s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000826s | 0.000834s | 0.000816s | byte equality observed |
| ip_tcp.test | 10 | 0.001051s | 0.001039s | 0.001030s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001009s | 0.001004s | 0.000991s | byte equality observed |
| ip_udp.test | 10 | 0.000861s | 0.000855s | 0.000844s | byte equality observed |
| ip_udp_select.test | 10 | 0.000852s | 0.000844s | 0.000833s | byte equality observed |
| ip_unicast.test | 10 | 0.000817s | 0.000812s | 0.000807s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000802s | 0.000796s | 0.000793s | byte equality observed |
| ip_v6_only.test | 10 | 0.000813s | 0.000806s | 0.000802s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000800s | 0.000805s | 0.000799s | byte equality observed |
| is_read_buffered.test | 10 | 0.000749s | 0.000726s | 0.000742s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000752s | 0.000740s | 0.000747s | byte equality observed |
| is_write_buffered.test | 10 | 0.000750s | 0.000741s | 0.000728s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000751s | 0.000747s | 0.000729s | byte equality observed |
| prepend.test | 10 | 0.000806s | 0.000825s | 0.000795s | byte equality observed |
| prepend_select.test | 10 | 0.000788s | 0.000807s | 0.000777s | byte equality observed |
| read.test | 10 | 0.001099s | 0.001165s | 0.001063s | byte equality observed |
| read_at.test | 10 | 0.001316s | 0.001425s | 0.001312s | byte equality observed |
| read_at_select.test | 10 | 0.001326s | 0.001474s | 0.001295s | byte equality observed |
| read_select.test | 10 | 0.001108s | 0.001174s | 0.001060s | byte equality observed |
| read_until.test | 10 | 0.000908s | 0.000970s | 0.000878s | byte equality observed |
| read_until_select.test | 10 | 0.000909s | 0.000976s | 0.000884s | byte equality observed |
| recycling_allocator.test | 10 | 0.000783s | 0.000811s | 0.000749s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000823s | 0.000842s | 0.000790s | byte equality observed |
| signal_set.test | 10 | 0.000843s | 0.000846s | 0.000826s | byte equality observed |
| signal_set_select.test | 10 | 0.000837s | 0.000828s | 0.000815s | byte equality observed |
| socket_base.test | 10 | 0.000910s | 0.000920s | 0.000902s | byte equality observed |
| socket_base_select.test | 10 | 0.000887s | 0.000882s | 0.000910s | byte equality observed |
| spawn.test | 10 | 0.000996s | 0.000980s | 0.000985s | byte equality observed |
| spawn_select.test | 10 | 0.000994s | 0.000989s | 0.000973s | byte equality observed |
| static_thread_pool.test | 10 | 0.000821s | 0.000801s | 0.000817s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000773s | 0.000771s | 0.000786s | byte equality observed |
| strand.test | 1 | 0.001754s | 0.001783s | 0.001818s | byte equality observed |
| strand_select.test | 1 | 0.001445s | 0.001471s | 0.001481s | byte equality observed |
| streambuf.test | 10 | 0.000862s | 0.000875s | 0.000866s | byte equality observed |
| streambuf_select.test | 10 | 0.000845s | 0.000829s | 0.000851s | byte equality observed |
| thread_pool.test | 10 | 0.001575s | 0.001580s | 0.001580s | byte equality observed |
| thread_pool_select.test | 10 | 0.001550s | 0.001584s | 0.001549s | byte equality observed |
| write.test | 10 | 0.001209s | 0.001157s | 0.001185s | byte equality observed |
| write_at.test | 10 | 0.001309s | 0.001306s | 0.001275s | byte equality observed |
| write_at_select.test | 10 | 0.001299s | 0.001328s | 0.001285s | byte equality observed |
| write_select.test | 10 | 0.001190s | 0.001134s | 0.001192s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
