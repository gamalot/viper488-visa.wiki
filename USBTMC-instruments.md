Most bench instruments with a USB "device" port (the square USB-B kind) speak **USBTMC**, the USB test and measurement class.
Symbiotic VISA uses them directly; no adapter is involved. Each one is a resource of its own:

```text
USB0::0x0957::0x1796::MY12345678::INSTR
      vendor  product serial number
```

The name comes from the instrument's USB descriptors, so it stays the same on whatever USB port, and on whatever computer.

| You want to | Read |
|---|---|
| Know why an instrument is or is not used | [Which instruments are used](#which-instruments-are-used) |
| Understand the choices on Windows | [Windows: which driver](#windows-which-driver) |
| Know what works | [What works](#what-works) |

## Which instruments are used

```sh
symbiotic-ctl usb
```

lists every USBTMC device plugged in. One that is used is shown with the driver it is used through; one that is not says why.
Symbiotic Explorer's **USB instruments** page shows the same.

```text
USB0::0x0957::0x1796::MY00000000::INSTR  (DSO-X 2002A, USB488; WinUSB)
USB0::0xF4EC::0x1103::SDG1EXAMPLE001::INSTR  (SDG1022X Plus, USB488) not used: it has no driver (...)
```

An instrument that reports no serial number is never used: without one, it has no name that stays the same.

## Windows: which driver

On Windows, a program reaches a USB device through the device's driver, and Windows itself has no USBTMC driver. What
happens depends on the driver each instrument has:

| The instrument has | Symbiotic VISA uses it | Other VISAs |
|---|---|---|
| **No driver** (a clean Windows, no other VISA) | Through WinUSB, which the installer's binding service gives it when it is plugged in | Cannot use it |
| **A vendor's USBTMC driver** (installed by Keysight's, NI's or another VISA) | Through that driver's standard interface (IVI-6.2) | Can use it too |
| **WinUSB, bound by you** | Through WinUSB, alone | Cannot use it |

**A vendor's driver lets two programs open the instrument at once.** Do not use one USBTMC instrument from Symbiotic VISA and
another VISA at the same time: their messages would interleave, and neither VISA's locks hold the other back. Symbiotic VISA
holds such an instrument only while a program that used it is connected.

To give an instrument to Symbiotic VISA alone, bind it to WinUSB, from PowerShell run as administrator:

```powershell
cd "C:\Program Files\Symbiotic\windows"
.\winusb-bind.ps1 -VidPid F4EC:1103          # vendor:product, as symbiotic-ctl usb shows them
.\winusb-unbind.ps1 -VidPid F4EC:1103        # gives it back to its vendor's driver
```

Only that vendor and product moves; every other instrument stays where it is. The script uses Windows' own WinUSB driver,
signed by Microsoft, and installs no driver package and no certificate. The binding is remembered: if Windows gives the
instrument its vendor's driver again, the binding service puts it back on WinUSB, until you unbind it.

An instrument with **no** driver needs none of this: the binding service gives it WinUSB within a few seconds of being
plugged in ([Installation](Installation#install)). Tested with a Siglent SDS824X HD on Windows 11 on ARM.
Versions before 0.1.307 made a certificate named **Symbiotic device driver** for this script; upgrading leaves it, and you can
remove it with `certmgr.msc` if nothing else uses it.

**If an instrument shows "it is bound to … which offers no enabled USBTMC interface"**: the vendor's driver has just taken it
and has not finished starting. Unplug the instrument and plug it in again, or restart Windows.

## Linux

The package's udev rules let an ordinary user open any USBTMC instrument. Two cases:

- **The kernel's `usbtmc` driver has the instrument** (it usually does): Symbiotic VISA uses it through `/dev/usbtmcN`, by the
  pass-through interface that driver has had since Linux 5.0. Other programs can open `/dev/usbtmcN` at the same time, with
  the same caution as a vendor's driver on Windows.
- **No driver has it**: Symbiotic VISA claims it directly.

If another kernel driver has the instrument's USBTMC interface, `symbiotic-ctl usb` says which, and how to release it.

## macOS

No driver claims a USBTMC instrument on macOS, so Symbiotic VISA uses each one directly. Nothing to set up.

## What works

- Reads and writes, device clear, trigger, the status byte.
- REN, go to local and local lockout, as far as the instrument supports them.
- Locks, between programs.
- Service requests, from the instrument's interrupt endpoint, by queue or by handler
  ([Python (pyvisa)](Python-(pyvisa)#service-requests)).
- `viUsbControlIn` and `viUsbControlOut`, for vendor-specific control requests.

Some instruments do not implement all of USBTMC. A Siglent SDG1022X Plus, for example, answers every status byte request with
`0xA5` and sends no service requests. That is the instrument, not the driver.
