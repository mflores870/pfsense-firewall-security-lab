# pfSense Firewall Rules Lab

A guided network security lab from my cybersecurity coursework. I practiced planning, configuring, and verifying custom pfSense firewall rules on LAN and WAN interfaces in a simulated environment.

## Skills practiced

- Planned firewall rules and reviewed protocol, port, source, and destination fields.
- Configured LAN rules for web browsing, DNS, SSH, and ICMP traffic.
- Reviewed WAN rules for HTTP, SSH/SFTP, and OpenVPN traffic.
- Used ping and DNS lookup checks to validate connectivity.

## Lab evidence

### LAN rules

The LAN rule table shows entries for HTTP, DNS, SSH, and ICMP.

![LAN firewall rules](lan-firewall-rules.png)

### WAN rules

The WAN tab shows rules for different services. Destination addresses have been removed.

![WAN firewall rules](wan-firewall-rules.png)

### Connectivity check

The ping summary shows four packets sent and received with no packet loss. Host details have been removed.

![Connectivity check](connectivity-check.png)

## What I learned

Firewall rules depend on the interface, protocol, addresses, and ports. Testing connectivity helps confirm whether traffic behaves as expected. In a production environment, I would review the required access and restrict rules to the necessary sources and destinations.

## Scope

This was a guided training lab. Screenshots are cropped and redacted for public viewing.
