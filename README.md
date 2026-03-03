# Application Developer Academic Projects

<p align="center">
  <strong>Bachelor-level (Bac+3) training portfolio</strong><br/>
  OpenClassrooms — Développeur d'Applications
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,sass,nodejs,express,mongodb,git,vite" alt="Tech stack" />
</p>

---

This repository gathers **all 10 projects** from the OpenClassrooms Application Developer (Bac+3) path. Each project is in its own folder with full source code. Original repositories have been archived in favor of this single consolidated repo.

---

## Table of contents

- [Training path overview](#-training-path-overview)
- [Projects](#-projects)
- [Skills & learning outcomes](#-skills--learning-outcomes)
- [Repository structure](#-repository-structure)

---

## Training path overview

| # | Project | Focus area | Stack |
|---|---------|------------|--------|
| 4 | [GameOn](#4-gameon) | Landing page, modal, form validation | HTML, CSS, JavaScript |
| 6 | [FishEye](#6-fisheye) | Accessible photo platform, lightbox, likes | HTML, CSS, JavaScript |
| 7 | [Les-Petits-Plats](#7-les-petits-plats) | Recipe search, performant algorithms | HTML, CSS, JavaScript |
| 9 | [Billed](#9-billed) | Debug & test a SaaS HR | JavaScript, Jest |
| 10 | [Learn-Home](#10-learn-home) | Specs, use cases, user stories, Kanban | Docs, diagrams, maquettes |
| 11 | [Kasa](#11-kasa) | React app, routing, responsive | React, React Router, Vite, TypeScript, Sass |
| 12 | [SportSee](#12-sportsee) | Sports coaching dashboard, charts | React, Vite, TypeScript, Sass, Recharts |
| 13 | [Remede Agency – Argent Bank](#13-remede-agency--argent-bank) | Auth, Redux, user profile, API spec | React, Redux, Vite, TypeScript, Sass |
| 14 | [HRnet](#14-hrnet) | jQuery to React migration, plugins | React, TypeScript |

---

## Projects

### 4. GameOn

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript" width="100" />
</p>

**Context:** Junior front-end developer at **GameOn**, a company specializing in game conferences and contests. Add functionality to the landing page: modal, form validation, and user feedback.

**Deliverables:**
- Link labels to inputs (`for` / `id`)
- **Form validation**: first name & last name (min 2 chars), valid email, numeric contest number, radio selected, terms checkbox
- Specific error messages under each invalid field
- Success message on valid submit (e.g. “Merci ! Votre réservation a été reçue.”)
- Close button (×) for the modal

**Live demo:** [kantandev.github.io/GameOn](https://kantandev.github.io/GameOn/)

---

### 6. FishEye

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript" width="100" />
</p>

**Context:** Build an **accessible** site for **FishEye**, a platform where independent photographers showcase their work.

**Deliverables:**
- **Home**: list photographers (name, tagline, location, price/hour, thumbnail); click → photographer page
- **Photographer page**: gallery (photos/videos), thumbnails for videos, title & likes per media, like button (increment), total likes = sum of media likes
- **Sort** media by popularity or title
- **Lightbox**: open on media click, close button, prev/next buttons, keyboard arrows
- **Contact** modal (first name, last name, email, message); log values in console
- Accessible, keyboard-friendly

**Live demo:** [kantandev.github.io/FishEye](https://kantandev.github.io/FishEye/)

---

### 7. Les-Petits-Plats

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript" width="100" />
</p>

**Context:** Front-end mission for **Les petits plats**, a recipe site (à la Marmiton). Implement search with **two different algorithms** and compare performance.

**Deliverables:**
- Respect provided mockup, integrate 50 recipes
- **Main search bar**: search in title, ingredients, description
- **Tag search**: ingredients, utensils, appliances
- Two algorithm versions (e.g. native loops vs other approach), each on its own **Git branch**
- **Performance**: fast, near-instant search; use performance tooling
- Feature investigation document and algorithm flow diagrams

**Live demo:** [kantandev.github.io/Les-Petits-Plats](https://kantandev.github.io/Les-Petits-Plats/)

---

### 9. Billed

<p align="left">
  <img src="https://skillicons.dev/icons?i=js" alt="JavaScript" width="60" />
</p>

**Context:** **Billed** is a SaaS for HR teams. A colleague left before finishing the expense-note feature. Fix bugs and add tests so the app can be demoed.

**Deliverables:**
- Fix bugs from the provided Jest bug report
- Fix bugs on the employee journey
- **Unit and integration tests** for Bills and NewBill to prevent regressions
- **End-to-end test plan** for the employee journey
- Test and coverage reports

---

### 10. Learn-Home

<p align="left">
  <img src="https://skillicons.dev/icons?i=git" alt="Git, specs" width="60" />
</p>

**Context:** At **Dev4U**, define client needs for a new internal app (login, chat, calendar, task manager, dashboard) before development.

**Deliverables:**
- **Use case diagrams** for each major feature (login, chat, calendar, task manager, dashboard)
- **User stories** with acceptance criteria for each feature
- **Maquettes**: simple design, at least one per page
- **Kanban**: macro breakdown of the project (feature blocks, no deep technical detail)

---

### 11. Kasa

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,ts,sass" alt="React, TypeScript, Sass" width="120" />
</p>

**Context:** Build the full **React** app for **Kasa** (accommodation rentals) from Figma mockups. Back-end not ready — use JSON to emulate data.

**Deliverables:**
- **React**: modular components, one component per file, props, state, events, lists
- **React Router**: route params in URL for each lodging; one page per route; **404** for unknown routes or invalid IDs
- **Gallery**: prev/next wrap (last ↔ first); hide buttons if only one image; fixed height, cropped/centered images
- **Collapse**: closed by default; toggle on click
- No console errors or warnings; router logic in a single file
- Stack: React, React Router, Vite, TypeScript, Sass

---

### 12. SportSee

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,ts,sass" alt="React, TypeScript, Sass" width="120" />
</p>

**Context:** At **SportSee**, a sports coaching startup, build the new **user profile** page: sessions and calories tracking.

**Deliverables:**
- **React** profile page
- **Charts** with Recharts or D3
- **API calls** with Fetch or Axios
- Documentation in English; README with install steps and prerequisites
- **PropTypes** (or TypeScript) for components; **JSDoc** for non–lifecycle functions
- Stack: React, Vite, TypeScript, Sass; backend in `back/` (Node)

---

### 13. Remede Agency – Argent Bank

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,ts,sass" alt="React, TypeScript, Sass" width="120" />
</p>

**Context:** Join **Remede Agency** (web apps). Build the front-end from provided HTML/CSS; **Redux** for global state. Phase 1: auth & profile. Phase 2: document API.

**Deliverables:**
- **Phase 1**: Full responsive React app; Redux state; home page; login/logout; profile visible only when logged in; **edit profile** with data persisted via API
- **Phase 2**: **API specification** for each endpoint: HTTP method, route, description, parameters, possible responses (e.g. Swagger)
- Stack: React, React Router, Redux, Vite, TypeScript, Sass

---

### 14. HRnet

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,ts,css" alt="React, TypeScript, CSS" width="120" />
</p>

**Context:** **WealthHealth** uses **HRnet**, an internal employee-records app. It currently uses **jQuery** and has many bugs. Migrate to React and replace plugins.

**Deliverables:**
- **Convert** the whole HRnet project to **React**
- Convert **one** of the four jQuery plugins to React; replace the **other three** with React components (custom or from a library)
- **Lighthouse** performance comparison: old (jQuery) vs new (React) app
- Optional: publish a reusable package (e.g. DataInput) for the converted plugin

---

## Skills & learning outcomes

| Area | Acquired skills |
|------|-----------------|
| **JavaScript** | DOM, forms, validation, fetch, algorithms, performance |
| **React** | Components, props, state, Router, hooks, modular architecture |
| **State & data** | Redux, API integration, JSON, async handling |
| **Tooling** | Vite, TypeScript, Sass, Jest, Lighthouse |
| **Quality** | Unit & integration tests, E2E test plan, JSDoc, PropTypes |
| **Specs & process** | Use cases, user stories, maquettes, Kanban, API documentation |
| **Accessibility** | Keyboard nav, ARIA, accessible patterns |
| **Migration** | jQuery → React, plugin replacement, performance comparison |

---

## Repository structure

```
.
├── GameOn/                    # Project 4 — Landing page, modal, form validation
├── FishEye/                   # Project 6 — Accessible photo platform
├── Les-Petits-Plats/          # Project 7 — Recipe search, algorithms
├── Billed/                    # Project 9 — Debug & test SaaS HR
├── Learn-Home/                # Project 10 — Specs, diagrams, Kanban
├── Kasa/                      # Project 11 — React app, routing
├── SportSee/                  # Project 12 — Dashboard, charts
├── Remede_Agency-Argent-Bank/ # Project 13 — Auth, Redux, API spec
├── HRnet/                     # Project 14 — jQuery to React
├── repos.txt                  # List of original repo URLs (archived)
└── README.md                  # This file
```

Each project folder is a **full clone** of its original repo (including `.git` history). You can run, modify, and push from any subfolder independently if needed.

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=git" alt="Git" /> &nbsp;
  <em>Consolidated academic portfolio — OpenClassrooms Application Developer path (Bac+3)</em>
</p>
