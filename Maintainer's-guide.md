## Summary

Where to push a bugfix? Where to push a feature? How to start a new feature
set? How to publish a release candidate or a release?

The answers are here.

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Status of branches](#status-of-branches)
- [1.10 is stopped](#110-is-stopped)
- [2.10 is on track](#210-is-on-track)
- [2.11 is on track](#211-is-on-track)
- [3.0 is in development](#30-is-in-development)
- [Release cheatsheet](#release-cheatsheet)
  - [Release 2.11.1](#release-2111)
  - [Release 3.0.0-beta1](#release-300-beta1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status of branches

Tarantool evolves in several parallel tracks. A developer looks on it as on
branches in git. A user sees releases, feature sets and release series.

| Git branch       | Feature set | Latest pre-release | Latest release |
| ---------------- | ----------- | ------------------ | -------------- |
| `release/2.10`   | `2.10`      | `2.10.0-rc1`       | `2.10.6`       |
| `release/2.11`   | `2.11`      | `2.11.0-rc2`       | `2.11.0`       |
| `master`         | `3.0`       | not yet            | not yet        |

Once we released a particular set of features, we generally shouldn't extend it
with new features. It gives the simple rule, what kind of patches should go to
what branches:

| Git branch       | Low-risk bugfixes? | Bugfixes? | New features? | Breaking changes?    |
| ---------------- | ------------------ | --------- | ------------- | -------------------- |
| `release/2.10`   | Yes                | No        | No            | No                   |
| `release/2.11`   | Yes                | Yes       | No            | No                   |
| `master`         | Yes                | Yes       | Yes           | Yes (don't go crazy) |

Qualifying a bugfix as low-risk is in responsibility of CTO and the Product
Team.

An exception is possible, but it requires explicit agreement of CTO and the
Product Team.

## 1.10 is stopped

Release 1.10.15 is planned as the last one.

## 2.10 is on track

We push low-risk bugfixes here after CTO and the Product Team approve.

## 2.11 is on track

We push bugfixes here.

## 3.0 is in development

Features and bugfixes go here.

## Release cheatsheet

### Release 2.11.1

* Checkout the latest `release/2.11` commit.
* [Generate][generate-changelog] `changelogs/2.11.1.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `2.11.1`.
* Release `2.11.1` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

### Release 3.0.0-beta1

TBD

[generate-changelog]: https://github.com/tarantool/tarantool/blob/master/doc/changelogs.md#generate-changelog-file
[github-releases]: https://github.com/tarantool/tarantool/releases
