
# Network-Access-Control-Configuration
Digital World Tech Academy – Network Design & ACL Implementation

This project implements a fully functional VLAN-segmented network using:
- Cisco Router-on-a-Stick  
- VLAN configuration  
- Trunking  
- Inter-VLAN routing  
- Extended ACLs  
  
The network enforces strict communication rules between Teachers, Students, and Admin networks, while allowing controlled access to a centralized Admin Server.



# 📡 Network Topology Overview




<img width="956" height="508" alt="Networking Project 1" src="https://github.com/user-attachments/assets/51442a0d-cdd9-4c15-909f-8e96fb29c618" />







 #VLANs







 
| VLAN | Name | Purpose | Subnet | Gateway |
|------|------------|------------------------|------------------|----------------|
| 10 | TEACHERS | Teacher PCs | 172.16.10.0/24 | 172.16.10.1 |
| 20 | STUDENTS | Student PCs/Laptops | 172.16.20.0/24 | 172.16.20.1 |
| 30 | ADMIN | Admin PC + Server | 171.16.30.0/24 | 171.16.30.1 |







The image below shows the process of configuring IPv4 for one of the endpoint devices. The configurations here were repeated for each of the devices according to the VLAN IP scheme table above..









<img width="956" height="540" alt="networking project 2" src="https://github.com/user-attachments/assets/228136c8-0243-43f5-8d74-d7a62f3aae29" />










# **Key Devices**
- 1 × Cisco Router (Router-on-a-Stick configuration)
- 1 × Cisco 2960 Switch
- 2 × Teacher PCs  
- 4 × Student PCs/Laptops  
- 1 × Admin PC  
- 1 × Admin Server (Web Server)










**🖧 Switch Configuration**

hostname Switch

vlan 10
 name TEACHERS
vlan 20
 name STUDENTS
vlan 30
 name ADMIN

 
 
 
 
 
 
 
 Moving on to switch and vlan segmentation, the images below details how the switch was configured to allow for several VLANs on the same LAN.





<img width="953" height="515" alt="network project 3" src="https://github.com/user-attachments/assets/1b4f384f-dea4-4282-9a24-75ef304afd53" />







 After physically adding the switch, the interfaces connecting the PCs were segmented into various VLANs thus:






 <img width="463" height="518" alt="network project 5" src="https://github.com/user-attachments/assets/c07b34dc-4538-440d-ab2f-c4c633d8569a" />











 **TRUNKING**
 The interface connected to the router was then configured thus to allow trunking.

 <img width="594" height="530" alt="network project  6" src="https://github.com/user-attachments/assets/bfda1f1c-9563-40a3-bcb9-05854c3e5a34" />











#**📘 Router Configuration (R1)**

For basic device hardening, the router was configured to require a secret phrase to access the **privileged exec mode** from the **user exec mode** 

hostname R1
enable secret yourSecretHere



<img width="409" height="526" alt="network project router hardening" src="https://github.com/user-attachments/assets/dfae8edf-6fe1-49c7-8f81-d7c8bd42b176" />











**Router Trunking Configurations**

interface g0/0.10
 encapsulation dot1Q 10
 ip address 172.16.10.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 172.16.20.1 255.255.255.0
 
interface g0/0.30
 encapsulation dot1Q 30
 ip address 171.16.30.1 255.255.255.0


<img width="523" height="540" alt="network project  7" src="https://github.com/user-attachments/assets/79e8a8dd-ceaf-4999-b3d3-d57440dc58cf" />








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

- In the course of trying to implement these rules, I had to reconfigure several times, as the rules didnt seem to behave in the exact ways that I wanted them to. The entire process of trial and error is documented below:

- The image below shows the initial access control lists I created and implemented

- 
- <img width="346" height="537" alt="net  p full acls" src="https://github.com/user-attachments/assets/4713d3fc-bd85-4cc5-a5fd-97397cfd3ed1" />








**Testing Phase one**
Upon testing, the results were thus:
1. The teachers could ping one another and the student pcs
   
 <img width="367" height="525" alt="network project  8" src="https://github.com/user-attachments/assets/43686c07-9764-46bb-8856-7db6f8d314f3" />







2.  The students were unable to ping the teachers

   
   <img width="350" height="500" alt="pinging teacher from student" src="https://github.com/user-attachments/assets/4757fc28-4ca5-4a81-bf45-5d6477cd77de" />







