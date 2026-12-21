# Fortinet Graduation Project

## Multi-Site Enterprise Network Simulation using GNS3

### Project Overview
This project documents the design and implementation of a multi-site enterprise network environment simulating a real-world company with multiple branches and a central headquarters. The project was completed as part of the Fortinet Cybersecurity Graduation Project and demonstrates enterprise-grade network security architecture using FortiGate firewalls, GNS3 simulation, SD-WAN, VPN, and High Availability (HA) configurations.

### Project Objectives
- Design a multi-site enterprise network topology with GNS3
- Implement FortiGate NGFW (Next-Generation Firewall) across multiple sites
- Configure SD-WAN for optimized traffic routing between branches
- Establish site-to-site VPN tunnels for secure inter-branch communication
- Deploy High Availability (HA) for critical network services
- Demonstrate enterprise security best practices

### Network Architecture

Branch 1 ---- Branch 2 ---- Branch 3
  |            |            |
  +------------+------------+
               |
        Central HQ
        FortiGate HA (Primary)
               |
           Core Switch
        /           \
   Servers        Users

### Technologies Used

| Component | Technology | Version/Purpose |
|-----------|------------|-----------------|
| Firewall | FortiGate NGFW | FortiOS 7.6 |
| Simulator | GNS3 | Network topology design & testing |
| WAN Optimization | SD-WAN | Multi-path traffic optimization |
| VPN | IPsec VPN | Site-to-site secure tunnels |
| High Availability | FortiGate HA | Active-Passive cluster |
| Security | NGFW Policies | Application control, IPS, Web filtering |
| Management | FortiManager | Centralized management |

### Repository Structure

fortinet-graduation-project/
├── README.md                      # Project documentation
├── docs/                          # Project documentation
│   ├── network-topology.md        # Network design documentation
│   ├── fortigate-config.md        # FortiGate configuration guide
│   ├── sdwan-config.md            # SD-WAN setup documentation
│   └── vpn-config.md              # VPN tunnel configuration
├── configs/                       # Device configuration files
│   ├── branch1-fortigate.conf     # Branch 1 FortiGate config
│   ├── branch2-fortigate.conf     # Branch 2 FortiGate config
│   ├── branch3-fortigate.conf     # Branch 3 FortiGate config
│   └── hq-fortigate.conf          # HQ FortiGate HA config
├── gns3/                          # GNS3 project files
│   └── fortinet-topology.gns3     # GNS3 topology file
├── diagrams/                      # Network diagrams
│   └── network-topology.png       # Visual network diagram
└── screenshots/                   # Configuration screenshots
    ├── fortigate-dashboard.png
    ├── sdwan-status.png
    └── vpn-tunnel-status.png

### Key Features Implemented

- Multi-site network topology (HQ + 3 branches)
- FortiGate NGFW deployment at each site
- SD-WAN configuration for WAN optimization
- IPsec Site-to-Site VPN tunnels
- FortiGate HA (High Availability) at HQ
- Security policies and application control
- Centralized logging and monitoring
- Network segmentation and VLANs

### Project Outcomes

- Successfully simulated a real-world enterprise network
- Demonstrated NGFW capabilities for threat prevention
- Implemented secure inter-branch communication via VPN
- Achieved high availability for critical infrastructure
- Documented complete network architecture and configurations

### LinkedIn Post (Video & Screenshots)
The project presentation video and configuration screenshots are available on Mahmoud's LinkedIn post:

**Direct post link:** https://www.linkedin.com/posts/mahmoud-hamed22_fortinet-fortigate-cybersecurity-ugcPost-7522293212355448832-v3wt/

Download the video/screenshots from that post and upload them to this repo under `screenshots/` or `videos/`.

### LinkedIn Profile
https://www.linkedin.com/in/mahmoud-hamed22

### CyberDefenders Profile
https://cyberdefenders.org/p/Mahmoud_Hamed

### License
This project is documented for educational and portfolio purposes.

---

**Author:** Mahmoud Hamed  
**LinkedIn:** [mahmoud-hamed22](https://www.linkedin.com/in/mahmoud-hamed22)  
**University:** Menoufia University - BSc Computers & Information (2027)

## Demo video

- [Fortinet Cybersecurity Graduation Project | Enterprise Network Security](https://www.linkedin.com/feed/update/urn:li:activity:7522293271641964545/)


## Certificate

- [Fortinet NSE4 certificate document on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7536088934926307328/)
- [Credly badge](https://www.credly.com/earner/earned/badge/793aeed7-1d30-48cc-b1d2-5ccfa25cf885)


