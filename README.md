SimpleAlias
===========

SimpleAlias tool/mech Bukkit plugin

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [DarkBlade12/SimpleAlias](https://github.com/DarkBlade12/SimpleAlias). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE.txt` in this repository (license: GPL-3.0).

Current port version: **1.6.4-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Spigot API 1.15.1 -> Paper API 1.21.1; Java 21; VaultAPI via JitPack; commons-lang replaced with commons-lang3.
- Removed the defunct CurseForge ServerMods update check and the bStats Metrics startup.
- Known limitation: on Paper 1.21.1, aliases loaded with /alias reload work from the console immediately but only appear in players' command trees after a restart. Aliases loaded at startup work normally.
