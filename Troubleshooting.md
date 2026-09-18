# Troubleshooting

## veetee does not start

- **Missing libraries** on Linux (`libgtk-4.so.1`, `libadwaita-1.so.0`): install GTK 4 and
  libadwaita, e.g. `sudo apt install libgtk-4-1 libadwaita-1-0`.
- **Blank or black window**: veetee needs OpenGL 3.3. On Linux check `glxinfo -B` (package
  `mesa-utils`); inside virtual machines enable 3D acceleration.
- **Windows: nothing appears, or "OpenGL unavailable"**: update the graphics driver. Remote Desktop
  sessions and some virtual machines only offer OpenGL 1.1.
- **Windows: SmartScreen warning**: the build is not code-signed yet; choose *More info* →
  *Run anyway*.
- **Windows: a missing DLL**: keep the `bin`, `lib` and `share` folders of the zip together;
  `veetee.exe` cannot be copied out on its own.

## Output is slow

A VT420 (the default model) scrolls smoothly at nine lines a second, as the hardware did, and holds
the host back meanwhile. Open [[Set-Up]] (F3) → Display, choose **Jump Scroll**, then **Save** in
the Set-Up Directory. On a VT500 model choose Display → Scrolling mode → **Jump**, then **Save
settings**.

## No sound, or too much

- Keys click and the bell beeps by default, as on a DEC terminal. Turn the keyclick and bells down
  or off in Keyboard Set-Up (F3) and Save.
- veetee uses the default audio output; check that one is set in the desktop's sound settings.
  Without one, veetee reports "no sound" when it starts and uses the desktop bell.
- Building from source on Linux needs `libasound2-dev`.

## Drawing is slow

Glow, afterglow and the curved screen add a post-processing pass. On a slow or software-only
OpenGL (some virtual machines), switch them off under *Screen* in the window menu.

## Serial port: permission denied or busy

- Linux: join the `dialout` group (`sudo usermod -aG dialout $USER`) and log in again.
- veetee opens the port exclusively; close other programs such as picocom, minicom, PuTTY or
  ModemManager that hold it.
- Windows: use the name Device Manager shows under *Ports (COM & LPT)*, e.g. `--serial COM3`.
- Garbled text usually means a speed or parity mismatch; see [[Connections]].

## LAT: cannot listen for services, or cannot connect

- **"LAT needs CAP_NET_RAW"**: the helper that opens the socket has not been granted it. Run
  `sudo setcap cap_net_raw+ep /usr/libexec/veetee-lat-helper` — the *LAT Services* window offers
  the command with the right path, and a button to copy it. **Do this again after every upgrade**:
  the capability belongs to the file, and a new package is a new file.
- **"there is none at ..."**: the helper is missing. In a build tree `cargo run -p veetee` does not
  build it; `cargo build -p vt-lat-helper` does, and it wants the capability again after each
  rebuild.
- **"the Flatpak sandbox does not allow"**: it does not, and nothing will change that. Use the
  package or the tarball for LAT.
- **Nothing appears in the browser**: a node announces itself about once a minute, so give it one.
  If nothing ever arrives, the cause is usually one of three, and all three look identical —
  silence:
  - the interface is not the one on the node's segment. LAT does not route, so a node on another
    subnet cannot be reached at all;
  - **veetee is in a virtual machine whose host filters the multicast.** Announcements go to
    `09-00-2B-00-00-0F`, and a QEMU/KVM guest behind macvtap is not given them by default: the
    guest asks for the group and the request is not passed on. On the host,
    `ip link set macvtap0 allmulticast on` fixes it now, and `trustGuestRxFilters='yes'` on the
    `<interface>` in the domain XML keeps it fixed;
  - **the node is not allowing connections.** OpenVMS answers nothing if LATCP says so:
    `MCR LATCP SHOW NODE` reports it and `MCR LATCP SET NODE/CONNECTIONS=BOTH` allows it, with
    `LAT$SYSTARTUP.COM` the place to keep it across a reboot.
- Never grant the capability to `veetee` itself. A GTK program raised by file capabilities does
  not start: the kernel sets `AT_SECURE` and GLib refuses to go on.

