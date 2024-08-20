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








