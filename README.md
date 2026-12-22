# IPv6_notes
## Terms ##
|Acronym| Full Form |
|:-|:-|
| ND | Neighbor Discovery |
| NDP | Neighbor Discovery Protocol |
| NUD | Neighbor Unreachability Detection |
| DAD | Duplicate Address Detection |
| SLAAC | Stateless Address Auto-Configuration |
| EUI-64 | Extended Unique Identifier 64-bit |
| PMTUD | Path Maximum Transmission Unit Discovery |
| DHCPv6 | Dynamic Host Configuration Protocol version 6 |
| DHCPv6-PD | DHCPv6 - Prefix Delegation |
## IPv6 Address Space
- [IANA IPv6 Address Space](https://www.iana.org/assignments/ipv6-address-space)
- [IANA IPv6 Global Unicast Address Space](https://www.iana.org/assignments/ipv6-unicast-address-assignments)
- [IANA IPv6 Special-Purpose Address Space](https://www.iana.org/assignments/iana-ipv6-special-registry)
  - [RFC 3849](https://www.rfc-editor.org/info/rfc3849/) - `Documentation` - `2001:db8::/32`
  - [RFC 9637](https://www.rfc-editor.org/info/rfc9637/) - `Documentation` - `3fff::/20`
- [IPv6 Multicast Address Scopes](https://www.rfc-editor.org/info/rfc7346/)
## IPv6 Addressing Architecture
- [RFC 4291: IPv6 Addressing Architecture - February 2006](https://www.rfc-editor.org/info/rfc4291/)
- [RFC 5952: A Recommendation for IPv6 Address Text Representation - August 2010](https://www.rfc-editor.org/info/rfc5952/)
### IPv6 Address ###

- Length: 128 bits - eight blocks of four hexadecimal digits, seperated by colons `:`

- An example of an IPv6 address: `de8c:13cd:8360:1301:19a7:ac32:2019:0110`

  ![An example of an IPv6 address](images/IPv6%20address%20length.svg)

- Total number of IPv6 addresses: `2^128` (or `2**128`) = `340,282,366,920,938,463,463,374,607,431,768,211,456`
### IPv6 Notation ###
### IPv6 Subnetting ###
128-bit IPv6 Addressing is generally split into two parts:
- The left 64-bit part is the `network prefix`, which is used to identify a network and subnet inside that network.
- The right 64-bit part is the `interface identifier`, or `interface ID`, or `IID`, which is used to identify host's network interface.
### IPv6 Address Types and Scopes ###
| Addresses      | Description | Range | Scope |
| :----------- | :----------- | :----------- | :----------- |
|Link-Local (LLA)| ... | fe80::/10 | Link |
|Global Unicast (GUA)| ... | 2000::/3 | Global |
|Unique Local (ULA)| ... | fc00::/7 | Global |
|Multicast| ... | ff00::/8 | Variable |

### IPv6 Multicast Addresses ###
- In IPv6, there are no broadcast addresses.
- In IPv6, there are only multicast, unicast and anycast addresses.
### IPv6 Protocols ###
#### Neighbor Discovery (ND)
- Replace ARP in IPv4 to find out the MAC address of a network interface.
- Use ICMPv6 and Multicast.
- Neighbor Discovery uses five different ICMPv6 packet types:
  
    |ICMPv6 Name| ICMPv6 Type|
    |:-|:-|
    | Router Solicitation | 133 |
    | Router Advertisement | 134 |
    | Neighbor Solicitation | 135 |
    | Neighbor Advertisement | 136 |
    | Redirect | 137 |
#### Stateless Address Auto-Configuration (SLAAC)
- To automatically generate an IPv6 address.
- Duplicate Address Detection (DAD) is part of SLAAC and it used to checks if an IPv6 address is unique on the link before it can be used.
- The Auto-Configuration process includes: generating a link-local address, checking for duplicates on the link, searching for a router, generating a global unicast address and then using DAD for that address as well.

#### DHCPv6
- Always remember that DHCPv6 servers do not provide any routing information.
#### Path MTU Discovery
- Routers do not fragment IPv6 packets, as they do for IPv4.
- Hosts are "strongly recommended" to implement PMTUD to take advantage of MTUs that are greater than the smallest MTU of 1280 octets.
- PMTUD uses ICMPv6 error message Type 2, `Packet Too Big`, for its operation.
- A sender who gets the error message will try to send the IPv6 packet again with a smaller size.
### Regional Internet Registries (RIRs) - Local Internet Registries (LIRs)
- Allocation
  - A Regional Internet Registry (RIR) will provide Local Internet Registries (LIRs) with a block of IP addresses that are reserved for future use.
  - The allocations are unused address space.
  - The minimum block size the RIR can allocate is /32.
- Assignment
  - A block of addresses that comes from an allocation and is used:
    - For LIR own network infrastructure.
    - For an End User (customer) network. 
- Provider Aggregatable (PA)
  - RIR allocates PA space to an LIR and then the LIR can use it to make assignments.
  - PA space remains with the LIR and, in case the customer wants to change to a different ISP, the customer has to renumber their network. 
- Provider Independent (PI)
  - PI Assignments are made directly by the RIR to the End User (the customer) through a sponsoring LIR.
  - If the End User wants to change their ISP, they can take the address space with them without having to renumber.
  - The minimum PI assignment size is a /48.
## Best Current Operational Practice for Operators: IPv6 prefix assignment and subnetting
- [RIPE documents - RIPE-690](https://www.ripe.net/publications/docs/ripe-690/)
- [APIC Blog](https://blog.apnic.net/2023/04/04/ipv6-architecture-and-subnetting-guide-for-network-engineers-and-operators/)
## Further Reading
- [RIPE Labs - Deploying IPv6-Mostly Access Networks](https://labs.ripe.net/author/ondrej_caletka_1/deploying-ipv6-mostly-access-networks/)

