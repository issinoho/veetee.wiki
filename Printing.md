# Printing

veetee has the printer port a DEC terminal has, from 1.5.0. What the host prints on the
terminal's printer, and what you print from the screen, go to a PDF or to a real printer.

## Where it goes

Chosen in the window menu:

- **Print to Folder…** — each print job becomes a PDF in the folder you choose. Until you choose,
  it is your Documents folder. A message says where each one went, with a button to open it.
- **Print to Printer…** — the system print dialog, once: pick the printer, and a test page prints.
  From then on every job goes straight to that printer with no dialog, as to a printer on the
  terminal's port, even after veetee is restarted. On Linux the job goes through CUPS; on Windows,
  through GTK's own printing.

While something stands in for a printer, veetee tells the host a printer is ready (`CSI ? 15 n`
answers `CSI ? 10 n`) and the indicator status line says *Printer: Ready*.

Each job is drawn in a monospaced font at six lines to the inch, on your locale's paper (A4 or
US Letter), turned to landscape for lines longer than 80 columns. DEC line drawing prints as the
lines it shows.

## Printing the screen

**F2**, or *Print Screen* in the window menu, prints the scrolling region — or the whole page, if
the host has set DECPEX — followed by a form feed if it has set DECPFF.

## What the host can print

The DEC printing functions, sent as escape sequences:

| Sequence | VT52 | Does |
|---|---|---|
| `ESC [ 5 i` … `ESC [ 4 i` | `ESC W` … `ESC X` | **Printer controller**: everything between goes to the printer and none of it to the screen |
| `ESC [ i`, `ESC [ 0 i` | `ESC ]` | Print the screen |
| `ESC [ ? 1 i` | `ESC V` | Print the line the cursor is on |
| `ESC [ ? 5 i` / `ESC [ ? 4 i` | `ESC ^` / `ESC _` | Auto print on / off: each line printed as the cursor leaves it |

What comes in printer controller mode is often meant for a particular printer, escape sequences
for bold or a pitch among it. veetee prints it as a plain printer would: line feeds, form feeds,
tabs, and a carriage return that overprints, with the escape sequences left out.

## From OpenVMS

OpenVMS knows the terminal has a printer port — `SHOW TERMINAL` lists *Printer port*. From DCL,
this prints a file on the printer at your desk, the usual way of printing locally:

```
$! LPRINT.COM - print a file on the terminal's own printer
$ esc[0,8]=27
$ set terminal/nowrap/nobroadcast
$ write sys$output esc+"[5i"
$ type/nopage 'p1'
$ write sys$output esc+"[4i"
$ set terminal/wrap/broadcast
```

`@LPRINT REPORT.TXT` then prints it. Confirmed on OpenVMS (C-Kermit's host, MYI64, September
2026). `/NOWRAP` keeps the terminal driver from breaking long lines
at the screen width, and `/NOBROADCAST` keeps a broadcast message out of the middle of the job.

An OpenVMS **print queue** is a different thing: its symbiont sends jobs to a printer on the
network or a terminal server, not through a terminal session, so it cannot print through
veetee. To print from a queue to the printer on your desk, point an LPD queue at CUPS on the
machine veetee runs on.

## If it goes wrong

See [[Troubleshooting]]. The plan, and what printing on real paper found, is in
[docs/printing.md](https://github.com/issinoho/veetee/blob/main/docs/printing.md).
