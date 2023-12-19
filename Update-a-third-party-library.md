Tarantool has a number of third party modules in dependencies. Most part of these modules are Git submodules and placed to `third_party` directory. Some of these modules are actively maintained projects, like Curl, C-Ares, zstd etc. We need to update these modules from time to time to keep it update and pull new changes with new functionality, new added and fixed bugs. Usually the update is connected to a module major update (release). This article describes steps required for updating third party modules.

Dependencies connected as a Git submodule uses our own forks, not an upstream repository. See a list of these forks [^1].

In general, update process is the following:

1. Change a directory to a directory with module, for example curl: `cd third_party/curl`
1. Add an upstream repository as a Git remote
1. Pull changes from an upstream master to local master branch
1. Push changes and tags to our mirror repository: `git push --tags`. Note, you appropriate rights for write access to a repository.
1. Checkout required commit (for example latest tagged commit) in a directory with module
1. Commit changed Git commit hash as Tarantool commit, describe changes in changelog entry and prepare PR for module update.

That's all!

Some modules may require additional steps. For example, Curl. Curl has a huge number of CMake options and these options continuously changing. These CMake options are used in `cmake/BuildLibCURL.cmake` for building curl library. Every bump of Curl module version requires careful updating file `cmake/BuildLibCURL.cmake`.

There are two ways for elimination changes in CMake options:

1. review all commits made in new changes (`git lp curl-8_4_0..curl-8_5_0 -- 'CMakeLists.txt'`)
1. print CMake options with `cmake -L` [^2] before and after module bump and compare outputs:
```sh
git checkout curl-8_4_0
cmake -L > curl-8_4_0
git checkout curl-8_5_0
cmake -L > curl-8_5_0
diff -u curl-8_4_0 curl-8_5_0
```
[^1]: https://github.com/orgs/tarantool/repositories?language=&q=&sort=&type=fork
[^2]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-L-A-H