# Detect lots of deletes and force compaction.
In LSM a deletion internally generates a tombstone. That leads to an expected but not obvious result - after deletion even more space is needed. Of course a compaction process will release the space, but it seems it doesn't start in this simple case.

There are some other connected cases. If we create lots of records, then delete them all and select({}, {limit=1}) - it will take a lot of time since the selection process will read all records and match them with the corresponding tombstones. Note that this happens only with partial cases, but another problem is that selects by secondary indexes are often internally partial..

It's not so simple, but we could invent some heuristics that will launch compaction earlier if it's needed.

Consider also https://github.com/tarantool/tarantool/issues/3225
