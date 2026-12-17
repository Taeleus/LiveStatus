# LiveStatus

A proposed native Quasar plugin for persistent, automatically updating Discord status embeds for Space Engineers servers managed by Quasar and Magnetar.

## Project status

**Development is on hold pending upstream support. LiveStatus is not currently installable.**

Quasar's public plugin SDK currently supports plain-text Discord channel posting but does not expose the message creation and editing capabilities required to maintain a persistent status embed using its existing bot.

A feature request has been submitted upstream: [CometWorks/quasar#611 — Persistent, Automatically Updating Discord Server Status Embed](https://github.com/CometWorks/quasar/issues/611).

If Quasar implements this functionality natively, a separate plugin may no longer be necessary. If the required SDK capabilities become available instead, LiveStatus can resume development as a standalone plugin. The project will not require a custom Quasar fork, unsupported internal API access, or an additional Discord bot.

## Planned features

- Maintain one live status message per configured server and edit it in place.
- Reuse Quasar's existing Discord bot and telemetry; no separate bot, token, or game-server plugin.
- Display server availability, player count, optional player names, simulation speed, uptime, and health.
- Offer configurable administrative metrics, including CPU, memory, PCU, grids, and entities.
- Support existing Discord channels, configurable refresh intervals, and native Quasar settings.
- Preserve message IDs across restarts and recover deleted messages without flooding channels.
- Distinguish offline, restarting, and unavailable or stale telemetry.

## Architecture

LiveStatus is intended to run in the Quasar host as a bounded background service, using supported public plugin SDK contracts and a durable configuration and message-state store. It does not modify Space Engineers simulation or networking.

The initial architecture assessment targets Quasar 1.8.19 and .NET 10. The existing server and player status operations provide a potential route to telemetry under Quasar's authorization policies, subject to runtime validation. Persistent Discord message management remains the primary blocker.

## Related projects

- [Quasar](https://github.com/CometWorks/quasar)
- [Quasar plugin template](https://github.com/CometWorks/quasar-plugin-template)
- [Quasar plugin documentation](https://github.com/CometWorks/quasar/blob/main/Docs/QuasarPluginSystem.md)
