# Linux Networking — Beginner to Advanced Administrator Reference

Ubuntu / Debian • RHEL / Fedora / AlmaLinux / Rocky Linux

## 1. Foundations

A network interface connects the kernel to a network. Ethernet uses frames and MAC addresses; IP provides logical addressing and routing; TCP/UDP carry application traffic. A switch forwards frames within a LAN; a router forwards packets between networks. DNS translates names to addresses; DHCP supplies network settings automatically. NAT translates addresses, typically at a router. A default gateway is the next router for destinations without a more specific route.

| Concept | Meaning |
|---|---|
| `lo` | Loopback, local machine only (`127.0.0.1`, `::1`) |
| `eth0`, `enp3s0`, `ens33` | Example Ethernet interface names |
| `wlan0`, `wlp2s0` | Example Wi-Fi names |
| MAC | Link-layer address, e.g. `02:00:00:00:00:10` |
| IPv4 | 32-bit address, e.g. `192.168.50.10` |
| IPv6 | 128-bit address, e.g. `2001:db8:50::10` |
| CIDR | Prefix length: `/24` means 24 network bits |
| MTU | Maximum IP packet size carried without link-layer fragmentation (typically 1500 on Ethernet) |
| ARP | IPv4 next-hop IP-to-MAC resolution |
| NDP | IPv6 neighbor discovery, router discovery and related functions |
| SLAAC | IPv6 address autoconfiguration using router advertisements |
| DHCPv6 | IPv6 address or other configuration assignment; default router normally comes from RA |
| DNS | Resolves hostnames; TCP/UDP 53 commonly used |
| DHCPv4 | UDP 67 server, 68 client |
| DHCPv6 | UDP 547 server, 546 client |

### Addressing and subnetting

| Prefix | IPv4 mask | Total addresses | Typical usable hosts |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65536 | 65534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 on point-to-point links |
| /32 | 255.255.255.255 | 1 | Single host route |

For `192.168.50.10/24`, network = `192.168.50.0`, broadcast = `192.168.50.255`, typical usable range `.1`–`.254`. Private IPv4 ranges: 10/8, 172.16/12, 192.168/16. Link-local IPv4: 169.254/16. IPv6: `fe80::/10` link-local, `fc00::/7` unique local, `::1` loopback, `ff00::/8` multicast; no IPv6 broadcast. `/64` is typical for SLAAC. `2001:db8::/32` is documentation-only, not a real Internet allocation.

### Lab scenario and safety

Assume Ethernet `enp3s0`, router `192.168.50.1`, server `192.168.50.10/24`, DNS `192.168.50.1` or `1.1.1.1`. Substitute your actual values. Confirm unused static addresses and avoid the DHCP pool unless reserved. Never flush addresses or bring down your SSH interface without console access and a rollback plan. WSL virtual networking differs from physical Linux: Windows manages the physical adapter; some commands and ethtool features are unavailable. Use a VM or physical Linux host for Ethernet labs.

```
ip -br link
ip -br address
ip route
systemctl is-active NetworkManager systemd-networkd networking
```

Install tools as appropriate (do not switch network managers just to install a tool):

```bash
# Ubuntu/Debian
sudo apt install iproute2 net-tools ethtool iputils-ping dnsutils traceroute tcpdump
# NetworkManager tools if NetworkManager is your chosen manager
sudo apt install network-manager
# Red Hat family
sudo dnf install iproute net-tools ethtool iputils bind-utils traceroute tcpdump
sudo dnf install NetworkManager NetworkManager-tui
```

---
## 2. `ip` — complete object-by-object reference

`ip` is the modern iproute2 interface to kernel networking. Most modifications are runtime only; a network manager may overwrite them. It does not itself implement DHCP or configure DNS resolvers. Inspection usually does not require root; changing networking does.

### 2.1 Global options

Syntax: `ip [OPTIONS] OBJECT COMMAND [ARGUMENTS]`. Options are placed before the object. Abbreviations such as `ip a`, `ip r`, `ip l` work when unambiguous; use full names in scripts.

| Option | Meaning |
|---|---|
| `-V`, `-Version` | Print version |
| `-s`, `-statistics` | Counters; repeat for more detail where supported |
| `-d`, `-details` | Extended object details |
| `-r`, `-resolve` | Resolve names where supported |
| `-h`, `-human-readable` | Readable counters |
| `-iec` | Binary units |
| `-j`, `-json` | JSON output (supported objects) |
| `-p`, `-pretty` | Format JSON |
| `-f`, `-family` | Select inet, inet6, mpls, bridge, link or other supported family |
| `-4`, `-6` | IPv4 or IPv6 |
| `-M`, `-B`, `-0` | MPLS, bridge, link family |
| `-l`, `-loops N` | Maximum address flush attempts; zero means no limit |
| `-echo` | Request kernel echo of changes |
| `-br`, `-brief` | Compact output for supported objects |
| `-o`, `-oneline` | One record per line |
| `-t`, `-timestamp` | Timestamp monitor output |
| `-ts`, `-tshort` | Short timestamps |
| `-b`, `-batch FILE` | Execute commands from file; `-` means stdin |
| `-force` | Continue batch after an error |
| `-rc`, `-rcvbuf SIZE` | Netlink receive buffer size |
| `-n`, `-netns NAME` | Execute in named network namespace |
| `-N`, `-Numeric` | Print numeric protocol/scope/table identifiers |
| `-a`, `-all` | Apply to all objects where supported |
| `-c`, `-color` | Color output; modes vary by release |
| `-help` | Show local syntax |

```bash
ip -br a
ip -s -s link show dev enp3s0
ip -d link show
ip -j -p address show
ip -4 route show
ip -6 route show
ip -t monitor all
```

### 2.2 `ip link` — interfaces and layer 2

Commands: `show`, `add`, `delete`, `set`/`change`, `xstats`, `afstats`, `property add/del`, `help`. `show` filters: `dev`, `group`, `up`, `down`, `master`, `vrf`, `type`, `nomaster`, `novf` (version-dependent).

```
ip link show
ip link show dev enp3s0
ip -s link show dev enp3s0
sudo ip link set dev enp3s0 up
# Disruptive: only on a spare interface
sudo ip link set dev enp3s0 down
sudo ip link set dev enp3s0 mtu 1500
sudo ip link set dev enp3s0 alias 'Lab Ethernet'
```

Output: `UP` administrative state, `LOWER_UP` driver reports lower-layer carrier, `NO-CARRIER` no detected carrier, `state` operational state, `qlen` queue length, `link/ether` MAC, `brd` broadcast MAC, `qdisc` queue discipline. An interface can be administratively UP without a connected cable.

`set` parameters: `address` MAC, `broadcast` link broadcast, `mtu` size, `name` rename (often requires down), `txqueuelen` transmit queue, `arp on/off`, `multicast on/off`, `allmulticast on/off`, `promisc on/off` (accept more frames, not a switch mirroring feature), `dynamic`, `trailers`, `carrier` (driver dependent), `master`/`nomaster` bridge/bond association, `vrf`, `netns` move interface, `link-netns`/`link-netnsid`, `alias`, `group`, `addrgenmode` IPv6 IID policy, `protodown`/`protodown_reason`, `vf` SR-IOV configuration, `xdp`/`xdpgeneric`/`xdpdrv`/`xdpoffload` attach BPF, `gso_*`/`gro_*` segmentation/aggregation limits. Advanced settings are hardware/kernel dependent.

`add` accepts `link` parent, `name`, `type`, `address`, `broadcast`, `mtu`, `index`, `txqueuelen`, `numtxqueues`, `numrxqueues`, `netns`, plus type-specific arguments. Types include dummy, veth, bridge, bond, VLAN, macvlan, ipvlan, VXLAN, Geneve, GRE, IPIP, SIT, VRF, TUN/TAP (via tuntap), MACsec, and other specialized interfaces. See the full locally generated syntax appendix for each supported type.

```bash
sudo ip link add dummy0 type dummy
sudo ip addr add 192.0.2.10/24 dev dummy0
sudo ip link set dummy0 up
sudo ip link del dummy0
# VLAN 20 on an existing Ethernet trunk; switch must support it
sudo ip link add link enp3s0 name enp3s0.20 type vlan id 20
sudo ip link set enp3s0.20 up
sudo ip link del enp3s0.20
# Bridge without attaching physical NIC (safe lab)
sudo ip link add br-lab type bridge
sudo ip link set br-lab up
sudo ip link del br-lab
```

### 2.3 `ip address` — IPv4 and IPv6 addresses

Subcommands: `add`, `change`, `replace`, `delete`, `show`, `flush`, `save`, `restore`. `add` fails on duplicate; `replace` creates or updates; `change` changes existing. `flush` removes matching addresses and can disconnect you.

Arguments: `local ADDRESS/PREFIX`, `peer` point-to-point peer, `broadcast` IPv4 broadcast (`+` derives it), `anycast`, `label`, `scope host/link/global`, `dev`, `metric` connected route priority, `valid_lft` usable lifetime, `preferred_lft` preferred lifetime, `proto`, `noprefixroute` skip auto prefix route, IPv6 flags `nodad`, `optimistic`, `mngtmpaddr`, `home`; version-specific flags in appendix. Show filters include `to`, `dev`, `scope`, `label`, `master`, `vrf`, `up`, address state flags such as `tentative`, `deprecated`, `dadfailed`, `dynamic`, `permanent`, `temporary`.

```bash
ip addr show
ip -4 addr show dev enp3s0
ip -6 addr show scope global
sudo ip addr add 192.168.50.10/24 dev enp3s0
sudo ip addr add 2001:db8:50::10/64 dev enp3s0
sudo ip addr del 192.168.50.10/24 dev enp3s0
# Only spare lab interface:
sudo ip -4 addr flush dev dummy0
ip addr save > addresses.bin # binary netlink dump, not editable text
# sudo ip addr restore < addresses.bin  # compatible interfaces/indexes required
```

Output: `inet` IPv4, `inet6` IPv6, `scope global` not restricted to link/host (does not imply publicly routable), `dynamic` dynamically managed address, `valid_lft` expiration, `preferred_lft` when new connections should stop preferring address. Multiple addresses on one interface are allowed.

### 2.4 `ip route` — routing tables

Commands: `show/list`, `get`, `add`, `del`, `change`, `replace`, `append`, `flush`, `save`, `restore`, `showdump`. Routes contain destination prefix (or `default`), `via` next-hop, `dev` outgoing interface, `src` preferred source, `metric` priority, `table`, `proto` origin, `scope`, `onlink` treat gateway as directly reachable, `mtu`, `advmss`, `nhid`, `nexthop` multipath. Additional transport metrics and encapsulation options are in appendix. Route types: `unicast`, `local`, `broadcast`, `multicast`, `throw`, `blackhole` (drop), `unreachable`, `prohibit`, and kernel-specific types. Longest matching prefix wins within the selected table; metric selects among comparable routes.

```bash
ip route show
ip -6 route show
ip route show table all
ip route get 1.1.1.1
ip route get 1.1.1.1 from 192.168.50.10
sudo ip route replace default via 192.168.50.1 dev enp3s0 metric 100
sudo ip route add 10.20.0.0/16 via 192.168.50.1 dev enp3s0
sudo ip route del 10.20.0.0/16 via 192.168.50.1 dev enp3s0
# IPv6 example (router must actually have this link-local address)
sudo ip -6 route replace default via fe80::1 dev enp3s0
```

`default via ...` is a fallback route. `proto kernel` typically indicates kernel-created connected route; `proto dhcp` indicates DHCP-derived route; `scope link` directly reachable. `ip route get` performs a route lookup, not a connectivity test. Route tables: local 255, main 254, default 253; custom IDs can be named in `/etc/iproute2/rt_tables` or version-specific drop-ins. Never flush the main table remotely.

### 2.5 `ip rule` — policy routing

Commands: `show/list`, `add`, `del`, `flush`, `save`, `restore`. Selectors include `from`, `to`, `fwmark[/mask]`, `iif`, `oif`, `uidrange`, `ipproto`, `sport`, `dport`, `tos`, `not`, `l3mdev`. Actions include `lookup/table`, `goto`, `blackhole`, `unreachable`, `prohibit`, `suppress_prefixlength`, `suppress_ifgroup`. Lower priority number evaluated first. Typical default rules consult local, main, then default tables.

```bash
ip rule show
sudo ip route add 192.168.50.0/24 dev enp3s0 table 100
sudo ip route add default via 192.168.50.1 dev enp3s0 table 100
sudo ip rule add priority 1000 from 192.168.50.10/32 table 100
ip route show table 100
sudo ip rule del priority 1000
sudo ip route flush table 100
```

### 2.6 `ip neigh` — ARP and NDP cache

Commands: `show`, `get`, `add`, `change`, `replace`, `del`, `flush`. Parameters: address, `dev`, `lladdr`, `nud`, `proxy`, `router`, `extern_learn`, `managed`, `use`, `protocol` where supported. NUD states: `incomplete` resolving, `reachable` recently confirmed, `stale` cached but not recently confirmed, `delay`, `probe`, `failed`, `noarp`, `permanent`, `none`. A stale entry is normal.

```bash
ip neigh show
ip -6 neigh show
ip neigh show dev enp3s0
ip neigh get 192.168.50.1 dev enp3s0
# Example only: substitute verified MAC
sudo ip neigh replace 192.168.50.1 lladdr 02:00:00:00:00:01 nud permanent dev enp3s0
sudo ip neigh del 192.168.50.1 dev enp3s0
```

### 2.7 Remaining `ip` objects, in detail

