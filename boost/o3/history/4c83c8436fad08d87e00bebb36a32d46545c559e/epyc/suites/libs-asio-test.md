# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.822920 | 5.101050 | 5.228022 | 0.002917 | 0.002900 | 0.002786 |
| any_completion_executor_select.test | RUN | 0.859452 | 5.079044 | 5.728123 | 0.002760 | 0.002536 | 0.002748 |
| any_completion_handler.test | RUN | 0.985923 | 4.458977 | 4.958733 | 0.002105 | 0.002003 | 0.002253 |
| any_completion_handler_select.test | RUN | 0.957362 | 4.620693 | 4.992997 | 0.002028 | 0.002358 | 0.002382 |
| any_io_executor.test | RUN | 0.891400 | 5.382916 | 5.723218 | 0.002698 | 0.002863 | 0.003034 |
| any_io_executor_select.test | RUN | 0.911607 | 5.274048 | 6.238996 | 0.002374 | 0.002767 | 0.002986 |
| append.test | RUN | 0.812466 | 4.267896 | 4.238338 | 0.001634 | 0.002218 | 0.002176 |
| append_select.test | RUN | 0.837948 | 4.347179 | 4.406968 | 0.002025 | 0.002210 | 0.002174 |
| as_tuple.test | RUN | 1.036484 | 5.110940 | 5.938125 | 0.002140 | 0.002314 | 0.002366 |
| as_tuple_select.test | RUN | 1.040600 | 5.103469 | 5.937520 | 0.001996 | 0.001899 | 0.002034 |
| associated_allocator.test | LINK | 0.226181 | 0.465667 | 0.746257 | — | — | — |
| associated_allocator_select.test | LINK | 0.243865 | 0.486907 | 0.752310 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.246194 | 0.529129 | 0.810911 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.250825 | 0.544690 | 0.789245 | — | — | — |
| associated_executor.test | LINK | 0.358822 | 0.883679 | 1.281044 | — | — | — |
| associated_executor_select.test | LINK | 0.360926 | 0.901389 | 1.198066 | — | — | — |
| associated_immediate_executor.test | LINK | 0.333751 | 0.803698 | 1.139032 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.335789 | 0.816565 | 1.084401 | — | — | — |
| associator.test | LINK | 0.187798 | 0.380980 | 0.609360 | — | — | — |
| associator_select.test | LINK | 0.183231 | 0.388177 | 0.561687 | — | — | — |
| awaitable.test | LINK | 0.188443 | 0.392000 | 0.556372 | — | — | — |
| awaitable_select.test | LINK | 0.184435 | 0.379553 | 0.597722 | — | — | — |
| basic_datagram_socket.test | LINK | 0.555482 | 1.203531 | 2.325023 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.567029 | 1.246624 | 2.395478 | — | — | — |
| basic_deadline_timer.test | LINK | 0.668855 | 1.455170 | 2.648199 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.681112 | 1.486484 | 2.689769 | — | — | — |
| basic_file.test | LINK | 0.186249 | 0.397710 | 0.596338 | — | — | — |
| basic_file_select.test | LINK | 0.186480 | 0.389228 | 0.562777 | — | — | — |
| basic_random_access_file.test | LINK | 0.187332 | 0.378304 | 0.560373 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.185286 | 0.378508 | 0.572719 | — | — | — |
| basic_raw_socket.test | LINK | 0.566420 | 1.229435 | 2.325127 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.571568 | 1.259288 | 2.361398 | — | — | — |
| basic_readable_pipe.test | LINK | 0.553932 | 1.174130 | 1.980021 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.565629 | 1.246171 | 2.448578 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.558682 | 1.222373 | 2.275668 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.570802 | 1.262534 | 2.368811 | — | — | — |
| basic_signal_set.test | LINK | 0.516493 | 1.120911 | 1.758608 | — | — | — |
| basic_signal_set_select.test | LINK | 0.547224 | 1.207658 | 2.190066 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.567214 | 1.228240 | 2.238705 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.582443 | 1.285999 | 2.320676 | — | — | — |
| basic_stream_file.test | LINK | 0.184663 | 0.385141 | 0.618667 | — | — | — |
| basic_stream_file_select.test | LINK | 0.188105 | 0.389139 | 0.614521 | — | — | — |
| basic_stream_socket.test | LINK | 0.561045 | 1.228544 | 2.257362 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.571097 | 1.283267 | 2.341060 | — | — | — |
| basic_streambuf.test | LINK | 0.281482 | 0.554780 | 0.924489 | — | — | — |
| basic_streambuf_select.test | LINK | 0.286649 | 0.576202 | 0.919737 | — | — | — |
| basic_waitable_timer.test | LINK | 0.528520 | 1.149598 | 2.153696 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.532099 | 1.186975 | 2.226091 | — | — | — |
| basic_writable_pipe.test | LINK | 0.538286 | 1.171999 | 1.926159 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.564081 | 1.245662 | 2.462305 | — | — | — |
| bind_allocator.test | RUN | 0.881781 | 4.275843 | 4.875474 | 0.002379 | 0.002538 | 0.002662 |
| bind_allocator_select.test | RUN | 0.895874 | 4.394130 | 4.814862 | 0.001790 | 0.001858 | 0.001946 |
| bind_cancellation_slot.test | RUN | 0.889931 | 4.348629 | 4.815055 | 0.001716 | 0.001606 | 0.001575 |
| bind_cancellation_slot_select.test | RUN | 0.919075 | 4.366002 | 4.583717 | 0.001526 | 0.001574 | 0.001543 |
| bind_executor.test | RUN | 0.561429 | 2.876122 | 2.788782 | 0.002248 | 0.002558 | 0.002896 |
| bind_executor_select.test | RUN | 0.567875 | 2.986052 | 2.938202 | 0.001860 | 0.002083 | 0.002694 |
| bind_immediate_executor.test | RUN | 0.420492 | 2.535689 | 1.946358 | 0.001560 | 0.001605 | 0.001537 |
| bind_immediate_executor_select.test | RUN | 0.437739 | 2.449767 | 2.091455 | 0.001440 | 0.001445 | 0.001530 |
| buffer.test | RUN | 0.257863 | 1.015347 | 1.153521 | 0.001560 | 0.001446 | 0.001467 |
| buffer_select.test | RUN | 0.264678 | 1.025429 | 1.131002 | 0.001428 | 0.001453 | 0.001459 |
| buffer_registration.test | LINK | 0.210589 | 0.517405 | 0.668552 | — | — | — |
| buffer_registration_select.test | LINK | 0.210148 | 0.517389 | 0.670337 | — | — | — |
| buffered_read_stream.test | RUN | 0.932920 | 6.827350 | 7.027003 | 0.001978 | 0.002683 | 0.002689 |
| buffered_read_stream_select.test | RUN | 0.940421 | 7.051932 | 7.451013 | 0.001805 | 0.002546 | 0.002656 |
| buffered_stream.test | RUN | 1.818545 | 10.177028 | 11.179597 | 0.002314 | 0.002538 | 0.002502 |
| buffered_stream_select.test | RUN | 1.834852 | 10.256800 | 10.771669 | 0.002284 | 0.002705 | 0.002222 |
| buffered_write_stream.test | RUN | 1.674897 | 8.803270 | 9.719983 | 0.002468 | 0.002673 | 0.002504 |
| buffered_write_stream_select.test | RUN | 1.700156 | 8.925413 | 9.241639 | 0.002370 | 0.002742 | 0.002566 |
| buffers_iterator.test | RUN | 0.527838 | 0.908967 | 1.661476 | 0.002182 | 0.002048 | 0.001651 |
| buffers_iterator_select.test | RUN | 0.520406 | 0.896112 | 1.654886 | 0.001959 | 0.001976 | 0.001664 |
| cancel_after.test | RUN | 1.340486 | 6.881831 | 7.136167 | 0.004066 | 0.003826 | 0.004314 |
| cancel_after_select.test | RUN | 1.361396 | 6.796011 | 7.110021 | 0.004042 | 0.003409 | 0.003981 |
| cancel_at.test | RUN | 1.207881 | 5.695612 | 6.111203 | 0.003564 | 0.003641 | 0.003712 |
| cancel_at_select.test | RUN | 1.173107 | 5.514833 | 6.045616 | 0.003208 | 0.003416 | 0.003729 |
| cancellation_signal.test | LINK | 0.154423 | 0.311809 | 0.416601 | — | — | — |
| cancellation_signal_select.test | LINK | 0.156741 | 0.313263 | 0.437111 | — | — | — |
| cancellation_state.test | LINK | 0.173626 | 0.311881 | 0.434007 | — | — | — |
| cancellation_state_select.test | LINK | 0.232952 | 0.311345 | 0.438010 | — | — | — |
| cancellation_type.test | LINK | 0.187556 | 0.249191 | 0.342295 | — | — | — |
| cancellation_type_select.test | LINK | 0.189366 | 0.241751 | 0.342162 | — | — | — |
| co_composed.test | RUN | 0.185608 | 0.249298 | 0.430049 | 0.001724 | 0.001432 | 0.002098 |
| co_composed_select.test | RUN | 0.190902 | 0.245866 | 0.450626 | 0.001787 | 0.001441 | 0.002042 |
| co_spawn.test | LINK | 0.187218 | 0.249215 | 0.563008 | — | — | — |
| co_spawn_select.test | LINK | 0.192989 | 0.248587 | 0.546215 | — | — | — |
| completion_condition.test | LINK | 0.243176 | 0.448202 | 0.759404 | — | — | — |
| completion_condition_select.test | LINK | 0.239367 | 0.392777 | 0.776074 | — | — | — |
| compose.test | RUN | 1.075916 | 5.363603 | 5.992026 | 0.002652 | 0.002492 | 0.002497 |
| compose_select.test | RUN | 1.102777 | 5.241233 | 5.994852 | 0.002402 | 0.001978 | 0.002505 |
| composed.test | RUN | 1.079076 | 5.347613 | 5.834440 | 0.002128 | 0.001982 | 0.002174 |
| composed_select.test | RUN | 0.997623 | 5.248787 | 5.802536 | 0.002170 | 0.002108 | 0.001956 |
| config.test | RUN | 0.491293 | 3.540833 | 2.534383 | 0.002048 | 0.002042 | 0.002172 |
| config_select.test | RUN | 0.584452 | 3.767078 | 3.204377 | 0.002087 | 0.002193 | 0.002152 |
| connect.test | LINK | 1.649061 | 11.262404 | 12.357214 | — | — | — |
| connect_select.test | LINK | 1.700358 | 11.318984 | 12.523886 | — | — | — |
| connect_pipe.test | RUN | 0.930947 | 4.256111 | 4.646430 | 0.001862 | 0.002143 | 0.002154 |
| connect_pipe_select.test | RUN | 0.964509 | 4.415733 | 5.079112 | 0.001856 | 0.002212 | 0.002194 |
| consign.test | RUN | 0.827933 | 4.149744 | 4.113760 | 0.001984 | 0.002190 | 0.002131 |
| consign_select.test | RUN | 0.841363 | 4.247613 | 4.089185 | 0.002244 | 0.002210 | 0.002006 |
| coroutine.test | LINK | 0.194044 | 0.461529 | 0.643220 | — | — | — |
| coroutine_select.test | LINK | 0.197891 | 0.459719 | 0.656184 | — | — | — |
| deadline_timer.test | RUN | 1.151035 | 5.470522 | 6.185755 | 0.003241 | 0.003595 | 0.003834 |
| deadline_timer_select.test | RUN | 1.190663 | 5.392296 | 5.883944 | 0.003012 | 0.003404 | 0.003840 |
| deferred.test | RUN | 0.225641 | 0.441497 | 0.658946 | 0.002022 | 0.001933 | 0.002094 |
| deferred_select.test | RUN | 0.214557 | 0.431761 | 0.682059 | 0.001903 | 0.002229 | 0.002146 |
| detached.test | LINK | 0.236122 | 0.486169 | 0.760178 | — | — | — |
| detached_select.test | LINK | 0.213819 | 0.499339 | 0.718273 | — | — | — |
| disposition.test | RUN | 0.211201 | 1.109997 | 1.308368 | 0.001409 | 0.002100 | 0.001865 |
| disposition_select.test | RUN | 0.196522 | 1.100804 | 1.288600 | 0.001552 | 0.002253 | 0.002115 |
| error.test | RUN | 0.182860 | 1.064720 | 1.159581 | 0.001478 | 0.002110 | 0.002160 |
| error_select.test | RUN | 0.190109 | 1.022035 | 1.115533 | 0.001514 | 0.002133 | 0.002078 |
| file_base.test | LINK | 0.229560 | 0.858520 | 1.171373 | — | — | — |
| file_base_select.test | LINK | 0.229957 | 0.764006 | 0.899871 | — | — | — |
| fwd_first.test | LINK | 0.513887 | 1.183805 | 2.091018 | — | — | — |
| fwd_last.test | LINK | 0.525417 | 1.195095 | 2.079102 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.199076 | 0.483839 | 0.783365 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.200913 | 0.487411 | 0.747246 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.777621 | 4.046241 | 3.941969 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.777290 | 4.211480 | 3.816294 | — | — | — |
| generic_raw_protocol.test | LINK | 0.778996 | 4.054514 | 3.933243 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.782577 | 4.229699 | 3.854983 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.698807 | 3.430689 | 3.359909 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.699696 | 3.528661 | 3.351849 | — | — | — |
| generic_stream_protocol.test | LINK | 0.733914 | 3.700344 | 3.593296 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.737535 | 3.818961 | 3.588023 | — | — | — |
| high_resolution_timer.test | LINK | 0.330333 | 0.719234 | 1.161983 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.330255 | 0.742215 | 1.214474 | — | — | — |
| immediate.test | LINK | 0.229679 | 0.555889 | 0.734944 | — | — | — |
| immediate_select.test | LINK | 0.234936 | 0.560279 | 0.746818 | — | — | — |
| inline_executor.test | RUN | 0.282037 | 0.853777 | 1.050901 | 0.001436 | 0.001631 | 0.001696 |
| inline_executor_select.test | RUN | 0.285128 | 0.881812 | 1.097641 | 0.001493 | 0.001600 | 0.001522 |
| inline_or_executor.test | RUN | 0.445717 | 2.507771 | 2.010008 | 0.001540 | 0.001561 | 0.001483 |
| inline_or_executor_select.test | RUN | 0.454017 | 2.592353 | 2.198876 | 0.001510 | 0.001562 | 0.001506 |
| io_context.test | RUN | 0.631530 | 3.698969 | 3.453948 | 0.002874 | 0.002568 | 0.002604 |
| io_context_select.test | RUN | 0.645788 | 3.652067 | 3.458705 | 0.002267 | 0.002378 | 0.002474 |
| io_context_strand.test | RUN | 0.610809 | 4.335639 | 3.797207 | 0.002390 | 0.002841 | 0.002988 |
| io_context_strand_select.test | RUN | 0.609205 | 4.120055 | 3.820744 | 0.002398 | 0.002310 | 0.002319 |
| ip_address.test | LINK | 0.236434 | 1.210529 | 1.696393 | — | — | — |
| ip_address_select.test | LINK | 0.234484 | 1.173509 | 1.682539 | — | — | — |
| ip_address_v4.test | LINK | 0.240729 | 1.269889 | 1.119417 | — | — | — |
| ip_address_v4_select.test | LINK | 0.241360 | 1.267990 | 1.047217 | — | — | — |
| ip_address_v6.test | LINK | 0.272589 | 1.341404 | 1.244098 | — | — | — |
| ip_address_v6_select.test | LINK | 0.268342 | 1.130648 | 1.221806 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.212615 | 0.514203 | 0.808320 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.215153 | 0.520534 | 0.819987 | — | — | — |
| ip_basic_resolver.test | LINK | 0.338592 | 0.736961 | 1.210673 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.336164 | 0.771793 | 1.249506 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.123369 | 0.244553 | 0.342942 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.120105 | 0.245663 | 0.352506 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.211902 | 0.527481 | 0.778284 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.215948 | 0.509461 | 0.795932 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.202636 | 0.481823 | 0.769167 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.199120 | 0.486225 | 0.758147 | — | — | — |
| ip_host_name.test | RUN | 0.217597 | 0.634207 | 0.840515 | 0.001404 | 0.001493 | 0.002101 |
| ip_host_name_select.test | RUN | 0.209708 | 0.647656 | 1.144807 | 0.001352 | 0.001441 | 0.002098 |
| ip_icmp.test | RUN | 0.971934 | 7.300097 | 8.675618 | 0.001545 | 0.002134 | 0.001973 |
| ip_icmp_select.test | RUN | 0.948493 | 7.842647 | 8.432238 | 0.001337 | 0.001984 | 0.001948 |
| ip_multicast.test | RUN | 0.558761 | 4.460285 | 5.130860 | 0.001644 | 0.002049 | 0.002262 |
| ip_multicast_select.test | RUN | 0.569706 | 4.495022 | 5.108223 | 0.001560 | 0.002088 | 0.002242 |
| ip_resolver_query_base.test | LINK | 0.138568 | 0.437733 | 0.619128 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.135937 | 0.418922 | 0.588182 | — | — | — |
| ip_tcp.test | RUN | 1.404266 | 12.963473 | 12.986226 | 0.002350 | 0.002940 | 0.003328 |
| ip_tcp_select.test | RUN | 1.396410 | 13.395068 | 12.685269 | 0.002135 | 0.003142 | 0.003131 |
| ip_udp.test | RUN | 1.018057 | 9.148158 | 8.956181 | 0.001758 | 0.002261 | 0.002259 |
| ip_udp_select.test | RUN | 1.015695 | 9.363681 | 8.787100 | 0.001630 | 0.002150 | 0.002370 |
| ip_unicast.test | RUN | 0.608602 | 4.026478 | 4.487090 | 0.002060 | 0.002492 | 0.002315 |
| ip_unicast_select.test | RUN | 0.643025 | 4.127214 | 4.441758 | 0.001774 | 0.002316 | 0.001833 |
| ip_v6_only.test | RUN | 0.884227 | 4.317004 | 4.618148 | 0.002179 | 0.002145 | 0.002227 |
| ip_v6_only_select.test | RUN | 0.887504 | 4.481661 | 4.608542 | 0.001686 | 0.002300 | 0.002274 |
| is_read_buffered.test | RUN | 0.617465 | 1.436124 | 2.578370 | 0.001536 | 0.002076 | 0.001998 |
| is_read_buffered_select.test | RUN | 0.639939 | 1.476801 | 2.698241 | 0.001826 | 0.001921 | 0.002145 |
| is_write_buffered.test | RUN | 0.629168 | 1.387196 | 2.662199 | 0.001752 | 0.001910 | 0.001922 |
| is_write_buffered_select.test | RUN | 0.624458 | 1.419551 | 2.605455 | 0.001732 | 0.001880 | 0.002176 |
| local_basic_endpoint.test | LINK | 0.321576 | 0.761406 | 1.418507 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.341009 | 0.730853 | 1.444284 | — | — | — |
| local_connect_pair.test | LINK | 0.826804 | 4.196279 | 4.265881 | — | — | — |
| local_connect_pair_select.test | LINK | 0.825064 | 4.180024 | 4.252987 | — | — | — |
| local_datagram_protocol.test | LINK | 1.037047 | 5.388786 | 5.864295 | — | — | — |
| local_datagram_protocol_select.test | LINK | 1.089040 | 5.482705 | 5.812650 | — | — | — |
| local_seq_packet_protocol.test | LINK | 1.086937 | 5.330071 | 5.781258 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 1.076366 | 5.453223 | 5.796331 | — | — | — |
| local_stream_protocol.test | LINK | 1.003470 | 5.110052 | 5.564271 | — | — | — |
| local_stream_protocol_select.test | LINK | 1.018571 | 5.126467 | 5.453216 | — | — | — |
| placeholders.test | LINK | 0.203020 | 0.428937 | 0.622192 | — | — | — |
| placeholders_select.test | LINK | 0.200464 | 0.412951 | 0.635519 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.543609 | 1.171687 | 1.935133 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.565349 | 1.242403 | 2.486936 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.545911 | 1.150618 | 1.973294 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.570438 | 1.261466 | 2.425008 | — | — | — |
| posix_descriptor_base.test | LINK | 0.228000 | 0.462798 | 0.664705 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.225146 | 0.459222 | 0.646794 | — | — | — |
| posix_stream_descriptor.test | LINK | 1.067273 | 5.091493 | 5.392932 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 1.081155 | 5.214905 | 5.683688 | — | — | — |
| prepend.test | RUN | 0.835491 | 4.159957 | 4.410740 | 0.001822 | 0.001760 | 0.002308 |
| prepend_select.test | RUN | 0.838333 | 4.245919 | 4.377400 | 0.002032 | 0.001947 | 0.001944 |
| random_access_file.test | LINK | 0.490860 | 1.042435 | 1.528061 | — | — | — |
| random_access_file_select.test | LINK | 0.509425 | 1.089333 | 2.080459 | — | — | — |
| read.test | RUN | 2.508302 | 25.690332 | 24.168862 | 0.002762 | 0.002634 | 0.002558 |
| read_select.test | RUN | 2.550483 | 25.564709 | 24.286938 | 0.002840 | 0.002690 | 0.002988 |
| read_at.test | RUN | 2.526165 | 34.778023 | 31.787106 | 0.003700 | 0.003316 | 0.003423 |
| read_at_select.test | RUN | 2.586378 | 34.516702 | 32.229040 | 0.003502 | 0.003426 | 0.003119 |
| read_until.test | RUN | 1.295272 | 9.983699 | 9.445273 | 0.002299 | 0.002411 | 0.002214 |
| read_until_select.test | RUN | 1.345511 | 10.056497 | 9.789900 | 0.002184 | 0.002257 | 0.001972 |
| readable_pipe.test | LINK | 0.841997 | 4.227823 | 4.314586 | — | — | — |
| readable_pipe_select.test | LINK | 0.859158 | 4.443047 | 4.663780 | — | — | — |
| recycling_allocator.test | RUN | 0.270656 | 0.657220 | 0.923555 | 0.002008 | 0.001846 | 0.001706 |
| recycling_allocator_select.test | RUN | 0.273108 | 0.667551 | 0.947292 | 0.002131 | 0.001887 | 0.001604 |
| redirect_disposition.test | LINK | 1.085291 | 5.877285 | 6.484504 | — | — | — |
| redirect_disposition_select.test | LINK | 1.116616 | 5.854136 | 6.486799 | — | — | — |
| redirect_error.test | LINK | 1.005288 | 4.978268 | 5.793105 | — | — | — |
| redirect_error_select.test | LINK | 0.993256 | 5.005149 | 5.786888 | — | — | — |
| registered_buffer.test | LINK | 0.264698 | 0.556680 | 0.862412 | — | — | — |
| registered_buffer_select.test | LINK | 0.267775 | 0.568274 | 0.859525 | — | — | — |
| signal_set.test | RUN | 0.835583 | 4.156946 | 4.009702 | 0.002060 | 0.002196 | 0.002056 |
| signal_set_select.test | RUN | 0.862850 | 4.345509 | 4.495484 | 0.002072 | 0.001958 | 0.002132 |
| signal_set_base.test | LINK | 0.220263 | 0.468860 | 0.608458 | — | — | — |
| signal_set_base_select.test | LINK | 0.224108 | 0.451218 | 0.605185 | — | — | — |
| socket_base.test | RUN | 0.999698 | 6.261899 | 6.239496 | 0.002129 | 0.002300 | 0.002384 |
| socket_base_select.test | RUN | 1.010237 | 6.142062 | 6.357118 | 0.002245 | 0.002014 | 0.002294 |
| spawn.test | RUN | 1.690585 | 9.933466 | 10.359823 | 0.002342 | 0.002456 | 0.002362 |
| spawn_select.test | RUN | 1.711270 | 9.934795 | 10.231749 | 0.002468 | 0.002246 | 0.002378 |
| static_thread_pool.test | RUN | 0.479721 | 1.021971 | 1.442575 | 0.001802 | 0.002029 | 0.002068 |
| static_thread_pool_select.test | RUN | 0.500594 | 1.124958 | 2.036841 | 0.001910 | 0.002068 | 0.001972 |
| steady_timer.test | LINK | 0.531994 | 1.128332 | 2.162414 | — | — | — |
| steady_timer_select.test | LINK | 0.537269 | 1.167860 | 2.132861 | — | — | — |
| strand.test | RUN | 1.079408 | 5.558930 | 6.230292 | 0.002668 | 0.003034 | 0.003112 |
| strand_select.test | RUN | 1.081249 | 5.509284 | 6.246367 | 0.002279 | 0.002912 | 0.003093 |
| stream_file.test | LINK | 0.504776 | 1.049932 | 1.501264 | — | — | — |
| stream_file_select.test | LINK | 0.529248 | 1.137463 | 2.085786 | — | — | — |
| streambuf.test | RUN | 0.287660 | 0.863682 | 1.107580 | 0.001450 | 0.001976 | 0.002038 |
| streambuf_select.test | RUN | 0.251986 | 0.881502 | 0.944566 | 0.001313 | 0.001874 | 0.001480 |
| system_timer.test | LINK | 0.634587 | 3.490986 | 4.044737 | — | — | — |
| system_timer_select.test | LINK | 0.643398 | 3.426098 | 3.380961 | — | — | — |
| system_context.test | LINK | 0.301301 | 0.642245 | 0.867116 | — | — | — |
| system_context_select.test | LINK | 0.311494 | 0.699891 | 1.078455 | — | — | — |
| system_executor.test | LINK | 0.389345 | 1.989822 | 1.612276 | — | — | — |
| system_executor_select.test | LINK | 0.412989 | 1.979486 | 1.834574 | — | — | — |
| this_coro.test | LINK | 0.120916 | 0.247742 | 0.333446 | — | — | — |
| this_coro_select.test | LINK | 0.119236 | 0.250151 | 0.346411 | — | — | — |
| thread_pool.test | RUN | 0.461123 | 3.290628 | 2.660643 | 0.003106 | 0.003308 | 0.003702 |
| thread_pool_select.test | RUN | 0.466087 | 3.559614 | 2.743732 | 0.003070 | 0.003744 | 0.003824 |
| time_traits.test | LINK | 0.263044 | 0.847840 | 1.301872 | — | — | — |
| time_traits_select.test | LINK | 0.259031 | 0.828536 | 1.268234 | — | — | — |
| ts_buffer.test | LINK | 0.254998 | 0.900210 | 1.283942 | — | — | — |
| ts_buffer_select.test | LINK | 0.246017 | 0.882342 | 1.281574 | — | — | — |
| ts_executor.test | LINK | 0.347778 | 1.223778 | 1.974730 | — | — | — |
| ts_executor_select.test | LINK | 0.359840 | 1.307693 | 2.506596 | — | — | — |
| ts_internet.test | LINK | 0.384541 | 1.375719 | 2.600962 | — | — | — |
| ts_internet_select.test | LINK | 0.390475 | 1.411530 | 2.600424 | — | — | — |
| ts_io_context.test | LINK | 0.307884 | 1.056875 | 1.545925 | — | — | — |
| ts_io_context_select.test | LINK | 0.321382 | 1.111222 | 1.992925 | — | — | — |
| ts_net.test | LINK | 0.450018 | 1.629954 | 3.169604 | — | — | — |
| ts_net_select.test | LINK | 0.460135 | 1.668764 | 3.282745 | — | — | — |
| ts_netfwd.test | LINK | 0.477855 | 1.662957 | 3.229838 | — | — | — |
| ts_netfwd_select.test | LINK | 0.497950 | 1.663785 | 3.179895 | — | — | — |
| ts_socket.test | LINK | 0.377623 | 1.306630 | 2.421728 | — | — | — |
| ts_socket_select.test | LINK | 0.378185 | 1.320879 | 2.522485 | — | — | — |
| ts_timer.test | LINK | 0.336117 | 1.173317 | 2.206512 | — | — | — |
| ts_timer_select.test | LINK | 0.337976 | 1.159276 | 2.206293 | — | — | — |
| use_awaitable.test | LINK | 0.119769 | 0.400404 | 0.624170 | — | — | — |
| use_awaitable_select.test | LINK | 0.153856 | 0.398241 | 0.543126 | — | — | — |
| wait_traits.test | LINK | 0.168887 | 0.383308 | 0.613218 | — | — | — |
| wait_traits_select.test | LINK | 0.194585 | 0.398646 | 0.561698 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.192386 | 0.390129 | 0.553074 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.191370 | 0.391934 | 0.608338 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.191133 | 0.395019 | 0.608498 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.194271 | 0.386798 | 0.550147 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.190276 | 0.390400 | 0.590909 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.188324 | 0.391311 | 0.564428 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.188182 | 0.399232 | 0.592665 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.192214 | 0.388516 | 0.596163 | — | — | — |
| windows_object_handle.test | LINK | 0.495095 | 1.043943 | 1.524760 | — | — | — |
| windows_object_handle_select.test | LINK | 0.514612 | 1.116236 | 2.027433 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.517456 | 1.105952 | 1.711433 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.541758 | 1.216932 | 2.222726 | — | — | — |
| windows_random_access_handle.test | LINK | 0.490613 | 1.060979 | 1.497668 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.515431 | 1.118461 | 2.083608 | — | — | — |
| windows_stream_handle.test | LINK | 0.504374 | 1.037686 | 1.607423 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.522261 | 1.145423 | 2.061251 | — | — | — |
| writable_pipe.test | LINK | 0.879097 | 4.236654 | 4.506222 | — | — | — |
| writable_pipe_select.test | LINK | 0.893153 | 4.414160 | 4.911531 | — | — | — |
| write.test | RUN | 2.530519 | 21.305909 | 24.016322 | 0.002788 | 0.002738 | 0.003048 |
| write_select.test | RUN | 2.544135 | 21.564884 | 23.952853 | 0.002773 | 0.003136 | 0.003002 |
| write_at.test | RUN | 2.589975 | 29.203095 | 30.119688 | 0.003088 | 0.003258 | 0.003312 |
| write_at_select.test | RUN | 2.620543 | 29.225240 | 30.957486 | 0.003181 | 0.003180 | 0.003205 |
| any_executor.test | RUN | 1.044820 | 10.003745 | 9.640784 | 0.002828 | 0.002646 | 0.002908 |
| blocking.test | RUN | 2.770826 | 12.191877 | 20.329210 | 0.008923 | 0.008762 | 0.009079 |
| blocking_adaptation.test | RUN | 1.445209 | 5.515173 | 9.366883 | 0.004564 | 0.004945 | 0.004948 |
| context_as.test | RUN | 0.681111 | 3.919608 | 3.091046 | 0.002118 | 0.002348 | 0.002264 |
| executor.test | RUN | 0.209841 | 0.377705 | 0.623564 | 0.001895 | 0.001856 | 0.002064 |
| inline_exception_handling.test | RUN | 2.806103 | 11.518847 | 20.231275 | 0.008312 | 0.005641 | 0.005793 |
| invocable_archetype.test | RUN | 0.189803 | 0.410928 | 0.602524 | 0.001953 | 0.002118 | 0.002050 |
| mapping.test | RUN | 2.457379 | 11.946321 | 19.530179 | 0.005936 | 0.005857 | 0.005869 |
| outstanding_work.test | RUN | 1.306703 | 4.990509 | 9.075013 | 0.004870 | 0.004418 | 0.003849 |
| prefer_only.test | RUN | 0.408819 | 2.080148 | 2.068383 | 0.002033 | 0.002038 | 0.002034 |
| relationship.test | RUN | 1.133219 | 4.394406 | 8.899702 | 0.003042 | 0.003292 | 0.004186 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.996× | 0.998×, 0.994× | 1.000× |
| clang | 0.990× | 0.994×, 0.987× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 3 | 0.001998s | 0.001881s | 0.001899s | byte equality observed |
| any_completion_executor_select.test | 4 | 0.001944s | 0.001969s | 0.001944s | byte equality observed |
| any_completion_handler.test | 6 | 0.001563s | 0.001536s | 0.001510s | byte equality observed |
| any_completion_handler_select.test | 6 | 0.001530s | 0.001517s | 0.001508s | byte equality observed |
| any_io_executor.test | 5 | 0.001986s | 0.001914s | 0.001936s | byte equality observed |
| any_io_executor_select.test | 4 | 0.001962s | 0.001964s | 0.001906s | byte equality observed |
| append.test | 7 | 0.001456s | 0.001462s | 0.001437s | byte equality observed |
| append_select.test | 8 | 0.001438s | 0.001413s | 0.001426s | byte equality observed |
| as_tuple.test | 7 | 0.001543s | 0.001531s | 0.001545s | byte equality observed |
| as_tuple_select.test | 7 | 0.001471s | 0.001443s | 0.001484s | byte equality observed |
| bind_allocator.test | 1 | 0.001876s | 0.001902s | 0.001858s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001550s | 0.001533s | 0.001639s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.001335s | 0.001338s | 0.001336s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.001222s | 0.001222s | 0.001228s | byte equality observed |
| bind_executor.test | 1 | 0.001831s | 0.001807s | 0.001827s | byte equality observed |
| bind_executor_select.test | 1 | 0.002079s | 0.002018s | 0.002036s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.001297s | 0.001313s | 0.001302s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.001310s | 0.001330s | 0.001281s | byte equality observed |
| buffer.test | 10 | 0.001246s | 0.001234s | 0.001266s | byte equality observed |
| buffer_select.test | 10 | 0.001231s | 0.001259s | 0.001280s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001642s | 0.001590s | 0.001644s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001605s | 0.001560s | 0.001583s | byte equality observed |
| buffered_stream.test | 10 | 0.001631s | 0.001581s | 0.001588s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001596s | 0.001669s | 0.001579s | byte equality observed |
| buffered_write_stream.test | 9 | 0.001640s | 0.001649s | 0.001597s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001626s | 0.001569s | 0.001552s | byte equality observed |
| buffers_iterator.test | 10 | 0.001227s | 0.001183s | 0.001253s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.001155s | 0.001133s | 0.001161s | byte equality observed |
| cancel_after.test | 1 | 0.003468s | 0.003436s | 0.003420s | byte equality observed |
| cancel_after_select.test | 1 | 0.002991s | 0.002922s | 0.002933s | byte equality observed |
| cancel_at.test | 1 | 0.003711s | 0.003607s | 0.003592s | byte equality observed |
| cancel_at_select.test | 1 | 0.003439s | 0.003398s | 0.003385s | byte equality observed |
| co_composed.test | 10 | 0.001189s | 0.001205s | 0.001233s | byte equality observed |
| co_composed_select.test | 9 | 0.001163s | 0.001199s | 0.001216s | byte equality observed |
| compose.test | 1 | 0.001897s | 0.001876s | 0.001871s | byte equality observed |
| compose_select.test | 1 | 0.001560s | 0.001554s | 0.001527s | byte equality observed |
| composed.test | 1 | 0.002076s | 0.002084s | 0.002127s | byte equality observed |
| composed_select.test | 1 | 0.001659s | 0.001638s | 0.001603s | byte equality observed |
| config.test | 9 | 0.001266s | 0.001299s | 0.001282s | byte equality observed |
| config_select.test | 10 | 0.001279s | 0.001284s | 0.001301s | byte equality observed |
| connect_pipe.test | 10 | 0.001307s | 0.001297s | 0.001331s | byte equality observed |
| connect_pipe_select.test | 10 | 0.001331s | 0.001330s | 0.001368s | byte equality observed |
| consign.test | 10 | 0.001330s | 0.001329s | 0.001326s | byte equality observed |
| consign_select.test | 10 | 0.001239s | 0.001219s | 0.001251s | byte equality observed |
| deadline_timer.test | 1 | 0.002603s | 0.002545s | 0.002651s | byte equality observed |
| deadline_timer_select.test | 1 | 0.002376s | 0.002307s | 0.002306s | byte equality observed |
| deferred.test | 10 | 0.001142s | 0.001136s | 0.001127s | byte equality observed |
| deferred_select.test | 10 | 0.001102s | 0.001100s | 0.001095s | byte equality observed |
| disposition.test | 10 | 0.001169s | 0.001156s | 0.001157s | byte equality observed |
| disposition_select.test | 10 | 0.001162s | 0.001174s | 0.001149s | byte equality observed |
| error.test | 10 | 0.001136s | 0.001126s | 0.001126s | byte equality observed |
| error_select.test | 10 | 0.001139s | 0.001128s | 0.001131s | byte equality observed |
| inline_executor.test | 10 | 0.001150s | 0.001137s | 0.001141s | byte equality observed |
| inline_executor_select.test | 10 | 0.001148s | 0.001142s | 0.001145s | byte equality observed |
| inline_or_executor.test | 10 | 0.001159s | 0.001159s | 0.001146s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.001163s | 0.001144s | 0.001151s | byte equality observed |
| io_context.test | 1 | 0.002120s | 0.002100s | 0.002149s | byte equality observed |
| io_context_select.test | 1 | 0.002445s | 0.002391s | 0.002422s | byte equality observed |
| io_context_strand.test | 1 | 0.002407s | 0.002393s | 0.002445s | byte equality observed |
| io_context_strand_select.test | 1 | 0.002163s | 0.002182s | 0.002167s | byte equality observed |
| ip_host_name.test | 10 | 0.001154s | 0.001154s | 0.001150s | byte equality observed |
| ip_host_name_select.test | 10 | 0.001103s | 0.001116s | 0.001109s | byte equality observed |
| ip_icmp.test | 10 | 0.001146s | 0.001164s | 0.001136s | byte equality observed |
| ip_icmp_select.test | 10 | 0.001156s | 0.001140s | 0.001126s | byte equality observed |
| ip_multicast.test | 10 | 0.001237s | 0.001235s | 0.001219s | byte equality observed |
| ip_multicast_select.test | 10 | 0.001207s | 0.001219s | 0.001185s | byte equality observed |
| ip_tcp.test | 10 | 0.001746s | 0.001736s | 0.001730s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001667s | 0.001653s | 0.001642s | byte equality observed |
| ip_udp.test | 9 | 0.001261s | 0.001261s | 0.001243s | byte equality observed |
| ip_udp_select.test | 10 | 0.001244s | 0.001301s | 0.001223s | byte equality observed |
| ip_unicast.test | 10 | 0.001208s | 0.001269s | 0.001198s | byte equality observed |
| ip_unicast_select.test | 10 | 0.001190s | 0.001300s | 0.001184s | byte equality observed |
| ip_v6_only.test | 10 | 0.001213s | 0.001381s | 0.001214s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.001190s | 0.001326s | 0.001179s | byte equality observed |
| is_read_buffered.test | 10 | 0.001119s | 0.001304s | 0.001110s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.001116s | 0.001259s | 0.001168s | byte equality observed |
| is_write_buffered.test | 10 | 0.001186s | 0.001265s | 0.001284s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.001263s | 0.001211s | 0.001207s | byte equality observed |
| prepend.test | 10 | 0.001316s | 0.001302s | 0.001308s | byte equality observed |
| prepend_select.test | 10 | 0.001283s | 0.001287s | 0.001305s | byte equality observed |
| read.test | 10 | 0.001752s | 0.001748s | 0.001700s | byte equality observed |
| read_at.test | 9 | 0.002182s | 0.002268s | 0.002155s | byte equality observed |
| read_at_select.test | 9 | 0.002163s | 0.002211s | 0.002176s | byte equality observed |
| read_select.test | 9 | 0.001761s | 0.001725s | 0.001719s | byte equality observed |
| read_until.test | 10 | 0.001436s | 0.001419s | 0.001391s | byte equality observed |
| read_until_select.test | 10 | 0.001484s | 0.001481s | 0.001423s | byte equality observed |
| recycling_allocator.test | 10 | 0.001251s | 0.001223s | 0.001226s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.001243s | 0.001219s | 0.001239s | byte equality observed |
| signal_set.test | 10 | 0.001251s | 0.001279s | 0.001227s | byte equality observed |
| signal_set_select.test | 10 | 0.001278s | 0.001302s | 0.001224s | byte equality observed |
| socket_base.test | 10 | 0.001383s | 0.001369s | 0.001422s | byte equality observed |
| socket_base_select.test | 10 | 0.001362s | 0.001361s | 0.001432s | byte equality observed |
| spawn.test | 10 | 0.001473s | 0.001459s | 0.001475s | byte equality observed |
| spawn_select.test | 10 | 0.001502s | 0.001451s | 0.001499s | byte equality observed |
| static_thread_pool.test | 10 | 0.001229s | 0.001192s | 0.001219s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.001154s | 0.001203s | 0.001171s | byte equality observed |
| strand.test | 1 | 0.002182s | 0.002247s | 0.002187s | byte equality observed |
| strand_select.test | 1 | 0.001864s | 0.001847s | 0.001854s | byte equality observed |
| streambuf.test | 10 | 0.001238s | 0.001234s | 0.001259s | byte equality observed |
| streambuf_select.test | 10 | 0.001267s | 0.001262s | 0.001259s | byte equality observed |
| thread_pool.test | 8 | 0.002900s | 0.002830s | 0.002898s | byte equality observed |
| thread_pool_select.test | 9 | 0.002905s | 0.002826s | 0.002846s | byte equality observed |
| write.test | 10 | 0.001813s | 0.001795s | 0.001852s | byte equality observed |
| write_at.test | 10 | 0.001964s | 0.001923s | 0.001850s | byte equality observed |
| write_at_select.test | 10 | 0.002002s | 0.001914s | 0.001933s | byte equality observed |
| write_select.test | 10 | 0.001888s | 0.001818s | 0.001758s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
