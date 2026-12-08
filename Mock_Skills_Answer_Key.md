# Mock Skills Assessment: Answer Key and Rubric

Use this file only after you have finished the mock. The interface names are for a 4321 (`G0/0/0`, `G0/0/1`); on an older router use `G0/0`, `G0/1`.

## Rubric (100 points)

| Part | What is checked | Points |
| --- | --- | --- |
| 1 Addressing | Subnet table: 2 per correct row (6) · addressing table (3) · questions (3) | 12 |
| 2 Cabling + console | Devices reset, cabled as drawn (2) · console session opened alone (1) · questions (1) | 4 |
| 3 Basic settings + security | Hostname, secret, console password, encryption, banner on all 3 (3) · SSH works to R1 (3) and to both switches (2) · min-length, block-for, exec-timeout (2) · questions (2) | 12 |
| 4 Interfaces | R1 IPv4 up/up (3) · R1 IPv6 GUA + fe80::1, RAs sent (2) · switch SVIs + default gateway (2) · PC-A static (1) · five show commands explained (2) · questions (2) | 12 |
| 5 Services | DHCP pool + exclusions (4) · DNS answers (3) · HTTP asks for login (2) · PC-A gets a lease (2) · questions (3) | 14 |
| 6 Windows tests | 14 tests with the right command **and** layer: −1 per missing/wrong one, minimum 0 (10) · questions (2) | 12 |
| 7 Tables | 12 rows, −1 per missing/wrong row, minimum 0 (7) · questions (3) | 10 |
| 8 Wireshark | Captures 1–4: 3 each (12) · captures 5–6: 1 each (2) | 14 |
| 9 Theory + fault-finding | 1 per oral answer, up to 8 (8) · fault found **and** fixed with a test shown (2) | 10 |

Instant losses the examiner will look for: forgetting `no shutdown`; forgetting to save (`copy run start`); SSH set up but `login local` missing (so the user is never asked for); a PC that can't reach a service when you say it can.

---

## Part 1: Addressing

| Subnet | Hosts | Network | Mask | First | Last | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| LAN A | 50 | 10.0.0.0/26 | 255.255.255.192 | .1 | .62 | .63 |
| LAN B | 25 | 10.0.0.64/27 | 255.255.255.224 | .65 | .94 | .95 |
| R1–R2 link | 2 | 10.0.0.96/30 | 255.255.255.252 | .97 | .98 | .99 |

1. 6 host bits: 2^6 − 2 = 62 ≥ 50. With 5 bits, 2^5 − 2 = 30, which is too few.
2. 30 − 25 = 5 spare.
3. `11000000` = 192.

**Step 1b (whole 10.0.0.0/8):**
1. Class A (first octet 1–126), **private** (RFC 1918): 10.0.0.0 – 10.255.255.255. It is not routed on the Internet, so it needs NAT to get out.
2. /8 → /24 borrows 16 bits: 2^16 = **65,536** /24 subnets. /8 → /26 borrows 18 bits: 2^18 = **262,144** /26 subnets.
3. The 3rd /24 is **10.0.2.0/24** (you count from 10.0.0.0). The 300th /24 is subnet number 299: 299 = 1 × 256 + 43, so it is **10.1.43.0/24**.
4. 26 − 8 = **18 bits** borrowed. Nothing changes: LAN A is still 10.0.0.0/26 with mask 255.255.255.192. The mask depends only on the prefix length, not on the size of the block you started from.
5. /26 makes blocks of 64 in the last octet: 0, 64, 128, 192. Since 200 falls in the 192 block, the network is **10.1.2.192**, the broadcast is **10.1.2.255**, and the hosts are **10.1.2.193 – 10.1.2.254**.

