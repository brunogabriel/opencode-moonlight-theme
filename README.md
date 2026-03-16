# Moonlight Theme for OpenCode

-- 

A moonlight theme for [OpenCode](https://opencode.ai/) based on [moonlight-vscode-theme](https://github.com/atomiks/moonlight-vscode-theme).

## Preview

![Moonlight Theme Preview](moonlight-terminal.png)

## Installation

1. Create the themes directory:

```bash
mkdir -p ~/.config/opencode/themes
```

2. Download moonlight theme:

```bash
curl -o ~/.config/opencode/themes/moonlight.json \
  https://raw.githubusercontent.com/brunogabriel/opencode-moonlight-theme/main/.opencode/themes/moonlight.json
```

3. Add the theme to `~/.config/opencode/opencode.json`:

```bash
echo '{ "theme": "moonlight" }' > ~/.config/opencode/opencode.json
```

> If the file already exists, manually set the `theme` field to `"moonlight"`.

Then restart OpenCode to apply the theme.

**Alternatively**, inside OpenCode type `/themes` and select `moonlight`.

## License

[MIT](LICENSE)