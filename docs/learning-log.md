# Learning log

## 2026-12-05

Created the public learning repo, labeled the company as fictional, and confirmed account security before starting the course.

Recorded available RAM and checked the required local development tools.

- RAM: 15.87 GiB.
- Git: ready (2.56.1).
- VS Code: installed (1.149.0); the `code.cmd` launcher works, but `code` is not currently on this terminal's PATH.
- Python 3.12: installed (3.12.10); verified via its executable, but the `py` launcher is not available in this terminal.
- Docker Desktop: installed (4.101.0), but startup failed and the Docker engine is unavailable.

Checked Docker on the personal Razer. Engine: unreachable. hello-world: not run. Error, if any: Docker Desktop is unable to start.

- Docker CLI: 29.10.1 installed; `docker` was not on the original PowerShell PATH, so the version check used the installed CLI path.

WSL reported: "The Windows Subsystem for Linux is not installed. You can install by running 'wsl.exe --install'." This was the result for both `wsl --status` (exit 50) and `wsl --version` (exit 1). More information: https://aka.ms/wslinstall.

CPU virtualization was disabled (`VirtualizationFirmwareEnabled: False`). Docker Desktop reported: "Docker Desktop is unable to start." Its responsive window was titled "Dashboard - Docker Desktop"; no more specific startup error was visible.

Installed WSL, confirmed BIOS virtualization was already enabled, started Docker Desktop, and successfully ran hello-world.
