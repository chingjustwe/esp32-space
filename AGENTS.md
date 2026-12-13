# AGENTS.md

## What this repo is

A hardware working directory for a Waveshare ESP32-S3 Touch AMOLED 2.16 board. There is no application source, build system, tests, lint, or CI — do not invent build/test commands. `README.md` is the canonical record of verified device state; read it first and update it when you learn new facts. Self-hosting research and a hand-off brief for a 2C4G server live in `docs/self-hosting-xiaozhi-server.md`.

## Device session facts

- Serial port: `/dev/cu.usbmodem101` on macOS (USB JTAG/serial, VID `0x303a` / PID `0x1001`). The path can change after replug; verify it before running commands.
- Running firmware is a prebuilt ESP-IDF app (`xiaozhi` 2.4.2), not built from this repo. Serial is log-only: no REPL or shell, so `help`/Ctrl-C/newline produce nothing.
- Watch logs with `screen /dev/cu.usbmodem101 115200`.
- Read-only chip/Flash queries use esptool from a venv, e.g. `.venv/bin/esptool chip-id --port /dev/cu.usbmodem101`.

## Constraints and gotchas

- No firmware source lives here, so you cannot rebuild or modify the running firmware from this repo.
- Prior sessions were read-only. Treat flashing/writing to the device as destructive; only do it when the user explicitly asks.
- Known unresolved anomaly: the QMI8658C IMU is detected and configured but logs `Accel: x=0 y=0 z=0` continuously.
- Startup I2C scan sees devices at `0x18`, `0x34`, `0x40`, `0x51`, `0x5A`, `0x6B`.

## Conventions

- Record probe results in `README.md` with a date, and keep verified facts separate from open questions (as the README already does).
