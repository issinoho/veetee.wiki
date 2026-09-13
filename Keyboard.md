# Keyboard

veetee maps PC keys by **position** to the DEC LK401 keyboard, so the keypad and editing keys sit
where DEC users expect them. What each key sends depends on the host-selected modes (cursor key
mode, keypad application mode, 7-bit or 8-bit controls, VT52 mode), exactly as on the terminal.

## Function keys

| PC key | DEC key |
|--------|---------|
| F1 or Pause | Hold Screen |
| F2 or Print Screen | Print Screen |
| F3 | Set-Up |
| F4 | Session — moves the keyboard to the other session |
| F5 or Break | Break |
| Ctrl+F5 or Ctrl+Break | Answerback |
| F6–F12 | F6–F12 |
| Shift+F1–F10 | F11–F20 (Shift+F5 = **Help**, Shift+F6 = **Do**) |
| Ctrl+F6–F12, Ctrl+Shift+F1–F10 | User-defined keys (DEC Shift+F6–F20) |

In VT100 mode F11, F12 and F13 send ESC, BS and LF, like an LK201 in VT100 mode.

On the VT500 models a host can give F1–F4 to the application or disable them (DECLFKC), and
disable the copy and paste keys (DECELF).

## Editing keypad

| PC key | DEC key |
|--------|---------|
| Insert | Find |
| Home | Insert Here |
| Page Up | Remove |
| Delete | Select |
| End | Prev Screen |
| Page Down | Next Screen |
| Arrow keys | Arrow keys |

## Numeric keypad

| PC key | DEC key |
|--------|---------|
| Num Lock, /, *, − | PF1, PF2, PF3, PF4 |
| + | , (comma) |
| Shift + | − (minus) |
| 0–9, ., Enter | 0–9, ., Enter |

PF1 is the EDT and EVE **Gold** key.

## Main keypad

| PC key | DEC key |
|--------|---------|
| Backspace | `<X]` — sends DEL, the DEC default (DECBKM) |
| Ctrl+Space, Ctrl+2 | NUL |
| Ctrl+3 … Ctrl+7 | ESC, FS, GS, RS, US |
| Ctrl+8 | DEL |
| Ctrl+Shift+C / Ctrl+Shift+V | Copy / Paste |

Characters typed in an 8-bit session use DEC Multinational or ISO Latin-1, whichever the host
selected as the user-preferred supplemental set. In national replacement character (NRC) mode the
keyboard follows the national layout.

## User-defined keys

Hosts load user-defined keys with DECUDK. On a DEC keyboard they are Shift+F6–F20; in veetee use
Ctrl+F6–F12 and Ctrl+Shift+F1–F10. A keymap editor is planned (milestone M6).