| Device | Interface | IPv4 | Mask | Gateway | IPv6 | Link-local |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | G0/0/1 | 10.0.0.1 | 255.255.255.192 | N/A | 2001:db8:acad:a::1/64 | fe80::1 |
| R1 | G0/0/0 | 10.0.0.65 | 255.255.255.224 | N/A | 2001:db8:acad:b::1/64 | fe80::1 |
| S1 | VLAN 1 | 10.0.0.2 | 255.255.255.192 | 10.0.0.1 | (2001:db8:acad:a::2/64) | auto |
| S2 | VLAN 1 | 10.0.0.66 | 255.255.255.224 | 10.0.0.65 | (2001:db8:acad:b::2/64) | auto |
| PC-A | NIC | .10 static, then DHCP .11–.62 | 255.255.255.192 | 10.0.0.1 | SLAAC 2001:db8:acad:a::/64 | auto |
| PC-B | NIC | 10.0.0.67 | 255.255.255.224 | 10.0.0.65 | 2001:db8:acad:b::10/64 | auto |

DNS server for PC-A and PC-B: 10.0.0.1. Extension R2 G0/0/1: the next free address, 10.0.0.68 (or .67 if there is no PC-B).

## Part 2: Reset, Cabling and Console

```
Router# erase startup-config
Router# reload                      (answer "no" to saving and to the setup dialog)

Switch# erase startup-config
Switch# delete flash:vlan.dat       (confirm with Enter twice)
Switch# reload
```

1. The console is **out-of-band**: a serial line straight into the device's CPU. It needs no IP, no network and no running interface.
2. Both use **straight-through** cables (different device types). A crossover would also work, because switches (and Gigabit router ports) have **auto-MDIX**.
3. Amber while the port comes up (STP is checking for loops, about 30 s), then green = forwarding; blinking green = traffic. If it stays off, there is no link (cable, or the port is shut down).

## Part 3: Basic Settings and Security

### R1

```
enable
configure terminal
hostname R1
security passwords min-length 10
enable secret class12345
service password-encryption
banner motd #Authorized access only!#
ip domain-name skills.lab
username admin secret Admin12345
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
login block-for 120 attempts 3 within 60
line console 0
 password cisco12345
 login
 logging synchronous
 transport preferred none
line vty 0 4
 login local
 transport input ssh
 transport preferred none
 exec-timeout 5 0
 exit
```

**Note for R1:** don't use `no ip domain-lookup` on R1, because the DNS server in Part 5 may stop answering. `transport preferred none` stops a typo being treated as "telnet to this hostname". With domain lookup on, a typo still tries DNS, but R1 is its own DNS server, so the lookup fails quickly.

### S1 (S2 is the same with hostname S2)

```
enable
configure terminal
hostname S1
no ip domain-lookup
enable secret class12345
service password-encryption
banner motd #Authorized access only!#
ip domain-name skills.lab
username admin secret Admin12345
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 password cisco12345
 login
 logging synchronous
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
 exit
```

Bonus security (good to mention): shut down unused switch ports with `interface range f0/1-5, f0/7-24` → `shutdown`.

1. `enable password` is stored in plain text (type 7 at best, with encryption on). `enable secret` is a hash (type 5, 8 or 9). If both are set, **secret wins**.
2. It turns plain-text passwords in the config into type 7, which stops someone reading them over your shoulder or from a printout. Type 7 is trivially reversible, and it does **not** encrypt traffic (Telnet still sends passwords in clear).
3. A hostname other than the default (`Router`/`Switch`) and an `ip domain-name`. The key is named after the FQDN (`R1.skills.lab`).
4. SSH encrypts the whole session (login included); Telnet sends everything in clear text. SSH = TCP 22, Telnet = TCP 23.

## Part 4: Interfaces

### R1

```
ipv6 unicast-routing
interface g0/0/1
 description LAN A - staff (S1)
 ip address 10.0.0.1 255.255.255.192
 ipv6 address 2001:db8:acad:a::1/64
 ipv6 address fe80::1 link-local
 no shutdown
interface g0/0/0
 description LAN B - servers (S2)
 ip address 10.0.0.65 255.255.255.224
 ipv6 address 2001:db8:acad:b::1/64
 ipv6 address fe80::1 link-local
 no shutdown
 end
copy running-config startup-config
```

