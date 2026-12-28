# Gear Pulse

Gear Pulse is a native [Blood](https://github.com/anomalyco/blood), AppImage manager for Linux with a dark, blood-red themed native desktop UI and CLI.


## Requirements

- Blood toolchain (`blood` 0.0.24+)
- Linux desktop build prerequisites for `pkg/ui` (Clang, Vulkan/wgpu-native, Wayland/X11
  and font libraries — same as other Blood `ui` apps)

The dependency lock (`package.lock`) pins Blood's `ui` and `ui.app` packages.

## Run

```sh
blood run gearpulse.main
blood build gearpulse.main -o ./gearpulse
./gearpulse --help
```

## Check and test

```sh
blood check
blood test
blood lint
```

## Code layout

| Path | Purpose |
| --- | --- |
| `main.blood` | Entry point and CLI flag dispatch / startup settings load |
| `core/` | Domain model, settings, XDG paths, sizes, AppImage header helpers |
| `app/` | UI state, drawing, theme palette and vector icons |
| `PLAN.md` | Port plan, architecture notes and ticket backlog |