## LAT: a session goes quiet after a while

**Fixed in 1.1.1. Do not use 1.1.0 for LAT**, which is the release that made this worse rather
than better.

Two faults, a version apart. Credit is how a LAT node is told it may keep sending. Up to 1.0.0,
veetee worked out what the host had spent by counting what arrived, so a frame that never arrived
spent the host's credit without veetee knowing; every loss left the count one too high, and after
eight or so the host had none left and stopped sending. 1.1.0 fixed that by reading the gaps in
the host's numbering — and got it wrong, because a host's own acknowledgements carry a sequence
number too. Counting only the messages with slots in them read every acknowledgement as a loss,
and each phantom loss bought the host credit it had never spent, sent as an empty slot. On a real
session that came to 165 phantom losses and 1361 credits granted against 107 received, which took
veetee past *its* allowance; the host stopped acknowledging, gave up after eight retransmissions
at an 80 ms circuit timer, and released the `LTA` device.

That is why it looked frozen rather than disconnected: veetee sent LAT's keepalives from the first
and did none of its deciding, so it went on acknowledging into a circuit that was no longer there
— screen stopped, keys still clicking, `SHOW DEVICE LTA` on the host showing nothing but the
template device. Since 1.1.1 a minute of silence ends the session and says so.

If you see anything like it on 1.1.1 or later, ask veetee to write down what is on the wire:

```sh
VEETEE_LAT_TRACE=$HOME/lat.log veetee --lat MYI64
```

Every frame in and out goes into the file, with a line of running totals each minute. The numbers
to read first are `missed` (messages the host sent that never arrived), `dup` (messages it sent
twice, which is it repeating itself for want of an acknowledgement), `rewind` (messages arriving
out of order), `credit=ours/theirs` — `theirs` sitting at nought is a session about to go quiet —
and `unacked`, which above one or two means the host has stopped listening.

It is an environment variable rather than an option so that it covers sessions opened from the
connection dialog as well as the command line. Set `VEETEE_LAT_TRACE_DATA` too and each slot's
contents are written out as well: useful, and **the file then holds the password typed into the
session**, in clear, exactly as the wire carries it.

## Flatpak

- **"flatpak-spawn: command not found" or a shell that exits at once**: the Flatpak runs shells,
  commands and `ssh` on the host through the Flatpak portal; check that `flatpak-portal` and
  `flatpak-session-helper` are running (they start with the desktop session).
- **Saved connections or Set-Up are missing**: the Flatpak keeps its own settings in
  `~/.var/app/com.issinoho.Veetee/config/veetee`; copy files from `~/.config/veetee` if you used
  another package before.
- **Serial port not found**: the Flatpak can open devices in `/dev`, but still needs the
  `dialout` group membership described above.

## Screen readers

The terminal is exposed through AT-SPI as a *terminal*. If Orca says nothing, check that
accessibility is on in the desktop settings and that `GTK_A11Y` is not set to `none`.

## Keys do not do what the host expects

- On OpenVMS run `SET TERMINAL/INQUIRE` and check `SHOW TERMINAL` (see [[OpenVMS]]).
- Over SSH that inquiry does nothing: OpenVMS never asks, and leaves the `_FTAn:` device a
  VT102. Set `/DEVICE_TYPE` by hand in `LOGIN.COM` ([[OpenVMS]]).
- Your desktop may take F-keys or Ctrl+Shift shortcuts for itself; check the desktop keyboard
  shortcuts, or move the binding in the Keyboard Map window.
- The keypad follows the LK401 layout: Num Lock is PF1, keypad `/` is PF2 ([[Keyboard]]).
- If you changed the keymap and want the original back, use **Restore Defaults** in the Keyboard
  Map window.

## The screen looks wrong

Record the session with a checkpoint (Ctrl+Shift+M) at the wrong screen and open an issue with
the file attached:

```sh
veetee --record problem.vtrec --telnet vms1
```

Mention the model (`--model`), the host and application, and what the real terminal shows. Typed
keys are not in the recording, but the host's output is; check it for anything private first.
