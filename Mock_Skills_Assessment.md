# Mock Skills Assessment: Build, Configure, Test and Analyse a Small Network

**Course:** Network Technologies, CCNA 1 (ITN v7), Modules 1–17
**Time:** 120 minutes · **Points:** 100 · **Allowed:** your own notes and command list only (no Google, AI or Cisco material)

Fill in every **Answer:** line and table cell as you go. The examiner will ask you to *show* things on the devices, so leave the windows open. Answers and the rubric are in `Mock_Skills_Answer_Key.md`; don't open it until you have finished.

## Objectives

- Part 1: Plan the addressing (VLSM subnetting, IPv4 and IPv6)
- Part 2: Cable the network and open console connections
- Part 3: Configure basic settings and secure the devices (passwords, SSH)
- Part 4: Configure IPv4 and IPv6 on interfaces
- Part 5: Configure network services on R1 (DHCP, DNS, WWW)
- Part 6: Test from the Windows command line (Internet layer and Application layer)
- Part 7: Find information in the device and host tables
- Part 8: Capture and analyse traffic with Wireshark
- Part 9: Troubleshooting and theory questions
- Extension (not scored): add a second router as an "ISP"

## Background / Scenario

A small office needs a network with two LANs. **LAN A** is the staff LAN: the lab VM (PC-A) sits here and gets its address from DHCP. **LAN B** is the server LAN. R1 plays the server role: it hands out addresses (DHCP), resolves names (DNS) and serves a web page (HTTP) at `www.skills.lab`.

You must build the network, configure and secure every device, then show with tests and Wireshark captures that it works. You must also say *why* it works: which TCP/IP layer, which protocol, which port, which table.

## Topology

```
                      LAN A (staff)                          LAN B (servers)
                      50 hosts                               25 hosts

 PC-A (lab VM) ---- F0/6 [ S1 ] G0/1 ---- G0/0/1 [ R1 ] G0/0/0 ---- G0/1 [ S2 ] F0/6 ---- PC-B (optional)
   DHCP client                                DHCP / DNS / WWW
                                                                                  |
                                                                    (Extension: R2 G0/0/1 on S2 F0/5)
```

Notes:
- Your lab routers may be a 4321 (ports `G0/0/0`, `G0/0/1`) or an older model (`G0/0`, `G0/1`). Check with `show ip interface brief` and adjust the names everywhere.
- If you have no second PC, leave PC-B out. S2's management address and R1's G0/0/0 address are then your LAN B test targets.
- Console cable: from the VM's COM/USB port to the **Console** port of the device you are configuring.

## Required Resources

- 1 router (Cisco 4321 or similar), 2 switches (Cisco 2960 or similar)
- Lab VM with Windows, PuTTY/Tera Term and Wireshark
- Console cable, Ethernet straight-through cables
- Your notes and command list

---

## Part 1: Plan the Addressing (12 points)

### Step 1: Subnet the IPv4 network (VLSM)

You get **10.0.0.0/24**. Subnet it with VLSM: give the largest subnet the first addresses, then the next largest, and so on. Leave room for one future point-to-point link (2 hosts).

| Subnet | Hosts needed | Network / prefix | Subnet mask | First usable | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| LAN A (staff) | 50 | | | | | |
| LAN B (servers) | 25 | | | | | |
| Future R1–R2 link | 2 | | | | | |

**Questions**
1. How many host bits does LAN A need, and why not one fewer? **Answer:**
2. How many usable addresses are left over in LAN B after the 25 hosts? **Answer:**
3. Write the LAN A mask in binary (last octet only). **Answer:**

### Step 1b: If the teacher gives you the whole 10.0.0.0/8

1. What kind of address is 10.0.0.0/8 (class, public or private, which range)? **Answer:**
2. How many /24 subnets fit in 10.0.0.0/8? How many /26 subnets? **Answer:**
3. Write the network address of the 3rd /24 subnet and of the 300th /24 subnet. **Answer:**
4. Going from /8 to LAN A's /26, how many bits did you borrow? Does LAN A's network address or mask change? **Answer:**
5. A host has the address 10.1.2.200/26. Give its network address, broadcast address and range of usable hosts. **Answer:**

