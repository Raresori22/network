# CCNA 1 Command List (Modules 1–17)

Words in `<angle brackets>` are values you fill in. (M2) = the module it belongs to. The Mode column shows where to type it:

| Mode | Prompt | How to get there |
| --- | --- | --- |
| User EXEC | `R1>` | Where you start |
| Privileged EXEC | `R1#` | `enable` |
| Global config | `R1(config)#` | `configure terminal` |
| Interface config | `R1(config-if)#` | `interface g0/0/0` |
| Line config | `R1(config-line)#` | `line console 0` or `line vty 0 4` |

## 1. Moving around and saving (M2)

| Command | Mode | What it does |
| --- | --- | --- |
| `enable` / `disable` | `>` / `#` | Enter / leave privileged EXEC |
| `configure terminal` | `#` | Enter global config |
| `exit` | any | Go back one level (in EXEC mode: ends the session) |
| `end` or Ctrl+Z | config | Straight back to privileged EXEC |
| `do <command>` | config | Run an EXEC command from a config mode |
| `no <command>` | config | Remove or undo a setting |
| `?` | any | Help; `sh?` lists commands starting with sh |
| Tab | any | Complete the command |
| Up arrow | any | Previous command |
| Ctrl+Shift+6 | any | Stop a ping, traceroute or DNS lookup |
| `copy running-config startup-config` | `#` | Save the configuration to NVRAM |
| `show running-config` | `#` | Current configuration (RAM) |
| `show startup-config` | `#` | Saved configuration (NVRAM) |
| `erase startup-config` | `#` | Delete the saved configuration |
| `delete flash:vlan.dat` | `#` | Switch only: delete the VLANs too (do it before `reload` for a full reset) |
| `reload` | `#` | Restart the device (say "no" to saving, then "no" to the setup dialog) |
| `clock set <hh:mm:ss> <day> <month> <year>` | `#` | Set the time by hand |
| `clock timezone EET 2` | `(config)#` | Set the time zone |
| `ntp server <address>` | `(config)#` | Take the time from an NTP server (preferred) |

## 2. Basic device setup and security (M2, M10, M16)

| Command | Mode | What it does |
| --- | --- | --- |
| `hostname <name>` | `(config)#` | Name the device |
| `enable secret <password>` | `(config)#` | Hashed password for privileged EXEC |
| `line console 0` | `(config)#` | Configure the console port |
| `line vty 0 4` (switch: `0 15`) | `(config)#` | Configure remote access lines |
| `password <password>` | `(config-line)#` | Password for that line |
| `login` | `(config-line)#` | Ask for the line password |
| `service password-encryption` | `(config)#` | Encrypt all plaintext passwords |
| `banner motd #<message>#` | `(config)#` | Warning message at login |
| `security passwords min-length <n>` | `(config)#` | Minimum password length (router) |
| `login block-for <sec> attempts <n> within <sec>` | `(config)#` | Block logins after failed attempts (router) |
| `exec-timeout <min> <sec>` | `(config-line)#` | Log out idle sessions |
| `logging synchronous` | `(config-line)#` | Log messages don't break the line you are typing |
| `transport preferred none` | `(config-line)#` | A typo is not treated as "telnet to this host" (use on a router that must keep DNS lookup on) |
| `auto secure` | `#` | Cisco AutoSecure (router) |

### SSH (M16)

Do these in order:

| Step | Command | Mode |
| --- | --- | --- |
| 1. Name the device | `hostname <name>` | `(config)#` |
| 2. Set a domain | `ip domain-name <domain>` | `(config)#` |
| 3. Make the RSA key | `crypto key generate rsa general-keys modulus 1024` | `(config)#` |
| 4. Make a user | `username <name> secret <password>` | `(config)#` |
| 5. Open the vty lines | `line vty 0 4` | `(config)#` |
| 6. Use the local users | `login local` | `(config-line)#` |
| 7. Allow only SSH | `transport input ssh` | `(config-line)#` |

`transport input ssh telnet` allows both. `ip ssh version 2` forces version 2 (after the key exists). `show ip ssh` checks SSH; `show ssh` lists the open sessions. From IOS: `ssh -l <user> <address>`. From Windows: `ssh <user>@<address>` or PuTTY → SSH. Remove old keys: `crypto key zeroize rsa`. 1024 is the minimum in the video; 2048 is better.

