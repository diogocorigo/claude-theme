# VS Code Extension Quickstart — Claude Theme

## What's in the folder

- `package.json` — the manifest file declaring the extension and its contributed themes.
- `themes/claude-vellum-light-color-theme.json` — the light theme color definitions.
- `themes/claude-onyx-dark-color-theme.json` — the dark theme color definitions.

## Get up and running

1. Press `F5` to open a new window with your extension loaded (the **Extension Development Host**).
2. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **Preferences: Color Theme**.
3. Pick **Claude Vellum Light** or **Claude Onyx Dark** from the list.
4. Open any file (code, markdown, JSON, etc.) to see the syntax highlighting in action.

## Make changes

- Edit the color values in `themes/*.json` while the Extension Development Host is running.
- Reload the window (`Ctrl+R` / `Cmd+R` inside the dev host, or `Developer: Reload Window` from the Command Palette) to see your changes without restarting.

## Useful commands while developing

- `Developer: Inspect Editor Tokens and Scopes` — click on any piece of text to see which TextMate scope it matches, so you know exactly which key in `tokenColors` controls its color.
- `Developer: Generate Color Theme From Current Settings` — dumps your current effective theme (built-in + overrides) into a JSON you can compare against.

## Testing

Manually verify:

- Editor syntax highlighting across a few languages (JS/TS, Python, JSON, Markdown, HTML/CSS).
- UI surfaces: sidebar, status bar, tabs, panel, terminal, and Git decorations.
- Both themes at once, to confirm consistent contrast and accent usage.

There is no automated test suite for a pure color theme extension; visual review is the norm.

## Packaging

Install `vsce` (Visual Studio Code Extensions CLI) if you haven't already:

```bash
npm install -g vsce
```

Package the extension into a `.vsix` file:

```bash
vsce package
```

This produces `claude-theme-1.0.0.vsix`, which can be installed locally via:

```bash
code --install-extension claude-theme-1.0.0.vsix
```

## Publish

1. Create a [Visual Studio Marketplace publisher](https://marketplace.visualstudio.com/manage) if you don't have one.
2. Log in from the CLI:

   ```bash
   vsce login <publisher-name>
   ```

3. Publish:

   ```bash
   vsce publish
   ```

## Next steps

- Add an icon (128x128 PNG) and reference it via `"icon"` in `package.json`.
- Add screenshots of both themes to the `README.md` for the Marketplace listing.
- Consider adding a matching **file icon theme** or **product icon theme** to complement the color themes.

## More info

- [VS Code Color Theme docs](https://code.visualstudio.com/api/extension-guides/color-theme)
- [Theme Color reference](https://code.visualstudio.com/api/references/theme-color)
- [Publishing extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)