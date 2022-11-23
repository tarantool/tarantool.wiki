## Overview

The problem is described in
[#7841](https://github.com/tarantool/tarantool/issues/7841).

If you're upgrading from Tarantool 2.10.3 or older to Tarantool 2.10.4 or
newer, consider the instruction below.

## Am I affected?

A snapshot can be validated against the problem using the following script:

```lua
#!/usr/bin/env tarantool

local xlog = require('xlog')
local json = require('json')

if arg[1] == nil then
    print(('Usage: %s xxxxxxxxxxxxxxxxxxxx.snap'):format(arg[0]))
    os.exit(1)
end

local illegal_types = {
    [''] = true,
    ['n'] = true,
    ['nu'] = true,
    ['s'] = true,
    ['st'] = true,
}

local function report_field_def(name, field_def)
    local msg = 'A field def in a _space entry %q contains an illegal type: %s'
    print(msg:format(name, json.encode(field_def)))
end

local has_broken_format = false

for _, record in xlog.pairs(arg[1]) do
    -- Filter inserts.
    if record.HEADER == nil or record.HEADER.type ~= 'INSERT' then
        goto continue
    end
    -- Filter _space records.
    if record.BODY == nil or record.BODY.space_id ~= 280 then
        goto continue
    end

    local tuple = record.BODY.tuple
    local name = tuple[3]
    local format = tuple[7]

    local is_format_broken = false
    for i, field_def in ipairs(format) do
        if illegal_types[field_def.type] ~= nil then
            report_field_def(name, field_def, 'type')
            is_format_broken = true
        end

        if illegal_types[field_def[2]] ~= nil then
            report_field_def(name, field_def, 2)
            is_format_broken = true
        end

    end

    if is_format_broken then
        has_broken_format = true
        local msg = 'The following _space entry contains illegal type(s): %s'
        print(msg:format(json.encode(record)))
    end
    ::continue::
end

if has_broken_format then
    print('')
    print(('%s has an illegal type in a space format'):format(arg[1]))
    print('It is recommended to proceed with the upgrade instruction:')
    print('https://github.com/tarantool/tarantool/wiki/Fix-illegal-field-type-in-a-space-format-when-upgrading-to-2.10.4')
else
    print('Everything looks nice!')
end

os.exit(has_broken_format and 2 or 0)
```

Example output for a broken snapshot:

```shell
$ ./verify.lua 00000000000002045336.snap
A field def in a _space entry "hehe" contains an illegal type: {"name":"id","type":"st"}
The following _space entry contains illegal type(s): {"HEADER":{"lsn":342,"type":"INSERT","timestamp":1662160874.6816},"BODY":{"space_id":280,"tuple":[589,1,"hehe","memtx",0,{},[{"name":"id","type":"st"}]]}}

00000000000002045336.snap has an illegal type in a space format
It is recommended to proceed with the upgrade instruction:
https://github.com/tarantool/tarantool/wiki/Fix-illegal-field-type-in-a-space-format-when-upgrading-to-2.10.4
```

Example output for a healthy snapshot:

```shell
$ ./verify.lua 00000000000002045337.snap 
Everything looks nice!
```

## How to fix an application

Add the following code into application's instance file. The instance file is
called `init.lua` for a cartridge application.

The code must be placed **before** `box.cfg()`/`vshard.cfg()`/`cartridge.cfg()`
call.

```lua
-- Convert illegal type names in a space format that were
-- allowed before tarantool 2.10.4.

local log = require('log')
local json = require('json')

local transforms = {
    [''] = 'num',
    ['n'] = 'num',
    ['nu'] = 'num',
    ['s'] = 'str',
    ['st'] = 'str',
}

-- The helper for before_replace().
local function transform_field_def(name, field_def, field, new_type)
    local field_def_old_str = json.encode(field_def)
    field_def[field] = new_type
    local field_def_new_str = json.encode(field_def)

    local msg = 'Transform a field def in a _space entry %q: %s -> %s'
    log.info(msg:format(name, field_def_old_str, field_def_new_str))
end

-- _space trigger.
local function before_replace(_, tuple)
    if tuple == nil then return tuple end

    local name = tuple[3]
    local format = tuple[7]

    -- Update format if necessary.
    local is_format_changed = false
    for i, field_def in ipairs(format) do
        local new_type = transforms[field_def.type]
        if new_type ~= nil then
            transform_field_def(name, field_def, 'type', new_type)
            is_format_changed = true
        end

        local new_type = transforms[field_def[2]]
        if new_type ~= nil then
            transform_field_def(name, field_def, 2, new_type)
            is_format_changed = true
        end
    end

    -- No changed: skip.
    if not is_format_changed then return tuple end

    -- Rebuild the tuple.
    local new_tuple = tuple:transform(7, 1, format)
    log.info(('Transformed _space entry %s to %s'):format(
        json.encode(tuple), json.encode(new_tuple)))
    return new_tuple
end

-- on_schema_init trigger to set before_replace().
local function on_schema_init()
    box.space._space:before_replace(before_replace)
end

-- Set the trigger on _space.
box.ctl.on_schema_init(on_schema_init)
```

Optionally you can delete the triggers after
`box.cfg()`/`vshard.cfg()`/`cartridge.cfg()`:

```lua
-- Delete the triggers.
box.space._space:before_replace(nil, before_replace)
box.ctl.on_schema_init(nil, on_schema_init)
```

Example for a cartridge application:

```lua
-- <..define before_replace function..>
-- <..define on_schema_init function..>

-- Set the trigger on _space.
box.ctl.on_schema_init(on_schema_init)

-- Init cartridge. The snapshot is recovered while configuration.
cartridge.cfg(<...>)

-- Delete the triggers.
box.space._space:before_replace(nil, before_replace)
box.ctl.on_schema_init(nil, on_schema_init)
```

If anything to replace is found, the trigger will produce logs of the following
kind:

```c
I> Transform a field def in a _space entry "hehe": {"name":"id","type":"st"} -> {"name":"id","type":"str"}
I> Transformed _space entry [589,1,"hehe","memtx",0,{},[{"name":"id","type":"st"}]] to [589,1,"hehe","memtx",0,{},[{"name":"id","type":"str"}]]
```

## How to fix a snapshot

This recipe **is not recommended** for replicasets with more than one instance,
because special measures must be taken into account to don't stuck into a
replication conflict.

However it may be useful for a single-instance application or if you're
replication professional and know what you're doing.

**Caution:** Don't apply the script to individual nodes in a replicaset, it'll
lead to a replication conflict. Add the trigger into application code instead,
to all instances. See the section above for a recipe how to do so.

```lua
#!/usr/bin/env tarantool

-- Convert illegal type names in a space format that were
-- allowed before tarantool 2.10.4.
--
-- The script sets a trigger to replace the illegal types,
-- bootstraps the instance and creates a new snapshot with
-- correct types.

-- <..define before_replace function..>
-- <..define on_schema_init function..>

-- Set the trigger on _space.
box.ctl.on_schema_init(on_schema_init)

-- Recover the snapshot.
box.cfg()

-- Delete the triggers.
box.space._space:before_replace(nil, before_replace)
box.ctl.on_schema_init(nil, on_schema_init)

-- Fake modification to bump LSM to let box.snapshot() actually
-- do a snapshot.
local tuple = box.space._schema:get({'version'})
box.space._schema:replace(tuple)

-- Create the snapshot with the updated data.
box.snapshot()

os.exit()
```
