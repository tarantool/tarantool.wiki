# JIT specialization to function vs. specialization to prototype.

Usually, it is advisable to specialize functions as trace constants, since the specialization to prototype requires an additional memory lookup to get the bytecode from the function. But there are also some cases when it is crucial to use specialization to prototype.

Assume the following example, named `trace_holds_upvalue.lua`:
```lua
local function nop() end
local function trace(func_with_uv)
  for _ = 1, 100 do func_with_uv() end
end

local function new_obj()
  local obj = {trace = trace}
  obj.trace(function()
    -- `obj` is an upvalue for this function. If part of `trace`
    -- is compiled with reference of this function, then `obj` is
    -- never collected.
    nop(obj)
  end)
  return obj
end

local weak_tab = setmetatable({}, {__mode = 'v'})
-- Create a trace.
local strong_ref_on_stack = new_obj()
weak_tab.o = strong_ref_on_stack

-- Set GC to the start.
collectgarbage('collect')

-- Remove a single strong reference. Now `obj` must be marked
-- by the GC as dead.
strong_ref_on_stack = nil
collectgarbage('collect')

-- Now `weak.o` should be `nil`, because it was a weak reference,
-- and the object should be collected by the GC.
collectgarbage('collect')
assert(weak_tab.o == nil)
```

When running it with enabled JIT, the last assertion fails:
```
src/luajit: trace_holds_upvalue.lua:33: assertion failed!
```

This happens because there is still the trace that references the anonimous function that is given as an argument to the `obj.trace()` call. This function references the object as an upvalue, so it isn't collected.
```
---- TRACE 1 start trace_holds_upvalue.lua:3
---- TRACE 1 IR
0001    int SLOAD  #3    CI
0002 >  fun SLOAD  #2    T
0003 >  fun EQ     0002  trace_holds_upvalue.lua:8 -- Compare function address.
0004 >  p64 UREFO  trace_holds_upvalue.lua:8  #1
0005    p64 SUB    0004  0000
0006 >  p64 UGT    0005  +80
0007 >  tab ULOAD  0004
0008  + int ADD    0001  +1
0009 >  int LE     0008  +100
0010 ------ LOOP ------------
0011  + int ADD    0008  +1
0012 >  int LE     0011  +100
0013    int PHI    0008  0011
---- TRACE 1 stop -> loop
```

The problem is that the `0003 >  func EQ` assertion guard will always fail since the function is new each time the trace is called. So there will be a side trace with the following IRs:

```
---- TRACE 2 start 1/0 trace_holds_upvalue.lua:3
---- TRACE 2 IR
0001    int SLOAD  #3    CI
0002 >  fun SLOAD  #2    T
0003 >  fun EQ     0002  trace_holds_upvalue.lua:8 -- Compare function address.
0004 >  p64 UREFO  trace_holds_upvalue.lua:8  #1
0005    p64 SUB    0004  0000
0006 >  p64 UGT    0005  +80
0007 >  tab ULOAD  0004
0008  + int ADD    0001  +1
0009 >  int LE     0008  +100
0010 ------ LOOP ------------
0011  + int ADD    0008  +1
0012 >  int LE     0011  +100
0013    int PHI    0008  0011
---- TRACE 2 stop -> loop
```

At this trace, there is the same assertion guard that will always fail. This will lead to ifninite memory growth since the trace and the function with upvalues will never be collected.

The solution is to specialize to the prototype instead, but it is preferable to do this only in cases where the function on a trace is not monomorphic. To track this, each prototype uses the top 3 bits of the `flags` field for the [saturating counter](https://en.wikipedia.org/wiki/Saturation_arithmetic) (0..7). This counter monotonically increments each time the prototype is used for the creation of a function object. If this counter is greater than the `PROTO_CLC_POLY` limit (3 functions created from this prototype), then the specialization to the prototype is chosen.

The trace for the specialization to prototype looks like the following:
```
---- TRACE 3 start 2/0 trace_holds_upvalue.lua:3
---- TRACE 3 IR
0001    int SLOAD  #3    CI
0002 >  fun SLOAD  #2    T
0003    p64 FLOAD  0002  func.pc          -- Load PC address.
0004 >  p64 EQ     0003  [0x60e000000348] -- Compare it with PC address on recording.
0005 >  p64 UREFO  0002  #0
0006    p64 SUB    0005  0000
0007 >  p64 UGT    0006  +72
0008 >  fun ULOAD  0005
0009 >  p64 UREFO  0002  #1
0010    p64 SUB    0009  0000
0011 >  p64 UGT    0010  +80
0012 >  tab ULOAD  0009
0013 >  fun EQ     0008  trace_holds_upvalue.lua:1
0014  + int ADD    0001  +1
0015 >  int LE     0014  +100
0016 ------ LOOP ------------
0017  + int ADD    0014  +1
0018 >  int LE     0017  +100
0019    int PHI    0014  0017
---- TRACE 3 stop -> loop
```

The same logic is applied when an upvalue of a function is recorded. If a prototype of the function is used too many times, then there is no need to constify loaded/stored upvalues for this function.

**NB:** Still, some traces can be compiled with specialization to function when the instruction becomes hot _before_ the `PROTO_CLC_POLY` limit is reached. So several objects may be "leaked" (they will be collected when the prototype is dead and the trace is collected). If you want to prevent such behaviour, you may disable JIT for the closure.