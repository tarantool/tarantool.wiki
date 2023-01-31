# JSON encode escape forward slash

For unknown reason in upstream lua_cjson `'/'` was escaped
while according to the standard [rfc4627] it is unnecessary and is
questionably compatible with other implementations.

## Old and new behavior
tarantool.compat lets you chose between json encoder escaping `'/'` and not.

You can select new/old behavior in tarantool.compat. It will affect global
serializer instance and all others created with `json.new()` afterwards.

Note that this option also affects the way log messages are encoded when
written to the log in the json format (`box.cfg.log_format` is set to `'json'`).

## Known compatibility issues
At this point we do not know any incompatible modules.

## Detecting issues in you codebase
Both encoding styles are correct from JSON standart's standpoint, but if
your module relies on encodings results bytewise, it may break with this change.
Be cautious if you do the following:
 - hash results of `json.encode()`