The key generation fails without a hostname other than the default and an `ip domain-name`. Switches use `line vty 0 15`. If the Windows ssh client says "no matching key exchange method / host key type", use:
`ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa admin@10.0.0.1` (or use PuTTY).

## 3. Interfaces, addresses and routes (M2, M10, M12)

| Command | Mode | What it does |
| --- | --- | --- |
| `interface <type><number>` | `(config)#` | Choose an interface, e.g. `g0/0/0` |
| `description <text>` | `(config-if)#` | Label it |
| `ip address <address> <mask>` | `(config-if)#` | IPv4 address |
| `no shutdown` / `shutdown` | `(config-if)#` | Turn on / off |
| `interface vlan 1` | `(config)#` | Switch SVI, for remote management |
| `ip default-gateway <address>` | `(config)#` | Default gateway of a Layer 2 switch |
| `ip route 0.0.0.0 0.0.0.0 <next-hop>` | `(config)#` | IPv4 default route (router) |
| `duplex auto|full|half` | `(config-if)#` | Duplex setting |
| `speed auto|10|100|1000` | `(config-if)#` | Speed setting |
| `mdix auto` | `(config-if)#` | Auto-MDIX (M7) |

### IPv6 (M12)

| Command | Mode | What it does |
| --- | --- | --- |
| `ipv6 unicast-routing` | `(config)#` | Make the router route IPv6 and send RAs |
| `ipv6 address <address>/<prefix>` | `(config-if)#` | GUA (or ULA) |
| `ipv6 address <prefix>/64 eui-64` | `(config-if)#` | GUA with an EUI-64 interface ID |
| `ipv6 address fe80::1 link-local` | `(config-if)#` | Link-local by hand |
| `ipv6 enable` | `(config-if)#` | Link-local only, no GUA |
| `ipv6 route ::/0 <next-hop>` | `(config)#` | IPv6 default route |
| `ipv6 route ::/0 g0/0/1 fe80::2` | `(config)#` | Link-local next hop: exit interface required |

## 4. Show commands (M6–M17)

All work in privileged EXEC (`#`).

| Command | What it shows |
| --- | --- |
| `show ip interface brief` | Every interface, IPv4 address, status |
| `show ipv6 interface brief` | Same for IPv6 (link-local + GUA) |
| `show interfaces` | Status, MAC, bandwidth, duplex, errors |
| `show ip interface` | IPv4 details of each interface |
| `show ipv6 interface` | IPv6 details, multicast groups joined |
| `show ip route` / `show ipv6 route` | Routing table |
| `show arp` / `show ip arp` | ARP table (M9) |
| `show ipv6 neighbors` | IPv6 neighbor table |
| `show mac address-table` | Switch MAC table (M7) |
| `clear mac address-table dynamic` | Not a show: empties the learned MACs |
| `show protocols` | Which routed protocols are on |
| `show version` | IOS version, memory, interfaces, license |
| `show cdp neighbors` | Connected Cisco devices |
| `show cdp neighbors detail` | Same plus their IP addresses |
| `show cdp interface` | Interfaces with CDP on |
| `show users` | Who is logged in |
| `show ip ssh` / `show ssh` | SSH on + version / open SSH sessions |
| `show vlan brief` | Switch: which ports are in which VLAN |
| `show interfaces status` | Switch: every port, connected or not, speed/duplex |
| `show ip dhcp binding` | Router DHCP: who got which address (M15) |
| `show ip dhcp pool` | Router DHCP: pool range, addresses leased |
| `show hosts` | Router DNS: the `ip host` table + cached names |
| `show control-plane host open-ports` | Router: listening TCP/UDP ports (22, 53, 80…); also `show ip sockets`, `show tcp brief all` |
| `show running-config \| section vty` | Just the VTY part of the config |

### Status in `show ip interface brief`

| Status / Protocol | Meaning |
| --- | --- |
| up / up | Working |
| administratively down / down | Shut down: use `no shutdown` |
| down / down | Cable or other-end problem |
| up / down | Layer 2 problem |

### Filter long output (M17)

