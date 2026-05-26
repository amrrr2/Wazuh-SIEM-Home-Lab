# Wazuh-SIEM-Home-Lab
A home lab project deploying Wazuh SIEM to monitor a Windows 11 machine  using Kali Linux as the server, demonstrating real-world Blue Team skills.
## Architecture

<img width="791" height="421" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/3954b5f7-adf7-4fd7-9115-87e3ebb5f65d" />


![Wazuh](https://img.shields.io/badge/Wazuh-v4.7.0-blue)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue)
![Kali](https://img.shields.io/badge/Kali-Linux-purple)
![Windows](https://img.shields.io/badge/Windows-11-blue)
## Environment
- **Server:** Kali Linux (VirtualBox VM) - 192.168.1.14
- **Endpoint:** Windows 11 - 192.168.1.13
- **Virtualization:** VirtualBox with Bridged Adapter
- **Deployment:** Docker (3 containers)

## Components
| Component | Description |
|-----------|-------------|
| Wazuh Manager | Receives and analyzes security events |
| Wazuh Indexer | Stores and indexes all logs |
| Wazuh Dashboard | Visual interface for monitoring |
| Wazuh Agent | Installed on Windows, sends events to manager |

## What Was Monitored
- Windows Registry changes
- File Integrity Monitoring (FIM) on Desktop
- User login/logout events
- Running processes
- Security Configuration Assessment (SCA)

## Attack Simulation
Tested SSH Brute Force attack using Hydra from Kali Linux 
targeting the Windows machine to verify Wazuh detection capabilities.


## Challenges & Solutions
- **Mirror connectivity issues:** Removed broken apt mirrors and configured official Kali repository
- **Docker Compose version conflict:** Installed Docker Compose V2 plugin
- **Agent configuration error:** Fixed syscollector tags incompatible with agent version
- **Permission issues:** Resolved Docker socket permissions using usermod

## Key Findings
- Detected 549+ security events within 24 hours
- MITRE ATT&CK tactics identified: Defense Evasion (135), Impact (106)
- SCA scan scored 32% compliance against CIS Windows 11 Benchmark
- FIM successfully detected real-time registry modifications
  

## Steps to Reproduce
1. Install VirtualBox and create Kali Linux VM
2. Set network adapter to Bridged
3. Clone Wazuh Docker repository
```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.7.0
cd wazuh-docker/single-node
```
4. Generate certificates and deploy
```bash
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```
5. Access Dashboard at `https://localhost`
6. Deploy Wazuh Agent on Windows machine
7. Configure agent to point to Kali IP
   

## Screenshots
<img width="940" height="692" alt="Screenshot 2026-05-26 051436" src="https://github.com/user-attachments/assets/ea9a8499-1338-4421-b970-101751a83da8" />

<img width="949" height="741" alt="Screenshot 2026-05-26 051533" src="https://github.com/user-attachments/assets/5b5441d6-91b3-4c6d-809b-dfab1a98fa3a" />

  
## Lessons Learned
- Importance of network configuration in virtualized environments
- How SIEM agents communicate with managers over TCP
- Difference between Blue Team monitoring and Red Team attack simulation
- Reading and analyzing security logs to identify threats
