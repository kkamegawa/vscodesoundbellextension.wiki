vscodesoundbellextension Wiki へようこそ。

[English](https://github.com/kkamegawa/vscodesoundbellextension/wiki/Home)

## 機能とリモート開発

| 計画 | 日付 | 追跡 | English |
|---|---|---|---|
| [リモートのCopilot通知をローカル音声に中継](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind_ja) | 2026-11-15 | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) | [English](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind) |

## Marketplace 復旧

以前の Local Audio Host 拡張機能
`KazushiKamegawa.sound-notifier-audio-client` はVS Code Marketplaceから削除され、
復元できないため、後継拡張を
`KazushiKamegawa.sound-notifier-local-audio-hostex` として再公開できるように
しました。メイン拡張とLocal Audio Hostのバージョンはどちらも `1.0.1` で、
メイン拡張は新しいIDを依存先として参照します。削除済み拡張によって以前の
表示名も予約されているため、後継の表示名は
`Sound Notifier Local Audio Hostex` です。

- 追跡: [Issue #90](https://github.com/kkamegawa/vscodesoundbellextension/issues/90)
- 実装: [PR #91](https://github.com/kkamegawa/vscodesoundbellextension/pull/91)
- 表示名の追跡: [Issue #92](https://github.com/kkamegawa/vscodesoundbellextension/issues/92)
- 表示名の実装: [PR #93](https://github.com/kkamegawa/vscodesoundbellextension/pull/93)

## コード品質と静的解析

| 計画 | 日付 | 追跡 | English |
|---|---|---|---|
| [通知メッセージの未使用変数を削除](https://github.com/kkamegawa/vscodesoundbellextension/wiki/remove-unused-notification-message-binding_ja) | 2026-11-15 | [PR #88](https://github.com/kkamegawa/vscodesoundbellextension/pull/88) | [English](https://github.com/kkamegawa/vscodesoundbellextension/wiki/remove-unused-notification-message-binding) |
