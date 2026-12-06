# Dream Interpreter Study: Vue 3 Architecture & Local Form State Guide

[![Vue 3](https://img.shields.io/badge/Vue-3.5.13-42b883.svg?style=flat-square&logo=vuedotjs)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.1.0-646cff.svg?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Original Project](https://img.shields.io/badge/Original%20Website-dream--interpreter.app-purple.svg?style=flat-square)](https://www.dream-interpreter.app)
[![Zero Backend](https://img.shields.io/badge/Backend-None%20(Pure%20Static)-green.svg?style=flat-square)](#)
[![No Credentials](https://img.shields.io/badge/Security-Zero%20Env%20Secrets-brightgreen.svg?style=flat-square)](#)

---

## Original Platform Overview: What is Dream Interpreter?

The original product [**dream-interpreter.app**](https://www.dream-interpreter.app) reads one dream the way the person remembers it, instead of assigning a fixed meaning from a symbol dictionary.

### The Core Problem Solved
A dictionary says one object always means one thing. The homepage starts from the scene that is still available after waking: the place, the people, the moment that stuck, and how it felt.

### Original Platform Features
On [dream-interpreter.app](https://www.dream-interpreter.app), the homepage offers:

1. **A free-text dream**, not a symbol menu.
2. **An optional waking feeling**: uneasy, afraid, sad, calm, or curious.
3. **A reading that should stay with the written images**.
4. **One follow-up** when a missing detail would change the reading.
5. **Separate pages** for a yes-or-no question and for snake-dream comparisons. Those pages are described here and are not implemented.

This study page is a reflection exercise. It does not predict the future, diagnose illness, or decide what a dream "officially" means.

---

## Educational Edition Scope & Pedagogical Goals

This repository (`dream-interpreter-study`) rebuilds the homepage as a Vue 3 form. The reading is assembled in the browser from the sentence the student typed and the selected feeling.

> **Important Student Notice**
> The text never leaves the page. There is **no API request, no saved account, no database, and no `.env` file**. Refreshing the browser clears the form.

### Key Learning Outcomes
- Bind a textarea with `v-model`.
- Store a selected chip in one `ref` and style it with `:class`.
- Show a waiting state with `setTimeout` without pretending a server responded.
- Keep validation in the click handler: too short a dream does not produce a reading.

---

## Architectural Visualizations

### 1. Component Hierarchy
```mermaid
graph TD
    App["App.vue"] --> Header["SiteHeader.vue"]
    App --> Hero["HeroSection.vue"]
    App --> Tool["DreamTool.vue"]
    App --> Info["InfoSections.vue"]
    App --> Faq["FaqSection.vue"]
    App --> Cta["CtaBand.vue"]
    App --> Footer["SiteFooter.vue"]
    Feelings["feelings in mockData.js"] --> Tool
```

### 2. Form Lifecycle
```mermaid
stateDiagram-v2
    [*] --> Editing
    Editing --> TooShort: Submit with fewer than 12 characters
    TooShort --> Editing: Keep typing
    Editing --> Waiting: Submit a long enough dream
    Waiting --> Shown: Local timer finishes
    Shown --> Shown: Revise with an added detail
```

---

## In-Depth Concept: `v-model` and a Single Selected Value

The feeling chips do not need a separate boolean for each emotion. One id is enough:

```javascript
const selectedFeeling = ref("curious");
```

```vue
<button
  v-for="feeling in feelings"
  :key="feeling.id"
  :class="{ active: selectedFeeling === feeling.id }"
  @click="selectedFeeling = feeling.id"
>
  {{ feeling.label }}
</button>
```

Inside `<script setup>`, `selectedFeeling` in the template is the ref's value. The matching note is found with `feelings.find(...)` when the student submits. The first sentence of the dream is repeated back so the sample reading cannot invent a new scene.

---

## Source Code Directory Breakdown

```text
dream-interpreter-study/
├── index.html
├── package.json
├── vite.config.js          # Dev server on port 3006
├── README.md
└── src/
    ├── main.js
    ├── App.vue
    ├── style.css
    ├── data/mockData.js    # Feelings, homepage copy, and FAQ
    └── components/
        ├── SiteHeader.vue
        ├── HeroSection.vue
        ├── DreamTool.vue   # Text, feeling, local sample reading
        ├── InfoSections.vue
        ├── FaqSection.vue
        ├── CtaBand.vue
        └── SiteFooter.vue
```

---

## Component Implementation Details

### 1. `DreamTool.vue`
- `dreamText` and `followup` are `v-model` textareas.
- `reveal()` rejects a short entry with the message "Add a little more of what you saw."
- A 600 ms timer only toggles `busy`. It does not call `fetch`.
- `revise()` appends the follow-up to the note already on the page.

### 2. `FaqSection.vue`
- The open answer is tracked by index.
- The FAQ states the boundary: a teeth dream is not treated as news that someone will die, and the tool is not a health assessment.

### 3. `InfoSections.vue`
- Steps and cards share one renderer.
- Explore cards mention the yes-or-no and snake pages as descriptions only. Their links are not separate routes.

---

## Getting Started

### Prerequisites
- Node.js 18 or newer
- npm

### Installation & Local Development
```bash
cd dream-interpreter-study
npm install
npm run dev
```

Open `http://localhost:3006`.

### Production Build
```bash
npm run build
npm run preview
```

---

## Recommended Exercises for Students

1. Add a sixth feeling to `feelings` and give it a one-sentence note.
2. Use `computed` to derive a character count from `dreamText` and show it under the textarea.
3. Clear the reading when the dream text changes, using `watch`.
