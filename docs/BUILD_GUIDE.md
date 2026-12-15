# Rebuilding the .pkt by hand (optional)

**`University_of_Apex_Network.pkt` (repository root) is already built and was tested** (see section 8 of the [report](../report/University_of_Apex_Network_Report.pdf)). This guide is only needed if you want to rebuild the network yourself or understand each step.

Diagram to follow: `../configs/topology.svg` (open in a browser). The topology is:
ring R1-R2-R3-R4-R5-R6-R1 plus diagonals R2-R5 and R3-R6.

## 1. Place devices

| Qty | Device | Names |
|---|---|---|
| 6 | Router **2911** | R1 ... R6 |
| 7 | Switch **2960-24TT** | SW-C1 ... SW-C6, SW-SRV |
| 6 | **AccessPoint-PT** | AP-C1 ... AP-C6 |
| 18 | **PC-PT** | PC1-1 ... PC6-3 (three per campus) |
| 12 | **Smartphone-PT** / **Tablet-PC-PT** (have built-in Wi-Fi) | WL1-1, WL1-2 ... WL6-1, WL6-2 |
| 3 | **Server-PT** | DHCP-Server, DNS-Server, Web-Server |

**Router modules** (click router, Physical tab, switch power off, drag module into a slot, power on):
- R1 and R4: one **HWIC-2T**
- R2, R3, R5, R6: two **HWIC-2T**

This gives Serial0/0/0, 0/0/1 (and 0/1/0, 0/1/1 on the routers with two modules), which the configs use.

## 2. Cabling

**Serial (use "Serial DCE" cable, click the FIRST device in the table, then the second).**
The first device is the DCE end and carries `clock rate 64000` in its config.

| Link | First (DCE) | Second (DTE) |
|---|---|---|
| 1 | R1 Serial0/0/0 | R2 Serial0/0/0 |
| 2 | R2 Serial0/0/1 | R3 Serial0/0/0 |
| 3 | R3 Serial0/0/1 | R4 Serial0/0/0 |
| 4 | R4 Serial0/0/1 | R5 Serial0/0/0 |
| 5 | R5 Serial0/0/1 | R6 Serial0/0/0 |
| 6 | R1 Serial0/0/1 | R6 Serial0/0/1 |
| 7 | R2 Serial0/1/0 | R5 Serial0/1/0 |
| 8 | R3 Serial0/1/0 | R6 Serial0/1/0 |

**Ethernet (copper straight-through)**, for each campus n = 1..6:
- R*n* Gi0/0 to SW-C*n* Fa0/1
- AP-C*n* Port 0 to SW-C*n* Fa0/2
- PC*n*-1, PC*n*-2, PC*n*-3 to SW-C*n* Fa0/3, Fa0/4, Fa0/5

Server room:
- R1 Gi0/1 to SW-SRV Fa0/1
- DHCP-Server, DNS-Server, Web-Server (Fa0) to SW-SRV Fa0/2, Fa0/3, Fa0/4

Place the six campuses far apart on the workspace so access points of different campuses do not overlap.

## 3. Paste the configs

For every router and switch: CLI tab, press Enter, paste the whole file from `../configs/`.
(Enable password is `apex123`.) Do routers first; wait for the serial links to come up (green).
Check on each router: `show ip ospf neighbor` (R1, R4: 2 neighbours; others: 3).

## 4. Servers (GUI)

**Static IPs (Desktop > IP Configuration), mask 255.255.255.192, gateway 192.168.10.1, DNS 192.168.10.3**

| Server | IP |
|---|---|
| DHCP-Server | 192.168.10.2 |
| DNS-Server | 192.168.10.3 |
| Web-Server | 192.168.10.4 |

**DHCP-Server > Services > DHCP:** Service On. Add one pool per campus (leave `serverPool` alone):

| Pool name | Default gateway | DNS | Start IP | Mask | Max users |
|---|---|---|---|---|---|
| Campus1 | 192.168.1.1 | 192.168.10.3 | 192.168.1.11 | 255.255.255.0 | 190 |
| Campus2 | 192.168.2.1 | 192.168.10.3 | 192.168.2.11 | 255.255.255.0 | 190 |
| Campus3 | 192.168.3.1 | 192.168.10.3 | 192.168.3.11 | 255.255.255.0 | 190 |
| Campus4 | 192.168.4.1 | 192.168.10.3 | 192.168.4.11 | 255.255.255.0 | 190 |
| Campus5 | 192.168.5.1 | 192.168.10.3 | 192.168.5.11 | 255.255.255.0 | 190 |
| Campus6 | 192.168.6.1 | 192.168.10.3 | 192.168.6.11 | 255.255.255.0 | 190 |

**DNS-Server > Services > DNS:** Service On. Add records (type A):
`www.apexbd.edu` -> 192.168.10.4 and `apexbd.edu` -> 192.168.10.4.

**Web-Server > Services > HTTP:** HTTP On. Edit `index.html` and replace its content with `../configs/index.html`.

## 5. Access points and wireless clients

For each campus n, **AP-C*n* > Config > Port 1 (Wireless):** SSID `Apex-C*n*`, Authentication WPA2-PSK, PSK `apex@wifi1`.

Each WL device: Config > Wireless0: SSID `Apex-C*n*`, WPA2-PSK, `apex@wifi1`; IP Configuration = DHCP.
(Smartphone/Tablet: Config tab > Wireless0.)

## 6. Wired PCs

Desktop > IP Configuration > **DHCP** on all 18 PCs.

## 7. Test (see section 8 of the [report](../report/University_of_Apex_Network_Report.pdf))

- `ipconfig /all` on a PC from each campus: address in `.11-.200`, gateway `.1`, DNS `192.168.10.3`
- Ping across campuses, e.g. PC1-1 to PC4-2, PC2-1 to PC5-1, PC3-2 to PC6-3
- Browser (Desktop > Web Browser) to `http://www.apexbd.edu` from a PC on every campus and one wireless client
- Resilience: shut R1 Serial0/0/0, ping PC1-1 to PC2-1, then `no shutdown`

Take screenshots of the results and add them to the report (section 8) before exporting it.

## 8. Submit

- Save as `.pkt` (File > Save As).
- Report: open `report.html` in Edge/Chrome and Print > Save as PDF (or use the supplied `CSE405_Mini_Project_Report.pdf`). Fill in your name and ID on the cover first.
- Upload both on Google Classroom.

## Notes

- The domain `xyz.apexbd.edu` in the handout is a placeholder; this design uses `www.apexbd.edu`. To use a different name, change the DNS record, the web page and section 7.2 of the report.
- If a host does not get an address, check that the router's `ip helper-address 192.168.10.2` is on the campus Gi0/0 and that OSPF has converged.
- Packet Tracer sometimes needs a minute (or a switch to Simulation mode and back) before DHCP replies appear after a fresh build.
