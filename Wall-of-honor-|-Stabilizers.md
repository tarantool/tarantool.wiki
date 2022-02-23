## Top

| Developer           | Fixed tests |
| ------------------- | ----------- |
| Vladimir Davydov    | 13          |
| Vladislav Shpilevoy | 3           |
| Serge Petrenko      | 3           |
| Georgiy Lebedev     | 2           |
| Evgeny Mekhanik     | 1           |
| Sergey Ostanevich   | 1           |
| Timur Safin         | 1           |
| Alexander Tikhonov  | 1           |
| Yaroslav Lobankov   | 1           |
| Alexander Turenko   | 1           |

## Full

| Developer           | Harvest                                                         | Commit                                                     |
| ------------------- | --------------------------------------------------------------- | ---------------------------------------------------------- |
| Vladimir Davydov    | xlog/panic_on_broken_lsn                                        | [2.10.0-beta1-146-g4336265e5][2.10.0-beta1-146-g4336265e5] |
| Vladimir Davydov    | box-tap/gh-5602-environment-vars-cfg                            | [2.10.0-beta1-147-g3bc176623][2.10.0-beta1-147-g3bc176623] |
| Vladimir Davydov    | box/gh-5998-one-tx-for-ddl-errinj                               | [2.10.0-beta1-148-g1e56b1577][2.10.0-beta1-148-g1e56b1577] |
| Vladimir Davydov    | app/fiber_channel                                               | [2.10.0-beta1-149-g7c3f0b065][2.10.0-beta1-149-g7c3f0b065] |
| Vladimir Davydov    | wal_off/snapshot_stress                                         | [2.10.0-beta1-223-ge0e6fe106][2.10.0-beta1-223-ge0e6fe106] |
| Evgeny Mekhanik     | box/net.box_tx_timeout                                          | [2.10.0-beta1-247-g76f3ea767][2.10.0-beta1-247-g76f3ea767] |
| Vladislav Shpilevoy | replication-luatest/gh_5568_read_only_reason                    | [2.10.0-beta1-252-g5105c2d79][2.10.0-beta1-252-g5105c2d79] |
| Vladimir Davydov    | box/net.box_reconnect_after_gh-3164                             | [2.10.0-beta1-308-gd9b8c0db7][2.10.0-beta1-308-gd9b8c0db7] |
| Vladimir Davydov    | box/func_reload                                                 | [2.10.0-beta1-309-g1b34d3d58][2.10.0-beta1-309-g1b34d3d58] |
| Serge Petrenko      | replication/gh-3160-misc-heartbeats-on-master-changes           | [2.10.0-beta1-318-g8c187df5b][2.10.0-beta1-318-g8c187df5b] |
| Vladislav Shpilevoy | replication-luatest/gh_5568_read_only_reason                    | [2.10.0-beta1-321-ge7f1e2fe7][2.10.0-beta1-321-ge7f1e2fe7] |
| Georgiy Lebedev     | box-tap/gh-6198-max-cnt-of-tuple-fields-insert-overflow-err-msg | [2.10.0-beta1-322-g01ecb9b5c][2.10.0-beta1-322-g01ecb9b5c] |
| Sergey Ostanevich   | replication-luatest/gh_6123_truncate_temp_space                 | [2.10.0-beta1-323-g4df87a197][2.10.0-beta1-323-g4df87a197] |
| Timur Safin         | app-tap/datetime                                                | [2.10.0-beta1-342-gcf2c463e9][2.10.0-beta1-342-gcf2c463e9] |
| Alexander Tikhonov  | replication/long_row_timeout                                    | [2.10.0-beta1-359-g15a268775][2.10.0-beta1-359-g15a268775] |
| Vladimir Davydov    | box-tap/gh-6198-max-cnt-of-tuple-fields-insert-overflow-err-msg | [2.10.0-beta2-9-ge2d6c2605][2.10.0-beta2-9-ge2d6c2605]     |
| Vladimir Davydov    | vinyl/gc                                                        | [2.10.0-beta2-36-gcd9fd77eb][2.10.0-beta2-36-gcd9fd77eb]   |
| Vladimir Davydov    | vinyl/deferred_delete                                           | [2.10.0-beta2-38-g7f8c549b5][2.10.0-beta2-38-g7f8c549b5]   |
| Vladimir Davydov    | vinyl/gh                                                        | [2.10.0-beta2-39-gcc6c328dd][2.10.0-beta2-39-gcc6c328dd]   |
| Vladimir Davydov    | vinyl/gh-4810-dump-during-index-build                           | [2.10.0-beta2-40-g5cd399b77][2.10.0-beta2-40-g5cd399b77]   |
| Georgiy Lebedev     | box-tap/gh-6198-max-cnt-of-tuple-fields-insert-overflow-err-msg | [2.10.0-beta2-42-g41fdd2a88][2.10.0-beta2-42-g41fdd2a88]   |
| Vladimir Davydov    | engine/errinj_ddl                                               | [2.10.0-beta2-43-g197088c3a][2.10.0-beta2-43-g197088c3a]   |
| Serge Petrenko      | replication/gh-5806-xlog-cleanup                                | [2.10.0-beta2-54-gd552a1ed2][2.10.0-beta2-54-gd552a1ed2]   |
| Serge Petrenko      | replication/errinj                                              | [2.10.0-beta2-55-g2b975e499][2.10.0-beta2-55-g2b975e499]   |
| Yaroslav Lobankov   | box-luatest/gh_6794_recover_nonmatching_xlogs                   | [2.10.0-beta2-95-g3f86cd045][2.10.0-beta2-95-g3f86cd045]   |
| Vladislav Shpilevoy | replication/election-candidate-promote                          | [2.10.0-beta2-104-g3a1c7b782][2.10.0-beta2-104-g3a1c7b782] |
| Alexander Turenko   | sql-tap/where7, box/varbinary_type                              | [2.10.0-beta2-119-g330100bf2][2.10.0-beta2-119-g330100bf2] |

