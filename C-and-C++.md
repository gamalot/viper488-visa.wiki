Symbiotic VISA has the whole VPP-4.3 C API, with the standard headers `visa.h` and `visatype.h`. A program written for any
VISA builds against it unchanged.

## Where the files are

| System | Headers | Link with | Library at run time |
|---|---|---|---|
| Windows, 64-bit | `C:\Program Files\Symbiotic\include` | `C:\Program Files\Symbiotic\visa64.lib` | `visa64.dll` |
| Windows, 32-bit | the same | `C:\Program Files\Symbiotic\visa32.lib` | `visa32.dll` |
| Linux | `/usr/include/symbiotic` | `/usr/lib/symbiotic/libvisa64.so` | the same |
| macOS | `/Applications/Symbiotic.app/Contents/Resources/include` | `/Applications/Symbiotic.app/Contents/Frameworks/libvisa64.dylib` | the same |

The 32-bit `visa32.dll` is the same library built for 32-bit programs. It uses the same 64-bit service.

## An example

```c
#include <stdio.h>
#include <visa.h>

int main(void)
{
    ViSession rm, inst;
    char idn[256];

    if (viOpenDefaultRM(&rm) < VI_SUCCESS)
        return 1;
    if (viOpen(rm, "GPIB0::22::INSTR", VI_NULL, VI_NULL, &inst) < VI_SUCCESS) {
        viClose(rm);
        return 1;
    }
    viSetAttribute(inst, VI_ATTR_TMO_VALUE, 5000);
    viQueryf(inst, "*IDN?\n", "%255t", idn);
    printf("%s", idn);
    viClose(inst);
    viClose(rm);
    return 0;
}
```

**Windows** (Visual Studio's command prompt):

```bat
cl /I "C:\Program Files\Symbiotic\include" idn.c "C:\Program Files\Symbiotic\visa64.lib"
```

**Linux**:

```sh
cc -I/usr/include/symbiotic idn.c /usr/lib/symbiotic/libvisa64.so -Wl,-rpath,/usr/lib/symbiotic -o idn
```

**macOS**:

```sh
S=/Applications/Symbiotic.app/Contents
cc -I$S/Resources/include idn.c $S/Frameworks/libvisa64.dylib -Wl,-rpath,$S/Frameworks -o idn
```

## Which library a Windows program loads

A program linked with `visa64.lib` loads `visa64.dll` **by name** when it starts. Windows looks in the program's own folder
first, then in `C:\Windows\System32`, where the IVI VISA router is if any VISA is installed. So:

- **With Symbiotic VISA registered with the router** ([IVI registration](IVI-registration)), the program gets the router,
  which reaches Symbiotic VISA's instruments along with any other VISA's.
- **Without registering**, copy `visa64.dll` (or `visa32.dll`) from `C:\Program Files\Symbiotic` into the program's folder.
  The copy still starts the service from the installation folder.

To be sure which library a program has, ask a session for `VI_ATTR_RSRC_MANF_NAME`: Symbiotic VISA's sessions answer
`Viper488 Symbiotic`.

## Formatted I/O

`viPrintf`, `viScanf`, `viQueryf` and their relatives follow VPP-4.3, buffering included, which surprises programs written
against a VISA that sends at every call:

- `viPrintf` output is sent when its format sends `"\n"` (a line feed, with END), when the buffer fills, or on
  `viFlush(vi, VI_WRITE_BUF)`. A format without `\n` stays in the buffer until one of these.
- What a `viScanf` reads and does not use stays for the next `viScanf`.
- VISA's own conversions work: `%b` and `%B` for IEEE 488.2 binary blocks, `%y` for raw binary, `%t` and `%T`, `,` for
  arrays, `@1` to `@B` for number formats, `#` for sizes given as arguments.

The examples in instrument programming manuals, written for other VISAs, run as they are.

## What is not there

VXI and PXI register access, shared memory, trigger mapping, `viGpibControlATN` and `viGpibPassControl` exist, as the
standard requires, but return `VI_ERROR_NSUP_OPER` ([Reference](Reference#the-visa-api)).
