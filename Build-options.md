## Tarantool build options

### CMake options

**-G** - CMake is a build system generator that have support of a different build systems. Tarantool supports two of them: "Make" (`Unix Makefiles`) and "Ninja" (`Ninja`). Option `-G` allows specifying a target build system on generation stage.

How building Tarantool may look like:

```sh
$ cmake -S . -B build -G Ninja
$ cmake --build build
$ cmake --build build --clean-first
$ cmake --build build --target test
```

**CMAKE_C_COMPILER** - Set a path to a C compiler.

**CMAKE_CXX_COMPILER** - Set a path to a C++ compiler.

**CMAKE_C_FLAGS** - Set flags for C compiler.

**CMAKE_CXX_FLAGS** - Set flags for C++ compiler.

**CMAKE_BUILD_TYPE** - Choose the type of build, options are:

- `None`
- `Debug` - a build type mostly used in development, only this type enables error injections in regression tests.
- `Release`
- `RelWithDebInfo`
- `MinSizeRel`

<!--
TODO: **CMAKE_BUILD_PARALLEL_LEVEL** environment variable

commit 36b4b80cbdcf55f5ffdbcea0097c4dc315638c50
"ci: introduce GitHub action for environment setup"
    
commit e5c739239c1928e1f47fa185040dbab3cd9f4822
"build: configure parallel jobs"
-->

## Tarantool-specific build options

### Use bundled or system library

**BUNDLED_LIBCURL_USE_ARES** - Build curl with bundled c-ares.

**ENABLE_BUNDLED_ZSTD** - Enable building of the bundled zstd.

**ENABLE_BUNDLED_LIBCURL** - Enable building of the bundled libcurl.

**BUNDLED_LIBCURL_USE_NGHTTP2** - Build curl with bundled nghttp2.

**ENABLE_BUNDLED_LIBEIO** - Enable building of the bundled libeio.

**ENABLE_BUNDLED_MSGPUCK** - Enable building of the bundled MsgPuck.

**ENABLE_BUNDLED_LIBYAML** - Enable building of the bundled libyaml.

**ENABLE_BUNDLED_LIBUNWIND** - Bundled libunwind will be built.

### Related to testing and static analysis

**ENABLE_FUZZER** - Enable fuzzing testing. See also description of option
**OSS_FUZZ** and [article](https://github.com/tarantool/tarantool/wiki/Fuzzing) about fuzzing testing in Tarantool.

**OSS_FUZZ** - Set this option to use flags by oss-fuzz. See details in commit [github-ci: add workflow to run fuzzing testing](https://github.com/tarantool/tarantool/commit/cc456a425c3305c9fab74aed3fc5c7f5a1caa3f4)

**ENABLE_GCOV** - Enable integration with `gcov`, a code coverage program.

**ENABLE_GPROF** - Enable integration with `gprof`, a performance analyzing tool.

**ENABLE_VALGRIND** - Enable integration with Valgrind, a memory analyzing
tool. In general, Valgrind doesn't require any integration. However, in Tarantool
we use custom memory allocators and "integration" means enabling instrumentation
in source code that helps Valgrind understand where memory allocated and where it was freed.

**ENABLE_ASAN** - Enable AddressSanitizer, a fast memory error detector based on compiler instrumentation.
Pay attention, that option requires a compiler with AddressSanitizer support.

**ENABLE_UB_SANITIZER** - Make the compiler generate runtime code to perform undefined behavior checks.
Note that some UB sanitations are not enabled, see commit ["cmake: split UB sanitations into
separate flags"](https://github.com/tarantool/tarantool/commit/5115d9f3e0a0c5eb5abb767969eb89a1a51a7f8c).

**ENABLE_WERROR** - Make all compiler warnings into errors.

### Enable or disable functionality

**WITH_NOTIFY_SOCKET** - Enable notifications on `NOTIFY_SOCKET`. See details in commit ["Enable support for NOTIFY_SOCKET in envs without systemd"](https://github.com/tarantool/tarantool/commit/1e509dde3c85052f3118e099925645c959a2d185).

**LUAJIT_ENABLE_GC64** - Use 64-bit GC objects by default.

**ENABLE_SSE2** - Enable compile-time SSE2 support.

**ENABLE_AVX** - Enable compile-time AVX support.

**ENABLE_BACKTRACE** - Enable output of fiber backtrace information in `fiber.info()` command.

**ENABLE_DOC** - Unused.

**ENABLE_DIST** - Enable install of init scripts and `tarantoolctl`.

**ENABLE_LTO** - Manage LTO (Link-Time-Optimization) and IPO (Inter-Procedural-Optimization).