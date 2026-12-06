# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.432779 | 1.167055 | 1.301306 | 0.002312 | 0.002113 | 0.001839 |
| constrained_ops.test | RUN | 0.491010 | 1.246073 | 1.460440 | 0.002032 | 0.001988 | 0.001873 |
| cpp-next_bug.test | RUN | 0.504161 | 1.356590 | 1.579473 | 0.001794 | 0.002123 | 0.001786 |
| deep_copy.test | RUN | 0.419435 | 1.176223 | 1.285862 | 0.002040 | 0.001902 | 0.001817 |
| display_expr.test | RUN | 0.511267 | 1.482384 | 1.598420 | 0.002145 | 0.002096 | 0.001659 |
| deduce_domain.test | RUN | 0.407188 | 1.054525 | 1.168238 | 0.001858 | 0.002150 | 0.001647 |
| env_var.test | RUN | 0.555767 | 2.572755 | 1.912245 | 0.002267 | 0.002358 | 0.002254 |
| examples.test | RUN | 0.521916 | 1.641431 | 1.787669 | 0.002118 | 0.001944 | 0.002035 |
| external_transforms.test | RUN | 0.525112 | 1.417673 | 1.603488 | 0.002172 | 0.002045 | 0.001793 |
| lambda.test | RUN | 0.501014 | 1.445182 | 1.615171 | 0.002104 | 0.002008 | 0.002087 |
| make_expr.test | RUN | 0.504998 | 2.396457 | 1.744403 | 0.002282 | 0.002336 | 0.002330 |
| matches.test | RUN | 0.447613 | 1.180732 | 1.393523 | 0.001851 | 0.002255 | 0.001849 |
| flatten.test | RUN | 0.871170 | 3.447209 | 3.452206 | 0.002073 | 0.002375 | 0.001968 |
| switch.test | RUN | 0.437394 | 1.181901 | 1.322674 | 0.002316 | 0.002247 | 0.001890 |
| toy_spirit.test | RUN | 0.492961 | 1.500353 | 1.688445 | 0.001928 | 0.002042 | 0.001886 |
| toy_spirit2.test | RUN | 0.538196 | 1.608750 | 1.798513 | 0.001879 | 0.002053 | 0.001911 |
| make.test | RUN | 0.419204 | 1.525514 | 1.326707 | 0.002132 | 0.002194 | 0.002209 |
| mem_ptr.test | RUN | 0.557215 | 2.471183 | 1.950420 | 0.002355 | 0.002299 | 0.002188 |
| mpl.test | RUN | 0.496589 | 1.248846 | 1.451406 | 0.001842 | 0.002227 | 0.001937 |
| noinvoke.test | RUN | 0.419858 | 1.033842 | 1.180352 | 0.001998 | 0.002062 | 0.001866 |
| pack_expansion.test | RUN | 0.457654 | 1.560897 | 1.580300 | 0.001593 | 0.002104 | 0.001980 |
| protect.test | RUN | 0.408192 | 1.084332 | 0.965091 | 0.001548 | 0.001525 | 0.001411 |
| bug2407.test | COMPILE | 0.383153 | 0.648063 | 0.700453 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.998× | 0.999×, 0.996× | 0.996× |
| clang | 0.975× | 0.980×, 0.969× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.001315s | 0.001289s | 0.001241s | byte equality observed |
| constrained_ops.test | 10 | 0.001263s | 0.001252s | 0.001255s | byte equality observed |
| cpp-next_bug.test | 10 | 0.001256s | 0.001246s | 0.001225s | byte equality observed |
| deduce_domain.test | 10 | 0.001245s | 0.001247s | 0.001239s | byte equality observed |
| deep_copy.test | 10 | 0.001262s | 0.001253s | 0.001264s | byte equality observed |
| display_expr.test | 10 | 0.001272s | 0.001247s | 0.001208s | byte equality observed |
| env_var.test | 10 | 0.001369s | 0.001375s | 0.001321s | byte equality observed |
| examples.test | 10 | 0.001315s | 0.001286s | 0.001264s | byte equality observed |
| external_transforms.test | 10 | 0.001273s | 0.001343s | 0.001239s | byte equality observed |
| flatten.test | 10 | 0.001297s | 0.001289s | 0.001265s | byte equality observed |
| lambda.test | 10 | 0.001236s | 0.001273s | 0.001221s | byte equality observed |
| make.test | 10 | 0.001320s | 0.001323s | 0.001293s | byte equality observed |
| make_expr.test | 10 | 0.001390s | 0.001389s | 0.001371s | byte equality observed |
| matches.test | 10 | 0.001292s | 0.001273s | 0.001235s | byte equality observed |
| mem_ptr.test | 10 | 0.001351s | 0.001355s | 0.001348s | byte equality observed |
| mpl.test | 10 | 0.001291s | 0.001268s | 0.001270s | byte equality observed |
| noinvoke.test | 10 | 0.001258s | 0.001242s | 0.001246s | byte equality observed |
| pack_expansion.test | 10 | 0.001276s | 0.001291s | 0.001248s | byte equality observed |
| protect.test | 10 | 0.001270s | 0.001269s | 0.001241s | byte equality observed |
| switch.test | 10 | 0.001260s | 0.001252s | 0.001236s | byte equality observed |
| toy_spirit.test | 10 | 0.001263s | 0.001273s | 0.001237s | byte equality observed |
| toy_spirit2.test | 10 | 0.001282s | 0.001252s | 0.001229s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