| Object | Purpose | Read-only discovery / commands |
|---|---|---|
| `addrlabel` | IPv6 source address selection labels | `ip addrlabel list`; add/del prefix, dev, label; flush |
| `fou` | Foo-over-UDP/GUE tunnel receive ports | `ip fou show`; add/del port, ipproto or gue, local/peer |
| `ila` | IPv6 identifier locator addressing | `ip ila show`; add/del/flush locator mappings |
| `ioam` | IPv6 in-situ operations/telemetry | `ip ioam namespace show`; namespace/schema add, del, show, association |
| `l2tp` | L2TPv3 Ethernet pseudowires | `ip l2tp show tunnel`; add/del tunnel/session, IDs, encap, local/remote, UDP ports |
| `macsec` | IEEE 802.1AE Ethernet encryption | `ip macsec show`; add/set/del tx/rx secure channels and associations; key management needed |
| `maddress` | Link multicast MAC membership | `ip maddress show`; add/del MAC dev (not IP multicast socket membership) |
| `monitor` | Live netlink changes | `ip monitor link address route neigh`; `all`, `file`, `label`, `dev` where supported |
| `mptcp` | Multipath TCP endpoints and limits | `ip mptcp endpoint show`; endpoint add/delete/change/flush, limits show/set, monitor |
| `mroute` | Kernel multicast forwarding cache | `ip mroute show`; filters from/to/table/iif; multicast routing daemon programs entries |
| `mrule` | Multicast routing policy | `ip mrule show`; support varies, consult local help |
| `netconf` | Per-interface network configuration report | `ip netconf show`; dev filter, family selection |
| `netns` | Isolated network stacks | list/add/attach/set/delete/identify/pids/exec/monitor/list-id |
| `nexthop` | Reusable next-hop objects and groups | list/get/add/replace/del/flush; id, via, dev, group, resilient group |
| `ntable` | Neighbor table parameters/statistics | `ip ntable show`; change thresholds/timers with name/dev |
| `sr` | IPv6 segment routing | `ip sr tunsrc show`; tunsrc set, HMAC management |
| `stats` | Extended link statistics | `ip stats show`; set hardware stats where supported |
| `tcpmetrics` | Cached TCP destination metrics | `ip tcpmetrics show`; delete, flush destination/source filters |
| `token` | IPv6 interface address token | `ip token list`; get/set token dev |
| `tunnel` | IP tunnels | show/add/change/del; mode, local, remote, dev, ttl, tos, key, pmtudisc |
| `tuntap` | Userspace virtual L3/L2 devices | show/list/add/del; mode tun/tap, user/group, pi, vnet_hdr, multi_queue |
| `vrf` | Virtual routing and forwarding | show, identify PID, pids NAME, exec NAME COMMAND; create via ip link |
| `xfrm` | Kernel IPsec policy/state | state/policy add/update/delete/get/list/flush, monitor; managed by IKE daemon normally |
| `help` | Global help | `ip help` |

Aliases: `neighbor`/`neighbour`/`neigh`, `ntbl`/`ntable`, `tap`/`tuntap` (local parser support may vary). `ip xfrm state` can expose cryptographic key material; do not publish its output. Prefer an IPsec daemon for actual secure tunnels rather than manually entering keys.

### 2.8 Isolated namespace lab (no physical network changes)

```bash
sudo ip netns add lab-a
sudo ip netns add lab-b
sudo ip link add va type veth peer name vb
sudo ip link set va netns lab-a
sudo ip link set vb netns lab-b
sudo ip -n lab-a link set lo up
sudo ip -n lab-b link set lo up
sudo ip -n lab-a addr add 192.0.2.1/30 dev va
sudo ip -n lab-b addr add 192.0.2.2/30 dev vb
sudo ip -n lab-a link set va up
sudo ip -n lab-b link set vb up
sudo ip netns exec lab-a ping -c 3 192.0.2.2
sudo ip -n lab-a neigh show
sudo ip netns del lab-a
sudo ip netns del lab-b
```

Namespaces are foundational to Docker and Kubernetes networking. No Internet access is created by this exercise. `ip netns exec` launches an application within a namespace; `ip -n` selects a namespace for ip operations.

### 2.9 Complete version-specific `ip` syntax appendix

The following is a verbatim help snapshot from iproute2 6.15.0 available in the document-generation environment. It covers each primary object and the recognized link types, including nested commands where help is available. Some objects do not implement nested help. Local kernel, drivers and iproute2 versions determine supported features. Brackets mean optional; braces mean alternatives/grouping; uppercase names are placeholders, not literal input. Do not run sample syntax blindly. For a newer release, use `ip OBJECT help`, `ip OBJECT COMMAND help`, `ip link help TYPE`, and `man ip-OBJECT` (e.g. `man ip-address`).

#### `ip address help`

```text
Usage: ip address {add|change|replace} IFADDR dev IFNAME [ LIFETIME ]
                                                      [ CONFFLAG-LIST ]
       ip address del IFADDR dev IFNAME [mngtmpaddr]
       ip address {save|flush} [ dev IFNAME ] [ scope SCOPE-ID ] [ to PREFIX ]
                            [ FLAG-LIST ] [ label LABEL ] [ { up | down } ]
       ip address [ show [ dev IFNAME ] [ scope SCOPE-ID ] [ master DEVICE ]
                         [ nomaster ]
                         [ type TYPE ] [ to PREFIX ] [ FLAG-LIST ]
                         [ label LABEL ] [ { up | down } ] [ vrf NAME ]
                         [ proto ADDRPROTO ] ]
       ip address {showdump|restore}
IFADDR := PREFIX | ADDR peer PREFIX
          [ broadcast ADDR ] [ anycast ADDR ]
          [ label IFNAME ] [ scope SCOPE-ID ] [ metric METRIC ]
          [ proto ADDRPROTO ]
SCOPE-ID := [ host | link | global | NUMBER ]
FLAG-LIST := [ FLAG-LIST ] FLAG
FLAG  := [ permanent | dynamic | secondary | primary |
           [-]tentative | [-]deprecated | [-]dadfailed | temporary |
           CONFFLAG-LIST ]
CONFFLAG-LIST := [ CONFFLAG-LIST ] CONFFLAG
CONFFLAG  := [ home | nodad | mngtmpaddr | noprefixroute | autojoin ]
LIFETIME := [ valid_lft LFT ] [ preferred_lft LFT ]
LFT := forever | SECONDS
ADDRPROTO := [ NAME | NUMBER ]
TYPE := { amt | bareudp | bond | bond_slave | bridge | bridge_slave |
          dsa | dummy | erspan | geneve | gre | gretap | gtp | hsr |
          ifb | ip6erspan | ip6gre | ip6gretap | ip6tnl |
          ipip | ipoib | ipvlan | ipvtap |
          macsec | macvlan | macvtap | netdevsim |
          netkit | nlmon | pfcp | rmnet | sit | team | team_slave |
          vcan | veth | vlan | vrf | vti | vxcan | vxlan | wwan |
          xfrm | virt_wifi }
```

#### `ip addrlabel help`

```text
Usage: ip addrlabel { add | del } prefix PREFIX [ dev DEV ] [ label LABEL ]
       ip addrlabel [ list | flush | help ]
```

#### `ip fou help`

```text
Usage: ip fou add port PORT { ipproto PROTO  | gue }
		   [ local IFADDR ] [ peer IFADDR ]
		   [ peer_port PORT ] [ dev IFNAME ]
       ip fou del port PORT [ local IFADDR ]
		   [ peer IFADDR ] [ peer_port PORT ]
		   [ dev IFNAME ]
       ip fou show

Where: PROTO { ipproto-name | 1..255 }
       PORT { 1..65535 }
       IFADDR { addr }
```

#### `ip ila help`

```text
Usage: ip ila add loc_match LOCATOR_MATCH loc LOCATOR [ dev DEV ] OPTIONS
       ip ila del loc_match LOCATOR_MATCH [ loc LOCATOR ] [ dev DEV ]
       ip ila list
OPTIONS := [ csum-mode { adj-transport | neutral-map |
                         neutral-map-auto | no-action } ]
           [ ident-type { luid | use-format } ]
```

#### `ip ioam help`

```text
Usage:	ip ioam { COMMAND | help }
	ip ioam namespace show
	ip ioam namespace add ID [ data DATA32 ] [ wide DATA64 ]
	ip ioam namespace del ID
	ip ioam schema show
	ip ioam schema add ID DATA
	ip ioam schema del ID
	ip ioam namespace set ID schema { ID | none }
	ip ioam monitor
```

#### `ip l2tp help`

```text
Usage: ip l2tp add tunnel
          remote ADDR local ADDR
          tunnel_id ID peer_tunnel_id ID
          [ encap { ip | udp } ]
          [ udp_sport PORT ] [ udp_dport PORT ]
          [ udp_csum { on | off } ]
          [ udp6_csum_tx { on | off } ]
          [ udp6_csum_rx { on | off } ]
Usage: ip l2tp add session [ name NAME ]
          tunnel_id ID
          session_id ID peer_session_id ID
          [ cookie HEXSTR ] [ peer_cookie HEXSTR ]
          [ seq { none | send | recv | both } ]
          [ l2spec_type L2SPEC ]
       ip l2tp del tunnel tunnel_id ID
       ip l2tp del session tunnel_id ID session_id ID
       ip l2tp show tunnel [ tunnel_id ID ]
       ip l2tp show session [ tunnel_id ID ] [ session_id ID ]

Where: NAME   := STRING
       ADDR   := { IP_ADDRESS | any }
       PORT   := { 0..65535 }
       ID     := { 1..4294967295 }
       HEXSTR := { 8 or 16 hex digits (4 / 8 bytes) }
       L2SPEC := { none | default }
```

#### `ip link help`

```text
Usage: ip link add [link DEV | parentdev NAME] [ name ] NAME
		    [ txqueuelen PACKETS ]
		    [ address LLADDR ]
		    [ broadcast LLADDR ]
		    [ mtu MTU ] [index IDX ]
		    [ numtxqueues QUEUE_COUNT ]
		    [ numrxqueues QUEUE_COUNT ]
		    [ netns { PID | NETNSNAME | NETNSFILE } ]
		    type TYPE [ ARGS ]

	ip link delete { DEVICE | dev DEVICE | group DEVGROUP } type TYPE [ ARGS ]

	ip link { set | change } { DEVICE | dev DEVICE | group DEVGROUP }
			[ { up | down } ]
			[ type TYPE ARGS ]
		[ arp { on | off } ]
		[ dynamic { on | off } ]
		[ multicast { on | off } ]
		[ allmulticast { on | off } ]
		[ promisc { on | off } ]
		[ trailers { on | off } ]
		[ carrier { on | off } ]
		[ txqueuelen PACKETS ]
		[ name NEWNAME ]
		[ address LLADDR ]
		[ broadcast LLADDR ]
		[ mtu MTU ]
		[ netns { PID | NETNSNAME | NETNSFILE } ]
		[ link-netns NAME | link-netnsid ID ]
		[ alias NAME ]
		[ vf NUM [ mac LLADDR ]
			 [ vlan VLANID [ qos VLAN-QOS ] [ proto VLAN-PROTO ] ]
			 [ rate TXRATE ]
			 [ max_tx_rate TXRATE ]
			 [ min_tx_rate TXRATE ]
			 [ spoofchk { on | off} ]
			 [ query_rss { on | off} ]
			 [ state { auto | enable | disable} ]
			 [ trust { on | off} ]
			 [ node_guid EUI64 ]
			 [ port_guid EUI64 ] ]
		[ { xdp | xdpgeneric | xdpdrv | xdpoffload } { off |
			  object FILE [ { section | program } NAME ] [ verbose ] |
			  pinned FILE } ]
		[ master DEVICE ][ vrf NAME ]
		[ nomaster ]
		[ addrgenmode { eui64 | none | stable_secret | random } ]
		[ protodown { on | off } ]
		[ protodown_reason PREASON { on | off } ]
		[ gso_max_size BYTES ] [ gso_ipv4_max_size BYTES ] [ gso_max_segs PACKETS ]
		[ gro_max_size BYTES ] [ gro_ipv4_max_size BYTES ]

	ip link show [ DEVICE | group GROUP ] [ { up | down } ] [master DEV] [vrf NAME]
		[type TYPE] [nomaster] [ novf ]

	ip link xstats type TYPE [ ARGS ]

	ip link afstats [ dev DEVICE ]
	ip link property add dev DEVICE [ altname NAME .. ]
	ip link property del dev DEVICE [ altname NAME .. ]

	ip link help [ TYPE ]

TYPE := { amt | bareudp | bond | bond_slave | bridge | bridge_slave |
          dsa | dummy | erspan | geneve | gre | gretap | gtp | hsr |
          ifb | ip6erspan | ip6gre | ip6gretap | ip6tnl |
          ipip | ipoib | ipvlan | ipvtap |
          macsec | macvlan | macvtap | netdevsim |
          netkit | nlmon | pfcp | rmnet | sit | team | team_slave |
          vcan | veth | vlan | vrf | vti | vxcan | vxlan | wwan |
          xfrm | virt_wifi }
```

#### `ip macsec help`

```text
Usage: ip macsec add DEV tx sa { 0..3 } [ OPTS ] key ID KEY
       ip macsec set DEV tx sa { 0..3 } [ OPTS ]
       ip macsec del DEV tx sa { 0..3 }
       ip macsec add DEV rx SCI [ on | off ]
       ip macsec set DEV rx SCI [ on | off ]
       ip macsec del DEV rx SCI
       ip macsec add DEV rx SCI sa { 0..3 } [ OPTS ] key ID KEY
       ip macsec set DEV rx SCI sa { 0..3 } [ OPTS ]
       ip macsec del DEV rx SCI sa { 0..3 }
       ip macsec show
       ip macsec show DEV
       ip macsec offload DEV [ off | phy | mac ]
where  OPTS := [ pn <u32> | xpn <u64> ] [ salt SALT ] [ ssci <u32> ] [ on | off ]
       ID   := 128-bit hex string
       KEY  := 128-bit or 256-bit hex string
       SCI  := { sci <u64> | port { 1..2^16-1 } address <lladdr> }
       SALT := 96-bit hex string
```

#### `ip maddress help`

```text
Usage: ip maddr [ add | del ] MULTIADDR dev STRING
       ip maddr show [ dev STRING ]
```

#### `ip monitor help`

```text
Usage: ip monitor [ all | OBJECTS ] [ FILE ] [ label ] [ all-nsid ]
                  [ dev DEVICE ]
OBJECTS :=  address | link | mroute | maddress | acaddress | neigh |
            netconf | nexthop | nsid | prefix | route | rule | stats
FILE := file FILENAME
```

