# Changelog

## Unreleased

Listing-ready KnowzCode plugin for DeepSeek Harness (`dsh-knowzcode`). Official discovery is the GitHub topic `dsh-plugin`.

```sh
dsh plugin --profile web add github:knowz-io/deepseek-knowzcode-plugin
```

No MCP row. Knowz is a separate optional install and never blocks this workflow.

## 0.1.1 — 2026-12-12

Brings the vault-capture rules of `knowz-io/knowz-skills` knowzcode 0.28.0 to DeepSeek Harness.

- The last approval gate lists the planned vault capture. `no capture` skips it.
- Autonomous mode queues a capture instead of guessing a vault or account.
- `/knowz register` is gone. Accounts are created at https://app.knowz.io/register.

## 0.1.0 — 2026-08-16

First slice: slim TDD / quality-gate skills plus `rules/knowzcode.md`. KnowzCode never requires Knowz MCP.
