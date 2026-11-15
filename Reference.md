| You want to look up | Read |
|---|---|
| How to write a resource name | [Resource names](#resource-names) |
| Which VISA functions and attributes are there | [The VISA API](#the-visa-api) |
| What an error status means here | [Error statuses](#error-statuses) |
| Where a setting is kept | [Files and settings](#files-and-settings) |
| An environment variable | [Environment variables](#environment-variables) |
| What touches the network | [Network](#network) |
| What does not work, or has not been tried | [Limits](#limits) |

## Resource names

Case does not matter. A board number left out is 0 (`GPIB::22` is `GPIB0::22::INSTR`), and `::INSTR` may be left out.

| Kind | Form | Example |
|---|---|---|
| GPIB instrument | `GPIB<board>::<primary>[::<secondary>][::INSTR]` | `GPIB0::22::INSTR`, `GPIB0::9::2::INSTR` |
| GPIB bus | `GPIB<board>::INTFC` | `GPIB0::INTFC` |
| USBTMC | `USB<board>::<vendor>::<product>::<serial>[::INSTR]` | `USB0::0x0957::0x1796::MY12345678::INSTR` |
| VXI-11 | `TCPIP<board>::<host>[::<device>][::INSTR]` | `TCPIP0::192.168.1.20::INSTR`, `::inst0::INSTR` |
| VXI-11, given port | `TCPIP<board>::<host>,<port>::<device>::INSTR` | `TCPIP0::192.168.1.20,9010::inst0::INSTR` |
| Behind a LAN/GPIB gateway | `TCPIP<board>::<host>::gpib0,<address>::INSTR` | `TCPIP0::192.168.1.30::gpib0,5::INSTR` |
| HiSLIP | `TCPIP<board>::<host>::hislip<n>[,<port>]::INSTR` | `TCPIP0::192.168.1.20::hislip0::INSTR` |
| Raw socket | `TCPIP<board>::<host>::<port>::SOCKET` | `TCPIP0::192.168.1.20::5025::SOCKET` |
| Serial, Windows | `ASRL<COM number>[::INSTR]`, or `COM<n>` | `ASRL3::INSTR`, `COM3` |
| Serial, Linux | `ASRL<device path>[::INSTR]` | `ASRL/dev/ttyUSB0::INSTR`; `ASRL1::INSTR` is `/dev/ttyS0` |
| Serial, macOS | `ASRL<n>[::INSTR]`, numbered when first seen | `ASRL1::INSTR`, or `ASRL/dev/cu.usbmodem1234::INSTR` |
| Alias | your own name | `DMM` ([Aliases](Aliases)) |

The host is a name, an IPv4 address, or an IPv6 address in brackets. On Linux, a `/dev/serial/by-id/...` link opens the port
it points to.

## The VISA API

- **Every function of VPP-4.3** is exported, from `visa64.dll` and `visa32.dll` on Windows, `libvisa64.so` on Linux and
  `libvisa64.dylib` on macOS. The headers `visa.h` and `visatype.h` are installed with them.
- **Not supported**, answering `VI_ERROR_NSUP_OPER`: VXI and PXI register access, shared memory, trigger mapping,
  `viGpibControlATN`, `viGpibPassControl`. There are no VXI or PXI resources.
- **Attributes**: every attribute VPP-4.3 gives the resource classes above.
- **Formatted I/O**: `viPrintf`, `viScanf`, `viQueryf`, `viSPrintf`, `viSScanf` and their `viV…` forms, with VISA's own
  conversions (`%b`/`%B` IEEE 488.2 blocks, `%y` raw binary, `%t`/`%T`, arrays, `@1`…`@B` number formats). As VPP-4.3 has it,
  formatted output is buffered: `viPrintf` sends when its format sends `"\n"` (line feed with END), when the buffer fills, or on
  `viFlush`, not at every call. What a `viScanf` does not use is left for the next one. `viBufRead`, `viBufWrite`, `viSetBuf`
  and `viFlush` work on the same buffers.
- **Events**: service requests, I/O completion and exceptions, by queue or handler (exceptions by handler only). Handlers run
  last-installed first, and `VI_SUCCESS_NCHAIN` stops the rest.
- **Asynchronous I/O**: `viReadAsync` and `viWriteAsync` complete before they return (`VI_SUCCESS_SYNC`) and post the I/O
  completion event. `viReadToFile` and `viWriteFromFile` work.
- **Locks**: exclusive and shared, across programs. On a LAN instrument they are the instrument's own locks
  ([LAN instruments](LAN-instruments#what-works)).
- **Searches** (`viFindRsrc`): GPIB instruments that answer a probe of their address; USBTMC instruments in use; the LAN
  instruments you added that take a connection, plus what discovery finds if it is on; serial ports. The aliases window
  decides whether each appears by name, alias or both ([Aliases](Aliases#what-programs-see)). Listing never opens a
  serial port and never sends a command to an instrument.

Non-VISA settings are never presented as VISA attributes. They are in Symbiotic Explorer and `symbiotic-ctl`, and the
write speed is also the exported function `symbioticSpeed(board, level, *out)`.

## Error statuses

What the commonest errors mean with Symbiotic VISA:

| Status | Meaning here |
|---|---|
| `VI_ERROR_TMO` | The instrument did not finish in the timeout. Data already received is returned with it. |
| `VI_ERROR_RSRC_NFOUND` | No such adapter; a LAN instrument did not take a connection; a bound alias's instrument was not found. |
| `VI_ERROR_NLISTENERS` | Nothing listens at that GPIB address. |
| `VI_ERROR_CONN_LOST` | The adapter was unplugged, or the connection to a LAN instrument broke. |
| `VI_ERROR_RSRC_BUSY` | Another program holds the device (a serial port, for example). |
| `VI_ERROR_RSRC_LOCKED` | Another session has locked the instrument. |
| `VI_ERROR_NSUP_OPER` | The operation does not exist for this resource or this adapter. |
| `VI_ERROR_IO` | Anything else that failed on the way. `SYMBIOTIC_TRACE=1` prints the reason. |

A failed read is always an error status, never an empty success.

## Files and settings

| System | Settings folder (every program) | Your own files |
|---|---|---|
| Windows | `C:\ProgramData\Symbiotic` | `%LOCALAPPDATA%\Symbiotic` |
| Linux | `~/.config/symbiotic` | the same |
| macOS | `~/.config/symbiotic` | the same |

On Windows the settings folder is shared by every user of the computer. Each file holds one kind of setting, one entry per
line. A line that cannot be read is ignored, and the rest of the file still counts. Symbiotic Explorer and `symbiotic-ctl` write them
for you; you should never need to edit them, but you can.

| File | Holds | Written by |
|---|---|---|
| `aliases.conf` | Aliases: `DMM = GPIB0::22::INSTR` | aliases window, `symbiotic-ctl alias` |
| `identities.conf` | The unit each bound alias is bound to | aliases window, `symbiotic-ctl alias bind` |
| `lan.conf` | The LAN instruments a search lists, and whether discovery is on | LAN page, `symbiotic-ctl lan` |
| `bridges.conf` | Which serial ports are Prologix or AR488 controllers | Serial ports page, `symbiotic-ctl bridge` |
| `speed.conf` | Remembered T1 levels, by adapter | board page, `symbiotic-ctl speed` |
| `ren.conf` | Adapters that hold REN asserted | board page, `symbiotic-ctl ren` |
| `instruments.conf` | Per instrument: `*IDN?` on or off, hidden, what a search lists; and **List absent instruments** | Symbiotic Explorer |
| `serialports.conf` | macOS only: the number given to each serial port | found ports, the first time |
| `features.conf` | Which parts Symbiotic Explorer shows: `service`, `trace`, `alias_binding`, `version` | Symbiotic Explorer, when missing |
| `pictures.conf`, `pictures/` | Instrument pictures | pictures window |
| `firmware/` | The Keysight 82357B's firmware, which you copy in | you |

Logs and I/O trace records are in your own files: the service's log is `symbioticd.log` in `%LOCALAPPDATA%\Symbiotic\logs`
(Windows), `~/.local/state/symbiotic` (Linux) or `~/Library/Logs/Symbiotic` (macOS). The I/O trace is in
`%LOCALAPPDATA%\Symbiotic\trace` on Windows, and beside the log elsewhere.

Uninstalling leaves the settings folder in place.

## Environment variables

| Variable | Effect |
|---|---|
| `SYMBIOTIC_CONFIG_DIR` | Use this folder for all settings, instead of the folders above. |
| `SYMBIOTIC_TRACE=1` | The library prints, on the program's standard error, the reason behind each error status it returns. |
| `SYMBIOTIC_KS_FIRMWARE` | The 82357B firmware file to load, instead of the one in `firmware/`. |
| `SYMBIOTIC_NI_TRACE`, `SYMBIOTIC_KS_TRACE`, `SYMBIOTIC_CONTEC_TRACE` | The service writes each adapter operation to its log. Set it where the service is started from, and stop a running service first. |
| `SYMBIOTIC_VISACOM_TRACE` | VISA COM logs every interface asked for and every error to `%TEMP%\symbiotic-visacom.log`. |

## Network

What Symbiotic VISA does on the network:

- A LAN session connects from your program to the instrument. Nothing goes through the service.
- While a VXI-11 session has service-request events enabled, your program listens for the instrument's call back, on the one
  local address that reaches it. Nothing else listens on the network.
- A scan (when you ask, or at every search if discovery is on) sends a VXI-11 broadcast on port 111 and an mDNS query.
- Symbiotic Explorer asks a LAN instrument once on port 80 for its LXI identification, to know whether it has a web
  page.

Programs reach the service on the same computer only: a named pipe on Windows, `\\.\pipe\symbiotic-<your user's SID>`, which
refuses other computers and checks that the service runs as you; a Unix socket elsewhere, in a folder only you can read.

## Limits

- **Not implemented**: VXI, PXI, shared memory, trigger mapping; HiSLIP encryption (TLS); `viGpibControlATN`,
  `viGpibPassControl`.
- **Written to the specification, not yet run against the real thing**: a Prologix controller (an AR488 has been); an Agilent
  E5810A (the Viper488 Etheric gateway has been).
- **Serial instruments** have been run on macOS; on Windows and Linux, so far through a loopback only.
- **GPIB secondary addresses** have been run against instruments that ignore them, not yet one that uses them. They do not
  work on a Prologix or AR488.
- **The CONTEC adapter on Linux**, and the macOS package on an Intel Mac, have not been tried.
- **Windows on Arm** has been run in a virtual machine only, not yet on a real ARM laptop; there it has no IVI registrations,
  since no IVI shared components exist for it ([Installation](Installation#windows-on-arm)).
- **On Windows, two users cannot use one USB adapter at the same moment**: each user runs a service of their own, and a USB
  device is given to one at a time.
- **A 32-bit program on a computer with NI-VISA** reaches NI-VISA only when it loads `visa32.dll` by name
  ([IVI registration](IVI-registration#beside-another-visa)).
- **VISA.NET**: a .NET 6 or later program must reference `IviFoundation.Visa` 8.0.2 or later; the `GlobalResourceManager` of
  8.0.0 and 8.0.1 cannot load any vendor's .NET 6 implementation.
- **VISA COM**: a .NET program that creates a session component itself, by ProgID, and hands it to `FormattedIO488` loses the
  "more data" completion code on reads. Opening it through `VISA.GlobalRM` does not.
