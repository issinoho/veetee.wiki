# Roadmap

| Milestone | Scope | Status |
|-----------|-------|--------|
| M0 Foundations | Workspace, licences, CI, parser, fuzzing, headless driver | ✅ |
| M1 VT100/VT102/VT52 | Core screen, GTK window, OpenGL renderer, PTY, first font; vttest menus 1–8 | ✅ |
| M2 VT220/VT320 | Character sets and NRCS, soft fonts, UDKs, 8-bit controls, selective erase, status line, reports | ✅ |
| M3 VT420 | Left/right margins, rectangular operations, checksums, page memory, macros, state reports; vttest 11.3; esctest2 | ✅ (0.3.0) |
| M4 VT510/VT520/VT525 | VT525 colour, dual sessions, cursor styles, VT500 modes and reports, keyboard controls, VT500 character sets; vttest 11.4; esctest2 at level 5 | ✅ (0.4.0) |
| M5 Transports | PTY, serial, Telnet, SSH ✅; RFC 2217 to terminal servers; LAT (clean-room implementation) | Partly done |
| M6 Keyboard and DEC applications | LK401/LK411 keymap editor; VT520 key programming (DECPFK, DECPAK, DECPKA), key position reports and PCTerm; OpenVMS acceptance: FMS, DECforms, EDT, EVE/TPU, MAIL, SMG$, `SET TERMINAL/INQUIRE` | Next |
| M7 Fonts and look | Complete font families per model and width, including Greek, Hebrew and Cyrillic glyphs; CRT mode, smooth scroll, keyclick, bells and DECPS tones; Set-Up screen | Planned |
| M8 Polish and 1.0 | Session manager and profiles, logging, scrollback search, accessibility, Flatpak | Planned |

## After 1.0

VT340 Sixel and ReGIS graphics, Tektronix 4010/4014, printer controller output to CUPS or PDF,
Kermit and X/Y/ZMODEM file transfer, scripting and macros.
