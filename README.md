# Linux Firewall & Network Segmentation Lab

**Ubuntu Server 24.04 LTS · UTM/QEMU · Linux · Netplan · iptables · NAT · SSH · DNS**

> **Status:** Completed and tested as an IPv4 home lab (November 2026). This is a learning environment, not a production-hardened firewall.

## Overview

Built a simulated enterprise network using three Ubuntu Server virtual machines running in UTM on a Mac. The firewall separates a **Corporate LAN** from a **Guest LAN**, allows both to reach external IPv4 networks, and blocks direct Guest-to-Corporate IPv4 traffic.

The project covers network interface configuration, static IP addresses, routing, NAT masquerading, stateful packet filtering, DNS troubleshooting, remote administration through SSH, and configuration persistence after reboot.

## Network topology

~~~mermaid
flowchart TB
  Internet((Internet))
  WAN["UTM Shared Network / WAN"]
  FW["Ubuntu Firewall<br/>WAN: 192.168.64.2"]
  CORP["Corporate LAN<br/>192.168.10.0/24<br/>Firewall: 192.168.10.1"]
  GUEST["Guest LAN<br/>192.168.20.0/24<br/>Firewall: 192.168.20.1"]
  EMP["Employee VM<br/>192.168.10.10"]
  VIS["Guest VM<br/>192.168.20.10"]
  Internet --- WAN --- FW
  FW --- CORP --- EMP
  FW --- GUEST --- VIS
  GUEST -. "Guest to Corporate: blocked by FORWARD DROP" .-> CORP
~~~

Both internal LANs are separate UTM **Host Only** networks. These are distinct virtual networks, **not 802.1Q VLANs**.

## Lab infrastructure

| VM | Interface / subnet | Purpose |
| --- | --- | --- |
| Firewall | WAN enp0s1: 192.168.64.2/24 (DHCP) | External connectivity via UTM Shared Network |
| Firewall | Corporate enp0s2: 192.168.10.1/24 | Corporate gateway |
| Firewall | Guest enp0s3: 192.168.20.1/24 | Guest gateway |
| Employee | enp0s1: 192.168.10.10/24 | Corporate workstation |
| Guest | enp0s1: 192.168.20.10/24 | Guest workstation |

Internal VMs use static IP addresses and their respective firewall-interface addresses as default gateways. Public DNS resolvers **1.1.1.1** and **8.8.8.8** are configured via Netplan.

## What I implemented

1. **Virtual networking:** Created three Ubuntu Server VMs and configured a Shared Network WAN plus separate Corporate and Guest Host Only networks.
2. **IPv4 routing:** Configured static IP addresses and default routes using Netplan; enabled persistent IPv4 forwarding via sysctl.
3. **Firewall policy:** Set iptables **FORWARD** default policy to **DROP**; permitted each internal subnet to forward traffic to the WAN and allowed established/related return traffic.
4. **NAT:** Added separate POSTROUTING MASQUERADE rules for the Corporate and Guest subnets.
5. **Administrative access control:** Blocked inbound Guest-interface TCP port 22 (SSH) to the firewall.
6. **Persistence:** Saved firewall policies with iptables-persistent / netfilter-persistent and verified forwarding, filtering, and NAT after reboot.

Sanitized, illustrative configurations are in [configs/](configs/). They are examples of the tested lab's setup, **not production-ready security baselines**.

## Verification results

| Test | Observed result |
| --- | --- |
| Firewall → Employee | 4/4 successful ping replies |
| Guest → Guest gateway | 4/4 successful ping replies |
| Employee → 1.1.1.1 | 4/4 successful replies; 0% packet loss |
| Guest → 1.1.1.1 | 4/4 successful replies; 0% packet loss |
| Guest → Employee | 0/4 replies; 100% packet loss |
| Default FORWARD DROP counter | Increased from **4 to 8 packets** after four Guest-to-Employee ping attempts |
| Employee and Guest DNS queries | Both resolved google.com after DNS configuration |
| IP forwarding after firewall reboot | net.ipv4.ip_forward = 1 |
| Firewall policies / NAT after reboot | FORWARD DROP, permit rules, and both MASQUERADE rules restored |
| Guest → firewall SSH | Connection timed out; INPUT DROP rule recorded **5 blocked packets / 300 bytes** |
| IPv6 forwarding | Observed disabled: net.ipv6.conf.all.forwarding = 0 |

See [verification notes](evidence/verification.md) for the test commands and interpretation. Packet-counter changes, along with confirming the Employee VM was reachable from the firewall, helped distinguish an intentional block from an offline endpoint.

## Screenshots of test results

These are cropped terminal captures from the actual UTM/Ubuntu lab.

**1. Guest internet access and Corporate network isolation**

![Guest VM reaches the internet but cannot ping the Employee VM](evidence/guest-connectivity-isolation.png)

**2. Firewall packet filtering**

![Default FORWARD DROP packet counter showing blocked traffic](evidence/forward-drop-counter.png)

*This screenshot captures an initial count of four dropped packets; a subsequent repeat test increased the counter to eight, as documented in the [verification notes](evidence/verification.md).*

**3. Guest access to firewall SSH blocked**

![Guest SSH attempt timed out and firewall INPUT counter registered dropped packets](evidence/guest-ssh-block.png)

Other evidence: [Three firewall network interfaces](evidence/firewall-interfaces.png) · [Employee internet and DNS](evidence/employee-connectivity-dns.png) · [NAT rules after reboot](evidence/nat-after-reboot.png).

## Troubleshooting experience

**DNS failure after static-IP assignment:** Employee VM could ping 1.1.1.1 but could not resolve google.com. Checked resolver state using resolvectl, added nameservers in Netplan, applied changes safely, and verified DNS resolution.

**Remote access during subnet changes:** Moving the Employee and Guest VMs from UTM Shared Network to separate Host Only networks changed their reachable IP addresses. Used the UTM console to verify addressing, then SSH'd from the Mac to the firewall and from the firewall to the internal VMs.

**Validating security controls:** Confirmed the Employee VM responded from the firewall before interpreting the Guest's failed ping. Checked iptables counters before and after probes to verify the intended forwarding policy was responsible.

## Useful commands

~~~bash
ip -br addr
sysctl net.ipv4.ip_forward
sudo iptables -S FORWARD
sudo iptables -t nat -S POSTROUTING
sudo iptables -L FORWARD -n -v -x
sudo iptables -L INPUT -n -v -x
ping -c 4 1.1.1.1
resolvectl query google.com
sudo netfilter-persistent save
~~~

## Scope and limitations

- This is a **working IPv4 simulation**, not a deployed corporate firewall.
- The firewall's INPUT default policy remains ACCEPT except for the specific Guest-interface SSH restriction; it was not fully hardened.
- IPv6 forwarding was observed disabled, but IPv6 filtering was not comprehensively audited.
- The project used UTM Host Only virtual networks, **not** pfSense, VirtualBox, VLAN tagging, or a self-hosted DHCP/DNS service.
- Files are sanitized examples. **No VM disks, credentials, secrets, or private keys** are included.

## Repository contents

- [configs/](configs/) — Network, firewall, NAT, and forwarding configuration examples
- [evidence/verification.md](evidence/verification.md) — Reproducible verification commands and observed results

*Screenshots of tested behavior are linked above; this remains an IPv4 learning lab rather than a production-hardened deployment.*
