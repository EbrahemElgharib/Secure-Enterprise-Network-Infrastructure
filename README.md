
# Secure Enterprise Network Infrastructure

A project to design and build an integrated, secure **Campus Area Network (CAN)** based on a hierarchical design model, fully secured across all network layers (Layer 2, Layer 3, Management Plane, and Edge Security). The simulation was built using the **GNS3** environment and integrated with real operating systems via **VMware**.

---

## 📌 Project Overview
The goal of this project is to simulate a real-world enterprise network containing multiple securely isolated departments. Access privileges to network devices are managed centrally, the internal data center is secured, and the network is protected from external threats using an advanced firewall.
<img width="1259" height="885" alt="ip route" src="https://github.com/user-attachments/assets/6c4a731c-3cd4-43f9-b76d-7fcce6deb091" />
<img width="2316" height="1278" alt="pro" src="https://github.com/user-attachments/assets/7c0efc8c-9541-4743-8e86-434183cde776" />

*Figure 1: Complete Enterprise Network Topology*

---

## 🛠️ Technologies & Protocols

### 1. Layer 2 Security & Segmentation
* **VLANs (Virtual LANs):** Dividing the network into completely isolated departments to reduce broadcast domains and increase security:
  * **VLAN 10:** Sales Department
  * **VLAN 20:** Human Resources (HR)
  * **VLAN 30:** Marketing Department
  * **VLAN 40:** Information Technology (IT)
* **Port Security:** Securing switch ports to prevent attacks based on MAC address spoofing or flooding by limiting the number of allowed devices per port.

### 2. Layer 3 Routing & Traffic Control
* **Inter-VLAN Routing:** Enabling routing between different VLANs to allow organized communication between departments.
* **RIPv2 with MD5 Authentication:** Using the dynamic routing protocol RIP version 2 to route data between core routers, with **MD5** encryption enabled to prevent the injection of fake routes into the network.

<img width="1259" height="885" alt="ip route" src="https://github.com/user-attachments/assets/e6e9e8fb-da3f-48f1-bb01-717db0df7668" />

*Figure 2: RIPv2 Routing Table Output*

### 3. Centralized AAA & Identity Management
* **Active Directory (AD DS):** Building a centralized domain under the name `dtu.local` to manage users and permissions.
* **NPS (Network Policy Server) - RADIUS:** Linking Cisco devices (routers and switches) to the central server via the **RADIUS** protocol (AAA system). Engineers can only log in to manage devices using their specific accounts registered in the Active Directory, with a local fallback account available.

<img width="1332" height="826" alt="AAA" src="https://github.com/user-attachments/assets/a07782dc-4315-4c00-a885-fb2e83d3c1b3" />

*Figure 3: AAA Authentication Testing*

### 4. DHCP Configuration
* **Dynamic Host Configuration Protocol:** Configuring routers to act as DHCP servers, automatically assigning IP addresses to end-user devices (VPCS) in their respective VLANs.

<img width="1193" height="874" alt="IP dhcp" src="https://github.com/user-attachments/assets/a1216375-59cf-470c-a89c-03e94b7c020f" />

*Figure 4: Successful IP Assignment via DHCP*

### 5. Perimeter & Access Control
* **Extended ACL (Server Protection):** Applying an extended access control list on the gateway of the central server (`192.168.10.162`) to reduce the attack surface:
  * Allowing only the IT department to access via Remote Desktop (RDP Port 3389).
  * Completely blocking other departments from RDP access.
  * Allowing RADIUS, DNS, and Active Directory services to pass through to ensure network continuity.
* **FortiGate Firewall:** An advanced firewall at the network edge connected to the internet (ISP) to apply advanced security policies (Web Filtering, Application Control, Antivirus).

<img width="811" height="326" alt="fire wall" src="https://github.com/user-attachments/assets/5021f225-c68e-4849-a0cd-1ac98cbd085c" />

*Figure 5: Internet Connectivity Test through FortiGate Firewall*

### 6. Traffic Monitoring
* **SPAN (Switched Port Analyzer):** Configuring port mirroring to copy sensitive traffic and send it to monitoring systems.
* **Wireshark Capture:** Capturing and analyzing packets in the simulation environment to discover faults and analyze security vulnerabilities.

---

## 💻 Prerequisites & System Requirements

To run this lab on your machine, you need the following:

### 1. Software
* **GNS3 (Latest Version):** The main software for managing the simulation.
* **GNS3 VM:** Recommended to be run on **VMware Workstation Pro** for device stability.
* **Wireshark:** For traffic analysis.

### 2. Images & ISOs
* **Cisco IOU (IOS on Unix) or vIOS:** Router and switch images (Layer 2 & Layer 3).
* **Windows Server 2022 (ISO or VM):** To run Active Directory and NPS.
* **FortiGate Appliance Image (v7.x):** Firewall image compatible with KVM/GNS3.
* **VPCS / Windows Client VM:** End-user devices for connectivity testing.

---

## 🚀 How to Run & Deploy

Follow these steps in order to run the lab smoothly:

### Step 1: Server Preparation (Windows Server)
1. Start the Windows Server machine on VMware and ensure its network adapter is bridged to GNS3 (via a specific VMnet).
2. Verify that the server has the static IP: `192.168.10.162`.
3. Open **Server Manager** and ensure the `Active Directory` and `Network Policy Server` services are running.

### Step 2: Running the GNS3 Environment
1. Open the network project in GNS3.
2. Start the switches and routers gradually (start the Access layer first, then Distribution and Core to avoid high CPU load).
3. Start the **FortiGate** firewall.

### Step 3: Verification & Testing

1. **Routing and Ping Test:**
   From any PC (VPCS) in the network, ping the central server: `ping 192.168.10.162`. It should yield 100% success.

![Internal Ping Test](ping.JPG)
*Figure 6: Successful Internal Ping Test*

2. **AAA System Test (RADIUS):**
   Access any router and type the telnet command to another router:
   ```text
   telnet <Other_Router_IP>
   ```
   When prompted for a username, enter the account registered in the domain (e.g., `ibrahem`) and its password. If it opens, the centralized link is successful.

3. **Internal Firewall Test (ACL Test):**
   * Try accessing via Remote Desktop (RDP) to the server from a device in the IT network ⬅️ **Connection will succeed**.
   * Try RDP access from any other department or router outside IT using TCP port 3389 ⬅️ **It will fail and be blocked immediately** by the ACL applied on router `IOU7`.

4. **External Firewall Test:**
   Verify that devices can ping the LAN port of the FortiGate, and that IPv4 policies allow data to pass to the internet (ISP).

---


جارٍ عرض "README_en.md".