#### `ip mptcp help`

```text
Usage:	ip mptcp endpoint add ADDRESS [ dev NAME ] [ id ID ]
				      [ port NR ] [ FLAG-LIST ]
	ip mptcp endpoint delete id ID [ ADDRESS ]
	ip mptcp endpoint change [ id ID ] [ ADDRESS ] [ port NR ] CHANGE-OPT
	ip mptcp endpoint show [ id ID ]
	ip mptcp endpoint flush
	ip mptcp limits set [ subflows NR ] [ add_addr_accepted NR ]
	ip mptcp limits show
	ip mptcp monitor
FLAG-LIST := [ FLAG-LIST ] FLAG
FLAG  := [ signal | subflow | backup | fullmesh ]
CHANGE-OPT := [ backup | nobackup | fullmesh | nofullmesh ]
```

#### `ip mroute help`

```text
Usage: ip mroute show [ [ to ] PREFIX ] [ from PREFIX ] [ iif DEVICE ]
                      [ table TABLE_ID ]
TABLE_ID := [ local | main | default | all | NUMBER ]
```

#### `ip mrule help`

```text
Usage: ip rule { add | del } SELECTOR ACTION
       ip rule { flush | save | restore }
       ip rule [ list [ SELECTOR ]]
SELECTOR := [ not ] [ from PREFIX ] [ to PREFIX ] [ tos TOS ]
            [ fwmark FWMARK[/MASK] ]
            [ iif STRING ] [ oif STRING ] [ pref NUMBER ] [ l3mdev ]
            [ uidrange NUMBER-NUMBER ]
            [ ipproto PROTOCOL ]
            [ sport [ NUMBER[/MASK] | NUMBER-NUMBER ]
            [ dport [ NUMBER[/MASK] | NUMBER-NUMBER ] ]
            [ dscp DSCP[/MASK] ] [ flowlabel FLOWLABEL[/MASK] ]
ACTION := [ table TABLE_ID ]
          [ protocol PROTO ]
          [ nat ADDRESS ]
          [ realms [SRCREALM/]DSTREALM ]
          [ goto NUMBER ]
          SUPPRESSOR
SUPPRESSOR := [ suppress_prefixlength NUMBER ]
              [ suppress_ifgroup DEVGROUP ]
TABLE_ID := [ local | main | default | NUMBER ]
```

#### `ip neighbor help`

```text
Usage: ip neigh { add | del | change | replace }
                { ADDR [ lladdr LLADDR ] [ nud STATE ] proxy ADDR }
                [ dev DEV ] [ router ] [ use ] [ managed ] [ extern_learn ]
                [ protocol PROTO ]

	ip neigh { show | flush } [ proxy ] [ to PREFIX ] [ dev DEV ] [ nud STATE ]
				  [ vrf NAME ] [ nomaster ]
	ip neigh get { ADDR | proxy ADDR } dev DEV

STATE := { delay | failed | incomplete | noarp | none |
           permanent | probe | reachable | stale }
```

#### `ip netconf help`

```text
Usage: ip netconf show [ dev STRING ]
```

#### `ip netns help`

```text
Usage:	ip netns list
	ip netns add NAME
	ip netns attach NAME PID
	ip netns set NAME NETNSID
	ip [-all] netns delete [NAME]
	ip netns identify [PID]
	ip netns pids NAME
	ip [-all] netns exec [NAME] cmd ...
	ip netns monitor
	ip netns list-id [target-nsid POSITIVE-INT] [nsid POSITIVE-INT]
NETNSID := auto | POSITIVE-INT
```

#### `ip nexthop help`

```text
Usage: ip nexthop { list | flush } [ protocol ID ] SELECTOR
       ip nexthop { add | replace } id ID NH [ protocol ID ]
       ip nexthop { get | del } id ID
       ip nexthop bucket list BUCKET_SELECTOR
       ip nexthop bucket get id ID index INDEX
SELECTOR := [ id ID ] [ dev DEV ] [ vrf NAME ] [ master DEV ]
            [ groups ] [ fdb ]
BUCKET_SELECTOR := SELECTOR | [ nhid ID ]
NH := { blackhole | [ via ADDRESS ] [ dev DEV ] [ onlink ]
        [ encap ENCAPTYPE ENCAPHDR ] |
        group GROUP [ fdb ] [ type TYPE [ TYPE_ARGS ] ] }
GROUP := [ <id[,weight]>/<id[,weight]>/... ]
         [ hw_stats {off|on} ]
TYPE := { mpath | resilient }
TYPE_ARGS := [ RESILIENT_ARGS ]
RESILIENT_ARGS := [ buckets BUCKETS ] [ idle_timer IDLE ]
                  [ unbalanced_timer UNBALANCED ]
ENCAPTYPE := [ mpls ]
ENCAPHDR := [ MPLSLABEL ]
```

#### `ip ntable help`

```text
Usage: ip ntable change name NAME [ dev DEV ]
        [ thresh1 VAL ] [ thresh2 VAL ] [ thresh3 VAL ] [ gc_int MSEC ]
        [ PARMS ]
Usage: ip ntable show [ dev DEV ] [ name NAME ]
PARMS := [ base_reachable MSEC ] [ retrans MSEC ] [ gc_stale MSEC ]
         [ delay_probe MSEC ] [ queue LEN ]
         [ app_probes VAL ] [ ucast_probes VAL ] [ mcast_probes VAL ]
         [ anycast_delay MSEC ] [ proxy_delay MSEC ] [ proxy_queue LEN ]
         [ locktime MSEC ]
```

#### `ip route help`

```text
Usage: ip route { list | flush } SELECTOR
       ip route save SELECTOR
       ip route restore
       ip route showdump
       ip route get [ ROUTE_GET_FLAGS ] [ to ] ADDRESS
                            [ from ADDRESS iif STRING ]
                            [ oif STRING ] [ tos TOS ]
                            [ mark NUMBER ] [ vrf NAME ]
                            [ uid NUMBER ] [ ipproto PROTOCOL ]
                            [ sport NUMBER ] [ dport NUMBER ]
                            [ as ADDRESS ] [ flowlabel FLOWLABEL ]
       ip route { add | del | change | append | replace } ROUTE
SELECTOR := [ root PREFIX ] [ match PREFIX ] [ exact PREFIX ]
            [ table TABLE_ID ] [ vrf NAME ] [ proto RTPROTO ]
            [ type TYPE ] [ scope SCOPE ]
ROUTE := NODE_SPEC [ INFO_SPEC ]
NODE_SPEC := [ TYPE ] PREFIX [ tos TOS ]
             [ table TABLE_ID ] [ proto RTPROTO ]
             [ scope SCOPE ] [ metric METRIC ]
             [ ttl-propagate { enabled | disabled } ]
INFO_SPEC := { NH | nhid ID } OPTIONS FLAGS [ nexthop NH ]...
NH := [ encap ENCAPTYPE ENCAPHDR ] [ via [ FAMILY ] ADDRESS ]
      [ dev STRING ] [ weight NUMBER ] NHFLAGS
FAMILY := [ inet | inet6 | mpls | bridge | link ]
OPTIONS := FLAGS [ mtu NUMBER ] [ advmss NUMBER ] [ as [ to ] ADDRESS ]
           [ rtt TIME ] [ rttvar TIME ] [ reordering NUMBER ]
           [ window NUMBER ] [ cwnd NUMBER ] [ initcwnd NUMBER ]
           [ ssthresh NUMBER ] [ realms REALM ] [ src ADDRESS ]
           [ rto_min TIME ] [ hoplimit NUMBER ] [ initrwnd NUMBER ]
           [ features FEATURES ] [ quickack BOOL ] [ congctl NAME ]
           [ pref PREF ] [ expires TIME ] [ fastopen_no_cookie BOOL ]
TYPE := { unicast | local | broadcast | multicast | throw |
          unreachable | prohibit | blackhole | nat }
TABLE_ID := [ local | main | default | all | NUMBER ]
SCOPE := [ host | link | global | NUMBER ]
NHFLAGS := [ onlink | pervasive ]
RTPROTO := [ kernel | boot | static | NUMBER ]
PREF := [ low | medium | high ]
TIME := NUMBER[s|ms]
BOOL := [1|0]
FEATURES := ecn
ENCAPTYPE := [ mpls | ip | ip6 | seg6 | seg6local | rpl | ioam6 | xfrm ]
ENCAPHDR := [ MPLSLABEL | SEG6HDR | SEG6LOCAL | IOAM6HDR | XFRMINFO ]
SEG6HDR := [ mode SEGMODE ] segs ADDR1,ADDRi,ADDRn [hmac HMACKEYID] [cleanup]
SEGMODE := [ encap | encap.red | inline | l2encap | l2encap.red ]
SEG6LOCAL := action ACTION [ OPTIONS ] [ count ]
ACTION := { End | End.X | End.T | End.DX2 | End.DX6 | End.DX4 |
            End.DT6 | End.DT4 | End.DT46 | End.B6 | End.B6.Encaps |
            End.BM | End.S | End.AS | End.AM | End.BPF }
OPTIONS := OPTION [ OPTIONS ]
OPTION := { flavors FLAVORS | srh SEG6HDR | nh4 ADDR | nh6 ADDR | iif DEV | oif DEV |
            table TABLEID | vrftable TABLEID | endpoint PROGNAME }
FLAVORS := { FLAVOR[,FLAVOR] }
FLAVOR := { psp | usp | usd | next-csid }
IOAM6HDR := trace prealloc type IOAM6_TRACE_TYPE ns IOAM6_NAMESPACE size IOAM6_TRACE_SIZE
XFRMINFO := if_id IF_ID [ link_dev LINK ]
ROUTE_GET_FLAGS := ROUTE_GET_FLAG [ ROUTE_GET_FLAGS ]
ROUTE_GET_FLAG := [ connected | fibmatch | notify ]
```

#### `ip rule help`

```text
Usage: ip rule { add | del } SELECTOR ACTION
       ip rule { flush | save | restore }
       ip rule [ list [ SELECTOR ]]
SELECTOR := [ not ] [ from PREFIX ] [ to PREFIX ] [ tos TOS ]
            [ fwmark FWMARK[/MASK] ]
            [ iif STRING ] [ oif STRING ] [ pref NUMBER ] [ l3mdev ]
            [ uidrange NUMBER-NUMBER ]
            [ ipproto PROTOCOL ]
            [ sport [ NUMBER[/MASK] | NUMBER-NUMBER ]
            [ dport [ NUMBER[/MASK] | NUMBER-NUMBER ] ]
            [ dscp DSCP[/MASK] ] [ flowlabel FLOWLABEL[/MASK] ]
ACTION := [ table TABLE_ID ]
          [ protocol PROTO ]
          [ nat ADDRESS ]
          [ realms [SRCREALM/]DSTREALM ]
          [ goto NUMBER ]
          SUPPRESSOR
SUPPRESSOR := [ suppress_prefixlength NUMBER ]
              [ suppress_ifgroup DEVGROUP ]
TABLE_ID := [ local | main | default | NUMBER ]
```

#### `ip sr help`

```text
Usage: ip sr { COMMAND | help }
          ip sr hmac show
          ip sr hmac set KEYID ALGO
          ip sr tunsrc show
          ip sr tunsrc set ADDRESS
where  ALGO := { sha1 | sha256 }
```

#### `ip stats help`

```text
Usage: ip stats help
       ip stats show [ dev DEV ] [ group GROUP [ subgroup SUBGROUP [ suite SUITE ] ... ] ... ] ...
       ip stats set dev DEV l3_stats { on | off }
GROUP := { link | xstats | xstats_slave | offload | afstats }
xstats SUBGROUP := { bridge [ suite stp ] [ suite mcast ] | bond [ suite 802.3ad ] }
xstats_slave SUBGROUP := { bridge [ suite stp ] [ suite mcast ] | bond [ suite 802.3ad ] }
offload SUBGROUP := { cpu_hit | hw_stats_info | l3_stats }
afstats SUBGROUP := { mpls }
```

#### `ip tcpmetrics help`

```text
Usage:	ip tcp_metrics/tcpmetrics { COMMAND | help }
	ip tcp_metrics { show | flush } SELECTOR
	ip tcp_metrics delete [ address ] ADDRESS
SELECTOR := [ [ address ] PREFIX ]
```

#### `ip token help`

```text
Usage: ip token [ list | set | del | get ] [ TOKEN ] [ dev DEV ]
```

#### `ip tunnel help`

```text
Usage: ip tunnel { add | change | del | show | prl | 6rd } [ NAME ]
        [ mode { gre | ipip | isatap | sit | vti } ]
        [ remote ADDR ] [ local ADDR ]
        [ [i|o]seq ] [ [i|o]key KEY ] [ [i|o]csum ]
        [ prl-default ADDR ] [ prl-nodefault ADDR ] [ prl-delete ADDR ]
        [ 6rd-prefix ADDR ] [ 6rd-relay_prefix ADDR ] [ 6rd-reset ]
        [ ttl TTL ] [ tos TOS ] [ [no]pmtudisc ] [ dev PHYS_DEV ]

Where: NAME := STRING
       ADDR := { IP_ADDRESS | any }
       TOS  := { STRING | 00..ff | inherit | inherit/STRING | inherit/00..ff }
       TTL  := { 1..255 | inherit }
       KEY  := { DOTTED_QUAD | NUMBER }
```

#### `ip tuntap help`

```text
Usage: ip tuntap { add | del | show | list | lst | help } [ dev PHYS_DEV ]
       [ mode { tun | tap } ] [ user USER ] [ group GROUP ]
       [ one_queue ] [ pi ] [ vnet_hdr ] [ multi_queue ] [ name NAME ]

Where: USER  := { STRING | NUMBER }
       GROUP := { STRING | NUMBER }
```

#### `ip vrf help`

```text
Usage:	ip vrf show [NAME] ...
	ip vrf exec [NAME] cmd ...
	ip vrf identify [PID]
	ip vrf pids [NAME]
```

#### `ip xfrm help`

```text
Usage: ip xfrm XFRM-OBJECT { COMMAND | help }
where  XFRM-OBJECT := state | policy | monitor
```

