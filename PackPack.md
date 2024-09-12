**[PackPack](https://github.com/packpack/packpack)** is our tool to build RPM
and Debian packages from git repository using Docker.

Key features of PackPack are:

* Fast reproducible builds using Docker containers.
* Semantic versioning based on annotated git tags.
* Support for all major Linux distributions as targets.

### Prerequisites

* Install git.
* Install Docker using instructions from
  [docker.com](https://docs.docker.com/engine/installation/).

### Usage

* Start docker:
  - OpenRC: `/etc/init.d/docker restart` or `rc-service docker start`.
  - systemd: `systemctl start docker` or `service docker start`.
* Change current directory to tarantool repository root.
* Clean the git repository:

  ```
  cd path/to/tarantool
  git clean -f -x -d
  git submodule foreach git clean -f -x -d
  ```
* Build a package:
  - Generally:

    ```sh
    OS=<...> DIST=<...> path/to/packpack
    ```
  - (!!) For Tarantool:

    ```sh
    OS=<...> DIST=<...> make -f .pack.mk package
    ```
* Look for the built package in `build/` directory.


That is it. See
[README.md](https://github.com/packpack/packpack#getting-started) in
packpack/packpack repo for additional details.

### Recipes for Tarantool

#### List supported OS/DIST

List of currently supported OS/DIST values:

```sh
$ for f in .github/workflows/*.yml; do                                      \
    OS="$(grep -o 'OS: [^$]*' "${f}" | cut -d: -f2 | sed "s/[' ]//g")";     \
    DIST="$(grep -o 'DIST: [^$]*' "${f}" | cut -d: -f2 | sed "s/[' ]//g")"; \
    if [ -n "${OS}" ] && [ -n "${DIST}" ]; then                             \
        echo "OS=${OS} DIST=${DIST}";                                       \
    fi;                                                                     \
  done | uniq
```

At now (2022-12-08) it is:

```sh
OS=el DIST=7
OS=el DIST=8
OS=debian DIST=buster
OS=debian DIST=bullseye
OS=debian DIST=stretch
OS=fedora DIST=34
OS=fedora DIST=35
OS=fedora DIST=36
OS=ubuntu DIST=xenial
OS=ubuntu DIST=bionic
OS=ubuntu DIST=focal
OS=ubuntu DIST=jammy
```

#### Debug build

Default build type is RelWithDebInfo. `CMAKE_BUILD_TYPE` environment variable can be used to change it. For example to build the debug packages use the following command (make sure [this](https://github.com/tarantool/tarantool/commit/93b23501657169c54273eb2fa09a737f9396513c) commit is applied):

```sh
CMAKE_BUILD_TYPE=Debug OS=<...> DIST=<...> make -f .pack.mk package
```

#### Disable tests
The following patch disables tests for CentOS and Fedora:

```patch
diff --git a/rpm/tarantool.spec b/rpm/tarantool.spec
index f83ce38cc..10f6c8113 100644
--- a/rpm/tarantool.spec
+++ b/rpm/tarantool.spec
@@ -200,8 +200,8 @@ make %{?_smp_mflags}
 # %%doc and %%license macroses are used instead
 rm -rf %{buildroot}%{_datarootdir}/doc/tarantool/
 
-%check
-make test-force
+#%check
+#make test-force
 
 %pre
 /usr/sbin/groupadd -r tarantool > /dev/null 2>&1 || :
```
