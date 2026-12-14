#!/usr/bin/env bash
set -euo pipefail

# ==============================================================================
# MLIMA COLLEGE CAMPUS NETWORK (MODULE 3.3.1) — GIT & GITHUB REPO BUILDER
# ==============================================================================
# Purpose:
#   Creates a complete, sanitized Git repository structure for the Mlima College
#   Campus Network (including Core Switch, VLAN 10/20/30/40/99 Access Switches,
#   Firewall, Campus Router MLIMA-R1, ISP Router placeholder/template, Part D
#   Lab D / VLAN 50 change, IPAM/DNS, baselines, change logs, and audit records),
#   commits baselines FIRST (per C3), records git diffs for later changes, and
#   optionally pushes to GitHub.
#
# Notes:
#   - Note on shared URL: The external link (https://share.gemini.google/wCaxhDpX6PyG...)
#     is truncated in the prompt, so an ISP Router template (`configs/isp-router.cfg`)
#     is included with clear placeholders for you to paste your exact ISP router
#     commands before running or committing updates.
#   - Secrets policy (C6): No real passwords, keys, or SNMP community strings are
#     hardcoded; only <PLACEHOLDER> values are used.
# ==============================================================================

REPO_DIR="${1:-mlima-campus-network-3.3.1}"
GITHUB_REMOTE="${2:-}"

echo "[*] Initializing repository directory: ${REPO_DIR}"
mkdir -p "${REPO_DIR}"/{baselines,configs,changes/chg-001-vlan10-move,changes/chg-002-labd-vlan50,changes/chg-003-fw-restore,audit,ipam,docs}
cd "${REPO_DIR}"

# ------------------------------------------------------------------------------
# 1. .gitignore & README.md
# ------------------------------------------------------------------------------
cat << 'EOF' > .gitignore
*.swp
*.swo
*~
.DS_Store
Thumbs.db
secrets.local.env
*.pem
*.key
EOF

cat << 'EOF' > README.md
# Mlima College Campus Network Infrastructure Repository (3.3.1)

This repository tracks device configurations, golden baselines, Git diffs, IPAM/DNS records,
change management records (RFC, CAB minutes, MOP, rollback, post-implementation reviews),
and drift audit reports for **Mlima College**.

## Repository Layout
- `baselines/` — Golden baseline configurations committed first (per C3).
- `configs/` — Device configurations (Core Switch, VLAN 10/20/30/40/99 Access Switches, Firewall, MLIMA-R1 Router, and ISP Router).
- `changes/` — Standard, Normal (Part D Lab D / VLAN 50), and Emergency change records and before/after diffs.
- `ipam/` — Subnet calculations, VLAN addressing, DHCP scopes, static reservations, and DNS records (A, PTR, CNAME).
- `audit/` — Part D5 drift audit findings and remediation records.
- `docs/` — Secrets policy (C6), performance baseline notes (C5), and CM vs. Change Management comparison (C8).

## Secrets Notice (C6)
No real passwords, private keys, or SNMP community strings are stored in this repository.
All secrets use `<PLACEHOLDER>` tokens and are kept in an authorized secrets store.
EOF

# ------------------------------------------------------------------------------
# 2. GOLDEN BASELINES (COMMITTED FIRST PER REQUIREMENT C3)
# ------------------------------------------------------------------------------
cat << 'EOF' > baselines/access-switch-golden-baseline.cfg
! Mlima College — Golden Configuration Baseline for Access-Switch Role (C2)
! Replace <PLACEHOLDER> tokens in an authorized secrets store; never commit real secrets.
enable
configure terminal
hostname <ACCESS_SWITCH_HOSTNAME>

! Standard Campus VLANs
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 50
 name LabD
vlan 99
 name Management
exit

! Management SVI (VLAN 99: 10.10.99.0/27)
interface Vlan99
 description Management SVI
 ip address <MGMT_IP_10_10_99_X> 255.255.255.224
 no shutdown
exit

! Uplink Trunk Port Standard
interface FastEthernet0/1
 description Trunk to MLIMA-CR Core Switch
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

! Unused / Parking Port Hardening Standard
interface range FastEthernet0/10 - 24
 description Unused Port - Administratively Shutdown
 switchport mode access
 switchport access vlan 99
 shutdown
exit

! Management & Security Placeholders (C6)
ip domain-name mlima.ac.tz
crypto key generate rsa modulus 2048
username <ADMIN_USER_PLACEHOLDER> privilege 15 secret <ENABLE_SECRET_PLACEHOLDER>
enable secret <ENABLE_SECRET_PLACEHOLDER>
line vty 0 15
 transport input ssh
 login local