#### `ip xfrm state help`

```text
Usage: ip xfrm state { add | update } ID [ ALGO-LIST ] [ mode MODE ]
        [ mark MARK [ mask MASK ] ] [ reqid REQID ] [ dir DIR ] [ seq SEQ ]
        [ replay-window SIZE ] [ replay-seq SEQ ] [ replay-oseq SEQ ]
        [ replay-seq-hi SEQ ] [ replay-oseq-hi SEQ ]
        [ flag FLAG-LIST ] [ sel SELECTOR ] [ LIMIT-LIST ] [ encap ENCAP ]
        [ coa ADDR[/PLEN] ] [ ctx CTX ] [ extra-flag EXTRA-FLAG-LIST ]
        [ offload [ crypto | packet ] dev DEV dir DIR ]
        [ output-mark OUTPUT-MARK [ mask MASK ] ]
        [ if_id IF_ID ] [ tfcpad LENGTH ]
Usage: ip xfrm state allocspi ID [ mode MODE ] [ mark MARK [ mask MASK ] ]
        [ reqid REQID ] [ dir DIR ] [ seq SEQ ] [ min SPI max SPI ]
Usage: ip xfrm state { delete | get } ID [ mark MARK [ mask MASK ] ]
Usage: ip xfrm state deleteall [ ID ] [ mode MODE ] [ reqid REQID ]
        [ flag FLAG-LIST ]
Usage: ip xfrm state list [ nokeys ] [ ID ] [ mode MODE ] [ reqid REQID ]
        [ flag FLAG-LIST ]
Usage: ip xfrm state flush [ proto XFRM-PROTO ]
Usage: ip xfrm state count
ID := [ src ADDR ] [ dst ADDR ] [ proto XFRM-PROTO ] [ spi SPI ]
XFRM-PROTO := esp | ah | comp | route2 | hao
ALGO-LIST := [ ALGO-LIST ] ALGO
ALGO := { enc | auth } ALGO-NAME ALGO-KEYMAT |
        auth-trunc ALGO-NAME ALGO-KEYMAT ALGO-TRUNC-LEN |
        aead ALGO-NAME ALGO-KEYMAT ALGO-ICV-LEN |
        comp ALGO-NAME
MODE := transport | tunnel | beet | ro | in_trigger
FLAG-LIST := [ FLAG-LIST ] FLAG
FLAG := noecn | decap-dscp | nopmtudisc | wildrecv | icmp | af-unspec | align4 | esn
EXTRA-FLAG-LIST := [ EXTRA-FLAG-LIST ] EXTRA-FLAG
EXTRA-FLAG := dont-encap-dscp | oseq-may-wrap
SELECTOR := [ src ADDR[/PLEN] ] [ dst ADDR[/PLEN] ] [ dev DEV ] [ UPSPEC ]
UPSPEC := proto { { tcp | udp | sctp | dccp } [ sport PORT ] [ dport PORT ] |
                  { icmp | ipv6-icmp | mobility-header } [ type NUMBER ] [ code NUMBER ] |
                  gre [ key { DOTTED-QUAD | NUMBER } ] | PROTO }
LIMIT-LIST := [ LIMIT-LIST ] limit LIMIT
LIMIT := { time-soft | time-hard | time-use-soft | time-use-hard } SECONDS |
         { byte-soft | byte-hard } SIZE | { packet-soft | packet-hard } COUNT
ENCAP := { espinudp | espinudp-nonike | espintcp } SPORT DPORT OADDR
DIR := in | out
```

#### `ip xfrm policy help`

```text
Usage: ip xfrm policy { add | update } SELECTOR dir DIR [ ctx CTX ]
	[ mark MARK [ mask MASK ] ] [ index INDEX ] [ ptype PTYPE ]
	[ action ACTION ] [ priority PRIORITY ] [ flag FLAG-LIST ]
	[ if_id IF_ID ] [ LIMIT-LIST ] [ TMPL-LIST ]
	[ offload packet dev DEV] } ]
Usage: ip xfrm policy { delete | get } { SELECTOR | index INDEX } dir DIR
	[ ctx CTX ] [ mark MARK [ mask MASK ] ] [ ptype PTYPE ]
	[ if_id IF_ID ]
Usage: ip xfrm policy { deleteall | list } [ nosock ] [ SELECTOR ] [ dir DIR ]
	[ index INDEX ] [ ptype PTYPE ] [ action ACTION ] [ priority PRIORITY ]
	[ flag FLAG-LIST ]
Usage: ip xfrm policy flush [ ptype PTYPE ]
Usage: ip xfrm policy count
Usage: ip xfrm policy set [ hthresh4 LBITS RBITS ] [ hthresh6 LBITS RBITS ]
Usage: ip xfrm policy setdefault DIR ACTION [ DIR ACTION ] [ DIR ACTION ]
Usage: ip xfrm policy getdefault
SELECTOR := [ src ADDR[/PLEN] ] [ dst ADDR[/PLEN] ] [ dev DEV ] [ UPSPEC ]
UPSPEC := proto { { tcp | udp | sctp | dccp } [ sport PORT ] [ dport PORT ] |
                  { icmp | ipv6-icmp | mobility-header } [ type NUMBER ] [ code NUMBER ] |
                  gre [ key { DOTTED-QUAD | NUMBER } ] | PROTO }
DIR := in | out | fwd
PTYPE := main | sub
ACTION := allow | block
FLAG-LIST := [ FLAG-LIST ] FLAG
FLAG := localok | icmp
LIMIT-LIST := [ LIMIT-LIST ] limit LIMIT
LIMIT := { time-soft | time-hard | time-use-soft | time-use-hard } SECONDS |
         { byte-soft | byte-hard } SIZE | { packet-soft | packet-hard } COUNT
TMPL-LIST := [ TMPL-LIST ] tmpl TMPL
TMPL := ID [ mode MODE ] [ reqid REQID ] [ level LEVEL ]
ID := [ src ADDR ] [ dst ADDR ] [ proto XFRM-PROTO ] [ spi SPI ]
XFRM-PROTO := esp | ah | comp | route2 | hao
MODE := transport | tunnel | beet | ro | in_trigger
LEVEL := required | use
```

#### `ip mptcp endpoint help`

```text
RTNETLINK answers: No such file or directory
Error talking to the kernel
```

#### `ip mptcp limits help`

```text
RTNETLINK answers: No such file or directory
Error talking to the kernel
```

#### `ip ioam namespace help`

```text
Error: argument "help" is wrong: Unknown
```

#### `ip ioam schema help`

```text
Error: argument "help" is wrong: Unknown
```

#### `ip sr hmac help`

```text
Error: argument "help" is wrong: unknown
```

#### `ip sr tunsrc help`

```text
Error: argument "help" is wrong: unknown
```

#### `ip link help amt`

```text
Usage: ... amt
               [ discovery IP_ADDRESS ]
               [ mode MODE ]
               [ local ADDR ]
               [ dev PHYS_DEV ]
               [ relay_port PORT ]
               [ gateway_port PORT ]
               [ max_tunnels NUMBER ]

Where: ADDR	:= { IP_ADDRESS }
       MODE	:= { gateway | relay }
```

#### `ip link help bareudp`

```text
Usage: ... bareudp dstport PORT
		ethertype PROTO
		[ srcportmin PORT ]
		[ [no]multiproto ]

Where:	PORT  := UDP_PORT
	PROTO := ETHERTYPE

Note: ETHERTYPE can be given as number or as protocol name ("ipv4", "ipv6",
      "mpls_uc", etc.).
```

#### `ip link help bond`

```text
Usage: ... bond [ mode BONDMODE ] [ active_slave SLAVE_DEV ]
                [ clear_active_slave ] [ miimon MIIMON ]
                [ updelay UPDELAY ] [ downdelay DOWNDELAY ]
                [ peer_notify_delay DELAY ]
                [ use_carrier USE_CARRIER ]
                [ arp_interval ARP_INTERVAL ]
                [ arp_validate ARP_VALIDATE ]
                [ arp_all_targets ARP_ALL_TARGETS ]
                [ arp_ip_target [ ARP_IP_TARGET, ... ] ]
                [ ns_ip6_target [ NS_IP6_TARGET, ... ] ]
                [ primary SLAVE_DEV ]
                [ primary_reselect PRIMARY_RESELECT ]
                [ fail_over_mac FAIL_OVER_MAC ]
                [ xmit_hash_policy XMIT_HASH_POLICY ]
                [ resend_igmp RESEND_IGMP ]
                [ num_grat_arp|num_unsol_na NUM_GRAT_ARP|NUM_UNSOL_NA ]
                [ all_slaves_active ALL_SLAVES_ACTIVE ]
                [ min_links MIN_LINKS ]
                [ lp_interval LP_INTERVAL ]
                [ packets_per_slave PACKETS_PER_SLAVE ]
                [ tlb_dynamic_lb TLB_DYNAMIC_LB ]
                [ lacp_rate LACP_RATE ]
                [ lacp_active LACP_ACTIVE]
                [ coupled_control COUPLED_CONTROL ]
                [ ad_select AD_SELECT ]
                [ ad_user_port_key PORTKEY ]
                [ ad_actor_sys_prio SYSPRIO ]
                [ ad_actor_system LLADDR ]
                [ arp_missed_max MISSED_MAX ]

BONDMODE := balance-rr|active-backup|balance-xor|broadcast|802.3ad|balance-tlb|balance-alb
ARP_VALIDATE := none|active|backup|all|filter|filter_active|filter_backup
ARP_ALL_TARGETS := any|all
PRIMARY_RESELECT := always|better|failure
FAIL_OVER_MAC := none|active|follow
XMIT_HASH_POLICY := layer2|layer2+3|layer3+4|encap2+3|encap3+4|vlan+srcmac
LACP_ACTIVE := off|on
LACP_RATE := slow|fast
AD_SELECT := stable|bandwidth|count
COUPLED_CONTROL := off|on
```

#### `ip link help bond_slave`

```text
Usage: ... bond_slave [ queue_id ID ] [ prio PRIORITY ]
```

#### `ip link help bridge`

```text
Usage: ... bridge [ fdb_flush ]
		  [ forward_delay FORWARD_DELAY ]
		  [ hello_time HELLO_TIME ]
		  [ max_age MAX_AGE ]
		  [ ageing_time AGEING_TIME ]
		  [ stp_state STP_STATE ]
		  [ mst_enabled MST_ENABLED ]
		  [ priority PRIORITY ]
		  [ group_fwd_mask MASK ]
		  [ group_address ADDRESS ]
		  [ no_linklocal_learn NO_LINKLOCAL_LEARN ]
		  [ fdb_max_learned FDB_MAX_LEARNED ]
		  [ vlan_filtering VLAN_FILTERING ]
		  [ vlan_protocol VLAN_PROTOCOL ]
		  [ vlan_default_pvid VLAN_DEFAULT_PVID ]
		  [ vlan_stats_enabled VLAN_STATS_ENABLED ]
		  [ vlan_stats_per_port VLAN_STATS_PER_PORT ]
		  [ mcast_snooping MULTICAST_SNOOPING ]
		  [ mcast_vlan_snooping MULTICAST_VLAN_SNOOPING ]
		  [ mcast_router MULTICAST_ROUTER ]
		  [ mcast_query_use_ifaddr MCAST_QUERY_USE_IFADDR ]
		  [ mcast_querier MULTICAST_QUERIER ]
		  [ mcast_hash_elasticity HASH_ELASTICITY ]
		  [ mcast_hash_max HASH_MAX ]
		  [ mcast_last_member_count LAST_MEMBER_COUNT ]
		  [ mcast_startup_query_count STARTUP_QUERY_COUNT ]
		  [ mcast_last_member_interval LAST_MEMBER_INTERVAL ]
		  [ mcast_membership_interval MEMBERSHIP_INTERVAL ]
		  [ mcast_querier_interval QUERIER_INTERVAL ]
		  [ mcast_query_interval QUERY_INTERVAL ]
		  [ mcast_query_response_interval QUERY_RESPONSE_INTERVAL ]
		  [ mcast_startup_query_interval STARTUP_QUERY_INTERVAL ]
		  [ mcast_stats_enabled MCAST_STATS_ENABLED ]
		  [ mcast_igmp_version IGMP_VERSION ]
		  [ mcast_mld_version MLD_VERSION ]
		  [ nf_call_iptables NF_CALL_IPTABLES ]
		  [ nf_call_ip6tables NF_CALL_IP6TABLES ]
		  [ nf_call_arptables NF_CALL_ARPTABLES ]

Where: VLAN_PROTOCOL := { 802.1Q | 802.1ad }
```

#### `ip link help bridge_slave`

```text
Usage: ... bridge_slave [ fdb_flush ]
			[ state STATE ]
			[ priority PRIO ]
			[ cost COST ]
			[ guard {on | off} ]
			[ hairpin {on | off} ]
			[ fastleave {on | off} ]
			[ root_block {on | off} ]
			[ learning {on | off} ]
			[ flood {on | off} ]
			[ proxy_arp {on | off} ]
			[ proxy_arp_wifi {on | off} ]
			[ mcast_router MULTICAST_ROUTER ]
			[ mcast_fast_leave {on | off} ]
			[ mcast_flood {on | off} ]
			[ bcast_flood {on | off} ]
			[ mcast_to_unicast {on | off} ]
			[ group_fwd_mask MASK ]
			[ neigh_suppress {on | off} ]
			[ neigh_vlan_suppress {on | off} ]
			[ vlan_tunnel {on | off} ]
			[ isolated {on | off} ]
			[ locked {on | off} ]
			[ mab {on | off} ]
			[ backup_port DEVICE ] [ nobackup_port ]
			[ backup_nhid NHID ]
```

#### `ip link help dsa`

```text
Usage: ... dsa [ conduit DEVICE ]
```

#### `ip link help dummy`

```text
Usage: ... dummy
```

#### `ip link help erspan`

