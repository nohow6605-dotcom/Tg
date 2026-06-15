# Recon (`Recon.py`)

The `Recon` module continuously monitors a Telegram bot for incoming updates using the Telegram Bot API and logs them to a dated JSON file. It is ideal for passive observation of bot activity during development or deployment diagnostics.

---

## Table of Contents

- [Purpose](#purpose)
- [Function Reference](#function-reference)
  - [getup](#getup)
  - [recon](#recon)
- [Behavior Overview](#behavior-overview)
- [Output Format](#output-format)
- [Example Usage](#example-usage)
- [Notes](#notes)

---

## Purpose

- Poll a Telegram bot for new messages or events using `getUpdates`.
- Filter and track the most recent update only.
- Store valid updates to disk in a structured, timestamped JSON file.

---

## Function Reference

### `getup(target: str, proxy: dict | str) -> dict | bool`

Fetches the latest update for a Telegram bot using the Telegram Bot API.

#### Arguments:
- `target`: Bot token (as a string).
- `proxy`: Proxy settings as a dictionary (e.g., `{"https": "socks5://127.0.0.1:1080"}`) or string.

#### Returns:
- Dictionary with the most recent update (if available), or `False`.

#### Behavior:
- Performs a GET request to `getUpdates`.
- If successful and updates exist, returns the most recent based on `update_id`.
- Otherwise, prints a message and returns `False`.

---

### `async recon(target: str, proxy: dict | str, output_dir: str) -> None`

An asynchronous loop that periodically checks for new updates and saves them.

#### Arguments:
- `target`: Bot token.
- `proxy`: Proxy configuration.
- `output_dir`: Directory to write JSON log files to.

#### Returns:
- None (writes to disk).

#### Behavior:
- Initializes a `ledger` to track the last seen message ID.
- Every 5 seconds:
  - Calls `getup()`.
  - If a new message is found:
    - Verifies it hasn’t been seen yet.
    - Appends the update to a daily JSON file (`YYYY-MM-DD_Recon_Updates.json`).
    - File is created if it doesn't exist.

---

## Behavior Overview

- Uses long-polling (via periodic checks every 5s).
- Ignores duplicate or old updates via a simple in-memory message ID check.
- Ensures data persistence and human-readable output formatting.

---

## Output Format

Each run of `recon()` writes to a daily file:
```
<output_dir>/YYYY-MM-DD_Recon_Updates.json
```

The file contains a list of update objects from Telegram:
```json
[
  {
    "update_id": 123456,
    "message": {
      "message_id": 789,
      "from": {...},
      "chat": {...},
      "text": "Hello!"
    }
  },
  ...
]
```

---

## Example Usage

```python
import asyncio
from Recon import recon

bot_token = "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
proxy = {"https": "socks5://127.0.0.1:1080"}
output_dir = "./recon_logs"

asyncio.run(recon(bot_token, proxy, output_dir))
```

---

## Notes

- This script **does not use** `offset` in `getUpdates`, so it may receive duplicate updates on restart.
- Use with caution in high-traffic bots; `getUpdates` is limited in scale.
- Ideal for bot development, auditing, or minimal monitoring.
- The script includes an `if __name__ == "__main__"` block, but it will raise an error unless called properly since `recon()` is `async`.

---
