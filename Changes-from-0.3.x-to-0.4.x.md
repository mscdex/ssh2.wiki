**Backwards incompatibilities:**

* `pingInterval` connection option has been removed in favor of the approach taken by OpenSSH for detecting dead connections. The old mechanism relied on the OS to know when the connection was pronounced dead. The OS settings for determining this can vary, so it's not a very reliable solution. The `keepaliveInterval` and `keepaliveCountMax` options are now used instead. Also, like OpenSSH, this keepalive behavior is disabled by default.

**Improvements:**

* Significantly faster SSH2 and SFTP protocol parsers.

* Extracted SSH2 and SFTP protocol packet parsers and writing to a separate module: [`ssh2-streams`](https://github.com/mscdex/ssh2-streams). This makes the client code much cleaner and gives others the ability to write their own custom SSH2/SFTP clients and/or servers (at a lower level).

* Server implementations added for both SSH2 and SFTP (although the SFTP server support is just a straight up SFTP stream from `ssh2-streams`, whereas a separate, high-level server API exists for SSH2).

* Added access to implementation-specific features, such as OpenSSH's "no more sessions" request and forwarding (in both directions) of UNIX domain sockets.

* Simplified channel handling by combining Channel/ChannelStream classes.

* Added support for PPK (PuTTY's native key) format in addition to the OpenSSH key format.

* `agentForward` can be set on a per-request (e.g. `exec()` or `shell()`) basis instead of being specified upfront at `connect()` time. However, due to OpenSSH's implementation of this feature, once agent forwarding is successfully enabled it will always be enabled for the life of the connection (even if you pass `agentForward: true` to `exec()` or `shell()`). Additional agent forwarding requests for a connection will be ignored.