# Cybersecurity-Task-4

# 🔐 Firewall Configuration and Testing on macOS

## 📌 Objective
Configure and test basic firewall rules on macOS using both GUI and command-line tools. Demonstrate how firewalls filter traffic by blocking and allowing specific ports.

---

## 🖥️ Environment
- **OS:** macOS Ventura (or later)
- **Firewall Tools:** 
  - macOS System Settings (GUI)
  - PF (Packet Filter)
- **Test Tools:** 
  - Telnet (`brew install telnet`)
  - SSH (built-in)

---

## ⚙️ Steps Performed

### ✅ GUI Firewall Setup
1. Enabled firewall via **System Settings → Network → Firewall**
2. Selected **“Block all incoming connections”** for testing
3. Verified Telnet connection to port 23 was blocked
4. Allowed SSH (port 22) to remain open
5. Reverted GUI settings to default

### 🧪 PF Firewall Configuration
1. Created custom PF rule file: `/etc/pf-blocktelnet.conf`
    ```pf
    block in proto tcp from any to any port 23
    pass in proto tcp from any to any port 22
    ```
2. Enabled PF and loaded rules:
    ```bash
    sudo pfctl -f /etc/pf-blocktelnet.conf
    sudo pfctl -e
    ```
3. Tested Telnet and SSH:
    ```bash
    telnet localhost 23   # Blocked
    ssh localhost          # Allowed
    ```
4. Reverted PF to default:
    ```bash
    sudo pfctl -f /etc/pf.conf
    ```

---

## 📸 Screenshots
- Firewall settings in System Preferences
- Terminal output of `pfctl -s rules`
- Telnet and SSH test results

---

## 🧠 Summary: How Firewalls Filter Traffic
Firewalls inspect network traffic and enforce rules based on:
- **Port numbers** (e.g., 23 for Telnet, 22 for SSH)
- **Protocol types** (TCP/UDP)
- **Direction** (inbound/outbound)

They help prevent unauthorized access and reduce attack surface by allowing only trusted traffic.

---

## 📁 Files Included
- `pf-blocktelnet.conf` – Custom PF rule file
- `screenshots/` – Folder containing test evidence

---

## 🚀 Author
**Gangadhar J**   
Hands-on cybersecurity enthusiast | SOC & cloud security projects

