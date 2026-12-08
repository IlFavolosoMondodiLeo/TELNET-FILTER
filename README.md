[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# TELNET FILTER

**Open TELNET links automatically with PuTTY, including connections using custom TCP ports.**

TELNET FILTER is a small Windows Batch utility designed to associate `telnet://` links with PuTTY.

Windows can be configured to open TELNET links automatically with PuTTY. However, PuTTY does not correctly handle TELNET URLs containing non-standard TCP ports when launched directly through this association.

TELNET FILTER solves this problem by acting as an intermediary between Windows and PuTTY.

## Features

- Automatically handles `telnet://` links.
- Extracts the server hostname and TCP port from the URL.
- Launches PuTTY using the correct connection parameters.
- Supports custom TCP ports, not just the standard port 23.
- Automatically uses port 23 when no port is specified.
- Records connection attempts in a CSV log file.
- Reports errors when the hostname is missing or PuTTY cannot be found.

## Requirements

- Microsoft Windows.
- PuTTY installed on the computer.
- Windows Registry access to register the TELNET protocol handler.

## Project structure

The distribution package contains two files:

| File | Description |
|---|---|
| `TELNET FILTER.REG` | Registers TELNET FILTER as the handler for TELNET links. |
| `TELNET FILTER.BAT` | Processes the URL and launches PuTTY. |

## Installation

### 1. Install PuTTY

Download and install PuTTY from its official website:

https://www.putty.org/

### 2. Create the working directory

Create the following directory:

```text
C:\BATCH SCRIPT
```

### 3. Download TELNET FILTER

Download the ZIP archive from the GitHub project:

[Download TELNET FILTER](https://github.com/USERNAME/REPOSITORY/releases/latest)

Extract the archive and copy both files into:

```text
C:\BATCH SCRIPT
```

### 4. Register the TELNET protocol

Run:

```text
TELNET FILTER.REG
```

Confirm the Registry Editor prompt to import the configuration.

Windows will now use `TELNET FILTER.BAT` to handle TELNET links.

The change takes effect immediately and does not require a system restart.

## How it works

When you click a TELNET link, Windows launches the Batch script and passes the complete URL as an argument.

For example:

```text
telnet://bbs.undercurrents.io:8088/
```

The script extracts the hostname and port:

```text
HOST: bbs.undercurrents.io
PORT: 8088
```

It then launches PuTTY using the following command:

```bat
"C:\Program Files (x86)\PuTTY\putty.exe" -telnet bbs.undercurrents.io -P 8088
```

This allows PuTTY to connect to servers using non-standard TELNET ports.

## Connection log

TELNET FILTER automatically creates a CSV file containing connection attempt information.

Log file:

```text
C:\BATCH SCRIPT\TELNET FILTER.CSV
```

The CSV file contains the following fields:

| Field | Description |
|---|---|
| DATE | Connection attempt date |
| TIME | Connection attempt time |
| HOST | Destination server |
| PORT | Destination TCP port |

Example:

```csv
DATE,TIME,HOST,PORT
13/04/2025,19:13:56,sdf.org,23
13/04/2025,19:14:02,bbs.erb.pw,23
```

## Error handling

TELNET FILTER handles two main error conditions:

- **HOST IS NOT SPECIFIED** — no valid hostname was extracted from the supplied URL.
- **PuTTY IS NOT INSTALLED** — PuTTY was not found in the expected installation directory.

If PuTTY is missing, the script automatically opens its official website.

## Configuration details

The provided configuration expects PuTTY to be installed at:

```text
C:\Program Files (x86)\PuTTY\putty.exe
```

The Registry file and Batch script use the paths specified in the original project configuration. If you change the installation directory, update the corresponding paths accordingly.

## License

CC BY-NC-SA 4.0

## Original article

[Apriamo un link TELNET con PuTTY — Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/2025/04/14/apriamo-un-link-telnet-con-putty/)

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
