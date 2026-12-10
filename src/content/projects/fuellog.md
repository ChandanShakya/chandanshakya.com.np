---
title: "FuelLog"
description: "Android fuel logging app tracking refills and predicting next refill needs."
date: 2026-07-17
category: "Kotlin, Android"
group: "Mobile"
link: "https://github.com/ChandanShakya/FuelLog"
client: "Public"
commits: 139
live:
  - label: "Live site"
    url: "https://fuellog.chandanshakya.com.np"
---

An Android app for tracking fuel. You log fill-ups with odometer, volume and cost, and it works out your mileage, learns your tank size from full-tank fills, and predicts when you will need fuel next — remaining distance and an estimated date.

It handles multiple vehicles, per-pump comparisons, EV charging in kWh, and unit conversion between km/miles and liters/gallons. Data backs up to JSON and exports to CSV. Built with Kotlin and Jetpack Compose, with Room for storage. The APK is about 1.2 MB.
