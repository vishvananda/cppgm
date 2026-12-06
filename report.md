# Public benchmarks: AMD EPYC

Measured compiler: [`2d7b89bec`](https://github.com/vishvananda/cppgm/commit/2d7b89bec94f61ced324df667c57921bbc69ca57) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47613967975) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: AMD EPYC 9V74 80-Core Processor.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.19× | 79 | 2.92× | 79 |
| Compile CPU, `-O0` | 2.95× | 79 | 3.10× | 79 |
| Compile CPU, `-O3` | 4.15× | 80 | 3.82× | 80 |
| Compile peak RSS, `-O0` | 1.47× | 81 | 2.37× | 81 |
| Compile peak RSS, `-O3` | 1.74× | 81 | 2.47× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.20× | 81 | 1.24× | 81 |
| Run CPU, `-O3` | 1.02× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.956 to 1.052; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.085 | 0.293 | 3.45× | 0.251 | 2.95× | ok |
| Adobe-C++/loop_unroll | 0.073 | 0.609 | 8.34× | 0.247 | 3.38× | ok |
| Adobe-C++/simple_types_constant_folding | 0.081 | 0.703 | 8.68× | 0.290 | 3.58× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.063 | 0.524 | 8.32× | 0.269 | 4.27× | ok |
| Adobe-C++/stepanov_abstraction | 0.056 | 0.201 | 3.59× | 0.152 | 2.71× | ok |
| Adobe-C++/stepanov_vector | 0.098 | 0.289 | 2.95× | 0.251 | 2.56× | ok |
| Bullet | 5.729 | 20.068 | 3.50× | 19.351 | 3.38× | ok |
| CLAMR | 2.883 | 10.674 | 3.70× | 9.632 | 3.34× | ok |
| CoyoteBench/almabench | 0.036 | 0.095 | 2.64× | 0.112 | 3.11× | ok |
| CoyoteBench/fftbench | 0.127 | 0.285 | 2.24× | 0.365 | 2.87× | ok |
| CoyoteBench/huffbench | 0.039 | 0.087 | 2.23× | 0.094 | 2.41× | ok |
| CoyoteBench/lpbench | 0.036 | 0.087 | 2.42× | 0.094 | 2.61× | ok |
| DOE/HACCKernels | 0.129 | 0.286 | 2.22× | 0.384 | 2.98× | ok |
| DOE/HPCCG | 0.909 | 1.886 | 2.07× | 2.401 | 2.64× | ok |
| DOE/PENNANT | 1.899 | 4.410 | 2.32× | 5.175 | 2.73× | ok |
| DOE/miniFE | 0.732 | 2.233 | 3.05× | 2.607 | 3.56× | ok |
| Misc-C++-EH/spirit | 0.529 | 3.303 | 6.24× | 2.625 | 4.96× | ok |
| Misc-C++-Large/ray | 0.120 | 0.381 | 3.17× | 0.344 | 2.87× | ok |
| Misc-C++-Large/sphereflake | 0.109 | 0.266 | 2.44× | 0.300 | 2.75× | ok |
| Misc-C++/bigfib | 0.144 | 0.420 | 2.92× | 0.478 | 3.32× | ok |
| Misc-C++/oopack_v1p8 | 0.039 | 0.113 | 2.90× | 0.115 | 2.95× | ok |
| Misc-C++/stepanov_container | 0.213 | 0.650 | 3.05× | 0.640 | 3.00× | ok |
| Misc-C++/stepanov_v1p2 | 0.040 | 0.136 | 3.40× | 0.112 | 2.80× | ok |
| PAQ8p | 0.079 | 0.526 | 6.66× | 0.302 | 3.82× | ok |
| Prolangs-C++/life | 0.005 | 0.037 | — | 0.035 | — | ok |
| Prolangs-C++/ocean | 0.016 | 0.077 | 4.81× | 0.062 | 3.88× | ok |
| Prolangs-C++/primes | 0.008 | 0.035 | — | 0.033 | — | ok |
| Shootout-C++-EH/except | 0.090 | 0.193 | 2.14× | 0.338 | 3.76× | ok |
| Shootout-C++/ackermann | 0.093 | 0.217 | 2.33× | 0.255 | 2.74× | ok |
| Shootout-C++/ary3 | 0.103 | 0.240 | 2.33× | 0.289 | 2.81× | ok |
| Shootout-C++/fibo | 0.087 | 0.184 | 2.11× | 0.258 | 2.97× | ok |
| Shootout-C++/hash | 0.114 | 0.331 | 2.90× | 0.347 | 3.04× | ok |
| Shootout-C++/hash2 | 0.125 | 0.357 | 2.86× | 0.379 | 3.03× | ok |
| Shootout-C++/heapsort | 0.101 | 0.240 | 2.38× | 0.292 | 2.89× | ok |
| Shootout-C++/lists | 0.092 | 0.243 | 2.64× | 0.295 | 3.21× | ok |
| Shootout-C++/lists1 | 0.108 | 0.273 | 2.53× | 0.304 | 2.81× | ok |
| Shootout-C++/matrix | 0.084 | 0.173 | 2.06× | 0.253 | 3.01× | ok |
| Shootout-C++/methcall | 0.084 | 0.185 | 2.20× | 0.259 | 3.08× | ok |
| Shootout-C++/moments | 0.125 | 0.299 | 2.39× | 0.415 | 3.32× | ok |
| Shootout-C++/random | 0.103 | 0.219 | 2.13× | 0.293 | 2.84× | ok |
| Shootout-C++/sieve | 0.107 | 0.241 | 2.25× | 0.329 | 3.07× | ok |
| SmallPT | 0.035 | 0.105 | 3.00× | 0.096 | 2.74× | ok |
| Stanford/Bubblesort | 0.011 | 0.034 | 3.09× | 0.038 | 3.45× | ok |
| Stanford/FloatMM | 0.012 | 0.034 | 2.83× | 0.038 | 3.17× | ok |
| Stanford/Puzzle | 0.013 | 0.042 | 3.23× | 0.040 | 3.08× | ok |
| Stanford/Treesort | 0.012 | 0.036 | 3.00× | 0.040 | 3.33× | ok |
| bg/binarytrees/2 | 0.086 | 0.183 | 2.13× | 0.256 | 2.98× | ok |
| bg/fannkuchredux/3 | 0.042 | 0.092 | 2.19× | 0.104 | 2.48× | ok |
| bg/fasta/1 | 0.068 | 0.144 | 2.12× | 0.173 | 2.54× | ok |
| bg/fasta/2 | 0.065 | 0.167 | 2.57× | 0.163 | 2.51× | ok |
| bg/fasta/3 | 0.098 | 0.214 | 2.18× | 0.291 | 2.97× | ok |
| bg/fasta/4 | 0.091 | 0.178 | 1.96× | 0.221 | 2.43× | ok |
| bg/fasta/6 | 0.158 | 0.433 | 2.74× | 0.538 | 3.41× | ok |
| bg/mandelbrot/0 | 0.176 | 0.544 | 3.09× | 0.553 | 3.14× | ok |
| bg/mandelbrot/2 | 0.105 | 0.271 | 2.58× | 0.382 | 3.64× | ok |
| bg/mandelbrot/3 | 0.154 | 0.257 | 1.67× | 0.352 | 2.29× | ok |
| bg/mandelbrot/5 | 0.051 | 0.115 | 2.25× | 0.189 | 3.71× | ok |
| bg/mandelbrot/7 | 0.060 | 0.140 | 2.33× | 0.154 | 2.57× | ok |
| bg/mandelbrot/9 | 0.051 | 0.128 | 2.51× | 0.141 | 2.76× | ok |
| bg/nbody/1 | 0.038 | 0.113 | 2.97× | 0.107 | 2.82× | ok |
| bg/nbody/2 | 0.035 | 0.083 | 2.37× | 0.090 | 2.57× | ok |
| bg/nbody/3 | 0.033 | 0.082 | 2.48× | 0.087 | 2.64× | ok |
| bg/nbody/6 | 0.035 | 0.118 | 3.37× | 0.107 | 3.06× | ok |
| bg/pidigits/4 | 0.155 | 0.342 | 2.21× | 0.444 | 2.86× | ok |
| bg/pidigits/5 | 0.093 | 0.198 | 2.13× | 0.290 | 3.12× | ok |
| bg/revcomp/1 | 0.101 | 0.248 | 2.46× | 0.307 | 3.04× | ok |
| bg/revcomp/5 | 0.107 | 0.269 | 2.51× | 0.368 | 3.44× | ok |
| bg/spectralnorm/1 | 0.133 | 0.289 | 2.17× | 0.423 | 3.18× | ok |
| box2d | 1.817 | 4.969 | 2.73× | 5.718 | 3.15× | ok |
| fmt | 0.658 | 2.744 | 4.17× | 2.572 | 3.91× | ok |
| hexxagon | 0.309 | 0.693 | 2.24× | 0.892 | 2.89× | ok |
| lambda | 0.067 | 0.339 | 5.06× | 0.254 | 3.79× | ok |
| minisat | 0.080 | 0.336 | 4.20× | 0.315 | 3.94× | ok |
| nlohmann-json | 0.441 | 1.866 | 4.23× | 2.322 | 5.27× | ok |
| pugixml | 0.321 | 1.534 | 4.78× | 1.276 | 3.98× | ok |
| pugixml-tests | 4.771 | 17.087 | 3.58× | 16.456 | 3.45× | ok |
| rapidjson | 0.151 | 0.530 | 3.51× | 0.464 | 3.07× | ok |
| re2 | 4.296 | 12.124 | 2.82× | 8.391 | 1.95× | ok |
| re2-test-re2 | 5.832 | 17.741 | 3.04× | 20.117 | 3.45× | ok |
| re2-test-search | 5.807 | 16.659 | 2.87× | 19.926 | 3.43× | ok |
| tramp3d-v4 | 0.853 | 9.426 | 11.05× | 3.148 | 3.69× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.129 | 0.974 | 7.55× | 0.703 | 5.45× | ok |
| Adobe-C++/loop_unroll | 0.550 | 6.011 | 10.93× | 4.851 | 8.82× | ok |
| Adobe-C++/simple_types_constant_folding | 0.284 | 3.160 | 11.13× | 2.506 | 8.82× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.278 | 2.449 | 8.81× | 2.018 | 7.26× | ok |
| Adobe-C++/stepanov_abstraction | 0.113 | 1.307 | 11.57× | 0.574 | 5.08× | ok |
| Adobe-C++/stepanov_vector | 0.135 | 1.603 | 11.87× | 0.747 | 5.53× | ok |
| Bullet | 7.687 | 40.874 | 5.32× | 30.809 | 4.01× | ok |
| CLAMR | 4.733 | 26.388 | 5.58× | 20.203 | 4.27× | ok |
| CoyoteBench/almabench | 0.044 | 0.211 | 4.80× | 0.155 | 3.52× | ok |
| CoyoteBench/fftbench | 0.145 | 0.451 | 3.11× | 0.483 | 3.33× | ok |
| CoyoteBench/huffbench | 0.046 | 0.269 | 5.85× | 0.150 | 3.26× | ok |
| CoyoteBench/lpbench | 0.040 | 0.195 | 4.88× | 0.203 | 5.08× | ok |
| DOE/HACCKernels | 0.145 | 0.438 | 3.02× | 0.453 | 3.12× | ok |
| DOE/HPCCG | 0.976 | 2.627 | 2.69× | 2.764 | 2.83× | ok |
| DOE/PENNANT | 2.105 | 6.712 | 3.19× | 6.943 | 3.30× | ok |
| DOE/miniFE | 1.024 | 4.378 | 4.28× | 3.798 | 3.71× | ok |
| Misc-C++-EH/spirit | 0.735 | 4.376 | 5.95× | 3.658 | 4.98× | ok |
| Misc-C++-Large/ray | 0.129 | 0.537 | 4.16× | 0.482 | 3.74× | ok |
| Misc-C++-Large/sphereflake | 0.125 | 0.792 | 6.34× | 0.427 | 3.42× | ok |
| Misc-C++/bigfib | 0.173 | 0.613 | 3.54× | 0.613 | 3.54× | ok |
| Misc-C++/oopack_v1p8 | 0.048 | 0.219 | 4.56× | 0.191 | 3.98× | ok |
| Misc-C++/stepanov_container | 0.268 | 1.044 | 3.90× | 1.139 | 4.25× | ok |
| Misc-C++/stepanov_v1p2 | 0.049 | 0.250 | 5.10× | 0.258 | 5.27× | ok |
| PAQ8p | 0.321 | 4.226 | 13.17× | 1.939 | 6.04× | ok |
| Prolangs-C++/life | 0.012 | 0.115 | 9.58× | 0.076 | 6.33× | ok |
| Prolangs-C++/ocean | 0.026 | 0.239 | 9.19× | 0.144 | 5.54× | ok |
| Prolangs-C++/primes | 0.009 | 0.041 | — | 0.042 | — | ok |
| Shootout-C++-EH/except | 0.096 | 0.215 | 2.24× | 0.356 | 3.71× | ok |
| Shootout-C++/ackermann | 0.089 | 0.226 | 2.54× | 0.267 | 3.00× | ok |
| Shootout-C++/ary3 | 0.102 | 0.291 | 2.85× | 0.341 | 3.34× | ok |
| Shootout-C++/fibo | 0.091 | 0.234 | 2.57× | 0.264 | 2.90× | ok |
| Shootout-C++/hash | 0.128 | 0.443 | 3.46× | 0.432 | 3.38× | ok |
| Shootout-C++/hash2 | 0.149 | 0.473 | 3.17× | 0.536 | 3.60× | ok |
| Shootout-C++/heapsort | 0.114 | 0.263 | 2.31× | 0.313 | 2.75× | ok |
| Shootout-C++/lists | 0.106 | 0.265 | 2.50× | 0.414 | 3.91× | ok |
| Shootout-C++/lists1 | 0.109 | 0.318 | 2.92× | 0.348 | 3.19× | ok |
| Shootout-C++/matrix | 0.093 | 0.238 | 2.56× | 0.366 | 3.94× | ok |
| Shootout-C++/methcall | 0.089 | 0.219 | 2.46× | 0.278 | 3.12× | ok |
| Shootout-C++/moments | 0.133 | 0.365 | 2.74× | 0.398 | 2.99× | ok |
| Shootout-C++/random | 0.106 | 0.245 | 2.31× | 0.305 | 2.88× | ok |
| Shootout-C++/sieve | 0.110 | 0.311 | 2.83× | 0.412 | 3.75× | ok |
| SmallPT | 0.047 | 0.330 | 7.02× | 0.188 | 4.00× | ok |
| Stanford/Bubblesort | 0.014 | 0.063 | 4.50× | 0.055 | 3.93× | ok |
| Stanford/FloatMM | 0.016 | 0.070 | 4.38× | 0.076 | 4.75× | ok |
| Stanford/Puzzle | 0.025 | 0.137 | 5.48× | 0.130 | 5.20× | ok |
| Stanford/Treesort | 0.019 | 0.094 | 4.95× | 0.059 | 3.11× | ok |
| bg/binarytrees/2 | 0.092 | 0.483 | 5.25× | 0.312 | 3.39× | ok |
| bg/fannkuchredux/3 | 0.045 | 0.136 | 3.02× | 0.133 | 2.96× | ok |
| bg/fasta/1 | 0.073 | 0.182 | 2.49× | 0.203 | 2.78× | ok |
| bg/fasta/2 | 0.071 | 0.181 | 2.55× | 0.203 | 2.86× | ok |
| bg/fasta/3 | 0.104 | 0.270 | 2.60× | 0.327 | 3.14× | ok |
| bg/fasta/4 | 0.094 | 0.213 | 2.27× | 0.254 | 2.70× | ok |
| bg/fasta/6 | 0.181 | 0.501 | 2.77× | 0.668 | 3.69× | ok |
| bg/mandelbrot/0 | 0.205 | 0.724 | 3.53× | 0.791 | 3.86× | ok |
| bg/mandelbrot/2 | 0.112 | 0.344 | 3.07× | 0.380 | 3.39× | ok |
| bg/mandelbrot/3 | 0.115 | 0.274 | 2.38× | 0.362 | 3.15× | ok |
| bg/mandelbrot/5 | 0.053 | 0.160 | 3.02× | 0.170 | 3.21× | ok |
| bg/mandelbrot/7 | 0.066 | 0.221 | 3.35× | 0.198 | 3.00× | ok |
| bg/mandelbrot/9 | 0.059 | 0.197 | 3.34× | 0.193 | 3.27× | ok |
| bg/nbody/1 | 0.053 | 0.169 | 3.19× | 0.192 | 3.62× | ok |
| bg/nbody/2 | 0.040 | 0.145 | 3.62× | 0.136 | 3.40× | ok |
| bg/nbody/3 | 0.039 | 0.146 | 3.74× | 0.127 | 3.26× | ok |
| bg/nbody/6 | 0.051 | 0.188 | 3.69× | 0.189 | 3.71× | ok |
| bg/pidigits/4 | 0.150 | 0.405 | 2.70× | 0.483 | 3.22× | ok |
| bg/pidigits/5 | 0.094 | 0.238 | 2.53× | 0.301 | 3.20× | ok |
| bg/revcomp/1 | 0.107 | 0.302 | 2.82× | 0.339 | 3.17× | ok |
| bg/revcomp/5 | 0.095 | 0.271 | 2.85× | 0.367 | 3.86× | ok |
| bg/spectralnorm/1 | 0.141 | 0.385 | 2.73× | 0.417 | 2.96× | ok |
| box2d | 2.333 | 8.099 | 3.47× | 7.325 | 3.14× | ok |
| fmt | 1.123 | 6.053 | 5.39× | 4.903 | 4.37× | ok |
| hexxagon | 0.342 | 1.190 | 3.48× | 1.320 | 3.86× | ok |
| lambda | 0.141 | 1.164 | 8.26× | 0.570 | 4.04× | ok |
| minisat | 0.176 | 1.122 | 6.38× | 0.741 | 4.21× | ok |
| nlohmann-json | 0.769 | 3.308 | 4.30× | 3.675 | 4.78× | ok |
| pugixml | 0.687 | 5.753 | 8.37× | 4.378 | 6.37× | ok |
| pugixml-tests | 6.315 | 39.838 | 6.31× | 29.486 | 4.67× | ok |
| rapidjson | 0.258 | 1.368 | 5.30× | 0.845 | 3.28× | ok |
| re2 | 3.827 | 20.225 | 5.28× | 11.746 | 3.07× | ok |
| re2-test-re2 | 7.191 | 30.103 | 4.19× | 27.225 | 3.79× | ok |
| re2-test-search | 6.832 | 27.812 | 4.07× | 17.347 | 2.54× | ok |
| tramp3d-v4 | 2.611 | 20.711 | 7.93× | 15.152 | 5.80× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.079 | 0.164 | 2.08× | 0.194 | 2.46× | ok |
| Adobe-C++/loop_unroll | 0.052 | 0.120 | 2.31× | 0.140 | 2.69× | ok |
| Adobe-C++/simple_types_constant_folding | 0.053 | 0.130 | 2.45× | 0.146 | 2.75× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.047 | 0.112 | 2.38× | 0.141 | 3.00× | ok |
| Adobe-C++/stepanov_abstraction | 0.043 | 0.085 | 1.98× | 0.117 | 2.72× | ok |
| Adobe-C++/stepanov_vector | 0.079 | 0.136 | 1.72× | 0.204 | 2.58× | ok |
| Bullet | 5.277 | 12.594 | 2.39× | 16.287 | 3.09× | ok |
| CLAMR | 2.532 | 5.692 | 2.25× | 7.660 | 3.03× | ok |
| CoyoteBench/almabench | 0.035 | 0.079 | 2.26× | 0.106 | 3.03× | ok |
| CoyoteBench/fftbench | 0.122 | 0.254 | 2.08× | 0.339 | 2.78× | ok |
| CoyoteBench/huffbench | 0.037 | 0.075 | 2.03× | 0.090 | 2.43× | ok |
| CoyoteBench/lpbench | 0.035 | 0.072 | 2.06× | 0.087 | 2.49× | ok |
| DOE/HACCKernels | 0.127 | 0.279 | 2.20× | 0.363 | 2.86× | ok |
| DOE/HPCCG | 0.890 | 1.633 | 1.83× | 2.203 | 2.48× | ok |
| DOE/PENNANT | 1.688 | 3.447 | 2.04× | 4.548 | 2.69× | ok |
| DOE/miniFE | 0.684 | 1.525 | 2.23× | 2.259 | 3.30× | ok |
| Misc-C++-EH/spirit | 0.428 | 1.099 | 2.57× | 1.797 | 4.20× | ok |
| Misc-C++-Large/ray | 0.116 | 0.310 | 2.67× | 0.319 | 2.75× | ok |
| Misc-C++-Large/sphereflake | 0.107 | 0.236 | 2.21× | 0.372 | 3.48× | ok |
| Misc-C++/bigfib | 0.133 | 0.281 | 2.11× | 0.412 | 3.10× | ok |
| Misc-C++/oopack_v1p8 | 0.038 | 0.081 | 2.13× | 0.104 | 2.74× | ok |
| Misc-C++/stepanov_container | 0.199 | 0.394 | 1.98× | 0.574 | 2.88× | ok |
| Misc-C++/stepanov_v1p2 | 0.038 | 0.077 | 2.03× | 0.095 | 2.50× | ok |
| PAQ8p | 0.057 | 0.153 | 2.68× | 0.178 | 3.12× | ok |
| Prolangs-C++/life | 0.004 | 0.013 | — | 0.025 | — | ok |
| Prolangs-C++/ocean | 0.012 | 0.031 | 2.58× | 0.040 | 3.33× | ok |
| Prolangs-C++/primes | 0.007 | 0.026 | — | 0.030 | — | ok |
| Shootout-C++-EH/except | 0.084 | 0.192 | 2.29× | 0.309 | 3.68× | ok |
| Shootout-C++/ackermann | 0.087 | 0.222 | 2.55× | 0.244 | 2.80× | ok |
| Shootout-C++/ary3 | 0.102 | 0.223 | 2.19× | 0.274 | 2.69× | ok |
| Shootout-C++/fibo | 0.086 | 0.189 | 2.20× | 0.240 | 2.79× | ok |
| Shootout-C++/hash | 0.110 | 0.256 | 2.33× | 0.317 | 2.88× | ok |
| Shootout-C++/hash2 | 0.118 | 0.296 | 2.51× | 0.338 | 2.86× | ok |
| Shootout-C++/heapsort | 0.104 | 0.240 | 2.31× | 0.285 | 2.74× | ok |
| Shootout-C++/lists | 0.089 | 0.200 | 2.25× | 0.267 | 3.00× | ok |
| Shootout-C++/lists1 | 0.102 | 0.233 | 2.28× | 0.279 | 2.74× | ok |
| Shootout-C++/matrix | 0.082 | 0.172 | 2.10× | 0.244 | 2.98× | ok |
| Shootout-C++/methcall | 0.085 | 0.182 | 2.14× | 0.244 | 2.87× | ok |
| Shootout-C++/moments | 0.118 | 0.243 | 2.06× | 0.321 | 2.72× | ok |
| Shootout-C++/random | 0.102 | 0.219 | 2.15× | 0.280 | 2.75× | ok |
| Shootout-C++/sieve | 0.103 | 0.195 | 1.89× | 0.283 | 2.75× | ok |
| SmallPT | 0.034 | 0.071 | 2.09× | 0.090 | 2.65× | ok |
| Stanford/Bubblesort | 0.012 | 0.030 | 2.50× | 0.036 | 3.00× | ok |
| Stanford/FloatMM | 0.012 | 0.029 | 2.42× | 0.036 | 3.00× | ok |
| Stanford/Puzzle | 0.012 | 0.030 | 2.50× | 0.036 | 3.00× | ok |
| Stanford/Treesort | 0.012 | 0.029 | 2.42× | 0.037 | 3.08× | ok |
| bg/binarytrees/2 | 0.087 | 0.181 | 2.08× | 0.245 | 2.82× | ok |
| bg/fannkuchredux/3 | 0.041 | 0.081 | 1.98× | 0.098 | 2.39× | ok |
| bg/fasta/1 | 0.067 | 0.117 | 1.75× | 0.158 | 2.36× | ok |
| bg/fasta/2 | 0.061 | 0.121 | 1.98× | 0.151 | 2.48× | ok |
| bg/fasta/3 | 0.095 | 0.203 | 2.14× | 0.276 | 2.91× | ok |
| bg/fasta/4 | 0.088 | 0.172 | 1.95× | 0.214 | 2.43× | ok |
| bg/fasta/6 | 0.147 | 0.311 | 2.12× | 0.496 | 3.37× | ok |
| bg/mandelbrot/0 | 0.163 | 0.356 | 2.18× | 0.499 | 3.06× | ok |
| bg/mandelbrot/2 | 0.101 | 0.238 | 2.36× | 0.310 | 3.07× | ok |
| bg/mandelbrot/3 | 0.136 | 0.246 | 1.81× | 0.400 | 2.94× | ok |
| bg/mandelbrot/5 | 0.049 | 0.096 | 1.96× | 0.181 | 3.69× | ok |
| bg/mandelbrot/7 | 0.057 | 0.110 | 1.93× | 0.137 | 2.40× | ok |
| bg/mandelbrot/9 | 0.048 | 0.095 | 1.98× | 0.139 | 2.90× | ok |
| bg/nbody/1 | 0.037 | 0.068 | 1.84× | 0.091 | 2.46× | ok |
| bg/nbody/2 | 0.034 | 0.065 | 1.91× | 0.084 | 2.47× | ok |
| bg/nbody/3 | 0.035 | 0.067 | 1.91× | 0.089 | 2.54× | ok |
| bg/nbody/6 | 0.034 | 0.072 | 2.12× | 0.089 | 2.62× | ok |
| bg/pidigits/4 | 0.165 | 0.310 | 1.88× | 0.405 | 2.45× | ok |
| bg/pidigits/5 | 0.090 | 0.191 | 2.12× | 0.272 | 3.02× | ok |
| bg/revcomp/1 | 0.098 | 0.197 | 2.01× | 0.324 | 3.31× | ok |
| bg/revcomp/5 | 0.102 | 0.193 | 1.89× | 0.334 | 3.27× | ok |
| bg/spectralnorm/1 | 0.133 | 0.275 | 2.07× | 0.431 | 3.24× | ok |
| box2d | 1.864 | 3.379 | 1.81× | 5.348 | 2.87× | ok |
| fmt | 0.567 | 1.384 | 2.44× | 2.099 | 3.70× | ok |
| hexxagon | 0.306 | 0.628 | 2.05× | 0.844 | 2.76× | ok |
| lambda | 0.053 | 0.153 | 2.89× | 0.182 | 3.43× | ok |
| minisat | 0.062 | 0.165 | 2.66× | 0.246 | 3.97× | ok |
| nlohmann-json | 0.355 | 0.893 | 2.52× | 1.912 | 5.39× | ok |
| pugixml | 0.258 | 0.624 | 2.42× | 0.968 | 3.75× | ok |
| pugixml-tests | 4.050 | 9.131 | 2.25× | 12.420 | 3.07× | ok |
| rapidjson | 0.123 | 0.288 | 2.34× | 0.368 | 2.99× | ok |
| re2 | 3.742 | 8.000 | 2.14× | 7.108 | 1.90× | ok |
| re2-test-re2 | 5.378 | 11.436 | 2.13× | 17.693 | 3.29× | ok |
| re2-test-search | 5.115 | 11.403 | 2.23× | 16.613 | 3.25× | ok |
| tramp3d-v4 | 0.530 | 2.717 | 5.13× | 1.877 | 3.54× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
