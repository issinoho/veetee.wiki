# Connections

veetee opens one connection per session. Choose it on the command line; without one, veetee runs
your login shell.

| Option | Connection |
|--------|------------|
| *(none)* | Your login shell (`$SHELL`; Command Prompt on Windows) on a local pseudo-terminal |
| `--command 'CMD'` | Any program, run with `/bin/sh -c` (`cmd /C` on Windows) |
| `--telnet HOST[:PORT]` or `telnet://HOST:PORT` | Telnet (port 23 by default) |
| `--ssh [USER@]HOST` or `ssh://USER@HOST` | SSH through the system OpenSSH client |
| `--serial DEVICE` | A serial line: `/dev/ttyUSB0` on Linux, `COM3` on Windows |
| `--port PORT` | TCP port for `--telnet` or `--ssh` |

Add `--sessions 2` to open two sessions to the same destination in one split window (see
[[Using veetee]]).

## Saved connections

**Connections…** in the window menu lists saved connections. Open one in a new window with its
arrow button, or add, edit and delete them; **Save as Connection…** saves the current window's
connection. Each has a name, a type (Telnet, SSH, serial line, local shell or command) with its
host, port, device or command, serial line settings, the terminal model, phosphor, one or two
sessions, and optionally a log file.

They are kept in `~/.config/veetee/profiles.toml` (`%LOCALAPPDATA%\veetee\profiles.toml` on
Windows), which can be edited by hand:

```toml
[[profile]]
name = "vms1"
connection = "telnet"         # shell, command, telnet, ssh or serial
host = "vms1"
model = "vt420"
phosphor = "green"
log = "~/logs/vms1-%Y%m%d.log"
log-timestamps = true

[[profile]]
name = "console"
connection = "serial"
device = "/dev/ttyUSB0"
baud = 9600
parity = "n"                  # n e o m s
flow = "x"                    # x (XON/XOFF), h (RTS/CTS), n
```

`veetee --profile vms1` opens one from the command line; options given with it override it (for
example `--profile vms1 --model vt520`). `veetee --list-profiles` lists them. A window opened
from a saved connection is titled with its name.

## Logging a session

**Log to File…** in the window menu writes the active session's text to a file as it arrives,
until it is chosen again. The log holds the characters as the terminal shows them — DEC line
drawing and national characters as Unicode — with a line break for each new line; the status line
is left out. **Timestamp Log Lines** starts each line with the date and time.

| Option | Does |
|--------|------|
| `--log FILE` | Adds the session's text to FILE; `~` and `%Y %m %d %H %M %S` are expanded |
| `--log-timestamps` | Starts each logged line with the date and time |
| `--log-raw` | Logs the host's bytes exactly as received instead |

Telnet, SSH and serial windows **stay open when the connection closes**, so you can still read and
copy the final screen. Local shells and commands close their window when they exit.

## Telnet

veetee has its own Telnet client. It negotiates:

- **TERMINAL-TYPE** — the model name, e.g. `VT420`
- **NAWS** window size, **SUPPRESS-GO-AHEAD**, **ECHO** and terminal speed
- **BINARY**, for 8-bit DEC control characters and the DEC Multinational set, but only when asked

BINARY is offered with `--telnet-binary`, or `telnet-binary = true` in a saved connection, because
OpenVMS answers it by putting the terminal in PASSALL: the driver passes input through untouched,
so DELETE stops erasing and DCL command recall goes with it. A host that proposes BINARY itself is
still answered. `SET TERMINAL/INTERACTIVE` undoes an earlier session's PASSALL.

F5 (Break) sends a Telnet BREAK.

## SSH

SSH runs your system `ssh -tt` (on Windows, the OpenSSH client that ships with Windows). Keys,
agents, `~/.ssh/config`, `ProxyJump` and `known_hosts` therefore behave exactly as they do in a
shell. `TERM` is set to the model's terminfo name (`vt420` by default). Password prompts appear in
the terminal window.

```sh
veetee --ssh system@vms1
veetee --ssh vms1 --port 2222
```

OpenSSH only sends a BREAK through its escape sequence: press Return, then type `~B`.

On Windows the client runs on a pseudo console, which reads its output as UTF-8 and so destroys
8-bit C1 controls; use Telnet, or `SET TERMINAL/NOEIGHTBIT`, for hosts that send them ([[Windows]]).

## Serial lines

```sh
veetee --serial /dev/ttyUSB0                                  # 9600 8N1, XON/XOFF
veetee --serial /dev/ttyUSB0 -b 19200 -d 7 -p e -s 1 -f h     # picocom-style options
veetee --serial COM3                                          # Windows
```

| Option | Values | Default (DEC factory Set-Up) |
|--------|--------|------------------------------|
| `-b`, `--baud` | bits per second | 9600 |
| `-d`, `--databits` | 5, 6, 7, 8 | 8 |
| `-p`, `--parity` | `n` none, `e` even, `o` odd, `m` mark, `s` space | `n` |
| `-s`, `--stopbits` | 1, 2 | 1 |
| `-f`, `--flow` | `x` XON/XOFF, `h` RTS/CTS, `n` none | `x` |

The port is opened for exclusive use. F5 sends a line break. F1 (Hold Screen) stops reading, so
the host is flow-controlled just as with the Hold Screen key on a real terminal.

On Linux, join the `dialout` group and log in again to use a serial port without root:

```sh
sudo usermod -aG dialout $USER
```

## Terminal servers (RFC 2217)

The serial line options work with `--telnet` as well as `--serial`. Given with `--telnet` they ask
a terminal server — a DECserver, Lantronix or Moxa — to set up the line behind it, using Telnet
COM Port Control:

```sh
veetee --telnet decserver:2001 --baud 19200 --parity e --flow h
```

F5 then sends a real line break down that line rather than a Telnet BREAK, and a saved connection
keeps the settings. The option is offered only when line settings are given, so an ordinary host
never sees it.

## LAT

LAT (Local Area Transport) runs straight on Ethernet rather than IP, so it reaches only machines
on the same segment, needs `CAP_NET_RAW`, and cannot work in the Flatpak or on Windows.

**Discovery works on Linux.** To see what is announcing on a wire:

```sh
sudo vt-headless lat eth0
```

which lists each node, its services, their ratings and how often it announces. **Connecting to a
service is not implemented**: the session part of LAT — circuits, slots and credits — has never
been captured, and veetee's implementation is clean-room from packet captures rather than from
`latd`, which is GPL. What has been read is written down in
[lat-protocol.md](https://github.com/issinoho/veetee/blob/main/docs/lat-protocol.md). See
[[Roadmap]].

## Recording a session

`--record FILE.vtrec` records a session: everything the host sent, the terminal's replies, and
named **checkpoints**. Press **Ctrl+Shift+M**, or choose *Mark Checkpoint* in the window menu,
whenever the screen shows something worth checking.

```sh
veetee --record edt.vtrec --telnet vms1
vt-headless replay edt.vtrec --bless     # write edt/checkpoint-01.screen, …
vt-headless replay edt.vtrec             # later: compare the screens again
```

**Typed keys are left out** unless you add `--record-keys`, so passwords do not end up in the file.
The host's output is recorded, though, including anything it echoes (such as your user name) and
the text of every screen. Review a recording before sharing it.

A `.vtrec` file is plain text: a header with the terminal configuration, then one line per event
with a timestamp and base64 data. Recordings of real OpenVMS applications become tests; see
[[OpenVMS]] and [[Conformance Testing]].
