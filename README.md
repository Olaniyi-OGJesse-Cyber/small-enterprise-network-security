# Small Enterprise Network Design & Security

## 📌 Project Overview
This project demonstrates the design, configuration, and security of a simulated small enterprise network built in Cisco Packet Tracer. The goal was to implement a segmented network infrastructure with automated IP addressing and strict access controls to protect sensitive departmental data.

## 🏢 Network Scenario
The simulated company consists of three departments: **Administration**, **Finance**, and **IT**. 
*   Each department requires its own isolated network segment (VLAN).
*   IP addresses must be assigned automatically to all devices (DHCP).
*   **Security Policy:** The Finance department contains highly sensitive data. Therefore, the Administration network is explicitly blocked from accessing Finance, while IT retains access for support purposes.

## 🛠️ Technologies & Protocols Used
*   **Cisco Packet Tracer** (Network Simulation)
*   **VLANs (Virtual LANs)** for network segmentation
*   **802.1Q Trunking** for switch-to-router communication
*   **Router-on-a-Stick** for Inter-VLAN routing
*   **DHCP** for automated IP address management
*   **Extended ACLs** (Access Control Lists) for traffic filtering and security

## 🗺️ Network Topology & Addressing Plan

| Department | VLAN | Network | Default Gateway | Device Ports |
| :--- | :--- | :--- | :--- | :--- |
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 | Fa0/1, Fa0/2 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 | Fa0/3, Fa0/4 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 | Fa0/5, Fa0/6 |

## Network Topology

The following diagram shows the completed enterprise network topology designed and implemented in Cisco Packet Tracer.

![Small Enterprise Network Topology](images/Topology%202.png)

*Note: Inter-VLAN routing is handled via sub-interfaces on the Cisco 2911 Router (GigabitEthernet 0/0).*

## 🔒 Security Implementation (ACL)
To enforce the company security policy, an Extended ACL (100) was applied inbound on the Administration gateway interface (`G0/0.10`):

```cisco
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any
```

## 🚀 Testing & Verification

### 1. DHCP Automation
All PCs successfully received IP addresses dynamically from the router.
![DHCP Success](images/dhcp.png)

### 2. Inter-VLAN Routing
Admin PC successfully pinging the IT department.
![Routing Ping](images/ping_it.png)

### 3. Security Enforcement (ACL)
Admin PC is blocked from pinging Finance, while IT retains access.
![ACL Block](images/acl_block.png)

## 📂 Repository Contents
*   `Small Enterprise Network Design & Security.pkt` - The full Cisco Packet Tracer file.
*   `config/` - Text files containing the exact router and switch configurations, plus a command cheatsheet.
*   `images/` - Screenshots of the topology, configurations, and testing.

## Project Evidence

### VLAN Configuration
![VLAN Configuration](images/VLAN%20brief.png)

### Trunk Configuration
![Trunk Configuration](images/Trunk.png)

### DHCP Configuration
![DHCP Configuration](images/dhcp.png)

### Inter-VLAN Connectivity
![Successful IT Network Ping](images/ping_it.png)

### Access Control List Testing
![ACL Blocking Test](images/acl_block.png)
