# Wazuh Homelab - SIEM & More

A home security lab built around the Wazuh SIEM, with a Windows endpoint, a Kali attacker, and an OPNsense firewall (planned, update to come) planned around it.

## Status

Work in progress. Last updated: 2026-12-10.

Each component is labeled:

- **Built**: installed and verified.
- **In progress**: partly done; details in the components table.
- **Planned**: not started.

The Wazuh stack is not running yet, so this repo does not claim any alerts or detections so far. Those will be added as they happen.

## Why I built this

During the CrowdStrike outage at a previous job, I helped our IT team get hundreds of computers back online. Seeing how one bad update could take down a whole company, and how much of the recovery came down to configuration and process, is what pushed me toward security and governance work.

I decided to build my homelab around Wazuh when I discovered just how much comes with Wazuh's open source product, as well as all the insights and control I could gain through OPNsense's open source product. The purpose was to learn how a SIEM and a firewall work together. It started with seeing a couple of trusted cybersecurity professionals online use these two technologies in their portfolio projects, and it rapidly evolved into the realization that Wazuh and OPNsense are widely used open-source tools for home networks and enterprise environments alike.

This excited me to start building, and led me to decide to acquire my first homelab-exclusive hardware to host OPNsense (hardware identified, purchase pending). This project directly connects with the role of SOC/security analyst or GRC analyst as I am learning the technical aspects of proper configurations, the consequences of improper configurations, and why governance over these systems is crucial to reducing risks and attack surface.

So far I have built the Ubuntu and Docker foundation and prepared the Wazuh deployment. The Windows endpoint, Kali attacks and OPNsense come next. Partway through, the October 2026 eMudhra certificate authority compromise gave me a real incident to respond to, which I wrote up under Lessons Learned. By the end, I want to be able to deploy and configure each piece, investigate an alert from start to finish, and see an attack from both the attacker's and the defender's side.

## Architecture

Solid lines are built or in progress. Dashed lines and dashed boxes are planned.

```mermaid
flowchart LR
    subgraph L1["Laptop 1 - VirtualBox"]
        subgraph U["Ubuntu 24.04 LTS VM"]
            subgraph D["Docker Engine - Wazuh 4.14.9 single node (in progress)"]
                M["Wazuh manager"]
                I["Wazuh indexer"]
                DB["Wazuh dashboard"]
            end
        end
        W["Windows VM<br/>Wazuh agent"]
        O["OPNsense VM<br/>firewall"]
    end

    subgraph L2["Laptop 2 - VirtualBox"]
        K["Kali Linux VM<br/>attacker"]
    end

    subgraph WAF["Stretch project - WAF lab"]
        C["Caddy + Coraza<br/>reverse proxy and WAF"]
        V["DVWA<br/>target web app"]
    end

    B["Browser on the laptop 1 host"] -->|HTTPS| DB
    DB --> M
    DB --> I
    M --> I

    W -.->|agent events| M
    K -.->|simulated attacks| O
    O -.->|allowed traffic| W
    O -.->|firewall logs| M
    K -.->|web attacks| C
    C -.-> V

    classDef planned stroke-dasharray: 5 5
    class W,O,C,V planned
```

## Components

| Component | Role | Platform | Status |
|---|---|---|---|
| Ubuntu 24.04 LTS (desktop) | Host for the Wazuh containers | VM on laptop 1 | Built |
| Docker Engine and Compose | Container runtime for Wazuh | Inside the Ubuntu VM | Built |
| Wazuh 4.14.9 (manager, indexer, dashboard) | SIEM: collects, analyzes and displays security events | Docker containers in the Ubuntu VM | In progress: repository cloned at the pinned tag and certificates generated; stack not started yet |
| Windows endpoint with Wazuh agent | Monitored endpoint | VM on laptop 1 | Planned |
| Kali Linux | Attacker machine | VM on laptop 2 | Built (VM ready; no attack scenarios run yet) |
| OPNsense | Firewall between the attacker and the lab | VM first, then dedicated hardware | Planned |
| OPNsense logs into Wazuh | Firewall events in the SIEM | OPNsense to Wazuh manager | Planned |
| Caddy + Coraza + DVWA | WAF lab: reverse proxy, WAF engine, vulnerable target app | To be decided | Planned (stretch) |

