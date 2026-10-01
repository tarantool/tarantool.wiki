**[Developer Guidelines ↗](https://www.tarantool.io/en/doc/latest/dev_guide/guidelines_index/)**
* [C coding guidelines ↗](https://www.tarantool.io/en/doc/latest/dev_guide/c_style_guide/)
  * [Code review checklist](Code-review-procedure)
  * [Identifiers in Tarantool](identifiers-in-Tarantool)
  * [Identifiers in Tarantool SQL](identifiers-in-Tarantool-SQL)
* [Lua coding guidelines ↗](https://www.tarantool.io/en/doc/latest/dev_guide/lua_style_guide/)
* [Python coding guidelines ↗](https://www.tarantool.io/en/doc/latest/dev_guide/python_style_guide/)
* [Maintainer's guide](Maintainer's-guide)
* [Debugging](Debugging)

**Architecture**
* [[Server architecture]]
* [R tree index quick start and usage](R-tree-index-quick-start-and-usage)
* LuaJIT
  * [LuaJIT guide](LuaJIT-guide)
  * [LuaJIT Wiki](Old-LuaJIT-Wiki)
    * [Bytecode](LuaJIT-Bytecodes)
    * [IR](LuaJIT-SSA-IR)
    * [GC](LuaJIT-3.0-new-Garbage-Collector)
    * [NYI](LuaJIT-Not-Yet-Implemented)
    * [Optimizations](LuaJIT-Optimizations)
    * [Allocation Sinking Optimization](LuaJIT-Allocation-Sinking-Optimization)
    * [Function inlining Optimization](LuaJIT-function-inlining)
    * [EBNF](The-Complete-Syntax-of-LuaJIT)
  * [LuaJIT backporting guidelines](LuaJIT-backporting-guidelines)
  * [Vanilla LuaJIT sync status](Vanilla-LuaJIT-sync-status)
* Vinyl
  * [Vinyl Architecture](Vinyl-Architecture)
  * [Vinyl Disk Layout](Vinyl-Disk-Layout)
  * [Vinyl math](Vinyl-math)
  * Vinyl Cookbook
    * Bullet1
* [SQL](SQL)
  * [SQL performance benchmarks](SQL-performance-benchmarks)
  * [DDL internals](SQL%3A-DDL)
  * [ON CONFLICT clause for INSERT, UPDATE statements](SQL%3A-ON-CONFLICT-clause-for-INSERT,-UPDATE-statements)
  * [VDBE assembler](SQL%3A-VDBE-assembler)
  * [Constraints checks order](SQL%3A-constraints-checks-order)
  * [SQL types comparison](SQL-types-comparison)
  * [SQL/Lua consistent types specification](SQL-Lua-Consistent-Type-Specification)
* Appserver modules
  * [Datetime-internals](Datetime-internals)
  * [Datetime‐RFC](Datetime‐RFC)
* Testing
  * [qsync testing plan](qsync-testing-plan)
  * [What's wrong with tarantool tests?](What's-wrong-with-tarantool-tests%3F)
  * [Update regression tests](Update-regression-tests)
  * [Error injections](Error-injections)
* Performance
  * [Benchmarking](Benchmarking)
  * [Full performance info](https://github.com/tarantool/tarantool/wiki/Full-performance-info)
  * [performance research](performance-research)
  * [Selecting Datetime MessagePack serialization schema](Selecting-Datetime-MessagePack-serialization-schema)
* [Privileges and Access control](https://github.com/tarantool/tarantool/wiki/Privileges-and-Access-Control-explained)

**How To ...?**
* [... configure build system](Build-options)
* [... add new fuzzers](Fuzzing)
* [... build RPM or Deb package using packpack](PackPack)
* [... calculate memory size](Memory-size-calculation)
* [... debug core dump of stripped tarantool](How-to-debug-core-dump-of-stripped-tarantool)
* [... debug core from different OS](How-to-debug-core-from-different-OS)
* [... debug fuzzer](How-To-Debug-Fuzzer-(ASAN-enabled-executable))
* [... generate new bootstrap snapshot](How-to-generate-new-bootstrap-snapshot)
* [... use Address Sanitizer](Address-Sanitizer)
* [... collect a coredump](How-to-collect-a-coredump)
* [... generate luacov report for builtin module](How-to-generate-Lua-coverage-report-for-built-in-module%3F)
* [... verify modified lua files via luacheck](https://github.com/tarantool/tarantool/wiki/How-to-verify-all-modified-lua-files-via-luachecks%3F)
* [... verify Lua files in third_party?](How-to-verify-Lua-file-in-third_party--directory%3F)
* [... rerun failed jobs](https://github.com/tarantool/tarantool/wiki/Rerunning-failed-jobs)
* [... update a third party repository](https://github.com/tarantool/tarantool/wiki/How-to-update-a-third-party-repository-when-it-is-used-as-a-submodule)
* [... run FreeBSD in QEMU](https://github.com/tarantool/tarantool/wiki/How-to-run-FreeBSD-in-QEMU)

**[Recipes](Recipes)**
* [General](Recipes-General)
* [Lua](Recipes-Lua)
* [Fibers](Recipes-Fibers)
* [I/O](Recipes-IO)
* [Web](Recipes-Web)
* [Modules](Recipes-Modules)

**[Upgrade instructions](Upgrade-instructions)**
* [Fix wrong decimal indexing after upgrade to 2.10.1](Fix-wrong-order-of-decimals-and-doubles-in-indices)
* [Caveats when upgrading a cluster on Tarantool 1.6](Caveats-when-upgrading-from-tarantool-1.6)
* [Fix illegal field type in a space format when upgrading to 2.10.4](Fix-illegal-field-type-in-a-space-format-when-upgrading-to-2.10.4)

**Useful links**
* [Resources](Resources)
* [GSoC](GSoC)
  * [[GSoC 2021 ideas]]
  * [Final reports (2021)](GSoC#final-reports-2021)
  * [[GSoC 2022 ideas]]
  * [Tarantool Summer of Code (TSoC) 2022](TSoC)
  * [TSoC 2022 ideas](Tarantool-Summer-of-Code-2022-ideas)

**[Old discussions](Old-discussions)**

**[Personal pages](Personal-pages)**