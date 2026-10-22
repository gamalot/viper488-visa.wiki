An **alias** is a name of your own for an instrument, such as `DMM`, that any program can open instead of its resource name:

```python
dmm = rm.open_resource("DMM")          # instead of rm.open_resource("GPIB0::22::INSTR")
```

A program written with aliases holds no address. Move the multimeter to another GPIB address, adapter or computer, and you
change the alias, not the program. Bind the alias to the instrument, and Symbiotic VISA finds it again by itself.

| You want to | Read |
|---|---|
| Give an instrument an alias | [Making an alias](#making-an-alias) |
| Choose what programs see in their instrument list | [What programs see](#what-programs-see) |
| Have an alias follow one instrument wherever it is plugged in | [Binding an alias to one instrument](#binding-an-alias-to-one-instrument) |

## Making an alias

**In Instrument Explorer**: **Tools › Manage aliases…** lists every resource name Symbiotic VISA knows. Click **+** on a resource name,
type the alias and save. The pencil changes an alias, and the bin removes it.

> **[Screenshot alias-01]** The aliases window: a few resource names, two of them with aliases, one row with **+** framed, and
> the **Listed to applications as** column. Frame the **+** button.

**From the command line**:

```sh
symbiotic-ctl alias add DMM GPIB0::22::INSTR
symbiotic-ctl alias list
symbiotic-ctl alias remove DMM
```

An alias takes effect at once, in every program on this computer; nothing needs to restart.

**The rules for an alias:**

- no colon, space, `=` or `#`;
- it cannot be a resource name itself: `COM3`, `ASRL3` or `GPIB0::5::INSTR` cannot be aliases, so a real resource name always
  means itself;
- case does not matter: `dmm` opens `DMM`.

A resource can have one alias in Instrument Explorer. Each of a LAN instrument's resource names (`::inst0::INSTR`, `::hislip0::INSTR`,
`::5025::SOCKET`) is a resource of its own, with its own alias.

`COM3` is a built-in alias of `ASRL3::INSTR` on Windows; you do not need to make it.

### In programs

- `viOpen` (pyvisa's `open_resource`) opens an alias like a resource name. The session's resource name is still the real one:
  `inst.resource_name` is `GPIB0::22::INSTR`.
- `viParseRsrcEx` (pyvisa's `rm.resource_info`) gives a resource's alias, and an alias's resource.

The aliases are kept in `aliases.conf` in the settings folder, one `ALIAS = RESOURCE` per line
([Reference](Reference#files-and-settings)).

## What programs see

The **Listed to applications as** column of the aliases window decides, for each resource name, what a search
(`viFindRsrc`, pyvisa's `list_resources`) returns:

| Choice | A search lists |
|---|---|
| **Alias only** | the alias, or the resource name if it has none. This is the default. |
| **Name only** | the resource name |
| **Name and alias** | both, the alias right after the name |
| **Not exposed** | neither |

This only decides what a search lists. A program can always open a resource by its name or its alias, whatever is chosen
here. **Not exposed** is the way to keep, for example, a serial port that is not an instrument out of every program's list.

Instrument Explorer always shows everything, whatever is chosen here.

A program that opens every resource a search lists opens the same instrument twice under **Name and alias**.

## Binding an alias to one instrument

An ordinary alias is a name for a resource name. If the instrument moves to another address, the alias still names the old
address, and if another instrument takes that address, the alias opens the wrong instrument without any error.

**Binding** makes the alias the name of **one unit**: one manufacturer, one model, one serial number.

> **[Screenshot alias-02]** The aliases window with one alias bound (open lock, "bound to *manufacturer model*, serial *…*"
> under it) and one not (closed lock, with the tooltip "Bind DMM to this unit"). Frame the two lock buttons.

**To bind**: in the aliases window, click the closed lock beside the alias. Symbiotic VISA asks the instrument `*IDN?` once
and remembers its manufacturer, model and serial number. A bound alias shows an open lock instead, which unbinds it. Or:

```sh
symbiotic-ctl alias bind DMM
symbiotic-ctl alias unbind DMM
```

The instrument must answer `*IDN?` with a serial number when you bind it, so it must be on and **Ask \*IDN? automatically**
must be on for it.

**What a bound alias does when a program opens it:**

1. It checks that the instrument at the alias's resource name is still that unit. A USB instrument is checked by its USB
   serial number, without sending it anything; a LAN instrument first by its network card's address; a GPIB or serial
   instrument by asking `*IDN?`. The answer is remembered for a minute, so opening it in a loop does not ask each time.
2. If it is, it opens it.
3. If it is not, or nothing answers there, it **looks for the unit**: among the USB instruments, the LAN instruments in the
   list, and the GPIB instruments, first on the alias's own adapter, then on the others. It does not look on serial ports,
   because opening a port can reset what is on it.
   - **Found once**: it opens it there, and changes the alias to the new resource name.
   - **Not found**: the open fails with `VI_ERROR_RSRC_NFOUND`. It never falls back to the old address, which may now be
     another instrument.
   - **Found more than once** (two units claiming the same serial number): it fails too, and the log names where.

The search never interrupts another program. An instrument another program has used in the last 30 seconds is not asked,
and a bus another program is using is not probed. The search stops after 15 seconds. When it fails, the error says what it
could not look at, so you can tell "not there" from "could not look now".

Changing what a bound alias points to (`symbiotic-ctl alias add DMM …` with another resource) unbinds it: it is now the name of
another instrument.

On an instrument's page, a lock beside an alias shows that it is bound; hover over it to see to which unit. The bindings are
kept in `identities.conf`.
