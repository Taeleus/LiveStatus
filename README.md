# LiveStatus

A native Quasar plugin for persistent, automatically updating Discord status embeds for Space Engineers servers managed by Quasar and Magnetar.

**Status: Early development — not yet installable.**

## Planned features

- Maintain one live status message per configured server and edit it in place.
- Reuse Quasar's existing Discord bot and telemetry; no separate bot, token, or game-server plugin.
- Display server availability, player count, optional player names, simulation speed, uptime, and health.
- Offer configurable administrative metrics, including CPU, memory, PCU, grids, and entities.
- Support existing Discord channels, configurable refresh intervals, and native Quasar settings.
- Preserve message IDs across restarts and recover deleted messages without flooding channels.
- Distinguish offline, restarting, and unavailable or stale telemetry.

## Architecture

LiveStatus is intended to run in the Quasar host as a bounded background service, using the public plugin SDK and a durable configuration and message-state store. It does not modify Space Engineers simulation or networking.

The development baseline is Quasar **1.8.19**, Magnetar **2.4.3.16**, and Space Engineers dedicated server **1.211.019** (confirmed on the initial test server).

The [Quasar v1.8.19 source](https://github.com/CometWorks/quasar/tree/v1.8.19) exposes read-only `quasar.core/servers.list`, `servers.status`, and `players.list` operations. The public monitor principal and operation dispatcher provide a candidate for unattended telemetry reads under the configured RBAC rules. This path still requires a runtime proof of concept; LiveStatus must not elevate privileges or bypass policy checks.

Persistent Discord message management remains the primary SDK gap. [IQuasarDiscordChannels](https://github.com/CometWorks/quasar/blob/v1.8.19/Quasar.Plugin.Abstractions/Discord/IQuasarDiscordChannels.cs) exposes plain-text posting only, while the connected messenger is internal. The underlying Discord library implements message creation and editing. A narrow public, guild-scoped message creation/editing contract would allow LiveStatus to reuse the existing bot without extracting credentials or relying on internal APIs.

The preferred approach is to use supported SDK contracts, proposing backward-compatible additions upstream if necessary. The initial milestone is a single persistent embed on a standalone server; cluster support and configuration UI follow after the integration is proven.

## Development

Target: C# / .NET 10, native Quasar plugin. Compatibility and installation instructions will be published after the proof of concept has been built and tested.

## Related projects

- [Quasar](https://github.com/CometWorks/quasar)
- [Quasar plugin template](https://github.com/CometWorks/quasar-plugin-template)
- [Quasar plugin documentation](https://github.com/CometWorks/quasar/blob/main/Docs/QuasarPluginSystem.md)
