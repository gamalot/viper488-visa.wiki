Instruments with an Ethernet port are reached over the network with one of three protocols:

| Protocol | Resource name | Notes |
|---|---|---|
| **VXI-11** | `TCPIP0::192.168.1.20::INSTR` (the same as `::inst0::INSTR`) | What most LXI instruments speak. |
| **HiSLIP** | `TCPIP0::192.168.1.20::hislip0::INSTR` | The newer protocol: faster, and with service requests on its own connection. |
| **Raw socket** | `TCPIP0::192.168.1.20::5025::SOCKET` | Plain text over TCP; SCPI instruments usually listen on 5025. |

The host can be a name, an IPv4 address, or an IPv6 address in brackets (`[fe80::1]`). A HiSLIP port other than 4880 is
written `hislip0,4881`.

**A LAN session needs neither the service nor an adapter.** The library connects to the instrument from inside your program.
The configuration window and `symbiotic-ctl` are only needed to choose which LAN instruments a search lists.

| You want to | Read |
|---|---|
| Have programs' instrument lists include your LAN instruments | [Listing LAN instruments](#listing-lan-instruments) |
| Find instruments you do not know the address of | [Discovery](#discovery) |
| Know what works on each protocol | [What works](#what-works) |
| Reach GPIB instruments behind an E5810A or similar | [LAN/GPIB gateways](#langpib-gateways) |

## Listing LAN instruments

Programs can open any LAN instrument by its resource name, listed or not. A search (`viFindRsrc`, pyvisa's `list_resources`)
lists only the LAN instruments **you have added**, and among those only the ones that take a connection within 2.5 seconds.
Nothing is sent to an instrument to check this: the connection is only opened and closed.

**In the window**: click **LAN instruments** in the tree, type a resource name and click **Add**. Or click **Scan now** under
**Find instruments on the network**, and **Add** beside an instrument it finds.

**From the command line**:

```sh
symbiotic-ctl lan add TCPIP0::192.168.1.20::hislip0::INSTR
symbiotic-ctl lan list                  # each entry, and whether it answers
symbiotic-ctl lan remove TCPIP0::192.168.1.20::hislip0::INSTR
```

The list is kept in `lan.conf` in the settings folder, one resource name per line.

To remove one in the window, use its menu in the tree: **Remove…**. The instrument itself is not touched.

**Give your instruments fixed addresses**, on their own network settings or as a reservation in your router's DHCP. The list
holds addresses, so an instrument that comes back at another address is no longer the one listed. An [alias bound to the
instrument](Aliases#binding-an-alias-to-one-instrument) finds it again at its new address.

## Discovery

By default Symbiotic VISA does not look for instruments on the network. Two ways to look:

- **Once, when you ask**: **Scan now** in the window, or `symbiotic-ctl lan scan`. It sends a VXI-11 broadcast and an mDNS
  query (for `_vxi-11`, `_hislip` and `_scpi-raw`), waits about a second, and lists what answered. Nothing is added until you
  add it.
- **At every search**: `symbiotic-ctl lan discover on`, or **Every search also scans the network** in the window. Every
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

**Opening** a session is connecting to the instrument. If it does not connect within the open timeout (5 seconds when the
program gives none), the open fails with `VI_ERROR_RSRC_NFOUND`. A connection that breaks later reports
`VI_ERROR_CONN_LOST`.

`host,port` in place of the host (`TCPIP0::192.168.1.20,9010::inst0::INSTR`) connects to that VXI-11 port directly, without
asking the instrument's portmapper on port 111. pyvisa-py uses the same notation.

HiSLIP encryption (TLS) is not supported.

## The instrument's web page

Most LXI instruments have a web page. If the instrument has one, its page in the window has **Open its web page in the
browser**. To know whether it has one, the window asks the instrument once for its LXI identification on port 80.

## LAN/GPIB gateways

A LAN/GPIB gateway, such as an Agilent E5810A, puts a GPIB bus on the network. An instrument at GPIB address 5 behind it is:

```text
TCPIP0::192.168.1.30::gpib0,5::INSTR
```

and has its GPIB address in its session's attributes. REN, local lockout and interface clear go through the gateway's own
interface link.

In the window, a gateway has its own group in the tree, after **LAN instruments**. On its page, **Find its instruments**
addresses each GPIB address from 1 to 30 on the gateway's bus to see which ones listen, and lists them to add. It does this
only when you press the button. A gateway without ATN control cannot look; add its instruments by hand then. From the
command line, `symbiotic-ctl lan scan 192.168.1.30` does the same.

By default, a search leaves out a gateway's addresses where nothing listens. Turn on **List absent instruments** in
**Settings** to have them listed anyway.

**Gateways have been tested with one E5810A-compatible gateway, not yet with an Agilent E5810A itself.**
