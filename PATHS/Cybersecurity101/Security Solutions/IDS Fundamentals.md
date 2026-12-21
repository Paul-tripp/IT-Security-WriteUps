	Intrusion Detection System
	monitors traffic for known signatures or unusual patterns
	alerts analysts to activity that may be malicious


#### Categorization

	IDS categorization depends on its deployment and detection modes
###### Deployment Modes

	Host Intrusion Detection System (HIDS)
		installed individually on the hosts
		detecting potential security threats associated with that host
		detailed visibility of the host's activities.
		challenging in large networks since they are resource-intensive
		and require management on each host

	Network Intrusion Detection System (NIDS):
		detecting potentially malicious activities within the whole network
		monitor network traffic of all host involved
		provided centralized view of all detections inside the whole network

###### Detection Modes
	Signature-Based IDS:
		signatures of known attacks are preserved by the IDS in their database
		it detects the same signature in an attack and reports it
		can only detect attacks that happened previously

	Anomaly-Based IDS:
		first learns the normal behavior (baseline) of the network system
		performs detection of any deviation from the normal behavior
		detect abnormalities inside the network or system by comparing the current
		state with the normal behavior
		may generate a lot of false positives
		can be reduced by fine-tuning

	Hybrid IDS:
		combines the detection methods of signature-based IDS and Anomaly-based IDS


###### IDS Example Snort
	widely used open-source IDS solution
	uses signature and anomaly-based detections to identify known threats

	Modes:
		Packet sniffer mode
			reads and displays network packets without performing analysis
			can be helpful for troubleshooting
		Packet logging mode
			performs detection on the network traffic in real-time
			normaly displays detection alerts on the console
			in logging mode it logs the network traffic as a PCAP file
		Network Intrusion Detection mode
			primary mode that monitors traffic in real-time and applies its rule
			files to identify known attack patterns
			if there is a match it generates an alert

###### Snort Usage

	Rule Format:
		Action : specifies which action to take when the rule triggers
				e.g (alert)
		Protocol: refers to the protocol that matches the rule. e.g. (icmp)
		Source IP
		Destination IP
		Destination Port
		Rule metadata : every rule has metadata defined at the end in paranthesis
				Message (msg): displayed when the rule triggers
				Signature ID (sid): unique identifier for that rule
				Rule revision (rev): rule revision number. incremented whenever
						the rule is modified

###### Practical Lab

PCAP analysis:
	snort -q -l /var/log/snort -r Intro_to_IDS.pcap -A alert_fast -c /etc/snort/snort.lua
	source IP: 10.11.90.211
	othe rule message : Ping Detected
	sid:  1000002