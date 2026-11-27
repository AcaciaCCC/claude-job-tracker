<div align="center">

# Claude Job Tracker (claude-job-tracker)

### Let Claude find jobs, graduate programs and PhD openings; see every deadline and document on one list

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![Claude desktop app](https://img.shields.io/badge/Claude_desktop_app-Scheduled-orange)
![UI language](https://img.shields.io/badge/UI-繁中%20%7C%20English-green)

[繁體中文](./README.md) · **English**

</div>

> Translated from the Traditional Chinese version. If the two differ, the Traditional Chinese page is authoritative.

A manually run Claude **scheduled task**: following your background, career direction, exclusions and four categories, it searches for recently posted or soon-closing jobs, graduate programs and grad-school or PhD openings, and writes them to a **list page**. You decide on the page what interests you; those are sorted by deadline, and the documents to prepare become a checklist you tick off one by one.

<p align="center"><img src="docs/images/list-en.jpg" width="640" alt="Illustration: the job list page, with the days left and deadline at the top right of each card and the documents to prepare below"></p>
<p align="center"><sub>Illustration (example data): the job list</sub></p>

---

## Contents

| | Section | In one line |
|---|---|---|
| 1 | [What's inside](#1-whats-inside) | One task, one list page |
| 2 | [Requirements](#2-requirements) | Claude desktop app; each run uses some of your usage |
| 3 | [Install](#3-install) | Download → rename categories → publish the page → create the task |
| 4 | [Settings](#4-settings) | UI language, background, categories, stages |
| 5 | [How it works](#5-how-it-works) | Pick, tick off documents, track applications |
| 6 | [Scope](#6-scope-whats-not-included) | Prompt and page included; nobody's data |
| 7 | [Remove or modify](#7-remove-or-modify) | Turn off the task, change categories or stages |
| 8 | [FAQ](#8-faq) | What are “stages”? |
| 9 | [Maintenance and issues](#9-maintenance-and-issues) | Occasional updates; reports welcome |
| 10 | [License](#10-license) | MIT |
| 11 | [Changelog](#11-changelog) | What changed in each update |

---

## 1. What's inside

| Part | Files | In one line | UI language |
| --- | --- | --- | --- |
| **Search task** | [`skill/`](skill/) | Searches by your settings, writes to the page, and searches more or less deeply by stage | 繁中・English |
| **List page** | [`web/job-list.html`](web/job-list.html) | Cards sorted by deadline, a document checklist, and an application record | 繁中・English (switch at top right) |

---

## 2. Requirements

- **The Claude desktop app**: the task runs from its “Scheduled” feature.
- **A claude.ai account**: the list page is a private page (artifact) on claude.ai and keeps the items in its built-in database.
- **Uses some of your usage**: each run is one Claude conversation that searches the web.

---

## 3. Install

### 1. Download

```bash
git clone https://github.com/AcaciaCCC/claude-job-tracker.git
```

### 2. Rename the categories

Open [`web/job-list.html`](web/job-list.html) and rename the four categories A–D in `CONFIG.categories` at the top (one Chinese and one English name each). The defaults are Graduate programs, Industry jobs, Grad school / PhD, and Other.

### 3. Publish the list page

In a conversation in the Claude desktop app, tell Claude:

```text
Publish web/job-list.html as an artifact, declaring the db and user capabilities.
```

Note the URL it gives you (`https://claude.ai/artifact/…`). Only you can see the page.

### 4. Create the task

```text
Create a manually run scheduled task from <folder>/skill/locales/en/SKILL.md named "Job search (run manually)".
```

You can also add it yourself under “Scheduled” in the left sidebar and paste in the `SKILL.md` content.

### 5. First run

Under “Scheduled”, press “Run now”. The first time, it asks for the list page URL, your time zone, background, career direction, exclusions, what to look for in each category, and each category's current stage, writes your answers into the task, and doesn't ask again.

---

## 4. Settings

### UI language

| Part | How to choose |
| --- | --- |
| Task | For English, create it from `skill/locales/en/SKILL.md`; the default `SKILL.md` is Traditional Chinese |
| List page | Switch with “中 / EN” at the top right (remembered); set `CONFIG.language` to `zh-Hant` or `en` to fix it, or leave the default `auto` to follow the browser |

### Settings in the task (asked on the first run)

| Setting | Meaning | Example |
| --- | --- | --- |
| List page | The URL from step 3 | `https://claude.ai/artifact/…` |
| Time zone | Time zone for dates | `Europe/Berlin` |
| My background | Nationality, degree, start date, experience, skills, language scores | “EU citizen, MSc in environmental engineering, available July 2027, no full-time experience” |
| Direction | Paths you want, in order | “First, graduate programs in finance; then sustainability roles in tech” |
| Exclusions | Hard no's | “Nothing requiring 2+ years' experience” |
| Categories A–D | Each category's name, what to look for, sources to check; names must match the page | “A Graduate programs: Example Corp's program, check their careers page” |
| Current stages | One per category: sprint / prepare / watch / wrap-up / done | “A sprint, B prepare, C watch, D done” |

### Settings in the page (edit `CONFIG` before publishing)

| Setting | Meaning | Default |
| --- | --- | --- |
| `language` | UI language | `auto` |
| `categories` | Chinese and English names for categories A–D | Graduate programs, Industry jobs, Grad school / PhD, Other |

### Optional: journal link

If you have your own journal task, it can read items with `status` `interested` and their `deadline` from the list page's database to remind you before deadlines, or add a “run the job search” to-do. This repo only provides the list and its database fields; connecting your journal task is up to you.

---

## 5. How it works

| Tab | What's in it | Buttons |
| --- | --- | --- |
| To pick | Newly found items (soon-closing first, the rest by fit) | Interested / Skip |
| Preparing | Sorted by deadline, with a document checklist and progress bar | Applied / Back to pick; add notes |
| Applied | Ones you've sent, with the date | Back to preparing |
| Skipped | Ones you passed on | Back to pick |

- The countdown at the top right of each card turns red within 7 days and orange within 21. “est. deadline” means it's estimated from past years and not yet announced.
- Items only seen on third-party sites, not confirmed officially, are marked “⚠️ Not confirmed on the official site”.

---

## 6. Scope: what's not included

| | Contents |
|---|---|
| ✅ **Included** | The search task's full prompt (Chinese and English), the list page (Chinese and English) |
| ❌ **Not included** | Anyone's background, job lists or applications (they live in your own claude.ai page database), the author's own career plans and journal task |

The image in this README is an illustration with **example data**.

---

## 7. Remove or modify

- **Turn off**: under “Scheduled”, turn off or delete the task; delete the list page on claude.ai if you like.
- **Change categories or stages**: edit the “Settings” table in the task, or tell Claude something like “move B to sprint in my job search”. If you rename a category, change `CONFIG.categories` in the page too and publish it again.
- **Change the page's text**: it's all in `STRINGS` in `web/job-list.html`, Chinese and English side by side.

---

## 8. FAQ

<details>
<summary>What are “stages”?</summary>

Each kind of opportunity has seasons. Before it opens, “prepare” is enough (check whether it's announced, note last year's timeline); while applications are open, “sprint” (search fully, find the official page for each); after you apply, “wrap-up” (follow results and interviews). Matching the depth to the stage saves usage without missing important announcements.

</details>

<details>
<summary>Are the document lists accurate?</summary>

The task lists what the official page requires. If the page doesn't say, it lists the usual documents and adds “(not listed officially; usual requirements)” at the end.

</details>

<details>
<summary>Can I use it without the list page?</summary>

Yes. Tell the task on the first run that you have no page, and it lists the results in the conversation only.

</details>

---

## 9. Maintenance and issues

This is a tool the author uses, **not a full-time maintained product**:

- **Updates**: synced here from time to time after the author changes their own copy, and listed in the [Changelog](#11-changelog) at the bottom.
- **Issues**: read, but replies may be slow. Reports with your Claude version and the task's reply get looked at first.
- **Translations**: if the English reads oddly, or you'd like another language, PRs are welcome.

---

## 10. License

| Part | License | In short |
| --- | --- | --- |
| **Everything** | [MIT](./LICENSE) | Use, modify and sell freely; keep the LICENSE file |

---

## 11. Changelog

### 2026-11-28

- First release: the job and opening search task and list page, in Traditional Chinese and English; categories, stages and exclusions are now settings you fill in.
