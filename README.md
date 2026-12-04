# Pac-Man via CAN

A cooperative two-player Pac-Man running on two Raspberry Pi 1B+ boards that communicate over a CAN bus, without Wi-Fi or Ethernet.

## Features
- Two player-controlled Pac-Man characters
- Shared life pool
- Shared Power Pellet effects and ghost eating
- Ghost AI that splits its attention between both players
- Game state synchronised over CAN

## Hardware
| Component | Qty | Specification | Purpose |
|---|---|---|---|
| Raspberry Pi 1B+ | 2 | Broadcom BCM2835 SoC, 700 MHz ARM11, 512 MB RAM, 40-pin GPIO, microSD slot | One runs the game engine and drives the display; the other is player 2's input node |
| CAN module (Joy-it SBC-CAN01) | 2 | MCP2515 controller, TJA1050 transceiver, CAN 2.0B, SPI, 5 V | CAN data transfer |
| 3.5" resistive touchscreen | 1 | 480×320, SPI | Central display for both players, connected to the first Pi |
| Joystick (2-axis, 1 button) | 4 | Two 10 kΩ potentiometer axes, push button, 3.3 V/5 V | Two per controller for Pac-Man movement |
| Arcade buttons | 12 | Momentary, 2-pin, 28 mm; 2 each of pink, blue, yellow, white, red and green | Two 6-button controllers |
| ADS1115 ADC module | 2 | 16-bit, 4-channel, I2C, programmable gain amplifier | Converts analog joystick signals |
| microSDHC card | 2 | 8 GB, Class 10, pre-loaded with OS | OS, game software and measurement data |
| Micro USB power supply | 2 | Input 100–240 V AC; output 5.1 V DC, 2.5 A | Powers each Pi |
| SD card reader | 1 | USB 2.0/3.0, microSD/SDHC/SDXC, plug and play, status LED | Flashing OS images |
| Breadboard | 2 | 830 tie-points, double power rails, 2.54 mm pitch | Prototyping controller circuits and wiring |
| Ribbon cable to pins/box header converter | 2 | 40-pin IDC, 2.54 mm pitch | Connects the custom controllers to the Pis |
| GPIO header expansion | 1 | 2×20 male/female, 2.54 mm pitch, 13.3 mm extra-long stacking pins | Edge extension and angled adapter |
| Jumper wires | 2 | 20 cm, 26 AWG, 40-piece sets: M-M, M-F, F-F | Breadboard and module-to-GPIO wiring |

See the [circuit diagram](docs/electric-circuit-diagram.pdf) and [hardware architecture](docs/hardware-architecture.pdf).

## Software
- Python 3
- SocketCAN
- python-can

## Software Architecture
![Software architecture diagram](assets/software-architecture.png)

## Project Structure
| Path | Contents |
|---|---|
| `src/main.py` | Main game program |
| `src/secondnode.py` | Program for the second node |
| `src/board_stats.py` | Board statistics |
| `src/session_manager.py` | Session handling |
| `src/export_manager.py` | Data export |
| `docs/` | Requirements, research and design diagrams |
| `assets/` | Images used in the README, such as diagrams, photos and demo GIFs |

## Setup
1. Wire both boards as shown in the circuit diagram.
2. Enable SPI and I2C using `sudo raspi-config`.
3. Add the MCP2515 overlay to the Raspberry Pi boot config (`config.txt`). Set the oscillator value to match the crystal on your module.

   **Pi 1 (game engine and display, CAN on SPI1):**
   ```
   dtparam=spi=on
   dtoverlay=spi1-1cs
   dtoverlay=mcp2515,spi1-0,oscillator=8000000,interrupt=16
   ```

   **Pi 2 (player 2 input, CAN on SPI0):**
   ```
   dtparam=spi=on
   dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=25
   ```
4. Reboot, then bring up the CAN interface on both boards:
   ```
   sudo ip link set can0 up type can bitrate 500000
   ```
5. Clone the repository and install dependencies:
   ```
   git clone https://github.com/[username]/pacman-via-can.git
   cd pacman-via-can
   pip install -r requirements.txt
   ```

## Run
On the first Raspberry Pi:
```
python3 src/main.py
```
On the second Raspberry Pi:
```
python3 src/secondnode.py
```

## Authors
- Bhargav Reddy Mutyam
- Rohit Purushottam Sorte
- Kedarnath Balabolu

## Copyright
© 2026 Bhargav Reddy Mutyam, Rohit Purushottam Sorte, Kedarnath Balabolu. All rights reserved. This is a non-commercial student project, not affiliated with or endorsed by Bandai Namco.