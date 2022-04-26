# PIPES
1. Pipes (only b/w related process --> parent --> child) -->unidirectional, only 1 process can read/write, ex: find | grep --> runs on same terminal, running them on different terminals (unrelated process is not possible)
2. Named Pipes (can be b/w unrelated process, another name FIFO) --> bidirectional

# Shared Memory
Fastest,
needs synchrinozation technique between 2 process, else memory corruption can happen

#Sockets
Domain/Unix socket (AF_LOCAL/AF_UNIX)
TCP/IP socket can also communicate between different machines --> so can be scaled in multi machine env
TCP/IP (AF_INET) is comparables speed to AF_UNIX when used with localhost(127.0.0.1)
no synchronization needed with 1 client/1 server
server can handle multiple clients, with select() API


#Dbus
libdbus
system runs dbus daemon(uses libdbus)--> listens to all the clients on the bus --> clients can be informed of other process ex: system uses this for power management (??)