### Step 2: Fill in the addressing table

Rules: the router takes the **first** usable address in each LAN, and the switch takes the **second**. In LAN A, addresses up to **.10** are reserved for static devices; DHCP hands out the rest.

IPv6: LAN A = `2001:db8:acad:a::/64`, LAN B = `2001:db8:acad:b::/64`. The router uses `::1` and the link-local `fe80::1` on both interfaces.

| Device | Interface | IPv4 address | Subnet mask | Default gateway | IPv6 address / prefix | IPv6 link-local |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | G0/0/1 (LAN A) | | | N/A | | fe80::1 |
| R1 | G0/0/0 (LAN B) | | | N/A | | fe80::1 |
| S1 | VLAN 1 | | | | (optional) | |
| S2 | VLAN 1 | | | | (optional) | |
| PC-A | NIC | DHCP (static first: .10) | | | SLAAC | auto (EUI-64 or random) |
| PC-B | NIC | first free host in LAN B after the switch | | | static `::10` | auto |

---

## Part 2: Cable the Network and Open Console Connections (4 points)

### Step 1: Reset the devices

On every device, through the console:
- Router: erase the startup configuration and reload.
- Switch: erase the startup configuration, **delete `vlan.dat`** from flash, and reload.
- Answer "no" to the initial configuration dialog.

### Step 2: Cable the network as shown in the topology

### Step 3: Open a console session

1. Find the COM port number in Windows **Device Manager → Ports (COM & LPT)**.
2. In PuTTY choose **Serial**, set the COM port, then **9600** baud, 8 data bits, no parity, 1 stop bit, no flow control.

**Questions**
1. Why does a console connection still work when the device has no IP address at all? **Answer:**
2. Which cable type connects PC-A to S1, and which connects S1 to R1? Would a "wrong" cable still work today? Why? **Answer:**
3. What do the colours of the switch port LEDs tell you while the link comes up? **Answer:**

---

## Part 3: Basic Settings and Device Security (12 points)

Do this on **R1, S1 and S2**.

| Setting | Value |
| --- | --- |
| Hostname | R1 / S1 / S2 |
| Privileged EXEC password (hashed) | `class12345` |
| Console password | `cisco12345` |
| Encrypt plaintext passwords | yes |
| Banner MOTD | `Authorized access only!` |
| Stop typos being looked up as hostnames | yes (see the note below for R1) |
| Domain name | `skills.lab` |
| Local user | `admin`, secret `Admin12345` |
| RSA key | 2048 bits |
| SSH version | 2 |
| VTY lines | local login, **SSH only**, logout after 5 minutes idle (router `0 4`, switch `0 15`) |
| Minimum password length (R1) | 10 |
| Block logins (R1) | 120 s after 3 failed attempts in 60 s |

**Note for R1:** R1 will be a DNS server in Part 5. Find a way to stop typos hanging the console that doesn't stop DNS working. *Hint:* the router treats an unknown word as a hostname to Telnet to.

**Questions**
1. What is the difference between `enable password` and `enable secret`? Which wins if both are set? **Answer:**
2. What does `service password-encryption` protect against, and what does it **not** protect against? **Answer:**
3. Which two settings must exist before `crypto key generate rsa` will work, and why? **Answer:**
4. Why is SSH preferred over Telnet? Name the port numbers of both. **Answer:**

---

## Part 4: Interfaces, IPv4 and IPv6 (12 points)

### Step 1: Configure R1

- Give each interface a `description`, its IPv4 address, its IPv6 GUA and the link-local `fe80::1`. Then bring it up.
- Turn on IPv6 routing so R1 sends Router Advertisements (RAs).

### Step 2: Configure the switches

