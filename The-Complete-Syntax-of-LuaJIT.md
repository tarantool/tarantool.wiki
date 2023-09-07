# Extended BNF

**WARNING: Tarantool's developers disclaimer: This wiki page is a slightly modified copy of the missing LuaJIT wiki page taken from [web archive](https://web.archive.org/web/20210924024531/http://wiki.luajit.org/Extended-BNF). It may contain outdated content, use it with caution.**

Here is the complete syntax of LuaJIT in [extended BNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form). (It **does not** describe operator precedences.) It is based on [Section 8 of the Lua 5.1 Reference Manual](https://www.lua.org/manual/5.1/manual.html#8), including [literal extensions for the FFI](https://luajit.org/ext_ffi_api.html#literals) and selectively incorporated features from [Lua 5.2](https://www.lua.org/manual/5.2/manual.html#9).

<pre>
chunk ::= {stat [`<b>;</b>´]} [laststat [`<b>;</b>´]]

block ::= chunk

stat ::= varlist `<b>=</b>´ explist |
         functioncall |
         lua52_label |
         `<b>do</b>´ block `<b>end</b>´ |
         `<b>while</b>´ exp `<b>do</b>´ block `<b>end</b>´ |
         `<b>repeat</b>´ block `<b>until</b>´ exp |
         `<b>if</b>´ exp `<b>then</b>´ block {`<b>elseif</b>´ exp `<b>then</b>´ block} [`<b>else</b>´ block] `<b>end</b>´ |
         `<b>for</b>´ Name `<b>=</b>´ exp `<b>,</b>´ exp [`<b>,</b>´ exp] `<b>do</b>´ block `<b>end</b>´ |
         `<b>for</b>´ namelist `<b>in</b>´ explist `<b>do</b>´ block `<b>end</b>´ |
         `<b>function</b>´ funcname funcbody |
         `<b>local</b>´ `<b>function</b>´ Name funcbody |
         `<b>local</b>´ namelist [`<b>=</b>´ explist]

laststat ::= `<b>return</b>´ [explist] | `<b>break</b>´ | lua52_goto

lua52_goto ::= `<b>goto</b>´ Name

lua52_label ::= `<b>::</b>´ Name `<b>::</b>´

funcname ::= Name {`<b>.</b>´ Name} [`<b>:</b>´ Name]

varlist ::= var {`<b>,</b>´ var}

var ::=  Name | prefixexp `<b>[</b>´ exp `<b>]</b>´ | prefixexp `<b>.</b>´ Name

namelist ::= Name {`<b>,</b>´ Name}

explist ::= {exp `<b>,</b>´} exp

exp ::=  `<b>nil</b>´ | `<b>false</b>´ | `<b>true</b>´ | numeric | String | `<b>...</b>´ | function |
         prefixexp | tableconstructor | exp binop exp | unop exp

numeric ::= FFI_Int64 | FFI_Uint64 | FFI_Imaginary | Number

prefixexp ::= var | functioncall | `<b>(</b>´ exp `<b>)</b>´

functioncall ::=  prefixexp args | prefixexp `<b>:</b>´ Name args

args ::=  `<b>(</b>´ [explist] `<b>)</b>´ | tableconstructor | String

function ::= `<b>function</b>´ funcbody

funcbody ::= `<b>(</b>´ [parlist] `<b>)</b>´ block `<b>end</b>´

parlist ::= namelist [`<b>,</b>´ `<b>...</b>´] | `<b>...</b>´

tableconstructor ::= `<b>{</b>´ [fieldlist] `<b>}</b>´

fieldlist ::= field {fieldsep field} [fieldsep]

field ::= `<b>[</b>´ exp `<b>]</b>´ `<b>=</b>´ exp | Name `<b>=</b>´ exp | exp

fieldsep ::= `<b>,</b>´ | `<b>;</b>´

binop ::= `<b>+</b>´ | `<b>-</b>´ | `<b>*</b>´ | `<b>/</b>´ | `<b>^</b>´ | `<b>%</b>´ | `<b>..</b>´ |
          `<b><</b>´ | `<b><=</b>´ | `<b>></b>´ | `<b>>=</b>´ | `<b>==</b>´ | `<b>~=</b>´ |
          `<b>and</b>´ | `<b>or</b>´

unop ::= `<b>-</b>´ | `<b>not</b>´ | `<b>#</b>´
</pre>