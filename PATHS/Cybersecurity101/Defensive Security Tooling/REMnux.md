	specialised Linux distro for dissecting potentially malicious software
	comes with tools like Volatility, YARA, Wireshark, oledump and INetSim


###### File Analysis
	oledump.py for conducting static analysis on a potentially malicious excel
	document
	tool that analyzes OLE2 files, (Structured Storage / Compound File Binary 
	Format). OLE stand for Object Linking and Embedding
	A index + Numbers are called data streams
	data stream with capital M is a Macro

	oledump.py {filename}
	-s number to select a datastream
	--vbadecompress to decompress any compressed VBA macrso it finds
	

###### INetSim
	Internet Services Simulation Suite
	for simulating a Network
	sudo inetsim to start

###### Volatility
	identify and extract artefacts from memory images
	vol3 -f wcry.mem

	PsTree
	lists processes in a tree based on their parent process ID
	vol3 -f wcry.mem windows.pstree.PsTree

	PsList
	list all currently active processes in the machine
	vol3 -f wcry.mem windows.pstree.PsList

	CmdLine
	used to list process comand line arguments
	vol3 -f wcry.mem windows.cmdline.CmdLine

	FileScan
	scans for file objects 
	vol3 -f wcry.mem windows.filescan.FileScan

	DllList
	lists loaded modules
	vol3 -f wcry.mem windows.dlllist.DllList

	PsScan
	scan for processes present
	vol3 -f wcry.mem windows.psscan.PsScan

	Malfind
	list process memory ranged that potentially contain injected code
	vol3 -f wcry.mem windows.malfind.Malfind

	Bulk process Loop statement
	 for plugin in windows.malfind.Malfind windows.psscan.PsScan 
	  windows.pstree.PsTree windows.pslist.PsList windows.cmdline.CmdLine 
	  windows.filescan.FileScan windows.dlllist.DllList; do vol3 -q -f wcry.mem 
	  $plugin > wcry.$plugin.txt; done

	Preprocessing with Strings
	extracts printable ACII text
	strings wcry.mem > wcry.strings.ascii.txt
	- e 1 : extract 16-bit little endian strings
	- e b : extract 16-bit big endian strings

