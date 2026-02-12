> [!ABSTRACT] Team Onboarding & Technical Documentation This file contains the curated documentation and tutorials required to implement the Blue Team defenses and Red Team attacks discussed in this project. Focus on the **Raspberry Pi** specific instructions where noted.

## 1. Blue Team: Defensive Implementation

### **A. Mosquitto & SSL/TLS Encryption**

Implementing Layer 7 security is our highest priority to prevent packet sniffing.

- **The Concept:**
    
- **Practical:**
    
- **Key Command to Learn:** `openssl` for generating Certificate Authorities (CA) and Server/Client certificates.
    

### **B. Snort IDS Rule Writing**

- **Documentation:**
    
- **Tutorial:**
    
- **Focus:** Learn the `content`, `sid`, and `threshold` keywords to prevent false positives on the RPi.
    

### **C. Docker Resource Management**

Crucial for running Cowrie without crashing the system.

- **Guide:** [cowrie setup with docker](https://youtu.be/kvQLeaj2DGI?si=6BGQ7WYJrgckmIXZ)
---
## 2. Red Team: Offensive Methodology

### **A. MITM & ARP Spoofing**

- **Tool Documentation:**
    
- **Theory:**
    

### **B. Wireless Jamming & Deauthentication**

- **Tool:**
    
- **Hardware:**
---
## 3. Raspberry Pi Performance Optimization

Since our hardware is a bottleneck, these resources are **mandatory reading** for the team members handling the server setup.

- **ZRAM Setup:**
    
- **Headless Linux:**
    
- **Logging:**
---
