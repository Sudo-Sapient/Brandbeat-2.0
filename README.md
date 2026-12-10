# Brandbeat 2.0

A clickable prototype of Brandbeat 2.0, which turns a brand into a week of background music. It's for venue owners, such as cafés, restaurants, bars, shops, hotels, gyms and salons, who set up their music once. Their staff then run the player at the counter during opening hours. The owner describes the brand, checks each AI-drafted step, approves a weekly schedule of music and announcements, and plays it.

**This build is a mock.** AI responses are synthetic and use the same data shapes that real model output will. Music is generated placeholder audio, announcements use the browser's speech synthesis and all state is saved in `localStorage`. All brands, songs and scores shown are made-up demo content.

## Features

The app has an eight-step flow. The owner reviews each AI-drafted step, and can edit it or swap parts of it, before it feeds the next step.

1. **Brand.** Name, category, description and uploaded assets. Colours are taken from an uploaded logo or photo; this works for real and isn't mocked. The colours drive the app's tints and the player artwork.
2. **Customers.** Suggested customer groups, with ages, visit times and what they want. A "who's in the room" view animates when each group visits across the day, from 07:00 to 22:00.
3. **Brand map.** A brand map based on the Aaker model.
4. **Soundboard.** Energy, tempo, warmth, vocals, genres to use and genres to avoid.
5. **Vibe check.** Five sample songs for each part of the day (morning, midday, evening). Each song gives a plain-language reason it fits the brand. The owner can preview and swap songs, then approves each part of the day.
6. **Promos.** Spoken announcements, previewed with a choice of voices.
7. **Week.** The full weekly schedule, broken down by day and part of the day.
8. **Player.** A large-target player for a tablet or phone at the counter. Each word of an announcement lights up as the voice reads it.

Also:

- A landing page with a 3D record and turntable built with React Three Fiber.
- Page transitions use the View Transitions API, and layout changes are animated with GSAP Flip.
- Motion is reduced when the visitor's system asks for reduced motion.

## Tech stack

- [Next.js 15](https://nextjs.org/) (App Router), React 19, TypeScript
- Tailwind CSS 4
- [GSAP](https://gsap.com/) (including Flip) and `next-view-transitions`
- [React Three Fiber](https://r3f.docs.pmnd.rs/) and drei (Three.js), plus raw WebGL for the background
- [Rive](https://rive.app/) for the "thinking" animation
- Web Audio API (placeholder music) and Web Speech API (announcements)

## Project structure

```
src/
  app/
    page.tsx            Landing page
    setup/[step]/       Setup steps 1–6
    week/               Weekly schedule
    player/             Player
  components/
    steps.tsx           Setup step screens
    record.tsx          3D record and turntable (React Three Fiber)
    room.tsx            "Who's in the room" animation
    ui.tsx              Shell, navigation, Rive mark, Flip and WebGL helpers
  lib/
    ai.ts               Mock AI functions and song ranking/scheduling logic
    library.ts          Placeholder music library
    browser.ts          Logo colour extraction, placeholder audio, speech
    store.tsx           Project state, saved in localStorage
scripts/check.ts        Assertions for the song-matching logic
rive/thinking/          Rive source for the "thinking" animation
public/rive/            Compiled Rive file
```

## Getting started

### Prerequisites

- Node.js (a version supported by Next.js 15)
- npm

### Install and run

```bash
npm install
npm run dev
```

Open http://localhost:3000.

### Other scripts

| Command | What it does |
| --- | --- |
| `npm run build` | Production build |
| `npm run start` | Serves the production build |
| `npm run lint` | ESLint |
| `npm run check` | Runs `scripts/check.ts` (song scoring, ranking and scheduling checks) with `tsx` |

To start over, clear the site's `localStorage` in your browser.

## Environment variables

None. The prototype has no backend and makes no API calls.

## Deployment

Deployed on Vercel from the `main` branch.

## Contributing

See the [contributing guide](https://github.com/Sudo-Sapient/.github/blob/main/CONTRIBUTING.md).
