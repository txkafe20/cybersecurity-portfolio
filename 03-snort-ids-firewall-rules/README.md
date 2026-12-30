# Lab 3: Snort IDS & Firewall Rules

## Overview
In this lab, I worked inside a virtualized Linux topology (Mininet) to detect simulated malicious traffic using **Snort IDS**, capture packets for inspection using **tcpdump**, and block the offending server using **iptables** firewall rules. This mirrors a core Tier 1 SOC Analyst workflow: **detect → verify → contain**.

## Objective
- Run Snort in IDS mode on a gateway/router node to monitor live lab traffic.
- Detect a simulated malware download attempt and inspect the resulting Snort alert.
- Capture packet traffic to a `.pcap` file for closer analysis.
- Apply a targeted `iptables` rule on the `FORWARD` chain to block traffic to the malicious destination.

## Tools & Environment
- **Lab Environment:** VirtualBox Linux VM (CSE-LABVM / CyberOps topology) with Mininet
- **IDS:** Snort
- **Packet Capture:** `tcpdump`
- **Firewall:** `iptables`

## Steps Taken

### 1. Topology & Monitoring Setup
- Launched the Mininet extended topology script (`cyberops_extended_topo_no_fw.py`).
- Opened shell windows for the router (`R1`) and internal/external hosts (`H5` and `H10`).
- Started Snort on `R1` (`start_snort.sh`) and started monitoring alerts in real time with:
  ```bash
  tail -f /var/log/snort/alert
  ```
- Started the simulated malicious HTTP server on `H10` listening on TCP port `6666` (`mal_server_start.sh`).

### 2. Traffic Capture & Alert Generation
- On `H5`, started a packet capture with `tcpdump` to save the download traffic:
  ```bash
  tcpdump -i H5-eth0 -w nimda.download.pcap
  ```
- Triggered the simulated malicious download from `H5` using `wget` against the test server on port `6666`:
  ```bash
  wget 209.165.202.133:6666/W32.Nimda.Amm.exe
  ```
- Confirmed Snort generated the alert **`Malicious Server Hit!`** (`1:1000003:0`) showing the traffic flow between `209.165.200.235:34484` and `209.165.202.133:6666`.

### 3. Containment with `iptables`
- Inspected the existing firewall chains (`INPUT`, `FORWARD`, `OUTPUT`) with `iptables -L -v`.
- Inserted a `DROP` rule into the `FORWARD` chain on `R1` to block traffic destined for the malicious server on TCP port `6666`:
  ```bash
  iptables -I FORWARD -p tcp -d 209.165.202.133 --dport 6666 -j DROP
  ```
- Re-ran the `wget` command from `H5` and confirmed the connection timed out, proving the firewall rule successfully blocked the traffic.

### 4. Cleanup
- Exited the Mininet CLI and cleaned up the virtual topology with `sudo mn -c`.

## What I Learned
- **IDS vs. Firewall:** Snort alerted me *after* the traffic passed through (detection), while `iptables` actively stopped it from going through again (prevention/containment).
- **Choosing the right chain:** Because traffic was passing *through* router `R1` between hosts `H5` and `H10`, the rule belonged in the `FORWARD` chain rather than `INPUT` or `OUTPUT`.
- **Evidence matters:** Capturing the `.pcap` with `tcpdump` preserves the raw traffic for further investigation.

## Screenshots

### Snort Alert Triggered
![Snort Malicious Server Hit Alert](./screenshots/01-snort-alert.png)

### iptables Rule Blocking Traffic
![iptables FORWARD DROP Rule](./screenshots/02-iptables-rule.png)

### Blocked Download Verification
![wget Timeout Verification](./screenshots/03-wget-blocked.png)
