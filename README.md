# Enterprise-SOC--Network-Security-Monitoring-Lab
An isolated Hyper-V cybersecurity home lab featuring Security Onion 3.3.0, Kali Linux 2026.2, and Windows 11 Pro for network security monitoring (NSM), Zeek telemetry analysis, and SOC investigation workflows.
# Hyper-V Security Onion SOC Home Lab

An isolated, enterprise-style cybersecurity home lab built on **Windows 11 Hyper-V** featuring **Security Onion 3.3.0**, **Kali Linux 2026.2**, and a **Windows 11 Pro** endpoint. This project documents the progressive build, network segmentation, port mirroring configuration, controlled reconnaissance, and Zeek telemetry investigation inside a dedicated **CyberLab** virtual network.

---

## Lab Objectives

This lab was engineered to build practical, entry-level SOC Analyst and Network Security Monitoring (NSM) skills in a safe, controlled environment:
* Design an isolated virtual network segmented from host/internet traffic.
* Deploy a production-style standalone Security Onion 3.3.0 monitoring platform.
* Configure Windows 11 and Kali Linux endpoints for controlled testing.
* Implement Hyper-V port mirroring to capture inter-VM traffic.
* Perform basic network reconnaissance and analyze resulting Zeek telemetry in the Security Onion Hunt interface.
* Document troubleshooting steps and real-world SOC visibility concepts.

---

## Architecture & IP Addressing

| Component | Role | Network Switch | IP Address | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 11 Pro Host** | Hyper-V Hypervisor | Physical Network | Host DHCP | ~32 GB RAM, Intel Core, ~402 GB available storage |
| **CyberLab Switch** | Isolated Lab Network | Private Virtual Switch | `10.10.10.0/24` | No host/internet access; internal traffic only |
| **Security Onion 3.3.0** | SOC / NSM Platform | Default Switch (`eth0`) + CyberLab (`eth1`) | `192.168.131.113` (Mgmt) | `eth1` in promiscuous mode (no IP assigned) |
| **Victim-Windows11** | Target Endpoint | CyberLab | `10.10.10.20/24` | No default gateway (isolated subnet) |
| **attacker-kali** | Attacker / Test VM | CyberLab | `10.10.10.30/24` | No default gateway (isolated subnet) |

---

## Progressive Step-by-Step Walkthrough

### Stage 1 — Hyper-V & CyberLab Network Foundation
1. Enabled **Hyper-V** on the Windows 11 Pro host.
2. Created a **Private** Hyper-V virtual switch named **`CyberLab`**.
   * *Security Rationale:* A Private switch isolates lab traffic from both the physical LAN and the host operating system, preventing accidental exposure of reconnaissance or attack traffic.

---

### Stage 2 — Security Onion 3.3.0 Standalone Deployment
1. Created the Security Onion VM in Hyper-V using `securityonion-3.3.0-20260911.iso`:
   * **Compute & Storage:** 4 vCPUs, ~150 GB virtual disk.
   * **Management Interface (`eth0`):** Connected to **Default Switch** (DHCP: `192.168.131.113`).
   * **Monitoring Interface (`eth1`):** Connected to **CyberLab** (unaddressed monitoring interface).
2. Completed a **Standalone Production** installation with **SOC telemetry enabled**.
3. Accessed the SOC web dashboard from the host browser at `https://192.168.131.113` (bypassing the expected local self-signed certificate warning) and created the SOC administrator account.

#### SOC Baseline Verification
Before generating any test traffic, the **Alerts** dashboard was reviewed to establish a clean baseline (`0` alerts over the last 24 hours). In a real SOC, establishing a baseline allows analysts to distinguish normal environment conditions from newly triggered detections.

![Security Onion 3.3.0 Alerts Dashboard Baseline](images/images01-security-onion-baseline.png)

---

### Stage 3 — Victim Endpoint Deployment (`victim-windows11`)
1. Provisioned a Generation 2 VM in Hyper-V named **`victim-windows11`** with **4 GB RAM**, **~64 GB virtual disk**, and **Virtual TPM 2.0** enabled to satisfy Windows 11 requirements.
2. Connected exclusively to the **`CyberLab`** switch, installed Windows 11 Pro, disabled unnecessary optional telemetry/location features, and created the local `VictimUser` account.
3. Observed an initial `169.254.x.x` APIPA address via `ipconfig`, confirming that CyberLab intentionally lacks a DHCP server.
4. Assigned a static IPv4 configuration in Windows Settings:
   * **IP Address:** `10.10.10.20`
   * **Subnet Mask:** `255.255.255.0`
   * **Default Gateway:** *Blank*

![Windows 11 Ethernet Settings with Static IP 10.10.10.20](images/images02-windows11-network-settings.png)

5. Verified the network configuration and local TCP/IP stack in PowerShell using `ipconfig` and `ping 10.10.10.20`.

![Windows PowerShell ipconfig and ping verification](images/images03-windows11-ipconfig-ping.png)

