# Running the RoCEv2 simulator

`run-roce.sh` generates a PackSim-format config and runs the `contrib/roce`
simulator on it, on one process or on several MPI processes.

## 1. Build

The simulator needs only the `core` and `roce` modules. A lean release build:

```bash
cmake -S . -B build-dir/roce-release -G Ninja \
  -DCMAKE_BUILD_TYPE=release -DNS3_ENABLED_MODULES=roce \
  -DNS3_EXAMPLES=ON -DNS3_TESTS=ON -DNS3_NATIVE_OPTIMIZATIONS=ON
ninja -C build-dir/roce-release roce roce-run roce-run-mpi test-runner roce-test
```

- CMake 3.25 or newer is needed.
- `roce-run-mpi` is built only if CMake finds MPI (for example Open MPI with
  `mpicxx` and `mpirun`).
- If `libjemalloc` is found, `roce-run` and `roce-run-mpi` link it, which makes
  them about 1.5x faster. To use a copy outside the system paths, add
  `-DROCE_JEMALLOC=/path/to/libjemalloc.so.2`.
- `NS3_NATIVE_OPTIMIZATIONS` compiles for the build machine's CPU; rebuild on
  each machine.

Check the build with the unit tests:

```bash
for s in roce-model roce-config roce-simulator; do
  build/utils/ns3.49-test-runner-optimized --suite=$s
done
```

## 2. Run

From the repository root:

```bash
# all-to-all, 8 pods, one process
test/run-roce.sh --pods 8 --workload a2a

# ring all-reduce, 16 pods, 8 MPI processes, results in /data/roce-out
test/run-roce.sh --pods 16 --workload ar --procs 8 --out /data/roce-out

# an existing PackSim config (for example PackSim's own 2- or 4-pod files)
test/run-roce.sh --config all-to-all-4pod.json --procs 8
```

| Option | Meaning |
|---|---|
| `--pods P` | pods to generate (8, 16, 32, ...) |
| `--workload W` | `a2a` (all-to-all) or `ar` (ring all-reduce) |
| `--config FILE` | run an existing config instead of generating one |
| `--procs N` | processes (default 1); must be at most `P` or a multiple of `P` |
| `--config-seed S` | seed of the random job placement in the generated config (default 1) |
| `--sim-seed S` | simulator seed (default: the config's `random.seed`) |
| `--out DIR` | where configs, results and logs go (default `./roce-out`) |
| `--mem SIZE` | memory cap for the run, for example `64G` (uses `systemd-run --user`) |

One process runs `roce-run`; more run `mpirun -np N --bind-to core roce-run-mpi`.
The results do not depend on the number of processes: the same config gives the
same result file on 1, 4, 8 or 16 processes.

## 3. Output

For a run named `<config>-np<N>`, `--out` holds:

- `<workload>-<P>pod-seed<S>.json`: the generated config, reused by later runs
  with the same pods, workload and seed
- `<config>-np<N>.result.json`: results in PackSim's field names (job runtimes,
  NIC and switch statistics, event count, wall clock, peak memory)
- `<config>-np<N>.log`: the simulator's output and `/usr/bin/time -v` report

The script prints the summary line, for example:

```
a2a-8pod-seed1.json: 16 processes, load 0.71 s, build 0.01 s, run 39.0 s,
734614528 events (18.8 M/s), ..., peak RSS max 91.5 MB, sum 1458 MB, ...
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:40.70
```

`roce-run-mpi` also prints each process's events, run time and exchange time in
the log.

## Sizes and resources

| Pods | Config size | Events (a2a / ring) |
|---|---|---|
| 8 | 26 MB | 0.73 B / 1.0 B |
| 16 | 50 MB | 1.5 B / 2.0 B |
| 32 | 99 MB | 3.0 B / 4.1 B |
| 64 | 197 MB | about 6 B / 8 B |

- Every process loads the whole config, so memory per process grows with the
  pod count as well as with the share of the fabric it simulates.
- Configs are about 3 MB per pod; for large runs put `--out` outside the
  repository.
- Measured on the server described under Results (32 cores), 16 processes:
  8-pod a2a about 40 s, 32-pod a2a about 3.5 min, 32-pod ring about 4.3 min.
  One process is roughly 10 to 15 times slower than 8.

## Results: PackSim vs ns-3

Wall clock of PackSim (16 threads) and this simulator (`roce-run-mpi` on 4, 8
and 16 processes) on the same generated configs (config seed 1), one run per
point on the server below. Every pair simulates the same number of events.
The time axis is log scale. The gray numbers show how many times faster ns-3 on
16 processes is than PackSim.

Server: 2x Intel Xeon Silver 4314 (Ice Lake, 2.4 GHz, up to 3.4 GHz turbo;
16 cores per socket, 32 cores / 64 threads in all, 2 NUMA nodes, 24 MB L3 per
socket), 256 GB RAM, Ubuntu 22.04 (Linux 6.8), GCC 11.4, Open MPI 4.1.2.
`roce-run-mpi` ran with `--bind-to core` and jemalloc.

![PackSim vs ns-3 wall clock](packsim-vs-ns3.png)

| Config | PackSim 16 threads | ns-3 4 | ns-3 8 | ns-3 16 | ns-3 16 vs PackSim |
|---|---|---|---|---|---|
| a2a 8 pods | 66.2 s | 165.9 s | 79.5 s | 38.7 s | 1.71x faster |
| a2a 16 pods | 143.1 s | 388.8 s | 186.6 s | 90.3 s | 1.58x faster |
| a2a 32 pods | 286.8 s | 891.7 s | 428.8 s | 209.8 s | 1.37x faster |
| ring 8 pods | 74.8 s | 185.9 s | 84.5 s | 40.5 s | 1.85x faster |
| ring 16 pods | 159.8 s | 473.9 s | 221.3 s | 102.4 s | 1.56x faster |
| ring 32 pods | 329.1 s | 1141.9 s | 546.0 s | 257.9 s | 1.28x faster |
