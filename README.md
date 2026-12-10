# LIFE RPG

An offline-first life RPG that runs in your phone's browser and installs like an app.

Your real-life actions (quests, habits, workouts, studying, projects) give your character XP, levels and skills. There is no account, no server, no tracking and no ads. Everything is stored on your own device.

> Built as a single `index.html` file with plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies.

---

## Features (still actively adding stuff)

### Character and progression
- **Main level** with an exponential XP curve (starts at 100 XP, +10% per level by default).
- **Six skills**: Vitality, Strength, Intelligence, Discipline, Charisma, Connection. Each has its own level on a gentler curve (starts at 60 XP, +6% per level), shown on a colored hexagon graph with icons.
- Tap your character bar on Home for the full details. Tap any skill to see its XP and what is left for the next level.
- Every XP change is recorded, nothing is silently rewritten. Undoing a quest adds a visible correction.
- Level curves, XP rewards and everything else are editable in Settings.

### Quests
- **Daily, weekly and side quests**, with a difficulty (None, Minor, Easy, Standard, Hard, Epic...) and a skill category.
- **Multi-check quests** (for example "drink water 3 times"). The XP is paid when the last check is made.
- **Day-specific weekly quests** (for example "shower every Wednesday and Saturday"). A missed one stays on your list until you do it and never doubles up.
- **Reorder** quests by dragging them or with the arrows.
- **Random side quests**: some days you get a small challenge from a library of 77 (walk, home-made food, call a loved one, treat yourself...). Never more than 2 a day, and every day without one makes the next more likely. Add, edit, remove or switch off any of them in Settings. A "reminder quest" option keeps a side quest on your list until you finish it.

### Calendar
- Month view with ±3 years of range, month and year wheel pickers.
- Events can repeat daily, weekly, monthly, yearly or once, with a reminder (1 day, 1 week, 1 month or custom days before).
- An event can be a simple **reminder** or a **quest** with a category and difficulty. Reminders with XP pay out automatically after their date.

### Streaks
- Completing any quest each day keeps your **streak** going and pays a Discipline bonus that grows with the streak (5, 10, 20, 40, 60 XP).
- A **streak saver** (earned after 4 days in a row) covers one missed day.
- Optional **Discipline decay**: if you lose your streak and stay away, Discipline slowly drains, faster each day.

### Weekly mini-boss
- A new mini-boss appears every week (from day 2 of using the app), with different names, themes, ranks and requirements, adapted to the quests you actually have.
- It sits under your character bar with a health ring. Each quest you complete sends a sword flying at it.
- Defeat it for bonus XP, or let it escape. If it escapes, it comes back next week stronger.
- You can respawn a new one for the week (it asks first).

### Weekly review
- Stats for any past week, XP per day, XP per skill, and one big text box for your reflection. Your first review of a week earns XP.

### Punishments (optional, can be switched off)
- Missed quests cost XP (main level and skill), stay in red until you do them, and pile up (x2, x3...) while the screen edges glow red.
- A **free pass** forgives one bad day every 3 weeks (you can hold only one).
- Optional **revenge mini-boss** and **forfeits** (your own list of real-life dares).
- A small **Break** switch in the top corner pauses punishments and the Discipline drain while you are sick or away.

### Look and feel
- Four color themes plus your own: pick two colors and replace any theme.
- Animations (floating XP, level-up celebration, sword strikes) that respect your phone's "reduce motion" setting.

( MUCH MORE COMMING SOON... )
---

## Install on your phone

1. In Chrome open the link: `https://Therofexproject.github.io/liferpg/`.
2. After it loads click the three dots top/bottom right and choose **Install and create shortcut**.
3. Then select **Install page as app**.
4. After some time the app should apear in your homepage like every other app.

The app works offline after the first load.
---

## Your data

- Everything is stored locally in your browser (IndexedDB). Nothing is ever uploaded.
- Even though the page address is public, it only contains the empty app. Your progress lives on your device only.
- **DONT FORGET TO BACK UP:** "Settings" --> "Backup & data" --> "Export backup(JSON)". This downloads a JSON file with everything (progress, quests, calendar, reviews, settings and your custom colors). Restore it from the same screen, on any device.
- The installed app and the same page opened in a normal browser tab have separate storage. Use export and restore to move data between them.

---

## Project structure
|               File             |                 Purpose                  |
|________________________________|__________________________________________|
|         `index.html`           | The whole app (HTML, CSS and JavaScript) |
|     `manifest.webmanifest`     |        Makes the app installable         |
|            `sw.js`             |      Service worker for offline use      |
| `icon-192.png`, `icon-512.png` |                App icons                 |

Technical notes:
- Plain JavaScript, no libraries.
- State is saved in IndexedDB. The app version migrates old saves automatically, so updates do not delete progress.
- XP is an append-only ledger: levels and skill levels are always calculated from it.
- Dates are handled as local `YYYY-MM-DD` strings.

---

## License

Personal project. Add a license here if you decide to share it.