- Give S1 and S2 their VLAN 1 management address and their default gateway.
- *(Optional)* IPv6 on a 2960 SVI: the switch must first run a dual-stack SDM template (needs a reload).

### Step 3: Configure PC-A with a static address first

Give PC-A a static address of `10.0.0.10` with the correct mask, gateway and DNS server. Use either the GUI (`ncpa.cpl`) or `netsh` in an **administrator** command prompt. You switch it to DHCP in Part 5.

### Step 4: Verify with at least five show commands

Fill in the table with what you see:

| Command (on which device) | What you checked / what you saw |
| --- | --- |
| | |
| | |
| | |
| | |
| | |

**Questions**
1. In `show ip route` on R1, what is the difference between a **C** route and an **L** route? Why does every interface give one of each? **Answer:**
2. Why does a switch need a default gateway but not a routing table? **Answer:**
3. An interface shows `administratively down / down`, another `up / down`, a third `down / down`. Give the likely cause of each. **Answer:**
4. Why do both router interfaces use the same link-local address `fe80::1` without a conflict? **Answer:**

---

## Part 5: Network Services on R1 (14 points)

### Step 1: DHCP server for LAN A

- Exclude `10.0.0.1`–`10.0.0.10`.
- Pool name `LAN-A`: the network, default router `10.0.0.1`, DNS server `10.0.0.1`, domain name `skills.lab`.

### Step 2: DNS server

- Make R1 answer DNS queries.
- Static host entries:

| Name | Address |
| --- | --- |
| `www.skills.lab` | R1 G0/0/0 (LAN B) IPv4 address |
| `r1.skills.lab` | R1 G0/0/1 (LAN A) IPv4 address |
| `s2.skills.lab` | S2 VLAN 1 address |

### Step 3: WWW server

Turn on R1's HTTP server and make it ask for the local user from Part 3.

### Step 4: Switch PC-A to DHCP

Set PC-A back to "obtain automatically" for both address and DNS, then renew the lease.

**Answer:** the IPv4 address PC-A received: ________ · gateway: ________ · DNS server: ________ · lease expires: ________

**Questions**
1. Why must the router's own addresses be excluded from the pool? **Answer:**
2. PC-A shows `169.254.x.x`. What does that tell you, and which two things do you check first? **Answer:**
3. The company moves DHCP from R1 to a Windows server in LAN B. Now the PCs in LAN A get no address, even though the server has a correct pool for LAN A. Why? Which command on R1 fixes it, and on which interface? **Answer:**
4. At which TCP/IP layer do DHCP, DNS and HTTP work? Which transport protocol and port does each one use? **Answer:**

---

## Part 6: Test From the Windows Command Line (12 points)

Use **cmd** on PC-A (as administrator where needed). For each test, write the command, the result, and the **TCP/IP layer** it proves.

| # | Test | Command you used | Result | Layer proven |
| --- | --- | --- | --- | --- |
| 1 | Show the full IP configuration (MAC, DHCP server, lease, DNS, IPv6) | | | |
| 2 | TCP/IP stack on the PC itself (IPv4 and IPv6) | | | |
| 3 | Reach the default gateway (IPv4) | | | |
| 4 | Reach the far LAN: R1 G0/0/0 and S2 | | | |
| 5 | Reach R1 over IPv6 (GUA on LAN B) | | | |
| 6 | Show the path to S2 (how many hops?) | | | |
| 7 | Resolve `www.skills.lab` with R1 as the DNS server | | | |
| 8 | Show the DNS cache, then clear it | | | |
| 9 | Prove TCP port 80 is open on `www.skills.lab` without a browser | | | |
| 10 | Load the web page (browser or `curl`) and log in | | | |
| 11 | Open an SSH session to R1 as `admin` | | | |
| 12 | While SSH is open, show the TCP connection and its state on PC-A | | | |
| 13 | From R1, ping PC-A. Does it work? If not, why, and how do you fix it? | | | |
| 14 | Send 20 pings of 1000 bytes to S2 | | | |

