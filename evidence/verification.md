# Lab verification and evidence log

**Environment:** Ubuntu Server 24.04 LTS (ARM64), UTM/QEMU, November 2026. Results below were observed during the hands-on lab. Commands may be rerun in the lab to reproduce the tests.

| Source | Test command | Observed result |
| --- | --- | --- |
| Firewall | `ip -br addr` | WAN: 192.168.64.2/24; Corporate: 192.168.10.1/24; Guest: 192.168.20.1/24 |
| Firewall | `ping -c 4 192.168.10.10` | 4 replies, 0% packet loss |
| Guest VM | `ping -c 4 192.168.20.1` | 4 replies, 0% packet loss |
| Guest VM | `ping -c 4 1.1.1.1` | 4 replies, 0% packet loss |
| Employee VM | `ping -c 4 1.1.1.1` | 4 replies, 0% packet loss |
| Guest VM | `ping -c 4 192.168.10.10` | 0 replies, 100% packet loss |
| Firewall | `sudo iptables -L FORWARD -n -v -x` | Default DROP counter increased from 4 to 8 following four Guest-to-Employee probes |
| Employee VM | `resolvectl query google.com` | Domain resolved after DNS configuration |
| Guest VM | `resolvectl query google.com` | Domain resolved after DNS configuration |
| Firewall after reboot | `sysctl net.ipv4.ip_forward` | 1 (enabled) |
| Firewall after reboot | `sudo iptables -S FORWARD` | Default DROP policy and three expected forwarding allow rules present |
| Firewall after reboot | `sudo iptables -t nat -S POSTROUTING` | Corporate and Guest MASQUERADE rules present |
| Guest VM | `ssh -o ConnectTimeout=5 adminfirewall@192.168.20.1` | Connection timed out |
| Firewall | `sudo iptables -L INPUT -n -v -x` | Guest TCP/22 DROP rule: 5 packets / 300 bytes blocked |
| Firewall | `sysctl net.ipv6.conf.all.forwarding` | 0 (disabled at test time) |

## Interpreting the isolation test

A failed ping **alone** does not prove firewall enforcement. To isolate the cause, the Employee VM was confirmed reachable from the firewall. The Guest VM could not reach the same destination, and the default FORWARD policy's drop counter increased by four during four repeat probes.

## Troubleshooting notes

- **DNS:** Direct external IPv4 ping succeeded but name lookup initially failed. `resolvectl status` showed no DNS servers. Added external resolvers to both internal VMs' Netplan configurations and verified with `resolvectl query google.com`.
- **Remote access:** Moving Employee and Guest VMs from UTM Shared Network to their separate Host Only networks changed their reachable addresses. SSH administration proceeded through the firewall VM as an intermediate host.
- **Persistence:** Saved `net.ipv4.ip_forward=1` under `/etc/sysctl.d/` and iptables rules using `iptables-persistent` / `netfilter-persistent save`; verified forwarding, NAT and isolation after restarting the firewall.

## Scope

This validates selected **IPv4** behaviors in a controlled home lab, not general hardening or protection against every protocol or threat. IPv6 forwarding was disabled but IPv6 filtering was not comprehensively tested. The firewall INPUT default remained ACCEPT apart from a specific Guest SSH restriction.

Screenshots are intentionally omitted from this initial repository version; they can be added later after privacy review.
