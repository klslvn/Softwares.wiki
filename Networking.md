LAN protocols - Ethernet, Fast Ethenet, Gig Ethernet, WiFi, FDDI, ATM.<br>
WAN protocols - X.25, Frame relay, ISDN, DSL<br>
Routing protocol - IGRP, EIGRP<br>
Communication Model - TCP/IP, OSI

Network devices - Hub, Switch, Router, NIC.<br>
Switch uses MAC address.<br>
Router uses IP to connect within the network.<br>
Bridge - to connect different networks.<br>

### IP address class
Class A - First bit of first octet is 0.<br>
Class B - First 2 bits of first octet are 10.<br>
Class C - First 3 bits of first octet are 110.<br>
Class D - First 4 bits of first octet are 1110.<br>
Class E - First 4 bits of first octet are 1111.

### Ports
53 UDP is used by DNS.

### Trivia
DNS converts domain to IP.<br>
ARP converts MAC address to IP.

UDP - Connectionless service, no guaranteed delivery, not sequential.<br>
TCP - Connection oriented service, guaranteed delivery through ack, sequential.

TCP header have information about ports<br>
IP header have information about IP address<br>
Ethernet header have information about MAC address

Frame container Ethernet header. Ethernet contains IP header. IP contains TCP header. TCP contains TLS header.

3 way handshake - SYN, SYN ACK, ACK.

Name server should be updated at the domain registrar.

A record points domain to an IPv4 address<br>
AAAA record points domain to an IPv6 address<br>
CNAME record points one domain to another<br>
TXT record is used for HTTP verification<br>
MX record is used for mail exchange

Let's encrypt supports only domain validation<br>
Domain control validation is done by adding a CNAME record

Edge certificate used between browser and reverse proxy<br>
Origin certificate used between reverse proxy and web server

ip_hash - subsequent request from users will be sent to the same server<br>
X-Forward - helps in identifying source IP

8.8.8.8 is the DNS server of Google