| Add after a show command | What it does |
| --- | --- |
| `| include <text>` | Only lines with the text |
| `| exclude <text>` | All lines except those with the text |
| `| begin <text>` | Start at the first line with the text |
| `| section <text>` | The whole section that starts with the text |

`terminal length <number>` sets lines per screen (0 = no pauses).

## 5. Testing and troubleshooting on IOS (M13, M17)

| Command | Mode | What it does |
| --- | --- | --- |
| `ping <address>` | `>` or `#` | Layer 3 test, 5 echoes |
| `ping` + Enter | `#` | Extended ping: asks for source, size, count… |
| `traceroute <address>` | `>` or `#` | Where the path fails |
| `traceroute` + Enter | `#` | Extended traceroute |
| `telnet <address>` | `>` or `#` | Remote login, not encrypted |
| `debug ip icmp` | `#` | Live ICMP messages |
| `no debug ip icmp` | `#` | Stop that debug |
| `undebug all` (`no debug all`) | `#` | Stop all debugs |
| `show debugging` | `#` | Which debugs are on |
| `terminal monitor` | `#` | Show debug/log messages on SSH/Telnet |
| `terminal no monitor` | `#` | Stop showing them |
| `no ip domain-lookup` | `(config)#` | Mistyped commands are not looked up in DNS |

### Files and backups (M17)

| Command | What it does |
| --- | --- |
| `show file systems` | Storage on the device |
| `dir` / `cd <place>` / `pwd` | List files / change place / where am I |
| `copy running-config tftp` | Back up to a TFTP server |
| `copy tftp running-config` | Restore from TFTP (merges with the current config) |
| `copy running-config usbflash0:` | Back up to USB |

### Turn off unused services (M16)

| Command | Mode | What it does |
| --- | --- | --- |
| `show ip ports all` | `#` | Open ports (older IOS: `show control-plane host open-ports`) |
| `no ip http server` | `(config)#` | Turn off the HTTP server |
| `no cdp run` / `no cdp enable` | `(config)#` / `(config-if)#` | Turn off CDP everywhere / on one interface |

## 6. Commands on the PC

| Task | Windows | Linux | macOS |
| --- | --- | --- | --- |
| IP settings | `ipconfig` | `ip address` (old: `ifconfig`) | `ifconfig` |
| All details (MAC, DNS, DHCP) | `ipconfig /all` | `ip address`, `ip route` | `networksetup -getinfo <service>` |
| Release / renew DHCP | `ipconfig /release`, `/renew` | depends on distribution | `sudo ipconfig set en0 DHCP` |
| Show / clear DNS cache | `ipconfig /displaydns`, `/flushdns` | depends on distribution | – |
| ARP table | `arp -a` | `ip neigh` or `arp -a` | `arp -a` |
| Clear ARP table | `arp -d *` (older: `netsh interface ip delete arpcache`), as administrator | `sudo ip neigh flush all` | `sudo arp -d -a` |
| Routing table | `route print` or `netstat -r` | `ip route` | `netstat -rn` |
| Ping | `ping <address>` | `ping <address>` | `ping <address>` |
| Ping with count | `ping -n 10 <address>` | `ping -c 10 <address>` | `ping -c 10 <address>` |
| Ping non-stop | `ping -t <address>` | default | default |
| Trace the path | `tracert <address>` | `traceroute <address>` | `traceroute <address>` |
| DNS test | `nslookup <name>` | `nslookup <name>` | `nslookup <name>` |
| Open connections | `netstat` / `netstat -an` | `ss -tan` or `netstat -an` | `netstat -an` |

Loopback test: `ping 127.0.0.1` (IPv4), `ping ::1` (IPv6).

### More Windows commands for the lab (cmd; ★ = run cmd as administrator)

