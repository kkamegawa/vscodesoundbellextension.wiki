# Bridge Remote Copilot Signals to Local Sound Playback

[日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/local-ui-extension-kind_ja)

## Summary

Keep Copilot completion detection beside the agent runtime, including on an SSH host, and relay valid completion events to a small UI extension that plays sound on the user's local machine.

## Tracking

| Type | Issue |
|---|---|
| Issue | [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) |

## Background

Issue #26 reports that system sound commands run in the remote extension host and cannot reach the user's local audio device. The screenshot confirms that a completion event reaches the extension and creates a VS Code error toast, but `showErrorMessage()` does not provide an audio playback guarantee. Moving the entire extension to the UI host would also move its hook monitor away from the remote Copilot runtime and its signal files.

## Design

Keep the existing sound notifier as a workspace extension so its hook installation and signal watcher run where the Copilot agent hook runs. Add a small companion extension with `extensionKind: ["ui"]` and `"api": "none"`; it owns local sound playback and registers a dedicated playback command. Declare the companion in the workspace extension's `extensionDependencies` and call its command with `vscode.commands.executeCommand()` after a valid remote completion signal. Keep the existing toast as a fallback if local playback is unavailable.

Package the two extensions separately, build both in CI, include both in release artifacts, and publish both under the same release version so VS Code can install the UI dependency automatically. Keep the existing sound settings available to the local playback component.

References:

- [Supporting Remote Development](https://code.visualstudio.com/api/advanced-topics/remote-extensions) — documents remote child processes, client-rendered notifications, and asynchronous command communication between extension hosts.
- [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest) — defines `extensionKind` and `extensionDependencies`.
- [Issue #26](https://github.com/kkamegawa/vscodesoundbellextension/issues/26) — reports the missing sound in Remote SSH and WSL.

## Implementation phases

1. Keep the Copilot hook monitor and completion signal handling in the workspace extension, and forward valid completion and test-sound requests to the UI companion command.
2. Add the UI companion extension, local audio command, dependency metadata, and packaging/release workflows for both VSIX packages.
3. Add tests for command forwarding, companion playback behavior, dependency identifiers, and both package outputs.

## Verification

- Run lint, TypeScript compilation, and the extension test suites for both packages.
- Confirm the workspace extension runs on the SSH host and the companion runs in the local UI extension host using Developer: Show Running Extensions.
- Confirm a remote `agentStop` event invokes the local playback command and produces sound on the client machine; verify the test-sound command follows the same path.
- Confirm CI and release packaging produce both VSIX files with matching versions and the workspace VSIX references the correct UI companion ID.
