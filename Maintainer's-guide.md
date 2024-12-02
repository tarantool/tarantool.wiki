## Summary

Where to push a bugfix? Where to push a feature? How to start a new feature
set? How to publish a release candidate or a release?

The answers are here.

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Status of branches](#status-of-branches)
- [1.10 is stopped](#110-is-stopped)
- [2.10 is stopped](#210-is-stopped)
- [2.11 is on track](#211-is-on-track)
- [3.0 is stopped](#30-is-stopped)
- [3.1 is stopped](#31-is-stopped)
- [3.2 is on track](#32-is-on-track)
- [3.3 is on track](#33-is-on-track)
- [3.4 is in development](#34-is-in-development)
- [Release cheatsheet](#release-cheatsheet)
  - [Release 3.0.1](#release-301)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status of branches

Tarantool evolves in several parallel tracks. A developer looks on it as on
branches in git. A user sees releases, feature sets and release series.

| Git branch       | Feature set | Latest (pre)release |
| ---------------- | ----------- | ------------------- |
| `release/2.11`   | `2.11`      | `2.11.5`            |
| `release/3.2`    | `3.2`       | `3.2.1`             |
| `release/3.3`    | `3.3`       | `3.3.0`             |
| `master`         | `3.4`       | not yet             |

Once we released a particular set of features, we generally shouldn't extend it
with new features. It gives the simple rule, what kind of patches should go to
what branches:

| Git branch       | Bugfixes? | New features? | Breaking changes? |
| ---------------- | --------- | ------------- | ----------------- |
| `release/2.11`   | Yes       | No            | No                |
| `release/3.2`    | Yes       | No            | No                |
| `release/3.3`    | Yes       | No            | No                |
| `master`         | Yes       | Yes           | No                |

## 1.10 is stopped

Release 1.10.15 is planned as the last one.

## 2.10 is stopped

Release 2.10.8 is planned as the last one.

## 2.11 is on track

We push bugfixes here.

## 3.0 is stopped

Release 3.0.2 is planned as the last one.

## 3.1 is stopped

Release 3.1.2 is planned as the last one.

## 3.2 is on track

We push bugfixes here.

## 3.3 is on track

We push bugfixes here.

## 3.4 is in development

Features and bugfixes go here.

No breaking changes.

## Release cheatsheet

### Release 3.0.1

* Checkout the latest `release/3.0` commit.
* [Generate][generate-changelog] `changelogs/3.0.1.md`.
* `rm changelogs/unreleased/*.md`.
* Push annotated tag `3.0.1`.
* Release `3.0.1` on [GitHub][github-releases].
* Notify the Infrastructure Team.
* Update the 'Latest release' column in the table in this document.

[generate-changelog]: https://github.com/tarantool/tarantool/blob/master/doc/changelogs.md#generate-changelog-file
[github-releases]: https://github.com/tarantool/tarantool/releases
