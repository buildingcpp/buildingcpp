# [Building C++](https://www.buildingcpp.com/)

*Architecting systems with modern C++*

## Libraries

### [concurrency](https://github.com/buildingcpp/concurrency)

[Signal Tree](https://github.com/buildingcpp/concurrency/blob/main/src/library/signal_tree/doc/README.md) tracks which IDs are ready and selects one for service. [Work Contract](https://github.com/buildingcpp/concurrency/blob/main/src/library/work_contract/doc/INTRODUCTION.md) uses Signal Tree to schedule callbacks on application-owned threads. Invocations of one contract never overlap, so adjacent stages in a [FIFO pipeline](https://github.com/buildingcpp/concurrency/blob/main/src/library/work_contract/doc/INTRODUCTION.md#where-fifo-belongs) can share a single-producer, single-consumer queue.

[Signal Trees · C++Now 2026](https://youtu.be/ZRd_XN3LGxo) · [Work Contracts · CppCon 2024](https://youtu.be/oj-_vpZNMVw) · [Work Contracts in Action · CppCon 2025](https://youtu.be/5ghAa7B5bF0)

[Benchmarks](https://buildingcpp.github.io/concurrency/signal_tree/) · [Scheduling locality study](https://github.com/buildingcpp/concurrency/tree/main/research/scheduling_locality) · [Validation results](https://github.com/buildingcpp/concurrency/tree/main/validation/results/2026-12-27)

### [buffer_pool](https://github.com/buildingcpp/buffer_pool)

Threads or cooperating processes can acquire and return buffers from a fixed-capacity pool. Signal Tree tracks which buffers are free. In the [shared-memory example](https://github.com/buildingcpp/buffer_pool/blob/main/src/executable/examples/05_process_handoff.cpp), the application transfers ownership by passing a buffer index between processes while the buffer remains checked out.

[Thread and process benchmarks](https://github.com/buildingcpp/buffer_pool#scalability)

### [configuration](https://github.com/buildingcpp/configuration)

Each setting declares its name, C++ type and whether a value is required. The same declarations work with JSON and YAML, including [nested structures, enums and containers](https://github.com/buildingcpp/configuration/blob/main/src/executable/examples/README.md).

### [system](https://github.com/buildingcpp/system)

This library provides C++ interfaces for memory mapping, shared memory, file descriptors, CPU affinity and thread pools. The [shared-memory example](https://github.com/buildingcpp/system/blob/main/src/executable/examples/shared_memory/main.cpp) shows how to create a mapping and open a second view of the same memory.

### [include](https://github.com/buildingcpp/include)

The [common headers](https://github.com/buildingcpp/include/tree/main/src/include) provide strong types, compile-time strings, bit operations and byte order conversion. The library also provides a fixed-capacity single-producer, single-consumer queue.

## Private libraries

Selected source and examples are available on request.

### glimpse

Glimpse records typed C++ values in a compact binary format for later analysis. A capture preserves the structure of nested values so they can be inspected after the application exits.

### network

The library supports asynchronous TCP, UDP and multicast communication. It uses Work Contracts to schedule socket callbacks on application-owned threads.

### message

Protocol definitions associate binary message identifiers with C++ types. The receiver builds its dispatch table at compile time and can check that a handler exists for every message type.

## Build tools and earlier repositories

### [scripts](https://github.com/buildingcpp/scripts)

The [fetch_dependency](https://github.com/buildingcpp/scripts/blob/main/cmake/fetch_dependencies.cmake) CMake function fetches a dependency from a Git URL at a specified revision. It caches the source directory for reuse during configuration.

### [signal_tree](https://github.com/buildingcpp/signal_tree)

Signal Tree was originally developed here as a standalone library. The [current implementation and documentation](https://github.com/buildingcpp/concurrency/tree/main/src/library/signal_tree) are part of concurrency.
