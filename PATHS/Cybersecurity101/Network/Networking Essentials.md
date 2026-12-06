
### DHCP

	Dynamic Host Configuration Protocol
	application-level protocol
	relies on UDP 
	server listens on UDP port 67
	client sends from UDP port 68

##### Dora
	1.DHCP Discover: client broadcasts DHCPDISCOVER message seeking local 
		DHCP server
	2.DHCP Offer: server responds with DHCPOFFER message with an available 
		IP-adress
	3.DHCP Request: client responds DHCPREQUEST to indicate it accepts IP
	4.DHCP Acknowledge: server responds DHCPACK to confirm the ip is assigned
		to client
### ARP
	Adress Resolution Protocol
	find MAC address of another device on the ethernet

	request is send to broadcast MAC-address (ff:ff:ff:ff:ff:ff)
	reply from host with matching ip sends his MAC-address
	hosts can exchange data via dat link frames

### ICMP
	Internet Control Message Protocol
	used for Network diagnostiscs and error report

	ping: test connectivity to a target and measures round trip time RTT
		linux: sends 56 bytes +8 ICMP Header +20 IP header
		windows: sends 32 bytes
	traceroute: discover route from host to target
		starting with a packet with TTL set to 1
		router responds with ICMP time exceeded message and reveals its adress
		increasing TTL until the target replies
	
### Routing Protocolls

#### OSPF
	Open Shortest Path First : allows routers to share information about network
	topology and calculate the most efficient paths.
	routers exchange updates about state of their connected links and networks
	each router has a complete map of the network
#### EIGRP
	Enhanced Interior Gateway Routing Protocol
	Cisco proprietary protocol that combines aspects of different routing algos
	routers share information about networks they can reach and the cost 
	(bandwiths, delay) associated with those routers.
#### BGP
	Border Gateway Protocol
	primary routing protocol of the internet
	different networks exchange routing information and establish paths for data
	travel between these networks.
	helps ensure data can be routed efficiently across the internet
#### RIP
	Routing Information Protocol
	simple protocol often used in small networks
	routers share information about networks they can reach and the number of hops 
	required.
	Each router builds a routing table, choosing the routes with the fewest hops.

### NAT
	Network Adress Translation
	using one public IP for many private IPs
	router maintains a table that maps internal IPs and ports to
	external IP and port.
	

