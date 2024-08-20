# Overview
Distributed Denial of Service (DDoS) attack is a common form of network attack, in which attackers send a large number of requests to the target server, making it unable to connect to the network and provide services normally.

DDoS attacks are usually initiated by a large number of "zombie" computers (also known as "bots" or "botnets") distributed around the world, which may be infected with malicious software. Attackers can launch attacks through remote command control to disguise the source of the attack and increase its power.

# SYN Flood
## Overview
SYN Flood attack is aimed at semi connected queues. The attacker keeps sending connection establishment requests to the server, but only completes the first step when establishing the connection. In the second step, when the attacker receives the SYN+ACK from the server, they intentionally drop the message and do nothing. This repeated execution of the attack process will quickly fill the server's semi connected queue, and other normal requests cannot establish a connection with the service. The attacker's goal is achieved.

### hping3
hping3 (another tool developed by Redis authors) can construct TCP/IP protocol packets for system security auditing, firewall testing, DDoS attack testing, and more.

```unix
#The - S parameter represents the SYN (synchronization sequence number) for setting the TCP protocol
#- p means the destination port is 80
#- i u10 means sending a network frame every 10 microseconds
#-- random source randomizes the source IP address (simulating more realistic attacks)
#Current host: 192.168.0.2, acting as a "client" to initiate TCP connections
$ hping3 -S -p 80 -i u10 192.168.0.30


#Capture packets on host 192.168.0.30
$ tcpdump -i eth0 -n tcp port 80


#Flags [S] indicate that this is a SYN packet
#A large number of SYN packets indicate that this is a SYN Flood attack
09:15:48.287047 IP 192.168.0.2.27095 > 192.168.0.30: Flags [S],  seq 1288268370, win 512, length 0
09:15:48.287050 IP 192.168.0.2.27131 > 192.168.0.30: Flags [S],  seq 2084255254, win 512, length 0
09:15:48.287052 IP 192.168.0.2.27116 > 192.168.0.30: Flags [S],  seq 677393791, win 512, length 0
09:15:48.287055 IP 192.168.0.2.27141 > 192.168.0.30: Flags [S],  seq 1276451587, win 512, length 0
09:15:48.287068 IP 192.168.0.2.27154 > 192.168.0.30: Flags [S],  seq 1851495339, win 512, length 0

```
![image](https://github.com/user-attachments/assets/f5b6fc76-ad10-4ff4-bc35-213bc73b911a)

1. The client (attacker) constructs a large number of SYN packets and requests to establish a TCP connection
2. After receiving a SYN packet, the server (attacked party) will send a SYN+ACK packet to the source IP (client) and wait for the last ACK packet of the three-way handshake until timeout
3. After a period of time, the semi connection queue on the server will become full, making it impossible to establish a new TCP connection

## How to defend
SYN Flood mainly attacks TCP's semi connected queue, so the most important preventive measure is how to prevent the semi connected queue from being filled up by malicious connections?

![image](https://github.com/user-attachments/assets/8a7be562-ba42-408f-b701-bc5617596bcb)
1. The TCP connection on the server will be in SYN-RECEIVED state
2. The key to viewing TCP semi open connections lies in the SYN-RECEIVEN status of the connection