**Questions**
1. Test 3 works but test 7 fails. Which layers do you now know are fine, and where do you look next? **Answer:**
2. `ping www.skills.lab` works but the browser can't open the page. What is the problem likely to be, and what test proves it? **Answer:**
3. Why does `tracert` to S2 show R1 as the first hop? Which ICMP message does each hop send back? **Answer:**
4. `nslookup` prints `Server: UnKnown` before the answer. Is something broken? **Answer:**

---

## Part 7: Find Information in the Tables (10 points)

Fill in each row from the real devices. Say which command you used.

| # | Question | Command (device) | Answer |
| --- | --- | --- | --- |
| 1 | PC-A's MAC address | | |
| 2 | Which S1 port has PC-A's MAC? Which MAC sits on S1's uplink port G0/1, and whose is it? | | |
| 3 | Which MAC does PC-A have for its default gateway? Does it match R1 G0/0/1? | | |
| 4 | Which MAC does R1 have for PC-A? How old is the entry? | | |
| 5 | PC-A's default route (0.0.0.0) and its metric | | |
| 6 | R1's routing table: list every route and its code | | |
| 7 | The DHCP lease R1 gave PC-A (IP, client ID/MAC, lease expiry) | | |
| 8 | R1's IPv6 neighbor for PC-A (link-local and GUA) | | |
| 9 | Who is logged in to R1 over SSH right now? Which SSH version? | | |
| 10 | Which TCP/UDP ports is R1 listening on? (look for 22, 53, 80) | | |
| 11 | Which neighbouring Cisco devices does R1 see, and on which ports? | | |
| 12 | Which ports are open/listening on PC-A, and which connections are established? | | |

**Questions**
1. Which table maps **IP → MAC**, and which maps **MAC → port**? Which TCP/IP layer does each belong to? **Answer:**
2. Clear the MAC table on S1 and ping from PC-A again. What happens to the table, and why? **Answer:**
3. Why does PC-A's ARP table never hold S2's MAC address, even though it pings S2 successfully? **Answer:**
4. What replaces ARP in IPv6, and which addresses does it send to? **Answer:**

---

## Part 8: Wireshark Capture and Analysis (14 points)

Start Wireshark on PC-A's Ethernet interface. For each capture, write the **display filter** you used and answer the questions. Keep the captures open; the examiner may ask you to show a packet.

### Capture 1: ARP and ICMP

Clear the ARP table on PC-A, start the capture, then ping the default gateway.

| Question | Answer |
| --- | --- |
| Display filter | |
| Destination MAC of the ARP request, and why | |
| Is the ARP reply broadcast or unicast? | |
| ICMP type/code of the request and of the reply | |
| TTL in the reply from R1 (and what it tells you about the sender) | |
| Draw the encapsulation of one ICMP echo request: which headers, in which order? | |

### Capture 2: DHCP

Capture while running `ipconfig /release` and then `ipconfig /renew`.

| Question | Answer |
| --- | --- |
| Display filter | |
| The four messages in order (name each one) | |
| Source and destination IP and port of the Discover | |
| Why is the Discover's source IP 0.0.0.0? | |
| Which DHCP options carry the gateway, DNS server and lease time? | |
| Run only `ipconfig /renew` (without release). How many DHCP messages now, and why? | |

### Capture 3: DNS

Clear the DNS cache, then run `nslookup www.skills.lab`.

| Question | Answer |
| --- | --- |
| Display filter | |
| Transport protocol and port | |
| Query type(s) you see (A, AAAA, PTR?) and why more than one | |
| How does the client match a response to its query? | |
| The answer section: name, type, address, TTL | |

### Capture 4: HTTP and the TCP three-way handshake

Open `http://www.skills.lab` in the browser (or with `curl`).

| Question | Answer |
| --- | --- |
| Display filter | |
| The three handshake segments: flags, and the relative SEQ/ACK numbers | |
| Client port vs server port: which one is ephemeral? | |
| HTTP method, and the first status code returned | |
| Right-click → Follow → TCP Stream: can you read the username/password? What does this tell you about HTTP? | |
| How is the connection closed (which flags)? | |

