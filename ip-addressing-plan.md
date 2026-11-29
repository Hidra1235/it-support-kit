# IP Addressing Plan: BrightPath Consulting

## Network diagram

```mermaid
flowchart TD
    Internet((Internet)) --> Router["Router / Gateway<br/>192.168.10.1"]
    Router --> Switch["Switch<br/>192.168.10.2"]
    Switch --> Server["File Server<br/>192.168.10.10"]
    Switch --> Printer["Network Printer<br/>192.168.10.20"]
    Switch --> AP["Wi-Fi Access Point<br/>192.168.10.30"]
    Switch --> PC1["PC 1<br/>DHCP"]
    Switch --> PC2["PC 2<br/>DHCP"]
    Switch --> PC3["PC 3<br/>DHCP"]
    AP -.-> Laptops["Laptops and phones<br/>DHCP"]
```

*Diagram written in Mermaid, which GitHub renders automatically. A drawn version can be added as `network-diagram.png`.*

## Network summary

| Setting | Value |
|---|---|
| Network address | 192.168.10.0 |
| Subnet mask | 255.255.255.0 (/24) |
| Usable host range | 192.168.10.1 to 192.168.10.254 |
| Broadcast address | 192.168.10.255 |
| Default gateway | 192.168.10.1 |
| DHCP range | 192.168.10.100 to 192.168.10.200 |
| DNS server given to clients | 192.168.10.1 (router forwards to 8.8.8.8) |

## Device table

| Device | Role | IP address | Assignment |
|---|---|---|---|
| Router | Gateway, DHCP and DNS forwarder | 192.168.10.1 | Static |
| Switch | Connects wired devices | 192.168.10.2 | Static |
| File server | Shared folders | 192.168.10.10 | Static |
| Network printer | Printing | 192.168.10.20 | Static |
| Wi-Fi access point | Wireless access | 192.168.10.30 | Static |
| Employee PCs (15) | Workstations | 192.168.10.100 to .200 | DHCP |
| Laptops, phones, guests | Wireless clients | 192.168.10.100 to .200 | DHCP |

## IP ranges at a glance

| Range | Purpose |
|---|---|
| .1 to .50 | Static devices (infrastructure, server, printer) |
| .51 to .99 | Reserved for future static devices |
| .100 to .200 | DHCP pool for PCs and wireless devices |
| .201 to .254 | Reserved for growth |

## What /24 means

The "/24" means the first 24 bits of the address identify the network, and the last 8 bits identify the device. That gives 256 addresses, of which 254 are usable (one is the network address, one is the broadcast address). This is more than enough for 15 employees plus printers, phones, and guests.

## DHCP in this office

DHCP (Dynamic Host Configuration Protocol) automatically gives each device an IP address, subnet mask, gateway, and DNS server when it connects. Without it, I would have to type these settings into every PC and phone by hand. The router hands out addresses from .100 to .200, and each device keeps its address for a set lease time before renewing it.

## DNS in this office

DNS (Domain Name System) translates names like `google.com` into IP addresses that computers use. Devices ask the router (192.168.10.1) for name lookups, and the router forwards the question to the upstream DNS server (8.8.8.8) and passes back the answer. If DNS fails, websites will not load by name even though the internet connection itself is working, which is a common troubleshooting clue.

## Why some devices use static IPs

The server, printer, switch, and access point use fixed addresses because other devices need to find them reliably. If the printer's IP changed every day, every PC would lose its connection to it.
