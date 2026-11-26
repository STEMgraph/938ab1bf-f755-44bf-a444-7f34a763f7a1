<!---
{
  "id": "938ab1bf-f755-44bf-a444-7f34a763f7a1",
  "teaches": "CMake: Libraries, Usage Requirements and Shared Libraries",
  "depends_on": [
    "a23aa456-d465-4860-b955-676181a511ba",
    "ba108c71-19c6-4063-b813-fdbbe0b5d775",
    "6acc08b3-b4b8-402c-931b-26d29d81c063"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-11-26",
  "keywords": [
    "CMake",
    "add_library",
    "target_link_libraries",
    "target_include_directories",
    "PUBLIC",
    "PRIVATE",
    "usage requirements",
    "BUILD_SHARED_LIBS",
    "ALIAS target",
    "RPATH",
    "install",
    "g++"
  ]
}
--->

# CMake: Libraries, Usage Requirements and Shared Libraries

> In this exercise you build a project from two libraries and an executable, see how `PUBLIC` and `PRIVATE` decide which include directories and libraries travel along to the targets that use a library, switch the same sources from static to shared libraries, and make an installed program find its shared libraries again. No `sudo` is required.

## Introduction

In modern CMake a library is a **target** with properties, not just a file name. When you write `target_link_libraries(app PRIVATE report)`, CMake does more than add `-lreport` to the link line: it also passes on everything that `report` declared as necessary for its **users**, for example the directory with its public headers. These settings are called **usage requirements**, and the keywords say who needs them:

* `PRIVATE`: only the target itself needs it (an implementation detail).
* `PUBLIC`: the target needs it, and so does everyone who links to it.
* `INTERFACE`: only the users need it, the target itself does not (typical for header-only libraries).

The same sources become a static library (`.a`) or a shared library (`.so`) depending on one keyword, or, if you leave the keyword out, on the variable `BUILD_SHARED_LIBS`. Shared libraries have to be found at run time; the previous exercises on shared objects showed `rpath` and `$ORIGIN`, and here you see what CMake does with them.

Two libraries and the application are arranged in one directory tree with a `CMakeLists.txt` per directory, which are connected by `add_subdirectory`. You need `cmake`, `make` and `g++`; the previous exercises on static libraries and subdirectories with CMake are a good preparation.

### 1.1) Further Readings and Other Sources

* [CMake documentation: target_link_libraries](https://cmake.org/cmake/help/latest/command/target_link_libraries.html)
* [CMake documentation: target_include_directories](https://cmake.org/cmake/help/latest/command/target_include_directories.html)
* [CMake documentation: BUILD_SHARED_LIBS](https://cmake.org/cmake/help/latest/variable/BUILD_SHARED_LIBS.html)
* [CMake documentation: Build specification and usage requirements](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html#target-usage-requirements)
* [STEMgraph: Linking a Self-Written Static Library Using CMake](https://github.com/STEMgraph/a23aa456-d465-4860-b955-676181a511ba)
* [STEMgraph: C Libraries: Building and Loading a Shared Object Without Root](https://github.com/STEMgraph/6acc08b3-b4b8-402c-931b-26d29d81c063)

## Tasks

### Task 1: Two libraries and an application

```bash
mkdir -p ~/cmake-libs && cd ~/cmake-libs
mkdir -p geometry/include/geometry geometry/src report/include/report report/src app
```

The library `geometry` computes the area of a circle. Its public header is in `include/`, a private header with the constant `pi` is in `src/` and not meant for anyone else:

```c++
// file: geometry/include/geometry/circle.hpp
#pragma once

namespace geometry {

double circle_area(double radius);

}  // namespace geometry
```

```c++
// file: geometry/src/pi.hpp
#pragma once

// Private header: only the library itself includes it.
namespace geometry::detail {
constexpr double pi = 3.14159265358979323846;
}
```

```c++
// file: geometry/src/circle.cpp
#include "geometry/circle.hpp"
#include "pi.hpp"

namespace geometry {

double circle_area(double radius) {
    return detail::pi * radius * radius;
}

}  // namespace geometry
```

The library `report` builds on `geometry`. Note that its **public header includes a header of `geometry`**, so a user of `report` needs the include directory of `geometry` as well:

```c++
// file: report/include/report/report.hpp
#pragma once

#include <string>

#include "geometry/circle.hpp"  // part of the interface of report

namespace report {

std::string describe_circle(double radius);

}  // namespace report
```

```c++
// file: report/src/report.cpp
#include "report/report.hpp"

#include <sstream>

namespace report {

std::string describe_circle(double radius) {
    std::ostringstream out;
    out << "circle with radius " << radius
        << " has the area " << geometry::circle_area(radius);
    return out.str();
}

}  // namespace report
```

The application uses both:

```c++
// file: app/main.cpp
#include <iostream>

#include "geometry/circle.hpp"
#include "report/report.hpp"

int main() {
    std::cout << report::describe_circle(2.0) << std::endl;
    std::cout << "direct call: " << geometry::circle_area(1.0) << std::endl;
}
```

Now the build description, one file per directory. The library `geometry`:

```cmake
# file: geometry/CMakeLists.txt
add_library(geometry src/circle.cpp)
add_library(geometry::geometry ALIAS geometry)

target_include_directories(geometry
    PUBLIC  include
    PRIVATE src)
```

The library `report`:

```cmake
# file: report/CMakeLists.txt
add_library(report src/report.cpp)
add_library(report::report ALIAS report)

target_include_directories(report PUBLIC include)
target_link_libraries(report PUBLIC geometry::geometry)
```

The application:

```cmake
# file: app/CMakeLists.txt
add_executable(app main.cpp)
target_link_libraries(app PRIVATE report::report)
```

And the top level, which only connects the three directories:

```cmake
# file: CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(LibraryDemo VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(geometry)
add_subdirectory(report)
add_subdirectory(app)
```

Configure, build and run, then look for the libraries that were built:

```bash
cmake -S . -B build
cmake --build build
./build/app/app
find build -name "*.a" -o -name "*.so"
```

Without a keyword, `add_library` builds a **static** library (the default of `BUILD_SHARED_LIBS` is off), so you find `libgeometry.a` and `libreport.a`. The two lines in `geometry/CMakeLists.txt` and `report/CMakeLists.txt` that start with `add_library(... ALIAS ...)` create a second name with a namespace, `geometry::geometry` and `report::report`. We use these names in `target_link_libraries`, the same as for libraries that come from a package (compare the exercise on `find_package`).

### Task 2: PRIVATE include directories

`app` includes `geometry/circle.hpp` without ever mentioning the directory `geometry/include`. That works because `geometry` declares `include` as `PUBLIC`, and `report` links `geometry` as `PUBLIC`, so the directory travels from `geometry` over `report` to `app`. The directory `geometry/src` is `PRIVATE`. Prove it: add `#include "pi.hpp"` to `app/main.cpp` and build.

```bash
cmake --build build
```

The compiler reports `fatal error: pi.hpp: No such file or directory`: the private directory was not passed on. Remove the line again. Which include directory does `geometry` itself use to find its own `circle.hpp` and `pi.hpp`?

### Task 3: PRIVATE and PUBLIC linking

In `report/CMakeLists.txt` change the line `target_link_libraries(report PUBLIC geometry::geometry)` to `PRIVATE` and build again:

```bash
cmake --build build
```

This time the compile of `app/main.cpp` fails with `fatal error: geometry/circle.hpp: No such file or directory`. The header of `report` includes a header of `geometry`, so `geometry` is part of the interface of `report` and has to be `PUBLIC`. Use `PRIVATE` when the dependency is only used in the `.cpp` files, then the users of `report` are neither forced to know the directory nor to link the library. Change it back to `PUBLIC` and verify that the build works again.

Next, a typo. In `app/CMakeLists.txt` replace `report::report` with `report::reprot` and run `cmake -S . -B build-typo`. CMake stops with `Target "app" links to target "report::reprot" but the target was not found.` Now try `reprot` without the namespace. CMake accepts this, treats it as the name of a plain library file, and the error only appears when you build. This is one more reason for namespaced names. Undo the change.

### Task 4: The same sources as shared libraries

```bash
cmake -S . -B build-shared -DBUILD_SHARED_LIBS=ON
cmake --build build-shared
find build-shared -name "*.so"
./build-shared/app/app
ldd build-shared/app/app | grep -E "geometry|report"
readelf -d build-shared/app/app | grep -E "RPATH|RUNPATH"
nm -DC build-shared/geometry/libgeometry.so | grep " T "
```

Not one line of `CMakeLists.txt` changed, but now you have `libgeometry.so` and `libreport.so`. `ldd` finds both, because CMake wrote a `RUNPATH` with the absolute paths of the build directories into the executable. The `nm` call lists the symbols that `libgeometry.so` exports. If you write `add_library(geometry STATIC src/circle.cpp)`, the keyword wins over `BUILD_SHARED_LIBS`: that library stays static while `report` becomes shared.

### Task 5: Install, and the RPATH that disappears

An executable that only runs from the build tree is not much use. Add the following lines at the end of the top-level `CMakeLists.txt`:

```cmake
include(GNUInstallDirs)
install(TARGETS geometry report app)
```

Install the shared build into a directory of your own, and run the installed program:

```bash
cmake -S . -B build-shared
cmake --build build-shared
cmake --install build-shared --prefix "$PWD/stage"
ls stage stage/bin stage/lib
./stage/bin/app
ldd stage/bin/app | grep -E "geometry|report"
```

The program does not start: `error while loading shared libraries: libreport.so: cannot open shared object file`. When installing, CMake removes the `RUNPATH` that pointed into the build tree (the install output says `Set runtime path of ... to ""`), because the build directory may not exist at the target machine. Tell the installed program where to look, relative to its own location, with `$ORIGIN`. Insert this line in the top-level `CMakeLists.txt` **before** the three `add_subdirectory` calls:

```cmake
# Where the installed program and libraries look for shared libraries.
set(CMAKE_INSTALL_RPATH "$ORIGIN/../lib;$ORIGIN")
```

```bash
cmake -S . -B build-shared
cmake --build build-shared
cmake --install build-shared --prefix "$PWD/stage2"
./stage2/bin/app
readelf -d stage2/bin/app | grep -E "RPATH|RUNPATH"
mv stage2 /tmp/stage2-moved && /tmp/stage2-moved/bin/app
rm -r /tmp/stage2-moved
```

The program now runs from the installed location, and still after you move the whole directory, because `$ORIGIN` stands for the directory of the executable. (`libreport.so` needs the `$ORIGIN` entry to find `libgeometry.so`, which lies next to it.) The same mechanism was done by hand with `-Wl,-rpath` in the shared-object exercise. Finally clean up with `rm -r build build-* stage stage2`.

## Questions

* What is a usage requirement, and which three keywords decide who receives it?
* Why can `app` include `geometry/circle.hpp` without naming the directory, and why can it not include `pi.hpp`?
* When must a dependency of a library be `PUBLIC`, and when is `PRIVATE` enough?
* Which setting decides whether `add_library(name sources)` builds `.a` or `.so`, and how do you override it for a single library?
* What does an `ALIAS` target with `::` in its name give you compared to a plain library name?
* Why does CMake remove the build `RUNPATH` on installation, and what does `$ORIGIN` in `CMAKE_INSTALL_RPATH` do?
* Which command shows you that an executable cannot find a shared library, and which one shows the stored search path?

## Advice

Write every library with `target_include_directories` and `target_link_libraries` and always say `PUBLIC`, `PRIVATE` or `INTERFACE`. Do not use the global `include_directories` or `link_libraries`, they hide the dependencies between your targets. Start with `PRIVATE` and only promote a dependency to `PUBLIC` when the compiler shows you that a header of your library needs it. Give libraries an alias with a namespace, and leave the decision static or shared to the person who builds the project (`BUILD_SHARED_LIBS`), unless your library only makes sense in one form.
