**Backwards incompatibilities:**

* The SFTP `write()` and `read()` method names were changed to `writeData()` and `readData()` respectively. The reason for this is that `write()` and `read()` are method names already used by writable/readable streams, which are now used to implement SFTP support (via [`ssh2-streams`](https://github.com/mscdex/ssh2-streams)).


**Improvements:**

* Extracted SSH2 and SFTP protocol packet parsing and writing to a separate module: [`ssh2-streams`](https://github.com/mscdex/ssh2-streams). This makes the client code much cleaner and allows others to write their own custom SSH2/SFTP clients and/or servers at a lower level.

* Server implementations added for both SSH2 and SFTP (although the SFTP server support is just a straight up SFTP stream from `ssh2-streams`, whereas a separate, higher-level server class exists for SSH2).

* Simplified channel handling by combining Channel/ChannelStream classes.
