# Public benchmarks: AMD EPYC

Measured compiler: [`fb7c0f3c4`](https://github.com/vishvananda/cppgm/commit/fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/46805935872) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: AMD EPYC 9V74 80-Core Processor.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.21× | 79 | 2.92× | 79 |
| Compile CPU, `-O0` | 2.98× | 79 | 3.13× | 79 |
| Compile CPU, `-O3` | 4.13× | 80 | 3.81× | 80 |
| Compile peak RSS, `-O0` | 1.46× | 81 | 2.33× | 81 |
| Compile peak RSS, `-O3` | 1.71× | 81 | 2.43× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.21× | 81 | 1.24× | 81 |
| Run CPU, `-O3` | 1.02× | 80 | 1.01× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.967 to 1.067; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.088 | 0.298 | 3.39× | 0.223 | 2.53× | ok |
| Adobe-C++/loop_unroll | 0.080 | 0.611 | 7.64× | 0.226 | 2.83× | ok |
| Adobe-C++/simple_types_constant_folding | 0.073 | 0.716 | 9.81× | 0.294 | 4.03× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.066 | 0.509 | 7.71× | 0.315 | 4.77× | ok |
| Adobe-C++/stepanov_abstraction | 0.051 | 0.208 | 4.08× | 0.155 | 3.04× | ok |
| Adobe-C++/stepanov_vector | 0.085 | 0.332 | 3.91× | 0.307 | 3.61× | ok |
| Bullet | 5.802 | 20.523 | 3.54× | 19.780 | 3.41× | ok |
| CLAMR | 3.079 | 10.582 | 3.44× | 9.368 | 3.04× | ok |
| CoyoteBench/almabench | 0.043 | 0.102 | 2.37× | 0.097 | 2.26× | ok |
| CoyoteBench/fftbench | 0.140 | 0.302 | 2.16× | 0.412 | 2.94× | ok |
| CoyoteBench/huffbench | 0.038 | 0.081 | 2.13× | 0.111 | 2.92× | ok |
| CoyoteBench/lpbench | 0.035 | 0.083 | 2.37× | 0.089 | 2.54× | ok |
| DOE/HACCKernels | 0.132 | 0.292 | 2.21× | 0.401 | 3.04× | ok |
| DOE/HPCCG | 0.781 | 1.848 | 2.37× | 2.411 | 3.09× | ok |
| DOE/PENNANT | 1.693 | 4.408 | 2.60× | 5.145 | 3.04× | ok |
| DOE/miniFE | 0.722 | 2.236 | 3.10× | 2.329 | 3.23× | ok |
| Misc-C++-EH/spirit | 0.460 | 3.268 | 7.10× | 2.370 | 5.15× | ok |
| Misc-C++-Large/ray | 0.118 | 0.359 | 3.04× | 0.355 | 3.01× | ok |
| Misc-C++-Large/sphereflake | 0.108 | 0.248 | 2.30× | 0.376 | 3.48× | ok |
| Misc-C++/bigfib | 0.144 | 0.427 | 2.97× | 0.471 | 3.27× | ok |
| Misc-C++/oopack_v1p8 | 0.044 | 0.117 | 2.66× | 0.119 | 2.70× | ok |
| Misc-C++/stepanov_container | 0.190 | 0.619 | 3.26× | 0.673 | 3.54× | ok |
| Misc-C++/stepanov_v1p2 | 0.036 | 0.133 | 3.69× | 0.115 | 3.19× | ok |
| PAQ8p | 0.077 | 0.507 | 6.58× | 0.257 | 3.34× | ok |
| Prolangs-C++/life | 0.004 | 0.036 | — | 0.032 | — | ok |
| Prolangs-C++/ocean | 0.014 | 0.074 | 5.29× | 0.058 | 4.14× | ok |
| Prolangs-C++/primes | 0.007 | 0.028 | — | 0.032 | — | ok |
| Shootout-C++-EH/except | 0.086 | 0.188 | 2.19× | 0.258 | 3.00× | ok |
| Shootout-C++/ackermann | 0.092 | 0.181 | 1.97× | 0.255 | 2.77× | ok |
| Shootout-C++/ary3 | 0.095 | 0.226 | 2.38× | 0.294 | 3.09× | ok |
| Shootout-C++/fibo | 0.101 | 0.180 | 1.78× | 0.322 | 3.19× | ok |
| Shootout-C++/hash | 0.126 | 0.332 | 2.63× | 0.371 | 2.94× | ok |
| Shootout-C++/hash2 | 0.139 | 0.335 | 2.41× | 0.377 | 2.71× | ok |
| Shootout-C++/heapsort | 0.101 | 0.216 | 2.14× | 0.291 | 2.88× | ok |
| Shootout-C++/lists | 0.094 | 0.257 | 2.73× | 0.281 | 2.99× | ok |
| Shootout-C++/lists1 | 0.107 | 0.268 | 2.50× | 0.305 | 2.85× | ok |
| Shootout-C++/matrix | 0.085 | 0.172 | 2.02× | 0.265 | 3.12× | ok |
| Shootout-C++/methcall | 0.089 | 0.190 | 2.13× | 0.254 | 2.85× | ok |
| Shootout-C++/moments | 0.123 | 0.301 | 2.45× | 0.354 | 2.88× | ok |
| Shootout-C++/random | 0.104 | 0.212 | 2.04× | 0.289 | 2.78× | ok |
| Shootout-C++/sieve | 0.107 | 0.281 | 2.63× | 0.334 | 3.12× | ok |
| SmallPT | 0.038 | 0.108 | 2.84× | 0.102 | 2.68× | ok |
| Stanford/Bubblesort | 0.011 | 0.032 | 2.91× | 0.037 | 3.36× | ok |
| Stanford/FloatMM | 0.012 | 0.033 | 2.75× | 0.040 | 3.33× | ok |
| Stanford/Puzzle | 0.013 | 0.042 | 3.23× | 0.042 | 3.23× | ok |
| Stanford/Treesort | 0.011 | 0.036 | 3.27× | 0.041 | 3.73× | ok |
| bg/binarytrees/2 | 0.083 | 0.185 | 2.23× | 0.258 | 3.11× | ok |
| bg/fannkuchredux/3 | 0.041 | 0.079 | 1.93× | 0.103 | 2.51× | ok |
| bg/fasta/1 | 0.062 | 0.146 | 2.35× | 0.167 | 2.69× | ok |
| bg/fasta/2 | 0.066 | 0.146 | 2.21× | 0.166 | 2.52× | ok |
| bg/fasta/3 | 0.097 | 0.211 | 2.18× | 0.277 | 2.86× | ok |
| bg/fasta/4 | 0.091 | 0.180 | 1.98× | 0.252 | 2.77× | ok |
| bg/fasta/6 | 0.156 | 0.452 | 2.90× | 0.533 | 3.42× | ok |
| bg/mandelbrot/0 | 0.178 | 0.575 | 3.23× | 0.565 | 3.17× | ok |
| bg/mandelbrot/2 | 0.106 | 0.261 | 2.46× | 0.403 | 3.80× | ok |
| bg/mandelbrot/3 | 0.113 | 0.236 | 2.09× | 0.353 | 3.12× | ok |
| bg/mandelbrot/5 | 0.054 | 0.132 | 2.44× | 0.148 | 2.74× | ok |
| bg/mandelbrot/7 | 0.052 | 0.148 | 2.85× | 0.198 | 3.81× | ok |
| bg/mandelbrot/9 | 0.053 | 0.128 | 2.42× | 0.150 | 2.83× | ok |
| bg/nbody/1 | 0.035 | 0.118 | 3.37× | 0.110 | 3.14× | ok |
| bg/nbody/2 | 0.034 | 0.081 | 2.38× | 0.088 | 2.59× | ok |
| bg/nbody/3 | 0.032 | 0.084 | 2.62× | 0.093 | 2.91× | ok |
| bg/nbody/6 | 0.037 | 0.119 | 3.22× | 0.107 | 2.89× | ok |
| bg/pidigits/4 | 0.147 | 0.377 | 2.56× | 0.548 | 3.73× | ok |
| bg/pidigits/5 | 0.093 | 0.210 | 2.26× | 0.279 | 3.00× | ok |
| bg/revcomp/1 | 0.099 | 0.253 | 2.56× | 0.296 | 2.99× | ok |
| bg/revcomp/5 | 0.094 | 0.264 | 2.81× | 0.266 | 2.83× | ok |
| bg/spectralnorm/1 | 0.141 | 0.307 | 2.18× | 0.448 | 3.18× | ok |
| box2d | 1.817 | 5.154 | 2.84× | 5.960 | 3.28× | ok |
| fmt | 0.601 | 2.467 | 4.10× | 2.540 | 4.23× | ok |
| hexxagon | 0.328 | 0.713 | 2.17× | 0.897 | 2.73× | ok |
| lambda | 0.071 | 0.360 | 5.07× | 0.289 | 4.07× | ok |
| minisat | 0.078 | 0.338 | 4.33× | 0.261 | 3.35× | ok |
| nlohmann-json | 0.432 | 2.044 | 4.73× | 2.290 | 5.30× | ok |
| pugixml | 0.342 | 1.447 | 4.23× | 1.076 | 3.15× | ok |
| pugixml-tests | 4.657 | 17.266 | 3.71× | 16.352 | 3.51× | ok |
| rapidjson | 0.152 | 0.503 | 3.31× | 0.429 | 2.82× | ok |
| re2 | 4.255 | 11.908 | 2.80× | 8.205 | 1.93× | ok |
| re2-test-re2 | 5.817 | 17.389 | 2.99× | 19.416 | 3.34× | ok |
| re2-test-search | 5.672 | 17.205 | 3.03× | 18.216 | 3.21× | ok |
| tramp3d-v4 | 0.816 | 9.679 | 11.86× | 3.128 | 3.83× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.129 | 0.972 | 7.53× | 0.544 | 4.22× | ok |
| Adobe-C++/loop_unroll | 0.519 | 5.695 | 10.97× | 4.749 | 9.15× | ok |
| Adobe-C++/simple_types_constant_folding | 0.284 | 3.099 | 10.91× | 2.430 | 8.56× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.272 | 2.465 | 9.06× | 1.989 | 7.31× | ok |
| Adobe-C++/stepanov_abstraction | 0.113 | 1.102 | 9.75× | 0.566 | 5.01× | ok |
| Adobe-C++/stepanov_vector | 0.150 | 1.413 | 9.42× | 0.773 | 5.15× | ok |
| Bullet | 7.567 | 41.764 | 5.52× | 30.597 | 4.04× | ok |
| CLAMR | 4.817 | 26.294 | 5.46× | 20.489 | 4.25× | ok |
| CoyoteBench/almabench | 0.040 | 0.201 | 5.03× | 0.133 | 3.33× | ok |
| CoyoteBench/fftbench | 0.158 | 0.461 | 2.92× | 0.645 | 4.08× | ok |
| CoyoteBench/huffbench | 0.050 | 0.262 | 5.24× | 0.153 | 3.06× | ok |
| CoyoteBench/lpbench | 0.044 | 0.189 | 4.30× | 0.195 | 4.43× | ok |
| DOE/HACCKernels | 0.142 | 0.430 | 3.03× | 0.452 | 3.18× | ok |
| DOE/HPCCG | 0.857 | 2.607 | 3.04× | 2.796 | 3.26× | ok |
| DOE/PENNANT | 2.079 | 6.746 | 3.24× | 7.226 | 3.48× | ok |
| DOE/miniFE | 0.960 | 4.389 | 4.57× | 3.907 | 4.07× | ok |
| Misc-C++-EH/spirit | 0.687 | 4.286 | 6.24× | 3.965 | 5.77× | ok |
| Misc-C++-Large/ray | 0.124 | 0.506 | 4.08× | 0.565 | 4.56× | ok |
| Misc-C++-Large/sphereflake | 0.148 | 0.805 | 5.44× | 0.544 | 3.68× | ok |
| Misc-C++/bigfib | 0.169 | 0.598 | 3.54× | 0.607 | 3.59× | ok |
| Misc-C++/oopack_v1p8 | 0.053 | 0.212 | 4.00× | 0.173 | 3.26× | ok |
| Misc-C++/stepanov_container | 0.277 | 0.963 | 3.48× | 1.105 | 3.99× | ok |
| Misc-C++/stepanov_v1p2 | 0.045 | 0.256 | 5.69× | 0.252 | 5.60× | ok |
| PAQ8p | 0.317 | 4.129 | 13.03× | 1.754 | 5.53× | ok |
| Prolangs-C++/life | 0.011 | 0.115 | 10.45× | 0.076 | 6.91× | ok |
| Prolangs-C++/ocean | 0.025 | 0.222 | 8.88× | 0.128 | 5.12× | ok |
| Prolangs-C++/primes | 0.009 | 0.040 | — | 0.039 | — | ok |
| Shootout-C++-EH/except | 0.086 | 0.219 | 2.55× | 0.266 | 3.09× | ok |
| Shootout-C++/ackermann | 0.096 | 0.262 | 2.73× | 0.267 | 2.78× | ok |
| Shootout-C++/ary3 | 0.101 | 0.265 | 2.62× | 0.357 | 3.53× | ok |
| Shootout-C++/fibo | 0.110 | 0.268 | 2.44× | 0.321 | 2.92× | ok |
| Shootout-C++/hash | 0.145 | 0.435 | 3.00× | 0.477 | 3.29× | ok |
| Shootout-C++/hash2 | 0.151 | 0.483 | 3.20× | 0.512 | 3.39× | ok |
| Shootout-C++/heapsort | 0.111 | 0.284 | 2.56× | 0.308 | 2.77× | ok |
| Shootout-C++/lists | 0.099 | 0.264 | 2.67× | 0.316 | 3.19× | ok |
| Shootout-C++/lists1 | 0.108 | 0.318 | 2.94× | 0.343 | 3.18× | ok |
| Shootout-C++/matrix | 0.097 | 0.245 | 2.53× | 0.358 | 3.69× | ok |
| Shootout-C++/methcall | 0.108 | 0.234 | 2.17× | 0.269 | 2.49× | ok |
| Shootout-C++/moments | 0.133 | 0.360 | 2.71× | 0.396 | 2.98× | ok |
| Shootout-C++/random | 0.105 | 0.239 | 2.28× | 0.298 | 2.84× | ok |
| Shootout-C++/sieve | 0.112 | 0.286 | 2.55× | 0.340 | 3.04× | ok |
| SmallPT | 0.048 | 0.334 | 6.96× | 0.220 | 4.58× | ok |
| Stanford/Bubblesort | 0.014 | 0.061 | 4.36× | 0.055 | 3.93× | ok |
| Stanford/FloatMM | 0.016 | 0.070 | 4.38× | 0.076 | 4.75× | ok |
| Stanford/Puzzle | 0.027 | 0.136 | 5.04× | 0.128 | 4.74× | ok |
| Stanford/Treesort | 0.017 | 0.093 | 5.47× | 0.060 | 3.53× | ok |
| bg/binarytrees/2 | 0.091 | 0.479 | 5.26× | 0.270 | 2.97× | ok |
| bg/fannkuchredux/3 | 0.046 | 0.138 | 3.00× | 0.133 | 2.89× | ok |
| bg/fasta/1 | 0.076 | 0.177 | 2.33× | 0.204 | 2.68× | ok |
| bg/fasta/2 | 0.068 | 0.182 | 2.68× | 0.208 | 3.06× | ok |
| bg/fasta/3 | 0.101 | 0.248 | 2.46× | 0.323 | 3.20× | ok |
| bg/fasta/4 | 0.093 | 0.212 | 2.28× | 0.268 | 2.88× | ok |
| bg/fasta/6 | 0.170 | 0.503 | 2.96× | 0.577 | 3.39× | ok |
| bg/mandelbrot/0 | 0.202 | 0.752 | 3.72× | 0.916 | 4.53× | ok |
| bg/mandelbrot/2 | 0.111 | 0.312 | 2.81× | 0.399 | 3.59× | ok |
| bg/mandelbrot/3 | 0.116 | 0.324 | 2.79× | 0.339 | 2.92× | ok |
| bg/mandelbrot/5 | 0.059 | 0.199 | 3.37× | 0.177 | 3.00× | ok |
| bg/mandelbrot/7 | 0.059 | 0.218 | 3.69× | 0.196 | 3.32× | ok |
| bg/mandelbrot/9 | 0.064 | 0.195 | 3.05× | 0.193 | 3.02× | ok |
| bg/nbody/1 | 0.048 | 0.177 | 3.69× | 0.193 | 4.02× | ok |
| bg/nbody/2 | 0.039 | 0.141 | 3.62× | 0.132 | 3.38× | ok |
| bg/nbody/3 | 0.038 | 0.137 | 3.61× | 0.155 | 4.08× | ok |
| bg/nbody/6 | 0.049 | 0.180 | 3.67× | 0.194 | 3.96× | ok |
| bg/pidigits/4 | 0.154 | 0.420 | 2.73× | 0.500 | 3.25× | ok |
| bg/pidigits/5 | 0.100 | 0.261 | 2.61× | 0.376 | 3.76× | ok |
| bg/revcomp/1 | 0.106 | 0.287 | 2.71× | 0.405 | 3.82× | ok |
| bg/revcomp/5 | 0.103 | 0.259 | 2.51× | 0.302 | 2.93× | ok |
| bg/spectralnorm/1 | 0.136 | 0.414 | 3.04× | 0.517 | 3.80× | ok |
| box2d | 2.289 | 8.619 | 3.77× | 8.088 | 3.53× | ok |
| fmt | 1.076 | 5.452 | 5.07× | 4.722 | 4.39× | ok |
| hexxagon | 0.386 | 1.294 | 3.35× | 1.169 | 3.03× | ok |
| lambda | 0.141 | 1.232 | 8.74× | 0.644 | 4.57× | ok |
| minisat | 0.156 | 1.006 | 6.45× | 0.746 | 4.78× | ok |
| nlohmann-json | 0.860 | 4.069 | 4.73× | 3.368 | 3.92× | ok |
| pugixml | 0.662 | 6.045 | 9.13× | 3.894 | 5.88× | ok |
| pugixml-tests | 6.294 | 38.685 | 6.15× | 29.331 | 4.66× | ok |
| rapidjson | 0.257 | 1.291 | 5.02× | 0.811 | 3.16× | ok |
| re2 | 3.755 | 20.174 | 5.37× | 11.600 | 3.09× | ok |
| re2-test-re2 | 7.091 | 29.471 | 4.16× | 26.603 | 3.75× | ok |
| re2-test-search | 6.826 | 27.186 | 3.98× | 17.384 | 2.55× | ok |
| tramp3d-v4 | 2.575 | 19.609 | 7.62× | 14.991 | 5.82× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.082 | 0.162 | 1.98× | 0.186 | 2.27× | ok |
| Adobe-C++/loop_unroll | 0.045 | 0.124 | 2.76× | 0.131 | 2.91× | ok |
| Adobe-C++/simple_types_constant_folding | 0.051 | 0.127 | 2.49× | 0.145 | 2.84× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.047 | 0.116 | 2.47× | 0.168 | 3.57× | ok |
| Adobe-C++/stepanov_abstraction | 0.044 | 0.096 | 2.18× | 0.119 | 2.70× | ok |
| Adobe-C++/stepanov_vector | 0.074 | 0.157 | 2.12× | 0.254 | 3.43× | ok |
| Bullet | 5.270 | 12.440 | 2.36× | 16.698 | 3.17× | ok |
| CLAMR | 2.502 | 5.726 | 2.29× | 9.216 | 3.68× | ok |
| CoyoteBench/almabench | 0.042 | 0.083 | 1.98× | 0.089 | 2.12× | ok |
| CoyoteBench/fftbench | 0.163 | 0.280 | 1.72× | 0.392 | 2.40× | ok |
| CoyoteBench/huffbench | 0.037 | 0.070 | 1.89× | 0.123 | 3.32× | ok |
| CoyoteBench/lpbench | 0.035 | 0.070 | 2.00× | 0.083 | 2.37× | ok |
| DOE/HACCKernels | 0.128 | 0.262 | 2.05× | 0.368 | 2.88× | ok |
| DOE/HPCCG | 0.754 | 1.623 | 2.15× | 2.280 | 3.02× | ok |
| DOE/PENNANT | 1.725 | 3.428 | 1.99× | 4.447 | 2.58× | ok |
| DOE/miniFE | 0.667 | 1.500 | 2.25× | 2.085 | 3.13× | ok |
| Misc-C++-EH/spirit | 0.408 | 1.188 | 2.91× | 1.600 | 3.92× | ok |
| Misc-C++-Large/ray | 0.116 | 0.311 | 2.68× | 0.327 | 2.82× | ok |
| Misc-C++-Large/sphereflake | 0.104 | 0.220 | 2.12× | 0.366 | 3.52× | ok |
| Misc-C++/bigfib | 0.132 | 0.296 | 2.24× | 0.412 | 3.12× | ok |
| Misc-C++/oopack_v1p8 | 0.039 | 0.086 | 2.21× | 0.110 | 2.82× | ok |
| Misc-C++/stepanov_container | 0.175 | 0.372 | 2.13× | 0.590 | 3.37× | ok |
| Misc-C++/stepanov_v1p2 | 0.035 | 0.074 | 2.11× | 0.098 | 2.80× | ok |
| PAQ8p | 0.054 | 0.149 | 2.76× | 0.152 | 2.81× | ok |
| Prolangs-C++/life | 0.004 | 0.012 | — | 0.024 | — | ok |
| Prolangs-C++/ocean | 0.012 | 0.029 | 2.42× | 0.039 | 3.25× | ok |
| Prolangs-C++/primes | 0.007 | 0.020 | — | 0.028 | — | ok |
| Shootout-C++-EH/except | 0.084 | 0.186 | 2.21× | 0.241 | 2.87× | ok |
| Shootout-C++/ackermann | 0.092 | 0.182 | 1.98× | 0.242 | 2.63× | ok |
| Shootout-C++/ary3 | 0.093 | 0.208 | 2.24× | 0.273 | 2.94× | ok |
| Shootout-C++/fibo | 0.100 | 0.182 | 1.82× | 0.313 | 3.13× | ok |
| Shootout-C++/hash | 0.122 | 0.256 | 2.10× | 0.339 | 2.78× | ok |
| Shootout-C++/hash2 | 0.141 | 0.253 | 1.79× | 0.335 | 2.38× | ok |
| Shootout-C++/heapsort | 0.107 | 0.217 | 2.03× | 0.279 | 2.61× | ok |
| Shootout-C++/lists | 0.090 | 0.221 | 2.46× | 0.257 | 2.86× | ok |
| Shootout-C++/lists1 | 0.102 | 0.224 | 2.20× | 0.274 | 2.69× | ok |
| Shootout-C++/matrix | 0.084 | 0.171 | 2.04× | 0.252 | 3.00× | ok |
| Shootout-C++/methcall | 0.089 | 0.186 | 2.09× | 0.243 | 2.73× | ok |
| Shootout-C++/moments | 0.120 | 0.239 | 1.99× | 0.296 | 2.47× | ok |
| Shootout-C++/random | 0.105 | 0.218 | 2.08× | 0.279 | 2.66× | ok |
| Shootout-C++/sieve | 0.101 | 0.226 | 2.24× | 0.299 | 2.96× | ok |
| SmallPT | 0.035 | 0.073 | 2.09× | 0.090 | 2.57× | ok |
| Stanford/Bubblesort | 0.012 | 0.029 | 2.42× | 0.036 | 3.00× | ok |
| Stanford/FloatMM | 0.012 | 0.029 | 2.42× | 0.037 | 3.08× | ok |
| Stanford/Puzzle | 0.012 | 0.031 | 2.58× | 0.038 | 3.17× | ok |
| Stanford/Treesort | 0.012 | 0.031 | 2.58× | 0.037 | 3.08× | ok |
| bg/binarytrees/2 | 0.091 | 0.185 | 2.03× | 0.245 | 2.69× | ok |
| bg/fannkuchredux/3 | 0.040 | 0.069 | 1.73× | 0.097 | 2.43× | ok |
| bg/fasta/1 | 0.061 | 0.113 | 1.85× | 0.152 | 2.49× | ok |
| bg/fasta/2 | 0.063 | 0.112 | 1.78× | 0.150 | 2.38× | ok |
| bg/fasta/3 | 0.096 | 0.197 | 2.05× | 0.262 | 2.73× | ok |
| bg/fasta/4 | 0.090 | 0.174 | 1.93× | 0.284 | 3.16× | ok |
| bg/fasta/6 | 0.144 | 0.354 | 2.46× | 0.453 | 3.15× | ok |
| bg/mandelbrot/0 | 0.161 | 0.363 | 2.25× | 0.477 | 2.96× | ok |
| bg/mandelbrot/2 | 0.101 | 0.238 | 2.36× | 0.391 | 3.87× | ok |
| bg/mandelbrot/3 | 0.111 | 0.230 | 2.07× | 0.367 | 3.31× | ok |
| bg/mandelbrot/5 | 0.052 | 0.107 | 2.06× | 0.138 | 2.65× | ok |
| bg/mandelbrot/7 | 0.050 | 0.117 | 2.34× | 0.144 | 2.88× | ok |
| bg/mandelbrot/9 | 0.051 | 0.093 | 1.82× | 0.131 | 2.57× | ok |
| bg/nbody/1 | 0.033 | 0.070 | 2.12× | 0.093 | 2.82× | ok |
| bg/nbody/2 | 0.033 | 0.067 | 2.03× | 0.084 | 2.55× | ok |
| bg/nbody/3 | 0.032 | 0.067 | 2.09× | 0.087 | 2.72× | ok |
| bg/nbody/6 | 0.035 | 0.072 | 2.06× | 0.090 | 2.57× | ok |
| bg/pidigits/4 | 0.147 | 0.337 | 2.29× | 0.518 | 3.52× | ok |
| bg/pidigits/5 | 0.092 | 0.214 | 2.33× | 0.267 | 2.90× | ok |
| bg/revcomp/1 | 0.094 | 0.202 | 2.15× | 0.266 | 2.83× | ok |
| bg/revcomp/5 | 0.089 | 0.228 | 2.56× | 0.239 | 2.69× | ok |
| bg/spectralnorm/1 | 0.142 | 0.334 | 2.35× | 0.425 | 2.99× | ok |
| box2d | 1.748 | 3.634 | 2.08× | 5.475 | 3.13× | ok |
| fmt | 0.502 | 1.134 | 2.26× | 1.952 | 3.89× | ok |
| hexxagon | 0.336 | 0.713 | 2.12× | 0.847 | 2.52× | ok |
| lambda | 0.057 | 0.173 | 3.04× | 0.221 | 3.88× | ok |
| minisat | 0.067 | 0.159 | 2.37× | 0.218 | 3.25× | ok |
| nlohmann-json | 0.411 | 0.941 | 2.29× | 1.712 | 4.17× | ok |
| pugixml | 0.279 | 0.574 | 2.06× | 0.799 | 2.86× | ok |
| pugixml-tests | 3.840 | 8.771 | 2.28× | 12.279 | 3.20× | ok |
| rapidjson | 0.124 | 0.270 | 2.18× | 0.346 | 2.79× | ok |
| re2 | 3.631 | 7.947 | 2.19× | 7.117 | 1.96× | ok |
| re2-test-re2 | 5.235 | 11.241 | 2.15× | 16.772 | 3.20× | ok |
| re2-test-search | 5.236 | 10.848 | 2.07× | 16.995 | 3.25× | ok |
| tramp3d-v4 | 0.499 | 2.513 | 5.04× | 1.865 | 3.74× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
