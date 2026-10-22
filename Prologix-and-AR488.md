A **Prologix GPIB-USB** controller, or an **AR488** (an open-source GPIB controller, usually built on an Arduino or a
Raspberry Pi Pico), connects to the computer as a serial port and drives a GPIB bus behind it. Once you tell Symbiotic VISA
which serial port it is on, it becomes an ordinary GPIB board: its instruments are `GPIB<n>::<address>::INSTR`, and every
program uses them as it would on any other adapter.

| You want to | Read |
|---|---|
| Set one up | [Setting up](#setting-up) |
| Know what works | [What works](#what-works) |
| Know how AR488 and Prologix differ | [Two dialects](#two-dialects) |

## Setting up

Symbiotic VISA never sends anything to a serial port you have not set up as a controller. It cannot tell a controller from a
serial instrument without sending commands to it, so you say which port it is.

**In Symbiotic Explorer**: click **Serial ports** in the tree, and for the controller's port choose **GPIB controller (kind found on
connecting)**. Or choose **Prologix GPIB-USB** or **AR488** to fix the kind.

> **[Screenshot bridge-01]** The **Serial ports** page with one port set to **GPIB controller (kind found on connecting)**
> and the others as **Serial port**; the tree on the left showing the controller as a GPIB board. Frame the choice.

**From the command line**:

```sh
symbiotic-ctl bridge add COM5               # Windows; the kind is found on connecting
symbiotic-ctl bridge add /dev/ttyACM0 ar488 # Linux, kind fixed
symbiotic-ctl bridge list
symbiotic-ctl bridge remove COM5
```

The controller's board number comes after the USB adapters' ([GPIB adapters](GPIB-adapters#board-numbers)); with
no USB adapter, it is `GPIB0`. Its port is no longer listed or opened as an `ASRL` resource: one port cannot be both.

When it first connects, Symbiotic VISA opens the port at 115200 baud and waits for the controller to start. An Arduino
restarts when its port is opened, which can take a few seconds. It then asks the controller what it is, and sets it up.

A port that sends back what it is sent (a loopback, a modem, a terminal) is recognised as not a controller, and nothing more
is sent to it.

## What works

- Queries, reads and writes, including long ones and reads in several parts.
- Device clear, trigger, the status byte, go to local, local lockout, interface clear.
- Service requests, by queue or handler.
- Locks and several programs at once, as on any board.
- REN on an AR488. A Prologix holds REN asserted itself, so it cannot be released.

`GPIB<n>::INTFC` is there too: through it, interface clear, REN, and reading the SRQ line (and, on an AR488, the REN line).

Not available through a controller: the write speed (T1); secondary addresses; and sending interface messages
(`viGpibCommand`) or reading and writing without addressing. These controllers do not let the computer send interface
messages of its own.

**An AR488 on a Raspberry Pi Pico has been run with an instrument. A real Prologix has not been tried yet**: its support is
written from Prologix's manual and checked against a simulator.

## Two dialects

AR488 accepts all of Prologix's commands, but some of them do different things, so Symbiotic VISA treats the two as two
dialects:

- It recognises an AR488 by its real version string (`++ver real`), even when the AR488 has been set to call itself a
  Prologix.
- **It never sends `++savecfg` to an AR488**, where that command writes the EEPROM every time. On a Prologix it turns
  automatic saving off, so that its settings are not written to EEPROM at every change.
- An AR488 starts with whatever settings its EEPROM holds, so every setting Symbiotic VISA relies on is set explicitly on
  connecting.
- An AR488 sends a long line in pieces of about 128 bytes, each ending the message. Symbiotic VISA sends long writes to an
  AR488 so that the instrument receives one message.
