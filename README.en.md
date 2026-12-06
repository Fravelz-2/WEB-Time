<p align="center">
  <a href="README.md">Español</a> · <a href="README.en.md">English</a>
</p>

<h1 align="center">WEB-Time</h1>

<p align="center">
  <img src="public/screenshot.png" alt="WEB-Time home with a countdown" width="800">
</p>

<p align="center">A personal clock: countdowns, Pomodoro, timers, and time zones.</p>

> [!WARNING]
> **Archived repository.** WEB-Time was merged into [`web-about-fravelz`](https://github.com/FraVelz/web-about-fravelz): the life-in-weeks grid lives in its "Life" section, and Pomodoro, timers, and time zones are under `/herramientas`. This repository is kept for reference only and no longer receives changes.

The site is at [web-time-cyan.vercel.app](https://web-time-cyan.vercel.app). Under the countdowns, Home shows life in weeks. Jarvis writes that signal and this site only reads it.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-Apache--2.0-blue" alt="Apache 2.0 license"></a>
  <a href="https://github.com/FraVelz/WEB-Time/actions/workflows/ci.yml"><img src="https://github.com/FraVelz/WEB-Time/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase,pnpm&theme=dark&perline=6">
      <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase,pnpm&theme=light&perline=6">
      <img alt="Next.js, React, TypeScript, Tailwind, Firebase, pnpm" src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase,pnpm&perline=6">
    </picture>
  </a>
</p>

## Features

- Countdowns, Pomodoro, timers, and the time in several zones.
- A life-in-weeks grid, from 19 May 2008.
- Apache-2.0 license. CI runs lint, Prettier, types, and build.

> [!NOTE]
> The grid still draws without Firebase. The status “Aún no hay señal” shows up when the variables are missing or there is no pulse yet.

## Tech stack

- **Next.js, React, and Tailwind** — the four screens.
- **Firebase** — reads `proofOfLife/fravelz` in the `fravelz-web-time` project.
- **pnpm** — install and scripts. The CI workflow uses pnpm 10 and Node 20.

## Quick start

```bash
cp .env.example .env.local
pnpm install
pnpm dev
```

> [!IMPORTANT]
> CI runs `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, and `pnpm build`. There is no test script.

## Usage

Home, Pomodoro, Timer, and Time are the four routes. The grid sits under the countdowns.

> [!TIP]
> `pnpm dev` is enough to see the clock. The four keys in `.env.example` are only needed to read the life signal.

When the signal exists, it confirms the current week and every week before it.

> [!CAUTION]
> Without a pulse, lived weeks are not confirmed at 100 %. This site does not write that signal. Jarvis does, with `/vivo`.

## Contributing

Repository by [FraVelz](https://github.com/FraVelz).

> [!WARNING]
> Do not commit `.env.local`. The tracked example is `.env.example`.

## License

Apache-2.0. The text is in [LICENSE](LICENSE).
