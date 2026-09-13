# Troubleshooting

## veetee does not start

- **Missing libraries** (`libgtk-4.so.1`, `libadwaita-1.so.0`): install GTK 4 and libadwaita,
  e.g. `sudo apt install libgtk-4-1 libadwaita-1-0`.
- **Blank or black window**: veetee needs OpenGL 3.3. Check `glxinfo -B` (package `mesa-utils`);
  inside virtual machines enable 3D acceleration.

## Serial port: permission denied or busy

- Join the `dialout` group (`sudo usermod -aG dialout $USER`) and log in again.
- veetee opens the port exclusively; close other programs such as picocom, minicom or
  ModemManager that hold it.
- Garbled text usually means a speed or parity mismatch; see [[Connections]].

## Keys do not do what the host expects

- On OpenVMS run `SET TERMINAL/INQUIRE` and check `SHOW TERMINAL` (see [[OpenVMS]]).
- Your desktop may take F-keys or Ctrl+Shift shortcuts for itself; check the desktop keyboard
  shortcuts.
- The keypad follows the LK401 layout: Num Lock is PF1 ([[Keyboard]]).

## The screen looks wrong

Record the session and open an issue with the file attached:

```sh
veetee --record problem.bin --telnet vms1
```

Mention the model (`--model`), the host and application, and what the real terminal shows.
