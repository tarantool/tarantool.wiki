I'm Alexander Turenko. Tarantool developer.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Nice ideas](#nice-ideas)
- [Tracking](#tracking)
  - [Appserver and ecosystem](#appserver-and-ecosystem)
  - [SQL](#sql)
  - [Infrastructure](#infrastructure)
  - [Testing](#testing)
  - [Documentation](#documentation)
  - [Code health](#code-health)
- [Recipes](#recipes)
  - [Working with tarantool's repository](#working-with-tarantools-repository)
  - [Build old tarantool version](#build-old-tarantool-version)
  - [Generate module.h documentation](#generate-moduleh-documentation)
  - [Safe make -j](#safe-make--j)
  - [Imitate a network delay](#imitate-a-network-delay)
  - [Estimate noise in performance measurements](#estimate-noise-in-performance-measurements)
  - [Pretty print memory info](#pretty-print-memory-info)
  - [Find where a commit lands](#find-where-a-commit-lands)
- [Social aspects of software engineering](#social-aspects-of-software-engineering)
  - [Programming is about communication through code](#programming-is-about-communication-through-code)
  - [Health of an opensource project](#health-of-an-opensource-project)
  - [You're the owner now](#youre-the-owner-now)
  - [Explain like I'm not you](#explain-like-im-not-you)
  - [Understand and rewrite, not vice versa](#understand-and-rewrite-not-vice-versa)
  - [Understand and follow, not just follow](#understand-and-follow-not-just-follow)
  - [Etiquette rules](#etiquette-rules)
    - [React on a feedback](#react-on-a-feedback)
    - [Don't respond to all comments with just code diffs](#dont-respond-to-all-comments-with-just-code-diffs)
  - [How I'm looking into code](#how-im-looking-into-code)
    - [Is it easy to understand the new code?](#is-it-easy-to-understand-the-new-code)
    - [Take care to existing effort](#take-care-to-existing-effort)
  - [Force-pushes are evil? No!](#force-pushes-are-evil-no)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Nice ideas

- Built-in help (issue TBD).
- Swiss army knife to overview CI results ([issue][qa-gh-123]).

## Tracking

Listed things, which should not stall forever in my opinion. The order is
random.

### Appserver and ecosystem

- Popen [track][popen-issues] is stalled.
- net.box connection from older to newer tarantool [may fail][gh-4632].
- JDBC [track][jdbc-issues] is stalled.
- Tuples marshalling without reencoding [track][gh-5316] is stalled.
  - Vladimir Davydov is working on msgpack object implementation, which should
    resolve the problem.
- No good Lua memory [introspection tool][gh-4414].
- Lua output [track][lua-output-issues] looks stalled.
- fstack in avro-schema can be reverted in favor of the new hack provided by
  Nick Zavaritsky (perf. gain is possible).
- Stalled PRs / issues in packpack.
- [No agreement][lua-c-comments] re Lua/C function comments style (read from
  words 'The function has the Lua API').
- No built-in [URL encoding][gh-3682] support.

### SQL

- Whether out extended SQL result set metainfo fit good with JDBC?
- No general description of SQL type system (AFAIK).
- No SQL type arithmetic AFAIK (an expression type is not result of a type
  arithmetic, but deduced from a value).
- There were thoughts around treating numeric literals as decimals, but there
  are no work on this. I guess presence of a more wide numeric type may affect
  type arithmetic at whole: say, how overflows are handled.
- No support of [compound statements][gh-4316] in SQL.

### Infrastructure

- No tarantool-release packages (but I have [PoC][tarantool-release]).
- Our docker images are in some [unclear state][docker-gh-136] (the link is to
  discussion, not about per-push / per-release deployments).

### Testing

- Not upgraded mode is [not tested][gh-4801].
- No tests for net.box and _vcollation [bug][gh-4691] (it's my debt).
  - There is [agreement][gh-4691-patches-1] [how][gh-4691-patches-2] to
    implement them.
- Performance testing: no powerful owner.
  - Back box testing: no deep understanding of workloads.
  - Perf. testing in docker, [what a hell][perf-testing-docker].
  - bench.tarantool.org is far from being usable as everyday tool
- [Not all][gh-4485] tests are run in out-of-source build.
- No per-push testing of [modules and connectors][gh-5265].
  - It is almost done now for particular subset of modules and connectors.
    Nice!
- No [testing of tarantoolctl rocks][gh-5164].
- test-run way to assign a port involves [races][test-run-gh-141].
- We should [consider][test-run-gh-304] support of luatest test files in
  test-run.
  - It was implemented, but significant work is necessary on the luatest side
    (tracked in luatest issues).
- test-run is [not convenient][gh-5302] for writing a multi instance test.

### Documentation

- Still no [full merger documentation][doc-gh-777].
- Binary protocol documentation is far from being convenient for a connector
  developer.
- No good documentation [how to implement a module][doc-gh-1473].
- No good documentation how to implement a connector (pitfalls and so).
- No recipes [how to work][doc-gh-1279] with RPM / Deb packages (different scenarious).
- Unclear guarantees about [upgrade process][doc-gh-836] (it is not based on testing, right?).

### Code health

- [No recipe][gh-4800] to upgrade a partially upgraded instance.
- libcoro is old (Igor Munkin said that there were ARM related changes).
- libyaml is relatively [old][gh-5008].
- Stalled PRs and issues in many repositories (modules, connectors).
  - Things going to be better (we setup triage process for issues), but still
    far from looking nice. At least for pull requests.
- We should eventually upstream most of our patches to luarocks.

[popen-issues]: https://github.com/tarantool/tarantool/labels/popen
[gh-4632]: https://github.com/tarantool/tarantool/issues/4632
[jdbc-issues]: https://github.com/tarantool/tarantool-java/labels/jdbc
[gh-4801]: https://github.com/tarantool/tarantool/issues/4801
[gh-4800]: https://github.com/tarantool/tarantool/issues/4800
[gh-4691]: https://github.com/tarantool/tarantool/issues/4691
[gh-4691-patches-1]: https://lists.tarantool.org/pipermail/tarantool-patches/2020-April/016178.html
[gh-4691-patches-2]: https://lists.tarantool.org/pipermail/tarantool-patches/2020-April/016177.html
[tarantool-release]: https://github.com/Totktonada/tarantool-release
[perf-testing-docker]: https://lists.tarantool.org/pipermail/tarantool-patches/2020-February/014239.html
[gh-5316]: https://github.com/tarantool/tarantool/issues/5316
[gh-4414]: https://github.com/tarantool/tarantool/issues/4414
[gh-4485]: https://github.com/tarantool/tarantool/issues/4485
[lua-output-issues]: https://github.com/tarantool/tarantool/labels/lua%20output
[gh-5008]: https://github.com/tarantool/tarantool/issues/5008
[gh-5265]: https://github.com/tarantool/tarantool/issues/5265
[gh-5164]: https://github.com/tarantool/tarantool/issues/5164
[test-run-gh-141]: https://github.com/tarantool/test-run/issues/141
[test-run-gh-304]: https://github.com/tarantool/test-run/issues/304
[gh-5302]: https://github.com/tarantool/tarantool/issues/5302
[docker-gh-136]: https://github.com/tarantool/docker/issues/136
[doc-gh-777]: https://github.com/tarantool/doc/issues/777
[doc-gh-1473]: https://github.com/tarantool/doc/issues/1473
[doc-gh-1279]: https://github.com/tarantool/doc/issues/1279
[doc-gh-836]: https://github.com/tarantool/doc/issues/836
[lua-c-comments]: https://lists.tarantool.org/pipermail/tarantool-patches/2020-June/017750.html
[gh-4316]: https://github.com/tarantool/tarantool/issues/4316
[qa-gh-123]: https://github.com/tarantool/tarantool-qa/issues/123
[gh-3682]: https://github.com/tarantool/tarantool/issues/3682

## Recipes

### Working with tarantool's repository

Clean up / update submodules:

```shell
$ git clean -xffd; git submodule foreach --recursive 'git clean -xffd'
$ git submodule update --init --recursive
```

Debug / release:

```shell
$ cmake . -DCMAKE_BUILD_TYPE=Debug -DENABLE_BACKTRACE=ON -DENABLE_DIST=ON -DENABLE_FEEDBACK_DAEMON=OFF -DENABLE_BUNDLED_LIBCURL=OFF && make -j
$ cmake . -DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_BACKTRACE=ON -DENABLE_DIST=ON -DENABLE_FEEDBACK_DAEMON=OFF -DENABLE_BUNDLED_LIBCURL=OFF && make -j
```

ASAN:

```shell
$ CC=clang-13 CXX=clang++-13 cmake . -DCMAKE_BUILD_TYPE=Debug -DENABLE_BACKTRACE=ON -DENABLE_DIST=ON -DENABLE_FEEDBACK_DAEMON=OFF -DENABLE_BUNDLED_LIBCURL=OFF -DENABLE_ASAN=ON && make -j
```

Run all tests / run one test many times:

```shell
$ ./test/test-run.py --force --long
$ ./test/test-run.py $(yes foo/bar | head -n 100)
```

Run a test without test-run:

```shell
$ LUA_PATH='test/app-tap/lua/?.lua;;' ./src/tarantool ./test/app-tap/foo.test.lua
$ LUA_PATH='test/sql-tap/lua/?.lua;test/sql/lua/?.lua;;' ./src/tarantool ./test/sql-tap/foo.test.lua
```

### Build old tarantool version

...on modern OS.

* `2.5.1`

  ```shell
  $ git show 2.6.0-130-g0ffba1972 test/unit/guava.c | patch -p1
  $ git show 2.10.0-beta1-377-g9c01b325a test/unit/guard.cc | sed s/xmalloc/malloc/ | patch -p1
  ```
* `2.5.2`, `2.5.3`, `2.6.*`, `2.7.*`, `2.8.1`, `2.8.2`

  ```shell
  $ git show 2.10.0-beta1-377-g9c01b325a test/unit/guard.cc | sed s/xmalloc/malloc/ | patch -p1
  ```

### Generate module.h documentation

Generate the HTML API documentation:

```sh
cmake .
make module_api
sed -e "s%@PROJECT_.\+_DIR@/%%" Doxyfile.API.in > Doxyfile.API
doxygen Doxyfile.API
```

Open the API documentation in a Web browser:

```sh
xdg-open doc/api/html/index.html
```

### Safe make -j

Just `make -j` is not safe to use in a build script, because may trigger OOM on
a server in CI. Use the following instead.

Linux:

```shell
$ make -j $(nproc)
```

Mac OS and FreeBSD

```shell
$ make -j $(sysctl -n hw.ncpu)
```

### Imitate a network delay

Linux:

```shell
$ tc qdisc add dev lo root handle 1:0 netem delay 5000msec
$ <..give workload..>
$ tc qdisc del dev lo root
```

(`lo` is the network interface name, check `ifconfig` or `ip address` if
doubt.)

Mac OS:

Install Network Link Conditioner and turn it on (suggested by Serge Petrenko).

### Estimate noise in performance measurements

In `~/.bashrc`:

```shell
function s() {
    awk '
        BEGIN {
            min = "NaN"
            max = "NaN"
            cnt = 0
            var = "NaN"
            sum = "NaN"
            avg = "NaN"
        }
        {
            min = (NR==1 || $1<min ? $1 : min)
            max = (NR==1 || $1>max ? $1 : max)
            cnt += 1
            sum += $1
        }
        END {
            avg = sum / cnt
            var = max - min
            var_rel = 100 * var / avg
            print "cnt:", cnt
            print "min:", min
            print "max:", max
            printf "avg: %f\n", avg
            print "var:", var, "("var_rel"%)"
            print ""
        }
    ';
}
```

Usage example:

```shell
$ (echo 1; echo 0.8; echo 1.5; echo 1.777) | s
cnt: 4
min: 0.8
max: 1.777
avg: 1.269250
var: 0.977 (76.9746%)
```

### Pretty print memory info

```lua
tarantool> humanize = function(t) local res = {} for k, v in pairs(t) do if v >= 1024^3 then v = ('%.2fGiB'):format(v / 1024^3) elseif v >= 1024^2 then v = ('%.2fMiB'):format(v / 1024^2) elseif v >= 1024 then v = ('%.2fKiB'):format(v / 1024) else v = ('%.2fB'):format(v) end res[k] = v end return res end
---
...

tarantool> box.runtime.info()
---
- lua: 1176459
  maxalloc: 4398046510080
  used: 4194304
...

tarantool> humanize(box.runtime.info())
---
- lua: 1.12MiB
  maxalloc: 4096.00GiB
  used: 4.00MiB
...
```

### Find where a commit lands

```shell
$ (needle='box: add iterator type checking'; for branch in 1.7 1.9 1.10 2.1 2.2 2.3 2.4 2.5 2.6 2.7 2.8 2.10 master; do printf "${branch}\t"; commit_description=$(git log --oneline "origin/${branch}" | grep -F "${needle}"); [ -n "${commit_description}" ] && echo "$(git describe --long --always $(echo "${commit_description}" | cut -d" " -f1)) $(echo "${commit_description}" | cut -d" " -f2-)" || echo "(not found)"; done)

1.7	(not found)
1.9	(not found)
1.10	1.10.12-46-gd45e5e797 box: add iterator type checking
2.1	(not found)
2.2	(not found)
2.3	(not found)
2.4	(not found)
2.5	(not found)
2.6	(not found)
2.7	(not found)
2.8	2.8.3-55-g63f76a198 box: add iterator type checking
master	2.10.0-beta2-132-g3a98e0794 box: add iterator type checking
```

## Social aspects of software engineering

Here I collect thoughts, rules, principles around communication in context of
software engineering.

### Programming is about communication through code

Programming is about finding and using common patterns for me. Pushing code
toward simplicity, where possible. Communication with future developers through
code, sharing methods and ideas.

That is why someone can say that I spin around insignificant details. I'm
trying to find how to better communicate with a reader of my code. How to
define common rules in the way that makes resulting code easier.

Is it profitable? Of course, it decreases maintenance cost. But what is more
important: if we're good in communication through code, the project have
chances to be truthly alive.

### Health of an opensource project

A brief checklist.

- `README.md`.

  Really. A lot of projects don't have readme.

  The readme file should have information how to install the project, how to
  use it in the simplest variant, where to find more information.
- No stalled issues / PRs.

  It should be obvious that the project is supported and if one will meet a
  problem, there will be one who will help with resolving.
- Testing.

  It exists, new tests are comes together with features / bugfixes.
- CI/CD.

  It exists, it green, it actual (say, uses actual framework version).
- Release notes.

  It exists, it describes incompatible changes, upgrade paths, highlight nice
  features, link further info (issue / comment).

  Release notes is information for a user and it is not the same as 'git log'.
  Goals are different.
- Commit messages.

  Good commit messages is the measure of a project maturity.

### You're the owner now

When you touch some code, you become its owner. Any questions like 'how it
supposed to work / how it works' are applicable.

If a developer would legally respond 'it is not my deal' on questions regarding
changed code, we would accumulate tech debts even faster than now.

Of course, there is a line, where it starts to contradict with a common sense,
but in general a knowledge about the changed code is required to actually
change it.

I find this approach nice. It pushes me to know more and be more confident
about my patches.

### Explain like I'm not you

Unobvious changes should have an explanation in a commit message for future
readers. Aside of being attractive formal criteria it has a practical sense.
Supported code is read more than once in average, so costs to ease a reader's
life are worth writting an explanation once.

Personally I'm looking on past commits across different projects every day
(usually). Just because I base my code on some existing code and so I should
understand this existing code quite good.

### Understand and rewrite, not vice versa

"This is shit, I'll rewrite the code and it'll become better." No, it will not.

First, you should cleanly understand a reason to change the code. Otherwise, it
is just random whether you'll pick up good solution or bad. And just because of
combinatorics: unlikely the best one. So, again, understanding of all possible
ways to solve a problem (or at least much of them) increases probability to
choose the best one.

Next, you may break some guarantee, which was assumed by an author, but is not
obvious for you. It is not good to have such undocumented things, but we often
work with such code. C'est la vie.

### Understand and follow, not just follow

IOW, don't fall into a cargo cult.

It is important to find how a repeating problem is solved within a project to
follow the existing way and make the overall codebase easier to understand. But
it is also important to understand why a particular approach was choosen and
whether it is applicable to a particular situation.

### Etiquette rules

There are interation patterns, which feel annoying.

* Don't react on a feedback.
* Respond to all comments with code diffs.

#### React on a feedback

The review is iterative process. A reviewer may want to pass over discussions
from a past iteration to refresh a context or verify how particular discussion
was resolved.

When a discussion is ended with a reviewer question, it looks as unresolved
(even if it is not so). So it feels like you want someone else to track
questions to your code.

#### Don't respond to all comments with just code diffs

A review comment is often a result of analysis of a problem, considering
different ways to implement a solution, finding ways to ensure particular
properties, writting explanations — activities of the same kind as when you
programming, but without fun of programming.

When you respond to a question or proposal with just diff, without any word, it
feels like 'eat it'.

### How I'm looking into code

In the order of importance.

* How good it fits to a user scenario?
* Is it easy to understand the new code?
* Consistency of different kinds.
* Correctness.
* Take care to existing effort.

#### Is it easy to understand the new code?

Let's imagine I'll not review. How easy will be a future work with this code
(bugfixing, extending)?

So, if I'm able to spot the idea of the code, I can decide to skip its
validation and deliver it faster (it depends).

#### Take care to existing effort

I can share my vision how things should be done, but I should not insist on it
if another good way to solve the problem is already implemented. ('Good' by
user visible properties and readability.)

### Force-pushes are evil? No!

It is (almost) inevitable part of any complex development flow. There are
long-term branches (`master`, release branches and so on) — they're never
force-pushed. Short-term branches (features, bugfixes) are based on the
long-term ones and they're force-pushed during development: after a review
iteration, after looking at CI results. Developers often say 'hey, force-pushes
are evil', but things are different for long-term and short-term branches.

Since our team has a review process, a developer force-push its branch to fix
review comments. Applying changes upward (and squashing at pushing to `master`)
would work for a simple changes. But it does not work for patchsets of several
commits or ones, when you provide detailed description of changes within commit
messages. Just for example: in one of our repositories, a specifically
formatted commit message automatically open an issue against our documentation
team, when the commit lands into `master`. We unable to fix the message with a
fixup commit.

In fact, we pay attention to a repository history and it leads to the process,
when a final result of a developer work (after all reviews and fixes) is a
ready-to-go patchset upward `master` branch: it will be pushed without
squashing or rewritting commit messages.

So... I cannot agree that force-pushes should be discouraged in context of
development (short-term) branches.
