# codex-app-config-recovery

Use when Codex App on Windows falls back to defaults, cannot change model or sandbox settings, shows

## 安装

```bash
npx skills add Zzy-min/codex-app-config-recovery
```

# Codex App Config Recovery

## Overview

Recover Codex App on Windows when the UI ignores configuration, model selection is stuck, or sandbox setup fails. The core pattern is: fix schema-invalid local config first, then correct sandbox settings, then verify the effective user config.

## When to Use

- Codex App shows `Invalid configuration; using defaults`
- Model, reasoning effort, or sandbox settings cannot be changed in the UI
- The settings page shows default values that do not match `~/.codex/config.toml`
- Codex App shows `Couldn't set up admin sandbox` and offers a backup sandbox
- A custom provider is configured, but the desktop app behaves as if config is ignored

Do not use this for API request failures like pure `401` or `429` unless the app is also falling back to defaults.

## Quick Checks

1. Read `C:\Users\<user>\.codex\config.toml`
2. Read `C:\Users\<user>\.codex\log\codex-tui.log`
3. Read agent role files under `C:\Users\<user>\.codex\agents\`
4. If the UI says `using defaults`, treat agent-role schema errors as the root cause before changing models or permissions

## Recovery Workflow

### 1. Fix invalid agent role files first

If the settings page shows an error like:

- `must define developer_instructions`
- `must define a non-empty name`
- `must define a description`

then repair the referenced file in `~/.codex/agents/`.

Minimum valid shape:

```toml
name = "custom-explorer"
description = "Fast read-only explorer for codebase investigation."
model = "gpt-5.3-codex-spark"
model_reasoning_effort = "medium"
sandbox_mode = "read-only"
developer_instructions = "Explore the codebase quickly and favor read-heavy investigation. Do not make edits unless explicitly asked; summarize findings concisely with concrete file references."
```

Another valid example:

```toml
name = "reviewer"
description = "Reviewer focused on correctness, security, and test risks."
model = "gpt-5.3-codex"
model_reasoning_effort = "high"
developer_instructions = "Focus on high priority issues, write tests to validate hypothesis before flagging an issue. When finding security issues give concrete steps on how to reproduce the vulnerability."
```

If agent role files are invalid, Codex App may ignore the whole user config and revert to defaults.

### 2. Fix Windows sandbox mode

If the app shows `Couldn't set up admin sandbox`, do not keep forcing the elevated/admin sandbox path.

Prefer:

```toml
sandbox_mode = "workspace-write"
windows.sandbox = "unelevated"
```

Avoid legacy admin/elevated toggles when the current build cannot initialize them.

### 3. Remove config layers that lock UI behavior

If model or reasoning effort cannot be changed, check for profile-level overrides such as:

```toml
profile = "auto-max"
```

Remove or disable the active profile if it overrides model-related behavior and you want the top-level config to take effect.

Then set the intended top-level values explicitly:

```toml
model = "gpt-5.4"
model_reasoning_effort = "medium"
approval_policy = "never"
```

### 4. Watch for stale or legacy keys

If `codex-tui.log` shows warnings like:

- `unknown feature key in config: plan_tool`
- `unknown feature key in config: rmcp_client`
- `unknown feature key in config: streamable_shell`
- `unknown feature key in config: view_image_tool`

then the config contains legacy keys. These warnings do not always block startup, but they are strong signals that the config was copied from an outdated guide and should be simplified.

### 5. Restart and re-check

After each repair:

1. Fully quit Codex App
2. Reopen the app
3. Open Settings -> Configuration
4. Confirm the `Invalid configuration; using defaults` banner is gone
5. Confirm the sandbox error is gone
6. Confirm the displayed model and permission settings match `config.toml`

## Known Failure Pattern

A common bad sequence is:

1. Follow an outdated desktop tutorial
2. Add legacy feature flags and elevated Windows sandbox settings
3. Keep invalid agent role files under `~/.codex/agents/`
4. Codex App reports invalid configuration and silently uses defaults
5. User interprets this as “model cannot be changed”

The actual root cause is usually the invalid agent role schema, not the model dropdown itself.

## Minimal Stable Config

Use this as a conservative recovery baseline for Windows:

```toml
model = "gpt-5.4"
model_reasoning_effort = "medium"
disable_response_storage = true
sandbox_mode = "workspace-write"
windows.sandbox = "unelevated"
windows_wsl_setup_acknowledged = true
approval_policy = "never"
file_opener = "vscode"
model_provider = "codex"
web_search = "cached"
suppress_unstable_features_warning = true

[history]
persistence = "save-all"

[tui]
notifications = true

[shell_environment_policy]
inherit = "all"
ignore_default_excludes = false

[sandbox_workspace_write]
network_access = true
```

Add custom provider and MCP blocks only after the app stops falling back to defaults.

## Verification

- `C:\Users\<user>\.codex\log\codex-tui.log` no longer mentions invalid agent role schema
- Settings page no longer shows `using defaults`
- The app no longer asks to use backup sandbox because of admin sandbox failure
- The effective model shown by the app matches the top-level `model` in `config.toml`

## Common Mistakes

- Editing `config.toml` first while ignoring the invalid agent role error
- Treating `danger-full-access` as “enabled sandbox”
- Keeping `profile = "auto-max"` while expecting top-level model settings to control the UI
- Copying old `[features]` flags from tutorials without checking whether the current build still supports them

## License

MIT

## 📱 关注作者

如果这个项目对你有帮助，欢迎关注我获取更多技术分享：

- **X (Twitter)**: [@vista8](https://x.com/vista8)
- **微信公众号「向阳乔木推荐看」**:

<p align="center">
  <img src="https://github.com/joeseesun/terminal-boost/raw/main/assets/wechat-qr.jpg?raw=true" alt="向阳乔木推荐看公众号二维码" width="300">
</p>
