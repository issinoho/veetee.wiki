# Terminal Models

Select a model with `--model`. The default is **VT420**.

| Model | Levels | Primary DA reply | Secondary DA | `TERM` |
|-------|--------|------------------|--------------|--------|
| `vt100` | VT100 | `CSI ? 1;2 c` | — | `vt100` |
| `vt102` | VT100 | `CSI ? 6 c` | — | `vt102` |
| `vt220` | VT200, VT100, VT52 | `CSI ? 62;1;2;6;7;8;9 c` | `CSI > 1;10;0 c` | `vt220` |
| `vt320` | VT300 and below | `CSI ? 63;1;2;6;7;8;9 c` | `CSI > 24;10;0 c` | `vt320` |
| `vt420` | VT400 and below | `CSI ? 64;1;2;6;7;8;9;15;18;21 c` | `CSI > 41;10;0 c` | `vt420` |
| `vt510` | VT500 and below | `CSI ? 65;1;2;6;7;8;9;15;18;21 c` | `CSI > 61;10;0 c` | `vt520` |
| `vt520` | VT500 and below | `CSI ? 65;1;2;6;7;8;9;15;18;21 c` | `CSI > 64;10;0 c` | `vt520` |
| `vt525` | VT500 and below | `CSI ? 65;1;2;6;7;8;9;15;18;21;22 c` | `CSI > 65;10;0 c` | `vt520` |

Hosts can lower the operating level with DECSCL (for example to VT100 mode) and switch to VT52
mode, as on the real terminals. In VT100 mode a VT220 or later answers DA as a VT102.

VT510/VT520/VT525 features (colour, dual sessions and more) arrive in milestone M4; until then
those models behave like a VT420 that identifies itself as a VT500-series terminal.

## What each level adds

- **VT100/VT102** — ANSI cursor control, scrolling regions, double-size lines, DEC Special
  Graphics, VT52 mode; the VT102 adds insert/delete line and character.
- **VT220** — 8-bit controls, G0–G3 character sets with locking and single shifts, national
  replacement character sets, DEC Supplemental, soft fonts (DECDLD), user-defined keys,
  selective erase and protected fields.
- **VT320** — ISO Latin-1, DEC Technical characters, the user-preferred supplemental set, status
  line, presentation state and mode reports.
- **VT420** — left/right margins, rectangular area operations and checksums, page memory, 36- and
  48-line screens, macros, terminal state reports.

Every control function, with its status and the manual it follows, is listed in the
[compatibility matrix](https://github.com/issinoho/veetee/blob/main/docs/compat-matrix.md).

## DEC behaviour first

veetee follows DEC documentation (the programmer references and DEC STD 070) and DEC factory
Set-Up defaults, even where xterm and other emulators differ. For example:

- Autowrap is **off** at power-up and after a soft reset.
- Backspace sends DEL.
- SU and SD pan through page memory rather than scrolling.
- DECSC/DECRC save and restore the autowrap setting.
- Rectangle checksums use the algorithm of the real terminals.

An **xterm compatibility** setting exists for test suites and Unix software that expect xterm: it
makes SU/SD scroll, adds the xterm text-area size report and `CSI s`/`CSI u` cursor save and
restore, and uses xterm's checksum format. It is not exposed in the GUI yet.
