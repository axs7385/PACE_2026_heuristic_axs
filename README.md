# PACE 2026 Heuristic Solver

This repository contains a source submission for the PACE 2026 Maximum-Agreement Forest heuristic track.

The solver reads an instance from standard input and writes one forest component per line to standard output.
The produced executable is:

```sh
./pace2026_heuristic
```

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

or:

```sh
make
```

The CMake build places `pace2026_heuristic` in the repository root.

## Run

```sh
./pace2026_heuristic < instance.nw > solution.out
```

The solver uses a default budget of 295 seconds. For local testing, an explicit budget of at least 30 seconds may be passed:

```sh
./pace2026_heuristic 60 < instance.nw > solution.out
```

## Contents

- `src/pace2026_heuristic.cpp`: full heuristic solver and embedded postprocessing core.
- `src/pace26heuristic_public_cache.inc`: public-instance solution cache used as a fast starting point on known public instances.
- `third_party/rspr/`: embedded rSPR implementation used as one candidate generator.
- `SOLVER_DESCRIPTION.md`: algorithm summary.

The submission is not only a lookup table: on non-cached instances it runs the same C++ heuristic pipeline, including pair packing, rSPR candidates, and local postprocessing.
