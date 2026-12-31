# Two-Company Network with VLANs, DHCP Relay, and OSPF (Cisco Packet Tracer)

This lab connects two companies, each with its own router, switch, and DHCP server. Finance, IT, and HR are on separate VLANs in each company. PCs get their IP addresses automatically, and the two routers learn each other's networks through OSPF. I built it in stages and tested each one before moving on, and I wrote down the mistakes I made and how I fixed them.

**Result:** a Finance PC in Company B can reach Finance and IT PCs in Company A through both routers with 0% packet loss.

![Network topology](topology.jpg)

## Skills practiced

- VLANs, access ports, and trunk ports
- Router-on-a-stick (inter-VLAN routing with 802.1Q subinterfaces)
- DHCP servers and DHCP relay with `ip helper-address`
- OSPF dynamic routing
- Basic device security with console and enable passwords
- IP addressing and subnetting, including a /30 link between routers
- Troubleshooting with `ping`, `ipconfig`, and `show` commands

## Devices

| Device | Model | Company A | Company B |
|---|---|---|---|
| Router | Cisco 2911 | CompanyA | CompanyB |
| Switch | Cisco 2960-24TT | SW-A | SW-B |
| DHCP server | Server-PT | Server0 | Server1 |
| PCs | PC-PT | 6 (2 per department) | 3 (1 per department) |

## IP addressing

The second number shows the company, and the third shows the VLAN. For example, `10.2.20.0` is Company A, IT.

| Department | VLAN | Company A network | Company A gateway | Company B network | Company B gateway |
|---|---|---|---|---|---|
| Finance | 10 | 10.2.10.0/24 | 10.2.10.1 | 10.1.10.0/24 | 10.1.10.1 |
| IT | 20 | 10.2.20.0/24 | 10.2.20.1 | 10.1.20.0/24 | 10.1.20.1 |
| HR | 30 | 10.2.30.0/24 | 10.2.30.1 | 10.1.30.0/24 | 10.1.30.1 |

| Other addresses | Company A | Company B |
|---|---|---|
| DHCP server (static, in the IT VLAN) | 10.2.20.2 | 10.1.20.2 |
| Router-to-router link, G0/1 | 10.0.0.2/30 | 10.0.0.1/30 |

Both companies can use the same VLAN numbers because each company's VLANs stay on its own switch. The IP networks have to be different so the routers know which company a packet is for.

## How I built it

The commands below are for Company A. Company B uses the same steps with `10.1` addresses.

### 1. Device names and passwords

I gave each router and switch a hostname so I could tell them apart. On the routers, I set a console password, which is asked for when you connect, and an enable secret, which is asked for before you can make changes.

```
hostname CompanyA
enable secret <password>
line console 0
 password <password>
 login
```

### 2. VLANs and access ports

I set up both switches the same way: Finance is VLAN 10, IT is VLAN 20, and HR is VLAN 30, and the first PC in each department uses the same port on SW-A and SW-B. The DHCP server is on Fa0/5 in the IT VLAN.

```
hostname SW-A
vlan 10
 name Finance
vlan 20
 name IT
vlan 30
 name HR
interface fa0/2
 switchport mode access
 switchport access vlan 10
interface fa0/3
 switchport mode access
 switchport access vlan 20
interface fa0/4
 switchport mode access
 switchport access vlan 30
interface fa0/5
 description DHCP-Server
 switchport mode access
 switchport access vlan 20
```

I ran `show vlan brief` to check that each port was in the right VLAN, then saved with `wr`.

### 3. Trunk to the router

On both switches, I set Fa0/1, the port that connects to the router, as a trunk. An access port carries only one VLAN, but a trunk carries all three over a single cable by tagging each frame with its VLAN number.

```
interface fa0/1
 switchport mode trunk
```

![VLANs and trunk setup on SW-A](vlan-and-trunk.jpg)

### 4. Router-on-a-stick

One physical router port is split into three subinterfaces. Each one is the default gateway for its VLAN, so the departments can reach each other through the router.

```
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.2.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.2.20.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 10.2.30.1 255.255.255.0
```

