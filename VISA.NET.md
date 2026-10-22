VISA.NET is the IVI Foundation's .NET interface to VISA (the `Ivi.Visa` namespace). Symbiotic VISA implements it in
`Symbiotic.Visa.dll`, for every kind of resource: GPIB instruments and the GPIB bus, LAN instruments and sockets, USBTMC
instruments and serial ports, with events, locks, asynchronous I/O and formatted I/O.

It is a thin layer over the C library: every operation is a call into the same `visa64.dll`, or `visa32.dll` in a 32-bit
process, which it loads by its full path from the installation folder.

There are two builds from one source: **.NET Framework 4.6.2** and later, and **.NET 6** and later. Both are installed in
`C:\Program Files\Symbiotic\dotnet`.

## What it needs

The IVI **VISA.NET shared components** (`Ivi.Visa` 8.0), which define the interfaces. Every other VISA installs them, as does
the IVI Foundation's own installer. Symbiotic VISA does not ship them.

**A .NET 6 or later program must reference `IviFoundation.Visa` 8.0.2 or later.** The `GlobalResourceManager` of 8.0.0 and
8.0.1 cannot load any vendor's .NET 6 implementation, and reports only "Failed to find".

## Two ways to use it

**Directly**, without any registration: reference `Symbiotic.Visa.dll` and open resources with its own resource manager.

```csharp
using Ivi.Visa;

var rm = new Symbiotic.Visa.ResourceManager();
using var dmm = (IMessageBasedSession)rm.Open("GPIB0::22::INSTR");
dmm.FormattedIO.WriteLine("*IDN?");
Console.WriteLine(dmm.FormattedIO.ReadLine());
```

**Through the `GlobalResourceManager`**, which is how most VISA.NET programs and IVI.NET drivers open instruments:

```csharp
using var dmm = (IMessageBasedSession)GlobalResourceManager.Open("GPIB0::22::INSTR");
```

For this, Symbiotic VISA must be registered with VISA.NET ([IVI registration](IVI-registration#how-to-register)).
Registering puts the .NET Framework build in the global assembly cache, the .NET 6 build in the IVI `VendorAssemblies`
folder, and one key under `HKLM\SOFTWARE\IVI\VISA.NET`. Its vendor prefix there is `vy`.

The sessions are `IGpibSession`, `IGpibInterfaceSession`, `ITcpipSession`, `ITcpipSocketSession`, `IUsbSession` and
`ISerialSession`; each is also an `INativeVisaSession`.

## Limits

- HiSLIP encryption is not supported, and is refused, not faked.
- The events of a GPIB bus acting as a device (`IGpibInterfaceSession` as a non-controller) are refused.

It has been run from .NET 8 and .NET Framework 4.8 programs, 64-bit and 32-bit, directly and through the
`GlobalResourceManager`.
