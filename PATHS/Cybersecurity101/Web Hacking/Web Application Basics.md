
#### Overview
###### Front End
	surface the user interacts with
	html , css, Javascript
###### Back End
	non visible things important for making the application work
	Database
	web servers, networking devices, other software
	WAF (Web application Firewall)
###### URL
	Uniform Resource Locater
	Anatomy:
	e.g.: http://user:password@tryhackme.com:80/view-room?id=1#task3
		Scheme 'http':
			protocol used to access the website (http/https)
		User 'user:password':
			some urls can include login details. Rare nowadays because it exposes
			sensitive data
		Host/Domain 'tryhackme.com':
			most important part, tells you which website youre accessing
			every domain name has to be unique and is reqistered through
			domain registrars
		Port '80':
			port number helps direct your browser to the right service on the web 
			server
		Path 'view-room':
			points to the specific file or page your trying to access
		Query String '?id=1':
			used for thing like search terms or form inputs
			can be modified by users
		Fragment '#task3':
			helps point to a specific section of a webpage
###### HTTP messages
	HTTP Request
		send by user to trigger actions
	HTTP Responses
		send by server in response to user request
	Format:
		Start Line
			introduction of the message, tells what kind of message
			is being sent (request,response). Important details about
			how the message should be handled
		Headers
			made up of key-value pairs that provide information about the 
			HTTP message. Instructions on how to handle responses or requests.
		Empty Line
			divider of header and body
		Body
			where the actual data is stored
#### HTTP Request
	Request Line:
	e.g.: METHOD /path HTTP/version
###### HTTTP Methods
	GET: fetch data without making changes
	POST: Sends data to server, create or update something
	PUT: Replaces or updates something on the server
	DELETE: Removes something
	PATCH: Updates part of the resource
	HEAD: like GET but only retrieves the header
	OPTIONS: Tells you what methods are available for a specific resource
	TRACE: Similar to options, shows allowed methods, often for debugging
	CONNECT: used to create secure connection like for HTTPS
###### Request Headers
	host : specifies the name of the web server
	User-Agent: shares information about the web browser the request is 
			coming from
	Referer: Indicates the URL from which the request came from
	Cookie: Information the web server previously asked the web browser to store
	Content-Type: Describes what type or format data is in the request
###### Request Body
	URL Encoded
		formwat where data is structured in pairs of key and value
	Form Data
		allows multiple data blocks to be sent where each block is seperated
		by a boundary string.
		can be used to send binary data.
	JSON
		data sent using the JSON structure
	XML
		data is structured inside labels called tags which have opening
		and closing
		labels can be nested

#### HTTP Response
###### Status Line
	first line in ever HTTP response
	includes:
	HTTP Version; Status Code; Reason Phrase
###### Status Code
	100-199
		Informational Responses
		the server has received part of the request and is
		waiting for the rest.
	200-299
		Successful Responses
		everything worked as expected
	300-399
		Redirection Messages
		the resource requested has moved to a different location
	400-499
		Client Error Responses
		indicate a problem with the request
	500-599
		Server Error Responses
		server encountered an error while trying to fulfil the request
	
	Most Common ones:
	100(Continue)
	200(OK)
	301(Moved Permanently)
	404(Not Found)
	500(Internal Server Error)
###### Headers
	Date:
		shows the exact date and time when the response was generated
	Content-Type:
		tells the client what kind of content is being sent
		(HTML,JSON, etc.)
	Server:
		shows what kind of server software is handling the request
	Set-Cookie:
		sends cookies from the server to the client
	Cache-Control:
		tells client how long it can cache the response before checking with the
		server again
	Location:
		used in redirection responses. Tells the client where to go next if the
		ressource has moved
###### Body
	where the actual data lives
	HTML,JSON,images, etc. that the server sends to the client
###### Security Headers
	CSP (Content-Security Policy)
		help mitigate XSS attacks
		provides a way to say which domains or sources are considered safe
	HSTS (Strict-Transport-Security)
		ensures web browser will always connect over HTTPS
	X-Content-Type-Options
		used to instruct the browser not to guess the MIME type of a resource
		but only use the Content-Type header
	Referrer-Policy
		controls the amount of information sent to the destination web server
		when a user is redirected from the source web serve
	