## Summary

Where to push a bugfix? Where to push a feature? How to start a new feature
set? How to publish a release candidate or a release?

The answers are here.

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Status of branches](#status-of-branches)
- [Future (series 1.10)](#future-series-110)
  - [Release 1.10.14](#release-11014)
- [Future (series 2)](#future-series-2)
  - [Release 2.10.1-rc1](#release-2101-rc1)
  - [Release 2.10.1-rc2](#release-2101-rc2)
  - [Release 2.10.1](#release-2101)
  - [Abandon 2.10 feature set](#abandon-210-feature-set)
    - [Reasoning](#reasoning)
  - [Release 2.11.0-rc1](#release-2110-rc1)
  - [Release 2.11.0-rc2](#release-2110-rc2)
  - [Release 2.11.0](#release-2110)
  - [Start 2.12 feature set](#start-212-feature-set)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status of branches

Tarantool evolves in several parallel tracks. A developer looks on it as on
branches in git. A user sees releases, feature sets and release series.

| Git branch | Feature set | Latest pre-release | Latest release |
| ---------- | ----------- | ------------------ | -------------- |
| `1.10`     | `1.10`      | N/A                | `1.10.13`      |
| `2.10`     | `2.10`      | `2.10.0-rc1`       | `2.10.0`       |
| `master`   | `2.11`      | not yet            | not yet        |

Once we released a particular set of features, we generally shouldn't extend it
with new features. It gives the simple rule, what kind of patches should go to
what branches:

| Git branch | Bugfixes? | New features? | Breaking changes? |
| ---------- | --------- | ------------- | ----------------- |
| `1.10`     | Yes       | No            | No                |
| `2.10`     | Yes       | No            | No                |
| `master`   | Yes       | Yes           | No                |

An exception is possible, but it requires explicit agreement of CTO and the
Product Team.

## Future (series 1.10)

### Release 1.10.14

* Checkout the latest `1.10` commit.
* [Generate][generate-changelog] `changelogs/1.10.14.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `1.10.14`.
* Release `1.10.14` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

## Future (series 2)

It is NOT a plan of future (pre-)releases.

It is just easier to describe steps on certain examples, so the author of the
document makes a guess about future (pre-)releases.

The general description of those steps can be found in the [new release
policy][new-release-policy] document (see the 'Development flow' section).

### Release 2.10.1-rc1

* Checkout the latest `2.10` commit.
* [Generate][generate-changelog] `changelogs/2.10.1-rc1.md`.
* Push annotated tag `2.10.1-rc1`.
* Release `2.10.1-rc1` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest pre-release' column in the table in this document.

### Release 2.10.1-rc2

* Checkout the latest `2.10` commit.
* [Generate][generate-changelog] `changelogs/2.10.1-rc2.md`.
* Push annotated tag `2.10.1-rc2`.
* Release `2.10.1-rc2` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest pre-release' column in the table in this document.

### Release 2.10.1

* Checkout the latest `2.10` commit.
* [Generate][generate-changelog] `changelogs/2.10.1.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `2.10.1`.
* Release `2.10.1` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

### Abandon 2.10 feature set

This section assumes that we'll decide to make `2.11.0` the next release, not
`2.10.2`. (Let's change the document if the reality will be different.)

* Remove `2.10` from the tables in this document.
* Don't push bugfixes to `2.10` anymore.

#### Reasoning

Hopefully we'll NOT support `2.10` and `2.11` in parallel. Why?

* All releases of the series 2 are compatible.
* Non-linear release history confuses users.
* It increases amount of maintainers works.

So I assume that we'll stop on some latest `2.10.X` before the `2.11.0`
release.

### Release 2.11.0-rc1

* Checkout the latest `master` commit.
* [Generate][generate-changelog] `changelogs/2.11.0-rc1.md`.
* Push annotated tag `2.11.0-rc1`.
* Release `2.11.0-rc1` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest pre-release' column in the table in this document.

### Release 2.11.0-rc2

* Checkout the latest `master` commit.
* [Generate][generate-changelog] `changelogs/2.11.0-rc2.md`.
* Push annotated tag `2.11.0-rc2`.
* Release `2.11.0-rc2` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest pre-release' column in the table in this document.

### Release 2.11.0

* Checkout the latest `master` commit.
* [Generate][generate-changelog] `changelogs/2.11.0.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `2.11.0`.
* Release `2.11.0` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

### Start 2.12 feature set

* Push the latest `master` to the new `2.11` branch.
* Checkout the `master` back and add a dummy commit.
* Add annotated tag `2.12.0-entrypoint`.
* Add `2.11` branch and change `master` branch in the tables in this document.

[generate-changelog]: https://github.com/tarantool/tarantool/blob/master/doc/changelogs.md#generate-changelog-file
[github-releases]: https://github.com/tarantool/tarantool/releases
[new-release-policy]: https://github.com/tarantool/tarantool/discussions/6182