A throwaway HTTP server for practicing Go profiling. It has endpoints that burn CPU, wait on IO, allocate memory and compute Fibonacci numbers: /cpu, /io, /memory, /fibonacci, /stats and /benchmark. It also exposes net/http/pprof and writes cpu.prof and trace.out while it runs.

    make run

Stop it with ctrl c, then make profile opens the CPU profile in pprof and make trace opens the trace. The flags are -port, -cpu-prof=false and -trace=false.
