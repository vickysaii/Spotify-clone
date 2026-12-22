# 🎧 Spotify Clone

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

A music player that looks and works like Spotify's web app. Built to practise **React components, routing and shared state**.

![Spotify clone home screen](docs/screenshot.png)

---

## ✨ Features
- 🏠 Home page with featured charts and popular songs
- 💿 Album pages with track lists
- ▶️ Play, pause, previous and next
- ⏱️ Click-to-seek progress bar with time display
- 🧭 Sidebar navigation and player bar that stay in place

## 🧠 How it fits together

```mermaid
flowchart TD
    P[🎛️ PlayerContext: current song and controls] --> S[Sidebar]
    P --> D[Display: home and album pages]
    P --> B[Player bar]
    B --> A[🔊 audio element]
```

## 📂 Project structure
```
src/
  components/   ← screens and cards
  context/      ← playback state and controls
  assets/       ← images, audio and song data
```

## 🚀 Run it
**You need:** Node.js 18 or newer.
```bash
npm install
npm run dev      # http://localhost:5173
```

> A learning project, not affiliated with Spotify.

---

## 👨‍💻 Author

**Annarapu Virupaksh (Vicky)**
Generative AI · Agentic AI · Computer Vision
GitHub: [@vickysaii](https://github.com/vickysaii)

⭐ If this project helped you, give it a [star](https://github.com/vickysaii/Spotify-clone).
