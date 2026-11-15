# Run the Sound Notifier in the Local UI Extension Host

[日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind_ja)

## Summary

Make the sound notifier run in the local UI extension host for remote workspaces so that sound playback uses the user's machine. The change also keeps the existing Copilot hook monitor local. Remote-only hook signals must be checked during Remote SSH and WSL verification; relaying such signals is outside this plan.

## Tracking

| Type | Issue |
|---|---|
| Issue | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) |

## Background

Issue #26 reports that the extension runs on the remote host in Remote SSH or WSL windows, where system sound commands cannot reach the user's local audio device. The current manifest does not declare an extension kind. The sound player executes platform commands in its extension host, and the Copilot monitor reads `COPILOT_HOME` or the host user's `.copilot` directory.

## Design

Add `"extensionKind": ["ui"]` to `package.json`. This selects the local UI extension host in remote configurations. The extension's sound process and user-level hook monitor will then run on the local machine. The extension does not currently use workspace file APIs, so it has no need to run in the remote workspace host.

Use only `ui`, because the extension depends on local audio output. If a Copilot `agentStop` hook runs only on the remote host, its signal will not reach this local monitor; a remote-to-local signal relay would require a separate design.

References:

- [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest) — defines the `extensionKind` field and its `ui` and `workspace` values.
- [Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host) — describes local and remote extension hosts.
- [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh) — documents local extension execution in remote windows.

## Implementation phases

1. Declare `extensionKind: ["ui"]` in the extension manifest.
2. Validate the manifest and check the extension's host selection and sound behavior in Remote SSH and WSL.

## Verification

- Parse `package.json` and confirm its `extensionKind` is exactly `["ui"]`.
- In Remote SSH and WSL windows, confirm the extension is enabled under Local - Installed / the local UI extension host.
- Play the test sound and confirm it comes from the local machine.
- Install the existing Copilot hook locally and confirm a completion signal is received. If the hook runs only on the remote host, record that limitation; remote signal transport is not included in this plan.
