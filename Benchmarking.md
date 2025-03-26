## Recommendations for how to achieve stable results

Authors: Vyacheslav Ryanov, Alexander Turenko, Magomed Kostoev, Sergey Bronnikov (originally imported from [go-tarantool](https://github.com/tarantool/go-tarantool/commit/976020c610ac34b4789a5e896ceb532e6dac285a)).

Before any judgments, verify whether results are stable on given host and how large the noise. Run test without changes and look on the report. Several times.

There are a bunch of suggestions how to achieve best results
- [Kernel command line parameters](#kernel-command-line-parameters):
  - [Disable AMD SMT or Intel Hyperthreading](#disable-amd-smt-or-intel-hyperthreading)
  - [Isolate CPUs for benchmarking (way 0)](#isolate-cpus-for-benchmarking-way-0)
  - [Isolate CPUs for benchmarking (way 1)](#isolate-cpus-for-benchmarking-way-1)
  - [Offload interrupts from the isolated CPUs](#offload-interrupts-from-the-isolated-cpus)
  - [Disable scheduling on single-task isolated CPUs](#disable-scheduling-on-single-task-isolated-cpus)
  - [Uncertain: use huge pages](#uncertain-use-huge-pages)
  - [Even more uncertain: disable x86 machine check and soft/hard lockup detection](#even-more-uncertain-disable-x86-machine-check-and-softhard-lockup-detection)
- [System tuning](#system-tuning)
  - [Disable TurboBoost](#disable-turboboost)
  - [Stabilize the CPU frequency](#stabilize-the-cpu-frequency)
  - [Uncertain: disable ASLR](#uncertain-disable-aslr)
  - [Workload-specific: drop disk caches](#workload-specific-drop-disk-caches)
  - [Workload-specific: swappiness](#workload-specific-swappiness)
- [Prepare the OS environment](#prepare-the-os-environment)
- [Run benchmarks](#run-benchmarks)
- [Results analysis](#results-analysis)
- [Testing that it all works](#testing-that-it-all-works)
- [Resources](#resources)

### Kernel command line parameters

The Linux kernel supports command line parameters that can be passed to it by the bootloader in order to tweak some kernel options. For example, one can disable IPv6 support or CPU vulnerabilities mitigation. In order to pass arguments to the kernel one can follow these steps:

1. Open `/etc/default/grub` as root.
2. Add parameters in the end of `GRUB_CMDLINE_LINUX_DEFAULT`, for example:

   ```bash
   GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nosmt isolcpus=8-15 irqaffinity=0-7 nohz_full=8-15 hugepagesz=2M hugepages=4096 nomce nowatchdog"
   ```
3. Run `sudo update-grub`.
4. Reboot the linux.
5. Make sure none of the arguments you added isn't recognized by the kernel:
   ```
   $ sudo dmesg | grep 'Unknown kernel command line parameters'
   [    0.023015] Unknown kernel command line parameters "splash BOOT_IMAGE=/boot/vmlinuz-6.2.16", will be passed to user space.
   ```
   If the result contains the arguments you added that means the kernel didn't recognize them: either it's misspelled or your kernel lacks the required config. In the second case you have to recompile the kernel with the required config enabled and install it, if you want this argument to work.

The following sections describe the parameters that can affect benchmarking stability. Some of them require non-default kernel configuration (these are marked explicitly).

#### Disable AMD SMT or Intel Hyperthreading

Parameter: `nosmt`

Check: `cat /sys/devices/system/cpu/smt/active`

A modern CPU core is a pipelined superscalar overpowered beast. The problem is most of software does not use a single core it runs on at its full, so in order to unleash the hidden power each core pretends he's not one, but there's two of them: so the OS can schedule two threads on one core simultaneously. This makes regular OS routines faster because it increases the CPU utilization, but when measuring code performance this can play a bad game for us: if we run two threads on the same core they share some resources, including low-level caches. This can be a source of noise in the measurements so we're good to drop it with the `nosmt` kernel argument. Alternatively this can be done using [sysfs](https://serverfault.com/questions/235825/disable-hyperthreading-from-within-linux-no-access-to-bios) or through BIOS.

#### Isolate CPUs for benchmarking (way 0)

Command: `sudo cset shield --cpu 4,5,6-7 -k on`

Check: `cset shield`

**NOTE**: the `isolcpus` parameter must be disabled for this to work, otherwise it's going to have the same problems as described in the [way 1](#isolate-cpus-for-benchmarking-way-1).

This way uses the linux's [cgroups](https://www.kernel.org/doc/Documentation/cgroup-v1/cgroups.txt) mechanism in order to isolate a set of cores. This system is pretty complicated, but in two words, we can automatically (using the [cset-shield](https://manpages.ubuntu.com/manpages/trusty/man1/cset-shield.1.html) utility as shown above) create a "user" group of specified CPUs and run our workloads in it, the system will use the remained processors.

The command to run workload in the user group: `sudo cset shield --exec -- env *the program with arguments*`.

#### Isolate CPUs for benchmarking (way 1)

Parameter: `isolcpus=4,5,6-7`

Check: `cat /sys/devices/system/cpu/isolated`

The parameter can specify a single CPU (`isolcpus=1`), a CPU range (`isolcpus=2-3`) or a comma-separated list of ones (`isolcpus=4,5,6-7`).

By default the Linux kernel uses all the CPU cores to schedule all tasks in the system. One can specify the `isolcpus` argument to prevent Linux from scheduling processes to specific ones. So Linux will never run any task on the isolated CPUs. The only way to use them is to assign the running executable to the CPUs explicitly, e.g. using `taskset -c <cpu_list> <executable_path>`. The `<cpu_list>` syntax is identical to the syntax used in the `isolcpus` parameter. For example, to run an executable on cores #4, #5, #6 and #7, one can use the following command: `taskset -c 4,5,6-7 <executable_path>`.

The problem with this solution is that the only way to run a process on all the isolated cores without pinning each thread separately is using one of realtime scheduling algorithms using the `chrt` command, because the taskset alone will pin all the process threads into a single (random) isolated CPU, there's a [ticket](https://bugzilla.kernel.org/show_bug.cgi?id=116701) about this in the kernel bugtracker.

The `chrt` workaround to this is the following: `sudo taskset 0xef chrt 50`.

But this makes the process use non-standard, real-time round-robin scheduling mechanism (which may or may not be OK for one's usecase).

#### Offload interrupts from the isolated CPUs

Parameter: `irqaffinity=0,1,2-3`

Check: `cat /proc/irq/default_smp_affinity`

By default the Linux kernel handles IRQs from various sources on all available CPU cores. The interrupts can come from hardware, like timer or network devices. If we want to run our benchmarks uninterrupted we can offload the IRQ handling out from the isolated CPUs. This can be done by overriding the default IRQ affinity mask: one should specify any cores except the ones he has isolated for benchmarking. For example, if one has isolated CPUs #4, #5, #6 and #7, then he should specify cores #0, #1, #2 and #3 for the IRQ affinity mask, as shown in the example above. This could be done manually with a kernel parameter `irqaffinity` or automatically with [`irqbalance`](https://linux.die.net/man/1/irqbalance).

#### Disable scheduling on single-task isolated CPUs

Parameter: `nohz_full=4,5,6-7`

Check: `cat /sys/devices/system/cpu/nohz_full`

__Kernel config requirement__: `CONFIG_NO_HZ_FULL=y`

By default the Linux kernel handles timer interrupts on each available CPU in order to perform task scheduling. But in case if amount of tasks is less or equal to the amount of CPUs the tasks can run on, we don't have to perform any kind of scheduling: we can just assign each task to its own CPU and disable timer interrupts, very useful for stabilizing benchmarks. This feature is called `nohz_full` and is only available in kernels built with `CONFIG_NO_HZ_FULL=y`.

#### Uncertain: use huge pages

Parameter: `hugepagesz=2M hugepages=4096`

Optional kernel config: `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y`

Enable if no config: `echo always > /sys/kernel/mm/transparent_hugepage/enabled`

Check: `cat /sys/kernel/mm/transparent_hugepage/enabled` and `grep Huge /proc/meminfo`

The first parameter is the huge page size. Tipically 2M for modern CPUs. It it's not the case for you, the number can be clarified using this command: `grep "Hugepagesize:" /proc/meminfo`.

The second parameter is the number of huge pages allocated at the system boot. This one can be chosen arbitrarily, but not too big. I use ((size of memory) / 2G) / 2, so the page table has entries for half of my RAM in the beginning.

Modern CPUs split the memory into pages of specific size. The default page size in a x86 system is 4 kilobytes. The operating system memory management subsystem provides the page table to the CPU to inform it about virtual address mapping, page rights and other stuff. The table is a multi-level structure placed somewhere in the main memory. The CPU uses the table when fetching code and data, but for the sake of optimization modern CPUs have so-called Translation Lookaside Buffer (TLB), which is used as a cache to speed-up the address translation.

Some CPUs provide the ability to use 2 megabyte pages. The simple logic suggests that the smaller collection of stuff we use, the lower is the cache eviction. So if we use 2M pages, we have smaller amount of pages to translate addresses for, thus, the more memory can be addressed by using the TLB cache, this should reduce the amount of TLB misses.

Sadly my experience here is very limited so I can't say for sure yet if this change reduces benchmark jittering.

**NOTE:** It is NOT recommended to use THP for database applications, because databases often have sparse rather than continuous memory access patterns. If high-level memory fragmentation is serious, a higher latency will occur when THP pages are allocated. If the direct compaction is enabled for THP, the CPU usage will surge. Therefore, it is recommended to disable THP:

```
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

#### Even more uncertain: disable x86 machine check and soft/hard lockup detection

Parameter: `nomce nowatchdog`

I'm not very familiar with these concepts, but looks like the first one is some introspection mechanism embedded into a CPU that reports about detected hardware problems, and the former is hardware and software lockup detector which watches if system is stuck in the kernel space. Some low-latency tuning resources propose to disable these, but I'm not sure about the real effect they introduce in benchmarking.

### System tuning
#### Disable TurboBoost

AMD: `echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost`

Intel: `echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo`

If a user has a good cooling system installed on his machine the CPU has a room to increase its operation frequency for short time if it's required by the workload, for example, when running a browser or booting an operating system. This makes the system faster for some period of time, but in the end the CPU may have to throttle (decrease its frequency) in order to keep the die temperature in safe limits. Such variation of frequency is a big source of noise when running benchmarks so it would be nice to get rid of it. This can be done in several ways depending on the running CPU performance scaling driver, the tipical ways to accomplish this on AMD and Intel this are shown above.

#### Stabilize the CPU frequency

Command: `echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor` or `cpupower frequency-set --governor performance`

The modern CPU frequency is not fixed and can change over time depending on the workload the user generates. In order to stabilize benchmarks the CPU scaling can be disabled, this can be done on both AMD and Intel by using the standard `sysfs` interface. In case if the default CPU frequency is too high for the cooling system the frequency can be limited using another standard `sysfs` inerface:
1. Get the list of available frequences: `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies`
2. Set one of the frequences to required CPUs: `echo 1000000 | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq`

#### Uncertain: disable ASLR

Command: `echo 0 | sudo tee /proc/sys/kernel/randomize_va_space`

Modern linux systems has a security feature called Address Space Layout Randomization. With this feature enabled the kernel randomizes the running program layout so that addresses of libraries in the process' virtual address space are non-constant, this makes it harder for a malware to attack the system by using the knowledge about the virtual address of, for example, exploited libc function.

Since this randomizes the memory layout of the program it can be another source of noise in benchmarks, but I'm not sure if the noise the feature introduces is worth worrying about. Please feel free to update the section if you have an experience with this.

#### Workload-specific: drop disk caches

Command: `echo 1 | sudo tee /proc/sys/vm/drop_caches`

Linux kernel provides an interface to drop file system caches. This interface can also drop a variety of other caches, see more in the [kernel documentation](https://www.kernel.org/doc/Documentation/sysctl/vm.txt).

Not sure how can this feature be used for benchmarking since I have no experience with this, please feel free to provide additional information.

#### Workload-specific: Swappiness

Command: `sysctl vm.swappiness=10`

A value from 0 to 100 which controls the degree to which the system favors anonymous memory or the page cache. A high value improves file-system performance, while aggressively swapping less active processes out of physical memory. A low value avoids swapping processes out of memory, which usually decreases latency, at the cost of I/O performance. The default value is 60. 

A low swappiness value is recommended for database workloads. For example, for Oracle databases, Red Hat recommends a swappiness value of 10.

`vm.swappiness=10`

### Prepare the OS environment

There's a lot of sources of noise in a running system. One has two ways to work this out:
1. Manual process management:
   * Close all background applications, especially web browser. Look at `top` (`htop`, `atop`, ...) and if something bubbles there, close it.
   * Disable cron daemon.
   * Reduce a number of kernel background processes might reduce the noise. This can be accomplished by booting in `single-user`/`recovery` mode.
2. Use hand-written initialization program that will run nothing but benchmarks. One option is to run bash with specific init-script:
   - Write the `init.c` program that simply runs bash with custom init script.
     ```C
     #include <unistd.h>
     #include <stdio.h>
     #include <stdlib.h>
     
     extern char **environ;
     
     int main() {
             char *args[] = {"/bin/bash", "--init-file", "/root/init.sh", "-i", NULL};
             return execve(args[0], args, environ);
     }
     ```
   - Compile it: `sudo gcc init.c -o /root/init`.
   - Write the `/root/init.sh` script. The script should remount the root of the filesystem in read-write mode and configure the loopback interface so connectors can connect the local tarantool instance (if it's required). Optionally it can mount entries from the `/etc/fstab` and do some handy initialization:

     ```bash
     mount -o remount,rw / # IMPORTANT: Remount the root filesystem as read-write.
     dhclient lo           # IMPORTANT: Set up the loopback interface.
     mount -a              # Optional: Mount the entries from the /etc/fstab.
     
     # The reset is just some handy initialization.
     HOME=/root
     cd $HOME
     source ".bashrc"
     ```
   - Add the `init=/root/init` parameter to the kernel command line (see the [section above](#kernel-command-line-parameters) on how to add parameters to kernel command line).
   - Reboot the system.
   - Now you have a system that has nothing running on it excepting bash and everything you run by your own hand. The drawback is no network working here. Please feel free to update the section on how to configure the internet in this mode.

### Results analysis

Tarantool microbenchmarks that placed to perf/ directory uses Google Benchmark output format.
Results for these tests could be analysed with [`compare.py`](https://github.com/google/benchmark/blob/main/tools/compare.py) script provided by Google Benchmark project. Refer to documentation: https://github.com/google/benchmark/blob/main/docs/tools.md.

### Testing that it all works

The first thing to do is to verify that all these settings have effect. There is a number of tools to do this [^1]:

Linux kernel version 5.14 introduces the [osnoise tracer](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/trace/osnoise-tracer.rst) that also measures the system jitter / noise. It additionally shows you the sources of the jitter.

[hiccups](https://github.com/rigtorp/hiccups) measures the system induced jitter ("hiccups") a CPU bound thread experiences. It runs a thread on each processor core that loops for a fixed interval (by default 5 seconds). Each loop iteration acquires a timestamp and if the difference between the last two successive timestamps exceeds a threshold, the thread is assumed to have been interrupted and the difference is recorded. At the end of the run the number of interruptions, 99th percentile, 99.9th percentile and maximum interruption per processor core is output.

[^1]: https://manuel.bernhardt.io/posts/2023-11-16-core-pinning/

### Run benchmarks

#### Set a process's CPU affinity
##### Way 0 (see the [CPU isolation way 0](#isolate-cpus-for-benchmarking-way-0))

Command: `sudo cset shield --exec -- *the program with arguments*`

##### Way 1 (see the [CPU isolation way 1](#isolate-cpus-for-benchmarking-way-1))

Command: `sudo taskset -c 4-7 chrt 50 ./build/perf/tuple.perftest`

#### Control NUMA policy for processes

Command: `numactl --membind=1 --cpunodebind=1 --physcpubind=6,7,8,9,10,11 ./build/perf/tuple.perftest`

To avoid accessing memory across Non-Uniform Memory Access (NUMA) nodes as much as possible, you can bind a thread/process to certain CPU cores by setting the CPU affinity of the thread. For ordinary programs, you can use the [`numactl`](https://linux.die.net/man/8/numactl) command for the CPU binding. It is applicable to a NUMA-capable hardware machines (whose CPU's can have multiple nodes of CPU cores where each node is assigned to a memory region), execute `numastat` to show per-NUMA-node memory statistics for processes and the operating system.

#### Set process priority

Command: `nice -n -5 taskset -c 4-7 ./build/perf/tuple.perftest`

In Linux one can increase process priority using [`nice`](https://man7.org/linux/man-pages/man1/nice.1.html). By increasing priority process gets more CPU time and Linux scheduler favors it more in comparison with processes with normal priority.

#### Disable ASLR

Command: `setarch -R ./build/perf/tuple.perftest`

Disable ASLR on a per-process basis. See the [corresponding section of the document](#uncertain-disable-aslr)).

## Resources

1. [My journey to stable benchmark, part 1 (system)](https://vstinner.github.io/journey-to-stable-benchmark-system.html)
2. [Stack Overflow: How to get rid of interrupts on isolated cores (caused by simple Go app) during low-latency work?](https://stackoverflow.com/questions/76460740/how-to-get-rid-of-interrupts-on-isolated-cores-caused-by-simple-go-app-during)
3. [Configuring Linux to stabilise latency](https://www.codethink.co.uk/articles/2018/configuring-linux-to-stabilise-latency/)
4. [Low Latency Performance Tuning for Red Hat Enterprise Linux 7](https://access.redhat.com/sites/default/files/attachments/201501-perf-brief-low-latency-tuning-rhel7-v1.1.pdf)
5. [CPU Isolation – Nohz_full – by SUSE Labs (part 3)](https://www.suse.com/c/cpu-isolation-nohz_full-part-3/)
6. [PingCAP: Tune Operating System Performance](https://docs.pingcap.com/tidb/stable/tune-operating-system)
7. [How to get consistent results when benchmarking on Linux?](https://easyperf.net/blog/2019/08/02/Perf-measurement-environment-on-Linux)
8. [Red Hat: Performance Tuning Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/performance_tuning_guide/index)
9. [Google Benchmark: Reducing Variance](https://github.com/google/benchmark/blob/main/docs/tools.md)
10. [Robust benchmarking in noisy environments](https://math.mit.edu/~edelman/publications/robust_benchmarking.pdf)
11. [Stepping towards noiseless Linux environment](https://dl.acm.org/doi/10.1145/2318916.2318925)
12. [Multi-threaded programs forced onto a set of isolated cores have all threads scheduled on one CPU](https://bugzilla.kernel.org/show_bug.cgi?id=116701)
13. [cset-shield(1)](https://manpages.ubuntu.com/manpages/trusty/man1/cset-shield.1.html)