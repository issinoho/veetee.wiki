# Getting Started

## Requirements

- Linux with a Wayland or X11 desktop and OpenGL 3.3
- GTK 4.12 or later and libadwaita 1.5 or later
- To build from source: a recent stable Rust toolchain

## Install a release

Each [release](https://github.com/issinoho/veetee/releases) has:

- `veetee_VERSION-1_amd64.deb` — for Debian and Ubuntu:
  ```sh
  sudo apt install ./veetee_0.4.0-1_amd64.deb
  ```
- `veetee-VERSION-x86_64-linux.tar.gz` — unpack anywhere and run `bin/veetee`; GTK 4 and
  libadwaita must already be installed (`sudo apt install libgtk-4-1 libadwaita-1-0`).

See [[Releases]] for details.

## Build from source

```sh
sudo apt install libgtk-4-dev libadwaita-1-dev   # Ubuntu / Debian
git clone https://github.com/issinoho/veetee.git
cd veetee
cargo build --release -p veetee
./target/release/veetee
```

## First run

With no arguments veetee starts your login shell as a VT420:

```sh
veetee
veetee --telnet vms1                 # Telnet to an OpenVMS host
veetee --ssh system@vms1             # SSH through your OpenSSH client
veetee --serial /dev/ttyUSB0         # a serial console at 9600 8N1
veetee --model vt525 --telnet vms1   # a colour VT525 (vt100 … vt525)
veetee --sessions 2 --telnet vms1    # two sessions in a split window; F4 switches
veetee --help                        # every option
```

Next: [[Connections]], [[Keyboard]], [[OpenVMS]].
