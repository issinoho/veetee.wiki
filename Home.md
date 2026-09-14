# veetee

**veetee** is a DEC VT terminal emulator for the Linux and Windows desktop. It aims at
SmarTerm/Reflection-class compatibility with real DEC terminals — VT52 through VT525 — so that
OpenVMS and other legacy DEC hosts, including DECforms, FMS, EDT, EVE/TPU and SMG$ applications,
behave exactly as they do on the hardware.

It follows DEC's own documentation and factory Set-Up defaults. Behaviour borrowed from xterm is
available only as an explicit option.

## Pages

- [[Getting Started]] — requirements, installing, building, running
- [[Windows]] — the Windows build: what works and how it differs
- [[Connections]] — local shell, Telnet, SSH, serial lines, recording sessions
- [[Using veetee]] — the window, fonts, CRT effects, sound, scrolling, copy and paste
- [[Set-Up]] — the terminal's own configuration screens (F3)
- [[Keyboard]] — how a PC keyboard maps to the DEC LK401, the keymap editor, key programming
- [[Terminal Models]] — what each model emulates and how it identifies itself
- [[OpenVMS]] — setting up DCL and applications for veetee, and recording them for testing
- [[Conformance Testing]] — unit tests, vttest, esctest2, session scripts and recordings
- [[Architecture]] — how the code is organised
- [[Releases]] — versions, downloads and packages
- [[Roadmap]] — milestones and what is still to come
- [[Troubleshooting]]

## Status

Release **0.6.0** completed milestone M6 apart from the OpenVMS acceptance recordings, and release
**0.7.0** milestone M7, which added the Set-Up screens (F3), sound (bells, keyclick and DECPS tones), smooth
scrolling at DEC speed and a CRT look with glow, afterglow and an optional curved screen.
**0.7.1** completes M7: the VT500 models have their own menu Set-Up, Display Controls shows control characters, and
the fonts are hand-drawn for 48-line screens and for Greek, Cyrillic and Hebrew in 132 columns.
**0.8.0** starts M8 with saved connections, session logs, a searchable history and copy and paste
that translate DEC characters. Since then veetee works with screen readers, processes output about
three times faster, and builds as a Flatpak (**0.8.1**).
Features so far:

- The VT100/VT102/VT52, VT220/VT320, VT420 and VT510/VT520/VT525 feature sets, including VT525
  colour, the VT500 character sets, page memory and dual sessions.
- An LK401 keyboard map in a TOML file with a visual editor, VT500 modified-key sequences and
  VT520 key programming.
- Session recordings that replay through the emulator as tests.
- Original fonts drawn on DEC's own character cells: 10×16 and 6×16 dots on the VT420 and VT500
  series, with Greek, Hebrew and Cyrillic, and 10×8 and 6×8 for 48-line screens.
- Telnet, SSH, serial and local connections on Linux and Windows.
- VT420-style Set-Up with saved power-up settings, sounds, smooth scroll and CRT effects.

The per-function status, with a source for each behaviour, is in the
[compatibility matrix](https://github.com/issinoho/veetee/blob/main/docs/compat-matrix.md). The
project website is [veetee.issinoho.com](http://veetee.issinoho.com/).

veetee is open source under MIT or Apache-2.0; its fonts are original designs under the SIL Open
Font License.