## Design decisions

- **Wazuh in Docker, not a native install:** to learn containers and keep the deployment portable to a future home server. The whole stack is defined in one compose file.
- **Docker from Docker's official signed apt repository:** chosen over the one-line convenience script for control over versions and upgrades, and so packages are verified against Docker's signing key.
- **Wazuh pinned to a release tag (v4.14.9):** the repository's default branch was a different major version than the documentation described. Cloning the documented tag keeps the files and the docs in sync.
- **Ubuntu for the SIEM host, Kali only for attacking:** Ubuntu is a general-purpose server and desktop OS; Kali is built for offensive testing.
- **Started at Wazuh's documented minimum resources (4 cores, 8 GB):** scale up only if the indexer runs short of memory, and record what the real minimum turns out to be.
- **The Windows endpoint stays a full VM with a native agent:** Wazuh's documentation says a containerized agent cannot monitor the host it runs on. Kali and OPNsense also run as full operating systems.
- **OPNsense over pfSense:** a colleague with a long-running homelab uses it, and I wanted to avoid switching later.
- **OPNsense as a VM first, then dedicated hardware:** a VM is enough to learn rules and logging. A dedicated box can run all the time and isolate the lab from the home network.
- **Attacker on a separate laptop:** frees resources on the main lab laptop and makes attacks come from a different physical machine, like a real outside source.
- **Bridged networking for now:** lets the agent reach the manager and lets the host browser reach the dashboard. Isolation is planned once the firewall is on dedicated hardware.
- **VM snapshots before risky steps:** a known-good restore point before Docker, before the full system update, and before deploying Wazuh.

## Build log

