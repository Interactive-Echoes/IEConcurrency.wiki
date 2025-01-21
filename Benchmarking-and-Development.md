<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" width="128">
  </picture>
</div>

## Benchmarking

### Getting Started

Benchmarking is performed using the `Google Microbenchmark` library against the `Boost` library. Any other third-party alternative implementations can be added via Git submodules into the `ThirdParty` directory.

```bat
git submodule add <library-url> ThirdParty/<library>
```

To start benchmarking `IEConcurrency`, ensure you switch to the `benchmark` branch:
```bat
git checkout benchmark
```

The `benchmark` branch depends on submodules, so make sure to run:
```bat
git submodule update --init --recursive
```

Now you are ready to follow the same build guidelines outlined in the [Getting Started Section](https://github.com/Interactive-Echoes/IEConcurrency/wiki#getting-started).



> [!IMPORTANT]
> Ensure that you build the `Release` configuration:
> ```bat
> cmake -S. -B ./build -DCMAKE_BUILD_TYPE=Release
> ```

After building the targets, you can run the the executables.
As an example `SPSCQueueBenchmark`:
```bat
./build/bin/SPSCQueueBenchmark[.exe]
:: ./build/bin/Debug/SPSCQueueBenchmark
:: ./build/bin/Release/SPSCQueueBenchmark
```

### Deep Dive

All benchmark-related files are located under the `BenchmarkTests` directory.

The main executable files are named `<ObjectName>Benchmark.cpp`.
For example, consider the `SPSCQueueBenchmark.cpp` file.

```cpp
#include "IEConcurrencyBenchmarkFunctions.h"

/* -------------------------- SPSCQueueBenchmark -------------------------- */

// Set the size of elements to be used in the benchmarks. 
static constexpr size_t ELEMENT_TEST_SIZE = 1 << 20;

// Set the following macros to 0/1 to enable/disable the corresponding benchmark tests:
// MEMORY_OPERATIONS_BENCHMARK: Measures memory allocation and deallocation performance.
// INTER_THREAD_LATENCY_BENCHMARK: Measures latency between producer and consumer threads.
#define MEMORY_OPERATIONS_BENCHMARK 0
#define INTER_THREAD_LATENCY_BENCHMARK 1

/*
    These benchmarks evaluate the performance of push and pop operations separately.
    Each iteration measures the time taken to either push or pop N elements, 
    where N is defined by the constant ELEMENT_TEST_SIZE.

    All benchmark functions are defined in the IEConcurrencyBenchmarkFunctions.h file.
*/
#if MEMORY_OPERATIONS_BENCHMARK
#define ARGS_B1 Arg(ELEMENT_TEST_SIZE)->Unit(benchmark::kMicrosecond)->UseManualTime()
BENCHMARK_TEMPLATE(BM_IESPSCQueue_Push,     float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Push,  float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_IESPSCQueue_Pop,      float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Pop,   float)->ARGS_B1;
#endif

/*
    These benchmarks measures sustained round-trip latency of the SPSC queue
    by performing multiple cycles of message passing.

    In each iteration, the queue processes N elements, where N is defined by the constant ELEMENT_TEST_SIZE.

    The test uses manual timing to precisely measure the duration of N complete cycles,
    excluding thread overhead.

    All benchmark functions are defined in the IEConcurrencyBenchmarkFunctions.h file.
*/
#if INTER_THREAD_LATENCY_BENCHMARK
#define ARGS_B2 Arg(ELEMENT_TEST_SIZE)->Unit(benchmark::kMicrosecond)->UseManualTime()
BENCHMARK_TEMPLATE(BM_IESPSCQueue_Latency,      float)->ARGS_B2;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Latency,   float)->ARGS_B2;
#endif

BENCHMARK_MAIN();
```

You can customize the size of elements for the tests by modifying the `ELEMENT_TEST_SIZE` macro:
```cpp
static constexpr size_t ELEMENT_TEST_SIZE = 1 << 20;
```

You can select which benchmark to use by enabling or disabling the following macros:
```cpp
#define MEMORY_OPERATIONS_BENCHMARK 0
#define INTER_THREAD_LATENCY_BENCHMARK 1
```

Rebuild and run the benchmarks.

> [!NOTE]
> All benchmark functions are defined in IEConcurrencyBenchmarkFunctions.h