exit
ntp server 10.10.30.2
logging host 10.10.30.2
snmp-server community <SNMP_RO_PLACEHOLDER> RO

end
copy running-config startup-config
EOF

cat << 'EOF' > baselines/core-switch-baseline.cfg
enable
configure terminal

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit

interface Vlan10
 ip address 10.10.10.1 255.255.255.192
 no shutdown
exit

interface Vlan20
 ip address 10.10.20.1 255.255.254.0
 no shutdown
exit

interface Vlan30
 ip address 10.10.30.1 255.255.255.240
 no shutdown
exit

interface Vlan40
 ip address 10.10.40.1 255.255.254.0
 no shutdown
exit

interface Vlan99
 ip address 10.10.99.1 255.255.255.224
 no shutdown
exit

interface FastEthernet0/1
 no switchport
 ip address 172.16.0.1 255.255.255.252
 no shutdown
exit

interface range FastEthernet0/4 - 7
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

ip routing
ip route 0.0.0.0 0.0.0.0 172.16.0.2

end
copy running-config startup-config
EOF

# ------------------------------------------------------------------------------
# 3. DEVICE CONFIGURATIONS (CORE, VLAN SWITCHES, FIREWALL, MLIMA-R1, ISP ROUTER)
# ------------------------------------------------------------------------------
cp baselines/core-switch-baseline.cfg configs/core-switch.cfg

cat << 'EOF' > configs/switch-vlan40-wifi.cfg
enable
configure terminal

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
exit

interface range FastEthernet0/2 - 9
 switchport mode access
 switchport access vlan 40
exit

end
copy running-config startup-config
EOF

cat << 'EOF' > configs/switch-vlan20-students.cfg
enable
configure terminal

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

interface range FastEthernet0/2 - 5
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit

end
copy running-config startup-config
EOF

cat << 'EOF' > configs/switch-vlan10-admin.cfg
enable
configure terminal

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

interface range FastEthernet0/2 - 5
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit

end
copy running-config startup-config
EOF

cat << 'EOF' > configs/switch-vlan30-servers.cfg
enable
configure terminal

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit

end
copy running-config startup-config
EOF

cat << 'EOF' > configs/firewall.cfg
configure terminal

interface GigabitEthernet1/1
 no nameif
 no ip address
 shutdown
exit

interface GigabitEthernet1/2
 no nameif
 no ip address
 shutdown
exit

interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 172.16.0.6 255.255.255.252
 no shutdown
exit

interface GigabitEthernet1/2
 nameif inside
 security-level 100
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

route inside 10.10.10.0 255.255.255.192 192.168.1.2 1
route inside 10.10.20.0 255.255.254.0 192.168.1.2 1
route inside 10.10.30.0 255.255.255.240 192.168.1.2 1
route inside 10.10.40.0 255.255.254.0 192.168.1.2 1
route inside 10.10.99.0 255.255.255.224 192.168.1.2 1

end
write memory
EOF

cat << 'EOF' > configs/router-mlima-r1.cfg
enable
configure terminal
hostname MLIMA-R1

interface GigabitEthernet0/0
 description Link to Firewall outside Gi1/1
 ip address 172.16.0.5 255.255.255.252
 no shutdown
exit

ip route 192.168.1.0 255.255.255.0 172.16.0.6
ip route 10.10.10.0 255.255.255.192 172.16.0.6
ip route 10.10.20.0 255.255.254.0 172.16.0.6
ip route 10.10.30.0 255.255.255.240 172.16.0.6
ip route 10.10.40.0 255.255.254.0 172.16.0.6
ip route 10.10.99.0 255.255.255.224 172.16.0.6

end
copy running-config startup-config
EOF

cat << 'EOF' > configs/isp-router.cfg
! ISP Router Configuration Placeholder
! Note: The shared link in the prompt was truncated; paste your exact ISP router
! configuration below, update any return routes/NAT/WAN handoff details, and run
! `git add configs/isp-router.cfg && git commit -m "Add ISP router configuration"`
enable
configure terminal
hostname ISP-ROUTER

! Example WAN / Campus Handoff Interface Placeholder
! interface GigabitEthernet0/0
!  description Campus Edge Link to MLIMA-R1
!  ip address <ISP_WAN_IP_PLACEHOLDER> <ISP_WAN_MASK_PLACEHOLDER>
!  no shutdown
! exit

end
copy running-config startup-config
EOF

# ------------------------------------------------------------------------------
# 4. IPAM, DNS, POLICY DOCS & CHANGE / AUDIT RECORDS
# ------------------------------------------------------------------------------
cat << 'EOF' > ipam/ipam-and-dns.md
# Mlima College IPAM, Subnet Calculations & DNS Records (C4)

