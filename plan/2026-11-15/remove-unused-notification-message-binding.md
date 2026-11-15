# Remove the Unused Notification Message Binding

[日本語](https://github.com/kkamegawa/vscodesoundbellextension/wiki/remove-unused-notification-message-binding_ja)

## Summary

Remove the unused local variable reported by CodeQL while preserving the notification call and its side effect.

## Tracking

| Type | Reference |
|---|---|
| Pull request | [PR #88](https://github.com/kkamegawa/vscodesoundbellextension/pull/88) |

## Background

CodeQL reported `js/unused-local-variable` for the unused `message` binding in `SoundPlayer.playVSCodeNotification()`. The alert appeared in the TypeScript source and in the generated JavaScript under `out/`.

## Design

Remove the binding and keep the `vscode.window.showErrorMessage()` call. The call is used for its notification side effect, while its returned promise is not consumed. TypeScript compilation regenerates the JavaScript output; the generated file is not edited manually.

## Implementation phases

1. Remove the unused local binding in `src/soundPlayer.ts` without changing the notification behavior.
2. Run ESLint, TypeScript compilation, and the VS Code extension test suite; confirm the generated JavaScript retains the call without the unused binding.
3. Check the CodeQL analysis on PR #88 and confirm the default-branch alerts are reevaluated after merge and a new scan.

## Verification

- ESLint passed.
- TypeScript compilation passed.
- The VS Code extension test suite passed with 13 tests.
- The `Analyze (javascript)` and `CodeQL` checks passed on PR #88. The alerts on `main` remain open until the change is merged and the default branch is rescanned.
