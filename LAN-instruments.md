Instruments with an Ethernet port are reached over the network with one of three protocols:

| Protocol | Resource name | Notes |
|---|---|---|
| **VXI-11** | `TCPIP0::192.168.1.20::INSTR` (the same as `::inst0::INSTR`) | What most LXI instruments speak. |
| **HiSLIP** | `TCPIP0::192.168.1.20::hislip0::INSTR` | The newer protocol: faster, and with service requests on its own connection. |
| **Raw socket** | `TCPIP0::192.168.1.20::5025::SOCKET` | Plain text over TCP; SCPI instruments usually listen on 5025. |

The host can be a name, an IPv4 address, or an IPv6 address in brackets (`[fe80::1]`). A HiSLIP port other than 4880 is
written `hislip0,4881`.

**A LAN session needs neither the service nor an adapter.** The library connects to the instrument from inside your program.
Symbiotic Explorer and `symbiotic-ctl` are only needed to choose which LAN instruments a search lists.

| You want to | Read |
|---|---|
| Have programs' instrument lists include your LAN instruments | [Listing LAN instruments](#listing-lan-instruments) |
| Find instruments you do not know the address of | [Discovery](#discovery) |
| Know what works on each protocol | [What works](#what-works) |
| Reach GPIB instruments behind a LAN/GPIB gateway | [LAN/GPIB gateways](LAN∕GPIB-gateways) |

## Listing LAN instruments

Programs can open any LAN instrument by its resource name, listed or not. A search (`viFindRsrc`, pyvisa's `list_resources`)
lists only the LAN instruments **you have added**, and among those only the ones that take a connection within 2.5 seconds.
Nothing is sent to an instrument to check this: the connection is only opened and closed.

**In Symbiotic Explorer**: click **LAN instruments** in the tree, type a resource name and click **Add**. Or click **Scan now** under
**Find instruments on the network**, and **Add** beside an instrument it finds.

**From the command line**:

```sh
symbiotic-ctl lan add TCPIP0::192.168.1.20::hislip0::INSTR
symbiotic-ctl lan list                  # each entry, and whether it answers
symbiotic-ctl lan remove TCPIP0::192.168.1.20::hislip0::INSTR
```

The list is kept in `lan.conf` in the settings folder, one resource name per line.

To remove one in Symbiotic Explorer, use its menu in the tree: **Remove…**. The instrument itself is not touched.

**Give your instruments fixed addresses**, on their own network settings or as a reservation in your router's DHCP. The list
holds addresses, so an instrument that comes back at another address is no longer the one listed. An [alias bound to the
instrument](Aliases#binding-an-alias-to-one-instrument) finds it again at its new address.

## Discovery

By default Symbiotic VISA does not look for instruments on the network. Two ways to look:

- **Once, when you ask**: **Scan now** in Symbiotic Explorer, or `symbiotic-ctl lan scan`. It sends a VXI-11 broadcast and an mDNS
  query (for `_vxi-11`, `_hislip` and `_scpi-raw`), waits about a second, and lists what answered. Nothing is added until you
  add it.
- **At every search**: `symbiotic-ctl lan discover on`, or **Every search also scans the network** in Symbiotic Explorer. Every
  program's search then also lists what a scan finds.

Discovery at every search is off by default for two reasons. Each search takes about a second longer. And it lists every
instrument on the network, including other people's, to every program, and some programs send commands to every instrument
they list.

## What works

| | VXI-11 | HiSLIP | Raw socket |
|---|---|---|---|
| Read, write | yes | yes | yes |
| End of message | marked by the instrument | marked by the instrument | only at the termination character, the count or the timeout: set `read_termination` |
| Device clear | yes | yes | discards what is waiting to be read |
| Status byte | yes | yes | with `VI_ATTR_IO_PROT` = `VI_PROT_4882_STRS`, sends `*STB?` |
| Trigger | yes | yes | no |
| Remote / local | yes | yes | no |
| Exclusive lock | yes | yes | no |
| Shared lock | no | yes | no |
| Service requests | yes, see below | yes | no |

**Locks on a LAN instrument are the instrument's own.** They hold against every other program and every other computer,
whatever VISA it uses. An operation on an instrument locked by someone else fails at once with `VI_ERROR_RSRC_LOCKED`.

**Service requests over VXI-11** come back on a connection the instrument opens to your computer. While a VXI-11 session has
events enabled, Symbiotic VISA listens for that connection, on the one local address that reaches that instrument, and stops
when the events are disabled or the session is closed. The listening program is yours (python.exe, LabVIEW…), so Windows'
firewall asks about it the first time: allow it on private networks, or the service requests never arrive. HiSLIP delivers
service requests on the connection it already has, and needs nothing.

**HiSLIP has two modes**, and a session starts in the one the instrument offers. In *synchronized* mode (what most
instruments offer), sending a message discards any reply not yet read. In *overlapped* mode, replies wait in the order of
their queries, so a program can send several queries and then read the replies one by one; only a device clear discards
them. `VI_ATTR_TCPIP_HISLIP_OVERLAP_EN` reads the mode in use. Setting it to the other mode does a device clear that asks the
instrument for that mode; an instrument that will not change keeps the session as it was, and the set returns
`VI_ERROR_NSUP_ATTR_STATE`. `viClear` keeps the session in the mode it is in.

**TCP options**, on VXI-11, HiSLIP and raw socket sessions alike: `VI_ATTR_TCPIP_NODELAY` (on by default) sends each
message at once instead of waiting to gather more, and `VI_ATTR_TCPIP_KEEPALIVE` (off by default) has the system probe a
quiet connection, so that one whose instrument was switched off or unplugged from the network is found broken instead of
staying open. The probes follow the system's own timings, which on Windows, Linux and macOS alike wait two hours of quiet
before the first. A HiSLIP session has two connections, and setting either option sets both.

**Opening** a session is connecting to the instrument. If it does not connect within the open timeout (5 seconds when the
program gives none), the open fails with `VI_ERROR_RSRC_NFOUND`. A connection that breaks later reports
`VI_ERROR_CONN_LOST`.

`host,port` in place of the host (`TCPIP0::192.168.1.20,9010::inst0::INSTR`) connects to that VXI-11 port directly, without
asking the instrument's portmapper on port 111. pyvisa-py uses the same notation.

HiSLIP encryption (TLS) is not supported.

## The instrument's web page

Most LXI instruments have a web page. If the instrument has one, its page in Symbiotic Explorer has **Open its web page in the
browser**. To know whether it has one, Symbiotic Explorer asks the instrument once for its LXI identification on port 80.
A LAN/GPIB gateway's page has the same button for the gateway's own web page.

## LAN/GPIB gateways

GPIB instruments behind a LAN/GPIB gateway, such as the Viper488 Etheric or the Agilent E5810A, are VXI-11 resources too
(`TCPIP0::192.168.1.30::gpib0,5::INSTR`). They have a page of their own: [LAN/GPIB gateways](LAN∕GPIB-gateways).
