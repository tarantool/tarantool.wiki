# Home

**WARNING: Tarantool's developers disclaimer: This wiki page is a slightly modified copy of the missing LuaJIT wiki page taken from [web archive](http://web.archive.org/web/20220625023254/http://wiki.luajit.org/Home). It may contain outdated content, use it with caution. New sections will be added soon.**

# Table of Contents
- [Performance Tuning and Testing](#performance-tuning-and-testing)
- [LuaJIT Internals](#luajit-internals)

```lua
local ffi = require("ffi")
ffi.cdef[[int printf(const char *fmt, ...);]]
ffi.C.printf("Hello %s!\n", "wiki")
```

The LuaJIT Wiki has been created to gather community resources about developing programs using LuaJIT.

# Directory of Content

## Performance Tuning and Testing
- [NYI](https://github.com/tarantool/tarantool/wiki/LuaJIT-Not-Yet-Implemented) - Things which are likely to cause NYI aborts from the JIT compiler
- [Numerical Computing Performance Guide](https://github.com/tarantool/tarantool/wiki/Numerical-Computing-Performance-Guide) - Tips for writing performant LuaJIT code
- [Reducing Testcases](https://github.com/tarantool/tarantool/wiki/Reducing-Test-Cases) - Hints for reducing the size of test cases

## LuaJIT Internals
- [Bytecode](https://github.com/tarantool/tarantool/wiki/LuaJIT-Bytecodes) - LuaJIT Bytecode reference
- [SSA IR](https://github.com/tarantool/tarantool/wiki/LuaJIT-SSA-IR) - LuaJIT 2.0 SSA IR reference
- [New Garbage Collector](https://github.com/tarantool/tarantool/wiki/LuaJIT-3.0-new-Garbage-Collector) - Design of the new garbage collector for LuaJIT 3.0
- [Optimizations](https://github.com/tarantool/tarantool/wiki/LuaJIT-Optimizations) - Optimizations performed by LuaJIT
- [Allocation Sinking Optimization](https://github.com/tarantool/tarantool/wiki/LuaJIT-Allocation-Sinking-Optimization) - Design of allocation optimizations used in LuaJIT 2.0
- [Non-public API](https://github.com/tarantool/tarantool/wiki/Non%E2%80%90public-LuaJIT-API) - The `jit.*` API allows to control/watch the JIT compiler and the VM
- [Extended BNF](https://github.com/tarantool/tarantool/wiki/The-Complete-Syntax-of-LuaJIT) - The Complete Syntax of LuaJIT including FFI literals and Lua 5.2 extensions