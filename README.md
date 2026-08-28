# Home Lab Documentation

A practical home-lab environment used for learning, experimentation, troubleshooting, networking, Linux administration, and hands-on systems support.

This repository documents the technologies, configurations, problems, and lessons learned while building and maintaining my personal computing and network environment.

The goal of this lab is not simply to follow tutorials, but to gain practical experience by building systems, breaking things, troubleshooting them, and documenting the results.

---

## About Me

I'm an IT professional transitioning into a dedicated IT support/networking role.

I hold:

* **CompTIA A+**
* **CompTIA Network+**
* IT trade-school training from Paducah Area Technology Center

My professional background includes nearly a decade of customer-facing work, while my technical experience has developed through years of hands-on computer repair, networking, server administration, and personal projects.

I'm currently seeking opportunities in:

* IT Support
* Help Desk / Service Desk
* Desktop Support
* Technical Support
* NOC
* Junior Network Support

I'm based in Paducah, Kentucky and am willing to relocate.

---

# Lab Objectives

The home lab provides an environment to develop practical experience with:

* Network configuration and troubleshootingc
* TCP/IP networking
* LAN design
* Network switching
* DHCP and DNS
* VPN and remote access
* Linux administration
* Windows administration
* macOS troubleshootingcc
* Server administration
* Docker and containerized applications
* Hardware troubleshooting
* Operating-system installation and recovery
* Remote administration
* Technical documentation
* Troubleshooting methodology

---

# Network Environment

The lab has been used to build and maintain multi-floor LAN environments and support multiple simultaneously connected systems.

A simplified representation of the environment is:

```text
                         INTERNET
                            |
                     [ISP / Gateway]
                            |
                         [Router]
                            |
                         [Switch]
                       /    |    \
                      /     |     \
                     /      |      \
               Workstations Server  Wireless
                           |
                     Linux Server
                           |
                    Docker Services
```

> **Note:** This diagram is intentionally simplified. Private addressing, credentials, keys, and other sensitive configuration information are not published.

---

# Networking Experience

## LAN Environments

I've designed and maintained LAN environments spanning multiple floors of a private residence.

These environments have supported:

* Desktop computers
* Laptops
* Gaming systems
* Servers
* Wireless clients
* Multiple simultaneous users

The network has also been used to support BYOC events where multiple systems needed reliable connectivity at the same time.

### Skills Practiced

* Ethernet connectivity
* TCP/IP configuration
* Network troubleshooting
* Switch configuration
* DHCP
* DNS
* Port forwarding
* VPN connectivity
* Network segmentation and isolation
* Client connectivity troubleshooting

---

# Network Equipment

I've gained hands-on experience configuring and troubleshooting network switching equipment.

One example involved programming a network switch and integrating it into an existing LAN environment.

When troubleshooting network problems, I generally work from the physical layer upward:

```text
Physical connection
       |
       v
Link / interface status
       |
       v
IP configuration
       |
       v
Default gateway
       |
       v
DNS
       |
       v
External connectivity
       |
       v
Application / service
```

This approach helps isolate whether a problem originates with the physical connection, client configuration, local network, gateway, DNS, or the destination service.

---

# DHCP & DNS

DHCP and DNS are core parts of the lab environment and have been used as practical exercises in network configuration and troubleshooting.

Areas practiced include:

* Obtaining and verifying IP configuration
* Identifying default gateways
* Identifying DNS configuration
* Testing local connectivity
* Testing external connectivity
* Diagnosing DNS-related failures
* Distinguishing network connectivity problems from name-resolution problems

Example troubleshooting workflow:

```text
1. Verify physical connectivity
2. Check IP configuration
3. Test local interface
4. Test default gateway
5. Test external IP connectivity
6. Test DNS resolution
7. Identify the failing layer
8. Correct the configuration
9. Verify the solution
```

---

# Remote Access

The lab has been configured for remote access from outside the local network.

Technologies used include:

* VPN
* SSH
* RDP
* TeamViewer
* FTP

Port forwarding has been configured to make selected services accessible through the residential gateway when appropriate.

Remote-access experimentation has provided practical experience with:

* NAT
* Port forwarding
* Remote administration
* Service accessibility
* Authentication
* Connectivity troubleshooting
* Securing access to internal resources

Private credentials, keys, and network information are intentionally excluded from this repository.

---

# Linux Server

A Linux-based media server has been operated as part of the lab environment.

The server has provided hands-on experience with:

* Linux administration
* Network configuration
* Remote administration
* Service management
* File management
* Troubleshooting
* Docker
* Containerized applications

Linux is also my current daily-driver operating system, providing regular hands-on exposure to the operating system outside of the server environment.

---

# Docker & Containers

Docker has been used within the lab to experiment with containerized services.

The lab environment has been useful for learning:

* Container concepts
* Image management
* Container lifecycle management
* Service configuration
* Networking between services
* Persistent storage
* Troubleshooting containerized applications

Future documentation will include examples of the container configurations used in the lab.

---

# Cross-Platform Support

The lab has provided practical troubleshooting experience across multiple operating systems.

### Windows

Experience includes:

* Operating-system installation and reimaging
* Hardware troubleshooting
* Software troubleshooting
* Windows Event Viewer
* RDP
* Remote-access tools
* Network configuration
* System recovery

### Linux

Experience includes:

