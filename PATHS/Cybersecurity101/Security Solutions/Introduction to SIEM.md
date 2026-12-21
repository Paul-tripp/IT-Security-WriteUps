	Security Information and Event Management system
	core Solution a SOC analyst uses


#### Log Sources

###### Host-Centric Log Sources
	capture events that occurred within or related to the host
	e.g.:
		user accessing a file
		user attempting to authenticate
		process execution activity
		process adding/editing/deleting a registry key or value
		powershell execution
###### Network-Centric Log Sources
	generated when the hosts communicate with each other or access the internet to
	visit a website.
	e.g:
		SSH connection
		file being accessed via FTP
		Web traffic
		a user accessing the company's resources through VPN
		Network file sharing Activity

###### Challenges
	Numerous Log Sources
	No Centralization
	Limited Context
	Limited Analysis
	Format Issues

#### Features of SIEM

	Centralized Log Collection
		SIEM collects logs from all sources and centralizes them in one place

	Normalization of Logs
		ensures all the logs are broken down into different fields and presented in
		one consistent format

	Correlation of Logs
		correlates the logs of different sources and finds any relationship between
		them

	Real-time Alerting
		detects malicious activities based on the rules it contains.
		rules come by default and can be configured or add to

	Dashboard and Reporting
		presents the data for analysis after being normalized and ingested
