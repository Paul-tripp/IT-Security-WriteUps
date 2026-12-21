
#### SQL Injection 
	when input isn imrpoperly sanitized attackers can manipulate the input
	and write SQL queries that would get executed in the database

#### Automated SQL Injection Tool
#### SQL MAP
	automated tool for detecting and exploting SQL injection vulnerabilities in web
	applications.
	simplifies the process of identifying these vulnerabilities

	sqlmap --help to get all flags
	sqlmap --wizard to guide you through each step
	--dbs helps you extract all the database names
		extract information about the tables using
		-D database_name --tables
			enumerate the records in those tables using
				-D database_name -T table_name --dump

	first step is to look for a possible vulnerable URL or request
	URLs that use GET parameters e.g. search?cat=1
	test that URL with the -u flag
	in the real world you most likely need a session cookie
	--cookie flag e.g.: --cookie="SESSIONID=abcdef123456"

	POST-based Testing
	when application sends data in the requests body instead of the URL
	intercept a POST request and save it as a txt file
	sqlmap -r intercepted_request.txt