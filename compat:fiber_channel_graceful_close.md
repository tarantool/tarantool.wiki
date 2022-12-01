# Fiber channel graceful close

Before the change there was an unexpected behavior when using
channel:close(), as it closed the channel entirely and discarded all
unread events.

## Old and new behavior
tarantool.compat lets you chose between channel force and graceful close,
the latter being the `new` behavior. You can select `new`/`old` behavior
in tarantool.compat, it will affect all channels existing and future.

## Known compatibility issues
At this point we do not know any incompatible modules.

## Detecting issues in you codebase
The new behavior is mostly backward compatible, the only known problem that
could appear is when code relies on channel being entrirely closed after
`ch:close()` and `ch:get()` returning `nil`.
