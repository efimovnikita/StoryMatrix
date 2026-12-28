# StoryMatrix 🇮🇹✨

[![Powered by Mistral AI](https://img.shields.io/badge/Powered%20by-Mistral%20AI-fa520f.svg)](https://mistral.ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![React 18](https://img.shields.io/badge/React-18-61dafb.svg)](https://react.dev/)
[![PWA](https://img.shields.io/badge/PWA-Ready-5a0fc8.svg)](https://web.dev/progressive-web-apps/)

**StoryMatrix** is an interactive Progressive Web App (PWA) for learning Italian through creative storytelling. Powered by **Mistral AI**, it helps you construct sentences, expand your vocabulary, and receive instant grammar feedback.

---

## Features

- **Matrix Sentence Builder:** Assemble sentences from AI-generated word blocks (connectors, subjects, conjugated verbs across tenses, nouns, and more) tailored to your story context.
- **Hybrid Input:** Switch seamlessly between clicking word blocks and typing manually at any time.
- **Smart Grammar Review:** Get detailed explanations of grammar issues and apply AI-suggested fixes in one click.
- **Dynamic Storyline:** Change the plot direction mid-story to unlock fresh, relevant vocabulary.
- **Telegraph Publishing:** Publish your completed stories to Telegraph with an AI-generated title.
- **PWA & Mobile-First:** Installable on mobile and desktop with a responsive interface.

---

## Tech Stack

- **Frontend:** React 18, Vite, TypeScript
- **Styling:** Tailwind CSS, Lucide Icons
- **AI:** Mistral AI API (`mistral-large-latest` and `mistral-small-latest`)
- **Storage:** LocalStorage (fully client-side, no backend required)

---

## Getting Started

1. **Get a Mistral API key** from [console.mistral.ai](https://console.mistral.ai/).
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Start the development server:**
   ```bash
   npm run dev
   ```
4. **Open** `http://localhost:5173` in your browser and enter your Mistral API key in Settings.

---

## Build

Create an optimized production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

---

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Nikita Efimov
