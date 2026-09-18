## General principles

We always mirror external repositories within our organization. We don't
control the upstream project: it may change a source code hosting or make some
commit unreachable using a force-push.

There are several situations:

* The submodule's repository is a pure mirror and has no differences from upstream's repository.
* The submodule's repository has our own changes upward upstream's code.

Let's take a look on pure mirror repositories.

## How to update a pure mirror

1. Sync the submodule's repository with its upstream.

    ```sh
    cd <submodule directory>
    git remote add upstream <url>
    git fetch upstream
    git checkout <master or main>
    git merge --ff-only upstream/<master or main>
    git push
    git push --tags
    ```

## Downstream with patches

1. Create a new downstream branch (based on some upstream tag/branch).

    ```sh
    cd <submodule directory>
    git remote add upstream <url>
    git fetch upstream
    git checkout <tag>
    git checkout -b <downstream branch name>
    <apply necessary patches or backport them using cherry-pick -x <commit>>
    git push -u origin <downstream branch name>
    ```
2. Update a default branch to `<downstream branch name>` in GitHub's repository settings.
3. Ensure that the following branch protection rules are applied to the new branch (GitHub's repository settings):
    * protect the new branch from force-pushes,
    * require a linear history,
    * protect from direct pushes without a pull request.
4. [optional] Sync `master`/`main` with upstream, sync tags.

There may be variations. For example, if the applied patches are not just backports, they require a review. In this case, push `<downstream branch name>` first and then open a pull request against it.

### How to name a downstream branch?

The general rule is to mark that the branch is related to the tarantool project and highlight the upstream's tag/branch that is the base.

```
<project_name>-<project_upstream_version>-tarantool
```

Example:

```
luarocks-3.1.1-tarantool
```

If the base upstream version does not correspond to any release or tag, use
something based on `git describe` or `git describe --tags`.

When it's too long, it is okay to use the shorter form:

```
<project_upstream_version>-tarantool
```

### Take care to...

* ...reachability of commits from at least one git ref (tag or branch) if the repository is used as a submodule for other repository. See https://github.com/tarantool/small/issues/20 for details.

### Curl-specific steps

Some modules may require additional steps. For example, Curl. Curl has a huge number of CMake options and these options continuously changing. These CMake options are used in `cmake/BuildLibCURL.cmake` for building curl library. Every bump of Curl module version requires careful updating file `cmake/BuildLibCURL.cmake`.

There is the make target that helps to verify the build option consistency after the submodule bump (it also runs in CI on pull requests):

```sh
$ cmake .
$ cmake --build . --target build-option-consistency
```

Each Curl's build option should be either:

* Passed to the Curl's CMake invocation. This is the default if nothing requires the opposite.
* Tracked explicitly in `LIBCURL_EXCLUDED_OPTIONS` if the option defined by CMake itself (not Curl's build script), if it is derived from other passed options or if it is completely irrelevant to our build (say, about building documentation or tests).
* Tracked explicitly in `LIBCURL_IGNORED_OPTIONS` if the value varies depending on platform, tarantool's build options or if there is other reason to don't check it on submodule updates.

**ATTENTION**: Every bump of the Curl submodule must be verified by etcd-client tests.
