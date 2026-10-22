## The service

**`symbioticd`** is a small program that runs in the background as you. It is not a Windows service and needs no
administrator rights. It alone opens the GPIB adapters, the USBTMC instruments and the serial ports, and every program reaches
them through it. That is how several programs can use one adapter, or one instrument, at once: a USB device or a serial port
can only be opened by one program at a time, so one program, the service, opens it for all.

You never start or stop it yourself:

- The library starts it the first time a program needs an adapter, a USB instrument or a serial port.
- It exits by itself **ten seconds after the last program is done**, giving the devices back to any other tool.
- LAN instruments do not use it: a program connects to them directly.

Each user has a service of their own. Programs reach it on the same computer only, never over the network
([Reference](Reference#network)).

### After an upgrade

A program from a newer version that finds an older service still running replaces it by itself, if no other program is using
it. If one is, the program reports an error naming the programs that use the old service; close them, or run
`symbiotic-ctl stop`, and try again.

## The Service and diagnostics page

**Tools › Service and diagnostics**, or click the service's state in Instrument Explorer's status bar.

> **[Screenshot service-01]** The **Service and diagnostics** page: the **Service** box with the state **Running**, what it
> holds and the **Stop the service** button; below it the **Diagnostics** box with the log and **Make a diagnostics bundle**.
> Frame the state and the button.

- **State**: **Running**, **Not running** (it starts when a program needs it), or **Stopped**.
- **Stop the service** stops it now, which frees every adapter, USB instrument and serial port for another tool.
  Instrument Explorer then does not start it again until you click **Start the service**, though any other program that
  needs an instrument still does.
- **Service log**: the end of the service's log, which says what it opened, what failed and why.
- **Make a diagnostics bundle**: see below.

From the command line:

```sh
symbiotic-ctl clients        # the programs connected to the service now
symbiotic-ctl locks          # the VISA locks held, and by which program
symbiotic-ctl log            # the last 50 lines of the log; -n 200 for more, -f to follow it
symbiotic-ctl stop           # ask the service to exit
```

The log is `symbioticd.log` in `%LOCALAPPDATA%\Symbiotic\logs` (Windows), `~/.local/state/symbiotic` (Linux) or
`~/Library/Logs/Symbiotic` (macOS).

## The diagnostics bundle

When something is wrong and you ask for help, the diagnostics bundle is what to send. It is one `.zip` with:

- the versions, the operating system and the folders in use;
- the settings files;
- the end of the service's log;
- the USB devices and serial ports the system lists, and what Symbiotic VISA makes of each;
- on Windows, the VISAs registered with the IVI router.

Making it starts no service and opens no device. It contains no firmware file and no picture.

**Look through it before you send it.** It holds your instruments' serial numbers, IP addresses and aliases.

To make one: **Make a diagnostics bundle** on this page, which asks where to save it (starting in your Downloads folder), and
then offers **Show in folder**. Or:

```sh
symbiotic-ctl diag               # saved in your Downloads folder
symbiotic-ctl diag D:\reports    # or where you say
```

[Troubleshooting](Troubleshooting#asking-for-help) says where to send it.
