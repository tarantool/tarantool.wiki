## Don't panic!

Honestly, LuaJIT is not such ugly and complex as you expect. Check out this [talk about LuaJIT](https://youtu.be/EaLboOUG9VQ).

## Lua vs. LuaJIT
* [Lua](https://www.lua.org/manual/5.1/):
  + Language basics: ["global"](https://www.lua.org/manual/5.1/manual.html#2.4.3) and [local](https://www.lua.org/manual/5.1/manual.html#2.4.7) variables, [conditions](https://www.lua.org/manual/5.1/manual.html#2.4.4), [loops](https://www.lua.org/manual/5.1/manual.html#2.4.5)
  + [Plain types](https://www.lua.org/manual/5.1/manual.html#2.2), [functions](https://www.lua.org/manual/5.1/manual.html#2.5.9) as first-class values
  + [Table](https://www.lua.org/manual/5.1/manual.html#2.2) as a single complex data structure
  + [Metatables](https://www.lua.org/manual/5.1/manual.html#2.8) and metamethods
  + [Coroutines](https://www.lua.org/manual/5.1/manual.html#2.11)
  + [Userdata](https://www.lua.org/manual/5.1/manual.html#2.2)
* [LuaJIT](http://luajit.org/) (implementation):
  + [Extensions](http://luajit.org/extensions.html)
  + [FFI](http://luajit.org/ext_ffi.html) + [cdata](http://luajit.org/ext_ffi_semantics.html)
  + [JIT compiler](https://ujit.readthedocs.io/en/latest/public/tut-compiler-state.html)

## Building LuaJIT
* Build system [overview](https://youtu.be/8Q0KLTma_FA)
* [DynASM](https://corsix.github.io/dynasm-doc/):
  + [What is DynASM?](http://www.corsix.org/content/what-is-dynasm)
  + [First DynASM example](http://www.corsix.org/content/first-dynasm-example)
  + [Jumping with DynASM](http://www.corsix.org/content/jumping-dynasm)
  + [Calling external functions with DynASM](http://www.corsix.org/content/calling-external-functions-x64-dynasm)
* [`buildvm`](https://ujit.rtfd.io/en/latest/public/tut-buildvm.html) for "preprocessing" the standard library

## Core platform:
* Type system ([`src/lj_obj.h`](https://github.com/tarantool/luajit/blob/tarantool/src/lj_obj.h)): primitives, numbers, strings, [tables](https://ujit.rtfd.io/en/latest/public/tut-gstab.html), coroutines, prototypes (including list of literals and upvalues)
* Interpreter ([`src/vm_x86.dasc`](https://github.com/tarantool/luajit/blob/tarantool/src/vm_x86.dasc)):
  + [Bytecode reference](https://github.com/tarantool/tarantool/wiki/LuaJIT-Bytecodes)
  + Types of callable objects: Lua functions, C functions, fast functions
  + [Dispatch table](https://ujit.rtfd.io/en/latest/public/tut-dispatch.html)
  + Host frame vs. guest frame ([guest frame types](https://ujit.rtfd.io/en/latest/public/tut-frame-gotchas.html)): [Lua](https://ujit.rtfd.io/en/latest/public/tut-lua-calls.html), C, continuation, vararg, protected frames
  + [Error handling](https://ujit.rtfd.io/en/latest/public/tut-error-handling.html) incl. DWARF2 stack unwinding

## Garbage Collector
* [Overview](https://github.com/tarantool/tarantool/wiki/LuaJIT-3.0-new-Garbage-Collector)
* [Gotchas](https://ujit.rtfd.io/en/latest/public/tut-garbage-gotchas.html): object chain, reachability rules, entry points, colors, phases

## Old LuaJIT Wiki
* [Content of the old missing LuaJIT Wiki page](https://github.com/tarantool/tarantool/wiki/Old-LuaJIT-Wiki)

## Talks
* [Talk](https://youtu.be/ZeaDk9ElKws) by [Peter Cawley](https://github.com/corsix) about LuaJIT history and `LJ_GC64`
* Several talks by [Roberto Ierusalimschy](https://github.com/roberto-ieru) about Lua per se and its internals related to LuaJIT
  + [Why (and why not) Lua](https://youtu.be/XxcSvnEIUq4)
  + [Garbage Collection in Lua](https://youtu.be/wGizKsOJQuE)
  + [Functions in Lua](https://youtu.be/wdRGOE1N-FA)
* You can find lots of talks related to LuaJIT [here](https://github.com/luavela/luavela#readme-for-luavela-codename-ujit)
* [Brief dive into LuaJIT](https://youtu.be/fUP6ZpVGJOo) by [Nick Zavaritsky](https://github.com/mejedi)
* [LuaJIT: обо всем и ни о чем - Максим Кокряшкин](https://www.youtube.com/watch?v=pDTwyL49JYY)