## Point-to-Point /30 & Inside Link Math
- `/30` prefix: `32 - 30 = 2` host bits -> `2^2 = 4` total IPs, `4 - 2 = 2` usable hosts, mask `255.255.255.252` (`256 - 4 = 252`).
- **Link A (Router MLIMA-R1 Gi0/0 <-> Firewall Gi1/1 outside):** `172.16.0.4/30` (Network `.4`, R1 `.5`, FW outside `.6`, Broadcast `.7`).
- **Link B Reference (/30):** `172.16.0.0/30` (Network `.0`, Core Fa0/1 `.1`, FW inside ref `.2`, Broadcast `.3`).
- **Firewall Inside Segment (`192.168.1.0/24`):** `32 - 24 = 8` host bits -> `256` total IPs, `254` usable hosts (`.1` to `.254`), Firewall inside `192.168.1.1/24`, inside static routes pointing to `192.168.1.2`.

## VLAN Subnets & DNS Records
| VLAN / Subnet | Mask / CIDR | Host Bits | Total / Usable | Network ID | Gateway | Usable Range | Broadcast | DHCP Scope | Static Reservations | DNS (A / PTR / CNAME) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VLAN 10 Admin | `10.10.10.0/26` (`255.255.255.192`) | 6 | 64 / 62 | `10.10.10.0` | `10.10.10.1` | `.1 – .62` | `10.10.10.63` | `.20 – .50` | `.2–.3` PCs, `.10` Printer, `.11` Phone | `admin-pc1.mlima.ac.tz` -> `10.10.10.2` / PTR / CNAME `print.mlima.ac.tz` |
| VLAN 20 Students | `10.10.20.0/23` (`255.255.254.0`) | 9 | 512 / 510 | `10.10.20.0` | `10.10.20.1` | `10.10.20.1 – 10.10.21.254` | `10.10.21.255` | `10.10.20.10 – 10.10.21.200` | `.20.2–.5` Lab PCs | `lab-a-pc1.mlima.ac.tz` -> `10.10.20.2` / PTR / CNAME `labs.mlima.ac.tz` |
| VLAN 30 Servers | `10.10.30.0/28` (`255.255.255.240`) | 4 | 16 / 14 | `10.10.30.0` | `10.10.30.1` | `.1 – .14` | `10.10.30.15` | Static only | `.2` DHCP/DNS, `.3` File Server | `ns1.mlima.ac.tz` -> `10.10.30.2`, `files.mlima.ac.tz` -> `10.10.30.3` / PTR / CNAME `portal.mlima.ac.tz` |
| VLAN 40 Wi-Fi | `10.10.40.0/23` (`255.255.254.0`) | 9 | 512 / 510 | `10.10.40.0` | `10.10.40.1` | `10.10.40.1 – 10.10.41.254` | `10.10.41.255` | `10.10.40.20 – 10.10.41.240` | `.40.2–.9` AP-01..08 | `ap01.mlima.ac.tz` -> `10.10.40.2` / PTR / CNAME `wifi.mlima.ac.tz` |
| VLAN 99 Mgmt | `10.10.99.0/27` (`255.255.255.224`) | 5 | 32 / 30 | `10.10.99.0` | `10.10.99.1` | `.1 – .30` | `10.10.99.31` | Static only | `.2` Core, `.3–.6` SW, `.7` FW, `.8` R1 | `core.mlima.ac.tz` -> `10.10.99.2` / PTR / CNAME `gw.mlima.ac.tz` |
| VLAN 50 Lab D (Part D) | `10.10.50.0/27` (`255.255.255.224`) | 5 | 32 / 30 | `10.10.50.0` | `10.10.50.1` | `.1 – .30` | `10.10.50.31` | `.10 – .28` | `.2–.21` 20 Lab D PCs | `lab-d-pc1.mlima.ac.tz` -> `10.10.50.2` / PTR / CNAME `labd.mlima.ac.tz` |
EOF

cat << 'EOF' > docs/operations-notes-c5-c6-c8.md
# C5 Performance Baseline, C6 Secrets Policy & C8 Change Log / Comparison

## C5 — Performance Baseline
- Core switch normal CPU load: ~15–25% routine, <45% peak class transition.
- Trunk / uplink utilization: <30–40% normal steady-state within 100 Mbps ISP circuit constraints.
- Interface error/CRC counters: Zero sustained packet drops or CRC errors.

## C6 — Secrets Management
- All passwords, enable secrets, SSH keys, and SNMP community strings reside in the restricted secrets store using `<PLACEHOLDER>` tokens in documentation and Git.

