[pyvisa](https://pyvisa.readthedocs.io/) is a Python front end for any VISA library. This page says how to point it at
Symbiotic VISA, and what to know when using it there. pyvisa's own documentation covers the rest; everything in it applies.

| You want to | Read |
|---|---|
| Make pyvisa load Symbiotic VISA | [Loading the library](#loading-the-library) |
| Know which resource name to open | [Resource names](#resource-names) |
| Get reads to end where they should | [Timeouts and termination](#timeouts-and-termination) |
| Wait for an instrument instead of polling it | [Service requests](#service-requests) |
| Use one instrument from several programs | [Several programs, one instrument](#several-programs-one-instrument) |

## Loading the library

pyvisa loads the library you give it:

```python
import pyvisa
rm = pyvisa.ResourceManager(r"C:\Program Files\Symbiotic\visa64.dll")
print(rm.visalib)
```

| System | Path |
|---|---|
| Windows, 64-bit Python | `C:\Program Files\Symbiotic\visa64.dll` |
| Windows, 32-bit Python | `C:\Program Files\Symbiotic\visa32.dll` |
| Linux | `/usr/lib/symbiotic/libvisa64.so` |
| macOS | `/Applications/Symbiotic.app/Contents/Frameworks/libvisa64.dylib` |

**Printing `rm.visalib` is worth the line.** It shows which library pyvisa actually loaded. On a computer with more than one
VISA, that is the first thing to check when an instrument is missing.

### Without a path

`pyvisa.ResourceManager()` with no argument loads pyvisa's default library. To have that be Symbiotic VISA:

- **Windows**: register Symbiotic VISA with the IVI VISA router (an installer feature, or Instrument Explorer's
  **Settings** page; [IVI registration](IVI-registration)). pyvisa's default on Windows is the router, which then
  reaches Symbiotic VISA's instruments alongside those of any other VISA you have registered.
- **Any system**: name the library in `.pyvisarc` in your home folder:

  ```ini
  [Paths]
  visa library=/usr/lib/symbiotic/libvisa64.so
  ```

  On Windows, write the Windows path, such as `visa library=C:\Program Files\Symbiotic\visa64.dll`.

### pyvisa-py is something else

`pyvisa.ResourceManager("@py")` loads pyvisa-py, a VISA written in Python. It does not use Symbiotic VISA at all, and it
cannot reach the GPIB adapters Symbiotic VISA drives. Use the library path instead.

## Resource names

`rm.list_resources()` lists the instruments, as `...::INSTR` names. `rm.list_resources("?*")` lists everything, including
`GPIB0::INTFC` and configured `...::SOCKET` resources.

| Instrument | Example |
|---|---|
| GPIB, primary address 22 on the first adapter | `GPIB0::22::INSTR` |
| GPIB, secondary address 2 of primary address 9 | `GPIB0::9::2::INSTR` |
| The GPIB bus itself | `GPIB0::INTFC` |
| USBTMC | `USB0::0x0957::0x1796::MY12345678::INSTR` |
| LAN, VXI-11 | `TCPIP0::192.168.1.20::INSTR` |
| LAN, HiSLIP | `TCPIP0::192.168.1.20::hislip0::INSTR` |
| LAN, raw socket | `TCPIP0::192.168.1.20::5025::SOCKET` |
| GPIB address 5 behind a LAN/GPIB gateway | `TCPIP0::192.168.1.30::gpib0,5::INSTR` |
| Serial, Windows | `ASRL3::INSTR` (COM3; `COM3` also works) |
| Serial, Linux | `ASRL/dev/ttyUSB0::INSTR` |
| Serial, macOS | `ASRL1::INSTR` (numbered when the port is first seen) |
| An alias you defined | `DMM` |

An alias opens with `rm.open_resource("DMM")` like any resource name, and `rm.resource_info("GPIB0::22::INSTR")` shows the
alias a resource has. [Aliases](Aliases) explains how to make them.

## Timeouts and termination

`inst.timeout` is in milliseconds; the default is 2000. A read that gets nothing in that time raises
`pyvisa.errors.VisaIOError` with `VI_ERROR_TMO`. A failed read is always an error, never an empty string.

How a read knows the message has ended depends on the kind of instrument:

- **GPIB, USBTMC, VXI-11 and HiSLIP** mark the end of a message themselves. You do not need `read_termination`.
- **A raw socket and a serial port** have no such mark. A read ends only at the termination character, the requested byte
  count or the timeout. Set it:

  ```python
  inst = rm.open_resource("TCPIP0::192.168.1.20::5025::SOCKET", read_termination="\n", write_termination="\n")
  ```

For a serial instrument, set its line settings too: `inst.baud_rate = 9600`, `inst.data_bits`, `inst.parity`,
`inst.stop_bits`, `inst.flow_control`. These belong to the port, so every program that has it open sees the same values.

Binary blocks work as pyvisa documents them, for example `inst.query_binary_values("CURV?", datatype="h")`.

## Service requests

An instrument can request service (SRQ), for example when a measurement is done, instead of being polled. Service requests
work on GPIB, USBTMC, VXI-11 and HiSLIP:

```python
from pyvisa import constants

SRQ = constants.EventType.service_request
inst.enable_event(SRQ, constants.EventMechanism.queue)
inst.write("*CLS; *ESE 1; *SRE 32")
inst.write("INIT; *OPC")                          # SRQ when the operation completes
inst.wait_on_event(SRQ, 10000)                    # waits up to 10 s
print(inst.read_stb())                            # the status byte, with bit 6 (RQS) set
inst.disable_event(SRQ, constants.EventMechanism.queue)
```

`inst.install_handler(SRQ, handler)` with `constants.EventMechanism.handler` calls a function instead.

A raw socket or a serial instrument has no service requests. With the attribute `VI_ATTR_IO_PROT` set to
`VI_PROT_4882_STRS`, `inst.read_stb()` sends `*STB?` to it instead.

## Several programs, one instrument

Any number of programs can use Symbiotic VISA at once, and they share the adapters: each program's operation goes in turn.
But **one instrument** used by two programs at once is still one instrument. If both send a query and then read, one of them
can get the other's answer, or the instrument reports `-410, Query INTERRUPTED`. That is how IEEE 488.2 instruments behave
under any VISA. Lock the instrument around each query:

```python
with inst.lock_context():
    value = inst.query("MEAS:VOLT:DC?")
```

Locks work across programs. `lock_context()` waits for another program's lock to be released, up to the session's timeout.
An operation on an instrument that another program has locked fails at once with `VI_ERROR_RSRC_LOCKED`; it does not wait.

## Seeing what happened

Instrument Explorer's **I/O trace** (**Tools › Open I/O trace…**) records every VISA call that every program makes
through Symbiotic VISA, with its status, its duration and the first bytes of its data. It is the fastest way to see what a
script actually sent and received ([I/O trace](I∕O-trace)).
