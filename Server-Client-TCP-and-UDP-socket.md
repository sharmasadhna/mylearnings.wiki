https://www.bogotobogo.com/cplusplus/sockets_server_client.php


# 7 steps in server socket:
1. create socket ==socket() --> return fd
2. bind == //connect to port
3. listen == 
4. accept   === new client fd; 
5. send/recv or read/write
6. shutdown
7. close

# 5 steps in client socket:
1. create socket ==socket() --> return fd
2. connect   === 
3. send/recv or read/write
4. shutdown
5. close


** socket is a way to communicate with other process using usual file descriptors,