# What parameters should be optimized?

## Linux
### Basic
* System level restriction: The operating system sets a global file descriptor limit that controls the maximum number of files that the entire system can open simultaneously.
* User level restriction: Each user is limited by a file descriptor, which controls the maximum number of files that this user can open simultaneously.
* Process level restriction: Each process also has a file descriptor limit, which controls the maximum number of files that a single process can open simultaneously.

### Too many open files
The fundamental reason for this problem is that a large number of network (file) connections were opened in a short period of time, exceeding the operating system's limit on the number of file descriptors allowed to be opened by a single process.

```unix
$ ulimit -n
1024
```
> Default output 1024 or 65535

A single process can only maintain a maximum of 1024 network (such as TCP) connections simultaneously.

You can support a larger number of network connections by increasing this parameter.

- Temporary settings
```unix
$ ulimit -HSn 1048576
```
Only valid in the current session (terminal), invalid after exiting or restarting.

- Permanent settings
Modify the configuration file/etc/security/limits.conf:

```unix
$ sudo vim /etc/security/limits.conf

# Add the following content (e.g. support for millions of connections)
# Restart permanently effective

# The maximum number of processes that a single process can open
# Indicates that different values can be configured for different users
# Of course, in practical situations, network applications generally have exclusive access to all resources of the entire host/container
# Adjust file descriptor restrictions
# Note: The actual effective value will be based on the smaller of the two (so the best method is to keep the two values the same)
* soft nofile 1048576
* hard nofile 1048576
root soft nofile 1048576
root hard nofile 1048576

$ sysctl -p
# Make it effective immediately

```

- Modify the number of files that can be opened
The number of file descriptors opened by a single process cannot exceed the number of file descriptors of all processes in the operating system (/doc/sys/fs/file max), so the corresponding value needs to be modified:

```unix
$ sudo vim /etc/sysctl.conf

# The total number of files that can be opened by all processes of the operating system
# Add/modify the following content
# Note: This setting only restricts non root users and does not affect root users
fs.file-max = 16777216

# The number of files that can be opened at the process level
# Alternatively, it can be set to a value slightly larger than the soft nofile and hard nofile
fs.nr_open = 16777216

$ sysctl -p

```

- View the current number of file descriptors

```unix
$ cat /proc/sys/fs/file-nr

# The first number represents the number of file descriptors currently used by the system
# The second number represents the number of file descriptors that have been released after allocation
# The third number is equal to file max
1344    0       1048576
```

### Kernel parameter tuning

In addition to tuning the number of file descriptors parameter just now, it is also necessary to tune some kernel parameters.
Open the system configuration file /etc/sysctl.conf and add (or modify) the following configuration data. The parameter names and their roles have been written in the comments.

