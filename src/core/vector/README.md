# Low Latency Systems in C++

This repository contains high-performance data structures and systems built from scratch for learning HFT (High Frequency Trading) system design.

## Components

### Core Data Structures
- Custom Vector (cache-friendly dynamic array)
- Ring Buffer (lock-free queue base)
- Memory Pool Allocator

### Concurrent Systems
- Lock-Free Stack (CAS based)
- SPSC Lock-Free Queue

### Trading Systems
- Order Book (price-time priority)
- Matching Engine

## Performance Focus

- Cache locality optimization
- Avoiding heap allocations
- Lock-free concurrency
- Low-latency design patterns

## Benchmarks

Latency and throughput benchmarks included.

## Build

```bash
mkdir build && cd build
cmake ..
make