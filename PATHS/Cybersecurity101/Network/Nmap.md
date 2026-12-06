best to run with sudo or root permission
#### Specify target
	IP range using - : e.g. 192.168.0.1-10
	IP subnet using /: e.g 192.168.0.1/24 <-> 192.168.0.0-255
	Hostname: e.g. example.thm

#### Options
	-sn : ping scan
	-sL: list scan only lists targets not scanning them
###### Scanning TCP Ports
	-sT: Connect Scan
		tries to complete a TCP three-way handshake wiht every TCP port
		after success Nmap will tear down the established connection
	-sS: SYN Scan (Stealth)
		only excecutes first step of TCP three-way handshake
		leads to fewer logs
		is considered relatively stealthy
###### Scanning UDP Ports
	-sU: scan for UDP services (e.g. DNS, DHCP, NTP, SNMP, VoIP)
		doesnt require Nmap to tear down the connection
###### Limiting Target Pools
	standard the most common 1.000 ports
	-F: Fast mode -> scan most common 100 ports
	-p[range]: allows to specify range e.g. -p10-1024
		-p- scans all ports
###### OS Detection
	-o: nmap will make n educated guess about target os
###### Service and Version Detection
	-sV: version detections
		takes more time
		if mass_dns warning try again with -n
	-A: -o and -sV plus some more (e.g. traceroute)
###### Forcing the Scan
	some hosts dont reply during discovery phase
	nmap then wont launch a port scan
	-Pn : nmap treats all hosts as online and scans every host

###### Timing

| Option                                                              | Explanation                                                                              |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| -T<0-5>                                                             | Timing template - paranoid(0), sneaky(1), polite(2), normal(3), aggressive(4), insane(5) |
| --min-parallelism <"numprobes"> and --max.parallelism <"numprobes"> | Minimum and maximum number of parallel probes                                            |
| --min-rate <"number"> and --max-rate <"number">                     | Minimum and Maximum rate (packets/second)                                                |
| --host-timeout                                                      | Maximum amount of time to wait for target host                                           |

###### Verbosity and Debugging
	-V: enable verbose output
		-vv -vvv -vvvv
	-d: debbuging level output
		maximum is -d9
###### Saving Scan Report
	-oN <filename>: normal output
	-oX <filename>: XML output
	-oG <filename>: grep-able output(useful for grep and awk)
	-oA <basename>: Output in all major formats