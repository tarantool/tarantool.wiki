# Google Summer of Code 2022 ideas

Please find below the preliminary list of ideas we would like to explore
during this season of Google Summer of Code. Each idea has corresponding
difficulty level, required/optional skill sets, and mentor names.

Not all ideas have same amount of detailiness in explanation, but we 
believe they might be of a good start in an interesting direction.

## Table of Contents

- [Google Summer of Code 2022 ideas](#google-summer-of-code-2022-ideas)
  - [Table of Contents](#table-of-contents)
- [LuaJIT](#luajit)
  - [Fuzzing Lua (LuaJIT) in Tarantool](#fuzzing-lua-luajit-in-tarantool)
- [SQL](#sql)
  - [Fuzzing SQL](#fuzzing-sql-engine)

# LuaJIT

## Fuzzing Lua (LuaJIT) in Tarantool

LuaJIT is a heart of Tarantool and the stability of it is closely connected to the stability of LuaJIT.
But statistics of issues said that we catch bugs with LuaJIT [1] using Tarantool on production.
We need to decrease the probability of such bugs and introduce more generative testing for LuaJIT in the Tarantool release cycle. 

Some ideas for testing are:
- Metamorphic testing using existing corpus of Lua scripts.
- Automated generation of scripts using Lua grammar and introspection of Tarantool embedded functions.
- Fault injection in memory allocation using embedded error injection engine (see `src/lib/core/errinj.c`)
or using external library with LD_PRELOAD

**References**

1. [LuaJIT/LuaJIT#568](https://github.com/LuaJIT/LuaJIT/issues/568)
2. [https://github.com/tarantool/tarantool/issues?q=is%3Aissue+is%3Aopen+label%3Acrash+label%3Aluajit](https://github.com/tarantool/tarantool/issues?q=is%3Aissue+is%3Aopen+label%3Acrash+label%3Aluajit)
3. [https://github.com/tarantool/tarantool/issues/4823](https://github.com/tarantool/tarantool/issues/4823)

**Difficulty:** Moderate

**Required skills:** C/C++, Lua

**Desired skills:** LuaJIT internals, metamorphic testing, fuzzing testing, LibFuzzer

**Mentors:** Sergey Bronnikov, Igor Munkin

# SQL

## Fuzzing SQL engine

Tarantool has an SQL engine inherited from SQLite. We are interested in a good testing of SQL engine.

**Difficulty:** Medium

**Required skills:** C++, C

**Optional skills:** SQL

**Mentor:** Sergey Bronnikov