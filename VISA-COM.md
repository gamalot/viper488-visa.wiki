VISA COM is VISA's COM interface. IVI-COM instrument drivers use it, and so do the IVI-C drivers built around them (Keysight's
among them), Excel VBA macros and older vendor tools. Symbiotic VISA implements it in `Symbiotic.VisaCom.dll`: a resource
manager, and a session component for each kind of resource (GPIB instruments and the GPIB bus, LAN instruments and sockets,
USBTMC instruments, serial ports), over the same C library.

The shared parts of VISA COM, the global resource manager `VISA.GlobalRM` and the formatted I/O object
`VISA.BasicFormattedIO`, come with the IVI VISA shared components, which every VISA installs.

## Setting it up

Register Symbiotic VISA with VISA COM ([IVI registration](IVI-registration#how-to-register)): an installer feature, the
configuration window's **Settings** page, or `register-visacom.ps1`. Programs that open instruments through `VISA.GlobalRM`
then reach Symbiotic VISA's instruments.

Its own resource manager is `Symbiotic.ResourceManager`.

## Excel VBA

With a reference to the **VISA COM** type library (Tools › References in the VBA editor):

```vb
Sub Identify()
    Dim rm As New VisaComLib.ResourceManager
    Dim io As New VisaComLib.FormattedIO488
    Set io.IO = rm.Open("GPIB0::22::INSTR")
    io.WriteString "*IDN?" & vbLf
    MsgBox io.ReadString()
    io.IO.Close
End Sub
```

## Finding out what a program wants

A program written for another VISA may ask for something VISA COM has but Symbiotic VISA does not provide. Set the
environment variable `SYMBIOTIC_VISACOM_TRACE` (to any value) before starting the program: every interface it asks for, and
every error, is written to `%TEMP%\symbiotic-visacom.log`.

## Limits

A .NET program that creates a session component itself, by its ProgID, instead of opening it through `VISA.GlobalRM`, and
hands it to `FormattedIO488`, loses the "more data" completion code on reads. Opening it through `VISA.GlobalRM` does not have
this problem.

VISA COM has been run from 64-bit and 32-bit .NET Framework programs, directly and through `VISA.GlobalRM`; under Keysight's
34460-series IVI driver, through its IVI-COM and its IVI-C interface; and from 64-bit Excel VBA.
