# kaizian-zed

Keeps the [Zed](https://zed.dev) editor in [Kaizian's](https://github.com/NobleDoodle/kaizian)
theme and font. It generates a Zed theme, **Kaizian**, from the current Kaizian palette and
regenerates it on every theme change; Zed reloads it live.

A fork of aps's [omazed](https://github.com/aps6/omazed) (MIT), with Kaizian's names,
commands and paths throughout, so it needs no compatibility layer. Kaizian's own changes:
the current theme is read from `~/.local/state/kaizian/current`, the hooks go in
`~/.config/kaizian/hooks/<name>.d/`, light or dark comes from `kaizian-theme-color`, and the
font from `kaizian-font-current`.

## Install

On Kaizian, choose Zed as the editor (System Menu › Install › Editor › Zed, or
`kaizian-install-editor-zed`). The integration itself ships with Kaizian.

From a checkout, `./kaizian-zed setup` works too: the script finds its generator and
template beside itself, or in `/usr/share/kaizian-zed`.

## How it works

1. `kaizian-zed setup` installs two hooks with `kaizian-hook-install`:
   `theme-set.d/kaizian-zed` runs `kaizian-zed set "$1"` and `font-set.d/kaizian-zed` runs
   `kaizian-zed set-font "$1"`. Then it syncs once.
2. On its first run, kaizian-zed sets Zed's theme to `Kaizian`, once; after that it never
   overrides your choice.
3. On every theme change it regenerates `~/.config/zed/themes/kaizian.json` from
   `~/.local/state/kaizian/current/theme/colors.toml` (or the theme's `alacritty.toml`).
   With glassy window transparency (`kaizian-hyprland-window-transparency`), the theme's
   background is see-through.
4. On every font change it sets Zed's `buffer_font_family`.

## Usage

```bash
kaizian-zed setup   # install the hooks and sync once
kaizian-zed sync    # regenerate the theme and font from the current Kaizian ones
```

## Troubleshooting

```bash
ls -la ~/.config/kaizian/hooks/theme-set.d/kaizian-zed
cat ~/.local/share/kaizian-zed/sync.log
kaizian-zed sync
```

Issues: https://github.com/NobleDoodle/kaizian-zed/issues

## License

MIT, as upstream: see [LICENSE](LICENSE).
