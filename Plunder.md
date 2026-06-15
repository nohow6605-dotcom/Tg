# Main Script (`main.py`)

This is the central orchestration script for PlunderGram. It manages configuration loading, sets up global variables, and runs either a CLI-based control loop or command-line specified actions.

---

## Table of Contents

- [Configuration & Globals](#configuration--globals)
- [Command Overview](#command-overview)
- [Function Documentation](#function-documentation)
  - [userInput](#userinput)
  - [callback](#callback)
  - [submerge](#submerge)
  - [sitrep](#sitrep)
  - [centralcommand](#centralcommand)
  - [main](#main)

---

## Configuration & Globals

- Loads from `config.ini`.
- Initializes output folder and global values such as `sourcechat`, `target`, `captain`, and proxy settings.
- Starts `tracemalloc` for debugging memory usage.

---

## Command Overview

Commands accepted in the interactive mode:

- `sos` → Display help.
- `sitrep` → List currently running tasks.
- `spyglass` → Check target viability.
- `recon` → Poll for updates from the bot.
- `boarding` → Collect new messages from target chat.
- `raid` → Retrieve historical messages from target chat.
- `submerge` → Stop all running tasks.
- `sink` → Stop a specific task.
- `kill` → Exit program.

---

## Function Documentation

### `userInput(prompt: str) -> str`

Handles asynchronous user input safely within the event loop.

### `callback(t, name)`

Handles task completion:
- Prints result or exception.
- Removes task from tracking dictionary.

### `submerge()`

Cancels all running tasks in the `tasks` dictionary.
- Skips tasks that are already completed.
- Reports cancellation and errors.

### `sitrep()`

Prints a list of currently running, named tasks such as:
- `Recon`
- `Spyglass`
- `Raid`
- `Boarding`

### `centralcommand(commandqueue)`

Main task dispatcher. Based on command input, starts or stops relevant async functions:
- Runs task-specific functions (`recon`, `spyglass`, etc.)
- Manages state with `tasks` dictionary.
- Validates user input for operations like `raid` and `boarding`.

### `main()`

The main entry point of the script:
- Uses `argparse` for optional CLI subcommands.
- Runs directly specified command (e.g., `Recon`, `Boarding`, `Raid`) if given.
- Otherwise, enters interactive loop to receive commands via prompt.
- Safely shuts down tasks on exit.

---

## Notes

- All output is saved to the directory specified in the config, defaulting to `TreasureChest/` if unspecified.
- Designed to support both script-style and interactive CLI usage.
