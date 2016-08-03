The board supports the protocols ARP, ICMP, IP, TCP, UDP. Or short, everything needed to allow TCP and UDP connections.

The [static IP address](Config-commands#change-the-ip-address) of the board can be changed but the ports are fixed.

## TCP 6722

When connected over TCP (port 6722), the board will only accept 6 connections at a time. To prevent starving, it will close TCP connection after they have been idle for 15 seconds.

## UDP 6723

Since UDP (port 6723) is not an end-to-end connection, there are no restrictions on how many commands can be executed per time period.

It is noteworthy that the board will execute UDP commands, but it will never answer. Therefore querying the state of the relays has to be done over TCP.

## TCP 5111

The board also listens to the TCP port 5111. Over this connection the board can be configured. E.g., its [static IP address](Config-commands#change-the-ip-address) can be changed.
