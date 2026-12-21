
	designed to inspect a networks incoming and outgoing traffic

#### Types of Firewalls

###### Stateless Firewall
	operates on layer 3 and 4 of the OSI model
	filtering data based on predetermined rules
	process packets quickly
	cannot apply complex policies based on previous connections

###### Stateful Firewall
	Recognize traffic by paterns
	complex rules can be applicable
	Monitor the network connections

###### Proxy Firewall
	Inspect the data inside the packets as well
	provides content filtering options
	provides application control
	Decrypts and inspects SSL/TLS data packets

###### Next-generation Firewall
	Provides advanced threat protection
	Comes with an intrusion prevention system
	identifies anomalies based on heuristic analysis
	Decrypts and inspects SSL/TLS data packets

#### Rules in Firealls

###### basic components
	Source address
	Destination address
	Port
	Protocol
	Action
	Direction
###### Types of Actions
	Allow
	traffic defined inside the rule would be permitted

	Deny
	traffic defined in the rule would be blocked

	Forward
	redirect traffic defined in the rule to a different network segment

###### Directionality of Rules
	Inbound Rules : applied to incoming traffic only
	Outbound Rules : applied to outgoing taffic only
	Forward Rules : created to forward specific traffic inside the network