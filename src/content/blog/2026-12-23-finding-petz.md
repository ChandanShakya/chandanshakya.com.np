---
title: "Finding Petz, a Game I Had Been Thinking About for Years"
description: "I described a half-remembered pet game to Muse using voice, one small memory at a time. After several wrong guesses, one word — Petz — finally found it."
date: 2026-12-23
tags: ["gaming", "ai", "muse", "nostalgia"]
---

For years, I have been thinking about an old pet game I played around 2007. I could not remember its name. I only remembered small pieces of it.

Last night, I described those pieces to Muse using voice.

## What I remembered

- It had a pet shop and many animals
- There was an iguana, or some kind of lizard
- It had hamsters, a frog, a turtle, and a parrot
- There was a beauty contest with judges
- Dogs swam in pool lanes, and pressing a button repeatedly made them swim faster
- A hamster moved around inside a hamster ball, rolling on the floor
- The graphics were colourful and pixelated

Some memories were clear. Others were probably mixed with different games. That made finding it difficult.

## The wrong guesses

Muse searched and showed me screenshots of similar games. We checked games like Wauies, The Sims: Unleashed, My Pet Shop, Animal Breeder, and My Pet Store.

Some were close. My Pet Store had the shop, hamsters, parrots, and iguana. Animal Breeder had beauty contests and swimming. But neither game felt exactly right.

At one point, we thought I was remembering two different games and mixing them together. That turned out to be partly true.

## The word that solved it

Then I remembered one more thing and said:

> I think also see game Petz.

Muse checked **Petz by Gameloft**, a Java mobile game from 2007. It had dogs, cats, rabbits, hamsters, turtles, and parrots. You could buy animals and habitats from a shop, care for them at home, and enter them in swimming, obstacle, and climbing competitions.

Then Muse showed me the screenshots.

That was it. Exactly the game.

## Two games, mixed in memory

Later, we worked out where the iguana came from. That was **My Pet Store** by Digital Chocolate, another Java game from 2008. Its six animals were dogs, cats, parrots, monkeys, hamsters, and iguanas, and you ran a pet shop and sold happy pets to customers.

Petz was the house, garden, and stadium racing. My Pet Store was the shop and iguana. I had probably played both, and my memory merged them into one game.

## Why voice helped

I did not start with a perfect description. I remembered the game slowly, one detail at a time:

“No, the hamster moved around in the hamster ball.”

“Rolling on floor.”

“I think also see game Petz.”

Using voice made it easy to keep adding and correcting memories without typing everything. Muse searched, compared screenshots, ruled out wrong games, and kept going until the right one appeared.

## Playing it again

Petz was made for old Java phones, so it does not run directly on Android. But it runs in **J2ME Loader** using the original `.jar` file. The whole game is only 583 KB, and yes, it runs.

Muse even decompiled the JAR to check what is inside: 7 classes and 25,290 lines of Java, with sprites, text, and sounds packed into custom Gameloft asset files. That opened a new idea — porting it properly to web, Android, and Linux with mouse, keyboard, touch, and controller support, dynamic resolution, and very high FPS. That is a project for another day.

After years of only remembering pieces of this game, I finally have its name again: **Petz**.
