#Attack Simulation & Network Intrusion Detection System

##Goal:
Build a small, isolated lab that demonstrates both sides of network security:
 - Offensive Security: Automated Nmap scanner
 - Defensive Security: Victim Machine with and IDS (Intrusion Detection System) for logging activity
This project should demonstrate not only how scanning systems work, but also what the scanning leaves behind
and how it changes as our scans change.

##Lab Layout:
 - **Attacker:** Kali Linux, on VMnet8 (NAT), IP `192.168.223.129`
- **Victim:** Ubuntu Server (CLI only), on VMnet2 (custom host-only, pfSense LAN), IP `192.168.1.101`
- **Firewall / router:** pfSense, WAN on VMnet8 (`192.168.223.128`), LAN on VMnet2 (`192.168.1.1`), acts as DHCP server for the LAN side
Kali sits outside pfSense, Ubuntu sits inside. Traffic from Kali to Ubuntu must pass through the firewall, which is a more realistic setup than putting both machines on the same side.

