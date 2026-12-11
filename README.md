# Taskbar Meter

A small, lightweight Windows 11 monitor that shows **CPU, GPU and RAM** usage right on your taskbar.

## Features

- **Per-monitor placement** – every taskbar works independently. In automatic mode the widget finds the free space between the app icons and the system tray, and shrinks to fit small screens, so it never covers your icons.
- **Choose which screens** – all screens, primary only, secondary only, or one specific screen.
- **Adjustable size** – 50 % to 200 %, set separately for each screen.
- **With or without the box** – keep the rounded box, or show just the numbers (text colour follows the Windows light/dark theme).
- **Correct GPU** – reads the same counters as Task Manager (busiest engine, not only 3D) and lets you pick which GPU to show, or use the busiest one automatically. Optional VRAM readout.
- **Alert colours** – optional amber/red when a value gets high.
- **Start with Windows** – optional, per-user, no administrator rights needed.

## Install

1. Go to the [latest release](../../releases/latest).
2. Download `TaskbarMeter-Setup-<version>.exe` and run it.
3. Tick *Start with Windows* if you want it to launch at login.

Double-click the widget (or use the tray icon) to open the settings.

## Requirements

- Windows 10 / 11, 64-bit. No .NET installation needed (self-contained).

## Source code

The source code is private. This repository only distributes the installer.
