# 🛡️ Security Monitoring Homelab: VirtualBox & Wazuh SIEM

A self-hosted Security Operations Center (SOC) homelab built in **Oracle VirtualBox** using **Wazuh SIEM**. 

I built this environment as a hands-on practice sandbox to sharpen my blue-team skills—specifically log collection, endpoint telemetry, alert triage, and incident investigation—and documented the setup below as a beginner-friendly guide for anyone looking to build their own practice lab.

---

## 🎯 Practice Objectives
* **Safe Isolation:** Build a contained virtual network where attack simulations cannot affect my host machine or home Wi-Fi.
* **SIEM Deployment:** Practice installing, configuring, and managing an open-source SIEM (Wazuh) from scratch.
* **Endpoint Visibility:** Collect and analyze real-time host telemetry (Windows Event Logs / Sysmon / Linux auth logs).
* **Detection & Triage:** Simulate common reconnaissance and brute-force attacks from Kali Linux and trace how they map to MITRE ATT&CK techniques.

---

## 🏗️ Lab Architecture

All virtual machines run inside a dedicated VirtualBox **NAT Network** (`10.10.10.0/24`). This lets the machines talk to each other privately and download updates from the internet while staying isolated from the local LAN.

| VM Role | Operating System | Static IP | vCPUs | RAM | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wazuh SIEM Server** | Ubuntu Server 24.04 LTS | `10.10.10.10` | 4 | 8 GB | Collects logs, indexes events, and hosts the web dashboard |
| **Monitored Endpoint** | Windows 10/11 or Ubuntu | `10.10.10.20` | 2 | 4 GB | Target workstation running the Wazuh Agent (+ Sysmon) |
| **Attack Simulator** | Kali Linux | `10.10.10.30` | 2 | 2 GB | Runs controlled scans and login tests to generate alerts |
<img width="1344" height="756" alt="Topology" src="https://github.com/user-attachments/assets/919d2e96-dd69-4adc-bc7d-9cadbf8e469a" />

---

## 🚀 Beginner's Step-by-Step Setup Guide

### Step 1: Create an Isolated VirtualBox Network
1. Open **Oracle VirtualBox** and navigate to **File > Tools > Network Manager**.
2. Open the **NAT Networks** tab and click **Create** (name it `SocLabNet`).
3. Set the **IPv4 Prefix** to `10.10.10.0/24` and make sure **Enable DHCP** is checked.
4. For every VM you create below, open its **Settings > Network**, change **Attached to** to `NAT Network`, and pick `SocLabNet`.
<img width="1344" height="756" alt="Step1 VM creation" src="https://github.com/user-attachments/assets/dc579a47-c472-438f-9dd1-7e839d5c2e35" />


---

### Step 2: Deploy the Wazuh SIEM Server
1. Create a new VM with **Ubuntu Server 24.04 LTS** (`4 vCPUs`, `8 GB RAM`, `50 GB Disk`) and install **OpenSSH Server** during setup.
2. Assign a static IP (`10.10.10.10`) so your endpoints always know where to send logs.
3. Update the system and run the official Wazuh All-in-One installer:
   ```bash
   sudo apt update && sudo apt upgrade -y
   curl -sO [https://packages.wazuh.com/4.14/wazuh-install.sh](https://packages.wazuh.com/4.14/wazuh-install.sh) && sudo bash ./wazuh-install.sh -a
   ```
4. Save the `admin` password printed at the end of the installation, then open `https://10.10.10.10` in your browser to access the dashboard.
<img width="1344" height="756" alt="wazuh dashboard" src="https://github.com/user-attachments/assets/65f1fa9a-2c32-42f0-a3f6-922625f96096" />


---

### Step 3: Set Up the Monitored Endpoint & Wazuh Agent
1. Spin up a **Windows 10/11** or **Ubuntu Desktop** VM (`10.10.10.20`) on `SocLabNet`. *(Optional for Windows: Install **Sysmon** to capture detailed process and network events).*
2. In the Wazuh Web Dashboard, go to **Endpoints > Deploy new agent**.
3. Choose your endpoint's OS, enter `10.10.10.10` as the server address, and run the generated install command on the endpoint as Administrator/root.
4. Start the agent service (`NET START WazuhSvc` on Windows or `sudo systemctl enable --now wazuh-agent` on Linux).
<img width="1344" height="756" alt="active endpoint" src="https://github.com/user-attachments/assets/06e6900c-41dd-4041-a118-881e635f02c5" />

---

### Step 4: Add Kali Linux & Take Clean Snapshots
1. Import the pre-built **Kali Linux VirtualBox image** (`10.10.10.30`) and attach it to `SocLabNet`.
2. **Important Practice Habit:** Before running any tests, shut down or pause your VMs and click **Snapshots > Take** (`Clean_Baseline`) in VirtualBox. This lets you roll back the entire lab in seconds if anything breaks.
<img width="1344" height="756" alt="step 4 - kali snaps" src="https://github.com/user-attachments/assets/d7b97f3e-e276-43fc-bd6b-2ec2c645d78a" />

---

## 🧪 Practice Scenarios (Testing Detections)

Once all three VMs were online and snapshotted, I ran two basic simulations from Kali Linux (`10.10.10.30`) against the endpoint (`10.10.10.20`) to verify alert visibility:

### 1. Network Reconnaissance (`nmap`)
* **Command Run on Kali:** `nmap -sV -Pn 10.10.10.20`
* **What Happened:** Simulated an attacker scanning for open ports and running services.
* **Wazuh Observation:** Reviewed firewall/connection events and anomalous network probes under **Threat Hunting**.

<img width="1344" height="756" alt="nmap testing" src="https://github.com/user-attachments/assets/9352415c-1073-4a82-b5f5-60250539fd68" />

### 2. Brute-Force Login Simulation (`hydra`)
* **Command Run on Kali:** `hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.20` *(or `rdp://10.10.10.20` on Windows)*
* **What Happened:** Generated rapid failed authentication attempts against the endpoint.
* **Wazuh Observation:** Triggered high-severity authentication failure alerts mapped to **MITRE ATT&CK T1110 (Brute Force)**.

<img width="1344" height="756" alt="bruteforce" src="https://github.com/user-attachments/assets/44cf2810-1785-4028-a51f-1294f1193772" />

---

## 📝 Lessons Learned & Next Steps
* **Resource Sizing:** The Wazuh Indexer needs at least 8 GB of RAM allocated to the server VM to run smoothly without dropping services.
* **Snapshots Save Time:** Taking a baseline snapshot immediately after agent enrollment made resetting after noisy tests effortless.
* **Next Practice Goals:**
  * Add custom detection rules in `/var/ossec/etc/rules/local_rules.xml`.
  * Configure Wazuh Active Response to automatically block the attacker IP after 5 failed logins.
