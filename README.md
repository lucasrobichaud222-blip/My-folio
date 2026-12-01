# My-folio

**A portfolio that tells a story as you scroll.**

> 🇫🇷 Mon portfolio : un site d'une seule page, en français et en anglais, qui raconte mon parcours, mes projets et mes compétences. Il est en construction.

🚧 **Status: planned, not built yet.** The plan is written and the first line of site code comes next. You are watching it from the very beginning.

---

## The idea

Most portfolios are a list. I want this one to be **remembered**.

It is made for two kinds of visitors: **employers** looking for someone to hire, and **clients** looking for someone to build something.

## The journey

One page, one scroll, with a menu to jump anywhere.

```mermaid
flowchart LR
    A([👋 Intro]) --> B([🧩 Projects])
    B --> C([🏆 Achievements<br/>& skills])
    C --> D([🧭 Career])
    D --> E([🛠️ Services])
    E --> F([✉️ Contact])
```

## What will make it different

- 🎮 **Playable projects.** Open a project and try a small demo right in your browser, running on fake or recorded data.
- 🎨 **A style that earns its place.** Three clickable prototypes will compete before the real site is designed. Pixel art is one of the contenders.
- 🌍 **French and English**, one click apart.
- ♿ **For everyone.** Phone, keyboard, and a calm version for people who turn animations off.
- 🔒 **Private by design.** No cookies, no database, no server to hack.

## Under the hood

| Part | Choice |
|---|---|
| Site builder | [Astro](https://astro.build) + TypeScript |
| Content | Plain text files, one per project or career step |
| Hosting | Cloudflare Workers |
| Contact form | Web3Forms |
| Statistics | Cloudflare Web Analytics, cookie-free |

## Roadmap

| Chapter | Steps | State |
|---|---|---|
| 🧪 **Find the style** | Tools, three prototypes, final choice | ⬜ Next |
| 🏗️ **Build the foundations** | Skeleton online, two languages, content | ⬜ |
| 📖 **Tell the story** | Sections, project panels, contact, scroll effects | ⬜ |
| 🎮 **Make it playable** | First interactive demo | ⬜ |
| 🚀 **Launch** | Phones, accessibility, speed, going public | ⬜ |
| ✨ **Keep growing** | More demos, my own domain name | ⬜ |

Every step, with its goal and the test that proves it works, is in **[instructions.md](instructions.md)**. One step, one commit.

---

Built by [Lucas Robichaud](https://github.com/lucasrobichaud222-blip) with [Claude Code](https://claude.com/claude-code).
