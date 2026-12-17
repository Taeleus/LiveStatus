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

The initial source audit against [Quasar v1.8.19](https://github.com/CometWorks/quasar/tree/v1.8.19) identified two integration gaps: the public Discord channel interface only posts plain text, and background access to complete server telemetry still needs qualification. The underlying Discord library supports message creation and editing, and Quasar already collects the required telemetry.

The preferred approach is to use supported SDK contracts, proposing backward-compatible additions upstream if necessary. The initial milestone is a single persistent embed on a standalone server; cluster support and configuration UI follow after the integration is proven.

## Development

Target: C# / .NET 10, native Quasar plugin. Compatibility and installation instructions will be published after the proof of concept has been built and tested.

## Related projects

- [Quasar](https://github.com/CometWorks/quasar)
- [Quasar plugin template](https://github.com/CometWorks/quasar-plugin-template)
- [Quasar plugin documentation](https://github.com/CometWorks/quasar/blob/main/Docs/QuasarPluginSystem.md)
