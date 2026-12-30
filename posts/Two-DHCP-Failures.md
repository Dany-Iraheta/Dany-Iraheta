# Two clients, no DHCP lease, opposite fixes

*Dany · Homelab field notes · October 2026 build*

When my Mac couldn't get an IP address, I could point to its DHCP pool on the screen. When an Ubuntu VM ran into the same problem, I could point to its interface in the service configuration. Both times, I was looking at the half that worked.

I was building a segmented home network with OPNsense, a managed switch and a Proxmox host. The first client was a Mac on a wired access port. The second was an Ubuntu VM behind a VLAN-aware bridge. Both were supposed to get their IPv4 settings from Dnsmasq.

## The Mac had a pool

With a static address, the Mac could reach its gateway under the rules I wanted to keep. I switched back to DHCP and still had no lease.

A packet capture showed a request from the Mac reaching the firewall. Dnsmasq was listening on UDP port 67. I could also see the address range for that network in the running configuration. So why didn't the client get an address?

I compared the interface referenced by the range with the list of interfaces Dnsmasq was configured to serve. **The client VLAN was missing from that list.** I selected it under the general Dnsmasq interface settings. The Mac got an address in the expected range, and the ping checks behaved as intended.

The static test told me what the Mac could reach once it had an address. I still needed a separate test for how it got one.

## The VM had an interface

During the Proxmox build, I had an Ubuntu guest with the same symptom and a longer network path. Between the VM and the firewall sat a virtual bridge, a tagged uplink and the physical switch.

One observation narrowed the search. A DHCP discovery message from the guest reached the expected VLAN on OPNsense. This time the interface was already on the Dnsmasq list.

**The matching address range was missing.** I added the range and corrected the guest's DHCP settings in Netplan. The VM got an IPv4 address and appeared in the firewall's lease view. I changed two things before the successful check, so I can't say which one alone would have been sufficient.

## The comparison I wish I'd made sooner

| Evidence | Wired Mac | Ubuntu VM |
| --- | --- | --- |
| Client request seen at firewall | Yes | Yes |
| Intended interface selected | **No** | Yes |
| Matching address range present | Yes | **No** |
| Final check | Expected address and ping behavior | Guest IPv4 and firewall lease entry |

## What I check now

1. Confirm that the client is actually asking for an address on the intended network.
2. Look for its request at the expected firewall interface. If it never arrives there, trace the path back toward the client.
3. Compare the interface selection and address range side by side. Check the active settings as well as the saved ones.
4. When possible, make one change and repeat the same test. Compare the address on the client with the server's lease record.

The next time I document this, I want one screenshot that puts the interface and its range together, and a second that shows the lease. A screenshot of a running service would have looked reassuring during both failures.

---

*Reconstructed from my October 10 and 12 build records. I omitted addresses, interface identifiers and raw captures.*

[OPNsense reference for Dnsmasq interface settings and DHCP ranges](https://docs.opnsense.org/manual/dnsmasq.html)

[Homelab diagram and build notes](../projects/homelab/README.md) · [Back to my portfolio](../README.md)
