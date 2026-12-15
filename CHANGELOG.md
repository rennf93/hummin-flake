# Changelog

## Unreleased

- Bump serpantinum to v2.7.3 (ab9f149): the eval host still pinned v2.5.2 after the patches were rebased on v2.7.1, so the button patch failed at TrayFace.qml and CI was red since e889f49. All three patches apply on v2.7.3.
- Bump hummin to v1.13.2 (e4f6aad: ws 8.23.0 for the pong DoS advisory, cross-spawn 7.1.0 and minimatch 11.0.8, Bedrock throttle retry, model catalog refresh).
- Hummin settings tab shows the warm/cold state next to Running (e.g. "Running  ·  warm"), parsed from the menubar label.
- Bump hummin-menubar to 3a2042a (warm rows adopted when already running, `~` expanded in `warmKeyFile`, tray registration keeps retrying, warm/cold label only on running rows, mode label ignores ssh warnings, a server mid-request counts as warm).
- Bump serpantinum to v2.5.2 (cf41260); the three patches apply cleanly and the patched build succeeds.

## 0.1.0 — 2026-11-17

First release: Hummin as one flake for any NixOS machine.

- `services.hummin.enable` — hummin CLI, assistant daemon (voice/keyboard/wake word) and
  tray menubar as systemd user units.
- On serpantinum hosts: the shell UI (bar button, popup / side-panel / dropdown chat, Hummin
  settings page) grafted onto the host's serpantinum via an order-independent overlay.
  Elsewhere: tray menu, dropdown (kitty) look, wake word; settings at
  `~/.config/hummin/settings.json` (picked at daemon start by which settings file exists).
- Dropdown look dispatches serpantinum's Lua dispatcher first, stock Hyprland
  `togglespecialworkspace` as fallback.
- CI: both eval hosts built per push, daemon test suite on 3.13/3.15, weekly patch-drift
  against pinned serpantinum and upstream master (advisory), hygiene (gitleaks, statix,
  deadnix, nixpkgs-fmt, actionlint).
- Pinned to the revs the author runs: nixpkgs ac588ef, hummin d517599, hummin-menubar
  233022c, serpantinum v2.5.1 (83add3a).
