# Changes by 3Dtrees.earth

This fork of [potree/PotreeConverter](https://github.com/potree/PotreeConverter) carries small changes on top of
upstream branch `copc` at commit 4e6ebb0 ("Add COPC as optional output format (--format copc)", 22 Dec 2026).
Each change is a separate commit so it can be offered upstream on its own. PotreeConverter is BSD-2-Clause; the
vendored LASzip 3.5.0 is Apache-2.0 and unchanged.

## 1. Linux build fix (17816c8)

- What: removes the MSVC-only `__debugbreak()` calls in `Converter/src/VBuffer.cpp` and `Converter/src/indexer.cpp`.
  Bounds failures log and exit as before; the indexing scatter now checks the whole destination record before copying.
- Why: the `copc` branch did not compile with GCC on Linux.
- Tested: GCC 14.2, clean build without workarounds; a 250,000-point sample and a 23.5 M-point cloud converted with
  `--format copc`, every record identical to the input. Buffer faults were reviewed in code, not injected.

## 2. `--numthreads` (737b8ae)

- What: one positive integer, clamped to the hardware concurrency, that limits each worker pool (counting,
  distribution, writing, sampling, chunk loading, refinement, TBB on Unix). Invalid values are rejected before any
  output is written. Default unchanged. README documents that it limits each pool, not the whole process.
- Why: the pools size themselves from the host. On a 128-thread machine a conversion started up to 260 threads.
- Tested: 23.5 M points: peak threads 205 → 24, memory 7.1 GB → 1.7 GB, node layout and every record unchanged.
  667 M points: memory 80.4 GB → 17.5 GB. Eight invalid invocations rejected. Non-Unix pools not tested.

## 3. `--copc-leaf-points` (4f31fde)

- What: sets the COPC split threshold before sampling. Only valid with `--format copc`. Default stays 50,000.
- Why: COPC readers fetch one chunk per request; fewer, larger chunks need fewer requests.
- Tested: default and explicit 50,000 give identical files. At 400,000: 667 M points 57,359 → 5,545 chunks;
  23.5 M points 2,086 → 281 chunks and 10 % fewer bytes; every record identical; PDAL (readers.copc, readers.las),
  laspy and QGIS 3.40 read exact counts.

## Known upstream behaviour, not changed here

A node that is still too large after splitting goes through a refinement path that removes points with identical
XYZ. The converter warns but exits successfully: a 250,000-point test file with 120,000 points at one XYZ kept only
130,001 points at the default threshold (all kept at 400,000). Pipelines using this fork should compare point counts.

## Not tested

Windows and macOS builds, clouds larger than 667 M points, inputs with oversized WKT or array extra bytes.
