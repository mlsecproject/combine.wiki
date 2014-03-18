## Harvester-Inbound.cfg 

### IP

* MTCSRI = http://www.mtc.sri.com/live_data/attackers/
* malcode = http://malc0de.com/rss <--- *does not seem to load through the script. User-Agent?*
* Honeypot = http://www.projecthoneypot.org/list_of_ips.php
* OpenBL = http://www.openbl.org/lists/base_30days.txt
* BlocklistDeSSH = http://www.blocklist.de/lists/ssh.txt
* BlocklistDeApache = http://www.blocklist.de/lists/apache.txt
* BlocklistDeAsterisk = http://www.blocklist.de/lists/asterisk.txt
* BlocklistDeBots = http://www.blocklist.de/lists/bots.txt
* BlocklistDeCourierImap = http://www.blocklist.de/lists/courierimap.txt
* BlocklistDeCourierPop = http://www.blocklist.de/lists/courierpop3.txt
* BlocklistDeEmail = http://www.blocklist.de/lists/email.txt
* BlocklistDeFtp = http://www.blocklist.de/lists/ftp.txt
* BlocklistDeImap = http://www.blocklist.de/lists/imap.txt
* BlocklistDeIrc = http://www.blocklist.de/lists/ircbot.txt
* BlocklistDePop = http://www.blocklist.de/lists/pop3.txt
* BlocklistDePostfix = http://www.blocklist.de/lists/postfix.txt
* BlocklistDeProFtpd = http://www.blocklist.de/lists/proftpd.txt
* BlocklistDeSip = http://www.blocklist.de/lists/sip.txt
* MalwareGroup = http://www.malwaregroup.com/ipaddresses
* CIArmy = http://www.ciarmy.com/list/ci-badguys.txt
* alienvault = https://reputation.alienvault.com/reputation.generic
* dragonresearch1 = http://dragonresearchgroup.org/insight/sshpwauth.txt
* dragonresearch2 = http://dragonresearchgroup.org/insight/vncprobe.txt
* bruteforceblocker = http://danger.rulez.sk/projects/bruteforceblocker/blist.php
* dshield = https://isc.sans.edu/ipsascii.html

### AlienVault Inbound Categories

* AlienVault-ScanningHost
* AlienVault-Spamming

## Harvester-Outbound.cfg 

### IP
* mtc_ccservers = http://www.mtc.sri.com/live_data/cc_servers/
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=ipblocklist
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=ipblocklist
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=ipblocklist
* emergingthreats_rbn = http://rules.emergingthreats.net/blockrules/rbn-malvertisers-ips.txt
* cryptolocker = https://blog.cisecurity.org/cis-cyber-alert/#
* alienvault = http://reputation.alienvault.com/reputation.data
* malwaredomainlist2 = http://www.malwaredomainlist.com/updatescsv.php
* malwarepatrol = https://lists.malwarepatrol.net/cgi/getfile?receipt=f1385054106&product=8&list=symantec_websecurity

### Domain

* mtc_malwaredns = http://www.mtc.sri.com/live_data/malware_dns/
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=domainblocklist
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=baddomains
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=domainblocklist
* malwaredomainlist1 = http://www.malwaredomainlist.com/hostslist/hosts.txt
* malwaredomainlist2 = http://www.malwaredomainlist.com/updatescsv.php <-- still not parsing correctly
* malcode = http://malc0de.com/rss/ <-- User-Agent issue?
* malwaredomains2 = http://mirror3.malwaredomains.com/files/malwaredomains.zones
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

## Still Under Investigation:

* cleanmx (NEEDS XML PARSING) = http://support.clean-mx.de/clean-mx/xmlviruses.php
* malwaredomains4 (IS NOT MALICIOUS) = http://mirror3.malwaredomains.com/files/url_shorteners.txt
* malekal (URLs) = http://malwaredb.malekal.com/export.php?type=all
* phishtank (URLs) = http://data.phishtank.com/data/online-valid.json
* nixspam = http://www.dnsbl.manitu.net/download/nixspam-ip.dump.gz
* nothink_irc = http://www.nothink.org/blacklist/blacklist_malware_irc.txt
* nothink_ssh = http://www.nothink.org/blacklist/blacklist_ssh_day.txt
* packetmail = https://www.packetmail.net/iprep.txt
* stopforumspam = http://www.stopforumspam.com/downloads/listed_ip_1_all.zip
* hphosts = http://hosts-file.net/download/hosts.txt
* nothink_http = http://www.nothink.org/blacklist/blacklist_malware_http.txt
* nothink_dns = http://www.nothink.org/blacklist/blacklist_malware_dns.txt <-- includes both domains and IPs
* siteinspector = http://app.webinspector.com/recent_detections
* autoshun = http://www.autoshun.org/files/shunlist.csv
* charleshaley = http://charles.the-haleys.org/ssh_dico_attack_hdeny_format.php/hostsdeny.txt
* botscout = http://botscout.com/last_caught_cache.htm
* vxvault = http://vxvault.siri-urz.net/ViriList.php?s=1&m=150
* virbl = http://virbl.org/download/virbl.dnsbl.bit.nl.txt
* trustedsec = https://www.trustedsec.com/banlist.txt