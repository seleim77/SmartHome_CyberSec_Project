> [!IMPORTANT] Hardware Specification The efficacy of our security implementation depends on selecting hardware that supports advanced networking features (VLAN tagging, Monitor Mode) while remaining within the power and thermal envelopes of a typical IoT environment.

## 1. The Defensive Stack (Blue Team Hardware)

The server must handle concurrent processes: Home Assistant for automation, Snort for IDS, and Cowrie for deception.

### **A. Main Controller: Raspberry Pi 4 Model B (4GB/8GB)**

- **Technical Role:** Central Gateway and Docker Host.
    
- **Why:** The Quad-core Cortex-A72 provides enough "horsepower" for Deep Packet Inspection (DPI) if the ruleset is optimized.
    
- **Storage:** 64GB High-Endurance MicroSD (Sandisk Max Endurance) or a SATA SSD via USB 3.0. High I/O is required to prevent Snort from bottlenecking during high-traffic alerts.
    

### **B. Network Infrastructure: Managed Switch/VLAN Router**

- **Technical Role:** Layer 2/3 Isolation.
    
- **Requirement:** Must support **802.1Q tagging**.
    
- **Model Recommendation:** A router compatible with **OpenWrt** or **TP-Link TL-SG105E** managed switch.
    
- **Function:** Physically separating the "IoT Ghetto" from the "Management VLAN" so an L2 compromise doesn't lead to an L3 breach.
---
## 2. Offensive & Stress-Testing Hardware (Red Team)

To simulate professional attacks like jamming and MITM, specific RF chipsets are mandatory.

### **A. Targeted Jamming: ESP8266 Deauther**

- **Technical Spec:** Tensilica L106 32-bit MCU.
    
- **Purpose:** This is a dedicated hardware jammer. It exploits the 802.11 management frame vulnerability to send "Deauth" packets.
    
- **The Attack:** It targets the MAC address of your Smart Camera or Hub, knocking it offline without needing the Wi-Fi password.
### **B. Packet Injection: Alfa AWUS036ACM**

- **Technical Spec:** Mediatek MT7612U Chipset.
    
- **Purpose:** High-power Wi-Fi adapter for your Kali Linux machine.
    
- **Why:** Most laptop Wi-Fi cards cannot "Inject" packets. This card allows you to "speak" into the air to perform ARP Spoofing (Bettercap).
---
## 4. Solving the "Weak RPi" Performance Issue

Since the RPi has weak CPU/RAM, your report should highlight these three specific engineering optimizations:

1. **Headless Configuration:** We remove the Raspberry Pi OS Desktop (GUI) to free up **~400MB of RAM**.
    
2. **Log-Offloading (RSYSLOG):** Instead of the RPi writing heavy Snort logs to its slow SD card, it streams them over the network to  a **Laptop** for storage.
    
3. **Docker Resource Caps:** We use `mem_limit: 512m` in our `docker-compose.yml` for Cowrie. This prevents the honeypot from "eating" the RPi's RAM if an attacker tries to run a heavy script inside it.
---
