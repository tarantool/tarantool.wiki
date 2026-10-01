A recipe for reproducing problems with Linux host and QEMU using the image from the action.

Prerequisites:

* Install QEMU's x86-64 system emulator (`qemu-system-x86_64`)
* Add the user to `kvm` group (to access `/dev/kvm`)

```sh
$ curl -LO https://github.com/cross-platform-actions/freebsd-builder/releases/download/v0.17.0/freebsd-15.1-x86-64.qcow2
$ qemu-img create -f qcow2 -F qcow2 -b freebsd-15.1-x86-64.qcow2 fbsd.qcow2
$ qemu-system-x86_64 -machine q35,accel=kvm -cpu host -smp 4 -m 8G -drive if=virtio,format=qcow2,file=fbsd.qcow2 -nic user,model=virtio-net-pci,hostfwd=tcp:127.0.0.1:2222-:22 -nographic
```

(Remove `fbsd.qcow2` to start fresh. Ctrl-a c goes to qemu console, Ctrl-a c again goes back. `sudo shutdown -p now` from ssh stops the VM, `system_powerdown` from the qemu console does the same.)

It runs a VM accessible from the localhost with ssh:

```sh
$ ssh -p 2222 runner@localhost
```

(Alternatively just type `runner` in the login prompt, there is no password.)

The `runner` user and passwordless `sudo` is there.

luatest needs `fdescfs`:

```sh
$ sudo mount -t fdescfs null /dev/fd
```

Install packages:

```sh
$ sudo pkg install cmake-core git-lite icu ninja readline python3 py312-gevent py312-pyyaml
```

Clone tarantool and build:

```sh
$ git clone --recurse-submodules https://github.com/tarantool/tarantool.git
$ cd tarantool
$ cmake -S . -B ~/build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DTEST_BUILD=ON
$ cmake --build ~/build
```

Run a test (for example, one that hangs due to #6231; test-run kills it after 110 s):

```sh
$ ./test/test-run.py --builddir ~/build app-luatest/gh_8613_new_cli_behaviour_test.lua
```

Bring luatest into the environment:

```sh
$ ./test/test-run.py --builddir ~/build --env > ~/.env
$ . ~/.env
```

Run the test with luatest directly:

```sh
$ luatest -v -c test/app-luatest/gh_8613_new_cli_behaviour_test.lua
```

Run tarantool interactively:

```sh
$ ~/build/src/tarantool -i
```