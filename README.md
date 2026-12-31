# Home SOC Lab

A mini security operations center built on my own machine: a Wazuh SIEM watching an isolated lab network while I simulate attacks against my own target VM and write detection rules for each one.

**Status:** Week 1 of a 3-week build (Dec 26, 2026 – Jan 15, 2027) — lab setup in progress.

## Goal

Practice the core SOC analyst loop end to end: generate telemetry, detect malicious activity, tune the alert, and document what happened — instead of only studying it in theory.

## Architecture (planned)

| Component | Role | Specs |
|---|---|---|
| Host | Windows, 32 GB+ RAM, VirtualBox | — |
| Kali Linux VM | Attacker machine (lab use only) | 4 GB RAM, 2 vCPU |
| Target VM (Ubuntu + DVWA in Docker) | Intentionally vulnerable target | 2 GB RAM |
| Wazuh VM (Ubuntu) | SIEM: manager, indexer, dashboard | 8 GB RAM, 4 vCPU |

All VMs run locally on an isolated lab network. DVWA is bound to localhost / the lab network only and is never exposed to my home LAN or the internet.

## Safety rules

- Attacks only against my own VMs and DVWA — nothing on my home network, nothing online.
- Default passwords changed on every VM before use.
- Snapshots before experiments, so a broken lab is a quick restore, not a rebuild.

## Attack → detection map

Filled in as each attack is run and its alert is verified. Screenshots go in `screenshots/`.

| # | Attack (lab only) | Tool | Expected detection | Alert fired? | Screenshot |
|---|---|---|---|---|---|
| 1 | Port scan | nmap | Wazuh recon / scan rules | ⬜ | |
| 2 | SSH brute force | Hydra | Repeated authentication failures | ⬜ | |
| 3 | SQL injection | DVWA (manual) | Web attack rules | ⬜ | |
| 4 | Cross-site scripting | DVWA (manual) | Web attack rules | ⬜ | |

## Progress log

One line per day — what got built, what broke, what's next.

- **2026-12-27 (Day 1):** Kali VM installed and booting in VirtualBox, default password changed, NAT working, host-only lab network created. Lab interface and repo carried to Day 2.
- **2026-12-28 (Day 2):** Repo live with README. Kali pinned to 192.168.56.30, updated, and snapshotted (clean-install); the blocker was VirtualBox Adapter 2 set to "Not attached." Ubuntu Server 24.04 target installed with OpenSSH, pinned to 192.168.56.20, updated, and snapshotted. Next: Wazuh VM + DVWA.
- **2026-12-29 (Day 3):** Built the Wazuh VM (Ubuntu Server 24.04, 8 GB RAM, 4 vCPU, 80 GB dynamic disk), pinned it to 192.168.56.10, and installed Wazuh 5.0 all-in-one with the lab IP in the manager certificate (`-as 192.168.56.10`) so agent enrollment tokens can be issued for that address. Dashboard login verified from Kali; Windows browsers are blocked by antivirus TLS/OCSP scanning, so that access path still needs fixing. Snapshots: `pre-wazuh`, `wazuh-installed`. Next: enroll the target agent + DVWA.
  - **2026-12-30 (Day 4):** Rotated the Wazuh admin password, enrolled the Ubuntu target as a Wazuh agent (token enrollment via dashboard wizard, install command pasted over SSH from Kali so it was never hand-typed), and deployed DVWA in Docker bound only to the lab address 192.168.56.20. First detection verified: failed SSH logins from Kali showed up in Threat Hunting as "Failed authentication attempt" alerts from agent target, screenshotted. Target snapshotted as agent-dvwa. Next: forward DVWA web logs to the agent, then SQLi/XSS attacks.
    - **2026-12-31 (Day 5, light day):** Forwarded DVWA web logs to the Wazuh agent: recreated the DVWA container with a bind mount (/var/log/dvwa on the host = Apache's log folder in the container, port still bound only to 192.168.56.20), added a localfile block to the agent config (log_format apache, location /var/log/dvwa/access.log), and restarted the agent. Verified fresh requests landing in access.log on the host and the agent reporting cleanly in the dashboard; benign page loads produced no web alert, as expected. Target snapshotted as dvwa-logs-forwarding. Next: web attack detection tests.

## What I learned

_(Updated as the lab comes together — tuning notes, false positives, and what I'd do differently.)_

## Next steps

- [x] Kali VM boots, password changed
- [x] Kali pinned to 192.168.56.30, updates + snapshot taken
- [x] Target VM installed, pinned to 192.168.56.20, snapshot taken
- [x] DVWA reachable inside the lab only
- [x] Wazuh installed, dashboard login verified
- [x] Agents connected, logs flowing
- [ ] First port scan + brute force detected and screenshotted
- [ ] 3–5 detection rules written/tuned
- [ ] Architecture diagram + final write-up
