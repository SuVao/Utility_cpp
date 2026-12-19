# C++ Timer Utilities

A small repository containing two versions of a timer utility, separated by C++ language standard:

- `Timer_Bench_C++98/`
- `Timer_Bench_C++11/`

Each version has its own header, implementation, entry point, and Makefile. The purpose of the repository is to compare and maintain a simple timing abstraction in two C++ language environments.

## Build

Build either version from its own directory:

```bash
cd Timer_Bench_C++11
make
```

Or:

```bash
cd Timer_Bench_C++98
make
```

Check the local Makefile for the executable name and compiler flags.

## Structure

Each version follows the same basic layout:

```text
Timer_Bench_*/
├── inc/
│   └── Timer.hpp
├── src/
│   ├── Timer.cpp
│   └── main.cpp
└── Makefile
```

## Notes

The repository contains the implementations, not a published benchmark study. No performance conclusions should be drawn without running repeatable tests on the same machine and recording the results.
