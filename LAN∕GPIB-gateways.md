A **LAN/GPIB gateway** puts a GPIB bus on the network: GPIB instruments are cabled to the gateway, and the gateway is on the
LAN. Examples are the **Viper488 Etheric** and the **Agilent E5810A**. A gateway speaks VXI-11, so Symbiotic VISA reaches the
instruments behind it from inside your program, with no adapter on the computer and no service involved.

| You want to | Read |
|---|---|
| Know an instrument's resource name | [Resource names](#resource-names) |
| Find the instruments behind a gateway | [Finding the instruments](#finding-the-instruments) |
| Know what works | [What works](#what-works) |

## Resource names

An instrument at GPIB address 5 behind the gateway at 192.168.1.30 is:

```text
TCPIP0::192.168.1.30::gpib0,5::INSTR
```

`gpib0` is the gateway's GPIB interface, and `5` the instrument's primary address. Open it as any other resource:

```python
inst = rm.open_resource("TCPIP0::192.168.1.30::gpib0,5::INSTR")
print(inst.query("*IDN?"))
```

**Give the gateway a fixed address**, on its own configuration page or as a reservation in your router's DHCP. The
instruments behind it are known by the gateway's address: if it comes back at another one, they are no longer the ones
listed.

## Finding the instruments

**In Instrument Explorer**:

1. Click **LAN instruments** in the tree, then **Scan now** under **Find instruments on the network**. A gateway shows up in
   the result as a gateway. Or type the resource name of one instrument behind it, as above, and click **Add**.
2. The gateway now has its own group in the tree, after **LAN instruments**. Click it.
3. On its page, **Find its instruments** addresses each GPIB address from 1 to 30 on the gateway's bus and lists the ones
   that listen. Click **Add** beside each instrument you want listed.

> **[Screenshot gateway-01]** A gateway's page: its address and its own bus address, the instruments added, and the
> **Find its instruments** box after a search, one instrument with **Add**, one already **Listed**. Frame the box.

**Find its instruments** runs only when you click it. It leaves REN as it is, so an instrument that was put in Remote before
may go to Remote again. A gateway without ATN control cannot look for instruments; add their resource names by hand then.

**From the command line**:

```sh
symbiotic-ctl lan scan 192.168.1.30                               # who listens behind that gateway
symbiotic-ctl lan add TCPIP0::192.168.1.30::gpib0,5::INSTR        # list one
```

The instruments added are kept in `lan.conf`, like other LAN instruments ([LAN instruments](LAN-instruments#listing-lan-instruments)).

**What a search lists**: the instruments you added, among them only those that listen when the search asks the gateway. An
instrument switched off is left out. Turn on **List absent instruments** in **Settings** to have them listed anyway.

To remove a gateway, use its menu in the tree: **Remove…** takes the instruments added behind it out of the list. The gateway
and the instruments are not touched.

## What works

- Reads and writes, device clear, trigger and the status byte, through the gateway's VXI-11 link, as for any VXI-11
  instrument ([LAN instruments](LAN-instruments#what-works)).
- The session's attributes give the instrument's GPIB address.
- REN, local lockout and interface clear, through the gateway's own interface link.
- Locks: the gateway's own, so they hold against every computer and every VISA.

A search asks the gateway who listens without sending a command to any instrument.

Some Fluke 8845A/8846A multimeters, and their rebadged versions, answer on the bus even when switched off with their front
panel switch, so a search lists them; their first read then times out. This is the same on a GPIB adapter.

**Gateways have been tested with the Viper488 Etheric, not yet with an Agilent E5810A.**