| Task | Command |
| --- | --- |
| Adapter names | `netsh interface show interface` (or read them in `ipconfig`) |
| ★ Static IPv4 | `netsh interface ipv4 set address name="Ethernet" static 10.0.0.10 255.255.255.192 10.0.0.1` |
| ★ Static DNS | `netsh interface ipv4 set dnsservers name="Ethernet" static 10.0.0.1 primary` |
| ★ Back to DHCP | `netsh interface ipv4 set address name="Ethernet" source=dhcp` and `netsh interface ipv4 set dnsservers name="Ethernet" source=dhcp` |
| GUI instead | Win+R → `ncpa.cpl` → adapter → Properties → IPv4 |
| MAC address | `getmac` or `ipconfig /all` (Physical Address) |
| ★ Clear ARP | `arp -d *` |
| IPv6 neighbor table | `netsh interface ipv6 show neighbors` |
| Force IPv4 / IPv6 ping | `ping -4 <name>` / `ping -6 <name>` |
| Ping with size + count | `ping -n 20 -l 1000 <address>` |
| Ping + reverse name | `ping -a <address>` |
| Fast traceroute (no names) | `tracert -d <address>` |
| DNS with a chosen server | `nslookup <name> <dns-server>`; end with `.` (`www.skills.lab.`) so no suffix is added |
| Connections with PID | `netstat -ano` (★ `netstat -b` shows program names) |
| Filter output | `netstat -an \| findstr :22` |
| Test a TCP port (PowerShell) | `Test-NetConnection <address> -Port 80` → `TcpTestSucceeded : True` |
| Fetch a web page | `curl -v http://<name>`, with login: `curl -u admin:<pw> http://<name>` |
| SSH client | `ssh admin@<address>` |
| ★ Allow ping to the PC | `netsh advfirewall firewall add rule name="ICMPv4 in" protocol=icmpv4:8,any dir=in action=allow` |

Windows Firewall blocks incoming pings by default: if a router can't ping a PC but the PC can ping out, it is the firewall, not the network.

## 7. Console connection (M2)

1. Console cable from the PC (COM or USB adapter) to the **Console** port.
2. Windows **Device Manager → Ports (COM & LPT)** → note the COM number.
3. PuTTY → Connection type **Serial** → COM port, speed **9600** (Tera Term: Setup → Serial port). Settings: 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control.
4. Press Enter. No IP address is needed: the console is out-of-band.

## 8. Network services on a router (M15): DHCP, DNS, WWW

| Command | Mode | What it does |
| --- | --- | --- |
| `ip dhcp excluded-address <first> <last>` | `(config)#` | Addresses DHCP must not give out (routers, switches, servers) |
| `ip dhcp pool <NAME>` | `(config)#` | Make a pool → `(dhcp-config)#` |
| `network <network> <mask>` | `(dhcp-config)#` | Which subnet the pool serves |
| `default-router <address>` | `(dhcp-config)#` | Gateway given to clients (option 3) |
| `dns-server <address>` | `(dhcp-config)#` | DNS given to clients (option 6) |
| `domain-name <domain>` | `(dhcp-config)#` | DNS suffix given to clients (option 15) |
| `lease <days> [<hours>]` | `(dhcp-config)#` | Lease time (default 1 day) |
| `ip helper-address <server>` | `(config-if)#` | DHCP relay: on the interface facing the **clients**, when the server is in another subnet |
| `clear ip dhcp binding *` | `#` | Forget all leases |
| `ip dns server` | `(config)#` | The router answers DNS queries (keep `ip domain-lookup` on) |
| `ip host <name> <address>` | `(config)#` | Static name → address entry |
| `ip name-server <address>` | `(config)#` | The DNS server the router itself asks |
| `ip http server` | `(config)#` | Turn on the web server (TCP 80) |
| `ip http authentication local` | `(config)#` | The web server asks for a `username` user |
| `ip http secure-server` | `(config)#` | HTTPS (TCP 443) |

Verify: `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp server statistics`, `show hosts`; on the PC `ipconfig /all`, `nslookup`, browser or `curl`.

