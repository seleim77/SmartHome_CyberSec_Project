> [!ABSTRACT] Project Goal To design and implement a secure Smart Home ecosystem that utilizes **Active Defense** mechanisms. Unlike traditional setups, this project demonstrates real-world vulnerabilities (Red Team) and implements enterprise-grade mitigations (Blue Team) including Network Segmentation, IDS, and Honeypots.

***

#### 1. Project Architecture 
this system is divided into three main zones that a compromise in one are does not affect the others.
```mermaid
graph TD
    subgraph External_World
        Internet((Internet))
    end

    subgraph Secure_Gateway
        Router{Main Router / Firewall}
        IDS[Snort IDS]
    end

    subgraph VLAN_10_Management
        Server[Raspberry Pi / Home Assistant]
        Honeypot[Cowrie SSH Trap]
    end

    subgraph VLAN_20_IoT_Devices
        ESP32_1[Smart Light]
        ESP32_2[Door Sensor]
    end

    subgraph Attack_Testing_Zone
        Kali[Attacker Laptop - Kali Linux]
    end

    Internet --- Router
    Router --- IDS
    Router --- Server
    Router --- ESP32_1
    Router --- ESP32_2
    Kali -.->|ARP Spoofing| Router
```
---

#### 2. Core Security Features

> [!SUCCESS] 1.Network Segmentation using **VLANs** to isolate insecure IoT devices from the main control server and personal data 

> [!INFO] 2.Active Deception (Honeypot) Deploying **cowrie** in a Docker container. it acts as a "fake" entry point to distract and log the actions of the unauthorized users 

> [!NOTE] 3.Real-time Monitoring (IDS) Implementing **snort** to watch network traffic for suspicious patterns (like port scanning or brute-force attacks).

---
#### 3.Threat Model(Attack & Defense Roadmap)

| phase            | OSI Layer | Attack (Red Team)           | Defense ( Blue Team)                   |
| ---------------- | --------- | --------------------------- | -------------------------------------- |
| **Connectivity** | Layer 2   | Wi-Fi Deauthentication      | Management Frame Protection / Watchdog |
| **Traffic**      | Layer 2   | ARP Spoofing (MITM)         | Static ARP / VLAN Isolation            |
| **Data**         | Layer 7   | Packet Sniffing (Plaintext) | TLS/SSL Encryption (MQTTS)             |
| **Access**       | Layer 7   | SSH Brute Force             | Honeypot Redirection & IP Banning      |

---
#### 4.Implementation Timeline
- [ ] **Week 1**: Network Environment Setup (VLANs & Linux Server config).
- [ ] **Week 2:** IoT Node Development (ESP32 sensors & MQTT setup).
- [ ] **Week 3:** Penetration Testing (Executing the Red Team attacks).
- [ ] **Week 4:** Hardening & Active Defense (Honeypot & IDS deployment).
- [ ] **Week 5:** Final Documentation & Supervisor Demo.
---
