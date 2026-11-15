Symbiotic VISA is a VISA runtime for Windows, Linux and macOS: an implementation of VISA, the standard I/O interface for
test and measurement instruments (IVI Foundation, VPP-4.3), as NI-VISA and Keysight VISA are. Programs that already speak
VISA, such as pyvisa, LabVIEW, C and C++ programs, VISA.NET and VISA COM applications and IVI drivers, use it to reach:

- **GPIB instruments** behind a USB/GPIB adapter (a Viper488 USB/GPIB adapter: Classic, Dualic or Kinetic; NI GPIB-USB-HS;
  Keysight 82357B; CONTEC GP-IB(USB)FL), behind a Prologix or AR488 controller on a serial port, or behind a LAN/GPIB
  gateway (Viper488 Etheric, Agilent E5810A);
- **USBTMC instruments**;
- **LAN instruments** over VXI-11, HiSLIP or a raw socket;
- **serial instruments**.

It also comes with **Symbiotic Explorer**, a graphical application that shows every instrument it finds and
lets you talk to each one, and a command-line tool, `symbiotic-ctl`.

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
| Reach GPIB instruments over the network | [LAN/GPIB gateways](LAN∕GPIB-gateways) |
| Use it from Python | [Python (pyvisa)](Python-(pyvisa)) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## What it supports

| | Resource names | Windows | Linux | macOS |
|---|---|---|---|---|
| Viper488 USB/GPIB adapters (Classic, Dualic, Kinetic) | `GPIB0::22::INSTR`, `GPIB0::INTFC` | yes | yes | yes |
| NI GPIB-USB-HS | the same | yes (on WinUSB) | yes | yes |
| Keysight 82357B | the same | yes (on WinUSB); you supply its firmware | yes; you supply its firmware | yes; you supply its firmware |
| CONTEC GP-IB(USB)FL | the same | yes (on WinUSB) | not yet tested | yes |
| Prologix GPIB-USB, AR488 | the same, once the port is set as a controller | yes | yes | yes |
| LAN/GPIB gateways (Viper488 Etheric, Agilent E5810A) | `TCPIP0::192.168.1.30::gpib0,5::INSTR` | yes | yes | yes |
| USBTMC instruments | `USB0::0x0957::0x1796::MY12345678::INSTR` | yes | yes | yes |
| LAN instruments | `TCPIP0::192.168.1.20::INSTR`, `::hislip0::INSTR`, `::5025::SOCKET` | yes | yes | yes |
| Serial instruments | `ASRL3::INSTR` (Windows: COM3), `ASRL/dev/ttyUSB0::INSTR` (Linux), `ASRL1::INSTR` (macOS: numbered when first seen) | yes | yes | yes |

The Windows package is built for x64 and for ARM computers (Windows 11 on Arm; run in a virtual machine so far). Linux packages
are built for amd64 and arm64 (a Raspberry Pi 5 with a 64-bit system, for example). The macOS package is built for both Apple
silicon and Intel Macs; it has been run on Apple silicon only.

Some things have been written from the specifications and not yet run against the real thing: a Prologix controller (an
AR488 has been), and an Agilent E5810A (the Viper488 Etheric gateway has been). [Reference](Reference) lists every
limit.

## About this page

Version 0.1 (preview). Licence: MIT.

**The Keysight 82357B's firmware** is Keysight's and is not distributed with Symbiotic VISA. If you have the adapter, you
copy the firmware file in yourself; [GPIB adapters](GPIB-adapters#keysight-82357b) says where.
