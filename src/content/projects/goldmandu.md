---
title: "GoldMandu (Gold and Silver Prices)"
description: "Tracks daily gold and silver prices in Kathmandu with automated scraping"
date: 2022-05-20
category: "Kotlin, scraping"
group: "Mobile"
link: "https://github.com/ChandanShakya/goldmandu"
client: "Public"
commits: 872
live:
  - label: "Live site"
    url: "https://goldmandu.chandanshakya.com.np"
---

A price board for daily gold and silver rates in Nepal, taken from the Federation of Nepal Gold and Silver Dealers' Association. Rates are shown per tola and per 10 grams on the Bikram Sambat calendar, with history charts and a calculator for grams, tola, aana, masha and ratti.

The site is Astro with Chart.js. A Python scraper runs on GitHub Actions, validates the rates, and commits them as JSON, which triggers a rebuild on Cloudflare Pages. It installs as a PWA and keeps the last prices available offline.
