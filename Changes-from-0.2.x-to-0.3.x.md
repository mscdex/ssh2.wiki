**Backwards incompatibilities:**

* `ChannelStream` objects from `exec()` or `shell()` have a `stderr` property now that is a separate Readable stream containing only data incoming on stderr. Before 0.3, stderr data was indicated by a second argument passed to 'data' event handlers.

* Some SFTP method signatures were updated to match that of their node (v0.10.x) fs module counterparts (e.g. `appendFile()`).

* SFTP `readdir()` now matches the behavior of `fs.readdir()` in that the '.' and '..' are removed from the directory listing.


**Improvements:**

* `ChannelStream` objects are now streams2 streams.

* Lower memory usage per Connection.

* SSH Agent-related debug output to help catch Agent-related problems (e.g. no keys added).

* Protocol parser errors are now re-emitted from the Connection.

* Parsing behavior for RFC4716 public keys now more closely matches that described in the RFC.

* The SFTP `readdir()` now allows a `path` in addition to a `handle` as the first argument. Passing in a `path` will retrieve the entire listing of that directory (whereas using a `handle` *could* return only a portion of the listing at a time).


**Misc:**

* An Error is now emitted on the Connection when host fingerprint verification fails.