Symbiotic VISA is a VISA library for Windows, Linux and macOS. Programs that already speak VISA, such as pyvisa, LabVIEW, C
and C++ programs, VISA.NET and VISA COM applications and IVI drivers, use it to reach:

- **GPIB instruments** behind a USB adapter: Viper488, NI GPIB-USB-HS, Keysight 82357B or CONTEC GP-IB(USB)FL, or behind a
  Prologix or AR488 controller on a serial port;
- **USBTMC instruments** plugged in by USB;
- **LAN instruments** over VXI-11, HiSLIP or a raw socket;
- **serial instruments** on a COM port or a tty.

It also comes with a configuration window, which shows every instrument it finds and lets you talk to each one, and a
command-line tool, `symbiotic-ctl`.

```python
import pyvisa
rm = pyvisa.ResourceManager(r"C:\Program Files\Symbiotic\visa64.dll")
print(rm.visalib)                                  # which VISA library this is
print(rm.list_resources())                         # ('GPIB0::22::INSTR', 'USB0::0x0957::0x1796::MY12345678::INSTR', ...)
print(rm.open_resource("GPIB0::22::INSTR").query("*IDN?"))
```

## Where to start

| You want to | Read |
|---|---|
| Install it | [Installation](Installation) |
| See an instrument answer, from start to finish, in ten minutes | [Quick start](Quick-start) |
| Connect a GPIB adapter | [GPIB adapters](GPIB-adapters) |
| Use it from Python | [Python (pyvisa)](Python-(pyvisa)) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## What it supports

| | Resource names | Windows | Linux | macOS |
|---|---|---|---|---|
| Viper488 | `GPIB0::22::INSTR`, `GPIB0::INTFC` | yes | yes | yes |
| NI GPIB-USB-HS | the same | yes, once bound to WinUSB | yes | yes |
| Keysight 82357B | the same | yes, once bound to WinUSB; you supply its firmware | yes; you supply its firmware | yes; you supply its firmware |
| CONTEC GP-IB(USB)FL | the same | yes, once bound to WinUSB | not yet tested | yes |
| Prologix GPIB-USB, AR488 | the same, once the port is set as a controller | yes | yes | yes |
| USBTMC instruments | `USB0::0x0957::0x1796::MY12345678::INSTR` | yes | yes | yes |
| LAN instruments | `TCPIP0::192.168.1.20::INSTR`, `::hislip0::INSTR`, `::5025::SOCKET` | yes | yes | yes |
| Serial instruments | `ASRL3::INSTR` (Windows: COM3), `ASRL/dev/ttyUSB0::INSTR` (Linux), `ASRL1::INSTR` (macOS: numbered when first seen) | yes | yes | yes |

Linux packages are built for amd64 and arm64 (a Raspberry Pi 5 with a 64-bit system, for example). The macOS package is built for
both Apple silicon and Intel Macs; it has been run on Apple silicon only.

Some things have been written from the specifications and not yet run against the real thing: a Prologix controller (an
AR488 has been), and an Agilent E5810A (an E5810A-compatible gateway has been). [Reference](Reference) lists every
limit.

## About this page

Version 0.1 (preview). Licence: MIT.

**The Keysight 82357B's firmware** is Keysight's and is not distributed with Symbiotic VISA. If you have the adapter, you
copy the firmware file in yourself; [GPIB adapters](GPIB-adapters#keysight-82357b) says where.
