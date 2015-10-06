# Introduction

Agency is a C++ template library for parallel programs based on a modular abstraction of execution. Agency allows you to build parallel algorithms using programming primitives that, while low-level, remain portable across different platforms.

This document describes how to develop parallel algorithms with Agency. The tutorial is intended to be accessible, even if you have limited C++ or parallel programming experience.

## Prerequisites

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

Or we can also tell `nvcc` to treat the `.cpp` file as a CUDA language source file:

    $ nvcc -std=c++11 -I. -x cu version.cpp -o version

Other C++11 compilers, such as `clang` and `icc`, are also known to work with Agency.

# Execution Agents

When programming algorithms with Agency, you create groups of __execution agents__ and have them execute tasks. In Agency, an execution agent is a stand-in for some underlying physical thing -- maybe a thread, a SIMD lane, or a process -- which actually executes our task of interest. Programming algorithms in terms of execution agents instead of something really specific -- like threads -- makes our programs portable across different kinds of hardware platforms.

## Hello World

In Agency, a task is simply any function whose first parameter is some type of execution agent:

    void hello(agency::sequential_agent& self)
    {
      std::cout << "Hello, world from agent " << self.index() << std::endl;
    }

The type of execution agent this `hello()` task requires is a `sequential_agent`. This type of agent executes our task *sequentially*, that is, in order with the other `sequential_agent`s in its group. The reason we create agents in groups is so that we can coordinate their efforts. Imposing the structure of a group onto our collections of agents makes it easier for us to reason about their behavior, and also makes it easier for Agency to map the agents onto the underlying system.

### `bulk_invoke`

Now we know how to define a task, how do we actually create execution agents to execute it? That's the job of functions like `bulk_invoke`. The following line of code calls `bulk_invoke()` to create a group of ten `sequential_agent`s which execute the `hello()` task in bulk:

    agency::bulk_invoke(agency::seq(10), hello);

Try it yourself! Compile and execute the [`hello_world.cpp` example program](https://github.com/jaredhoberock/agency/blob/master/examples/hello_world.cpp) found in Agency's [`examples`](https://github.com/jaredhoberock/agency/tree/master/examples) directory:

    $ g++ -std=c++11 -I. examples/hello_world.cpp -o hello_world
    $ ./hello_world 
    Hello, world from agent 0
    Hello, world from agent 1
    Hello, world from agent 2
    Hello, world from agent 3
    Hello, world from agent 4
    Hello, world from agent 5
    Hello, world from agent 6
    Hello, world from agent 7
    Hello, world from agent 8
    Hello, world from agent 9

You can see that the `hello()` task was invoked ten times -- once for each `sequential_agent` in the group we created with `bulk_invoke()`.

### Lambda Functions

If you've programmed with C++ recently, you know that __lambda functions__ are a nice way to define little functions like `hello()` inline, at their point of use, without having to stick them in some faraway place in the code. Lambdas are nice when the function you want to call will only be called once -- just like in our hello world program. Instead of defining a named function `hello()`, we could have used a lambda with `bulk_invoke()` directly:

    agency::bulk_invoke(agency::seq(10), [](agency::sequential_agent& self)
    {
      std::cout << "Hello world from agent " << self.index() << std::endl;
    });

You can read more about C++ lambda functions on [Wikipedia](https://en.wikipedia.org/wiki/Anonymous_function#C.2B.2B_.28since_C.2B.2B11.29).

Of course, Agency is fully interoperable with lambdas -- here's a [complete Agency hello world program](https://github.com/jaredhoberock/agency/blob/master/examples/hello_lambda.cpp) which uses a lambda function to define our task instead of a named function like `hello()`:

```
#include <agency/execution_policy.hpp>
#include <iostream>

int main()
{
  // create 10 sequential_agents to greet us in bulk
  agency::bulk_invoke(agency::seq(10), [](agency::sequential_agent& self)
  {
    std::cout << "Hello, world from agent " << self.index() << std::endl;
  });

  return 0;
}
```

For the rest of the guide, we'll stick to using lambdas.

## Execution Policies

TODO - execution policies describe agent ordering guarantees