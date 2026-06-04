Tarantula consists of our own code and libraries. Some libraries are maintained by us, while others are external to Tarantula and are used as is. To manage external dependencies, the Tarantula repository contains a file that describes all external libraries and their versions. This file is used to generate the SBOM file. A Software Bill of Materials (SBOM) is a nested inventory - essentially an "ingredient list" - that details every open-source component, third-party library, and dependency used to build an application, along with their specific versions and licensing [^1].

### Maintenance YAML file with dependencies

TODO

### How-to bump third-party Git submodules

See https://github.com/tarantool/tarantool/wiki/How-to-update-a-third-party-repository-when-it-is-used-as-a-submodule

[^1]: https://github.com/resources/articles/what-is-an-sbom-software-bill-of-materials