# Spyglass (`Spyglass.py`)

This module provides asynchronous tooling for retrieving and logging detailed metadata about a Telegram bot, including webhook information and account identity. It is designed to assist with auditing, tracking, and storing bot metadata during deployment or development.

---

## Table of Contents

- [Purpose](#purpose)
- [Function Documentation](#function-documentation)
  - [get_webhook_info](#get_webhook_info)
  - [hookinfo](#hookinfo)
  - [spyglass](#spyglass)
- [Behavior Overview](#behavior-overview)
- [Output Format](#output-format)
- [Example Usage](#example-usage)
- [Notes](#notes)

---

## Purpose

- Query Telegram’s API to retrieve webhook configuration for a bot.
- Gather and store metadata about the bot such as ID, username, and webhook details.
- Save all results to a dated JSON log for later reference or analysis.

---

## Function Documentation

### `get_webhook_info(target: str, proxy: dict) -> dict`

Sends a `GET` request to Telegram's Bot API to retrieve webhook configuration details.

#### Arguments:
- `target`: Bot token (as a string).
- `proxy`: Dictionary with proxy settings if needed (`{'http': ..., 'https': ...}`).

#### Returns:
- A JSON dictionary from Telegram's API, typically:
  ```json
  {
    "ok": true,
    "result": {
      "url": "...",
      ...
    }
  }
  ```

---

### `hookinfo(target: str, proxy: dict) -> Optional[dict]`

Wrapper for `get_webhook_info`, filtering out results where no webhook is configured.

#### Returns:
- The full webhook information if a `url` is set.
- `None` otherwise, and prints a message.

---

### `async spyglass(captain: dict, target: str, proxy: tuple, output_dir: str) -> None`

Connects to Telegram using the bot token and credentials, retrieves bot identity and webhook info, and writes the combined output to a timestamped JSON file.

#### captain dictionary fields:
- `id`: API ID from [my.telegram.org](https://my.telegram.org).
- `hash`: API hash from Telegram.
- `type`: Proxy type, e.g., `socks5`.
- `host`: Proxy host.
- `port`: Proxy port.

#### Returns:
- None (writes to file)

---

## Behavior Overview

1. **Setup & Auth:**
   - Uses `Telethon` with a blank `StringSession` to authenticate using `captain` and `target`.

2. **Data Retrieval:**
   - Fetches identity with `get_me()`.
   - Fetches webhook data via `hookinfo()`.

3. **Storage:**
   - Checks if the output file (named like `2025-06-06_Spyglass_BotDetail.json`) already exists.
   - Loads it if available or starts a new list.
   - Appends new record:
     ```json
     {
       "bot_info": {...},
       "hook_info": {...}
     }
     ```

4. **Error Handling:**
   - Prints specific message for `BotMethodInvalidError`.
   - Catches and reports other exceptions.

5. **Cleanup:**
   - Properly disconnects the Telethon client.

---

## Output Format

Saved to:
```
<output_dir>/YYYY-MM-DD_Spyglass_BotDetail.json
```

Each entry is a combined object with `bot_info` and `hook_info`, appended to a list.

---

## Example Usage

```python
import asyncio
from Spyglass import spyglass

captain = {
    "id": 123456,
    "hash": "abcd1234efgh5678ijkl9012mnop3456",
    "type": "socks5",
    "host": "127.0.0.1",
    "port": 1080
}

target = "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
proxy = {"https": "socks5://127.0.0.1:1080"}
output_dir = "./logs"

asyncio.run(spyglass(captain, target, proxy, output_dir))
```

---

## Notes

- `Telethon` must be installed and configured correctly.
- Requires working bot token and API credentials.
- Output files are always UTF-8 encoded and pretty-printed.
- Consider rotating or pruning log files for long-term usage.
