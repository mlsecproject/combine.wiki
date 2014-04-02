## Harvester-Inbound.cfg 

### IP

* Honeypot = http://www.projecthoneypot.org/list_of_ips.php
* OpenBL = http://www.openbl.org/lists/base_30days.txt
* BlocklistDe1 = http://www.blocklist.de/lists/ssh.txt
* BlocklistDe2 = http://www.blocklist.de/lists/apache.txt
* BlocklistDe3 = http://www.blocklist.de/lists/asterisk.txt
* BlocklistDe4 = http://www.blocklist.de/lists/bots.txt
* BlocklistDe5 = http://www.blocklist.de/lists/courierimap.txt
* BlocklistDe6 = http://www.blocklist.de/lists/courierpop3.txt
* BlocklistDe7 = http://www.blocklist.de/lists/email.txt
* BlocklistDe8 = http://www.blocklist.de/lists/ftp.txt
* BlocklistDe9 = http://www.blocklist.de/lists/imap.txt
* BlocklistDe10 = http://www.blocklist.de/lists/ircbot.txt
* BlocklistDe11 = http://www.blocklist.de/lists/pop3.txt
* BlocklistDe12 = http://www.blocklist.de/lists/postfix.txt
* BlocklistDe13 = http://www.blocklist.de/lists/proftpd.txt
* BlocklistDe14 = http://www.blocklist.de/lists/sip.txt
* CIArmy = http://www.ciarmy.com/list/ci-badguys.txt
* alienvault = https://reputation.alienvault.com/reputation.generic
* dragonresearch1 = http://dragonresearchgroup.org/insight/sshpwauth.txt
* dragonresearch2 = http://dragonresearchgroup.org/insight/vncprobe.txt
* bruteforceblocker = http://danger.rulez.sk/projects/bruteforceblocker/blist.php
* dshield = https://isc.sans.edu/ipsascii.html
* nothink = http://www.nothink.org/blacklist/blacklist_ssh_day.txt
* packetmail = https://www.packetmail.net/iprep.txt
* autoshun = http://www.autoshun.org/files/shunlist.csv
* charleshaley = http://charles.the-haleys.org/ssh_dico_attack_hdeny_format.php/hostsdeny.txt
* virbl = http://virbl.org/download/virbl.dnsbl.bit.nl.txt

### AlienVault Inbound Categories

* AlienVault-ScanningHost
* AlienVault-Spamming

## Harvester-Outbound.cfg 

### IP
* MalwareGroup = http://www.malwaregroup.com/ipaddresses
* malcode = http://malc0de.com/bl/IP_Blacklist.txt
* mtc_ccservers = http://www.mtc.sri.com/live_data/cc_servers/
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=ipblocklist
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=ipblocklist
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=ipblocklist
* cryptolocker = https://blog.cisecurity.org/cis-cyber-alert/#
* alienvault = http://reputation.alienvault.com/reputation.data
* nothink1 = http://www.nothink.org/blacklist/blacklist_malware_dns.txt
* nothink2 = http://www.nothink.org/blacklist/blacklist_malware_http.txt
* nothink3 = http://www.nothink.org/blacklist/blacklist_malware_irc.txt
* botscout = http://botscout.com/last_caught_cache.htm

### Domain

* mtc_malwaredns = http://www.mtc.sri.com/live_data/malware_dns/
* palevotracker = https://palevotracker.abuse.ch/blocklists.php?download=domainblocklist
* zeus = https://zeustracker.abuse.ch/blocklist.php?download=baddomains
* spyeye = https://spyeyetracker.abuse.ch/blocklist.php?download=domainblocklist
* malwaredomainlist = http://www.malwaredomainlist.com/hostslist/hosts.txt
* malwaredomains = http://mirror3.malwaredomains.com/files/justdomains
* malcode_zones = http://malc0de.com/bl/ZONES
* nothink1 = http://www.nothink.org/blacklist/blacklist_malware_dns.txt
* nothink2 = http://www.nothink.org/blacklist/blacklist_malware_http.txt
* hphosts = http://www.montanamenagerie.org/hostsfile/hosts.txt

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
* url14 = virtual-server-cgi.mtc.sri.com

## Still Under Investigation:

* cleanmx (NEEDS XML PARSING) = http://support.clean-mx.de/clean-mx/xmlviruses.php
* malwaredomains4 (IS NOT MALICIOUS) = http://mirror3.malwaredomains.com/files/url_shorteners.txt
* malekal (URLs) = http://malwaredb.malekal.com/export.php?type=all
* phishtank (URLs) = http://data.phishtank.com/data/online-valid.json
* nixspam (can't handle compressed data) = http://www.dnsbl.manitu.net/download/nixspam-ip.dump.gz
* stopforumspam (can't handle compressed data) = http://www.stopforumspam.com/downloads/listed_ip_1_all.zip
* siteinspector (not sure) = http://app.webinspector.com/recent_detections
* vxvault (URL) = http://vxvault.siri-urz.net/URL_List.php
* trustedsec (not sure about validity / update frequency) = https://www.trustedsec.com/banlist.txt
* malwaredomainlist2 (URL) = http://www.malwaredomainlist.com/updatescsv.php
* malwarepatrol (URL) = https://lists.malwarepatrol.net/cgi/getfile?receipt=f1385054106&product=8&list=symantec_websecurity