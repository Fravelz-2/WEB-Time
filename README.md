<p align="center">
  <a href="README.md">Español</a> · <a href="README.en.md">English</a>
</p>

<h1 align="center">WEB-Time</h1>

<p align="center">
  <img src="public/screenshot.png" alt="Inicio de WEB-Time con una cuenta atrás" width="800">
</p>

<p align="center">Reloj personal: cuentas atrás, Pomodoro, temporizadores y zonas horarias.</p>

> [!WARNING]
> **Repositorio archivado.** WEB-Time se unificó con [`web-about-fravelz`](https://github.com/FraVelz/web-about-fravelz): la cuadrícula de vida en semanas vive en su sección «Vida» y Pomodoro, temporizador y hora están en `/herramientas`. Este repositorio queda solo como referencia y ya no recibe cambios.

El sitio está en [web-time-cyan.vercel.app](https://web-time-cyan.vercel.app). Bajo las cuentas atrás, Inicio muestra la vida en semanas. La señal de esa cuadrícula la escribe Jarvis y esta web solo la lee.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-Apache--2.0-blue" alt="Licencia Apache 2.0"></a>
  <a href="https://github.com/FraVelz/WEB-Time/actions/workflows/ci.yml"><img src="https://github.com/FraVelz/WEB-Time/actions/workflows/ci.yml/badge.svg" alt="Estado de CI"></a>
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

## Características

- Cuentas atrás, Pomodoro, temporizadores y hora en varias zonas.
- Cuadrícula de la vida en semanas, desde el 19 de mayo de 2008.
- Licencia Apache-2.0. CI de lint, Prettier, tipos y build.

> [!NOTE]
> La cuadrícula se dibuja igual sin Firebase. El estado «Aún no hay señal» aparece cuando faltan las variables o todavía no hay pulso.

## Tecnologías

- **Next.js, React y Tailwind** — las cuatro pantallas.
- **Firebase** — lee `proofOfLife/fravelz` del proyecto `fravelz-web-time`.
- **pnpm** — instalación y scripts. El workflow de CI usa pnpm 10 y Node 20.

## Inicio rápido

```bash
cp .env.example .env.local
pnpm install
pnpm dev
```

> [!IMPORTANT]
> CI corre `pnpm lint`, `pnpm format:check`, `pnpm typecheck` y `pnpm build`. No hay script de pruebas.

## Uso

Inicio, Pomodoro, Temporizador y Hora son las cuatro rutas. La cuadrícula vive debajo de las cuentas atrás.

> [!TIP]
> `pnpm dev` basta para ver el reloj. Las cuatro claves de `.env.example` solo hacen falta para leer la señal de vida.

La señal, cuando existe, confirma la semana en curso y las anteriores.

> [!CAUTION]
> Sin pulso, las semanas vividas no quedan confirmadas al 100 %. Esa escritura no sale de esta web: la hace Jarvis con `/vivo`.

## Contribuir

Repositorio de [FraVelz](https://github.com/FraVelz).

> [!WARNING]
> No subas `.env.local`. El ejemplo versionado es `.env.example`.

## Licencia

Apache-2.0. El texto está en [LICENSE](LICENSE).
