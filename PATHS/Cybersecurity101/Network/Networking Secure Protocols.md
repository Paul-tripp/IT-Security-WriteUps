#### TLS

	Transport Layer Security
	built upon SSL
	ensures noone can read or modify exchanged data

	1. get a signed TLS certificate
	2. Server adminstrator creates a CSR and submits it to the CA
	3. CA verifies and issues digital certificate
	4. certificate can be used to identify the server

#### HTTPS
	HTTP over TLS
	1. Establish a TCP three-way handshake with the server
	2. Establish a TLS session
	3. Communicate using the HTTP protocol
#### SMTPS, POP3S and IMAPS
	analog to HTTPS they use TLS over TCP
	port numbers:
	SMTPS : 465 and 587
	POP3S: 995
	IMAPS: 993

#### SSH
	Secure Shell
	Secure Authentication
	Confidentiality
	Integrity
	Tunneling 
	X11 Forwarding

	ssh username@hostname -X(support running graphical Interfaces)
	listens on port 22

#### SFTP and FTPS
	SSH File Tranfer Protocol
	allows secure file transfer
	part of the ssh protocol suite -> port 22
	sftp username@hostname
		get filename
		put filename

	File Transfer Protocol Secure
	using TLS
	FTP port 21; FTPS port 990
	requires certificate setup
	tricky over strict firewalls

#### VPN
	virtual private Network
	allows access to a network infrastructure via the internet
	protects all data that leaves or enters a computer
	requires VPN server and client
	all traffic will be routed over the VPN connection once established
