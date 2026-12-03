# SSTL Website — How It Works and How to Update It

This repository contains the website of the **Smart and Sustainable Transportation Lab (SSTL) / Laboratoire de transport intelligent et durable (LTID)** at Université Laval.

**Live website:** https://sstl-ul.github.io

This guide is written for **people who are not programmers**. You do **not** need to install anything: every change described here can be done directly on the GitHub website, in your browser.

---

## Table of contents

1. [The 2-minute overview](#1-the-2-minute-overview)
2. [Map of the repository](#2-map-of-the-repository)
3. [Which file controls which page?](#3-which-file-controls-which-page)
4. [How to edit a file on GitHub (step by step)](#4-how-to-edit-a-file-on-github-step-by-step)
5. [How to upload a photo, logo or PDF](#5-how-to-upload-a-photo-logo-or-pdf)
6. [Common tasks (recipes)](#6-common-tasks-recipes)
   - [6.1 Add a team member](#61-add-a-team-member)
   - [6.2 Assign a project to a team member](#62-assign-a-project-to-a-team-member)
   - [6.3 Move a member to Alumni](#63-move-a-member-to-alumni)
   - [6.4 Add a partner (logo on the Home page)](#64-add-a-partner-logo-on-the-home-page)
   - [6.5 Add a collaborating professor](#65-add-a-collaborating-professor)
   - [6.6 Add an event](#66-add-an-event)
   - [6.7 Add a research seminar](#67-add-a-research-seminar)
   - [6.8 Add a project](#68-add-a-project)
   - [6.9 Add a publication](#69-add-a-publication)
   - [6.10 Add, close or re-open a job opportunity](#610-add-close-or-re-open-a-job-opportunity)
7. [Golden rules (to avoid breaking the site)](#7-golden-rules-to-avoid-breaking-the-site)
8. [Something went wrong? Troubleshooting](#8-something-went-wrong-troubleshooting)
9. [For technical people](#9-for-technical-people)

---

## 1. The 2-minute overview

- The website is a set of **web pages written in HTML** (files ending in `.html`). Each page of the site = one `.html` file.
- **Images, logos and PDFs** are stored in folders (mostly inside `assets/` and `images/`), and the pages point to them by their file path.
- The site is published automatically by **GitHub Pages**: when you save (“commit”) a change on the branch the site is published from, the live website updates by itself after **1 to 5 minutes**.
- There is **no database and no admin panel**. To add a team member, an event, etc., you **copy an existing block** of HTML, paste it, and change the text. This guide tells you exactly which block to copy.

```mermaid
flowchart LR
    A["You edit a file<br/>on github.com"] --> B["You click<br/>Commit changes"]
    B --> C["GitHub Pages<br/>rebuilds the site<br/>(1–5 min)"]
    C --> D["Changes visible on<br/>sstl-ul.github.io"]
```

> **Which branch?** A repository can have several versions (“branches”). The live site is published from one of them. To check which one, go to **Settings → Pages** in the repository (you need admin access) and look at “Branch”. Make your changes on that branch; changes on another branch will **not** appear on the live site.

---

## 2. Map of the repository

The figure below shows the important folders and files. Grey items are **old leftovers** from the original template that are **not used** by the website today; you can ignore them.

```mermaid
flowchart TD
    ROOT["📁 SSTL-UL.github.io<br/>(repository root)"]

    ROOT --> PAGES["📄 Main pages<br/>index.html · team.html · projects.html<br/>news.html · publications.html<br/>opportunities.html · about-bobin.html · contact.html"]
    ROOT --> TEAMDIR["📁 team/<br/>one page per team member<br/>(e.g. camille-godbout.html)"]
    ROOT --> PROJDIR["📁 project_page/<br/>one page per project<br/>(project_1.html … project_12.html)"]
    ROOT --> ASSETS["📁 assets/"]
    ROOT --> IMAGES["📁 images/projects_images/<br/>pictures used by project pages"]

    ASSETS --> IMG["📁 assets/img/"]
    ASSETS --> PDF["📁 assets/opportunities_pdf/<br/>PDF job postings"]
    ASSETS --> CSS["📁 assets/css/ · assets/js/ · assets/vendor/<br/>design & behaviour (do not touch)"]

    IMG --> TEAMIMG["📁 team/ → member photos<br/>📁 team/alumni/ → alumni photos"]
    IMG --> COLLAB["📁 clients-collab/<br/>partner logos & collaborator photos"]
    IMG --> EVENTS["📁 events/<br/>one sub-folder per event"]

    ROOT --> OLD["🗑️ Unused leftovers<br/>_site/ · photoes/ · files/ · forms/<br/>.idea/ · .devcontainer/ · Gemfile*"]

    style OLD fill:#eeeeee,stroke:#999999,color:#666666
    style CSS fill:#fff4e5,stroke:#e0a030
```

The same map as a text tree, with explanations:

```text
SSTL-UL.github.io/
│
├── index.html              ← HOME page (mission, 3 featured projects, news cards, PARTNER logos)
├── about-bobin.html        ← "About Prof. Wang" page
├── team.html               ← TEAM page (members, alumni, collaborating professors)
├── projects.html           ← PROJECTS page (grid of all project cards)
├── news.html               ← EVENTS page (seminar series + "Latest Activities")
├── publications.html       ← PUBLICATIONS page (journal / conference lists)
├── opportunities.html      ← OPPORTUNITIES page (open positions, previously opened positions)
├── contact.html            ← CONTACT page
├── home-index.html         ← tiny redirect to index.html (do not edit)
├── README.md               ← this guide
│
├── team/                   ← ONE PAGE PER TEAM MEMBER (their personal profile)
│   ├── camille-godbout.html
│   ├── meryam-chaieb.html
│   └── ...
│
├── project_page/           ← ONE PAGE PER PROJECT (description + project team)
│   ├── project_1.html
│   ├── ...
│   └── project_12.html
│
├── images/
│   └── projects_images/    ← pictures shown on project cards and project pages
│
├── assets/
│   ├── img/
│   │   ├── team/           ← photos of current team members
│   │   │   └── alumni/     ← photos of former members
│   │   ├── clients-collab/ ← partner logos + photos of collaborating professors
│   │   ├── events/         ← event photos, one sub-folder per event (e.g. CSCE2026/)
│   │   │   └── research-seminars/  ← one sub-folder per seminar speaker
│   │   └── logo*.png ...   ← lab logos, banner/hero pictures
│   ├── opportunities_pdf/  ← PDF job postings shown on the Opportunities page
│   ├── css/                ← site design (colours, fonts, spacing)       ⚠ do not touch
│   ├── js/                 ← site behaviour (menus, EN/FR button)         ⚠ do not touch
│   │   └── languages.js    ← EN | FR language switcher (see section 9)
│   └── vendor/, fonts/, webfonts/, scss/  ← external libraries            ⚠ do not touch
│
├── .nojekyll               ← tells GitHub to publish the files as they are  ⚠ do not delete
│
└── (unused leftovers from the old template — safe to ignore)
    _site/, photoes/, files/, forms/, .idea/, .devcontainer/, .github/, Gemfile, Gemfile.lock
```

---

## 3. Which file controls which page?

| Page on the website | File to edit | What you change there |
|---|---|---|
| Home | `index.html` | Mission text, the 3 featured projects, the “News & Events” cards, **partner logos** |
| About Prof. Wang | `about-bobin.html` | Biography, CV information |
| Team | `team.html` | **Team member cards**, alumni, **collaborating professors** |
| A member's personal page | `team/<first-last>.html` | Photo, title, “About”, research interests, **list of projects** |
| Projects | `projects.html` | **Project cards** (picture + title) |
| A project's page | `project_page/project_<number>.html` | Objective, methodology, pictures, **Project Team** |
| Events | `news.html` | **Research Seminar Series** and **Latest Activities (events)** |
| Publications | `publications.html` | Journal articles, conference papers |
| Opportunities | `opportunities.html` | **Open positions** (postdoc, PhD, M.Sc.) and **previously opened positions** |
| Contact | `contact.html` | Address, email, map |

> **Tip:** Inside the HTML files, look for the green comment lines that look like `<!-- ======= Team Section ======= -->` or `<!-- Project Card 3 -->`. They are labels written for humans and tell you which block is which. Comments are **not displayed** on the website.

---

## 4. How to edit a file on GitHub (step by step)

1. Go to the repository on GitHub and make sure the **branch selector** (top-left, above the file list) shows the branch the site is published from.
2. Click the file you want to change, e.g. `team.html`.
3. Click the **pencil icon ✏️** (“Edit this file”) at the top right of the file.
4. To find the right place, click inside the editor and press **Ctrl + F** (Windows) or **Cmd + F** (Mac), then type a word you can see on the website (for example a person's name).
5. Make your change (most of the time: copy an existing block, paste it right below, and change the text).
6. Click the green **Commit changes…** button (top right).
7. In the window that opens, write a short description (e.g. *“Add Jane Doe to the team”*) and keep **“Commit directly to the … branch”** selected. Click **Commit changes**.
8. Wait **1–5 minutes**, then refresh the website (press **Ctrl + F5** / **Cmd + Shift + R** to bypass the browser cache).

**Understanding HTML in 30 seconds.** HTML is text wrapped in *tags*. A tag opens with `<name>` and closes with `</name>`:

```html
<h4>Camille Godbout</h4>                         <!-- a title: change only the text between the tags -->
<span>M.Sc. Student (Computer Science)</span>    <!-- a small line of text -->
<img src="assets/img/team/camille.jpg" alt="Camille Godbout">   <!-- a picture: src = path of the image file -->
<a href="team/camille-godbout.html">...</a>      <!-- a link: href = where the click goes -->
```

**Rule of thumb:** change the **text between the tags** and the **values between quotes** (`"..."`). Do not delete the `<`, `>`, `/` or quotes.

---

## 5. How to upload a photo, logo or PDF

1. On GitHub, open the folder where the file must go (see the table below).
2. Click **Add file → Upload files**, drag your file in, then click **Commit changes**.

| Type of file | Folder |
|---|---|
| Photo of a current member | `assets/img/team/` |
| Photo of a former member (alumni) | `assets/img/team/alumni/` |
| Partner logo / collaborator photo | `assets/img/clients-collab/` |
| Event photos | `assets/img/events/<EventName>/` (create the folder by typing `EventName/` before the file name in the upload page, or upload into an existing folder) |
| Seminar poster and photos | `assets/img/events/research-seminars/<Speaker-Name>/` |
| Project pictures | `images/projects_images/` |
| Job posting PDF | `assets/opportunities_pdf/` |

**Good practice for file names**

- Use **short names, no spaces, no accents**: `jane-doe.jpg` ✅ — `Jane Doé (photo finale).JPG` ❌
- File names are **case-sensitive** on the live site: `Jane.jpg` and `jane.jpg` are two different files. Write the name in the HTML **exactly** as it is in the folder.
- Keep images reasonably small (ideally under **500 KB**; square photos ~600×600 px work well for team members).

---

## 6. Common tasks (recipes)

### 6.1 Add a team member

A team member appears in **two places**: a **card** on `team.html`, and a **personal page** in the `team/` folder.

**Step 1 — Upload the photo** to `assets/img/team/` (e.g. `jane-doe.jpg`).

**Step 2 — Create the personal page.**
1. Open the `team/` folder and open an existing profile of a similar person, e.g. `team/camille-godbout.html`.
2. Click the **⋯** menu → **Copy raw file** (or open the **Raw** view and copy everything with Ctrl + A, Ctrl + C).
3. Go back to the `team/` folder → **Add file → Create new file**. Name it `jane-doe.html` (lowercase, with a dash) and paste.
4. Replace everything specific to the old person:
   - `<title>` at the top, and the name inside `<h1>` and `<h2>`
   - the photo: `src="../assets/img/team/jane-doe.jpg"` (keep the `../` at the beginning — it means “go up one folder”)
   - the title line: `<p class="pi-title">PhD Student (…)</p>`
   - the email (`mailto:`), LinkedIn and Google Scholar links (delete a whole `<a> … </a>` icon block if the person has none)
   - the **About**, **Research Interests** and **Projects** lists (see [6.2](#62-assign-a-project-to-a-team-member) for projects)
5. **Commit changes**.

**Step 3 — Add the card on `team.html`.**
1. Open `team.html` and find the right block (use Ctrl + F):
   - `Block 1: Postdocs & Research Professionals`
   - `Block 2: PhD Students`
   - `Block 3: Master Students`
2. Copy **one complete card** — it starts with `<div class="col-lg-3 col-md-6 …` and ends with the matching `</div>` after `</a>`:

```html
<div class="col-lg-3 col-md-6 d-flex align-items-stretch" data-aos="fade-up" data-aos-delay="200">
  <a href="team/jane-doe.html" class="team-member-card-link">          <!-- link to the personal page -->
    <div class="team-member-card">
      <div class="team-member-photo">
        <img src="assets/img/team/jane-doe.jpg" class="img-fluid" alt="Jane Doe">   <!-- photo -->
      </div>
      <div class="team-member-info">
        <h4>Jane Doe</h4>                                               <!-- name -->
        <span>PhD Student (Civil Engineering)</span>                    <!-- title -->
      </div>
    </div>
  </a>
</div>
```

3. Paste it next to the other cards of the same block, change the **link**, **photo**, **name** and **title**, then **Commit changes**.

> Note: on `team.html` paths start **without** `../` (`assets/img/...`, `team/...`). On pages inside a folder (`team/…`, `project_page/…`) they start **with** `../`.

**Optional — French title.** When a visitor clicks **FR**, the site translates automatically. If you want a specific French job title for a person, add a line in `assets/js/languages.js`, in the list `frenchTitles` (e.g. `"Jane Doe": "Étudiante au doctorat",`). Ask a technical person if unsure.

---

### 6.2 Assign a project to a team member

The link between a person and a project is written in **two places**. Update both so they stay consistent.

**A) On the project page** — `project_page/project_<number>.html`, in the **Project Team** box (search for `Project Team`). Copy one mini-card and adapt it:

```html
<a class="team-mini-card" href="../team/jane-doe.html" aria-label="Open Jane Doe profile">
  <img class="team-mini-avatar" src="../assets/img/team/jane-doe.jpg" alt="Jane Doe">
  <div>
    <p class="team-mini-name">Jane Doe</p>
    <p class="team-mini-role">PhD Student (Civil Engineering)</p>
  </div>
</a>
```

**B) On the person's page** — `team/jane-doe.html`, under `<h4>Projects</h4>`. Add one line per project:

```html
<h4>Projects</h4>
<ul>
  <li><a href="../project_page/project_6.html">Assessing Intervention Effectiveness for Sustainable Mobility</a></li>
  <li><a href="../project_page/project_12.html">AI-Driven Demand Prediction for Electric Bike-Sharing System Planning</a></li>
</ul>
```

Which number is which project? See the list in [6.8](#68-add-a-project).

---

### 6.3 Move a member to Alumni

1. In `team.html`, **cut** the person's card from their current block (Postdocs / PhD / Master).
2. Paste a card in the **Alumni** block (search `ALUMNI`). Alumni cards have no link and show the period:

```html
<div class="col-lg-3 col-md-6 d-flex align-items-stretch" data-aos="fade-up" data-aos-delay="100">
  <div class="team-member-card">
    <div class="team-member-photo">
      <img src="assets/img/team/alumni/jane-doe.jpg" class="img-fluid" alt="Jane Doe">
    </div>
    <div class="team-member-info">
      <h4>Jane Doe</h4>
      <span>Former PhD Student (Civil Engineering)</span><br>
      <small>Université Laval</small><br>
      <small>Sep 2022 - Aug 2026</small>
    </div>
  </div>
</div>
```

3. Upload the photo to `assets/img/team/alumni/` (or point to the existing photo in `assets/img/team/`). No photo? Use `assets/img/team/alumni/default_avatar.jpg`.

---

### 6.4 Add a partner (logo on the Home page)

1. Upload the logo to `assets/img/clients-collab/` (e.g. `new-partner.png`).
2. Open `index.html` and search for `Partners Section`.
3. Copy one logo block and adapt it:

```html
<a class="logo-item" href="https://www.partner-website.ca" target="_blank" rel="noopener" aria-label="New Partner">
  <img src="assets/img/clients-collab/new-partner.png" alt="New Partner logo">
</a>
```

- `href` = the partner's website (use `#` if there is none).
- Paste it among the other `logo-item` blocks, then **Commit changes**.

To **remove** a partner, delete its whole `<a class="logo-item" …> … </a>` block.

---

### 6.5 Add a collaborating professor

1. Upload the photo to `assets/img/clients-collab/`.
2. In `team.html`, search for `Collaborating Professors` and copy one block:

```html
<a class="prof-item" href="https://university.ca/professor-page" target="_blank" rel="noopener" aria-label="Firstname Lastname">
  <img src="assets/img/clients-collab/Firstname Lastname.jpg" alt="Firstname Lastname">
  <div class="prof-meta">
    <span class="name">Firstname Lastname</span>
    <small>University name</small>
  </div>
</a>
```

---

### 6.6 Add an event

Events (conferences, outreach, lab life…) appear on the **Events** page (`news.html`, section **Latest Activities**), and can also be announced with a short card on the **Home** page.

**Step 1 — Upload the photos** into a new folder, e.g. `assets/img/events/Conference2027/` (`img1.jpg`, `img2.jpg`, …).

**Step 2 — Add the event to `news.html`.**
1. Search for `<!-- EVENT CSCE2026 -->`. The block from that line until the next `<!-- EVENT … -->` comment is one complete event.
2. Copy that whole block and paste it **just above it** (the newest event goes first).
3. Change:
   - the comment: `<!-- EVENT Conference2027 -->`
   - the slider **id**: `id="swiper-conference2027"` (must be unique, no spaces)
   - the photo lines: one `<div class="swiper-slide"><img src="assets/img/events/Conference2027/img1.jpg" alt="..."></div>` per photo
   - the badge (`Conference`, `Outreach`, `Social`…), the date, the place
   - the title (`<h3 class="event-title">…</h3>`) and the description (`<p class="event-desc">…</p>`; use `<br><br>` to separate paragraphs)
4. ⚠ **Important — activate the photo slider.** Scroll to the bottom of `news.html` and find the lines:

```js
initEventSwiper("#swiper-csce2026");
initEventSwiper("#swiper-ctrf2026");
```

   Add one line with **your** id (same spelling as in step 3):

```js
initEventSwiper("#swiper-conference2027");
```

   Without this line the photos will not slide.

**Step 3 (optional) — Announce it on the Home page.** In `index.html`, search for `News Section` and copy one card:

```html
<div class="col-12 col-md-6 col-lg-4 d-flex align-items-stretch">
  <a href="news.html" class="news-card-link">
    <div class="icon-box">
      <h4><span>Conference 2027 — Participation</span></h4>
      <p><strong>May 2027:</strong> One-sentence summary of the event.</p>
    </div>
  </a>
</div>
```

Put the newest card first and remove the oldest one so the Home page stays short.

---

### 6.7 Add a research seminar

The seminar series is at the top of `news.html`. The file itself contains instructions (search for `HOW TO ADD A NEW SEMINAR`). In short:

1. Upload the **poster** and photos into `assets/img/events/research-seminars/<Speaker-Name>/`.
2. Copy one complete `<div class="swiper-slide"> … </div>` seminar block (each starts with a comment like `SEMINAR 1 — PROF. …`).
3. Change title, speaker, affiliation, date, time, location, theme and description.
4. In the photo list, the **first image must be the poster**; the next ones are event photos.
5. Put the most recent seminar **first**.

---

### 6.8 Add a project

A project appears in up to **three places**: its **own page** (`project_page/`), a **card** on `projects.html`, and optionally a **featured card** on the Home page.

Current project pages:

| File | Project |
|---|---|
| `project_1.html` | Machine Learning for New Approaches to Urban Mobility Simulation |
| `project_2.html` | Car dependence, built environment and territory (modal shift) |
| `project_3.html` | The potential of battery electric trucks in forest transportation |
| `project_4.html` | PASA-GES: Alternatives to single occupancy vehicles to reduce GHG emissions |
| `project_5.html` | AI-Driven Optimization for Multimodal Transportation Networks |
| `project_6.html` | Carrots and sticks: intervention effectiveness for sustainable mobility |
| `project_7.html` | Integrated Multimodal Travel Behavior Analysis under MaaS |
| `project_8.html` | Deep learning for transportation network resilience and climate adaptation |
| `project_9.html` | Transportation electrification in cold-climate regions |
| `project_10.html` | Operations Research for Sustainable Transportation and Logistics |
| `project_11.html` | Climate-Resilient and Healthy Cities (mobility, heat exposure, vulnerability) |
| `project_12.html` | AI-Driven Demand Prediction for Electric Bike-Sharing System Planning |

**Step 1 — Upload the pictures** to `images/projects_images/` (e.g. `project-13.png`).

**Step 2 — Create the project page.**
1. Copy the content of an existing page (e.g. `project_page/project_6.html`) and create `project_page/project_13.html` (use the next free number).
2. Change:
   - `<title>` and the big title in `<h1>…</h1>`
   - the **Objective**, **Methodology** and **Outcomes and Impacts** texts
   - the pictures in the slider: `<img src="../images/projects_images/project-13.png" alt="...">` (add one `<div class="carousel-item"> … </div>` per picture; only the first one has `active`)
   - the slider id (e.g. `project6Carousel` → `project13Carousel`) **everywhere it appears in the file** (3 times)
   - the **Project Team** mini-cards (see [6.2](#62-assign-a-project-to-a-team-member))

**Step 3 — Add the card on `projects.html`.** Copy one card and adapt it:

```html
<!-- Project Card 13 -->
<div class="col-12 col-md-4" data-aos="fade-up" data-aos-delay="100">
  <a href="project_page/project_13.html" class="project-card">
    <img src="images/projects_images/project-13.png" alt="Short description of the picture" class="project-image">
    <div class="project-content">
      <h3>Title of the new project</h3>
    </div>
  </a>
</div>
```

**Step 4 (optional) — Feature it on the Home page** (`index.html`, section `Projects Section`): the Home page shows 3 project cards; replace one of them.

**Step 5 —** Add the project to the personal page of each member involved ([6.2](#62-assign-a-project-to-a-team-member) B).

---

### 6.9 Add a publication

1. Open `publications.html`. Publications are grouped by type (**Journal Articles**, **Conference with Proceedings**, **Conference with Abstract**) and by year (`<h3>2026</h3>`).
2. Copy one `<li> … </li>` block and paste it at the top of the right year:

```html
<li>
  Author A, Author B, Bobin Wang. Title of the paper. Journal Name Volume, pages

  <div class="pub-actions">
    <a class="btn btn-sm btn-outline-secondary" href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener">Link</a>
  </div>
</li>
```

For a new year, add `<h3>2027</h3>` followed by `<ul>` … `</ul>` above the previous year.

---

### 6.10 Add, close or re-open a job opportunity

The page `opportunities.html` has three sections (search for the comments `SECTION 1`, `SECTION 2`, `SECTION 3`):

| Section | Content |
|---|---|
| **SECTION 1 — Open Positions** (`id="open-positions"`) | Postdoctoral opportunities that are open (one card each, side by side) |
| **SECTION 2 — Regular Positions** (`id="regular-positions"`) | **Open** PhD and M.Sc. positions |
| **SECTION 3 — Previously Opened Positions** (`id="previous-positions"`) | Positions that are **closed** (for information, no *Apply* button) |

**Add an open PhD / M.Sc. position** — copy a card from SECTION 2:

```html
<div class="col-lg-4 col-md-6">
  <div class="card project-card">
    <div class="card-body">
      <div class="status-row">
        <span class="status-badge status-open"><i class="bi bi-unlock"></i> Open</span>
        <span class="status-badge status-level">M.Sc.</span>          <!-- level label: PhD or M.Sc. -->
      </div>
      <h6 class="mb-2">Title of the position</h6>

      <div class="card-actions">
        <a class="btn btn-primary btn-sm btn-cta" href="LINK TO THE DESCRIPTION OR PDF" target="_blank" rel="noopener">
          <i class="bi bi-box-arrow-up-right"></i> Project Page
        </a>
        <a class="btn btn-outline-primary btn-sm btn-cta" href="mailto:transport@gmc.ulaval.ca">
          <i class="bi bi-envelope"></i> Apply
        </a>
      </div>
    </div>
  </div>
</div>
```

If the description is a PDF stored in the repository, upload it to `assets/opportunities_pdf/` and use `href="assets/opportunities_pdf/my-file.pdf"`.

**Close a position** (it was filled):
1. **Cut** its card from SECTION 1 or 2 and paste it in SECTION 3.
2. Replace the green label by the grey one:
   `<span class="status-badge status-closed"><i class="bi bi-lock"></i> Closed</span>`
3. Add ` is-closed` to the card class: `<div class="card project-card is-closed">`.
4. Delete the **Apply** button (the `<a … mailto: …> … </a>` block), and change `btn-primary` to `btn-outline-secondary` on the remaining button.

**Re-open a position:** do the opposite (move it back to SECTION 1 or 2, green *Open* label, put back the *Apply* button).

---

## 7. Golden rules (to avoid breaking the site)

1. **Copy, paste, adapt.** Always start from an existing block rather than writing HTML from scratch.
2. **Copy complete blocks.** Every `<div …>` must have its `</div>`. If the page layout looks broken after a change, a closing tag is probably missing or deleted.
3. **Only change texts and values in quotes.** Do not touch `class="…"` names (they control the design).
4. **Check paths.** From a main page: `assets/...`. From a page inside `team/` or `project_page/`: `../assets/...`.
5. **Exact file names.** Spaces, accents and upper/lower case must match the uploaded file exactly.
6. **One change at a time, with a clear commit message.** It makes it easy to find and undo a mistake.
7. **Do not edit** `assets/css/`, `assets/js/`, `assets/vendor/` or `.nojekyll` unless you know what you are doing.
8. **Check the live site** after 1–5 minutes (hard refresh with Ctrl + F5).

---

## 8. Something went wrong? Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| My change does not appear | Not yet published, or browser cache, or wrong branch | Wait 5 min, press Ctrl + F5, check you edited the published branch (Settings → Pages) |
| A picture shows as a broken icon | Wrong path or file name (case, spaces, accents) | Compare the `src="…"` with the real file name in the folder |
| The layout is broken / sections are misplaced | A `</div>` was deleted or an extra one was added | Undo the change (see below) and redo it carefully |
| Event photos do not slide | The slider id was not added at the bottom of `news.html` | Add `initEventSwiper("#your-id");` (see [6.6](#66-add-an-event)) |
| A link opens a “404 page not found” | The `href` points to a file that does not exist or is misspelled | Fix the file name in `href="…"` |

**How to undo a change:** open the file on GitHub → click **History** (clock icon, top right) → open the commit you want to undo to see what changed → edit the file again to put back the old text. A technical person can also *revert* the commit in one click.

---

## 9. For technical people

- **Stack:** static HTML pages + [Bootstrap 5](https://getbootstrap.com/), Bootstrap Icons, AOS (scroll animations), Swiper (carousels), GLightbox. All libraries are vendored in `assets/vendor/`. No build step: GitHub Pages serves the files as they are (`.nojekyll`).
- **Shared styles:** `assets/css/style.css`. Several pages also contain page-specific `<style>` blocks in their `<head>`.
- **Bilingual EN/FR:** `assets/js/languages.js` adds the EN | FR switcher and uses the GTranslate widget for automatic translation. It also holds hand-written French job titles (`frenchTitles`) and a `profileNames` map (profile file name → person). Note that this map is matched against the URL **case-sensitively** (e.g. `Weijia-Wang.html` vs `weijia-wang.html`).
- **Navigation bar and footer** are duplicated in every HTML file: a change to the menu must be made in each page (main pages + `team/*.html` + `project_page/*.html`).
- **Run locally:** from the repository root, run `python -m http.server 8000` and open http://localhost:8000.
- **Windows clone tip:** some PDF names in `assets/opportunities_pdf/` are long; if `git clone` fails with “Filename too long”, run `git config --global core.longpaths true` and clone again.
- **Unused leftovers** from the original *academicpages* Jekyll template: `_site/`, `photoes/`, `files/`, `forms/`, `.idea/`, `.devcontainer/`, `Gemfile`, `Gemfile.lock`, `.github/workflows/scrape_talks.yml`. They are not referenced by any page.

---

© Smart and Sustainable Transportation Lab — Université Laval
