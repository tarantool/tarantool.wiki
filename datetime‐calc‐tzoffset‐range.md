# Calculating tzoffset range

There are historical timezone offsets which are out of modern standard range [-720, 840]. For details see [gh-12417](https://github.com/tarantool/tarantool/issues/12417).

The task is to calculate MIN_TZOFFSET and MAX_TZOFFSET, which are valid for tzdata base used.

* [v1. Parsing tzdata.zi file](#v1-parsing-tzdatazi-file)
* [v2. Parsing zdump output](#v2-parsing-zdump-output)

To install 'our' version of `tzdata.zi` file, go to tz submodule & `make install`. **Note**: datetime module use system version of tzdata to obtain timezone info.

## v1. Parsing tzdata.zi file

The idea is to read zone records from tzdata base ([format description](https://github.com/tarantool/tz/blob/main/tz-how-to.html)),
searching for special first line of the record. The best implementation must handle all lines.

```
#Zone       NAME      STDOFF   RULES FORMAT [UNTIL]
Z     Pacific/Palau   -15:2:4  -       LMT  1844 D 31
```

We search for line with 'old' local mean time (LMT), where offsets from UTC may be out of modern standard range of [-12:00, +14:00] or [-720m, 840m].

```lua
local TZDATA_FILE = '/usr/share/zoneinfo/tzdata.zi'

local ZONE = 'Z'
local NAME = '[%a/_]+'
local STDOFF = '-?[%d:]+'
local RULES = '-'
local FORMAT = 'LMT'
local UNTIL_YEAR = '%d+'

local ZONE_LINE = '^'..ZONE..'%s.*$'
local TARGET_LINE = '^'..ZONE..'%s+('..NAME..')%s+('..STDOFF..')%s+'..
    RULES..'%s+'..FORMAT..'%s+('..UNTIL_YEAR..').*$'

local MIN_TZOFFSET_STD = -12 * 60
local MAX_TZOFFSET_STD = 14 * 60

local log = require('log')
local json = require('json')
local datetime = require('datetime')
local fio = require('fio')

local dump = false
local min_offs, max_offs = 0, 0
local found = {}

local stat = {}
local function inc(name)
    stat[name] = (stat[name] or 0) + 1
end

local function trunc(x)
    if x < 0 then return math.ceil(x) end
    return math.floor(x)
end

local function handle_line(line)
    inc('lines')
    if not string.match(line, ZONE_LINE) then return end
    inc('zone_records')

    local matches = {string.match(line, TARGET_LINE)}
    if dump then
        log.info(json.encode({matches = matches, line = line}))
    end

    if #matches ~= 3 then return end
    inc('target_records')

    local tz, offs_time, lmt_y = matches[1], matches[2], tonumber(matches[3])

    local tcomp = string.split(offs_time, ':')
    if #tcomp < 1 or #tcomp > 3 then
        inc('unexpected_stdoff')
        return
    end

    local h = tonumber(tcomp[1])
    local m = tonumber(tcomp[2] or '0')
    local s = tonumber(tcomp[3] or '0')
    local sign = h < 0 and -1 or 1
    h = h * sign

    local d = datetime.new({hour = h, min = m, sec = s})
    local offs = sign * trunc(d.timestamp / 60)

    if MIN_TZOFFSET_STD <= offs and offs <= MAX_TZOFFSET_STD then return end
    inc('found')
    table.insert(found, {tz = tz, tzoffset = offs, year = lmt_y})
    if min_offs > offs then min_offs = offs end
    if max_offs < offs then max_offs = offs end
end

assert(os.time() - fio.stat(TZDATA_FILE).ctime < 12 * 3600,
    'Forget to make fresh tzdata.zi file?')
local file = assert(io.open(TZDATA_FILE, 'r'))
local line = file:read('*line')
while line ~= nil do
    handle_line(line)
    line = file:read('*line')
end

log.info('stat = %s', json.encode(stat))
if dump then log.info('found = %s', json.encode(found)) end

local items = ''
for _, e in ipairs(found) do
    items = items..('    {tz = \'%s\', tzoffset = %d, year = %d},\n')
        :format(e.tz, e.tzoffset, e.year)
end

log.info([[

#define MAX_TZOFFSET (%d)
#define MIN_TZOFFSET (%d)

MAX_TZOFFSET = %d
MIN_TZOFFSET = %d

local HISTORICAL_TZOFFSET_OUT_OF_STD = {
%s}
]], max_offs, min_offs, max_offs, min_offs, items)
```

Output for 'our' tzdata:

```
stat = {"lines":4437,"zone_records":378,"found":10,"target_records":319}

#define MAX_TZOFFSET (913)
#define MIN_TZOFFSET (-956)

MAX_TZOFFSET = 913
MIN_TZOFFSET = -956

local HISTORICAL_TZOFFSET_OUT_OF_STD = {
    {tz = 'Asia/Manila', tzoffset = -956, year = 1844},
    {tz = 'Pacific/Guam', tzoffset = -861, year = 1844},
    {tz = 'Pacific/Chuuk', tzoffset = -832, year = 1844},
    {tz = 'Pacific/Pohnpei', tzoffset = -807, year = 1844},
    {tz = 'Pacific/Kosrae', tzoffset = -788, year = 1844},
    {tz = 'Pacific/Palau', tzoffset = -902, year = 1844},
    {tz = 'America/Juneau', tzoffset = 902, year = 1867},
    {tz = 'America/Sitka', tzoffset = 898, year = 1867},
    {tz = 'America/Metlakatla', tzoffset = 913, year = 1867},
    {tz = 'America/Yakutat', tzoffset = 881, year = 1867},
}
```

## v2. Parsing zdump output

The script read `zone1970.tab` to get timezone list. Timezone info obtained via `zdump` with default for this tool year range from -500 to 2500. Also it checks timezone presence in `datetime.TZ` index.

```lua
local ZONE_FILE = '/usr/share/zoneinfo/zone1970.tab'
local ZDUMP_OUT_FILE = '/tmp/zdump_out.txt'

local MIN_TZOFFSET_STD = -12 * 60
local MAX_TZOFFSET_STD = 14 * 60

local log = require('log')
local json = require('json')
local datetime = require('datetime')

local dump = false
local min_offs, max_offs = 0, 0
local found = {}

local stat = {min_gmtoff = 0, max_gmtoff = 0}
local function inc(name)
    stat[name] = (stat[name] or 0) + 1
end

local function log_stat()
    log.info('stat = %s', json.encode(stat))
end

local function trunc(x)
    if x < 0 then return math.ceil(x) end
    return math.floor(x)
end

local function handle_zdump_line(zone, line)
    inc('zdump_lines')
    local matches = {string.match(line, ' (%d+) ([-+%d%u]+) isdst=[-]?[01] gmtoff=([-]?%d+)$')}
    if dump then
        log.info(json.encode({line = line, matches = matches}))
    end
    if #matches ~= 3 then return end

    inc('zdump_lines_gmtoff')
    local year = matches[1]
    local z = matches[2]
    local gmtoff = tonumber(matches[3])
    if stat.max_gmtoff < gmtoff then stat.max_gmtoff = gmtoff end
    if stat.min_gmtoff > gmtoff then stat.min_gmtoff = gmtoff end

    local offs = trunc(gmtoff / 60)
    if MIN_TZOFFSET_STD <= offs and offs <= MAX_TZOFFSET_STD then return end
    inc('found')
    log.info('%s: %s year=%d: gmtoff=%d tzoffset=%d', zone, z, year, gmtoff, offs)
    table.insert(found, {tz = zone, tzoffset = offs, year = year})
    if min_offs > offs then min_offs = offs end
    if max_offs < offs then max_offs = offs end
end

local function handle_zdump_file(zone)
    local file = assert(io.open(ZDUMP_OUT_FILE, 'r'))
    local line = file:read('*line')
    while line ~= nil do
        handle_zdump_line(zone, line)
        line = file:read('*line')
    end
    file:close()
end

local function handle_zonetab_line(line)
    inc('zonetab_lines')
    if string.find(line, '#') == 1 then
        inc('zonetab_lines_comment')
        return
    end

    local parts = string.split(line, '\t')
    if dump then
        log.info(json.encode({parts = parts, line = line}))
    end
    if #parts < 3 or #parts > 4 then
        inc('zonetab_lines_unknown')
        return
    end

    local zone = parts[3]
    assert(zone ~= nil)
    inc('zonetab_lines_zone')
    if datetime.TZ[zone] == nil then
        inc('zonetab_lines_zone_unknown')
    end

    local res = os.execute(('zdump -v %s -c "-500,2500" > %s'):format(zone, ZDUMP_OUT_FILE))
    assert(res == 0)
    handle_zdump_file(zone)
end

local file = assert(io.open(ZONE_FILE, 'r'))
local line = file:read('*line')
local c = 0
while line ~= nil do
    handle_zonetab_line(line)
    c = c + 1
    if c % 20 == 0 then log_stat() end
    line = file:read('*line')
end
log_stat()

if dump then log.info('found = %s', json.encode(found)) end

local items = ''
for _, e in ipairs(found) do
    items = items..('    {tz = \'%s\', tzoffset = %d, year = %d},\n')
        :format(e.tz, e.tzoffset, e.year)
end

log.info([[

#define MAX_TZOFFSET (%d)
#define MIN_TZOFFSET (%d)

MAX_TZOFFSET = %d
MIN_TZOFFSET = %d

local HISTORICAL_TZOFFSET_OUT_OF_STD = {
%s}
]], max_offs, min_offs, max_offs, min_offs, items)
```

Output for 'our' tzdata:

```
stat = {"zonetab_lines_comment":36,"found":10,"min_gmtoff":-57360,"zdump_lines_gmtoff":284134,"max_gmtoff":54822,"zdump_lines":286838,"zonetab_lines":374,"zonetab_lines_zone":338}

#define MAX_TZOFFSET (913)
#define MIN_TZOFFSET (-956)

MAX_TZOFFSET = 913
MIN_TZOFFSET = -956

local HISTORICAL_TZOFFSET_OUT_OF_STD = {
    {tz = 'Pacific/Chuuk', tzoffset = -832, year = 1844},
    {tz = 'Pacific/Pohnpei', tzoffset = -807, year = 1844},
    {tz = 'Pacific/Kosrae', tzoffset = -788, year = 1844},
    {tz = 'Pacific/Guam', tzoffset = -861, year = 1844},
    {tz = 'Asia/Manila', tzoffset = -956, year = 1844},
    {tz = 'Pacific/Palau', tzoffset = -902, year = 1844},
    {tz = 'America/Juneau', tzoffset = 902, year = 1867},
    {tz = 'America/Sitka', tzoffset = 898, year = 1867},
    {tz = 'America/Metlakatla', tzoffset = 913, year = 1867},
    {tz = 'America/Yakutat', tzoffset = 881, year = 1867},
}
```