# Random MAC Changer

A lightweight Python tool for changing the MAC address of a network interface on Linux.

## Features

- Generate a random MAC address when no custom address is provided
- Set a specific MAC address for a network interface
- Simple command-line interface

## Requirements

- Linux
- Python 3
- `sudo` privileges
- The legacy `ifconfig` utility

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/thewhiteant/Change_Mac_Adress_Linux.git
cd Change_Mac_Adress_Linux
```

## Usage

Generate and apply a random MAC address:

```bash
sudo python3 mc.py -i wlan0
```

Apply a specific MAC address:

```bash
sudo python3 mc.py -i wlan0 -m 1b:22:3a:4d:5f:ab
```

Replace `wlan0` with the name of your network interface. Use `ip link` or `ifconfig` to list available interfaces.

Display command-line help:

```bash
python3 mc.py --help
```

## Safety and Legal Notice

Changing a MAC address may disconnect the interface or interfere with network access. Keep the original MAC address so you can restore it if needed, and use this tool only on networks you own or are authorized to manage.

## How It Works

The script brings the selected interface down, assigns the generated or supplied MAC address with `ifconfig`, and then brings the interface back up.
