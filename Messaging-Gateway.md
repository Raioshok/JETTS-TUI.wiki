# Messaging gateway

Run the agent on your chat apps. Each chat gets its own session; slash commands work everywhere.

```bash
jettstui gateway setup        # pick platforms and enter credentials
jettstui gateway start        # run in the background
jettstui gateway run          # run in the foreground
jettstui gateway status | stop | restart
jettstui gateway install      # install as a system service
jettstui pairing list | approve <code> | revoke   # authorize users
```

## Platforms (29)

- Telegram
- Discord
- Slack
- WhatsApp (bridge)
- WhatsApp Business Cloud
- Signal
- Matrix
- Mattermost
- Microsoft Teams
- Google Chat
- Email (IMAP/SMTP)
- SMS
- iMessage (BlueBubbles)
- Home Assistant
- IRC
- LINE
- ntfy
- SimpleX
- DingTalk
- Feishu / Lark
- WeCom
- Weixin (WeChat)
- QQ Bot
- Yuanbao
- Photon
- Raft
- Microsoft Graph webhooks
- Generic webhooks
- OpenAI-compatible API server

Helpers: `jettstui whatsapp`, `jettstui whatsapp-cloud`, `jettstui slack manifest`. Channels can also be configured from the dashboard's **Channels** page.

<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/channels.png" alt="Channels page" width="100%">

## Behavior

- Messages sent while the agent works interrupt or queue (`/queue`, `/stop`).
- Approval prompts arrive as messages; answer with `/approve` or `/deny`.
- Background-process notifications: `display.background_process_notifications` = `all`, `result`, `error`, or `off`.
- Route chats to different [profiles](Profiles) with profile routing.
