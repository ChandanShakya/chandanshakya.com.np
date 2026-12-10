---
title: "Stardew Farm Planner"
description: "Stardew Valley 1.6 farm planner that reads your save and builds an optimized layout with watering, Junimo and scarecrow coverage."
date: 2026-10-24
category: "TypeScript, Astro"
group: "Web Apps"
link: "https://github.com/ChandanShakya/stardew-farm-planner"
client: "Public"
commits: 4
live:
  - label: "Live site"
    url: "https://stardew.chandanshakya.com.np"
---

A farm planner for Stardew Valley 1.6. Load your save file and it shows your real farm, then computes an optimized layout where every crop is watered, inside Junimo range and protected from crows — and lists what you still need to build it.

It covers all 8 farm types plus Ginger Island and the Greenhouse, runs the optimizer in a Web Worker, and gives you a step-by-step move plan with exact coordinates. Your save is parsed in the browser and never uploaded. Built with Astro as a static site.