### Capture 5: Telnet vs SSH

On R1, **temporarily** allow Telnet on the VTY lines. Capture a Telnet login and then an SSH login from PC-A. Use PuTTY for both, since Windows may not have a Telnet client. Afterwards set the VTY lines back to SSH only.

| Question | Answer |
| --- | --- |
| Display filters for each | |
| What does Follow TCP Stream show for Telnet? | |
| What does it show for SSH? Which part of the SSH session is still readable? | |

### Capture 6: IPv6 (ICMPv6)

Disable and re-enable PC-A's network adapter, then `ping -6` R1's LAN B GUA.

| Question | Answer |
| --- | --- |
| Display filter | |
| Find a Router Solicitation and a Router Advertisement: ICMPv6 types and destination addresses | |
| Which prefix and which flags are in the RA? | |
| Find a Neighbor Solicitation / Advertisement: what job do they do here? | |

---

## Part 9: Troubleshooting and Theory, Oral Questions (10 points)

The examiner asks some of these. Answer out loud, briefly.

1. At which TCP/IP layer does each of these happen: a switch forwarding by MAC; R1 choosing an exit interface; PC-A choosing source port 51234; a browser sending `GET /`; the bits on the cable?
2. Name the PDU at each TCP/IP layer.
3. TCP or UDP: SSH, DNS query, DHCP, HTTP, TFTP, Telnet. Why does DHCP use UDP?
4. What are the well-known server ports of DHCP, DNS, HTTP, HTTPS, SSH, Telnet, FTP, TFTP?
5. What are the differences between a **capture filter** and a **display filter** in Wireshark?
6. In a ping, why is the **source MAC** changed by R1 but the **source IP** is not?
7. A PC can ping its gateway but not the far LAN. List three causes in order of likelihood.
8. A PC can ping by IP but not by name. What is broken, and which command proves it?
9. Name the troubleshooting approaches (top-down, bottom-up, divide-and-conquer…) and say which one you used today.
10. How does a switch fill its MAC table, and what does it do with a frame for an unknown MAC?
11. SLAAC vs stateless DHCPv6 vs stateful DHCPv6: who gives the address, and who gives the DNS server?
12. Why is `ping` alone not enough to prove that a web service works?

### Fault-finding round (examiner breaks something, you find and fix it)

For practice, ask someone to change **one** of these without telling you, or do it yourself and wait a while before you look. Then find the fault using only tests and show commands:

- `shutdown` on R1 G0/0/0
- Wrong mask on S2 VLAN 1, or S2's default gateway removed
- `no ip dhcp pool LAN-A` / wrong `default-router` in the pool
- `no ip dns server`, or a wrong `ip host` entry
- `transport input telnet` on R1's VTY lines (SSH refused)
- PC-A's Windows firewall blocking ICMP
- PC-A cable moved to another S1 port, or into the wrong VLAN (`switchport access vlan 99`)

Write for each: **symptom → test that showed it → layer → fix.**

---

## Extension (not scored): Add R2 as an "ISP"

1. Connect R2 G0/0/1 to S2 F0/5 and give it the next free LAN B address.
2. On R2, create `interface Loopback0` with `209.165.201.1/27` as the "Internet server".
3. On R1, add an IPv4 default route to R2. On R2, add a static route back to LAN A through R1.
4. Add `ip host isp.skills.lab 209.165.201.1` on R1, then `ping isp.skills.lab` and `tracert` it from PC-A. How many hops now?
5. *(IPv6)* Add `2001:db8:acad:b::2/64` on R2, a loopback `2001:db8:acad:ff::1/64`, an IPv6 default route on R1 and a route back on R2. Test with `ping -6`.

## Reflection Questions

1. What was the most difficult part of this assessment, and what did you add to your notes because of it?
2. Why is network documentation (addressing table, topology, configs) so important here and in the real world?
