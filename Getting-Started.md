# Getting Started

## Requirements

- **Linux** with a Wayland or X11 desktop, GTK 4.12 or later and libadwaita 1.5 or later
- or **Windows 10** version 1809 or later, 64-bit (GTK is included in the download)
- OpenGL 3.3
- To build from source: a recent stable Rust toolchain

## Install a release

Each [release](https://github.com/issinoho/veetee/releases) has:

- `veetee_VERSION-1_amd64.deb` — for Debian and Ubuntu:
  ```sh
  sudo apt install ./veetee_0.7.1-1_amd64.deb
  ```
- `veetee-VERSION-x86_64-linux.tar.gz` — unpack anywhere and run `bin/veetee`; GTK 4 and
  libadwaita must already be installed (`sudo apt install libgtk-4-1 libadwaita-1-0`).
- `veetee-VERSION-x86_64-windows.zip` — unzip anywhere and run `bin\veetee.exe`. See [[Windows]].

See [[Releases]] for checksums and details.

## Build from source

On Linux:

```sh
sudo apt install libgtk-4-dev libadwaita-1-dev libasound2-dev   # Ubuntu / Debian (ALSA for sound)
git clone https://github.com/issinoho/veetee.git
cd veetee
cargo build --release -p veetee
./target/release/veetee
```

On Windows, build in an [MSYS2](https://www.msys2.org/) UCRT64 shell:

```sh
pacman -S mingw-w64-ucrt-x86_64-{rust,gcc,pkgconf,gtk4,libadwaita}
cargo build --release -p veetee -p vt-headless
packaging/windows/bundle.sh        # optional: a zip with the GTK runtime
```

## First run

With no arguments veetee starts your login shell (Command Prompt on Windows) as a VT420:

```sh
veetee
veetee --telnet vms1                 # Telnet to an OpenVMS host
veetee --ssh system@vms1             # SSH through your OpenSSH client
veetee --serial /dev/ttyUSB0         # a serial console at 9600 8N1 (--serial COM3 on Windows)
veetee --model vt525 --telnet vms1   # a colour VT525 (vt100 … vt525)
veetee --sessions 2 --telnet vms1    # two sessions in a split window; F4 switches
veetee --record vms1.vtrec --telnet vms1   # record the session for replay
veetee --help                        # every option
```

Next: [[Connections]], [[Keyboard]], [[OpenVMS]].
