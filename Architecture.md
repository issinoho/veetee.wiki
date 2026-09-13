# Architecture

veetee is a Cargo workspace. The emulator core has no GUI dependencies, so it is tested headless,
fuzzed and driven by scripts.

| Crate | Role |
|-------|------|
| `vt-parser` | Allocation-free DEC STD 070 / ECMA-48 parser (Williams state machine): 7-bit and 8-bit controls, UTF-8, VT52; CSI, DCS, OSC, APC, PM, SOS |
| `vt-core` | The terminal: page memory, cells and line sizes, modes, margins, character sets, soft fonts, UDKs, status line, macros, reports, DEC keyboard encoding, selection text |
| `vt-keyboard` | GDK key symbols → LK401 keys and local functions |
| `vt-fonts` | Original bitmap fonts in a text format, and their parser |
| `vt-render` | OpenGL renderer: instanced cell quads, glyph and soft-font atlases, CRT effects |
| `vt-transport` | `Transport` trait; local PTY, serial (termios), Telnet, SSH (OpenSSH client) |
| `veetee` | GTK4/libadwaita application: a window holds one or two sessions (`workspace.rs`), each drawn by a terminal view |
| `vt-headless` | Script runner and parser tracer used by the conformance suites |
| `xtask` | `cargo xtask vttest`, `esctest` and `dist` |

## Data flow

```mermaid
flowchart LR
  Host[(Host)] -- bytes --> T[Transport]
  T --> IO[I/O thread]
  IO -- advance --> Core[vt-core Terminal]
  Core -- replies --> T
  Core -- events: bell, size --> IO
  IO -- redraw notice --> UI[GTK view]
  UI -- lock, build frame --> R[vt-render]
  UI -- keys, paste --> Core
```

Each session has an I/O thread that reads from the transport and feeds the terminal, which sits
behind a mutex. Replies (device reports) are written straight back to the host. The GTK thread
receives a redraw notice, locks the terminal briefly to build the instance buffer, and draws it
with OpenGL. Keys go through `vt-keyboard` into `Terminal::key`, which encodes them for the
current modes.

## Terminal model

- The **parser** calls `Perform` methods; a pause hook lets the terminal change parser settings
  (such as 8-bit controls or VT52 mode) in the middle of a buffer.
- **Cells** store the displayed character, renditions and the code received, which the DEC
  rectangle checksum needs.
- **Page memory** holds up to six pages; the cursor's page is the active grid, and the user window
  selects which lines are on screen.
- **Character sets** translate codes through G0–G3/GL/GR, national replacement sets, DEC
  Supplemental, DEC Technical, ISO Latin-1 and soft fonts (Private Use Area characters).
- **Colour** (`color.rs`) holds the VT525 colour map and assignments and resolves a cell's
  renditions to colours; the colour mode in effect when a character is written is kept with it.
- **VT500 Set-Up** (`terminal/vt520.rs`) keeps host-selectable settings and the VT500 private
  modes for reporting.
- **Configuration** (`Config`) holds the model and Set-Up values; `Extensions` holds opt-in xterm
  behaviour.

## Licensing

Code is MIT OR Apache-2.0; `cargo deny` allows only permissive dependencies. Fonts are SIL OFL.
Test tools under other licences (vttest, esctest2) are downloaded at test time, never vendored.
The VT500 character set tables are generated from xterm's transcriptions under its MIT-style
licence; see `THIRD-PARTY.md`.
