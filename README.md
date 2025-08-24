# Wi-Fi Manager

A Python GUI application to scan, rank, and connect to Wi-Fi networks on Windows, with real-time signal strength graphing. Built with **Tkinter**, **matplotlib**, and **Windows netsh commands**.

---

## Features

- Lists all available Wi-Fi networks, ranked by signal strength.
- Displays each network's name, signal strength (%), security type, and rank.
- Auto-refreshes the list and graph every 2 seconds.
- Click a network to connect:
  - Open networks connect directly.
  - Secured networks prompt for password in a friendly dark blue dialog.
- Shows a live graph of your current connection's signal strength.
- Displays connection success or failure, then returns to the home screen.

---

## Requirements

- Python 3.x
- Tkinter (usually included with Python)
- Windows OS (uses `netsh` command)
- matplotlib (for signal strength graph)

Install Python dependencies:

```bash
pip install matplotlib
```

---

## Usage

1. Download or clone the repository.
2. Run the application (as administrator for Wi-Fi connection):

```bash
python wifi_gui.py
```

3. The GUI will show all available Wi-Fi networks, their strengths, and a live graph. Click a network to connect.

---

## Files

- `wifi_gui.py` – Main Python script.
- `README.md` – This file.

---

## License

This project is open source under the MIT License. Feel free to modify and distribute.
