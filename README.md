# 🔌 LAN Configuration Using Switches

## 📖 Overview
This project demonstrates how to configure a Local Area Network (LAN) 
using switches in Cisco Packet Tracer. It covers basic switch setup, 
IP addressing, VLAN configuration, and connectivity testing.

---

## 🛠️ Tools Used
- Cisco Packet Tracer
- CLI (Command Line Interface)

---

## 🖥️ Network Topology
- 1 Switch (Cisco 2960)
- 3 PCs connected via Copper Straight-Through cable

---

## 📋 IP Address Table

| Device  | IP Address     | Subnet Mask     | Connected Port |
|---------|---------------|-----------------|----------------|
| PC0     | 192.168.1.1   | 255.255.255.0   | Fa0/1          |
| PC1     | 192.168.1.2   | 255.255.255.0   | Fa0/2          |
| PC2     | 192.168.1.3   | 255.255.255.0   | Fa0/3          |
| Switch  | 192.168.1.10  | 255.255.255.0   | VLAN 1         |

---

## ⚙️ Configuration Steps

### 1. Basic Switch Configuration
```bash
Switch> enable
Switch# configure terminal
Switch(config)# hostname MySwitch
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.10 255.255.255.0
Switch(config-if)# no shutdown
Switch(config)# exit
Switch# write memory
```

### 2. VLAN Configuration
```bash
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

### 3. Verify Connectivity
```bash
ping 192.168.1.2   ✅ Success
ping 192.168.1.3   ✅ Success
```

---

## 📌 Concepts Covered
- Switch basics and MAC address learning
- IP addressing and subnetting
- VLAN creation and port assignment
- Access ports vs Trunk ports
- Connectivity testing using ping


## 🎯 Key Learnings
- A switch forwards frames based on MAC address table
- VLANs help segment network traffic for security
- All devices in same subnet can communicate without a router
- Port security prevents unauthorized device access
