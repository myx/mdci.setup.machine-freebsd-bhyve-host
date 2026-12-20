# MAGIC.md — setup.machine-freebsd-bhyve-host

Maintainer notes. Users read `README.md`. How the packages compose: `../MAGIC.md`.

## Host values reach the shared fragment as context variables

- Each install fragment runs in its own subshell, so a variable set in the instance's own installer never reaches `common-bhyve-network.txt`. A `project.inf` context variable does: the generator exports it at the top of the install script.
- With `BHYVE_LANS` and `BHYVE_SWITCHES` unset the fragment exits 0, so the package is safe in a project that has not adopted it. All input is checked before any command runs.
- A list value arrives with real newlines. The generator escapes special characters in list values, so `+` stands for a space in an alias, and `,` and `^` are not used.
- Some fleet hosts put `wan` itself into a vm switch, so guests get public addresses. Their lan was once carried by `epair0` (a `vlan` mode, now removed) and is a bridge with the member `wan.VID`. `bhv001` also has a `wan` switch, with a manual bridge as lan (`bridge` mode). The fleet4 and fleet5 hosts in ws-2017 create no `wan` switch. They give each
  lan its own manual bridge and switch name (`bridge` lans with
  `BHYVE_WAN_SWITCH=NO`, and the NIC or vlan bridged in as the option). The other ws-2017 hosts were not read in full.
- A bridge lan is created as a `bridgeN` clone and renamed to the lan name
  (`lan23` from `bridge23`, `lan` from `bridge0`). That is the way `wan` is
  named on the fleet6 hosts. A bridge that already exists under another name, such as `bridge27` on `bhv001`, is declared in the last field and kept. Renaming a live bridge would orphan the vm-bhyve switch that names it.
- The ws-2017 hosts share one shape. It is a bridge per lan, the vlan of the NIC as its member, an optional CARP
  alias. It is also a manual vm switch on the bridge, and sometimes a standard
  switch with vlan ports. `NIC.VID` members and ports and `BHYVE_SWITCHES` express it. The vlans are collected from both inputs and created once, before any bridge, because `addm` of a missing vlan fails.
- A bridge lan without an `IFACE` takes the clone number from the digits of its name. Two lans with no digits, such as `adm` and `lan` on the fleet6 hosts, would
  both be `bridge0`. So the step stops and asks for an `IFACE`.
- An alias keeps its colons, so an IPv6 alias works. A hyphen is allowed in a name (`wan-akado`) and becomes `_` in the `rc.conf` variable.
- Not covered, and left in the host installer: a vlan that carries a host
  address itself (`wan.4070` on `bh003`), renaming the NIC. Also left there:
  the host's own address and router. Also not covered: applying an alias before the next network start.
- Tested live on `bhv1h1` (FreeBSD 15.1, `wan` in the `vm-wan` switch, 2026-10-13), changing nothing that stayed: a bridge with `wan.4011` as its member works. The host and the `ae31h1` VM resolved the ARP of `bhv2h1`'s lan address across
  vlan 4011. The VM's lan tap had been moved onto that bridge for seconds. So the `bridge` shape (`wan.4011` member) is the one to use for such a lan.
- Found on `bhv2h1` (2026-10-14), the first deploy that replaced the old epair
  lan under running guests. The bridge was new and the guests' taps stayed on
  the destroyed one. So the guests lost the lan until `ifconfig lan addm tapN`
  was run by hand. The step now ends by finding the taps whose description is `vmnet/GUEST/N/LAN` and adding those that are not members. The test is a stub `ifconfig` run of that block under `sh` and `dash`. A lan
  tap that is not a member is added, and a member and a wan tap are left
  alone. After a reboot the taps come from `vm-bhyve` at guest start, as the `bhv2h1` restart showed. The first deploy that needs no hand repair has not been made yet.
- The step migrates a host that still has the epair variant. It destroys a standard switch that has the name of a bridge lan, and removes
  `epair0` and its `rc.conf` lines (only when `cloned_interfaces` names
  `epair0`). Then it builds the bridge. Replayed offline against that state. The shim can go once `bhv1h1` and `bhv2h1` have run it.
- Found on `bhv1h1` at the first deploy of the bridge shape. The old standard `lan` switch was destroyed (its bridge was `bridge0` renamed
  to `vm-lan`). That leaves unit 0 of the bridge cloner unusable until a
  reboot. `ifconfig bridge0 create` then says the interface exists while `ifconfig bridge0` says it does not. A bridge lan without an `IFACE` therefore takes its numbered clone when that
  works, and a free unit (`ifconfig bridge create`) otherwise. It then renames
  it to the lan name. `rc.conf` keeps `bridge0` with `_name`, which is right at the next boot.
- The removed `vlan` mode (`epair0`) did not receive from vlan 4011 on that host. With `wan.4011` up the vlan child takes the inbound frames and the lan bridge sees none. With `wan.4011` down no ARP reply arrived either, probably the NIC's vlan filter (`VLAN_HWFILTER`), which is not confirmed. The lan to `bhv2h1` was unresolved in both states.
- The `rc.conf` of `bhv1h1` sets `ifconfig_wan_4011` to `down`, while the live interface was up when tested.
- The command sequence was compared offline, with recording stand-ins for `sysrc`, `ifconfig` and `vm`. The fleet hosts and the ws-2017 hosts `bh113` and `bh111s1` give the same commands as before this change. `bh001h3`, `bh003`, `bh011h1` and `bh101t1` were replayed through the new
  inputs. They give the commands their own installers give, apart from three
  differences. The address is written as `a.b.c.d/nn`, `vlans_NIC+=` instead of a list
  assignment. On `bh101t1`, a numbered bridge is kept in place of the one
  renamed to `wan`. Bad input stops with no command. A re-run creates no switch. No host ran it.

## This profile guards on `myx.common`; its floor does not

- `common-bhyve-setup.txt` opens with `which myx.common > /dev/null || (echo "ERROR: install myx.common first!" >&2 ; exit 1)`, the same line `setup.machine-ubuntu` uses.
- The subshell's `exit 1` is the last command of the AND-OR list, so it stops the fragment under the generator's `set -e`.
- It does not protect the floor: `setup.machine-freebsd`'s own steps call `myx.common` with no check (see `../setup.machine-freebsd/MAGIC.md`).

## Renamed install fragments

Older entries here name fragments as they were then called.

- `common-bhyve-setup.txt` is now `common-bhyve.2.setup.txt`.
- `common-bhyve-network.txt` is now `common-bhyve.1.network.txt`.
