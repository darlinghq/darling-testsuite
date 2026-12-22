<!--
SPDX-FileCopyrightText: 2026 Darling Team
SPDX-License-Identifier: MPL-2.0
-->

# darling-testsuite

## Motivation/Goal

As contributors continue to implement macOS APIs into Darling, we need a way to verify that our macOS API implementation behaves the same way as Apple's official implementation.

The goal for this test suite is to provide a utility that can run test cases on both macOS and a third-party compatibility layer. In the long run, this test suite will be integrated into the CI/CD system that builds Darling.

## License

The two most common licenses in this project are `MIT-0` & `MPL-2.0`
* `MIT-0` (or MIT No Attribution) is mainly used for test cases or example code.
* `MPL-2.0` is usually for anything else that is not a test case or example code.

This project is [REUSE-compliant](https://reuse.software/).

## How To Build & Run

The test suite is built on macOS. You need:
* [CMake](https://cmake.org/) 3.29 or newer
* [Ninja](https://ninja-build.org/)
* Xcode or its command line tools

```
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64" -GNinja
ninja
DARLING_TESTSUITE_RESOURCE_PATH="$PWD/.." ninja test
```

`ninja test` runs the automated tests on the Mac. To get a copy that you can take to another system, such as [Darling](https://github.com/darlinghq/darling), install it into a directory:

```
cmake --install . --prefix install
```

The programs are in `install/darling-testsuite/testcase`. Some are in subdirectories for their [type of test case](CONTRIBUTING.md#types-of-test-cases). Run them from the `testcase` directory, so that they find their files in `../resource`. The CI workflow uploads `install/darling-testsuite` as the `darling-testsuite.tar.gz` artifact.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
