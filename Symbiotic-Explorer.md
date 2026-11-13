**Symbiotic Explorer** shows every instrument Symbiotic VISA can reach, lets you talk to each one, and holds the
settings that are not part of VISA. Open it from the Start menu (Windows) or the applications menu (Linux), where it is
**Symbiotic Explorer**, or as **Symbiotic** from Applications (macOS).

Everything Symbiotic Explorer does goes through the same library your programs use, so what it shows is what they see.

| You want to | Read |
|---|---|
| Find your way around | [At a glance](#at-a-glance) |
| Know what an instrument's state means | [The tree](#the-tree) |
| Send commands by hand | [The console](#the-console) |
| Set up an adapter, LAN instruments or serial ports | [Board and group pages](#board-and-group-pages) |
| Change the language, the theme or a VISA-wide setting | [Settings](#settings) |
| Show a picture beside each instrument | [Pictures](#pictures) |

## At a glance

> **[Screenshot window-01]** Symbiotic Explorer's main window with an instrument selected: the toolbar, the tree with GPIB, USB instruments,
> LAN instruments and Serial ports, the instrument's page on the right, and the status bar. Number the parts 1 to 5 to match
> the list below.

1. **The toolbar**: **Refresh** looks for instruments again; **Tools** opens the menu below; the gear opens **Settings**.
2. **The tree**: every adapter and instrument, by kind (below).
3. **The page** of what is selected in the tree.
4. **The status bar**: on the left, the service's state (**Service ready**), which you can click; on the right, the
   version.
5. At the bottom of the tree, **Show N hidden instruments**, when some are hidden.

The **Tools** menu:

| Item | What it opens |
|---|---|
| **Manage aliases…** | The aliases window ([Aliases](Aliases)) |
| **Manage pictures…** | The pictures window ([Pictures](#pictures)) |
| **Open I/O trace…** | The I/O trace window ([I/O trace](I∕O-trace)) |
| **Service and diagnostics** | The service's state, its log, the diagnostics bundle ([Service and diagnostics](Service-and-diagnostics)) |
| **About** | The version and platform |

Zoom with **Ctrl+plus** and **Ctrl+minus**, or Ctrl with the mouse wheel; **Ctrl+0** goes back to 100%. **F5** is the same as
**Refresh**.

## The tree

The tree has one group per kind of instrument:

| Group | Holds |
|---|---|
| **GPIB** | Each adapter (`GPIB0`, `GPIB1`, …) with the instruments on its bus; a Prologix or AR488 controller is one of them |
| **USB instruments** | The USBTMC instruments Symbiotic VISA uses |
| **LAN instruments** | The LAN instruments you added, and those a network scan found |
| **LAN/GPIB gateway** | One group per gateway, after **LAN instruments**, with the GPIB instruments behind it |
| **Serial ports** | Every serial port that is not set as a GPIB controller |
| **Other** | Anything else a search finds; shown only when there is something |

Each instrument is named by the model its `*IDN?` answer gives, and its state is shown beside it:

| State | Meaning |
|---|---|
| **Answering** | It answered. |
| **Not identified** | It is there, but has not given a model: it has not been asked, or did not say. |
| **No answer to \*IDN?** | It is there but did not answer `*IDN?`. Some instruments older than IEEE 488.2 do not. |
| **\*IDN? off** | Asking `*IDN?` is turned off for it. |
| **In use by another application** | A program is using it, so Symbiotic Explorer did not ask `*IDN?` and interrupt that program. It asks again in 30 seconds. |
| **Not found** | A configured LAN instrument that does not take a connection. |
| **Unplugged** | An adapter that has been unplugged. It keeps its board number. |

### What it watches

While Symbiotic Explorer is open and not minimised, it keeps the tree up to date by itself, and the status bar says what came or went:

- adapters, USB instruments and serial ports plugged in or out, every 2 seconds. This only reads the system's device lists;
- LAN instruments, every 10 seconds;
- GPIB instruments switched on or off, every 15 seconds, by looking at each bus. **This is paused while another program is
  connected to the service**, and the status bar says **GPIB watch paused**, so that Symbiotic Explorer never touches an instrument
  a program is using. **Refresh** still looks.

### The instrument's menu

Right-click an instrument (or press the menu key, or Shift+F10) for:

- **Open the console**, **Ask \*IDN? now**;
- **Copy**: its resource name;
- **Hide from the list** / **Show in the list**: hidden instruments are left out of the tree and are never asked `*IDN?`.
  This only affects Symbiotic Explorer: programs still see them. Which names programs see is set in the
  [aliases window](Aliases#what-programs-see);
- **Remove…**: only for a LAN instrument you added, which is then taken out of the list. An instrument that Symbiotic VISA
  finds by itself (GPIB, USB, serial) cannot be removed; hide it instead.

## The instrument's page

- **Identification**: manufacturer, model, serial number and firmware, from `*IDN?`; **Ask \*IDN? now** asks again.
- **Open console**.
- **Aliases**: the names programs can open it by ([Aliases](Aliases)).
- **Ask \*IDN? automatically**: on by default. Turn it off for an instrument older than IEEE 488.2, which may beep, show an
  error or not answer when it is asked. Symbiotic Explorer then never sends it anything by itself.
- **Hide it from the list**: as in the menu.
- For a LAN instrument: the protocol (VXI-11, HiSLIP or socket), and **Open its web page in the browser** if it has one.

## The console

**Open console** opens a console window for that instrument. You can open several, one per instrument.

> **[Screenshot window-02]** A console window after a few commands: a query with its answer, a write, a status byte read,
> with the byte counts and times. Frame the row of buttons.

- Type a command in **Command**. `\n`, `\r` and `\xNN` are escapes for line feed, carriage return and any byte.
- **Query** (Ctrl+Enter) sends the command and reads the answer; **Write** (Enter) only sends it; **Read** reads what the
  instrument has to say.
- **Read STB** reads the status byte; **Device clear** clears the instrument.
- A button beside **Command** asks the instrument for its oldest error (`SYST:ERR?`) without losing what you typed.
- **Timeout (ms)** and **Termination** apply to this console's session.
- **↑** and **↓** go through what you sent.
- For a LAN instrument with more than one protocol, **Protocol** switches between them.
- For a serial port, a row of **Baud**, **Data bits**, **Parity**, **Stop bits** and **Flow control**. Before the console
  has the port open it shows what the port opens at; after, the port as it is. A change is made on the port and kept as
  its default, so the port opens at it from then on, for every program ([Serial instruments](Serial-instruments#settings)).

The console holds its own VISA session, like any program, so it takes part in locks and waits its turn on the bus.

## Board and group pages

### An adapter's page

Click an adapter (`GPIB0`) in the tree:

- the adapter's kind, serial number and the instruments on its bus;
- **Write settling time (T1)**: Low, Normal or High ([GPIB adapters](GPIB-adapters#write-speed-t1));
- **Remote enable (REN)**: **Hold REN asserted on this adapter** ([GPIB adapters](GPIB-adapters#ren)).

An unplugged adapter can be removed from the tree's menu: **Remove…**. Its board number is then free for the next adapter.

### USB instruments

Lists every USBTMC device plugged in, each marked **Used here** (with the driver it is used through) or **Not used**, with
the reason ([USBTMC instruments](USBTMC-instruments)).

### LAN instruments

- The instruments you added, and a box to add one by its resource name.
- **Find instruments on the network**: **Scan now** asks the local networks once, which takes about a second. Nothing is
  added until you click **Add** beside an instrument.
- **Every search also scans the network**: off by default ([LAN instruments](LAN-instruments#discovery)).

A LAN/GPIB gateway has its own page, with **Find its instruments**, and **Open its web page in the browser** if the gateway
has one ([LAN/GPIB gateways](LAN∕GPIB-gateways)).

### Serial ports

Each port, and what it is: a plain **Serial port** (an `ASRL` resource), or a **GPIB controller** (Prologix or AR488,
[Prologix and AR488](Prologix-and-AR488)). Nothing is sent to a port until a program opens it.

## Settings

The gear in the toolbar.

**Personalize** applies to Symbiotic Explorer only:

- **Language** (English or Chinese) and **Theme** (follow the system, light or dark);
- **Zoom**;
- **Close the console windows along with Symbiotic Explorer**: off by default, so the consoles stay open and the application ends
  with the last one.

**VISA on this computer** applies to every program:

- **List absent instruments**: off by default. A search then leaves out a LAN/GPIB gateway's GPIB addresses where nothing
  listens. Turned on, they are listed anyway.
- **Found by other applications** (Windows): the three registrations, each with **Register** or **Unregister**. Windows asks
  for administrator rights. Read [IVI registration](IVI-registration) before you register.
- **Configuration folder**: where the settings that apply to every program are kept.

## Pictures

**Tools › Manage pictures…** gives instruments a picture, shown beside the identification on their page.

> **[Screenshot window-03]** The pictures window with three rules, and the picture editor open in front: a line drawing,
> **Line art on a clear background** ticked, and the pattern `34465A` with the matching instrument listed. Frame the pattern.

- Each picture has a **pattern**: a regular expression tried on the instrument's model, its manufacturer and model, its name
  and its resource name, ignoring case. The first rule that matches is used. `34465A` matches every 34465A.
- **Add picture…**: choose an image, or drop one in. Drag to move it, zoom it, and set its height. The original is kept.
- **Line art on a clear background**: turns a drawing's lines black and its background clear, and shows it in white on the
  dark theme.
- **Export pack…** saves every picture into one `.zip`; **Import pack…** adds a pack's pictures on another computer or for
  another user. A pattern you already have a picture for keeps yours.

## Start options

For a shortcut or a script, `symbiotic-explorer` takes:

| Option | Values |
|---|---|
| `--lang` | `en`, `zh-CN` |
| `--theme` | `system`, `light`, `dark` |
| `--page` | `settings`, `about`, `board:GPIB0`, `group:lan`, `group:usb`, `group:serial`, `instrument:<resource name>` |
