# Minecraft Launcher for Debian 13

A small tweak to the official Minecraft Launcher so it runs on **Debian 13 (Trixie)**.

## What changed

- Replaced a couple of header names that prevented the launcher from starting on Debian 13.

Nothing else was modified: the launcher's logic, interface and behavior are unchanged.

## Why

On a clean Debian 13 install, the original launcher wouldn't start. This tweak fixes only that issue.

## Installation and usage

1. Clone the repository:
   ```bash
   https://github.com/zhuravkovigor/minecraft-debian13-fixed.git
   cd ./minecraft-debian13-fixed
   ```
2. Run the launcher as you normally would.

## Notes

- Tested on Debian 13.
- Not tested on other distributions or versions.
- This is an unofficial tweak and is not affiliated with Mojang or Microsoft.
- Minecraft is a trademark of Mojang Studios / Microsoft.

## Feedback

If something doesn't work, feel free to open an Issue.