Example (LAN A = 10.0.0.0/26, router .1):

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
ip http server
ip http authentication local
```

## 9. Wireshark

Capture: pick the Ethernet adapter → blue fin to start, red square to stop. Right-click a packet → **Follow → TCP Stream** to read a whole conversation. Statistics → Conversations / Protocol Hierarchy for an overview.

| Display filter | Shows |
| --- | --- |
| `arp` | ARP requests (broadcast) and replies |
| `icmp` / `icmpv6` | Ping, traceroute / IPv6 RS, RA, NS, NA, ping |
| `icmp.type == 8` / `icmp.type == 0` / `icmp.type == 11` | Echo request / reply / Time Exceeded |
| `icmpv6.type == 133` / `134` / `135` / `136` | RS / RA / NS / NA |
| `dhcp` (older versions: `bootp`) | DORA, release |
| `dns` | DNS queries and responses |
| `http` | HTTP requests and replies only |
| `tcp.port == 80` | The whole web conversation incl. handshake and close |
| `tcp.flags.syn == 1` | SYN and SYN-ACK only (start of every connection) |
| `tcp.flags.reset == 1` | Refused connections (closed port) |
| `ssh` / `telnet` | SSH (encrypted) / Telnet (clear text) |
| `ip.addr == 10.0.0.1` | Anything to or from that address |
| `eth.addr == aa:bb:cc:dd:ee:ff` | Anything to or from that MAC |
| `udp.port == 53` | DNS by port |
| `!(arp or dns)` | Everything except ARP and DNS |

**Capture filters** (set *before* starting, different syntax, dropped packets are lost): `host 10.0.0.1`, `port 53`, `tcp port 80`, `arp`, `not arp`. **Display filters** are set afterwards and only hide packets.

Making traffic to capture:

| To see | Do this on the PC |
| --- | --- |
| ARP | ★ `arp -d *`, then `ping <gateway>` |
| DHCP DORA | `ipconfig /release`, then `ipconfig /renew` (renew alone = only Request + ACK) |
| DNS | `ipconfig /flushdns`, then `nslookup <name>` or `ping <name>` |
| TCP handshake + HTTP | Open `http://<name>` in a browser, or `curl` |
| Telnet vs SSH | PuTTY Telnet / SSH to the router (Telnet must be allowed on the VTY lines) |
| RS / RA | Disable and re-enable the adapter (`ncpa.cpl`) |
| Time Exceeded | `tracert <far address>` |

## 10. Which table is where

| Table | Maps | Where | Command | TCP/IP layer |
| --- | --- | --- | --- | --- |
| MAC address table | MAC → switch port | Switch | `show mac address-table` | Network access |
| ARP table | IPv4 → MAC | PC, router | `arp -a` / `show ip arp` | Internet ↔ Network access |
| IPv6 neighbor table | IPv6 → MAC | PC, router | `netsh interface ipv6 show neighbors` / `show ipv6 neighbors` | Internet ↔ Network access |
| Routing table | Network → next hop / exit interface | PC, router | `route print` / `show ip route`, `show ipv6 route` | Internet |
| TCP/UDP connections | Local port ↔ remote IP:port, state | PC, router | `netstat -an` / `show control-plane host open-ports`, `show tcp brief` | Transport |
| DHCP bindings | IP → client MAC, lease | DHCP server | `show ip dhcp binding` | Application |
| DNS cache / host table | Name → IP | PC, router | `ipconfig /displaydns` / `show hosts` | Application |
| CDP neighbors | Neighbour device → local port | Cisco devices | `show cdp neighbors` | Network access |

## 11. Testing order by layer (Skills)

| Layer | Test | Proves |
| --- | --- | --- |
| Network access | Link LEDs, `show ip interface brief` up/up, `show mac address-table`, `arp -a` | Cable, port, frames arrive |
| Internet | `ping 127.0.0.1` → `ping <gateway>` → `ping <far host>` → `tracert` (+ `ping -6`) | IP settings, routing |
| Transport | `Test-NetConnection <host> -Port <n>`, `netstat -an` | The port is open, the connection is ESTABLISHED |
| Application | `nslookup`, browser/`curl`, `ssh`, `ipconfig /all` + DHCP lease | DNS, HTTP, SSH, DHCP work |

Ping proves only the Internet layer: a service can be down while ping works.

## 12. Example: full router setup

```
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret <password>
service password-encryption
banner motd #Authorized access only#
ip domain-name example.com
username admin secret <password>
crypto key generate rsa general-keys modulus 2048
line console 0
 password <password>
 login
line vty 0 4
 login local
 transport input ssh
 exit
ipv6 unicast-routing
interface g0/0/0
 description Link to LAN
 ip address 192.168.10.1 255.255.255.0
 ipv6 address 2001:db8:acad:10::1/64
 ipv6 address fe80::1 link-local
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 209.165.200.226
end
copy running-config startup-config
```

### Switch management address

```
interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.1
```
