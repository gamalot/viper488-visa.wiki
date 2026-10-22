The I/O trace records what every program on this computer does through Symbiotic VISA: each VISA call, on which resource,
its status, how long it took, and the first 64 bytes it read or wrote. It is the quickest way to see what a program actually
sent to an instrument and what came back, or which call failed. NI I/O Trace and Keysight IO Monitor do the same for their
VISAs.

## Recording

1. **Tools › Open I/O trace…**.
2. Turn on **Record**. Recording starts afresh: earlier records are cleared. Programs that are already running start
   recording within a second.
3. Use your instruments from any program. The calls appear as they happen.

> **[Screenshot trace-01]** The I/O trace window while recording: a few rows from python.exe (`viOpen`, `viWrite` with its
> data, `viRead` with the answer, one row with an error status), the filter box and the **Errors only** switch. Frame
> the error row.

**Closing the trace window stops recording.** The records stay until you clear them or start recording again. While recording is
off, nothing is written, and the trace costs programs nothing.

## Reading the trace

Each row has the time, the program, the call, the resource, the status, the duration in milliseconds, and for reads and
writes the byte count and the data.

- **Filter** shows only the rows that contain what you type: a program, a call, a resource, a status or some data.
- **Errors only** shows only the calls that failed.
- **Calls inside calls** also shows the calls a call makes: the `viWrite` inside a `viPrintf`, or the attributes a
  `viScanf` reads. Off by default.
- **Pause** stops the table from scrolling while recording goes on; **Resume** catches up.
- **Copy** copies the rows shown, tab-separated, for a spreadsheet.
- **Export** saves every record, not only those shown, as a text file where you choose.
- **Clear** deletes the records.

The trace window keeps the last 20,000 rows; **Export** includes everything recorded.

## From the command line

```sh
symbiotic-ctl trace on        # start recording (clears earlier records)
symbiotic-ctl trace show      # print every program's records, merged by time; -f to follow
symbiotic-ctl trace off       # stop
symbiotic-ctl trace clear     # delete the records
symbiotic-ctl trace status    # on or off, and where the records are
```

`symbiotic-ctl trace on` keeps recording until `trace off`, without the trace window open. Opening the trace window and closing it stops it
as well.

## Where the records are

Each program writes its own file. They are kept in `%LOCALAPPDATA%\Symbiotic\trace` (Windows),
`~/.local/state/symbiotic/trace` (Linux) or `~/Library/Logs/Symbiotic/trace` (macOS), readable only by you, since they hold
your instruments' data. All of them together are kept under 64 MiB: past that, the oldest files are deleted.
