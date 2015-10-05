# Introduction

Agency is a C++ template library for parallel programs based on a modular abstraction of execution. Agency allows you to build parallel algorithms using programming primitives that, while low-level, remain portable across different platforms.

This document describes how to develop parallel algorithms with Agency. The tutorial is intended to be accessible, even if you have limited C++ or parallel programming experience.

# Prerequisites

Agency is compatible with recent, C++11 or later compilers.

## Simple Example

Let's compile a simple program with Agency to ensure that all prerequisites are satisfied. Save the following source code to a file named `version.cpp`.

    #include <agency/version.hpp>
    #include <iostream>

    int main()
    {
      int major = AGENCY_MAJOR_VERSION;
      int minor = AGENCY_MINOR_VERSION;

      std::cout << "Agency v" << major << "." << minor << std::endl;

      return 0;
    }

Now compile `version.cpp` with `g++`. If Agency is in the current directory, the following commands should work:

    $ ls
    agency version.cpp
    $ g++ -std=c++11 -I. version.cpp -o version
    $ ./version
    Agency v0.0

If the top-level `agency` directory is placed somewhere else, use the `-I` option to tell `g++` where to look. For example, if `agency` was placed in `~/include` then the following command should be used.

    $ g++ -std=c++11 -I ~/include version.cpp -o version

Agency may also be compiled with `nvcc` to create programs which may execute on GPUs. In this case, a `.cu` file extension should be used:

    $ nvcc -std=c++11 -I. version.cu -o version

Or we can tell `nvcc` to treat the `.cpp` file as a CUDA language source file:

    $ nvcc -std=c++11 -I. -x cu version.cpp -o version

Other C++11 compilers, such as `clang` and `icc`, are also known to work with Agency.

# Execution Agents

TODO - discuss how to create agents with `bulk_invoke` et al.

## Execution Policies

TODO - execution policies describe agent ordering guarantees