```text
Usage: ... erspan   	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ ttl TTL ]
			[ tos TOS ]
			[ [no]pmtudisc ]
			[ [no]ignore-df ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ erspan_ver version ]
			[ erspan IDX ]
			[ erspan_dir { ingress | egress } ]
			[ erspan_hwid hwid ]

Where:	ADDR := { IP_ADDRESS | any }
	TOS  := { NUMBER | inherit }
	TTL  := { 1..255 | inherit }
	KEY  := { DOTTED_QUAD | NUMBER }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help geneve`

```text
Usage: ... geneve id VNI
		remote ADDR
		[ ttl TTL ]
		[ tos TOS ]
		[ df DF ]
		[ flowlabel LABEL ]
		[ dstport PORT ]
		[ [no]external ]
		[ [no]udpcsum ]
		[ [no]udp6zerocsumtx ]
		[ [no]udp6zerocsumrx ]
		[ innerprotoinherit ]

Where:	VNI   := 0-16777215
	ADDR  := IP_ADDRESS
	TOS   := { NUMBER | inherit }
	TTL   := { 1..255 | auto | inherit }
	DF    := { unset | set | inherit }
	LABEL := 0-1048575
```

#### `ip link help gre`

```text
Usage: ... gre      	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ ttl TTL ]
			[ tos TOS ]
			[ [no]pmtudisc ]
			[ [no]ignore-df ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]

Where:	ADDR := { IP_ADDRESS | any }
	TOS  := { NUMBER | inherit }
	TTL  := { 1..255 | inherit }
	KEY  := { DOTTED_QUAD | NUMBER }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help gretap`

```text
Usage: ... gretap   	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ ttl TTL ]
			[ tos TOS ]
			[ [no]pmtudisc ]
			[ [no]ignore-df ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]

Where:	ADDR := { IP_ADDRESS | any }
	TOS  := { NUMBER | inherit }
	TTL  := { 1..255 | inherit }
	KEY  := { DOTTED_QUAD | NUMBER }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help gtp`

```text
Usage: ... gtp role ROLE
		[ hsize HSIZE ]
		[ restart_count RESTART_COUNT ]

Where:	ROLE		:= { sgsn | ggsn }
	HSIZE		:= 1-131071
	RESTART_COUNT	:= 0-255
```

#### `ip link help hsr`

```text
Usage:	ip link add name NAME type hsr slave1 SLAVE1-IF slave2 SLAVE2-IF
	[ interlink INTERLINK-IF ] [ supervision ADDR-BYTE ] [ version VERSION ]
	[ proto PROTOCOL ]

NAME
	name of new hsr device (e.g. hsr0)
SLAVE1-IF, SLAVE2-IF
	the two slave devices bound to the HSR device
INTERLINK-IF
	the interlink device bound to the HSR network to connect SAN device(s)
ADDR-BYTE
	0-255; the last byte of the multicast address used for HSR supervision
	frames (default = 0)
VERSION
	0,1; the protocol version to be used. (default = 0)
PROTOCOL
	0 - HSR, 1 - PRP. (default = 0 - HSR)
```

#### `ip link help ifb`

```text
Usage: ... ifb
```

#### `ip link help ip6erspan`

```text
Usage: ... ip6erspan	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ hoplimit TTL ]
			[ encaplimit ELIM ]
			[ tclass TCLASS ]
			[ flowlabel FLOWLABEL ]
			[ dscp inherit ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ [no]allow-localremote ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ erspan_ver version ]
			[ erspan IDX ]
			[ erspan_dir { ingress | egress } ]
			[ erspan_hwid hwid ]

Where:	ADDR	  := IPV6_ADDRESS
	TTL	  := { 0..255 } (default=64)
	KEY	  := { DOTTED_QUAD | NUMBER }
	ELIM	  := { none | 0..255 }(default=4)
	TCLASS	  := { 0x0..0xff | inherit }
	FLOWLABEL := { 0x0..0xfffff | inherit }
	MARK	  := { 0x0..0xffffffff | inherit }
```

#### `ip link help ip6gre`

```text
Usage: ... ip6gre   	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ hoplimit TTL ]
			[ encaplimit ELIM ]
			[ tclass TCLASS ]
			[ flowlabel FLOWLABEL ]
			[ dscp inherit ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ [no]allow-localremote ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ erspan_ver version ]
			[ erspan IDX ]
			[ erspan_dir { ingress | egress } ]
			[ erspan_hwid hwid ]

Where:	ADDR	  := IPV6_ADDRESS
	TTL	  := { 0..255 } (default=64)
	KEY	  := { DOTTED_QUAD | NUMBER }
	ELIM	  := { none | 0..255 }(default=4)
	TCLASS	  := { 0x0..0xff | inherit }
	FLOWLABEL := { 0x0..0xfffff | inherit }
	MARK	  := { 0x0..0xffffffff | inherit }
```

#### `ip link help ip6gretap`

```text
Usage: ... ip6gretap	[ remote ADDR ]
			[ local ADDR ]
			[ [no][i|o]seq ]
			[ [i|o]key KEY | no[i|o]key ]
			[ [no][i|o]csum ]
			[ hoplimit TTL ]
			[ encaplimit ELIM ]
			[ tclass TCLASS ]
			[ flowlabel FLOWLABEL ]
			[ dscp inherit ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ [no]allow-localremote ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ erspan_ver version ]
			[ erspan IDX ]
			[ erspan_dir { ingress | egress } ]
			[ erspan_hwid hwid ]

Where:	ADDR	  := IPV6_ADDRESS
	TTL	  := { 0..255 } (default=64)
	KEY	  := { DOTTED_QUAD | NUMBER }
	ELIM	  := { none | 0..255 }(default=4)
	TCLASS	  := { 0x0..0xff | inherit }
	FLOWLABEL := { 0x0..0xfffff | inherit }
	MARK	  := { 0x0..0xffffffff | inherit }
```

#### `ip link help ip6tnl`

```text
Usage: ... ip6tnl	[ remote ADDR ]
			[ local ADDR ]
			[ encaplimit ELIM ]
			[ hoplimit HLIM ]
			[ tclass TCLASS ]
			[ flowlabel FLOWLABEL ]
			[ dscp inherit ]
			[ [no]allow-localremote ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ mode { ip6ip6 | ipip6 | any } ]

Where:	ADDR	  := IPV6_ADDRESS
	ELIM	  := { none | 0..255 }(default=4)
	HLIM	  := 0..255 (default=64)
	TCLASS    := { 0x0..0xff | inherit }
	FLOWLABEL := { 0x0..0xfffff | inherit }
	MARK	  := { 0x0..0xffffffff | inherit }
```

#### `ip link help ipip`

```text
Usage: ... ipip  	[ remote ADDR ]
			[ local ADDR ]
			[ ttl TTL ]
			[ tos TOS ]
			[ [no]pmtudisc ]
			[ 6rd-prefix ADDR ]
			[ 6rd-relay_prefix ADDR ]
			[ 6rd-reset ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ mode { ipip | mplsip | any } ]

Where:	ADDR := { IP_ADDRESS | any }
	TOS  := { NUMBER | inherit }
	TTL  := { 1..255 | inherit }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help ipoib`

```text
Usage: ... ipoib [ pkey PKEY ]
		 [ mode {datagram | connected} ]
		 [ umcast {0|1} ]

PKEY  := 0x8001-0xffff
```

#### `ip link help ipvlan`

```text
Usage: ... ipvlan [ mode MODE ] [ FLAGS ]

MODE: l3 | l3s | l2
FLAGS: bridge | private | vepa
(first values are the defaults if nothing is specified).
```

#### `ip link help ipvtap`

```text
Usage: ... ipvtap [ mode MODE ] [ FLAGS ]

MODE: l3 | l3s | l2
FLAGS: bridge | private | vepa
(first values are the defaults if nothing is specified).
```

#### `ip link help macsec`

```text
Usage: ... macsec [ [ address <lladdr> ] port { 1..2^16-1 } | sci <u64> ]
                  [ cipher { default | gcm-aes-128 | gcm-aes-256 | gcm-aes-xpn-128 | gcm-aes-xpn-256 } ]
                  [ icvlen { 8..16 } ]
                  [ encrypt { on | off } ]
                  [ send_sci { on | off } ]
                  [ end_station { on | off } ]
                  [ scb { on | off } ]
                  [ protect { on | off } ]
                  [ replay { on | off} window { 0..2^32-1 } ]
                  [ validate { strict | check | disabled } ]
                  [ encodingsa { 0..3 } ]
                  [ offload { mac | phy | off } ]
```

#### `ip link help macvlan`

```text
Usage: ... macvlan mode MODE [flag MODE_FLAG] MODE_OPTS [bcqueuelen BC_QUEUE_LEN] [bclim BCLIM]

MODE: private | vepa | bridge | passthru | source
MODE_FLAG: null | nopromisc | nodst
MODE_OPTS: for mode "source":
	macaddr { { add | del } <macaddr> | set [ <macaddr> [ <macaddr>  ... ] ] | flush }
BC_QUEUE_LEN: Length of the rx queue for broadcast/multicast: [0-4294967295]
BCLIM: Threshold for broadcast queueing: 32-bit integer
```

#### `ip link help macvtap`

```text
Usage: ... macvtap mode MODE [flag MODE_FLAG] MODE_OPTS [bcqueuelen BC_QUEUE_LEN] [bclim BCLIM]

MODE: private | vepa | bridge | passthru | source
MODE_FLAG: null | nopromisc | nodst
MODE_OPTS: for mode "source":
	macaddr { { add | del } <macaddr> | set [ <macaddr> [ <macaddr>  ... ] ] | flush }
BC_QUEUE_LEN: Length of the rx queue for broadcast/multicast: [0-4294967295]
BCLIM: Threshold for broadcast queueing: 32-bit integer
```

#### `ip link help netdevsim`

```text
Usage: ... netdevsim
```

#### `ip link help netkit`

```text
Usage: ... netkit [ mode MODE ] [ POLICY ] [ scrub SCRUB ] [ peer [ POLICY <options> ] ]

MODE: l3 | l2
POLICY: forward | blackhole
SCRUB: default | none
(first values are the defaults if nothing is specified)

To get <options> type 'ip link add help'.
```

#### `ip link help nlmon`

```text
Usage: ... nlmon
```

#### `ip link help pfcp`

```text
Usage: ip link add [link DEV | parentdev NAME] [ name ] NAME
		    [ txqueuelen PACKETS ]
		    [ address LLADDR ]
		    [ broadcast LLADDR ]
		    [ mtu MTU ] [index IDX ]
		    [ numtxqueues QUEUE_COUNT ]
		    [ numrxqueues QUEUE_COUNT ]
		    [ netns { PID | NETNSNAME | NETNSFILE } ]
		    type TYPE [ ARGS ]

	ip link delete { DEVICE | dev DEVICE | group DEVGROUP } type TYPE [ ARGS ]

	ip link { set | change } { DEVICE | dev DEVICE | group DEVGROUP }
			[ { up | down } ]
			[ type TYPE ARGS ]
		[ arp { on | off } ]
		[ dynamic { on | off } ]
		[ multicast { on | off } ]
		[ allmulticast { on | off } ]
		[ promisc { on | off } ]
		[ trailers { on | off } ]
		[ carrier { on | off } ]
		[ txqueuelen PACKETS ]
		[ name NEWNAME ]
		[ address LLADDR ]
		[ broadcast LLADDR ]
		[ mtu MTU ]
		[ netns { PID | NETNSNAME | NETNSFILE } ]
		[ link-netns NAME | link-netnsid ID ]
		[ alias NAME ]
		[ vf NUM [ mac LLADDR ]
			 [ vlan VLANID [ qos VLAN-QOS ] [ proto VLAN-PROTO ] ]
			 [ rate TXRATE ]
			 [ max_tx_rate TXRATE ]
			 [ min_tx_rate TXRATE ]
			 [ spoofchk { on | off} ]
			 [ query_rss { on | off} ]
			 [ state { auto | enable | disable} ]
			 [ trust { on | off} ]
			 [ node_guid EUI64 ]
			 [ port_guid EUI64 ] ]
		[ { xdp | xdpgeneric | xdpdrv | xdpoffload } { off |
			  object FILE [ { section | program } NAME ] [ verbose ] |
			  pinned FILE } ]
		[ master DEVICE ][ vrf NAME ]
		[ nomaster ]
		[ addrgenmode { eui64 | none | stable_secret | random } ]
		[ protodown { on | off } ]
		[ protodown_reason PREASON { on | off } ]
		[ gso_max_size BYTES ] [ gso_ipv4_max_size BYTES ] [ gso_max_segs PACKETS ]
		[ gro_max_size BYTES ] [ gro_ipv4_max_size BYTES ]

	ip link show [ DEVICE | group GROUP ] [ { up | down } ] [master DEV] [vrf NAME]
		[type TYPE] [nomaster] [ novf ]

	ip link xstats type TYPE [ ARGS ]

	ip link afstats [ dev DEVICE ]
	ip link property add dev DEVICE [ altname NAME .. ]
	ip link property del dev DEVICE [ altname NAME .. ]

	ip link help [ TYPE ]

TYPE := { amt | bareudp | bond | bond_slave | bridge | bridge_slave |
          dsa | dummy | erspan | geneve | gre | gretap | gtp | hsr |
          ifb | ip6erspan | ip6gre | ip6gretap | ip6tnl |
          ipip | ipoib | ipvlan | ipvtap |
          macsec | macvlan | macvtap | netdevsim |
          netkit | nlmon | pfcp | rmnet | sit | team | team_slave |
          vcan | veth | vlan | vrf | vti | vxcan | vxlan | wwan |
          xfrm | virt_wifi }
```

#### `ip link help rmnet`

```text
Usage: ... rmnet mux_id MUXID
		[ ingress-deaggregation { on | off } ]
		[ ingress-commands { on | off } ]
		[ ingress-mapv4-checksum { on | off } ]
		[ egress-mapv4-checksum { on | off } ]
		[ ingress-mapv5-checksum { on | off } ]
		[ egress-mapv5-checksum { on | off } ]

MUXID := 1-254
```

#### `ip link help sit`