6. Enabled ICMP/File and Printer Sharing rules from an Administrator Command Prompt so the endpoint would respond to connectivity checks from Kali:
   ```cmd
   netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes

7. **Endpoint Telemetry Baseline:** Confirmed via Windows Event Viewer that the victim generates baseline Security events, including:
   * **Event ID 4624** (Successful Logon)
   * **Event ID 4672** (Special Privileges Assigned to New Logon)
   * **Event ID 5379** (Credential Manager Read Operations)

---

### Stage 4 — Attacker/Test VM Deployment (`attacker-kali`)
1. Provisioned a Generation 2 VM in Hyper-V named **`attacker-kali`** with **4 GB dynamic memory**, **~64 GB virtual disk**, and a single adapter on **`CyberLab`**.
2. Resolved Secure Boot configuration issues during installation and installed **Kali Linux 2026.2** with the **XFCE** desktop and default security tools.
3. Configured a static IPv4 address (`10.10.10.30/24`) on `eth0` with no default gateway.
4. Verified Layer 3 connectivity to the Windows 11 victim:

    ping -c 4 10.10.10.20

   *Result:* 4 packets transmitted, 4 received, **0% packet loss**.

---

### Stage 5 — Hyper-V Port Mirroring & Monitoring Validation
1. Verified on Security Onion that `eth1` (bound inside `bond0`) was **UP** with **PROMISC** enabled.
2. Configured **Hyper-V Port Mirroring** via PowerShell on the Windows host and enabled MAC address spoofing on Security Onion's CyberLab adapter:

    # Set Kali and Windows 11 Victim as mirroring sources
    Set-VMNetworkAdapter -VMName "attacker-kali" -PortMirroring Source
    Set-VMNetworkAdapter -VMName "victim-windows11" -PortMirroring Source

    # Set Security Onion CyberLab adapter as mirroring destination
    Get-VMNetworkAdapter -VMName "Security Onion" |
      Where-Object {$_.SwitchName -eq "CyberLab"} |
      Set-VMNetworkAdapter -PortMirroring Destination

   Verified via the `PortMirroringMode` property.
3. Validated raw packet capture on Security Onion's monitoring interface:

    sudo tcpdump -ni eth1

   *Observation:* Successfully captured background Windows NetBIOS broadcast traffic (`10.10.10.20` → `10.10.10.255`, UDP/138).

---

### Stage 6 — Controlled Activity & SOC Hunt Investigation
1. **ARP Verification:** Sent controlled ARP requests from Kali (`sudo arping -I eth0 10.10.10.20`) and confirmed Security Onion observed them on `eth1`.
2. **Nmap Reconnaissance:** Executed a TCP SYN scan against the victim:

    sudo nmap -sS 10.10.10.20

   *Open Ports Identified:*
   * `TCP 135` — MS-RPC
   * `TCP 139` — NetBIOS-SSN
   * `TCP 445` — Microsoft-DS / SMB
3. **Security Onion Hunt Investigation:**
   * Searched for `10.10.10.20` over the **Last 24 hours** → returned **29 events**.
   * Expanding a record showed `zeek.conn` telemetry: Source `10.10.10.20:138` → Destination `10.10.10.255:138` (UDP), identified as normal Windows NetBIOS broadcast traffic.
   * Expanding the timeframe to **Last 7 days** returned **56 events**, confirming active Zeek telemetry collection.

---

## Key SOC Lesson Learned

> **Network connectivity and network visibility are not the same thing.**

Although Kali successfully communicated with Windows 11 and discovered open ports (`135`, `139`, `445`), Security Onion did not display the expected Kali-to-Windows unicast connection inside Hunt—even while actively recording ARP and Windows broadcast (`zeek.conn`) traffic. Troubleshooting full unicast visibility across Hyper-V port mirroring highlights a core real-world SOC challenge: validating sensor placement and tap/SPAN coverage before assuming the absence of alerts means the absence of activity.

---

## Skills Demonstrated

* **Virtualization & Segmentation:** Hyper-V (Gen 2 VMs, dynamic memory, vTPM 2.0, Private virtual switches, port mirroring)
* **Networking:** IPv4 subnetting, static addressing, APIPA troubleshooting, ICMP, ARP, UDP/TCP, Windows Firewall (`netsh`)
* **Linux & Security Tooling:** Kali Linux 2026.2, `ip addr`, `ip route`, `ping`, `arping`, `tcpdump`, `nmap`
* **SOC & NSM Operations:** Security Onion 3.3.0 deployment, baseline establishment, Zeek (`zeek.conn`) analysis, Hunt queries, Windows Security Event IDs (`4624`, `4672`, `5379`)

---

## Roadmap / Next Steps

* Resolve full Hyper-V unicast traffic visibility into Security Onion.
* Ingest Windows Event Logs into Security Onion for centralized endpoint telemetry.
* Simulate and investigate failed-logon / brute-force attempts and suspicious process activity.
* Tune Suricata alerts, map detections to **MITRE ATT&CK**, and draft mock SOC incident-response reports.
