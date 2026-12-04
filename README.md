# SpeedType

> Clean, distraction-free typing practice and performance analytics — usable immediately in your browser with zero sign-up required.

![SpeedType typing interface](./docs/screenshots/typing-interface.jpg)

---

## Features

- **5 Practice Modes**
  - **Time:** `15s`, `30s`, `60s`, `120s` countdown tests
  - **Words:** `10`, `25`, `50`, `100` word targets
  - **Quote:** `all`, `short`, `medium`, and `long` English quotes with author attribution
  - **Code:** TypeScript (`ts`), JavaScript (`js`), and Python (`py`) code snippets
  - **Custom:** Practice with any text you paste or write
  - **Modifiers:** Toggle `punctuation` and `numbers` in Time and Words modes

- **Live Typing Experience**
  - Zero-drift `performance.now()` timer and real-time `WPM`, `Accuracy`, and progress counter
  - 3-line smooth-scrolling prompt with a gliding caret (`line`, `block`, or `underline`)
  - Optional focus fade-out that dims surrounding controls while you type
  - Toggleable desktop on-screen QWERTY keyboard with LED underglow and row-sweep feedback

- **Results & Weakness Analytics**
  - End-of-test summary with `WPM`, `Accuracy`, `Raw WPM`, `Consistency`, character breakdown (`correct / incorrect / extra / missed`), WPM timeline chart, and weak keys
  - Inline **Stats & History** view (top-right bar chart icon):
    - `7d / 30d / 90d` WPM and accuracy trend chart
    - Personal bests grouped by mode
    - QWERTY key accuracy heatmap with a 1-click **Practice Weak Keys** custom drill
    - Recent test history (automatically saved in `localStorage`)

- **Personalization (Settings Modal)**
  - **Appearance:** 10 themes (`Obsidian`, `Dusk`, `Matrix`, `Ocean`, `Rose`, `Paper`, `Nord`, `Ember`, `Matcha`, `Mono`), 8 monospace fonts (`JetBrains Mono`, `Fira Code`, `Geist Mono`, `IBM Plex Mono`, `Space Mono`, `Roboto Mono`, `Inconsolata`, `System Mono`), and 3 text sizes (`compact`, `comfortable`, `large`)
  - **Typing:** Caret style and smooth caret animation
  - **Sound:** 8 synthesized Web Audio keystroke profiles (`Off`, `Mechanical`, `Thock`, `Soft`, `Typewriter`, `Pop`, `Beep`, `Crystal`), volume control, and distinct error tone

![SpeedType Settings modal](./docs/screenshots/settings-modal.png)

---

## Getting Started

### Prerequisites

- **Node.js** `>= 20.0.0`
- **npm**

### Run Locally

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js development server on port `3000` |
| `npm run build` | Create an optimized production build |
| `npm start` | Start the production server |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm test` | Run typing-engine unit tests with Vitest |

---

## How to Use

1. **Start typing right away:** No login or setup is required. The test timer starts automatically on your first keystroke.
2. **Switch modes & modifiers:** Use the pill bar above the prompt to switch between `time`, `words`, `quote`, `code`, and `custom` modes or toggle `punctuation` and `numbers`.
3. **Keyboard shortcuts:**
   - `Tab` + `Enter` — Restart the current test at any time
   - `Tab` or `Enter` (on the results screen) — Start the next test
   - `Esc` — Close the Settings modal or Stats view
4. **Customize your setup:** Click the **Settings** (gear) icon in the header to search or browse **Appearance**, **Typing**, and **Sound** options.
5. **Track progress & fix mistakes:** Click the **Stats** (bar chart) icon in the header to view trends, personal bests, recent history, and launch a **Practice Weak Keys** drill.
6. **Reset to home:** Click the **SpeedType** logo in the header at any time to return to the initial typing screen.

---

## Tech Stack & Project Structure

- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS v4
- **State:** Zustand (with `localStorage` persistence)
- **Charts & Icons:** Recharts, Lucide React
- **Testing:** Vitest

```text
SpeedType/
├── src/
│   ├── app/                  # Next.js App Router entry, layout, global styles, favicon
│   ├── components/           # Typing viewport, mode bar, keyboard, results, stats, settings
│   ├── stores/               # Zustand store (useTypingStore)
│   ├── typing-engine/        # Typing state machine, WPM/accuracy metrics, word/code generators, tests
│   ├── shared/               # Shared types, enums, and constants
│   └── lib/                  # Web Audio sound engine and local analytics helpers
├── next.config.ts
├── vitest.config.ts
├── tsconfig.json
└── PROJECT_PLAN.md
```

