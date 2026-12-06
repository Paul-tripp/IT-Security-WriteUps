	mainly used in web development
	interpreted language
###### Variables
	var : function-scoped
	let , const : block scoped
###### Data Types
	string
	number
	boolen
###### Functions
	e.g. function PrintResult(rollNum)
###### Loops
	for , while, do ... while
#### Integrating JS in HTML
###### Internal Javascript
	embedding JS code directly within an HTML document
	preferable for beginners
	script is inserted between <script> tags
###### External Javascript
	storing JS code in a seperate file
	helps keep HTML document clean and organised
	stored and hosted on the same or a different server
###### Verifying Internal or External JS
	open the page
	view page source
	<script> tag without src attribute -> internal
	with src attribute -> external
#### Abusing Dialogue Function
###### Functions:
	Alert:
		displays a message in a dialogue box
	Prompt:
		displays a dialog box that asks for user input.
	Confirm:
		displays a dialog box with a message and two buttons
			'OK' and 'Cancel'
###### How to Exploit
	Hackers can send HTML files via E-mail with malicous js code
	e.g.: opening an alert 500 times
#### Obfuscating Javascript Code
	used to make JS harder to understand
	https://codebeautify.org/javascript-obfuscator can be used
	still functional code
	
	can be deobfuscated using an online tool
	https://obf-io.deobfuscate.io/
#### Best Practices
	Avoid relying on Client-Side Validation Only
	Refrain from Adding Untrusted Libraries
	Avoid Hardcoded Secrets
	Minify and Obfuscate your JS-Code