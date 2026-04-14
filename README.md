# 🛡️ SOC Automation Project

A fully automated **Security Operations Center (SOC)** pipeline that detects threats in real time, enriches alerts using an LLM, and delivers structured incident reports directly to a Slack channel — all without manual intervention.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture & Workflow](#-architecture--workflow)
- [Prerequisites](#-prerequisites)
- [Environment Setup](#-environment-setup)
  - [1. VMware Workstation Pro](#1-vmware-workstation-pro)
  - [2. Windows 10 VM](#2-windows-10-vm)
  - [3. Splunk (Ubuntu Server)](#3-splunk-ubuntu-server)
  - [4. n8n (Ubuntu Server)](#4-n8n-ubuntu-server)
  - [5. Kali Linux VM](#5-kali-linux-vm)
- [Splunk Configuration](#-splunk-configuration)
- [n8n Automation Workflow](#-n8n-automation-workflow)
- [Slack Integration](#-slack-integration)
- [inputs.conf Reference](#-inputsconf-reference)
- [Snapshots & Recovery](#-snapshots--recovery)

---

## 🔍 Project Overview

This project simulates a real-world SOC environment inside a virtualized lab. It monitors a Windows 10 machine, ingests logs into Splunk SIEM, triggers automated alerts on suspicious activity (e.g., brute-force login attempts), and uses **n8n** as the automation engine to call **ChatGPT (OpenAI)** for AI-powered threat analysis. The final report is delivered to a **Slack** channel for analyst review.

---

## 🏗️ Architecture & Workflow

```
VMware Workstation Pro
        │
        ├── Windows 10 VM  ──(Splunk Universal Forwarder)──►  Splunk SIEM (Ubuntu Server)
        │                        <windows 10 vm ip>                  <splunk server ip>
        │                                                              │
        │                                                     Alert triggered (Webhook)
        │                                                              │
        ├── n8n (Ubuntu Server)  ◄──────────────────────────  Webhook received
        │    <n8n server ip>
        │         │
        │         ├──► OpenAI / ChatGPT  (LLM enrichment & analysis)
        │         │
        │         └──► Slack  (Structured incident report delivered)
        │
        └── Kali Linux VM  (Attack simulation)
```

**Flow Summary:**
1. Windows 10 VM generates event logs (Sysmon, Defender, PowerShell, Security, etc.)
2. Splunk Universal Forwarder ships logs to the Splunk SIEM server
3. Splunk alert fires on detection (e.g., EventCode 4625 – Failed Logon / Brute Force)
4. Alert triggers an n8n webhook
5. n8n sends the alert payload to ChatGPT for enrichment
6. A structured report (Summary, IOCs, Severity, Recommended Actions) is posted to Slack

---

## ✅ Prerequisites

### Hardware
- Laptop/PC with **minimum 12 GB RAM** (16 GB+ recommended)
- Stable internet connection

### Skills Required
- Basic computer usage
- Software download & installation
- PowerShell & Command Prompt basics

---

## 🖥️ Environment Setup

### 1. VMware Workstation Pro

1. Disconnect your VPN.
2. Go to [broadcom.com](https://www.broadcom.com) → Support Portal → Register & Login.
3. Navigate to **My Downloads** → **VMware Workstation Pro**.
4. Select **VMware Workstation Pro 17.0 for Windows** → version `17.6.4`.
5. Accept the terms and download the installer.

---

### 2. Windows 10 VM

**Download ISO:**
1. Search *Windows 10 ISO* on Google or go directly to:  
   `https://www.microsoft.com/en-us/software-download/windows10`
2. Click **Download** → *Create Windows 10 installation media* → Save as ISO.

**Install in VMware:**

| Setting | Value |
|---|---|
| Machine Name | `Windows 10 VM` |
| Firmware | UEFI |
| RAM | 4 GB |
| Network | NAT |
| Disk | 40 GB (NVMe) |

**Post-install steps:**
- Enable **Remote Desktop** (search `Remote Desktop Settings` in Start).
- Run `ipconfig` in CMD to note the VM IP (e.g., `<windows 10 vm ip>`).
- Connect via RDP from host: open *Remote Desktop Connection* → enter VM IP.
- Take a **VMware Snapshot** (`VM → Snapshot → Take Snapshot`).

---

### 3. Splunk (Ubuntu Server)

**Download Ubuntu Server:**
1. Go to [ubuntu.com](https://ubuntu.com) → Products → Ubuntu Server.
2. Download **Ubuntu Server 24.04.3 LTS**.

**Install in VMware:**

| Setting | Value |
|---|---|
| Machine Name | `Splunk VM` |
| RAM | 2 GB |
| Network | NAT |
| Disk | 20 GB (SCSI) |

**Ubuntu Setup:** English → Ubuntu Server → Enable OpenSSH → Reboot.

**Install Splunk via SSH:**

```bash
# SSH into the Splunk VM from host PowerShell
ssh <username>@<splunk server ip>

# Update system
sudo apt-get update && sudo apt-get upgrade -y

# Download Splunk .deb package
wget -O splunk-10.2.2-80b90d638de6.x86_64.rpm \
  https://download.splunk.com/products/splunk/releases/10.2.2/linux/splunk-10.2.2-80b90d638de6.x86_64.rpm

# Install Splunk
sudo dpkg -i splunk-10.2.2-80b90d638de6-linux-amd64.deb

# Start Splunk
cd /opt/splunk/bin
sudo -u splunk bash
./splunk start
# Set admin username and password (min 8 characters)

# Enable Splunk to start on boot
exit
sudo ./splunk enable boot-start -user splunk
```

**Configure Splunk Web UI** (`http://<splunk server ip>:8000`):

1. Go to **Settings → Forwarding & Receiving → Configure Receiving** → Add port `9997`.
2. Go to **Settings → Indexes → New Index** → Name it (e.g., `project-101`).
3. Go to **Apps → Find More Apps** → Install **Splunk Add-on for Microsoft Windows**.

**Install Splunk Universal Forwarder on Windows 10 VM:**

1. Download from `splunk.com` → Platform → Universal Forwarder → Windows 64-bit.
2. Copy installer to the Windows 10 VM via RDP.
3. During setup:
   - Select **On-premises Splunk Enterprise instance**
   - Receiving Indexer: `<splunk server ip>` : `9997`
4. Place `inputs.conf` in:  
   `C:\Program Files\SplunkUniversalForwarder\etc\system\local\`
5. Open **Services** (as Administrator) → Find **SplunkForwarder** → Log On tab → Set to **Local System Account** → Restart service.

> See the [inputs.conf Reference](#-inputsconf-reference) section below.

**Verify:** In Splunk Web, go to **Apps → Search & Reporting** and run:
```
index=project-101
```
Events should appear within a few minutes.

---

### 4. n8n (Ubuntu Server)

**Install in VMware:**

| Setting | Value |
|---|---|
| Machine Name | `n8n VM Server` |
| RAM | 2 GB |
| Network | NAT |
| Disk | 15 GB (SCSI) |

**Install Docker & n8n via SSH:**

```bash
ssh <username>@<n8n server ip>

# Fix apt sources if needed
sudo nano /etc/apt/sources.list.d/ubuntu.sources
# Remove "ir." prefix from mirror URL, save with Ctrl+X → Y → Enter

sudo apt-get update && sudo apt-get upgrade -y

# Install Docker
sudo apt install docker.io -y

# Install Docker Compose
sudo apt install docker-compose -y

# Create n8n directory and config
mkdir n8n-compose && cd n8n-compose
sudo nano docker-compose.yaml
```

**`docker-compose.yaml` contents:**

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=<n8n server ip>
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - N8N_SECURE_COOKIE=false
      - GENERIC_TIMEZONE=America/Toronto
    volumes:
      - ./n8n_data:/home/node/.n8n
```

```bash
# Pull and start n8n
sudo docker-compose pull
sudo docker-compose up -d

# Fix permissions
sudo chown -R 1000:1000 n8n_data/

# Restart
sudo docker-compose down
sudo docker-compose up -d
```

Access n8n at: `http://<n8n server ip>:5678`  
Register your account and proceed to the dashboard.

---

### 5. Kali Linux VM

1. Download Kali Linux VMware image from [kali.org](https://www.kali.org) → Downloads → Virtual Machine → VMware.
2. The downloaded file will be a `.7z` archive — extract it using **7-Zip**.
3. In VMware: **Create a New Virtual Machine → Custom (Advanced)** → Browse to the extracted `.vmx` file → It will auto-import.

> Kali Linux is used to simulate attacks (e.g., brute-force RDP login attempts) against the Windows 10 VM to generate security events in Splunk.

---

## ⚙️ Splunk Configuration

### Creating a Brute-Force Alert

1. Open Splunk Web → **New Search**.
2. Simulate failed logins: attempt RDP login to Windows 10 VM with wrong password 5+ times.
3. Run this search to confirm events:
   ```
   index=project-101 EventCode=4625
   | stats count by _time, ComputerName, user, src_ip
   ```
4. Save as **Alert**:
   - **Title:** `Test-Brute-Force`
   - **Alert Type:** Run on Cron Schedule → replace values with `*`
   - **Trigger Action:** Webhook → paste the n8n webhook POST URL

---

## 🔄 n8n Automation Workflow

1. **Webhook Node** — Set HTTP method to `POST`. Copy the webhook URL into Splunk alert.
2. **OpenAI Node** (Message a Model):
   - Model: `GPT-4.1-Mini`
   - System Prompt:  
     `Format output clearly – Return Findings in a structured format (Summary, IOC, Enrichment, Severity Assessment, Recommended Actions).`
   - User Message:  
     ```
     Alert: Brute-Force-Attack
     Alert Details: {{ JSON.stringify($json.body.result, null, 2) }}
     ```
   - Add your OpenAI API key via **Credentials** (get it from [platform.openai.com](https://platform.openai.com)).
3. **Slack Node** (Send a Message):
   - Connect webhook → OpenAI → Slack.
   - Channel: `#alerts`
   - Message: drag `content` output from OpenAI node.
   - Add Slack OAuth Token via **Credentials** (from your Slack App settings).

> **Pin** the webhook output in n8n for reliable downstream data passing.

---

## 💬 Slack Integration

1. Create a Slack workspace and a public channel (e.g., `#alerts`).
2. Create a Slack App → Generate **OAuth Token**.
3. Paste the OAuth token into n8n Slack credentials.
4. In your Slack channel: **Right-click → View Channel Details → Integrations → Add an App** → select your SOC project app.
5. Execute the n8n workflow — the AI-generated incident report will appear in the channel.

---

## 📄 inputs.conf Reference

Place this file at:  
`C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = <index name>
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational

[WinEventLog://Microsoft-Windows-Windows Defender/Operational]
index = <index name>
disabled = false
source = Microsoft-Windows-Windows Defender/Operational
blacklist = 1151,1150,2000,1002,1001,1000

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
index = <index name>
disabled = false
source = Microsoft-Windows-PowerShell/Operational
blacklist = 4100,4105,4106,40961,40962,53504

[WinEventLog://Application]
index = <index name>
disabled = false

[WinEventLog://Security]
index = <index name>
disabled = false

[WinEventLog://System]
index = <index name>
disabled = false

[WinEventLog://Microsoft-Windows-TerminalServicesLocalSessionManager/Operational]
index = <index name>
disabled = false
```

---

## 📸 Snapshots & Recovery

Take VMware snapshots after completing each major step to allow quick rollback:

```
VM Menu → Snapshot → Take Snapshot → Rename → OK
```

Recommended snapshot points:
- ✅ After Windows 10 VM setup
- ✅ After Splunk installation & configuration
- ✅ After n8n installation & Docker setup
- ✅ After full workflow is verified end-to-end

---

## 📜 License

This project is for educational and lab purposes only. Use responsibly within your own isolated virtual environment.
