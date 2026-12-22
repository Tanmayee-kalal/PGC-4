# Experiment 4: Cache Coherence Protocols and NUMA Memory Performance

**Course:** Parallel and GPU Computing

## 1. Project Overview

This experiment explores cache coherence protocols and NUMA memory performance in parallel computing environments.

It focuses on understanding how multiple processor cores maintain cache consistency, how false sharing affects performance, and how NUMA memory placement influences memory bandwidth.

The experiment implements MSI, MESI and MOESI cache coherence simulations along with practical benchmarks for false sharing and NUMA memory access.

## 2. Objectives

- Understand cache coherence protocols: MSI, MESI and MOESI.
- Simulate cache state transitions and bus transactions.
- Analyze cache invalidations and memory writebacks.
- Demonstrate false sharing in multithreaded programs.
- Understand the impact of cache-line padding.
- Study NUMA memory allocation and affinity.
- Compare execution time and memory bandwidth.

## 3. Technologies Used

- **C Programming:** Implementation of performance benchmarks.
- **Python:** Cache coherence simulation and chart generation.
- **OpenMP:** Multithreaded execution.
- **GCC:** Compilation of C programs.
- **Linux Ubuntu:** Development and execution environment.
- **numactl:** NUMA CPU and memory binding.

## 4. Implementation Details

### A. Cache Coherence Simulation

Implemented a two-core cache coherence simulator supporting:

- MSI Protocol
- MESI Protocol
- MOESI Protocol

The simulator analyzes cache state transitions, bus transactions, invalidations, DRAM writebacks and cache-to-cache transfers.

### B. False Sharing Benchmark

The experiment compares two memory layouts:

- **Adjacent Layout:** Multiple threads update counters stored on the same cache line.
- **Padded Layout:** Counters are separated using 64-byte cache-line spacing.

The benchmark demonstrates how cache-line padding reduces false sharing and improves parallel performance.

### C. NUMA Memory Performance

A 512 MB memory sweep benchmark is implemented to analyze memory bandwidth under different memory placement policies.

The experiment compares default memory placement with NUMA node binding using `numactl`.

### D. Unified Performance Benchmark

The `compare_numa.c` program combines false sharing and NUMA memory sweep benchmarks to compare execution time and performance.

## 5. Performance Results

### False Sharing

| Configuration | Execution Time |
|---|---:|
| Adjacent – 4 Threads | 0.0191 s |
| Padded – 4 Threads | 0.0103 s |

The padded layout achieves approximately 1.85× faster execution compared to the adjacent layout in the reported benchmark.

### NUMA Memory Performance

| Configuration | Execution Time | Bandwidth |
|---|---:|---:|
| Default – 2 Threads | 0.1097 s | 18.23 GB/s |
| Node 0 Bound – 2 Threads | 0.0526 s | 38.02 GB/s |

NUMA node binding improves memory throughput in the reported experiment.

### Cache Coherence Protocols

The simulation compares MSI, MESI and MOESI based on bus transactions and memory writebacks.

MOESI eliminates DRAM writebacks in the adjacent-layout simulation by using the Owned state and cache-to-cache transfers.

## 6. Repository Structure

```text
Experiment_4/
│
├── src/
│   ├── coherence_sim.py
│   ├── false_sharing.c
│   ├── compare_numa.c
│   ├── numa_sweep.c
│   └── Makefile
│
├── scripts/
│   └── generate_charts.py
│
├── images/
│   ├── cache_coherence_bus_traffic.png
│   ├── false_sharing_scaling.png
│   ├── numa_sweep_latency.png
│   ├── performance_comparison_dashboard.png
│   └── execution screenshots
│
├── docs/
│   └── Exp_4_Cache_Coherence_NUMA.pdf
│
├── .gitignore
└── README.md
```

## 7. Compilation and Execution

Navigate to the source directory:

```bash
cd src
```

Compile the C programs:

```bash
make all
```

Run the cache coherence simulator:

```bash
python3 coherence_sim.py 1000
```

Run the false sharing benchmark:

```bash
OMP_NUM_THREADS=2 ./false_sharing adjacent
OMP_NUM_THREADS=2 ./false_sharing padded
```

Run the NUMA memory sweep:

```bash
OMP_NUM_THREADS=2 numactl --cpunodebind=0 --membind=0 ./numa_sweep
```

Run the unified benchmark:

```bash
./compare_numa
```

Generate performance charts:

```bash
cd ..
python3 scripts/generate_charts.py
```

## 8. Performance Visualization

The experiment includes graphical analysis of:

- Cache coherence bus traffic.
- False sharing performance.
- NUMA memory sweep latency.
- Performance comparison dashboard.

These visualizations help analyze the impact of cache coherence, memory placement and synchronization on parallel performance.

## 9. Conclusion

This experiment demonstrates the importance of cache coherence and memory architecture in parallel computing. The results show that cache-line padding helps reduce false sharing, MOESI improves cache-to-cache data sharing, and NUMA memory binding can improve memory bandwidth. These techniques contribute to better performance and scalability in multicore systems.

---

**Experiment:** 04  
**Subject:** Parallel and GPU Computing