* Daily desktop use
* Server administration
* SSH
* Networking
* Docker
* Service troubleshooting
* Command-line troubleshooting
* Software installation and configuration

### macOS

Experience includes troubleshooting:

* Operating-system issues
* Software problems
* Network connectivity
* User-facing problems

---

# PC Repair & Recovery

I've been repairing and troubleshooting PCs since the Windows XP era.

Hands-on experience includes:

* PC reimaging
* Operating-system installation
* Hardware diagnosis
* Hardware replacement
* Software troubleshooting
* Boot and installation failures
* Corrupted storage devices
* Data recovery
* Driver and configuration problems
* Network connectivity issues

One of the recurring goals of my troubleshooting process is to determine whether a problem is caused by:

```text
Hardware
   |
   +-- Storage
   +-- Memory
   +-- Network hardware
   +-- Peripherals

Operating System
   |
   +-- Drivers
   +-- Configuration
   +-- Corruption
   +-- Services

Software
   |
   +-- Installation
   +-- Configuration
   +-- Dependencies
   +-- Compatibility

Network
   |
   +-- Physical connectivity
   +-- IP configuration
   +-- DNS
   +-- Gateway
   +-- Routing
   +-- Service availability
```

---

# BYOC Event Networking

One of the more practical uses of my networking experience has been supporting BYOC (Bring Your Own Computer) events.

These environments required multiple computers to operate on the same LAN simultaneously.

This provided hands-on experience with:

* Planning network connectivity
* Connecting multiple systems
* Troubleshooting client connectivity
* Identifying physical and configuration problems
* Supporting users while troubleshooting their systems
* Maintaining connectivity during an active event

Unlike a theoretical networking exercise, these environments required solving problems while people were actively depending on the network.

---

# Troubleshooting Methodology

A major purpose of this lab is developing a repeatable troubleshooting process.

When encountering an unfamiliar problem, I generally follow this process:

### 1. Identify the Problem

Determine:

* What is not working?
* What is working?
* When did the problem begin?
* Has anything changed?
* Can the problem be reproduced?

### 2. Establish Scope

Determine whether the problem affects:

* One device
* Multiple devices
* One user
* Multiple users
* One service
* The entire network

### 3. Check the Basics

Verify:

* Power
* Cables
* Link status
* IP configuration
* Connectivity
* Credentials
* Service status

### 4. Isolate the Failure

Test each component independently until the failing layer or component is identified.

### 5. Implement a Solution

Make the smallest appropriate change necessary to correct the problem.

### 6. Verify

Confirm that:

* The original problem is resolved
* Related functionality still works
* The change did not introduce another problem

### 7. Document

Record:

* Symptoms
* Cause
* Troubleshooting steps
* Resolution
* Lessons learned

---

# Working With Limited Resources

A recurring part of my technical experience has been finding solutions when the ideal tool or equipment isn't available.

Rather than stopping because a specific tool is missing, I try to:

1. Identify the actual technical requirement.
2. Determine what tools are available.
3. Find an alternative method.
4. Test the alternative.
5. Verify the result.
6. Document the solution.

This mindset has been useful for hardware repair, networking, operating-system recovery, and software-related projects.

---

# Tools & Technologies

| Category          | Technologies                                             |
| ----------------- | -------------------------------------------------------- |
| Operating Systems | Linux, Windows, macOS                                    |
| Networking        | TCP/IP, DHCP, DNS, Ethernet, LAN/WAN                     |
| Network Services  | VPN, NAT, Port Forwarding                                |
| Remote Access     | SSH, RDP, TeamViewer, FTP                                |
| Servers           | Linux server administration, media server                |
| Containers        | Docker                                                   |
| Virtualization    | VMware                                                   |
| Windows Tools     | Event Viewer, PowerShell, RDP                            |
| Hardware          | PC repair, storage recovery, networking equipment        |
| Software          | Git, software installation/deployment, compiled software |

---

# Security & Privacy

This repository intentionally does **not** contain:

* Passwords
* API keys
* SSH private keys
* VPN private keys
* Wi-Fi credentials
* Personal network credentials
* Sensitive configuration files
* Private IP information where unnecessary
* Personally identifiable information

Examples use placeholder values where configuration details are necessary for demonstration.

---

# Current Learning Goals

I'm continuing to expand the lab in several areas:

* More structured network segmentation
* VLAN configuration
* Advanced Linux administration
* Windows administration
* PowerShell automation
* Network monitoring
* Service monitoring
* Docker and container management
* Backup and recovery
* Security hardening
* Infrastructure documentation

---

# Related Projects

Additional technical projects and experiments are available on my GitHub profile.

cAreas of interest include:

* Networking
* Linux
* Systems administration
* PC hardware
* Software development
* Reverse engineering
* Game technology
* Emulation/recompilation research
* Automation

---

# Certifications

**CompTIA Network+**
August 2026 – August 2029

**CompTIA A+**
January 2025 – January 2028

---

# Career

I'm currently seeking my first dedicated professional IT position, particularly in:

* IT Support
* Help Desk / Service Desk
* Desktop Support
* Technical Support
* NOC
* Junior Network Technician

I'm based in **Paducah, Kentucky** and am **willing to relocate**.

---

## Disclaimer

This repository documents a personal learning environment and personal technical projects.

It is intended to demonstrate hands-on experience, troubleshooting methodology, and continued technical development.

Configuration details that could expose private systems or credentials have been intentionally omitted.
