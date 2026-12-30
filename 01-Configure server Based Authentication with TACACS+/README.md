# Identity & Access Management: Server-Based Authentication (TACACS+ & RADIUS)

## Overview
This lab demonstrates how to replace local, standalone router passwords with centralized **AAA (Authentication, Authorization, and Accounting)** using **TACACS+** and **RADIUS** servers in Cisco Packet Tracer. Centralizing access control improves visibility, simplifies credential management, and aligns with enterprise IAM practices.

## Lab Environment & Tools
* **Platform:** Cisco Packet Tracer
* **Technologies:** Cisco IOS CLI, AAA Framework, TACACS+, RADIUS, Local Fallback Authentication

## Objectives Completed
* **Centralized Authentication Server Setup:** Configured TACACS+ and RADIUS servers to validate administrative user credentials across network devices.
* **AAA Enablement & Method Lists:** Enabled AAA (`aaa new-model`) on routers and defined authentication method lists pointing to the remote server first, with local database fallback to prevent lockout if the server goes offline.
* **Console & VTY Access Enforcement:** Applied authentication policies to console and remote terminal (VTY/SSH) lines so every login attempt is verified against the central identity store.
* **Protocol Verification:** Tested login behavior with valid credentials, invalid credentials, and simulated server failover to confirm fallback authentication worked as designed.

## Key Security Takeaways
* **Centralized Identity Management:** Eliminates credential sprawl across individual devices and makes onboarding/offboarding faster and less error-prone.
* **High Availability:** Using local database fallback ensures administrators do not lose access to critical infrastructure during an authentication server outage.
* **TACACS+ vs. RADIUS:** Separates authentication/authorization and encrypts the entire packet payload in TACACS+ (ideal for device administration), while RADIUS encrypts only the password and combines authentication and authorization (commonly used for network access).

## Screenshots
*(Add 2–3 screenshots here after cropping out any course headers or grading banners)*
* (./screenshots/topology.png) — Network topology showing routers and AAA servers
* ### iptables Rule Blocking Traffic
![iptables FORWARD DROP Rule](./screenshots/aaa-config.png.png)
* (./screenshots/aaa-config.png) — CLI output showing `aaa new-model`, server definitions, and method lists
* `./screenshots/auth-test.png` — Successful remote login verification using centralized credentials