All three gateways came up. This also shows two typing mistakes I fixed along the way:

![Gateways on the Company A router](router-gateways.jpg)

### 5. DHCP server and relay

Each company's server has one address pool per department.

| Pool | Default gateway | First address | Max users |
|---|---|---|---|
| Finance | 10.2.10.1 | 10.2.10.2 | 253 |
| serverPool (IT) | 10.2.20.1 | 10.2.20.3 | 252 |
| HR | 10.2.30.1 | 10.2.30.2 | 253 |

PCs ask for an address with a broadcast, and routers don't forward broadcasts by default. `ip helper-address` makes the router pass the request to the DHCP server. IT doesn't need it because the server is in the same VLAN.

```
interface g0/0.10
 ip helper-address 10.2.20.2
interface g0/0.30
 ip helper-address 10.2.20.2
```

![DHCP relay commands on the Company A router](dhcp-relay.jpg)

### 6. Link between the companies

I first used a /24, then changed it to a /30 because a link between two routers only needs two usable addresses.

```
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
```

### 7. OSPF

I chose OSPF over static routes so the routers share their networks automatically. With static routes, I would have to update every router by hand whenever a network is added.

```
router ospf 1
 network 10.2.0.0 0.0.255.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

![Router link and OSPF setup on the Company A router](ospf-config.jpg)

### Company B settings

| Setting | Company A | Company B |
|---|---|---|
| Gateways | 10.2.10.1, 10.2.20.1, 10.2.30.1 | 10.1.10.1, 10.1.20.1, 10.1.30.1 |
| DHCP server and helper address | 10.2.20.2 | 10.1.20.2 |
| Router link (G0/1) | 10.0.0.2/30 | 10.0.0.1/30 |
| OSPF network | 10.2.0.0 0.0.255.255 | 10.1.0.0 0.0.255.255 |

## Testing

All pings were sent from Company B's Finance PC (`10.1.10.2`).

| Destination | Device | Result | TTL |
|---|---|---|---|
| 10.1.20.3 | Company B IT PC | 4 of 4 replies | 127 |
| 10.1.30.2 | Company B HR PC | 4 of 4 replies | 127 |
| 10.2.10.2 | Company A Finance PC | 4 of 4 replies | 126 |
| 10.2.20.3 | Company A IT PC | 4 of 4 replies | 126 |

The PCs start at a TTL of 128, and each router lowers it by 1. That is why replies from inside Company B show 127 (one router) and replies from Company A show 126 (two routers).

![Ping results](ping-test.jpg)

OSPF is also working:

- `show ip ospf neighbor` shows the other router in the **FULL** state.
- `show ip route` on CompanyB shows all three Company A networks with the letter **O**, which means they were learned through OSPF.

![OSPF routes on CompanyB](ospf-routes.jpg)

## Problems and fixes

**1. Used the wrong device models**
- **Router:** I first added an IR8340, an industrial router with different port names. I replaced it with a 2911.
- **Switch:** Company A had a generic Switch-PT, whose ports are also named differently. I replaced it with a 2960 so both companies matched.

**2. Put the wrong IP addresses on the router**
- **What happened:** I planned `10.1` for Company A and `10.2` for Company B, but entered them the other way around.
- **What I did:** I checked both routers with `show ip interface brief`. The two companies still had different networks, so nothing conflicted. I kept the addresses and updated my plan to match.
- **What I found out:** to change a subinterface's address, you only need to enter `ip address` again. The new one replaces the old one.

**3. Company B's router showed up / down**
- **Symptom:** in `show ip interface brief`, G0/0 and its subinterfaces had a status of `up` but a protocol of `down`.
- **Cause:** the router port was turned on, but it didn't have a working connection to the switch.
- **Fix:** I checked the connection between the router and SW-B and corrected it, and the link turned green.

![Company B's router showing up / down](router-up-down.jpg)

**4. PCs got a 169.254 address**
- **Symptom:** a Company A PC showed `169.254.155.60`, an APIPA address. That means it couldn't reach a DHCP server.
- **Cause:** the server was plugged into the router's G0/2 port, but its address (`10.2.20.2`) belongs to VLAN 20.
- **Fix:** moved the server to Fa0/5 on the switch and put that port in VLAN 20.

![A PC with a 169.254 address after DHCP failed](dhcp-failed.jpg)

**5. DHCP still failed for IT**
- **Check:** I gave the PC a static IP and it could ping the server, so the network was fine and the problem was in the DHCP settings.
- **Cause:** Packet Tracer's built-in `serverPool` overlapped with the IT pool I had added.
- **Fix:** removed my IT pool and used `serverPool` for the IT VLAN with the correct gateway and starting address.

This is the server before the fix. `serverPool` has no gateway and starts at `10.2.20.0`:

![The DHCP server before the fix](dhcp-pools.jpg)

**6. DHCP worked for IT but not for Finance**
- **Cause:** Finance is in a different VLAN from the server, and the router doesn't forward DHCP broadcasts.
- **Fix:** added `ip helper-address` to the Finance and HR subinterfaces.

**7. Company B's Finance PC couldn't ping its IT PC**
- **Check:** Finance could reach the IT gateway and the DHCP server, but not the PC. Running `ipconfig` on the IT PC showed a default gateway of `0.0.0.0`.
- **Cause:** the PC got its settings from `serverPool`, which had no gateway. It received the pings but couldn't send replies to another network.
- **Fix:** set the gateway in `serverPool` to `10.1.20.1`, then renewed the PC's address.

![The IT PC with no default gateway](missing-gateway.jpg)

**8. Duplicate IP address**
- **Symptom:** `%IP-4-DUPADDR: Duplicate address 10.2.10.1 on GigabitEthernet0/0.10`
- **Cause:** the MAC address in the message matched the Finance PC, which was using the router's gateway address.
- **Fix:** switched the PC to DHCP so it gets its own address.

**9. The two companies couldn't reach each other**
- **Symptom:** pings from Company B to Company A failed with `Destination host unreachable`, sent by Company B's own router (`10.1.10.1`).
- **Cause:** each router only knew its own networks and had no route to the other company.
- **Fix:** set up the link between the routers, then turned on OSPF so they could share their networks.

![Ping to Company A failing before OSPF](no-route.jpg)

### Command mistakes

| What I typed | What was wrong | Correct command |
|---|---|---|
| `hostname` | The name was missing | `hostname CompanyB` |
| `hostname ComapnyA` | Misspelled, which is why it shows in some screenshots | `hostname CompanyA` |
| `enable secrete` | Misspelled | `enable secret <password>` |
| `switchport access vlan20` | Missing a space | `switchport access vlan 20` |
| `interface q0/0.20` | Typed `q` instead of `g` | `interface g0/0.20` |
| `interface g0/30` | Not the subinterface format | `interface g0/0.30` |
| `show ip interface breif` | Misspelled | `show ip interface brief` |
| `ip-helper-address 10.2.20.2` | Extra dash after `ip` | `ip helper-address 10.2.20.2` |
| `interface g0/0.10` at the `#` prompt | Only works in configuration mode | `configure terminal` first |
| `wr` at the `(config)#` prompt | Only works outside configuration mode | `end` first, then `wr` |

## What I learned

- **Trunks and access ports:** access ports carry one VLAN to a PC, and a trunk carries every VLAN to the router.
- **DHCP relay:** being able to ping a DHCP server doesn't mean DHCP will work. A ping goes to one address, but a DHCP request starts as a broadcast.
- **Default gateways:** a device needs one to send replies to other networks, not just to start a connection.
- **Router-on-a-stick:** one router port can be the gateway for several VLANs, so departments can be separated and still reach each other through the router.
- **Reading `show` output:** `up / down` means the port is on but the connection isn't working, and `administratively down` means the port is turned off.
- **Troubleshooting in steps:** testing the gateway, then the server, then the PC showed me where the problem was.

## How to run it

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Download `two-company-vlan-lab.pkt` from this repo and open it.
3. On PC3, go to **Desktop > Command Prompt** and run `ping 10.2.20.3`.
