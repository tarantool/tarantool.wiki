The table can be updated later using
```sh
git log --oneline --full-history "top hash in the table"..HEAD | grep -v "Merge branch"
```
with output put to the top of the table.

|LuaJIT Hash|Commit Description|Relevant PR/Issue|Arch|OS|Test/Benchmark|Tarantool Hash|
|-|-|-|-|-|-|-|
|[6c4826f1](https://github.com/LuaJIT/LuaJIT/commit/6c4826f1)|ARM64: Fix IR_SLOAD assembly.|[lj-902](https://github.com/LuaJIT/LuaJIT/issues/902)|arm64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/903#issue-1395231856)||
|[dad04f17](https://github.com/LuaJIT/LuaJIT/commit/dad04f17)|Fix trace join to BC_JLOOP originating from BC_ITERN.||any|any|||
|[fffd3eaf](https://github.com/LuaJIT/LuaJIT/commit/fffd3eaf)|Fix compiler warnings.|[lj-893](https://github.com/LuaJIT/LuaJIT/issues/893)|any|Windows|||
|[46e62cd9](https://github.com/LuaJIT/LuaJIT/commit/46e62cd9)|Fix last edit.|[lj-902](https://github.com/LuaJIT/LuaJIT/issues/902)|any|any|||
|[b907ffc4](https://github.com/LuaJIT/LuaJIT/commit/b907ffc4)|Remove dead Wiki links.|[lj-902](https://github.com/LuaJIT/LuaJIT/issues/902)|any|any|||
|[e19db605](https://github.com/LuaJIT/LuaJIT/commit/e19db605)|Fix QNX build.|[lj-890](https://github.com/LuaJIT/LuaJIT/pull/890)|any|QNX|||
|[03080b79](https://github.com/LuaJIT/LuaJIT/commit/03080b79)|Add -F option to override filename in jit.bcsave (luajit -b).|[lj-884](https://github.com/LuaJIT/LuaJIT/pull/884)|any|any|||
|[3b3d427a](https://github.com/LuaJIT/LuaJIT/commit/3b3d427a)|Patch luajit.pc with INSTALL_INC, if customized.|[lj-879](https://github.com/LuaJIT/LuaJIT/pull/879)|any|any|||
|[633f265f](https://github.com/LuaJIT/LuaJIT/commit/633f265f)|LJ_GC64: Fix lua_concat().|[lj-881](https://github.com/LuaJIT/LuaJIT/issues/881)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/881#issue-1334816276)||
|[a93f4bb3](https://github.com/LuaJIT/LuaJIT/commit/a93f4bb3)|Prevent use of RTLD_DEFAULT when NO_RTLD_DEFAULT is defined.|[lj-880](https://github.com/LuaJIT/LuaJIT/issues/880)|any|Android|||
|[a7d02654](https://github.com/LuaJIT/LuaJIT/commit/a7d02654)|Improve GC estimation for userdata with attached managed memory.||any|any|||
|[9c3df68a](https://github.com/LuaJIT/LuaJIT/commit/9c3df68a)|Add missing GC steps to string buffer methods.|[lj-872](https://github.com/LuaJIT/LuaJIT/issues/872)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/872#issue-1313873017)||
|[e1339aed](https://github.com/LuaJIT/LuaJIT/commit/e1339aed)|x86/x64: Limit VLOAD fusion to simple cases.|[lj-869](https://github.com/LuaJIT/LuaJIT/issues/869)|x86/x64|any|[from the original issue](https://github.com/ccagml/use_luajit/blob/main/start_gs.lua)||
|[3065c910](https://github.com/LuaJIT/LuaJIT/commit/3065c910)|OSX/iOS/ARM64: Fix generation of Mach-O object files.|[lj-865](https://github.com/LuaJIT/LuaJIT/issues/865)|arm64|OSX/iOS|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/865#issue-1303410105)||
|[32984282](https://github.com/LuaJIT/LuaJIT/commit/32984282)|Prevent trace start at BC_ITERL after compiled BC_ITERN.|[lj-869](https://github.com/LuaJIT/LuaJIT/issues/869)|any|any|[from the original issue](https://github.com/ccagml/use_luajit/blob/main/start_gs.lua)||
|[5677985d](https://github.com/LuaJIT/LuaJIT/commit/5677985d)|ARM64: Allow building with unwinding disabled.|[lj-866](https://github.com/LuaJIT/LuaJIT/issues/866)|arm64|any|||
|[899093a9](https://github.com/LuaJIT/LuaJIT/commit/899093a9)|FFI: Fix sizeof expression in C parser for reference types.|[lj-861](https://github.com/LuaJIT/LuaJIT/issues/861)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/861#issue-1299821819)||
|[36b2962d](https://github.com/LuaJIT/LuaJIT/commit/36b2962d)|FFI: Fix ffi.alignof() for reference types.|[lj-861](https://github.com/LuaJIT/LuaJIT/issues/861)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/861#issue-1299821819)||
|[27a6fee8](https://github.com/LuaJIT/LuaJIT/commit/27a6fee8)|FFI: Allow ffi.metatype() for typedefs with attributes.|[lj-861](https://github.com/LuaJIT/LuaJIT/issues/861)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/861#issue-1299821819)||
|[b98b3723](https://github.com/LuaJIT/LuaJIT/commit/b98b3723)|OSX/iOS/ARM64: Fix bytecode embedding in Mach-O object file.|<ul><li>[lj-649](https://github.com/LuaJIT/LuaJIT/issues/649)</li><li>[lj-863](https://github.com/LuaJIT/LuaJIT/pull/863)</li></ul>|arm64|OSX/iOS|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/649#issuecomment-751394769)||
|[6bda30d8](https://github.com/LuaJIT/LuaJIT/commit/6bda30d8)|LJ_GC64: Fix IR_VARG offset for fixed number of results.|<ul><li>[gh-7172](https://github.com/tarantool/tarantool/issues/7172)</li><li>[lj-864](https://github.com/LuaJIT/LuaJIT/issues/864)</li></ul>|LJ_GC64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/864#issue-1301106215)||
|[674afcd4](https://github.com/LuaJIT/LuaJIT/commit/674afcd4)|x86/x64: Fix math.ceil(-0.9) result sign.|[lj-859](https://github.com/LuaJIT/LuaJIT/issues/859)|x86/x64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/859#issue-1295084765)||
|[2e98c3d0](https://github.com/LuaJIT/LuaJIT/commit/2e98c3d0)|Grammar and spell check.|[lj-854](https://github.com/LuaJIT/LuaJIT/pull/854)|any|any|||
|[0065cff7](https://github.com/LuaJIT/LuaJIT/commit/0065cff7)|Make embedded bytecode readable and forward-compatible.||any|any|||
|[6053b048](https://github.com/LuaJIT/LuaJIT/commit/6053b048)|DynASM: Fix warnings.||any|any|||
|[7dc3850e](https://github.com/LuaJIT/LuaJIT/commit/7dc3850e)|Fix warnings in minilua.c.||any|any|||
|[fd86c924](https://github.com/LuaJIT/LuaJIT/commit/fd86c924)|Update console build instructions.|[lj-850](https://github.com/LuaJIT/LuaJIT/pull/850)|any|Nintendo Switch|||
|[7beb3375](https://github.com/LuaJIT/LuaJIT/commit/7beb3375)|Add Nintendo Switch port.|<ul><li>[lj-347](https://github.com/LuaJIT/LuaJIT/issues/347)</li><li>[lj-846](https://github.com/LuaJIT/LuaJIT/issues/846)</li><li>[lj-850](https://github.com/LuaJIT/LuaJIT/pull/850)</li></ul>|any|Nintendo Switch|||
|[96157d36](https://github.com/LuaJIT/LuaJIT/commit/96157d36)|Avoid zero-sized arrays in jit_State.|[lj-850](https://github.com/LuaJIT/LuaJIT/pull/850)|any|any|||
|[b32e9485](https://github.com/LuaJIT/LuaJIT/commit/b32e9485)|Don't use jit_State during build with JIT disabled.|[lj-850](https://github.com/LuaJIT/LuaJIT/pull/850)|any|any|||
|[68bb1140](https://github.com/LuaJIT/LuaJIT/commit/68bb1140)|DynASM/ARM64: Fix LSL/BFI* encoding with variable registers.|[lj-848](https://github.com/LuaJIT/LuaJIT/pull/848)|arm64|any|||
|[d4b6bb80](https://github.com/LuaJIT/LuaJIT/commit/d4b6bb80)|Fix ITERN loop detection when hook checks are enabled.||any|any|||
|[bb7a3072](https://github.com/LuaJIT/LuaJIT/commit/bb7a3072)|Prevent C compiler undefined-behavior optimization.|[lj-845](https://github.com/LuaJIT/LuaJIT/issues/845)|any|any|||
|[4ef96cff](https://github.com/LuaJIT/LuaJIT/commit/4ef96cff)|Fix alias analysis for table length forwarding.|[lj-843](https://github.com/LuaJIT/LuaJIT/pull/843)|any|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/843#issue-1242196992)||
|[80bb1428](https://github.com/LuaJIT/LuaJIT/commit/80bb1428)|Fix loop initialization in table.foreach().|[lj-844](https://github.com/LuaJIT/LuaJIT/issues/844)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/844#issue-1242312852)Note: this is an optimisation.||
|[91bc6b8a](https://github.com/LuaJIT/LuaJIT/commit/91bc6b8a)|LJ_GC64: Fix HREFK optimization.|[lj-840](https://github.com/LuaJIT/LuaJIT/issues/840)|GC64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/840#issue-1223894055)||
|[3ee3c9cf](https://github.com/LuaJIT/LuaJIT/commit/3ee3c9cf)|Fix recording of __concat metamethod.|[lj-839](https://github.com/LuaJIT/LuaJIT/issues/839)|GC64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/839#issue-1222266107)||
|[5743edf3](https://github.com/LuaJIT/LuaJIT/commit/5743edf3)|Cleanup of system and architecture support docs.||any|any|||
|[34a62c7f](https://github.com/LuaJIT/LuaJIT/commit/34a62c7f)|Add PS5 port.||any|ps5|||
|[1a401622](https://github.com/LuaJIT/LuaJIT/commit/1a401622)|Fix assertions.|[lj-833](https://github.com/LuaJIT/LuaJIT/issues/833)|any|any|||
|[5e3c45c4](https://github.com/LuaJIT/LuaJIT/commit/5e3c45c4)|x64: Fix RETHI/RETLO swap after call.|[lj-819](https://github.com/LuaJIT/LuaJIT/issues/819)|x64|any|||
|[20aea939](https://github.com/LuaJIT/LuaJIT/commit/20aea939)|Fix assertion for LJ_KEYINDEX.|[lj-826](https://github.com/LuaJIT/LuaJIT/pull/826)|any|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/826#issue-1188099614)||
|[1cdff194](https://github.com/LuaJIT/LuaJIT/commit/1cdf194)|Add missing check for LJ_KEYINDEX in ITERN recording.|[lj-827](https://github.com/LuaJIT/LuaJIT/issues/827)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/827#issuecomment-1086638569)||
|[e2c312e0](https://github.com/LuaJIT/LuaJIT/commit/e2c312e0)|DynASM/ARM64: Fix NOP instruction for aligment|[lj-822](https://github.com/LuaJIT/LuaJIT/issues/822)|arm64|any|||
|[43ebb949](https://github.com/LuaJIT/LuaJIT/commit/43ebb949)|Fix soft-float IR_POW splitting.|[or-152](https://github.com/openresty/luajit2/issues/152)|any|any|[from the original issue](https://github.com/openresty/luajit2/issues/152#issue-1173508744)||
|[93a65d3c](https://github.com/LuaJIT/LuaJIT/commit/93a65d3c)|Fix BC_UCLO insertion for returns.|[lj-819](https://github.com/LuaJIT/LuaJIT/issues/819)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/819#issue-1167565009)||
|[8b8304f1](https://github.com/LuaJIT/LuaJIT/commit/8b8304f1)|Fix compiler warning.||any|any|||
|[96d6d503](https://github.com/LuaJIT/LuaJIT/commit/96d6d503)|Revert to trival pow() optimizations to prevent inaccuracies.|[lj-817](https://github.com/LuaJIT/LuaJIT/issues/817)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/817#issue-1162059661)||
|[aa0550e3](https://github.com/LuaJIT/LuaJIT/commit/aa0550e3)|Fix string buffer COW handling, part 2.|[lj-816](https://github.com/LuaJIT/LuaJIT/issues/816)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/816#issuecomment-1060621445)||
|[62339a61](https://github.com/LuaJIT/LuaJIT/commit/62339a61)|Fix install docs for Android.|<ul><li>[lj-805](https://github.com/LuaJIT/LuaJIT/pull/805)</li><li>[lj-806](https://github.com/LuaJIT/LuaJIT/pull/806)</li></ul>|any|Android|||
|[c93890ed](https://github.com/LuaJIT/LuaJIT/commit/c93890ed)|*BSD: Fix getentropy() declaration.|[lj-814](https://github.com/LuaJIT/LuaJIT/pull/814)|any|FreeBSD|||
|[c4adf492](https://github.com/LuaJIT/LuaJIT/commit/c4adf492)|Fix string buffer COW handling.|[lj-816](https://github.com/LuaJIT/LuaJIT/issues/816)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/816#issue-1160728882)||
|[9ebebc9b](https://github.com/LuaJIT/LuaJIT/commit/9ebebc9b)|Fix command-line argv handling.||any|any|||
|[c2237247](https://github.com/LuaJIT/LuaJIT/commit/c2237247)|Don't export internal symbol.||any|any|||
|[9512d5c1](https://github.com/LuaJIT/LuaJIT/commit/9512d5c1)|Fix pow() optimization inconsistencies.|[lj-684](https://github.com/LuaJIT/LuaJIT/issues/684)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/684#issue-849543635)||
|[c50232eb](https://github.com/LuaJIT/LuaJIT/commit/c50232eb)|Always exit after machine code page protection change fails.|[lj-802](https://github.com/LuaJIT/LuaJIT/issues/802)|any|any|||
|[5935564c](https://github.com/LuaJIT/LuaJIT/commit/5935564c)|Fix FOLD rule for BUFHDR append with intervening buffer use.|[lj-799](https://github.com/LuaJIT/LuaJIT/issues/799)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/799#issue-1105224498)||
|[c929efc0](https://github.com/LuaJIT/LuaJIT/commit/c929efc0)|Fix compiled error handling for buffer methods.|[lj-798](https://github.com/LuaJIT/LuaJIT/issues/798)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/798#issue-1105201007)||
|[4077f0c3](https://github.com/LuaJIT/LuaJIT/commit/4077f0c3)|Prevent unroll across BC_ITERN.|[lj-796](https://github.com/LuaJIT/LuaJIT/issues/796)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/796#issue-1105106896)||
|[1dddc55c](https://github.com/LuaJIT/LuaJIT/commit/1dddc55c)|Prevent replay of buffer operation for PHI operands.|[lj-797](https://github.com/LuaJIT/LuaJIT/pull/797)|any|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/issues/797#issue-1105114990)||
|[b5b20191](https://github.com/LuaJIT/LuaJIT/commit/b5b20191)|Save trace recorder state around VM event call.|[gh-6782](https://github.com/tarantool/tarantool/issues/6782)|any|any|[from the original issue](https://github.com/tarantool/tarantool/issues/6782#issue-1103266999)||
|[c4dfb625](https://github.com/LuaJIT/LuaJIT/commit/c4dfb625)|Bump copyright date.||any|any|||
|[c21c6cb4](https://github.com/LuaJIT/LuaJIT/commit/c21c6cb4)|FFI: Ensure library is loaded before de-serializing FFI types.|[lj-795](https://github.com/LuaJIT/LuaJIT/issues/795)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/795#issue-1102221139)||
|[d5a237ea](https://github.com/LuaJIT/LuaJIT/commit/d5a237ea)|Fix HREFK forwarding vs. table.clear().|[lj-792](https://github.com/LuaJIT/LuaJIT/issues/792)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/792#issue-1096902243)||
|[bc1bdbf6](https://github.com/LuaJIT/LuaJIT/commit/bc1bdbf6)|Fix FOLD rule for BUFHDR append.|[lj-791](https://github.com/LuaJIT/LuaJIT/issues/791)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/791#issue-1096527868)||
|[be251d91](https://github.com/LuaJIT/LuaJIT/commit/be251d91)|OSX: Disable unreliable assertion for external frame unwinding.|[lj-793](https://github.com/LuaJIT/LuaJIT/issues/793)|any|OSX|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/793#issue-1098678241)||
|[e5604875](https://github.com/LuaJIT/LuaJIT/commit/e5604875)|Limit exponent range in number parsing.|[lj-788](https://github.com/LuaJIT/LuaJIT/issues/788)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/788#issue-1088746176)||
|[103c29e6](https://github.com/LuaJIT/LuaJIT/commit/103c29e6)|Fix tonumber("-0") in dual-number mode.|[lj-787](https://github.com/LuaJIT/LuaJIT/pull/787)|dualnum|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/787#issue-1087458998)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[a01602a8](https://github.com/LuaJIT/LuaJIT/commit/a01602a8)|Limit work done in SINK pass.|[lj-790](https://github.com/LuaJIT/LuaJIT/issues/790)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/790#issue-1096331449)||
|[c8bcf1e5](https://github.com/LuaJIT/LuaJIT/commit/c8bcf1e5)|Fix ABC FOLD rule with constants.|[lj-794](https://github.com/LuaJIT/LuaJIT/issues/794)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/794#issue-1100376612)||
|[e73916d8](https://github.com/LuaJIT/LuaJIT/commit/e73916d8)|Prevent CSE of a REF_BASE operand across IR_RETF.|[lj-784](https://github.com/LuaJIT/LuaJIT/issues/784)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/784#issue-1083619628)||
|[1d20f33d](https://github.com/LuaJIT/LuaJIT/commit/1d20f33d)|Windows: Fix binary output of jit.bcsave to stdout.|[lj-782](https://github.com/LuaJIT/LuaJIT/pull/782)|any|Windows|||
|[7b994e0e](https://github.com/LuaJIT/LuaJIT/commit/7b994e0e)|Fix FOLD rule for x-0.|[lj-783](https://github.com/LuaJIT/LuaJIT/pull/783)|any|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/783#issue-1083130740)||
|[43f11794](https://github.com/LuaJIT/LuaJIT/commit/43f11794)|Update Android build docs.|[lj-770](https://github.com/LuaJIT/LuaJIT/issues/770)|any|Android|||
|[bfcb74ed](https://github.com/LuaJIT/LuaJIT/commit/bfcb74ed)|OSX/ARM64: Fix external unwinding.|<ul><li>[lj-698](https://github.com/LuaJIT/LuaJIT/issues/698)</li><li>[lj-757](https://github.com/LuaJIT/LuaJIT/pull/757)</li></ul>|arm64|osx|||
|[bfd07653](https://github.com/LuaJIT/LuaJIT/commit/bfd07653)|Fix string buffer method recording.|[lj-755](https://github.com/LuaJIT/LuaJIT/issues/755)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/755#issue-1024150855)||
|[05f1984e](https://github.com/LuaJIT/LuaJIT/commit/05f1984e)|Fix interaction of profiler and ITERN recording.|[lj-754](https://github.com/LuaJIT/LuaJIT/issues/754)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/754#issue-1020505484)||
|[442eff63](https://github.com/LuaJIT/LuaJIT/commit/442eff63)|Fix compilation of multi-result call to next().|[lj-753](https://github.com/LuaJIT/LuaJIT/issues/753)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/753#issue-1018492796)||
|[e4b4d945](https://github.com/LuaJIT/LuaJIT/commit/e4b4d945)|ARM64: Fix IR_HREF code generation.|[lj-610](https://github.com/LuaJIT/LuaJIT/issues/610)|arm64|any|||
|[4a70bd71](https://github.com/LuaJIT/LuaJIT/commit/4a70bd71)|MIPS64: Fix soft-float IR_TOSTR.||mips64|any|||
|[d3294fa6](https://github.com/LuaJIT/LuaJIT/commit/d3294fa6)|MIPS: Fix register allocation in assembly of HREF.|[lj-610](https://github.com/LuaJIT/LuaJIT/issues/610)|mips|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/610#issue-677265479)||
|[a2047d3f](https://github.com/LuaJIT/LuaJIT/commit/a2047d3f)|Fix compiler warning.|[lj-749](https://github.com/LuaJIT/LuaJIT/issues/749)|any|Linux|||
|[1811c4b0](https://github.com/LuaJIT/LuaJIT/commit/1811c4b0)|Windows/x64: Document MSVC flags for C++ exception interoperability.||any|Windows|see also [this thread in ML](https://www.freelists.org/post/luajit/Windows-x64-C-exception-interoperability)||
|[94a40bb2](https://github.com/LuaJIT/LuaJIT/commit/94a40bb2)|FFI: Ensure returned string is alive in ffi.typeinfo().|[lj-745](https://github.com/LuaJIT/LuaJIT/issues/745)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/745#issue-1005449715)||
|[78350a25](https://github.com/LuaJIT/LuaJIT/commit/78350a25)|OSX/ARM64: Disable unwind info.|<ul><li>[lj-698](https://github.com/LuaJIT/LuaJIT/issues/698)</li><li>[lj-757](https://github.com/LuaJIT/LuaJIT/pull/757)</li></ul>|arm64|osx|||
|[204cee2c](https://github.com/LuaJIT/LuaJIT/commit/204cee2c)|Fix stack allocation after on-trace stack check.||any|any|||
|[191d87f5](https://github.com/LuaJIT/LuaJIT/commit/191d87f5)|Fix ITERN blacklisting.|[lj-744](https://github.com/LuaJIT/LuaJIT/issues/744)|any|any|||
|[1aa4af0b](https://github.com/LuaJIT/LuaJIT/commit/1aa4af0b)|Ensure ITERN forward progress on interpreter bailout.|[lj-744](https://github.com/LuaJIT/LuaJIT/issues/744)|any|any|||
|[421c4c79](https://github.com/LuaJIT/LuaJIT/commit/421c4c79)|ARM64: Reorder interpreter stack frame and fix unwinding.|[lj-722](https://github.com/LuaJIT/LuaJIT/issues/722)|arm64|Linux|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/722#issue-921636141)||
|[28440544](https://github.com/LuaJIT/LuaJIT/commit/28440544)|Don't bail out to interpreter to JLOOP originating from ITERN.|[lj-744](https://github.com/LuaJIT/LuaJIT/issues/744)|any|any|||
|[003f6856](https://github.com/LuaJIT/LuaJIT/commit/003f6856)|FFI: Don't load PC from non-function object in FFI continuation.|[lj-743](https://github.com/LuaJIT/LuaJIT/issues/743)|arm64/mips64|Fedora|[from LuaJIT test suite](https://github.com/openresty/luajit2-test-suite/blob/master/test/ffi/ffi_err.lua)||
|[68ffbd31](https://github.com/LuaJIT/LuaJIT/commit/68ffbd31)|FFI: Don't load PC from non-function object in FFI continuation.|[lj-743](https://github.com/LuaJIT/LuaJIT/issues/743)|arm/mips/ppc|Fedora|[from LuaJIT test suite](https://github.com/openresty/luajit2-test-suite/blob/master/test/ffi/ffi_err.lua)||
|[a622e2eb](https://github.com/LuaJIT/LuaJIT/commit/a622e2eb)|FFI: Fix missing cts->L initialization in argv2ctype().||any|any|||
|[27ee3bcd](https://github.com/LuaJIT/LuaJIT/commit/27ee3bcd)|OSX/ARM64: Disable external unwinding for now.|<ul><li>[lj-698](https://github.com/LuaJIT/LuaJIT/issues/698)</li><li>[lj-757](https://github.com/LuaJIT/LuaJIT/pull/757)</li></ul>|arm64|osx|||
|[bb0f2410](https://github.com/LuaJIT/LuaJIT/commit/bb0f2410)|Compile table traversals: next(), pairs(), BC_ISNEXT/BC_ITERN.|[lj-275](https://github.com/LuaJIT/LuaJIT/pull/275)|any|any|||
|[986bb406](https://github.com/LuaJIT/LuaJIT/commit/986bb406)|Use IR_HIOP for generalized two-register returns.|[lj-275](https://github.com/LuaJIT/LuaJIT/pull/275)|any|any|||
|[c6f5ef64](https://github.com/LuaJIT/LuaJIT/commit/c6f5ef64)|Refactor table traversal.|[lj-275](https://github.com/LuaJIT/LuaJIT/pull/275)|any|any|||
|[4e0ea654](https://github.com/LuaJIT/LuaJIT/commit/4e0ea654)|ARM: Fix symbol display in trace disassembly.||arm|any|||
|[5ee78fd8](https://github.com/LuaJIT/LuaJIT/commit/5ee78fd8)|Refactor IR_TMPREF generation.||any|any|||
|[9211f0b0](https://github.com/LuaJIT/LuaJIT/commit/9211f0b0)|Refactor IR_VLOAD to take an offset.||any|any|||
|[f2d333c1](https://github.com/LuaJIT/LuaJIT/commit/f2d333c1)|MIPS: Fix trace linking.||mips|any|||
|[8ff09d9f](https://github.com/LuaJIT/LuaJIT/commit/8ff09d9f)|String buffers, part 4b: Improve de-serialization checks.||any|any|||
|[15ed84bd](https://github.com/LuaJIT/LuaJIT/commit/15ed84bd)|String buffers, part 4a: Add metatable serialization dictionary.||any|any|||
|[3a654999](https://github.com/LuaJIT/LuaJIT/commit/3a654999)|Consider slots used by upvalues in use-def analysis.|[lj-737](https://github.com/LuaJIT/LuaJIT/issues/737)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/737#issue-951908951)||
|[0e66fc96](https://github.com/LuaJIT/LuaJIT/commit/0e66fc96)|Prevent loop in snap_usedef().|[lj-736](https://github.com/LuaJIT/LuaJIT/issues/736)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/736#issue-951579264)||
|[d87da3d5](https://github.com/LuaJIT/LuaJIT/commit/d87da3d5)|Fix io.close() error message.|[lj-735](https://github.com/LuaJIT/LuaJIT/issues/735)|any|any|||
|[8430f774](https://github.com/LuaJIT/LuaJIT/commit/8430f774)|Fix io.close().|[lj-735](https://github.com/LuaJIT/LuaJIT/issues/735)|||[from the original issue](https://github.com/farmboy0/luaj/blob/cleanup/luaj-test/src/test/resources/compatibility/iolib.lua)||
|[81a79737](https://github.com/LuaJIT/LuaJIT/commit/81a79737)|Fix minilua vararg stack handling.|[lj-734](https://github.com/LuaJIT/LuaJIT/issues/734)|any|any|||
|[bc98a3ad](https://github.com/LuaJIT/LuaJIT/commit/bc98a3ad)|PS4: Fix compile.|[lj-733](https://github.com/LuaJIT/LuaJIT/pull/733)|any|PS4|||
|[6ca58015](https://github.com/LuaJIT/LuaJIT/commit/6ca58015)|Avoid out-of-range number of results when compiling select(k, ...).||any|any|||
|[29bc1f04](https://github.com/LuaJIT/LuaJIT/commit/29bc1f04)|String buffers, part 3d: Compile string buffer methods and functions.||any|any|||
|[21826309](https://github.com/LuaJIT/LuaJIT/commit/21826309)|Minor improvements of optimizations.||LJ_64|any|||
|[09547f9f](https://github.com/LuaJIT/LuaJIT/commit/09547f9f)|Fix error message in lj_lib_checkintrange().||any|any|||
|[a689e9dc](https://github.com/LuaJIT/LuaJIT/commit/a689e9dc)|String buffers, part 2f: Prevent self-put of buffer.||any|any|||
|[02bcbea8](https://github.com/LuaJIT/LuaJIT/commit/02bcbea8)|String buffers, part 3c: Add IRBUFHDR_WRITE mode.||any|any|||
|[1d5ef35f](https://github.com/LuaJIT/LuaJIT/commit/1d5ef35f)|Fix IRXLOAD_* mode bits description.||any|any|||
|[3a0cf697](https://github.com/LuaJIT/LuaJIT/commit/3a0cf697)|String buffers, part 3b: Change IR_BUFHDR op2 mode bits to mode.||any|any|||
|[6df650fe](https://github.com/LuaJIT/LuaJIT/commit/6df650fe)|String buffers, part 3a: Add IR_TMPREF for passing TValues to helpers.||any|any|||
|[71db0cf0](https://github.com/LuaJIT/LuaJIT/commit/71db0cf0)|Add IRCONV_NONE for pass-through INT to I64/U64 type change.||any|any|||
|[44bd7437](https://github.com/LuaJIT/LuaJIT/commit/44bd7437)|Fix jit.dump() output for IR_CONV.||any|any|||
|[e9577376](https://github.com/LuaJIT/LuaJIT/commit/e9577376)|Disable unreliable assertion for external frame unwinding.|[lj-722](https://github.com/LuaJIT/LuaJIT/issues/722)|arm64|Linux|||
|[95140c50](https://github.com/LuaJIT/LuaJIT/commit/95140c50)|Flush and close output file after profiling run.|[lj-726](https://github.com/LuaJIT/LuaJIT/pull/726)|any|any||[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[16d38a4b](https://github.com/LuaJIT/LuaJIT/commit/16d38a4b)|Avoid conflict between 64 bit lightuserdata and ITERN key.|[lj-727](https://github.com/LuaJIT/LuaJIT/issues/727)|arm64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/727#issue-930004112)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[3f9389ed](https://github.com/LuaJIT/LuaJIT/commit/3f9389ed)|Throw any errors before stack changes in trace stitching.|[lj-720](https://github.com/LuaJIT/LuaJIT/issues/720)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/pull/720#issue-919782385)||
|[98f95f69](https://github.com/LuaJIT/LuaJIT/commit/98f95f69)|DynASM/x86: Add missing escape in pattern.||x86/x64|any|||
|[ec5f6a56](https://github.com/LuaJIT/LuaJIT/commit/ec5f6a56)|Fix HTML.||any|any|||
|[ac02a120](https://github.com/LuaJIT/LuaJIT/commit/ac02a120)|String buffers, part 2e: add serialization string dictionary.||||||
|[4216bdfb](https://github.com/LuaJIT/LuaJIT/commit/4216bdfb)|DynASM/ARM64: Fix LSL/BFI* encoding with variable shifts.|[lj-715](https://github.com/LuaJIT/LuaJIT/pull/715)|arm64|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/715#issue-661555507)||
|[52449e2a](https://github.com/LuaJIT/LuaJIT/commit/52449e2a)|Fix MinGW static build.|[lj-713](https://github.com/LuaJIT/LuaJIT/issues/713)|any|Windows|||
|[7d267973](https://github.com/LuaJIT/LuaJIT/commit/7d267973)|Fix dependencies.||any|any|||
|[65ff33a4](https://github.com/LuaJIT/LuaJIT/commit/65ff33a4)|Fix IR_BUFHDR assembly.||any|any|||
|[1b7171c3](https://github.com/LuaJIT/LuaJIT/commit/1b7171c3)|FFI: Support FFI numbers in string.format() and buf:putf().||any|any|||
|[69138082](https://github.com/LuaJIT/LuaJIT/commit/69138082)|ARM64: More improvements to the generation of immediates.||arm64|any|||
|[a119497b](https://github.com/LuaJIT/LuaJIT/commit/a119497b)|String buffers, part 2d: basic string buffer methods.||any|any|||
|[edd5cbad](https://github.com/LuaJIT/LuaJIT/commit/edd5cbad)|String buffers, part 2c: abstract out string.format.||any|any|||
|[50d6883e](https://github.com/LuaJIT/LuaJIT/commit/50d6883e)|Abstract out on-demand loading of FFI library.||any|any|||
|[61990cef](https://github.com/LuaJIT/LuaJIT/commit/61990cef)|String buffers, part 2b: Add extended string buffers. Use in serializer.||any|any|||
|[394fb626](https://github.com/LuaJIT/LuaJIT/commit/394fb626)|String buffers, part 2a: internal SBuf reorg. Use full pointers.||any|any|||
|[ae533e3a](https://github.com/LuaJIT/LuaJIT/commit/ae533e3a)|FFI: Fix dangling reference to CType.||any|any|||
|[c2cfa042](https://github.com/LuaJIT/LuaJIT/commit/c2cfa042)|PPC/PS3: Fix BC_ADD*/BC_SUB*.||ppc|PS3|||
|[0e53a314](https://github.com/LuaJIT/LuaJIT/commit/0e53a314)|Fix use-def analysis for vararg functions.||any|any|||
|[2801500a](https://github.com/LuaJIT/LuaJIT/commit/2801500a)|Fix use-def analysis for BC_VARG.|[lj-704](https://github.com/LuaJIT/LuaJIT/issues/704)|any|any|[from the original issue](https://sharex.thevacuumof.space/2021/05/luajit-bug.tar.gz)||
|[5783ba1b](https://github.com/LuaJIT/LuaJIT/commit/5783ba1b)|DynASM/ARM64: Fix ADRP encoding with absolute address.||arm64|any|||
|[44684fa7](https://github.com/LuaJIT/LuaJIT/commit/44684fa7)|Fix compiler warnings.||any|any|||
|[8dc3cd6c](https://github.com/LuaJIT/LuaJIT/commit/8dc3cd6c)|DynASM: Bump version to 1.5.0.||any|any|||
|[0f8a340c](https://github.com/LuaJIT/LuaJIT/commit/0f8a340c)|DynASM/ARM64: Add .long expr. Add .quad/.addr expr + refs.|[lj-683](https://github.com/LuaJIT/LuaJIT/pull/683)|arm64|any|||
|[1449663e](https://github.com/LuaJIT/LuaJIT/commit/1449663e)|DynASM/x86: Fix x64 .aword refs. Add .qword, .quad, .addr and .long.|[lj-683](https://github.com/LuaJIT/LuaJIT/pull/683)|x86|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/683#issue-606428531)||
|[521b3675](https://github.com/LuaJIT/LuaJIT/commit/521b3675)|FFI/ARM64/OSX: Fix vararg call handling.|<ul><li>[lj-695](https://github.com/LuaJIT/LuaJIT/pull/695)</li><li>[gh-6066](https://github.com/tarantool/tarantool/issues/6066)</li></ul>|arm64|OSX|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/695#issue-628153227)|[fa581e9f](https://github.com/tarantool/luajit/commit/fa581e9f)|
|[431e81cd](https://github.com/LuaJIT/LuaJIT/commit/431e81cd)|Add FAQ about table iteration order.|[lj-693](https://github.com/LuaJIT/LuaJIT/issues/693)|any|any|||
|[75ee3a61](https://github.com/LuaJIT/LuaJIT/commit/75ee3a61)|Prevent compile of __concat with tailcall to fast function.|[lj-690](https://github.com/LuaJIT/LuaJIT/issues/690)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/690#issue-863684503)||
|[de772054](https://github.com/LuaJIT/LuaJIT/commit/de772054)|Fix IR_RENAME snapshot number. Follow-up fix for a32aeadc.|[lj-688](https://github.com/LuaJIT/LuaJIT/issues/688)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/688#issuecomment-822450441)||
|[5374a0a3](https://github.com/LuaJIT/LuaJIT/commit/5374a0a3)|Fix compiler warning.|[lj-689](https://github.com/LuaJIT/LuaJIT/issues/689)|any/LJ_GC64|any|||
|[20f556e5](https://github.com/LuaJIT/LuaJIT/commit/20f556e5)|DynASM: Fix global label references||arm/arm64/mips/ppc|any|||
|[d1132afb](https://github.com/LuaJIT/LuaJIT/commit/d1132afb)|DynASM/ARM64: Add VREG support.||arm64|any|||
|[66563bda](https://github.com/LuaJIT/LuaJIT/commit/66563bda)|Fix build with busybox grep.|[lj-682](https://github.com/LuaJIT/LuaJIT/issues/682)|||||
|[3217240b](https://github.com/LuaJIT/LuaJIT/commit/3217240b)|NetBSD: Use PROT_MPROTECT() and disable getentropy().|[lj-681](https://github.com/LuaJIT/LuaJIT/pull/681)|any|NetBSD|||
|[94422268](https://github.com/LuaJIT/LuaJIT/commit/94422268)|Allow disabling the serializer.||any|any|||
|[b9d52396](https://github.com/LuaJIT/LuaJIT/commit/b9d52396)|BSD: Fix build with BSD grep.|[lj-678](https://github.com/LuaJIT/LuaJIT/issues/678)|any|BSD|||
|[668b1896](https://github.com/LuaJIT/LuaJIT/commit/668b1896)|Fix .bat file builds.||any|Windows/XBOX/PS|||
|[d4a554d6](https://github.com/LuaJIT/LuaJIT/commit/d4a554d6)|OSX: Fix build by hardcoding external frame unwinding.|[lj-677](https://github.com/LuaJIT/LuaJIT/issues/677)|any|OSX|||
|[4c6b669c](https://github.com/LuaJIT/LuaJIT/commit/4c6b669c)|String buffers, part 1: object serialization.||any|any|||
|[836fb5bb](https://github.com/LuaJIT/LuaJIT/commit/836fb5bb)|Reorganize lightuserdata interning code.||any|any||[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[da20ea45](https://github.com/LuaJIT/LuaJIT/commit/da20ea45)|Upgrade docs to HTML5. It's about time.||any|any|||
|[ad65934f](https://github.com/LuaJIT/LuaJIT/commit/ad65934f)|FFI: Handle zero-fill of struct-of-NYI.|<ul><li>[lj-672](https://github.com/LuaJIT/LuaJIT/issues/672)</li><li>[gh-4630](https://github.com/tarantool/tarantool/issues/4630)</li><li>[gh-5885](https://github.com/tarantool/tarantool/issues/5885)</li></ul>|any|any|[from the LuaJIT issue](https://github.com/LuaJIT/LuaJIT/files/6161651/ffinew.lua.txt)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[ebc4919a](https://github.com/LuaJIT/LuaJIT/commit/ebc4919a)|ARM64: Improve generation of immediates.||arm64|any|||
|[33e3f4ba](https://github.com/LuaJIT/LuaJIT/commit/33e3f4ba)|Detect inconsistent renames even in the presence of sunk values.|<ul><li>[lj-584](https://github.com/LuaJIT/LuaJIT/issues/584)</li><li>[gh-4252](https://github.com/tarantool/tarantool/issues/4252)</li><li>[gh-5118](https://github.com/tarantool/tarantool/issues/5118)</li></ul>|any|any|[from the LuaJIT issue](https://gist.github.com/igormunkin/18cb6afe5a495bce31f772d453f3117e#file-4252-lua) (need to be adjusted for Tarantool after memprof introducing)|[3a2e4847](https://github.com/tarantool/luajit/commit/3a2e4847)|
|[a32aeadc](https://github.com/LuaJIT/LuaJIT/commit/a32aeadc)|Handle on-trace OOM errors from helper functions.|<ul><li>[lj-501](https://github.com/LuaJIT/LuaJIT/issues/501)</li><li>[gh-562](https://github.com/tarantool/tarantool/issues/562)</li><li>[gh-843](https://github.com/tarantool/tarantool/issues/843)</li><li>[gh-4506](https://github.com/tarantool/tarantool/issues/4506)</li><li>[gh-4671](https://github.com/tarantool/tarantool/issues/4671)</li><li>[gh-5630](https://github.com/tarantool/tarantool/issues/5630)</li></ul>|any|any|[from the LuaJIT issue](https://github.com/LuaJIT/LuaJIT/issues/501#issue-456907907)||
|[ddd0fd8f](https://github.com/LuaJIT/LuaJIT/commit/ddd0fd8f)|Use weak guards for on-trace allocations.||any|any|||
|[de89c602](https://github.com/LuaJIT/LuaJIT/commit/de89c602)|PPC: Fix GG_State loads.||ppc|any|||
|[dbb78630](https://github.com/LuaJIT/LuaJIT/commit/dbb78630)|MIPS: Fix handling of long-range spare jumps.||mips/mips64|any|||
|[e1319361](https://github.com/LuaJIT/LuaJIT/commit/e1319361)|Cleanup and enable external unwinding for more platforms.||any|OSX/Windows/Cygwin|||
|[5ccfe94f](https://github.com/LuaJIT/LuaJIT/commit/5ccfe94f)|Remove specific version numbers from the docs.||any|any|||
|[78773699](https://github.com/LuaJIT/LuaJIT/commit/78773699)|iOS: Don't use getentropy() since it's disallowed in the App Store.|[lj-668](https://github.com/LuaJIT/LuaJIT/issues/668)|any|iOS|||
|[67dbec82](https://github.com/LuaJIT/LuaJIT/commit/67dbec82)|Linux/ARM64: Make mremap() non-moving due to VA space woes.|[lj-671](https://github.com/LuaJIT/LuaJIT/issues/671)|arm64|Linux|[from the original issue](https://github.com/raymond-w-ko/luajit-aarch64-crash-test-case)|[3682df1f](https://github.com/tarantool/luajit/commit/3682df1f)|
|[9b000309](https://github.com/LuaJIT/LuaJIT/commit/9b000309)|Clarify macOS build instructions.|<ul><li>[lj-653](https://github.com/LuaJIT/LuaJIT/issues/653)</li><li>[lj-654](https://github.com/LuaJIT/LuaJIT/issues/654)</li></ul>|any|OSX|||
|[f47c864b](https://github.com/LuaJIT/LuaJIT/commit/f47c864b)|Bump copyright date.||any|any|||
|[31343597](https://github.com/LuaJIT/LuaJIT/commit/31343597)|Fix trace exit register dump for some archs.||arm64/mips/mips64/x64|any|||
|[ee855749](https://github.com/LuaJIT/LuaJIT/commit/ee855749)|Documentation cleanup.|<ul><li>[lj-600](https://github.com/LuaJIT/LuaJIT/issues/600)</li><li>[lj-618](https://github.com/LuaJIT/LuaJIT/issues/618)</li></ul>|any|any|||
|[56c04acc](https://github.com/LuaJIT/LuaJIT/commit/56c04acc)|FFI: Fix recording of union initialization.|[lj-650](https://github.com/LuaJIT/LuaJIT/pull/650)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/pull/650#issue-546000465)||
|[d67ff15a](https://github.com/LuaJIT/LuaJIT/commit/d67ff15a)|x64: Fix __call metamethod return dispatch.|<ul><li>[lj-636](https://github.com/LuaJIT/LuaJIT/pull/636)</li><li>[gh-4518](https://github.com/tarantool/tarantool/issues/4518)</li><li>[gh-4649](https://github.com/tarantool/tarantool/issues/4649)</li></ul>|x86 (on x64)|any||[1672bdc0](https://github.com/tarantool/luajit/commit/1672bdc0)|
|[377a8488](https://github.com/LuaJIT/LuaJIT/commit/377a8488)|Fix binary number literal parsing.||any|any|||
|[a50262c4](https://github.com/LuaJIT/LuaJIT/commit/a50262c4)|Fix warning.||any|OSX/BSD/Solaris/Cygwin|||
|[7aa3e313](https://github.com/LuaJIT/LuaJIT/commit/7aa3e313)|Fix warning.||any|any|||
|[05046655](https://github.com/LuaJIT/LuaJIT/commit/05046655)|Minor changes and https-ify links.||any|any|||
|[5c46f477](https://github.com/LuaJIT/LuaJIT/commit/5c46f477)|Fix snapshot PC when linking to BC_JLOOP that was a BC_RET*.|<ul><li>[lj-615](https://github.com/LuaJIT/LuaJIT/issues/615)</li><li>[lj-624](https://github.com/LuaJIT/LuaJIT/issues/624)</li></ul>|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/files/5310519/test.zip)||
|[de6b1a11](https://github.com/LuaJIT/LuaJIT/commit/de6b1a11)|Ensure full init of IR_NOP instructions.|[lj-624](https://github.com/LuaJIT/LuaJIT/issues/624)|any|any|||
|[e9af1abe](https://github.com/LuaJIT/LuaJIT/commit/e9af1abe)|Add support for full-range 64 bit lightuserdata.|<ul><li>[lj-49](https://github.com/LuaJIT/LuaJIT/issues/49)</li><li>[lj-450](https://github.com/LuaJIT/LuaJIT/issues/450)</li><li>[lj-230](https://github.com/LuaJIT/LuaJIT/pull/230)</li><li>[lj-328](https://github.com/LuaJIT/LuaJIT/pull/328)</li><li>[lj-329](https://github.com/LuaJIT/LuaJIT/pull/329)</li><li>[lj-341](https://github.com/LuaJIT/LuaJIT/pull/341)</li><li>[gh-2712](https://github.com/tarantool/tarantool/issues/2712)</li></ul>|any|any||[2cacfa8e](https://github.com/tarantool/luajit/commit/2cacfa8e)|
|[e67e2040](https://github.com/LuaJIT/LuaJIT/commit/e67e2040)|ARM64: Followup fix for exit branch patching.|[lj-623](https://github.com/LuaJIT/LuaJIT/issues/623)|arm64|any|Follow up for merge commit with [e8ec6fe9](https://github.com/LuaJIT/LuaJIT/commit/e8ec6fe9) ("Prevent patching of the GC exit check branch.")||
|[e8ec6fe9](https://github.com/LuaJIT/LuaJIT/commit/e8ec6fe9)|Prevent patching of the GC exit check branch.|[lj-622](https://github.com/LuaJIT/LuaJIT/issues/622)|||<ul><li>[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/622#issue-708528345)</li><li>[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/622#issuecomment-698635066)</li></ul>||
|[03a7ebca](https://github.com/LuaJIT/LuaJIT/commit/03a7ebca)|x64: Fix 64 bit shift code generation.||x64|any|[from the mailing list](https://www.freelists.org/post/luajit/With-luajit-O3-repeated-invocations-of-a-function-unexpectedly-return-different-values)||
|[dd0f09f9](https://github.com/LuaJIT/LuaJIT/commit/dd0f09f9)|Another fix for lua_yield() from C hook.||any/LJ_GC64|any|[from the mailing list](https://www.freelists.org/archives/luajit/09-2020/bineNUs3CfygB.bin) (it is just a file with C code)||
|[881d02d3](https://github.com/LuaJIT/LuaJIT/commit/881d02d3)|Mark CONV as non-weak, to prevent elimination of its side-effect.||any|any|||
|[dd5032ed](https://github.com/LuaJIT/LuaJIT/commit/dd5032ed)|Fix lua_yield() from C hook.||any/LJ_GC64|any|[from the mailing list](https://www.freelists.org/post/luajit/BUG-Unable-to-yield-in-a-debug-hook-in-latest-21-beta)||
|[412d5a40](https://github.com/LuaJIT/LuaJIT/commit/412d5a40)|DynASM/x86: Fix VREG support.|[lj-617](https://github.com/LuaJIT/LuaJIT/issues/617)|x86|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/617#issue-699668491)||
|[90e65514](https://github.com/LuaJIT/LuaJIT/commit/90e65514)|Limit path length passed to C library loader.||any|any|||
|[ff1e72ac](https://github.com/LuaJIT/LuaJIT/commit/ff1e72ac)|LJ_GC64: Always snapshot functions for non-base frames.|[lj-611](https://github.com/LuaJIT/LuaJIT/issues/611)|any/LJ_GC64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/611#issuecomment-679228156)||
|[e296f56b](https://github.com/LuaJIT/LuaJIT/commit/e296f56b)|Call error function on rethrow after trace exit.|[lj-603](https://github.com/LuaJIT/LuaJIT/issues/603)|arm/mips/ppc/x86|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/603#issue-656251924)||
|[12ab5969](https://github.com/LuaJIT/LuaJIT/commit/12ab5969)|Fix handling of errors during snapshot restore.|[lj-603](https://github.com/LuaJIT/LuaJIT/issues/603)|any|any|||
|[2211f6f9](https://github.com/LuaJIT/LuaJIT/commit/2211f6f9)|ARM: Ensure relative GG_State element alignment differently.|[lj-608](https://github.com/LuaJIT/LuaJIT/issues/608)|arm|any|||
|[c4b1e0fe](https://github.com/LuaJIT/LuaJIT/commit/c4b1e0fe)|Fix Makefile dependencies.|[lj-546](https://github.com/LuaJIT/LuaJIT/pull/546)|any|any|||
|[570e758c](https://github.com/LuaJIT/LuaJIT/commit/570e758c)|Handle old OSX/iOS without getentropy().|[lj-602](https://github.com/LuaJIT/LuaJIT/issues/602)|any|OSX/iOS|||
|[7eb96843](https://github.com/LuaJIT/LuaJIT/commit/7eb96843)|Add FAQ about sandboxing. Minor fixes.|[lj-600](https://github.com/LuaJIT/LuaJIT/issues/600)|any|any|||
|[53f82e6e](https://github.com/LuaJIT/LuaJIT/commit/53f82e6e)|Fix frame traversal for __gc handler frames.|[lj-601](https://github.com/LuaJIT/LuaJIT/issues/601)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/601#issue-655086702)|[6008b0ae](https://github.com/tarantool/luajit/commit/6008b0ae)|
|[384d6d56](https://github.com/LuaJIT/LuaJIT/commit/384d6d56)|Fix Clang build.||any|any|||
|[18eef08f](https://github.com/LuaJIT/LuaJIT/commit/18eef08f)|Android/ARM: Fix build with recent NDK.|[lj-594](https://github.com/LuaJIT/LuaJIT/issues/594)|arm|Android|||
|[e1e3034c](https://github.com/LuaJIT/LuaJIT/commit/e1e3034c)|Fix compiler warning.||any|any|||
|[5ef9e452](https://github.com/LuaJIT/LuaJIT/commit/5ef9e452)|Fix OSX build.|[lj-592](https://github.com/LuaJIT/LuaJIT/issues/592)|any|OSX/BSD/Solaris/Cygwin|||
|[67654be5](https://github.com/LuaJIT/LuaJIT/commit/67654be5)|Follow-up fix for iOS build.||any|iOS|||
|[2e2fb8f6](https://github.com/LuaJIT/LuaJIT/commit/2e2fb8f6)|OSX/iOS: Handle iOS simulator and ARM64 Macs.|[gh-6065](https://github.com/tarantool/tarantool/issues/6065)|arm64|OSX/iOS||[931e94d2](https://github.com/tarantool/luajit/commit/931e94d2)|
|[471f8936](https://github.com/LuaJIT/LuaJIT/commit/471f8936)|Fix pointer check for non-GC64 mode.||any|Windows|Note: see also [this thread in ML](https://www.freelists.org/post/luajit/Provide-error-outputdetails-upon-luaL-newstate-failures)||
|[17fb96d9](https://github.com/LuaJIT/LuaJIT/commit/17fb96d9)|Windows: Fix NtAllocateVirtualMemory prototype.||any|Windows|Note: see also [this thread in ML](https://www.freelists.org/post/luajit/Provide-error-outputdetails-upon-luaL-newstate-failures)||
|[2e68e1fc](https://github.com/LuaJIT/LuaJIT/commit/2e68e1fc)|Add jit.security().||any|any|||
|[ff34b48d](https://github.com/LuaJIT/LuaJIT/commit/ff34b48d)|Redesign and harden string interning.|<ul><li>[lj-168](https://github.com/LuaJIT/LuaJIT/issues/168)</li><li>[lj-171](https://github.com/LuaJIT/LuaJIT/issues/171)</li><li>[lj-169](https://github.com/LuaJIT/LuaJIT/pull/169)</li><li>[lj-174](https://github.com/LuaJIT/LuaJIT/pull/174)</li><li>[lj-243](https://github.com/LuaJIT/LuaJIT/pull/243)</li><li>[lj-247](https://github.com/LuaJIT/LuaJIT/pull/247)</li><li>[lj-294](https://github.com/LuaJIT/LuaJIT/pull/294)</li></ul>|any|any|[from the lj-174 PR](https://gist.github.com/funny-falcon/685dbfaea16b5919e6c84ab1b156d2f6)|partially applied by [61404040](https://github.com/tarantool/luajit/commit/61404040)|
|[a44f53ac](https://github.com/LuaJIT/LuaJIT/commit/a44f53ac)|Use a securely seeded global PRNG for the VM.|<ul><li>[lj-284](https://github.com/LuaJIT/LuaJIT/issues/284)</li><li>[lj-285](https://github.com/LuaJIT/LuaJIT/issues/285)</li></ul>|||||
|[34e53736](https://github.com/LuaJIT/LuaJIT/commit/34e53736)|Cleanup some arch defines and fix builds.||any|POSIX/Solaris|||
|[d333b1a6](https://github.com/LuaJIT/LuaJIT/commit/d333b1a6)|ARM: Implement FLOAD from GG_State.|[lj-226](https://github.com/LuaJIT/LuaJIT/issues/226)|arm/LJ_GC64|any|||
|[8ae5170c](https://github.com/LuaJIT/LuaJIT/commit/8ae5170c)|Improve assertions.||any|any|||
|[f5b0fff5](https://github.com/LuaJIT/LuaJIT/commit/f5b0fff5)|Fix debug.debug() for non-string errors.|[lj-586](https://github.com/LuaJIT/LuaJIT/issues/586)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/586#issue-633253677)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[1a4ff131](https://github.com/LuaJIT/LuaJIT/commit/1a4ff131)|Optimize table length computation with hinting.||any|any|||
|[b2307c8a](https://github.com/LuaJIT/LuaJIT/commit/b2307c8a)|Remove pow() splitting and cleanup backends.|[lj-9](https://github.com/LuaJIT/LuaJIT/issues/9)|any|any|||
|[5655be45](https://github.com/LuaJIT/LuaJIT/commit/5655be45)|Cleanup math function compilation and fix inconsistencies.||any|any|||
|[2f3f0788](https://github.com/LuaJIT/LuaJIT/commit/2f3f0788)|Fix bytecode register allocation for comparisons.|[gh-6227](https://github.com/tarantool/tarantool/issues/6227)|any|any||[66c6d16d](https://github.com/tarantool/luajit/commit/66c6d16d)|
|[d75e2627](https://github.com/LuaJIT/LuaJIT/commit/d75e2627)|Don't compile math.modf() anymore.||any|any|||
|[03208c81](https://github.com/LuaJIT/LuaJIT/commit/03208c81)|Fix math.min()/math.max() inconsistencies.||any|any|||
|[1e6e8aaa](https://github.com/LuaJIT/LuaJIT/commit/1e6e8aaa)|Fix narrowing of unary minus.||any|any|||
|[0eddcbea](https://github.com/LuaJIT/LuaJIT/commit/0eddcbea)|Cleanup CPU detection and tuning for old CPUs.|[lj-24](https://github.com/LuaJIT/LuaJIT/issues/24)|arm/mips/ppc/x64/x86|any|||
|[5bf0da3d](https://github.com/LuaJIT/LuaJIT/commit/5bf0da3d)|ARM64: Fix {AHUV}LOAD specialized to nil/false/true.||arm64|any|Note: see also [this PR](https://github.com/openresty/luajit2/pull/94)||
|[ae20998f](https://github.com/LuaJIT/LuaJIT/commit/ae20998f)|ARM, ARM64, PPC: Fix TSETR fallback.|<ul><li>[lj-583](https://github.com/LuaJIT/LuaJIT/pull/583)</li><li>[gh-6084](https://github.com/tarantool/tarantool/issues/6084)</li></ul>|arm/arm64/ppc|any|[from the original PR](https://github.com/LuaJIT/LuaJIT/pull/583#issue-417727765)|[dd75470e](https://github.com/tarantool/luajit/commit/dd75470e)|
|[322db020](https://github.com/LuaJIT/LuaJIT/commit/322db020)|Remove unused file.||ppcspe|any|||
|[cc4bbec4](https://github.com/LuaJIT/LuaJIT/commit/cc4bbec4)|FFI: Always fall back to metamethods for cdata length/concat.||any|any|[from the mailing list](https://www.freelists.org/post/luajit/cdata-concatenation)||
|[92c011b5](https://github.com/LuaJIT/LuaJIT/commit/92c011b5)|Windows: Make actual use of internal allocator optimization.|[lj-580](https://github.com/LuaJIT/LuaJIT/issues/580)|any|Windows|||
|[179cf2eb](https://github.com/LuaJIT/LuaJIT/commit/179cf2eb)|Fix overflow check in unpack().|[lj-574](https://github.com/LuaJIT/LuaJIT/pull/574)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/pull/574#issue-403133131)||
|[db0b7ec1](https://github.com/LuaJIT/LuaJIT/commit/db0b7ec1)|Fix Windows make clean.|[lj-561](https://github.com/LuaJIT/LuaJIT/issues/561)|any|Windows|||
|[9143e864](https://github.com/LuaJIT/LuaJIT/commit/9143e864)|FFI/ARM64: Fix pass-by-value struct calling conventions.|[lj-565](https://github.com/LuaJIT/LuaJIT/issues/565)|arm64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/565#issue-581974876)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[e613105c](https://github.com/LuaJIT/LuaJIT/commit/e613105c)|Fix write barrier for lua_setupvalue() and debug.setupvalue().||any|any||[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[0ad60ccb](https://github.com/LuaJIT/LuaJIT/commit/0ad60ccb)|Make string to number conversions fail on NUL char.|<ul><li>[lj-558](https://github.com/LuaJIT/LuaJIT/pull/558)</li><li>[gh-4773](https://github.com/tarantool/tarantool/issues/4773)</li></ul>|any|any|[from the PR to LuaJIT](https://github.com/LuaJIT/LuaJIT/pull/558#issue-374459582)|[c6330044](https://github.com/tarantool/luajit/commit/c6330044)|
|[522d2073](https://github.com/LuaJIT/LuaJIT/commit/522d2073)|x86/x64: Fix loop realignment.|[lj-556](https://github.com/LuaJIT/LuaJIT/issues/556)|x86/x64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/556#issue-558543081)||
|[bd907032](https://github.com/LuaJIT/LuaJIT/commit/bd907032)|Documentation cleanup.||any|any|||
|[18c9cf7d](https://github.com/LuaJIT/LuaJIT/commit/18c9cf7d)|Fix POSIX install with missing or incompatible ldconfig.|<ul><li>[lj-515](https://github.com/LuaJIT/LuaJIT/issues/515)</li><li>[lj-552](https://github.com/LuaJIT/LuaJIT/issues/552)</li></ul>|any|POSIX|||
|[62903bac](https://github.com/LuaJIT/LuaJIT/commit/62903bac)|Fix C file generation in jit.bcsave.|[lj-551](https://github.com/LuaJIT/LuaJIT/pull/551)|any|any|||
|[38a5ed4b](https://github.com/LuaJIT/LuaJIT/commit/38a5ed4b)|Bump copyright date.||any|any|||
|[981ec8d2](https://github.com/LuaJIT/LuaJIT/commit/981ec8d2)|Remove support for de-facto dead archs.||ppc64|any|||
|[9749952b](https://github.com/LuaJIT/LuaJIT/commit/9749952b)|DynASM/x86: Fix BMI instructions.||x86|any|||
|[54484e25](https://github.com/LuaJIT/LuaJIT/commit/54484e25)|Minor fixes.||any|any|||
|[94d0b530](https://github.com/LuaJIT/LuaJIT/commit/94d0b530)|MIPS: Add MIPS64 R6 port.||mips/mips64|any|||
|[dfa692b7](https://github.com/LuaJIT/LuaJIT/commit/dfa692b7)|Fix string.char() recording with no arguments.||any|any||[f3e49068](https://github.com/tarantool/luajit/commit/f3e49068)|
|[e49863ed](https://github.com/LuaJIT/LuaJIT/commit/e49863ed)|Followup fix for embedded bytecode loader.||any|any|||
|[82033996](https://github.com/LuaJIT/LuaJIT/commit/82033996)|Fix embedded bytecode loader.||any|any|||
|[0bee44c9](https://github.com/LuaJIT/LuaJIT/commit/0bee44c9)|Properly fix pointer diff in string.find().|<ul><li>[gh-4476](https://github.com/tarantool/tarantool/issues/4476)</li><li>[lj-540](https://github.com/LuaJIT/LuaJIT/issues/540)</li></ul>|any|any|<ul><li>[from the Tarantool issue](https://github.com/tarantool/tarantool/issues/4476#issue-489232344)</li><li>[from the LuaJIT issue](https://github.com/LuaJIT/LuaJIT/issues/540#issuecomment-567939376)</li></ul>|[98b1cfcc](https://github.com/tarantool/luajit/commit/98b1cfcc) (via slightly different fix)|
|[bd00094c](https://github.com/LuaJIT/LuaJIT/commit/bd00094c)|x64: Enable LJ_GC64 mode by default.||x64/LJ_GC64|any|||
|[70f4b15e](https://github.com/LuaJIT/LuaJIT/commit/70f4b15e)|FFI: Eliminate hardcoded string hashes.|[lj-242](https://github.com/LuaJIT/LuaJIT/pull/242)|any|any|||
|[92fa45f9](https://github.com/LuaJIT/LuaJIT/commit/92fa45f9)|Fix interaction between profiler hooks and finalizers.|[lj-512](https://github.com/LuaJIT/LuaJIT/issues/512)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/512#issue-478598778)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[9600e431](https://github.com/LuaJIT/LuaJIT/commit/9600e431)|Don't use STRREF for pointer diff in string.find().|<ul><li>[gh-4376](https://github.com/tarantool/tarantool/issues/4376)</li><li>[lj-505](https://github.com/LuaJIT/LuaJIT/issues/505)</li></ul>|any|any|[from the LuaJIT issue](https://github.com/LuaJIT/LuaJIT/issues/505#issue-472277174)|[587532e6](https://github.com/tarantool/luajit/commit/587532e6)|
|[45a7e507](https://github.com/LuaJIT/LuaJIT/commit/45a7e507)|Fix tonumber("-0").|[lj-528](https://github.com/LuaJIT/LuaJIT/issues/528)|any|any|[from the original issue](https://gist.github.com/corsix/1fc9b13a2dd5f3659417b62dd54d4500)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[de48d000](https://github.com/LuaJIT/LuaJIT/commit/de48d000)|Fix hash table chaining (again).|[lj-494](https://github.com/LuaJIT/LuaJIT/issues/494)|any|any|[from the original issue](https://gist.github.com/corsix/1fc9b13a2dd5f3659417b62dd54d4500)|[a7dc9e8d](https://github.com/tarantool/luajit/commit/a7dc9e8d) (not the original patch, but from luaresty repo)|
|[324aef08](https://github.com/LuaJIT/LuaJIT/commit/324aef08)|Typo.||any|any|||
|[41a25efc](https://github.com/LuaJIT/LuaJIT/commit/41a25efc)|Fix declarations of _BitScanForward/_BitScanReverse.|[lj-431](https://github.com/LuaJIT/LuaJIT/issues/431)|any|Windows|||
|[46a1b268](https://github.com/LuaJIT/LuaJIT/commit/46a1b268)|Add stricter check for print() vs. tostring() shortcut.||any|any|[from this gist](https://gist.github.com/Buristan/c140f880b747db3db17051cd33885c5b)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[16e5605e](https://github.com/LuaJIT/LuaJIT/commit/16e5605e)|Prevent integer overflow while parsing long strings.||any|any|||
|[e0388e6c](https://github.com/LuaJIT/LuaJIT/commit/e0388e6c)|Fix stack check when recording BC_VARG.|[gh-4053](https://github.com/tarantool/tarantool/issues/4053)|any|any||[5f0a43ac](https://github.com/tarantool/luajit/commit/5f0a43ac)|
|[1d1bac5a](https://github.com/LuaJIT/LuaJIT/commit/1d1bac5a)|FFI: Add missing write barrier on C library index update.|<ul><li>[gh-3725](https://github.com/tarantool/tarantool/issues/3725)</li><li>[gh-3751](https://github.com/tarantool/tarantool/issues/3751)</li><li>[gh-3840](https://github.com/tarantool/tarantool/issues/3840)</li><li>[gh-3916](https://github.com/tarantool/tarantool/issues/3916)</li></ul>|any|any||[d92380ff](https://github.com/tarantool/luajit/commit/d92380ff)|
|[478bcfe5](https://github.com/LuaJIT/LuaJIT/commit/478bcfe5)|FFI: Workaround for platform dlerror() returning NULL.|[lj-522](https://github.com/LuaJIT/LuaJIT/pull/522)|any|Adroid|||
|[44382e83](https://github.com/LuaJIT/LuaJIT/commit/44382e83)|OSX: Use __thread attribute.|||OSX/OpenBSD|||
|[8961a92d](https://github.com/LuaJIT/LuaJIT/commit/8961a92d)|OSX: Don't set a default MACOSX_DEPLOYMENT_TARGET.|<ul><li>[lj-484](https://github.com/LuaJIT/LuaJIT/issues/484)</li><li>[lj-485](https://github.com/LuaJIT/LuaJIT/pull/485)</li></ul>|any|OSX|||
|[eba58685](https://github.com/LuaJIT/LuaJIT/commit/eba58685)|Build MinGW import library, too.|[lj-514](https://github.com/LuaJIT/LuaJIT/pull/514)|any|Windows|||
|[c43b6a91](https://github.com/LuaJIT/LuaJIT/commit/c43b6a91)|Fix MinGW make clean.||any|Windows|||
|[08272de5](https://github.com/LuaJIT/LuaJIT/commit/08272de5)|Update Android and iOS build docs.|[lj-477](https://github.com/LuaJIT/LuaJIT/issues/477)|any|Android/iOS|||
|[a75d13c6](https://github.com/LuaJIT/LuaJIT/commit/a75d13c6)|Add note about the unsuitabilty of math.random() for crypto.||any|any|||
|[c6c6e3b4](https://github.com/LuaJIT/LuaJIT/commit/c6c6e3b4)|Update MSVC build script and docs.||any|Windows|||
|[3ece3a3e](https://github.com/LuaJIT/LuaJIT/commit/3ece3a3e)|More recent MSVC is partially C99 compliant.||any|Windows|||
|[c4e15b45](https://github.com/LuaJIT/LuaJIT/commit/c4e15b45)|Fix narrowing of conversions to U32.|[lj-524](https://github.com/LuaJIT/LuaJIT/issues/524)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/524#issue-519185975)|[c9588f51](https://github.com/tarantool/luajit/commit/c9588f51)|
|[8755e0b7](https://github.com/LuaJIT/LuaJIT/commit/8755e0b7)|Fix unsinking of 64 bit constants.|[gh-4072](https://github.com/tarantool/tarantool/issues/4072)|any|any|[from the raptorjit PR](https://github.com/raptorjit/raptorjit/pull/246/files#diff-8c286e841a76054e47e6806536146b526d64a42026ac206777bbad9a7245e411)|[a3ba622f](https://github.com/tarantool/luajit/commit/a3ba622f)|
|[20ac817a](https://github.com/LuaJIT/LuaJIT/commit/20ac817a)|Fix bytecode dump unpatching.||any|any|[from the mailing list](https://www.freelists.org/post/luajit/Getting-bad-stringdumps-after-executionJIT)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[0cd643d7](https://github.com/LuaJIT/LuaJIT/commit/0cd643d7)|Fix debug.getinfo() argument check.|<ul><li>[gh-3833](https://github.com/tarantool/tarantool/issues/3833)</li><li>[lj-509](https://github.com/LuaJIT/LuaJIT/issues/509)</li><li>[lj-510](https://github.com/LuaJIT/LuaJIT/pull/510)</li></ul>|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/509#issue-478406435)|[48f463e6](https://github.com/tarantool/luajit/commit/48f463e6)|
|[51e01393](https://github.com/LuaJIT/LuaJIT/commit/51e01393)|MIPS: Fix delay slot hint.|[lj-503](https://github.com/LuaJIT/LuaJIT/pull/503)|mips|any|||
|[d4c0c6e1](https://github.com/LuaJIT/LuaJIT/commit/d4c0c6e1)|Fix TNEW load forwarding with instable types.||any|any|||
|[9bd5a722](https://github.com/LuaJIT/LuaJIT/commit/9bd5a722)|ARM: Fix GCC 7 -Wimplicit-fallthrough warnings.||arm|any|||
|[5802ab56](https://github.com/LuaJIT/LuaJIT/commit/5802ab56)|ARM: Fix condition code check fusion.||arm|any|||
|[b33e3f2d](https://github.com/LuaJIT/LuaJIT/commit/b33e3f2d)|ARM64: Avoid side-effects of constant rematerialization.|<ul><li>[lj-438](https://github.com/LuaJIT/LuaJIT/pull/438)</li><li>[lj-479](https://github.com/LuaJIT/LuaJIT/pull/479)</li></ul>|arm64|any|[from the 438 PR](https://github.com/LuaJIT/LuaJIT/pull/438#issuecomment-416966661)||
|[f0e865dd](https://github.com/LuaJIT/LuaJIT/commit/f0e865dd)|Improve luaL_addlstring().|[lj-464](https://github.com/LuaJIT/LuaJIT/pull/464)|any|any|||
|[fc63c938](https://github.com/LuaJIT/LuaJIT/commit/fc63c938)|Fix os.date() for wider libc strftime() compatibility.|[lj-463](https://github.com/LuaJIT/LuaJIT/issues/463)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/463#issuecomment-452148232)||
|[61464b0a](https://github.com/LuaJIT/LuaJIT/commit/61464b0a)|Fix MinGW build.|[lj-452](https://github.com/LuaJIT/LuaJIT/pull/452)|any|Windows|||
|[5c911998](https://github.com/LuaJIT/LuaJIT/commit/5c911998)|DynASM/MIPS: Fix shadowed variable.|[lj-461](https://github.com/LuaJIT/LuaJIT/issues/461)|mips|any|||
|[20e4c529](https://github.com/LuaJIT/LuaJIT/commit/20e4c529)|DynASM/PPC: Fix shadowed variable.|[lj-461](https://github.com/LuaJIT/LuaJIT/issues/461)|ppc|any|||
|[380e4409](https://github.com/LuaJIT/LuaJIT/commit/380e4409)|Fix overflow of snapshot map offset.||any|any||[059ad9e9](https://github.com/tarantool/luajit/commit/059ad9e9)|
|[3404183e](https://github.com/LuaJIT/LuaJIT/commit/3404183e)|Better detection of MinGW build.||any|Windows|||
|[0a9ff94c](https://github.com/LuaJIT/LuaJIT/commit/0a9ff94c)|Actually implement maxirconst trace limit.|[lj-430](https://github.com/LuaJIT/LuaJIT/issues/430)|any|any||[f08aaf6d](https://github.com/tarantool/luajit/commit/f08aaf6d)|
|[9c1b6378](https://github.com/LuaJIT/LuaJIT/commit/9c1b6378)|MIPS/MIPS64: Fix TSETR barrier (again).|[lj-441](https://github.com/LuaJIT/LuaJIT/issues/441)|mips/mips64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/files/2345867/sources.zip)||
|[646148e7](https://github.com/LuaJIT/LuaJIT/commit/646148e7)|Fix memory probing allocator to check for valid end address, too.|[lj-445](https://github.com/LuaJIT/LuaJIT/issues/445)|any|any|||
|[26f10238](https://github.com/LuaJIT/LuaJIT/commit/26f10238)|DynASM/x86: Fix vroundps/vroundpd encoding.|[lj-437](https://github.com/LuaJIT/LuaJIT/pull/437)|x64/x86|any|||
|[9b410621](https://github.com/LuaJIT/LuaJIT/commit/9b410621)|DynASM: Fix warning.||any|any|||
|[9da06535](https://github.com/LuaJIT/LuaJIT/commit/9da06535)|ARM64: Fix exit stub patching.|<ul><li>[lj-429](https://github.com/LuaJIT/LuaJIT/pull/429)</li><li>[gh-6098](https://github.com/tarantool/tarantool/issues/6098)</li></ul>|arm64|any||[814625fc](https://github.com/tarantool/luajit/commit/814625fc)|
|[c785131c](https://github.com/LuaJIT/LuaJIT/commit/c785131c)|ARM64: Fix write barrier in BC_USETS.|<ul><li>[lj-426](https://github.com/LuaJIT/LuaJIT/issues/426)</li><li>[lj-428](https://github.com/LuaJIT/LuaJIT/pull/428)</li></ul>|arm64|any||[436898f4](https://github.com/tarantool/luajit/commit/436898f4)|
|[c3c54ce1](https://github.com/LuaJIT/LuaJIT/commit/c3c54ce1)|Windows: Add UWP support, part 1.|[lj-411](https://github.com/LuaJIT/LuaJIT/pull/411)|any|Windows|||
|[a5a89ab5](https://github.com/LuaJIT/LuaJIT/commit/a5a89ab5)|From Lua 5.3: assert() accepts any type of error object.|<ul><li>[lj-418](https://github.com/LuaJIT/LuaJIT/issues/418)</li><li>[lj-423](https://github.com/LuaJIT/LuaJIT/pull/423)</li></ul>|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/418#issue-327154209)||
|[55f70823](https://github.com/LuaJIT/LuaJIT/commit/55f70823)|x86: Disassemble FMA3 instructions.|[lj-422](https://github.com/LuaJIT/LuaJIT/pull/422)|x86|any|||
|[cc299958](https://github.com/LuaJIT/LuaJIT/commit/cc299958)|DynASM/x86: Add FMA3 instructions.|[lj-420](https://github.com/LuaJIT/LuaJIT/pull/420)|x86|any|||
|[b025b01c](https://github.com/LuaJIT/LuaJIT/commit/b025b01c)|PPC/NetBSD: Fix endianess check.|[lj-421](https://github.com/LuaJIT/LuaJIT/pull/421)|ppc|NetBSD|||
|[fb5e522f](https://github.com/LuaJIT/LuaJIT/commit/fb5e522f)|x86/x64: Check for jcc when using xor r,r in emit_loadi().|[lj-416](https://github.com/LuaJIT/LuaJIT/issues/416)|x64/x86|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/416#issuecomment-389310896)||
|[f5d424af](https://github.com/LuaJIT/LuaJIT/commit/f5d424af)|FFI: Make FP to U64 conversions match JIT backend behavior.|<ul><li>[lj-415](https://github.com/LuaJIT/LuaJIT/pull/415)</li><li>[lj-761](https://github.com/LuaJIT/LuaJIT/pull/761)</li></ul>|mips/x64/x86|any|some ideas: <ul><li>[from 415](https://github.com/LuaJIT/LuaJIT/pull/415#issuecomment-385867662)</li><li>[from 761](https://github.com/LuaJIT/LuaJIT/pull/761#issue-1034410729)</li></ul>||
|[cf7a0540](https://github.com/LuaJIT/LuaJIT/commit/cf7a0540)|Bump copyright date to 2018.||any|any|||
|[02b52198](https://github.com/LuaJIT/LuaJIT/commit/02b52198)|FFI: Add tonumber() specialization for failed conversions.|<ul><li>[lj-408](https://github.com/LuaJIT/LuaJIT/issues/408)</li><li>[lj-412](https://github.com/LuaJIT/LuaJIT/pull/412)</li></ul>|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/408#issue-304788112)||
|[f3cf0d6e](https://github.com/LuaJIT/LuaJIT/commit/f3cf0d6e)|Give expected results for negative non-base-10 numbers in tonumber().|[lj-413](https://github.com/LuaJIT/LuaJIT/issues/413)|||[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/413#issue-314290447)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[fe651bf6](https://github.com/LuaJIT/LuaJIT/commit/fe651bf6)|DynASM/x86: Add BMI1 and BMI2 instructions.||x86|any|||
|[046129db](https://github.com/LuaJIT/LuaJIT/commit/046129db)|Fix rechaining of pseudo-resurrected string keys.||any|any||[1e3ff0c6](https://github.com/tarantool/luajit/commit/1e3ff0c6)|
|[03cd5aa7](https://github.com/LuaJIT/LuaJIT/commit/03cd5aa7)|Clear stack after print_jit_status() in CLI.|[lj-382](https://github.com/LuaJIT/LuaJIT/issues/382)|any|any|||
|[d4ee8034](https://github.com/LuaJIT/LuaJIT/commit/d4ee8034)|Fix GCC 7 -Wimplicit-fallthrough warnings.||any|any|||
|[b03a56f2](https://github.com/LuaJIT/LuaJIT/commit/b03a56f2)|FFI: Don't assert on #1LL (5.2 compatibility mode only).|[lj-386](https://github.com/LuaJIT/LuaJIT/issues/386)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/386#issue-292268577)||
|[8071aa4a](https://github.com/LuaJIT/LuaJIT/commit/8071aa4a)|MIPS64: Fix soft-float +-0.0 vs. +-0.0 comparison.||mips64|any|||
|[c88602f0](https://github.com/LuaJIT/LuaJIT/commit/c88602f0)|Fix LuaJIT API docs for LUAJIT_MODE_*.|[lj-381](https://github.com/LuaJIT/LuaJIT/pull/381)|any|any|||
|[9eaad857](https://github.com/LuaJIT/LuaJIT/commit/9eaad857)|Fix ARMv8 (32 bit subset) detection.|[lj-380](https://github.com/LuaJIT/LuaJIT/pull/380)|arm|any|||
|[430d9f8f](https://github.com/LuaJIT/LuaJIT/commit/430d9f8f)|Fix string.format("%c", 0).|[lj-378](https://github.com/LuaJIT/LuaJIT/issues/378)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/378#issue-288202123) (Mike's note: ["affects 2.0 only."](https://github.com/LuaJIT/LuaJIT/issues/378#issuecomment-357512437))||
|[58d0dde0](https://github.com/LuaJIT/LuaJIT/commit/58d0dde0)|Fix IR_BUFPUT assembly.|[lj-375](https://github.com/LuaJIT/LuaJIT/issues/375)|any|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/375#issue-284520181)|[ef4fd2d5](https://github.com/tarantool/luajit/commit/ef4fd2d5)|
|[ea7071d3](https://github.com/LuaJIT/LuaJIT/commit/ea7071d3)|MIPS64: Fix xpcall() error case.|[lj-365](https://github.com/LuaJIT/LuaJIT/issues/365)|mips64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/365#issuecomment-345015648)||
|[d417ded1](https://github.com/LuaJIT/LuaJIT/commit/d417ded1)|ARM64: Fix xpcall() error case (really).|<ul><li>[lj-365](https://github.com/LuaJIT/LuaJIT/issues/365)</li>[gh-6093](https://github.com/tarantool/tarantool/issues/6093)<li></li></ul>|arm64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/365#issuecomment-345015648)|[af889e46](https://github.com/tarantool/luajit/commit/af889e46)|
|[7dbf0b05](https://github.com/LuaJIT/LuaJIT/commit/7dbf0b05)|Fix saved bytecode encapsulated in ELF objects.|[lj-366](https://github.com/LuaJIT/LuaJIT/pull/366)|any|POSIX|||
|[33082a6f](https://github.com/LuaJIT/LuaJIT/commit/33082a6f)|ARM64: Fix xpcall() error case.|<ul><li>[lj-365](https://github.com/LuaJIT/LuaJIT/issues/365)</li>[gh-6093](https://github.com/tarantool/tarantool/issues/6093)<li></li></ul>|arm64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/365#issue-274235310)|[4e4e3fd2](https://github.com/tarantool/luajit/commit/4e4e3fd2)|
|[99cdfbf6](https://github.com/LuaJIT/LuaJIT/commit/99cdfbf6)|MIPS64: Fix register allocation in assembly of HREF.|[lj-362](https://github.com/LuaJIT/LuaJIT/pull/362)|mips64|any|[from the original PR](https://gist.github.com/jcowgill/850e445081ace7c04c2fa9fa3b234130)||
|[06cd9fce](https://github.com/LuaJIT/LuaJIT/commit/06cd9fce)|ARM64: Fix assembly of HREFK.|<ul><li>[lj-357](https://github.com/LuaJIT/LuaJIT/issues/357)</li><li>[lj-359](https://github.com/LuaJIT/LuaJIT/pull/359)</li></ul>|ARM64|any|[from the original issue](https://github.com/LuaJIT/LuaJIT/issues/357#issue-263524805)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[9f0caad0](https://github.com/LuaJIT/LuaJIT/commit/9f0caad0)|Fix FOLD rule for strength reduction of widening.||any|any|[from the mailing list](https://www.freelists.org/post/luajit/Luajit-205-crash-on-Windows-710)|[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[850f8c59](https://github.com/LuaJIT/LuaJIT/commit/850f8c59)|LJ_GC64: Make ASMREF_L references 64 bit.||any/LJ_GC64|any|[from the mailing list](https://gist.github.com/agentzh/60b7b3ae8db24934132cbf3978ae5525)||
|[b4ed3219](https://github.com/LuaJIT/LuaJIT/commit/b4ed3219)|LJ_GC64: Fix ir_khash for non-string GCobj.|[lj-356](https://github.com/LuaJIT/LuaJIT/pull/356)|any/LJ_GC64|any|||
|[0c0e7b16](https://github.com/LuaJIT/LuaJIT/commit/0c0e7b16)|DynASM/x86: Fix potential REL_A overflow.||x86|any|||
|[bf12f1da](https://github.com/LuaJIT/LuaJIT/commit/bf12f1da)|MIPS64: Hide internal function.||mips64|any|||
|[05fbdf56](https://github.com/LuaJIT/LuaJIT/commit/05fbdf56)|x64/LJ_GC64: Fix type-check-only variant of SLOAD.|[lj-350](https://github.com/LuaJIT/LuaJIT/pull/350)|x64/LJ_GC64||||
|[71b7bc88](https://github.com/LuaJIT/LuaJIT/commit/71b7bc88)|PPC: Add soft-float support to JIT compiler backend.|[lj-330](https://github.com/LuaJIT/LuaJIT/issues/330)|ppc|any|||
|[6b082485](https://github.com/LuaJIT/LuaJIT/commit/6b082485)|x64/LJ_GC64: Fix fallback case of asm_fuseloadk64().||x64/LJ_GC64|any||[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
|[f3d75075](https://github.com/LuaJIT/LuaJIT/commit/f3d75075)|Use https for freelists.org links.||any|any|||
|[fd37da0d](https://github.com/LuaJIT/LuaJIT/commit/fd37da0d)|PPC: Add soft-float support to interpreter.|[lj-330](https://github.com/LuaJIT/LuaJIT/issues/330)|ppc|any|||
|[7e662e4f](https://github.com/LuaJIT/LuaJIT/commit/7e662e4f)|x64/LJ_GC64: Fix emit_rma().||x64/LJ_GC64|any|||
|[82151a45](https://github.com/LuaJIT/LuaJIT/commit/82151a45)|Modify fix for warning from 'ar'.|[lj-336](https://github.com/LuaJIT/LuaJIT/issues/336)|any|Windows|||
|[6a71e71c](https://github.com/LuaJIT/LuaJIT/commit/6a71e71c)|Remove unused define.|[lj-335](https://github.com/LuaJIT/LuaJIT/pull/335)|any|any|||
|[b0ecc6dd](https://github.com/LuaJIT/LuaJIT/commit/b0ecc6dd)|FreeBSD/x64: Avoid changing resource limits, if not needed.|[lj-333](https://github.com/LuaJIT/LuaJIT/pull/333)|x64|FreeBSD||[46254042](https://github.com/tarantool/luajit/commit/46254042)|
|[a057a07a](https://github.com/LuaJIT/LuaJIT/commit/a057a07a)|MIPS64: Add soft-float support to JIT compiler backend.||mips64|any|||
|[c7c3c4da](https://github.com/LuaJIT/LuaJIT/commit/c7c3c4da)|MIPS: Fix handling of spare long-range jump slots.||mips|any|||
|[7381b620](https://github.com/LuaJIT/LuaJIT/commit/7381b620)|MIPS: Use precise search for exit jump patching.||mips|any|||
|[630ff319](https://github.com/LuaJIT/LuaJIT/commit/630ff319)|Add missing LJ_MAX_JSLOTS check.||any|any||[34330b1](https://github.com/tarantool/tarantool/commit/34330b1)|
