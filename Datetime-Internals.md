- [Datetime RFC specification](#datetime-rfc-specification)
  - [Third party submodules](#third-party-submodules)
- [New built-in module `datetime`](#new-built-in-module-datetime)
  - [Equivalence of a constructor and `:set{}`](#equivalence-of-a-constructor-and-set)
  - [Equality and relation operations](#equality-and-relation-operations)
  - [`%f` flag support in `date:format()`](#f-flag-support-in-dateformat)
  - [`tz` attribute](#tz-attribute)
  - [Lua intervals](#lua-intervals)
- [Messagepack encoding schema](#messagepack-encoding-schema)
  - [Datetime values encoding](#datetime-values-encoding)
  - [Intervals values encoding](#intervals-values-encoding)
- [Parsing of datetime literals](#parsing-of-datetime-literals)
  - [Datetime parsing with `strptime`-like format](#datetime-parsing-with-strptime-like-format)
- [Huge years extensions](#huge-years-extensions)
- [Relaxed ISO-8601 date/time formats](#relaxed-iso-8601-datetime-formats)
  - [Years](#years)
  - [Time](#time)
  - [Timezone](#timezone)
- [Datetime in SQL](#datetime-in-sql)
  - [Limitations vs ISO SQL](#limitations-vs-iso-sql)
  - [SQL: Datetime operations](#sql-datetime-operations)
  - [SQL built-in function `NOW()`](#sql-built-in-function-now)
  - [SQL built-in function `DATE_PART()`](#sql-built-in-function-date_part)
- [Intervals support in C](#intervals-support-in-c)
- [Updated interval spec](#updated-interval-spec)
  - [`:totable()` method](#totable-method)
  - [Interval arithmetic](#interval-arithmetic)
  - [Arithmetic operations](#arithmetic-operations)
  - [Date adjustions and leap years](#date-adjustions-and-leap-years)
  - [Stringization](#stringization)
- [Intervals in SQL](#intervals-in-sql)
  - [SQL: Current Limitatons](#sql-current-limitatons)
  - [SQL: Interval Operations](#sql-interval-operations)
  - [List of known names of interval attributes](#list-of-known-names-of-interval-attributes)
- [Timezone support](#timezone-support)
  - ["Olson" DB support](#olson-db-support)
  - [Calculated min and max timezone offsets](#calculated-min-and-max-timezone-offsets)
  - [Limitations](#limitations)

Datetime RFC specification
==========================

We tried to follow [RFC](Datetime‐RFC) [in Russian] as much as possible, but there were introduced some subtle 
differences comparing to the spec, which, hopefully, have simplified things matter
a bit.

Introduced a new builtin Tarantool module `datetime.lua` for timestamp
and interval types support.

Third party submodules
----------------------

We use 3rd party submodule `c-dt` by Chris Hansen for date/time operations and
for super fast parsing of extended iso-8601 literals. See below for more 
details about iso-8601 extension we employ here.

For simplicity sake we have introduced our own fork of `tarantool/c-dt` 
instead of original `chansen/c-dt` to have better cmake build integration
and to properly hide exported symbols according to our current policy 
(i.e. all exported symbols were renamed to `tnt_*` externally).

New built-in module `datetime`
==============================

> Committed via https://github.com/tarantool/tarantool/pull/6453

* New builtin Tarantool module `datetime` uses cdata type `struct datetime`
  for keeping datetime (timestamp) values;
* Internally Lua module uses a set of `dt_*` functions from 3rd party `c-dt`
  library, but they were renamed to `tnt_dt_*` at the moment of exporting
  from executable - to avoid possible name clashes with external
  libraries.

* We use extended FreeBSD libc `strftime` implementation for formatting of
  datetime values according to flags passed, i.e. `date:format('%FT%T%z')`
  will return something like '1970-01-01T00:00:00+0000', but
  `date:format('%A %d, %B %Y')` will return 'Thursday 01, January 1970'.
  > See more details about `strftime` extensions introduced.

* if there is no format provided then we use default `tnt_datetime_to_string()` 
  function, which converts datetime to their default ISO-8601 output format, i.e.
  `tostring(date)` will return string like "1970-01-01T00:00:00Z"

* There are a number of simplified interfaces:
  - `totable()` for exporting table with attributes names as provided
    by `os.date('*t')`
  - `set()` method provides unified interface to set values using
    the set of attributes as defined above in `totable()`

```lua

local dt

dt = datetime.new {
        nsec      = 123456789,

        sec       = 19,
        min       = 29,
        hour      = 18,

        day       = 20,
        month     = 8,
        year      = 2021,

        tzoffset  = 180
      }

local t = dt:totable()
--[[
{
  sec = 19,
  min = 29,
  wday = 6,
  day = 20,
  nsec = 123456789,
  isdst = false,
  yday = 232,
  tzoffset = 180,
  month = 8,
  year = 2021,
  hour = 18
}
--]]

dt:format()   -- 2021-08-21T14:53:34.032Z
dt:format('%Y-%m-%dT%H:%M:%S')   -- 2021-08-21T14:53:34

dt:set{
      usec      = 123456,

      sec       = 19,
      min       = 29,
      hour      = 18,

      day       = 20,
      month     = 8,
      year      = 2021,

      tzoffset  = 180,
}

dt:set {
        timestamp = 1629476485.124,
        tzoffset  = 180,
}
```

Equivalence of a constructor and `:set{}`
-----------------------------------------
By design, Lua constructor call `date.new()` and call to modifying method
`date:set()` should always produce the same result for the same attribute sets.

It was discovered that this was not the case for `timestamp` and `tzoffset` 
(which were order dependent), so problem has been fixed by
[datetime: make date.new{} and date:set{} equivalent #6821](https://github.com/tarantool/tarantool/pull/6821)

```
tarantool> date.new{tzoffset = '+0800', timestamp = 1630359071}
---
- 2021-08-30T21:31:11+0800
...

tarantool> date.new():set{tzoffset = '+0800', timestamp = 1630359071}
---
- 2021-08-30T21:31:11+0800
...
```

Equality and relation operations
-----------------------------------------
Relation between two dates is determined as relation between their timestamps: `d1` _op_ `d2` == `t1` _op_ `t2`, where `t = d.epoch + d.nsec / 1.0E9`. E.g.

```
tarantool> d1
---
- 1970-01-01T01:00:00+0300
...

tarantool> d2
---
- 1970-01-01T00:00:00+0200
...

tarantool> d1 == d2
---
- true
...
```

Note: in the [Draft RFC](https://github.com/tarantool/tarantool/wiki/Datetime%E2%80%90RFC#%D1%81%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B4%D0%B0%D1%82) it was planned to consider time zone and time offset for equality operator. So, `d1` and `d2` in the example above would not be equal.

`%f` flag support in `date:format()`
------------------------------------

We used FreeBSD/Olson `strftime` code for initial format support in 
`date:format()`, but we had to extend its code to properly support output of
nanoseconds from datetime value. 

We have introduced `%f` for that purpose (similar to Python or Cockroach
extensions), or their width modifier support, to control output
precision for fractional part.

```lua
tarantool> T:format('%d')
---
- '14'
...
tarantool> T:format('%3d')
---
- 3d
...
tarantool> T:format('%3f')
---
- 371
...
tarantool> T:format()
---
- 2021-09-14T12:10:30.371895+0300
...
tarantool> T:format('%FT%T.%f%z')
---
- 2021-09-14T12:10:30.371895+0300
...
```

`tz` attribute
--------------

We used to not support `tz` (timezone name) attribute in Lua datetime
constructor or `:set{}` method. Partial timezone names support has been added
to datetime literals parser since [#7007](https://github.com/tarantool/tarantool/pull/7007), so support of names in 'tz' attribute has been added since
[datetime: handle timezone names in tz #7079](https://github.com/tarantool/tarantool/pull/7079)

```
tarantool> T = date.new{year = 1970, mon = 1, day = 1, 'tz' = 'MSK')
tarantool> T
- 1970-01-01T00:00:00 MSK
```

Lua intervals
-------------

> Committed via https://github.com/tarantool/tarantool/pull/6516

Interval arithmetic called either via `date:add{}` / `date:sub{}`,
methods or via overloaded '+' and '-' operators (`__add`/`_sub` meta-methods).

> There is no special processing for timezone specific
> daylight saving time changes, which impacts result of arithmetic.
> This will be completed after Olsen database support added.

If one needs to control a way arithmetic proceeded for days
of months then there is optional argument to `:add()` or `:sub()`,
which defines how we round day in month after arithmetic
operation:

- 'last' - mode when day snaps to the end of month, if happens:

```
  -- 29.02.2004 -> 31.03.2004
  dt:add{month = 1, adjust = "last" }
```

- 'none' only truncation toward the end of month performed
  (**default mode**):

```
  -- 29.02.* -> 29.03.*
  dt:add{month = 1, adjust = "none" }
```

- 'excess' - overflow mode, without any snap or truncation to
  the end of month, straight addition of days in month, stopping
  over month boundaries if there is less number of days.

```
  dt = new{year = 2004, month = 1, day = 31}
  dt:add{month = 1, adjust = 'excess'} -> 02.03.2004
```

  -- i.e. there were 29 days in February 2004, 2 excessive days
     from original date 31 make result 2nd March 2004

Intervals objects, created via `datetime.interval.new()` call
and table objects with same set of attributes are equivalent for
interval arithmetic and easily exchangeable. i.e.

```
   dt + date.interval.new{year = 1, month = 2}
```
is the same as

```
   dt + {year = 1, month = 2}
```


Messagepack encoding schema
===========================

Datetime values encoding
------------------------

> There was hot discussion of which Messagepack encoding support should be
> selected for datetime data structures. Original MessagePack-ish schema
> was described here - https://github.com/tarantool/tarantool/discussions/6244#discussioncomment-1043990

> But after further evaluations:
> * https://gist.github.com/tsafin/1c8d16395470f57b131094581b8ac705
> * https://github.com/tarantool/tarantool/pull/6688
> it was decided to use less compact, but much faster schema for MessagePack
> serialization of datetime/timestamp values.

> Committed via https://github.com/tarantool/tarantool/pull/6660

Datetime MessagePack serialization schema is MP_EXT extension, which
creates container of 8 or 16 bytes long payload.

```
+---------+--------+===============+-------------------------------+
|0xd7/0xd8|type (4)| seconds (8b)  | nsec; tzoffset; tzindex; (8b) |
+---------+--------+===============+-------------------------------+
```

MessagePack data encoded using fixext8 (0xd7) or fixext16 (0xd8), and may
contain:

- [required] seconds parts as full, unencoded, signed 64-bit integer, stored
  in little-endian order;

- [optional] all the other fields (nsec, tzoffset, tzindex) if any of them
   were having not 0 value. They are packed naturally in little-endian order;

Intervals values encoding
-------------------------

> Serialization for intervals has been added as part of datetime
> SQL support via https://github.com/tarantool/tarantool/pull/6995

MessagePack encoding schema for intervals is a little bit more complex
than one used by datetime values (strictly speaking - they has nothing
in common whatsoever).

The idea is - to save interval as variant of a map with predefined
number of known attributes names, where some attribute might be not
defined so it will be ommitted from generated payload.

```
+------+-----------------------+-----------+---------------+
|MP_EXT|Size of packed interval|MP_INTERVAL|packed interval|
+------+-----------------------+-----------+---------------+
```

Packed interval - packed number of non-zero fields and packed non-null
fields. Each packed field consists of two packed integer values - the
field ID and its value. The number of non-null fields can be zero, in
which case `packed interval` will be just packed integer `0`.

List of IDs:
0 - `year`
1 - `month`
2 - `week`
3 - `day`
4 - `hour`
5 - `minute`
6 - `second`
7 - `nanosecond`
8 - `adjust`

Example of packed interval value:

```
tarantool> I = datetime.interval.new{year = 1, month = 200, day = -77}
---
...

tarantool> I
---
- +1 years, 200 months, -77 days
...

tarantool> M = msgpack.encode(I)
---
...

tarantool> M
---
- "\xC7\v\x06\x04\0\x01\x01\xCC\xC8\x03г\b\x01"
...

tarantool> string.hex(M):gsub("..", "%0 ")
---
- 'c7 0b 06 04 00 01 01 cc c8 03 d0 b3 08 01 '
- 14
...
```

Where:
* `C7` - `MP_EXT`;
* `0B` - size of a packed interval value, 11 bytes;
* `06` - `MP_INTERVAL`;
* `04` - number of defined fields;
* `00` - ID of a field `year`;
* `01` - packed value `1`;
* `01` - ID of a field `month`;
* `CCC8` - packed value `200`;
* `03` - ID of a field `day`;
* `D0B3` - packed value `-77`.
* `08` - ID of a field `adjust`
* `01` - packed value `1` (`DT_LIMIT`)

From there we can see, that the packed interval is actually
`1 year, 200 months and -77 days`.


Parsing of datetime literals
============================

> Committed via https://github.com/tarantool/tarantool/pull/6731

Datetime module provides parse function to create datetime object
given input string.

`datetime.parse` function expect 1 required argument - which is
input string, and set of optional parameters passed as table
in 2nd argument.

Allowed attributes in this optional table are:
* `format` - should be either 'iso8601', 'rfc3339' or `strptime`-like
  format string. [strptime format will be added as part of next
  commit];
* `tzoffset` - to redefine offset of input string value, if there
  is no timezone provided.
* `tz` - human-readable, Olson database, timezone identifier, e.g.
  'Europe/Moscow'. Not yet implemented in this commit.

```lua

tarantool> T = date.parse('1970-01-01T00:00:00Z')

tarantool> T
- 1970-01-01T00:00:00Z

tarantool> T = date.parse('1970-01-01T00:00:00',
                          {format = 'iso8601', tzoffset = 180})

tarantool> T
- 1970-01-01T00:00:00+0300

tarantool> T = date.parse('2017-12-27T18:45:32.999999-05:00',
                          {format = 'rfc3339'})

tarantool> T
- 2017-12-27T18:45:32.999999-0500
```
Implemented according to the RFC https://github.com/tarantool/tarantool/wiki/Datetime%E2%80%90RFC#%D1%8D%D1%82%D0%B0%D0%BF-3-%D0%BF%D0%B0%D1%80%D1%81%D0%B8%D0%BD%D0%B3-%D0%B4%D0%B0%D1%82-%D0%BF%D0%BE-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%83 (see Stage 3 "Этап 3" hidden in details in notes ("заметки") at the end of the document).

Datetime parsing with `strptime`-like format
--------------------------------------------

To parse date/time strings using format string we use
`strptime()` implementation from FreeBSD, which is
modified to use our `struct datetime` data structure.

List of supported format has been extended to include
`%f` which is flag used whenever you need to process
nanoseconds part of datetime value.

> We made sure that every format used by `date:format()` would be accepted
> by `datetime.parse()` constructing the same original value, if possible.

```lua
tarantool> T = date.parse('Thu Jan  1 03:00:00 1970', {format = '%c'})

tarantool> T
- 1970-01-01T03:00:00Z

tarantool> T = date.parse('12/31/2020', {format = '%m/%d/%y'})

tarantool> T
- 2020-12-31T00:00:00Z

tarantool> T = date.parse('1970-01-01T03:00:00.125000000+0300',
                          {format = '%FT%T.%f%z'})
tarantool> T
- 1970-01-01T03:00:00.125+0300
```

Huge years extensions
======================

> c-dt changes committed via https://github.com/tarantool/c-dt/pull/1
> Tarantool core changes committed as part of https://github.com/tarantool/tarantool/pull/6731

For the purposes of parsing datetime intervals with huge years values (i.e. 
before 0001 and after 9999, which are only required by iso-8601) we had to 
change 2 implementations of parsers:

 * Default parser from c-dt
   - new c-dt version created which handles extended years range
     while parse relaxed iso8601 format strings (see more details below);
   - there is family of *checked* versions of functions like 
     `dt_from_ymd_checked` have been added to the `c-dt`. We use them now
     by Lua conversion code to properly handle validation of a 32-bit boundary
     values;
   - So `datetime_parse_full()` method, which is implementing default parser
     has been modified to properly handle huge years values;

 * Format-based (`strptime`-like) parser
   - Our `strptime` implementation has been extended to handle values of years
     longer than 4 digits, or even negative values. Also for consistency with
     default parser it has been extended to understand Zulu ('Z') military zone
     suffix, which may be generated by default stringization routine;

Relaxed ISO-8601 date/time formats
==================================

We support _relaxed_ ISO-8601/RFC339 date formats. Consider RFC-3339 as a
profile of a strict ISO-8601, not major extension. We use c-dt, which is
ISO-8601 conformant in such way that we accept superset of ISO-8601
strings, with a few reasonable extensions.

Few examples for further clarification:

Years
-----

| Basic | Extended | ... | ISO-8601? |
|-------|----------|-----|-----------|
| `20121224` | `2012-12-24` | Calendar date | yes |
| `2012359` | `2012-359` | Ordinal date | yes |
| `2012W521` | `2012-W52-1` | Week date | yes |
| `2012Q485` | `2012-Q4-85` | Quarter date |  |

Modified [`c-dt` parser supports extended years](tarantool/c-dt#1)
values, which are outside of standard [0001 .. 9999] range

| Tarantool extended values |   |
|---------------------------|---|
| `0000-01-01` | `-0001-12-31` |
| `5879611-07-11` | `-5879610-06-22` |

Time
----

| Basic | Extended |
|-------|----------|
| `T12` | N/A |
| `T1230` | `T12:30` |
| `T123045` | `T12:30:45` |
| `T123045.123456789` | `T12:30:45.123456789` |
| `T123045,123456789` | `T12:30:45,123456789` |

The time designator `T` may be omitted. This is exactly how RFC3339 is
different to strict ISO-8601.

Timezone
--------

> We used to not support names for standard time-zones (like `MSK`, or
> `EST`, or `America/New_York` or whatever), but rather we only supported
> numeric offsets.

In a form

| Basic | Extended |
|-------|----------|
| `Z` | N/A |
| `+hh` | N/A |
| `-hhmm` | `-hh:mm` |
| `GMT+h` |  |
| `GMT-hhmm` |  |
| `GMT+h:mm` | `GMT+hh:mm` |
| `UTC-h:mm` | `UTC-hh:mm` |

And relaxed ISO-8601 format is compositions of all relaxed subformats (i.e.
date, time, and timezone) putting them together as:

> {relaxed-date} ( `[Tt ]` {relaxed-time} ( `' '` {lenient-time-zone})? )?

Since [#7007](https://github.com/tarantool/tarantool/pull/7007/) we partially
support timezone names in addition to the timezone offsets. i.e.
- military zone names (i.e. 'Z' for Zulu);
- non-ambiguous timezone abbreviations (e.g. 'MSK', 'CET');

But:
- ambiguous timezone abbreviations (e.g. 'AT' which may be either 'Alaska Time'
  or 'Atlantic Time') will produce error "could not parse '%s' - ambiguous timezone"
- Human-readable timezone names in a form 'Europe/Moscow' will also be
  recognized but not yet fully supported, and generate error 
  "could not parse '%s' - nyi timezone". Full timezone name support to come with
  Olson/tzdata patchset in a future;

```lua
  local date = require('datetime')
  local d2 = date.parse('2000-01-01T02:00:00 MSK')
  local d3 = date.parse('2000-01-01T02:00:00 MSK', {format = '%FT%T %Z'})
```

Datetime in SQL
===============
> SQL support of `datetime` type has been introduced by
> https://github.com/tarantool/tarantool/pull/6908
> https://github.com/tarantool/tarantool/pull/7137

Limitations vs ISO SQL
----------------------

* Tarantool SQL does not support standard data types like `DATE`, `TIME` 
  (with or without timezone), and `TIMESTAMP` (with or without timezone);
* There is no yet support of standard, predefined variables and functions
  like `localtimestamp`, `current_timestamp`;
* Parser does not know how to properly parse and handle `EXTRACT()` function,
  (but there is analogue for that `DATE_PART()`).
* There is no typed `DATETIME` literals support in parser for literals in a form:
  - `TIMESTAMP '1999-10-29 01:30:00 America/Los_Angeles PDT'`
  - `TIMESTAMP WITH TIME ZONE '2004-10-19 10:23:54+02'`
  - `time '04:05'`
  - `time with time zone '04:05:06.789-8'`
  - `DATE '1999-01-08'`

SQL: Datetime operations
------------------------

One could create datetime table field using `DATETIME` type, which is
semantially equivalent to standard `TIMESTAMP WITH TIME ZONE` type.

```
tarantool> create table T2(d datetime primary key);
---
- row_count: 1
...

tarantool> insert into t2 values ('2022-01-01');
---
- null
- 'Type mismatch: can not convert string(''2022-01-01'') to datetime'
...

tarantool> insert into t2 values (cast('2022-01-01' as datetime));
---
- row_count: 1
...

tarantool> select * from t2;
---
- metadata:
  - name: D
    type: datetime
  rows:
  - ['2022-01-01T00:00:00Z']
...
```

There is no implicit cast available from string expression to
datetime expression (dislike convention used by majority of SQL vendors),
so you need to use explicit cast in such cases (from string value to
datetime value).

You could subtract datetime and datetime, datetime and interval, or add
datetime and interval (in any order). Please see examples of such arithmetics below in the [SQL Interval part](#sql-interval-operations).

SQL built-in function `NOW()`
-----------------------------

The `NOW()` function returns the current date and time as a `DATETIME`
value. If this function is called more than once in a query, it returns
the same result until the query completes, unless a yield has occurred.
On yield the value returned by `NOW()` changes.
(For that purpose it uses ev-loop timer, which provies such behaviour
natuarally)

```
tarantool> select now(), now(), now()
---
- metadata:
  - name: COLUMN_1
    type: datetime
  - name: COLUMN_2
    type: datetime
  - name: COLUMN_3
    type: datetime
  rows:
  - ['2022-07-20T19:02:02.010812282+0300', '2022-07-20T19:02:02.010812282+0300', '2022-07-20T19:02:02.010812282+0300']
...
```

SQL built-in function `DATE_PART()`
-----------------------------------

The `DATE_PART()` function returns the requested information from a
`DATETIME` value. It takes two arguments, the first one tells us what
information is being requested, the second is a `DATETIME` value. Here is
a list of supported values of the first argument and what information is
returned:

* `millennium` - milennium
* `century` - century
* `decade` - decade
* `year` - year
* `quarter` - quarter of year
* `month` - month of year
* `week` - week of year
* `day` - day of month
* `dow` - day of week
* `doy` - day of year
* `hour` - hour of day
* `minute` - minute of hour
* `second` - second of min
* `millisecond` - millisecond of second
* `microsecond` - microsecond of second
* `nanosecond` - nanosecond of second
* `epoch` - epoch
* `timezone_offset` - timezone offset

```
tarantool> select date_part('millennium', cast({'year': 2000, 'month': 4, 'day': 5, 'hour': 6, 'min': 33, 'sec': 22, 'ns
ec': 523999111} as datetime));
---
- metadata:
  - name: COLUMN_1
    type: integer
  rows:
  - [2]
...

tarantool> select date_part('day', cast({'year': 2000, 'month': 4, 'day': 5, 'hour': 6, 'min': 33, 'sec': 22, 'nsec': 52
3999111} as datetime));
---
- metadata:
  - name: COLUMN_1
    type: integer
  rows:
  - [5]
...

tarantool> select date_part('nanosecond', cast({'year': 2000, 'month': 4, 'day': 5, 'hour': 6, 'min': 33, 'sec': 22, 'ns
ec': 523999111} as datetime));
---
- metadata:
  - name: COLUMN_1
    type: integer
  rows:
  - [523999111]
...
```

Intervals support in C
======================

> For future Olson/tzdata implementation and for reuse in SQL subsystem we 
> had to move intervals implementation to C from Lua. So we have proceeded set
> of refactoring and changed implementation in https://github.com/tarantool/tarantool/pull/6923

We used to use this data structure for interval support in Lua:

```c++
struct interval {
    /** Duration in seconds. */
    double sec;
    /** Fraction part of duration in seconds. */
    int nsec;
    /** Number of months, if specified. */
    int month;
    /** Number of years, if specified. */
    int year;
    /** Adjustment mode for day in month operations, @sa dt_adjust_t */
    dt_adjust_t adjust;
};
```

You see there were years, months separate, but seconds representing the rest of
subfields. But it has been changed to maintain all fields separately, so
we always keep weeks, days, hours or minutes unchanged:

```c++
struct interval {
    /** Duration in seconds. */
    double sec;
    /** Number of minutes, if specified. */
    double min;
    /** Number of hours, if specified. */
    double hour;
    /** Number of days, if specified. */
    double day;
    /** Number of weeks, if specified. */
    int32_t week;
    /** Number of months, if specified. */
    int32_t month;
    /** Number of years, if specified. */
    int32_t year;
    /** Fraction part of duration in seconds. */
    int32_t nsec;
    /** Adjustment mode for day in month operations, @sa dt_adjust_t */
    dt_adjust_t adjust;
};
```

> You might ask: why there are `int32_t` used by some fields, but `double`s by others?
> We switch to `double` once we need to support range of values wider than +-2billions.
> We would be happily use `int64_t` here instead of `double`, but `int64_t` is boxed 
> in LuaJIT ffi, thus would be increasing GC pressure. So after some benchmarking
> https://gist.github.com/tsafin/618fbf847d258f6e7f5a75fdf9ea945b it was decided that 
> `double` would be fast enough, especially if there AVX enabled in compiler.

Updated interval spec
=====================

`:totable()` method
-------------------

For consistency sake (and to make it more compatible with LuaTest idioms)
we have added to the interval object method ':totable()` which returns
all interval subcomponents as table attributes:

```
tarantool> I = date.interval.new{year = 1, month = 200, day = -77}
---
...

tarantool> I:totable()
---
- adjust: none
  sec: 0
  nsec: 0
  day: -77
  week: 0
  hour: 0
  month: 200
  year: 1
  min: 0
...

```

Interval arithmetic
-------------------

If we need to shift date values by the given period of time we call either 
modifier methods (i.e. `:add` or `:sub`) or apply interval arithmetic using
overloaded `+` (__add) or `-` (__sub) methods.

`:add`/`:sub` modify current object, but `__add`/`__sub` create copy of object
for operation result.

In the interval operation we sequentially calculate each interval subcomponents
heading from largest (year) to smallest (nanosecond):
* `year` - year(s);
* `month` - month(s);
* `week` - week(s);
* `day` - day(s);
* `hour` - hour(s);
* `min` - minute(s);
* `sec` - second(s);
* `nsec` - nanosecond(s).

If results of operation exceed allowed range for any of component then
exception to be raised.

Modifier methods `:add`/`:sub` return `self` object thus it''s possible to chain
their calls together, i.e.

```
-- add 9000 years, 82 months, 5 weeks, 201 days, 183 hours, 292 minutes
-- and 191.001239234 seconds to given date
dt:add{
	year  = 9000,
	month = 82,
	week  = 5,
	day   = 201,
	
	sec   = 191,
	min   = 292,
	hour  = 183,
	
	nsec  = 1239234,
}

dt:sub{
	year  = 9000,
	month = 82,
	week  = 5,
	day   = 201,
	
	sec   = 191,
	min   = 292,
	hour  = 183,
	
	nsec  = 1239234,
}

-- chaining
dt:add{year = 2}:add{month = 2}:sub{day = 2}

-- create a copy of current date, while moving it to the next day
local dt2 = datetime.new(dt:totable()):add{day = 1}
```

Arithmetic operations
---------------------

Date and interval objects may participate in arithmetic operations:
* Sum of 2 intervals is interval object, which fields would be sum of each
  particular components of operands;
* Subtraction is similar to summation above - result is interval object where
  each subcomponent would be result of subtraction of particular fields in
  original operands;
* If you add date and interval then result is a date. Addition to be performed
  in a determined order from largest component (i.e. year) to smallest
  (nanosecond);
* Subtraction of dates to produce an interval object. Difference of 2 time
  moments is performed not as difference of epoch seconds, but as difference 
  of all subcomponents (i.e. years, months, days, hours, minutes and seconds);
* Untyped table object may be used in each context where typed date or interval
  object used if left operand is typed object with overloaded operation of '+'
  or '-'.

Matrix of *addition* operands eligibility and their result type:

|                     | datetime | interval | table    |
|---------------------|----------|----------|----------|
| **datetime**        |          | datetime | datetime |
| **interval**        | datetime | interval | interval |
| **table**           |          |          |          |

Matrix of *subtraction* operands eligibility and their result type:

|                     | datetime | interval | table    |
|---------------------|----------|----------|----------|
| **datetime**        | interval | datetime | datetime |
| **interval**        |          | interval | interval |
| **table**           |          |          |          |


Date adjustions and leap years
------------------------------

It''s always tricky to operate with days if we move date between months of
different lengths. The default mode is - the day number in month of original
date should become the same day but not exceed the length of resultant month.

* 28 February of non-leap year if added +1 year should become 28 February of 
  a leap year;
* Addition of year to the 29 February of a leap year would result with 28 
  February of a non-leap year;

The general rule is as following: addition of months to the date should produce
(if possible) the same day number, if this number is not exceeding number of
days in resultant month. Otherwise it produces the last day in month.

* 31 January + 1 month = 28 or 29 February;
* 30 January + 1 month = 28 or 29 February;
* 29 February + 1 month = 29 march;
* 31 March + 1 month = 30 April.

Optionally you may prefer to use "accountant" logics of operations when month
operations (addition or subtraction) should leave last day in month as last day.
i.e.

* 31 January + 1 month = 28 or 29 February (depending on leap year);
* 29 February + 1 month = 31 March;
* 31 March + 1 month = 30 April;
* 30 April + 1 month = 31 May.

- 28 February 2001 + 1 month = 28 March 2001;
- February 2004 + 1 month = 28 March 2004;

This adjustment option named `adjust` may be passed as additional argument to
`:add`/`:sub` methods or additional argument to interval constructor call.

There are 3 supported `adjust` values:

* `none` last day mode is not maintained, if there is overflow then value is
  truncated to the maximum possible value in month (corresponding to the `c-dt`
  `DT_LIMIT`). This is default mode if not defined otherwise;

```
    -- 29.02.* -> 29.03.*
    dt:add( {month = 1, adjust = "none" } )
```

* `last` last day mode ("accountant" mode) maintained. i.e. last day in original
  month should stay last day in resultant month. This corresponds to `c-dt` 
  `DT_SNAP` mode;

```
-- 28.02.2001 -> 31.03.2001 -- last day in Feb 2001
-- 28.02.2004 -> 28.03.2004 -- not a last day in Feb => no adjustments
-- 29.02.2004 -> 31.03.2001 -- last day in Feb 2004
dt:add( {month = 1,  adjust = "last" } )
```

* `excess` overflow to the next month performed. According to `c-dt` `DT_EXCESS`
  rules.

```
datetime.new({year = 2000, month = 1, day = 31}):add{month = 1, adjust = "excess"}
---
- 2000-03-02T00:00:00Z
```

Stringization
-------------

Intervals show each their subcomponents as negative or positive value. Seconds
and nanoseconds normalized to the human-interpretable form.

* '+1 seconds';
* '+12 hours, 10 minutes, 30 seconds';
* '-20 months, -10 weeks, -8 hours, -10 minutes, -30 seconds';
* '-5000000 years, -20 months, -10 weeks, -8 hours, -10 minutes, -30 seconds';

> NB! There is no yet parser implemented, which would allow to parse
> strings, representing interval values as above back to interval object.

Intervals in SQL
================

> Tarantool supports `INTERVAL` type expressions in SQL since
> https://github.com/tarantool/tarantool/pull/6995

Tarantool supports intervals very differently than that you would expect
after ISO SQL intervals. 

SQL: Current Limitatons
-----------------------

* There is no yet `INTERVAL` literals support in SQL parser, thus there is no
  simple way to create typed interval expression of a form:
  - `SELECT INTERVAL '10 years -11 month -12 days +13:14'`
  - `SELECT INTERVAL '4-2' YEAR TO MONTH`
* There is no `OVERLAPS` predicate support;
* Despite the fact that your could create column of `INTERVAL` type, but
  you could not create index on that column and there is no comparison
  support for interval expressions (neither for maps).

SQL: Interval Operations
------------------------

Similarly to `DATETIME` type, you could define column in a type of 
`INTERVAL`.
```
create table T(d datetime primary key, i interval);

tarantool> insert into T values (cast('2022-02-02T01:01' as datetime), cast({'year': 1, 'month': 1} as interval));
---
- row_count: 1
...

tarantool> select * from t;
---
- metadata:
  - name: D
    type: datetime
  - name: I
    type: interval
  rows:
  - ['2022-02-02T01:01:00Z', '+1 years, 1 months']
...```
```

But dislike `datetime`, `interval` could not be part of an index.

```
tarantool> create table T2(i interval primary key);
---
- null
- 'Can''t create or modify index ''pk_unnamed_T2_1'' in space ''T2'': field type ''interval'' is not supported'
...
```

There is no implicit cast available for conversions to interval from string,
or any other type. But there is explicit cast allowed from maps.
(See example below.)

Intervals might be used in arithmetic operations like `+` or `-` only with
datetime expression or another interval on the other hand:

```
tarantool> select * from t
---
- metadata:
  - name: D
    type: datetime
  - name: I
    type: interval
  rows:
  - ['2022-02-02T01:01:00Z', '+1 years, 1 months']
...

tarantool> select d, d + i, d + cast({'year': 1, 'month': 2} as interval) from t
---
- metadata:
  - name: D
    type: datetime
  - name: COLUMN_1
    type: datetime
  - name: COLUMN_2
    type: datetime
  rows:
  - ['2022-02-02T01:01:00Z', '2023-03-02T01:01:00Z', '2023-04-02T01:01:00Z']
...

tarantool> select i + cast({'year': 1, 'month': 2} as interval) from t
---
- metadata:
  - name: COLUMN_1
    type: interval
  rows:
  - ['+2 years, 3 months']
...

```

List of known names of interval attributes
-----------------------------------------

There is predefined list of know attributes for the map if we
want to convert one to `INTERVAL` expression:

- `year`
- `month`
- `week`
- `day`
- `hour`
- `minute`
- `second`
- `nsec`

```
tarantool> select cast({'year': 1, 'month': 1, 'week': 1, 'day': 1, 'hour': 1, 'min': 1, 'sec': 1, 'nsec': 1} as interval)
---
- metadata:
  - name: COLUMN_1
    type: interval
  rows:
  - ['+1 years, 1 months, 1 weeks, 1 days, 1 hours, 1 minutes, 1 seconds, 1 nanoseconds']
...

tarantool> \set language lua


tarantool> v = {year = 1, month = 1, week = 1, day = 1, hour = 1, min = 1, sec = 1, nsec = 1, adjust = 'none'}
---
...

tarantool> box.execute('select cast(#v as interval);', {{['#v'] = v}})

---
- metadata:
  - name: COLUMN_1
    type: interval
  rows:
  - ['+1 years, 1 months, 1 weeks, 1 days, 1 hours, 1 minutes, 1 seconds, 1 nanoseconds']
...

```

Timezone support
================

> Implemented by https://github.com/tarantool/tarantool/pull/7007 ,
> https://github.com/tarantool/tarantool/pull/7079 ,
> https://github.com/tarantool/tarantool/pull/7130

There are 2 parts of timezone names support we should take care during 
datetime literals parsing:

* Timezone abbreviations support. Like 'MSK' or 'CET'. This list is static 
  and not change offset values (usually);
* And human-readable timezone names, basing on Olson/tzdata rules. And timezone
  offset should be calculated using current Olson rule taken date base
  we see earlier in literal. i.e. it would take into consideration summer time,
  leap year and leap seconds information.

"Olson" DB support
------------------
Tarantool uses IANA tzdata aka Olson DB facilities for timezone
resolution at the moment of parsing of datetime literals or while
parsing `tz` attribute in constructor, or `:set{}` method call.

In addition to the `tzoffset` we provided before, we now define
`tzindex`, the unique index assigned by Tarantool to each known IANA
timezone.

```lua
date = require 'datetime'
tarantool> T = date.parse '2022-01-01T00:00 Europe/Moscow'
---
...

tarantool> T.tzindex
---
- 947
...

tarantool> T.tzoffset
---
- 180
...

tarantool> T.tz
---
- Europe/Moscow
...
```

Now `date.isdst` field (alone and as part of `:totable()` table) is        
correctly calculated using `tzindex` and attributes of the selected        
timezone in the Olson DB timezone.
```
tarantool> require('datetime').parse('2004-06-01T00:00 Europe/Moscow').isdst
---
- true
...

tarantool> require('datetime').parse('2004-12-01T00:00 Europe/Moscow'):totable()
---
- sec: 0
  min: 0
  yday: 336
  day: 1
  nsec: 0
  isdst: false
  wday: 4
  tzoffset: 180
  month: 12
  year: 2004
  hour: 0
...

```

All timezone names and abbreviations, known to the current Tarantool
version are available via `datetime.TZ` bidirectional array.

```lua
print(date.TZ['Europe/Moscow']) -- 947
print(date.TZ[947]) -- Europe/Moscow
```

Calculated min and max timezone offsets
---------------------------------------

See [datetime_cal_tzoffset_range.lua](https://github.com/tarantool/tarantool/wiki/datetime%E2%80%90calc%E2%80%90tzoffset%E2%80%90range)

Limitations
-----------

There were moments in past history, when local mean time in some
partcular zone used timezone offset not representable in whole
minutes, but rather in seconds, i.e. in Moscow before 1918 there
used to be offset +2 hours 31 minutes and 19 seconds. Please see
Olson dump for this period

```
$ ./src/lib/tzcode/install/usr/bin/zdump -c1880,1918 -i Europe/Moscow

TZ="Europe/Moscow"
-       -       +023017 MMT
1916-07-03      00:01:02        +023119 MMT
1917-07-02      00      +033119 MST     1
1917-12-27      23      +023119 MMT
```

Modern tzdata rules do not use such tiny fraction, and all timezones differ
to UTC in units measured in minutes, not seconds. Tarantool datetime uses
minutes internally as units for `tzoffset` so there is some loss of precision
if you try to operate with such ancient timestamps.
