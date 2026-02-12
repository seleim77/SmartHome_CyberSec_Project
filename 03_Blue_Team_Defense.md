> [!ABSTRACT] Defensive Strategy: Defense-in-Depth Our Blue Team approach focuses on multi-layered protection. Because we are operating on a resource-constrained **Raspberry Pi**, we prioritize **Performance-Tuned Security**. This ensures that the overhead of encryption and monitoring does not cause latency in critical smart home automations.

## 1. Defensive Methodology

We implement a **Hardened Gateway** model:

1. **Prevention:** Network-level isolation and encrypted tunnels.
    
2. **Detection:** Signature-based monitoring (Snort).
    
3. **Deception:** Redirecting malicious actors to isolated "sandboxes" (Cowrie).
---
## 2. Core Defensive Tools
### **Tool: Snort (Network Intrusion Detection System)**

- **Technical Role:** Analyzing packets at the Network and Transport layers (L3/L4) to detect anomalies like port scanning or SYN floods.
    
- **Method:** We use **Passive Mode** to monitor traffic from the IoT VLAN without sitting "in-line," which saves CPU cycles.
    
- **Custom Rule Example (Protecting MQTT):**
	```bash
	# Detect more than 20 connection attempts to MQTT (1883) from a single IP in 60s
alert tcp any any -> $MQTT_BROKER 1883 (msg:"Potential MQTT Brute Force"; detection_filter:track by_src, count 20, seconds 60; sid:1000001; rev:1;)
	```
### **Tool: Mosquitto with TLS (Layer 7 Hardening)**

- **Technical Role:** Replacing unencrypted MQTT with **MQTTS** (Port 8883).
    
- **Method:** Implementing **X.509 Certificate Authentication**. Each ESP32 must present a certificate signed by our internal CA (Certificate Authority).
    
- **Impact:** Neutralizes "Sniffing" attacks. Even if Bettercap intercepts the data, it remains encrypted with AES-256.
    

### **Tool: Cowrie Honeypot (Active Deception)**

- **Technical Role:** Emulating a vulnerable SSH/Telnet server to trap attackers.
    
- **Method:** Running in a **Docker Container** with restricted resources.
    
- **Impact:** Provides early warning of an intruder. If the Honeypot logs an IP, that IP is automatically blacklisted at the firewall level.
---
## 3. Addressing Raspberry Pi Resource Constraints

> [!CAUTION] The Hardware Challenge Running a Full Stack (Home Assistant + Snort + Cowrie + Mosquitto) on a Raspberry Pi can lead to **RAM exhaustion** and **CPU thermal throttling**.

#### Solutions for Weak Hardware:
#### **A. Swap File Optimization**

Since the RPi has limited RAM, we increase the Swap File size on the SD card/SSD to prevent "Out of Memory" (OOM) crashes.
- **Command**: `sudo nvim /etc/dphys-swapfile` (Increase `CONF_SWAPSIZE` to 2048).
#### **B. Docker Resource Limiting**

We use **Docker Compose** to hard-cap how much RAM the Honeypot and IDS can use. This ensures the "Smart Home" logic always has priority.
```YAML
services:
  cowrie:
    image: cowrie/cowrie
    deploy:
      resources:
        limits:
          cpus: '0.50'   # Max 50% of one core
          memory: 256M   # Max 256MB RAM
```
#### **C. Offloading Logging (Remote Syslog)**

Writing logs to the SD card is slow and kills the card's lifespan.

- **Solution:** Configure Snort and Cowrie to send logs to a **Remote Syslog Server** (like your Fedora laptop) or use a **Zram** (compressed RAM drive) for temporary log storage.
#### **D. Snort Performance Tuning**

Instead of using the full "Community Rule Set," we disable unnecessary rules (like those for old Windows versions) and only enable rules relevant to **Linux, IoT, and MQTT**. This reduces Snort's memory footprint by up to 60%.

---
