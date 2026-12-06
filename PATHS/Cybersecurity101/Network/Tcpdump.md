
#### Basic Packet Capture
	Specify the Network Interface:
		-i INTERFACE e.g. -i eth0
		listen to all -i any
		ip address show (ip a s) would list all available network interfaces
	Save the Captured Packets:
		saving to a file: -w file
	Read Captured Packets from a File:
		-r File
	Limit the Number of Captured Packets:
		-c COUNT
	Dont Resolve IP Addresses and Port Numbers
		tcp will resolve ip addresses and print domain names where possible
		-n stops dns lookups
		-nn stops ports being resolved
	Produce (More) Verbose Output
		-v -> (TTL, identification,total length and options in an IP packet)
		-vv or -vvv are even more verbose
		
#### Filtering Expressions

###### Logical Operators
	and
	or
	not

| Command                                  | Explanation                                          |
| ---------------------------------------- | ---------------------------------------------------- |
| tcpdump host IP or tcpdump host HOSTNAME | Filters packets by IP adress or hostname             |
| tcpdump src host IP                      | Filters packets by specific source host              |
| tcpdump dst host IP                      | Filters packets by specific destination host         |
| tcpdump port PORT_NUMBER                 | Filters packets by port number                       |
| tcpdump src port PORT_NUMBER             | Filters packets by specified source port number      |
| tcpdump dst port PORT_NUMBER             | Filters packets by specified destination port number |
| tcpdump PROTOCOL                         | Filters packets by protocol                          |
counting lines via wc pipe

#### Advanced Filtering

	greater LENGTH (greater or equal in length)
	less LENGTH (less or equal in length)
	 man pcap-filter
###### Binary Operations
	tcpdump "tcp[tcpflags] (==/&/!=/|)  "
	tcp-syn, tcp-ack, tcp-fin, tcp-rst, tcp-push

###### Header Bytes
	proto[expr:size]
	proto:
		protocol e.g. arp,ether,icmp,ip,ip6,tcp,udp
	expr
		indicates the byte offset where 0 refers to the first byte
	size
		indicates the number of bytes that ineteres us which can be done in one two
		or four. Optional and one by default

#### Displaying Packets
	-q: Quick Output
		brief packet information
	-e: Print link level header
	-A: show packet data in ASCII
	-xx: Show packet data in hexadecimal format
	-X: show packet headers and data in hex and ASCII