| Date | What I did | Proof |
|---|---|---|
| 2026-01-31 | Imported official pre-built Kali Linux 2025.4 VirtualBox image on laptop 2 (for PascalCTF 2026) | [Screenshot](https://github.com/user-attachments/assets/ee7a9937-e715-40e5-9cc3-275fc21cb9f3) | |
| 2026-10-05 | Installed the Ubuntu 24.04 desktop VM (third attempt), installed Guest Additions manually, and mitigated an intermittent black screen at login | Private Notes |
| 2026-10-05 | Installed Docker Engine from Docker's signed repository; verified with the service status, a `hello-world` container and `docker compose version`; took a snapshot | [Screenshot](https://github.com/user-attachments/assets/b82a55ba-8daf-4349-b7c1-2e20dcf2e77c) |
| 2026-10-26 | Responded to the eMudhra certificate authority compromise: updated the system trust store (the affected root was removed), applied 103 pending updates including Docker Engine 29.9.2, confirmed the kernel pin held after reboot, and took a snapshot | [Screenshot](https://github.com/user-attachments/assets/c6f3cb8e-552b-40dd-8d20-f119389e342d) |
| 2026-10-26 | Cloned the Wazuh Docker repository at tag v4.14.9, confirmed the pin with `git tag --points-at HEAD` | [Screenshot](https://github.com/user-attachments/assets/d789eb5e-a345-4dad-8991-3c99d42b93fe) |
| 2026-10-26 | Generated the Wazuh certificates and confirmed with `openssl` that the root CA is self-signed (subject and issuer match), valid for 10 years | Private Notes |

## Detections and investigations

<!-- Add one row per scenario: what you ran, which Wazuh alert or rule fired, what you found, and a link to the write-up. -->

| Scenario | Alert or rule | What I found | Write-up |
|---|---|---|---|
|None yet | N/A | N/A | No detections yet. The Wazuh stack is not running; this section will be filled in once the Windows agent and Kali scenarios are live.|

## Lessons learned and troubleshooting

**Ubuntu install crashed twice.**
The unattended install failed when VirtualBox Guest Additions ran in the middle of setup (the post-install script returned an error), and a second attempt crashed in the graphical installer. The install worked once Guest Additions was left unchecked. I then installed it manually after first boot: build tools and kernel headers first, then the Guest Additions installer from the mounted disc.

**Intermittent black screen after login.**
The desktop sometimes went black after login, while the system underneath kept running. The mitigation was changing the VM graphics controller, switching the login session from Wayland to Xorg, and pinning a specific kernel version as the boot default. I keep a boot tally: 10 of 12 boots were good as of 2026-10-26. The VirtualBox log shows the guest stalling for several seconds before a black screen, but the root cause is still unknown. A VM reset recovers it.

**Outdated install instructions.**
Some Docker steps I was given came from older guidance. I switched to the current official documentation and checked every command against it. I also learned that `docker --version` only proves the client is installed; checking the service status and running a test container proves the engine works.

**Version mismatch between the repo and the docs.**
The Wazuh Docker repository's default branch was on a different major version than the documentation. I cloned the documented release tag and verified it, so the files match the guide.

**Certificate authority compromise during the build.**
In October 2026, private keys for eight eMudhra intermediate certificate authorities were found to be recoverable. Before downloading code or container images, I:

- updated the system trust store (the affected root was removed),
- upgraded Docker to a release whose Go runtime rejects the revoked intermediates,
- checked that Wazuh's own certificates are self-signed and do not depend on any public CA.

One item is still open: the certificate generator container downloads a helper script at runtime using its own trust store, which I have not checked yet.

**Host drive full.**
A VM install failed with a disk-full error because the host drive was nearly out of space. I freed space before continuing and now check host disk space before creating or growing VM disks.

**Slower virtualization mode.**
The VirtualBox log showed it running in a Hyper-V compatibility mode, because Windows security features on the host hold the hardware virtualization extensions. I chose to keep the host security settings as they are and accept slower VM performance.

## Skills practiced

Only skills shown by the parts that are built so far:

- Building and maintaining VMs in VirtualBox, including snapshots and rollback planning
- Linux administration: apt package management, reviewing and applying updates, GRUB kernel pinning, display server configuration
- Troubleshooting from logs: system journal, VirtualBox logs, installer logs
- Installing and verifying Docker Engine from a signed package repository
- Supply-chain hygiene: signed repositories, pinned release versions, checking a project's version against its documentation
- Responding to a published vulnerability: identifying which trust stores were affected, patching, and verifying the fix
- Basic PKI: inspecting certificates with `openssl` and confirming a self-signed root CA
- Documenting decisions and problems as I go

## Roadmap

- [x] Build the Ubuntu VM for Wazuh
- [x] Install and verify Docker Engine
- [x] Patch the system and trust store after the eMudhra CA compromise
- [x] Clone Wazuh at the pinned release tag
- [x] Generate Wazuh certificates
- [ ] Start the Wazuh stack and confirm all three containers stay up
- [ ] Log into the dashboard from the host browser
- [ ] Change the default Wazuh passwords
- [ ] Record memory use at the documented minimum and adjust if needed
- [ ] Give the Wazuh manager a stable address
- [ ] Build the Windows VM and enroll the Wazuh agent
- [ ] Test File Integrity Monitoring on the Windows endpoint
- [ ] Run low-impact attack scenarios from Kali and write up what Wazuh shows
- [ ] Build the OPNsense VM and write basic firewall rules
- [ ] Send OPNsense firewall logs to Wazuh
- [ ] Move OPNsense to dedicated hardware and isolate the lab from the home network
- [ ] Check the certificate generator's trust store, or regenerate the certificates after reviewing the script
- [ ] Stretch: build the Caddy + Coraza WAF lab with DVWA as the target

---
