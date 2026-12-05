# libs/asio/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| any_completion_executor.test | RUN | 0.522107 | 3.381650 | 2.856714 | 0.001894 | 0.001736 | 0.001731 |
| any_completion_executor_select.test | RUN | 0.529710 | 3.355359 | 3.039578 | 0.001671 | 0.001890 | 0.001651 |
| any_completion_handler.test | RUN | 0.598945 | 3.109701 | 2.600253 | 0.001406 | 0.001371 | 0.001294 |
| any_completion_handler_select.test | RUN | 0.588213 | 3.154132 | 2.756930 | 0.001400 | 0.001398 | 0.001262 |
| any_io_executor.test | RUN | 0.549072 | 3.662149 | 3.122196 | 0.001350 | 0.001833 | 0.001654 |
| any_io_executor_select.test | RUN | 0.570489 | 3.573852 | 3.268410 | 0.001223 | 0.001874 | 0.001684 |
| append.test | RUN | 0.503743 | 2.936445 | 2.361863 | 0.001154 | 0.001498 | 0.001218 |
| append_select.test | RUN | 0.515019 | 2.943951 | 2.309693 | 0.001216 | 0.001256 | 0.001114 |
| as_tuple.test | RUN | 0.665262 | 3.546813 | 3.262327 | 0.001678 | 0.001336 | 0.001148 |
| as_tuple_select.test | RUN | 0.662924 | 3.467033 | 3.245198 | 0.001403 | 0.001456 | 0.001129 |
| associated_allocator.test | LINK | 0.125084 | 0.274507 | 0.344864 | — | — | — |
| associated_allocator_select.test | LINK | 0.129499 | 0.275319 | 0.343166 | — | — | — |
| associated_cancellation_slot.test | LINK | 0.139678 | 0.299952 | 0.365478 | — | — | — |
| associated_cancellation_slot_select.test | LINK | 0.141314 | 0.297814 | 0.367173 | — | — | — |
| associated_executor.test | LINK | 0.204082 | 0.528911 | 0.607601 | — | — | — |
| associated_executor_select.test | LINK | 0.199097 | 0.532396 | 0.612451 | — | — | — |
| associated_immediate_executor.test | LINK | 0.187681 | 0.490282 | 0.555106 | — | — | — |
| associated_immediate_executor_select.test | LINK | 0.192557 | 0.496062 | 0.558627 | — | — | — |
| associator.test | LINK | 0.104428 | 0.229395 | 0.286512 | — | — | — |
| associator_select.test | LINK | 0.104503 | 0.230019 | 0.284948 | — | — | — |
| awaitable.test | LINK | 0.102214 | 0.238090 | 0.284456 | — | — | — |
| awaitable_select.test | LINK | 0.105936 | 0.223963 | 0.283819 | — | — | — |
| basic_datagram_socket.test | LINK | 0.325676 | 0.746099 | 1.061933 | — | — | — |
| basic_datagram_socket_select.test | LINK | 0.330455 | 0.766504 | 1.087267 | — | — | — |
| basic_deadline_timer.test | LINK | 0.383678 | 0.879131 | 1.241055 | — | — | — |
| basic_deadline_timer_select.test | LINK | 0.386494 | 0.905809 | 1.252280 | — | — | — |
| basic_file.test | LINK | 0.103643 | 0.236813 | 0.278207 | — | — | — |
| basic_file_select.test | LINK | 0.103215 | 0.237232 | 0.272754 | — | — | — |
| basic_random_access_file.test | LINK | 0.100343 | 0.231834 | 0.286199 | — | — | — |
| basic_random_access_file_select.test | LINK | 0.107052 | 0.240079 | 0.288771 | — | — | — |
| basic_raw_socket.test | LINK | 0.324002 | 0.756923 | 1.077638 | — | — | — |
| basic_raw_socket_select.test | LINK | 0.331635 | 0.782398 | 1.103247 | — | — | — |
| basic_readable_pipe.test | LINK | 0.306574 | 0.719738 | 0.936120 | — | — | — |
| basic_readable_pipe_select.test | LINK | 0.328134 | 0.755643 | 1.130690 | — | — | — |
| basic_seq_packet_socket.test | LINK | 0.319010 | 0.752153 | 1.060282 | — | — | — |
| basic_seq_packet_socket_select.test | LINK | 0.327799 | 0.759701 | 1.089073 | — | — | — |
| basic_signal_set.test | LINK | 0.303175 | 0.691443 | 0.849737 | — | — | — |
| basic_signal_set_select.test | LINK | 0.317245 | 0.740997 | 1.058167 | — | — | — |
| basic_socket_acceptor.test | LINK | 0.332846 | 0.750975 | 1.073017 | — | — | — |
| basic_socket_acceptor_select.test | LINK | 0.332725 | 0.766803 | 1.122208 | — | — | — |
| basic_stream_file.test | LINK | 0.100480 | 0.230731 | 0.285000 | — | — | — |
| basic_stream_file_select.test | LINK | 0.101845 | 0.242057 | 0.283279 | — | — | — |
| basic_stream_socket.test | LINK | 0.325377 | 0.751566 | 1.057852 | — | — | — |
| basic_stream_socket_select.test | LINK | 0.333189 | 0.760458 | 1.115727 | — | — | — |
| basic_streambuf.test | LINK | 0.156499 | 0.351185 | 0.409577 | — | — | — |
| basic_streambuf_select.test | LINK | 0.156957 | 0.342587 | 0.421172 | — | — | — |
| basic_waitable_timer.test | LINK | 0.300256 | 0.712354 | 0.994748 | — | — | — |
| basic_waitable_timer_select.test | LINK | 0.309820 | 0.733398 | 1.029224 | — | — | — |
| basic_writable_pipe.test | LINK | 0.310857 | 0.709406 | 0.922844 | — | — | — |
| basic_writable_pipe_select.test | LINK | 0.328758 | 0.752220 | 1.145896 | — | — | — |
| bind_allocator.test | RUN | 0.549562 | 2.932371 | 2.514036 | 0.001831 | 0.001842 | 0.001125 |
| bind_allocator_select.test | RUN | 0.566617 | 2.998583 | 2.491507 | 0.001464 | 0.001637 | 0.001453 |
| bind_cancellation_slot.test | RUN | 0.556109 | 2.950600 | 2.617625 | 0.001000 | 0.000937 | 0.000867 |
| bind_cancellation_slot_select.test | RUN | 0.572823 | 2.983590 | 2.477888 | 0.000920 | 0.000911 | 0.000834 |
| bind_executor.test | RUN | 0.382067 | 2.025794 | 1.630660 | 0.001706 | 0.001662 | 0.001450 |
| bind_executor_select.test | RUN | 0.389245 | 2.029758 | 1.580124 | 0.001626 | 0.001306 | 0.001242 |
| bind_immediate_executor.test | RUN | 0.286646 | 1.674495 | 1.017579 | 0.000968 | 0.000969 | 0.000859 |
| bind_immediate_executor_select.test | RUN | 0.291216 | 1.618231 | 1.122573 | 0.000947 | 0.000922 | 0.000796 |
| buffer.test | RUN | 0.167486 | 0.679465 | 0.605209 | 0.000918 | 0.000926 | 0.000772 |
| buffer_select.test | RUN | 0.171906 | 0.684296 | 0.614462 | 0.001095 | 0.000874 | 0.000808 |
| buffer_registration.test | LINK | 0.139615 | 0.340264 | 0.348704 | — | — | — |
| buffer_registration_select.test | LINK | 0.130780 | 0.334897 | 0.346056 | — | — | — |
| buffered_read_stream.test | RUN | 0.663338 | 4.521604 | 3.528288 | 0.001282 | 0.001561 | 0.001522 |
| buffered_read_stream_select.test | RUN | 0.666162 | 4.556833 | 3.498684 | 0.001128 | 0.001452 | 0.001402 |
| buffered_stream.test | RUN | 0.906780 | 7.102003 | 6.397519 | 0.001603 | 0.001634 | 0.001604 |
| buffered_stream_select.test | RUN | 0.954995 | 7.247852 | 6.333565 | 0.001749 | 0.001616 | 0.001377 |
| buffered_write_stream.test | RUN | 1.102770 | 6.180062 | 5.455305 | 0.001657 | 0.001648 | 0.001360 |
| buffered_write_stream_select.test | RUN | 1.121587 | 6.334555 | 5.322885 | 0.001590 | 0.001617 | 0.001464 |
| buffers_iterator.test | RUN | 0.328803 | 0.542082 | 0.880155 | 0.001178 | 0.001317 | 0.001111 |
| buffers_iterator_select.test | RUN | 0.321319 | 0.539422 | 0.876514 | 0.001189 | 0.001279 | 0.001081 |
| cancel_after.test | RUN | 0.913576 | 4.802682 | 3.928209 | 0.003424 | 0.002923 | 0.002368 |
| cancel_after_select.test | RUN | 0.913019 | 4.843163 | 3.966612 | 0.003277 | 0.002695 | 0.002197 |
| cancel_at.test | RUN | 0.812061 | 4.254597 | 3.888088 | 0.003165 | 0.002460 | 0.002334 |
| cancel_at_select.test | RUN | 0.781307 | 4.228913 | 3.948263 | 0.002993 | 0.002416 | 0.002083 |
| cancellation_signal.test | LINK | 0.095416 | 0.196074 | 0.337162 | — | — | — |
| cancellation_signal_select.test | LINK | 0.095698 | 0.194318 | 0.363453 | — | — | — |
| cancellation_state.test | LINK | 0.091448 | 0.196691 | 0.353168 | — | — | — |
| cancellation_state_select.test | LINK | 0.117879 | 0.195771 | 0.359656 | — | — | — |
| cancellation_type.test | LINK | 0.107107 | 0.155306 | 0.284739 | — | — | — |
| cancellation_type_select.test | LINK | 0.105044 | 0.154366 | 0.286293 | — | — | — |
| co_composed.test | RUN | 0.102785 | 0.154424 | 0.280051 | 0.001177 | 0.000927 | 0.001097 |
| co_composed_select.test | RUN | 0.107868 | 0.160836 | 0.278143 | 0.001214 | 0.000904 | 0.001038 |
| co_spawn.test | LINK | 0.105101 | 0.201912 | 0.280484 | — | — | — |
| co_spawn_select.test | LINK | 0.104610 | 0.212240 | 0.277836 | — | — | — |
| completion_condition.test | LINK | 0.140145 | 0.359514 | 0.378723 | — | — | — |
| completion_condition_select.test | LINK | 0.137046 | 0.364924 | 0.383177 | — | — | — |
| compose.test | RUN | 0.680056 | 3.731449 | 3.196300 | 0.001924 | 0.001817 | 0.001417 |
| compose_select.test | RUN | 0.689636 | 3.630740 | 3.206345 | 0.001433 | 0.001733 | 0.001363 |
| composed.test | RUN | 0.683146 | 3.640341 | 3.200123 | 0.001491 | 0.001386 | 0.001174 |
| composed_select.test | RUN | 0.666471 | 3.545354 | 3.131600 | 0.001575 | 0.001406 | 0.001050 |
| config.test | RUN | 0.324189 | 2.342346 | 1.427848 | 0.001303 | 0.001660 | 0.001182 |
| config_select.test | RUN | 0.375004 | 2.378984 | 1.678821 | 0.001374 | 0.001278 | 0.001120 |
| connect.test | LINK | 1.113173 | 7.823275 | 6.649720 | — | — | — |
| connect_select.test | LINK | 1.117372 | 7.880986 | 6.840831 | — | — | — |
| connect_pipe.test | RUN | 0.586506 | 2.995744 | 2.483006 | 0.001271 | 0.001506 | 0.001174 |
| connect_pipe_select.test | RUN | 0.602989 | 3.049075 | 2.711550 | 0.001236 | 0.001361 | 0.001154 |
| consign.test | RUN | 0.518461 | 2.926371 | 2.278268 | 0.001344 | 0.001344 | 0.001153 |
| consign_select.test | RUN | 0.516234 | 2.923522 | 2.300770 | 0.001306 | 0.001391 | 0.001143 |
| coroutine.test | LINK | 0.107507 | 0.277295 | 0.305182 | — | — | — |
| coroutine_select.test | LINK | 0.106754 | 0.275474 | 0.313634 | — | — | — |
| deadline_timer.test | RUN | 0.758398 | 3.792843 | 3.350072 | 0.002968 | 0.003180 | 0.001920 |
| deadline_timer_select.test | RUN | 0.756486 | 3.763589 | 3.265663 | 0.002485 | 0.002505 | 0.002261 |
| deferred.test | RUN | 0.117337 | 0.251612 | 0.312388 | 0.001242 | 0.001262 | 0.001086 |
| deferred_select.test | RUN | 0.116992 | 0.254814 | 0.306365 | 0.001105 | 0.001176 | 0.001043 |
| detached.test | LINK | 0.133412 | 0.287098 | 0.344230 | — | — | — |
| detached_select.test | LINK | 0.131527 | 0.281173 | 0.343427 | — | — | — |
| disposition.test | RUN | 0.127143 | 0.700750 | 0.655146 | 0.000959 | 0.001291 | 0.001204 |
| disposition_select.test | RUN | 0.125514 | 0.687689 | 0.639302 | 0.000901 | 0.001219 | 0.001072 |
| error.test | RUN | 0.118059 | 0.669754 | 0.592093 | 0.000958 | 0.001363 | 0.001170 |
| error_select.test | RUN | 0.115842 | 0.661068 | 0.572355 | 0.000926 | 0.001250 | 0.001075 |
| file_base.test | LINK | 0.142566 | 0.535154 | 0.626306 | — | — | — |
| file_base_select.test | LINK | 0.142226 | 0.537513 | 0.594467 | — | — | — |
| fwd_first.test | LINK | 0.329651 | 0.931889 | 1.101168 | — | — | — |
| fwd_last.test | LINK | 0.329749 | 0.918053 | 1.081609 | — | — | — |
| generic_basic_endpoint.test | LINK | 0.122315 | 0.311366 | 0.398119 | — | — | — |
| generic_basic_endpoint_select.test | LINK | 0.120275 | 0.310188 | 0.390327 | — | — | — |
| generic_datagram_protocol.test | LINK | 0.559433 | 2.922489 | 2.345290 | — | — | — |
| generic_datagram_protocol_select.test | LINK | 0.551361 | 3.045531 | 2.288307 | — | — | — |
| generic_raw_protocol.test | LINK | 0.561735 | 2.924844 | 2.352880 | — | — | — |
| generic_raw_protocol_select.test | LINK | 0.555199 | 3.031714 | 2.283583 | — | — | — |
| generic_seq_packet_protocol.test | LINK | 0.481885 | 2.469602 | 1.982739 | — | — | — |
| generic_seq_packet_protocol_select.test | LINK | 0.480416 | 2.513798 | 1.982464 | — | — | — |
| generic_stream_protocol.test | LINK | 0.514034 | 2.662188 | 2.124944 | — | — | — |
| generic_stream_protocol_select.test | LINK | 0.507968 | 2.738181 | 2.141347 | — | — | — |
| high_resolution_timer.test | LINK | 0.209274 | 0.463563 | 0.609367 | — | — | — |
| high_resolution_timer_select.test | LINK | 0.213928 | 0.483710 | 0.629553 | — | — | — |
| immediate.test | LINK | 0.143046 | 0.358344 | 0.380239 | — | — | — |
| immediate_select.test | LINK | 0.144472 | 0.362597 | 0.380497 | — | — | — |
| inline_executor.test | RUN | 0.177394 | 0.559101 | 0.575278 | 0.000968 | 0.000930 | 0.000816 |
| inline_executor_select.test | RUN | 0.177322 | 0.569318 | 0.578877 | 0.000878 | 0.000952 | 0.000857 |
| inline_or_executor.test | RUN | 0.299052 | 1.710394 | 1.153193 | 0.001000 | 0.000969 | 0.000853 |
| inline_or_executor_select.test | RUN | 0.306028 | 1.773921 | 1.261546 | 0.000953 | 0.001018 | 0.000847 |
| io_context.test | RUN | 0.437171 | 2.635730 | 2.006941 | 0.001961 | 0.001858 | 0.001553 |
| io_context_select.test | RUN | 0.445241 | 2.604848 | 2.022599 | 0.001563 | 0.001738 | 0.001452 |
| io_context_strand.test | RUN | 0.415845 | 2.223590 | 1.772571 | 0.001819 | 0.001698 | 0.001618 |
| io_context_strand_select.test | RUN | 0.422258 | 2.209897 | 1.738434 | 0.001657 | 0.001707 | 0.001278 |
| ip_address.test | LINK | 0.146809 | 0.508352 | 0.622980 | — | — | — |
| ip_address_select.test | LINK | 0.150230 | 0.502080 | 0.725568 | — | — | — |
| ip_address_v4.test | LINK | 0.149107 | 0.530589 | 0.868939 | — | — | — |
| ip_address_v4_select.test | LINK | 0.152737 | 0.531247 | 0.891981 | — | — | — |
| ip_address_v6.test | LINK | 0.173148 | 0.691780 | 1.095816 | — | — | — |
| ip_address_v6_select.test | LINK | 0.171686 | 0.694320 | 1.066467 | — | — | — |
| ip_basic_endpoint.test | LINK | 0.127572 | 0.334959 | 0.680343 | — | — | — |
| ip_basic_endpoint_select.test | LINK | 0.127825 | 0.349138 | 0.690813 | — | — | — |
| ip_basic_resolver.test | LINK | 0.212559 | 0.679833 | 1.025713 | — | — | — |
| ip_basic_resolver_select.test | LINK | 0.214610 | 0.614520 | 1.025759 | — | — | — |
| ip_basic_resolver_entry.test | LINK | 0.070018 | 0.241029 | 0.290219 | — | — | — |
| ip_basic_resolver_entry_select.test | LINK | 0.070935 | 0.243216 | 0.286516 | — | — | — |
| ip_basic_resolver_iterator.test | LINK | 0.126190 | 0.480557 | 0.656256 | — | — | — |
| ip_basic_resolver_iterator_select.test | LINK | 0.126033 | 0.479316 | 0.669117 | — | — | — |
| ip_basic_resolver_query.test | LINK | 0.121614 | 0.469139 | 0.640281 | — | — | — |
| ip_basic_resolver_query_select.test | LINK | 0.120830 | 0.472169 | 0.622047 | — | — | — |
| ip_host_name.test | RUN | 0.130716 | 0.631253 | 0.731858 | 0.000900 | 0.001344 | 0.001052 |
| ip_host_name_select.test | RUN | 0.130672 | 0.651870 | 0.741201 | 0.000911 | 0.001358 | 0.000991 |
| ip_icmp.test | RUN | 0.699424 | 6.154660 | 4.910600 | 0.000971 | 0.001308 | 0.001113 |
| ip_icmp_select.test | RUN | 0.697775 | 6.423182 | 4.688893 | 0.000984 | 0.001492 | 0.001102 |
| ip_multicast.test | RUN | 0.383326 | 3.081887 | 2.690958 | 0.001048 | 0.001481 | 0.001231 |
| ip_multicast_select.test | RUN | 0.390214 | 3.064865 | 2.711592 | 0.001062 | 0.001381 | 0.001253 |
| ip_resolver_query_base.test | LINK | 0.080382 | 0.256374 | 0.305507 | — | — | — |
| ip_resolver_query_base_select.test | LINK | 0.080466 | 0.255620 | 0.306265 | — | — | — |
| ip_tcp.test | RUN | 1.045059 | 9.303099 | 7.380112 | 0.001338 | 0.001646 | 0.001514 |
| ip_tcp_select.test | RUN | 1.040077 | 9.562985 | 7.288586 | 0.001284 | 0.001796 | 0.001532 |
| ip_udp.test | RUN | 0.743890 | 6.515223 | 5.083487 | 0.001126 | 0.001382 | 0.001268 |
| ip_udp_select.test | RUN | 0.743447 | 6.721861 | 5.035364 | 0.001056 | 0.001437 | 0.001246 |
| ip_unicast.test | RUN | 0.354250 | 2.823780 | 2.429921 | 0.001005 | 0.001313 | 0.001210 |
| ip_unicast_select.test | RUN | 0.356951 | 2.828567 | 2.339707 | 0.000940 | 0.001411 | 0.001281 |
| ip_v6_only.test | RUN | 0.367458 | 2.924618 | 2.521613 | 0.001015 | 0.001289 | 0.001186 |
| ip_v6_only_select.test | RUN | 0.375898 | 2.957452 | 2.443013 | 0.000974 | 0.001469 | 0.001196 |
| is_read_buffered.test | RUN | 0.246616 | 0.842830 | 1.258362 | 0.000927 | 0.001208 | 0.001029 |
| is_read_buffered_select.test | RUN | 0.248656 | 0.878812 | 1.302525 | 0.000875 | 0.001208 | 0.001019 |
| is_write_buffered.test | RUN | 0.247064 | 0.851413 | 1.235673 | 0.000895 | 0.001319 | 0.001017 |
| is_write_buffered_select.test | RUN | 0.250086 | 0.851778 | 1.257757 | 0.000949 | 0.001125 | 0.001018 |
| local_basic_endpoint.test | LINK | 0.120911 | 0.467740 | 0.664282 | — | — | — |
| local_basic_endpoint_select.test | LINK | 0.121663 | 0.468058 | 0.647603 | — | — | — |
| local_connect_pair.test | LINK | 0.339856 | 2.815282 | 2.254732 | — | — | — |
| local_connect_pair_select.test | LINK | 0.349294 | 2.826439 | 2.251464 | — | — | — |
| local_datagram_protocol.test | LINK | 0.470537 | 3.735739 | 3.227407 | — | — | — |
| local_datagram_protocol_select.test | LINK | 0.479583 | 3.807720 | 3.120629 | — | — | — |
| local_seq_packet_protocol.test | LINK | 0.478461 | 3.656907 | 3.110674 | — | — | — |
| local_seq_packet_protocol_select.test | LINK | 0.482273 | 3.741897 | 3.098435 | — | — | — |
| local_stream_protocol.test | LINK | 0.442952 | 3.482002 | 2.975010 | — | — | — |
| local_stream_protocol_select.test | LINK | 0.451129 | 3.549941 | 2.938139 | — | — | — |
| placeholders.test | LINK | 0.078148 | 0.254952 | 0.302295 | — | — | — |
| placeholders_select.test | LINK | 0.075514 | 0.256220 | 0.298525 | — | — | — |
| posix_basic_descriptor.test | LINK | 0.216638 | 0.711821 | 0.944061 | — | — | — |
| posix_basic_descriptor_select.test | LINK | 0.225779 | 0.757528 | 1.136464 | — | — | — |
| posix_basic_stream_descriptor.test | LINK | 0.215348 | 0.710876 | 0.944430 | — | — | — |
| posix_basic_stream_descriptor_select.test | LINK | 0.223345 | 0.755487 | 1.147268 | — | — | — |
| posix_descriptor_base.test | LINK | 0.084851 | 0.258571 | 0.301879 | — | — | — |
| posix_descriptor_base_select.test | LINK | 0.084943 | 0.264703 | 0.296883 | — | — | — |
| posix_stream_descriptor.test | LINK | 0.462825 | 3.569462 | 2.957694 | — | — | — |
| posix_stream_descriptor_select.test | LINK | 0.472638 | 3.588239 | 3.046380 | — | — | — |
| prepend.test | RUN | 0.413577 | 2.873185 | 2.323327 | 0.001396 | 0.001419 | 0.001287 |
| prepend_select.test | RUN | 0.430495 | 2.928805 | 2.328489 | 0.001281 | 0.001291 | 0.001119 |
| random_access_file.test | LINK | 0.292426 | 0.643659 | 0.743747 | — | — | — |
| random_access_file_select.test | LINK | 0.306945 | 0.689750 | 0.962173 | — | — | — |
| read.test | RUN | 1.676225 | 18.061079 | 13.336600 | 0.002024 | 0.001894 | 0.001614 |
| read_select.test | RUN | 1.686622 | 17.785309 | 13.404659 | 0.001525 | 0.001646 | 0.001663 |
| read_at.test | RUN | 1.677474 | 23.518077 | 17.971039 | 0.001970 | 0.002442 | 0.001914 |
| read_at_select.test | RUN | 1.669827 | 23.145094 | 17.899371 | 0.001890 | 0.002130 | 0.001937 |
| read_until.test | RUN | 0.849526 | 7.092321 | 5.052510 | 0.001476 | 0.001741 | 0.001380 |
| read_until_select.test | RUN | 0.872194 | 7.182330 | 5.136766 | 0.001361 | 0.001427 | 0.001257 |
| readable_pipe.test | LINK | 0.531580 | 2.890695 | 2.374309 | — | — | — |
| readable_pipe_select.test | LINK | 0.550353 | 3.023734 | 2.445661 | — | — | — |
| recycling_allocator.test | RUN | 0.149924 | 0.402646 | 0.461740 | 0.001290 | 0.001315 | 0.001098 |
| recycling_allocator_select.test | RUN | 0.152965 | 0.402302 | 0.453247 | 0.001122 | 0.001368 | 0.001085 |
| redirect_disposition.test | LINK | 0.685055 | 4.080418 | 3.601070 | — | — | — |
| redirect_disposition_select.test | LINK | 0.696685 | 4.083020 | 3.534680 | — | — | — |
| redirect_error.test | LINK | 0.619076 | 3.360964 | 3.067109 | — | — | — |
| redirect_error_select.test | LINK | 0.620326 | 3.323329 | 3.111022 | — | — | — |
| registered_buffer.test | LINK | 0.147737 | 0.323271 | 0.410984 | — | — | — |
| registered_buffer_select.test | LINK | 0.148349 | 0.328327 | 0.432686 | — | — | — |
| signal_set.test | RUN | 0.508584 | 2.886421 | 2.246476 | 0.001227 | 0.001299 | 0.001175 |
| signal_set_select.test | RUN | 0.527595 | 2.939496 | 2.377810 | 0.001134 | 0.001295 | 0.001077 |
| signal_set_base.test | LINK | 0.116454 | 0.259740 | 0.295100 | — | — | — |
| signal_set_base_select.test | LINK | 0.116569 | 0.261425 | 0.299569 | — | — | — |
| socket_base.test | RUN | 0.622167 | 4.124414 | 3.324769 | 0.001505 | 0.001340 | 0.001379 |
| socket_base_select.test | RUN | 0.631217 | 4.072782 | 3.269161 | 0.001365 | 0.001381 | 0.001150 |
| spawn.test | RUN | 1.092877 | 6.938941 | 5.654127 | 0.001566 | 0.001483 | 0.001438 |
| spawn_select.test | RUN | 1.100071 | 6.849888 | 5.765653 | 0.001406 | 0.001668 | 0.001321 |
| static_thread_pool.test | RUN | 0.270013 | 0.633991 | 0.753616 | 0.001428 | 0.001149 | 0.001105 |
| static_thread_pool_select.test | RUN | 0.282258 | 0.685688 | 0.962916 | 0.001134 | 0.001170 | 0.001032 |
| steady_timer.test | LINK | 0.309144 | 0.701601 | 1.051146 | — | — | — |
| steady_timer_select.test | LINK | 0.311830 | 0.725224 | 1.040057 | — | — | — |
| strand.test | RUN | 0.668100 | 3.916037 | 3.462109 | 0.002054 | 0.001940 | 0.001686 |
| strand_select.test | RUN | 0.696022 | 3.813211 | 3.371849 | 0.001569 | 0.001577 | 0.001772 |
| stream_file.test | LINK | 0.288924 | 0.633993 | 0.812248 | — | — | — |
| stream_file_select.test | LINK | 0.297985 | 0.652943 | 0.975213 | — | — | — |
| streambuf.test | RUN | 0.172926 | 0.362743 | 0.539954 | 0.000885 | 0.000906 | 0.001100 |
| streambuf_select.test | RUN | 0.154827 | 0.359241 | 0.530782 | 0.000852 | 0.000870 | 0.001093 |
| system_timer.test | LINK | 0.440314 | 2.483659 | 2.078664 | — | — | — |
| system_timer_select.test | LINK | 0.440938 | 2.413888 | 1.930577 | — | — | — |
| system_context.test | LINK | 0.187496 | 0.413289 | 0.454778 | — | — | — |
| system_context_select.test | LINK | 0.192852 | 0.443625 | 0.567678 | — | — | — |
| system_executor.test | LINK | 0.253651 | 1.401434 | 0.930071 | — | — | — |
| system_executor_select.test | LINK | 0.261158 | 1.369497 | 1.016942 | — | — | — |
| this_coro.test | LINK | 0.069162 | 0.156799 | 0.176476 | — | — | — |
| this_coro_select.test | LINK | 0.068392 | 0.156873 | 0.176356 | — | — | — |
| thread_pool.test | RUN | 0.308070 | 1.795549 | 1.202258 | 0.001804 | 0.001575 | 0.001449 |
| thread_pool_select.test | RUN | 0.312869 | 1.827865 | 1.312681 | 0.001550 | 0.001549 | 0.001418 |
| time_traits.test | LINK | 0.158830 | 0.324831 | 0.360927 | — | — | — |
| time_traits_select.test | LINK | 0.155243 | 0.323949 | 0.364791 | — | — | — |
| ts_buffer.test | LINK | 0.150225 | 0.539703 | 0.382414 | — | — | — |
| ts_buffer_select.test | LINK | 0.146697 | 0.558212 | 0.388380 | — | — | — |
| ts_executor.test | LINK | 0.217252 | 0.761507 | 0.598086 | — | — | — |
| ts_executor_select.test | LINK | 0.219818 | 0.817950 | 0.726681 | — | — | — |
| ts_internet.test | LINK | 0.236721 | 0.843924 | 0.739313 | — | — | — |
| ts_internet_select.test | LINK | 0.237059 | 0.869903 | 0.894378 | — | — | — |
| ts_io_context.test | LINK | 0.193940 | 0.640433 | 0.647206 | — | — | — |
| ts_io_context_select.test | LINK | 0.197578 | 0.676904 | 0.959055 | — | — | — |
| ts_net.test | LINK | 0.282341 | 1.017487 | 1.516196 | — | — | — |
| ts_net_select.test | LINK | 0.282545 | 1.031480 | 1.540167 | — | — | — |
| ts_netfwd.test | LINK | 0.280768 | 0.996480 | 1.489548 | — | — | — |
| ts_netfwd_select.test | LINK | 0.287304 | 1.034957 | 1.530543 | — | — | — |
| ts_socket.test | LINK | 0.233437 | 0.790127 | 1.151365 | — | — | — |
| ts_socket_select.test | LINK | 0.231554 | 0.806104 | 1.183173 | — | — | — |
| ts_timer.test | LINK | 0.204559 | 0.705502 | 1.003686 | — | — | — |
| ts_timer_select.test | LINK | 0.205946 | 0.731278 | 1.017006 | — | — | — |
| use_awaitable.test | LINK | 0.069171 | 0.236741 | 0.286525 | — | — | — |
| use_awaitable_select.test | LINK | 0.066236 | 0.236759 | 0.284121 | — | — | — |
| wait_traits.test | LINK | 0.067324 | 0.234067 | 0.286378 | — | — | — |
| wait_traits_select.test | LINK | 0.066163 | 0.236258 | 0.283425 | — | — | — |
| windows_basic_object_handle.test | LINK | 0.065619 | 0.237015 | 0.288005 | — | — | — |
| windows_basic_object_handle_select.test | LINK | 0.066626 | 0.234357 | 0.280366 | — | — | — |
| windows_basic_overlapped_handle.test | LINK | 0.067831 | 0.234581 | 0.285291 | — | — | — |
| windows_basic_overlapped_handle_select.test | LINK | 0.068395 | 0.230611 | 0.268389 | — | — | — |
| windows_basic_random_access_handle.test | LINK | 0.066298 | 0.237023 | 0.279126 | — | — | — |
| windows_basic_random_access_handle_select.test | LINK | 0.066045 | 0.232664 | 0.283260 | — | — | — |
| windows_basic_stream_handle.test | LINK | 0.065627 | 0.235573 | 0.285578 | — | — | — |
| windows_basic_stream_handle_select.test | LINK | 0.067243 | 0.233583 | 0.284941 | — | — | — |
| windows_object_handle.test | LINK | 0.191885 | 0.649836 | 0.776903 | — | — | — |
| windows_object_handle_select.test | LINK | 0.198893 | 0.689378 | 0.948614 | — | — | — |
| windows_overlapped_ptr.test | LINK | 0.200516 | 0.678002 | 0.821294 | — | — | — |
| windows_overlapped_ptr_select.test | LINK | 0.206707 | 0.717664 | 1.046197 | — | — | — |
| windows_random_access_handle.test | LINK | 0.192336 | 0.655114 | 0.766671 | — | — | — |
| windows_random_access_handle_select.test | LINK | 0.197023 | 0.688282 | 0.948485 | — | — | — |
| windows_stream_handle.test | LINK | 0.190265 | 0.646638 | 0.750050 | — | — | — |
| windows_stream_handle_select.test | LINK | 0.202803 | 0.677388 | 0.972615 | — | — | — |
| writable_pipe.test | LINK | 0.370393 | 2.932834 | 2.498001 | — | — | — |
| writable_pipe_select.test | LINK | 0.381494 | 3.028494 | 2.546379 | — | — | — |
| write.test | RUN | 1.547259 | 14.875630 | 13.179485 | 0.001780 | 0.001647 | 0.001695 |
| write_select.test | RUN | 1.606473 | 15.264840 | 13.488928 | 0.001563 | 0.001780 | 0.001652 |
| write_at.test | RUN | 1.715352 | 20.013955 | 16.933066 | 0.002016 | 0.001874 | 0.001739 |
| write_at_select.test | RUN | 1.710513 | 20.044826 | 16.628469 | 0.001880 | 0.001818 | 0.001740 |
| any_executor.test | RUN | 0.662230 | 6.501024 | 5.465918 | 0.001610 | 0.001874 | 0.001483 |
| blocking.test | RUN | 1.427145 | 8.837836 | 11.328798 | 0.003289 | 0.003211 | 0.003276 |
| blocking_adaptation.test | RUN | 0.719641 | 3.696300 | 4.993729 | 0.002045 | 0.002108 | 0.001968 |
| context_as.test | RUN | 0.424492 | 2.647461 | 1.694283 | 0.001276 | 0.001457 | 0.001208 |
| executor.test | RUN | 0.108965 | 0.242408 | 0.314057 | 0.001082 | 0.001343 | 0.001076 |
| inline_exception_handling.test | RUN | 1.345697 | 7.751808 | 10.983522 | 0.003351 | 0.002289 | 0.003148 |
| invocable_archetype.test | RUN | 0.105754 | 0.234926 | 0.288711 | 0.001112 | 0.001237 | 0.001062 |
| mapping.test | RUN | 1.383148 | 8.492661 | 10.697628 | 0.002336 | 0.002319 | 0.002356 |
| outstanding_work.test | RUN | 0.664377 | 3.437543 | 4.786262 | 0.002081 | 0.002038 | 0.001998 |
| prefer_only.test | RUN | 0.217126 | 1.424471 | 1.077617 | 0.001361 | 0.001299 | 0.001166 |
| relationship.test | RUN | 0.557553 | 3.529565 | 4.682789 | 0.001482 | 0.002248 | 0.001418 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.003×, 0.998× | 1.001× |
| clang | 0.995× | 0.987×, 1.002× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| any_completion_executor.test | 2 | 0.001219s | 0.001215s | 0.001249s | byte equality observed |
| any_completion_executor_select.test | 6 | 0.001199s | 0.001228s | 0.001236s | byte equality observed |
| any_completion_handler.test | 10 | 0.001038s | 0.001040s | 0.001032s | byte equality observed |
| any_completion_handler_select.test | 10 | 0.001033s | 0.001040s | 0.001040s | byte equality observed |
| any_io_executor.test | 6 | 0.001234s | 0.001217s | 0.001227s | byte equality observed |
| any_io_executor_select.test | 7 | 0.001215s | 0.001221s | 0.001224s | byte equality observed |
| append.test | 10 | 0.000997s | 0.000990s | 0.000986s | byte equality observed |
| append_select.test | 10 | 0.000964s | 0.000964s | 0.000971s | byte equality observed |
| as_tuple.test | 10 | 0.001058s | 0.001059s | 0.001045s | byte equality observed |
| as_tuple_select.test | 7 | 0.000994s | 0.000993s | 0.000976s | byte equality observed |
| bind_allocator.test | 1 | 0.001176s | 0.001220s | 0.001176s | byte equality observed |
| bind_allocator_select.test | 1 | 0.001086s | 0.001104s | 0.001058s | byte equality observed |
| bind_cancellation_slot.test | 10 | 0.000828s | 0.000830s | 0.000817s | byte equality observed |
| bind_cancellation_slot_select.test | 10 | 0.000795s | 0.000803s | 0.000797s | byte equality observed |
| bind_executor.test | 1 | 0.001089s | 0.001081s | 0.001069s | byte equality observed |
| bind_executor_select.test | 1 | 0.001096s | 0.001100s | 0.001099s | byte equality observed |
| bind_immediate_executor.test | 10 | 0.000838s | 0.000861s | 0.000800s | byte equality observed |
| bind_immediate_executor_select.test | 10 | 0.000850s | 0.000898s | 0.000865s | byte equality observed |
| buffer.test | 10 | 0.000842s | 0.000824s | 0.000824s | byte equality observed |
| buffer_select.test | 10 | 0.000830s | 0.000857s | 0.000822s | byte equality observed |
| buffered_read_stream.test | 10 | 0.001042s | 0.001019s | 0.001023s | byte equality observed |
| buffered_read_stream_select.test | 10 | 0.001021s | 0.001019s | 0.000994s | byte equality observed |
| buffered_stream.test | 10 | 0.001015s | 0.000996s | 0.001018s | byte equality observed |
| buffered_stream_select.test | 10 | 0.001008s | 0.001028s | 0.001003s | byte equality observed |
| buffered_write_stream.test | 10 | 0.001016s | 0.000998s | 0.001011s | byte equality observed |
| buffered_write_stream_select.test | 10 | 0.001005s | 0.001007s | 0.000991s | byte equality observed |
| buffers_iterator.test | 10 | 0.000816s | 0.000831s | 0.000829s | byte equality observed |
| buffers_iterator_select.test | 10 | 0.000796s | 0.000800s | 0.000775s | byte equality observed |
| cancel_after.test | 1 | 0.002115s | 0.002145s | 0.002151s | byte equality observed |
| cancel_after_select.test | 1 | 0.001968s | 0.002012s | 0.002007s | byte equality observed |
| cancel_at.test | 1 | 0.001992s | 0.002040s | 0.001989s | byte equality observed |
| cancel_at_select.test | 1 | 0.002050s | 0.002080s | 0.002018s | byte equality observed |
| co_composed.test | 10 | 0.000759s | 0.000776s | 0.000740s | byte equality observed |
| co_composed_select.test | 10 | 0.000767s | 0.000772s | 0.000748s | byte equality observed |
| compose.test | 1 | 0.001155s | 0.001214s | 0.001119s | byte equality observed |
| compose_select.test | 1 | 0.001048s | 0.001057s | 0.001053s | byte equality observed |
| composed.test | 1 | 0.001143s | 0.001136s | 0.001106s | byte equality observed |
| composed_select.test | 1 | 0.001052s | 0.001072s | 0.001029s | byte equality observed |
| config.test | 10 | 0.000811s | 0.000813s | 0.000798s | byte equality observed |
| config_select.test | 10 | 0.000882s | 0.000867s | 0.000861s | byte equality observed |
| connect_pipe.test | 10 | 0.000908s | 0.000903s | 0.000888s | byte equality observed |
| connect_pipe_select.test | 10 | 0.000877s | 0.000887s | 0.000899s | byte equality observed |
| consign.test | 10 | 0.000882s | 0.000879s | 0.000865s | byte equality observed |
| consign_select.test | 10 | 0.000823s | 0.000830s | 0.000806s | byte equality observed |
| deadline_timer.test | 1 | 0.001790s | 0.001792s | 0.001737s | byte equality observed |
| deadline_timer_select.test | 1 | 0.001631s | 0.001567s | 0.001601s | byte equality observed |
| deferred.test | 10 | 0.000743s | 0.000727s | 0.000743s | byte equality observed |
| deferred_select.test | 10 | 0.000731s | 0.000724s | 0.000742s | byte equality observed |
| disposition.test | 10 | 0.000781s | 0.000780s | 0.000782s | byte equality observed |
| disposition_select.test | 10 | 0.000784s | 0.000776s | 0.000789s | byte equality observed |
| error.test | 10 | 0.000764s | 0.000763s | 0.000776s | byte equality observed |
| error_select.test | 10 | 0.000777s | 0.000773s | 0.000779s | byte equality observed |
| inline_executor.test | 10 | 0.000781s | 0.000775s | 0.000771s | byte equality observed |
| inline_executor_select.test | 10 | 0.000787s | 0.000777s | 0.000766s | byte equality observed |
| inline_or_executor.test | 10 | 0.000789s | 0.000790s | 0.000773s | byte equality observed |
| inline_or_executor_select.test | 10 | 0.000791s | 0.000791s | 0.000774s | byte equality observed |
| io_context.test | 1 | 0.001363s | 0.001390s | 0.001406s | byte equality observed |
| io_context_select.test | 1 | 0.001397s | 0.001378s | 0.001388s | byte equality observed |
| io_context_strand.test | 1 | 0.001325s | 0.001313s | 0.001340s | byte equality observed |
| io_context_strand_select.test | 1 | 0.001272s | 0.001283s | 0.001300s | byte equality observed |
| ip_host_name.test | 10 | 0.000756s | 0.000757s | 0.000751s | byte equality observed |
| ip_host_name_select.test | 10 | 0.000766s | 0.000751s | 0.000746s | byte equality observed |
| ip_icmp.test | 10 | 0.000793s | 0.000789s | 0.000754s | byte equality observed |
| ip_icmp_select.test | 10 | 0.000786s | 0.000805s | 0.000755s | byte equality observed |
| ip_multicast.test | 10 | 0.000856s | 0.000849s | 0.000837s | byte equality observed |
| ip_multicast_select.test | 10 | 0.000844s | 0.000842s | 0.000829s | byte equality observed |
| ip_tcp.test | 10 | 0.001044s | 0.001037s | 0.001037s | byte equality observed |
| ip_tcp_select.test | 10 | 0.001024s | 0.001021s | 0.001010s | byte equality observed |
| ip_udp.test | 10 | 0.000872s | 0.000866s | 0.000859s | byte equality observed |
| ip_udp_select.test | 10 | 0.000869s | 0.000858s | 0.000851s | byte equality observed |
| ip_unicast.test | 10 | 0.000835s | 0.000820s | 0.000823s | byte equality observed |
| ip_unicast_select.test | 10 | 0.000814s | 0.000811s | 0.000804s | byte equality observed |
| ip_v6_only.test | 10 | 0.000823s | 0.000818s | 0.000818s | byte equality observed |
| ip_v6_only_select.test | 10 | 0.000817s | 0.000809s | 0.000810s | byte equality observed |
| is_read_buffered.test | 10 | 0.000769s | 0.000747s | 0.000766s | byte equality observed |
| is_read_buffered_select.test | 10 | 0.000754s | 0.000751s | 0.000761s | byte equality observed |
| is_write_buffered.test | 10 | 0.000759s | 0.000743s | 0.000752s | byte equality observed |
| is_write_buffered_select.test | 10 | 0.000755s | 0.000748s | 0.000760s | byte equality observed |
| prepend.test | 10 | 0.000813s | 0.000821s | 0.000806s | byte equality observed |
| prepend_select.test | 10 | 0.000802s | 0.000793s | 0.000792s | byte equality observed |
| read.test | 10 | 0.001110s | 0.001120s | 0.001079s | byte equality observed |
| read_at.test | 10 | 0.001325s | 0.001447s | 0.001326s | byte equality observed |
| read_at_select.test | 10 | 0.001324s | 0.001441s | 0.001325s | byte equality observed |
| read_select.test | 10 | 0.001111s | 0.001175s | 0.001089s | byte equality observed |
| read_until.test | 10 | 0.000921s | 0.000971s | 0.000897s | byte equality observed |
| read_until_select.test | 10 | 0.000964s | 0.000970s | 0.000891s | byte equality observed |
| recycling_allocator.test | 10 | 0.000831s | 0.000832s | 0.000789s | byte equality observed |
| recycling_allocator_select.test | 10 | 0.000830s | 0.000828s | 0.000817s | byte equality observed |
| signal_set.test | 10 | 0.000840s | 0.000829s | 0.000838s | byte equality observed |
| signal_set_select.test | 10 | 0.000861s | 0.000858s | 0.000841s | byte equality observed |
| socket_base.test | 10 | 0.000924s | 0.000914s | 0.000903s | byte equality observed |
| socket_base_select.test | 10 | 0.000931s | 0.000934s | 0.000897s | byte equality observed |
| spawn.test | 10 | 0.000992s | 0.001014s | 0.001000s | byte equality observed |
| spawn_select.test | 10 | 0.001000s | 0.000992s | 0.000980s | byte equality observed |
| static_thread_pool.test | 10 | 0.000834s | 0.000850s | 0.000802s | byte equality observed |
| static_thread_pool_select.test | 10 | 0.000777s | 0.000787s | 0.000789s | byte equality observed |
| strand.test | 1 | 0.001360s | 0.001413s | 0.001385s | byte equality observed |
| strand_select.test | 1 | 0.001265s | 0.001267s | 0.001226s | byte equality observed |
| streambuf.test | 10 | 0.000793s | 0.000818s | 0.000802s | byte equality observed |
| streambuf_select.test | 10 | 0.000813s | 0.000818s | 0.000810s | byte equality observed |
| thread_pool.test | 10 | 0.001548s | 0.001495s | 0.001453s | byte equality observed |
| thread_pool_select.test | 10 | 0.001513s | 0.001520s | 0.001506s | byte equality observed |
| write.test | 10 | 0.001217s | 0.001201s | 0.001213s | byte equality observed |
| write_at.test | 10 | 0.001335s | 0.001312s | 0.001291s | byte equality observed |
| write_at_select.test | 10 | 0.001334s | 0.001302s | 0.001279s | byte equality observed |
| write_select.test | 10 | 0.001202s | 0.001165s | 0.001169s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
