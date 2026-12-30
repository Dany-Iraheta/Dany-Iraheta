# Hi, I'm Dany

I'm a data center technician interested in infrastructure, automation and security. My homelab is where I follow a problem from the physical cable to the service running on the other end.

## Homelab

### [Following a VM from its bridge to the firewall](projects/homelab/README.md)

I built a segmented network with OPNsense, a managed switch and a Proxmox host. The management page and the virtual machines use separate cables. The network diagram shows how I traced an Ubuntu guest's traffic and what I could verify at each point.

## Field notes

### [Two clients, no DHCP lease, opposite fixes](posts/Two-DHCP-Failures.md)

A wired Mac and an Ubuntu VM both sent requests that reached the firewall. One network had a DHCP pool but was missing from the service's interface list. The other had the interface but no matching pool. Here's how I told the two failures apart.
