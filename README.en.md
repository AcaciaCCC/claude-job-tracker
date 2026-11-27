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

## Why you need this

When you're job hunting or applying to grad school, the information is spread over dozens of company sites, applicant systems and university pages, each with its own opening dates and required documents. A familiar story: you know a program is a great fit but miss the deadline, or find out in the last week that you still need references and transcripts.

This tool has Claude check regularly, based on your background and goals, for newly posted or soon-closing opportunities, and lists the documents each one needs. Pick the ones you like and the page turns them into a to-do list ordered by deadline, ready to tick off. For openings not yet announced, it tells you roughly when they opened last year so you can prepare early.

For anyone looking for a first job, changing careers, or applying to several programs at once.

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

<p align="center"><img src="docs/images/architecture-en.svg" width="720" alt="Architecture: how you, the task and the page connect"></p>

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

Every step below has a picture. The screenshots show the app's Chinese interface; the red boxes mark what to click. In English the labels read roughly: 排程任務 = **Scheduled tasks**, 新增任務 = **New task**, 立即執行 = **Run now**.

### Step 1: Download

On this repo's page, click the green **Code** button, then **Download ZIP**. Unzip it somewhere you **won't move**, such as Documents.

<p align="center"><img src="docs/images/steps/00-download-zip.png" width="420" alt="GitHub page: click Code, then Download ZIP"></p>

If you use git, you can also:

```bash
git clone https://github.com/AcaciaCCC/claude-job-tracker.git
```

**You'll see**: a `claude-job-tracker` folder.

### Step 2: Rename the categories

Open [`web/job-list.html`](web/job-list.html) and rename categories A–D in `CONFIG.categories` at the top (one Chinese and one English name each):

```js
A:{"zh-Hant":"新鮮人計畫",en:"Graduate programs"},
```

**Note**: when the task asks for categories in step 5, use the same names as here.

### Step 3: Publish the list page

Open the Claude desktop app, start a new conversation, paste this into the prompt box and send it:

```text
Publish web/job-list.html as an artifact, declaring the db and user capabilities.
```

<p align="center"><img src="docs/images/steps/02-input-publish.png" width="640" alt="The Claude desktop app's prompt box with the publish sentence pasted in (Chinese example)"></p>
<p align="center"><sub>The picture shows the Chinese version of the sentence for another tool; use the sentence above</sub></p>

**You'll see**: Claude replies with a `https://claude.ai/artifact/…` URL. Note it down for step 5. Only you can see the page.

### Step 4: Create the task

**Option A: ask Claude** (easiest). Send this in a conversation (replace `<folder>` with the location from step 1):

```text
Create a scheduled task from <folder>/skill/locales/en/SKILL.md that runs run manually, named "Job search (run manually)".
```

**Option B: do it yourself**. Click **Scheduled tasks** (排程任務) in the left sidebar:

<p align="center"><img src="docs/images/steps/01-scheduled-nav.png" width="260" alt="The menu at the top of the left sidebar, with Scheduled tasks boxed in red"></p>

Then click **New task** (新增任務) at the top right, give it a name, paste in the whole `SKILL.md`, and choose how often it runs:

<p align="center"><img src="docs/images/steps/03-scheduled-list.png" width="640" alt="The Scheduled tasks page, with the New task button boxed in red"></p>

**You'll see**: the task on the Scheduled tasks page.

### Step 5: First run

Under **Scheduled tasks**, open "Job search (run manually)" and click **Run now** (立即執行) at the top right:

<p align="center"><img src="docs/images/steps/04-run-now.png" width="640" alt="A task page's title bar, with Run now boxed in red"></p>

On the first run it asks for the list page URL, your time zone, background, direction, exclusions, categories A–D and their current stages. Answer each one; it writes your answers back into the task and won't ask again.

**You'll see**: Claude reports the results, and the page from step 3 shows them.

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

**Docs**
- Added “Why you need this”, an architecture diagram, and a picture for every install step (real app screenshots).

**First release**
- the job and opening search task and list page, in Traditional Chinese and English; categories, stages and exclusions are now settings you fill in.
