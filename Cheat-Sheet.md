# Cheat Sheet – Progress by Modules 

---

## Module 0: Foundations  

| Category              | Topic / Tool           | Key Points                                                                 | Commands / Notes |
|-----------------------|------------------------|----------------------------------------------------------------------------|------------------|
| Computers & Systems   | What is a Computer?    | CPU, RAM, Storage, Motherboard basics.                                     | — |
| Computers & Systems   | Startup Sequence       | POST → BIOS/UEFI → Bootloader → OS.                                        | — |
| Operating Systems     | OS Basics              | OS manages hardware, processes, files, and user interaction.               | — |
| Linux Shell           | BASH Basics            | Navigation & file management.                                              | `pwd`, `ls -l`, `cd`, `cat`, `chmod` |
| Linux Shell           | Scripting              | Automating repetitive tasks with shell scripts.                            | `#!/bin/bash` + commands |
| Version Control       | Git                    | Track and collaborate on code/configs.                                     | `git init`, `git add`, `git commit`, `git push`, `git pull` |
| Virtualization        | VirtualBox             | Isolated environments for labs.                                            | Create/manage VMs |
| Remote Access         | SSH / SCP              | Secure remote login & file transfer.                                       | `ssh user@host`, `scp file user@host:/path` |
| Remote Access         | RDP                    | Remote graphical session (Windows).                                        | RDP client/server setup |

---

## Module 1: Networking & Systems Administration  

| Category              | Topic / Tool           | Key Points                                                                 | Commands / Notes |
|-----------------------|------------------------|----------------------------------------------------------------------------|------------------|
| Networking Basics     | Packet Analysis        | Inspect traffic and protocols.                                             | **Wireshark** |
| Networking Basics     | Networks               | Understand topology, hosts, ports, services.                               | **Nmap** scanning |
| Networking Basics     | MAC Address            | Unique hardware identifier.                                                | `ipconfig /all` or `ifconfig` |
| Networking Basics     | IP Addresses           | IPv4 format (192.168.x.x), subnet masks.                                   | `ip addr`, `ping`, `traceroute` |
| Networking Basics     | Routing                | Moves packets between networks.                                            | Configured in Packet Tracer |
| Linux & Networking    | Bash Scripting         | Automate tasks + parse network outputs.                                    | Loops, pipes, redirects |
| Protocols & Services  | TCP vs UDP             | TCP = reliable, connection-oriented. UDP = fast, no guarantee.             | Wireshark lab, netcat |
| Protocols & Services  | Application Layer      | HTTP/HTTPS, NGINX setup.                                                   | Configure basic secure NGINX |
| Protocols & Services  | DNS                    | Resolves names → IP addresses.                                             | `nslookup`, `dig` |
| Security & Detection  | System Activity        | Logs + network traces linked to host activity.                             | Analyze RDP lockouts |
| Security & Detection  | Threat Detection       | PCAP & log file investigations.                                            | Wireshark, log parsing |
| Security & Defense    | pfSense Firewall       | Routing, firewall rules, VPNs, segmentation.                               | pfSense in VirtualBox |
| Security & Defense    | Network Segmentation   | Divide networks for security & containment.                                | VLANs, pfSense setup |
| OSINT                 | Google Dorking         | Advanced search operators for discovery (OSINT).                           | `"inurl:admin"`, `"filetype:pdf"` ⚠️ Ethical use only |

---

# Quick Notes
- **Module 0:** Focused on *foundations* (computers, OS, shell, Git, virtualization, remote access).  
- **Module 1:** Built on this with *networking* (IP, routing, protocols), *tools* (Wireshark, Nmap, Packet Tracer), and *security labs* (pfSense, segmentation, log analysis).  
- Ongoing practice with **scripting and Git** strengthens both modules.  
