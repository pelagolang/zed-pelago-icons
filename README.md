# Pelago Icons

A Zed icon theme with file icons for the [Pelago](https://github.com/pelagolang/pelago) language.

| file | icon |
|---|---|
| `*.pel` | the Pelago `P` on a teal page |
| `pelago.yaml`, `pelago.yml` | the Pelago wave on a teal page |
| `pelbind.yaml`, `pelbind.yml` | a `#` and the island dot on a navy page (C header bindings config) |

There is a light and a dark variant (teal on light themes, lagoon on dark ones). The artwork comes from the Pelago brand kit.

## Install

The theme is not in the Zed extension registry yet, so install it as a dev extension: clone this repository, open the command palette in Zed, run
`zed: install dev extension` and choose the folder. Then run `icon theme selector: toggle` and pick **Pelago Icons (Light)** or **(Dark)**.

## Things to know

- A Zed icon theme replaces the whole set of file icons; Zed has no way to add icons for one language on top of another theme. So this theme also ships plain fallback icons (a neutral page, a folder, chevrons) for every other file. If you want rich icons for other languages as well, keep your current icon theme.
- Syntax highlighting and the language server are a separate extension: [zed-pelago](https://github.com/pelagolang/zed-pelago).
- This extension never changes your colour theme.

## Layout

```
extension.toml
icon_themes/pelago-icons.json   the two themes (light, dark)
icons/light/*.svg, icons/dark/*.svg
```

Icon format: <https://zed.dev/docs/extensions/icon-themes>. To change an icon, replace its SVG and keep the names used in the JSON.

## Licence

`MIT OR Apache-2.0`: see `LICENSE-MIT` and `LICENSE-APACHE`.
