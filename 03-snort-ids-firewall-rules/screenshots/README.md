# Screenshots Checklist — Snort IDS & Firewall Rules

Upload your screenshots directly into this folder using the exact filenames below so they automatically appear in the lab write-up:

1. `01-snort-alert.png`
   - **What to capture:** Terminal showing `tail -f /var/log/snort/alert` with the `Malicious Server Hit!` alert.
2. `02-iptables-rule.png`
   - **What to capture:** Terminal showing `iptables -L -v` with your `DROP` rule listed under the `FORWARD` chain.
3. `03-wget-blocked.png`
   - **What to capture:** Terminal on `H5` showing the `wget` command timing out after the firewall rule was applied.

> **Privacy check:** The IP addresses (`209.165.x.x`) used in this write-up are documentation/lab addresses from the topology. Still double-check that no personal filenames, VM credentials, or host details appear in your screenshots.
