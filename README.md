# Claude Theme

A warm light theme (**Claude Vellum**) and a deep dark theme (**Claude Onyx**) inspired by Claude's brand palette.

## Features

This extension contributes two color themes:

- **Claude Vellum Light** — a soft, paper-like light theme with warm neutrals and terracotta accents.
- **Claude Onyx Dark** — a deep charcoal dark theme with the same warm accent palette.

| Light | Dark |
|-------|------|
| Claude Vellum Light | Claude Onyx Dark |

## Installation

1. Open **Extensions** in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`).
2. Search for `Claude Theme`.
3. Click **Install**.

Or install manually from a `.vsix` file:

```bash
code --install-extension claude-theme-1.0.0.vsix
```

## Usage

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
2. Run **Preferences: Color Theme**.
3. Select **Claude Vellum Light** or **Claude Onyx Dark**.

### Auto-switching with system appearance

To have VS Code automatically switch between the two themes based on your OS light/dark mode, add this to your `settings.json`:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredDarkColorTheme": "Claude Onyx Dark",
  "workbench.preferredLightColorTheme": "Claude Vellum Light"
}
```

## Requirements

No additional dependencies or requirements — this is a color theme only.

## Known Issues

- Some third-party extension UI elements may not be fully themed (e.g. GitLens, Error Lens). Contributions welcome.

## Release Notes

### 1.0.0

Initial release with Claude Vellum Light and Claude Onyx Dark.

---

**Enjoy!**