## Top

| Developer           | Fixed tests |
| ------------------- | ----------- |
| Vladimir Davydov    | 8           |
| Evgeny Mekhanik     | 1           |
| Vladislav Shpilevoy | 2           |
| Serge Petrenko      | 1           |
| Georgiy Lebedev     | 1           |
| Sergey Ostanevich   | 1           |
| Timur Safin         | 1           |
| Alexander Tikhonov  | 1           |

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

Tracked since 2021-11-01. Updated from time to time. Last update 2022-01-03.

<!-- Looked till 2.10.0-beta2-19-g0115aab06. -->

## Criteria

Everything that moves us toward stable tarantool's test suite: it is about
`test/` directory content of tarantool's repository. Say, just disabling a test
is okay to include here. However the list is about unstable tests: ones that
sometimes pass and sometimes fail in given environment.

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
