# nmap-network-discovery
Network Discovery & Vulnerability Assessment using Nmap

Overview

This project demonstrates network reconnaissance and vulnerability assessment using Nmap in a VMware virtual lab. It includes host discovery, service enumeration, OS detection, and vulnerability scanning.

Objectives

- Discover active hosts on the network
- Identify open ports and running services
- Perform OS detection
- Execute Nmap NSE vulnerability scripts
- Document scan findings

Lab Environment

- Operating System: Kali Linux / Ubuntu
- Tool: Nmap 7.98
- Virtualization: VMware
- Network: 192.168.19.0/24

Commands Used

Check IP Address

hostname -I

Host Discovery

nmap -sn 192.168.19.0/24

Service & OS Detection

sudo nmap -A 192.168.19.133

Vulnerability Scan

sudo nmap --script vuln 192.168.19.133

Save Scan Results

sudo nmap -A 192.168.19.133 -oN scan_report.txt

Results

- Successfully discovered active hosts in the VMware network.
- Performed service and OS detection on the target host.
- Executed Nmap NSE vulnerability scan.
- Collected scan results for security analysis.

Skills Demonstrated

- Network Reconnaissance
- Host Discovery
- Port Scanning
- Service Enumeration
- OS Detection
- Vulnerability Assessment
- Linux Command Line

Project Structure

Nmap-Network-Scanner/
├── README.md
├── scan_report.txt
├── screenshots/
│   ├── host_discovery.png
│   ├── service_detection.png
│   └── vulnerability_scan.png

Author

Mohit Kumar

Cyber Security Enthusiast | SOC Analyst Learner

Disclaimer

This project was performed in a controlled virtual lab environment for educational and ethical purposes only.
