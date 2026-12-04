# WinDeckOS Script

[Português (Brasil)](README.pt-BR.md)

A personal Windows workflow for a controller-first Steam experience; not an operating system and not affiliated with Valve or Microsoft.

[![Repository quality checks](https://github.com/odevfigueiredo/WinDeckOS-script/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/odevfigueiredo/WinDeckOS-script/actions/workflows/quality.yml)

## Safe setup (recommended)

1. Use an official, supported Windows installation with current security updates.
2. Install Steam from its official source. Enable startup and Big Picture in Steam settings, if available.
3. Keep the standard Windows shell and a normal desktop recovery path. Test with a non-critical user account.
4. Disable startup in Steam or Windows Startup Apps to revert. For existing custom shell configurations, back up the registry and restore the original value using documented Windows recovery methods; do not blindly delete keys.

## Legacy components — review required

The repository retains historical files, including a third-party executable, for preservation. Its provenance, binary signature and redistribution rights have not been established by this review. **Do not run or redistribute the bundled executable until verified.** Obtain any optional plugin directly from its official upstream and review release integrity and license. Do not enable remote debugging or disable integrity checks merely to customize the interface. Game and anti-cheat compatibility vary; no universal compatibility guarantee.

The inventory check compares `WinDeckOS/PluginLoader_noconsole.exe` with the recorded SHA-256 `1e8a3ba237269ba9ef367d6b4c288e56af6c5c1df8a70eb2682a359f6dda054d`. This identifies changes to the bundled bytes. Publisher verification remains open.

Previous experimental instructions remain available in Git history; they are not the recommended setup. No executable has been run, modified or verified by this documentation review.
