---
title: "Chow Bot"
description: "Telegram bot sending reminders for college lab classes via Telegram Bot API."
date: 2023-04-10
category: "Python, Telegram Bot"
group: "Tools & CLI"
featured: true
link: "https://github.com/ChandanShakya/ChowBot"
client: "Public"
commits: 29
---

A small Python bot that sends reminders for college lab classes to a Telegram chat. It uses the python-telegram-bot library and reads the bot token and chat ID from environment variables.

It runs on a schedule through GitHub Actions — the workflow fires on weekday mornings, Nepal time, and posts the reminder. No server needed.
