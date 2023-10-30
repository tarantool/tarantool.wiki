**Note:** Please consider using `tt coredump`, see https://www.tarantool.io/en/doc/latest/reference/tooling/tt_cli/coredump/

The script for collecting coredump is [here](https://github.com/tarantool/tarantool/blob/master/tools/tarabrt.sh).
The collected artifacts can be easily loaded via [gdb.sh](https://github.com/tarantool/tarantool/blob/master/tools/gdb.sh).


```bash
# download the script for collecting coredumps
curl -o tarabrt.sh https://raw.githubusercontent.com/tarantool/tarantool/master/tools/tarabrt.sh
# you can use wget as an alternative to curl
# wget https://raw.githubusercontent.com/tarantool/tarantool/master/tools/tarabrt.sh

# give permission to execute the script
chmod +x tarabrt.sh

# show help
./tarabrt.sh -h
```

