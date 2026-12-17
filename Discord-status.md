# Discord status

## What friends see

Turn on **Show the server in Discord** on the **Discord & streaming** page. While DayZ runs, your Discord profile shows:

- **Playing DayZ**, with the server name;
- the map, players online, and the in-game time of day;
- how long you've been playing;
- a small Vyshka mark and a **Vyshka for DayZ** button.

Nothing to set up: no bot, no account, no token. Vyshka talks to the Discord app on your PC directly.

**If the status doesn't show up**
- The Discord **desktop app** must be running (the browser version doesn't count). Vyshka says "Discord is not running" otherwise.
- In Discord: *User Settings → Activity Privacy* → turn on **Share your detected activities with others**.
- The status only shows while DayZ is running.
- [Streamer mode](#streamer-mode) replaces the server name with "DayZ" and hides the map.

## Messages to friends in a channel

Vyshka can post short messages to one Discord channel through a webhook. Messages go only to the channel you choose.

1. In Discord, open the channel's settings → **Integrations** → **Webhooks** → **New Webhook** → **Copy Webhook URL**.
2. Paste it into **Messages to friends in a channel**.
3. Press **Send a test**: "Vyshka is connected" should appear in the channel.

Pick which messages to send:
- **When I join a server**: once per session, with the server, players, map and time of day.
- **Server back up or a slot freed**: when Vyshka was waiting for a full or restarting server and you got in.
- **Low population on a server**: when a favourite drops below the threshold you set on its player chart.

Keep the webhook URL private: anyone who has it can post to that channel.

## Streamer mode

On the same page, **Hide server names and codes** turns server names into "Server 1", "Server 2"… in the Vyshka window, tray menu, notifications, in-game notebook and Discord status. Lock codes and stash coordinates become ••••. **Turn on automatically while streaming** switches it on while OBS, Streamlabs or XSplit is running.
