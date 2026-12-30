# Network Security: Configure Access Control

## Overview
This lab demonstrates how to implement **Access Control Lists (ACLs)** and device-level access control policies in Cisco Packet Tracer to restrict unauthorized traffic and enforce the **Principle of Least Privilege** across network segments.

## Lab Environment & Tools
* **Platform:** Cisco Packet Tracer
* **Technologies:** Cisco IOS CLI, Access Control Lists (ACLs), Traffic Filtering, Network Segmentation

## Objectives Completed
* **Access Policy Design:** Defined explicit permit and deny rules to control which hosts and subnets can communicate with sensitive internal resources.
* **ACL Configuration & Placement:** Created and applied ACL rules to the appropriate router interfaces and traffic directions (`in`/`out`) to drop unauthorized packets early.
* **Implicit Deny Enforcement:** Leveraged default-deny behavior so any traffic not explicitly permitted is automatically blocked.
* **Verification & Testing:** Validated permitted connections succeeded while unauthorized requests were blocked, confirming rule hit counts with `show access-lists`.

## Key Security Takeaways
* **Least Privilege:** Restricting host-to-host and subnet traffic limits lateral movement if an endpoint is compromised.
* **Rule Order Matters:** ACL entries are evaluated top-down; placing specific permit/deny statements before broad rules prevents unintended blocks or bypasses.

## Screenshots
* `screenshots/topology.png` — Network topology showing segmented subnets
* `screenshots/acl-config.png` — CLI output of configured access control rules
* `screenshots/verification.png` — Output of `show access-lists` showing matched packet counts
