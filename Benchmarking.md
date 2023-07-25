## Recommendations for how to achieve stable results

Authors: Vyacheslav Ryanov, Alexander Turenko (imported from [go-tarantool](https://github.com/tarantool/go-tarantool/commit/976020c610ac34b4789a5e896ceb532e6dac285a)).

Before any judgments, verify whether results are stable on given host and how large the noise. Run test without changes and look on the report. Several times.

There are suggestions how to achieve best results:

* Close all background applications, especially web browser. Look at `top` (`htop`, `atop`, ...) and if something bubbles there, close it.
* Disable cron daemon.
* Disable TurboBoost and set fixed frequency.
  * If you're using `intel_pstate` frequency driver (it is usually default):

    Disable TurboBoost:

    ```shell
    $ echo 1 > /sys/devices/system/cpu/intel_pstate/no_turbo
    ```

    Set fixed frequency: not sure it is possible.

    * If you're using `acpi-cpufreq` driver:

    Ensure you actually don't use intel_pstate:

    ```shell
    $ grep -o 'intel_pstate=\w\+' /proc/cmdline
     intel_pstate=disable
     $ cpupower -c all frequency-info | grep driver:
       driver: acpi-cpufreq
       <...>
     ```

     Disable TurboBoost:

     ```shell
     $ echo 0 > /sys/devices/system/cpu/cpufreq/boost
     ```

     Set fixed frequency:

     ```shell
     $ cpupower -c all frequency-set -g userspace
     $ cpupower -c all frequency-set -f 1.80GHz # adjust for your CPU
     ```
* Drop clean caches, as well as reclaimable slab objects like dentries and inodes.  Once dropped, their memory becomes free. Run `sudo sh -c "sync; echo 3 > /proc/sys/vm/drop_caches"` right before benchmarking. See https://www.kernel.org/doc/Documentation/sysctl/vm.txt