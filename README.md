<div align="center">

# 🌐 Cisco Packet Tracer Network

### Four LANs connected through routers, a multilayer switch and WAN links — designed, addressed and ping-tested

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Computer-Networking-125C40?style=for-the-badge)
![IPv4](https://img.shields.io/badge/IPv4-LAN_%2F_WAN-C9962C?style=for-the-badge)

![Network topology preview](assets/preview.gif)

▶️ **[Watch the preview video](assets/preview.mp4)**

</div>

---

## 📌 About the Project

This lab builds a complete routed network in **Cisco Packet Tracer**. Four separate LANs, each with its own switch and PCs, connect through four routers. The routers link to each other over WAN connections and also connect up to a **multilayer switch (3560-24PS)** with a hub, demonstrating how small office networks join into one larger network.

Every device is addressed by hand, and connectivity between PCs in different LANs is verified with successful ICMP ping tests.

## ✨ What Is Inside

- **4 routers** (1841) — Router0, Router1, Router2, Router3
- **4 access switches** (2960-24TT), one per LAN
- **1 multilayer switch** (3560-24PS) and **1 hub**
- **8 PCs** — two in every LAN
- **4 LAN subnets** with static IP addressing
- **3 router-to-router WAN links**
- **ICMP ping testing** across LANs, all successful

## 🗺️ Network Topology

![Complete network topology](assets/screenshots/01-network-topology.png)

*Four LANs (192.168.1.0 – 192.168.4.0) joined by routers, WAN links and a multilayer switch.*

## 🌐 IP Addressing

| LAN | Network | Router Gateway | PCs |
|---|---|---|---|
| LAN 1 | 192.168.1.0/24 | 192.168.1.1 | PC0 (.2), PC1 (.3) |
| LAN 2 | 192.168.2.0/24 | 192.168.2.1 | PC2 (.2), PC3 (.3) |
| LAN 3 | 192.168.3.0/24 | 192.168.3.1 | PC4 (.2), PC5 (.3) |
| LAN 4 | 192.168.4.0/24 | 192.168.4.1 | PC6 (.2), PC7 (.3) |

### WAN Links Between Routers

| Link | Addresses |
|---|---|
| Router0 ↔ Router1 | 11.0.0.2 ↔ 11.0.0.3 |
| Router1 ↔ Router2 | 12.0.0.2 ↔ 12.0.0.3 |
| Router2 ↔ Router3 | 13.0.0.2 ↔ 13.0.0.3 |

## 🧪 Connectivity Testing

Ping tests were run between PCs in different LANs (for example PC0 → PC2, PC0 → PC6 and PC5 → PC6). Every ICMP test in the PDU list returned **Successful**, proving that traffic crosses routers and WAN links correctly.

![Successful ping tests](assets/screenshots/02-connectivity-testing.png)

*Packet Tracer simulation with successful ICMP results between different LANs.*

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Topology design and simulation |
| IPv4 Addressing | LAN and WAN device addressing |
| Routers and Switches | Inter-network and local connectivity |
| Ping (ICMP) | End-to-end connectivity testing |

## 📁 Files Included

| File | Description |
|---|---|
| `LAB 1 41015.pkt` | Packet Tracer project with the complete topology |
| `INFORMATION SECURITY LAB 1.docx` | Lab report document with topology and testing screenshots |
| `assets/` | Preview GIF/video and screenshots used in this README |

## 🚀 How to Open and Run

1. Install **Cisco Packet Tracer**.
2. Clone or download this repository.
3. Open `LAB 1 41015.pkt`.
4. Click a PC, open **Command Prompt**, and `ping` a PC in another LAN (for example `ping 192.168.4.2` from PC0).
5. Switch to **Simulation mode** to watch packets move across routers.

## 📚 What I Learned

LAN/WAN design, static IP addressing, router and switch roles, multilayer switching, and verifying a network with ping tests.

---

<div align="center">

**Author:** Mudassir Ghazi (41015) · [@marwat-12](https://github.com/marwat-12)

⭐ *If you find this project useful, consider giving it a star!*

</div>
