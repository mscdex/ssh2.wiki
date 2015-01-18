**Backwards incompatibilities:**

(none)


**Improvements:**

* Significantly faster SSH2 and SFTP protocol parsers.

* Extracted SSH2 and SFTP protocol packet parsers and writing to a separate module: [`ssh2-streams`](https://github.com/mscdex/ssh2-streams). This makes the client code much cleaner and gives others the ability to write their own custom SSH2/SFTP clients and/or servers (at a lower level).

* Server implementations added for both SSH2 and SFTP (although the SFTP server support is just a straight up SFTP stream from `ssh2-streams`, whereas a separate, high-level server API exists for SSH2).

* Simplified channel handling by combining Channel/ChannelStream classes.
