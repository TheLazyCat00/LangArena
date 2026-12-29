# Zane

All 50 LangArena workloads, ported from the Crystal reference. The manifest
pins compiler **v0.80** and
[`std`](https://github.com/zane-lang/std) **v0.33**, built from source. The port
imports three of `std`'s packages: `core`, `math` and `regex`. The
[GPU version](#gpu-version) also imports `gpu`.

## Run

Install the [Zane CLI](https://github.com/zane-lang/zane) and the PCRE2
development files (`libpcre2-dev` on Debian and Ubuntu), which the `arena`
package links, then:

```sh
cd zane
zane toolchain install v0.80
zane fetch
./test.sh                    # all test.js checksums
./run                     # full run.js workloads
./test.sh Graph              # case-insensitive substring filter
zane test                 # codec/support regression tests
python3 tests/runner.py    # executable protocol tests
```

Set `ZANE` to your CLI path if it is not on PATH. The scripts build an optimized
executable before running. For custom configurations, use
`./out/host/zane path/to/config.json [filter]`.

Checksum mismatches exit 1. Invalid configuration, unknown workloads, and
filters matching nothing exit 2. Output follows the suite's startup, result,
and summary protocol. Warmup mutations count exactly as in the reference;
the RNG resets between preparation/warmup and measurement.

## Structure

- `bin/zane`: the program with every workload on the CPU.
- `bin/gpu`, `lib/gpuwork`: the GPU version.
- `lib/suite`: command-line dispatch and runtime thread configuration.
- `lib/<workload>`: native algorithms and benchmark state, one family per package.
- `lib/codec`: compression test data and bit streams.
- `lib/arena`: configuration, RNG, checksums, containers, and C bindings.
- `test` and `tests`: regression checks.

The quicksort, mergesort, hash maps, priority queue, parsers, neural network,
graph/maze traversals, and four compression codecs are native Zane.
The parallel matrix variants spawn 4, 8, or 16 row workers and configure the
runtime pool before measurement.

## GPU version

`bin/gpu` is a second program, which runs these workloads as GPU kernels
through `std`'s `gpu` package and the others on the CPU:

| Workload | One call of the kernel computes |
|---|---|
| `Matmul::*` | one element of the product; the four workloads are the same work here |
| `CLBG::Mandelbrot` | one byte of the picture, 8 pixels |
| `CLBG::Spectralnorm` | one element of a matrix-vector product |
| `Etc::TextRaytracer` | the sum of one row |
| `Etc::GameOfLife` | one cell of the next generation |

The measured time includes copying a step's inputs to the GPU and its results
back. `Etc::GameOfLife` is the exception: its cells stay on the GPU between
generations, and the last one is read back.

```sh
zane build gpu
./out/host/gpu ../test.js
./out/host/gpu ../run.js Matmul
ZANE_PROGRAM=gpu python3 tests/runner.py
python3 tests/production.py --program gpu
```

The program prints the GPU's name before its first kernel. It needs a Vulkan
driver and a GPU with 64-bit integers and 64-bit floats in shaders, and it stops
with the reason when either is missing. A machine whose only Vulkan driver is a
software one, such as Mesa's llvmpipe, runs the kernels on its CPU. A GPU may
round floats in its own way, so a checksum over floats can differ on some GPUs.
So far, all
of the kernels have run only on llvmpipe, where every checksum matches.
`Etc::GameOfLife` has also run on an Intel Iris Xe, in a separate Windows
program with the same kernel: its checksum matched, and it took 0.335 s against
0.330 s on the CPU (i7-1355U).

The suite's `Zane/GPU` entry is in the "Hacking" group, and `GPU=1` adds it:

```sh
docker compose build base zane
docker compose --profile gpu build zane_gpu
GPU=1 ruby benchmarks.rb Zane
```

Set `GPU=1` only on a machine with a GPU. Without one, the entry's tests are
recorded as failures, and `docs/gen.rb` refuses a results file that has any.

Its container receives `/dev/dri`, which AMD and Intel GPUs need. An NVIDIA GPU
needs the NVIDIA Container Toolkit and its own settings for the `zane_gpu`
service, which `docker-compose.yaml` does not have. The image leaves out Mesa's
software driver, so the suite never records CPU times as GPU times.

## C boundary and layouts

C supplies JSON through yyjson and Base64 through aklomp/base64, the libraries
C's own entry links (`std` has a `json` and an `encoding` package too, which the
port does not use). C also supplies mutable byte storage, string byte access,
decimal formatting, file input and timing. CSV::Parse reads its fields and Sort::Self sorts in Zane, with core's `parseFloat(start, count)` and `sort`; LogParser and Template::Regex match with `std`'s `regex` package. The `arena` package still links PCRE2 (the system `libpcre2-8`, as C does); only `test/codecs` uses it.
Foreign data handles own their allocations. `main` receives the foreign `Host`
capability as a parameter, and only `Host` reads files, observes clocks, prints, or exits; computation
bindings have no mutable global state.

Graph connectivity, maze cells, and calculator AST links use indices into
native containers. Bulk integer data whose range is bounded by the workload
size is stored as core's 32-bit `I32`: graph and maze adjacency, BWT
suffix positions and ranks, sort inputs (including the `qsort` copy for
`Sort::Self`), binary-tree arena nodes, and priority-queue entries. Loop
counters, scalar indices, checksums, hashes, RNG state, the hash maps'
values (the calculator stores 64-bit results there), and Life's
eight-entry neighbor lists (measured slower as `I32`, since every read
widens) use core's 64-bit `Int`.
Byte workloads use a C-backed byte buffer. These layouts affect memory and
speed.
The reference's `Hash::SHA256` is a custom small hash; this implementation
preserves it rather than substituting cryptographic SHA-256. The reference
priority queue's exact sift/tie ordering is retained for traversal checksums.

## Docker

```sh
docker compose build base zane
docker compose run --rm zane ./test.sh
TEST=1 ruby benchmarks.rb Zane
PROD=1 ruby benchmarks.rb Zane
```

The image pins CLI v0.36 with its SHA-256 and installs compiler v0.80.
The suite records both versions. Source-size measurements include bindings
and exclude everything under `lib/arena/vendor` and the GPU version.
`zane fetch` also downloads the GPU library, about 50 MB, which only the GPU
version links.

## Dependency

`lib/arena/vendor/yyjson.{c,h}` and `LICENSE` are from
[ibireme/yyjson](https://github.com/ibireme/yyjson), commit
`ebb8d7e5aaa51bea4edefb39ee73a235066b0023` (MIT).
`lib/arena/vendor/base64` is the library part of
[aklomp/base64](https://github.com/aklomp/base64), commit
`5d5074cb856b9a53fe64f04ddf47812a85f4fb5a` (BSD-2-Clause), unchanged except
for `lib/config.h`, which its Makefile generates: it enables the codecs C
builds. Its Makefile compiles each x86 codec with that codec's `-m` flag; the
`lib/arena/vendor/base64_*.c` wrappers do the same with a clang `target`
attribute, since `c.coda` has one set of flags per package.
Vendoring keeps the package's declarative C build self-contained.
