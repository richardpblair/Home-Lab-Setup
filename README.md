
![Virtual Cybersecurity Home Lab](assets/home-lab-banner.png)

# Virtual Cybersecurity Home Lab

**Virtualization, network infrastructure, firewall administration, and connectivity validation.**

![Category](https://img.shields.io/badge/Category-Network_and_Infrastructure-0F172A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-258452?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Virtual_Lab-0891B2?style=for-the-badge)

---

## 01 — Project Overview

This project demonstrates the design and implementation of a virtual cybersecurity home lab using Oracle VirtualBox.

The environment consists of five virtual machines operating within a dedicated virtual network, with a pfSense firewall providing gateway services and controlled internet connectivity.

The laboratory was established to develop practical skills in networking, virtualization, Windows and Linux administration, and defensive cybersecurity.

This environment also served as the foundation for my subsequent Active Directory Identity Management Lab.

## 02 — Project Objectives

- Design a virtual cybersecurity network.
- Deploy Windows and Linux virtual machines.
- Configure a pfSense firewall and network gateway.
- Establish a dedicated internal virtual network.
- Configure and verify network connectivity.
- Validate remote administration using SSH.
- Establish a foundation for future cybersecurity projects.

## 03 — Technologies and Skills

| Technology | Practical Application |
|---|---|
| Oracle VirtualBox 7.2.4 | Virtual machine deployment and virtual networking |
| pfSense | Firewall, routing, and network gateway |
| Windows 11 | Client workstation administration |
| Windows Server 2022 | Enterprise server infrastructure |
| Ubuntu 24.04 LTS | Linux server administration |
| Kali Linux 2025.3 | Authorized security testing platform |
| IPv4 / TCP-IP | Network addressing and communication |
| ICMP | Network connectivity validation |
| SSH | Secure remote administration |
| NAT | External network connectivity |
| Affinity | Technical architecture and visual documentation |
| Git and GitHub | Version control and project publication |

### Security Concepts

- Virtual network isolation
- Firewall placement
- Network address translation
- Secure remote administration
- Network troubleshooting
- Controlled cybersecurity testing environments

## 04 — Network Architecture

The laboratory uses a VirtualBox internal network named Cyber.

pfSense connects the internal network to the external VirtualBox NAT network through separate LAN and WAN interfaces.

![Home Lab Network Architecture](assets/home-lab-architecture.png)

### Network Inventory

| System | IP Address | Role |
|---|---|---|
| pfSense WAN | 10.0.2.15/24 | External NAT interface |
| pfSense LAN | 10.0.0.1/24 | Internal network gateway |
| Windows 11 | 10.0.0.10 | Client workstation |
| Ubuntu Server | 10.0.0.20 | Linux server and SSH access |
| Kali Linux | 10.0.0.30 | Security testing platform |
| Windows Server 2022 | 10.0.0.40 | Enterprise server |

### Network Configuration

| Configuration | Value |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Internal Network | Cyber |
| LAN Subnet | 10.0.0.0/24 |
| LAN Gateway | 10.0.0.1 |
| External Connectivity | VirtualBox NAT |
| Total Virtual Machines | 5 |

Devices on the internal subnet can communicate directly with one another. Traffic destined for external networks is routed through the pfSense gateway.

The diagram represents the original laboratory configuration.

## 05 — Implementation

### Infrastructure Deployment

- Planned the virtual network topology and IP addressing.
- Configured VirtualBox virtual machines.
- Installed Windows, Linux, and pfSense operating systems.
- Established internal and external virtual network connections.
- Configured pfSense WAN and LAN interfaces.
- Verified operating system and network functionality.

### Detailed Implementation

The original installation procedures, virtual machine specifications, configuration details, and technical screenshots are available in the following guide:

[View Implementation Guide](docs/implementation-guide.md)

## 06 — Testing and Results

Connectivity testing was performed to verify the functionality of the virtual network and remote administration capabilities.

| Test | Expected Result | Documented Result |
|---|---|---|
| Windows IP configuration | Valid network configuration | Verified |
| Ubuntu IP configuration | Valid network configuration | Verified |
| Internal ICMP connectivity | Successful response from Ubuntu | Passed |
| SSH from Windows to Ubuntu | Successful remote connection | Passed |
| Ubuntu external connectivity | Successful ICMP response from 8.8.8.8 | Passed |

### Technical Evidence

| Evidence | Screenshot |
|---|---|
| pfSense interface configuration | [View](screenshots/pfsensefull.png) |
| Internal network connectivity | [View](screenshots/bidirectional%20ping.png) |
| Remote SSH administration | [View](screenshots/ssh.png) |
| External network connectivity | [View](screenshots/ping.png) |

### Project Outcomes

- Five virtual machines deployed.
- Dedicated virtual network established.
- pfSense WAN and LAN interfaces configured.
- Internal network connectivity verified.
- SSH remote administration demonstrated.
- External IP connectivity verified from Ubuntu.

These results demonstrate foundational network functionality. They do not constitute comprehensive firewall or network security validation.

## 07 — Challenges and Lessons Learned

This project strengthened my understanding of the relationship between virtualization, network configuration, operating systems, and security infrastructure.

### Key Lessons

- Virtual networking modes determine how virtual machines communicate.
- Correct IP addressing and gateway configuration are essential for network functionality.
- Communication within a subnet does not require routing through a firewall.
- ICMP provides a useful initial connectivity troubleshooting mechanism.
- SSH enables secure remote administration of Linux systems.
- Technical documentation supports troubleshooting and environment reconstruction.

### Security Considerations

The environment was designed for controlled educational use.

The shared internal subnet provides separation from the physical network through VirtualBox's internal networking configuration. It does not provide segmentation between individual laboratory virtual machines.

Additional firewall rule validation, network segmentation, monitoring, and security hardening would be necessary for more advanced security testing.

## 08 — Future Improvements

- [x] Deploy an Active Directory domain environment.
- [ ] Implement additional network segmentation.
- [ ] Configure and validate firewall access rules.
- [ ] Implement centralized security logging.
- [ ] Deploy a SIEM platform.
- [ ] Analyze Windows and Linux security events.
- [ ] Conduct authorized defensive security exercises.

### Related Project

[Active Directory — Identity Management Lab](https://github.com/richardpblair/Active-Directory-Domain-Lab)

---

## Repository Structure

    Home-Lab-Setup/
    ├── assets/          # Project banner and architecture
    ├── docs/            # Detailed implementation guide
    ├── screenshots/     # Technical evidence
    ├── .gitignore       # Git exclusion rules
    └── README.md       # Project documentation

## Author

**Richard P. Blair**

Cybersecurity Student | CompTIA Certified | U.S. Army Veteran

Western Governors University  
B.S. Cybersecurity and Information Assurance

- [Professional Portfolio](https://richardpblair.github.io/)
- [LinkedIn](https://www.linkedin.com/in/richardpblair/)
- [GitHub](https://github.com/richardpblair)

---

This project was conducted for educational and professional development purposes within an authorized virtual laboratory environment.

**Discipline | Integrity | Continuous Learning**
