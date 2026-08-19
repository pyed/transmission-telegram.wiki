# Command Reference

All commands can be sent as `/command` or `command`. When interacting with the bot in group chats, you can also use `/command@BotName`.

---

## Torrent Listing & Monitoring

| Command | Aliases | Description & Usage |
|---|---|---|
| `/list [query]` | `/li`, `/ls` | Lists all torrents. If an optional `[query]` is passed, filters torrents whose trackers match the query substring. |
| `/head [n]` | `/he` | Lists the first *n* torrents (default: 5) and monitors their live speeds in real-time. |
| `/tail [n]` | `/ta` | Lists the last *n* torrents (default: 5) and monitors their live speeds in real-time. |
| `/active` | `/ac` | Lists torrents that are actively uploading or downloading. |
| `/downs` | `/dg` | Lists torrents currently downloading or queued to download. |
| `/seeding` | `/sd` | Lists torrents currently seeding or queued to seed. |
| `/paused` | `/pa` | Lists all paused torrents. |
| `/checking` | `/ch` | Lists torrents currently verifying checksums. |
| `/errors` | `/er` | Lists torrents with error states along with the detailed error string. |
| `/latest [n]` | `/la` | Lists the *n* most recently added torrents (default: 5). |
| `/search <query>` | `/se` | Searches and lists torrents matching `<query>` in their title. |
| `/info <id...>` | `/in` | Shows full details for one or more torrent IDs, including ETA, size, ratio, visual progress bar, and interactive action buttons (`[ ⏸ Pause ]`, `[ ▶ Resume ]`, `[ 🗑 Delete ]`). |

---

## Adding & Managing Torrents

| Command | Aliases | Description & Usage |
|---|---|---|
| `/add <url/magnet>` | `/ad` | Adds a torrent from an HTTP/HTTPS `.torrent` URL or Magnet link. You can also paste a raw `magnet:?xt=...` link directly into chat or upload a `.torrent` file attachment. |
| `/stop <id...\|all>` | `/sp` | Stops/pauses specific torrent IDs or `all` torrents. |
| `/start <id...\|all>` | `/st` | Starts/resumes specific torrent IDs or `all` torrents. |
| `/check <id...\|all>` | `/ck` | Triggers checksum verification for specific IDs or `all`. |
| `/del <id...>` | `/rm` | Removes the specified torrents from Transmission (retains downloaded files on disk). |
| `/deldata <id...>` | — | Removes the specified torrents from Transmission **and permanently deletes their downloaded files from disk**. |
| `/reannounce <id...\|all>` | `/ra` | Forces an immediate tracker re-announce for specified torrent IDs or `all`. |

---

## Daemon Settings & Diagnostics

| Command | Aliases | Description & Usage |
|---|---|---|
| `/turtle [on\|off]` | `/alt`, `/tu` | Toggles or sets Transmission's alternative speed limits ("Turtle Mode"). |
| `/free [path]` | `/space`, `/disk` | Displays available and total disk space on the download volume (or specified path). |
| `/speed` | `/ss` | Displays current global download and upload throughput. |
| `/stats` | `/sa` | Displays Transmission cumulative stats (downloaded/uploaded bytes, active time, session count). |
| `/count` | `/co` | Shows torrent counts grouped by status (Downloading, Seeding, Paused, Checking). |
| `/downlimit <KB/s>` | `/dl` | Sets the global download speed limit in kilobytes per second. |
| `/uplimit <KB/s>` | `/ul` | Sets the global upload speed limit in kilobytes per second. |
| `/downloaddir <path>` | `/dd` | Sets the global default download directory. |
| `/sort <method>` | `/so` | Changes default sorting for listing commands. Options: `id`, `name`, `age`, `size`, `progress`, `downspeed`, `upspeed`, `download`, `upload`, `ratio`. Prefix with `rev` (e.g. `/sort rev size`) for descending order. |
| `/trackers` | `/tr` | Lists all trackers currently in use and the number of torrents assigned to each. |
| `/help` | — | Shows the bot help documentation. |
| `/version` | `/ver` | Displays Transmission daemon and `transmission-telegram` version. |
