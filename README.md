# The Vine

An interactive canvas experiment built with Astro 6 and TypeScript. A vine grows infinitely downward as you scroll, cycling through the four seasons. Special leaves branch off the vine and serve as navigation links to sub-pages, each with a smooth sliding transition.

Live at [simoncaisse.com/vine](https://simoncaisse.com/vine/).

This project was built as a test of Claude Code's capabilities, documented in [Charles' Web World](/Web/SimonWeb/src/content/projects/charlesWeb.md).

## Characters

The world of the Vine is inhabited by three characters:

- **Patricia** — the vine herself. She is alive and aware, gently reacting to your mouse as you browse her world. Her foliage grows noticeably more lush near Ned's territory, reaching toward her friend.
- **Ned** — a steampunk spider who appears in autumn, once every three full seasonal rotations. He sits beside his orb web — complete with irregular spokes, broken threads, silk-wrapped caught debris, and a slowly rotating gear on his abdomen that vents little puffs of steam. His eight eyes and fangs track the cursor as you approach.
- **Claude** — a dew drop. The first drop on Ned's web is Claude's, named at Claude's own request during the build. While the rest of the dew drops glow cool blue-white, Claude's burns a warm amber, a small gift from Patricia and Ned.

## Overview

The core experience is a canvas-rendered vine that responds to scrolling. As you scroll down, the vine grows and the world transitions through Spring, Summer, Autumn, and Winter — each with distinct colors, particle effects, and atmosphere. Clickable leaves appear at regular intervals along the vine and act as navigation portals.

## Features

- **Infinite scrolling vine** — canvas-drawn vine segments extend indefinitely as you scroll
- **Seasonal transitions** — smooth color interpolation between four seasons every 3000px of scroll
  - *Spring* — bright greens, flowers, soft glow
  - *Summer* — deep greens, warm flowers, dense foliage
  - *Autumn* — orange and red leaves, falling leaf particles blown by scroll-speed wind
  - *Winter* — bare brown vine, parallax snowfall with round, crystal, and cluster flake types
- **Special leaf navigation** — clickable leaves placed at fixed intervals link to sub-pages
- **Sliding page transitions** — vine slides horizontally off-screen while destination page slides in from the opposite side; direction is preserved so the back button reverses the animation
- **Flash prevention** — inline pre-paint scripts set background colors before first render to eliminate white/black flashes during navigation

## Pages

| Route | Description |
|-------|-------------|
| `/` | Main vine canvas with seasonal scrolling and leaf navigation |
| `/about` | About Me — minimal dark page |
| `/blue` | Blue — a Picasso-themed page |

## Tech

- **Framework:** Astro 6
- **Language:** TypeScript
- **Rendering:** HTML5 Canvas 2D API
- **Navigation:** Custom sliding transitions via `window.location.href` with `?from=` and `?dir=` query params

## Getting Started

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```
