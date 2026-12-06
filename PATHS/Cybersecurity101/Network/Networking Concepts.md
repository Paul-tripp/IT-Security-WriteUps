
## OSI-Model

#### 1.Physical Layer
	physical connection (ethernet cable , optical fibre cable 
	Wifi radio bands 2.4,5,6 -GHz band )
#### 2. Data Link Layer
	protcols that enable data transfer between nodes on the same network
	agreement between different systems(same network segment)
	on how to communicate
	(Ethernet, Wifi)
#### 3. Network Layer
	sending Data between different Networks
	logical adressing, routing
	(IP, ICMP , VPN)
#### 4. Transport Layer
	enables end-to-end communication
	(TCP, UDP)
#### 5. Session Layer
	establishing, maintaining, synchronising communication between 
	different hosts.
	(NFS, RPC)
#### 6. Presentation Layer
	ensures data is delivered in a form the application layer can 
	understand.
	Handles encoding,compression, encryption.
	
#### 7. Application Layer
	provides network services to end-user applications
	(HTTP, FTP, DNS, POP3, SMTP, IMAP)


## TCP/IP Model
#### Application Layer
	covers OSI-Layers 7,6,5
#### Transport Layer
	corresponds to OSI-Layer 4
#### Internet Layer
	corresponds to OSI-Layer 3
#### Link Layer
	corresponds to OSI-Layer 2


## IP-Adresses / Subnets

0 and 255 are reserved for network and broadcast adress
subnet mask: e.g 255.255.255.0 or /24 
#### private IP-Adresses
	10.0.0.0 - 10.255.255.255
	172.16.0.0 - 172.31.255.255
	192.168.0.0 - 192.168.255.255
	

#### Routing

	forwards data packets to the proper network.
	functions at Layer 3


## UDP / TCP

#### UDP
	User Data Protocol
	connectionless 
	no guarantee that a packet arrives
#### TCP
	Transmission Control Protocol
	connection-oriented
	receiver acknowledges reception of data
	Three way Handshake: (SYN-Synchronise, ACK-Acknowledge)
		1.SYN-Packet : client -> server
		2. SYN-ACK Packet: server -> client
		3. ACK-Packet: client -> server

#### Encapsulation

	refers to the process of every layer adding a header 
	(sometimes a trailer as well)


#### Telnet
	Teletype Network
	remote terminal connection
	sends everthing in cleartext
