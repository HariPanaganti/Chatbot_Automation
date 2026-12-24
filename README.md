# Chatbot Automation

Two independent examples show how a chat message triggers code. Telegram uses explicit commands. Slack uses Hubot listeners that react to messages and events.

## Telegram

[TelegramBot.py](Telegram_bot/TelegramBot.py) registers Python command handlers. Try tracing `/hello` first to see how the bot sends a greeting to the current chat. The `/summary` and `/electronic` handlers call external APIs and send back global statistics or product data. The script also registers `/start` and `/youtube`.

Before running the example, replace the embedded credential handling with a local secret or environment variable. Use a fresh token and keep it out of Git. Check compatibility with the older `Updater` and `Filters` interfaces and verify the external APIs are still available.

## Slack

- [Message handling](Slackbot/scripts/functions.js) shows how a greeting gets a reply and how a Kubernetes mention sends a message to the devops channel.
- [Away status](Slackbot/scripts/user-away.js) tracks short messages such as `brb` in memory.
- [Reactions](Slackbot/scripts/handle-reaction.js) shows how Hubot interprets reaction events.

Review the [Node dependencies](Slackbot/package.json) and Slack adapter before use. With a compatible setup, set `HUBOT_SLACK_TOKEN` in the local environment and run `./bin/hubot --adapter slack` from [Slackbot](Slackbot/).
