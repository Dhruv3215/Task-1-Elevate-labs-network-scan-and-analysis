 🔍 Local Network Port Scanning Report — Reconnaissance Task

 📝 Objective
This project demonstrates basic network reconnaissance techniques by scanning a local network subnet to identify active devices, open ports, and potential security risks. The assessment was conducted using Nmap for port scanning and service enumeration.

 🛠️ Tools Used
- Nmap — Network scanning & service enumeration.
- (Optional) Wireshark — Packet capture for network traffic analysis.
- (Optional) Python/Bash scripts — For automated report parsing.

 📡 Scope of Engagement
- Network Range Scanned: 192.168.81.0/24
- Scan Type: TCP SYN Scan (-sS), Service Version Detection (-sV)
- Live Hosts Detected: 4
- Command Executed:
  nmap -sS -sV -Pn -oN local_network_scan.txt 192.168.81.0/24

 🖥️ Findings Overview
| IP Address    | Open Port(s) | Service & Version              | Risk Rating |
|---------------|--------------|-------------------------------|-------------|
| 192.168.81.1  | 135/tcp      | Microsoft Windows RPC         | Medium      |
| 192.168.81.2  | 53/tcp       | PowerDNS Recursor 4.8.8       | Medium      |
| 192.168.81.254| None         | —                             | Low         |
| 192.168.81.131| None         | —                             | Low         |

 📄 Deliverables
| File                    | Description                                         |
|-------------------------|-----------------------------------------------------|
| local_network_scan.txt   | Raw Nmap scan result (TCP SYN, service detection)   |
| summery_report.pdf       | Detailed professional report with findings & recommendations |
| README.md                | Project documentation (this file)                  |

 📚 Key Concepts Demonstrated
- Internal Network Reconnaissance
- TCP SYN Scan (Half-Open Scanning)
- Service Version Enumeration
- Identifying Network Exposure Risks
- Professional Report Writing in a Pentesting Context

 🚀 How to Replicate This Assessment
1. Identify your local IP subnet:
   ipconfig (Windows) / ifconfig (Linux/Mac)
2. Run Nmap Scan:
   nmap -sS -sV -Pn -oN local_network_scan.txt 192.168.x.0/24
3. Analyze Results
4. Document Findings
5. (Optional) Capture Traffic with Wireshark

 🛡️ Defensive Recommendations
- Restrict access to critical service ports (e.g., RPC on 135/tcp, DNS on 53/tcp).
- Apply strict internal firewall rules.
- Implement network segmentation.
- Regularly audit open ports and running services.
- Patch outdated services to prevent exploitation.

 ⚠️ Disclaimer
This project was conducted in a controlled and authorized environment. Unauthorized port scanning of networks without explicit permission is illegal and unethical.

 🎯 Outcome
- Hands-on experience with port scanning and service enumeration.
- Developed skills in identifying and interpreting network exposures.
- Produced a professional pentesting-style report suitable for client delivery.
