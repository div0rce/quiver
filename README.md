<p align="center"><img src="docs/readme/banner.svg" alt="Quiver" width="100%"></p>

**Dependency-free C++23 SIMD kernels for columnar analytics (compare, filter, gather, reduce, hash, unpack) behind one API, with scalar, AVX2, AVX-512, or NEON code selected at run time.**

[![CI](https://github.com/div0rce/quiver/actions/workflows/ci.yml/badge.svg)](https://github.com/div0rce/quiver/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/tag/div0rce/quiver?label=release&sort=semver)](https://github.com/div0rce/quiver/releases)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
![C++23](https://img.shields.io/badge/C%2B%2B-23-blue.svg)

[**Documentation**](https://div0rce.github.io/quiver/) ·
[**Install**](docs/guides/vendoring.md) ·
[**Benchmarks**](ledger/README.md) ·
[**Latest release**](https://github.com/div0rce/quiver/releases/latest)

Query engines, columnar stores, and dataframe libraries all need these primitives. The fast version
is different on every CPU, results can drift between instruction sets, and the compiler's
autovectorizer is a strong baseline that handwritten SIMD does not always beat. Quiver writes that
layer once per CPU, tests every backend against the scalar reference, and publishes every
measurement, including the ones it loses.

## How it works

<p align="center"><img src="docs/readme/how-it-works.svg" alt="Animated diagram, step by step: 1. Your code calls one function. 2. At startup, Quiver checks the CPU once. 3. Each call goes straight to that chip&#x27;s backend. 4. Every backend must match the scalar version. 5. Then it&#x27;s timed against the compiler&#x27;s own SIMD." width="720"></p>

## Highlights

All speedups are the dispatched backend versus **compiler-autovectorized code at the same
instruction set** (not versus plain scalar), from the committed [benchmark ledger](ledger/README.md).

- **Apple M2 (NEON):** 5.0 to 7.4x on bitmap-to-indices selection, 6.9 to 11.0x on sub-byte
  bit-unpack, 4.0 to 7.9x on float sum / min.
- **Intel i9-9900K (AVX2, Linux, bare metal):** 4.8 to 5.2x on selection, 2.6 to 3.2x on checked
  arithmetic, 2.3 to 3.2x on compare to bitmap.
- **Measured honestly.** Each benchmark runs in a fresh process in shuffled order with bootstrap 95%
  confidence intervals; entries with 5% or more variation are excluded. Where autovectorized code
  measured faster, Quiver routes to it and the losing numbers stay published.
- **Tested hard.** 17 CI jobs per pull request across GCC, Clang, MSVC, and Arm with
  ASan/UBSan/TSan; AVX-512 is correctness-tested under the Intel SDE emulator; 4.5 hours of fuzzing
  run nightly.

Two machines only. These are not cross-CPU claims, and no AVX-512 timing exists (no AVX-512
hardware has been measured).

```mermaid
flowchart TD
  API["Your code calls one API<br/>e.g. quiver::compare_bitmap(...)"] --> D{Runtime dispatch<br/>detects the CPU}
  D -->|baseline| S[scalar]
  D -->|x86| A2[AVX2]
  D -->|x86| A5[AVX-512]
  D -->|Arm| N[NEON]
```

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/speedup-dark.svg"><img src="docs/readme/speedup-light.svg" alt="Speedup over the compiler's autovectorized code on Apple M2 with NEON, from the benchmark ledger: 6.9 to 11.0x on sub-byte bit-unpack, 5.0 to 7.4x on select, 4.0 to 7.9x on float sum and min, smaller gains elsewhere, and rows where the compiler tied or won." width="560"></picture></p>

## Quick start: two files, one compile command

Grab `quiver.h` + `quiver.cpp` from the [latest release](https://github.com/div0rce/quiver/releases/latest)
(or generate them: `python3 tools/amalgamate/amalgamate.py --out-dir .`), then:

```cpp
// example.cpp
#include "quiver.h"
#include <cstdint>
#include <cstdio>
#include <span>
#include <vector>

int main() {
  const std::vector<std::int64_t> values = {5, 1, 9, 3, 7, 2};   // a tiny column

  // Which rows are > 4? (no validity argument needed when all rows are valid)
  std::vector<std::uint8_t> bits(quiver::bitmap_bytes(values.size()));
  const std::int64_t matched = quiver::compare_bitmap(
      quiver::CompareOp::kGt, quiver::batch_view(values), std::int64_t{4}, bits.data());

  // Keep those rows, packed together, then sum what survived.
  std::vector<std::int64_t> kept(values.size());
  const std::int64_t count = quiver::filter(quiver::batch_view(values),
                                            quiver::BitmapView{bits.data()}, kept.data());
  const auto sum = quiver::reduce_sum_wrap(std::span{kept}.first((size_t)count));

  std::printf("matched=%lld\nsum=%lld\n", (long long)matched, (long long)sum);
}
```

```sh
c++ -std=c++23 -O3 example.cpp quiver.cpp -o example
./example
```

Expected output:

```
matched=3
sum=21
```

No dependencies and no configuration. The same two files compile on x86 and Arm; the SIMD backend is
picked at run time. To build the library and its tests from source instead:

```sh
git clone https://github.com/div0rce/quiver && cd quiver
cmake --preset release && cmake --build --preset release -j
ctest --preset release
```

More complete programs live in [`examples/`](examples/), a zero-copy integration beneath Apache
Arrow (20M rows, verified against `arrow::compute`) lives in
[`quiver-arrow-example`](https://github.com/div0rce/quiver-arrow-example), and the
[vendoring guide](docs/guides/vendoring.md) covers `find_package`, `FetchContent`, and the drop-in.

## Status

- **Current release: [v0.8.0](https://github.com/div0rce/quiver/releases/latest)** (8 tagged
  releases). All ten operation groups run natively on scalar, AVX2, and NEON. AVX-512 is
  correctness-verified under Intel SDE only and has never been timed on real hardware. The public
  API is frozen (internal signature audit clean).
- **Not yet 1.0, and no known external users.** [ADOPTERS.md](ADOPTERS.md) is empty until
  independent adoption exists. Performance evidence covers two machines.
- **The release pipeline is live**: a tag runs the full gate plus the nightly suite (differential
  cross product, 4.5 h fuzz, MSan/LSan) and publishes the two-file drop-in with checksums and
  build provenance.
- **Road to v1.0 is evidence, not features**: register more benchmark machines (x86 AVX-512,
  more Arm), fill the cross-CPU record, run the release regression gates on at least 2 machines.
  The plan: [hardware coverage](docs/benchmarks/hardware-coverage-plan.md).

---

## What it replaces

Compare a column. Filter the rows that pass. Build a mask. Gather values. Sum a column. Hash a
batch of keys. Unpack bit-packed integers. Add two columns without silently overflowing.

These sound trivial; making them fast is not. Teams write the SSE version, then AVX2, then AVX-512,
then Arm NEON, chase the off-by-one in the tail loop, and find the results differ across machines.
Quiver does that layer once per CPU and hides it behind one plain call (the dispatch diagram above).

## The ten building blocks

| Operation | What it does |
|---|---|
| compare | Test a column against a value or range, into a bitmask or a list of matching row indices |
| filter | Keep the selected rows, packed together |
| select | Convert between the two ways to represent a selection (bitmask and index list) |
| mask | Combine, invert, and count validity or selection bitmasks |
| take / dict decode | Gather values at given indices, including dictionary-encoded columns |
| reduce | Sum, min, max, and a fused min/max/null-count summary over a column, honoring nulls |
| hash | Hash a batch of keys with a fixed, cross-platform hash |
| unpack | Expand bit-packed integers back to full width |
| arithmetic | Add, subtract, multiply columns with defined wrap-around |
| guarded arithmetic | The same, but reporting overflow or saturating instead of wrapping |

Integer and hash results are identical across CPUs. Floating-point sums follow one documented
reassociation policy, so a result is reproducible for a given version, CPU, and build.

## Measured evidence (two machines)

From the committed, reproducible benchmark ledger: dispatched backend versus the equal-ISA
autovectorized baseline, both shipped code. Apple M2 (NEON):

| Operation | Speedup |
|---|---|
| select: bitmap to indices | **5.0 to 7.4x** |
| sub-byte bit-unpack (w=1..7) | **6.9 to 11.0x** |
| float sum / float min | **4.0 to 7.9x** |
| checked / saturating arithmetic | **1.4 to 1.7x** |
| filter selected values | **1.6 to 1.8x** |
| narrow compare (i8/i16/i32) | **1.1 to 2.9x** |
| 64-bit compare bitmap, 8-byte arith, integer min | parity, on purpose¹ |

¹ Where the compiler's autovectorized code measured faster than handwritten NEON, Quiver routes to
it and says so. The losing measurements stay published.

Intel i9-9900K, Coffee Lake (AVX2, Ubuntu, bare metal, turbo off), run `20260805-f7b016f85d08`,
377 entries, zero CV rejections:

| Operation | Speedup (avx2 vs autovec-avx2) |
|---|---|
| select: bitmap to indices | **4.8 to 5.2x** |
| checked arithmetic | **2.6 to 3.2x** |
| compare to bitmap | **2.3 to 3.2x** |
| filter selected values | **2.5 to 2.8x** |
| saturating arithmetic, 8-byte mask/take | autovec wins or parity, published as measured¹ |

**Two machines. These are not universal cross-CPU claims.** The ledger methodology (fresh process
per repetition, CV gate, no unverifiable numbers) and every entry behind both tables are in
[`ledger/`](ledger/README.md). No AVX-512 timing exists yet. Registering an AVX-512 x86 or additional Arm machine is the single
most valuable contribution; see [contributing](CONTRIBUTING.md).

## Support matrix

Three different claims, kept distinct: *compiles*, *correctness-tested*, and *performance-measured*.

| Platform | Scalar | AVX2 | AVX-512 | NEON | Performance evidence |
|---|---|---|---|---|---|
| Linux x86-64 | tested | tested | tested (Intel SDE emulator) | n/a | **i9-9900K AVX2 ledger** |
| macOS ARM64 | tested | n/a | n/a | tested | **Apple M2 ledger** |
| Linux ARM64 | tested | n/a | n/a | tested | pending |
| Windows x86-64 | tested² | tested² | compiles only² | n/a | pending |

² MSVC builds and passes the **full** test suite with **no exclusions** (128/128) on scalar and
AVX2, sanitizers excepted: `QUIVER_SANITIZE` is unsupported on MSVC, so ASan/UBSan/TSan run on
tier-1 toolchains only. The Windows AVX-512 backend compiles but has never been executed: the verification
machine has no AVX-512 and the Intel SDE legs are Linux-only. Windows stays labelled toolchain
tier-2: Charter §8.1 gates tier-1 promotion on demonstrated demand, and tier-1 promises are made
only for GCC/Clang. No Windows performance evidence exists; the committed x86 ledger entries (intel-coffee-lake) are
from Linux.

## Why Quiver (and when not)

| Need | Quiver | Full engine (DuckDB, ClickHouse) | General SIMD library |
|---|---|---|---|
| Analytical kernels, ready made | yes | yes (internal) | you implement them |
| SQL / planner / storage | no, by design | yes | no |
| Runtime ISA dispatch | yes | usually internal | varies |
| Dependency-free two-file drop-in | yes | no | varies |
| Public reproducible benchmark ledger | yes | rarely standalone | usually no |

Already on DuckDB, Arrow, Velox, or ClickHouse? You probably do not need Quiver; they live one
layer up. Building your own engine, store, or dataframe layer and want only the fast primitives?
That is the gap. No performance comparison against those systems is claimed anywhere: they were
not measured.

**Not for you if** you need a database, GPU/distributed/streaming execution, or a general
vector-math toolkit. Quiver is a fixed, closed set of analytical operations.

## Documentation and background

- [Documentation site](https://div0rce.github.io/quiver/): install, quickstart, API reference,
  performance record
- [Performance ledger](ledger/README.md) and the [benchmark methodology](docs/benchmarks/methodology.md)
- [Contributing](CONTRIBUTING.md), including the two highest-value contributions: hardware
  benchmark submissions and package-manager ports
- Project internals: [Design Charter](docs/design/DESIGN_CHARTER.md) ·
  [Engineering PRD](docs/prd/README.md) · [ADRs](docs/adr/README.md) ·
  [status report](docs/releases/final-implementation-report.md)

## License

[Apache-2.0](LICENSE).

---

Built by Moustafa Nasr · [github.com/div0rce](https://github.com/div0rce) · [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
