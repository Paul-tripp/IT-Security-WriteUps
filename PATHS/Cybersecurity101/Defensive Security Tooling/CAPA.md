	open source tool for identifying the capabilities of executable files

	capa.exe .\cryptbot.bin to run


#### Dissecting CAPA results

###### Blocks
	contains basic information about the file
	hashes , os , arch , path
	analysis : how CAPA performed its analysis (static,dynamic)
	format : file format

	MITRE ATT&CK (Adversarial Tactics, Tecniques and Common Konwledge)
	capa puts the tactic in its own column and the technique, sub-technique
	and identifier in the second column

	MAEC (Malware Attribute Enumeration and Characterization)
	structured language for encoding and sharing information about malware

	MBC (Malware Behavior Catalogue)
	designed to support malware analysis use cases
	labeling, similarity analysis, standardized reporting
	links ATT&CK techniques to where they apply and captures behaviors and code 
	characteristics

	Capability and Namespace
	capa pairs each capability with its namespace
	namespace is a path Top-Level-Namespace (TLN) + specific group inside
	