# Systemd cheat sheet

- `journalctl -u service -f`
- `systemctl list-timers --all`
- `systemctl cat <unit>` to inspect drop-in overrides
- `systemd-analyze blame`
- `journalctl --vacuum-time=7d` to trim old logs
- 2026-12-25: tidy config (notes, configs, and quick prototypes, rev 11-43d9)
