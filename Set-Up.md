# Set-Up

Set-Up is the terminal's own configuration, as on the hardware. Press **F3** (or choose *Set-Up* in
the window menu). The screens follow the VT420 (*Installing and Using the VT420 Video Terminal*,
chapter 5) for every model.

While Set-Up is open the host is held, so nothing it sends is lost, and the status line stays at
the bottom of the screen.

## Moving around

| Key | Does |
|-----|------|
| Arrow keys | Move the reverse-video field cursor; up and down keep to the same part of the screen |
| Return or Enter | Perform an action field, go to a screen, or step a feature to its next setting |
| Tab | Next field; on the Tab screen, the next tab stop |
| F3 | Leave Set-Up — changed settings take effect now |

Every screen has **To Next Set-Up** and **To Directory** fields.

## Set-Up Directory

| Field | Does |
|-------|------|
| Global, Display, General, Comm, Printer, Keyboard, Tab | Open that screen |
| Clear Display | Clears the page when you leave Set-Up |
| Clear Comm | Abandons any control sequence being received and unlocks the keyboard |
| Reset Session | A soft reset (DECSTR) of this session |
| Recall | Returns every setting to the saved settings and clears the screen |
| Save | Keeps the current settings as the power-up settings |
| Set-Up=English | Set-Up is shown in English only |
| North American Keyboard | The keyboard dialect; Return steps through the national keyboards |
| Default | Replaces the saved settings with the factory settings |
| Exit | Leaves Set-Up |
| Screen Align | Shows the alignment pattern until a key is pressed |
| Enable Sessions, Disable Sessions | Not available (session management over one line, SSU) |

## Saved settings

**Save** writes the settings for this model and session to your configuration directory:

- Linux: `~/.config/veetee/setup-vt420-session1.conf`
- Windows: `%LOCALAPPDATA%\veetee\setup-vt420-session1.conf`

They are the terminal's power-up settings: veetee starts with them, and a host reset (RIS) or
**Recall** returns to them. **Default** deletes the file and goes back to the factory settings.
A second session (`--sessions 2`) has its own file.

## The screens

**Global** — On Line or Local (Local holds the host and echoes what you type), the session
arrangement, CRT Saver, the Comm1 connector, refresh rate and printer assignment.

**Display** — 80 or 132 columns, Interpret or Display Controls, Auto Wrap, Smooth-2, Smooth-4 or
Jump Scroll, Dark or Light Screen, Cursor and cursor style (block or underline), the status
display (none, indicator or host-writable), cursor blink, page arrangement (for example 6x24
pages), lines per screen, vertical and page coupling, Auto Resize Screen.

**General** — terminal mode (VT400 mode with 7-bit or 8-bit controls, VT300, VT200, VT100 or VT52
mode), user-defined keys locked, user features locked, 8-bit or 7-bit NRCS characters, numeric
or application keypad, normal or application cursor keys, New Line, the user-preferred
supplemental set (DEC Supplemental or ISO Latin-1), the terminal ID reported to the host, and the
inactive session update method.

**Communications** — transmit and receive speed, XOFF point, data bits and parity, stop bits,
local echo, modem control, disconnect delay, transmit rate limit, auto answerback, the
answerback message (typed on the bottom line, up to 30 characters; F3 cancels) and whether it is
concealed.

**Printer** — printing is not available yet.

**Keyboard** — typewriter or data processing keys, Caps or Shift Lock, auto repeat, keyclick,
margin bell and warning bell volumes (high, low or off), character or key position mode, the
`<X]` key (Delete or Backspace), the compose and Alt keys, what F1–F5 do (their own function,
a function key code, or nothing), and the `,<` `.>`, `<>` and `` `~ `` key options.

**Tab** — Clear all tabs, Set 8 column tabs, and a ruler: move along it and press Return to set or
clear a tab stop (there is never a tab in column 1).

## What takes effect

Most settings change the terminal when you leave Set-Up. Some are kept, saved and restored but do
not change veetee's behaviour yet: serial line settings (use the `--serial` options), modem
control, refresh rate, printer assignment, user features lock, Display Controls, and the compose,
Alt, F5 and `,<` `<>` `` `~ `` key options. The
[compatibility matrix](https://github.com/issinoho/veetee/blob/main/docs/compat-matrix.md) lists
the details.

The VT100 and VT220 had Set-Up screens of their own, and the VT500 series a menu-driven Set-Up;
veetee shows the VT420 layout for all models for now.