```text
Usage: ... sit   	[ remote ADDR ]
			[ local ADDR ]
			[ ttl TTL ]
			[ tos TOS ]
			[ [no]pmtudisc ]
			[ 6rd-prefix ADDR ]
			[ 6rd-relay_prefix ADDR ]
			[ 6rd-reset ]
			[ dev PHYS_DEV ]
			[ fwmark MARK ]
			[ external ]
			[ noencap ]
			[ encap { fou | gue | none } ]
			[ encap-sport PORT ]
			[ encap-dport PORT ]
			[ [no]encap-csum ]
			[ [no]encap-csum6 ]
			[ [no]encap-remcsum ]
			[ mode { ip6ip | ipip | mplsip | any } ]
			[ isatap ]

Where:	ADDR := { IP_ADDRESS | any }
	TOS  := { NUMBER | inherit }
	TTL  := { 1..255 | inherit }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help team`

```text
Usage: ... team
```

#### `ip link help team_slave`

```text
Usage: ... team_slave
```

#### `ip link help vcan`

```text
Usage: ... vcan
```

#### `ip link help veth`

```text
Usage: ip link <options> type veth [peer <options>]
To get <options> type 'ip link add help'
```

#### `ip link help vlan`

```text
Usage: ... vlan id VLANID
		[ protocol VLANPROTO ]
		[ reorder_hdr { on | off } ]
		[ gvrp { on | off } ]
		[ mvrp { on | off } ]
		[ loose_binding { on | off } ]
		[ bridge_binding { on | off } ]
		[ ingress-qos-map QOS-MAP ]
		[ egress-qos-map QOS-MAP ]

VLANID := 0-4095
VLANPROTO: [ 802.1Q | 802.1ad ]
QOS-MAP := [ QOS-MAP ] QOS-MAPPING
QOS-MAPPING := FROM:TO
```

#### `ip link help vrf`

```text
Usage: ... vrf table TABLEID
```

#### `ip link help vti`

```text
Usage: ... vti 	[ remote ADDR ]
		[ local ADDR ]
		[ [i|o]key KEY ]
		[ dev PHYS_DEV ]
		[ fwmark MARK ]

Where:	ADDR := { IP_ADDRESS }
	KEY  := { DOTTED_QUAD | NUMBER }
	MARK := { 0x0..0xffffffff }
```

#### `ip link help vxcan`

```text
Usage: ip link <options> type vxcan [peer <options>]
To get <options> type 'ip link add help'
```

#### `ip link help vxlan`

```text
Usage: ... vxlan id VNI
		[ { group | remote } IP_ADDRESS ]
		[ local ADDR ]
		[ ttl TTL ]
		[ tos TOS ]
		[ df DF ]
		[ flowlabel LABEL ]
		[ dev PHYS_DEV ]
		[ dstport PORT ]
		[ srcport MIN MAX ]
		[ reserved_bits VALUE ]
		[ [no]learning ]
		[ [no]proxy ]
		[ [no]rsc ]
		[ [no]l2miss ]
		[ [no]l3miss ]
		[ ageing SECONDS ]
		[ maxaddress NUMBER ]
		[ [no]udpcsum ]
		[ [no]udp6zerocsumtx ]
		[ [no]udp6zerocsumrx ]
		[ [no]remcsumtx ] [ [no]remcsumrx ]
		[ [no]localbypass ]
		[ [no]external ] [ gbp ] [ gpe ]
		[ [no]vnifilter ]

Where:	VNI	:= 0-16777215
	ADDR	:= { IP_ADDRESS | any }
	TOS	:= { NUMBER | inherit }
	TTL	:= { 1..255 | auto | inherit }
	DF	:= { unset | set | inherit }
	LABEL := 0-1048575
```

#### `ip link help wwan`

```text
Usage: ... wwan linkid LINKID

Where: LINKID := 0-4294967295
```

#### `ip link help xfrm`

```text
Usage: ... xfrm dev [ PHYS_DEV ] [ if_id IF-ID ]
		[ external ]

Where: IF-ID := { 0x1..0xffffffff }
```

#### `ip link help virt_wifi`

```text
Usage: ... virt_wifi
```

---
## 3. `ifconfig` — legacy net-tools interface management

Modern alternative: `ip address` and `ip link`. `ifconfig` is useful on older hosts but does not expose every modern address, route or link feature. It does not configure DNS or start DHCP.

| Option / argument | Meaning |
|---|---|
| no arguments | Active interfaces |
| `-a` | All interfaces including down |
| `-s` | Short counter summary |
| `-v` | Verbose errors |
| `interface` | Select interface |
| `inet`, `inet6` | Address family |
| `up`, `down` | Enable or disable |
| `address` | Assign IPv4 address |
| `netmask MASK` | IPv4 subnet mask |
| `broadcast ADDR` / `-broadcast` | Broadcast setting / disable flag |
| `pointopoint ADDR` / `-pointopoint` | Point-to-point configuration |
| `mtu N` | MTU |
| `hw ether MAC` | Set Ethernet address |
| `arp` / `-arp` | ARP flag |
| `promisc` / `-promisc` | Promiscuous mode |
| `allmulti` / `-allmulti` | All multicast reception |
| `multicast` | Enable multicast flag |
| `add IPV6/PREFIX`, `del IPV6/PREFIX` | Add/delete IPv6 address |
| `tunnel ADDR` | Legacy SIT tunnel option |
| `txqueuelen N` | Transmit queue length |
| `metric N` | Legacy interface metric, not modern route metric |
| `dynamic`, `-dynamic` | Dynamic interface flag, not DHCP client |
| `media TYPE`, `irq N`, `io_addr ADDR`, `mem_start ADDR` | Legacy driver/hardware options |

```bash
ifconfig
ifconfig -a
ifconfig -s
ifconfig enp3s0
sudo ifconfig enp3s0 192.168.50.10 netmask 255.255.255.0 up
sudo ifconfig enp3s0 inet6 add 2001:db8:50::10/64
sudo ifconfig enp3s0 inet6 del 2001:db8:50::10/64
sudo ifconfig enp3s0 mtu 1500
# Legacy route command (prefer ip route)
route -n
sudo route add default gw 192.168.50.1 enp3s0
```

`RX` = received; `TX` = transmitted; errors, drops, overruns and collisions are diagnostic counters. `UP` means administratively enabled, `RUNNING` reflects operational flags. Changes are generally temporary. Legacy aliases like `eth0:0` are labels for additional IPv4 addresses, not independent physical adapters.

---
## 4. `nmcli` — NetworkManager command line

NetworkManager is a background service. `nmcli` changes persistent connection profiles and activates them. A device is the interface; a connection is the saved profile. Several profiles can target one device. Use `nmcli connection show` to find names rather than assuming the profile name equals the interface.

```bash
systemctl status NetworkManager
nmcli --version
nmcli general status
nmcli device status
nmcli connection show
nmcli connection show --active
```

### 4.1 Global options

| Option | Purpose |
|---|---|
| `-t`, `--terse` | Machine-oriented compact output |
| `-p`, `--pretty` | Human-friendly output |
| `-m`, `--mode tabular/multiline` | Layout |
| `-f`, `--fields LIST` | Select fields (`all`, `common` or specific fields) |
| `-g`, `--get-values LIST` | Field values without headings |
| `-e`, `--escape yes/no` | Escape delimiters in terse output |
| `-c`, `--colors auto/yes/no` | Color |
| `-a`, `--ask` | Prompt for missing input/secrets |
| `-s`, `--show-secrets` | Reveal credentials; avoid logging/shared screens |
| `-w`, `--wait SECONDS` | Operation timeout; zero returns immediately for applicable commands |
| `-o`, `--overview` | Omit some defaults/empty properties |
| `-v`, `--version` | Version |
| `-h`, `--help` | Help |
| `--complete-args` | Shell-completion assistance |

```bash
nmcli -t -f DEVICE,TYPE,STATE device status
nmcli -g IP4.ADDRESS,IP4.GATEWAY device show enp3s0
nmcli -m multiline connection show 'Lab-LAN'
```

### 4.2 Object `general`

`status` shows overall state; `hostname [NAME]` reads/sets persistent hostname; `permissions` displays authorization; `logging [level LEVEL] [domains DOMAINS]` reads/changes logging. Use debug logging briefly (can contain sensitive information).

```bash
nmcli general status
nmcli general hostname
nmcli general permissions
nmcli general logging
sudo nmcli general hostname lab-server
```

### 4.3 Object `networking`

`on`, `off`, `connectivity [check]`, no argument for current state. `off` disconnects NetworkManager-managed networking, including possibly your SSH session.

```bash
nmcli networking
nmcli networking connectivity
nmcli networking connectivity check
```

### 4.4 Object `radio`

`all`, `wifi`, `wwan` with optional `on/off` where appropriate. Controls radio state, not profiles.

```bash
nmcli radio all
nmcli radio wifi
sudo nmcli radio wifi on
```

### 4.5 Object `connection`

| Subcommand | Arguments and purpose |
|---|---|
| `show` | `--active`, `--order`, profile name / `uuid` / `id` / `path` |
| `add` | `type`, `ifname`, `con-name`, `autoconnect`, properties and type-specific options |
| `modify` | Profile and property/value pairs; `+property` append, `-property` remove, empty value resets |
| `edit` | Interactive profile editor; existing profile or new type/name |
| `up` | Activate profile; optional `ifname`, `ap`, `passwd-file` |
| `down` | Deactivate active profile |
| `delete` | Remove saved profile |
| `clone` | Duplicate profile under new name |
| `reload` | Re-read saved profiles from disk |
| `load` | Load specified profile files |
| `import` / `export` | Supported VPN profile formats (plugin required) |
| `monitor` | Watch profile changes |
| `migrate` | Convert profile storage format where supported |

```bash
nmcli connection show
sudo nmcli con add type ethernet ifname enp3s0 con-name Lab-LAN connection.autoconnect no
sudo nmcli con clone Lab-LAN Lab-Backup
sudo nmcli con modify Lab-Backup connection.autoconnect no
sudo nmcli con modify Lab-LAN connection.autoconnect yes
# Activation may disconnect an existing connection on the same interface
sudo nmcli con up Lab-LAN
nmcli con show Lab-LAN
```

Interactive editor:

```text
sudo nmcli con edit Lab-LAN
nmcli> help
nmcli> print
nmcli> describe ipv4.method
nmcli> set ipv4.method manual
nmcli> set ipv4.addresses 192.168.50.10/24
nmcli> set ipv4.gateway 192.168.50.1
nmcli> set ipv4.dns 1.1.1.1,9.9.9.9
nmcli> verify
nmcli> save persistent
nmcli> quit
```

Other editor commands include `goto`, `back`, `remove`, `activate`, `save temporary`, `set`, `describe`; use `help` at the prompt.

### 4.6 Object `device`

| Subcommand | Purpose |
|---|---|
| `status` | Summarize devices |
| `show [IFACE]` | Active configuration and DHCP data |
| `set IFACE` | `managed yes/no`, `autoconnect yes/no` |
| `up/connect IFACE` | Activate suitable profile or create one |
| `down/disconnect IFACE` | Disconnect and prevent automatic reactivation until appropriate action |
| `reapply IFACE` | Apply compatible updated profile settings without full reconnect |
| `modify IFACE PROPERTY VALUE` | Runtime change to active device configuration, not saved profile |
| `delete IFACE` | Remove software device, not physical hardware |
| `monitor [IFACE]` | Watch device state |
| `wifi list` | Scan results; options `ifname`, `bssid`, `--rescan` |
| `wifi rescan` | Trigger scan; optional `ifname`, `ssid` |
| `wifi connect SSID` | Connect; options include `password`, `ifname`, `bssid`, `name`, `hidden` |
| `wifi hotspot` | Create AP if supported; `ifname`, `ssid`, `band`, `channel`, `password` |
| `wifi show-password` | Display active Wi-Fi credentials; sensitive |
| `lldp list` | Neighbor discovery when LLDP enabled |
| `checkpoint` | Transaction/rollback facility on supported versions; check local syntax |

```bash
nmcli device show enp3s0
nmcli -f GENERAL,IP4,IP6,DHCP4,DHCP6 device show enp3s0
nmcli device wifi list
sudo nmcli --ask device wifi connect 'My-WiFi' ifname wlp2s0
sudo nmcli device reapply enp3s0
nmcli device monitor enp3s0
```

Prefer `--ask` for passwords so they are not typed into shell history. `nmcli agent secret`, `nmcli agent polkit`, `nmcli agent all` provide interactive agents. `nmcli monitor` watches general device/profile events.

### 4.7 Profile properties and methods

`connection.id`, `.uuid`, `.interface-name`, `.type`, `.autoconnect`, `.autoconnect-priority`, `.autoconnect-retries`, `.zone`, `.permissions`, `.metered`, `.controller`/`.master`, `.port-type`/`.slave-type` (version differences). Ethernet settings: `802-3-ethernet.mtu`, `.mac-address`, `.cloned-mac-address`, `.auto-negotiate`, `.speed`, `.duplex`, `.wake-on-lan`. Wi-Fi: `802-11-wireless.ssid`, `.mode`, `.band`, `.channel`, `.hidden`; security settings in `802-11-wireless-security` and `802-1x` groups.

IPv4 methods: `auto` (usually DHCP), `manual`, `disabled`, `link-local`, `shared`. IPv6: `auto` (RA/SLAAC and DHCPv6 as appropriate), `dhcp` (DHCPv6, not a standalone default-router solution), `manual`, `disabled`, `ignore`, `link-local`, `shared` (version dependent). `ignore` does not mean disable IPv6.

Common `ipv4.*`/`ipv6.*`: `addresses`, `gateway`, `dns`, `dns-search`, `dns-priority`, `ignore-auto-dns`, `routes`, `route-metric`, `route-table`, `routing-rules`, `ignore-auto-routes`, `never-default`, `may-fail`, `dhcp-timeout`, `dhcp-hostname`, `dhcp-send-hostname`. IPv4 additionally `dhcp-client-id`, `dad-timeout`; IPv6 `addr-gen-mode`, `ip6-privacy`, `dhcp-duid`, `ra-timeout`, `token`. Supported properties vary; `man nm-settings-nmcli` lists every installed property with values and defaults.

