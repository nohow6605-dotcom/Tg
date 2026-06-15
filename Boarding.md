# Boarding (`Boarding.py`)

The `Boarding` module is responsible for connecting Telegram clients (user and bot), initiating communication between them, and forwarding messages from a source chat to a destination chat while logging detailed metadata to disk.

---

## Table of Contents

- [Purpose](#purpose)
- [Function Reference](#function-reference)
  - [contact](#contact)
  - [forward_messages](#forward_messages)
  - [boarding](#boarding)
- [Output Format](#output-format)
- [Example Usage](#example-usage)
- [Notes](#notes)

---

## Purpose

- Simulate user interaction with a bot using a user client (`/start`).
- Detect and forward new messages from a public or private source chat.
- Record forwarded message and sender metadata to a daily JSON file for traceability.

---

## Function Reference

### `async contact(ID: str, HASH: str, phone: str, prox: dict | str, bot_info: object) -> int`

Connects to Telegram as a user client, sends a `/start` message to the bot, and retrieves the user's chat ID.

#### Arguments:
- `ID`: API ID of the user account.
- `HASH`: API hash of the user account.
- `phone`: User’s phone number for authentication.
- `prox`: Proxy configuration (as a tuple or dict).
- `bot_info`: The bot user object (retrieved with `get_me()`).

#### Returns:
- `destchat`: The user’s Telegram ID (used as destination chat ID).

---

### `async forward_messages(client, sourcechat: int, destchat: int, json_file: str) -> None`

Listens for new messages in the `sourcechat`, forwards them to `destchat`, and logs message and sender metadata.

#### Arguments:
- `client`: An active `TelegramClient` instance.
- `sourcechat`: ID of the chat to listen to.
- `destchat`: ID of the destination chat to forward messages to.
- `json_file`: Path to a JSON file to save message logs.

#### Behavior:
- Uses `@client.on(events.NewMessage(...))` to handle new messages.
- Captures and stores:
  - Sender metadata (name, username, phone, bot status, etc.)
  - Message details (text, ID, media type, date, etc.)
- Appends structured data to a JSON file.
- Forwards the original message using `forward_messages`.

---

### `async boarding(captain: dict, target: str, sourcechat: int, output_dir: str) -> None`

The primary function that orchestrates:
1. Client authentication,
2. Bot interaction,
3. Message forwarding loop setup.

#### Arguments:
- `captain`: Dictionary with Telegram user credentials and proxy settings:
  ```python
  {
      "id": "123456",
      "hash": "abcdef123456",
      "phone": "+1234567890",
      "type": "socks5",  # or "http"
      "host": "127.0.0.1",
      "port": 9050
  }
  ```
- `target`: Bot token (string).
- `sourcechat`: Chat ID to listen to for messages.
- `output_dir`: Directory to store the JSON log file.

#### Behavior:
- Instantiates a bot client and user client using Telethon.
- Authenticates both.
- Retrieves bot info and initiates communication via `contact`.
- Begins forwarding messages using `forward_messages`.
- Logs metadata to `<output_dir>/YYYY-MM-DD_Boarding_Forwarded.json`.
- Handles and logs errors; ensures disconnection on exit.

---

## Output Format

Saved to:
```
<output_dir>/YYYY-MM-DD_Boarding_Forwarded.json
```

Each forwarded message appends metadata in this format:

```json
{
  "sender": {
    "id": 123456789,
    "first_name": "Alice",
    "last_name": "Doe",
    "username": "alice_d",
    "phone": null,
    "is_bot": false,
    "access_hash": 987654321,
    "is_verified": false,
    "is_restricted": false,
    "is_deleted": null,
    "is_scammer": null,
    "about": null
  },
  "message": {
    "id": 234,
    "text": "Important broadcast",
    "date": "2025-06-06 18:35:24",
    "is_media": false,
    "media_type": null,
    "reply_to": null,
    "is_edited": false,
    "edit_date": null,
    "views": 50,
    "forward_info": null
  }
}
```

---

## Example Usage

```python
import asyncio
from Boarding import boarding

captain = {
    "id": "123456",
    "hash": "abcdef1234567890abcdef1234567890",
    "phone": "+15555555555",
    "type": "socks5",
    "host": "127.0.0.1",
    "port": 9050
}

bot_token = "123456:ABCdef-ghIJKLmnopQRS-TUVwxyz"
source_chat_id = -1001234567890
output_dir = "./boarding_logs"

asyncio.run(boarding(captain, bot_token, source_chat_id, output_dir))
```

---

## Notes

- Ensure your bot and user accounts are both allowed in the source chat.
- May require approval to message the bot depending on bot privacy settings.
- Works best with public groups or channels unless explicitly granted access.
- All clients use [Telethon](https://docs.telethon.dev/) under the hood.

---
