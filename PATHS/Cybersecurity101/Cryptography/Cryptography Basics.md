###### Purpose
	secure communication in the presence of adversaries
	confidentiality and integrity of the communicated data
###### Standards to consider
	PCI DSS: Credit Cards
	HIPAA, HITECH: medical records (int the USA)
	GDPR: medical records (EU)
	DPA: medical records (UK)

###### Plaintext to Ciphertext
	plaintext : readable data
	passed through a encryption functon along with a proper key
	encryption functions returns a Ciphertext
	the encryption function is part of the cipher
		a cipher is an algorithm to convert a plaintext into a ciphertext and vice
		versa
	to recover the plaintext:
		pass the ciphertext along with the proper key through the decrypt function

###### Symmetric Encryption
	uses the same key to encrypt and decrypt the data
	keeping the key secret is a must
	also called private key cryptography
###### Asymmetric Encryption
	uses a pair of key
	also called public key cryptography
	tends to be slower
###### Historical Ciphers
	Ceasar Cipher:
		shift each Letter by a certain number
		maximum 25 valid keys
		easy to decrypt
