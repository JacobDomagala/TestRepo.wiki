### What is trace-only mode 
Trace-only mode is lightweight library which includes the subset of VT-runtime that allows to generate trace files for application that uses MPI calls. 


Following examples will show how to generate vt-trace target and then how to use it.

***

### 1. Build vt with trace-only target:

Depending on how you build VT, you can either set enviorment variable 'VT_BUILD_TRACE_ONLY':
> export VT_BUILD_TRACE_ONLY=1
> /vt/ci/build_cpp.sh /vt /build

or add CMake flag 'vt_trace_only':
> cmake -Dvt_trace_only=1


This will generate tv-trace target alongside the regular vt-runtime CMake tagret.

***
### 2. Example usage: 
#### 2.1 CMake
Next step is to setup CMake. First you need to find the `vt` project, and load its settings:
```cmake 
find_package(vt REQUIRED)
```

Then you have to link `vt-trace` library with your target:
```cmake 
target_link_libraries(${target_name} PUBLIC vt::vt-trace)
```

Example CMake:
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

project(my_target)

find_package(vt REQUIRED)

add_executable(
  my_target
  ${CMAKE_CURRENT_SOURCE_DIR}/src/sample.h 
  ${CMAKE_CURRENT_SOURCE_DIR}/src/sample.cc
)

target_link_libraries(my_target PUBLIC vt::vt-trace)
```



#### 2.2 Source code


Example source code:
```c
#include <mpi.h>
#include "vt/trace/trace_lite.h"

void doWork(MPI_Comm comm) {
  // Find out rank, size
  int world_rank;
  MPI_Comm_rank(comm, &world_rank);
  int world_size;
  MPI_Comm_size(comm, &world_size);

  int number;
  if (world_rank == 0) {
    number = -1;
    MPI_Send(&number, 1, MPI_INT, 1, 0, comm);
  } else if (world_rank == 1) {
    MPI_Recv(&number, 1, MPI_INT, 0, 0, comm, MPI_STATUS_IGNORE);
  }
}

int main(int argc, char** argv) {
  MPI_Init(&argc, &argv);

  ::vt::trace::TraceLite myTrace("TestApp");

  myTrace.initializeStandalone(MPI_COMM_WORLD);

  doWork(MPI_COMM_WORLD);

  myTrace.flushTracesFile();
  myTrace.finalizeStandalone();

  MPI_Finalize();
}
```