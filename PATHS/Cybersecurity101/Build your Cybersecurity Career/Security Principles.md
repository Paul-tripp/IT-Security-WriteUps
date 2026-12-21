
#### CIA
	Confidentiality : ensures that only the intended persons or recipients
			can access the data
	Integrity : ensures data cannot be altered or we can detect any alterations
			if they occur
	Availability : ensures the system or service is available when needed

###### Beyond CIA
	Authenticity : Ensures data is from claimed source
	Nonrepudiation : Ensures that original source cannot deny that they are the
			source of the data

###### Parkerian Hexad
	Availability, Utility, Integrity, Authenticity, Confidentiality, Possesion
	Utility : ensures that the information is in a useful state. e.g. encrypted
			storage without a key is not useful i.e. of no utility
	Possesion : protect information from unauthorized taking, copying or 
			controlling

###### DAD
	opposite of the CIA Triad is the DAD Triad
	Disclosure : attack on confidentiality
	Alteration : opposite of Integrity
	Destruction/Denial : opposite of availability


#### Fundamental Concepts of Security Models
	ensuring one or more security functions by using security models
###### Bell-LaPadula Model
	aims to achieve confidentiality by specifying three rules:
	Simple Security Property : "no read up". subject at lower security level
				cannot read an object at a higher level
	Star Security Property : "no write down". subject at higher security level
				cannot write to an object at a lower level
	Discretionary-Security Property : access matrix to allow read and write
				operations
###### Biba Model
	aims to achieve integrity by specifying two main rules:
	Simple Integrity Property : "no read down". higher integrity subject should
				not read from a lower integrity object
	Star Integrity Property : "no write up". a lower integrity subject should 
				not write to a higher integrity object
###### Clark-Wilson Model
	aims to achieve integrity by using the following concepts
	Constrained Data Item (CDI): refers to the data type whose integrity we want 
				to preserve
	Unconstrained Data Item (UDI): refers to all data types beyond CDI such as user
				and system input
	Transformation Procedures (TPs): programmed operations (read, write) and should
				maintain the integrity of CDIs

###### Defence-in-Depth
	refers to creatin a security system of multiple levels
	is also called Multi-Level Security
###### ISO/IEC 19249
	Information technology - Security techniques - Catalogue of architectural and
	design principles for secure producty, systems and applications

	lists five architectural principles:
	Domain Seperation : every set of related components is grouped as a single
				entity and will have it own domain and be assigned common set of 
				security attributes
	Layering : structuring a system into many abstrac levels to impose security
				policies at different levels
	Encapsulation : preventing direct manipulation of data or system by using or 
				designing proper channels (Methods, APIs)
	Redundancy : ensure availability and integrity.
	Virtualization : sharing a single set of hardware among multiple operating 
	systems. Provides sandboxing capabilities.

	teaches five design principles:
	Least Privilege : provide the least amount of permissions for someone to carry
				out their task and nothing more.
	Attack Surface Minimisation: minimize the systems and vulnerabilities an 
				attacker might be able to exploit
	Centralized Parameter Validation : passing every input through a shared 
				validation library, so a single fix protects every form
	Centralized General Security Services : centralize all security services.
				e.g. centralized server for authetication
	Preparing for Error and Exception Handling : systems should be designed to fail
				safe. e.g. if a firewall crashes it should block all trafic 
				instead of allowing all trafic

###### Zero Trust versus Trust but Verify

	Trust but Verify:
	always verify even when we trust an entity and its behaviour

	Zero Trust:
	treat trust as a vulnerabilitity
	every entity is considered adversarial until proven otherwise

###### Threat versus Risk

	Vulnerability : Vulnerable means susceptible to attack or damage
	Threat : potential danger associated with this weakness or vulnerability
	Risk : risk is concerned with the likelihood of a threat actor exploiting
		a vulnerability and the consequent impact on the buisness


