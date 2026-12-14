# Mlima College Campus Network Operations (`mlima-campus-netops`)

Module 3.3.1 baseline (`v1.0-baseline`) and Computer Lab D / VLAN 50 change (`v2.0-labd`, `CHG-2026-002`) for Mlima College Campus.
Secrets policy: All passwords, keys, and SNMP strings use `<PLACEHOLDER>` tags instead of plaintext values.

## VLAN & Subnet Summary
* **VLAN 10 (Admin):** `10.10.10.0/26` (`255.255.255.192`) | Gateway: `10.10.10.1` | 62 usable hosts
* **VLAN 20 (Students):** `10.10.20.0/23` (`255.255.254.0`) | Gateway: `10.10.20.1` | 510 usable hosts
* **VLAN 30 (Servers):** `10.10.30.0/28` (`255.255.255.240`) | Gateway: `10.10.30.1` | 14 usable hosts
* **VLAN 40 (WiFi):** `10.10.40.0/23` (`255.255.254.0`) | Gateway: `10.10.40.1` | 510 usable hosts
* **VLAN 99 (Management):** `10.10.99.0/27` (`255.255.255.224`) | Gateway: `10.10.99.1` | 30 usable hosts
* **VLAN 50 (Lab D - Part D):** `10.10.50.0/27` (`255.255.255.224`) | Gateway: `10.10.50.1` | 30 usable hosts
* **Link A (MLIMA-R1 Gi0/0 <-> MLIMA-FW1 Gi1/1 outside):** `172.16.0.4/30` (`.5` R1, `.6` FW)
* **Link B Ref / FW Inside:** `172.16.0.0/30` (`.1` Core Fa0/1, `.2` FW ref) and `192.168.1.0/24` (`.1` FW inside, `.2` Core ref)

## Baseline Configs (v1.0)

### MLIMA-CR (Core L3 Switch)
enable
configure terminal
hostname MLIMA-CR
enable secret <ENABLE_SECRET_PLACEHOLDER>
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

### MLIMA-FW1 (Firewall)
configure terminal
hostname MLIMA-FW1
enable password <ENABLE_SECRET_PLACEHOLDER>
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

### MLIMA-R1 (Edge Router)
enable
configure terminal
hostname MLIMA-R1
enable secret <ENABLE_SECRET_PLACEHOLDER>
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

## Part D Post-Change (CHG-2026-002 — Lab D / VLAN 50)
* **MLIMA-CR addition:** `vlan 50` (`name LabD`), `interface Vlan50` (`ip address 10.10.50.1 255.255.255.224`), trunk allowed VLANs updated to `10,20,30,40,50,99`.
* **SW-LABD-50:** 24-port switch in `IDF-TB-1`, `Fa0/1` trunk uplink, `Fa0/2 - 21` in `switchport mode access` + `switchport access vlan 50` + `spanning-tree portfast` for 20 PCs, rollback window 60 minutes.
