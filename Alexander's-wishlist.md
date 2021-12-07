1. fromhex: https://github.com/tarantool/tarantool/issues/2562
   - **Update 2021-12-08:** Done.
2. Encode to base64 w/o newlines (by default): https://github.com/tarantool/tarantool/issues/2478
   - **Update 2021-12-08:** Done (not by default, but anyway).
3. Avro-schema replacement -- a tool for verification of lua tables free of avro-schema
   restrictions, supporting null/object fields, unions, custom types and PCRE /
   function validators: https://github.com/tarantool/avro-schema/issues/26
   - **Update 2021-12-08:** Well, there is no single vision where and how it
     should be implemented. I would agree: it is more research task.
4. Libcurl bindings for sending an email: https://github.com/tarantool/tarantool/issues/2704
   - **Update 2021-12-08:** Done.
5. Libcurl bindings for parsing urls (but can be worked around using nginx-lua in my
   case): https://github.com/tarantool/tarantool/issues/1175
   - **Update 2021-12-08:** It seems, it will be done soon in the scope of
     https://github.com/tarantool/tarantool/issues/5928
6. Get current unix time / parse string time like strptime to unix time. Note: os.time()
   returns local "unix" time, but unix time must be in UTC:
   https://github.com/tarantool/tarantool/issues/2738
   - **Update 2021-12-08:** Now there is icu-date module and the new built-in
     datetime module.
7. Format unix time like strftime with local numeric timezone. Note: os.date()
   expected local "unix" time as an input:
   https://github.com/tarantool/tarantool/issues/2738
   - **Update 2021-12-08:** Now there is icu-date module and the new built-in
     datetime module.
8. Minimal UTF-8 support: split a string blob into list of symbols: related to
   the larger task: https://github.com/tarantool/tarantool/issues/2121
   - **Update 2021-12-08:** Now there is built-in utf8 module.
9. Libcurl bindings for url encoding (but worked around using [1] but the
   regexp replaced with `([^%w _.~-])` in my case):
   https://github.com/tarantool/tarantool/issues/3682
   - **Update 2021-12-08:** Still no.

[1]: https://gist.github.com/ignisdesign/4323051
