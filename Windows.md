# Windows

veetee runs on 64-bit Windows 10 version 1809 or later. The download is a zip with everything it
needs, including GTK 4 and libadwaita; nothing is installed and nothing is written to the
registry.

## Installing

1. Download `veetee-VERSION-x86_64-windows.zip` from the
   [releases page](https://github.com/issinoho/veetee/releases) and check it against `SHA256SUMS`
   if you like (`certutil -hashfile veetee-1.5.0-x86_64-windows.zip SHA256`).
2. Unzip it anywhere, for example to `C:\Tools\veetee`.
3. Run `bin\veetee.exe`, or make a shortcut to it with the options you want, such as
   `bin\veetee.exe --telnet vms1`.

`veetee.exe` and `vt-headless.exe` are signed with the project's Certum code-signing certificate
shortly after each release is published. To check a build, open `bin\veetee.exe`'s
*Properties* → *Digital Signatures*. SmartScreen may still ask before the first run of a newly
signed version (*More info* → *Run anyway*) until the download has built a reputation.

## What works

| Feature | On Windows |
|---------|------------|
| Emulation, fonts, colour, dual sessions | Same as Linux |
| Local shell | Command Prompt (`%COMSPEC%`) on a Windows pseudo console (ConPTY) |
| `--command` | Run through `cmd /C` |
| `--telnet` | veetee's own Telnet client, as on Linux |
| `--ssh` | Windows' OpenSSH client (`ssh.exe`, an optional Windows feature) on a pseudo console |
| `--serial COM3` | COM ports through the Windows communications API; Break sends a line break |
| Keyboard map | Saved in `%LOCALAPPDATA%\veetee\keymap.toml` |
| `vt-headless` | Included in `bin` |

`bin\veetee.exe --help` prints every option when run from a Command Prompt.

## Differences from Linux

- **Local sessions and SSH go through ConPTY.** Windows' pseudo console re-draws a program's
  output itself, so console programs such as `cmd` see a Windows console rather than a raw VT420
  line. SSH is affected too, because veetee runs the OpenSSH client on a pseudo console: ConPTY
  reads its output as UTF-8, so **8-bit C1 controls do not survive an SSH session** — a `CSI`
  sent as one byte (`9/11`) is replaced with U+FFFD, and the application draws nothing. OpenVMS
  sends 8-bit controls to a terminal it believes is eight-bit, so EVE and TPU are unusable that
  way; `SET TERMINAL/NOEIGHTBIT` avoids it, as does connecting with Telnet. Telnet and serial
  lines talk to veetee directly, exactly as on Linux.
- **Host-programmed keys (DECPAK)** are matched by key position using Windows virtual-key codes,
  which assume a US layout; on layouts such as AZERTY a programmed letter key may land elsewhere.
- **The keypad Enter key cannot send DEC ENTER**, because GTK gives it the same key symbol as
  Return. Bind `kp-enter` to another key in the Keyboard Map window ([[Keyboard]]).
- **OpenGL** comes from the graphics driver. Very old drivers, remote desktop sessions and some
  virtual machines offer only OpenGL 1.1; veetee then cannot draw (see [[Troubleshooting]]).

## How the Windows build is tested

CI builds and tests the whole workspace on Windows for every push, builds the zip, and launches
it with software OpenGL to capture a screenshot of a Command Prompt session. Real graphics
drivers, COM port hardware and SSH logins are not covered by CI; reports are welcome.