```unix
# Set the TCP TIMENVAIT quantity for the system, if it exceeds this value
# No need to wait for 2MSL, just close it directly
net.ipv4.tcp_max_tw_buckets = 1048576

# Reuse the socket that is in TIMENVAIT state for a new connection
# If the timestamp of the new connection is greater than the latest timestamp of the old connection
# Reuse the existing TIMENVAIT connection in this state, with these two parameters mainly targeting the receiver (server)
# For the sender (client), these two parameters have no effect
net.ipv4.tcp_tw_reuse = 1
# Must be used in conjunction with
net.ipv4.tcp_timestamps = 1

# Enable fast recycling of TIMETWAIT resources
#net.ipv4.tcp_tw_recycle = 1
# Can recycle TIMETWAIT sockets faster
# This option will cause clients on NAT networks to timeout, it is recommended to set it to 0
# Because when different hosts from the same public IP address attempt to establish a connection with the server, the server will reject the new connection due to a timestamp mismatch
# This is because the kernel will consider these connections as retransmissions of old connections
# This configuration will be removed on Linux/4.12
# In future versions, viewing/setting will prompt "cannot stat/pc/sys/net/ipv4/tcp_tw_cycle"
#net.ipv4.tcp_tw_recycle = 0

# Reduce the number of keep alive detection packets sent before connection failure after Keepalive detection failure
net.ipv4.tcp_keepalive_probes = 3

# Shorten the interval time for sending Keepalive detection packets
net.ipv4.tcp_keepalive_intvl = 15

# Shorten the interval between the last data packet and the Keepalive detection packet

# Reduce TCP connection keep alive time
# It determines how often TCP connections send keep alive probe packets when there is no data transmission, to ensure that the other end of the connection still exists
# Default is 7200 seconds
net.ipv4.tcp_keepalive_time = 600

# Controlling the timeout retransmission frequency of TCP determines the maximum number of times the kernel can retransmit data packets in the event of TCP connection loss or no response
# If no confirmation packet is received from the other party after this number of times, the TCP connection will be terminated
net.ipv4.tcp_retries2 = 10

# Shorten the timeout period in TIMETWAIT state
# Decided the duration for which the TCP connection remains in FIN-WAIT-2 state after sending the FIN (Finish) packet (invalid for FIN-WAIT-1 state)
# The main function is to reserve resources for a period of time while waiting for the other party to close the TCP connection when it is closed
# If the FIN packet is not received after this time, the connection will be closed
# Faster detection and release of unresponsive connections, freeing up resources
net.ipv4.tcp_fin_timeout = 15

# Adjust the size of TCP receive and send windows to improve throughput
# The three values are min, default, and max, and the system will automatically adjust the size of the TCP receive/send buffer based on these settings
net.ipv4.tcp_mem = 8388608 12582912 16777216
net.ipv4.tcp_rmem = 8192 87380 16777216
net.ipv4.tcp_wmem = 8192 65535 16777216

# Defined the maximum length of the listening queue for each port in the system
net.core.somaxconn = 65535

# Increase the capacity of the semi connected queue
# In addition to system parameters (net.core.somaxconn, net.ipv4.tcp_max_syn_backlog)
# The backlog parameter set by the program will also affect it, and the smaller of the three values shall prevail
net.ipv4.tcp_max_syn_backlog = 65535

# How to handle new connections when the fully connected queue is full?
# If set to 0 (default)
# The ACK message sent by the client will be directly discarded, and then the server will resend the SYN+ACK (retransmission) message
# If the connection timeout set by the client is relatively short, it is easy to timeout here and return a connection timeout error, so there will be no further discussion
# If the connection timeout set by the client is relatively long, after receiving the SYN+ACK (retransmission) message from the server, it will be considered that the previous ACK message has been lost
# So we sent the ACK message again, perhaps waiting until the server's fully connected queue became available before establishing the connection
# After the server reaches the maximum number of retry attempts (tcp_synack_retry), send an RST message to the client
# By default, the tcp_synack_recalls parameter is equal to 5, and an exponential backoff algorithm is used
# That is to say, the retry time intervals for 5 times are 1s, 2s, 4s, 8s, 16s, totaling 31s
# After the 5th retry is sent out, we still need to wait for 32 seconds to know that the 5th retry has also timed out, so we need to wait for a total of 1 second+2 seconds+4 seconds+8 seconds+16 seconds+32 seconds=63 seconds
# If set to 1
# The server sends an RST message directly to the client and returns a connection reset by peer
# Setting it to 1 can prevent the server from sending SYN+ACK to the client
# But it will bring another problem: the client cannot determine the specific reason for the server's rejection based on the RST message:
# Because there is no application listening on the corresponding port, the entire team is still full
# Apart from system parameters (net. core. somaxconn)
# The backlog parameter set by the program will also affect it, and the smaller of the two values shall prevail
# So the size of the fully connected queue=min (backlog, somaxconn)
net.ipv4.tcp_abort_on_overflow = 1

# Increase the buffer size of each socket
net.core.optmem_max = 81920
# Increase the size of the socket receive buffer
net.core.rmem_max = 16777216
# Increase the size of the socket send buffer
net.core.wmem_max = 16777216

# Increasing the length of the network interface queue can avoid packet loss under high load conditions
# The maximum number of packets allowed to be sent to the queue when the rate at which each network interface receives packets is faster than the rate at which the kernel processes these packets
net.core.netdev_max_backlog = 65535

# Increasing the size of the connection tracking table can support more concurrent connections
# Note: If the firewall is not turned on, an error message will appear saying "net. netfilter. nf_comntrack_max" is an unknown key. Ignore it
net.netfilter.nf_conntrack_max = 1048576

# Shorten the timeout period for connections in TIMENVAIT state in the connection tracking table
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 30

$ sysctl -p
```

If the system has already used the parameter net.ipv4. tcp_syncookies, the parameter net.ipv4. tcpmax_styn_macklog will automatically become invalid.

### Client oriented parameters
When the server acts as a 'client' (such as a proxy server), each connection needs to be assigned a temporary port number when connecting to the backend server.

```unix
# Query the temporary port number range for system configuration
$ sysctl net.ipv4.ip_local_port_range

# Add temporary port number range for system configuration
$ sysctl -w net.ipv4.ip_local_port_range="10000 65535"

$ sysctl -p
```
