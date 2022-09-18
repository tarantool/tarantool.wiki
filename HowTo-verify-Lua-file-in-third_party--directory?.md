> There is convenient receipt which shows [[How to verify all modified lua files via luachecks?]]. 
> It uses `luacheck` for checking errors in warnings in modified files.

The problem is:
- it ignores all lua files under third_party/ directory, and you may end up with
  modified builtin module breaking Tarantool execution because of obvious problems
  which have been ignored by luacheck.

There is configuration file [`.luacheckrc`](https://github.com/tarantool/tarantool/blob/master/.luacheckrc)
in the repository root which has these lines disabling checks:

https://github.com/tarantool/tarantool/blob/master/.luacheckrc#L33-L50
```lua
exclude_files = {
...
    "third_party/**/*.lua",
...
}
```

Even if we would add the file which we would like to be included, like
```lua
include_files = {
    "**/*.lua",
    "extra/dist/tarantoolctl.in",
    "third_party/lua/want-to-get-checked.lua",
}
```
It would be silently ignored because of a current `luacheck` limitations
(exclusions has precedence over inclusions).

Workaround
==========

We may create another luacheck wrapper, which would use "almost the same"
luacheckrc config file, but with removed rule excluding entire `third_party/`
content, while asking to check particular file:

```sh
#!/bin/bash
gitroot=$(git rev-parse --show-toplevel)
cd $gitroot
tmpfile=$(mktemp /tmp/tluacheck.XXXXXX)
trap "rm -f $tmpfile" 0 2 3 15
grep -v third_party/ .luacheckrc > $tmpfile
luacheck --config $tmpfile --codes $*

```

- we calculate git root of current repository
- go there
- create temporary file to be used as luacheck config
- copy content of current `.luacheckrc` file to the temporary
  config file with exclusion of everything about `third_party/`
- use that temp config for running luacheck.

And viola! 2rd party script could be checked, and not errors will be slipped

```sh
00:26 $ ~/bin/luacheck.sh third_party/lua/want-to-get-checked.lua
Checking third_party/lua/want-to-get-checked.lua             OK

Total: 0 warnings / 0 errors in 1 file
```

Here is a link to the gist of such luacheck wrapper - https://gist.github.com/9d167d57968c4d2664151783448d3269