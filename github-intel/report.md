# Public benchmarks: Intel (GitHub)

Measured compiler: [`187a6d5ff`](https://github.com/vishvananda/cppgm/commit/187a6d5ff7e981de3ed79821fc3d38606f5175db) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47459030361) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.34× | 74 | 2.97× | 74 |
| Compile CPU, `-O0` | 3.26× | 75 | 3.19× | 75 |
| Compile CPU, `-O3` | 4.35× | 80 | 3.90× | 80 |
| Compile peak RSS, `-O0` | 1.43× | 81 | 2.17× | 81 |
| Compile peak RSS, `-O3` | 1.70× | 81 | 2.28× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.13× | 81 | 1.08× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.03× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.788 to 1.014; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.065 | 0.255 | 3.92× | 0.215 | 3.31× | ok |
| Adobe-C++/loop_unroll | 0.051 | 0.567 | 11.12× | 0.186 | 3.65× | ok |
| Adobe-C++/simple_types_constant_folding | 0.056 | 0.666 | 11.89× | 0.213 | 3.80× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.048 | 0.479 | 9.98× | 0.230 | 4.79× | ok |
| Adobe-C++/stepanov_abstraction | 0.040 | 0.191 | 4.78× | 0.114 | 2.85× | ok |
| Adobe-C++/stepanov_vector | 0.076 | 0.278 | 3.66× | 0.238 | 3.13× | ok |
| Bullet | 4.448 | 16.268 | 3.66× | 14.717 | 3.31× | ok |
| CLAMR | 2.524 | 8.633 | 3.42× | 7.305 | 2.89× | ok |
| CoyoteBench/almabench | 0.031 | 0.079 | 2.55× | 0.093 | 3.00× | ok |
| CoyoteBench/fftbench | 0.100 | 0.249 | 2.49× | 0.308 | 3.08× | ok |
| CoyoteBench/huffbench | 0.026 | 0.097 | 3.73× | 0.074 | 2.85× | ok |
| CoyoteBench/lpbench | 0.027 | 0.069 | 2.56× | 0.073 | 2.70× | ok |
| DOE/HACCKernels | 0.103 | 0.257 | 2.50× | 0.310 | 3.01× | ok |
| DOE/HPCCG | 0.619 | 1.561 | 2.52× | 2.272 | 3.67× | ok |
| DOE/PENNANT | 1.367 | 4.302 | 3.15× | 4.325 | 3.16× | ok |
| DOE/miniFE | 0.604 | 1.933 | 3.20× | 1.988 | 3.29× | ok |
| Misc-C++-EH/spirit | 0.388 | 2.813 | 7.25× | 1.572 | 4.05× | ok |
| Misc-C++-Large/ray | 0.106 | 0.273 | 2.58× | 0.333 | 3.14× | ok |
| Misc-C++-Large/sphereflake | 0.086 | 0.226 | 2.63× | 0.254 | 2.95× | ok |
| Misc-C++/bigfib | 0.122 | 0.376 | 3.08× | 0.400 | 3.28× | ok |
| Misc-C++/oopack_v1p8 | 0.032 | 0.093 | 2.91× | 0.098 | 3.06× | ok |
| Misc-C++/stepanov_container | 0.159 | 0.566 | 3.56× | 0.534 | 3.36× | ok |
| Misc-C++/stepanov_v1p2 | 0.027 | 0.118 | 4.37× | 0.099 | 3.67× | ok |
| PAQ8p | 0.061 | 0.413 | 6.77× | 0.206 | 3.38× | ok |
| Prolangs-C++/life | 0.004 | 0.032 | — | 0.028 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.060 | 6.00× | 0.042 | 4.20× | ok |
| Prolangs-C++/primes | 0.006 | 0.024 | — | 0.026 | — | ok |
| Shootout-C++-EH/except | 0.073 | 0.167 | 2.29× | 0.244 | 3.34× | ok |
| Shootout-C++/ackermann | 0.064 | 0.157 | 2.45× | 0.198 | 3.09× | ok |
| Shootout-C++/ary3 | 0.086 | 0.208 | 2.42× | 0.277 | 3.22× | ok |
| Shootout-C++/fibo | 0.064 | 0.144 | 2.25× | 0.200 | 3.12× | ok |
| Shootout-C++/hash | 0.094 | 0.310 | 3.30× | 0.283 | 3.01× | ok |
| Shootout-C++/hash2 | 0.094 | 0.308 | 3.28× | 0.287 | 3.05× | ok |
| Shootout-C++/heapsort | 0.093 | 0.178 | 1.91× | 0.245 | 2.63× | ok |
| Shootout-C++/lists | 0.072 | 0.189 | 2.62× | 0.222 | 3.08× | ok |
| Shootout-C++/lists1 | 0.083 | 0.212 | 2.55× | 0.288 | 3.47× | ok |
| Shootout-C++/matrix | 0.069 | 0.174 | 2.52× | 0.204 | 2.96× | ok |
| Shootout-C++/methcall | 0.067 | 0.143 | 2.13× | 0.187 | 2.79× | ok |
| Shootout-C++/moments | 0.087 | 0.231 | 2.66× | 0.251 | 2.89× | ok |
| Shootout-C++/random | 0.077 | 0.165 | 2.14× | 0.228 | 2.96× | ok |
| Shootout-C++/sieve | 0.081 | 0.222 | 2.74× | 0.294 | 3.63× | ok |
| SmallPT | 0.026 | 0.090 | 3.46× | 0.080 | 3.08× | ok |
| Stanford/Bubblesort | 0.008 | 0.026 | — | 0.028 | — | ok |
| Stanford/FloatMM | 0.008 | 0.026 | — | 0.028 | — | ok |
| Stanford/Puzzle | 0.009 | 0.032 | — | 0.032 | — | ok |
| Stanford/Treesort | 0.009 | 0.029 | — | 0.032 | — | ok |
| bg/binarytrees/2 | 0.068 | 0.157 | 2.31× | 0.200 | 2.94× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.072 | 2.25× | 0.091 | 2.84× | ok |
| bg/fasta/1 | 0.053 | 0.127 | 2.40× | 0.137 | 2.58× | ok |
| bg/fasta/2 | 0.048 | 0.118 | 2.46× | 0.134 | 2.79× | ok |
| bg/fasta/3 | 0.079 | 0.202 | 2.56× | 0.215 | 2.72× | ok |
| bg/fasta/4 | 0.071 | 0.147 | 2.07× | 0.174 | 2.45× | ok |
| bg/fasta/6 | 0.124 | 0.430 | 3.47× | 0.404 | 3.26× | ok |
| bg/mandelbrot/0 | 0.138 | 0.413 | 2.99× | 0.429 | 3.11× | ok |
| bg/mandelbrot/2 | 0.087 | 0.205 | 2.36× | 0.261 | 3.00× | ok |
| bg/mandelbrot/3 | 0.087 | 0.201 | 2.31× | 0.292 | 3.36× | ok |
| bg/mandelbrot/5 | 0.040 | 0.117 | 2.92× | 0.119 | 2.97× | ok |
| bg/mandelbrot/7 | 0.050 | 0.115 | 2.30× | 0.128 | 2.56× | ok |
| bg/mandelbrot/9 | 0.040 | 0.112 | 2.80× | 0.131 | 3.27× | ok |
| bg/nbody/1 | 0.028 | 0.101 | 3.61× | 0.083 | 2.96× | ok |
| bg/nbody/2 | 0.025 | 0.064 | 2.56× | 0.076 | 3.04× | ok |
| bg/nbody/3 | 0.025 | 0.060 | 2.40× | 0.072 | 2.88× | ok |
| bg/nbody/6 | 0.028 | 0.101 | 3.61× | 0.092 | 3.29× | ok |
| bg/pidigits/4 | 0.113 | 0.285 | 2.52× | 0.364 | 3.22× | ok |
| bg/pidigits/5 | 0.078 | 0.152 | 1.95× | 0.240 | 3.08× | ok |
| bg/revcomp/1 | 0.084 | 0.216 | 2.57× | 0.239 | 2.85× | ok |
| bg/revcomp/5 | 0.077 | 0.189 | 2.45× | 0.228 | 2.96× | ok |
| bg/spectralnorm/1 | 0.098 | 0.253 | 2.58× | 0.354 | 3.61× | ok |
| box2d | 1.367 | 4.130 | 3.02× | 3.773 | 2.76× | ok |
| fmt | 0.502 | 2.410 | 4.80× | 2.053 | 4.09× | ok |
| hexxagon | 0.241 | 0.646 | 2.68× | 0.832 | 3.45× | ok |
| lambda | 0.050 | 0.292 | 5.84× | 0.225 | 4.50× | ok |
| minisat | 0.058 | 0.292 | 5.03× | 0.204 | 3.52× | ok |
| nlohmann-json | 0.397 | 1.892 | 4.77× | 1.827 | 4.60× | ok |
| pugixml | 0.265 | 1.225 | 4.62× | 1.041 | 3.93× | ok |
| pugixml-tests | 3.126 | 14.795 | 4.73× | 12.517 | 4.00× | ok |
| rapidjson | 0.117 | 0.476 | 4.07× | 0.367 | 3.14× | ok |
| re2 | 2.719 | 10.296 | 3.79× | 6.682 | 2.46× | ok |
| re2-test-re2 | 4.559 | 14.380 | 3.15× | 15.140 | 3.32× | ok |
| re2-test-search | 4.547 | 14.615 | 3.21× | 14.676 | 3.23× | ok |
| tramp3d-v4 | 0.807 | 8.575 | 10.63× | 2.616 | 3.24× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.126 | 0.825 | 6.55× | 0.472 | 3.75× | ok |
| Adobe-C++/loop_unroll | 0.503 | 5.374 | 10.68× | 4.156 | 8.26× | ok |
| Adobe-C++/simple_types_constant_folding | 0.258 | 2.855 | 11.07× | 2.242 | 8.69× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.206 | 2.231 | 10.83× | 1.802 | 8.75× | ok |
| Adobe-C++/stepanov_abstraction | 0.093 | 0.972 | 10.45× | 0.444 | 4.77× | ok |
| Adobe-C++/stepanov_vector | 0.129 | 1.452 | 11.26× | 0.653 | 5.06× | ok |
| Bullet | 6.164 | 36.030 | 5.85× | 28.454 | 4.62× | ok |
| CLAMR | 4.211 | 23.010 | 5.46× | 17.507 | 4.16× | ok |
| CoyoteBench/almabench | 0.032 | 0.172 | 5.37× | 0.117 | 3.66× | ok |
| CoyoteBench/fftbench | 0.120 | 0.421 | 3.51× | 0.420 | 3.50× | ok |
| CoyoteBench/huffbench | 0.036 | 0.200 | 5.56× | 0.132 | 3.67× | ok |
| CoyoteBench/lpbench | 0.034 | 0.171 | 5.03× | 0.179 | 5.26× | ok |
| DOE/HACCKernels | 0.115 | 0.359 | 3.12× | 0.442 | 3.84× | ok |
| DOE/HPCCG | 0.673 | 2.252 | 3.35× | 2.650 | 3.94× | ok |
| DOE/PENNANT | 1.702 | 6.643 | 3.90× | 5.490 | 3.23× | ok |
| DOE/miniFE | 0.840 | 4.100 | 4.88× | 3.593 | 4.28× | ok |
| Misc-C++-EH/spirit | 0.617 | 3.269 | 5.30× | 3.514 | 5.70× | ok |
| Misc-C++-Large/ray | 0.117 | 0.485 | 4.15× | 0.398 | 3.40× | ok |
| Misc-C++-Large/sphereflake | 0.104 | 0.722 | 6.94× | 0.384 | 3.69× | ok |
| Misc-C++/bigfib | 0.148 | 0.558 | 3.77× | 0.535 | 3.61× | ok |
| Misc-C++/oopack_v1p8 | 0.040 | 0.184 | 4.60× | 0.167 | 4.17× | ok |
| Misc-C++/stepanov_container | 0.221 | 0.913 | 4.13× | 0.792 | 3.58× | ok |
| Misc-C++/stepanov_v1p2 | 0.042 | 0.226 | 5.38× | 0.174 | 4.14× | ok |
| PAQ8p | 0.305 | 3.549 | 11.64× | 1.530 | 5.02× | ok |
| Prolangs-C++/life | 0.010 | 0.104 | 10.40× | 0.067 | 6.70× | ok |
| Prolangs-C++/ocean | 0.020 | 0.197 | 9.85× | 0.109 | 5.45× | ok |
| Prolangs-C++/primes | 0.008 | 0.037 | — | 0.036 | — | ok |
| Shootout-C++-EH/except | 0.081 | 0.192 | 2.37× | 0.261 | 3.22× | ok |
| Shootout-C++/ackermann | 0.068 | 0.191 | 2.81× | 0.207 | 3.04× | ok |
| Shootout-C++/ary3 | 0.089 | 0.246 | 2.76× | 0.310 | 3.48× | ok |
| Shootout-C++/fibo | 0.067 | 0.185 | 2.76× | 0.195 | 2.91× | ok |
| Shootout-C++/hash | 0.108 | 0.349 | 3.23× | 0.375 | 3.47× | ok |
| Shootout-C++/hash2 | 0.119 | 0.448 | 3.76× | 0.412 | 3.46× | ok |
| Shootout-C++/heapsort | 0.086 | 0.230 | 2.67× | 0.297 | 3.45× | ok |
| Shootout-C++/lists | 0.078 | 0.217 | 2.78× | 0.248 | 3.18× | ok |
| Shootout-C++/lists1 | 0.093 | 0.253 | 2.72× | 0.338 | 3.63× | ok |
| Shootout-C++/matrix | 0.070 | 0.199 | 2.84× | 0.282 | 4.03× | ok |
| Shootout-C++/methcall | 0.079 | 0.191 | 2.42× | 0.211 | 2.67× | ok |
| Shootout-C++/moments | 0.098 | 0.300 | 3.06× | 0.306 | 3.12× | ok |
| Shootout-C++/random | 0.081 | 0.188 | 2.32× | 0.240 | 2.96× | ok |
| Shootout-C++/sieve | 0.089 | 0.240 | 2.70× | 0.306 | 3.44× | ok |
| SmallPT | 0.038 | 0.292 | 7.68× | 0.154 | 4.05× | ok |
| Stanford/Bubblesort | 0.011 | 0.051 | 4.64× | 0.045 | 4.09× | ok |
| Stanford/FloatMM | 0.012 | 0.058 | 4.83× | 0.063 | 5.25× | ok |
| Stanford/Puzzle | 0.021 | 0.116 | 5.52× | 0.110 | 5.24× | ok |
| Stanford/Treesort | 0.015 | 0.083 | 5.53× | 0.054 | 3.60× | ok |
| bg/binarytrees/2 | 0.081 | 0.411 | 5.07× | 0.273 | 3.37× | ok |
| bg/fannkuchredux/3 | 0.038 | 0.121 | 3.18× | 0.120 | 3.16× | ok |
| bg/fasta/1 | 0.059 | 0.167 | 2.83× | 0.168 | 2.85× | ok |
| bg/fasta/2 | 0.054 | 0.155 | 2.87× | 0.202 | 3.74× | ok |
| bg/fasta/3 | 0.086 | 0.219 | 2.55× | 0.265 | 3.08× | ok |
| bg/fasta/4 | 0.075 | 0.186 | 2.48× | 0.210 | 2.80× | ok |
| bg/fasta/6 | 0.145 | 0.452 | 3.12× | 0.447 | 3.08× | ok |
| bg/mandelbrot/0 | 0.179 | 0.603 | 3.37× | 0.663 | 3.70× | ok |
| bg/mandelbrot/2 | 0.104 | 0.270 | 2.60× | 0.283 | 2.72× | ok |
| bg/mandelbrot/3 | 0.093 | 0.231 | 2.48× | 0.273 | 2.94× | ok |
| bg/mandelbrot/5 | 0.048 | 0.135 | 2.81× | 0.169 | 3.52× | ok |
| bg/mandelbrot/7 | 0.050 | 0.210 | 4.20× | 0.167 | 3.34× | ok |
| bg/mandelbrot/9 | 0.046 | 0.173 | 3.76× | 0.150 | 3.26× | ok |
| bg/nbody/1 | 0.042 | 0.159 | 3.79× | 0.174 | 4.14× | ok |
| bg/nbody/2 | 0.033 | 0.130 | 3.94× | 0.121 | 3.67× | ok |
| bg/nbody/3 | 0.031 | 0.108 | 3.48× | 0.114 | 3.68× | ok |
| bg/nbody/6 | 0.040 | 0.160 | 4.00× | 0.168 | 4.20× | ok |
| bg/pidigits/4 | 0.119 | 0.336 | 2.82× | 0.413 | 3.47× | ok |
| bg/pidigits/5 | 0.082 | 0.199 | 2.43× | 0.270 | 3.29× | ok |
| bg/revcomp/1 | 0.081 | 0.233 | 2.88× | 0.274 | 3.38× | ok |
| bg/revcomp/5 | 0.084 | 0.227 | 2.70× | 0.310 | 3.69× | ok |
| bg/spectralnorm/1 | 0.107 | 0.334 | 3.12× | 0.404 | 3.78× | ok |
| box2d | 1.676 | 7.387 | 4.41× | 6.630 | 3.96× | ok |
| fmt | 0.938 | 5.101 | 5.44× | 3.666 | 3.91× | ok |
| hexxagon | 0.292 | 1.050 | 3.60× | 1.085 | 3.72× | ok |
| lambda | 0.122 | 1.126 | 9.23× | 0.564 | 4.62× | ok |
| minisat | 0.141 | 0.997 | 7.07× | 0.646 | 4.58× | ok |
| nlohmann-json | 0.801 | 3.462 | 4.32× | 3.043 | 3.80× | ok |
| pugixml | 0.683 | 5.511 | 8.07× | 4.012 | 5.87× | ok |
| pugixml-tests | 4.886 | 33.842 | 6.93× | 24.842 | 5.08× | ok |
| rapidjson | 0.232 | 1.219 | 5.25× | 0.730 | 3.15× | ok |
| re2 | 2.908 | 18.254 | 6.28× | 9.962 | 3.43× | ok |
| re2-test-re2 | 5.830 | 26.917 | 4.62× | 21.904 | 3.76× | ok |
| re2-test-search | 5.670 | 23.949 | 4.22× | 20.361 | 3.59× | ok |
| tramp3d-v4 | 2.583 | 21.042 | 8.15× | 14.074 | 5.45× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.060 | 0.138 | 2.30× | 0.184 | 3.07× | ok |
| Adobe-C++/loop_unroll | 0.034 | 0.103 | 3.03× | 0.111 | 3.26× | ok |
| Adobe-C++/simple_types_constant_folding | 0.038 | 0.102 | 2.68× | 0.109 | 2.87× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.035 | 0.093 | 2.66× | 0.118 | 3.37× | ok |
| Adobe-C++/stepanov_abstraction | 0.033 | 0.075 | 2.27× | 0.088 | 2.67× | ok |
| Adobe-C++/stepanov_vector | 0.059 | 0.123 | 2.08× | 0.192 | 3.25× | ok |
| Bullet | 4.054 | 10.103 | 2.49× | 12.250 | 3.02× | ok |
| CLAMR | 2.172 | 4.507 | 2.08× | 5.867 | 2.70× | ok |
| CoyoteBench/almabench | 0.029 | 0.065 | 2.24× | 0.082 | 2.83× | ok |
| CoyoteBench/fftbench | 0.097 | 0.221 | 2.28× | 0.284 | 2.93× | ok |
| CoyoteBench/huffbench | 0.027 | 0.076 | 2.81× | 0.072 | 2.67× | ok |
| CoyoteBench/lpbench | 0.027 | 0.056 | 2.07× | 0.071 | 2.63× | ok |
| DOE/HACCKernels | 0.101 | 0.223 | 2.21× | 0.293 | 2.90× | ok |
| DOE/HPCCG | 0.594 | 1.348 | 2.27× | 2.091 | 3.52× | ok |
| DOE/PENNANT | 1.324 | 3.215 | 2.43× | 3.493 | 2.64× | ok |
| DOE/miniFE | 0.546 | 1.238 | 2.27× | 1.692 | 3.10× | ok |
| Misc-C++-EH/spirit | 0.278 | 0.984 | 3.54× | 1.026 | 3.69× | ok |
| Misc-C++-Large/ray | 0.103 | 0.225 | 2.18× | 0.296 | 2.87× | ok |
| Misc-C++-Large/sphereflake | 0.083 | 0.199 | 2.40× | 0.240 | 2.89× | ok |
| Misc-C++/bigfib | 0.110 | 0.244 | 2.22× | 0.352 | 3.20× | ok |
| Misc-C++/oopack_v1p8 | 0.030 | 0.063 | 2.10× | 0.087 | 2.90× | ok |
| Misc-C++/stepanov_container | 0.142 | 0.329 | 2.32× | 0.465 | 3.27× | ok |
| Misc-C++/stepanov_v1p2 | 0.025 | 0.061 | 2.44× | 0.086 | 3.44× | ok |
| PAQ8p | 0.040 | 0.107 | 2.67× | 0.117 | 2.92× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.022 | — | ok |
| Prolangs-C++/ocean | 0.008 | 0.020 | — | 0.030 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.016 | — | 0.024 | — | ok |
| Shootout-C++-EH/except | 0.072 | 0.157 | 2.18× | 0.232 | 3.22× | ok |
| Shootout-C++/ackermann | 0.064 | 0.161 | 2.52× | 0.188 | 2.94× | ok |
| Shootout-C++/ary3 | 0.081 | 0.188 | 2.32× | 0.265 | 3.27× | ok |
| Shootout-C++/fibo | 0.064 | 0.147 | 2.30× | 0.227 | 3.55× | ok |
| Shootout-C++/hash | 0.089 | 0.236 | 2.65× | 0.251 | 2.82× | ok |
| Shootout-C++/hash2 | 0.088 | 0.226 | 2.57× | 0.256 | 2.91× | ok |
| Shootout-C++/heapsort | 0.094 | 0.170 | 1.81× | 0.234 | 2.49× | ok |
| Shootout-C++/lists | 0.069 | 0.158 | 2.29× | 0.201 | 2.91× | ok |
| Shootout-C++/lists1 | 0.080 | 0.173 | 2.16× | 0.259 | 3.24× | ok |
| Shootout-C++/matrix | 0.062 | 0.162 | 2.61× | 0.193 | 3.11× | ok |
| Shootout-C++/methcall | 0.066 | 0.140 | 2.12× | 0.180 | 2.73× | ok |
| Shootout-C++/moments | 0.084 | 0.182 | 2.17× | 0.227 | 2.70× | ok |
| Shootout-C++/random | 0.078 | 0.165 | 2.12× | 0.218 | 2.79× | ok |
| Shootout-C++/sieve | 0.079 | 0.181 | 2.29× | 0.268 | 3.39× | ok |
| SmallPT | 0.025 | 0.057 | 2.28× | 0.071 | 2.84× | ok |
| Stanford/Bubblesort | 0.009 | 0.021 | — | 0.028 | — | ok |
| Stanford/FloatMM | 0.009 | 0.021 | — | 0.027 | — | ok |
| Stanford/Puzzle | 0.009 | 0.023 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.030 | — | ok |
| bg/binarytrees/2 | 0.067 | 0.153 | 2.28× | 0.190 | 2.84× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.062 | 1.94× | 0.088 | 2.75× | ok |
| bg/fasta/1 | 0.050 | 0.100 | 2.00× | 0.126 | 2.52× | ok |
| bg/fasta/2 | 0.047 | 0.093 | 1.98× | 0.123 | 2.62× | ok |
| bg/fasta/3 | 0.077 | 0.187 | 2.43× | 0.203 | 2.64× | ok |
| bg/fasta/4 | 0.070 | 0.141 | 2.01× | 0.169 | 2.41× | ok |
| bg/fasta/6 | 0.112 | 0.296 | 2.64× | 0.352 | 3.14× | ok |
| bg/mandelbrot/0 | 0.124 | 0.336 | 2.71× | 0.376 | 3.03× | ok |
| bg/mandelbrot/2 | 0.083 | 0.192 | 2.31× | 0.237 | 2.86× | ok |
| bg/mandelbrot/3 | 0.090 | 0.195 | 2.17× | 0.249 | 2.77× | ok |
| bg/mandelbrot/5 | 0.039 | 0.090 | 2.31× | 0.108 | 2.77× | ok |
| bg/mandelbrot/7 | 0.047 | 0.085 | 1.81× | 0.113 | 2.40× | ok |
| bg/mandelbrot/9 | 0.038 | 0.077 | 2.03× | 0.124 | 3.26× | ok |
| bg/nbody/1 | 0.027 | 0.058 | 2.15× | 0.071 | 2.63× | ok |
| bg/nbody/2 | 0.026 | 0.053 | 2.04× | 0.072 | 2.77× | ok |
| bg/nbody/3 | 0.025 | 0.049 | 1.96× | 0.068 | 2.72× | ok |
| bg/nbody/6 | 0.026 | 0.059 | 2.27× | 0.083 | 3.19× | ok |
| bg/pidigits/4 | 0.110 | 0.256 | 2.33× | 0.338 | 3.07× | ok |
| bg/pidigits/5 | 0.073 | 0.147 | 2.01× | 0.214 | 2.93× | ok |
| bg/revcomp/1 | 0.071 | 0.168 | 2.37× | 0.215 | 3.03× | ok |
| bg/revcomp/5 | 0.074 | 0.151 | 2.04× | 0.206 | 2.78× | ok |
| bg/spectralnorm/1 | 0.103 | 0.235 | 2.28× | 0.339 | 3.29× | ok |
| box2d | 1.322 | 2.726 | 2.06× | 2.788 | 2.11× | ok |
| fmt | 0.377 | 1.063 | 2.82× | 1.561 | 4.14× | ok |
| hexxagon | 0.239 | 0.590 | 2.47× | 0.780 | 3.26× | ok |
| lambda | 0.040 | 0.117 | 2.92× | 0.162 | 4.05× | ok |
| minisat | 0.049 | 0.127 | 2.59× | 0.150 | 3.06× | ok |
| nlohmann-json | 0.322 | 0.839 | 2.61× | 1.344 | 4.17× | ok |
| pugixml | 0.204 | 0.477 | 2.34× | 0.746 | 3.66× | ok |
| pugixml-tests | 2.762 | 7.417 | 2.69× | 9.071 | 3.28× | ok |
| rapidjson | 0.097 | 0.240 | 2.47× | 0.291 | 3.00× | ok |
| re2 | 2.716 | 6.966 | 2.56× | 5.681 | 2.09× | ok |
| re2-test-re2 | 4.139 | 9.820 | 2.37× | 12.964 | 3.13× | ok |
| re2-test-search | 4.096 | 8.828 | 2.16× | 12.460 | 3.04× | ok |
| tramp3d-v4 | 0.604 | 2.340 | 3.87× | 1.536 | 2.54× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
