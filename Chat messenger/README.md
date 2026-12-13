# Chat Messenger — Client/Server (Java)
TCP chat built on `ServerSocket` and `Socket` with `BufferedReader`/`PrintStream` I/O; the server imports JDBC (`java.sql`) for database connectivity.
```bash
javac Server.java Client.java
java Server      # terminal 1
java Client      # terminal 2
```
**Concepts:** sockets, streams, exception handling, JDBC. <!-- TODO: describe what the server stores in the DB -->
