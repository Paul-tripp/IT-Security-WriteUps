	categories related to failures in architecture and system design


###### A02: Security Misconfiguration
	happens when systems, servers or applications are deployed with unsafe defaults
	incomplete settings or exposed services.
	Mistakes in how the environment, software, or network is set up

	Common Patterns
	Default credentials or weak passwrods
	unnecessary services or endpoints exposed to the internet
	Misconfigured cloud storage or permissions
	Unrestricted API access or missing authentication/authorisation
	Outdated software, frameworks, or containers with known vulnerabilities
	Exposed AI/ML endpoints without proper acces control

	How to prevent
	Harden default configurations and remove unused features or services
	Enforce strong authentication and least privilege across all systems
	Limit network exposure and segment sensitive resources
	Keep software, frameworks, and containers up to date
	Hide stack traces and system information from error messages
	Audit cloud configurations and permissions regularly
	Secure AI endpoints and automation services with proper access controls and
	monitoring
	Integrate configuration reviews and automated security checks into deployment
	pipeline

###### A03: Software Supply Chain Failures
	happens when applications rely on components, libraries, services or models 
	that are compromised, outdated or improperly verified.

	Common Patterns
	Using unverified or unmaintained libraries and dependencies
	Automatically installing updated without verification
	Over-reliance on third-party AI models without monitoring or auditing
	Insecure build pipelines or CI/CD processes that allow tempering
	Poor license of provenance tracking for components
	Lack of monitoring for vulnerabilities in dependencies after deployment

	How to Protect Supply Chain
	Verify all third-party components, libraries and AI models before use
	Monitor and patch dependencies regularly
	Sign, verify and audit software updates and packages
	Lock down CI/CD pipelines and build processes to prevent tampering
	Tack provenance and licensing for all dependencies
	Implement runtime monitoring for unusual behaviour from dependencies
	Integrate supply chain threat modelling into the SDLC

###### A04: Cryptographic Failures
	happens when encryption is used incorrectly or not at all
	includes weak algorithms, hard-coded keys, poor key handling, or 
	unencrypted sensitive data

	Common Patterns
	using deprecated or weak algorithms (MD5, SHA-1, ECB mode)
	hard coded secrets in code or configuration
	poor key rotation or management practices
	lack of encryption for sensitive data at rest or in transit
	Self-signed or invalid TLS certificates
	Using AI/ML systems without proper secret handling for model parameters or 
	sensitive inputs

	How to prevent
	use strong modern algorithms with valid certificates
	use secure key managment services
	rotate secrets and keys regularly
	document and enforce policies and standard operating procedures for key 
	lifecycle management
	Maintain a complete inventory of certificates, keys and their owners
	Ensure AI models and automation agents never expose unencrypted secrets
	

###### A06: Insecure Design
	flawed logic or architecture is built into a system from the start
	skipped threat modelling, no design requirements or reviews, or accidental
	errors

	Common Insecure Designs
	weak business logic controls, like recovery or approval flows
	flawed assumptions about user or model behaviour
	AI components with unchecked authority or access
	Missing guardrails for LLMs and automation agents
	Test or debug bypasses left in production
	No consistent abuse-case review or AI threat modelling

	Design Securely
	treat every model as untrusted until proven otherwise
	Validate and filter all model inputs and outputs
	Separate system prompts from user content
	Keep sensitive data out of prompts unless absolutely needed and
	protect it with strict controls
	require human review for high-risk AI actions
	Log model provenance, monitor behaviour, and apply differential privacy for 
	sensitive data
	Include AI-specific threat modelling for prompt attacks, inference risks, agent
	misuse, and supply chain compromise
	Build threat modelling into every stage of development
	Define clear security requirements for each feature before implementation
	Apply the principle of least privilege across users, APIs and services
	Ensure proper authentication, authorisation and session management across
	the system
	Keep dependencies, third party components and supply chain sources verified and
	up to date
	Continously monitor and test the system for logic flaws, abuse paths, and 
	emergent risks as new features of AI components are added
