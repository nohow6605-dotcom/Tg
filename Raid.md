# PlunderGram (`Raid.py`)

The `Raid` module is responsible for retrieving messages from a specified Telegram chat based on a list of message IDs, saving the details of these messages and their senders into a structured JSON format, and managing potential flood wait errors during the retrieval process.

---

## Table of Contents

- [Purpose](#purpose)
- [Function Reference](#function-reference)
  - [savemess](#savemess)
  - [raidmess](#raidmess)
  - [raid](#raid)
- [Output Format](#output-format)
- [Example Usage](#example-usage)
- [Notes](#notes)

---

## Purpose

- Retrieve messages from a specified source chat based on a list of message IDs.
- Save the details of each message and its sender into a structured JSON file.
- Handle potential flood wait errors during message retrieval to ensure smooth operation.

---

## Function Reference

### `def savemess(message) -> dict`

Saves the details of a Telegram message and its sender into a structured dictionary format.

#### Arguments:
- `message`: An instance of a Telegram message object containing various attributes related to the message and its sender.

#### Returns:
- A dictionary containing the sender's information and the message details.

#### Behavior:
- Constructs a dictionary with the sender's relevant attributes if the message has a sender.
- Returns a structured dictionary with sender and message details.

---

### `async raidmess(client, sourcechat: int, message_ids: list, json_file: str, chunk_size: int) -> None`

An asynchronous function that retrieves messages from a specified source chat based on a list of message IDs and saves the retrieved messages to a JSON file.

#### Arguments:
- `client`: An instance of the Telegram client used to retrieve messages.
- `sourcechat`: An integer representing the chat ID from which messages will be retrieved.
- `message_ids`: A list of integers representing the message IDs to be retrieved.
- `json_file`: A string representing the path to the JSON file where the retrieved messages will be saved.
- `chunk_size`: An integer representing the number of message IDs to process in each chunk.

#### Returns:
- None

#### Behavior:
- Checks if the specified JSON file exists and loads existing messages if available.
- Retrieves messages in chunks, handling `FloodWaitError` as necessary.
- Saves the updated list of messages back to the specified JSON file.

---

### `async raid(captain: dict, target: str, sourcechat: int, startmess: int, maxmess: int, output_dir: str) -> None`

An asynchronous function that sets up a Telegram bot client to perform a raid operation by checking a range of message IDs in a specified source chat and saving the results to a JSON file.

#### Arguments:
- `captain`: A dictionary containing the credentials and configuration for the Telegram bot.
- `target`: A string representing the bot token for the Telegram bot.
- `sourcechat`: An integer representing the chat ID from which messages will be checked.
- `startmess`: An integer representing the starting message ID for the raid operation.
- `maxmess`: An integer representing the maximum message ID to check.
- `output_dir`: A string representing the directory where the output JSON file will be saved.

#### Returns:
- None

#### Behavior:
- Configures the bot client and proxy settings using the provided credentials.
- Constructs a filename for the JSON file based on the current date.
- Retrieves messages using the `raidmess` function and saves them to the specified JSON file.
- Disconnects the bot client after the operation is complete.

---

## Output Format

Saved to:
```
<output_dir>/_Raid_Messages.json
```

Each saved message entry will be structured as follows:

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
    "text": "Important message",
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

## Example Usage

```python
import asyncio
from PlunderGram.Raid import raid

captain = {
    "id": "123456",
    "hash": "abcdef1234567890abcdef1234567890",
    "type": "socks5",
    "host": "127.0.0.1",
    "port": 9050
}

bot_token = "123456:ABCdef-ghIJKLmnopQRS-TUVwxyz"
source_chat_id = -1001234567890
start_message_id = 1
max_message_id = 1000
output_directory = "./raid_logs"

asyncio.run(raid(captain, bot_token, source_chat_id, start_message_id, max_message_id, output_directory))

---

## Notes

- The bot must have access to the source chat.
- Flood wait errors are handled internally with delays to comply with Telegram API limits.
- The message ID range should be valid for the specified chat.
- Proxy configuration is optional and only required if your environment needs it.
- JSON output appends new data with each run; consider archiving old files as needed.
- Uses [Telethon](https://docs.telethon.dev/) for Telegram API interactions.

---