## C8 — Change Log & Configuration Management vs. Change Management
- `CHG-2026-001` (Standard): Move one staff PC port into VLAN 10.
- `CHG-2026-002` (Normal — Part D): Open Computer Lab D on first floor of Teaching Block with 20 PCs, new 24-port switch, and VLAN 50 (`10.10.50.0/27`).
- `CHG-2026-003` (Emergency): Restore firewall service after Monday morning configuration loss and conduct emergency review.

Configuration management tracks and versions exact device configurations, baselines, and diffs (e.g., VLAN 50 SVI and trunk allowed-VLAN updates), while change management governs authorization, RFC, CAB approval, MOP execution, rollback thresholds, and post-implementation review.
EOF

cat << 'EOF' > changes/chg-002-labd-vlan50/rfc-cab-mop.md
# Part D (D1–D4) — Change Record CHG-2026-002: Computer Lab D (VLAN 50)

- **Classification:** Normal Change (D1 / C7)
- **Scope:** Teaching Block 1st Floor (IDF-TB-1), new 24-port switch (`SW-LABD-50`), 20 student PCs, VLAN 50 (`10.10.50.0/27`, GW `10.10.50.1`).
- **CAB Decision (D2):** Approved by CAB chaired by Change Manager after verifying subnet non-overlap and 60-minute rollback threshold.
- **Verification & Rollback (D3):** Verified VLAN 50 SVI, trunk allowed VLANs (`10,20,30,40,50,99`), portfast access ports `Fa0/2-21`, and end-to-end reachability; saved `startup-config`.
- **Record Revisions (D4):** Updated drawings, inventory, patch schedule, IDF-TB-1 room/rack layouts, switch configs/baselines, IPAM/DNS, and Git repository.
EOF

cat << 'EOF' > audit/d5-drift-audit-report.md
# Part D5 — Drift Audit Report

- **Audit Scope:** Peer-swapped Packet Tracer topology compared against golden baselines, topology drawings, neighbour tables, and IPAM.
- **Findings & Remediation:** Any unauthorized VLAN change or unrecorded static route is logged with device, interface/route, expected vs. observed state, and corrective action via formal change record and baseline sync.
EOF

# ------------------------------------------------------------------------------
# 5. GIT INITIALIZATION: COMMIT BASELINES FIRST, THEN COMMIT LATER CHANGES & DIFFS
# ------------------------------------------------------------------------------
git init -b main
git config user.name "${GIT_AUTHOR_NAME:-Mlima Network Team}"
git config user.email "${GIT_AUTHOR_EMAIL:-netops@mlima.ac.tz}"

# Commit 1: Golden Baselines & Initial Configurations FIRST (per C3)
git add baselines/ configs/ ipam/ docs/
git commit -m "feat(baselines): commit golden baselines and initial campus configs (C3)"
git tag -a v1.0-baseline -m "Initial baseline commit for Mlima College network"

# Commit 2: Later Change — Part D Computer Lab D (VLAN 50)
cat << 'EOF' >> configs/core-switch.cfg

! Part D Change CHG-2026-002: Add VLAN 50 (Lab D)
configure terminal
vlan 50
 name LabD
exit
interface Vlan50
 description Lab D SVI
 ip address 10.10.50.1 255.255.255.224
 no shutdown
exit
interface range FastEthernet0/4 - 7
 switchport trunk allowed vlan 10,20,30,40,50,99
exit
end
copy running-config startup-config
EOF

cat << 'EOF' > configs/switch-labd-vlan50.cfg
enable
configure terminal
hostname SW-LABD-50

vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 50
 name LabD
vlan 99
 name Management
exit

interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,99
 no shutdown
exit

interface range FastEthernet0/2 - 21
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown
exit

end
copy running-config startup-config
EOF

git add configs/core-switch.cfg configs/switch-labd-vlan50.cfg changes/ audit/
git commit -m "feat(chg-002): add VLAN 50 Lab D switch and core SVI/trunk updates (D1-D4)"

# Save explicit git diff artifacts for easy inspection/submission
git diff v1.0-baseline HEAD > changes/chg-002-labd-vlan50/git-diff-from-baseline.patch
git add changes/chg-002-labd-vlan50/git-diff-from-baseline.patch
git commit -m "docs(diff): record git diff from baseline for CHG-2026-002"

if [ -n "${GITHUB_REMOTE}" ]; then
  git remote add origin "${GITHUB_REMOTE}"
  git push -u origin main --tags
  echo "[+] Pushed repository and tags to ${GITHUB_REMOTE}"
else
  echo "[+] Local Git repository created at: $(pwd)"
  echo "[*] Recent git log and diff summary:"
  git log --stat -n 3
fi
