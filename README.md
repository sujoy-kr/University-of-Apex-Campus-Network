# University of Apex Campus Network

A six-campus enterprise network designed, configured and tested in **Cisco Packet Tracer 9.0.1**. It was built for a Computer Networks mini project (CSE405).

Six campus routers are joined by serial links in a ring with two diagonal links. All routers run OSPF. One DHCP server, one DNS server and one web server sit in a single server-room LAN. Every campus has wired PCs and wireless clients, and every host can reach every other host and the university web site at `http://www.apexbd.edu`.

![Network topology](images/topology.png)

## Contents

| Path | What it is |
|---|---|
| [`University_of_Apex_Network.pkt`](University_of_Apex_Network.pkt) | The finished Packet Tracer model (open with Packet Tracer 9.x) |
| [`report/University_of_Apex_Network_Report.pdf`](report/University_of_Apex_Network_Report.pdf) | Full design report: purpose, physical and logical design, addressing, routing, services, test results, limitations and all configuration lines |
| [`configs/`](configs) | IOS configuration for every router and switch, plus the web page (`index.html`) and a topology SVG |
| [`docs/BUILD_GUIDE.md`](docs/BUILD_GUIDE.md) | Optional step-by-step guide to rebuild the model by hand |
| [`images/`](images) | Screenshots used in this README |

## Design at a glance

| Item | Detail |
|---|---|
| Routers | 6 x Cisco 2911 with HWIC-2T serial modules (R1 to R6) |
| Switches | 7 x Cisco 2960-24TT (6 campus, 1 server room) |
| Access points | 6 (one per campus, SSIDs `Apex-C1` to `Apex-C6`, WPA2-PSK) |
| End devices | 18 wired PCs and 12 wireless clients (3 PCs + 2 wireless per campus) |
| Servers | DHCP, DNS and web server in one LAN segment (`192.168.10.0/26`) |
| Inter-router links | 8 serial links: ring R1-R2-R3-R4-R5-R6-R1 plus diagonals R2-R5 and R3-R6 |
| Routing | OSPF process 1, single area 0, LAN interfaces passive |
| Addressing | Class C only. 7 LANs (6 campus + server room) plus 8 `/30` links, 15 networks in total |

### Addressing

| Network | Subnet | Gateway | DHCP range |
|---|---|---|---|
| Campus 1 | `192.168.1.0/24` | `192.168.1.1` (R1) | `.11` - `.200` |
| Campus 2 | `192.168.2.0/24` | `192.168.2.1` (R2) | `.11` - `.200` |
| Campus 3 | `192.168.3.0/24` | `192.168.3.1` (R3) | `.11` - `.200` |
| Campus 4 | `192.168.4.0/24` | `192.168.4.1` (R4) | `.11` - `.200` |
| Campus 5 | `192.168.5.0/24` | `192.168.5.1` (R5) | `.11` - `.200` |
| Campus 6 | `192.168.6.0/24` | `192.168.6.1` (R6) | `.11` - `.200` |
| Server room | `192.168.10.0/26` | `192.168.10.1` (R1 Gi0/1) | static |
| Router links | `192.168.100.0/24` split into `/30` blocks | n/a | n/a |

Servers: DHCP `192.168.10.2`, DNS `192.168.10.3`, web `192.168.10.4`.

### How the services work

- **One DHCP server for six campuses.** Each campus gateway has `ip helper-address 192.168.10.2`, which relays DHCP requests across the routers. The server chooses the pool by the relay address.
- **DNS.** `www.apexbd.edu` and `apexbd.edu` resolve to the web server. The DNS address is handed out by DHCP.
- **Web.** The web server publishes a University of Apex page ([`configs/index.html`](configs/index.html)).
- **Resilience.** Every campus has at least two paths to every other campus.

## Verification

All tests were run on the finished model.

| Test | Result |
|---|---|
| DHCP | 30 of 30 hosts (18 wired, 12 wireless) received an address from their own campus pool |
| OSPF | 16 of 16 adjacencies FULL; all 16 serial interfaces up/up |
| Connectivity | All 30 campus-to-campus PC pairs answered 4/4 pings; every campus reached all three servers |
| DNS | `nslookup www.apexbd.edu` returned `192.168.10.4` from every campus |
| Web | The University of Apex page loaded from every campus |
| Failover | With link R1-R2 shut down, every PC still reached Campus 2 |

| | |
|---|---|
| ![R1 OSPF neighbours](images/r1-ospf-neighbors.png) | ![R1 OSPF routes](images/r1-ospf-routes.png) |
| ![Ping from PC1-1](images/pc-ping.png) | ![DNS lookup](images/pc-nslookup.png) |

![DHCP server pools](images/dhcp-pools.png)

![University web page opened from a campus PC](images/web-page.png)

## Using the files

1. Install Cisco Packet Tracer 9.x (free with a Cisco Networking Academy account).
2. Open `University_of_Apex_Network.pkt`. The devices come up already configured. Allow a minute for OSPF to converge.
3. On a PC, open **Desktop > Command Prompt** and try `ipconfig /renew`, `ping 192.168.10.4` and `nslookup www.apexbd.edu`, or open the **Web Browser** and visit `http://www.apexbd.edu`.

Lab credentials: device enable secret `apex123`; Wi-Fi passphrase `apex@wifi1`. These are for the simulation only.

To rebuild the model from scratch, paste the files in [`configs/`](configs) into each device's CLI as described in [`docs/BUILD_GUIDE.md`](docs/BUILD_GUIDE.md).

## Limitations

- The servers sit behind one router (R1) and one switch, so losing either removes the services even though the router ring is redundant.
- Each campus is one flat network; a real university would add VLANs and access lists.
- There is no Internet edge, NAT or firewall, and the serial links run at 64 kbps in the simulation.
- Wireless security is one shared key per campus.

The report discusses these and the growth plan in more detail.
