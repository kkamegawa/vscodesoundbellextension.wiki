# リモートのCopilot通知をローカル音声に中継

[English](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind)

## 概要

Copilotの完了検知をエージェントの実行環境に置いたまま、SSH接続中も有効にします。完了イベントをUI extensionに中継し、ユーザーのローカルマシンで音を再生します。

## トラッキング

| 種別 | Issue |
|---|---|
| Issue | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) |

## 背景

Issue #26では、リモートextension hostで実行されるシステム音声コマンドが、ユーザーのローカル音声デバイスに届かない問題が報告されています。添付画像では、完了イベントを拡張が受け取り、VS Codeのエラートーストを表示できています。しかし`showErrorMessage()`は音声再生を保証しません。拡張全体をUI hostへ移すと、hook monitorもリモートのCopilot実行環境やシグナルファイルから離れてしまいます。

## 設計

既存のサウンド通知拡張をworkspace extensionとして維持し、Copilot hookのインストールとシグナル監視をCopilot agent hookの実行環境で行います。`extensionKind: ["ui"]`と`"api": "none"`を指定した小さなcompanion extensionを追加します。この拡張がローカル音声を再生するコマンドを登録します。workspace extensionからcompanionを`extensionDependencies`で参照し、有効な完了シグナルの後に`vscode.commands.executeCommand()`でコマンドを呼び出します。ローカル再生を利用できない場合は、既存のトースト表示をフォールバックとして残します。

2つの拡張を別々のVSIXとしてパッケージし、CIで両方をビルドします。同じリリースバージョンで両方をリリース成果物に含め、公開することで、VS CodeがUI側の依存拡張をインストールできます。既存のサウンド設定はローカル再生コンポーネントからも利用できるようにします。

参考資料:

- [Supporting Remote Development](https://code.visualstudio.com/api/advanced-topics/remote-extensions) — リモート子プロセス、クライアント側に表示される通知、extension host間の非同期コマンド通信を説明します。
- [拡張マニフェスト](https://code.visualstudio.com/api/references/extension-manifest) — `extensionKind`と`extensionDependencies`を定義します。
- [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) — Remote SSHおよびWSLで音が鳴らない問題を報告しています。

## 実装フェーズ

1. Copilot hook monitorと完了シグナル処理をworkspace extensionに残し、有効な完了通知とテスト音の要求をUI companionのコマンドへ転送します。
2. UI companion extension、ローカル音声コマンド、依存関係メタデータ、両VSIX向けのパッケージ・リリース処理を追加します。
3. コマンド転送、companionの再生動作、依存拡張ID、両方のパッケージ出力をテストします。

## 検証

- 両パッケージのlint、TypeScriptコンパイル、拡張機能テストを実行します。
- Developer: Show Running Extensionsで、workspace extensionがSSH先、companionがローカルUI extension hostで動作することを確認します。
- リモートの`agentStop`通知がローカル再生コマンドを呼び出し、クライアント側で音を鳴らすことを確認します。テスト音も同じ経路で確認します。
- CIとリリース処理でバージョンの揃った2つのVSIXが生成され、workspace VSIXが正しいUI companion IDを参照することを確認します。
