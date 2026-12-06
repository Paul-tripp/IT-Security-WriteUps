
###### Hash Function
	no key and meant to be impossible to go from output to input
	output has a fixed size
	output changes drastically if even one bit is changed
###### Importance
	helps protect datas integrity
	ensures password confidentiality
###### Hash Collision
	two inputs same output
	Hash functions are designed to avoid collisions as best as possible
	but since the input is unlimeted and output it limeted
		collisions are unavoidable but probability is negligible

###### Using Hashing to Store Passwords
	only storing the hash value will protect the cleartext value
	Problems:
		two user with the same pw have the same hash
		Rainbow table is a lookup table of hashes of plaintexts
		lets people find out common hashes
###### Salting
	randomly generated value stored in database
	should be unique to each users
	either added to the start or end
	every user will have a different hash even if they share a password
###### Offensive Side
	find out what typ of Hash
		e.g. web app database more likely to be MD5 than NTLM
	Linux passwords are stored in /etc/shadow and need root permission
###### Common Prefixes
	`$y$`: yesscrypt scalable hashing schem default choice in new systems
	`$gy$`: gost-yesscrypt uses GOST R 34.11-2012 hash function and yesscrypt
			method
	`$7$`: scrypt is a passwrod-based key derivation function
	`$2b$`, `$2y$`, `$2a$`, `$2x$`: bcrypt i a hash based on the Blowfish block
			cipher orginally developed for OPENBSD
	`$6$`: sha512crypt is a hash based on SHA-2 with 512-bit output originally 
			developed for GNU libc commonly used on older linux systems
	`$md5`: SunMD5 is a hash based on the MD5 algorithm originally developed for
			Solaris
	`$1$`: md5crypt is a hash based on the MD5 algorithm orignally developed for 
			FreeBSD
###### MS Windows passwords
	password hashes are stored in the SAM (Securtiy Accounts Manager)
	tries to prevent normal users from dumping them but tools like
		mimikatz exist to circumvent MS Windows security
	hashes are spilt into NT hashes and LM hashes
###### MacOs
	store each local account password as a salted PBKDF2 hash using SHA-512
	kept in a property list file under /var/db/dslocal/nodes/Default/users/

##### Hashcat
	basic syntax:
		hashcat -m <hash_type> -a <attack_mode> hashfile wordlist
	-m <hash_type> specifies the hash type in numerical format
		e.g. -m 1000 is for NTLM
	-a <attack_mode> specifies the attack mode
		-a 0 is for straight, i.e. trying one password after the other

###### Cracking Loop
	1. identify the hash. Length and Prefix will tell the most
	2. save the hash to a file and run hashcat
	3. read the result
	4. if the screen rolls past it or hashcat says the hash is already cracked
		run the command with --show added
	5. some hash types such as sha512crypt are slow on Vm
		John the Ripper is a good alternative
		john --format=sha512crypt --wordlist=/usr/share/wordlists/rockyou.txt 
		hash3.txt 
		then john --show hash3.txt


| Identification              | Hash        | numerical format |
| --------------------------- | ----------- | ---------------- |
| 32 hex characters           | MD5         | -m 0             |
| 64 hex characters           | SHA2-256    | -m 1400          |
| string starting with `$2a$` | bcrypt      | -m 3200          |
| string starting with `$6$`  | sha512crypt | -m 1800          |

