# Following a VM from its bridge to the firewall

I could open the Proxmox management page. How could I tell whether an Ubuntu guest was reaching the right DHCP service?

The two paths used different cables. I ran Proxmox VE on a Dell PowerEdge T130, connected to a managed switch and an OPNsense firewall. The host used one physical interface for management. A second interface carried tagged guest traffic for three networks through a VLAN-aware bridge.

![Two paths through a managed switch. Host management uses a dedicated access port. An Ubuntu VM crosses a VLAN-aware bridge and a separate tagged trunk to reach the firewall.](paths.svg)

*Simplified view of the October 2026 build. The two physical paths can carry the same server VLAN. The drawing omits other segments, live addresses, device identifiers and port numbers.*

## How I checked it

| Observation | What it established | What I still needed to check |
| --- | --- | --- |
| The Proxmox management page opened | The host's management path worked | Whether traffic crossed the separate guest uplink |
| The VM's DHCP discovery arrived at the expected firewall interface | A request made it through the virtual and physical network | Whether the service could assign an address |
| The selected interface had no matching address range | The service configuration was incomplete | The client settings also needed attention |
| Ubuntu reported IPv4 and the firewall showed a lease after the changes | Address assignment worked for that guest | Other VLANs and application traffic need their own tests |

[Read the full DHCP comparison](../../posts/Two-DHCP-Failures.md)

## What I learned about storage

I used a two-disk ZFS mirror for primary VM storage and a separate disk for scratch workloads. In a November inventory, the mirror was online with zero reported read, write and checksum errors. I still had one question the health check couldn't answer. Could I restore a guest from an independent copy?

My next recovery test is to restore a disposable VM in isolation, boot it and compare a known file with the original. This build record covers storage health only.

[Back to my portfolio](../../README.md)
