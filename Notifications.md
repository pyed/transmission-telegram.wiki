# Torrent Completion Notifications

`transmission-telegram` can automatically send a message to the master chat as soon as any torrent finishes downloading (reaches 100% / Seeding status).

---

## 1. Native RPC Polling Watcher (Default in v2.0)

In version 2.0, completion notifications work **out-of-the-box without any extra configuration**.

### How it works:
- The bot connects to Transmission's RPC endpoint and queries torrent states.
- When any downloading torrent transitions to `100%` or `StatusSeeding`, the bot automatically pushes a notification:
  ```text
  Completed: Ubuntu-22.04-desktop-amd64.iso
  ```
- **Advantages:**
  - Works across separate Docker containers, remote servers, Kubernetes pods, and seedboxes.
  - Zero shared volume or file access requirements.

---

## 2. Legacy Transmission Logfile Tailer (Optional)

If you prefer event-driven log monitoring via Transmission's local log file:

1. Configure `transmission-daemon` with the `--logfile` flag (e.g. `--logfile /var/log/transmission.log`).
2. Pass the log file path to `transmission-telegram` via the `-transmission-logfile` flag:
   ```bash
   transmission-telegram \
     -token="..." \
     -master="@YourUsername" \
     -transmission-logfile="/var/log/transmission.log"
   ```
