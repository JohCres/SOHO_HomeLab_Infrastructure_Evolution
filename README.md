# SOHO_HomeLab_Infrastructure_Evolution
A project tracking the development of my home lab with the implementation of networking and security strategies for a full enterprise-type sandbox

# Enterprise SOHO Homelab: Infrastructure & Security Evolution

A project tracking the development of my home lab with the implementation of networking and security strategies for a full enterprise-type sandbox.

## 🚀 The Architecture Blueprint

Below is the hardened logical and physical topology designed for my current environment cluster:

![Network Topology Diagram](Enterprise_HomeLab_Topology_v2.png)

## 🛠️ The Technical Stack Specification

### 1. Physical Infrastructure Core
* **The Brains:** HPE ProLiant DL380 G8 Server Node (20 Compute Cores / 40 Threads | 128GB of Error-Correcting Code RAM | Smart Array P420 Hardware RAID Controller with 1GB cache and battery backup module).
* **The Layer 2 Fabric:** HP V1810-48G 48-Port Managed Switch connected via an IEEE 802.1Q hardware VLAN trunk line back to an Omada ER707-M2 multi-WAN gateway.
* **The WAN Source:** Starlink satellite array deployed behind a Double NAT network layer.

### 2. The Hypervisor and Storage Layer
* **Type-1 Virtualization:** Proxmox VE serving as the bare-metal management layer utilizing the `vmbr0` virtual software bridge.
* **Network Storage Array:** TrueNAS Core operating in a dedicated, high-bandwidth storage environment (**VLAN 40**).

### 3. Defensive Security Posture & Segmentation
* **Identity & Operations Control:** Active Directory Domain Controller (Integrated DNS/DHCP) and MECM/SCCM Server segmented into distinct operations tiers (**VLAN 30 & VLAN 60**).
* **The Quarantine Zone (VLAN 255):** A highly restricted, isolated PenTesting sandbox housing attack targets (Kali/Ubuntu) to completely mitigate lateral blast radius during active malware detonation labs.
* **The Security Monitoring Heart (VLAN 70):** Deployment of an enterprise open-source Wazuh SIEM / XDR system aggregating live security logs and host telemetry straight from my endpoints.

---
*Note: To review the legacy, unsegmented SOHO staging framework that this infrastructure scaled out from, see the `Legacy_SOHO_network_v1.png` source file in the repository directory archive above.*
