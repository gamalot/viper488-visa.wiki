| You want to | Read |
|---|---|
| Narrow the problem down quickly | [Start with these three](#start-with-these-three) |
| Look up what you see | [By symptom](#by-symptom) |
| Ask for help | [Asking for help](#asking-for-help) |

## Start with these three

1. **Is your program using Symbiotic VISA?** In Python, `print(rm.visalib)`: it must be the path of Symbiotic VISA's
   library ([Python (pyvisa)](Python-(pyvisa)#loading-the-library)). On a computer with another VISA, a program that loads
   "the VISA" by name may get the other one.
2. **Does Symbiotic VISA see the instrument?** Open Symbiotic Explorer. If the instrument is in the tree and answers in
   its console, the hardware and Symbiotic VISA are fine, and the problem is between your program and the library. If it is
   not, the problem is the connection, the driver or the settings: look it up below. `symbiotic-ctl list` (GPIB adapters),
   `symbiotic-ctl usb` and `symbiotic-ctl serial` say the same from the command line.
3. **What did the program actually do?** Open **Tools › Open I/O trace…**, turn on **Record** and run the program again. Every
   VISA call appears with its status: the first one that fails is usually the answer ([I/O trace](I∕O-trace)).

The service's log often says why something failed. It is on the **Tools › Service and diagnostics** page, or:

```sh
symbiotic-ctl log          # the last 50 lines; -f follows it
```

## By symptom

### Loading the library

**pyvisa says it cannot find or load the VISA library.** The path is wrong, or a 32-bit Python is loading the 64-bit library.
Use the path for your system and Python ([Python (pyvisa)](Python-(pyvisa)#loading-the-library)). With no path on Linux or macOS,
pyvisa looks for another VISA's library, which Symbiotic VISA does not replace: give the path.

**`ResourceManager()` without a path works, but my instruments are missing** (Windows). Without a path, pyvisa loads the IVI
VISA router, which reaches Symbiotic VISA only once it is registered. Register it in Symbiotic Explorer's **Settings**
page, or give the path ([IVI registration](IVI-registration)).

**On a Mac, the program stops at loading the library, with no error.** macOS is waiting for someone to answer a question on
the screen about the unsigned package. Answer it, then run `xattr -dr com.apple.quarantine /Applications/Symbiotic.app` once.
If the program still hangs, restart the Mac ([Installation](Installation#macos)).

**A 32-bit program on a computer with NI-VISA does not see Symbiotic VISA's GPIB or USB instruments** (Windows). NI-VISA
installs itself as the 32-bit `visa32.dll`, in place of the IVI router, and it loads only NI's own modules. A 32-bit program
that loads `visa32.dll` by name therefore reaches NI-VISA only. Copy Symbiotic VISA's `visa32.dll` into that program's own
folder: Windows looks there first. VISA COM programs and IVI drivers that use VISA COM are not affected.

### The service

**An error says the service "is older than this client" and "is in use"** after an upgrade. A program started before the
upgrade is still connected to the old service. Close the programs the message lists (or run `symbiotic-ctl stop`) and try
again: the new service then starts by itself.

**Symbiotic Explorer says Service not running, and nothing in the tree.** If you stopped it on the **Service and diagnostics** page,
click **Start the service**. Any program that uses an instrument also starts it.

**Another tool cannot open an adapter or a USB instrument while Symbiotic VISA is idle.** The service holds them while any
program using Symbiotic VISA is connected, and lets go ten seconds after the last one is done. Close those programs, or run
`symbiotic-ctl clients` to see which they are; `symbiotic-ctl stop` makes it let go at once. A serial port is different: it is
let go as soon as the last session using it is closed.

### GPIB

**An adapter is not in `symbiotic-ctl list` or the tree.**

- On Windows, an NI, Keysight or CONTEC adapter that its maker's driver has must be bound to WinUSB first
  ([GPIB adapters](GPIB-adapters#binding-an-adapter-to-winusb-windows)). One with no driver is bound by the binding
  service within a few seconds; if it is not, check that the service **Symbiotic WinUSB binding** is running
  (`sc query SymbioticBind`) and read `%SystemRoot%\Logs\Symbiotic\bind.log`.
- Another program holds it: the manufacturer's software, another VISA, or another user's Symbiotic VISA service. A USB device is
  given to one program at a time.
- A Keysight 82357B needs its firmware file; the log names the file it looked for
  ([GPIB adapters](GPIB-adapters#keysight-82357b)).
- On Linux without the package, the udev rules are missing: `sudo linux/install-udev.sh` from the source tree, then unplug
  and replug the adapter.
- Two adapters of the same kind with the same serial number (or two CONTECs set to the same module ID) cannot be told apart;
  only the first is used, and the log says so.

**The adapter is there but an instrument is not.** Check that it is switched on, its cable, and its GPIB address on its front
panel; then click **Refresh**. An instrument older than IEEE 488.2 may not answer `*IDN?`: it is still listed, as
**Not identified**.

**An instrument's page says In use by another application.** A program is using that instrument, so Symbiotic Explorer does not send
its own `*IDN?`, which would interrupt that program's query. It asks again later; **Ask \*IDN? now** asks at once.

**An instrument answers `*IDN?` but refuses measurement commands, or its error queue has "Command not allowed in local".**
The instrument is in Local because REN is released, which is the default. Turn on **Hold REN asserted on this adapter** on the
board's page ([GPIB adapters](GPIB-adapters#ren)).

**An instrument beeps or shows an error when Symbiotic Explorer is open.** An instrument older than IEEE 488.2 may do so when it is
asked `*IDN?`: turn off **Ask \*IDN? automatically** on its page. Some instruments beep when they return from Remote to Local:
leave REN released, which is the default.

**An unplugged adapter's sessions report `VI_ERROR_CONN_LOST`.** That is expected. Plug it back in and the same sessions work
again ([GPIB adapters](GPIB-adapters#board-numbers)).

### Reads and writes

**A read times out (`VI_ERROR_TMO`).**

- On a raw socket (`::SOCKET`) or a serial port, set `read_termination`: nothing else ends a read there
  ([Python (pyvisa)](Python-(pyvisa)#timeouts-and-termination)).
- The command was not a query, or had an error: read the instrument's error queue (`SYST:ERR?`).
- The answer takes longer than the timeout: raise `inst.timeout`.

**Answers get mixed up, or an instrument reports `-410, Query INTERRUPTED`.** Two programs are querying the same instrument at
once. Lock it around each query ([Python (pyvisa)](Python-(pyvisa)#several-programs-one-instrument)).

### USB, LAN and serial instruments

**A USBTMC instrument is missing.** `symbiotic-ctl usb` lists every USBTMC device plugged in and, for each one not used, why
([USBTMC instruments](USBTMC-instruments)).

**A LAN instrument is missing.** Symbiotic VISA lists only the LAN instruments added in Symbiotic Explorer or with
`symbiotic-ctl lan add`, unless you turn on discovery ([LAN instruments](LAN-instruments)). Check that the computer can reach it:
`ping` its address.

**An instrument behind a LAN/GPIB gateway is missing.** Add it on the gateway's page with **Find its instruments**, or by
its resource name. A search leaves out an instrument that does not listen, for example one switched off; **List absent
instruments** in **Settings** lists it anyway ([LAN/GPIB gateways](LAN∕GPIB-gateways)).

**A LAN instrument's service requests never arrive over VXI-11.** VXI-11 delivers them on a connection the instrument opens
back to the computer, which a firewall may block. Windows asks about it the first time; allow it on private networks. HiSLIP
does not need this.

**A serial port cannot be opened (Linux).** Add yourself to the `dialout` group, then log out and back in
([Installation](Installation#linux)).

**A serial port reports `VI_ERROR_RSRC_BUSY`.** Another program, such as a terminal, has the port open. Close it.

## Asking for help

1. Make a **diagnostics bundle**: **Tools › Service and diagnostics**, then **Make a diagnostics bundle**, and choose where to
   save it. From the command line: `symbiotic-ctl diag`.

   It is a `.zip` with the versions, the settings files, the service's log, the USB devices and serial ports and, on Windows,
   the VISA registrations. It starts no service and opens no device to collect them.
2. **Look through it before you send it.** It holds your instruments' serial numbers, IP addresses and aliases.
3. Open an issue at <https://github.com/gamalot/viper488-visa/issues> and attach it. Say what you did, what you expected and
   what happened instead, with the exact error text.

> **[Screenshot trouble-01]** The **Service and diagnostics** page: the service's state, the log and the **Make a diagnostics
> bundle** button, with the line saying where it was saved and **Show in folder**. Frame the button.
