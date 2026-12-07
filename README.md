# bl4ck-sublime-color-scheme

A pure black color scheme for Sublime Text 4. Plain text is light gray (`#E6E6E6`) on a `#000000` background, and comments are gray (`#858585`).

## Colors

| What                    | Color                  |
| ----------------------- | ---------------------- |
| Background              | `#000000`              |
| Plain text              | `#E6E6E6`              |
| Comments                | `#858585`              |
| Strings                 | `#B5E08C`              |
| Keywords, storage, tags | `#F07178`              |
| Operators               | `#89DDFF`              |
| Modules, classes, types | `#FFCB6B`              |
| Function names          | `#8CDAFF`              |
| Library functions       | `#82AAFF`              |
| Numbers, constants      | `#FDB082`              |
| Errors (invalid code)   | `#FFFFFF` on `#C62828` |
| Current line highlight  | `#1A1A1A`              |

Errors use a solid red background, so they never look like keywords.

![Screenshot 1](screenshots/1.png?raw=true "Screenshot 1") ![Screenshot 2](screenshots/2.png?raw=true "Screenshot 2")

## Files

| Path                                        | What it is                                              |
| ------------------------------------------- | ------------------------------------------------------- |
| `themes/bl4ck-sublime-color-scheme.tmTheme` | The color scheme                                        |
| `config/Preferences.sublime-settings`       | Recommended settings (color scheme, font, line padding) |
| `config/Default (Linux).sublime-keymap`     | Extra keybindings                                       |

## Where Sublime keeps its packages

| Install type   | Packages folder                                                     |
| -------------- | ------------------------------------------------------------------- |
| Native (Linux) | `~/.config/sublime-text/Packages`                                   |
| Flatpak        | `~/.var/app/com.sublimehq.SublimeText/config/sublime-text/Packages` |
| macOS          | `~/Library/Application Support/Sublime Text/Packages`               |
| Windows        | `%APPDATA%\Sublime Text\Packages`                                   |

You can also open it from Sublime: Preferences -> Browse Packages...

## Installation

Pick one option.

### Option 1: copy the whole folder

1. Copy this folder into your `Packages` folder, so you get `Packages/bl4ck-sublime-color-scheme/`.
2. In Sublime, open Preferences -> Select Color Scheme... and pick `bl4ck-sublime-color-scheme`.

### Option 2: copy only the theme file

1. Copy `themes/bl4ck-sublime-color-scheme.tmTheme` into `Packages/User/`.
2. In Sublime, open Preferences -> Select Color Scheme... and pick `bl4ck-sublime-color-scheme`.

## Recommended settings

These are the settings used in the screenshots. Open Preferences -> Settings and add them to your user settings. Merge them with what you already have, do not replace the whole file.

```jsonc
{
  "color_scheme": "Packages/bl4ck-sublime-color-scheme/themes/bl4ck-sublime-color-scheme.tmTheme",
  "font_face": "JetBrainsMono Nerd Font",
  "font_size": 11,
  "line_padding_top": 2,
  "line_padding_bottom": 2
}
```

- `color_scheme`: use this path for option 1. For option 2, use `Packages/User/bl4ck-sublime-color-scheme.tmTheme`.
- `font_face`: needs [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads) installed. Any monospace font works too.
- `line_padding_top` and `line_padding_bottom`: Sublime has no line height setting. These add 2px above and below each line so the text is not too tight.

## Keybindings

Open Preferences -> Key Bindings and add these to the right side (your user keymap). The file is `config/Default (Linux).sublime-keymap`.

| Keys               | Action                   |
| ------------------ | ------------------------ |
| `ctrl+super+left`  | Show or hide the sidebar |
| `ctrl+super+right` | Show or hide the minimap |

## License

MIT, see [LICENSE](LICENSE).
