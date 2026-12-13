# Public benchmarks: Intel (GitHub)

Measured compiler: [`c72c4052d`](https://github.com/vishvananda/cppgm/commit/c72c4052d513f47a4e45dd34afdf11e177b19612) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49020109664) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.28× | 76 | 2.88× | 76 |
| Compile CPU, `-O0` | 3.19× | 76 | 3.13× | 76 |
| Compile CPU, `-O3` | 4.37× | 80 | 3.88× | 80 |
| Compile peak RSS, `-O0` | 1.42× | 81 | 2.14× | 81 |
| Compile peak RSS, `-O3` | 1.69× | 81 | 2.25× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.13× | 81 | 1.09× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.03× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.955 to 1.020; raw observations and block ratios are retained in the artifact.

## Slowest generated code, by run-time instructions

| Program | vs g++ |
| --- | ---: |
| tramp3d-v4 | 0.78× |
| bg/spectralnorm/1 | 0.83× |
| bg/nbody/2 | 0.86× |
| bg/nbody/3 | 0.87× |
| bg/mandelbrot/7 | 0.88× |
| bg/mandelbrot/9 | 0.89× |
| bg/mandelbrot/5 | 0.89× |
| CoyoteBench/fftbench | 0.89× |
| DOE/PENNANT | 0.90× |
| bg/mandelbrot/2 | 0.93× |

## Compile CPU times

Times are CPU seconds, excluding linking. Speed is reference time divided by cppgm time; higher is better. Every program is listed. Missing times show a dash. Ratios are omitted for failed programs or when either time is below 10 ms.

Compilation is measured once per compiler and level; the ABBA/BAAB repetitions apply to generated-program execution and self-built compiler speed.

### O0 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.072 | 0.253 | 3.51× | 0.174 | 2.42× | ok |
| Adobe-C++/loop_unroll | 0.054 | 0.566 | 10.48× | 0.211 | 3.91× | ok |
| Adobe-C++/simple_types_constant_folding | 0.057 | 0.659 | 11.56× | 0.210 | 3.68× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.050 | 0.478 | 9.56× | 0.192 | 3.84× | ok |
| Adobe-C++/stepanov_abstraction | 0.038 | 0.179 | 4.71× | 0.136 | 3.58× | ok |
| Adobe-C++/stepanov_vector | 0.064 | 0.271 | 4.23× | 0.196 | 3.06× | ok |
| Bullet | 4.464 | 18.528 | 4.15× | 15.279 | 3.42× | ok |
| CLAMR | 2.577 | 9.798 | 3.80× | 8.778 | 3.41× | ok |
| CoyoteBench/almabench | 0.029 | 0.076 | 2.62× | 0.080 | 2.76× | ok |
| CoyoteBench/fftbench | 0.103 | 0.237 | 2.30× | 0.306 | 2.97× | ok |
| CoyoteBench/huffbench | 0.026 | 0.070 | 2.69× | 0.080 | 3.08× | ok |
| CoyoteBench/lpbench | 0.026 | 0.068 | 2.62× | 0.072 | 2.77× | ok |
| DOE/HACCKernels | 0.099 | 0.244 | 2.46× | 0.384 | 3.88× | ok |
| DOE/HPCCG | 0.617 | 1.530 | 2.48× | 1.876 | 3.04× | ok |
| DOE/PENNANT | 1.462 | 3.651 | 2.50× | 4.475 | 3.06× | ok |
| DOE/miniFE | 0.641 | 2.078 | 3.24× | 1.852 | 2.89× | ok |
| Misc-C++-EH/spirit | 0.435 | 2.289 | 5.26× | 1.815 | 4.17× | ok |
| Misc-C++-Large/ray | 0.096 | 0.259 | 2.70× | 0.335 | 3.49× | ok |
| Misc-C++-Large/sphereflake | 0.086 | 0.200 | 2.33× | 0.291 | 3.38× | ok |
| Misc-C++/bigfib | 0.125 | 0.393 | 3.14× | 0.399 | 3.19× | ok |
| Misc-C++/oopack_v1p8 | 0.032 | 0.093 | 2.91× | 0.096 | 3.00× | ok |
| Misc-C++/stepanov_container | 0.162 | 0.587 | 3.62× | 0.500 | 3.09× | ok |
| Misc-C++/stepanov_v1p2 | 0.031 | 0.118 | 3.81× | 0.089 | 2.87× | ok |
| PAQ8p | 0.065 | 0.449 | 6.91× | 0.220 | 3.38× | ok |
| Prolangs-C++/life | 0.004 | 0.032 | — | 0.029 | — | ok |
| Prolangs-C++/ocean | 0.012 | 0.067 | 5.58× | 0.041 | 3.42× | ok |
| Prolangs-C++/primes | 0.006 | 0.023 | — | 0.029 | — | ok |
| Shootout-C++-EH/except | 0.065 | 0.147 | 2.26× | 0.199 | 3.06× | ok |
| Shootout-C++/ackermann | 0.072 | 0.162 | 2.25× | 0.231 | 3.21× | ok |
| Shootout-C++/ary3 | 0.075 | 0.183 | 2.44× | 0.220 | 2.93× | ok |
| Shootout-C++/fibo | 0.074 | 0.161 | 2.18× | 0.229 | 3.09× | ok |
| Shootout-C++/hash | 0.098 | 0.277 | 2.83× | 0.294 | 3.00× | ok |
| Shootout-C++/hash2 | 0.108 | 0.298 | 2.76× | 0.304 | 2.81× | ok |
| Shootout-C++/heapsort | 0.094 | 0.185 | 1.97× | 0.245 | 2.61× | ok |
| Shootout-C++/lists | 0.071 | 0.188 | 2.65× | 0.224 | 3.15× | ok |
| Shootout-C++/lists1 | 0.084 | 0.212 | 2.52× | 0.293 | 3.49× | ok |
| Shootout-C++/matrix | 0.065 | 0.176 | 2.71× | 0.196 | 3.02× | ok |
| Shootout-C++/methcall | 0.068 | 0.146 | 2.15× | 0.192 | 2.82× | ok |
| Shootout-C++/moments | 0.092 | 0.239 | 2.60× | 0.254 | 2.76× | ok |
| Shootout-C++/random | 0.079 | 0.169 | 2.14× | 0.229 | 2.90× | ok |
| Shootout-C++/sieve | 0.084 | 0.228 | 2.71× | 0.256 | 3.05× | ok |
| SmallPT | 0.027 | 0.089 | 3.30× | 0.085 | 3.15× | ok |
| Stanford/Bubblesort | 0.009 | 0.025 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.026 | — | 0.030 | — | ok |
| Stanford/Puzzle | 0.010 | 0.033 | 3.30× | 0.032 | 3.20× | ok |
| Stanford/Treesort | 0.009 | 0.031 | — | 0.032 | — | ok |
| bg/binarytrees/2 | 0.066 | 0.157 | 2.38× | 0.244 | 3.70× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.070 | 2.19× | 0.080 | 2.50× | ok |
| bg/fasta/1 | 0.049 | 0.120 | 2.45× | 0.128 | 2.61× | ok |
| bg/fasta/2 | 0.051 | 0.125 | 2.45× | 0.142 | 2.78× | ok |
| bg/fasta/3 | 0.079 | 0.180 | 2.28× | 0.217 | 2.75× | ok |
| bg/fasta/4 | 0.072 | 0.144 | 2.00× | 0.175 | 2.43× | ok |
| bg/fasta/6 | 0.150 | 0.367 | 2.45× | 0.445 | 2.97× | ok |
| bg/mandelbrot/0 | 0.162 | 0.459 | 2.83× | 0.492 | 3.04× | ok |
| bg/mandelbrot/2 | 0.096 | 0.230 | 2.40× | 0.274 | 2.85× | ok |
| bg/mandelbrot/3 | 0.091 | 0.203 | 2.23× | 0.259 | 2.85× | ok |
| bg/mandelbrot/5 | 0.044 | 0.108 | 2.45× | 0.128 | 2.91× | ok |
| bg/mandelbrot/7 | 0.046 | 0.125 | 2.72× | 0.129 | 2.80× | ok |
| bg/mandelbrot/9 | 0.043 | 0.106 | 2.47× | 0.134 | 3.12× | ok |
| bg/nbody/1 | 0.026 | 0.100 | 3.85× | 0.087 | 3.35× | ok |
| bg/nbody/2 | 0.025 | 0.071 | 2.84× | 0.089 | 3.56× | ok |
| bg/nbody/3 | 0.024 | 0.072 | 3.00× | 0.074 | 3.08× | ok |
| bg/nbody/6 | 0.027 | 0.091 | 3.37× | 0.089 | 3.30× | ok |
| bg/pidigits/4 | 0.112 | 0.292 | 2.61× | 0.362 | 3.23× | ok |
| bg/pidigits/5 | 0.083 | 0.184 | 2.22× | 0.249 | 3.00× | ok |
| bg/revcomp/1 | 0.081 | 0.212 | 2.62× | 0.239 | 2.95× | ok |
| bg/revcomp/5 | 0.079 | 0.193 | 2.44× | 0.228 | 2.89× | ok |
| bg/spectralnorm/1 | 0.099 | 0.267 | 2.70× | 0.292 | 2.95× | ok |
| box2d | 1.400 | 4.174 | 2.98× | 3.420 | 2.44× | ok |
| fmt | 0.508 | 2.424 | 4.77× | 2.025 | 3.99× | ok |
| hexxagon | 0.214 | 0.650 | 3.04× | 0.717 | 3.35× | ok |
| lambda | 0.045 | 0.313 | 6.96× | 0.184 | 4.09× | ok |
| minisat | 0.054 | 0.256 | 4.74× | 0.219 | 4.06× | ok |
| nlohmann-json | 0.390 | 1.761 | 4.52× | 1.797 | 4.61× | ok |
| pugixml | 0.269 | 1.428 | 5.31× | 0.920 | 3.42× | ok |
| pugixml-tests | 3.271 | 14.422 | 4.41× | 11.582 | 3.54× | ok |
| rapidjson | 0.118 | 0.474 | 4.02× | 0.385 | 3.26× | ok |
| re2 | 2.735 | 10.616 | 3.88× | 6.575 | 2.40× | ok |
| re2-test-re2 | 4.523 | 15.068 | 3.33× | 15.896 | 3.51× | ok |
| re2-test-search | 4.614 | 13.909 | 3.01× | 15.188 | 3.29× | ok |
| tramp3d-v4 | 1.006 | 8.269 | 8.22× | 2.613 | 2.60× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.119 | 0.814 | 6.84× | 0.571 | 4.80× | ok |
| Adobe-C++/loop_unroll | 0.471 | 5.530 | 11.74× | 4.164 | 8.84× | ok |
| Adobe-C++/simple_types_constant_folding | 0.313 | 3.160 | 10.10× | 2.534 | 8.10× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.226 | 2.188 | 9.68× | 1.863 | 8.24× | ok |
| Adobe-C++/stepanov_abstraction | 0.103 | 1.043 | 10.13× | 0.448 | 4.35× | ok |
| Adobe-C++/stepanov_vector | 0.116 | 1.203 | 10.37× | 0.630 | 5.43× | ok |
| Bullet | 5.894 | 39.108 | 6.64× | 26.966 | 4.58× | ok |
| CLAMR | 4.614 | 24.300 | 5.27× | 16.821 | 3.65× | ok |
| CoyoteBench/almabench | 0.034 | 0.168 | 4.94× | 0.117 | 3.44× | ok |
| CoyoteBench/fftbench | 0.125 | 0.403 | 3.22× | 0.416 | 3.33× | ok |
| CoyoteBench/huffbench | 0.038 | 0.226 | 5.95× | 0.126 | 3.32× | ok |
| CoyoteBench/lpbench | 0.035 | 0.172 | 4.91× | 0.174 | 4.97× | ok |
| DOE/HACCKernels | 0.105 | 0.355 | 3.38× | 0.442 | 4.21× | ok |
| DOE/HPCCG | 0.668 | 2.295 | 3.44× | 2.168 | 3.25× | ok |
| DOE/PENNANT | 1.681 | 6.417 | 3.82× | 5.503 | 3.27× | ok |
| DOE/miniFE | 0.809 | 4.269 | 5.28× | 3.065 | 3.79× | ok |
| Misc-C++-EH/spirit | 0.617 | 3.731 | 6.05× | 3.584 | 5.81× | ok |
| Misc-C++-Large/ray | 0.117 | 0.442 | 3.78× | 0.387 | 3.31× | ok |
| Misc-C++-Large/sphereflake | 0.103 | 0.721 | 7.00× | 0.393 | 3.82× | ok |
| Misc-C++/bigfib | 0.154 | 0.573 | 3.72× | 0.562 | 3.65× | ok |
| Misc-C++/oopack_v1p8 | 0.040 | 0.184 | 4.60× | 0.174 | 4.35× | ok |
| Misc-C++/stepanov_container | 0.230 | 0.946 | 4.11× | 0.868 | 3.77× | ok |
| Misc-C++/stepanov_v1p2 | 0.040 | 0.291 | 7.27× | 0.197 | 4.92× | ok |
| PAQ8p | 0.318 | 3.827 | 12.03× | 1.655 | 5.20× | ok |
| Prolangs-C++/life | 0.010 | 0.103 | 10.30× | 0.071 | 7.10× | ok |
| Prolangs-C++/ocean | 0.021 | 0.215 | 10.24× | 0.106 | 5.05× | ok |
| Prolangs-C++/primes | 0.008 | 0.035 | — | 0.038 | — | ok |
| Shootout-C++-EH/except | 0.068 | 0.174 | 2.56× | 0.211 | 3.10× | ok |
| Shootout-C++/ackermann | 0.076 | 0.202 | 2.66× | 0.243 | 3.20× | ok |
| Shootout-C++/ary3 | 0.088 | 0.221 | 2.51× | 0.280 | 3.18× | ok |
| Shootout-C++/fibo | 0.076 | 0.204 | 2.68× | 0.254 | 3.34× | ok |
| Shootout-C++/hash | 0.116 | 0.374 | 3.22× | 0.416 | 3.59× | ok |
| Shootout-C++/hash2 | 0.141 | 0.460 | 3.26× | 0.410 | 2.91× | ok |
| Shootout-C++/heapsort | 0.098 | 0.212 | 2.16× | 0.259 | 2.64× | ok |
| Shootout-C++/lists | 0.078 | 0.218 | 2.79× | 0.245 | 3.14× | ok |
| Shootout-C++/lists1 | 0.094 | 0.252 | 2.68× | 0.344 | 3.66× | ok |
| Shootout-C++/matrix | 0.072 | 0.201 | 2.79× | 0.287 | 3.99× | ok |
| Shootout-C++/methcall | 0.069 | 0.179 | 2.59× | 0.213 | 3.09× | ok |
| Shootout-C++/moments | 0.103 | 0.301 | 2.92× | 0.316 | 3.07× | ok |
| Shootout-C++/random | 0.082 | 0.195 | 2.38× | 0.242 | 2.95× | ok |
| Shootout-C++/sieve | 0.091 | 0.259 | 2.85× | 0.282 | 3.10× | ok |
| SmallPT | 0.040 | 0.278 | 6.95× | 0.164 | 4.10× | ok |
| Stanford/Bubblesort | 0.011 | 0.051 | 4.64× | 0.045 | 4.09× | ok |
| Stanford/FloatMM | 0.012 | 0.058 | 4.83× | 0.066 | 5.50× | ok |
| Stanford/Puzzle | 0.022 | 0.121 | 5.50× | 0.111 | 5.05× | ok |
| Stanford/Treesort | 0.015 | 0.088 | 5.87× | 0.055 | 3.67× | ok |
| bg/binarytrees/2 | 0.071 | 0.416 | 5.86× | 0.232 | 3.27× | ok |
| bg/fannkuchredux/3 | 0.036 | 0.116 | 3.22× | 0.109 | 3.03× | ok |
| bg/fasta/1 | 0.055 | 0.155 | 2.82× | 0.165 | 3.00× | ok |
| bg/fasta/2 | 0.055 | 0.182 | 3.31× | 0.205 | 3.73× | ok |
| bg/fasta/3 | 0.093 | 0.220 | 2.37× | 0.301 | 3.24× | ok |
| bg/fasta/4 | 0.076 | 0.176 | 2.32× | 0.209 | 2.75× | ok |
| bg/fasta/6 | 0.145 | 0.447 | 3.08× | 0.529 | 3.65× | ok |
| bg/mandelbrot/0 | 0.189 | 0.658 | 3.48× | 0.608 | 3.22× | ok |
| bg/mandelbrot/2 | 0.091 | 0.276 | 3.03× | 0.358 | 3.93× | ok |
| bg/mandelbrot/3 | 0.091 | 0.237 | 2.60× | 0.291 | 3.20× | ok |
| bg/mandelbrot/5 | 0.054 | 0.157 | 2.91× | 0.152 | 2.81× | ok |
| bg/mandelbrot/7 | 0.055 | 0.196 | 3.56× | 0.173 | 3.15× | ok |
| bg/mandelbrot/9 | 0.053 | 0.168 | 3.17× | 0.151 | 2.85× | ok |
| bg/nbody/1 | 0.038 | 0.158 | 4.16× | 0.164 | 4.32× | ok |
| bg/nbody/2 | 0.033 | 0.119 | 3.61× | 0.128 | 3.88× | ok |
| bg/nbody/3 | 0.029 | 0.109 | 3.76× | 0.104 | 3.59× | ok |
| bg/nbody/6 | 0.041 | 0.156 | 3.80× | 0.166 | 4.05× | ok |
| bg/pidigits/4 | 0.116 | 0.333 | 2.87× | 0.411 | 3.54× | ok |
| bg/pidigits/5 | 0.071 | 0.195 | 2.75× | 0.278 | 3.92× | ok |
| bg/revcomp/1 | 0.087 | 0.276 | 3.17× | 0.280 | 3.22× | ok |
| bg/revcomp/5 | 0.085 | 0.224 | 2.64× | 0.271 | 3.19× | ok |
| bg/spectralnorm/1 | 0.109 | 0.336 | 3.08× | 0.342 | 3.14× | ok |
| box2d | 1.658 | 7.477 | 4.51× | 6.289 | 3.79× | ok |
| fmt | 0.984 | 5.224 | 5.31× | 4.086 | 4.15× | ok |
| hexxagon | 0.261 | 1.005 | 3.85× | 1.122 | 4.30× | ok |
| lambda | 0.111 | 1.015 | 9.14× | 0.491 | 4.42× | ok |
| minisat | 0.144 | 1.003 | 6.97× | 0.649 | 4.51× | ok |
| nlohmann-json | 0.750 | 3.297 | 4.40× | 2.966 | 3.95× | ok |
| pugixml | 0.710 | 5.530 | 7.79× | 3.730 | 5.25× | ok |
| pugixml-tests | 4.634 | 33.757 | 7.28× | 23.353 | 5.04× | ok |
| rapidjson | 0.241 | 1.213 | 5.03× | 0.722 | 3.00× | ok |
| re2 | 2.942 | 17.773 | 6.04× | 9.882 | 3.36× | ok |
| re2-test-re2 | 5.778 | 26.116 | 4.52× | 22.203 | 3.84× | ok |
| re2-test-search | 5.733 | 23.976 | 4.18× | 20.510 | 3.58× | ok |
| tramp3d-v4 | 2.590 | 24.337 | 9.40× | 14.126 | 5.45× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.058 | 0.136 | 2.34× | 0.150 | 2.59× | ok |
| Adobe-C++/loop_unroll | 0.038 | 0.098 | 2.58× | 0.114 | 3.00× | ok |
| Adobe-C++/simple_types_constant_folding | 0.042 | 0.104 | 2.48× | 0.106 | 2.52× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.037 | 0.092 | 2.49× | 0.100 | 2.70× | ok |
| Adobe-C++/stepanov_abstraction | 0.031 | 0.067 | 2.16× | 0.100 | 3.23× | ok |
| Adobe-C++/stepanov_vector | 0.056 | 0.120 | 2.14× | 0.157 | 2.80× | ok |
| Bullet | 4.053 | 11.472 | 2.83× | 12.203 | 3.01× | ok |
| CLAMR | 2.238 | 5.368 | 2.40× | 7.295 | 3.26× | ok |
| CoyoteBench/almabench | 0.028 | 0.062 | 2.21× | 0.075 | 2.68× | ok |
| CoyoteBench/fftbench | 0.101 | 0.207 | 2.05× | 0.281 | 2.78× | ok |
| CoyoteBench/huffbench | 0.027 | 0.059 | 2.19× | 0.076 | 2.81× | ok |
| CoyoteBench/lpbench | 0.026 | 0.055 | 2.12× | 0.068 | 2.62× | ok |
| DOE/HACCKernels | 0.096 | 0.216 | 2.25× | 0.355 | 3.70× | ok |
| DOE/HPCCG | 0.665 | 1.435 | 2.16× | 1.741 | 2.62× | ok |
| DOE/PENNANT | 1.365 | 2.976 | 2.18× | 3.517 | 2.58× | ok |
| DOE/miniFE | 0.577 | 1.369 | 2.37× | 1.588 | 2.75× | ok |
| Misc-C++-EH/spirit | 0.313 | 0.803 | 2.57× | 1.139 | 3.64× | ok |
| Misc-C++-Large/ray | 0.092 | 0.239 | 2.60× | 0.299 | 3.25× | ok |
| Misc-C++-Large/sphereflake | 0.084 | 0.174 | 2.07× | 0.265 | 3.15× | ok |
| Misc-C++/bigfib | 0.113 | 0.261 | 2.31× | 0.337 | 2.98× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.064 | 2.21× | 0.084 | 2.90× | ok |
| Misc-C++/stepanov_container | 0.143 | 0.341 | 2.38× | 0.415 | 2.90× | ok |
| Misc-C++/stepanov_v1p2 | 0.028 | 0.062 | 2.21× | 0.075 | 2.68× | ok |
| PAQ8p | 0.042 | 0.118 | 2.81× | 0.121 | 2.88× | ok |
| Prolangs-C++/life | 0.003 | 0.009 | — | 0.021 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.023 | 2.30× | 0.028 | 2.80× | ok |
| Prolangs-C++/primes | 0.006 | 0.016 | — | 0.026 | — | ok |
| Shootout-C++-EH/except | 0.064 | 0.144 | 2.25× | 0.188 | 2.94× | ok |
| Shootout-C++/ackermann | 0.072 | 0.167 | 2.32× | 0.222 | 3.08× | ok |
| Shootout-C++/ary3 | 0.071 | 0.167 | 2.35× | 0.203 | 2.86× | ok |
| Shootout-C++/fibo | 0.074 | 0.167 | 2.26× | 0.220 | 2.97× | ok |
| Shootout-C++/hash | 0.093 | 0.209 | 2.25× | 0.263 | 2.83× | ok |
| Shootout-C++/hash2 | 0.101 | 0.214 | 2.12× | 0.266 | 2.63× | ok |
| Shootout-C++/heapsort | 0.092 | 0.185 | 2.01× | 0.238 | 2.59× | ok |
| Shootout-C++/lists | 0.069 | 0.156 | 2.26× | 0.206 | 2.99× | ok |
| Shootout-C++/lists1 | 0.081 | 0.173 | 2.14× | 0.263 | 3.25× | ok |
| Shootout-C++/matrix | 0.065 | 0.176 | 2.71× | 0.186 | 2.86× | ok |
| Shootout-C++/methcall | 0.068 | 0.144 | 2.12× | 0.183 | 2.69× | ok |
| Shootout-C++/moments | 0.087 | 0.187 | 2.15× | 0.228 | 2.62× | ok |
| Shootout-C++/random | 0.080 | 0.170 | 2.12× | 0.221 | 2.76× | ok |
| Shootout-C++/sieve | 0.080 | 0.185 | 2.31× | 0.234 | 2.92× | ok |
| SmallPT | 0.026 | 0.055 | 2.12× | 0.076 | 2.92× | ok |
| Stanford/Bubblesort | 0.009 | 0.022 | — | 0.028 | — | ok |
| Stanford/FloatMM | 0.009 | 0.021 | — | 0.028 | — | ok |
| Stanford/Puzzle | 0.009 | 0.023 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.010 | 0.024 | 2.40× | 0.031 | 3.10× | ok |
| bg/binarytrees/2 | 0.066 | 0.155 | 2.35× | 0.191 | 2.89× | ok |
| bg/fannkuchredux/3 | 0.031 | 0.059 | 1.90× | 0.075 | 2.42× | ok |
| bg/fasta/1 | 0.046 | 0.094 | 2.04× | 0.116 | 2.52× | ok |
| bg/fasta/2 | 0.048 | 0.100 | 2.08× | 0.126 | 2.62× | ok |
| bg/fasta/3 | 0.077 | 0.169 | 2.19× | 0.205 | 2.66× | ok |
| bg/fasta/4 | 0.076 | 0.138 | 1.82× | 0.183 | 2.41× | ok |
| bg/fasta/6 | 0.137 | 0.263 | 1.92× | 0.358 | 2.61× | ok |
| bg/mandelbrot/0 | 0.132 | 0.330 | 2.50× | 0.382 | 2.89× | ok |
| bg/mandelbrot/2 | 0.093 | 0.210 | 2.26× | 0.254 | 2.73× | ok |
| bg/mandelbrot/3 | 0.088 | 0.198 | 2.25× | 0.248 | 2.82× | ok |
| bg/mandelbrot/5 | 0.042 | 0.080 | 1.90× | 0.119 | 2.83× | ok |
| bg/mandelbrot/7 | 0.043 | 0.088 | 2.05× | 0.115 | 2.67× | ok |
| bg/mandelbrot/9 | 0.040 | 0.076 | 1.90× | 0.103 | 2.57× | ok |
| bg/nbody/1 | 0.025 | 0.059 | 2.36× | 0.075 | 3.00× | ok |
| bg/nbody/2 | 0.025 | 0.058 | 2.32× | 0.079 | 3.16× | ok |
| bg/nbody/3 | 0.024 | 0.059 | 2.46× | 0.069 | 2.88× | ok |
| bg/nbody/6 | 0.026 | 0.053 | 2.04× | 0.075 | 2.88× | ok |
| bg/pidigits/4 | 0.111 | 0.263 | 2.37× | 0.385 | 3.47× | ok |
| bg/pidigits/5 | 0.077 | 0.159 | 2.06× | 0.229 | 2.97× | ok |
| bg/revcomp/1 | 0.080 | 0.167 | 2.09× | 0.215 | 2.69× | ok |
| bg/revcomp/5 | 0.074 | 0.156 | 2.11× | 0.207 | 2.80× | ok |
| bg/spectralnorm/1 | 0.102 | 0.226 | 2.22× | 0.275 | 2.70× | ok |
| box2d | 1.361 | 2.758 | 2.03× | 2.997 | 2.20× | ok |
| fmt | 0.444 | 1.072 | 2.41× | 1.545 | 3.48× | ok |
| hexxagon | 0.212 | 0.605 | 2.85× | 0.667 | 3.15× | ok |
| lambda | 0.036 | 0.109 | 3.03× | 0.131 | 3.64× | ok |
| minisat | 0.045 | 0.110 | 2.44× | 0.162 | 3.60× | ok |
| nlohmann-json | 0.301 | 0.782 | 2.60× | 1.333 | 4.43× | ok |
| pugixml | 0.203 | 0.513 | 2.53× | 0.685 | 3.37× | ok |
| pugixml-tests | 2.937 | 7.285 | 2.48× | 9.369 | 3.19× | ok |
| rapidjson | 0.096 | 0.236 | 2.46× | 0.298 | 3.10× | ok |
| re2 | 2.892 | 6.490 | 2.24× | 5.618 | 1.94× | ok |
| re2-test-re2 | 4.114 | 9.712 | 2.36× | 12.757 | 3.10× | ok |
| re2-test-search | 4.179 | 9.318 | 2.23× | 13.188 | 3.16× | ok |
| tramp3d-v4 | 0.652 | 2.373 | 3.64× | 1.526 | 2.34× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
