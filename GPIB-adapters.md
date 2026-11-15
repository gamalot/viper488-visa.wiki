Symbiotic VISA drives four kinds of USB/GPIB adapter directly, without the adapter manufacturer's software. Each adapter is a GPIB
**board**: the first is `GPIB0`, and an instrument at address 22 on it is `GPIB0::22::INSTR`. A Prologix or AR488 controller
on a serial port is a board too: see [Prologix and AR488](Prologix-and-AR488). A LAN/GPIB gateway, such as the Viper488
Etheric, is not an adapter on the computer but an instrument on the network: see [LAN/GPIB gateways](LAN∕GPIB-gateways).

| You want to | Read |
|---|---|
| Get an adapter working | [Setting up each adapter](#setting-up-each-adapter) |
| Know which adapter is `GPIB0` and which `GPIB1` | [Board numbers](#board-numbers) |
| Make writes faster, or slower for a long cable | [Write speed (T1)](#write-speed-t1) |
| Stop instruments from going to Remote or beeping | [REN](#ren) |
| Use service requests, secondary addresses or the bus itself | [More GPIB](#more-gpib) |

## Setting up each adapter

| Adapter | Windows | Linux | macOS |
|---|---|---|---|
| **Viper488 USB/GPIB adapter** (Classic, Dualic, Kinetic) | nothing to do | nothing to do (the package's udev rules) | nothing to do |
| **NI GPIB-USB-HS** | nothing to do; [bind it](#binding-an-adapter-to-winusb-windows) if NI's driver has it | nothing to do | nothing to do |
| **Keysight 82357B** | copy in its firmware; [bind it](#binding-an-adapter-to-winusb-windows) if Keysight's driver has it | copy in its firmware | copy in its firmware |
| **CONTEC GP-IB(USB)FL** | nothing to do; [bind it](#binding-an-adapter-to-winusb-windows) if CONTEC's driver has it | not yet tested | nothing to do |

Plug the adapter in, then check with `symbiotic-ctl list` or Symbiotic Explorer's tree. `symbiotic-ctl list` prints one
line per adapter: its board number, its kind (`viper`, `ni`, `keysight`, `contec` or `prologix`), its serial number and its USB
product id.

```text
$ symbiotic-ctl list
board 0: ni serial 01E80000 pid 0x709b
board 1: keysight serial MY00000000 pid 0x0718
```

### Viper488 USB/GPIB adapters

The Viper488 Classic, Dualic and Kinetic are Viper488's USB/GPIB adapters. They identify themselves to Windows as WinUSB
devices, so no driver is needed on any platform. Nothing to set up.

### Binding an adapter to WinUSB (Windows)

On Windows, a USB device is opened through its driver, and Symbiotic VISA opens the NI, Keysight and CONTEC adapters
through Windows' own **WinUSB** driver.

**An adapter with no driver needs nothing from you.** The installer's binding service gives it WinUSB within a few
seconds of being plugged in ([Installation](Installation#install)). This is the case on a computer where the
adapter's maker's software was never installed. The Keysight 82357B is bound twice, once before and once after its firmware
is loaded, because it then comes back as a different USB device; the service does both.

**An adapter on its maker's driver** (NI-488.2, Keysight IO Libraries or CONTEC's driver installed it) keeps that driver,
which only the maker's software can use. To use it with Symbiotic VISA, bind it by hand, from PowerShell run as
administrator, in the installation folder:

```powershell
cd "C:\Program Files\Symbiotic\windows"
.\winusb-bind.ps1 -VidPid 3923:709B      # NI GPIB-USB-HS
.\winusb-bind.ps1 -VidPid 0957:0518      # Keysight 82357B, before its firmware is loaded
.\winusb-bind.ps1 -VidPid 0957:0718      # Keysight 82357B, after its firmware is loaded
.\winusb-bind.ps1 -VidPid 06CE:8314      # CONTEC GP-IB(USB)FL
```

Bind only the adapters you have; the 82357B needs both lines. **Binding takes the adapter away from its maker's software**:
it no longer sees the adapter until you unbind it. The binding is remembered: if Windows gives the adapter its maker's driver
again (when that software is reinstalled, for example), the service puts it back on WinUSB.
`winusb-unbind.ps1 -VidPid ...` forgets it and gives the adapter back to its maker's driver.

Both scripts use Windows' own WinUSB driver, signed by Microsoft; they install no driver package and no certificate.

**Tested**: an NI GPIB-USB-HS with no driver, bound by the service (Windows 11 on ARM, in a virtual machine); a Keysight
82357B with no driver, both of its states bound by the service, firmware loaded in 14 s (Windows 11, x64); a CONTEC
GP-IB(USB)FL taken off CONTEC's driver with `winusb-bind.ps1` (Windows 11, x64). Each was then used with a GPIB instrument.

### Keysight 82357B

The 82357B has no firmware of its own: it is blank each time it is plugged in, and the computer must load its firmware into
it. The firmware is Keysight's, and Symbiotic VISA may not distribute it. The file is `measat_releaseX1.8.hex`; it can be
downloaded from the [linux_gpib_firmware](https://github.com/fmhess/linux_gpib_firmware) repository, in its
[`agilent_82357a`](https://github.com/fmhess/linux_gpib_firmware/tree/master/agilent_82357a) folder. Copy it into the
`firmware` folder of the settings folder:

| System | Folder |
|---|---|
| Windows | `C:\ProgramData\Symbiotic\firmware\` |
| Linux, macOS | `~/.config/symbiotic/firmware/` |

The first time a program uses the adapter after it is plugged in, the service loads the firmware and waits for the adapter to
come back. This takes about 12 seconds. The adapter rejects the first load every time, so the service always loads it twice.

Without the file, the adapter is left out of the instrument list, and the service's log says which file it is looking for.

### CONTEC GP-IB(USB)FL

The CONTEC works, but its firmware is slow by construction: a few milliseconds per operation, and about 80 to 100 KiB/s for
large transfers. It also has one limit the other adapters do not have. A message longer than 2026 bytes that is only
partly read, while another instrument on the same bus is used, cannot be resumed: the next read of that instrument reports an
error rather than returning data a byte short. Read long answers to the end before addressing another instrument.

## Board numbers

When the service starts, it numbers the adapters it finds in this order: Viper488 adapters, then NI, then Keysight, then CONTEC,
each kind by serial number, then the Prologix and AR488 controllers. With one adapter, it is always `GPIB0`.

While the service runs, **a number stays with its adapter**:

- An adapter that is unplugged keeps its number, marked **Unplugged** in the tree and `(not attached)` by
  `symbiotic-ctl list`. Its sessions report `VI_ERROR_CONN_LOST`; opening it reports `VI_ERROR_RSRC_NFOUND`.
- Plugged back in, it gets the same number, and its open sessions work again.
- A new adapter takes the next free number.

When the service exits (ten seconds after the last program is done) and starts again, the adapters are numbered afresh in
the order above. A program that must find one particular instrument whatever board it is on should open it by an
[alias](Aliases) bound to that instrument.

To give up an unplugged adapter's number, remove it: in Symbiotic Explorer's tree, open the board's menu and choose **Remove…**; or
run `symbiotic-ctl --board 1 forget`. The next new adapter takes that number.

## Write speed (T1)

T1 is how long the adapter holds each byte it writes before signalling it valid. It only affects writing; reading speed is
set by the instrument. Three levels:

| Level | Viper488 adapter | NI | 82357B |
|---|---|---|---|
| Low | 2 µs | 2 µs | about 2 µs |
| Normal (default) | 1.1 µs first byte, then 0.5 µs | 500 ns | about 500 ns |
| High | 1.1 µs first byte, then 0.35 µs | 350 ns | about 350 ns |

The CONTEC has no levels. **High** suits a short cable and fast instruments; use **Low** if an instrument loses bytes on a
long cable or with many instruments on the bus.

Set it on the board's page in Symbiotic Explorer (**Write settling time (T1)**), or:

```sh
symbiotic-ctl --board 0 speed high       # set
symbiotic-ctl --board 0 speed            # only show it
```

A level is **remembered** for that adapter, by its serial number, and set again each time it is opened, on whatever USB port
and whatever board number. `symbiotic-ctl list` shows a remembered level, so an adapter left on High is not forgotten when it
is moved to a long cable. Setting **Normal** forgets it.

## REN

REN (remote enable) is the GPIB line that lets instruments go to **Remote**: an instrument addressed while REN is asserted
leaves its front panel's control, and some instruments beep when they return to **Local**.

By default, Symbiotic VISA **releases REN** when it opens an adapter. Instruments are then addressed and answer queries
without going to Remote, and Symbiotic Explorer's periodic look at the bus does not make them beep.

Some instruments refuse certain commands in Local; a Fluke 8846A, for example, answers `READ?` only in Remote. For an adapter
with such instruments, turn on **Hold REN asserted on this adapter** on its board page, or:

```sh
symbiotic-ctl --board 0 ren on      # assert it now and each time the adapter is opened
symbiotic-ctl --board 0 ren off     # back to the default
```

A program can still assert and release REN itself (`viGpibControlREN`, pyvisa's `control_ren`); the setting only decides what
the line is when the adapter is opened. A Prologix controller holds REN itself, so the setting has no effect on it.

## More GPIB

- **Service requests** work on all four adapters, by queue or by handler ([pyvisa's example](Python-(pyvisa)#service-requests)).
  The service watches the SRQ line and serial-polls the requester; `viReadSTB` then returns the status byte it found.
- **Secondary addresses**: `GPIB0::9::2::INSTR` is secondary address 2 (0 to 30) of primary address 9. They work on all four
  adapters, but not on a Prologix or AR488. Opening one does not check that anything is there; the first operation says so. A
  search lists primary addresses only. They have been tried on instruments that ignore secondary addresses, not yet on one
  that uses them.
- **The bus itself**: `GPIB0::INTFC` is a session on the whole bus. `viGpibCommand` sends interface messages with ATN, and
  reads and writes then move data without addressing anyone. A Viper488 adapter needs firmware with the interface level for this.
- **Not supported**: `viGpibControlATN` and `viGpibPassControl` return `VI_ERROR_NSUP_OPER`.
- **Seeing the bus**: `symbiotic-ctl --board 0 bus` shows which addresses answered the service's last look at the bus.
