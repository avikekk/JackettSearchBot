# Jackett Bot

A Telegram bot that searches your Jackett indexers and shows the releases in the chat, a page at
a time.

You can search by name, by IMDb ID or by pasting an IMDb link. Flags narrow the search to one
tracker, and new trackers can be added in a single file.

## What you need

- Go 1.26 or newer
- Telegram API ID and API hash from https://my.telegram.org/apps
- A bot token from BotFather
- Jackett, running and reachable from the machine that runs the bot

## Setup

Copy the example file and fill it in:

```bash
cp .env.example .env
```

```env
TELEGRAM_API_ID=123456
TELEGRAM_API_HASH=your_api_hash_here
TELEGRAM_BOT_TOKEN=your_bot_token_here
OWNER_ID=123456789
AUTHORIZED_CHAT_IDS=-1001234567890

JACKETT_URL=http://localhost:9117
JACKETT_API_KEY=your_jackett_api_key_here
```

- These are required: `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_BOT_TOKEN`, `OWNER_ID`
  and `JACKETT_API_KEY`. Everything else has a default. `.env.example` lists every setting.
- `AUTHORIZED_CHAT_IDS` is optional. It is a comma-separated list of user or group IDs that may
  use the bot. Group IDs look like `-1001234567890`.
- `SEARCH_RESULTS_PER_PAGE` (default `10`) is how many releases one page shows.
- `SEARCH_REDACT_SECONDS` (default `300`) is how long results stay in the chat. `0` keeps them
  until someone presses `CLOSE`.
- `DATABASE_PATH` (default `jackettbot.db`) stores users added with `/auth`. They are kept after
  a restart.
- Logs are written to the console and to `logs/jackettbot.log`. The log file starts fresh on
  each run.

## Run

```bash
./start.sh
```

This builds `bin/jackettbot` and runs it. Press Ctrl+C to stop.

To build and run it yourself:

```bash
go build -o bin/jackettbot ./cmd/jackettbot
./bin/jackettbot
```

The bot logs in with its token on every start. It does not save a session file. If a setting is
missing or wrong, it stops with a `Configuration error:` line that names it.

## Commands

| Command | What it does |
|---|---|
| `/start`, `/help` | Show the list of commands |
| `/r <query> [flags]` | Search Jackett. The query can be text, an IMDb ID like `tt0133093`, or an IMDb link |
| `/server` | Show the server's uptime, disk, CPU and RAM |
| `/logs` | Owner only. Send the current log file |
| `/auth [id]`, `/unauth [id]` | Owner only. Allow or remove a user or chat |
| `/unauthall` | Owner only. Remove everyone added with `/auth` |

Flags can go anywhere in `/r`:

- `--ptp`: PassThePopcorn only.
- `--btn`: BroadcasTheNet only.
- `--gp`: Golden Popcorn releases only. Needs `--ptp`.

Without `--ptp` or `--btn`, every indexer is searched. With both, both are searched.

- Results show 1080p first, then 2160p, smallest first within each.
- Only the person who searched can change pages or close the results, and only in the chat
  where they searched.
- `/auth` and `/unauth` work on the user you reply to, an ID you type, or the current chat.

To set the `/` command menu, send `/setcommands` to [@BotFather](https://t.me/BotFather) and
paste:

```text
help - Show the bot commands
r - [query] search releases. Flags: --ptp, --btn, --gp
server - System stats
logs - Bot log file (admin only)
auth - [id] authorize a user or chat (admin only)
unauth - [id] remove authorization (admin only)
unauthall - remove every /auth grant (admin only)
```

## Who can use the bot

- The owner (`OWNER_ID`).
- Any user or chat in `AUTHORIZED_CHAT_IDS`.
- Any user or chat the owner adds with `/auth`.

Everyone else gets `Unauthorized`. Someone can be allowed in more than one way, so removing one
of them may not lock them out. IDs in `.env` cannot be removed with `/unauth` or `/unauthall`;
edit `.env` instead.

## Adding an indexer

Copy `internal/jackett/ptp.go` and change the details: the Jackett ID, the `/r` flag, a short
label for the results header, the tracker's full name, and its place in the `/help` list.

```go
var HDB = registerIndexer(&Indexer{
	ID:    "hdbits",
	Flag:  "--hdb",
	Label: "HDB",
	Name:  "HDBits",
	Order: 3,
})
```

Nothing else needs editing. The flag, the `/help` text, the results header and the search all
read from this list.

If a tracker has its own quirks, the same file can also hold:

- `SplitTitle`, for a tracker that adds extra text to release names, the way PTP adds
  `[1080p / Blu-ray / ...]`. Only that tracker's releases go through it.
- `registerFilter`, for a flag that only makes sense for this tracker, like `--gp`. Set its
  `Indexer` field and the flag is refused unless that tracker was searched too.

## Tests

```bash
go test ./...
```

## Project layout

- `cmd/jackettbot/main.go`: starts the bot, sets up logging, handles Ctrl+C.
- `internal/config`: reads and checks `.env`.
- `internal/bot/bot.go`: Telegram setup, command routing, access checks, help text.
- `internal/bot/search.go`: `/r`, result pages and redaction.
- `internal/bot/admin.go`, `stats.go`: `/logs`, `/auth`, `/unauth`, `/unauthall`, `/server`.
- `internal/jackett/jackett.go`: Jackett search and result parsing.
- `internal/jackett/indexer.go`: the list of indexers and flags.
- `internal/jackett/ptp.go`, `btn.go`: one file per tracker.
- `internal/store`: SQLite storage for access.
