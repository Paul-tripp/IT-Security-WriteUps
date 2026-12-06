
### DNS
	Domain Name System
	mapping domain names to IP addresses
	operates on Layer 7
	uses UDP port 53 default 
	and TCP port 53 as fallback

	A record: maps hostname to one or more IPv4 adresses.
	AAAA record: maps to one or more IPv6 adresses
	CNAME record: (Canoncial Name) maps domain name to another domain name.
	MX record: (Mail Exchange) specifies the mail server responsible for a domain

### WHOIS
	look up the records of any registered domain name
	provides information about the entity that registered the domain

### HTTP(S)
	(Secure) Hypertext Transfer Protocol

	GET: retrieves data from a server
	POST: allows to submit new data to a server
	PUT: create a new ressource or update and overwrite Information
	DELETE: delete a specified file or ressource

	commonly use TCP ports 80,443 
	less commonly 8080, 8443

### FTP
	File Transfer Protocol

	USER: used to input username
	PASS: used to enter password
	RETR: (retrieve) is used to download a file from the FTP server to client
	STOR: (store) is used to upload a file from the client to the FTP server
	type ascii: switches to ascii mode useful for text files

	listens on TCP port 21 by default
	
### SMTP
	simple mail transfer protocol

	HELO or EHLO: initiates SMTP session
	MAIL FROM: specifies senders email address
	RCPT TO: specifies recipients email address
	DATA: indicates that the client will begin sending the content of the email
		message
	. : is sent on a line by itself to indicate the end of the email message

	listens on TCP port 25 by default

### POP3
	post office protocol version 3
	retrieving emails

	AUTH: starts authentication process
	USER <username>: identifies the user
	PASS <password>: provides the users password
	STAT: requests the number of messages and total size
	LIST: lists all messages and their sizes
	RETR <message_number>: retrieves the specified message
	DELE <message_number>: marks a message for deletion
	QUIT: ends the POP3 session applying changes

	listens on TCP port 110 by default
### IMAP
	Internet Message Access Protocol
	synchronized mailbox

	LOGIN <username> <password>: authenticates the user
	SELECT <mailbox>: selects the mailbox folder to work with
	FETCH <mail_number> <data_item_name>: fetch messages
		e.g. Fetch 4 body[] -> email 4 header and body
	MOVE <sequence_set> <mailbox>: moves messages to another mailbox
	COPY <sequence_set> <data_item_name>: copies the messages to another mailbox
	LOGOUT: logs out

	listens on TCP port 143 by default


### Port Numbers:


| Protocol | Tranport Protocol | Default Port Number |
| -------- | ----------------- | ------------------- |
| TELNET   | TCP               | 23                  |
| DNS      | UDP or TCP        | 53                  |
| HTTP     | TCP               | 80                  |
| HTTPS    | TCP               | 443                 |
| FTP      | TCP               | 21                  |
| SMTP     | TCP               | 25                  |
| POP3     | TCP               | 110                 |
| IMAP     | TCP               | 143                 |



