> [!ABSTRACT] Architectural Overview This document outlines the mapping of the **TCP/IP stack** onto the **OSI Reference Model** specifically for a constrained IoT environment. Our security posture relies on **Encapsulation Analysis**: inspecting data units (Frames, Packets, Segments) to identify vulnerabilities at each transition point.

---
#### 1.Protocol Data Units (PDU) & IoT Mappin
The project handles data across the following layers. Understanding the PDU at each level is critical for **Deep Packet Inspection (DPI)** using tools like Snort. 

---
#### 2.Technical layer Analysis
##### 🛡️ Layer 2: Data Link (The Ethernet/Wi-Fi Domain)
- **Protocol:** IEEE 802.11.
- **Technical Risk:** **ARP Cache Poisoning**. Since ARP (Address Resolution Protocol) is stateless, the ESP32 will accept unsolicited ARP replies. An attacker can map the Gateway’s IP to their own MAC address.\
- **Project Impact:** This is where we demonstrate **Man-in-the-Middle (MITM)** attacks. We will analyze the **Ethernet Frame header** to show how the Destination MAC is altered.

##### 🌐 Layer 3: Network (The Routing Domain) 
- **Protocol:** IPv4 / Routing Tables.
- **Technical Defense:** **VLAN Tagging (802.1Q)**.
- **Implementation:** We will use a managed gateway to "tag" traffic from the IoT SSID. This adds a 4-byte header to the Ethernet frame, allowing the router to logically isolate the IoT subnet from the Management subnet.
- **Supervisor Note:** This prevents **Lateral Movement**—even if L2 is compromised, the attacker cannot cross the L3 boundary without an explicit firewall rule.

##### 📦 Layer 4: Transport (The Reliability Domain)
- **Protocols:** **TCP** (Transmission Control Protocol) vs. **UDP** (User Datagram Protocol).
- **MQTT Interaction:** MQTT relies on the **TCP Three-Way Handshake** (SYN, SYN-ACK, ACK).
- **Security Insight:** We will monitor for **SYN Flooding**—a Denial of Service (DoS) attack where the attacker sends many SYN packets but never completes the handshake, exhausting the ESP32’s limited memory resources.

##### 🔐 Layer 7: Applications ( The Semantic Domain)
- We move from port 1883 (Plaintext) to **8883 (MQTTS)**. This involves a **TLS Handshake** where the ESP32 validates the Broker's certificate (X.509).
- **Data Integrity:** We use JSON objects for the payload.
-  _Example:_ `{"sensor": "motion", "value": 1, "timestamp": 1700000000}`
--- 
#### 3. The Encapsulation process (Data Life-Cycle)
To demonstrate technical mastery, we follow a single "Motion Detected" signal from the sensor to the dashboard:

1. **L7:** MQTT generates a `PUBLISH` message.
    
2. **L6:** TLS encrypts the message (if configured).
    
3. **L4:** TCP adds Source/Destination ports (e.g., 54321 -> 1883).
    
4. **L3:** IP adds Source/Destination IP addresses (e.g., 192.168.20.5 -> 192.168.20.1).
    
5. **L2:** Wi-Fi adds MAC addresses and checks the VLAN tag.
    
6. **L1:** The radio modulates the bits and transmits.
  
---
#### 4.Security Observability & Deep Packet Inspection (DPI)
observability is categorized into **Traffic Analysis**, **Signature Detection**, and **Deception Telemetry**. We leverage specific Linux-based utilities to monitor the integrity of the OSI stack.
##### 🛡️ Layer 2 & 3: Network Intrusion & Traffic Analysis
##### **A. Snort (Industry-Standard IDS/IPS)**

- **Technical Role:** Snort operates at the Network and Transport layers, performing **Deep Packet Inspection (DPI)** by comparing network traffic against a library of pre-defined and custom rules.
    
- **Observation Depth:** It analyzes IP headers (L3) and TCP/UDP/ICMP headers (L4). In "NIDS mode," it captures traffic from a **mirror port** or **Network Tap** to analyze patterns without interrupting flow.
    
- **Implementation:** We deploy Snort to monitor the IoT VLAN. It is configured with three primary modes:
    
    - **Sniffer Mode:** Reading packets off the wire and displaying them in the console.
        
    - **Packet Logger Mode:** Logging packets to disk for forensic analysis.
        
    - **NIDS Mode:** Real-time analysis of traffic against our custom IoT security rules.
        
- **Key Detection Metrics:**
    
    - **ICMP Flooding:** Detecting unusually high ICMP Echo Request rates, indicating a "Ping of Death" or basic DoS attempt.
        
    - **Port Scan Detection:** Snort’s `sfPortscan` preprocessor identifies rapid connection attempts across multiple ports, signaling a reconnaissance phase (Nmap).
        
    - **Custom IoT Rules:** We can write specific Snort rules to flag unauthorized MQTT traffic (e.g., detecting if a device from the IoT VLAN tries to access the Management VLAN via SSH).
---
##### 🔍 Layer 4 & 7: Protocol Analysis & Data Integrity

##### **B. Wireshark / TShark (The Packet Microscope)**

- **Technical Role:** Capturing and dissecting raw PDUs for post-mortem analysis.
    
- **Observation Depth:** Full stack analysis from L2 (Ethernet) to L7 (Application).
    
- **Key Detection Metrics:**
    
    - **Entropy Analysis:** Using Wireshark to measure the "randomness" of the payload. If the payload has high entropy, it confirms that **TLS 1.3 encryption** is active. If we see ASCII strings like `{"cmd": "unlock"}`, we have a **Security Failure (Plaintext Leak)** at Layer 7.
        
    - **TCP Retransmission Spikes:** Monitoring for high retransmission rates, which indicate either physical interference (L1) or a Layer 4 DoS attack attempting to saturate the ESP32’s connection table.

##### **C. Mosquitto_sub / Pub (Protocol Verification)**

- **Technical Role:** Validating the MQTT logic and ACL (Access Control List) enforcement.
    
- **Key Detection Metrics:**
    
    - **Unauthorized Topic Access:** Attempting to subscribe to `#` (wildcard) from an unauthenticated node to see if the Broker leaks data from other VLANs.
        
    - **Ghost Messages:** Detecting if "Command" messages are being injected into the stream without a corresponding legitimate "Session" (indicating a Replay Attack).
---
##### 🪤 Layer 7: Behavioral Logging (Active Deception)

##### **D. Cowrie (SSH/Telnet Honeypot)**

- **Technical Role:** Capturing the "Human" element of an attack by providing a fake, vulnerable environment.
    
- **Observation Depth:** Focused entirely on the **Application Layer**.
    
- **Key Detection Metrics:**
    
    - **Command Logging:** Cowrie captures every keystroke an attacker types. This provides **Threat Intelligence**—we can see if the attacker is trying to download a Mirai-style malware binary or just looking for config files.
        
    - **Credential Harvesting:** It logs every username/password combination attempted. We can use this to update our **Snort rules** or Firewall **Blacklist** to block those IPs automatically.
---
