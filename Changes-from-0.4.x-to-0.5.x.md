## Backwards Incompatibilities

* Dropped support for node v0.8. It's time to move on, especially since node v0.10 and v0.12 both are already in "maintenance mode" as far as support from node core goes.

* Various algorithms/formats/etc. selected during handshakes have changed to more closely align with OpenSSH (7.1 as of this writing). This may/may not affect the ability to connect to some servers. For example, the `ssh-dss` server host key format is disabled by default, and some HMAC algorithms like `hmac-md5` and the special "96-bit" variants of larger hashes. You can see the defaults and supported values in the documentation for the copy of `ssh2-streams` used by your installation of `ssh2`. If you should somehow *need* to re-enable support for any of these algorithms, you can do so by overriding the default list of algorithms for particular categories with the new `algorithms` config option.

* **Client:** `hostVerifier` connection option is no longer purely synchronous. Before v0.5, if `hostVerifier` was set and `undefined` was returned by `hostVerifier` (e.g. no explicit `return`), then the connection would be allowed to continue. This behavior has changed in v0.5: if `true` or `false` are not explicitly returned, then `hostVerifier`'s new callback argument must be called at some point with `true` or `false` to either continue or disconnect the connection.

* **Client:** Channel streams (created by `.exec()`, etc.) emit `close` only after the stream has ended and no more data will be available. Before v0.5, the `close` event would be emitted immediately after receiving the appropriate underlying notification from the server. This change means that if you do not need/want actual data from the stream(s), you will need to explicitly drain them as you generally would for any normal Readable node stream (e.g. `stream.resume()` and `stream.stderr.resume()` (for `.exec()`/`.shell()`) are quick and easy ways to accomplish this).

* **Server:** `privateKey` and `passphrase` config options are gone. There is now the `hostKeys` config option which is set to an array of host keys to use for connections. For unencrypted keys, you can merely pass a string or `Buffer` containing the key like before. For encrypted keys, you will need to instead use an object of the form `{ key: <string or Buffer>, passphrase: <string> }`.

## Notable Improvements

* Support for connection compression (node v0.10+).

* Support for ECDH for key exchange (node v0.12+).

* Support for ECDSA keys (both for server host keys and private keys for  user authentication) (node v5.2.0+).

* Support for overriding default algorithm choices sent to the remote end via the new `algorithms` config option.

* **Client:** Support for async host fingerprint verification (`hostVerifier` now has a callback function as a second parameter).

* **Server:** Support for multiple host keys. Specifically, this allows the server to give clients the option to request keys of different types (e.g. rsa, dss, ecdsa). If more than one key of the same type is encountered, only the first one is used.