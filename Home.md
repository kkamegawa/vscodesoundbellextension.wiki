Welcome to the vscodesoundbellextension wiki!

[日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/Home_ja)

## Features & Remote Development

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Bridge Remote Copilot Signals to Local Sound Playback](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind) | 2026-11-15 | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) | [日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind_ja) |

## Marketplace Recovery

The original Local Audio Host extension,
`KazushiKamegawa.sound-notifier-audio-client`, was removed from the VS Code
Marketplace and cannot be restored. Its replacement is
`KazushiKamegawa.sound-notifier-local-audio-hostex`. Both the main extension and
the Local Audio Host are version `1.0.1`, and the main extension now depends on
the replacement ID. Because the removed extension also reserves the original
display name, the replacement display name is
`Sound Notifier Local Audio Hostex`.

- Tracking: [Issue #90](https://github.com/kkamegawa/vscodesoundbellextension/issues/90)
- Implementation: [PR #91](https://github.com/kkamegawa/vscodesoundbellextension/pull/91)
- Display-name follow-up: [Issue #92](https://github.com/kkamegawa/vscodesoundbellextension/issues/92)
- Display-name implementation: [PR #93](https://github.com/kkamegawa/vscodesoundbellextension/pull/93)

## Code Quality & Static Analysis

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Remove the Unused Notification Message Binding](https://github.com/kkamegawa/vscodesoundbellextension/wiki/remove-unused-notification-message-binding) | 2026-11-15 | [PR #88](https://github.com/kkamegawa/vscodesoundbellextension/pull/88) | [日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/remove-unused-notification-message-binding_ja) |
