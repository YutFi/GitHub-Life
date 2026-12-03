
<div align="center">

<img src="docs/assets/banner.png" alt="LifeVerse: Your Life. Your Decisions. Your Consequences. The main menu, a character's life dashboard and a life event, shown on phone screens." width="100%" />

<br />

# LifeVerse

**Your Life. Your Decisions. Your Consequences.**
A complete life-simulation game that runs entirely in your browser. Be born, grow up, study, work, fall in love, build (or lose) a fortune, raise a family, and pass your legacy to the next generation. Every year is one tap, and every choice echoes.

<br />

[![Play it](https://img.shields.io/badge/Play_in_your_browser-7c5cff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yutfi.github.io/GitHub-Life/)
[![Installable PWA](https://img.shields.io/badge/Installable-PWA-22a6d4?style=for-the-badge&logo=pwa&logoColor=white)](#features)
[![No account](https://img.shields.io/badge/No_account-No_tracking-22c55e?style=for-the-badge)](#features)

![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443e38?style=flat-square)
![Vitest](https://img.shields.io/badge/Vitest-6e9f18?style=flat-square&logo=vitest&logoColor=white)

[Features](#features) · [How it works](#how-it-works) · [Play](#play) · [Install](#install) · [Project structure](#project-structure) · [Adding content](#adding-content) · [Known limits](#known-limits)

<sub>No account, no backend, no tracking. Saves live in your browser's local storage.</sub>

</div>

<br />

## Features

| | |
| --- | --- |
| 🧬 **Character creation** | Name, gender, country and city (14 countries with real wage, price, tax, healthcare and life-expectancy differences), birth year 1940 to 2026, family wealth tier, household type, random personality traits and rolled stats, difficulty and save slot. |
| ⏳ **Aging engine** | Yearly progression through baby, child, teen, young adult, adult and senior, with age-appropriate activities, health decline and mortality that depends on country, health, conditions and luck. |
| 🎓 **Education** | Kindergarten through doctorate, grades and effort, admission chances, scholarships, student loans, dropping out and returning. |
| 💼 **Careers** | 50+ careers with qualifications, interviews, promotions, reviews, raises, layoffs, firings, retirement and pensions, plus founding and selling your own business. |
| 🧑‍🎓 **Students and work** | University and college students cannot hold full-time jobs. They can work part-time, freelance, take student-only roles (campus job, research assistant, internship) or build a creator career. A full-time job is cut to part-time hours when you enrol and restored when you graduate or drop out. |
| 🌳 **Career tree and creator economy** | A career tree with ten paths (creator, freelance, student, tech, business, health, public service, engineering, trades, arts) shows how jobs connect from entry level to the top. Creators (content creator, streamer, YouTuber, podcaster) grow an audience through posting, collabs, gear and ads, with viral hits, algorithm slumps, scandals, brand deals and burnout. |
| ⚖️ **Crime and prison** | Crimes lead to arrest, a court case (plead guilty, legal aid, hire a lawyer or defend yourself) and a sentence: caution, community service, probation, fine, drug rehab, juvenile detention or prison. Facilities follow each country, and inside you can work, study, exercise, get counselling, make friends or join a gang, appeal and apply for parole. Release brings a criminal record, reentry events and a harder job market. |
| 💰 **Finance** | Cash, savings, tax brackets, loans, credit card and credit score, index funds, stocks, bonds and crypto, retirement fund, renting, buying and renting out property, vehicles, lifestyle, charity, lottery, bankruptcy, inflation and recessions. |
| ❤️ **Relationships** | Friends, family, romance with compatibility, marriage (with prenups), divorce, children (natural or adopted), trust and closeness that evolve over time. |
| 👨‍👩‍👧 **Children's love lives** | Grown-up children start dating and eventually ask for your blessing. Bless them, pay for the wedding, ask them to wait, quietly investigate the partner, or forbid it, and live with the consequences. The partner's real character is hidden unless you are perceptive or investigate. Your heir inherits their actual spouse. |
| 🎲 **Events** | 350+ event templates (everyday money, housing, work and family-care situations) with multiple choices, random outcomes and long-term consequences. Follow-ups, cooldowns and a no-repeat system keep every life fresh. |
| 🏛️ **Generations** | Death summary with legacy score, estate settlement (debts, inheritance tax, charity, heirs), continue as one of your children, dynasty history and a family tree. |
| 🏆 **Achievements** | 50+ achievements that unlock automatically across every life you play. |
| 📲 **Installable app** | Works as a PWA: add it to your home screen and it opens full screen with its own icon, a splash screen and offline play. Android and desktop Chrome or Edge show an Install button (main menu and Settings). On iPhone use Share, then Add to Home Screen. |
| 🔊 **Sound** | Synthesised sound effects (no audio files) and an opening jingle. Switch sound off or change the volume in Settings. |
| 💾 **Saves** | Autosave, 5 slots, JSON export and import (file or paste), automatic backup recovery for corrupted saves, full reset. |
| ⚙️ **Settings** | Dark, light or system theme, reduce motion, autosave, confirmations, default difficulty and live balance tuning (mortality, income, expenses, event rate, market volatility). |

Money is stored internally in USD and shown in your country's currency, so a salary in Nigeria, Japan or Switzerland feels right for the place and the era.

## How it works

```mermaid
flowchart LR
  A["Screens<br/>menu, dashboard, actions,<br/>journal, stats, family"] --> B["Zustand store<br/>clone the state"]
  B --> C["Engine action<br/>pure TypeScript, seedable RNG"]
  C --> D["Commit<br/>snapshot, achievements"]
  D --> E[("Browser storage<br/>5 slots, autosave, backups")]
  D --> A
  C --- F["Data templates<br/>events, careers, countries"]
```

1. The UI calls an engine function on a **clone** of the game state and commits the result, so a failed action can never leave a half-applied state.
2. The engine never touches the DOM. All randomness goes through a seedable RNG, which makes whole lives reproducible in tests.
3. Balance numbers live in `config.ts` and in the player-adjustable `tuning` multipliers, not scattered through the code.
4. Content is data-driven: events, careers, countries, traits and achievements are templates the engine reads.

## Play

**Play it: <https://yutfi.github.io/GitHub-Life/>.** Press **New Life**, build a character (or press **Random**) and press **Begin life**. Each **Age up** moves one year forward. Use **Actions** to spend your energy, answer events when they appear, and check **Journal**, **Stats** and **Family** along the way.

## Install

Requires Node 20 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # engine and content tests
npm run build      # type-checks, then builds to dist/
npm run preview    # serve the production build
```

### Deploy to GitHub Pages

The workflow in `.github/workflows/deploy.yml` tests, builds and deploys on every push to `main`.

1. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions** (once).
2. Push to `main`. The site appears at `https://<user>.github.io/<repo>/`.

The app uses a relative Vite `base` (`./`) together with `HashRouter`, so it works from any sub-path or custom domain without extra configuration, and deep links survive a refresh.

## Project structure

```text
src/
├── engine/            # Pure TypeScript game logic: no React, fully testable headlessly
│   ├── config.ts      #   All balance numbers (BALANCE) and default tuning multipliers
│   ├── types.ts       #   Shared data model (GameState, Character, Person ...)
│   ├── aging.ts       #   ageUp(): the yearly pipeline
│   ├── events.ts      #   Event engine: eligibility, weighting, effects DSL, resolution
│   ├── family.ts      #   Death, estate, heirs, continuing as a child, family tree
│   ├── save.ts        #   Slots, backups, migration and validation, import and export
│   ├── sim.ts         #   Bot player used by the tests to simulate whole lives
│   └── data/          #   Countries, names, traits, careers, degrees and event templates
├── store/useGame.ts   # Zustand store: clone, run engine action, commit
├── components/        # Cards, modals, stat bars, charts, avatar, toasts, shell
└── screens/           # Menu, new life wizard, dashboard, actions, journal, stats, family, death, saves, settings
```

## Adding content

Everything is data-driven. You can register new content without touching the engine:

```ts
import { registerContent } from './engine/game';
import { ev, ch, o } from './engine/kit';

registerContent({
  events: [
    ev('found_a_cat', 'life', [6, 90], '🐈', 'A Stray Cat', 'A scruffy cat follows you home.', [
      ch('Adopt it', [o('You have a new best friend.', { happiness: 6, money: -60 })]),
      ch('Walk on by', [o('You carry on with your day.')]),
    ]),
  ],
});
```

`registerContent` also accepts `activities` and `achievements`. See `src/engine/data/events/` for hundreds of examples, including conditions (`when`), weighted outcomes, scheduled follow-ups and relationship effects.

### Testing

`npm test` validates every event template (unique ids, valid choices and age ranges), then checks the student work rules, the career tree, creator audience limits and the crime-to-release flow. It also simulates dozens of full lives and multi-generation dynasties with a bot player, asserting that no value ever becomes `NaN`, that characters die at plausible ages, and that saves round-trip losslessly.

## Known limits

- LifeVerse is an original game inspired by the genre of life simulators. All names, characters and content are fictional.
- Economic figures are stylised for gameplay, not financial advice.
- The justice systems and facilities are game approximations of each country's real arrangements, not legal information.
- Saves live in your browser's local storage, so clearing site data removes them. Use the JSON export to keep a copy.

<div align="center">

<br />

**LifeVerse** · Your life. Your decisions. Your consequences.

</div>
