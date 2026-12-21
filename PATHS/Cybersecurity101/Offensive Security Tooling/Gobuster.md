	enumerates web directiores, DNS subdomains, vhosts, Amazon S3 buckets, Google
	Cloud Storage by brute force
###### Enumeration
	act of listing all available resources whether they are accessible or not.
#### Overview
	gobuster --help -> help page
###### Example command
	gobuster dir -u "http://www.example.thm/" -w 
	/usr/share/wordlists/dirb/small.txt -t 64

###### Directory and File Enumeration
	dir mode useful to enumerate website directories and their files
	gobuster dir --help to see flags

###### Use Case: Subdomain Enumeration
	dns mode
	allows to brute force subdomains
	gobuster dns --help for all flags
	e.g.:
	`gobuster dns -d example.thm -w 
	/usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt`
###### Use Case: Vhost Enumeration
	vhost mode
	different websites on the same machine
	gobuster vhost --help
	

commands used:
gobuster dir -u "http://www.offensivetools.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 64

gobuster dir -u "http://www.offensivetools.thm/secret" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 64 -x .js

gobuster dns -d offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

gobuster vhost -u "http://10.112.180.204" -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --domain offensivetools.thm --append-domain --exclude-length 250-320
