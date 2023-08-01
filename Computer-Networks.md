Lecture 1

default router:
If you can't find receiver, give me the packets and let me take care of sending them to the receiver
understand the first two cases

Proxy ARP
providing a proxy service for someone else
Eg. network with three hosts have their ARP service disabled. The router acts as a proxy for them. They're not necessarily subnetted
REverse ARP,
Inverse ARP,
Gratuitous ARP

ICMP

ROUTER ADVERTISEMENT MESSAGES

Lecture 2:

IP Routing: sende IP packets at intermidiate IP router
routing table

Forwarding: taking a packet, looking at address, consulting forwarding? table for an outgoing interface, sending the packet accordingly

forwarding table is arranged so lookup is optimised, routing table is optimised for topology calculation (if topology changes we can rewrite)

Interfaces
Static configuration- Manual routes
Dynamic updates - keep discovering the topology

how do you define as more specific route based on mask length n
10.0.0.0/n
Administrative Distance

manually configured routes are considered the best routes

hos specific ands network-specific

Default Route: used when there is no info about the next specific hop to 