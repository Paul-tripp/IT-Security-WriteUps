
	Authentication: Ensure you communicate with the right person
	Authenticity: you can verify that the information coems from a 
		claimed source
	Integrity: you must ensure that no one changes the data you exchange
	Confidentiality: you want to prevent unauthorised party from eavesdropping

###### RSA
	public key encryption algorithm
	based on the difficult problem of factoring a large number

	main variables:
		p and q are large prime numbers
		n ist the product
		public key is n and e
		private key is n and d
		m is used to represent the orginal message
		c is used to represent the encrypted message
		ϕ(n) = (p−1) × (q−1)
###### Diffie-Helman Key Exchange
	both hosts generate a private key independently
	they also have a common public key
	both parties form a public key with their private key and the common
	public key combined
	they calculate the shared secret key with their own private key and the public
	key of the other person
	they both have the same shared secret key now

#### SSH

###### Authenticating the Server
	ssh client confirms whether we recognise the servers public key fingerprint
	ED25519 is the public-key algorithm used for digital signaure generation
	and verification
###### Authenticating the Client
	either username and passwort
	or key authentification
	by default RSA keys
	ssh-keygen: used to generate key pairs
###### Known Algorithm
	DSA (Dgital Signature Algorithm): public-key cryptography designed for
		digital signatures
	ECDSA(Elliptic Curve Digital Signature Algorithm): variant of DSA that uses
		 elliptic curve cryptography 
	ECDSA-SK(ECDSA with Security Key): incorparetes hardware-based security keys
	ED25519: public-key signature system using EdDSA with Curve25519
	ED25519-SK: variant of ED25519 with hardware-based security keys
###### Using SSH to get a "Better Shell"
	you already have a reverse shell
	on your machine run ssh-keygen
	through the reverse shell append the contends of your .pub file
	to ~/.ssh/authorized_keys in that users home directory
	if the folder doesnt exist: mkdir -p ~/.ssh
	then connect with ssh -i id_ed25519 user@10.112.134.15
###### Digital Signatures
	provide a way to verify the authenticity and integrity of a digital message
	e.g. encrypting a hash of a document so the receiver can check that hash
	 against the document hash
###### Certificates
	Chain of Trust
	root is a CA

	free TLS certificate on Let`s Encrypt

###### PGP
	Pretty Good Privacy
	software that implements encryption
###### GPG
	commonly used in email to protect confidentiality
	open source implementation of OpenPGP

	gpg --full-gen-key
###### Practical Example
	gpg --import backup.kev: import your key from backup.key
	gpg --decrypt confidential_message.gpg: to decrypt