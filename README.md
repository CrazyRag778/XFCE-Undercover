# XFCE Undercover

![Screenshot](https://raw.githubusercontent.com/n0nexist/XFCE-Undercover/master/screenshot.png)

**Undercover mode for XFCE desktop** - Transform your XFCE desktop to look like Windows 10.

## Features

- **GTK Theme**: Windows 10-inspired GTK theme for applications.
- **Window Manager Theme**: XFWM4 theme matching Windows 10 aesthetics.
- **Icon Pack**: Custom icon set designed to mimic Windows 10 icons.
- **Cursor Theme**: Windows 10-style cursors.
- **Wallpaper**: Included Windows wallpaper.
- **Easy Toggle**: Switch between undercover mode and your original setup.

## Prerequisites

- XFCE desktop environment
- `xfconf-query` (usually installed with XFCE)
- Root access for theme installation

## Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/n0nexist/XFCE-Undercover.git
   cd XFCE-Undercover
   ```

2. Run the setup script to install themes system-wide:
   ```bash
   sudo ./setup_themes.sh
   ```

   This copies the `Windows-10` theme to `/usr/share/themes/` and `Windows-10-Icons` to `/usr/share/icons/`.

## Usage

- **Toggle Undercover Mode**: Run the toggle script to switch between undercover and normal mode:
  ```bash
  ./xfce_undercover
  ```

  The script automatically detects the current state and toggles accordingly. It backs up your current settings on first enable.

- **Manual Enable/Disable**: If you prefer separate scripts, you can create `xfu_enable.sh` and `xfu_disable.sh` based on the functions in `xfce_undercover`.

## Files

- `setup_themes.sh`: Installation script for themes.
- `xfce_undercover`: Toggle script for enabling/disabling undercover mode.
- `wallpaper.jpg`: Windows 10-style wallpaper.
- `Windows-10/`: GTK and XFWM4 theme files.
- `Windows-10-Icons/`: Icon and cursor theme files.
- `Backup/`: Directory for storing backup configurations (created automatically).

## Screenshots

![Screenshot](https://raw.githubusercontent.com/n0nexist/XFCE-Undercover/master/screenshot.png)

## Contributing

Feel free to submit issues, pull requests, or suggestions to improve the theme.

## License

This project is open-source. Check the repository for license details.
