
#### Use Cases
	Detecting and troubleshooting network problems
	Detecting security anomalies
	Investigating and learning protocol details

#### Tools
	Display Filter Bar : Used for querying and filtering
	Colouring Packets:
		View -> Coloring Rules
		Colourise Packet List
		View -> Conversation Filter
	Traffic Sniffing -> Shark symbol
	Merge PCAP files:
		File -> Merge
	View File Details:
		Statistics -> Capture File Properties
#### Packet Dissection
	Packets consist of 5 to 7 layers
	The Frame (Layer 1):
		details specific to the Physical Layer
	Source [MAC] (Layer 2):
		will show source and destination MAC addresses
	Source [IP] (Layer 3):
		will show source and destination IPv4 addresses
	Protocol (Layer 4):
		details of the protocol (UDP/TCP) and source/destination ports
	Protocol Errors:
		specific segements from TCP that needed to be reassembled
	Application Protocol (Layer 5):
		details to the protocol used (HTTP, FTP, SMB)
	Application Data:
		application-specific data
#### Packet Navigation
	go to Packet
		GO ->
	Find Packets
		Edit -> Find Packet
		input types (Display filter, hex, String, Regex)
		search in (packet list, packet details, packet bytes)
	Mark Packets
		Edit or right click
		marked will be shown in black
		will be lost after closing file
	Packet Comments
		added comments will stay after exiting
	Export packets
		via File menu
	Export Objects
		only possible for DICOM,HTTP,IMF,SMB,TFTP
	Time Display Format
		Standard is Time since Capture
		can be changed in View -> Time Display Format (e.g to UTC)
#### Expert Info
	wireshark detects specific states of protocols to help analysts
	false positives/negatives possible


| Severity | Colour | Info                                                    |
| -------- | ------ | ------------------------------------------------------- |
| Chat     | Blue   | Information on usual workflow                           |
| Note     | Cyan   | Notable events like application error codes             |
| Warn     | Yellow | Warnings like unusual error codes or problem statements |
| Error    | Red    | Problems like malformed Packets                         |

| Group      | Info                       |
| ---------- | -------------------------- |
| Checksum   | Checksum errors            |
| Comment    | Packet comment detection   |
| Deprecated | Deprecated protocol usage  |
| Malformed  | Malformed packet detection |
Analyse -> Expert Information to view all available information via a dialog box.

#### Packet Filtering
	Capture Filters:
		capturing only packets valid for the used filter
	Display Filter:
		viewing the packets valid for the used filter
	Apply as Filter
		Analyze -> Apply as Filter
			filter only a single entity of the packet
		Analyze -> Conversation Filter
			investigate a specific packet number and all linked packets
	Prepare as Filter
		helps create display filters
	Apply as Column
		Analyze -> Apply as Column
		add columns to the packet list pane
	Follow Stream
		Analyze -> Follow TCP/UDP/HTTP Stream
		follow traffic streams
	Simple Display Filter Queries
		easiest way to filter quickly huge amounts of packets
		Filter by Protocol Name
			type in protocol name
		Filter by Port Number
			structure tcp.port==<port number> or udp.port==
			for http tcp.port==80
		Filter by IP
			ip.addr==<IP address> e.g. ip.addr==192.168.1.2
			