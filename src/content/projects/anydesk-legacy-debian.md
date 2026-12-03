---
title: "AnyDesk Legacy for Debian"
description: "One-command installer for legacy AnyDesk 6.0.1 on Debian, with package verification and a systemd service."
date: 2026-10-30
category: "Shell, Debian"
group: "Tools & CLI"
link: "https://github.com/ChandanShakya/anydesk-legacy-debian"
client: "Public"
commits: 1
---

A one-command installer for the legacy AnyDesk 6.0.1 on Debian. It verifies the package with SHA512, installs the GTK2 and PangoX compatibility libraries AnyDesk needs, handles APT dependencies, and sets up a systemd service so it starts at boot. An uninstaller is included.

Tested on Debian 13 (Trixie), AMD64.
