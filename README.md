<div align="center">

<img src="icon.svg" alt="Azii Music Logo" width="110" height="110" />

# 🎵 Azii Music

### *Your songs. Your vibe. Fully free.*

**A Spotify-style personal music app** — search any song, build playlists,<br/>
customize the theme, and keep the music playing.

<br/>

[![Live Demo](https://img.shields.io/badge/▶_LIVE_DEMO-Open_Azii_Music-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white)](https://ashik-free-music-ashik-177a.vercel.app)

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/Personal_Project-FF69B4?style=flat-square)

<br/>

> 💜 **Personal project, built with AI assistance** — designed, directed and tested by me,<br/>
> built step by step with an AI coding partner.

</div>

---

## ✨ Highlights

| 🎧 Feature | 📝 What it does |
|---|---|
| 🔍 **One Search** | Type any song name — results come inside the app, no jumping to other sites |
| 🌍 **All Languages** | Tamil · Hindi · English · Malayalam · Telugu · Kannada · Punjabi |
| 🖼️ **Poster Player** | Spotify-style mini player → tap to open the full-screen poster card |
| 📝 **Lyrics** | Lyrics below the poster, fetched automatically for the playing song |
| 🎨 **Make It Yours** | 7 themes, 6 fonts and 5 logos — change anytime, it remembers your pick |
| 📱 **Android App** | Notification bar + lockscreen controls: prev / −10s / play / +10s / next |
| 🔁 **Full Controls** | Loop (off/all/one), shuffle, seek bar, auto-next, queue, sleep timer |
| ❤️ **Your Library** | Favourites, En Playlist and Recently Played — saved on your device |
| 📻 **Radio & Share** | Similar-song radio mode and one-tap WhatsApp sharing |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML · CSS · Vanilla JavaScript (single file, no framework) |
| **Free Songs** | [Audius API](https://audius.org) — legal, ad-free full playback |
| **Movie Songs** | [YouTube Data API v3](https://developers.google.com/youtube/v3) search + official embedded player |
| **Lyrics** | [LRCLIB](https://lrclib.net) free lyrics API |
| **Storage** | Browser `localStorage` (playlist, favourites, theme, font, logo) |
| **Hosting** | [Vercel](https://vercel.com) — free tier, PWA installable |
| **Android** | Native wrapper (WebView + `MediaSession` + foreground service) |

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[🔍 Search a song] --> B{Song type?}
    B -->|Free song| C[🎧 Audius API stream]
    B -->|Movie song| D[🎬 YouTube Data API search]
    C --> E[▶️ Native player<br/>background + lockscreen]
    D --> F[🖼️ Official player<br/>poster card in-app]
    E --> G[🎵 Music keeps playing]
    F --> G
```

1. **Free songs** stream from the Audius API and play through a native Android player — so they keep playing in the background and with the screen off, with notification and lockscreen controls.
2. **Movie songs** are searched with the YouTube Data API and played through the official embedded player, presented as a clean poster card inside the app.
3. **Your data** (playlist, favourites, theme) never leaves your device — everything is saved in `localStorage`.

---

## 📸 Screenshots

<div align="center">

<img src="icon.svg" alt="Azii Music" width="90" height="90" />

*Premium Purple theme · Liquid-glass UI · Poster player · Bottom navigation*

**👉 [Try the live app](https://ashik-free-music-ashik-177a.vercel.app) — works on phone and desktop, no install needed.**

</div>

---

## 🚀 Run It Yourself

```bash
# Clone the repo
git clone https://github.com/AshikAR-sys/azii-music.git
cd azii-music

# Add your own free YouTube Data API key in index.html
#   var AZII_YT_KEY = "YOUR_YOUTUBE_API_KEY";

# Open index.html in any browser — that's it!
```

> 🔑 Get a free key from [Google Cloud Console](https://console.cloud.google.com) → enable **YouTube Data API v3**. No billing needed.

---

## ⚠️ Honest Limitation

Movie songs play **inside the app only** — when you leave the app or turn the screen off, they pause. That's a licensing restriction of the official player (Spotify pays for that license; this is a free personal project). **Free songs have no such limit** — they play in the background and on the lockscreen.

---

<div align="center">

### 👨‍💻 Author

**Ashik Rasool** · B.Tech Information Technology

[![GitHub](https://img.shields.io/badge/GitHub-AshikAR--sys-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AshikAR-sys)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashik-rasool-83b003329)

<br/>

*Made with 💜 and a lot of Tamil songs.*

</div>
