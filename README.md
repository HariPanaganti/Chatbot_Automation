# Chatbot Automation

Two independent examples show how a chat message triggers code. Telegram uses explicit commands. Slack uses Hubot listeners that react to messages and events.

## Telegram

[TelegramBot.py](Telegram_bot/TelegramBot.py) registers Python command handlers. Try tracing `/hello` first to see how the bot sends a greeting to the current chat. The `/summary` and `/electronic` handlers call external APIs and send back global statistics or product data. The script also registers `/start` and `/youtube`.

### Run the Telegram bot

Use a fresh token from [BotFather](https://t.me/BotFather). Revoke any previously exposed token before starting. Install `requests` and a compatible version of `python-telegram-bot` that supports the older `Updater(..., use_context=True)` API.

From the repository root, use Bash to enter the token without displaying it or including it in shell history.

```bash
(
  read -rsp "Telegram bot token: " TELEGRAM_BOT_TOKEN
  echo
  export TELEGRAM_BOT_TOKEN
  python3 Telegram_bot/TelegramBot.py
)
```

For a hosted deployment, supply `TELEGRAM_BOT_TOKEN` through the host's secret settings. The script exits if the variable is missing or blank. [.env.example](.env.example) lists the variable name. The script does not automatically load a local `.env` file.

## Slack

- [Message handling](Slackbot/scripts/functions.js) shows how a greeting gets a reply and how a Kubernetes mention sends a message to the devops channel.
- [Away status](Slackbot/scripts/user-away.js) tracks short messages such as `brb` in memory.
- [Reactions](Slackbot/scripts/handle-reaction.js) shows how Hubot interprets reaction events.

Review the [Node dependencies](Slackbot/package.json) and Slack adapter before use. With a compatible setup, set `HUBOT_SLACK_TOKEN` in the local environment and run `./bin/hubot --adapter slack` from [Slackbot](Slackbot/).
