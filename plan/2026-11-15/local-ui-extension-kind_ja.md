# サウンド通知拡張をローカル UI Extension Host で実行

[English](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind)

## 概要

リモートワークスペースでもサウンド通知拡張をローカル UI extension host で実行し、ユーザーのマシンで音を再生します。既存の Copilot hook 監視もローカルに保ちます。リモート側だけで発生する hook 通知は Remote SSH と WSL での検証時に確認します。その通知を中継する仕組みはこの計画の対象外です。

## トラッキング

| 種別 | Issue |
|---|---|
| Issue | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) |

## 背景

Issue #26 では、Remote SSH または WSL のウィンドウで拡張がリモートホスト上で動作し、システム音声コマンドがユーザーのローカル音声デバイスに届かない問題が報告されています。現在のマニフェストには拡張の実行場所が宣言されていません。サウンドプレイヤーは extension host 上でプラットフォームのコマンドを実行し、Copilot monitor は `COPILOT_HOME` またはホストユーザーの `.copilot` ディレクトリを読み取ります。

## 設計

`package.json` に `"extensionKind": ["ui"]` を追加します。これによりリモート構成ではローカル UI extension host が選択されます。サウンド再生プロセスとユーザーレベルの hook 監視がローカルマシン上で動作します。拡張は現在 workspace file API を使用しないため、リモート workspace host で実行する必要はありません。

拡張はローカル音声出力に依存するため、`ui` のみを指定します。Copilot の `agentStop` hook がリモートホスト上だけで動作する場合、その通知はローカル monitor に届きません。リモートからローカルへの通知中継には別途設計が必要です。

参考資料:

- [拡張マニフェスト](https://code.visualstudio.com/api/references/extension-manifest) — `extensionKind` フィールドと `ui`／`workspace` の値を定義します。
- [Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host) — ローカルとリモートの extension host を説明します。
- [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh) — リモートウィンドウでローカル拡張を実行する方法を説明します。

## 実装フェーズ

1. 拡張マニフェストで `extensionKind: ["ui"]` を宣言します。
2. マニフェストを検証し、Remote SSH と WSL で拡張の実行場所とサウンド動作を確認します。

## 検証

- `package.json` を解析し、`extensionKind` が正確に `["ui"]` であることを確認します。
- Remote SSH と WSL のウィンドウで、拡張が Local - Installed／ローカル UI extension host 側で有効になることを確認します。
- テスト音を再生し、ローカルマシンから聞こえることを確認します。
- 既存の Copilot hook をローカルにインストールし、完了通知を受信できることを確認します。hook がリモート側だけで動く場合は、その制約を記録します。リモート通知の中継はこの計画に含みません。