### 4.8 Persistent static IPv4

```bash
sudo nmcli con mod Lab-LAN ipv4.method manual \
 ipv4.addresses 192.168.50.10/24 \
 ipv4.gateway 192.168.50.1 \
 ipv4.dns '1.1.1.1,9.9.9.9' \
 ipv4.dns-search example.test \
 ipv6.method auto
sudo nmcli con up Lab-LAN
ip -br addr
ip route
nmcli device show enp3s0
```

Static dual-stack example (replace documentation IPv6 values with your actual allocation):

```bash
sudo nmcli con mod Lab-LAN ipv6.method manual \
 ipv6.addresses 2001:db8:50::10/64 \
 ipv6.gateway fe80::1 \
 ipv6.dns '2606:4700:4700::1111,2620:fe::fe'
sudo nmcli con up Lab-LAN
ip -6 addr
ip -6 route
```

### 4.9 DHCP and custom DNS

```bash
# Return to automatic configuration and remove previous static settings
sudo nmcli con mod Lab-LAN ipv4.method auto ipv4.addresses '' \
 ipv4.gateway '' ipv4.dns '' ipv4.dns-search '' ipv4.ignore-auto-dns no
sudo nmcli con mod Lab-LAN ipv6.method auto ipv6.addresses '' \
 ipv6.gateway '' ipv6.dns '' ipv6.ignore-auto-dns no
sudo nmcli con up Lab-LAN
# Keep DHCP address and routes but override DNS
sudo nmcli con mod Lab-LAN ipv4.ignore-auto-dns yes ipv4.dns '1.1.1.1,9.9.9.9'
sudo nmcli con up Lab-LAN
```

If static routes were configured previously, remove those explicitly when no longer needed. Use `ipv6.ignore-auto-dns yes` with custom IPv6 DNS to override automatic IPv6 DNS as well. Setting only IPv4 DNS does not guarantee other profiles or IPv6 DNS won't be used.

```bash
sudo nmcli con mod Lab-LAN +ipv4.addresses 192.168.50.11/24
sudo nmcli con mod Lab-LAN -ipv4.addresses 192.168.50.11/24
sudo nmcli con mod Lab-LAN +ipv4.routes '10.20.0.0/16 192.168.50.1 100'
sudo nmcli con mod Lab-LAN ipv4.route-metric 100
sudo nmcli con mod Lab-LAN ipv4.never-default no
```

### 4.10 Advanced profile types

```bash
# VLAN: activate only with a suitable configured switch trunk
sudo nmcli con add type vlan con-name VLAN20 ifname enp3s0.20 dev enp3s0 id 20 connection.autoconnect no
# Bridge (spare NICs only; attach ports using current local syntax)
sudo nmcli con add type bridge con-name LabBridge ifname br0 connection.autoconnect no
# Bond: active-backup mode
sudo nmcli con add type bond con-name LabBond ifname bond0 bond.options 'mode=active-backup,miimon=100' connection.autoconnect no
```

Other connection types include Wi-Fi, VPN, WireGuard, dummy, macvlan, ipvlan, IP tunnel, VRF, veth, and more. List installed type-specific fields using `nmcli con add help` and `man nm-settings-nmcli`. For bridge/bond port syntax, newer releases use `controller` and `port-type`, older ones `master` and `slave-type`. Do not attach the active management NIC without an alternate connection.

---
## 5. `nmtui` — text user interface (not nmui)

`nmtui` edits the same NetworkManager profiles as `nmcli`. No graphical desktop needed.

```bash
sudo nmtui
sudo nmtui edit
sudo nmtui connect
sudo nmtui hostname
# Equivalent executable names, where packaged:
nmtui-edit
nmtui-connect
nmtui-hostname
```

Keyboard: arrows to navigate, Tab/Shift+Tab move focus, Enter selects, Space toggles checkboxes, Esc backs out (behavior depends on screen), Ctrl+C interrupts. `nmtui` has fewer command-line options than nmcli; check `nmtui --help` or `man nmtui`.

Static address procedure:
1. Run `sudo nmtui` and select **Edit a connection**.
2. Select Ethernet profile; choose Edit. Verify device name.
3. In IPv4 CONFIGURATION choose Manual; select Show.
4. Enter address `192.168.50.10/24`, gateway `192.168.50.1`, DNS `1.1.1.1` and `9.9.9.9` (separate entries).
5. Add search domains/routes if required. Set automatically connect if wanted.
6. Under IPv6 choose Automatic or Manual; for manual use actual IPv6 prefix and gateway.
7. Save with OK, then Back; choose Activate a connection and reactivate profile from local console.
8. Verify with `ip a`, `ip r`, `nmcli device show`, `resolvectl status` where available.

For DHCP select Automatic rather than Manual and remove obsolete manual settings. To override automatic DNS, choose the ignore automatically obtained DNS option if available; otherwise use nmcli. Advanced properties may require nmcli.

---
## 6. `ethtool` — Ethernet adapter and driver diagnostics

`ethtool` queries driver, physical link, offloads and hardware capabilities. It does not assign IP addresses or DNS. Hardware, driver, virtual machine and kernel support differ. All examples use `enp3s0`; run read-only commands first.

```bash
ethtool enp3s0
ethtool -i enp3s0
ethtool -S enp3s0
ethtool -k enp3s0
ethtool --help
```

Interpret `Speed` (Mb/s), `Duplex` (Full/Half), `Auto-negotiation`, `Link detected`, `Supported link modes`, `Advertised link modes`, `Link partner advertised link modes`, `Wake-on` and `Port`. No link can indicate cable, switch, disabled port or driver issues; 100Mb/s instead of expected 1Gb/s can reflect cabling or peer capabilities.

### 6.1 Core options, including read/write pairs

| Query | Change | Function and parameters |
|---|---|---|
| `ethtool DEV` | `-s DEV` / `--change` | speed, duplex, autoneg, advertise, port, mdix, wol, sopass, phyad, transceiver, msglvl (support varies) |
| `-i` / `--driver` | — | driver, firmware, bus info |
| `-S` / `--statistics` | — | NIC counters; groups where supported |
| `-k` / `--show-features` | `-K` / `--features` | offloads: rx, tx, sg, tso, gso, gro, lro, rxvlan, txvlan, rxhash, named features |
| `-g` / `--show-ring` | `-G` / `--set-ring` | rx/tx ring sizes; rx-mini, rx-jumbo and other driver-specific settings |
| `-l` / `--show-channels` | `-L` / `--set-channels` | rx, tx, other, combined queues |
| `-c` / `--show-coalesce` | `-C` / `--coalesce` | interrupt batching: rx-usecs, tx-usecs, rx-frames, tx-frames, adaptive-rx/tx and more |
| `-a` / `--show-pause` | `-A` / `--pause` | Ethernet flow control: autoneg, rx, tx |
| `--show-eee` | `--set-eee` | Energy Efficient Ethernet, eee, tx-lpi, tx-timer, advertise |
| `--show-fec` | `--set-fec` | Forward error correction encoding auto/off/rs/baser/llrs as supported |
| `-n` / `-u` | `-N` / `-U` | RX classification/ntuple rules; flow-type, src/dst IP and ports, action, loc, delete |
| `-x` / `--show-rxfh-indir` | `-X` / `--set-rxfh-indir` | RSS queue indirection, hash key/function, equal/weight, contexts |
| `--show-priv-flags` | `--set-priv-flags` | Driver-specific flags |
| `--show-tunable` | `--set-tunable` | Driver tunables e.g. copybreak |
| `--get-phy-tunable` | `--set-phy-tunable` | PHY-specific tunables |
| `--show-eee`, `--show-fec` | corresponding set options | Power/error correction diagnostics |

### 6.2 Specialized operations

| Option | Purpose |
|---|---|
| `-h`, `--help`; `--version` | Installed syntax/version |
| `--json`, `--disable-netlink`, `--debug` | Output/backend/debug where supported |
| `-r`, `--negotiate` | Restart autonegotiation |
| `-p`, `--identify DEV SECONDS` | Blink physical port indicator |
| `-t`, `--test DEV online/offline/external_lb` | Self-test; offline may interrupt link |
| `-d`, `--register-dump` | Register diagnostics |
| `-e`, `--eeprom-dump` | Read adapter EEPROM; offset/length/raw |
| `-E`, `--change-eeprom` | Write EEPROM; dangerous, vendor procedure only |
| `-f`, `--flash` | Flash device firmware, potentially destructive |
| `-P`, `--show-permaddr` | Permanent MAC |
| `-T`, `--show-time-stamping` | Hardware/software timestamping capabilities |
| `-m`, `--dump-module` | Transceiver/module EEPROM, e.g. optical diagnostics |
| `-w`, `--get-dump`; `-W`, `--set-dump` | Driver diagnostic dump |
| `--reset` | Reset device components; potentially disruptive |
| `--cable-test`, `--cable-test-tdr` | Copper cable diagnostics; may disrupt link |
| `--monitor` | Monitor supported ethtool netlink events |
| `--show-phy`, `--phy-statistics` | PHY information and counters where supported |
| `--show-module`, `--set-module` | Module power policy |
| `--show-plca-cfg`, `--set-plca-cfg`, `--get-plca-status` | 10BASE-T1S PLCA configuration/status |
| `--show-mm`, `--set-mm` | MAC merge / frame preemption |
| `--show-pse`, `--set-pse` | Power sourcing equipment, PoE-related controls |
| `--show-rss`, `--set-rss` | RSS settings where available (check local aliases) |

### 6.3 Practical examples

```bash
ethtool -i enp3s0
ethtool -P enp3s0
ethtool -S enp3s0
ethtool -g enp3s0
ethtool -l enp3s0
ethtool -a enp3s0
ethtool -T enp3s0
sudo ethtool -p enp3s0 10
# Prefer negotiation unless the network requires fixed settings
sudo ethtool -s enp3s0 autoneg on
# Lab only: both link partners must support compatible settings
sudo ethtool -s enp3s0 speed 100 duplex full autoneg off
sudo ethtool -s enp3s0 autoneg on
# Lab offload troubleshooting; restore original values afterwards
sudo ethtool -K enp3s0 gro off
sudo ethtool -K enp3s0 gro on
# Enable magic-packet wake-on-LAN if hardware supports it
sudo ethtool -s enp3s0 wol g
```

Offloads reduce CPU workload but can alter how packet captures appear; disabling offloads is not a universal optimization. Ring and interrupt coalescing changes can trade latency, throughput and CPU usage. Inspect before tuning. Most direct settings are runtime-only. NetworkManager can persist supported properties, e.g. `sudo nmcli con mod Lab-LAN 802-3-ethernet.wake-on-lan magic` or `ethtool.feature-gro off` (check property availability). A systemd-networkd deployment can use suitable `.link` options; consult `man systemd.link`.

Full driver-specific syntax: `ethtool --help` and `man ethtool`. The manual contains many additional nested fields, including hardware-specific choices that cannot be enumerated across all NICs.

---
## 7. Persistent configuration files by distribution

Do not configure the same interface simultaneously using incompatible managers. Netplan is a configuration generator for NetworkManager or systemd-networkd. Check the active manager and existing files before changes. Back up configuration and use a local console for critical networking.

| File / directory | Responsibility |
|---|---|
| `/etc/netplan/*.yaml` | Netplan configuration (common Ubuntu) |
| `/etc/NetworkManager/NetworkManager.conf` | Main NetworkManager daemon configuration |
| `/etc/NetworkManager/conf.d/*.conf` | NetworkManager overrides |
| `/etc/NetworkManager/system-connections/*.nmconnection` | Saved keyfile profiles, usually root-only |
| `/etc/sysconfig/network-scripts/ifcfg-*` | Legacy Red Hat profiles; not universal on newer RHEL |
| `/etc/systemd/network/*.network` | networkd address, route, DHCP configuration |
| `/etc/systemd/network/*.netdev` | networkd virtual devices |
| `/etc/systemd/network/*.link` | udev link naming and settings |
| `/etc/network/interfaces`, `/etc/network/interfaces.d/` | ifupdown configuration on Debian and older systems |
| `/etc/resolv.conf` | Resolver nameservers/search list, often generated or symlink |
| `/etc/systemd/resolved.conf`, `/etc/systemd/resolved.conf.d/` | systemd-resolved settings |
| `/etc/hosts` | Static local hostname-to-address mapping |
| `/etc/hostname` | Static hostname |
| `/etc/nsswitch.conf` | Name service lookup sources/order |
| `/etc/sysctl.d/*.conf` | Persistent kernel networking parameters |
| `/etc/iproute2/rt_tables` | Optional routing table names (not actual routes) |
| `/etc/NetworkManager/dispatcher.d/` | Event-triggered scripts (root-owned, trusted only) |

### 7.1 Ubuntu Netplan

Inspect and back up first:

```bash
sudo netplan get
ls -l /etc/netplan
sudo cp -a /etc/netplan /root/netplan-backup
```

Adapt the existing YAML, avoiding overlapping definitions in multiple files. Example `/etc/netplan/60-lab.yaml` (if this is the chosen configuration):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses:
        - 192.168.50.10/24
        - 2001:db8:50::10/64
      routes:
        - to: default
          via: 192.168.50.1
        - to: default
          via: fe80::1
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
        search: [example.test]
```

Use IPv6 example only with actual network values; for automatic IPv6 use `accept-ra: true` with appropriate DHCPv6 settings, removing manual IPv6 address/route. `renderer: NetworkManager` is valid if that backend is intended. YAML indentation uses spaces, never tabs. Prefer `routes` over deprecated gateway4/gateway6 keys.

DHCP alternative with custom IPv4 DNS:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: true
      dhcp6: true
      dhcp4-overrides:
        use-dns: false
      dhcp6-overrides:
        use-dns: false
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
```

RA-provided DNS is separate and may need RA override settings on supported Netplan versions. When both DHCP families enabled with networkd, matching override keys/values are required in many versions.

```bash
sudo chmod 600 /etc/netplan/60-lab.yaml
sudo netplan generate
sudo netplan try
# Confirm working configuration at prompt; automatic rollback is best-effort
sudo netplan apply
netplan status --all # newer versions
```

