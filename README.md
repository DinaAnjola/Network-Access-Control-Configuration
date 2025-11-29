# Network-Access-Control-Configuration
Digital World Tech Academy – Network Design & ACL Implementation

This project implements a fully functional VLAN-segmented network using:
- Cisco Router-on-a-Stick  
- VLAN configuration  
- Trunking  
- Inter-VLAN routing  
- Extended ACLs  
  
The network enforces strict communication rules between Teachers, Students, and Admin networks, while allowing controlled access to a centralized Admin Server.

---

# 📡 Network Topology Overview

<img width="956" height="508" alt="Networking Project 1" src="https://github.com/user-attachments/assets/51442a0d-cdd9-4c15-909f-8e96fb29c618" />


 #VLANs
| VLAN | Name | Purpose | Subnet | Gateway |
|------|------------|------------------------|------------------|----------------|
| 10 | TEACHERS | Teacher PCs | 172.16.10.0/24 | 172.16.10.1 |
| 20 | STUDENTS | Student PCs/Laptops | 172.16.20.0/24 | 172.16.20.1 |
| 30 | ADMIN | Admin PC + Server | 171.16.30.0/24 | 171.16.30.1 |

# **Key Devices**
- 1 × Cisco Router (Router-on-a-Stick configuration)
- 1 × Cisco 2960 Switch
- 2 × Teacher PCs  
- 4 × Student PCs/Laptops  
- 1 × Admin PC  
- 1 × Admin Server (Web Server)

- 

# **Admin Server Details**
| Item | Value |
|----------------|------------------|
| **IP Address** | 172.16.30.3 |
| **Services** | HTTP, HTTPS |

---

# 🧩 Network Requirements (Implemented)

### **Teachers (VLAN 10)**
- Can ping, HTTP, and FTP the Admin devices  
- Can access Students network  
- Full network access  

### **Admin (VLAN 30)**
- Same full access as Teachers  

### **Students (VLAN 20)**  
- **Cannot** access Teachers network  
- **Cannot** access Admin network  
- **Cannot** ping or FTP Admin or Teachers  
- **Can ONLY** access Admin Server **via HTTP (port 80)** and **HTTPS (port 443)**  
- Can access the Internet  

These rules are implemented using a **single extended ACL**, applied only to the **Students subinterface**.

---

# 🔐 ACL Configuration (ACL 101)

This ACL enforces *all* communication rules.

```cisco
access-list 101 permit tcp 172.16.20.0 0.0.0.255 host 171.16.30.3 eq 80
access-list 101 permit tcp 172.16.20.0 0.0.0.255 host 171.16.30.3 eq 443
access-list 101 deny ip 172.16.20.0 0.0.0.255 172.16.10.0 0.0.0.255
access-list 101 deny ip 172.16.20.0 0.0.0.255 171.16.30.0 0.0.0.255
access-list 101 permit ip 172.16.20.0 0.0.0.255 any

Applied to Students VLAN:

interface g0/0.20
 ip access-group 101 in


---

📘 Router Configuration (R1)

hostname R1
enable secret yourSecretHere

interface g0/0
 no shutdown

interface g0/0.10
 encapsulation dot1Q 10
 ip address 172.16.10.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 172.16.20.1 255.255.255.0
 ip access-group 101 in

interface g0/0.30
 encapsulation dot1Q 30
 ip address 171.16.30.1 255.255.255.0

(Full config should be uploaded as configs/router_config.txt.)


---

🖧 Switch Configuration (SW1)

hostname SW1

vlan 10
 name TEACHERS
vlan 20
 name STUDENTS
vlan 30
 name ADMIN

interface fa0/1
 switchport mode trunk
 no shutdown

interface fa0/2
 switchport mode access
 switchport access vlan 10

interface fa0/3
 switchport mode access
 switchport access vlan 20

interface fa0/4
 switchport mode access
 switchport access vlan 20

interface fa0/5
 switchport mode access
 switchport access vlan 30

interface fa0/6
 switchport mode access
 switchport access vlan 30

(Full config should be uploaded as configs/switch_config.txt.)


---

🔥 Admin Server Firewall Rules

Configured in Packet Tracer:

Protocol Port Action

TCP 80 Allow
TCP 443 Allow
Any Any Deny


This ensures Students can only reach the Admin Server via HTTP/HTTPS.


---

🧪 Testing & Validation

✔ Students → Admin Server

HTTP: Success

HTTPS: Success

FTP: Blocked

Ping: Blocked


✔ Students → Teachers

Ping: Blocked

FTP/HTTP/HTTPS: Blocked


✔ Teachers/Admin → Everyone

Ping: Success

HTTP/HTTPS/FTP: Success


✔ VLAN and Trunk Validation

show vlan brief
show interfaces trunk

✔ ACL Validation

show access-lists
show run | include access-group


---

📁 Repository Structure

├── README.md
├── configs/
│ ├── router_config.txt
│ └── switch_config.txt
├── pkt-files/
│ └── digital_world_project.pkt
├── diagram/
│ └── topology.png
└── documentation/
    ├── ping-tests.png
    ├── http-student-success.png
    ├── student-denied-teacher.png
    └── acl-hitcount.png


---

🏁 Conclusion

This project demonstrates:

VLAN segmentation

Trunking and inter-VLAN routing

Server firewalling

ACL-based network isolation

Practical network security implementation


It is suitable as a portfolio-ready networking project for internships, jobs, or further study.
