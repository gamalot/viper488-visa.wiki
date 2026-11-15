Most Windows programs do not load a VISA library by its path. They load `visa64.dll` (or `visa32.dll`) by name, and get the
**IVI VISA router** in `C:\Windows\System32`. The router is part of the IVI shared components, which every VISA installs.
It loads each VISA registered with it and hands each resource to one of them. Until Symbiotic VISA is registered, the
router does not know about it, and such programs do not see its instruments.

Registering is your decision, and it is for the whole computer. This page says what each registration does, and what to
think about first.

| You want to | Read |
|---|---|
| Know which registration a program needs | [The three registrations](#the-three-registrations) |
| Know the risk | [Before you register](#before-you-register) |
| Register or unregister | [How to register](#how-to-register) |
| Use Symbiotic VISA beside NI-VISA or Keysight's VISA | [Beside another VISA](#beside-another-visa) |

## The three registrations

| Registration | For programs that | Examples |
|---|---|---|
| **IVI VISA router** | load `visa64.dll` or `visa32.dll` by name | LabVIEW, C and C++ programs, vendor tools, pyvisa without a path |
| **VISA.NET** | use the IVI `GlobalResourceManager` | C# and other .NET programs, IVI.NET drivers |
| **VISA COM** | use VISA COM | IVI-COM instrument drivers, the IVI-C drivers built on them, Excel VBA |

Register only what a program you use needs. A program that loads Symbiotic VISA by its path, such as pyvisa given the path,
needs none.

The router registration needs the IVI shared components, and VISA.NET needs the IVI VISA.NET shared components: without
them there is nothing to register with. Any other VISA installs them, as does the IVI Foundation's own installer.

**On Windows on Arm there is nothing to register with.** The IVI Foundation does not support Windows on Arm, so there are no
IVI shared components for it, and the ARM package does not offer the registrations. Programs there find Symbiotic VISA's
`visa64.dll` through `PATH` (the installer adds its folder), or by its path; ARM programs and emulated x64 programs load the
same file ([Installation](Installation#windows-on-arm)).

## Before you register

Once registered, **every program on the computer that looks for VISA instruments reaches yours**. Some programs do this in the
background, and some send a command to every instrument they find to see what it is. One such tool, an editor extension, was
seen sending a command in another instrument language to every GPIB instrument it found every few seconds. Each SCPI
instrument answered with an error and a beep.

So before you register, check that nothing on the computer scans VISA by itself. If instruments start to beep or log errors
after you register, unregister, and look for the program that is scanning.

## How to register

Any one of these:

- **When installing**: tick the features **Register with the IVI VISA router**, **Register the VISA.NET implementation** and
  **Register the VISA COM implementation**. Uninstalling Symbiotic VISA takes them back.
- **In Symbiotic Explorer**: **Settings › Found by other applications**, and **Register** or **Unregister** beside
  each one. Windows asks for administrator rights.

  > **[Screenshot ivi-01]** The **Found by other applications** part of the **Settings** page: the three registrations, the
  > router one registered with its version, the other two not, each with its button. Frame the buttons.

- **From PowerShell run as administrator**:

  ```powershell
  cd "C:\Program Files\Symbiotic\windows"
  .\register-visa.ps1                 # the IVI VISA router
  .\register-visanet.ps1              # VISA.NET
  .\register-visacom.ps1              # VISA COM
  .\register-visa.ps1 -Uninstall      # and back; the same for the other two
  ```

To check the router registration, run pyvisa **without** a path:

```python
import pyvisa
rm = pyvisa.ResourceManager()
print(rm.visalib)               # C:\Windows\System32\visa64.dll: the router
print(rm.list_resources())      # now includes Symbiotic VISA's instruments
```

**Never copy Symbiotic VISA's `visa64.dll` over `C:\Windows\System32\visa64.dll`.** That file is the router, and the other
VISAs depend on it.

## Beside another VISA

With NI-VISA or Keysight's VISA also installed, the router loads both, and a program that goes through the router sees the
instruments of both.

- **A resource only one VISA can open** goes to that one. Symbiotic VISA's GPIB adapters are on WinUSB, which other VISAs
  cannot use, so `GPIB` resources on them are Symbiotic VISA's. The same goes for the USBTMC instruments on WinUSB.
- **A resource both can open** (a LAN instrument, a serial port) goes to the router's **preferred** VISA. After NI software is
  installed, that is NI-VISA. To prefer Symbiotic VISA, use NI MAX's VISA conflict manager. It edits
  `C:\ProgramData\IVI Foundation\VISA\ConflictTbl.xml`. A program reads the table when it starts, so restart it after a change.
- **32-bit programs on a computer with NI-VISA**: NI-VISA installs itself as the 32-bit `visa32.dll`, in place of the router,
  and it loads only NI's own modules. A 32-bit program that loads `visa32.dll` by name then reaches NI-VISA only. To give
  such a program Symbiotic VISA, copy `C:\Program Files\Symbiotic\visa32.dll` into that program's own folder: Windows looks
  there first. VISA COM, and the drivers that use it, are not affected.

What has been run through these registrations so far: LabVIEW (64-bit) through the router, beside NI-VISA, on every kind of
resource, including service requests and locks; OpenTAP's `ScpiInstrument`, which loads `visa32.dll` by name, through the
router; .NET 8 and .NET Framework programs through the `GlobalResourceManager`; Keysight's 34460-series IVI driver, and Excel
VBA, through VISA COM.
