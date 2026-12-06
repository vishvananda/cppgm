# Public benchmarks: Intel (GitHub)

Measured compiler: [`1bfec8c76`](https://github.com/vishvananda/cppgm/commit/1bfec8c765cff252346424b2f743f84c8091b0d1) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47684285433) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.33× | 74 | 2.96× | 74 |
| Compile CPU, `-O0` | 3.20× | 74 | 3.16× | 74 |
| Compile CPU, `-O3` | 4.31× | 80 | 3.84× | 80 |
| Compile peak RSS, `-O0` | 1.42× | 81 | 2.16× | 81 |
| Compile peak RSS, `-O3` | 1.69× | 81 | 2.27× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.10× | 81 | 1.07× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.03× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.900 to 1.025; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.062 | 0.258 | 4.16× | 0.216 | 3.48× | ok |
| Adobe-C++/loop_unroll | 0.047 | 0.573 | 12.19× | 0.172 | 3.66× | ok |
| Adobe-C++/simple_types_constant_folding | 0.051 | 0.681 | 13.35× | 0.206 | 4.04× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.046 | 0.471 | 10.24× | 0.177 | 3.85× | ok |
| Adobe-C++/stepanov_abstraction | 0.038 | 0.171 | 4.50× | 0.107 | 2.82× | ok |
| Adobe-C++/stepanov_vector | 0.074 | 0.273 | 3.69× | 0.224 | 3.03× | ok |
| Bullet | 4.847 | 16.241 | 3.35× | 15.151 | 3.13× | ok |
| CLAMR | 2.453 | 8.518 | 3.47× | 7.060 | 2.88× | ok |
| CoyoteBench/almabench | 0.026 | 0.066 | 2.54× | 0.079 | 3.04× | ok |
| CoyoteBench/fftbench | 0.093 | 0.234 | 2.52× | 0.300 | 3.23× | ok |
| CoyoteBench/huffbench | 0.025 | 0.066 | 2.64× | 0.084 | 3.36× | ok |
| CoyoteBench/lpbench | 0.026 | 0.067 | 2.58× | 0.075 | 2.88× | ok |
| DOE/HACCKernels | 0.099 | 0.255 | 2.58× | 0.300 | 3.03× | ok |
| DOE/HPCCG | 0.665 | 1.532 | 2.30× | 1.989 | 2.99× | ok |
| DOE/PENNANT | 1.344 | 4.232 | 3.15× | 3.858 | 2.87× | ok |
| DOE/miniFE | 0.546 | 2.199 | 4.03× | 1.801 | 3.30× | ok |
| Misc-C++-EH/spirit | 0.435 | 2.473 | 5.69× | 1.951 | 4.49× | ok |
| Misc-C++-Large/ray | 0.091 | 0.241 | 2.65× | 0.274 | 3.01× | ok |
| Misc-C++-Large/sphereflake | 0.083 | 0.196 | 2.36× | 0.300 | 3.61× | ok |
| Misc-C++/bigfib | 0.103 | 0.380 | 3.69× | 0.328 | 3.18× | ok |
| Misc-C++/oopack_v1p8 | 0.028 | 0.083 | 2.96× | 0.082 | 2.93× | ok |
| Misc-C++/stepanov_container | 0.139 | 0.563 | 4.05× | 0.434 | 3.12× | ok |
| Misc-C++/stepanov_v1p2 | 0.030 | 0.105 | 3.50× | 0.086 | 2.87× | ok |
| PAQ8p | 0.060 | 0.415 | 6.92× | 0.247 | 4.12× | ok |
| Prolangs-C++/life | 0.004 | 0.032 | — | 0.028 | — | ok |
| Prolangs-C++/ocean | 0.009 | 0.058 | — | 0.040 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.021 | — | 0.024 | — | ok |
| Shootout-C++-EH/except | 0.074 | 0.167 | 2.26× | 0.246 | 3.32× | ok |
| Shootout-C++/ackermann | 0.064 | 0.144 | 2.25× | 0.199 | 3.11× | ok |
| Shootout-C++/ary3 | 0.078 | 0.186 | 2.38× | 0.221 | 2.83× | ok |
| Shootout-C++/fibo | 0.066 | 0.170 | 2.58× | 0.203 | 3.08× | ok |
| Shootout-C++/hash | 0.097 | 0.274 | 2.82× | 0.293 | 3.02× | ok |
| Shootout-C++/hash2 | 0.104 | 0.312 | 3.00× | 0.290 | 2.79× | ok |
| Shootout-C++/heapsort | 0.080 | 0.165 | 2.06× | 0.235 | 2.94× | ok |
| Shootout-C++/lists | 0.073 | 0.194 | 2.66× | 0.214 | 2.93× | ok |
| Shootout-C++/lists1 | 0.079 | 0.207 | 2.62× | 0.246 | 3.11× | ok |
| Shootout-C++/matrix | 0.062 | 0.148 | 2.39× | 0.232 | 3.74× | ok |
| Shootout-C++/methcall | 0.065 | 0.143 | 2.20× | 0.193 | 2.97× | ok |
| Shootout-C++/moments | 0.087 | 0.241 | 2.77× | 0.244 | 2.80× | ok |
| Shootout-C++/random | 0.089 | 0.166 | 1.87× | 0.230 | 2.58× | ok |
| Shootout-C++/sieve | 0.080 | 0.212 | 2.65× | 0.254 | 3.17× | ok |
| SmallPT | 0.026 | 0.080 | 3.08× | 0.081 | 3.12× | ok |
| Stanford/Bubblesort | 0.008 | 0.025 | — | 0.028 | — | ok |
| Stanford/FloatMM | 0.008 | 0.025 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.009 | 0.032 | — | 0.033 | — | ok |
| Stanford/Treesort | 0.008 | 0.027 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.062 | 0.146 | 2.35× | 0.210 | 3.39× | ok |
| bg/fannkuchredux/3 | 0.030 | 0.067 | 2.23× | 0.079 | 2.63× | ok |
| bg/fasta/1 | 0.049 | 0.117 | 2.39× | 0.135 | 2.76× | ok |
| bg/fasta/2 | 0.052 | 0.119 | 2.29× | 0.131 | 2.52× | ok |
| bg/fasta/3 | 0.073 | 0.169 | 2.32× | 0.282 | 3.86× | ok |
| bg/fasta/4 | 0.062 | 0.155 | 2.50× | 0.163 | 2.63× | ok |
| bg/fasta/6 | 0.136 | 0.371 | 2.73× | 0.431 | 3.17× | ok |
| bg/mandelbrot/0 | 0.136 | 0.450 | 3.31× | 0.427 | 3.14× | ok |
| bg/mandelbrot/2 | 0.083 | 0.206 | 2.48× | 0.247 | 2.98× | ok |
| bg/mandelbrot/3 | 0.088 | 0.199 | 2.26× | 0.253 | 2.88× | ok |
| bg/mandelbrot/5 | 0.041 | 0.104 | 2.54× | 0.124 | 3.02× | ok |
| bg/mandelbrot/7 | 0.043 | 0.131 | 3.05× | 0.130 | 3.02× | ok |
| bg/mandelbrot/9 | 0.040 | 0.116 | 2.90× | 0.126 | 3.15× | ok |
| bg/nbody/1 | 0.027 | 0.089 | 3.30× | 0.086 | 3.19× | ok |
| bg/nbody/2 | 0.025 | 0.063 | 2.52× | 0.073 | 2.92× | ok |
| bg/nbody/3 | 0.026 | 0.067 | 2.58× | 0.071 | 2.73× | ok |
| bg/nbody/6 | 0.028 | 0.097 | 3.46× | 0.090 | 3.21× | ok |
| bg/pidigits/4 | 0.115 | 0.268 | 2.33× | 0.410 | 3.57× | ok |
| bg/pidigits/5 | 0.069 | 0.181 | 2.62× | 0.249 | 3.61× | ok |
| bg/revcomp/1 | 0.081 | 0.227 | 2.80× | 0.244 | 3.01× | ok |
| bg/revcomp/5 | 0.075 | 0.200 | 2.67× | 0.205 | 2.73× | ok |
| bg/spectralnorm/1 | 0.103 | 0.242 | 2.35× | 0.368 | 3.57× | ok |
| box2d | 1.408 | 4.262 | 3.03× | 3.733 | 2.65× | ok |
| fmt | 0.495 | 2.438 | 4.93× | 1.986 | 4.01× | ok |
| hexxagon | 0.252 | 0.540 | 2.14× | 0.723 | 2.87× | ok |
| lambda | 0.051 | 0.302 | 5.92× | 0.229 | 4.49× | ok |
| minisat | 0.063 | 0.271 | 4.30× | 0.219 | 3.48× | ok |
| nlohmann-json | 0.385 | 1.782 | 4.63× | 1.776 | 4.61× | ok |
| pugixml | 0.270 | 1.372 | 5.08× | 0.874 | 3.24× | ok |
| pugixml-tests | 3.435 | 14.677 | 4.27× | 12.457 | 3.63× | ok |
| rapidjson | 0.119 | 0.455 | 3.82× | 0.389 | 3.27× | ok |
| re2 | 2.879 | 10.907 | 3.79× | 6.707 | 2.33× | ok |
| re2-test-re2 | 4.749 | 15.285 | 3.22× | 16.075 | 3.38× | ok |
| re2-test-search | 4.677 | 13.881 | 2.97× | 14.338 | 3.07× | ok |
| tramp3d-v4 | 0.942 | 8.710 | 9.25× | 2.441 | 2.59× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.125 | 0.810 | 6.48× | 0.487 | 3.90× | ok |
| Adobe-C++/loop_unroll | 0.452 | 5.180 | 11.46× | 4.135 | 9.15× | ok |
| Adobe-C++/simple_types_constant_folding | 0.251 | 2.953 | 11.76× | 2.260 | 9.00× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.219 | 2.141 | 9.78× | 1.780 | 8.13× | ok |
| Adobe-C++/stepanov_abstraction | 0.099 | 0.961 | 9.71× | 0.473 | 4.78× | ok |
| Adobe-C++/stepanov_vector | 0.115 | 1.415 | 12.30× | 0.510 | 4.43× | ok |
| Bullet | 5.835 | 35.031 | 6.00× | 27.167 | 4.66× | ok |
| CLAMR | 4.099 | 22.082 | 5.39× | 18.110 | 4.42× | ok |
| CoyoteBench/almabench | 0.032 | 0.146 | 4.56× | 0.111 | 3.47× | ok |
| CoyoteBench/fftbench | 0.115 | 0.389 | 3.38× | 0.413 | 3.59× | ok |
| CoyoteBench/huffbench | 0.037 | 0.189 | 5.11× | 0.119 | 3.22× | ok |
| CoyoteBench/lpbench | 0.035 | 0.169 | 4.83× | 0.200 | 5.71× | ok |
| DOE/HACCKernels | 0.109 | 0.353 | 3.24× | 0.363 | 3.33× | ok |
| DOE/HPCCG | 0.732 | 2.200 | 3.01× | 2.134 | 2.92× | ok |
| DOE/PENNANT | 1.696 | 5.815 | 3.43× | 5.377 | 3.17× | ok |
| DOE/miniFE | 0.783 | 3.777 | 4.82× | 3.017 | 3.85× | ok |
| Misc-C++-EH/spirit | 0.662 | 3.752 | 5.67× | 3.334 | 5.04× | ok |
| Misc-C++-Large/ray | 0.102 | 0.428 | 4.20× | 0.389 | 3.81× | ok |
| Misc-C++-Large/sphereflake | 0.110 | 0.711 | 6.46× | 0.366 | 3.33× | ok |
| Misc-C++/bigfib | 0.130 | 0.554 | 4.26× | 0.521 | 4.01× | ok |
| Misc-C++/oopack_v1p8 | 0.035 | 0.165 | 4.71× | 0.155 | 4.43× | ok |
| Misc-C++/stepanov_container | 0.193 | 0.800 | 4.15× | 0.788 | 4.08× | ok |
| Misc-C++/stepanov_v1p2 | 0.044 | 0.211 | 4.80× | 0.177 | 4.02× | ok |
| PAQ8p | 0.300 | 3.559 | 11.86× | 1.714 | 5.71× | ok |
| Prolangs-C++/life | 0.011 | 0.103 | 9.36× | 0.068 | 6.18× | ok |
| Prolangs-C++/ocean | 0.020 | 0.188 | 9.40× | 0.106 | 5.30× | ok |
| Prolangs-C++/primes | 0.007 | 0.033 | — | 0.032 | — | ok |
| Shootout-C++-EH/except | 0.078 | 0.199 | 2.55× | 0.266 | 3.41× | ok |
| Shootout-C++/ackermann | 0.080 | 0.180 | 2.25× | 0.210 | 2.62× | ok |
| Shootout-C++/ary3 | 0.076 | 0.252 | 3.32× | 0.265 | 3.49× | ok |
| Shootout-C++/fibo | 0.068 | 0.186 | 2.74× | 0.209 | 3.07× | ok |
| Shootout-C++/hash | 0.114 | 0.371 | 3.25× | 0.540 | 4.74× | ok |
| Shootout-C++/hash2 | 0.117 | 0.485 | 4.15× | 0.421 | 3.60× | ok |
| Shootout-C++/heapsort | 0.084 | 0.199 | 2.37× | 0.251 | 2.99× | ok |
| Shootout-C++/lists | 0.077 | 0.219 | 2.84× | 0.251 | 3.26× | ok |
| Shootout-C++/lists1 | 0.088 | 0.249 | 2.83× | 0.272 | 3.09× | ok |
| Shootout-C++/matrix | 0.073 | 0.200 | 2.74× | 0.273 | 3.74× | ok |
| Shootout-C++/methcall | 0.067 | 0.175 | 2.61× | 0.205 | 3.06× | ok |
| Shootout-C++/moments | 0.099 | 0.350 | 3.54× | 0.301 | 3.04× | ok |
| Shootout-C++/random | 0.080 | 0.188 | 2.35× | 0.240 | 3.00× | ok |
| Shootout-C++/sieve | 0.087 | 0.237 | 2.72× | 0.275 | 3.16× | ok |
| SmallPT | 0.037 | 0.289 | 7.81× | 0.156 | 4.22× | ok |
| Stanford/Bubblesort | 0.011 | 0.050 | 4.55× | 0.046 | 4.18× | ok |
| Stanford/FloatMM | 0.012 | 0.057 | 4.75× | 0.065 | 5.42× | ok |
| Stanford/Puzzle | 0.021 | 0.115 | 5.48× | 0.111 | 5.29× | ok |
| Stanford/Treesort | 0.014 | 0.080 | 5.71× | 0.050 | 3.57× | ok |
| bg/binarytrees/2 | 0.069 | 0.395 | 5.72× | 0.211 | 3.06× | ok |
| bg/fannkuchredux/3 | 0.035 | 0.112 | 3.20× | 0.110 | 3.14× | ok |
| bg/fasta/1 | 0.055 | 0.154 | 2.80× | 0.173 | 3.15× | ok |
| bg/fasta/2 | 0.063 | 0.158 | 2.51× | 0.171 | 2.71× | ok |
| bg/fasta/3 | 0.081 | 0.212 | 2.62× | 0.256 | 3.16× | ok |
| bg/fasta/4 | 0.067 | 0.182 | 2.72× | 0.257 | 3.84× | ok |
| bg/fasta/6 | 0.146 | 0.463 | 3.17× | 0.528 | 3.62× | ok |
| bg/mandelbrot/0 | 0.172 | 0.594 | 3.45× | 0.620 | 3.60× | ok |
| bg/mandelbrot/2 | 0.092 | 0.247 | 2.68× | 0.284 | 3.09× | ok |
| bg/mandelbrot/3 | 0.105 | 0.226 | 2.15× | 0.279 | 2.66× | ok |
| bg/mandelbrot/5 | 0.055 | 0.147 | 2.67× | 0.138 | 2.51× | ok |
| bg/mandelbrot/7 | 0.054 | 0.194 | 3.59× | 0.182 | 3.37× | ok |
| bg/mandelbrot/9 | 0.053 | 0.171 | 3.23× | 0.147 | 2.77× | ok |
| bg/nbody/1 | 0.039 | 0.144 | 3.69× | 0.164 | 4.21× | ok |
| bg/nbody/2 | 0.032 | 0.128 | 4.00× | 0.124 | 3.88× | ok |
| bg/nbody/3 | 0.031 | 0.115 | 3.71× | 0.111 | 3.58× | ok |
| bg/nbody/6 | 0.040 | 0.156 | 3.90× | 0.170 | 4.25× | ok |
| bg/pidigits/4 | 0.117 | 0.325 | 2.78× | 0.434 | 3.71× | ok |
| bg/pidigits/5 | 0.074 | 0.191 | 2.58× | 0.274 | 3.70× | ok |
| bg/revcomp/1 | 0.093 | 0.262 | 2.82× | 0.282 | 3.03× | ok |
| bg/revcomp/5 | 0.083 | 0.254 | 3.06× | 0.282 | 3.40× | ok |
| bg/spectralnorm/1 | 0.111 | 0.328 | 2.95× | 0.411 | 3.70× | ok |
| box2d | 1.683 | 6.756 | 4.01× | 4.489 | 2.67× | ok |
| fmt | 0.988 | 5.414 | 5.48× | 4.103 | 4.15× | ok |
| hexxagon | 0.290 | 1.047 | 3.61× | 0.979 | 3.38× | ok |
| lambda | 0.124 | 1.126 | 9.08× | 0.573 | 4.62× | ok |
| minisat | 0.143 | 0.904 | 6.32× | 0.650 | 4.55× | ok |
| nlohmann-json | 0.758 | 3.266 | 4.31× | 2.928 | 3.86× | ok |
| pugixml | 0.703 | 5.656 | 8.05× | 3.394 | 4.83× | ok |
| pugixml-tests | 5.141 | 34.545 | 6.72× | 23.959 | 4.66× | ok |
| rapidjson | 0.234 | 1.211 | 5.18× | 0.742 | 3.17× | ok |
| re2 | 2.876 | 17.894 | 6.22× | 9.982 | 3.47× | ok |
| re2-test-re2 | 5.919 | 26.489 | 4.48× | 23.052 | 3.89× | ok |
| re2-test-search | 5.930 | 23.909 | 4.03× | 21.554 | 3.63× | ok |
| tramp3d-v4 | 2.563 | 22.357 | 8.72× | 13.354 | 5.21× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.058 | 0.136 | 2.34× | 0.184 | 3.17× | ok |
| Adobe-C++/loop_unroll | 0.033 | 0.099 | 3.00× | 0.100 | 3.03× | ok |
| Adobe-C++/simple_types_constant_folding | 0.035 | 0.102 | 2.91× | 0.106 | 3.03× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.034 | 0.092 | 2.71× | 0.096 | 2.82× | ok |
| Adobe-C++/stepanov_abstraction | 0.033 | 0.066 | 2.00× | 0.086 | 2.61× | ok |
| Adobe-C++/stepanov_vector | 0.055 | 0.121 | 2.20× | 0.180 | 3.27× | ok |
| Bullet | 4.329 | 9.720 | 2.25× | 11.973 | 2.77× | ok |
| CLAMR | 2.104 | 4.463 | 2.12× | 5.715 | 2.72× | ok |
| CoyoteBench/almabench | 0.026 | 0.053 | 2.04× | 0.074 | 2.85× | ok |
| CoyoteBench/fftbench | 0.091 | 0.203 | 2.23× | 0.276 | 3.03× | ok |
| CoyoteBench/huffbench | 0.026 | 0.057 | 2.19× | 0.081 | 3.12× | ok |
| CoyoteBench/lpbench | 0.027 | 0.054 | 2.00× | 0.070 | 2.59× | ok |
| DOE/HACCKernels | 0.098 | 0.227 | 2.32× | 0.279 | 2.85× | ok |
| DOE/HPCCG | 0.655 | 1.319 | 2.01× | 2.144 | 3.27× | ok |
| DOE/PENNANT | 1.269 | 3.193 | 2.52× | 3.396 | 2.68× | ok |
| DOE/miniFE | 0.501 | 1.283 | 2.56× | 1.537 | 3.07× | ok |
| Misc-C++-EH/spirit | 0.306 | 0.800 | 2.61× | 1.266 | 4.14× | ok |
| Misc-C++-Large/ray | 0.088 | 0.197 | 2.24× | 0.251 | 2.85× | ok |
| Misc-C++-Large/sphereflake | 0.082 | 0.173 | 2.11× | 0.242 | 2.95× | ok |
| Misc-C++/bigfib | 0.094 | 0.247 | 2.63× | 0.287 | 3.05× | ok |
| Misc-C++/oopack_v1p8 | 0.027 | 0.057 | 2.11× | 0.074 | 2.74× | ok |
| Misc-C++/stepanov_container | 0.125 | 0.323 | 2.58× | 0.368 | 2.94× | ok |
| Misc-C++/stepanov_v1p2 | 0.029 | 0.056 | 1.93× | 0.073 | 2.52× | ok |
| PAQ8p | 0.039 | 0.105 | 2.69× | 0.138 | 3.54× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.021 | — | ok |
| Prolangs-C++/ocean | 0.008 | 0.020 | — | 0.027 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.014 | — | 0.022 | — | ok |
| Shootout-C++-EH/except | 0.071 | 0.166 | 2.34× | 0.235 | 3.31× | ok |
| Shootout-C++/ackermann | 0.064 | 0.146 | 2.28× | 0.192 | 3.00× | ok |
| Shootout-C++/ary3 | 0.073 | 0.166 | 2.27× | 0.208 | 2.85× | ok |
| Shootout-C++/fibo | 0.066 | 0.169 | 2.56× | 0.192 | 2.91× | ok |
| Shootout-C++/hash | 0.091 | 0.207 | 2.27× | 0.261 | 2.87× | ok |
| Shootout-C++/hash2 | 0.098 | 0.237 | 2.42× | 0.256 | 2.61× | ok |
| Shootout-C++/heapsort | 0.081 | 0.166 | 2.05× | 0.223 | 2.75× | ok |
| Shootout-C++/lists | 0.070 | 0.160 | 2.29× | 0.195 | 2.79× | ok |
| Shootout-C++/lists1 | 0.076 | 0.168 | 2.21× | 0.216 | 2.84× | ok |
| Shootout-C++/matrix | 0.064 | 0.146 | 2.28× | 0.235 | 3.67× | ok |
| Shootout-C++/methcall | 0.063 | 0.138 | 2.19× | 0.185 | 2.94× | ok |
| Shootout-C++/moments | 0.084 | 0.191 | 2.27× | 0.220 | 2.62× | ok |
| Shootout-C++/random | 0.082 | 0.167 | 2.04× | 0.221 | 2.70× | ok |
| Shootout-C++/sieve | 0.077 | 0.203 | 2.64× | 0.231 | 3.00× | ok |
| SmallPT | 0.025 | 0.051 | 2.04× | 0.072 | 2.88× | ok |
| Stanford/Bubblesort | 0.009 | 0.021 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.020 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.009 | 0.022 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.062 | 0.145 | 2.34× | 0.196 | 3.16× | ok |
| bg/fannkuchredux/3 | 0.030 | 0.057 | 1.90× | 0.075 | 2.50× | ok |
| bg/fasta/1 | 0.047 | 0.092 | 1.96× | 0.125 | 2.66× | ok |
| bg/fasta/2 | 0.053 | 0.094 | 1.77× | 0.128 | 2.42× | ok |
| bg/fasta/3 | 0.073 | 0.159 | 2.18× | 0.213 | 2.92× | ok |
| bg/fasta/4 | 0.062 | 0.149 | 2.40× | 0.159 | 2.56× | ok |
| bg/fasta/6 | 0.116 | 0.312 | 2.69× | 0.379 | 3.27× | ok |
| bg/mandelbrot/0 | 0.121 | 0.307 | 2.54× | 0.401 | 3.31× | ok |
| bg/mandelbrot/2 | 0.081 | 0.181 | 2.23× | 0.230 | 2.84× | ok |
| bg/mandelbrot/3 | 0.090 | 0.216 | 2.40× | 0.255 | 2.83× | ok |
| bg/mandelbrot/5 | 0.039 | 0.084 | 2.15× | 0.110 | 2.82× | ok |
| bg/mandelbrot/7 | 0.040 | 0.085 | 2.12× | 0.117 | 2.92× | ok |
| bg/mandelbrot/9 | 0.038 | 0.082 | 2.16× | 0.102 | 2.68× | ok |
| bg/nbody/1 | 0.025 | 0.052 | 2.08× | 0.075 | 3.00× | ok |
| bg/nbody/2 | 0.027 | 0.053 | 1.96× | 0.069 | 2.56× | ok |
| bg/nbody/3 | 0.026 | 0.053 | 2.04× | 0.066 | 2.54× | ok |
| bg/nbody/6 | 0.026 | 0.052 | 2.00× | 0.073 | 2.81× | ok |
| bg/pidigits/4 | 0.112 | 0.240 | 2.14× | 0.313 | 2.79× | ok |
| bg/pidigits/5 | 0.072 | 0.172 | 2.39× | 0.235 | 3.26× | ok |
| bg/revcomp/1 | 0.077 | 0.184 | 2.39× | 0.229 | 2.97× | ok |
| bg/revcomp/5 | 0.072 | 0.170 | 2.36× | 0.185 | 2.57× | ok |
| bg/spectralnorm/1 | 0.101 | 0.224 | 2.22× | 0.338 | 3.35× | ok |
| box2d | 1.323 | 2.867 | 2.17× | 3.748 | 2.83× | ok |
| fmt | 0.407 | 1.076 | 2.64× | 1.588 | 3.90× | ok |
| hexxagon | 0.243 | 0.514 | 2.12× | 0.676 | 2.78× | ok |
| lambda | 0.040 | 0.123 | 3.08× | 0.163 | 4.08× | ok |
| minisat | 0.053 | 0.129 | 2.43× | 0.161 | 3.04× | ok |
| nlohmann-json | 0.303 | 0.912 | 3.01× | 1.260 | 4.16× | ok |
| pugixml | 0.204 | 0.523 | 2.56× | 0.724 | 3.55× | ok |
| pugixml-tests | 2.636 | 7.428 | 2.82× | 9.276 | 3.52× | ok |
| rapidjson | 0.093 | 0.233 | 2.51× | 0.297 | 3.19× | ok |
| re2 | 2.614 | 6.293 | 2.41× | 5.664 | 2.17× | ok |
| re2-test-re2 | 4.260 | 9.823 | 2.31× | 12.908 | 3.03× | ok |
| re2-test-search | 4.239 | 9.395 | 2.22× | 13.524 | 3.19× | ok |
| tramp3d-v4 | 0.419 | 2.291 | 5.47× | 1.436 | 3.43× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
