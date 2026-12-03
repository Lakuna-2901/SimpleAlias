# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([DarkBlade12/SimpleAlias](https://github.com/DarkBlade12/SimpleAlias)) and in this fork's git history.

## [1.6.4-lakuna.1] — 2026-12-03

Unofficial port of [DarkBlade12/SimpleAlias](https://github.com/DarkBlade12/SimpleAlias) to Paper 1.21.1 / Java 21. License: GPL-3.0 (unchanged from the original).

### Port changes
- Spigot API 1.15.1 -> Paper API 1.21.1; Java 21; VaultAPI via JitPack; commons-lang replaced with commons-lang3.
- Removed the defunct CurseForge ServerMods update check and the bStats Metrics startup.
- Known limitation: on Paper 1.21.1, aliases loaded with /alias reload work from the console immediately but only appear in players' command trees after a restart. Aliases loaded at startup work normally.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
