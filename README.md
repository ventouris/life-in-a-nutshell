# Life in a Nutshell

A single-page web app that visualizes your entire life as a grid of dots — one dot per month — and breaks down how much of your remaining time is truly free.

Live at: https://ventouris.github.io/life-in-a-nutshell/

## What it does

Enter your age, expected lifespan, and daily time allocations (sleep, work, chores, mindless scrolling). The app renders your life as a dot grid where each dot represents one month, color-coded by how that time is spent:

- **Dark** — months already lived
- **Slate** — asleep
- **Purple** — working
- **Light purple** — chores & errands
- **Dark purple** — mindless scrolling
- **Gold** — genuinely free time

The current month pulses so you always know exactly where you are.

## Features

- **Interactive sliders** — adjust lifespan, age, and daily hours; the grid updates instantly
- **What-if toggles** — see how much free time you'd gain by cutting scrolling, working less, or sleeping one hour less per night
- **Daily breakdown bar** — shows how your average 24 hours splits across categories
- **Reality check panel** — calculates concrete numbers: hours left with your parents, summers remaining, weekends left, books you'll read, time with your kids before they leave home, and more
- **Stoic quotes** — a quote matched to how much of your life is already behind you
- **Export as image** — saves the dot grid as a PNG you can share
- **Copy summary** — copies a plain-text version of your stats to the clipboard

## Stack

Pure HTML, CSS, and vanilla JavaScript — no build step, no dependencies. The canvas export uses the browser's built-in `Canvas` API.

Deployed automatically to GitHub Pages on every push to `main`.

## Running locally

Open `index.html` directly in a browser. No server required.
