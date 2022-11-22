# Specific upgrade instructions for various Tarantool versions

  * [2.10.1](Fix-wrong-order-of-decimals-and-doubles-in-indices) (fixing possibly wrong order of decimals and doubles in vinyl spaces [#6377](https://github.com/tarantool/tarantool/issues/6377))
  * [1.6.* -> 1.10](Caveats-when-upgrading-from-tarantool-1.6) (some frequent issues with upgrading a really old cluster (1.6) to something more up-to-date, like 1.10)
  * [2.10.[0-3] -> 2.10.4](Fix-illegal-field-type-in-a-space-format-when-upgrading-to-2.10.4) (fix `''`, `'n'`, `'nu'`, `'s'`, `'st'` field types in a space format)