### S1 / S2

```
interface vlan 1
 ip address 10.0.0.2 255.255.255.192        (S2: 10.0.0.66 255.255.255.224)
 no shutdown
 exit
ip default-gateway 10.0.0.1                 (S2: 10.0.0.65)
end
copy running-config startup-config
```

Optional switch IPv6: `sdm prefer ?` shows the templates (usually `sdm prefer dual-ipv4-and-ipv6 default`, or `lanbase-routing` on newer images) → `reload` → `interface vlan 1` → `ipv6 address 2001:db8:acad:a::2/64`.

### PC-A static (administrator cmd; get the adapter name from `ipconfig` or `netsh interface show interface`)

```
netsh interface ipv4 set address name="Ethernet" static 10.0.0.10 255.255.255.192 10.0.0.1
netsh interface ipv4 set dnsservers name="Ethernet" static 10.0.0.1 primary
```

### Five or more show commands (any five, with what they prove)

| Command | What it proves |
| --- | --- |
| `show ip interface brief` (R1, S1) | Addresses right, interfaces up/up |
| `show ipv6 interface brief` (R1) | GUA + fe80::1 on both interfaces |
| `show ip route` / `show ipv6 route` (R1) | C and L routes for both LANs |
| `show running-config` (any) | Passwords hashed, SSH lines, banner |
| `show ip ssh` (any) | SSH enabled, version 2.0 |
| `show interfaces g0/0/1` (R1) | Up, MAC address, duplex/speed, errors |
| `show cdp neighbors` (R1) | S1 and S2 on the right ports |
| `show mac address-table` (S1) | PC-A and R1 learned on the right ports |
| `show vlan brief` / `show interfaces status` (S1) | Ports in VLAN 1, connected |

