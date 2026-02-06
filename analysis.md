# Lab 3 Analysis

## Recorded timings

- Pool size used: 10
- Sequential execution time: 4.8888 s
- Parallel execution time (map): 1.1278 s
- Speedup (Sequential / Parallel): 4.33×

## Analysis questions

1. **Speedup calculation**  
   Compute `Sequential Time / Parallel Time`. Did you observe a meaningful speedup?
   Yes, I think that speedup of 4.33x is a good speedup for CPU-bound task (def not ideal and close to linear speedup). Even though I used 10 cores, the measured speedup was not near 10x due to sequential parts of the code, processes overhead (creation), and inter-process communication costs. In addition, pickling overhead is present with the pool.

2. **Reason for speedup**  
   Explain why `multiprocessing.Pool` can speed up CPU-bound work while `threading` typically cannot under the GIL (separate processes, separate interpreters).
   Threads are sequential flows of execution within the process. As such, threads share their process memory which makes them more lightweight (not huge overhead, easy communication - intraprocess communication). They keep indepentent execution contexts (stack pointers, registers, program counters) in order to be functional in a sense of instructions, their status, and local variables. However, due to GIL only one thread can execute the bytecode at a time, which makes multithreading non-efficient for CPU-bound tasks. 
   In case of multiprocessing, it creates separate OS processes - each with its own memory space and Python interperter. Because each have its own interpreter, they are not subject to GIL constraints.

3. **`Pool.map` vs manual processes**  
   Describe advantages of `Pool.map` for data-parallel tasks compared with creating/joining many `multiprocessing.Process` objects manually.
   The `Pool.map` creates a fixed number of processes that can take tasks from the pool which reduces the overhead of process creation per task, which is present when creating/joining processes manually. Also, the pool maintains an internal task queue that minimizes inter-process communication by batching multiple items into chunks.

4. **Overheads**  
   List overheads that limit linear scaling: process start-up/teardown, pickling and IPC data transfer, task scheduling/coordination, load imbalance.
   - process startup/teardown
   - pickling
   - task scheduling
   - load imbalance
   - serial fraction in the program