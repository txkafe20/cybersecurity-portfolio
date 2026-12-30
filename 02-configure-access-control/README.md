# Lab 2: Enterprise Network Security & Monitoring (Cisco Packet Tracer)

## Overview
In this project, I used Cisco Packet Tracer to configure and test layered network security controls on a simulated enterprise network. The lab focused on visibility (NetFlow and Syslog), authentication/accounting (AAA), perimeter segmentation (Zone-Based Policy Firewalls), and traffic filtering (IPv6 ACLs).

## Objective
- Gain visibility into network traffic patterns and device events using centralized monitoring.
- Enforce authentication, authorization, and accounting controls on network infrastructure.
- Segment network traffic into security zones with stateful firewall inspection.
- Restrict unauthorized IPv6 traffic using Access Control Lists (ACLs).

## Tools & Environment
- **Simulator:** Cisco Packet Tracer
- **Protocols & Controls:** NetFlow, Syslog, AAA Accounting, Zone-Based Policy Firewall (ZPF), IPv6 ACLs

## Key Configurations & Tasks

### 1. Traffic Visibility with NetFlow
- Enabled **NetFlow** on router interfaces to capture metadata about traffic flows (source/destination IP, ports, protocol, and volume).
- Configured flow export to a collector so an analyst can spot unusual traffic spikes or unexpected communications.

### 2. Centralized Logging with Syslog
- Configured network devices to forward log messages to a central **Syslog** server.
- Verified that system events and configuration changes were recorded in one place, making incident review faster and more reliable.

### 3. AAA Accounting
- Configured **AAA (Authentication, Authorization, and Accounting)** settings to track administrative access and command usage on network devices.
- Practiced how accountability supports auditing and troubleshooting in multi-user environments.

### 4. Zone-Based Policy Firewall (ZPF)
- Defined security zones (such as internal vs. external interfaces) and assigned router interfaces to the appropriate zones.
- Built class maps and policy maps to inspect outbound traffic and allow legitimate return traffic while blocking unsolicited inbound connections.

### 5. IPv6 Access Control Lists (ACLs)
- Created and applied **IPv6 ACLs** to filter traffic at the interface level.
- Tested allowed vs. denied connections to verify the rules behaved as intended without breaking required connectivity.

## What I Learned
- **Defense in depth:** Relying on a single control isn't enough—combining ZPF, ACLs, AAA, Syslog, and NetFlow gives both prevention and visibility.
- **Visibility enables detection:** You can't investigate what you aren't logging. Syslog tells you *what happened on the device*, and NetFlow tells you *who talked to whom on the network*.
- **Testing rules is essential:** Always verify both what should be **blocked** and what should still be **allowed** after applying an ACL or firewall policy.

## Screenshots

### Network Topology Overview
![Packet Tracer Topology](./screenshots/01-topology.png)

### NetFlow & Syslog Verification
![Syslog and NetFlow](./screenshots/02-syslog-netflow.png)

### Zone-Based Firewall / IPv6 ACL Verification
![ZPF and ACL Verification](./screenshots/03-zpf-acl-verification.png)
