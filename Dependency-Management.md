Tarantool consists of our own code and libraries. Some libraries are maintained by us, while others are external to Tarantula and are used as is. To manage external dependencies, the Tarantula repository contains a file that describes all external libraries and their versions. This file is used to generate the SBOM file. A Software Bill of Materials (SBOM) is a nested inventory - essentially an "ingredient list" - that details every open-source component, third-party library, and dependency used to build an application, along with their specific versions and licensing[^1].

### Maintenance YAML file with dependencies

Changes to libraries (currently only the version) should be reflected in the `extra/dependencies.yaml` file[^3], the file was introduced in the commit [c0139d9cec3b9c2f2b355cca44d472d895ab01ca](https://github.com/tarantool/tarantool/commit/c0139d9cec3b9c2f2b355cca44d472d895ab01ca). `checkpatch` automatically tracks potential changes to external libraries and breaks the CI pipeline if a library has been changed but the `extra/dependencies.yaml` file has not been updated. If updating `extra/dependencies.yaml` is not required, add `NO_DEPS_UPDATE` to the commit description as it is described in the `checkpatch` documentation[^2].

### How-to bump third-party Git submodules

See [How to update a third party repository when it is used as a submodule](https://github.com/tarantool/tarantool/wiki/How-to-update-a-third-party-repository-when-it-is-used-as-a-submodule).

[^1]: https://github.com/resources/articles/what-is-an-sbom-software-bill-of-materials
[^2]: https://github.com/tarantool/checkpatch/blob/master/doc/checkpatch.rst
[^3]: https://github.com/tarantool/tarantool/blob/f745aac1ef14876a5bd7568f4e034c319eb7acf6/extra/dependencies.yaml