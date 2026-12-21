

###### A04: Cryptographic Failures
	happens when sensitive data isnt adequately protected due to lack of encryption
	faulty implementation or insufficient security measures

###### A05: Injection
	occurs when an application takes user input and mishandles it
	application passes it directly into a system that can execute commands or 
	queries

	Prevent:
	ensuring user input is always treated as untrusted
	prepared statements and parameterised queries
	avoid functions that pass input directly to the system shell
	

###### A08: Software or Data Integrity Failures
	occurs when an application relies on code, updates or data it assumes
	are safe, without verifying their authenticity, integrity or origin
	trusting software updated without verification, laoding scripts or
	configuration files from untrusted sources

	Prevent:
	establishing trust boundaries
	integrity must be verified
	using cryptographic checks

