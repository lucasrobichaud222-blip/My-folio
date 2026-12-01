# Build Instructions

This file is the step-by-step plan for building **My-folio**, my portfolio website. Every part of the project is built by following these steps in order.

> **How to use this file:** do one step at a time. Open Claude Code in this folder and say:
> *"Do Step N of instructions.md."*
> When the step's **Check** passes, tick its box in the [Progress](#progress) list, commit, and move on to the next step.

Facts about Cloudflare, Astro and Web3Forms were looked up on 2026-11-30 ([Cloudflare Workers static assets](https://developers.cloudflare.com/workers/static-assets/), [Astro install guide](https://docs.astro.build/en/install-and-setup/), [Web3Forms pricing](https://web3forms.com/pricing)). These services change, so re-check their docs before Steps 3, 8 and 12.

---

## Progress

- [x] Step 0 — Check the tools
- [x] Step 1 — Three style prototypes
- [ ] Step 2 — Choose and refine the style
- [ ] Step 3 — Project skeleton, online from day one
- [ ] Step 4 — Two languages, menu and empty sections
- [ ] Step 5 — Interview me and write the content
- [ ] Step 6 — Intro, achievements & skills, career and services
- [ ] Step 7 — Projects and the full-screen panel
- [ ] Step 8 — Contact form and profile links
- [ ] Step 9 — The scroll story and the memorable moment
- [ ] Step 10 — First interactive demo
- [ ] Step 11 — Phones, accessibility and speed
- [ ] Step 12 — Launch: statistics, search and sharing
- [ ] Step 13 — More demos (repeat as often as I like)
- [ ] Step 14 — My own domain name (later)

There is **no deadline**. Quality and being memorable matter more than speed.

---

## The final result

A public website that presents me to two kinds of visitors: **employers** who might hire me and **clients** who might pay me for work.

- It is **one page** that tells a story as the visitor scrolls.
- A **menu at the top** jumps straight to any section.
- It exists in **French and English**, with a button to switch.
- It has these sections:
  - **Intro**: who I am and what I do.
  - **Projects**: some of my GitHub projects.
  - **Achievements & skills** ("Réalisations & compétences"): what I have achieved and what I can do, told with **text and visuals only**, with no examples or links.
  - **Career**: my path so far.
  - **Services**: a short list of what I offer for hire, without prices.
  - **Contact**: a form, plus buttons to my LinkedIn and GitHub.
- Clicking a project opens a **full-screen panel** with its story, screenshots and, for some projects, an **interactive demo**. Closing it returns to the same spot. Each panel has its own link I can send to someone.
- It looks **memorable**. The exact style is decided in Steps 1 and 2.

---

## How it works

```
 ┌──────────────────┐     build      ┌──────────────────┐   git push    ┌──────────────────┐
 │  Content files   │ ─────────────▶ │  Finished pages  │ ────────────▶ │  Cloudflare      │
 │  text + images   │    (Astro)     │  plain files     │   (GitHub)    │  serves the site │
 └──────────────────┘                └──────────────────┘               └────────┬─────────┘
                                                                                 │
                                                                                 ▼
 ┌──────────────────┐   my message   ┌──────────────────┐                ┌──────────────────┐
 │  My email inbox  │ ◀───────────── │  Web3Forms       │ ◀───────────── │  Visitor's       │
 │                  │                │  (form service)  │  contact form  │  browser         │
 └──────────────────┘                └──────────────────┘                └──────────────────┘
```

1. **Content files.** Every project, job, skill and service is a small text file in the repo. To change the site, I edit a file (or ask Claude Code) and push.
2. **Astro** turns those files and the page design into plain web pages.
3. **Cloudflare** rebuilds and publishes the site each time I push to the `main` branch.
4. **Demos** run entirely inside the visitor's browser with fake or recorded data. My real programs are never contacted.
5. **Contact form.** The browser sends the message to Web3Forms, which emails it to me.

There is no server of my own and no database, so there is very little to break or hack.

---

## Technical choices

| Topic | Choice | Why |
|---|---|---|
| Goal | Get hired **and** win freelance clients | The site speaks to both. |
| Languages | French and English, at `/fr/` and `/en/` | Reaches more people; each language has its own link. |
| First visit | `/` sends French browsers to `/fr/`, everyone else to `/en/` | The visitor lands in a language they read. |
| Layout | One scrolling page with a top menu | Storytelling, with quick jumps for busy recruiters. |
| Style | Open. Pixel art / playful is a candidate, not decided | Chosen from 3 prototypes in Steps 1–2. |
| Site builder | Astro with TypeScript | Made for fast content sites; handles two languages and text files well. I already use TypeScript. |
| Content editing | Text files + Claude Code | Free, simple, no login page to protect. |
| Project panel | The browser's built-in `<dialog>` element, address like `/en/#project/name` | Works with the Back button and needs no extra library. |
| Demos | Replays inside the browser, fake or recorded data | No server, no keys, nothing private exposed. Free. |
| Demo order | Decided at Step 10 | I have not ranked my projects yet. |
| Career content | Written from an interview (Step 5) | I do not need a finished CV first. |
| Contact | Web3Forms form + LinkedIn and GitHub buttons | My email address stays hidden. Free plan: 250 messages a month. |
| Hosting | Cloudflare Workers (static assets) | Free for this kind of site, allows commercial use, works with a public or private repo. Cloudflare now recommends it over Pages for new sites. |
| Address | Free `…workers.dev` address first | A domain name can be bought later (Step 14). |
| Statistics | Cloudflare Web Analytics | Free, no cookies, so no cookie banner. |

### Folder layout (target)

```
My-folio/
├── instructions.md          this plan
├── README.md                short description of the project
├── design.md                the chosen style: colors, fonts, motion (Step 2)
├── prototype/               style trials (Steps 1 and 2)
├── package.json
├── astro.config.mjs         Astro settings, including the two languages
├── wrangler.jsonc           Cloudflare settings
├── public/                  files copied as they are (icon, share image)
└── src/
    ├── content/
    │   ├── projects/        one folder per project: en.md, fr.md, images
    │   ├── achievements/    one pair of files per achievement
    │   ├── career/          one pair of files per step of my career
    │   └── services/        one pair of files per service
    ├── content.config.ts    the list of fields each content file must have
    ├── i18n/                menu and button texts in both languages
    ├── components/          one file per section, plus the menu and panel
    ├── demos/               one folder per interactive demo
    ├── layouts/             the frame shared by all pages
    ├── pages/
    │   ├── index.astro      sends the visitor to /fr/ or /en/
    │   └── [lang]/index.astro   the one-page story
    └── styles/              colors, fonts, spacing
```

---

## Rules for building

1. **The repo is public.** Anyone can read every file and the whole history. Never commit passwords, API keys, tokens, my home address, my phone number or other people's personal data. (The Web3Forms access key is the one exception: it is designed to be visible.)
2. **Check before showing a project.** For each project taken from a private repo, I approve the text and every screenshot. No keys, account numbers, file paths with names, real trading data, or work belonging to a client or employer without their permission.
3. **Honest content.** Only true facts about me. Claude never invents a job, skill, number or client. Missing information is asked for.
4. **Demos are fake and say so.** Each demo is labelled as a replay or simulation, and calls no real service.
5. **Both languages, always.** A text is finished only when it exists in French and in English.
6. **Visitors on any device.** Everything works on a phone, with a keyboard, and for people who turn animations off.
7. **Simple first.** Add a library only when the chosen style or a demo truly needs it.
8. **One step = one commit.** Every step ends with a project that works.

---

## Steps

### Step 0 — Check the tools

**Goal:** the computer has what is needed.

**Build:**
- Check that Node.js (22.23.4 or newer, even-numbered versions only), Git and the GitHub command line tool are installed.
- Create a free Cloudflare account (I do this myself, in my browser).

**Check:** `node -v` shows a suitable version, `git --version` and `gh auth status` work, and I can sign in to Cloudflare.

---

### Step 1 — Three style prototypes

**Goal:** see real, clickable style ideas before building the site.

**Build:**
- First, talk with me: what should visitors remember, websites I love or dislike, colors, mood, how playful it can be while still convincing employers and clients.
- Then make **3 clearly different prototypes** in `prototype/`, each a single HTML file showing the intro, the menu, one project and the scroll effect that makes it memorable. One of them explores **pixel art / playful**.
- Use sample text only (no personal data needed yet).

**Check:** each file opens in my browser, on computer and phone width, and the three feel truly different.

---

### Step 2 — Choose and refine the style

**Goal:** one style I am excited about.

**Build:**
- Discuss what I like in each prototype. Mix and improve them, in as many rounds as it takes.
- Agree on the **memorable moment**: the one thing visitors will talk about.
- Write `design.md`: colors, fonts, spacing, how things move, the memorable moment, and what the phone version does.

**Check:** I say "yes, this is it" to the final prototype, and `design.md` describes it.

---

### Step 3 — Project skeleton, online from day one

**Goal:** an almost empty site that publishes itself.

**Build:**
- Create the Astro project (`npm create astro@latest`) with TypeScript, keeping the existing files.
- Add `.gitignore` (so `node_modules`, `dist` and `.env` files are never committed).
- Add `wrangler.jsonc` pointing Cloudflare at the built `dist` folder.
- Connect the GitHub repo to Cloudflare so every push to `main` publishes the site.

**Check:** `npm run dev` shows the page on my computer; after a push, the same page appears at the `…workers.dev` address.

---

### Step 4 — Two languages, menu and empty sections

**Goal:** the structure of the story.

**Build:**
- `/fr/` and `/en/` versions, and `/` that sends the visitor to the right one.
- The top menu, with a link to each of the six sections and a French/English switch that keeps the visitor in the same section.
- The six empty sections, using the colors and fonts from `design.md`.

**Check:** every menu link lands on its section in both languages; switching language stays on the same section; the menu is usable on a phone.

---

### Step 5 — Interview me and write the content

**Goal:** all the real text exists, in both languages.

**Build:**
- Claude interviews me, one question at a time, about: who I am, my career, my skills, my achievements, the services I offer, and my LinkedIn address.
- I choose **which projects** to show and in what order.
- Define the fields for each kind of content file in `src/content.config.ts`, then write the files in French and English.
- If I have a CV or a LinkedIn export, I can share it, but I only commit the text I approve.

**Check:** I have read and approved every text in both languages; the site still builds.

---

### Step 6 — Intro, achievements & skills, career and services

**Goal:** four sections filled and designed.

**Build:**
- The **intro**.
- **Achievements & skills**: text with visuals (icons, illustrations or simple graphics), no examples and no links.
- **Career**: a timeline, newest or oldest first depending on the story chosen.
- **Services**: a few short offers, each with a button that jumps to contact. No prices.

**Check:** the four sections read well in both languages on computer and phone; adding one new content file makes a new item appear without touching the design.

---

### Step 7 — Projects and the full-screen panel

**Goal:** visitors can explore my projects.

**Build:**
- A card for each project.
- Clicking a card opens a full-screen panel: description, my role, technologies, screenshots or video.
- Each panel has its own address; opening that address directly opens the panel.
- A GitHub or live button appears **only** if the content file has a public link.
- Screenshots are checked against rule 2 before being committed.

**Check:** open, close, Back button and Escape key all work; closing returns to the same scroll position; a copied panel link opens the right project in a new tab.

---

### Step 8 — Contact form and profile links

**Goal:** people can reach me.

**Build:**
- Create a free Web3Forms access key, giving it the address of the published site (I do this myself, in my browser).
- A form with name, email and message, sent to Web3Forms.
- Spam protection (a hidden "honeypot" field, plus Web3Forms' captcha if spam appears).
- Clear "sent" and "something went wrong" messages in both languages.
- A short note saying what happens to the visitor's message.
- LinkedIn and GitHub buttons.

**Check:** a real test message arrives in my inbox from the published site; empty or invalid fields are refused with a helpful message.

---

### Step 9 — The scroll story and the memorable moment

**Goal:** the site stops looking like a normal page.

**Build:**
- The scroll storytelling and the memorable moment described in `design.md`.
- Transitions between sections.
- A calm version for visitors who turned animations off.
- Scrolling stays natural: the visitor is never trapped or forced to wait.

**Check:** smooth on my computer and my phone; menu jumps still land correctly; with "reduce motion" turned on, all content is still readable; I show it to 2 or 3 people and ask what they remember.

---

### Step 10 — First interactive demo

**Goal:** one project visitors can play with.

**Build:**
- Decide the project order and pick the first demo. Candidates: Agents in Pixel Art, trading bot dashboard, bone plate designer, ETL data pipeline, Adhan on Sonos.
- Build it in `src/demos/` with fake or recorded data, labelled as a replay or simulation.
- Load the demo only when its panel is opened, and stop it when the panel closes.

**Check:** the demo works on computer and phone; the browser's network tab shows no calls to any real service; the home page is not slower because of it.

---

### Step 11 — Phones, accessibility and speed

**Goal:** it works well for everyone.

**Build:**
- Test small and large screens and fix layout problems.
- Keyboard use, readable contrast, descriptions on images, correct headings.
- Compress images and remove anything heavy that is not needed.

**Check:** in Chrome's Lighthouse tool, on mobile, scores are at least 90 for Performance, Accessibility, Best Practices and SEO; the whole site can be used with only the keyboard.

---

### Step 12 — Launch: statistics, search and sharing

**Goal:** ready to send to employers and clients.

**Build:**
- Turn on Cloudflare Web Analytics.
- Page titles and descriptions in both languages, links between the two language versions, a sitemap and an icon.
- A preview image shown when the link is shared.
- A "page not found" page.
- Update `README.md`.
- Final read-through of all text and a search of the repo for anything private.

**Check:** sharing the link shows the right title and image; a visit appears in the statistics; a wrong address shows my "not found" page; I am proud to send it.

---

### Step 13 — More demos (repeat as often as I like)

**Goal:** more projects become playable.

**Build:** one more demo at a time, following the rules of Step 10.

**Check:** same as Step 10, and the earlier demos still work. One commit per demo.

---

### Step 14 — My own domain name (later)

**Goal:** a professional address.

**Build:**
- Choose and buy a domain (a yearly payment).
- Connect it in Cloudflare and update the site address in `astro.config.mjs` and the Web3Forms settings if needed.

**Check:** the new address opens the site with a secure padlock; the contact form and statistics still work.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| `npm run dev` fails | Check `node -v`, run `npm install` again, read the first error line. |
| The build says a content field is missing | A content file lacks a field listed in `src/content.config.ts`. The error names the file. |
| A text shows in the wrong language | Check the matching `fr.md` / `en.md` file or the texts in `src/i18n/`. |
| A push does not update the site | Open the build log in the Cloudflare dashboard. Confirm the push went to `main`. |
| Works on my computer, broken online | Check file name capital letters: online, `Photo.png` and `photo.png` are different files. |
| Contact messages do not arrive | Check spam, the access key, and the monthly limit in Web3Forms. |
| Scroll effects stutter on phone | Animate only position and transparency, shrink images, simplify the effect on small screens. |
| A secret was committed | Cancel (revoke) that key immediately. Deleting the file is not enough, because the history keeps it. |

---

## Glossary

| Word | Meaning |
|---|---|
| **Repo** | The project folder tracked by Git, also stored on GitHub. |
| **Commit** | A saved snapshot of the project. |
| **Push** | Sending commits to GitHub. |
| **`main` branch** | The official version of the project. |
| **Node.js** | The program that runs the tools used to build the site. |
| **npm** | The tool that installs and runs those tools. |
| **TypeScript** | JavaScript with checks that catch mistakes early. |
| **Astro** | A tool that turns content and design into fast web pages. |
| **Static site** | A website made of ready-made files, with no server program of its own. |
| **Build** | Turning the project files into the final website. |
| **Deploy** | Publishing the built site online. |
| **Cloudflare Workers** | The Cloudflare service that puts the site online. |
| **Domain name** | A web address you own, like `example.com`. |
| **Prototype** | A quick trial version used to compare ideas. |
| **Scroll storytelling** | Content that appears and changes as the visitor scrolls. |
| **Panel / `<dialog>`** | A window that opens on top of the page. |
| **Honeypot** | A hidden form field that only spam robots fill in. |
| **Accessibility** | Making the site usable by everyone, including people with disabilities. |
| **Lighthouse** | A tool built into Chrome that scores a web page. |
| **SEO** | Helping search engines understand and show the site. |
