# Connections

veetee opens one connection per window. Choose it on the command line; without one, veetee runs
your login shell.

| Option | Connection |
|--------|------------|
| *(none)* | Your login shell in a local pseudo-terminal |
| `--command 'CMD'` | Any program, run with `/bin/sh -c` |
| `--telnet HOST[:PORT]` or `telnet://HOST:PORT` | Telnet (port 23 by default) |
| `--ssh [USER@]HOST` or `ssh://USER@HOST` | SSH through the system OpenSSH client |
| `--serial DEVICE` | A serial line such as `/dev/ttyUSB0` |
| `--port PORT` | TCP port for `--telnet` or `--ssh` |

Add `--sessions 2` to open two sessions to the same destination in one split window (see
[[Using veetee]]).

Telnet, SSH and serial windows **stay open when the connection closes**, so you can still read and
copy the final screen. Local shells and commands close their window when they exit.

## Telnet

veetee has its own Telnet client. It negotiates:

- **BINARY**, so 8-bit DEC control characters and the DEC Multinational set pass unchanged
- **TERMINAL-TYPE** — the model name, e.g. `VT420`
- **NAWS** window size, **SUPPRESS-GO-AHEAD**, **ECHO** and terminal speed

F5 (Break) sends a Telnet BREAK.

## SSH

SSH runs your system `ssh -tt`. Keys, agents, `~/.ssh/config`, `ProxyJump` and `known_hosts`
therefore behave exactly as they do in a shell. `TERM` is set to the model's terminfo name
(`vt420` by default). Password prompts appear in the terminal window.

```sh
veetee --ssh system@vms1
veetee --ssh vms1 --port 2222
```

## Serial lines

```sh
veetee --serial /dev/ttyUSB0                                  # 9600 8N1, XON/XOFF
veetee --serial /dev/ttyUSB0 -b 19200 -d 7 -p e -s 1 -f h     # picocom-style options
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

To use a serial port without root, join the `dialout` group and log in again:

```sh
sudo usermod -aG dialout $USER
```

## LAT

LAT (Local Area Transport) is planned; see [[Roadmap]].

## Recording a session

`--record FILE` appends everything the host sends to `FILE`. Recordings are useful for bug reports
and can be replayed through the parser with `vt-headless trace` (see [[Conformance Testing]]).

```sh
veetee --record vms1.bin --telnet vms1
```