3. The students were able to access the server through http and https
   
 <img width="659" height="497" alt="network project showing student access server" src="https://github.com/user-attachments/assets/fa24eabe-cd57-44f3-a806-77c22da96192" />











5. The teachers were however unable to access the server or admin PC through FTP access, which was a core requirement.

 <img width="344" height="512" alt="failing to ftp" src="https://github.com/user-attachments/assets/b1a078d8-eaa4-4473-8207-17616a87a28b" />











**FIX ONE**
In an effort to correct the Access controls, I tried reconfiguring the ACL thus:
<img width="340" height="233" alt="new acls" src="https://github.com/user-attachments/assets/1b44793c-7a93-4b2f-90d7-fa6df1e3bb13" />







and:







<img width="342" height="507" alt="net  pro  acl for students" src="https://github.com/user-attachments/assets/2cd6806e-391e-4756-85f0-967683a555f6" />















**HOWEVER**
 The new results were
1. The teachers could access admin and server through FTP, HTTP, HTTPS and ICMP, which was good
2. The admin PC could also access the server and teachers, through FTP, HTTP, HTTPS and ICMP, also good.
3. The students could not FTP and ICMP the server, which was still correct, they however, also could not access the server through Http/https.






   **FIX TWO**

   1. To correct this, I wanted to delete all the access-control lists implemented and reconfigure from scratch. I did this by first showing all the control lists and access groups implemented on all the interfaces thus:
      
 <img width="350" height="540" alt="showng access lists" src="https://github.com/user-attachments/assets/59ac1178-d3ce-46af-981e-f4d7ccab9ddd" />








   3. The existing lists were then deleted
      
   <img width="346" height="538" alt="deleting acls" src="https://github.com/user-attachments/assets/1ea869e4-89ee-47a7-8b21-0eacfe8fdbbf" />











   4. After deleting, I created new rules. These rules are implemented using a **single extended ACL**, applied only to the **Students subinterface**.












# 🔐 ACL Configuration (ACL 101)

This ACL enforces all communication rules.

```cisco
access-list 101 permit tcp 172.16.20.0 0.0.0.255 host 171.16.30.3 eq 80
access-list 101 permit tcp 172.16.20.0 0.0.0.255 host 171.16.30.3 eq 443
access-list 101 deny ip 172.16.20.0 0.0.0.255 172.16.10.0 0.0.0.255
access-list 101 deny ip 172.16.20.0 0.0.0.255 171.16.30.0 0.0.0.255
access-list 101 permit ip 172.16.20.0 0.0.0.255 any

Applied to Students VLAN:

interface g0/0.20
 ip access-group 101 in






<img width="329" height="294" alt="final acl" src="https://github.com/user-attachments/assets/57f9970b-b413-402b-9516-b3a2f1e71dd7" />










**Final Testing And Validation**



✔ Students → Admin Server

HTTP: Success

HTTPS: Success

FTP: Blocked

Ping: Blocked

1. Student Accessing Server through HTTP/HTTPS


<img width="359" height="540" alt="proof" src="https://github.com/user-attachments/assets/69c3dcb2-d6c7-45c9-a145-3ebe3d6c2c06" />










✔ Students → Teachers

Ping: Blocked

FTP/HTTP/HTTPS: Blocked


<img width="359" height="539" alt="proof 2" src="https://github.com/user-attachments/assets/1895e103-fd9d-40cd-862f-7ba04ce1d280" />














✔ Teachers/Admin → Everyone

Ping: Success

HTTP/HTTPS/FTP: Success


✔ VLAN and Trunk Validation

show vlan brief




<img width="518" height="261" alt="image" src="https://github.com/user-attachments/assets/6cb0ec7b-54a3-4014-9648-4b54a2bedb08" />









show interfaces trunk




<img width="416" height="170" alt="image" src="https://github.com/user-attachments/assets/14685492-afc1-4ab3-83ea-923561be405d" />














✔ ACL Validation

show access-lists
show run | include access-group

<img width="440" height="209" alt="image" src="https://github.com/user-attachments/assets/976387da-9312-4386-a057-f82330a73026" />













🏁 Conclusion

This project demonstrates:

VLAN segmentation

Trunking and inter-VLAN routing

ACL-based network isolation

Practical network security implementation


It is suitable as a portfolio-ready networking project for internships, jobs, or further study.