1. **C** = the connected network (the whole subnet, e.g. 10.0.0.0/26). **L** = local, the router's own address as a /32 (e.g. 10.0.0.1/32). An interface that is up with an address gives both: one to route to the subnet, one for packets meant for the router itself.
2. A Layer 2 switch doesn't route; its SVI behaves like a host. It needs a gateway only so it can **reply** to management traffic (SSH, ping) from other subnets.
3. Admin down/down = `shutdown` was entered → `no shutdown`. Up/down = Layer 2 problem (encapsulation, keepalives, the far end's protocol). Down/down = no physical link: cable, wrong port, or the other end is off.
4. A link-local address only has to be unique on its own link, and routers never forward `fe80::/10`. Each router interface is a different link, so reusing `fe80::1` causes no conflict.

## Part 5: Services

```
ip dhcp excluded-address 10.0.0.1 10.0.0.10
ip dhcp pool LAN-A
 network 10.0.0.0 255.255.255.192
 default-router 10.0.0.1
 dns-server 10.0.0.1
 domain-name skills.lab
 exit
ip dns server
ip host www.skills.lab 10.0.0.65
ip host r1.skills.lab 10.0.0.1
ip host s2.skills.lab 10.0.0.66
ip http server
ip http authentication local
end
copy running-config startup-config
```

Verify on R1: `show ip dhcp pool`, `show ip dhcp binding`, `show ip dhcp server statistics`, `show hosts`.

PC-A back to DHCP:

```
netsh interface ipv4 set address name="Ethernet" source=dhcp
netsh interface ipv4 set dnsservers name="Ethernet" source=dhcp
ipconfig /renew
```

Expected: 10.0.0.11 (the first address that isn't excluded), gateway .1, DNS .1, a lease of 1 day (the default).

1. Otherwise DHCP could hand out the router's or switch's address, which causes a duplicate-address conflict. (IOS pings an address before offering it and logs a conflict, but you must not rely on that.)
2. APIPA: no DHCP server answered. Check (a) the physical link (cable, switch port up, PC-A in the right VLAN) and (b) the DHCP server: the pool's `network` statement, R1 G0/0/1 up/up, `show ip dhcp pool`.
3. The DHCP Discover is a **broadcast** (255.255.255.255), and routers don't forward broadcasts. Fix: `ip helper-address <server IP>` on **R1 G0/0/1**, the interface facing the clients. R1 then relays the request to the server as unicast (DHCP relay).
4. All three are at the **Application layer**. DHCP = UDP 67 (server) / 68 (client). DNS = UDP 53 for queries (TCP 53 for zone transfers and large replies). HTTP = TCP 80.

## Part 6: Windows Tests

| # | Command | Expected | Layer |
| --- | --- | --- | --- |
| 1 | `ipconfig /all` | MAC, DHCP enabled, DHCP server .1, lease, DNS .1, IPv6 GUA + temporary + link-local, gateway .1 and fe80::1 | Shows Network access + Internet settings |
| 2 | `ping 127.0.0.1` and `ping ::1` | Replies | The PC's own TCP/IP stack |
| 3 | `ping 10.0.0.1` | Replies (TTL=255) | Internet (proves Network access too) |
| 4 | `ping 10.0.0.65`, `ping 10.0.0.66` | Replies | Internet: routing across R1 works |
| 5 | `ping -6 2001:db8:acad:b::1` | Replies | Internet (IPv6) |
| 6 | `tracert -d 10.0.0.66` | 2 lines: 10.0.0.1, then 10.0.0.66 | Internet (ICMP Time Exceeded) |
| 7 | `nslookup www.skills.lab 10.0.0.1` | Address 10.0.0.65 | Application (DNS) |
| 8 | `ipconfig /displaydns` then `ipconfig /flushdns` | Cached www.skills.lab, then emptied | Application (DNS client) |
| 9 | PowerShell: `Test-NetConnection www.skills.lab -Port 80` | `TcpTestSucceeded : True` | Transport (TCP port open) |
| 10 | Browser `http://www.skills.lab`, or `curl -u admin:Admin12345 http://www.skills.lab` | Login box, then page (IOS-XE may redirect; any HTTP status code proves HTTP works) | Application (HTTP) |
| 11 | `ssh admin@10.0.0.1` (or PuTTY → SSH) | Banner, password prompt, `R1>` | Application (SSH) |
| 12 | `netstat -an \| findstr :22` (or `netstat -ano`) | `TCP 10.0.0.11:5xxxx 10.0.0.1:22 ESTABLISHED` | Transport |
| 13 | On R1: `ping 10.0.0.11` | Usually **fails**: the Windows firewall drops inbound echo requests. R1's ARP entry for PC-A still appears, so Layers 1–2 are fine. Fix: `netsh advfirewall firewall add rule name="ICMPv4 in" protocol=icmpv4:8,any dir=in action=allow` | Internet (blocked by host firewall) |
| 14 | `ping -n 20 -l 1000 10.0.0.66` | 20 replies, 1000 bytes | Internet |

Windows SSH client vs old IOS: if you get "no matching key exchange method / host key type", use
`ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa admin@10.0.0.1`, or simply use PuTTY.

1. Network access and Internet layers are fine up to the gateway. The problem is DNS (Application layer): check the DNS server address in `ipconfig /all`, `ip dns server` and the `ip host` entries on R1 (`show hosts`), and try `nslookup` with an explicit server.
2. Layers 1–3 and DNS work, so the web service is the problem: `ip http server` is missing, or port 80 is blocked. Proof: `Test-NetConnection www.skills.lab -Port 80` shows False; Wireshark shows the SYN answered with RST, ACK.
3. R1 is PC-A's default gateway, so it is the first router (Layer 3 hop). S1 is Layer 2 and never touches the TTL, so it doesn't appear. Each hop whose TTL reaches 0 sends **ICMP Time Exceeded (type 11)**; the destination sends **Echo Reply (type 0)**.
4. Nothing is broken. nslookup first does a reverse (PTR) lookup of the DNS server's IP, and when no PTR exists it prints UnKnown. (If it shows `r1.skills.lab`, R1 answered the PTR from its `ip host` table.)

## Part 7: Tables

| # | Command | Answer |
| --- | --- | --- |
| 1 | `ipconfig /all` (or `getmac`) on PC-A | Physical Address `aa-bb-cc-dd-ee-ff` |
| 2 | `show mac address-table` on S1 | PC-A's MAC on Fa0/6; on Gi0/1 the MAC of **R1 G0/0/1** (nothing from LAN B: the router ends the Layer 2 domain) |
| 3 | `arp -a` on PC-A vs `show interfaces g0/0/1` on R1 | 10.0.0.1 dynamic = R1 G0/0/1's MAC (Windows writes `aa-bb-cc…`, Cisco writes `aabb.cc..`) |
| 4 | `show ip arp` on R1 | PC-A's IP + MAC, Age in minutes (`-` = R1's own interface) |
| 5 | `route print` (or `netstat -r`) on PC-A | `0.0.0.0 0.0.0.0 10.0.0.1 10.0.0.11 <metric>` |
| 6 | `show ip route` on R1 | C 10.0.0.0/26 G0/0/1 · L 10.0.0.1/32 · C 10.0.0.64/27 G0/0/0 · L 10.0.0.65/32 · "Gateway of last resort is not set" |
| 7 | `show ip dhcp binding` on R1 | 10.0.0.11, client ID `01` + PC-A's MAC, lease expiry, type Automatic |
| 8 | `show ipv6 neighbors` on R1 | PC-A's fe80:: and 2001:db8:acad:a:: addresses with its MAC, state REACH/STALE |
| 9 | `show users`, `show ssh`, `show ip ssh` on R1 | vty 0 admin from 10.0.0.11; SSH version 2.0 |
| 10 | `show control-plane host open-ports` (or `show ip sockets` / `show tcp brief all`) on R1 | TCP 22, TCP 80, UDP 53, UDP 67 |
| 11 | `show cdp neighbors` on R1 | S1 on local Gig0/0/1 (its port Gig0/1); S2 on local Gig0/0/0 |
| 12 | `netstat -an` / `netstat -ano` on PC-A | LISTENING (e.g. 135, 445) and ESTABLISHED to 10.0.0.1:22 |

1. **ARP table** (PC, router): IP → MAC. It links the Internet layer to the Network access layer (Module 9). **MAC address table** (switch): MAC → port, Network access layer (Layer 2).
2. `clear mac address-table dynamic` empties it. The next frames from PC-A and from R1 are learned again by their **source MAC** on the port they came in on.
3. S2 is in another network. PC-A sends every frame for S2 to its gateway's MAC, and only R1 ARPs for S2 (on LAN B).
4. ICMPv6 Neighbor Discovery: a Neighbor Solicitation goes to the **solicited-node multicast** address `ff02::1:ffXX:XXXX` (last 24 bits of the target), and the Neighbor Advertisement comes back as unicast.

## Part 8: Wireshark

**Capture 1** (`arp -d *` as administrator; filter `arp || icmp`)
- ARP request to `ff:ff:ff:ff:ff:ff` (broadcast): PC-A doesn't know the gateway's MAC yet. The reply comes back **unicast** to PC-A.
- Echo request = type 8 code 0; echo reply = type 0 code 0.
- TTL = 255: Cisco IOS starts at 255 (Windows starts at 128, Linux at 64), so 255 means the reply came from a router 0 hops away.
- Encapsulation: Ethernet II (dst MAC, src MAC, Type 0x0800) → IPv4 (protocol 1) → ICMP → data, plus the FCS trailer (Wireshark usually hides it).

**Capture 2** (filter `dhcp`; older Wireshark uses `bootp`)
- Release (from `/release`), then **Discover → Offer → Request → ACK** (DORA).
- Discover: `0.0.0.0:68 → 255.255.255.255:67`.
- Source 0.0.0.0 because PC-A has no address yet.
- Option 3 = Router, option 6 = DNS, option 51 = lease time (also 1 = mask, 15 = domain name, 53 = message type, 54 = server ID).
- `/renew` alone: only **Request + ACK**, sent unicast, because the client still has a valid lease and just extends it.

**Capture 3** (`ipconfig /flushdns`; filter `dns`)
- UDP, server port 53, client port random.
- PTR (reverse lookup of the server: `1.0.0.10.in-addr.arpa`), then A and AAAA for www.skills.lab: Windows asks for IPv4 and IPv6. The AAAA gets no answer, because there is no IPv6 entry. You may also see `www.skills.lab.skills.lab`, because nslookup can append the DNS suffix; typing `www.skills.lab.` with a final dot stops that.
- The **Transaction ID** matches a response to its query.
- Answer: `www.skills.lab`, type A, class IN, 10.0.0.65, TTL as shown.

**Capture 4** (filter `tcp.port == 80`; `http` alone hides the handshake)
- SYN (Seq=0) → SYN, ACK (Seq=0, Ack=1) → ACK (Seq=1, Ack=1).
- The client port (49152–65535 on Windows) is ephemeral; the server port is 80.
- `GET /`, first answer **401 Unauthorized** (login required), then 200 OK or a 3xx redirect after logging in.
- Follow TCP Stream shows `Authorization: Basic YWRtaW46QWRtaW4xMjM0NQ==`, which is just Base64 of `admin:Admin12345`; Wireshark even decodes it. HTTP is clear text, so use HTTPS.
- Closing: FIN, ACK from each side, each one ACKed (sometimes RST instead).

**Capture 5** (on R1 `line vty 0 4` → `transport input ssh telnet`; afterwards back to `transport input ssh`)
- Filters `telnet` (or `tcp.port == 23`) and `ssh` (or `tcp.port == 22`).
- Telnet: the banner, the username and the password, all readable, each typed character in its own segment.
- SSH: only the version strings (`SSH-2.0-Cisco-1.25`, `SSH-2.0-PuTTY…`) and the key-exchange algorithm lists are readable; everything after the key exchange is encrypted.

**Capture 6** (filter `icmpv6`)
- RS = type 133 from PC-A to `ff02::2` (all routers). RA = type 134 from `fe80::1` to `ff02::1` (all nodes).
- The RA carries the prefix `2001:db8:acad:a::/64` with the A (autonomous) flag set, so the host uses SLAAC, and M = 0, O = 0 (no DHCPv6). The source fe80::1 becomes the default gateway.
- NS (135) / NA (136): **DAD** (an NS from `::` asking about PC-A's new address) and **address resolution** (finding R1's MAC before the ping). Echo request = 128, reply = 129.

## Part 9: Theory Answers

1. Switch by MAC = Network access · R1 choosing the exit = Internet · source port = Transport · `GET /` = Application · bits = Network access (the physical part).
2. Application = data · Transport = segment (TCP) / datagram (UDP) · Internet = packet · Network access = frame (bits on the medium).
3. SSH TCP · DNS query UDP · DHCP UDP · HTTP TCP · TFTP UDP · Telnet TCP. DHCP uses UDP because the client has no IP address yet, has to broadcast, and the exchange is a simple request/reply; TCP needs a connection between two known addresses.
4. DHCP 67/68 · DNS 53 · HTTP 80 · HTTPS 443 · SSH 22 · Telnet 23 · FTP 20/21 · TFTP 69.
5. A **capture filter** is set *before* capturing (BPF syntax, e.g. `host 10.0.0.1`, `port 53`), and packets it drops are lost for good. A **display filter** is applied *after* (e.g. `ip.addr == 10.0.0.1`, `dns`) and only hides packets; you can change it any time.
6. MAC addresses only matter on one link: R1 strips the frame and builds a new one with its own exit MAC as the source and the next hop's MAC as the destination. IP addresses are end-to-end (unless NAT is used).
7. (a) The far device's interface is down or has a wrong address/mask (`show ip interface brief`). (b) The far host has a missing or wrong default gateway, so the reply can't come back. (c) A host firewall or ACL is blocking ICMP. (A missing route matters once there is more than one router.)
8. DNS: a wrong or missing DNS server on the PC, or the DNS server isn't answering. Prove it with `ipconfig /all` (DNS server) and `nslookup <name>`.
9. Top-down, bottom-up, divide-and-conquer, follow-the-path, substitution, comparison, educated guess. Divide-and-conquer usually starts with a ping (Layer 3), then goes up or down depending on the result.
10. It learns the **source MAC + incoming port** of every frame. It **floods** a frame for an unknown destination out every port except the one it came in on (same VLAN). Entries age out after 300 s.
11. SLAAC: the host builds its address from the RA prefix. Stateless DHCPv6: address by SLAAC, DNS from a DHCPv6 server. Stateful DHCPv6: address + DNS from the DHCPv6 server. The **default gateway always comes from the RA**.
12. Ping only tests the Internet layer (ICMP). The web server could be stopped or its port blocked while ping still works, so test the Transport layer (`Test-NetConnection -Port 80`) and the Application layer (browser, curl, nslookup).

### Fault-finding round

| Fault | Symptom | Test that shows it | Layer | Fix |
| --- | --- | --- | --- | --- |
| `shutdown` on R1 G0/0/0 | LAN B unreachable, gateway fine | `tracert` stops at R1 (or "destination host unreachable"); `show ip int brief` admin down | Physical / Network access | `no shutdown` |
| Wrong mask / no gateway on S2 | PC-A can't ping S2, R1 can | `show ip int brief`, `show run \| include default-gateway` on S2 | Internet | Correct the mask / `ip default-gateway 10.0.0.65` |
| DHCP pool removed / wrong default-router | APIPA, or an address but no route out | `ipconfig /all`, `show ip dhcp pool` | Application (DHCP) | Recreate / fix the pool, `ipconfig /renew` |
| `no ip dns server` / wrong `ip host` | Ping by IP OK, by name fails / wrong address | `nslookup www.skills.lab`, `show hosts` | Application (DNS) | `ip dns server`, fix the entry, `ipconfig /flushdns` |
| VTY `transport input telnet` | SSH "connection refused" | `Test-NetConnection 10.0.0.1 -Port 22` False; `show run \| section vty` | Application / Transport | `transport input ssh` |
| Windows firewall blocks ICMP | R1 can't ping PC-A, but PC-A pings everything | `show ip arp` on R1 has PC-A (so Layer 2 is fine) | Host firewall | Add the ICMPv4 inbound rule |
| PC-A port in VLAN 99 | APIPA, can't ping the gateway | `show vlan brief`, `show mac address-table` on S1 | Network access | `switchport access vlan 1` |

## Extension: R2 as "ISP"

```
R2(config)# interface g0/0/1
R2(config-if)# ip address 10.0.0.68 255.255.255.224
R2(config-if)# ipv6 address 2001:db8:acad:b::2/64
R2(config-if)# no shutdown
R2(config)# interface loopback0
R2(config-if)# ip address 209.165.201.1 255.255.255.224
R2(config-if)# ipv6 address 2001:db8:acad:ff::1/64
R2(config)# ip route 10.0.0.0 255.255.255.192 10.0.0.65
R2(config)# ipv6 unicast-routing
R2(config)# ipv6 route 2001:db8:acad:a::/64 2001:db8:acad:b::1

R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.68
R1(config)# ipv6 route ::/0 2001:db8:acad:b::2
R1(config)# ip host isp.skills.lab 209.165.201.1
```

`show ip route` on R1 now shows `S* 0.0.0.0/0 [1/0] via 10.0.0.68` and "Gateway of last resort is 10.0.0.68". `tracert isp.skills.lab` from PC-A = 2 hops (R1, then 209.165.201.1). Without the route back on R2, the pings fail: the request arrives, but R2 doesn't know where LAN A is.
