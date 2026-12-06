# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.446912 | 1.179191 | 1.305568 | 0.002325 | 0.002453 | 0.001881 |
| constrained_ops.test | RUN | 0.499416 | 1.288245 | 1.561144 | 0.002162 | 0.002070 | 0.001970 |
| cpp-next_bug.test | RUN | 0.508337 | 1.370295 | 1.566435 | 0.002211 | 0.002173 | 0.001910 |
| deep_copy.test | RUN | 0.436238 | 1.226267 | 1.314573 | 0.001984 | 0.001911 | 0.001824 |
| display_expr.test | RUN | 0.526296 | 1.534490 | 1.620304 | 0.002200 | 0.002084 | 0.001973 |
| deduce_domain.test | RUN | 0.414881 | 1.078941 | 1.219165 | 0.002109 | 0.002299 | 0.001928 |
| env_var.test | RUN | 0.570727 | 2.641482 | 1.962260 | 0.002347 | 0.002469 | 0.002464 |
| examples.test | RUN | 0.539736 | 1.683882 | 1.787320 | 0.002111 | 0.002065 | 0.002036 |
| external_transforms.test | RUN | 0.529196 | 1.467980 | 1.621842 | 0.002056 | 0.002042 | 0.002107 |
| lambda.test | RUN | 0.520273 | 1.462517 | 1.655031 | 0.002298 | 0.002273 | 0.002049 |
| make_expr.test | RUN | 0.514730 | 2.463316 | 1.744223 | 0.002388 | 0.002974 | 0.002545 |
| matches.test | RUN | 0.470255 | 1.197304 | 1.410541 | 0.001993 | 0.002354 | 0.002068 |
| flatten.test | RUN | 0.884286 | 3.581200 | 3.503568 | 0.002312 | 0.002336 | 0.002047 |
| switch.test | RUN | 0.451212 | 1.198172 | 1.311593 | 0.002255 | 0.002336 | 0.001916 |
| toy_spirit.test | RUN | 0.505577 | 1.530921 | 1.707469 | 0.002075 | 0.002384 | 0.002089 |
| toy_spirit2.test | RUN | 0.545457 | 1.657632 | 1.836472 | 0.002097 | 0.002069 | 0.001959 |
| make.test | RUN | 0.430412 | 1.537411 | 1.311621 | 0.002403 | 0.002438 | 0.002201 |
| mem_ptr.test | RUN | 0.568179 | 2.564999 | 1.954794 | 0.002293 | 0.002476 | 0.002435 |
| mpl.test | RUN | 0.508743 | 1.241488 | 1.459869 | 0.002117 | 0.002370 | 0.002098 |
| noinvoke.test | RUN | 0.425769 | 1.070835 | 1.228756 | 0.002019 | 0.002217 | 0.002146 |
| pack_expansion.test | RUN | 0.525186 | 1.576312 | 1.495712 | 0.001712 | 0.002380 | 0.001617 |
| protect.test | RUN | 0.391728 | 1.028814 | 0.998127 | 0.001580 | 0.001588 | 0.001609 |
| bug2407.test | COMPILE | 0.298898 | 0.637880 | 0.883461 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.990×, 1.000× | 0.999× |
| clang | 0.975× | 0.979×, 0.971× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001289s | 0.001276s | 0.001272s | byte equality observed |
| constrained_ops.test | 10 | 0.001279s | 0.001284s | 0.001263s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001281s | 0.001264s | 0.001244s | byte equality observed |
| deduce_domain.test | 10 | 0.001254s | 0.001240s | 0.001249s | byte equality observed |
| deep_copy.test | 10 | 0.001254s | 0.001243s | 0.001237s | byte equality observed |
| display_expr.test | 10 | 0.001273s | 0.001286s | 0.001232s | byte equality observed |
| env_var.test | 10 | 0.001384s | 0.001370s | 0.001331s | byte equality observed |
| examples.test | 10 | 0.001318s | 0.001293s | 0.001227s | byte equality observed |
| external_transforms.test | 10 | 0.001305s | 0.001258s | 0.001272s | byte equality observed |
| flatten.test | 10 | 0.001291s | 0.001301s | 0.001274s | byte equality observed |
| lambda.test | 10 | 0.001263s | 0.001247s | 0.001264s | byte equality observed |
| make.test | 10 | 0.001321s | 0.001341s | 0.001300s | byte equality observed |
| make_expr.test | 10 | 0.001419s | 0.001412s | 0.001379s | byte equality observed |
| matches.test | 10 | 0.001293s | 0.001279s | 0.001264s | byte equality observed |
| mem_ptr.test | 10 | 0.001365s | 0.001359s | 0.001316s | byte equality observed |
| mpl.test | 10 | 0.001272s | 0.001273s | 0.001295s | byte equality observed |
| noinvoke.test | 10 | 0.001257s | 0.001264s | 0.001200s | byte equality observed |
| pack_expansion.test | 10 | 0.001286s | 0.001278s | 0.001270s | byte equality observed |
| protect.test | 10 | 0.001303s | 0.001280s | 0.001239s | byte equality observed |
| switch.test | 10 | 0.001266s | 0.001245s | 0.001238s | byte equality observed |
| toy_spirit.test | 10 | 0.001263s | 0.001272s | 0.001208s | byte equality observed |
| toy_spirit2.test | 10 | 0.001274s | 0.001248s | 0.001264s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
