# Public benchmarks: Intel (GitHub)

Measured compiler: [`ef7af0a28`](https://github.com/vishvananda/cppgm/commit/ef7af0a28bbd6cef84abb11fccc9a3394e012c9a) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47722202433) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.29× | 74 | 2.96× | 74 |
| Compile CPU, `-O0` | 3.23× | 75 | 3.18× | 75 |
| Compile CPU, `-O3` | 4.34× | 80 | 3.85× | 80 |
| Compile peak RSS, `-O0` | 1.43× | 81 | 2.18× | 81 |
| Compile peak RSS, `-O3` | 1.70× | 81 | 2.29× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.11× | 81 | 1.09× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.03× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.938 to 1.009; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.063 | 0.247 | 3.92× | 0.193 | 3.06× | ok |
| Adobe-C++/loop_unroll | 0.054 | 0.553 | 10.24× | 0.170 | 3.15× | ok |
| Adobe-C++/simple_types_constant_folding | 0.057 | 0.639 | 11.21× | 0.208 | 3.65× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.044 | 0.466 | 10.59× | 0.223 | 5.07× | ok |
| Adobe-C++/stepanov_abstraction | 0.041 | 0.171 | 4.17× | 0.110 | 2.68× | ok |
| Adobe-C++/stepanov_vector | 0.061 | 0.268 | 4.39× | 0.229 | 3.75× | ok |
| Bullet | 4.878 | 18.082 | 3.71× | 14.821 | 3.04× | ok |
| CLAMR | 2.340 | 9.610 | 4.11× | 7.217 | 3.08× | ok |
| CoyoteBench/almabench | 0.026 | 0.067 | 2.58× | 0.075 | 2.88× | ok |
| CoyoteBench/fftbench | 0.099 | 0.248 | 2.51× | 0.289 | 2.92× | ok |
| CoyoteBench/huffbench | 0.026 | 0.066 | 2.54× | 0.085 | 3.27× | ok |
| CoyoteBench/lpbench | 0.027 | 0.063 | 2.33× | 0.077 | 2.85× | ok |
| DOE/HACCKernels | 0.097 | 0.259 | 2.67× | 0.299 | 3.08× | ok |
| DOE/HPCCG | 0.683 | 1.545 | 2.26× | 2.162 | 3.17× | ok |
| DOE/PENNANT | 1.298 | 4.289 | 3.30× | 3.735 | 2.88× | ok |
| DOE/miniFE | 0.592 | 2.206 | 3.73× | 1.974 | 3.33× | ok |
| Misc-C++-EH/spirit | 0.380 | 2.371 | 6.24× | 1.864 | 4.91× | ok |
| Misc-C++-Large/ray | 0.105 | 0.274 | 2.61× | 0.337 | 3.21× | ok |
| Misc-C++-Large/sphereflake | 0.082 | 0.227 | 2.77× | 0.256 | 3.12× | ok |
| Misc-C++/bigfib | 0.119 | 0.389 | 3.27× | 0.394 | 3.31× | ok |
| Misc-C++/oopack_v1p8 | 0.030 | 0.092 | 3.07× | 0.092 | 3.07× | ok |
| Misc-C++/stepanov_container | 0.134 | 0.578 | 4.31× | 0.430 | 3.21× | ok |
| Misc-C++/stepanov_v1p2 | 0.029 | 0.118 | 4.07× | 0.085 | 2.93× | ok |
| PAQ8p | 0.060 | 0.410 | 6.83× | 0.206 | 3.43× | ok |
| Prolangs-C++/life | 0.004 | 0.031 | — | 0.026 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.058 | 5.80× | 0.039 | 3.90× | ok |
| Prolangs-C++/primes | 0.005 | 0.020 | — | 0.023 | — | ok |
| Shootout-C++-EH/except | 0.070 | 0.163 | 2.33× | 0.230 | 3.29× | ok |
| Shootout-C++/ackermann | 0.063 | 0.141 | 2.24× | 0.194 | 3.08× | ok |
| Shootout-C++/ary3 | 0.082 | 0.196 | 2.39× | 0.276 | 3.37× | ok |
| Shootout-C++/fibo | 0.070 | 0.160 | 2.29× | 0.229 | 3.27× | ok |
| Shootout-C++/hash | 0.096 | 0.271 | 2.82× | 0.314 | 3.27× | ok |
| Shootout-C++/hash2 | 0.113 | 0.325 | 2.88× | 0.283 | 2.50× | ok |
| Shootout-C++/heapsort | 0.078 | 0.169 | 2.17× | 0.230 | 2.95× | ok |
| Shootout-C++/lists | 0.071 | 0.191 | 2.69× | 0.219 | 3.08× | ok |
| Shootout-C++/lists1 | 0.078 | 0.207 | 2.65× | 0.233 | 2.99× | ok |
| Shootout-C++/matrix | 0.062 | 0.140 | 2.26× | 0.190 | 3.06× | ok |
| Shootout-C++/methcall | 0.063 | 0.143 | 2.27× | 0.215 | 3.41× | ok |
| Shootout-C++/moments | 0.090 | 0.280 | 3.11× | 0.252 | 2.80× | ok |
| Shootout-C++/random | 0.090 | 0.171 | 1.90× | 0.230 | 2.56× | ok |
| Shootout-C++/sieve | 0.081 | 0.221 | 2.73× | 0.251 | 3.10× | ok |
| SmallPT | 0.027 | 0.089 | 3.30× | 0.087 | 3.22× | ok |
| Stanford/Bubblesort | 0.008 | 0.025 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.008 | 0.025 | — | 0.031 | — | ok |
| Stanford/Puzzle | 0.009 | 0.033 | — | 0.033 | — | ok |
| Stanford/Treesort | 0.009 | 0.028 | — | 0.031 | — | ok |
| bg/binarytrees/2 | 0.063 | 0.151 | 2.40× | 0.203 | 3.22× | ok |
| bg/fannkuchredux/3 | 0.030 | 0.068 | 2.27× | 0.078 | 2.60× | ok |
| bg/fasta/1 | 0.048 | 0.116 | 2.42× | 0.126 | 2.62× | ok |
| bg/fasta/2 | 0.052 | 0.127 | 2.44× | 0.126 | 2.42× | ok |
| bg/fasta/3 | 0.074 | 0.170 | 2.30× | 0.215 | 2.91× | ok |
| bg/fasta/4 | 0.084 | 0.142 | 1.69× | 0.187 | 2.23× | ok |
| bg/fasta/6 | 0.123 | 0.379 | 3.08× | 0.365 | 2.97× | ok |
| bg/mandelbrot/0 | 0.138 | 0.421 | 3.05× | 0.444 | 3.22× | ok |
| bg/mandelbrot/2 | 0.088 | 0.231 | 2.62× | 0.253 | 2.88× | ok |
| bg/mandelbrot/3 | 0.090 | 0.196 | 2.18× | 0.262 | 2.91× | ok |
| bg/mandelbrot/5 | 0.042 | 0.104 | 2.48× | 0.113 | 2.69× | ok |
| bg/mandelbrot/7 | 0.044 | 0.118 | 2.68× | 0.155 | 3.52× | ok |
| bg/mandelbrot/9 | 0.041 | 0.112 | 2.73× | 0.140 | 3.41× | ok |
| bg/nbody/1 | 0.028 | 0.100 | 3.57× | 0.087 | 3.11× | ok |
| bg/nbody/2 | 0.025 | 0.069 | 2.76× | 0.076 | 3.04× | ok |
| bg/nbody/3 | 0.026 | 0.064 | 2.46× | 0.075 | 2.88× | ok |
| bg/nbody/6 | 0.028 | 0.098 | 3.50× | 0.088 | 3.14× | ok |
| bg/pidigits/4 | 0.108 | 0.298 | 2.76× | 0.417 | 3.86× | ok |
| bg/pidigits/5 | 0.084 | 0.162 | 1.93× | 0.252 | 3.00× | ok |
| bg/revcomp/1 | 0.079 | 0.229 | 2.90× | 0.247 | 3.13× | ok |
| bg/revcomp/5 | 0.079 | 0.204 | 2.58× | 0.213 | 2.70× | ok |
| bg/spectralnorm/1 | 0.109 | 0.249 | 2.28× | 0.363 | 3.33× | ok |
| box2d | 1.331 | 4.087 | 3.07× | 4.297 | 3.23× | ok |
| fmt | 0.513 | 2.459 | 4.79× | 1.781 | 3.47× | ok |
| hexxagon | 0.256 | 0.559 | 2.18× | 0.837 | 3.27× | ok |
| lambda | 0.054 | 0.307 | 5.69× | 0.237 | 4.39× | ok |
| minisat | 0.061 | 0.296 | 4.85× | 0.231 | 3.79× | ok |
| nlohmann-json | 0.403 | 1.926 | 4.78× | 1.802 | 4.47× | ok |
| pugixml | 0.262 | 1.231 | 4.70× | 1.047 | 4.00× | ok |
| pugixml-tests | 3.076 | 14.759 | 4.80× | 12.864 | 4.18× | ok |
| rapidjson | 0.117 | 0.444 | 3.79× | 0.362 | 3.09× | ok |
| re2 | 2.871 | 10.761 | 3.75× | 6.521 | 2.27× | ok |
| re2-test-re2 | 4.439 | 14.387 | 3.24× | 15.669 | 3.53× | ok |
| re2-test-search | 4.593 | 13.598 | 2.96× | 14.239 | 3.10× | ok |
| tramp3d-v4 | 0.722 | 8.011 | 11.10× | 2.592 | 3.59× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.108 | 0.798 | 7.39× | 0.448 | 4.15× | ok |
| Adobe-C++/loop_unroll | 0.453 | 5.249 | 11.59× | 4.025 | 8.89× | ok |
| Adobe-C++/simple_types_constant_folding | 0.252 | 2.878 | 11.42× | 2.237 | 8.88× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.249 | 2.140 | 8.59× | 1.777 | 7.14× | ok |
| Adobe-C++/stepanov_abstraction | 0.092 | 1.084 | 11.78× | 0.436 | 4.74× | ok |
| Adobe-C++/stepanov_vector | 0.114 | 1.185 | 10.39× | 0.627 | 5.50× | ok |
| Bullet | 6.229 | 35.277 | 5.66× | 27.186 | 4.36× | ok |
| CLAMR | 4.075 | 23.656 | 5.81× | 18.421 | 4.52× | ok |
| CoyoteBench/almabench | 0.031 | 0.146 | 4.71× | 0.112 | 3.61× | ok |
| CoyoteBench/fftbench | 0.111 | 0.404 | 3.64× | 0.391 | 3.52× | ok |
| CoyoteBench/huffbench | 0.037 | 0.200 | 5.41× | 0.136 | 3.68× | ok |
| CoyoteBench/lpbench | 0.035 | 0.159 | 4.54× | 0.180 | 5.14× | ok |
| DOE/HACCKernels | 0.111 | 0.345 | 3.11× | 0.343 | 3.09× | ok |
| DOE/HPCCG | 0.751 | 2.228 | 2.97× | 2.179 | 2.90× | ok |
| DOE/PENNANT | 1.714 | 5.743 | 3.35× | 5.269 | 3.07× | ok |
| DOE/miniFE | 0.833 | 4.079 | 4.90× | 3.555 | 4.27× | ok |
| Misc-C++-EH/spirit | 0.609 | 3.284 | 5.39× | 3.492 | 5.73× | ok |
| Misc-C++-Large/ray | 0.113 | 0.477 | 4.22× | 0.347 | 3.07× | ok |
| Misc-C++-Large/sphereflake | 0.103 | 0.715 | 6.94× | 0.369 | 3.58× | ok |
| Misc-C++/bigfib | 0.149 | 0.569 | 3.82× | 0.530 | 3.56× | ok |
| Misc-C++/oopack_v1p8 | 0.035 | 0.181 | 5.17× | 0.168 | 4.80× | ok |
| Misc-C++/stepanov_container | 0.192 | 0.892 | 4.65× | 0.784 | 4.08× | ok |
| Misc-C++/stepanov_v1p2 | 0.040 | 0.210 | 5.25× | 0.194 | 4.85× | ok |
| PAQ8p | 0.298 | 3.504 | 11.76× | 1.510 | 5.07× | ok |
| Prolangs-C++/life | 0.011 | 0.103 | 9.36× | 0.069 | 6.27× | ok |
| Prolangs-C++/ocean | 0.020 | 0.186 | 9.30× | 0.104 | 5.20× | ok |
| Prolangs-C++/primes | 0.007 | 0.033 | — | 0.031 | — | ok |
| Shootout-C++-EH/except | 0.073 | 0.193 | 2.64× | 0.242 | 3.32× | ok |
| Shootout-C++/ackermann | 0.067 | 0.179 | 2.67× | 0.201 | 3.00× | ok |
| Shootout-C++/ary3 | 0.081 | 0.241 | 2.98× | 0.272 | 3.36× | ok |
| Shootout-C++/fibo | 0.076 | 0.202 | 2.66× | 0.250 | 3.29× | ok |
| Shootout-C++/hash | 0.112 | 0.366 | 3.27× | 0.382 | 3.41× | ok |
| Shootout-C++/hash2 | 0.116 | 0.450 | 3.88× | 0.415 | 3.58× | ok |
| Shootout-C++/heapsort | 0.082 | 0.217 | 2.65× | 0.245 | 2.99× | ok |
| Shootout-C++/lists | 0.078 | 0.218 | 2.79× | 0.248 | 3.18× | ok |
| Shootout-C++/lists1 | 0.087 | 0.245 | 2.82× | 0.273 | 3.14× | ok |
| Shootout-C++/matrix | 0.072 | 0.191 | 2.65× | 0.279 | 3.88× | ok |
| Shootout-C++/methcall | 0.069 | 0.182 | 2.64× | 0.203 | 2.94× | ok |
| Shootout-C++/moments | 0.102 | 0.303 | 2.97× | 0.314 | 3.08× | ok |
| Shootout-C++/random | 0.081 | 0.191 | 2.36× | 0.241 | 2.98× | ok |
| Shootout-C++/sieve | 0.089 | 0.240 | 2.70× | 0.276 | 3.10× | ok |
| SmallPT | 0.043 | 0.279 | 6.49× | 0.155 | 3.60× | ok |
| Stanford/Bubblesort | 0.011 | 0.050 | 4.55× | 0.047 | 4.27× | ok |
| Stanford/FloatMM | 0.012 | 0.064 | 5.33× | 0.067 | 5.58× | ok |
| Stanford/Puzzle | 0.021 | 0.118 | 5.62× | 0.112 | 5.33× | ok |
| Stanford/Treesort | 0.014 | 0.081 | 5.79× | 0.052 | 3.71× | ok |
| bg/binarytrees/2 | 0.070 | 0.410 | 5.86× | 0.237 | 3.39× | ok |
| bg/fannkuchredux/3 | 0.035 | 0.113 | 3.23× | 0.107 | 3.06× | ok |
| bg/fasta/1 | 0.054 | 0.152 | 2.81× | 0.162 | 3.00× | ok |
| bg/fasta/2 | 0.059 | 0.166 | 2.81× | 0.182 | 3.08× | ok |
| bg/fasta/3 | 0.079 | 0.214 | 2.71× | 0.262 | 3.32× | ok |
| bg/fasta/4 | 0.073 | 0.174 | 2.38× | 0.212 | 2.90× | ok |
| bg/fasta/6 | 0.141 | 0.473 | 3.35× | 0.443 | 3.14× | ok |
| bg/mandelbrot/0 | 0.172 | 0.678 | 3.94× | 0.613 | 3.56× | ok |
| bg/mandelbrot/2 | 0.092 | 0.264 | 2.87× | 0.292 | 3.17× | ok |
| bg/mandelbrot/3 | 0.104 | 0.231 | 2.22× | 0.279 | 2.68× | ok |
| bg/mandelbrot/5 | 0.049 | 0.142 | 2.90× | 0.168 | 3.43× | ok |
| bg/mandelbrot/7 | 0.054 | 0.192 | 3.56× | 0.200 | 3.70× | ok |
| bg/mandelbrot/9 | 0.053 | 0.173 | 3.26× | 0.186 | 3.51× | ok |
| bg/nbody/1 | 0.041 | 0.157 | 3.83× | 0.167 | 4.07× | ok |
| bg/nbody/2 | 0.035 | 0.117 | 3.34× | 0.120 | 3.43× | ok |
| bg/nbody/3 | 0.030 | 0.111 | 3.70× | 0.104 | 3.47× | ok |
| bg/nbody/6 | 0.040 | 0.158 | 3.95× | 0.187 | 4.67× | ok |
| bg/pidigits/4 | 0.123 | 0.340 | 2.76× | 0.437 | 3.55× | ok |
| bg/pidigits/5 | 0.086 | 0.198 | 2.30× | 0.255 | 2.97× | ok |
| bg/revcomp/1 | 0.090 | 0.270 | 3.00× | 0.286 | 3.18× | ok |
| bg/revcomp/5 | 0.086 | 0.232 | 2.70× | 0.243 | 2.83× | ok |
| bg/spectralnorm/1 | 0.117 | 0.348 | 2.97× | 0.405 | 3.46× | ok |
| box2d | 1.624 | 6.910 | 4.25× | 6.171 | 3.80× | ok |
| fmt | 0.929 | 5.527 | 5.95× | 3.692 | 3.97× | ok |
| hexxagon | 0.295 | 1.071 | 3.63× | 1.103 | 3.74× | ok |
| lambda | 0.125 | 1.140 | 9.12× | 0.581 | 4.65× | ok |
| minisat | 0.146 | 1.014 | 6.95× | 0.660 | 4.52× | ok |
| nlohmann-json | 0.789 | 3.554 | 4.50× | 2.961 | 3.75× | ok |
| pugixml | 0.666 | 5.555 | 8.34× | 3.984 | 5.98× | ok |
| pugixml-tests | 4.765 | 33.846 | 7.10× | 24.958 | 5.24× | ok |
| rapidjson | 0.234 | 1.199 | 5.12× | 0.674 | 2.88× | ok |
| re2 | 2.892 | 18.396 | 6.36× | 9.723 | 3.36× | ok |
| re2-test-re2 | 5.778 | 25.701 | 4.45× | 21.116 | 3.65× | ok |
| re2-test-search | 5.864 | 22.855 | 3.90× | 20.494 | 3.49× | ok |
| tramp3d-v4 | 2.557 | 22.807 | 8.92× | 13.714 | 5.36× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.058 | 0.135 | 2.33× | 0.184 | 3.17× | ok |
| Adobe-C++/loop_unroll | 0.037 | 0.095 | 2.57× | 0.099 | 2.68× | ok |
| Adobe-C++/simple_types_constant_folding | 0.039 | 0.100 | 2.56× | 0.106 | 2.72× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.033 | 0.091 | 2.76× | 0.116 | 3.52× | ok |
| Adobe-C++/stepanov_abstraction | 0.033 | 0.066 | 2.00× | 0.085 | 2.58× | ok |
| Adobe-C++/stepanov_vector | 0.054 | 0.119 | 2.20× | 0.185 | 3.43× | ok |
| Bullet | 4.409 | 10.192 | 2.31× | 12.743 | 2.89× | ok |
| CLAMR | 1.892 | 4.602 | 2.43× | 5.840 | 3.09× | ok |
| CoyoteBench/almabench | 0.026 | 0.053 | 2.04× | 0.070 | 2.69× | ok |
| CoyoteBench/fftbench | 0.095 | 0.218 | 2.29× | 0.269 | 2.83× | ok |
| CoyoteBench/huffbench | 0.027 | 0.055 | 2.04× | 0.081 | 3.00× | ok |
| CoyoteBench/lpbench | 0.026 | 0.050 | 1.92× | 0.071 | 2.73× | ok |
| DOE/HACCKernels | 0.095 | 0.226 | 2.38× | 0.280 | 2.95× | ok |
| DOE/HPCCG | 0.668 | 1.335 | 2.00× | 2.136 | 3.20× | ok |
| DOE/PENNANT | 1.261 | 3.106 | 2.46× | 3.343 | 2.65× | ok |
| DOE/miniFE | 0.542 | 1.437 | 2.65× | 1.683 | 3.11× | ok |
| Misc-C++-EH/spirit | 0.285 | 0.794 | 2.79× | 1.213 | 4.26× | ok |
| Misc-C++-Large/ray | 0.099 | 0.227 | 2.29× | 0.304 | 3.07× | ok |
| Misc-C++-Large/sphereflake | 0.082 | 0.197 | 2.40× | 0.237 | 2.89× | ok |
| Misc-C++/bigfib | 0.107 | 0.256 | 2.39× | 0.343 | 3.21× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.063 | 2.17× | 0.082 | 2.83× | ok |
| Misc-C++/stepanov_container | 0.143 | 0.331 | 2.31× | 0.363 | 2.54× | ok |
| Misc-C++/stepanov_v1p2 | 0.028 | 0.063 | 2.25× | 0.073 | 2.61× | ok |
| PAQ8p | 0.039 | 0.106 | 2.72× | 0.117 | 3.00× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.020 | — | ok |
| Prolangs-C++/ocean | 0.008 | 0.019 | — | 0.027 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.014 | — | 0.021 | — | ok |
| Shootout-C++-EH/except | 0.070 | 0.161 | 2.30× | 0.219 | 3.13× | ok |
| Shootout-C++/ackermann | 0.063 | 0.142 | 2.25× | 0.186 | 2.95× | ok |
| Shootout-C++/ary3 | 0.078 | 0.183 | 2.35× | 0.213 | 2.73× | ok |
| Shootout-C++/fibo | 0.071 | 0.164 | 2.31× | 0.230 | 3.24× | ok |
| Shootout-C++/hash | 0.091 | 0.206 | 2.26× | 0.323 | 3.55× | ok |
| Shootout-C++/hash2 | 0.107 | 0.222 | 2.07× | 0.251 | 2.35× | ok |
| Shootout-C++/heapsort | 0.080 | 0.171 | 2.14× | 0.220 | 2.75× | ok |
| Shootout-C++/lists | 0.070 | 0.160 | 2.29× | 0.201 | 2.87× | ok |
| Shootout-C++/lists1 | 0.075 | 0.169 | 2.25× | 0.213 | 2.84× | ok |
| Shootout-C++/matrix | 0.062 | 0.138 | 2.23× | 0.182 | 2.94× | ok |
| Shootout-C++/methcall | 0.064 | 0.142 | 2.22× | 0.236 | 3.69× | ok |
| Shootout-C++/moments | 0.086 | 0.189 | 2.20× | 0.227 | 2.64× | ok |
| Shootout-C++/random | 0.090 | 0.170 | 1.89× | 0.222 | 2.47× | ok |
| Shootout-C++/sieve | 0.079 | 0.181 | 2.29× | 0.229 | 2.90× | ok |
| SmallPT | 0.026 | 0.059 | 2.27× | 0.077 | 2.96× | ok |
| Stanford/Bubblesort | 0.009 | 0.022 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.021 | — | 0.030 | — | ok |
| Stanford/Puzzle | 0.009 | 0.023 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.009 | 0.022 | — | 0.030 | — | ok |
| bg/binarytrees/2 | 0.064 | 0.149 | 2.33× | 0.194 | 3.03× | ok |
| bg/fannkuchredux/3 | 0.030 | 0.057 | 1.90× | 0.074 | 2.47× | ok |
| bg/fasta/1 | 0.046 | 0.092 | 2.00× | 0.115 | 2.50× | ok |
| bg/fasta/2 | 0.050 | 0.101 | 2.02× | 0.140 | 2.80× | ok |
| bg/fasta/3 | 0.073 | 0.158 | 2.16× | 0.205 | 2.81× | ok |
| bg/fasta/4 | 0.081 | 0.137 | 1.69× | 0.186 | 2.30× | ok |
| bg/fasta/6 | 0.112 | 0.268 | 2.39× | 0.328 | 2.93× | ok |
| bg/mandelbrot/0 | 0.125 | 0.282 | 2.26× | 0.404 | 3.23× | ok |
| bg/mandelbrot/2 | 0.081 | 0.215 | 2.65× | 0.235 | 2.90× | ok |
| bg/mandelbrot/3 | 0.088 | 0.191 | 2.17× | 0.259 | 2.94× | ok |
| bg/mandelbrot/5 | 0.041 | 0.084 | 2.05× | 0.105 | 2.56× | ok |
| bg/mandelbrot/7 | 0.041 | 0.093 | 2.27× | 0.138 | 3.37× | ok |
| bg/mandelbrot/9 | 0.038 | 0.084 | 2.21× | 0.124 | 3.26× | ok |
| bg/nbody/1 | 0.027 | 0.059 | 2.19× | 0.074 | 2.74× | ok |
| bg/nbody/2 | 0.025 | 0.055 | 2.20× | 0.071 | 2.84× | ok |
| bg/nbody/3 | 0.026 | 0.051 | 1.96× | 0.070 | 2.69× | ok |
| bg/nbody/6 | 0.026 | 0.053 | 2.04× | 0.074 | 2.85× | ok |
| bg/pidigits/4 | 0.104 | 0.269 | 2.59× | 0.351 | 3.38× | ok |
| bg/pidigits/5 | 0.078 | 0.158 | 2.03× | 0.237 | 3.04× | ok |
| bg/revcomp/1 | 0.085 | 0.193 | 2.27× | 0.222 | 2.61× | ok |
| bg/revcomp/5 | 0.075 | 0.163 | 2.17× | 0.191 | 2.55× | ok |
| bg/spectralnorm/1 | 0.101 | 0.227 | 2.25× | 0.343 | 3.40× | ok |
| box2d | 1.333 | 2.835 | 2.13× | 4.119 | 3.09× | ok |
| fmt | 0.413 | 1.084 | 2.62× | 1.626 | 3.94× | ok |
| hexxagon | 0.252 | 0.497 | 1.97× | 0.749 | 2.97× | ok |
| lambda | 0.042 | 0.125 | 2.98× | 0.167 | 3.98× | ok |
| minisat | 0.051 | 0.133 | 2.61× | 0.166 | 3.25× | ok |
| nlohmann-json | 0.329 | 0.842 | 2.56× | 1.321 | 4.02× | ok |
| pugixml | 0.199 | 0.453 | 2.28× | 0.749 | 3.76× | ok |
| pugixml-tests | 2.776 | 7.461 | 2.69× | 9.330 | 3.36× | ok |
| rapidjson | 0.094 | 0.231 | 2.46× | 0.287 | 3.05× | ok |
| re2 | 2.730 | 6.809 | 2.49× | 5.531 | 2.03× | ok |
| re2-test-re2 | 3.961 | 9.284 | 2.34× | 12.402 | 3.13× | ok |
| re2-test-search | 4.039 | 9.257 | 2.29× | 13.205 | 3.27× | ok |
| tramp3d-v4 | 0.598 | 2.250 | 3.76× | 1.502 | 2.51× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