Tracked since 2021-11-01. Updated from time to time. Last update 2022-02-23.

<!-- Looked till 2.10.0-beta2-132-g3a98e0794. -->

## Criteria

Everything that moves us toward stable tarantool's test suite: it is about
`test/` directory content of tarantool's repository. Say, just disabling a test
is okay to include here. However the list is about unstable tests: ones that
sometimes pass and sometimes fail in given environment.

## Details

Brief description of a fix. Hopefully it'll allow to spot repeating patterns
and learn from the mistakes.

* Commit: [2.10.0-beta2-36-gcd9fd77eb][2.10.0-beta2-36-gcd9fd77eb].

  Test: vinyl/gc.

  Fixed in: test.

  **Fixes a regression?** Yes. Since 2.1.1-195-g8e429f4b7 ('wal: remove old
  xlog files asynchronously').

  `box.snapshot()` doesn't wait for `unlink` to complete. Make test wait for
  files deletion.

* Commit: [2.10.0-beta2-38-g7f8c549b5][2.10.0-beta2-38-g7f8c549b5].

  Test: vinyl/deferred_delete.

  Fixed in: test.

  **Fixes a regression?** Unknown.

  A secondary index dump completion is not guaranteed at the moment of
  completion of the primary index compaction.

* Commit: [2.10.0-beta2-39-gcc6c328dd][2.10.0-beta2-39-gcc6c328dd].

  Test: vinyl/gh.

  Fixed in: test.

  **Fixes a regression?** Unknown.

  A checkpoint may be already running, so call `box.snapshot()` under
  `pcall()`.

* Commit: [2.10.0-beta2-40-g5cd399b77][2.10.0-beta2-40-g5cd399b77].

  Test: vinyl/gh-4810-dump-during-index-build.

  Fixed in: test.

  **Fixes a regression?** Unknown.

  A fiber that builds an **unique** index during insertion into the space. It
  may fail (it has no `pcall()` guards), while it is okay to use a non-unique
  index in the test.

* Commit: [2.10.0-beta2-42-g41fdd2a88][2.10.0-beta2-42-g41fdd2a88].

  Test: box-tap/gh-6198-max-cnt-of-tuple-fields-insert-overflow-err-msg.

  Fixed in: test + errinj.

  **Fixes a regression?** No. The test was problematic since its introduction
  in 2.10.0-beta1-314-g33334f305 ('box: fix tuple field count overflow
  handling').

  Use errinj to test an extremal condition: a tuple with 2^31-1 fields.
  Otherwise the test consumes a lot of memory (~6 GiB) and works unstable.

* Commit: [2.10.0-beta2-43-g197088c3a][2.10.0-beta2-43-g197088c3a].

  Test: test/engine/errinj_ddl.

  Fixed in: test.

  **Fixes a regression?** Yes. Since 2.8.0-217-gd11fb3061 ('box: change
  ER_TUPLE_FOUND message').

  An unique secondary index is building during tuples insertion. The duplicate
  is detected either by the index building or by inserting the tuple. It leads
  to different error messages. The test is changed to accept both variants of
  the message.

* Commit: [2.10.0-beta2-54-gd552a1ed2][2.10.0-beta2-54-gd552a1ed2].

  Test: replication/gh-5806-xlog-cleanup.

  Fixed in: test.

  **Fixes a regression?** Unknown. Likely no.

  test-run waits for the `box.info.status` when starts a server: it should be
  `'running'`, `'hot_standby'` or `'orphan'`. However tarantool goes into the
  `'running'` state after local recovery: it does not wait for upstreams.

  Added `test_run:wait_upstream(<...>)` calls.

* Commit: [2.10.0-beta2-55-g2b975e499][2.10.0-beta2-55-g2b975e499].

  Test: replication/errinj.

  Fixed in: test.

  **Fixes a regression?** No. However the problem is reproduced more frequently
  after 2.10.0-beta2-53-gdacbf708f ('Introduce applier thread').

  Increase timeout until data is replicated from 0.2 seconds to 60 seconds
  (it is `test_run:wait_cond()` default).

* Commit: [2.10.0-beta2-95-g3f86cd045][2.10.0-beta2-95-g3f86cd045].

  Test: box-luatest/gh_6794_recover_nonmatching_xlogs.

  Fixed in: test.

  **Fixes a regression?** No. The problem was introduced in the initial version
  of the test in 2.10.0-beta2-71-g8c8b7739e ('recovery: fix recovering from 1.6
  xlogs/snaps').

  A luatest compatible test starts an instance with expectation that it'll fail
  to bootstrap with particular message in logs. The test doesn't call
  `server:stop()` on it.

  Another test case starts a server with the same `alias` (and so the same
  iproto unix socket). It is possible that tarantool process from the previous
  test doesn't release the socket at the moment.

  The problem is fixed by assigning different aliases for instances in those
  test cases. The alternative fix would be calling `server:stop()` for the
  instance, which is expected to fail.

* Commit: [2.10.0-beta2-104-g3a1c7b782][2.10.0-beta2-104-g3a1c7b782].

  Test: replication/election-candidate-promote.

  Fixed in: tarantool.

  **Fixes a regression?** No.

  libev timer with zero timeout (and without repeats) goes into the pending
  state, not active. Reflect it in assertions.

  Terms:

  * active -- started and not yet been stopped.
  * pending -- has outstanding events, but the callback is not yet been
    invoked.

  In those terms pending is a particular case of active, but from libev point
  of view those are mutually exclusive.

* Commit: [2.10.0-beta2-119-g330100bf2][2.10.0-beta2-119-g330100bf2].

  Test: sql-tap/where7, box/varbinary_type.

  Fixed in: tarantool.

  **Fixes a regression?** No. At least, in practical terms. The problem was
  introduced close to Tarantool/SQL birth in 1.8.0-20-g3189d4f6c ('Fix SELECT
  vdbe to match tarantool data layout').

  Two `memcmp()` results were compared verbatim, while only sign should be
  compared. A particular absolute value is not guaranteed (at least by the
  manual page on Linux).

[2.10.0-beta1-146-g4336265e5]: https://github.com/tarantool/tarantool/commit/4336265e5635e221233b3eb9936bb079fb16c9cb
[2.10.0-beta1-147-g3bc176623]: https://github.com/tarantool/tarantool/commit/3bc176623f19a662cdb022ae99c15cc8afd2bc53
[2.10.0-beta1-148-g1e56b1577]: https://github.com/tarantool/tarantool/commit/1e56b1577a033ed4558111e60091653df15f5201
[2.10.0-beta1-149-g7c3f0b065]: https://github.com/tarantool/tarantool/commit/7c3f0b06512b30f5e95f2668900bce3e504debfb
[2.10.0-beta1-223-ge0e6fe106]: https://github.com/tarantool/tarantool/commit/e0e6fe106d11855631a2673dbc72a670378669aa
[2.10.0-beta1-247-g76f3ea767]: https://github.com/tarantool/tarantool/commit/76f3ea7674edfac0b8322131c0eeb2af4294b3c8
[2.10.0-beta1-252-g5105c2d79]: https://github.com/tarantool/tarantool/commit/5105c2d794b43d6733b3cbcbbbe418fe02d56d79
[2.10.0-beta1-308-gd9b8c0db7]: https://github.com/tarantool/tarantool/commit/d9b8c0db79e7df4a024ca3273f663fd7d68a2d51
[2.10.0-beta1-309-g1b34d3d58]: https://github.com/tarantool/tarantool/commit/1b34d3d58b9f357ebd9d5ce0023c6593259e1796
[2.10.0-beta1-318-g8c187df5b]: https://github.com/tarantool/tarantool/commit/8c187df5bd0522dee7bbbd6c3a621e0f30b5e7c4
[2.10.0-beta1-321-ge7f1e2fe7]: https://github.com/tarantool/tarantool/commit/e7f1e2fe75afba9bdbc9c9cc760bd5287844059c
[2.10.0-beta1-322-g01ecb9b5c]: https://github.com/tarantool/tarantool/commit/01ecb9b5c8aa628119f0328cac6fa1c337772c4f
[2.10.0-beta1-323-g4df87a197]: https://github.com/tarantool/tarantool/commit/4df87a1977acc7f20dc16114628c3ba679face5d
[2.10.0-beta1-342-gcf2c463e9]: https://github.com/tarantool/tarantool/commit/cf2c463e9356cce748e98d5b77a351598156ee9c
[2.10.0-beta1-359-g15a268775]: https://github.com/tarantool/tarantool/commit/15a2687753ca780b657fd18952e2cad632f7f1aa
[2.10.0-beta2-9-ge2d6c2605]: https://github.com/tarantool/tarantool/commit/e2d6c260516c30d33c816b7a6c6c1696e55a39b2
[2.10.0-beta2-36-gcd9fd77eb]: https://github.com/tarantool/tarantool/commit/cd9fd77eb6e578049cae1b1def6deafef45fd717
[2.10.0-beta2-38-g7f8c549b5]: https://github.com/tarantool/tarantool/commit/7f8c549b55c75c8f3fd6f0ce7898c5096b64ed05
[2.10.0-beta2-39-gcc6c328dd]: https://github.com/tarantool/tarantool/commit/cc6c328dd458c2b2b12e4892697f412c2ab86ad1
[2.10.0-beta2-40-g5cd399b77]: https://github.com/tarantool/tarantool/commit/5cd399b7779a204ffd60fd8d5ec4946cfc64236c
[2.10.0-beta2-42-g41fdd2a88]: https://github.com/tarantool/tarantool/commit/41fdd2a8889342750e31d1d85dba24df4e550c33
[2.10.0-beta2-43-g197088c3a]: https://github.com/tarantool/tarantool/commit/197088c3af6439b2e2e6f94d97f5aed728a8c6a0
[2.10.0-beta2-54-gd552a1ed2]: https://github.com/tarantool/tarantool/commit/d552a1ed22359a69261eb0ad6148b660b4ffae71
[2.10.0-beta2-55-g2b975e499]: https://github.com/tarantool/tarantool/commit/2b975e499a46086940af685852aa44ad4f4f520b
[2.10.0-beta2-95-g3f86cd045]: https://github.com/tarantool/tarantool/commit/3f86cd0455273d6a608474d52b4f46c866cf9619
[2.10.0-beta2-104-g3a1c7b782]: https://github.com/tarantool/tarantool/commit/3a1c7b7824df4481c8d70d4867d8af430b6c5b83
[2.10.0-beta2-119-g330100bf2]: https://github.com/tarantool/tarantool/commit/330100bf2c369f0800100680966139806d13fea6
