## Harvester-Inbound.cfg 

### IP

* MTCSRI = http://www.mtc.sri.com/live_data/attackers/
* malcode = http://malc0de.com/bl/IP_Blacklist.txt <--- *does not seem to load through the script. User-Agent?*
* Honeypot = http://www.projecthoneypot.org/list_of_ips.php
* OpenBL = https://www.openbl.org/lists/base.txt
* BlocklistDe = http://www.blocklist.de/lists/ssh.txt
* MalwareGroup = http://www.malwaregroup.com/ipaddresses
* CIArmy = http://www.ciarmy.com/list/ci-badguys.txt
* ET = http://rules.emergingthreats.net/blockrules/rbn-malvertisers-ips.txt

### AlienVault Inbound Categories (add collection to Harvester-Inbound.cfg)

* AlienVault-ScanningHost
* AlienVault-Spamming

## Harvester-Outbound.cfg 

### IP
* mtc_ccservers = http://www.mtc.sri.com/live_data/cc_servers/
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=ipblocklist
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=ipblocklist
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=ipblocklist
* malwaregroup = http://www.malwaregroup.com/ipaddresses/malicious
* emergingthreats_rbn = http://rules.emergingthreats.net/blockrules/rbn-malvertisers-ips.txt
* cryptolocker = https://blog.cisecurity.org/cis-cyber-alert/#
* alienvault = http://reputation.alienvault.com/reputation.data

### Domain

* mtc_malwaredns = http://www.mtc.sri.com/live_data/malware_dns/
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=domainblocklist
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=baddomains
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=domainblocklist
* malwaregroup = http://www.malwaregroup.com/domains/malicious
* malwaredomainlist_hosts = http://www.malwaredomainlist.com/hostslist/hosts.txt
* malwaredomainlist_updates = http://www.malwaredomainlist.com/updatescsv.php 
* malcode = http://malc0de.com/rss/ <--- *does not seem to load through the script. User-Agent?*
* malwaredomains1 = http://mirror1.malwaredomains.com/files/BOOT
* malwaredomains2 = http://mirror3.malwaredomains.com/files/malwaredomains.zones
* malwaredomains3 = http://www.malwaredomainlist.com/hostslist/hosts.txt
* malwaredomains5 = http://mirror3.malwaredomains.com/files/immortal_domains.txt
* malwarepatrol = https://lists.malwarepatrol.net/cgi/getfile?receipt=f1385054106&product=8&list=symantec_websecurity

### Alienvault Outbound Categories

* AlienVault-APT
* AlienVault-C&C
* AlienVault-MalwareHost
* AlienVault-MalwareDistribution
* AlienVault-MalwareDomain
* AlienVault-MalwareIP

### Domain Whitelist
* url1 = www.malwaredomainlist.com
* url2 = sites.googlegroups.com
* url3 = 2myagust.com
* url4 = list...be
* url5 = banner.pn
* url6 = jquery.re
* url7 = Tld.Na
* url8 = Domain.Tr
* url9 = Ip.Sh
* url10 = MalwareGroup.Com
* url11 = www.malwarepatrol.net
* url12 = www.malwaredomains.com
* url13 = MalwareDomainList.com

### Still Under Investigation:

* sans (INBOUND) = http://isc.sans.edu/ipsascii.html (The same as SANS DShield, i think)
* alienvault (MUST add to INBOUND) = https://reputation.alienvault.com/reputation.generic
* openbl (INBOUND) = https://www.openbl.org/lists/base.txt
* blocklist (INBOUND) = http://www.blocklist.de/lists/ssh.txt
* cleanmx (NEEDS XML PARSING) = http://support.clean-mx.de/clean-mx/xmlviruses.php
* dragonresearch1 (INBOUND) = http://dragonresearchgroup.org/insight/sshpwauth.txt
* dragonresearch2 (INBOUND) = http://dragonresearchgroup.org/insight/vncprobe.txt
* openbl (INBOUND) = http://www.openbl.org/lists/date_all.txt
* drulez (INBOUND) = http://danger.rulez.sk/projects/bruteforceblocker/blist.php
* malwaredomains4 (IS NOT MALICIOUS) = http://mirror3.malwaredomains.com/files/url_shorteners.txt
* mayhemiclabs (SAME DATA AS ABUSE.CH) = https://secure.mayhemiclabs.com/malhosts/malhosts.txt