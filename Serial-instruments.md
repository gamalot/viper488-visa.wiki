An instrument on a serial port (RS-232, or a USB virtual serial port) is an `ASRL` resource. A serial port that has a
Prologix or AR488 GPIB controller on it is a GPIB board instead ([Prologix and AR488](Prologix-and-AR488)).

| You want to | Read |
|---|---|
| Know a port's resource name | [Resource names](#resource-names) |
| Set the baud rate and how messages end | [Settings](#settings) |
| Use one port from several programs | [Sharing a port](#sharing-a-port) |

## Resource names

| System | Resource name |
|---|---|
| Windows | `ASRL<n>::INSTR`, where `n` is the COM number: `ASRL3::INSTR` is COM3. `COM3` also works. |
| Linux | The device path: `ASRL/dev/ttyUSB0::INSTR`, `ASRL/dev/ttyACM0::INSTR`. `ASRL1::INSTR` is `/dev/ttyS0`. A `/dev/serial/by-id/...` link opens the port it points to. |
| macOS | `ASRL<n>::INSTR`, numbered the first time the port is seen, and the same number for that device afterwards, whatever USB port it is on. `ASRL/dev/cu.usbmodem1234::INSTR` opens it too. The Mac's own ports (Bluetooth, the debug console) are not listed. |

`symbiotic-ctl serial` lists the ports. On macOS the numbers are kept in `serialports.conf`; you may edit it.

**Listing ports opens none of them**: opening a port raises DTR, which restarts an Arduino and many boards like it. Nor does
opening a session check that anything is there: there is no way to ask a serial port. A port another program has open
reports `VI_ERROR_RSRC_BUSY`.

**On Linux** you must be in the group that owns the port, `dialout` on most distributions:

```sh
sudo usermod -aG dialout $USER     # then log out and back in
```

## Settings

A port opens at its default settings: 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control, DTR and RTS set,
unless you have given it others. To give a port other defaults:

- in Symbiotic Explorer, open the console on the port: a row under the buttons has **Baud**, **Data bits**, **Parity**,
  **Stop bits** and **Flow control**. A change is made on the port at once if the console has it open, and kept as its
  default.
- from the command line: `symbiotic-ctl serial set COM3 baud=115200` (also `data=5..8`, `parity=none|odd|even|mark|space`,
  `stop=1|1.5|2`, `flow=none|xon|rts|dtr`); `symbiotic-ctl serial reset COM3` goes back to 9600 8N1. On Linux name the
  port by its path, `/dev/ttyUSB0`. `symbiotic-ctl serial` shows each port's defaults.

The defaults are kept in `serial.conf` in the configuration folder and given to the port whenever it is opened while no
other program has it open. A program can still set its own settings through VISA; those last only while the port is
open, and the next program gets the defaults again. In pyvisa:

```python
inst = rm.open_resource("ASRL3::INSTR", read_termination="\n", write_termination="\n")
inst.baud_rate = 115200
inst.parity = pyvisa.constants.Parity.none
inst.flow_control = pyvisa.constants.ControlFlow.none
```

- **Line settings belong to the port**: baud rate, data bits, parity, stop bits, flow control, XON/XOFF characters, DTR and
  RTS. Every session on the port sees the same values, and a change made by one program applies to all. If a USB serial
  adapter is unplugged and plugged back, they are set again; it does not fall back to 9600.
- **How a message ends belongs to each session**. A read ends at the termination character by default
  (`VI_ATTR_ASRL_END_IN`), so set `read_termination`. A write adds nothing by default (`VI_ATTR_ASRL_END_OUT`); pyvisa's
  `write_termination` adds the character. A write can also end with a break.
- Not supported: mark and space parity and DTR/DSR flow control on macOS; the 8th bit as an end marker, and a break as the
  end of a read, anywhere. Setting them returns an error and keeps the old value.

**`viClear`** discards both buffers and sends a break, as NI-VISA does. A serial port has no status byte, trigger or service
requests, so for an IEEE 488.2 instrument set `VI_ATTR_IO_PROT` to `VI_PROT_4882_STRS`: `viReadSTB`, `viAssertTrigger` and
`viClear` then send `*STB?`, `*TRG` and `*CLS`.

## Sharing a port

The service opens the port for every session that uses it, so several programs can use one serial instrument at once, and
locks hold between them. The port is closed as soon as the last session using it is closed, so a terminal program or a
vendor's tool can use it straight after.

While Symbiotic VISA has the port, other programs cannot open it. On Linux, Symbiotic VISA holds it exclusively too
(`TIOCEXCL` and `flock`, like pyserial's `exclusive=True`).

If a USB serial adapter is unplugged, its sessions report `VI_ERROR_CONN_LOST`. When it is back, the next operation opens it
again with its settings.

Serial instruments have been run on macOS; on Windows and Linux, so far through a loopback only, at up to 3 Mbaud.
