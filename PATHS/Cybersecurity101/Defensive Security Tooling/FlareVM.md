	Forensics, Logic Analysis and Reverse Engineering

#### Arsenal of Tools

###### Reverse Engineering & Debugging
	Ghidra : NSA-developed open-source reverse engineering suite
	x64dbg : Open-source debugger for binaries in x64 and x32 formats
	OllyDbg : Debugger for reverse engineering at the assembly level
	Rhadare2 : A sophisticated open-source platform for reverse engineering
	Binary Ninja : tool for disassembling and decompiling binaries
	PeiD : packer, cryptor and compiler detection tool

###### Disassembler & Decompilers
	help understand malicious software's behavior, logic and control flow by 
	breaking it into a more understandable format
	CFF Explorer : a PE editor designed to analyze and edit PE files
	Hopper Disassembler : a debugger, disassembler and decompiler
	RetDec : Open-source decompiler for machine code
###### Static & Dynamic Analysis
	static : analyzing code without executing it
	dynamic : observing its behavior as it runs
	
	Process Hacker : memory editor and process watcher
	PEview : portable executable (PE) file viewer for analysis
	Dependency Walker : a tool for displaying an executable's DLL dependencies
	DIE (Detect it easy) : packer , compiler and cryptor detection tool
###### Forensic and Incident Response
	Forensic : collection, analysis, preservation of digital evidence
	IR: detection, containment, eradication, recovery
	
	Volatility : RAM dump analysis framework 
	Rekall : framework for memory forensic in incident response
	FTK Imager : Disc image acquisition and analysis tools for forensic use
###### Network Analysis
	Wireshark : network protocol analyzer for traffic recording and examination
	Nmap : vulnerabilitiy detection and network mapping tool
	Netcat : Read and write data across network connection
###### File Analysis
	FileInsight : looking through and editing files
	Hex Fiend : hex editor
	HxD : binary file viewing and editing with a hex editor
###### Scripting & Automation
	Python : mainly automation-focused on Python modules and tools
	PowerShell Empire : Framework for PowerShell post-exploitation
###### Sysinternals Suite
	collection of advanced system utilities designed to help manage,
	troubleshoot and diagnose Windows systems
	Autoruns : shows what executables are configured to run during system boot-up
	Process Explorer : Provides information about running processes
	Process Monitor : monitors and logs real-time process/thread activity


#### Commonly Used Tools for Investigation

	Process Monitor (procmon)
	for tracking system activity, especially regarding malware research
	troubleshooting and forensic investigations

	Process Explorer (procexp)
	allows you to see the process of parent-child relationship
	Dlls loaded and its path

	Hxd
	Malicious files can be examined or altered via hex editing

	Wireshark
	Observing and investigating network traffic to look for unusual activity

	CFF Explorer
	generate file hashes for integrity verification, authenticate the source
	of system files and validate their validity

	PEStudio
	static analysis or studying executable file properties without running files

	FLOSS
	Extracts and de-obfuscates all strings from malware programs using advanced
	static analysis techniques