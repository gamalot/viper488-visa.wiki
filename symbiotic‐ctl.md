`symbiotic-ctl` is the command-line tool for everything that is not part of VISA: the adapters' settings, which LAN
instruments and serial controllers are listed, aliases, the I/O trace, the service's log and the diagnostics bundle.
Symbiotic Explorer does the same things; use whichever suits you.

It is on the `PATH` on Windows and Linux. On macOS, type it with its path:
`/Applications/Symbiotic.app/Contents/MacOS/symbiotic-ctl`.

Commands about one adapter take `--board N` before the command (board 0 when left out):

```sh
symbiotic-ctl --board 1 speed high
```

## GPIB adapters

| Command | What it does |
|---|---|
| `list` | One line per adapter: board number, kind, serial number, USB product id; `(not attached)` for one unplugged; a remembered T1 level. |
| `speed [low\|normal\|high]` | Sets the adapter's write speed (T1) and remembers it; with no level, only shows it. `normal` forgets a remembered level. [GPIB adapters](GPIB-adapters#write-speed-t1) |
| `ren [on\|off]` | `on`: the adapter holds REN asserted, now and each time it is opened; `off`: the default, released. With neither, shows the setting. [GPIB adapters](GPIB-adapters#ren) |
| `bus [SECONDS]` | Which addresses answered the service's last look at the bus, if no older than SECONDS (12 by default); looks again if it is older. Refused while another program is using the service. |
| `forget` | Removes an unplugged adapter, freeing its board number for the next one. |

## The service

| Command | What it does |
|---|---|
| `clients` | The programs connected to the service now. |
| `locks` | The VISA locks held, and by which program. |
| `log [-n LINES] [-f]` | The end of the service's log, 50 lines by default; `-f` follows it. |
| `diag [FOLDER]` | Makes a diagnostics bundle, in your Downloads folder or the folder given. Starts no service and opens no device. [Service and diagnostics](Service-and-diagnostics#the-diagnostics-bundle) |
| `stop` | Asks the service to exit now. The next program that needs it starts it again. |

## LAN instruments

| Command | What it does |
|---|---|
| `lan` or `lan list` | The LAN instruments a search lists, with whether each answers, and whether discovery is on. |
| `lan add NAME` | Adds a resource name, such as `TCPIP0::192.168.1.20::hislip0::INSTR`. |
| `lan remove NAME` | Takes it out of the list. |
| `lan discover [on\|off]` | Whether every search also scans the network; with neither, shows the setting. |
| `lan scan` | Scans the network once and lists what answers. Adds nothing. |
| `lan scan GATEWAY-IP` | Lists the GPIB addresses that listen behind that LAN/GPIB gateway. |

[LAN instruments](LAN-instruments)

## USB and serial

| Command | What it does |
|---|---|
| `usb` | Every USBTMC device plugged in: the ones used, with their driver, and why the others are not. [USBTMC instruments](USBTMC-instruments) |
| `serial` | Every serial port, with its `ASRL` name; a port set as a GPIB controller says so. Opens no port. |
| `bridge` or `bridge list` | The ports set as Prologix or AR488 controllers. |
| `bridge add PORT [prologix\|ar488]` | Makes a port a GPIB controller (`COM5`, or `/dev/ttyACM0` on Linux). Without a kind, it is found on connecting. |
| `bridge remove PORT` | Makes it a plain serial port again. |

[Prologix and AR488](Prologix-and-AR488), [Serial instruments](Serial-instruments)

## Aliases

| Command | What it does |
|---|---|
| `alias` or `alias list` | Every alias and its resource name. |
| `alias add NAME RESOURCE` | Makes `NAME` an alias of `RESOURCE`, or points an existing one there (which unbinds it). |
| `alias remove NAME` | Removes it. |
| `alias bind NAME` | Binds it to the unit now at its resource name: asks it `*IDN?` once. |
| `alias unbind NAME` | Makes it a name for its resource name again. |

[Aliases](Aliases)

## I/O trace

| Command | What it does |
|---|---|
| `trace status` | Whether recording is on, and where the records are. |
| `trace on` | Starts recording, clearing earlier records. It goes on until `trace off`, without the I/O trace window open. |
| `trace off` | Stops recording. |
| `trace show [-f]` | Prints every program's records, merged by time; `-f` follows new ones. |
| `trace clear` | Deletes the records. |

[I/O trace](I∕O-trace)

## Exit status

`0` when the command did what it was asked. Otherwise a message on standard error, and `1` for a command it does not
understand (it then prints its usage), `2` for an adapter that is not there, `3` when another program is using the adapter or
the service, `4` for anything else.
