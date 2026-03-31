# ARES

**Achilles on steroids.**

Concept stage. Not open. Not free. Not for everyone.

---

ARES is what happens when you stop accepting the filesystem as a given.

Built on Linux kernel (stable LTS). Everything above it: redesigned from scratch,
with one principle — the filesystem is a moving target.

## Architecture concept

- **Kernel**: Linux LTS — untouched, stable, hardware support intact
- **VFS Layer** (Rust): custom filesystem with encrypted index, dynamic reshuffling,
  intrusion detection via canary paths.
  Attacker finds an empty filesystem after mutation.
  Structure versions kept internally — old paths become honeypots.
- **Rule Engine**: separated from VFS binary.
  Engine knows how to execute rules, not what they are.
  Rules are encrypted, external, swappable without recompilation.
- **ARGOS**: runs above VFS, blind to its own file locations.
  Cannot be exploited to compromise its own files.
- **Shell**: natural language. No terminal required unless you want one.

## Licensing

- Kernel + VFS engine → open source (GPL compliance)
- Rule sets + index encryption → proprietary
- ARGOS Nexus + ARES integration → commercial

## Status

Concept stage. Active development starts when ARGOS reaches v2.

## Builds

| Build | Target | Price |
|-------|--------|-------|
| **ARES** | Infrastructure, security-critical systems | Commercial |
| **Achilles** | Engineers, homelabs, public | Free forever |

Same codebase. Different compile targets. Achilles is ARES without the moving parts.
Achilles ships with KDE Plasma + ARGOS integrated as a system-level assistant.
Not a replacement for the desktop — an addition to it. One shortcut opens ARGOS,
you tell it what you want, it handles the rest. Zero installer. Drop and boot.
Built for the person who knows what they are doing but does not want to spend a week setting up an OS.
Desktop environment is selectable at compile time: KDE Plasma (default), GNOME, Hyprland, Sway.

## Related

- [ARGOS](https://github.com/DarkAngel-agents/argos) — the AI that runs on ARES
- [ACHILLES](https://github.com/DarkAngel-agents/achilles) — the free brother
- NEXUS — coming soon

---

*Made with love, spite, and pure determination.*
