# Drawings

SSH Device Manager's plate: the main parts of the application and how a command travels from a button to the remote device and back to the screen, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `docs/ARCHITECTURE.md`.

![Plate: a command travelling from the connection form and the action buttons, through the SSH engine to a remote device, and back along a belt to the output pane](plate.svg)

A decorative plate. It is not a patent or a patent application.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The connection form: host, port, user, password, and host key policy (`ssh_device_manager/app.py`) |
| 12 | The validation gate: every connection field is checked before any network work starts (`ssh_device_manager/validation.py`, `ssh_device_manager/controllers/connection.py`) |
| 14 | The SSH engine, a Paramiko wrapper that connects, runs commands, and uploads files over SFTP (`ssh_device_manager/ssh_manager.py`) |
| 16 | The balance: the host key policy that decides what happens to an unknown host key, strict, warning, or auto (`ssh_device_manager/ssh_manager.py`) |
| 18 | The remote device, reached over SSH and SFTP. Not part of this repository |
| 20 | The profile cabinet: saved connection profiles, without passwords (`ssh_device_manager/config.py`, `ssh_device_manager/controllers/profiles.py`, `ssh_device_manager_config.json`) |
| 22 | The lock: a saved password is kept in the operating system's keyring, never in the profile file (`ssh_device_manager/keyring_helper.py`) |
| 24 | The action buttons, each one a command or an upload (`ssh_device_manager/controllers/actions.py`, `ssh_device_manager/controllers/sections.py`) |
| 26 | The sections file that defines the buttons, watched and reloaded when it changes (`sections.json`, `ssh_device_manager/sections_loader.py`) |
| 28 | The customizer, a separate editor for the sections file (`customizer.py`) |
| 30 | The output queue: worker threads put messages on it and the interface takes them off (`ssh_device_manager/output.py`) |
| 32 | The terminal output pane (`ssh_device_manager/output.py`, `ssh_device_manager/app.py`) |
| 34 | Saved output: a text log or a structured JSON export (`ssh_device_manager/output.py`) |

Left off the plate: the 18 themes, the launcher shim (`SSH_DeviceManager.py`), and the demo page.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```
