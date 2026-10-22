Symbiotic VISA comes as one file per platform, named `symbiotic-visa-<version>-<platform>-<arch>`:

| Your system | File | Go to |
|---|---|---|
| Windows 10 or 11, 64-bit | `symbiotic-visa-<version>-windows-x64.msi` | [Windows](#windows) |
| Ubuntu 22.04, Debian 12, Raspberry Pi OS Bookworm or newer, on a PC | `symbiotic-visa-<version>-linux-amd64.deb` | [Linux](#linux) |
| The same, on a 64-bit ARM computer such as a Raspberry Pi 5 | `symbiotic-visa-<version>-linux-arm64.deb` | [Linux](#linux) |
| macOS 11 or later, Apple silicon or Intel (run on Apple silicon only so far) | `symbiotic-visa-<version>-macos-universal.dmg` | [macOS](#macos) |

Every package contains the same parts:

- **the VISA library**: what your programs load (`visa64.dll` and `visa32.dll` on Windows, `libvisa64.so` on Linux,
  `libvisa64.dylib` on macOS);
- **the service**, `symbioticd`: a small background program that holds the USB adapters, USB instruments and serial ports, so
  that several programs can use them at once. The library starts it when a program needs it, and it exits by itself ten
  seconds after the last program is done. You never start it yourself;
- **Symbiotic Instrument Explorer**, a window that shows every instrument and holds the settings outside VISA;
- **`symbiotic-ctl`**, the command-line tool;
- the C headers.

Symbiotic VISA does not replace any VISA you already have, and another VISA does not replace it. How the two are found by
programs is in [IVI registration](IVI-registration).

---

## Windows

### Install

1. Double-click `symbiotic-visa-<version>-windows-x64.msi`.
2. **Welcome**: click **Next**.
3. **Custom setup**: choose the features to install (below) and, if you want, another folder with **Browse...**. The default
   is `C:\Program Files\Symbiotic`. Click **Next**.
4. **Ready to install**: click **Install**. Only now does Windows ask for administrator rights; nothing is installed before.
5. **Finished**: click **Finish**.

> **[Screenshot install-01]** The installer's **Custom setup** page, with the five features in the tree and the description of
> **USBTMC instruments on WinUSB** shown below it. Frame the tree.

The features:

| Feature | Default | What it does |
|---|---|---|
| **Viper488 Symbiotic VISA** | always | The library, the service, Instrument Explorer, `symbiotic-ctl`, the C headers and import libraries, the VISA.NET and VISA COM assemblies. |
| **USBTMC instruments on WinUSB** | on | A USBTMC instrument that has no driver gets Windows' own WinUSB driver, so that Symbiotic VISA can use it. An instrument that already has a vendor's driver (one installed by Keysight's, NI's or another VISA) keeps it. See below. |
| **Register with the IVI VISA router** | off | Programs that load `visa64.dll` or `visa32.dll` by name, such as LabVIEW, find Symbiotic VISA. |
| **Register the VISA.NET implementation** | off | .NET programs that use the IVI `GlobalResourceManager`, such as OpenTAP, find it. |
| **Register the VISA COM implementation** | off | IVI-COM instrument drivers and Excel VBA find it. |

**About the three registrations.** A registration is for the whole computer: every program that scans the system's VISA for
instruments then reaches yours too, and some programs send commands to every instrument they find. Install them when a
program you use needs one. You can also add or remove them later, in Instrument Explorer's **Settings** page.
[IVI registration](IVI-registration) explains each one.

**About USBTMC instruments on WinUSB.** Windows only lets a driver package in if it is signed by a certificate the computer
trusts. This feature therefore makes a certificate on your computer, signs its small WinUSB package with it, puts the
certificate in the trusted root store and then deletes the certificate's private key, so nothing else can ever be signed with
it. The package is dated 1 January 2000, so any vendor's USBTMC driver always ranks above it: only instruments with no driver at
all get WinUSB. Uninstalling Symbiotic VISA removes both the package and the certificate. If you do not want this, untick the
feature. Your USBTMC instruments then need a vendor's USBTMC driver ([USBTMC instruments](USBTMC-instruments)).

On older Windows 10 Instrument Explorer needs Microsoft's WebView2 runtime. The installer installs it if it is missing, which needs
the internet. Windows 11 already has it.

### What it puts where

| What | Where |
|---|---|
| Programs and library | `C:\Program Files\Symbiotic` (or the folder you chose), added to the system `PATH` |
| Settings, shared by every user | `C:\ProgramData\Symbiotic` |
| The service's log | `%LOCALAPPDATA%\Symbiotic\logs\symbioticd.log` (each user's own) |
| Start menu | **Symbiotic Instrument Explorer** |

Each user who uses instruments runs a service of their own. Two users cannot use the same USB adapter at the same moment,
just as two programs cannot hold one USB device.

### Silent install

From a command prompt run as administrator:

```bat
msiexec /i symbiotic-visa-<version>-windows-x64.msi /qn
msiexec /i symbiotic-visa-<version>-windows-x64.msi /qn ADDLOCAL=Runtime,UsbtmcWinUsb,RegisterVisa
```

`ADDLOCAL` names the features to install: `Runtime` (always), `UsbtmcWinUsb`, `RegisterVisa`, `RegisterVisaNet`,
`RegisterVisaCom`. Without it you get the defaults.

### Upgrade, repair, uninstall

- **Upgrade**: run the newer MSI. It keeps your folder, your features and your settings, and stops every user's service first.
  Close any program that is using an instrument before you start.
- **Repair or remove**: run the same MSI again, or use **Settings › Apps › Installed apps**.
- Uninstalling keeps `C:\ProgramData\Symbiotic`: your aliases, LAN instruments and other settings are still there if you
  install again. Delete the folder yourself if you want them gone.

---

## Linux

### Install

```sh
sudo apt install ./symbiotic-visa-<version>-linux-amd64.deb      # or -linux-arm64.deb
```

The package is linked against glibc 2.34, so it installs on Ubuntu 22.04, Debian 12, Raspberry Pi OS Bookworm and anything
newer. Instrument Explorer needs WebKitGTK 4.1, which `apt` installs with it. To show Chinese, it also wants `fonts-noto-cjk`, a
recommended package.

Then, for serial ports, add yourself to the group that owns them (`dialout` on most distributions) and log out and back in:

```sh
sudo usermod -aG dialout $USER
```

### What it puts where

| What | Where |
|---|---|
| Library, service, window, `symbiotic-ctl` | `/usr/lib/symbiotic/` |
| Commands | `/usr/bin/symbiotic-ctl`, `/usr/bin/symbiotic-config` |
| C headers | `/usr/include/symbiotic/` |
| USB permissions | `/usr/lib/udev/rules.d/70-symbiotic.rules` |
| Settings | `~/.config/symbiotic/` (each user's own) |
| The service's log | `~/.local/state/symbiotic/symbioticd.log` |
| Menu | **Symbiotic Instrument Explorer** |

The udev rules let an ordinary user open the four GPIB adapters and any USBTMC instrument. They take no device away from a
kernel driver: a USBTMC instrument that the kernel's `usbtmc` driver has stays with it, and Symbiotic VISA uses it through
`/dev/usbtmcN` ([USBTMC instruments](USBTMC-instruments)). Devices already plugged in get their permissions at once; you do not need
to unplug them.

The package does not install itself as the system's `libvisa.so`, so pyvisa needs the path:

```python
rm = pyvisa.ResourceManager("/usr/lib/symbiotic/libvisa64.so")
```

### Upgrade and uninstall

```sh
sudo apt install ./symbiotic-visa-<newer>-linux-amd64.deb       # upgrade
sudo apt remove viper488-symbiotic-visa                          # uninstall
```

Both stop every user's service first. The package's name is `viper488-symbiotic-visa`, whatever the file is called.
Uninstalling leaves `~/.config/symbiotic` alone. A device that is plugged in while you uninstall keeps its permissions until it
is next plugged in.

---

## macOS

### Install

1. Open `symbiotic-visa-<version>-macos-universal.dmg` and drag **Symbiotic** onto **Applications**. No administrator
   password is needed.
2. **Before you use it**, open Terminal and run:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Symbiotic.app
   ```

   The package is not yet signed by an Apple developer. Without this command, macOS stops the first program that loads the
   library and asks on the screen whether it may run, and the program waits without an error until someone answers. If that
   has already happened, answer the question, run the command, and restart the Mac if the program still hangs.
3. Open **Symbiotic** from Applications: Symbiotic Instrument Explorer appears.

> **[Screenshot install-02]** The opened `.dmg` window, with **Symbiotic** and the **Applications** shortcut side by side, and
> a Terminal window in front with the `xattr` command typed. Frame the command.

### What it puts where

| What | Where |
|---|---|
| The library, for pyvisa | `/Applications/Symbiotic.app/Contents/Frameworks/libvisa64.dylib` |
| `symbiotic-ctl` | `/Applications/Symbiotic.app/Contents/MacOS/symbiotic-ctl` |
| C headers | `/Applications/Symbiotic.app/Contents/Resources/include/` |
| Settings | `~/.config/symbiotic/` |
| The service's log | `~/Library/Logs/Symbiotic/symbioticd.log` |

It does not take `/Library/Frameworks/VISA.framework`, where pyvisa looks by default on macOS, so give pyvisa the path:

```python
rm = pyvisa.ResourceManager("/Applications/Symbiotic.app/Contents/Frameworks/libvisa64.dylib")
```

`symbiotic-ctl` is not on the `PATH`: type it with its path, as above.

### Upgrade and uninstall

- **Upgrade**: drag the newer **Symbiotic** onto Applications and replace the old one, then run the `xattr` command again.
- **Uninstall**: drag **Symbiotic** from Applications to the Bin. `~/.config/symbiotic` stays.

---

## Check that it works

On any platform (on macOS, with its path):

```sh
symbiotic-ctl list
```

It lists the GPIB adapters that are plugged in, one line each (`board 0: viper serial ...`), and says nothing if there are none.
Then go on to the [Quick start](Quick-start).
