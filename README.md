# Grand Line Chronicles

**Interactive One Piece-inspired story & world-building web app**

A cinematic, dark-themed prototype for creating persistent pirate chronicles. Inspired by cultivation-style story apps (like Soul Earth / Soul Forge) but fully rethemed around the world of *One Piece*.

![Grand Line Chronicles](https://img.shields.io/badge/One%20Piece-Inspired-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Prototype-v0.2-gold?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## Features

### Homepage
- Dramatic hero section with gold typography
- Feature cards: Devil Fruits, Haki & Bounties, Rank Path, Living World, Persistent Memory, Timeline Branching
- “Path of the Pirate” progression (Rank 0 → Pirate King)
- “How it works” 3-step overview

### Create Chronicle (3-step flow)
1. **World Genesis** — title, starting location, year, genres, tone, POV, pacing, difficulty, chapter length, generation mode, starting faction status
2. **Protagonist** — name, nickname, age, origin, personality chips, dream, fear, trauma, secret, starting Devil Fruit type, starting Haki
3. **Crew & Status** — crew/ship name, starting rank, bounty, allies, first crew member, extra notes

### Sidebar Sections (full empty states)
- **Crew** — persistent cast
- **Devil Fruits** — awakening + archive UI
- **Exploration** — island discovery
- **Arena** — duels & bounty battles
- **Journey** — rank / Haki / bounty tracking
- **World** — map + factions + Marines + artifacts
- **Timeline** — history & branching
- **Codex** — lore reference cards

## How to run

### Option 1 – Open locally
Simply open `grand-line-chronicles.html` in any modern browser (Chrome, Firefox, Edge, Safari).

### Option 2 – GitHub Pages
1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch / root
4. Your site will be live at `https://<username>.github.io/<repo-name>/`

### Option 3 – Live Server / VS Code
Use the Live Server extension or any static file server.

## Project Structure

```
grand-line-chronicles/
├── grand-line-chronicles.html   # Complete single-file app
└── README.md
```

Everything is self-contained in one HTML file (CSS + JS included). No build step required.

## Roadmap / Next Ideas

- [ ] Connect real generation (LLM or local rules) for chapters
- [ ] LocalStorage / IndexedDB persistence for chronicles
- [ ] Devil Fruit roller with rarity tiers
- [ ] Simple chapter reader / writer view
- [ ] Timeline branching UI
- [ ] Export chronicle as Markdown / PDF
- [ ] Multi-chronicle dashboard

## Credits

- Design language inspired by modern dark cinematic UIs
- One Piece is the property of Eiichiro Oda / Shueisha
- This is a fan-made prototype for storytelling and world-building fun

## License

MIT License – feel free to fork, modify, and build upon it.

---

**Set sail.** ⚓
