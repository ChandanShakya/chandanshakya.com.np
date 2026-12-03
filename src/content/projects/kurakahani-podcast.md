---
title: Kurakahani Podcast Website
description: |-
  Converts Kurakahani YouTube videos to podcast RSS feed with website archiving
  Extraction, RSS Feed Generation, Website Hosting and Archiving
date: 2023-09-17
category: Jekyll, podcast, RSS
group: "Web Apps"
link: https://github.com/Kurakahani/kurakahani.github.io
live:
  - label: Live site
    url: https://kurakahani.github.io
client: Public
commits: 110
---

Automation that turns the Kurakahani podcast's YouTube videos into a proper podcast feed. A script checks the channel for new videos, extracts the audio, builds an RSS feed from the video metadata, and publishes a small website with all episodes.

Everything runs on GitHub Actions, and the generated site, audio and feed are archived to the Internet Archive's Wayback Machine. The site itself is Jekyll, hosted on GitHub Pages.
