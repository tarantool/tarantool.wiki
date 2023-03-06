## Summary

Where to push a bugfix? Where to push a feature? How to start a new feature
set? How to publish a release candidate or a release?

The answers are here.

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Status of branches](#status-of-branches)
- [1.10 is stopped](#110-is-stopped)
- [Future (series 2)](#future-series-2)
  - [2.10 is stopped](#210-is-stopped)
  - [Release 2.11.0-rc2](#release-2110-rc2)
  - [Release 2.11.0](#release-2110)
- [Future (series 3)](#future-series-3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status of branches

Tarantool evolves in several parallel tracks. A developer looks on it as on
branches in git. A user sees releases, feature sets and release series.

| Git branch       | Feature set | Latest pre-release | Latest release |
| ---------------- | ----------- | ------------------ | -------------- |
| `1.10`           | `1.10`      | N/A                | `1.10.15`      |
| `2.10`           | `2.10`      | `2.10.0-rc1`       | `2.10.5`       |
| `release/2.11.0` | `2.11`      | `2.11.0-rc1`       | not yet        |
| `2.11`           | `2.11`      | `2.11.0-rc1`       | not yet        |
| `master`         | `3.0`       | not yet            | not yet        |

Once we released a particular set of features, we generally shouldn't extend it
with new features. It gives the simple rule, what kind of patches should go to
what branches:

| Git branch       | Low-risk bugfixes? | Bugfixes? | New features? | Breaking changes? |
| ---------------- | ------------------ | --------- | ------------- | ----------------- |
| `1.10`           | No                 | No        | No            | No                |
| `2.10`           | Yes                | Yes       | No            | No                |
| `release/2.11.0` | Yes                | No        | No            | No                |
| `2.11`           | Yes                | Yes       | No            | No                |
| `master`         | Yes                | Yes       | Yes           | No                |

Qualifying a bugfix as low-risk is in responsibility of CTO and the Product
Team.

An exception is possible, but it requires explicit agreement of CTO and the
Product Team.

## 1.10 is stopped

Release 1.10.15 is planned as the last one.

However, we push bugfixes here, because..? Just in case.

## Future (series 2)

It is NOT a plan of future (pre-)releases.

It is just easier to describe steps on certain examples, so the author of the
document makes a guess about future (pre-)releases.

The general description of those steps can be found in the [new release
policy][new-release-policy] document (see the 'Development flow' section).

### 2.10 is stopped

2.10.5 is planned as the last release as the last 2.10.

### Release 2.11.0-rc2

* Checkout the latest `release/2.11.0` commit.
* [Generate][generate-changelog] `changelogs/2.11.0-rc2.md`.
* Push annotated tag `2.11.0-rc2`.
* Release `2.11.0-rc2` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest pre-release' column in the table in this document.

### Release 2.11.0

* Checkout the latest `release/2.11.0` commit.
* [Generate][generate-changelog] `changelogs/2.11.0.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `2.11.0`.
* Release `2.11.0` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

## Future (series 3)

TBD

[generate-changelog]: https://github.com/tarantool/tarantool/blob/master/doc/changelogs.md#generate-changelog-file
[github-releases]: https://github.com/tarantool/tarantool/releases
[new-release-policy]: https://github.com/tarantool/tarantool/discussions/6182
