This page takes you once from an installed Symbiotic VISA to an instrument answering a Python program. It takes about ten
minutes. Each step says what you should see; if you see something else, stop and look in
[Troubleshooting](Troubleshooting).

Pick the path that matches what you have:

- **A GPIB instrument on a Viper488 USB/GPIB adapter** (Classic, Dualic or Kinetic): it needs no driver and no setting, on
  any platform. Follow [path A](#path-a-a-gpib-instrument-on-a-viper488-adapter).
- **A LAN instrument** (one with an Ethernet port that speaks VXI-11 or HiSLIP, as most LXI instruments do): you need no
  adapter at all. Follow [path B](#path-b-a-lan-instrument).

Another GPIB adapter (NI, Keysight, CONTEC) works as in path A once it is set up: see [GPIB adapters](GPIB-adapters)
first. A GPIB instrument behind a LAN/GPIB gateway (Viper488 Etheric, Agilent E5810A) works as in path B, by its own
resource name: see [LAN/GPIB gateways](LAN∕GPIB-gateways).

## Before you start

- Symbiotic VISA is installed ([Installation](Installation)).
- Python 3 and pyvisa are installed: `pip install pyvisa`.
- You know the path of the library on your system:

  | System | Library |
  |---|---|
  | Windows | `C:\Program Files\Symbiotic\visa64.dll` |
  | Linux | `/usr/lib/symbiotic/libvisa64.so` |
  | macOS | `/Applications/Symbiotic.app/Contents/Frameworks/libvisa64.dylib` |

---

## Path A: a GPIB instrument on a Viper488 adapter

### Step 1: connect it

Connect the instrument to the Viper488 adapter with a GPIB cable, switch the instrument on, and plug the adapter into the
computer.
Note the instrument's GPIB address, set on its front panel (22 below).

### Step 2: open Instrument Explorer

Open **Symbiotic Instrument Explorer** from the Start menu (Windows) or the applications menu (Linux), or **Symbiotic** from
Applications (macOS).

**You should see:** on the left, a tree with **GPIB** at the top and, under it, `GPIB0` with your instrument at address 22,
named by the model its `*IDN?` answer gives. The status bar at the bottom says **Service ready**.

> **[Screenshot quick-01]** Instrument Explorer just after opening: the tree with **GPIB**, `GPIB0` (the Viper488 adapter) and one
> instrument under it named by its model, and **Service ready** in the status bar. Frame the instrument's row.

If the tree shows the board but no instrument, check the cable, the address and that the instrument is on, then click
**Refresh** in the toolbar at the top of the window.

### Step 3: talk to it in the console

1. Click the instrument in the tree. Its page shows the **Identification**: manufacturer, model, serial number and
   firmware.
2. Click **Open console**. A console window opens.
3. Type `*IDN?` in **Command** and press **Ctrl+Enter** (or click **Query**).

**You should see:** the instrument's answer under the command, with how many bytes it was and how long it took.

> **[Screenshot quick-02]** The console window after a `*IDN?` query: the command, the answer, the byte count and the time.
> Frame the answer.

In the console, **Enter** only writes the command, **Read** reads what the instrument has to say, **Read STB** reads its status
byte and **Device clear** clears it.

### Step 4: from Python

Close the console, then run this, with your system's library path:

```python
import pyvisa

rm = pyvisa.ResourceManager(r"C:\Program Files\Symbiotic\visa64.dll")
print(rm.visalib)                 # the path you gave: this is Symbiotic VISA
print(rm.list_resources())        # includes 'GPIB0::22::INSTR'
inst = rm.open_resource("GPIB0::22::INSTR")
print(inst.query("*IDN?"))
```

**You should see:** the same answer as in the console.

You are done. Where next:

- More about GPIB: board numbers, write speed, REN, service requests, in [GPIB adapters](GPIB-adapters).
- Give the instrument a name, so that programs open `DMM` instead of `GPIB0::22::INSTR`: [Aliases](Aliases).
- More pyvisa: [Python (pyvisa)](Python-(pyvisa)).

---

## Path B: a LAN instrument

### Step 1: connect it

Connect the instrument to the same network as the computer and switch it on. Read its IP address from its front panel or
its network settings (192.168.1.20 below). From the computer, `ping 192.168.1.20` should answer.

### Step 2: add it in Instrument Explorer

1. Open Instrument Explorer (path A, step 2).
2. Click **LAN instruments** in the tree.
3. Either type its resource name in **A TCPIP resource name**, such as `TCPIP0::192.168.1.20::INSTR`, and click **Add**;
   or, under **Find instruments on the network**, click **Scan now**, wait a second, and click **Add** beside your
   instrument.

**You should see:** the instrument under **LAN instruments** in the tree, named by its model.

> **[Screenshot quick-03]** The **LAN instruments** page after a scan: the found instruments, one with **Add**, one already
> **Listed**; and the tree on the left with the added instrument. Frame the **Add** button.

Symbiotic VISA does not look for LAN instruments by itself: programs see only the ones added here. To have every search also
scan the network, see [LAN instruments](LAN-instruments).

### Step 3: talk to it in the console

As in path A, step 3: click the instrument, then **Open console**, and query `*IDN?`.

### Step 4: from Python

```python
import pyvisa

rm = pyvisa.ResourceManager(r"C:\Program Files\Symbiotic\visa64.dll")
print(rm.visalib)
inst = rm.open_resource("TCPIP0::192.168.1.20::INSTR")
print(inst.query("*IDN?"))
```

A LAN session is opened by the library inside your program, not by the service, so this works with Instrument Explorer closed and no
adapter anywhere.

You are done. Where next:

- HiSLIP, raw sockets and LAN/GPIB gateways: [LAN instruments](LAN-instruments).
- More pyvisa: [Python (pyvisa)](Python-(pyvisa)).
