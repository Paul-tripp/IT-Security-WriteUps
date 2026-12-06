	Tool for conducting fast brute force attacks
	most popular extended version: Jumbo John
###### Basic Syntax
	john [options] [file path]
	--wordlist=[wordlist path] specifies using wordlist mode form the file provide
			usually `/usr/share/wordlists/rockyou.txt`
	--format=[format] flag to tell john the format of the hash
		if your dealing with standard hash type e.g. md5 you have to prefix
		raw-
		john --list=formats to list all formats
	--show filename: shows the hash for the file
		sometimes needs the --format=[format] as well
###### Identifying Hashes
	sometimes automatically recognising doesnt work
		other tools like: https://hashes.com/en/tools/hash_identifier
		hash-identifier python tool
			python3 hash-id.py

###### NTHash / NTLM
	NThahs is the hash format modern windows uses to store user and service
	 passwords
	 commonly referred to as NTLM

	can be aquired by dumping the SAM database on a Windows machine using a 
	tool like Mimikatz
	or using the Active Directory database: NTDS.dit

###### Unshadowing
	to crack /etc/shadow passwords you must combine it with /etc/passwd file
		so john can understand the data its being given
		for that we use a tool called unshadow
	syntax:
		unshadow [path to passwd] [path to shadow]
		[path to passwd]: file that contains the copy of /etc/passwd file
		[path to shadow]: file that contains the copy of /etc/shadow file
	e.g.:
		unshadow local_passwd local_shadow > unshadowed.txt
	you can use the entire /etc/passwd/ and /etc/shadow/ files or only the 
	relevent lines.

###### Single Crack mode
	tries to crack a password by slightly changing the username
	called word mangling
	syntax:
		john --single --format=[format] [path to file]
	change thes hash so john knows from what to create a wordlist from
	e.g.
		From `1efee03cdcb96d90ad48ccc7b8666033`
		To `mike:1efee03cdcb96d90ad48ccc7b8666033`

###### Custom Rules
	lets you define your own mangling patterns
	are defined in the john.conf file
	can be found in /opt/john/john.conf on THM attackbox
	usually located in /etc/john/john.conf
###### creating a custom rule
	first line:
		[List.Rules:THMRules]: used to define the name of your rule
	we then use a regex style pattern match to define where the word will
	be modified:
		Az: Takes the word and appends it with the characters you define
		A0: Takets the word and prepends it with the characters you define
		c: Capitalises the character positionally
	Define what characters should be appended/prepended/etc
	by adding character sets in [ ] where they should be used
	these follow the modifier patterns inside double qoutes " ":
		 [0-9]: numbers 0-9
		 [0]: only number 0
		 [A-z]: will include both upper and lowercase
		 [A-Z]: only uppercase
		 [a-z]: only lowercase
		 [a]: will include only a
		 [!£$%@] will include theses symbols
	e.g.:
	[List.Rules:PoloPassword]
	cAz"[0-9] [!£$%@]"
	c: Capitalises first Letter; Az Appends at the end; [0-9]number from that range
	[!£$%@]: oassword is followed by these symbols
	called with:
		--rule=PoloPassword

###### Zip2John
	convert zip file into a hash format john can understand
	zip2john [options] [zip file] > [output file]
###### Rar2John
	convert rar file into a hash format john can understand
	rar2john [rar file] > [output file]
###### SSH2John
	converts id_rsa private keys into hash format
	ssh2john [id_rsa private key file] > [output file]