Other CLI: `get`, `set`, `generate`, `try`, `apply`, `status`, `ip`, `info` (version-dependent). `cloud-init` may generate a Netplan file; follow cloud-init networking policy rather than fighting a generated file.

### 7.2 RHEL / AlmaLinux / Rocky / Fedora: NetworkManager keyfiles

Prefer nmcli. If editing manually, identify file by profile, keep permissions 600, reload and activate. Example keyfile `/etc/NetworkManager/system-connections/Lab-LAN.nmconnection`:

```ini
[connection]
id=Lab-LAN
uuid=REPLACE-WITH-REAL-UUID
type=ethernet
interface-name=enp3s0
autoconnect=true

[ethernet]

[ipv4]
method=manual
address1=192.168.50.10/24,192.168.50.1
dns=1.1.1.1;9.9.9.9;
dns-search=example.test;

[ipv6]
method=auto
```

Generate UUID with `uuidgen`, or use an existing profile UUID only when editing that profile. For DHCP change `[ipv4]` to `method=auto` and remove `address1` and manual DNS if not wanted.

```bash
sudo chmod 600 /etc/NetworkManager/system-connections/Lab-LAN.nmconnection
sudo nmcli connection reload
sudo nmcli connection up Lab-LAN
```

Legacy ifcfg example (only on systems with supported ifcfg plugin):

```ini
TYPE=Ethernet
NAME=Lab-LAN
DEVICE=enp3s0
ONBOOT=yes
BOOTPROTO=none
IPADDR=192.168.50.10
PREFIX=24
GATEWAY=192.168.50.1
DNS1=1.1.1.1
DNS2=9.9.9.9
IPV6INIT=yes
IPV6_AUTOCONF=yes
```

Use `BOOTPROTO=dhcp` for automatic IPv4 and remove obsolete static settings. Modern RHEL versions favor keyfiles; availability of ifcfg varies by release. Do not create both profiles for the same interface with conflicting settings.

### 7.3 systemd-networkd directly (without Netplan controlling the same interface)

`/etc/systemd/network/20-lab.network`:

```ini
[Match]
Name=enp3s0

[Network]
Address=192.168.50.10/24
DNS=1.1.1.1
DNS=9.9.9.9
Domains=example.test
IPv6AcceptRA=yes

[Route]
Destination=0.0.0.0/0
Gateway=192.168.50.1
Metric=100
```

DHCP alternative: under `[Network]`, `DHCP=yes` (both families) or `DHCP=ipv4`, `IPv6AcceptRA=yes`, remove old static address/route. `[DHCPv4] UseDNS=no` overrides DHCPv4 DNS; IPv6 and RA have separate controls. `DNS=` needs a resolver integration such as systemd-resolved to affect normal lookups.

```bash
networkctl list
networkctl status enp3s0
sudo networkctl reload
sudo networkctl reconfigure enp3s0
sudo networkctl renew enp3s0 # supported networkd versions
journalctl -u systemd-networkd -b
```

### 7.4 Debian ifupdown

`/etc/network/interfaces` (only when ifupdown manages device):

```text
auto lo
iface lo inet loopback

auto enp3s0
iface enp3s0 inet static
    address 192.168.50.10/24
    gateway 192.168.50.1
    dns-nameservers 1.1.1.1 9.9.9.9
iface enp3s0 inet6 auto
```

DNS integration requires appropriate resolvconf hooks or another resolver integration. DHCP alternative: `iface enp3s0 inet dhcp`; remove static IPv4 options. `auto` starts at boot; `allow-hotplug` is triggered by device appearance. Apply with `ifdown` then `ifup` from console, not a remote management session.

---
## 8. DNS and DHCP in depth

### DNS client vs DNS server

A resolver uses DNS servers to look up names; authoritative servers publish zone records; recursive resolvers obtain answers on behalf of clients. Setting a DNS server address does not install a DNS server.

```bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
resolvectl status # if systemd-resolved is active
resolvectl query example.org
getent ahosts example.org
dig example.org A
dig example.org AAAA
dig @1.1.1.1 example.org
nslookup example.org
host example.org
dig -x 192.168.50.10
```

`getent` follows system name service rules, including hosts files; `dig` normally sends DNS queries directly. `A` IPv4, `AAAA` IPv6, `CNAME` alias, `MX` mail, `NS` nameservers, `PTR` reverse, `TXT` text, `SOA` zone authority. `dig +short`, `+tcp`, `+trace`, `+time=2`, `+tries=1` are useful. `NXDOMAIN` means name does not exist; `SERVFAIL` server failed to complete lookup; timeout suggests reachability or server issues; `NOERROR` can still have no requested record.

`/etc/resolv.conf` example for an unmanaged traditional resolver only:

```text
nameserver 1.1.1.1
nameserver 9.9.9.9
search example.test
options timeout:2 attempts:2
```

Do not overwrite a managed symlink or generated file. `127.0.0.53` is commonly systemd-resolved's local stub, not the upstream DNS server. Persistent DNS should usually be configured in the network manager. Global systemd-resolved drop-in `/etc/systemd/resolved.conf.d/60-lab.conf`:

```ini
[Resolve]
DNS=1.1.1.1 9.9.9.9
FallbackDNS=8.8.8.8
```

Per-link DNS and routing domains may take precedence; global settings are not a guaranteed override. Runtime testing:

```bash
sudo resolvectl dns enp3s0 1.1.1.1 9.9.9.9
sudo resolvectl domain enp3s0 example.test
sudo resolvectl flush-caches
sudo resolvectl revert enp3s0
```

`/etc/hosts` example: `192.168.50.10 lab-server.example.test lab-server`. Local mapping only, not published DNS. `/etc/nsswitch.conf` `hosts:` line controls lookup sources/order; do not overwrite distribution defaults blindly.

### DHCP client

IPv4 DORA = Discover, Offer, Request, Acknowledge. Lease contains address, mask, router, DNS, duration and possibly other options. Renewal normally occurs before expiration. DHCPv6 uses different message flow (Solicit, Advertise, Request, Reply in common stateful case). RA supplies default IPv6 router and indicates configuration behavior.

NetworkManager often uses its internal DHCP client; don't start a second DHCP client on its device. To renew via NetworkManager, use appropriate reactivation from local console; networkd supports `networkctl renew`. Legacy standalone `dhclient` (if installed and interface unmanaged):

```bash
sudo dhclient -v enp3s0
sudo dhclient -r enp3s0 # release lease, may disconnect
sudo dhclient -6 -v enp3s0
```

`dhclient` is not installed by default on many modern distros; use selected manager instead. DHCP lease paths vary by client: `/var/lib/NetworkManager/`, `/run/systemd/netif/leases/`, `/var/lib/dhcp/`. Inspect with `nmcli device show` or `networkctl status` rather than editing leases.

### Optional isolated lab DHCP/DNS server with dnsmasq

Do not run a second DHCP server on your home LAN. Use a physically or virtually isolated test network, e.g. spare interface `enp4s0` assigned `192.168.60.1/24`. Install dnsmasq using apt/dnf. Check for existing listeners on ports 53 and 67. A drop-in such as `/etc/dnsmasq.d/lab.conf` (ensure config includes this directory):

```ini
interface=enp4s0
bind-interfaces
listen-address=192.168.60.1
dhcp-range=192.168.60.100,192.168.60.150,255.255.255.0,12h
dhcp-option=option:router,192.168.60.1
dhcp-option=option:dns-server,192.168.60.1
domain=lab.test
local=/lab.test/
address=/server.lab.test/192.168.60.1
# Static reservation for a known lab client:
dhcp-host=02:00:00:00:60:10,192.168.60.10
```

```bash
sudo dnsmasq --test
sudo systemctl restart dnsmasq
sudo journalctl -u dnsmasq -b
sudo ss -lunp
```

Only enable DHCP/DNS firewall access on the lab interface/zone. Advertising a gateway does not make the host a router: forwarding and appropriate routing/NAT must be configured separately. Configure an upstream DNS server without creating a local resolver loop. For production DHCP, consider Kea; for authoritative DNS, BIND or another supported server. Their full server configuration is outside this client/network administration guide.

---
## 9. Troubleshooting and security companion commands

| Command | Meaning |
|---|---|
| `ping -c 4 192.168.50.1` | Test ICMP to gateway |
| `ping -6 -c 4 fe80::1%enp3s0` | IPv6 link-local reachability |
| `ping -I enp3s0 -c 4 1.1.1.1` | Select source interface |
| `traceroute -n 1.1.1.1` | Path discovery without DNS |
| `tracepath 1.1.1.1` | Path and MTU discovery |
| `ss -tuln` | Listening TCP/UDP sockets, numeric |
| `sudo ss -tulnp` | Include processes |
| `ss -tan state established` | Established TCP connections |
| `ss -s` | Socket summary |
| `sudo tcpdump -ni enp3s0 -c 30 'arp or icmp or icmp6'` | Inspect link/ICMP traffic |
| `sudo tcpdump -ni enp3s0 -c 30 'port 53'` | Inspect DNS traffic |
| `sudo tcpdump -ni enp3s0 -c 30 'udp port 67 or udp port 68'` | Observe DHCPv4 |
| `curl -I --connect-timeout 5 https://example.org` | Test application-layer HTTPS |
| `hostnamectl` | Hostname and system metadata |
| `rfkill list` | Radio block state |
| `iw dev` | Wireless interface information |
| `bridge link`, `bridge vlan`, `bridge fdb show` | Bridge ports, VLANs, forwarding database |
| `tc -s qdisc show dev enp3s0` | Traffic control counters |
| `sudo nft list ruleset` | Firewall/NAT rules, sensitive topology |
| `sudo firewall-cmd --get-active-zones` | firewalld zone assignment |
| `sudo ufw status verbose` | UFW state where used |
| `journalctl -u NetworkManager -b` | NetworkManager logs |
| `journalctl -k -b` | Kernel driver and link messages |

Use packet capture only on networks you are authorized to monitor. Captures may contain private data; limit duration and protect files. ICMP may be filtered, so failed ping alone does not establish a host is down.

Troubleshooting order:
1. `ip -br link`: is the interface present and UP? `ethtool` for carrier.
2. `ip -br addr`: correct address/prefix? IPv6 tentative or DAD failure?
3. `ip route` and `ip route get 1.1.1.1`: correct gateway and interface?
4. `ip neigh`: gateway MAC resolves? FAILED suggests layer-2 issue.
5. Ping gateway, then remote IP; investigate firewall/routing if remote unreachable.
6. Test DNS via `getent` and `dig` if IP reachability works but hostname fails.
7. `ss` and `curl`: is service listening and application working?
8. Check service logs and packet capture; compare working vs failing configuration.

### Kernel network settings

View settings with `sysctl`:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.tcp_syncookies
```

Sample `/etc/sysctl.d/60-lab-network.conf` for an ordinary host (not a router/container node):

```ini
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.tcp_syncookies = 1
```

`sudo sysctl --system` reloads persistent settings. Do not blindly use host hardening on Kubernetes/router/VPN systems: forwarding and route behavior may be required. `rp_filter=1` strict reverse path filtering may break asymmetric routing; `2` loose mode is often more suitable there. IPv6 forwarding changes RA acceptance behavior; avoid disabling all ICMPv6 (NDP and PMTU depend on it).

---
## 10. Quick comparison and practice plan

| Task | Runtime / inspection | Persistent configuration |
|---|---|---|
| List adapters | `ip link`, `ifconfig -a` | — |
| IP addresses | `ip addr`, `ifconfig` | nmcli/nmtui, Netplan, networkd |
| Routes | `ip route` | profile/Netplan/networkd |
| ARP/NDP | `ip neigh` | normally automatic |
| DHCP | manager client | `ipv4.method auto`, `dhcp4: true`, `DHCP=` |
| DNS | `resolvectl`, `dig` | manager or resolver config |
| Physical link | `ethtool` | manager link settings where supported |
| Wi-Fi | `nmcli device wifi`, `iw` | NetworkManager profile |
| Sockets | `ss` | application config |

Practice: inventory interfaces; identify gateway and DNS; create the namespace lab; configure a spare VM for DHCP; switch to static IPv4; add IPv6 on a lab network; configure custom DNS; reboot and verify persistence; inspect adapter statistics; diagnose deliberate DNS failure in isolated VM; restore automatic configuration. For a home server choose a router DHCP reservation or an unused static address outside dynamic pool; connect Ethernet to router/switch and test SSH from laptop. Avoid changing host networking from WSL expecting Windows Ethernet settings to change.

## 11. Installed-version help and official references

```bash
ip -Version
ip help
ip link help
ip link help vlan
ip route help
man ip
man ip-link
man ip-address
man ip-route
man ip-rule
man ip-neighbour
ifconfig --help
man ifconfig
nmcli --help
nmcli connection help
nmcli connection add help
nmcli device wifi help
man nmcli
man nm-settings-nmcli
man nm-settings-keyfile
man nmtui
ethtool --help
man ethtool
man systemd.network
man systemd.link
man resolved.conf
```

- iproute2: https://man7.org/linux/man-pages/man8/ip.8.html
- ifconfig: https://man7.org/linux/man-pages/man8/ifconfig.8.html
- nmcli: https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli.html
- NetworkManager settings (full property catalog): https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-nmcli.html
- NetworkManager keyfiles: https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nm-settings-keyfile.html
- ethtool: https://man7.org/linux/man-pages/man8/ethtool.8.html
- Ubuntu: https://ubuntu.com/server/docs/network-configuration/
- Netplan YAML: https://netplan.readthedocs.io/en/latest/netplan-yaml/
- Debian: https://www.debian.org/doc/manuals/debian-reference/ch05
- RHEL: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/assembly_configuring-and-managing-network-access_configuring-basic-system-settings

Scope note: this guide includes an actual iproute2 6.15.0 help snapshot and broad explanations of other tools. It is not a claim that every future version, vendor-specific NIC option, or every NetworkManager property is covered. Consult the installed help and linked full manuals for those exhaustive version-specific details. Examples were prepared for study, not executed against your host.
