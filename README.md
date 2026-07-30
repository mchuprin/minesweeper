<h1 align="center">Minesweeper</h1>

<p align="center">
  Classic Minesweeper game built with React 19, Zustand 5, and Feature-Sliced Design
</p>

<p align="center">
  <a href="https://mchuprin.github.io/minesweeper/">Live Demo</a> ·
  <a href="#-getting-started">Getting Started</a> ·
  <a href="#-architecture">Architecture</a>
</p>

---

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | React 19 |
| Language | TypeScript 6 |
| Bundler | Vite 8 |
| State Management | Zustand 5 (with `persist` → localStorage) |
| Routing | react-router 7 (HashRouter) |
| Styling | SCSS Modules |
| Linting | ESLint + Prettier |

## Features

- **3 Difficulty Levels** — Small (9×9, 10 mines), Medium (16×16, 40 mines), Large (16×30, 99 mines)
- **First-Click Safety** — field is generated after the first click; clicked tile and its neighbors are never mines
- **Flood-Fill** — clicking an empty tile reveals all connected empty tiles recursively
- **Chord Mechanic** — double-click a revealed number to reveal all unflagged neighbors when flags match the number
- **Timer** — counts up 0–999 seconds, starts on first click, pauses on tab blur, stops on win/loss
- **Win/Loss Detection** — win when all non-mine tiles revealed; lose on mine click or wrong chord
- **Leaderboard** — best time and win rate per difficulty, persisted in localStorage
- **FSD Architecture** — strict Feature-Sliced Design layer separation
- **Responsive Design** — adaptive tile sizes for different screen widths

## How to Play

| Action | Description |
|--------|-------------|
| **Left click** | Reveal tile (SHOW mode) |
| **Right click** | Toggle flag (FLAG mode) |
| **Double-click number** | Chord — reveal neighbors if flags == number |
| **R** | Reset game |
| **Space** | Toggle mode (SHOW ↔ FLAG) |

## Getting Started

```bash
# Clone the repository
git clone git@github.com:mchuprin/minesweeper.git
cd minesweeper

# Install dependencies
pnpm install

# Start dev server
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start dev server |
| `pnpm build` | Production build (`tsc -b && vite build`) |
| `pnpm lint` | ESLint with autofix |

## Project Structure

```
src/
├── app/                  # App layer: router, global styles, providers
├── pages/                # Pages layer: MainPage, GamePage, LeaderboardPage
├── widgets/              # UI blocks: GameWidget, MenuWidget
├── features/             # User-facing logic: game store, field generation, timer
├── entities/             # Domain entities: tile, mine, flag
└── shared/               # Reusable: hooks, store, constants, types, UI components, lib
```

## Architecture

The project follows **Feature-Sliced Design** — an architectural methodology for frontend projects.

| Layer | Purpose |
|-------|---------|
| `app` | App-level setup: router, global styles |
| `pages` | Page components mapped to routes |
| `widgets` | Large UI blocks composing the page (game board, header, menu) |
| `features` | User interactions and game logic (field generation, timer, store) |
| `entities` | Business domain entities (tile, mine, flag) |
| `shared` | Cross-cutting: reusable components, utilities, config, types, constants |

## Linting & Formatting

```bash
pnpm lint        # ESLint with autofix
```

Prettier config: tabs, single quotes.

## Author

**Maksim Chuprin** — Frontend Developer

- Telegram: [@maks_chuprin](https://t.me/maks_chuprin)
- Email: chuprin.web.dev@gmail.com
- GitHub: [mchuprin](https://github.com/mchuprin)

---

## О проекте (RU)

**Minesweeper** — классический Сапёр, построенный на React 19, Zustand 5 и Feature-Sliced Design.

Три уровня сложности (9×9, 16×16, 16×30), первая клик-безопасность, flood-fill, chord-механика, таймер с паузой при переключении вкладки, определение победы/поражения и таблица лидеров с лучшими временами.

**Стек:** React 19, TypeScript 6, Vite 8, Zustand 5, react-router 7, SCSS Modules

## Planned Features

- [ ] Скриншот/GIF для README
- [ ] Звуки (открытие, флаг, взрыв, победа)
- [ ] Анимации tile reveal
- [ ] Custom skin / тема оформления
- [ ] Турнирный режим (таймер + рейтинг)
- [ ] Адаптив под мобилку

- [x] Таблица лидеров с лучшими временами
- [x] Определение победы/поражения
- [x] Таймер с паузой при blur
- [x] Chord-механика (двойной клик по числу)
- [x] Flood-fill для пустых клеток
- [x] Первый клик безопасен (поле генерируется после клика)
- [x] Три уровня сложности (small / medium / large)
- [x] Переключение режимов (SHOW ↔ FLAG)
- [x] Горячие клавиши (R = сброс, Space = режим)
