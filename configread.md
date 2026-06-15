# Config Reader (`configread.py`)

This module handles loading the `.ini` configuration file and parsing ANSI color settings for use throughout PlunderGram. It centralizes the configuration logic to ensure consistent and customizable behavior.

---

## Table of Contents

- [Purpose](#purpose)
- [ANSI Color Reference](#ansi-color-reference)
- [Function Documentation](#function-documentation)
  - [load](#load)
- [Behavior Summary](#behavior-summary)
- [Returns](#returns)

---

## Purpose

- Load values from a user-specified `.ini` configuration file.
- Safely access values in the `Colors` section and convert them to usable ANSI codes.
- Provide a clean dictionary representation of the full config for use by other modules.

---

## ANSI Color Reference

Internally maps readable color names to ANSI escape sequences for terminal output. Supports:

- Standard: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`
- Bright: `bright_black`, `bright_red`, `bright_green`, `bright_yellow`, `bright_blue`, `bright_magenta`, `bright_cyan`, `bright_white`
- Default fallback: `\033[96m` (bright cyan)

---

## Function Documentation

### `load(config_path: str) -> tuple[dict, dict]`

Loads configuration data and color settings from the provided file path.

#### Arguments:
- `config_path`: Path to the `.ini` file containing settings.

#### Returns:
A tuple:
1. `config_data`: Dictionary of configuration values organized by section.
2. `colors`: Dictionary with a single key `color_code`, containing the ANSI escape string for the configured color.

---

## Behavior Summary

- If the file does **not exist**, prints an error and proceeds with empty/default config.
- If the file **exists** but has no sections, warns and returns `None` for config.
- Extracts the `color` field from the `[Colors]` section using a default of `bright_blue`.
- Looks up ANSI escape codes based on configured color.
- Constructs a nested dictionary for all `[section]` → `option = value` pairs in the file.

---

## Example

```ini
[Colors]
color = bright_red

[Settings]
threads = 4
output = TreasureChest
```

Result from `load("config.ini")`:
```python
(
  {
    'Colors': {'color': 'bright_red'},
    'Settings': {'threads': '4', 'output': 'TreasureChest'}
  },
  {
    'color_code': '\033[91m'
  }
)
```

---

## Notes

- Values in `config_data` are strings unless post-processed.
- The color mapping supports terminal UI customization and consistent theming across output messages.
