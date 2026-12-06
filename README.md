# Tailwind V4 for Zed

A pair of editor themes by Robert Iyitor, inspired by the code examples on the Tailwind CSS v4 website. Both use blue for quoted utility classes, slate for attribute names, and pink for tags.

| Variant | Editor background | Quoted classes | Tags |
| --- | --- | --- | --- |
| Tailwind Dark | Navy `#0F131E` | Sky `#74D4FF` | Pink `#F472B6` |
| Tailwind Light | White `#FFFFFF` | Sky `#0369A1` | Pink `#BE185D` |

The themes also style the terminal, Git changes, and diagnostics. The string color applies to ordinary quoted text as well as class lists.

## Install from source

1. Download or clone this repository.
2. Open Zed’s command palette and run `zed: install dev extension`. Choose the folder containing this README and `extension.toml`.
3. Run `theme selector: toggle`, select **Tailwind Dark** or **Tailwind Light**, and press Return.

## Follow your system appearance

Add the following theme setting to your Zed settings.

```json
{
  "theme": {
    "mode": "system",
    "light": "Tailwind Light",
    "dark": "Tailwind Dark"
  }
}
```

[MIT License](LICENSE)
