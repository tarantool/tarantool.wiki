# tarantool.compat

Compat module is basically a global options table with additional
verbose interface and helper functions. There are tree stages of
changing a behavior:
 - old behavior by default
 - new behavior by default
 - new behavior is frozen and the old behavior is removed

On first two stages user can toggle options via interface and change the
behavior according to their needs, on the last stage old behavior is
removed from codebase and option is marked as frozen.
As compat is a global instance, options can be provided by tarantool itself
into it or added in runtime e.g. by external module.

## Basic compat usage
If you want to explicitly secure every behavior in compat, you may do it manually
and then call `get_setup()` to get a Lua command that sets up compat with all
thouse picked options. You should place this commands at the beginning of your
`init.lua`. This way you are guaranteed to get the same behavior on
any other Tarantool version.

## Existing options
* [JSON encode escape forward slash](compat%3Ajson_escape_forward_slash)
* [Lua-YAML prettier multiline
  output](compat%3Ayaml_pretty_multiline)

## Frozen options
Currently there are no frozen options.
