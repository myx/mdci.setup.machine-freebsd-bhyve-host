# setup.machine-freebsd-bhyve-host

A FreeBSD profile for a bhyve virtualisation host, on top of the FreeBSD floor.

Maintainer notes: `MAGIC.md`. How the packages compose: `../MAGIC.md`.

## Requires

- `standard/setup.machine-freebsd`.
- `standard/setup.feature-myx.common`. The step stops with `ERROR: install myx.common first!` when it is missing (for example with `MYX_COMMON_SKIP_INSTALL` set).

## What it installs and configures

Two steps. The first, `host/install/common-bhyve.2.setup.txt`:

- `myx.common setup/bhyve`, `setup/ipfw-open`, `tune/networkSpeed`, `setup/client` (for `root`) and `setup/server`.
- `sysrc rcshutdown_timeout="600"`.
- Package `smartmontools`, with `pkg install`.

The second, `host/install/common-bhyve.1.network.txt`, creates the host's vlans, lans and vm switches, and the `wan` switch. It is idempotent and does nothing unless `BHYVE_LANS` or `BHYVE_SWITCHES` is set.

## Inputs

Declared by the instance project, as `image-install:context-variable:<NAME>:<operation>:<value>`.

| Variable | Meaning |
|---|---|
| `BHYVE_LANS` | The host's lans, one `insert` each, as `NAME:MODE:ADDRESS[:OPTION[:IFACE]]`. Unset: no network step runs. |
| `BHYVE_SWITCHES` | Standard vm switches with ports, one `insert` each, as `NAME:PORT[+PORT]`. A port written `NIC.VID`, such as `wan.4069`, is created as a vlan. Replaces the default `wan` switch. |
| `BHYVE_LAN_ALIASES` | Alias addresses such as CARP, one `insert` each, as `NAME:ARGS` with `+` for spaces. Written to `rc.conf`, applied at the next network start. |
| `BHYVE_WAN_SWITCH` | `NO` creates no default `wan` switch, for bridge lans only. Default `YES`. Not read when `BHYVE_SWITCHES` is set. |

A lan:

- `NAME` is the vm switch name. For a `bridge` lan it is also the interface name, as `wan` is: `lan`, `lan23`, `lan27`. Lower case letters, digits and `-`, starting with a letter. A bridge lan without an `IFACE` is the clone `bridgeN`, N being the digits of its name (`bridge0` with none), so two lans with no digits need an `IFACE` each.
- `ADDRESS` is the host's address on the lan, as `a.b.c.d/nn`.
- `MODE` is `bridge`. It is the only mode.
- `OPTION` is the interfaces added to the bridge, joined by `+`, such as `igb1` or `wan.4015+ixl1`. A member written `NIC.VID` is a vlan, and the step creates it (`vlans_NIC`, `ifconfig_NIC_VID`, `ifconfig NIC.VID create up`). `IFACE` names an existing bridge that keeps its own name, such as `bridge27`.

Examples:

- `lan:bridge:172.16.111.254/16:wan.4011` (a fleet host, vlan 4011 on `wan` created and added)
- `lan:bridge:192.168.27.253/24::bridge27` (another fleet host, its existing bridge kept)
- `lan23:bridge:192.168.23.254/24:igb1` (a bridge named `lan23`, with `igb1` added)
- `lan23:bridge:192.168.23.253/24:wan.4043:bridge23` (a ws-2017 host, vlan 4043 on `wan` created and added)
- `BHYVE_SWITCHES`: `wan:wan.4069`, or two lines `wan:wan` and `wanh3:wan.4012`

A host that still has the older `lan` as a standard switch on `epair0a`: the step destroys that switch, removes `epair0` and its `rc.conf` lines, and builds the bridge. The VMs on that lan lose it until their tap is on the new bridge, and the step ends by moving every tap whose description names the lan (`vmnet/GUEST/N/LAN`) onto the bridge when it is not a member. A restarted guest gets its tap from `vm-bhyve` anyway.
- `BHYVE_LAN_ALIASES`: `lan77:inet+192.168.77.250/24+vhid+31+advskew+200+pass+secret`

The floor's inputs apply too (see `../setup.machine-freebsd/README.md`).
