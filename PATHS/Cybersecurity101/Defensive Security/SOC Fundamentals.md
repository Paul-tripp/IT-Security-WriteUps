	Security Operations Center
	dedicated facility operated by a specialized security team
	continuously monitor an organizations network and resources and identify
	suspicious activity

- main focus is to keep Detection and Response intact
###### Detection
	Detect vulnerabilities
	Detect unauthorized activity
	Detect policy violations
	Detect intrusions
###### Response
	Support with the incident response
		once detected there are certain step taken to respond to it
		minimizing its impact 
		performing root cause analysis

- There are three pillars of a SOC : People , Process and Technology
- A team of professional individuals working on state-of-the-art security tools in the presence of proper processes is what makes a matures SOC environment
###### People
	are known as the SOC team
	there are multiple roles such as:
		SOC Analyst (level 1): First responders to any detection. Perform basic
				alert triage to determine if a specific detection is harmful
				report these detections through proper channels
		SOC Analyst (level 2): diving deeper into the investigations and correlate
				the data from multiple sources to perform a proper analysis
		SOC Analyst (level 3): experienced professionals who proactively look for 
				any threat indicators and support in the incident response 
				activities. Critical severity detections are often security
				incidents that need detailed response where experience comes handy
		Security Engineer: deploy and configure security solutions to ensure
				smooth operation
		Detection Engineer: helps create security rules that are needed for
				security solutions to work
		SOC Manager: manages the processes the SOC team follows and provides
				support. Contact with the organizations CISO
###### Process
	Each role has its own Processes

	Alert Triage
	basis of the SOC team
	first response to any alert
	answering the 5 Ws
	Who,What,Why,Where,When

	Reporting
	detected harmful alerts need to be escalated to higher-level analyst

	Incident Response and Forensic
	sometimes the reported detections point to higly malicious activities that are
	critical.
	high-level teams initiate an incident response.
	Forensic activity aims to determine the incidents root cuase
###### Technology
	SIEM
	Security Information and Event Management
	collects logs from various network devices
	Detection rules contain logic to identify suspicious activity
	provides detections and alerts

	EDR
	Endpoint Detection and Response
	provides detailed real-time and historical visibility of the devices activity
	extensive detection capabilities for endpoints
	investigate them in detail and respond with a few clicks

	Firewall
	purely for network security
	acts as a barrier between your internal and external network
	monitors incoming and outgoing traffic
	filters unauthorized traffic