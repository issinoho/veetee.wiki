# veetee

**veetee** is a DEC VT terminal emulator for the Linux desktop. It aims at SmarTerm/Reflection-class
compatibility with real DEC terminals — VT52 through VT525 — so that OpenVMS and other legacy DEC
hosts, including DECforms, FMS, EDT, EVE/TPU and SMG$ applications, behave exactly as they do on
the hardware.

It follows DEC's own documentation and factory Set-Up defaults. Behaviour borrowed from xterm is
available only as an explicit option.

## Pages

- [[Getting Started]] — requirements, building, running
- [[Connections]] — local shell, Telnet, SSH, serial lines, recording
- [[Using veetee]] — the window, status line, Hold Screen, copy and paste
- [[Keyboard]] — how a PC keyboard maps to the DEC LK401
- [[Terminal Models]] — what each model emulates and how it identifies itself
- [[OpenVMS]] — setting up DCL and applications for veetee
- [[Conformance Testing]] — unit tests, vttest, esctest2 and headless session scripts
- [[Architecture]] — how the code is organised
- [[Releases]] — versions, downloads and packages
- [[Roadmap]] — milestones and what is still to come
- [[Troubleshooting]]

## Status

Milestone **M4** is complete (release 0.4.0): the VT100/VT102/VT52, VT220/VT320, VT420 and
VT510/VT520/VT525 feature sets — including VT525 colour, the VT500 character sets and dual
sessions — with Telnet, SSH, serial and local connections. The per-function status, with a source for each
behaviour, is in the [compatibility matrix](https://github.com/issinoho/veetee/blob/main/docs/compat-matrix.md).

veetee is open source under MIT or Apache-2.0; its fonts are original designs under the SIL Open
Font License.
