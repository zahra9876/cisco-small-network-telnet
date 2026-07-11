# Cisco Packet Tracer: Small Enterprise Network Simulation

## 📌 Project Overview
This project demonstrates the design and configuration of a functional small enterprise network using Cisco Packet Tracer. The objective is to establish end-to-end connectivity between multiple subnets, configure core network services (DNS and HTTP), and implement basic remote management and security using Telnet. 

This repository serves as a foundational networking portfolio piece, showcasing practical routing, switching, and service administration.

---

## 🗺️ Network Topology
The network is divided into two distinct subnets connected via a central Cisco Router (R1). 

![Network Topology](images/Network_Topology.PNG)

### IP Addressing Scheme:
| Device / Network | Interface / Role | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **LAN 1 (Clients)** | Network Address | `192.168.1.0` | `/24` | `192.168.1.1` |
| R1 | Gig0/0/0 | `192.168.1.1` | `/24` | N/A |
| SW1 | Vlan 1 (Management) | `192.168.1.2` | `/24` | `192.168.1.1` |
| **LAN 2 (Servers)** | Network Address | `192.168.2.0` | `/24` | `192.168.2.1` |
| R1 | Gig0/0/1 | `192.168.2.1` | `/24` | N/A |
| SW2 | Vlan 1 (Management) | `192.168.2.4` | `/24` | `192.168.2.1` |
| Web Server | HTTP Service | `192.168.2.2` | `/24` | `192.168.2.1` |
| DNS Server | DNS Service | `192.168.2.3` | `/24` | `192.168.2.1` |

---

## 🛠️ Key Technologies & Configurations

1. **Inter-VLAN / Inter-Subnet Routing:** 
   Configured Cisco Router (R1) with active GigabitEthernet interfaces to route traffic between the client LAN and the server LAN.
2. **DNS & Web Services:** 
   Set up a centralized DNS server with `A Records` to resolve hostnames (e.g., `webserver.com` -> `192.168.2.2`, `r1` -> `192.168.1.1`). Deployed an HTTP Web Server accessible via a web browser.
3. **Remote Access & Security (Telnet):**
   * Configured Telnet on VTY lines for remote management of R1, SW1, and SW2.
   * Implemented `login local` authentication with securely encrypted (`enable secret 5`) passwords.
   * **Security Feature:** Implemented `transport output none` on SW1's VTY lines to prevent unauthorized outbound Telnet sessions originating from the switch itself.

---

## ✅ Testing and Verification

To ensure the network operates as intended, several verification steps were performed. Below are the visual proofs of concept:

### 1. Interface Status Verification
Verified that all configured interfaces on the router and switches are "up" and properly assigned.
* **Router R1:**  
  ![R1 Interfaces](images/R1_Interface_Status.png)
* **Switch SW1:**  
  ![SW1 Interfaces](images/SW1_Interface_Status.png)
* **Switch SW2:**  
  ![SW2 Interfaces](images/SW2_Interface_Status.png)

### 2. End-to-End Connectivity (ICMP Ping)
Successful ping requests across different subnets confirming the router is actively forwarding packets between `192.168.1.0/24` and `192.168.2.0/24`.
![Ping Results](images/pings.PNG)

### 3. Application Layer Services (DNS & HTTP)
* **DNS Resolution:** Verified the configuration of A-records on the DNS server.  
  ![DNS Records](images/DNS-records.png)
* **Web Server Access:** Clients successfully load the enterprise intranet page using the domain name `http://webserver.com`.  
  ![Web Server Access](images/webserver.png)

### 4. Remote Management (Telnet)
Clients can successfully initiate remote Telnet sessions to network devices for administration. The image below also demonstrates the security policy kicking in when attempting to Telnet *out* from SW1.
![Telnet Verification](images/telnet.png)

---

## ⚙️ Device Configurations

Below are the running configurations of the main devices. You can also find the full configuration text files in the `configs/` directory of this repository (`router-running-config.txt` and `switch1-running-config.txt`).

<details>
<summary><strong>Router 1 (R1) Running Config</strong></summary>

```text
Building configuration...

Current configuration : 794 bytes
!
version 15.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1
!
enable secret 5 $1$mERr$GvDaTJK9lhdXRUPWKA74O0
!
no ip cef
no ipv6 cef
!
username admin secret 5 $1$mERr$4oCTDvnC3wfWwW9DDXjYw/
!
spanning-tree mode pvst
!
interface GigabitEthernet0/0/0
 ip address 192.168.1.1 255.255.255.0
 duplex auto
 speed auto
!
interface GigabitEthernet0/0/1
 ip address 192.168.2.1 255.255.255.0
 duplex auto
 speed auto
!
interface GigabitEthernet0/0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
!
ip flow-export version 9
!
line con 0
 login local
!
line aux 0
!
line vty 0 4
 login local
!
end
