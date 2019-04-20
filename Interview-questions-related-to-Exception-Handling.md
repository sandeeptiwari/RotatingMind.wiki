Q - Does a finally block always get executed in Java?
Ans.
1. If you invoke System.exit();
2. If the JVM crashes first;
3. If the JVM reaches an infinite loop (or some other non-interruptable, non-terminating statement) in the try or catch block;
4. If the OS forcibly terminates the JVM process; e.g. "kill -9 " on UNIX.
5. If the host system dies; e.g. power failure, hardware error, OS panic, etcetera.
6. If finally block is going to be executed by daemon thread and all other non daemon threads exit before finally is called.

Other than above cases finally block will execute every time.
